Parte del código markdown del ejemplo es el siguiente
# Tabla de contenidos
-  [Introducción](#introducción)
-  [API](#api-de-la-aplicación-bookstore)
  - [Entidad Viajero](#entidad-viajero)
  - [Entidad Review](#entidad-review)
  - [Entidad Author](#entidad-author)
  - [Entidad Editorial](#entidad-editorial)

# API Rest
## Introducción
La comunicación entre cliente y servidor se realiza intercambiando objetos JSON. Para cada entidad se hace un mapeo a JSON, donde cada uno de sus atributos se transforma en una propiedad de un objeto JSON. Todos los servicios se generan en la URL /BookStore.api/api/. Por defecto, todas las entidades tienen un atributo `id`, con el cual se identifica cada registro:

```javascript
{
    id: '',
    attribute_1: '',
    attribute_2: '',
    ...
    attribute_n: ''
}
```

Cuando se transmite información sobre un registro específico, se realiza enviando un objeto con la estructura mencionada en la sección anterior.
La única excepción se presenta al solicitar al servidor una lista de los registros en la base de datos, que incluye información adicional para manejar paginación de lado del servidor en el header `X-Total-Count` y los registros se envían en el cuerpo del mensaje como un arreglo.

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
    foto: '' /*Tipo String*/,
}
```
#### Servicios
Método|URI|Acción|Parámetros|Cuerpo|Retorno
:--:|:--:|:--:|:--:|:--:|:--:
**GET** | /viajeros | Lista los registros de Viajero (READ)| **@QueryParam page**: página a consultar
**@QueryParam maxRecords**: cantidad de registros a consultar 
*Si se omite alguno de estos parámetros se obtiene todos los registros en la base de datos*|
|Colección de registros de Viajero y el total de registros en la base de datos en el header X-Total-Count
**GET**|/viajeros/*:viajeroid*|Obtener los atributos de una instancia de V iajero(READ)|**@PathParam viajerosid**: Identificador del registro||Atributos de la instancia de Viajero
**POST**|/viajeros|Crear una nueva instancia de la entidad Viajero (CREATE)||Atributos de la instancia de Viajero a crear|Instancia de Viajero creada, incluyendo su nuevo ID
**PUT**|/viajeros/*:viajerosid*|Actualiza una instancia de la entidad Viajero (UPDATE)|**@PathParam booksid**: Identificador del registro|Objeto JSON de Viajero|Instancia de Viajero actualizada
**DELETE**|/viajeros/*:viajerosid*|Borra instancia de Viajero en el servidor (DELETE)|**@PathParam booksid**: Identificador del registro||

**@PathParam authorsid**: Identificador de instancia de Author||Lista de registros de authors(Author)
**POST**|books/*:booksid*/authors/*:authorsid*|Asocia una instancia de Author a una de Book|**@PathParam booksid**: Identificador de instancia de Book

**@PathParam authorsid**: Identificador de instancia de Author|Registro de authors(Author) para asociar a Book|Instancia de authors(Author) asociada a instancia de Book
**PUT**|books/*:booksid*/authors|Actualización de instancias de authors (Author) asociadas a Book|**@PathParam booksid**: Identificador de instancia de Book|Colección de instancias de authors(Author) a actualizar|Colección de instancias de authors(Author) actualizados
**DELETE**|books/*:booksid*/authors/*:authorsid*|Remueve asociación de instancias de authors (Author) a Book|**@PathParam booksid**: Identificador de instancia de Book

**@PathParam authorsid**: Identificador de instancia de Author|Colección de atributo `id` de authors(Author) a eliminar|


[Volver arriba](#tabla-de-contenidos)
