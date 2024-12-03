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

* Configurar las variables de entorno para el envío de correos electrónicos en el archivo email.properties:

   `spring.mail.username= Correo electrónico que usaras para enviar los correos electrónicos.`

   `spring.mail.password= Contraseña del correo electrónico antes especificado.`

    Si deseas cambiar a un servicio de correos que no sea Gmail tendrás que modificar también los siguientes campos:

    `spring.mail.host= El Host de tu servicio de correo electrónico`

    `spring.mail.port= El Puerto de tu servicio de correo electrónico`

    (Puede que, dependiendo de tu servicio, tengas que realizar algunos otros cambios en `email.properties`, pero ya se describieron las generalidades para hacer modificaciones en el servicio de envío de mensajes a través de correo electrónico.)


### Ejecución en desarrollo:
* En el IDE, ejecutar el proyecto spring con: `spring-boot:run`
* Acceder a la aplicación en: http://localhost:8080.


## ¿Cómo ejecutar pruebas manualmente?

### Usando IntelliJ IDEA Ultimate:
* Abre IntelliJ y navega hasta el archivo de prueba unitaria `EmailServiceTest`.
* Haz clic derecho sobre el archivo y selecciona la opción Run `EmailServiceTest`.
* IntelliJ ejecutará las pruebas y mostrará un informe indicando si las pruebas pasaron o fallaron.

### Usando GitHub Actions:
* En el repositorio de GitHub, ve a la pestaña Actions.
* Revisa el flujo de trabajo `Prueba unitarias maven.yml`. 
* Puedes ver los resultados de las pruebas, si se pasaron o fallaron, en el registro correspondiente.