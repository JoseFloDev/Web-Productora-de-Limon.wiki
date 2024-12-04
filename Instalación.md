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

* Configura las variables de entorno para el envío de correos electrónicos en el archivo `email.properties`. Para más detalles sobre la configuración, puedes visitar la sección de [Configuración](https://github.com/JoseFloDev/Web-Productora-de-Limon/wiki/Configuraci%C3%B3n) en la wiki del proyecto.

## ¿Cómo ejecutar pruebas manualmente?

### Usando IntelliJ IDEA Ultimate:
* Abre IntelliJ y navega hasta el archivo de prueba unitaria `EmailServiceTest`.
* Haz clic derecho sobre el archivo y selecciona la opción Run `EmailServiceTest`.

<img src="https://github.com/user-attachments/assets/d3cbfe46-382e-43a7-ab53-c81b66d932a5" alt="Arquitectura del sistema" width="600">

* IntelliJ ejecutará las pruebas y mostrará un informe indicando si las pruebas pasaron o fallaron.

<img src="https://github.com/user-attachments/assets/23b535b7-15d1-4e0d-a59d-5016454e5116" alt="Arquitectura del sistema" width="600">

### Usando GitHub Actions:
* En el repositorio de GitHub, ve a la pestaña Actions.
* Revisa el flujo de trabajo `Prueba unitarias maven.yml`. 
* Puedes ver los resultados de las pruebas, si se pasaron o fallaron, en el registro correspondiente.
<img src="https://github.com/user-attachments/assets/ba355b97-abcf-4a59-9592-6cb138abe38c" alt="Arquitectura del sistema" width="600">

## ¿Cómo implementar la solución en producción en un ambiente local?

* Ingresa a la siguiente ruta en tu carpeta:
`Web-Productora-Limon\Web-Limonera-Flores\src\main\java\org\example\weblimoneraflores`.
* Seleccionas el archivo `WebLimoneraFloresApplication.java`, haz clic derecho sobre él y elige la opción Run.

<img src="https://github.com/user-attachments/assets/f0756327-cdce-411c-83a7-11e1b9b61bce" alt="Arquitectura del sistema" width="600">

* Abre tu navegador web y accede a la aplicación en: http://localhost:8080 para comprobar que todo esté funcionando correctamente.
* Alternativamente, en tu IDE, puedes ejecutar el proyecto Spring Boot utilizando el siguiente comando: `spring-boot:run`


