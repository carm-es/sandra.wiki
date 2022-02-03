[[_TOC_]]


## Uso general 

Esta operación se utiliza para modificar el estado del evento o reasignarlo a otro procedimiento.

Los eventos pueden cambiarse del estado:

* 01-PENDIENTE DE LEER: Evento no leído por el gestor (desde DELFOS o desde su aplicación sectorial)   

al estado:

* 02-LEIDO: Evento leído. 
* 03-ERROR DE ASIGNACION: Indica que hay un error de asignación al procedimiento/departamento tramitador. No se ha realizado aún la reasignación.
* 04-REASIGNADO: Ya se ha reasignado el evento a otro procedimiento/departamento tramitador.

También pueden cambiar el estado **descargado** para controlar que registros ha descargado.

## Parámetros de invocación

Las credenciales (**aplicacion**, **apikey** e **idTransacción**) y los parámetros **codigoProcedimiento**, **departamentoTramitador**  son validados como se indica **[aquí](/comunes/Credenciales y Validación)**

**numeroEvento** es el número de evento a modicar.

**estado** es el estado al que se quiere modificar el evento. Si se cambia al estado 04-REASIGNADO habrá que indicar el procedimiento y departamento tramitador al que se reasigna.

**ultimaFechaConocida**. Cada cambio que afecta a un evento actualiza su fecha. Para asegurar que la aplicación tiene la información actualizada del evento se utiliza el campo ultimaFechaConocida. De esta forma la aplicación sectorial que ha descargado los eventos en sus B.D. se asegura que el evento que tiene su estado mas actualizado. En caso de que no coincida la fecha, se devuelve un error **S-305: Sincronización de evento necesaria**.

**descargado**. Booleano que indica si el registro ha sido descargado o no por la aplicación sectorial. Le sirve a la aplicación para controlar que registros ha descargado. Este valor es independiente del estado.

En caso de que estado sea 04-REASIGNADO habrá que indicar:
* **codigoProcedimiento** : procedimiento al que se asigna el evento. 
* **departamentoTramitador** : departamento tramitador al que se asigna el evento. 

**Pendiente**: Hay varias tareas pendientes relacionadas con las resignación: 
* No es posible actualmente volver a reasignar a un departamento que nos reasigno un evento (#96). 
* Tampoco es necesario que la aplicación este autorizada al procedimiento al que reasigna (#95). 
* Añadir la fecha de cambio de estado para determinados eventos como la lectura de las notificaciones (#92).


### En caso de éxito

Se indica que la operación se ha realizado con éxito.

### En caso de error

En caso de error devuelve alguno de los errores indicados **[aquí](/comunes/Errores)**
