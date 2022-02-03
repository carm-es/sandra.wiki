[[_TOC_]]

## Uso general

La operacion altaExpediente se utiliza para la apertura de expedientes de oficio.
Alternativamente, la operacion `generaExpedienteSolicitud` se utiliza para crear expedientes a partir de un evento de solicitud (crea el expediente e incluye todos los documentos en una sola operación) o de un evento de trámite para llevar los documentos a un expediente ya existente.

Aunque el documento de acuerdo de inicio del expediente no esté aún firmado, es necesario crear primero el expediente y después dar de alta el documento en el expediente creado.

Si la apertura se hace con un documento firmado desde una aplicación la secuencia es:
*  Creación de un expediente vacío.
*  Alta documento indicando la referencia del expediente (firma con sello o portafirmas)

>   Otra opcion aún no disponible para firmar antes de crear el expediente. Si en los servicios de firma (sello o portafirmas) no se indica el expediente, se mostraran en la bandeja de eventos y podrán ser llevados al expediente con generaExpedienteSolicitud, que también permite la creación de un expediente nuevo. En servicio de firma con sello no generará evento, salvo que no se indique el expediente. 


## Parámetros de invocación

Lo habitual es su uso desde la aplicaciones sectoriales para la apertura de expediente.

**Parámetros del Servicio**

Las credenciales (**aplicacion**, **apikey** e **idTransacción**) y los parámetros **codigoProcedimiento** y **departamentoTramitador**  son validados como se indica **[aquí](/comunes/Credenciales y Validación)**

El parámetro **nombreNatural** sirve para indicar la denominación del expediente.

El **interesado** es opcional. Si en el momento de la creación del expediente no se conocen, se pueden añadir posteriormente, con la operación **modificaExpediente**.

La secuencia **interesado** esta formada por
*  parametro docID.nacional : sirve para identificar a una persona fisica o juridica por su NIF. Este campo es muy relevante pues permite acceder al expediente desde la sede electrónica siempre y cuando se identifiquen correctamente con su certificado electonico.
*  parametro docID.otro: En este momento no tiene uso servirá para identificar a otras administraciones interesadas por su código DIR3

* el resto de los parámetros, **apellido1**, **apellido2**, **nombre**, **razonSocial** son los habituales. No son obligatorios puesto que se gestionan desde la aplicación sectorial. En DELFOS se han hecho obligatorios puesto que no existe aplicación sectorial y es un dato relevante.

* el campo **comentario** sirve para añadir un comentario en la creación del expediente.

### En caso de éxito

Se indica que la operación se ha realizado con éxito. Devuelve la referencia del expediente ENI creado

### En caso de error

En caso de error devuelve alguno de los errores indicados **[aquí](/comunes/Errores)**

