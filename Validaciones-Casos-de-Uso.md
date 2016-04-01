##Modulo Ciudad

| **ID Caso de Uso** | **Nombre Caso de Uso** | **Validaciones**|
|--------------------------|--------------------------|----------------------------------------------------------|
| CU-CIUDAD1 | Crear Ciudad. | 1. La ciudad a crear no existe. |
|            |               | 2. El nuevo ID a asignar a la ciudad está disponible. |
| CU-CIUDAD2 | Crear Evento en Ciudad. | 1. La ciudad a la que se le agregará el evento ya existe. |
|            |                         | 2. El nuevo evento no existe en esa ciudad. |
|            |                         | 3. El nuevo ID a asignar al evento está disponible. |
| CU-CIUDAD3 | Crear Sitio de Interés en Ciudad. | 1. La ciudad a la que se le agregará el sitio de interés ya existe. |
|            |                                   | 2. El nuevo sitio de interés no existe en esa ciudad. |
|            |                                   | 3. El nuevo ID a asignar al sitio de interés está disponible. |
| CU-CIUDAD4 | Actualizar información de ciudad, evento o sitio de interés. | 1. La ciudad, evento o sitio de interés ya existe. |
|            |                                                              | 2. El evento o sitio de interés existe en la ciudad determinada. |
|            |                                                              | 3. No se actualiza el ID. |


##Modulo Itinerario

| **ID Caso de Uso** | **Nombre Caso de Uso** | **Validaciones**|
|--------------------------|--------------------------|----------------------------------------------------------|
| CU-ITINERARIO4 | Agregar sitio de interés a ciudad de itinerario. | 1. El viajero es el creador del itinerario. |
|                |                                                  | 2. La fecha de visita al sitio de está dentro de la fecha de visita a la ciudad. |
|                |                                                  | 3. En la fecha ingresada no haya otro sitio de interés o evento. |
|                |                                                  | 4. El sitio de interés no se encuentra ya en esa ciudad. |




