### 1. Introducción.

El componente del lado del servidor comprende una API REST implementada con el framework Spring Boot en la versión 2.7.0, aprovechando Java en su versión 17 y Maven como herramienta de gestión de dependencias. Para garantizar la autenticación y autorización, se emplea JWT como mecanismo, mientras que PostgreSQL se selecciona como el motor de base de datos relacional. Además se usan servicios externos cómo lo son la api de google maps para la obtención de imágenes de mapas estáticos, y el envió de mensajes multiplataforma por medio de Firebase Cloud Messaging (FCM).

### 2. Dependencias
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

### 3. Arquitectura.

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

### 4. Configuraciones
El framework utilizado viene con un mecanismo incorporado para la rápida y sencilla configuración de la aplicación, utilizando un archivo llamado application.properties. Se encuentra dentro de la carpeta **src/main/resources**. Además el framework proporciona varias propiedades (en formato clave=valor) que se pueden configurar en el archivo antes mencionado, alguna de las propiedades poseen valores por defecto. El framework también nos permite definir nuestras propias propiedades si es necesario.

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

### 5. Deployment

Para ejecutarla de manera local se tiene cómo prerrequisito tener instalado el SDK de JAVA 17 y tener el directorio bin añadido al PATH en las variables de entorno, además de tener acceso a internet para comunicarse con los servicios de MAPS API y FCM, aparte de tener un servidor de base de datos de Postgre levantado. Cumpliendo lo anterior, para ejecutarlo cómo un JAR independiente, basta con compilar la aplicación mediante los siguientes comandos:
```bash
mvn clean
```
y luego:
```bash
mvn package
```

lo anterior generará un archivo .jar en la carpeta **TARGET**, por último en la terminal ejecutamos el siguiente comando:
```bash
java -jar <your_app_name>-<your_app_version>.jar
```

completado los pasos anteriores, podremos acceder a nuestra API REST mediante un cliente http cómo Insomnia API Client o con Postman.

### 6. Rutas
http://api-app-ellas.us-east-1.elasticbeanstalk.com

**Autenticación:** *http://api-app-ellas.us-east-1.elasticbeanstalk.com/api/auth*

Método | Ruta | Descripción | Parámetros 
------------ | ------------- | ------------ | -------------
POST | http://api-app-ellas.us-east-1.elasticbeanstalk.com/api/auth/signup | Registrar nuevo usuario | **nombre**(string, required, unique)  **telefono**(number, required, unique) **correo**(string, required, unique)  **password**(string) **id_rol**(number, required) 
POST | http://api-app-ellas.us-east-1.elasticbeanstalk.com/api/auth/login | Iniciar Sesión | **email**(string, required) **password** **fToken**(string)
POST | http://api-app-ellas.us-east-1.elasticbeanstalk.com/api/auth/send_code | Enviar código de verificación | **email**(string, required)
POST | http://api-app-ellas.us-east-1.elasticbeanstalk.com/api/auth/verify_code | Verificar código recibído | **email**(string, required) **code**(string, required)
POST | http://api-app-ellas.us-east-1.elasticbeanstalk.com/api/auth/change_password | Cambiar contraseña | **codigo**(string, required) **password**
(string, required)

Requieren token bearer asignado en el login con vigencia de 1 día:

**Usuarios:** *http://api-app-ellas.us-east-1.elasticbeanstalk.com/api/user*

Método | Ruta | Rol Requerido | Descripción | Parámetros 
------------ | ------------- | ------------ | ------------- | -------------
GET | http://api-app-ellas.us-east-1.elasticbeanstalk.com/api/user | admin | Obtiene todos los usuarios con su información |  n/a
DELETE | http://api-app-ellas.us-east-1.elasticbeanstalk.com/api/user/delete_user/:_id | admin o usuario | Elimina usuario | Id de usuario

**Contactos:** *http://api-app-ellas.us-east-1.elasticbeanstalk.com/api/contact*

Método | Ruta | Rol Requerido | Descripción | Parámetros 
------------ | ------------- | ------------ | ------------- | -------------
POST | http://api-app-ellas.us-east-1.elasticbeanstalk.com/api/contact | usuario | Crea un nuevo contacto | **name**(string, required)  **number**(number, required) **id_user**(number, required)  **email**(string, required)
GET | http://api-app-ellas.us-east-1.elasticbeanstalk.com/api/contact/:_id | usuario | Obtiene todos los contactos pertenecientes al usuario |  Id de usuario
DELETE | http://api-app-ellas.us-east-1.elasticbeanstalk.com/api/contact/:_id | usuario | Elimina contacto por id | Id de usuario a eliminar

**Blogs:** *http://api-app-ellas.us-east-1.elasticbeanstalk.com/api/blogs*

Método | Ruta | Rol Requerido | Descripción | Parámetros 
------------ | ------------- | ------------ | ------------- | -------------
GET | http://api-app-ellas.us-east-1.elasticbeanstalk.com/api/blogs | admin o usuario | Obtener todos los blogs | n/a
GET | http://api-app-ellas.us-east-1.elasticbeanstalk.com/api/blogs/detail/:_id | admin o usuario | Obtener información detallada de un blog | id del blog
GET | http://api-app-ellas.us-east-1.elasticbeanstalk.com/api/blogs/imagenes | admin o usuario | Obtiene todas las imagenes de los blogs | id_imagen
POST | http://api-app-ellas.us-east-1.elasticbeanstalk.com/api/blogs | admin o usuario | Crea un nuevo blog | **title**(string, required)  **subtitle**(string) **description**(string)  **image**(string) **id_user**(number, required)

**Advisory:** *http://api-app-ellas.us-east-1.elasticbeanstalk.com/api/advisory*

Método | Ruta | Rol Requerido | Descripción | Parámetros 
------------ | ------------- | ------------ | ------------- | -------------
GET | http://api-app-ellas.us-east-1.elasticbeanstalk.com/api/advisory/:_id | admin o usuario | Obtener asesores por tipo | id del tipo
GET | http://api-app-ellas.us-east-1.elasticbeanstalk.com/api/advisory/detail/:_id | admin o usuario | Obtener información detallada de asesor | id del asesor
POST | http://api-app-ellas.us-east-1.elasticbeanstalk.com/api/advisory | admin | Crea un nuevo asesor | **type**(number, required)  **fullname**(string, required) **number**(snumber, required)  **image**(string)
DELETE | http://api-app-ellas.us-east-1.elasticbeanstalk.com/api/advisory/delete_advisor/:_id | admin | Eliminar un asesor | id del asesor

**Locations:** *http://api-app-ellas.us-east-1.elasticbeanstalk.com/api/location*

Método | Ruta | Rol Requerido | Descripción | Parámetros 
------------ | ------------- | ------------ | ------------- | -------------
GET | http://api-app-ellas.us-east-1.elasticbeanstalk.com/api/location | admin | Obtener todas las ubicaciones | n/a
GET | http://api-app-ellas.us-east-1.elasticbeanstalk.com/api/location/detail/:_id | admin o usuario | Obtener información detallada de ubicación | id de la ubicación
GET | http://api-app-ellas.us-east-1.elasticbeanstalk.com/api/location/detail/maps_id/:_id | admin o usuario | Obtener información detallada de ubicación por su mapa | id del mapa
POST | http://api-app-ellas.us-east-1.elasticbeanstalk.com/api/location | admin o usuario | Crea un nueva ubicación | **id_user**(number, required)  **type**(number, required) **latitude**(snumber, required)  **longitude**(number, required)
PUT | http://api-app-ellas.us-east-1.elasticbeanstalk.com/api/location | admin | Agrega ubicaciones a un mapa | Array of object: **[** **idLocation**(number, required)  **mapId**(number, required) **]**
PUT | http://api-app-ellas.us-east-1.elasticbeanstalk.com/api/location/update | usuario | Modifica ubicación | **idLocation**(number, required)  **title**(string, required) **description**(string)

**Geozones:** *http://api-app-ellas.us-east-1.elasticbeanstalk.com/api/geozone*

Método | Ruta | Rol Requerido | Descripción | Parámetros 
------------ | ------------- | ------------ | ------------- | -------------
GET | http://api-app-ellas.us-east-1.elasticbeanstalk.com/api/geozone | admin o usuario | Obtener todas las geozonas | n/a
GET | http://api-app-ellas.us-east-1.elasticbeanstalk.com/api/geozone/activate/:_id | admin | Activa una geozona existente | id de geozona
GET | http://api-app-ellas.us-east-1.elasticbeanstalk.com/api/geozone/deactivate/:_id | admin | Desactiva una geozona existente | id de geozona
POST | http://api-app-ellas.us-east-1.elasticbeanstalk.com/api/geozone/checkpoint | admin o usuario | Verificar si una coordenada geográfica se encuentra adentro de una geozona (polígono de coordenadas geográficas) | **latitude**(number, required) **longitude**(number, required)
POST | http://api-app-ellas.us-east-1.elasticbeanstalk.com/api/geozone | admin | Crea una nueva geozona | **name**(string, required) **desc**(string, required)

**Coordinates:** *http://api-app-ellas.us-east-1.elasticbeanstalk.com/api/coordinates*

Método | Ruta | Rol Requerido | Descripción | Parámetros 
------------ | ------------- | ------------ | ------------- | -------------
POST | http://api-app-ellas.us-east-1.elasticbeanstalk.com/api/coordinates | admin | Agrega coordinadas a una geozona existente | **idGeo**(number, required) Array of object: **[** **latitude**(number, required) **longitude**(number, required) **]**
