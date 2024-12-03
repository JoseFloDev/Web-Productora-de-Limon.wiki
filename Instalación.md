¿Cómo instalar el ambiente de desarrollo?
Pre-requisitos:

Instalar [Java 17](https://www.oracle.com/java/technologies/javase-downloads.html) o superior.
Instalar [Maven](https://maven.apache.org/download.cgi).
Instalar un IDE como [IntelliJ IDEA](https://www.jetbrains.com/idea/) o [Eclipse](https://www.eclipse.org/).
Clonar el repositorio del proyecto desde GitHub:
bash
Copiar código
git clone https://github.com/JoseFloDev/Web-Productora-de-Limon.git
Configuración del proyecto:

Abrir el proyecto en el IDE.
Verificar que Maven descargue las dependencias correctamente ejecutando:
bash
Copiar código
mvn clean install
Configurar las variables de entorno para el envío de correos electrónicos:
MAIL_HOST: Host del servidor de correo.
MAIL_PORT: Puerto SMTP.
MAIL_USERNAME: Usuario del correo electrónico.
MAIL_PASSWORD: Contraseña del correo electrónico.
Ejecución en desarrollo:

En el IDE, ejecutar la clase principal ubicada en src/main/java/.../Application.java.
Acceder a la aplicación en: http://localhost:8080.