### Introducción.

El componente del lado del servidor comprende una API REST implementada con el framework Spring Boot en la versión 2.7.0, aprovechando Java en su versión 17 y Maven como herramienta de gestión de dependencias. Para garantizar la autenticación y autorización, se emplea JWT como mecanismo, mientras que PostgreSQL se selecciona como el motor de base de datos relacional. Además se usan servicios externos cómo lo son la api de google maps para la obtención de imágenes de mapas estáticos, y el envió de mensajes multiplataforma por medio de Firebase Cloud Messaging (FCM).

### Dependencias
* Internas (Propias de Spring Boot, agregadas desde el initializr):
  * Web
  * JPA
  * Security
  * Validation
  * Lombok
  * PostgreSQL
  * Freemaker
  * Mailsender

* Externas:
  * jjwt
  * commons-i
  * firebase-admin
  * jts-core

### Arquitectura.

Utilizamos una arquitectura basada en MVC, pero con modificaciones ya que se busca responder datos en formato JSON en lugar de vistas generadas con HTML. A continuación se presenta dicha arquitectura:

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
* archivo_configuración_firebase.json

### Configuraciones
El framework utilizado viene con un mecanismo incorporado para la rápida y sencilla configuración de la aplicación, utilizando un archivo llamado application.properties. Se encuentra dentro de la carpeta src/main/resources. Además el framework proporciona varias propiedades (en formato clave=valor) que se pueden configurar en el archivo antes mencionado, alguna de las propiedades poseen valores por defecto. El framework también nos permite definir nuestras propias propiedades si es necesario.

En nuestro caso las configuraciones necesarias a realizar son las siguientes:

* spring.jpa.database = POSTGRESQL
* spring.datasource.url = *<String: url de conexión propia>*
* spring.datasource.username = *<String: nombre de usuario de la base de datos>*
* spring.datasource.password = *<String: contraseña para el usuario de la base de datos ingresado anteriormente>*
* spring.jpa.hibernate.ddl-auto= *<CREATE si es primera ocasión que se ejecuta y el esquema en la base no está creado ó NONE en caso contrario>*
* latmobile.app.jwtSecret= *<String de carácter secreto con el que se encriptara el JWT>*
* latmobile.app.jwtExpirationMs= *<Numero entero en milisegundos, el cuál definirá la duración de validez de los JWT tokens creados>*
* ruta-imagenes=/uploads/
* spring.jpa.properties.hibernate.globally_quoted_identifiers= true
* app.firebase-configuration- *<String: nombre del archivo .json que contiene la configuración de firebase, ubicado en src/main/resources>*
* app.firebase.google.maps.key= *<String: key de la api de google maps>*

### Rutas
http://api-app-ellas.us-east-1.elasticbeanstalk.com

### **Autenticación:** *http://api-app-ellas.us-east-1.elasticbeanstalk.com/api/auth*

Método | Ruta | Descripción | Parámetros 
------------ | -------------|------------ | -------------
POST | http://api-app-ellas.us-east-1.elasticbeanstalk.com/api/auth/signup | Registrar nuevo usuario | **nombre**(string, required, unique) **telefono**(number, required, unique) **correo**(string, required, unique)  **password**(string) **id_rol**(number, required) 
POST | http://api-app-ellas.us-east-1.elasticbeanstalk.com/api/auth/login | Iniciar Sesión | **email**(string, required) **password** **fToken**(string)
