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

![imagen](https://github.com/Menchu02/Netflix_demo_springBoot/assets/94396032/d8951b79-0b5a-4b7a-9588-877cd05d6b5d)


