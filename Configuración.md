## Configuración del proyecto usando Gmail:
* Abrir el proyecto en el IDE.
* Verificar que Maven descargue las dependencias correctamente.
  `mvn clean install`

* Configurar las variables de entorno para el envío de correos electrónicos en el archivo email.properties:

   `spring.mail.username= Correo electrónico que usaras para enviar los correos electrónicos.`

   `spring.mail.password= Contraseña del correo electrónico antes especificado.`

## Configuración del proyecto usando otro servicio de correo electronico:
Si deseas cambiar a un servicio de correos que no sea Gmail tendrás que modificar también los siguientes campos:

`spring.mail.host= El Host de tu servicio de correo electrónico`

`spring.mail.port= El Puerto de tu servicio de correo electrónico`

(Puede que, dependiendo de tu servicio, tengas que realizar algunos otros cambios en `email.properties`, pero ya se describieron las generalidades para hacer modificaciones en el servicio de envío de mensajes a través de correo electrónico.)

## Configuración del Controller para el envío y recepción de mensajes
* Abre el archivo `FormularioController.java` que se encuentra en el paquete `controllers`
* Modifica los String, `destinatario `y `remitente`
  
  `String destinatario = "Tu correo que recibirá los mensajes";`

  `String remitente = "Tu correo que enviara los mensajes, el cual especificaste sus credenciales en el archivo `email.properties"`;`

  <img src="https://github.com/user-attachments/assets/06e47c90-f835-45b6-9829-7b4dcf5fa972" alt="Arquitectura del sistema" width="600">