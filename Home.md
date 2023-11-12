Welcome to the Netflix_demo_springBoot wiki!

# Resumen del proyecto
Netflix Demo es un proyecto fullstack que combina Spring Boot y React para crear una aplicación que gestiona una base de datos de películas. La aplicación permite realizar operaciones CRUD (Crear, Leer, Actualizar, Eliminar) en una variedad de películas, proporcionando a los usuarios una experiencia interactiva y atractiva.

## Características principales
-Gestión de Películas: Los usuarios pueden agregar nuevas películas, ver detalles de películas existentes, actualizar la información y eliminar películas de la base de datos.

-Interfaz Amigable: La interfaz de usuario ha sido diseñada para ser intuitiva y fácil de usar, permitiendo a los usuarios navegar sin problemas por la aplicación.

-Spring Boot Backend: La parte del servidor del proyecto está desarrollada en Spring Boot, un marco de trabajo de Java que facilita la creación de aplicaciones Java basadas en Spring.

-Frontend React: El frontend de la aplicación está construido con React, una biblioteca de JavaScript para construir interfaces de usuario interactivas.



# SpringBoot

1. **Modelo (`Model`)**: Representa la estructura de datos de la aplicación. Contiene las clases que definen los objetos y sus relaciones. Por ejemplo, en una aplicación de películas, el modelo podría incluir una clase `Movie` que tiene propiedades como título, director, género, etc.

2. **Repositorio (`Repository`)**: Proporciona una interfaz para interactuar con la base de datos. Contiene métodos para realizar operaciones de lectura y escritura en la base de datos. Por ejemplo, en el contexto de las películas, el repositorio podría tener métodos para buscar, crear, actualizar y eliminar películas en la base de datos.

3. **Servicio (`Service`)**: Contiene la lógica de negocio de la aplicación. Se encarga de procesar y manipular los datos según sea necesario antes de interactuar con el repositorio. En el caso de una aplicación de películas, el servicio podría tener métodos para validar datos, aplicar lógica de negocio específica y coordinar las operaciones entre diferentes partes de la aplicación.

4. **Controlador (`Controller`)**: Gestiona las solicitudes HTTP y actúa como intermediario entre el frontend y el backend de la aplicación. Se encarga de enrutar las peticiones entrantes a los métodos apropiados en el servicio y luego envía la respuesta de vuelta al cliente. Por ejemplo, en una aplicación de películas, el controlador podría tener métodos para manejar las peticiones de listar películas, ver detalles de una película, crear una nueva película, etc.

5. **Controlador REST (`RestController`)**: Es una variante del controlador que está específicamente diseñada para construir APIs RESTful. Devuelve directamente objetos como JSON o XML en lugar de generar vistas. Esto es útil cuando se construyen servicios web que se comunican principalmente con aplicaciones frontend o móviles.

Cada uno de estos componentes cumple un papel crucial en el diseño de una aplicación Spring Boot y contribuye a la creación de un sistema bien organizado y escalable.


# H2 Console
H2 Console es una interfaz web proporcionada por la base de datos H2 Database. H2 es un sistema de gestión de bases de datos relacional (RDBMS) escrito en Java. La consola H2 proporciona una interfaz gráfica que permite interactuar y administrar la base de datos H2 a través del navegador web.

Cuando estás desarrollando una aplicación que utiliza H2 Database, puedes acceder a la consola H2 para realizar diversas tareas, como:

-Exploración de la base de datos: Puedes ver las tablas, índices y otros objetos de la base de datos.

-Ejecución de consultas SQL: Puedes ejecutar consultas SQL directamente desde la consola para realizar operaciones en la base de datos.

-Modificación de datos: Puedes insertar, actualizar o eliminar registros directamente desde la consola.

-Configuración de la base de datos: Puedes ajustar la configuración de la base de datos y ver estadísticas y otra información relevante.

![imagen](https://github.com/Menchu02/Netflix_demo_springBoot/assets/94396032/0e1dad25-260b-4837-b610-97b263ced140)

## application.properties
![imagen](https://github.com/Menchu02/Netflix_demo_springBoot/assets/94396032/b0ab6fb9-d8d4-4e39-a5b5-e502f1ba07ac)

## pomp.xml
![imagen](https://github.com/Menchu02/Netflix_demo_springBoot/assets/94396032/c58e0bd1-94a3-4946-ad3e-bd7cb40889d7)



# Postman
## getAllMovies
![imagen](https://github.com/Menchu02/Netflix_demo_springBoot/assets/94396032/71de9157-2e5d-43ba-b3dd-4a229514debf)
## getMovieById
![imagen](https://github.com/Menchu02/Netflix_demo_springBoot/assets/94396032/65583649-d81d-4c98-af00-1f7a0367e09b)
## deleteMovieById
![imagen](https://github.com/Menchu02/Netflix_demo_springBoot/assets/94396032/c36f7540-77ac-4f3f-b4ec-5d8ae4214082)
## createMovie
![imagen](https://github.com/Menchu02/Netflix_demo_springBoot/assets/94396032/955e2d08-4221-4bb7-abb8-73366470de86)
## upDateMovie
![imagen](https://github.com/Menchu02/Netflix_demo_springBoot/assets/94396032/82cbd7ca-d4bc-4b6a-b3bf-6661c2a8efae)
## createMovies
![imagen](https://github.com/Menchu02/Netflix_demo_springBoot/assets/94396032/11d71d07-9e5b-4873-8824-ee90d1a4c635)




