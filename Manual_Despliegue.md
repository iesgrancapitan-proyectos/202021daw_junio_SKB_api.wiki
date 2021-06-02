## Manual de despliegue
Para desplegar la API se necesita un servidor web (por ejemplo **Apache**) y **Composer**. Para instalar las dependencias del proyecto se utiliza el siguiente comando desde el directorio raíz:
```
composer install
```
Para desplegar el frontend es necesario tener instalados **Node.js** y **Angular**. Se utiliza el siguiente comando desde el directorio raíz:
```
npm install
```
Y después, desde el directorio dist/proyectoShikoba:
```
http-server
```