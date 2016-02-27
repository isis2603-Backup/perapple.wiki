# Tabla de contenidos
-  [Introducción](#introducción)
-  [API](#api-de-la-aplicación-misvacaciones)
  - [Entidad Viajero](#entidad-viajero)
  - [Entidad Itinerario](#entidad-itinerario)
  - [Entidad Ciudad](#entidad-ciudad)
  - [Entidad Sitio de Interes](#entidad-sitiodeinteres)
  - [Entidad Evento](#entidad-evento)
  - [Entidad Hotel](#entidad-hotel)

# API Rest
## Introducción
La comunicación entre cliente y servidor se realiza intercambiando objetos JSON. Para cada entidad se hace un mapeo a JSON, donde cada uno de sus atributos se transforma en una propiedad de un objeto JSON. Todos los servicios se generan en la URL /misvacaciones.api/api/. Por defecto, todas las entidades tienen un atributo `id`, con el cual se identifica cada registro:

```javascript
{
    id: '',
    attribute_1: '',
    attribute_2: '',
    ...
    attribute_n: ''
}
```

Cuando se transmite información sobre un registro específico, se realiza enviando un objeto con la estructura mencionada en la sección anterior. La única excepción se presenta al solicitar al servidor una lista de los registros en la base de datos, que incluye información adicional para manejar paginación de lado del servidor en el header `X-Total-Count` y los registros se envían en el cuerpo del mensaje como un arreglo.

La respuesta del servidor al solicitar una colección presenta el siguiente formato:

```javascript
[{}, {}, {}, {}, {}, {}]
```

## API de la aplicación MisVacaciones
### Entidad Viajero
#### Estructura de objeto Viajero
```javascript
{
    id: '' /*Tipo Long*/, 
    nombre: '' /*Tipo String*/,
    correo: '' /*Tipo String*/,
    contrasena: '' /*Tipo String*/,
    foto: '' /*Tipo String*/
}
```
#### Servicios
Método|URI|Acción|Parámetros|Cuerpo|Retorno
|:--:|:--:|:--:|:--:|:--:|:--:|
|**GET** | /viajeros | Lista los registros de Viajero (READ)| **@QueryParam page**: página a consultar **@QueryParam maxRecords**: cantidad de registros a consultar*Si se omite alguno de estos parámetros se obtiene todos los registros en la base de datos*| | |
|**GET** | /viajeros/*:viajeroid* | Obtener los atributos de una instancia de Viajero(READ) | **@PathParam viajerosid**: Identificador del registro| |Atributos de la instancia de Viajero|
|**POST**|/viajeros|Crear una nueva instancia de la entidad Viajero (CREATE)||Atributos de la instancia de Viajero a crear|Instancia de Viajero creada, incluyendo su nuevo ID|
|**PUT**|/viajeros/*:viajerosid*|Actualiza una instancia de la entidad Viajero (UPDATE)|**@PathParam booksid**: Identificador del registro|Objeto JSON de Viajero|Instancia de Viajero actualizada|
|**DELETE**|/viajeros/*:viajerosid*|Borra instancia de Viajero en el servidor (DELETE)|**@PathParam booksid**: Identificador del registro|**@PathParam authorsid**: Identificador de instancia de Author|Lista de registros de authors(Author)|


### Entidad Ciudad
#### Estructura de objeto Ciudad
```javascript
{
    id: '' /*Tipo Long*/, 
    nombre: '' /*Tipo String*/,
    foto: '' /*Tipo String*/,
    descripcion: '' /*Tipo String*/,
    sitios_de_interes: [] /*Colección de registros de SitioDeInteres*/
    eventos: [] /*Colección de registros de Evento*/
    hoteles: [] /*Colección de registros de Hotel*/
}
```
#### Servicios
Método|URI|Acción|Parámetros|Cuerpo|Retorno
|:--:|:--:|:--:|:--:|:--:|:--:|
|**GET** | /ciudades | Lista los registros de Ciudad (READ)| **@QueryParam page**: página a consultar **@QueryParam maxRecords**: cantidad de registros a consultar*Si se omite alguno de estos parámetros se obtiene todos los registros en la base de datos*| | |
|**GET** | /ciudades/*:ciudadesid* | Obtener los atributos de una instancia de Ciudad(READ) | **@PathParam ciudadesid**: Identificador del registro| |Atributos de la instancia de Ciudad|
|**POST**|/ciudades|Crear una nueva instancia de la entidad Ciudad (CREATE)||Atributos de la instancia de Ciudad a crear|Instancia de Ciudad creada, incluyendo su nuevo ID|
|**PUT**|/ciudades/*:ciudadesid*|Actualiza una instancia de la entidad Ciudad (UPDATE)|**@PathParam ciudadesid**: Identificador del registro|Objeto JSON de Viajero|Instancia de Viajero actualizada|
|**DELETE**|/ciudades/*:ciudadesid*|Borra instancia de Ciudad en el servidor (DELETE)|**@PathParam ciudadesid**: Identificador del registro|**@PathParam ciudadesid**: Identificador de instancia de Ciudad |Lista de registros de ciudades(Ciudad)|


### Entidad Hotel
#### Estructura de objeto Hotel
```javascript
{
    id: '' /*Tipo Long*/, 
    nombre: '' /*Tipo String*/, 
    direccion: '' /*Tipo String*/,
    descripcion: '' /*Tipo String*/,
    numero_de_estrellas: '' /*Tipo Int*/
}
```
#### Servicios
Método|URI|Acción|Parámetros|Cuerpo|Retorno
|:--:|:--:|:--:|:--:|:--:|:--:|
|**GET** | /ciudades/*:ciudadid*/hoteles | Lista los registros de Hotel (READ)| **@QueryParam page**: página a consultar **@QueryParam maxRecords**: cantidad de registros a consultar*Si se omite alguno de estos parámetros se obtiene todos los registros en la base de datos*| | |
|**GET** | /ciudades/*:ciudadid*/hoteles/*:hotelesid* | Obtener los atributos de una instancia de Hotel (READ) | **@PathParam hotelesid**: Identificador del registro| |Atributos de la instancia de Hotel |
|**POST**| /ciudades/*:ciudadid*/hoteles/ |Crear una nueva instancia de la entidad Hotel (CREATE)||Atributos de la instancia de Hotel a crear | Instancia de Hotel creada, incluyendo su nuevo ID|
|**PUT**| /ciudades/*:ciudadid*/hoteles/*:hotelesid* |Actualiza una instancia de la entidad Hotel (UPDATE)|**@PathParam hotelesid**: Identificador del registro|Objeto JSON de Viajero|Instancia de Viajero actualizada|
|**DELETE**| /ciudades/*:ciudadid*/hoteles/*:hotelesid* |Borra instancia de Hotel en el servidor (DELETE)|**@PathParam hotelesid**: Identificador del registro|**@PathParam hotelesid**: Identificador de instancia de Hotel |Lista de registros de hoteles (Hotel)|



[Volver arriba](#tabla-de-contenidos)