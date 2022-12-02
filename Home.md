# Portfolio Personal (Back End)
Esta es la wiki de la parte de backend del proyecto integrador de Argentina Programa, para ver la wiki del frontend dirígete al siguiente enlace https://github.com/carlosc86/portfolio-FrontEnd/wiki .

## Objetivos
Como se dijo en la wiki del frontend, el objetivo es crear un portfolio personal utilizando lo aprendido durante el cursado.
El objetivo del backend es almacenar y gestionar de manera correcta los datos que se mostrarán el el front end.

## Gestión de tiempo y metodologías ágiles
El proyecto se ha gestionado con Projects de github, si bien no es el mejor gestor para metodologías ágiles, permite que este integrado al repositorio, lo que ahorra tiempo a la hora de planificar las tareas.

Como fue gestionado el tiempo, tanto para el frontend como para el backend, puede verse en el siguiente enlace https://github.com/users/carlosc86/projects/4

## Diagrama Clases
El diagrama fue creado con Dia, contiene todas las clases de entidad utilizadas y sus relaciones.
![diagrama_clases_portfolio](https://user-images.githubusercontent.com/94870800/169668208-0e474ca2-b959-4703-9b4d-36e4fb67de69.png)


## Tecnologías utilizadas en el backend
Para el backend se utilizó Srping como framework, que incluye a JAVA como lenguaje de programacion y componentes como Spring JPA, Spring Web. Se utilizó lombok para la generación de codigo e Hibernate (ambos incluidos con Springboot). También se incluyó Spring Security para el manejo de la seguridad en el servidor y la librería Auth0 para manejar Jason Web Tokens (JWT). Para el manejo de la base de datos se utilizo MySQL con herramientas como workbench y phpmyadmin. 

El servicio se alojó en la plataforma railway (Heroku no permite mas free accounts) y para la base de datos se utilizó Clever-Cloud.

## Caracteristicas del backend
* Los endpoints permiten realizar las operaciones CRUD sobre cada elemento del portfolio (estudios, habilidades, experiencias laborales, proyectos, medios de contacto, secciones) así como también autenticar al usuario y modificarlo.
* La mayoria de los endpoints son accesibles solo con token de seguridad (jwt).
* Los datos son validados al cargarse o modificarse nuevamente en el backend.
* El token de seguridad expira al cabo de una hora.

## Documentacion de la Base de datos.
Si bien dentro del repositorio se encuentran el diagrama DER y el modelo logico de la base de datos, se adjunta una imagen del modelo logico de la base de datos realizado con el software workbench de MySQL
![modelo_logico](https://user-images.githubusercontent.com/94870800/170394824-43821601-115c-42c5-9877-e06cf2ab89aa.png)

## Documentacion de la API
Para la documentacion de API se utilizó Postman, para consultar la documentación puede visitar el siguiente enlace:
https://documenter.getpostman.com/view/21064623/Uyxoi4MM