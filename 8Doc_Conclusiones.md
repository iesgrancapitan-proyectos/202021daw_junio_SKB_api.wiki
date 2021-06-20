### 8.1.- Grado de consecución de objetivos
El grado de consecución de los objetivos propuestos en un principio ha sido el siguiente:

* **Diseñar una aplicación web para que el profesorado pueda llevar el control de los partes y las cotutorías.** Totalmente terminado.

* **Diseñar una API que permita a esta aplicación web comunicarse con la base de datos de Shikoba.** Totalmente terminado.

* **Modificar la base de datos de Shikoba, ya existente, para poder incluir las nuevas funcionalidades.** Totalmente terminado.

* **La aplicación web debe ser progresiva, es decir, que se pueda instalar en dispositivos móviles como si se tratara de una aplicación nativa, 
independientemente de la plataforma.** Parcialmente realizado. Se ha conseguido crear y probar la aplicación progresiva en modo local, pero no implantarla en el entorno de pruebas de los servidores del centro, ya que necesitaríamos de un certificado HTTPs válido.

* **La autenticación en la aplicación web se debe poder hacer mediante los servicios de Google y los correos corporativos del centro.** Totalmente terminado.

* **Puesta en funcionamiento, tanto de la API como de la aplicación, en una máquina virtual proporcionada por el centro.** Parcialmente realizado. La API está funcionando en el entorno de pruebas de los servidores del centro. La aplicación web, sin embargo, no ha sido posible implementarla correctamente, porque se necesitaría un certificado HTTPs válido para que todo funcionara correctamente.

### 8.2.- Problemas encontrados
_Descripción de los principales problemas encontrados, las soluciones propuestas y la solución adoptada, justifcando su elección._

### 8.3.- Futuras mejoras
Algunas de las posibles futuras mejoras que se podrían añadir al proyecto serían:
* Que la API pudiera servir para acceder a los datos del resto de plataformas del centro, como son la intranet y Séneca.
* 