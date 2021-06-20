# Manual de Despliegue
### API
Para el despliegue de la API hay que seguir los siguientes pasos:
* Se necesita instalar **Apache**, **PHP**, **Composer** y **MySQL** (con la base de datos de Shikoba).
* Apache tiene que tener activados el módulo **mod_rewrite** y los archivos **.htaccess**.
* Para desplegar las tablas de la base de datos se utiliza el archivo **convivencia2.sql**.
* Para instalar todas las dependencias del proyecto se utiliza el siguiente comando desde el directorio raíz de la API:
```
composer install
```

### Aplicación web (frontend)
Para desplegar la aplicación web es necesario seguir los siguientes pasos:
* Tener instalados **Node.js**, **npm** y **Angular**.
* Utilizar el siguiente comando desde el directorio raíz (/shikoba/):
```
npm install
```
Tras instalar las dependencias, podrás desplegar un servidor local de pruebas con el siguiente comando:
```
ng serve --open