##Casos de Uso

![Diagrama](https://github.com/Uniandes-isis2603-201520/perapple/blob/desarrollo/wiki/imagenes/CasosDeUso/CasosDeUso.png)

##Modulo Ciudad

|Definición Caso de Uso    | CU-CIUDAD1  |
|--------------------------|--------------------------------------------------------------------------------|
|Nombre caso de uso:       | Crear Ciudad. |
|Actor:                    | Administrador. |
|Resumen:                  | El administrador crea en la BD de ciudades un nuevo registro con sus características básicas y la lista de eventos y sitios vacía. |
|Precondición:             | No existe la ciudad a agregar. |
|Curso básico de eventos:  | 1. El administrador ingresa la información de la ciudad a crear. |
|                          | 2. El sistema valida que esa ciudad no exista y que el nuevo ID a asignarle a la ciudad esté disponible. | 
|                          | 3. El sistema crea el nuevo registro de ciudad en la base de datos. | 
|Poscondición:             | La ciudad fue creada. |
|Caminos de excepción:     | El administrador cancela la operación de creación. |

|Definición Caso de Uso    | CU-CIUDAD2 |
|--------------------------|--------------------------------------------------------------------------------|
|Nombre caso de uso:       | Crear evento en ciudad. |
|Actor:                    | Administrador.  |
|Resumen:                  | El administrador crea un evento en determinada ciudad. | 
|Precondición:             | La ciudad en la que es el evento ya existe. |
|                          | El evento no existe en esa ciudad. |
|Curso básico de eventos:  | 1. El administrador selecciona la ciudad a la que se agregará el evento. |
|                          | 2. El administrador ingresa la información del evento a crear. |
|                          | 3. El sistema valida que el nuevo ID a asignarle al evento esté disponible. |
|                          | 4. El sistema agrega el nuevo evento creado a la lista de eventos de esa ciudad. |
|Poscondición:             | El evento es creado en la ciudad. |
|Caminos de excepción:     | El administrador cancela la operación de creación. |

|Definición Caso de Uso    | CU-CIUDAD3 |
|--------------------------|--------------------------------------------------------------------------------|
|Nombre caso de uso:       | Crear sitio de interés en ciudad. |
|Actor:                    | Administrador.  |
|Resumen:                  | El administrador crea un sitio de interés en determinada ciudad. | 
|Precondición:             | La ciudad en la que está el sitio de interés ya existe. |
|                          | El sitio de interés no existe en esa ciudad. |
|Curso básico de eventos:  | 1. El administrador selecciona la ciudad a la que se agregará el sitio de interés. |
|                          | 2. El administrador ingresa la información del sitio de interés a crear. |
|                          | 3. El sistema valida que el nuevo ID a asignarle al sitio de interés esté disponible. |
|                          | 4. El sistema agrega el nuevo sitio de interés creado a la lista de sitios de esa ciudad. |
|Poscondición:             | El sitio de interés es creado en la ciudad. |
|Caminos de excepción:     | El administrador cancela la operación de creación. |








|Definición Caso de Uso    |   CU-CIUDAD1                                                                             |
|--------------------------|--------------------------------------------------------------------------------|
|Nombre caso de uso:       | Calificar Evento o Sitio de Interés.                                           |
|Actor:                    | Usuario registrado.                                                            |
|Resumen:                  | Un usuario que hubiera tenido en cuenta un determinado evento o sitio de interés dentro de su itinerario, puede dar una calificación y opinión del mismo.                                           |
|Precondición:             | Usuario debe estar con sesión iniciada.                                        |
|Curso básico de eventos:  | 1. El usuario selecciona el evento o sitio de interés a calificar.             |
|                          | 2. El sistema valida la posibilidad de calificación del evento o sitio de interés según su pertenencia a un itinerario del usuario finalizado.                                                      |
|                          | 3. El usuario introduce una calificación en una escala de 1 a 5.               |
|                          | 4. El usuario introduce una breve descripción de su opinión del evento o sitio.|
|                          | 5. El sistema valida los datos introducidos y guarda la calificación para el evento o sitio de interés. La calificación incluye los datos básicos del usuario que la realiza.                           |
|Poscondición:             | El evento o sitio de interés fue calificado por el usuario.                    |
|Caminos de excepción:     | Paso 2: El evento o sitio de interés a calificar pertenece a un itinerario aún en edición. No se permite su calificación|
|                          | El usuario cancela la operación de calificación.                               |




##Modulo Itinerario

|Definicion Caso de Uso    |               CU-ITINERARIO1                                                                |
|--------------------------|--------------------------------------------------------------------------------|
|Nombre caso de uso:       | Crear itinerario.                                                              |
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

|Definición Caso de Uso    |               CU-ITINERARIO2                                                   |
|--------------------------|--------------------------------------------------------------------------------|
|Nombre caso de uso:       | Agregar ciudad a itinerario                                                     |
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

|Definicion Caso de Uso    |     CU-CIUDAD2                                                                           |
|--------------------------|--------------------------------------------------------------------------------|
|Nombre caso de uso:       | Agregar sitio de interés.                                                            |
|Actor:                    | Usuario.                                                                       |
|Resumen:                  | El usuario puede agregar un sitio de interés a determinado itinerario.                    | 
|Precondición:             | El usuario debe estar registrado y logueado.                                    |
|Curso básico de eventos:  | 1. El usuario busca un sitio de interés en la página Itinerario.                                 |
|                          | 2. El sistema verifica que el sitio de interes se encuentre en alguna de las ciudades del itinerario.                                                         |
|                          | 3. El usuario agrega el sitio de interés a su itinerario.               |
|                          | 4. El sistema verifica que el sitio de interés no se encuentre ya en el itinerario en la misma fecha.                                                         |
|                          | 5. El usuario guarda los cambios realizados.                                                         |
|Poscondición:             |  Un sitio de interés es agregado al itinerario.                |
|Caminos de excepción:     | 1. En el paso 4 si el sitio de interés ya se encuentra en el itinerario en la misma fecha se muestra un mensaje al usuario y se cancela la operación.|
|                          | 2. En el paso 2 si el usuario intenta agregar un sitio de interés de una ciudad que no está en su itinerario se muestra un mensaje al usuario y se cancela la operación.                              |



##Modulo Viajero

|Definicion Caso de Uso    |                     CU-VIAJERO1                                       |
|--------------------------|--------------------------------------------------------------------------------|
|Nombre caso de uso:       | Crear Usuario Nuevo                                           |
|Actor:                    | Usuario No registrado.                                                            |
|Resumen:                  | Un usuario que quiera usar el servicio creará una cuenta personal para ese fin                                           |
|Precondición:             | Usuario no puede estar con sesión iniciada.                                        |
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