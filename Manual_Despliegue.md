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
Para configurar el acceso por email de google mediante firebase, es necesario seguir los siguientes pasos:
* Crear un nuevo proyecto en la página web de Firebase con tu cuenta de google.
* En la pestaña **Authentication**, en el apartado **Sign-in method**, habilitar la autenticación con google.
* Presiona el icono del engranaje y dirígete a la pestaña **Configuración del proyecto**.
* En la parte de abajo, encontrarás el apartado **Tus apps**, debes presionar el icono con el símbolo **</>**.
* A continuación, te pedirá que introduzcas el nombre de la app. Tras introducirlo, aparecerá un trozo de código que 
debes sustituir por el que ya existe en "/shikoba/src/environment/environment.ts"

Tras instalar las dependencias, podrás desplegar un servidor local de pruebas con el siguiente comando:
```
ng serve --open

