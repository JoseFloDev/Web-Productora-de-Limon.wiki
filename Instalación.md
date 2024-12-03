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

* Configura las variables de entorno para el envío de correos electrónicos en el archivo `email.properties`. Para más detalles sobre la configuración, puedes visitar la sección de [[configuración](https://github.com/JoseFloDev/Web-Productora-de-Limon/wiki/Configuraci%C3%B3n)](https://github.com/JoseFloDev/Web-Productora-de-Limon/wiki/Configuraci%C3%B3n) en la wiki del proyecto.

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