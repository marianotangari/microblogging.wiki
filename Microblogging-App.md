# Introducción

Microblogging App es una aplicación que simula una subconjunto de _features_ de una red social como Twitter. Los usuarios de la aplicación pueden hacer publicaciones –_posts_–, pueden seguirse unos a los otros, y pueden ver las publicaciones de los usuarios seguidos en su propio _timeline_. 

# Aspecto técnico

Para el desarrollo de la aplicación se ha optado por un entorno de Spring Boot dockerizado con diferentes servicios interactuando entre sí. 

Para resolver el desafío de optimizar las lecturas del _timeline_ solicitado por un usuario, se ha optado por una arquitectura que incorpora un _message broker_ (RabbitMQ) que expone una cola que recibirá los posts que son creados por todos los usuarios. Los mensajes enviado a la cola contienen _metadata_ de cada posts (el id del usuario que lo creó, el id del post). 
Un consumidor de la cola se encargará de leer los mensajes que llegan y, para cada mensaje, buscará los seguidores del usuario creador del post y enviará el `postId` a Redis para insertarlo en una lista de `postIds` para cada seguidor (cada seguidor debe poseer su lista en Redis, cuya clave será el id del usuario seguidor). 
De esta manera, se desacopla la creación de los posts en la base de datos relacional y la acción de insertar en el caché los `postIds` que conformarán el timeline de cada seguidor. 

A la hora de obtener el timeline de un usuario, solo se necesita traer los `postIds` almacenados para ese usuario en Redis y, por cada uno, obtener de la base de datos el contenido del post. De esta manera, se evitan costosas operaciones `JOIN` y de búsqueda de relaciones entre usuarios y seguidores (ya computadas previamente de manera asíncrona en el flujo de creación de un post). Si el cache de Redis no está disponible o por alguna razón se encuentra vacía la lista de `postIds` del timeline del usuario, la aplicación cuenta como mecanismo alternativo la búsqueda en la base de datos computando las relaciones entre usuarios y obteniendo los posts que correspondan a su timeline.

###  Key Points

1. Redis para rápida inserción y obtención de metadata de posts. 
2. Base de datos en memoria (H2) para la persistencia de entidades.
3. RabbitMQ para desacoplar creación de posts y búsqueda de relaciones entre usuarios y seguidores para conformar el timeline. 
4. La aplicación cuenta con un test de integración donde se recorre el flujo de creación de una publicación por un usuario y su posterior obtención como parte del timeline de su seguidor. 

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

## Flujo de obtención del timeline

![get_timeline (1)](https://github.com/user-attachments/assets/c1b4ed9e-b703-4231-b101-2e5ea5caa8d7)

1. Se solicita el timeline de un usuario con un llamado a `GET /users/{userId}/timeline`
2. Se busca en Redis el timeline del usuario usando el user_id como clave. Se obtiene de esta manera la lista de post_ids que conformarán su timeline. 
3. Se busca el contenido de los posts en la base de datos relacional por cada post_id obtenido previamente. 
4. Se devuelve al usuario una lista de posts. 

## Diagrama de Entidad Relación

![uala_erd_diagram (3)](https://github.com/user-attachments/assets/cfeb4f36-1c5e-436f-8ff8-6b2b2b4a62ea)

Para modelar la acción de seguir a un usuario –siendo esta una relación de _Muchos-a-Muchos_– se ha utilizado una tabla intermedia `user_followers` que relaciona a dos `users` unidireccionalmente de modo que el usuario con `user_id` es seguido por el usuario con `follower_user_id`. 

# Configuración para correr la aplicación 

## Docker 

### Windows 

[Instalación de Docker Desktop en Windows (con WSL 2)](https://learn.microsoft.com/es-es/windows/wsl/tutorials/wsl-containers)

### MacOS

[Instalación de Docker Desktop en MacOS](https://docs.docker.com/desktop/setup/install/mac-install/)

## Instalación y ejecución de Microblogging App 

1. Clonar el proyecto desde Github (o usando un IDE como IntelliJ). 
2. Navegar en la consola (PowerShell en Windows, Terminal en MacOS) hasta la ubicación la raíz de la carpeta del proyecto microblogging.  
3. Ejecutar el comando `docker compose up --build` para construir las imágenes y levantar los contenedores. En lo sucesivo, puede ejecutarse el comando `docker compose up -d` para levantar los contenedores.
4. En Chrome, navegar a `http://localhost:8080/health`. Si la aplicación se encuentra corriendo, se verá el mensaje `"Application is up and running"`.
5. Para detener Docker, desde la raíz de la carpeta del proyecto de microblogging, correr el siguiente comando: `docker compose down`. 
6. Para correr el test de integración, con Maven instalado en su máquina local, una vez que la aplicación se encuentre corriendo en Docker, puede ejecutarse el test por consola corriendo el comando `mvn test -Dtest=CreatePostAndGetTimelineIntegrationTest` (esto puede hacerse asimismo en IntelliJ).
