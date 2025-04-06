# Introducción

Microblogging App es una aplicación que simula una subconjunto de _features_ de una red social como Twitter. Los usuarios de la aplicación pueden hacer publicaciones –_posts_–, pueden seguirse unos a los otros, y pueden ver las publicaciones de los usuarios seguidos en su propio _timeline_. 

# Aspecto técnico

Para el desarrollo de la aplicación se ha optado por un entorno de Spring Boot dockerizado con diferentes servicios interactuando entre sí. 

Para resolver el desafío de optimizar las lecturas del _timeline_ solicitado por un usuario, se ha optado por una arquitectura que incorpora un _message broker_ (RabbitMQ) que expone una cola que recibirá los posts que son creados por todos los usuarios. Los mensajes enviado a la cola contienen _metadata_ de cada posts (el id del usuario que lo creó, el id del post). 
Un consumidor de la cola se encargará de leer los mensajes que llegan y, para cada mensaje, buscará los seguidores del usuario creador del post y enviará el `postId` a Redis para insertarlo en una lista de `postIds` para cada seguidor (cada seguidor debe poseer su lista en Redis, cuya clave será el id del usuario seguidor). 
De esta manera, se desacopla la creación de los posts en la base de datos relacional y la acción de insertar en el caché los `postIds` que conformarán el timeline de cada seguidor. 

A la hora de obtener el timeline de un usuario, solo se necesita traer los `postIds` almacenados para ese usuario en Redis y, por cada uno, obtener de la base de datos el contenido del post. De esta manera, se evitan costosas operaciones `JOIN` y de búsqueda de relaciones entre usuarios y seguidores (ya computadas previamente de manera asíncrona en el flujo de creación de un post). Si el cache de Redis no está disponible o por alguna razón se encuentra vacía la lista de `postIds` del timeline del usuario, la aplicación cuenta como mecanismo alternativo la búsqueda en la base de datos computando las relaciones entre usuarios y obteniendo los posts que correspondan a su timeline.

Finalmente, un usuario no seguido hasta el momento puede haber creado posts que luego deberán formar parte del timeline de un segundo usuario que comienza a seguir al primero. En este caso, tras insertarse en la base de datos relacional esta nueva relación de usuario-seguidor, se debe obtener inmediatamente los posts del nuevo usuario seguido para insertarlos en el timeline del nuevo seguidor. 

## Arquitectura del proyecto 

La aplicación sigue un patrón de tres capas común en aplicaciones de backend (controladores -> servicios -> repositorios), aunque con algunas particularidades. Ciertos servicios (los que exponen llamadas de Redis y RabbitMQ) son transversales a ciertas capas, razón por la que intervienen en las operaciones de los demás servicios. La naturaleza asíncrona de RabbitMQ como message broker y la existencia de un productor y de un consumidor dentro de la misma aplicación es otro ejemplo de desvío de esta arquitectura estricta de tres capas. 

Dado los diferentes componentes que forman parte de la aplicación, existe una intención explícita de presentar un flujo no demasiado cargado de abstracciones, tratando de evitar el abuso de las interfaces que no sean realmente necesarias (por ejemplo, una `interface` para cada servicio con la cual se comunicarían los controladores desde la capa superior). 

###  Key Points

1. Redis para rápida inserción y obtención de metadata de posts. 
2. Base de datos en memoria (H2) para la persistencia de entidades.
3. RabbitMQ para desacoplar creación de posts y búsqueda de relaciones entre usuarios y seguidores para conformar el timeline. 
4. La aplicación cuenta con test unitarios (para casos particulares de manejo de errores) y con un test de integración donde se recorre el flujo de creación de una publicación por un usuario y su posterior obtención como parte del timeline de su seguidor. 
5. Algunos desafíos técnicos no fueron abordados dado el tiempo limitado y la extensión de la aplicación. Ejemplos: 
* Implementar partitions y replicas en RabbitMQ para robustecer el servicio ofrecido
* Abordar el problema del caché de Redis llegando a su límite y como vaciarlo. 
* Paginación de búsquedas de timeline. Establecimiento de un límite máximo de posts que un timeline puede mostrar para cada usuario seguido. 
* Implementación de arquitectura hexagonal o similares contemplando fusionar clases o capas en interfaces comunes. 
* Implementar ordenamiento del timeline de manera confiable (por ejemplo, mediante timestamps). 
* Añadir validaciones y restricciones adicionales al modelo de datos.
* Indexación de tablas de la base de datos relacional para optimizar búsquedas. 

## Stack de tecnologías utilizadas

* Java SE 17
* Spring Boot
* Docker Compose
* RabbitMQ (Spring AMQP)
* Redis
* H2 DB
* Testing: TestContainers

## Flujo de creación de posts

![uala_class_diagram (4)](https://github.com/user-attachments/assets/bdc61403-c16f-455a-821f-d85e2f93bfcf)

1. Un usuario crea un post con un llamado a `POST /posts`
2. Se almacena el post en la base de datos relacional. 
3. De manera asíncrona se envía metadata del post (user_id, post_id) a una cola de RabbitMQ. 
4. Se devuelve respuesta al usuario con el contenido del post creado y su id. 
5. De manera asíncrona se consume el mensaje de la cola de RabbitMQ con la metadata de los posts.
6. Para el user_id del creador del post, se busca en la base de datos los ids de sus seguidores. 
7. Se guarda en Redis, para cada uno de los ids de los seguidores obtenidos, el post_id del usuario creador en una lista. 

## Flujo de creación de un seguidor

![user_follower_flow](https://github.com/user-attachments/assets/81d990c8-399b-40fc-9bfa-7438f3685706)

1. Un usuario solicita seguir a otro con un llamado a `POST /users/follow`. 
2. Se guarda en la base de datos la relación usuario-seguidor. 
3. Se buscan los posts del usuario recientemente seguido. 
4. Se inserta en el caché de Redis los posts del usuario seguido para el timeline del seguidor.
5. Se devuelve al solicitante una respuesta confirmando que la acción de seguir al usuario fue exitosa.

## Flujo de obtención del timeline

![get_timeline (1)](https://github.com/user-attachments/assets/c1b4ed9e-b703-4231-b101-2e5ea5caa8d7)

1. Se solicita el timeline de un usuario con un llamado a `GET /users/{userId}/timeline`
2. Se busca en Redis el timeline del usuario usando el user_id como clave. Se obtiene de esta manera la lista de post_ids que conformarán su timeline. 
3. Se busca el contenido de los posts en la base de datos relacional por cada post_id obtenido previamente. 
4. Se devuelve al usuario una lista de posts. 

## Diagrama de Entidad Relación

![uala_erd_diagram (3)](https://github.com/user-attachments/assets/cfeb4f36-1c5e-436f-8ff8-6b2b2b4a62ea)

Para modelar la acción de seguir a un usuario –siendo esta una relación de _Muchos-a-Muchos_– se ha utilizado una tabla intermedia `user_followers` que relaciona a dos `users` unidireccionalmente de modo que el usuario con `user_id` es seguido por el usuario con `follower_user_id`. 
