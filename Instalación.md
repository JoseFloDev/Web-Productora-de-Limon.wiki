¿Cómo instalar el ambiente de desarrollo?
Pre-requisitos:

Instalar [Java 17](https://www.oracle.com/java/technologies/javase-downloads.html) o superior.
Instalar [Maven](https://maven.apache.org/download.cgi).
Instalar un IDE como [IntelliJ IDEA](https://www.jetbrains.com/idea/) o [Eclipse](https://www.eclipse.org/).
Clonar el repositorio del proyecto desde GitHub

Configuración del proyecto:

Abrir el proyecto en el IDE.
Verificar que Maven descargue las dependencias correctamente.

Configurar las variables de entorno para el envío de correos electrónicos:
MAIL_HOST: Host del servidor de correo.
MAIL_PORT: Puerto SMTP.
MAIL_USERNAME: Usuario del correo electrónico.
MAIL_PASSWORD: Contraseña del correo electrónico.
(Si se desea seguir utilizando Gmail, solo necesita cambiar el usuario por su correo electrónico y la contraseña.)

Ejecución en desarrollo:
En el IDE, ejecutar el proyecto springo con:
`spring-boot:run`

Acceder a la aplicación en: http://localhost:8080.