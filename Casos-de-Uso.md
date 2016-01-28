* Calificar Evento o Sitio de Interés  (Daniel Althviz) :

[[https://github.com/dalthviz/desarrollo/blob/master/calificar.jpg|alt=calificar]]

|Definicion Caso de Uso    |                                                                                |
|--------------------------|--------------------------------------------------------------------------------|
|Nombre caso de uso:       | Calificar Evento o Sitio de Interés.                                           |
|Actor:                    | Usuario registrado.                                                            |
|Resumen:                  | Un usuario que hubiera tenido en cuenta un determinado evento o sitio de interés dentro de su itinerario, puede dar una calificación y opinión del mismo.                                           |
|Precondición:             | Usuario debe estar con sesión iniciada.                                        |
|Curso básico de eventos:  | 1. El usuario selecciona el evento o sitio de interés a calificar.             |
|                          | 2. El sistema valida la posibilidad de calificación del evento o sitio de interés según su pertenencia a un itinerario del usuario finalizado.                                                      |
|                          | 3. El usuario introduce una calificación en una escala de 1 a 5.               |
|                          | 4. El usuario introduce una breve descripción de su opinión del evento o sitio.|
|                          | 5. El sistema valida los datos introducidos y guarda la calificación para el evento o sitio de interés                                                                                            |
|Poscondición:             | El evento o sitio de interés fue calificado por el usuario.                    |
|Caminos de excepción:     | Paso 2: El evento o sitio de interés a calificar pertenece a un itinerario aún en edición. No se permite su calificación|
|                          | El usuario cancela la operación de calificación.                               |

* Crear Usuario (Esteban Dalel)

![](https://github.com/Uniandes-isis2603-201520/perapple/blob/master/imagenes_wiki/CasoDeUso_CrearUsuario.jpg?raw=true)

|Definicion Caso de Uso    |                                                                                |
|--------------------------|--------------------------------------------------------------------------------|
|Nombre caso de uso:       | Crear Usuario Nuevo                                           |
|Actor:                    | Usuario No registrado.                                                            |
|Resumen:                  | Un usuario que quiera usar el servicio creará una cuenta personal para ese fin                                           |
|Precondición:             | Usuario puede estar con sesión iniciada.                                        |
|Curso básico de eventos:  | 1. El usuario selecciona la opción de crear cuenta.             |
|                          | 2. El usuario introduce un correo.                                                    |
|                          | 3. El sistema que este correo no esté en uso.              |
|                          | 4. El usuario introduce un Usuario.|
|                          | 5. El sistema valida que el Usuario no esté en uso |
|                          | 6. El usuario introduce una contraseña.|
|                          | 7. El sistema valida que la contraseña coincida con la introducida antes.                                                          |
|Poscondición:             | El usuario tiene una cuenta.                    |
|Caminos de excepción:     | Paso 2: El correo introducido ya está en uso. Debe introducir otro.|
|                          | El usuario cancela la operación.   
|                          | Paso 4: el usuario ya está en uso. Debe escoger otro.
|                          | Paso 5: las contraseñas no coinciden. Debe volver a escribirlas.|


* Añadir ciudad a itinerario (Nicolás Galvis):

![Caso de uso](https://raw.githubusercontent.com/Uniandes-isis2603-201520/perapple/master/imagenes_wiki/CasoDeUso_AgregarCiudadAItnierario.jpg?token=AQARCbQTGFwAM-CWoFCv9z2fWd2kMBGnks5Wrq4dwA%3D%3D)

|Definición Caso de Uso    |                                                                                |
|--------------------------|--------------------------------------------------------------------------------|
|Nombre caso de uso:       | Añadir ciudad a itinerario                                                     |
|Actor:                    | Usuario.                                                                       |
|Resumen:                  | Un usuario desea agregar una ciudad para visitar dentro de su itinerario       |                     
|Precondiciones:           | Usuario debe estar con sesión iniciada.                                        |
|                          | Usuario debe tener itinerario creado                                           |
|Curso básico de eventos:  | 1. El usuario busca la ciudad que desea visitar                                |
|                          | 2. El usuario elige las fechas en las que va a visitar la ciudad               |
|                          | 3. El usuario selecciona la ciudad para que haga parte de su itinerario        | 
|Poscondición:             | La ciudad ha sido agregada al itinerario del usuario.                          |
|Caminos de excepción:     | 1. Las fechas seleccionadas de visitar a la ciudad no coinciden con las del itinerario.|
|                          | 2. La ciudad buscada no existe.                                                   |


* Definir itinerario (Harold González) :

![](https://raw.githubusercontent.com/Uniandes-isis2603-201520/perapple/master/imagenes_wiki/Definir%20itinerario%20V2.0.jpg?token=AQARCStiV86xxwQ1VwLvfwLT1Eo6Ohdxks5WsQSjwA%3D%3D)

|Definicion Caso de Uso    |                                                                                |
|--------------------------|--------------------------------------------------------------------------------|
|Nombre caso de uso:       | Definir itinerario.                                                            |
|Actor:                    | Viajero.                                                                       |
|Resumen:                  | El usuario puede organizar varios itinerarios identificandolos con un nombre, debe definir el rango de fechas y la(s) ciudad(es) a la(s) que desea viajar y su(s) evento(s)                    | 
|Precondición:             | El usuario debe estar registrado y logueado.                                    |
|Curso básico de eventos:  | 1.El usuario le coloca un nombre al itinerario                                 |
|                          | 2.El usuario define el rango de fechas en las que quiere viajar.               |
|                          | 3.El usuario selecciona la(s) ciudade(s) a la(s) que desea viajar y su(s) evento(s) que esten disponibles entre el rango de fechas indicado                                                         |
|                          | 4. El usuario guarda su itinerario cuando esté listo                           |
|Poscondición:             |  uno o más itinerarios organizados completamente por el usuario                |
|Caminos de excepción:     | 1.Se muestra la excepción "La fecha de partida es anterior a la actual" si la fecha de partida del caso 2 ya pasó.                               |
|                          | 2. Se muestra la excepción "La fecha de regreso es anterior a la actual" si la fecha de partida del caso 2 ya pasó.                                |
|                          | 3. Si el caso 3 falla se muestra la excepción "El evento seleccionado no se encuentra disponible entre el rango de fechas especificado o no pertenece a alguna de las ciudades elegidas" |
|                          | 4.se muestra la excepción "El itinerario no cuenta con al menos una ciudad" si el caso 4 falla                            |


* Agregar sitio de interés a itinerario (Camilo Mendoza)

![Caso de uso](https://github.com/Uniandes-isis2603-201520/perapple/blob/master/imagenes_wiki/CasoDeUso_agregarSitioDeInteresAItinerario.png?raw=true)

|Definicion Caso de Uso    |                                                                                |
|--------------------------|--------------------------------------------------------------------------------|
|Nombre caso de uso:       | Agregar sitio de interés a itinerario.                                                            |
|Actor:                    | Usuario.                                                                       |
|Resumen:                  | El usuario puede agregar un sitio de interés a determinado itinerario.                    | 
|Precondición:             | El usuario debe estar registrado y logueado.                                    |
|Curso básico de eventos:  | 1. El usuario busca un sitio de interés.                                 |
|                          | 2. El sistema verifica que el sitio de interes se encuentre en alguna de las ciudades del itinerario.                                                         |
|                          | 3. El usuario agrega el sitio de interés a su itinerario.               |
|                          | 4. El sistema verifica que el sitio de interés no se encuentre ya en el itinerario en la misma fecha.                                                         |
|                          | 5. El usuario guarda los cambios realizados.                                                         |
|Poscondición:             |  Un sitio de interés es agregado al itinerario.                |
|Caminos de excepción:     | 1. En el paso 4 si el sitio de interés ya se encuentra en el itinerario en la misma fecha se muestra un mensaje al usuario y se cancela la operación.|
|                          | 2. En el paso 2 si el usuario intenta agregar un sitio de interés de una ciudad que no está en su itinerario se muestra un mensaje al usuario y se cancela la operación.                              |

* Agregar evento a itinerario (Maria Camila Remolina)

![Diagrama](https://raw.githubusercontent.com/Uniandes-isis2603-201520/perapple/master/imagenes_wiki/CasoDeUso_agregarEventoAItinerario.png?token=ADcQyFX4OzUS06A246Y31bQWeadwIzhtks5WsZR8wA%3D%3D)

|Definición Caso de Uso    |                                                                                |
|--------------------------|--------------------------------------------------------------------------------|
|Nombre caso de uso:       | Agregar evento a itinerario.                                                   |
|Actor:                    | Usuario.                                                                       |
|Resumen:                  | El usuario puede agregar un evento a determinado itinerario.                   | 
|Precondición:             | El usuario debe estar registrado y logueado.                                   |
|Curso básico de eventos:  | 1. El usuario busca un evento en alguna de las ciudades seleccionadas en su itinerario. |
|                          | 2. El usuario agrega el evento a su itinerario.                                |
|                          | 3. El usuario guarda los cambios realizados.                                   |
|Poscondición:             | Un evento es agregado al itinerario.                                           |
|Caminos de excepción:     | 1. El evento ya se encuentra en el itinerario.|
|                          | 2. Las fechas del evento no se encuentran en el rango de fechas en que se visita la ciudad. |