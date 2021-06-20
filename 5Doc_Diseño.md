## 5.1. Diseño general
La solución propuesta es desarrollar una API robusta con **Slim** que sea capaz de gestionar las rutas de acceso a la información a la que podrá acceder una aplicación web creada con **Angular**, la cual incluirá las funcionalidades de gestión de partes y de cotutorías, será una Aplicación Web Progresiva y permitirá la autenticación mediante las cuentas de correo corporativas del centro.

## 5.2. Diseño detallado
### Instalación del proyecto base

Para la instalación del proyecto base utilizamos un **servidor de pruebas** con Ubuntu Server 18.04. Instalamos un servidor web Apache, una base de datos MySQL, PHP, phpMyAdmin y Composer, todos en sus versiones más recientes.

El proyecto base se encuentra en [este repositorio de GitHub](https://github.com/juanbu97/Shikoba_4.0), del que lo descargamos.

Lo primero que hacemos es crear una nueva base de datos en MySQL, llamada **convivencia2**. A partir del script que descargamos del repositorio, desplegamos todo su contenido en MySQL.

Posteriormente cargamos también el backend para probarlo, hecho en Symfony, con el que actualmente se pueden crear noticias y publicarlas. Lo instalamos con composer, con el comando **composer install**, para que descargue todas las dependencias. Luego lo lanzamos con el comando **php bin/console server:run.

### Creación de nuevas tablas en la base de datos

Para introducir las nuevas funcionalidades a la aplicación se crean las siguientes **tablas** en la base de datos:
- Tabla **cotutorias**, para relacionar a los alumnos cotutelados con sus profesores cotutores.
- Tabla **alumno_cotutoria**, para almacenar el seguimiento que los profesores hagan sobre cada alumno. Esta tabla incluye además dos **marcas temporales** para tener un mayor control sobre los registros, created_at (fecha y hora en la que se crea el registro) y updated_at (fecha y hora en la que se actualizó el registro por última vez)
- Tabla **materias**, para guardar la lista de materias que se utilizan al realizar el seguimiento de los alumnos.
- Tabla **actitud**, para guardar los diferentes valores que podría tomar.
- Tabla **comportamiento**, para guardar los diferentes valores que podría tomar.

### Instalación de Slim y creación de la API

Para crear la nueva API, generamos un nuevo proyecto con **Composer**. Para ello, empezamos instalando **Slim** siguiendo los pasos de este tutorial. Slim es un framework de PHP que permite crear APIs de forma rápida y sencilla. También, desde Slim utilizaremos **Eloquent**, el ORM que incluye Laravel, para manejar de forma fácil y sencilla los procesos correspondientes al manejo de la base de datos.

Es necesario que Apache tenga activado el módulo **mod_rewrite** y los **archivos .htaccess** para que todo funcione correctamente. También debe tener activado el módulo **mod_ssl** y activar el HTTPS en el servidor web para que la aplicación Angular funcione correctamente y se pueda crear la aplicación web progresiva (PWA).

Creamos los **Domain** (equivalentes a entidades en Symfony) para Alumno, Cotutoria, CotutoriaAlumno, Materia y Profesor. Cada uno de ellos con su Data, su Repository y su Service.

La clase **Data** es la que contiene el nombre de la tabla a la que pertenece el Dominio y sus relaciones con el resto de dominios.

La clase **Repository** es la que contiene la relación de consultas que pueden hacerse a la tabla. Las consultas de lectura estarían en una clase de tipo Reader y las de escritura dentro de una Creator.

La clase **Service** es la que contiene los métodos a los que se podrá acceder desde el Action que contenga la ruta. Al igual que el Repository, puede ser de tipo Reader o Creator.

Finalmente, para cada ruta hay que crear un **Action**, que es el encargado de dar respuesta a la solicitud relacionada con la ruta y de devolver el resultado que corresponda.

### Desarrollo de la aplicación web

Para el desarrollo de la aplicación web utilizamos el framework de JavaScript **Angular**. Este framework está creado por Google y está destinado a facilitar la creación de aplicaciones de una sola página. Para el desarrollo se utiliza el lenguaje TypeScript. Una de sus grandes ventajas son los **componentes web**, porciones de código que es posible reutilizar en otros proyectos de Angular, lo que permite un desarrollo mucho más rápido.

La aplicación está dividida en cuatro componentes y en dos servicios:
- Componente xyz ("/home"): Es el componente base y el primero que verá el usuario al acceder a la aplicación. En él se encuentra el login.
- Componente index ("/index"): Es el componente encargado de la creación de Indicaciones, este componente muestra al usuario los alumnos a los que se les ha asignado un cotutor. Al seleccionar uno de ellos, aparecerá un formulario para enviar una indicación sobre ese estudiante a la base de datos.
- Componente cotutorias ("/cotutorias"): Es el componente encargado de la visualización de las indicaciones creadas por el resto de profesores sobre los alumnos que tienen al usuario asignado como su cotutor. Este componente muestra al usuario los alumnos de los que es cotutor. Al seleccionar uno de ellos, se mostrarán todas las indicaciones sobre ese alumno ordenadas por semana y por día de la semana.
- Componente partes ("/partes"): Es el componente encargado de la creación de Partes, este componente muestra al usuario todos los alumnos disponibles. Al seleccionar uno de ellos, aparecerá un formulario para enviar un parte sobre ese estudiante a la base de datos.
- Servicio api: Este servicio se encarga de almacenar las funciones relacionadas con la api para que el resto de componentes tengan acceso a ellas.
-Servicio auth: Este servicio se encarga de gestionar tanto las funciones del login como del logout de la aplicacion para que el resto de componentes tengan acceso a ellas.

### Desarrollo de una Aplicación Web Progresiva (PWA)

Para el desarrollo de la aplicación web progresiva (o PWA) seguimos los siguientes pasos:
- Lo primero que hacemos es activar el módulo **PWA** (@angular/pwa), imprescindible para crear la aplicación.
- Después, instalamos **firebase-tools**, un paquete de herramientas que nos permite que la aplicación interactúe con los servicios de Firebase.
- Elegimos la cuenta de Google con la que está asociada el proyecto de Firebase.
- Iniciamos sesión en Firebase y lo iniciamos.
- Seleccionamos las características de Firebase que queremos instalar en el proyecto. En este caso solamente queremos el Hosting.
- Elegimos el directorio donde se encuentran los archivos públicos de la aplicación.
- Le decimos que la aplicación es de una sola página para que redirija todas las urls al index.
- Reconstruimos el proyecto para aplicar los cambios.
- Nos tenemos que asegurar de que la ruta del directorio público que hemos definido está configurado correctamente en el archivo **firebase.json**.
- Por último, lanzamos el siguiente comando para realizar la implementación en el proyecto.
- Al ejecutarla desde el navegador del móvil, nos aparecerá una notificación para sugerirnos si queremos añadir la aplicación a la pantalla de inicio. Aceptamos y ya tenemos la aplicación web funcionando como PWA.