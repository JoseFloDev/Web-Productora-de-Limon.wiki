## ¿Cómo instalar el ambiente de desarrollo?

### Pre-requisitos:
* Instalar Java 17 o superior.
* Instalar Maven.
* Instalar un IDE como IntelliJ IDEA o Eclipse.
* Clonar el repositorio del proyecto desde GitHub:
  `git clone https://github.com/JoseFloDev/Web-Productora-de-Limon.git`

### Configuración del proyecto:
* Abrir el proyecto en el IDE.
* Verificar que Maven descargue las dependencias correctamente.
  `mvn clean install`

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