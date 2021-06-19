## Implantación
Para la implantación del proyecto en un entorno de pruebas hemos utilizado dos **servidores virtuales** proporcionados por el centro, uno para hospedar la API y otro para la aplicación web Angular, ambos con Ubuntu Server 18.04 LTS.

### Servidor para la API
En este servidor ha sido necesario instalar Apache, PHP, MySQL y Composer. Posteriormente, subimos los archivos e instalamos las dependencias con **Composer** (generar la carpeta **vendor**) mediante el comando **composer install** en el directorio raíz.

### Servidor para la aplicación web
En el servidor para Angular instalamos Node.js y Angular. Para instalar todas las dependencias del proyecto utilizamos el comando **npm install**, posteriormente lanzamos el servidor web integrado con Angular mediante el comando **http-server** en el directorio **dist/proyectoShikoba**.