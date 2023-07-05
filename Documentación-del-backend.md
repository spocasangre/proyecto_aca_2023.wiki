### Introducción.

El componente del lado del servidor comprende una API REST implementada con el framework Spring Boot en la versión 2.7.0, aprovechando Java en su versión 17 y Maven como herramienta de gestión de dependencias. Para garantizar la autenticación y autorización, se emplea JWT como mecanismo, mientras que PostgreSQL se selecciona como el motor de base de datos relacional.

### Dependencias
* Internas (Propias de Spring Boot):
  * Web
  * JPA
  * Security
  * Validation
  * Lombok
  * PostgreSQL
  * Freemaker
  * Mailsender

* Externas:
  *jjwt
  *commons-i
  *firebase-admin
  *jts-core

### Arquitectura.

Utilizamos una arquitectura basada en MVC, pero con modificaciones ya que al se busca responder datos en formato JSON en lugar de vistas generadas con HTML. A continuación se presenta dicha arquitectura:

en src/main/java/nombre_paquete_principal:

* configs
* controllers
* image
* models
  * dtos
  * entities
* repositories
* services
  * firebase
  * geofence
  * impls
* utils
* utils
* Application.java

en src/main/resources:
* templates
* application.properties
* archivo.json

### Configuraciones
El framework utilizado viene con un mecanismo incorporado para la rápida y sencilla configuración de la aplicación, utilizando un archivo llamado application.properties. Se encuentra dentro de la carpeta src/main/resources. Además el framework proporciona varias propiedades (en formato clave=valor) que se pueden configurar en el archivo antes mencionado, alguna de las propiedades poseen valores por defecto. El framework también nos permite definir nuestras propias propiedades si es necesario.

En nuestro caso las configuraciones necesarias a realizar son las siguientes:

* spring.jpa.database = POSTGRESQL
* spring.datasource.url = *<url de conexión propia>*
* spring.datasource.url = *<url de conexión propia>*
* spring.datasource.url = *<url de conexión propia>*
* spring.datasource.url = *<url de conexión propia>*
* spring.datasource.url = *<url de conexión propia>*
* spring.datasource.url = *<url de conexión propia>*

