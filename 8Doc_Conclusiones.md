### 8.1.- Grado de consecución de objetivos
El grado de consecución de los objetivos propuestos en un principio ha sido el siguiente:

* **Diseñar una aplicación web para que el profesorado pueda llevar el control de los partes y las cotutorías.** Parcialmente realizado. La gestión de cotutorías funciona perfectamente, pero como la gestión de los partes es algo que ya se utiliza en la base de datos, necesitaríamos hacer uso de la base de datos oficial del instituto.

* **Diseñar una API que permita a esta aplicación web comunicarse con la base de datos de Shikoba.** Totalmente terminado.

* **Modificar la base de datos de Shikoba, ya existente, para poder incluir las nuevas funcionalidades.** Totalmente terminado.

* **La aplicación web debe ser progresiva, es decir, que se pueda instalar en dispositivos móviles como si se tratara de una aplicación nativa, 
independientemente de la plataforma.** Parcialmente realizado. Se ha conseguido crear y probar la aplicación progresiva en modo local, pero no implantarla en el entorno de pruebas de los servidores del centro, ya que necesitaríamos de un certificado HTTPS válido.

* **La autenticación en la aplicación web se debe poder hacer mediante los servicios de Google y los correos corporativos del centro.** Totalmente terminado.

* **Puesta en funcionamiento, tanto de la API como de la aplicación, en una máquina virtual proporcionada por el centro.** Parcialmente realizado. La API está funcionando en el entorno de pruebas de los servidores del centro. La aplicación web, sin embargo, no ha sido posible implementarla correctamente, porque se necesitaría un certificado HTTPS válido para que todo funcionara correctamente.

### 8.2.- Problemas encontrados
No hemos podido implementar la aplicación en el servidor de pruebas del centro. Para que funcione la aplicación progresiva, el servidor necesita tener un certificado HTTPS válido. Encontramos una herramienta para generar certificados HTTPS gratuitos ([Certbot](https://certbot.eff.org/)), pero para generarlo es requisito indispensable que el servidor tenga acceso exterior por el puerto 80 y nuestro servidor tiene otro distinto.


### 8.3.- Futuras mejoras
Algunas de las posibles futuras mejoras que se podrían añadir al proyecto son:
* Que la API pueda servir para acceder a los datos del resto de plataformas del centro, como la Intranet y Séneca.
* Incluir el resto de funciones de Shikoba.
* Mejorar el diseño de la interfaz para aumentar su adaptabilidad.