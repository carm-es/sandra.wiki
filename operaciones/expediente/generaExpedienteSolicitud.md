[[_TOC_]]

## Introducción

La operación `generaExpedienteSolicitud` se utiliza para crear expedientes a partir de un eventos, normalmente de solicitud (crea el expediente e incluye todos los documentos en una sola operación).
También se puede utilizar para incorporar los documentos a expedientes ya existentes.

Los eventos con los que se puede utilizar esta operación son:

**Las solicitudes externas**:  

01-SOLICITUD PRESENCIAL
* Eventos generados por el REGISTRO a partir de las SOLICITUDES o TRAMITES presenciales o por otras vías como SIR. Hay que comprobar si la solicitud esta correctamente asignada antes de crear el expediente. Además, habrá que verificar a la vista de los documentos, si se trata de una solicitud o de otro tramite (subsanación, etc) para decidir si crear un expediente nuevo o se incorpora a uno existente. No se puede automatizar la creación del expediente.

02-SOLICITUD SEDE ESPECIFICA
* Eventos generados por el PRESENTADOR para la entrega de formularios específicos. Se puede automatizar la creación del expediente.

03-SOLICITUD SEDE GENÉRICA
* Eventos generados por el PRESENTADOR para la entrega de formulario de solicitud genérica. Hay que comprobar si la solicitud esta correctamente asignada antes de crear el expediente. No se puede automatizar la creación del expediente.

**Los tramites externos**: 

04-TRAMITE PRESENCIAL

* **No se usan actualmente**. Desde el REGISTRO no se distingue la solicitud de inicio del resto de tramites de expedientes ya iniciados, todo llega por 01. Tampoco se distingue lo que llega por SIR.

05-TRAMITE GENÉRICO

* Eventos generados por el PRESENTADOR para la entrega de formularios de tramites genéricos. Puede venir con el expediente donde hay que incorporar el tramite, en ese caso se puede automatizar la incorporación.

06-TRAMITE ESPECIFICO (las que se hacen con formularios específicos)
* Eventos generados por el PRESENTADOR para la entrega de formularios de tramites específicos.
* **Solo para los procedimientos que soliciten** el cambio de algún DI genérico por uno específico.

**Otros eventos**:

12-CI-ENTRADA

*  Eventos generados por las comunicaciones interiores se generan en el servicio de envío de comunicaciones interiores [`envioComunicacionInterior`](/envioComunicacionInterior). A partir de los documentos de la comunicación que recibe el receptor se puede crear un expediente nuevo o incorporarlos a un expediente ya existente.

09-FIRMA
*  Eventos generados por la operación `firmaDocumento `en los que no se ha especificado expediente. Actualmente **no esta disponible** pues `firmaDocumento `requiere el expediente de forma obligatoria.

19-FIRMASELLO
*  Documentos firmados con sello en los que no se ha especificado expediente. El nuevo servicio de firma sello, solo generará este evento cuando no se indique el expediente. **La operación que almacena de firma con sello que almancena en SANDRA aún no esta disponible**.

## Uso general

Crea un expediente a partir de todos los documentos de la solicitud. Tanto la solicitud DI005 como los documentos anexos ANxxx estarán agrupados en una carpeta denominada tipoEvento + referenciaOrigen. 
> Por ejemplo: 03-SOLICITUD SEDE GENÉRICA – ID343240ARERE 

Este método también servirá para incorporar los documentos de la solicitud a un expediente ya existente. Es ese caso se comprueba que el expediente exista y sea del procedimiento y departamento tramitador especificado en el evento (el mismo de la solicitud), así como que la aplicación esté autorizada.


## Parámetros de invocación

Las credenciales (**aplicacion**, **apikey** e **idTransacción**) y los parámetros **codigoProcedimiento** y **departamentoTramitador** son validados como se indica **[aquí](/comunes/Credenciales y Validación)**

El parámetro **nombreNatural** sirve para indicar la denominación del expediente.

El parámetro **identificadorEvento** identifica el evento que contiene los documento que se van a incorporar al expediente (nuevo o existente)

El parámetro **expediente** es opcional. Si no se indica, se creará uno nuevo en el procedimiento/departamento tramitador correspondiente. Si se indica, se verificara que pertenece al procedimiento/departamento tramitador correspondiente y se añadirán los documentos.

### En caso de éxito

Se indica que la operación se ha realizado con éxito. Si se crea un expediente nuevo, devuelve la referencia del expediente ENI creado

### En caso de error

En caso de error devuelve alguno de los errores indicados **[aquí](/SIAC/PAECARM/sandra/-/wikis/comunes/Errores)**


## Consideraciones sobre la duplicidad de documentos

Cuando se incorpora un documento a un expediente se revisa si el documento ya ha sido incorporado previamente y en ese caso dará error 400 / Error en la petición a Inside : Ya existe el documento 'referencia_ENI_documento' en el expediente 'referencia_ENI_expediente'

De forma general, esta comprobación evita, por ejemplo, que se pueda incorporar por error una misma solicitud varias veces a un mismo expediente.

Con la incorporación del sufijo en la referencia el documento, ahora `generaExpedienteSolicitud` permite que se incorporen a expedientes, los documentos asociados a eventos de **comunicaciones interiores de entrada**, pero en el caso de que los todos los documentos de la comunicación interior de entrada ya estuviesen incluidos en el expediente (tengan sufijo o no) se considerará que hay error y devolverá el error S-502 / Error interno de Sandra: operación interrumpida para evitar duplicidad de datos.