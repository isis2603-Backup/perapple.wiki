##Casos de Uso

![Diagrama](https://github.com/Uniandes-isis2603-201520/perapple/blob/desarrollo/wiki/imagenes/CasosDeUso/CasosDeUso.png)

##Modulo Ciudad

|Definición Caso de Uso    | CU-CIUDAD1  |
|--------------------------|--------------------------------------------------------------------------------|
|Nombre caso de uso:       | Crear ciudad. |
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
|Actor:                    | Administrador. |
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

|Definición Caso de Uso    | CU-CIUDAD4 |
|--------------------------|--------------------------------------------------------------------------------|
|Nombre caso de uso:       | Actualizar información de ciudad, evento o sitio de interés. |
|Actor:                    | Administrador. |
|Resumen:                  | El administrador actualiza los datos de determinada ciudad, evento o sitio de interés. | 
|Precondición:             | La ciudad, evento o sitio de interés ya existe. |
|Curso básico de eventos:  | 1. El administrador selecciona la ciudad a actualizar. |
|                          | 2. En caso de querer actualizar la ciudad, no hace nada. |
|                          | 2. En caso de querer actualizar un evento o un sitio de interés, el sistema valida que el evento o sitio pertenezca a la ciudad escogida. |
|                          | 3. El administrador ingresa la nueva información. |
|                          | 4. El sistema valida que no se este cambiando el ID. |
|                          | 5. El sistema actualiza los datos. |
|Poscondición:             | La ciudad, evento o sitio de interés es actualizada. |
|Caminos de excepción:     | El administrador cancela la operación de actualización. |

|Definición Caso de Uso    | CU-CIUDAD5 |
|--------------------------|--------------------------------------------------------------------------------|
|Nombre caso de uso:       | Borrar ciudad, evento o sitio de interés. |
|Actor:                    | Administrador. |
|Resumen:                  | El administrador borra determinada ciudad, evento o sitio de interés. | 
|Precondición:             | La ciudad, evento o sitio de interés ya existe. |
|Curso básico de eventos:  | 1. El administrador selecciona la ciudad. |
|                          | 2. En caso de querer borrar un evento o un sitio de interés, el sistema valida que el evento o sitio pertenezca a la ciudad escogida. |
|                          | 2. En caso de querer borrar una ciudad, el sistema borra toda la información de eventos y sitios de interés asociados a ella. |
|                          | 3. El sistema borra los datos. |
|Poscondición:             | La ciudad, evento o sitio de interés es borrada. |
|Caminos de excepción:     | El administrador cancela la operación de eliminación. |

|Definición Caso de Uso    | CU-CIUDAD6 |
|--------------------------|--------------------------------------------------------------------------------|
|Nombre caso de uso:       | Calificar evento. |
|Actor:                    | Viajero registrado. |
|Resumen:                  | Un viajero que hubiera tenido un determinado evento dentro de su itinerario, da una calificación y opinión del mismo. |
|Precondición:             | Viajero debe estar con sesión iniciada. |
|Curso básico de eventos:  | 1. El viajero selecciona el evento a calificar. |
|                          | 2. El viajero introduce una calificación numérica en una escala de 1 a 5. |
|                          | 3. El viajero introduce una breve descripción de su opinión del evento.|
|                          | 4. El sistema valida que se hayan ingresado todos los datos. |  
|                          | 5. El sistema agrega la calificación a la lista de calificaciones de ese evento. La calificación incluye los datos básicos del usuario que la realiza. |
|Poscondición:             | El evento fue calificado por el viajero. |
|Caminos de excepción:     | El viajero cancela la operación de calificación. |

|Definición Caso de Uso    | CU-CIUDAD7 |
|--------------------------|--------------------------------------------------------------------------------|
|Nombre caso de uso:       | Calificar sitio de interés. |
|Actor:                    | Viajero registrado. |
|Resumen:                  | Un viajero que hubiera tenido un determinado sitio de interés dentro de su itinerario, da una calificación y opinión del mismo. |
|Precondición:             | Viajero debe estar con sesión iniciada. |
|Curso básico de eventos:  | 1. El viajero selecciona el sitio de interés a calificar. |
|                          | 2. El viajero introduce una calificación numérica en una escala de 1 a 5. |
|                          | 3. El viajero introduce una breve descripción de su opinión del sitio de interés.|
|                          | 4. El sistema valida que se hayan ingresado los datos introducidos. |  
|                          | 5. El sistema agrega la calificación a la lista de calificaciones de ese sitio de interés. La calificación incluye los datos básicos del usuario que la realiza. |
|Poscondición:             | El sitio de interés fue calificado por el viajero. |
|Caminos de excepción:     | El viajero cancela la operación de calificación. |

|Definición Caso de Uso    | CU-CIUDAD8 |
|--------------------------|--------------------------------------------------------------------------------|
|Nombre caso de uso:       | Editar calificación. |
|Actor:                    | Viajero registrado. |
|Resumen:                  | Un viajero que haya dado una calificación, la edita. |
|Precondición:             | Viajero debe estar con sesión iniciada. |
|                          | Viajero ya había calificado previamente ese evento o sitio de interés. |
|Curso básico de eventos:  | 1. El viajero selecciona el evento o sitio de interés previamente calificado. |
|                          | 2. El viajero edita la calificación numérica o la opinión. |
|                          | 3. El sistema valida que no sean nulos estos campos. |  
|                          | 4. El sistema actualiza la calificación. |
|Poscondición:             | La calificación fue actualizada por el viajero. |
|Caminos de excepción:     | El viajero cancela la operación de actualización de calificación. |


##Modulo Itinerario

|Definicion Caso de Uso    | CU-ITINERARIO1 |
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

|Definición Caso de Uso    | CU-ITINERARIO4 |
|--------------------------|--------------------------------------------------------------------------------|
|Nombre caso de uso:       | Agregar sitio de interés a ciudad de itinerario. |
|Actor:                    | Viajero. |
|Resumen:                  | El viajero puede agregar un sitio de interés a una determinada ciudad de un determinado itinerario. | 
|Precondición:             | El viajero debe estar registrado y logueado. |
|                          | El viajero es el creador del itinerario. |
|Curso básico de eventos:  | 1. El viajero selecciona la ciudad previamente agregada de su itinerario. |
|                          | 2. El viajero busca los sitios de interés de esa ciudad y selecciona el deseado. |
|                          | 3. El viajero escoge la fecha en la que visitará ese sitio de interés. |
|                          | 4. El sistema verifica que la fecha ingresada este dentro de la fecha de visita a la ciudad. |
|                          | 5. El sistema verifica que en la fecha ingresada no haya otro sitio de interés o evento. |
|                          | 6. El sistema verifica que el sitio de interés no se encuentre ya en esa ciudad. |
|                          | 7. El viajero agrega el sitio de interés a la ciudad de su itinerario. |
|Poscondición:             | Un sitio de interés es agregado a una ciudad de un itinerario. |
|Caminos de excepción:     | Si alguna de las validaciones falla se muestra un mensaje al viajero y se cancela la operación. |
|                          | El viajero cancela la operación de agregación. |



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