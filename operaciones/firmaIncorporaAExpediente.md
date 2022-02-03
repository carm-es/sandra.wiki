[[_TOC_]]

## Uso general

Esta operación  `firmaIncorporaAExpediente` permite incorporar un documento firmado original al expediente. 

Puede ser invocado por aplicaciones sectoriales, que hayan enviado directamente documentos al portafirmas (en lugar de utilizar el servicio SANDRA: FirmaDocumento). 

Esta operación es una alternativa que permite incorpóralos directamente al expediente sin necesidad de recuperar los documentos del portafirmas y  darlos de alta con `altaDocumentoOriginal` como se describe [aquí](/operaciones/altaDocumentoOriginal).

Para poder recuperar los documentos del portafirmas e incorpóralos al expediente deberán indicar su identificación en portafirmas (appAplicacion) y no se generará evento alguno en la bandeja.


## Parámetros de invocación

![image](uploads/cd3ac63f6adafe1307858687c655944d/image.png)

Las credenciales (**aplicacion**, **apikey** e **idTransacción**) y los parámetros **codigoProcedimiento**, **departamentoTramitador** y **clase de documento** son validados como se indica **[aquí](/comunes/Credenciales y Validación)**

En este caso la referencia del expediente es obligatoria y la carpeta (parámetro **carpeta**) opcional. Con esto parámetros se indica donde se almacena el expediente, que lógicamente debe pertenecer al procedimiento y departamento tramitador con el que se realiza la operación.

**idsolicitud**: Es el código de solicitud que contiene el documento

**idDocumento**: Es el código del documento a incorporar al expediente

**AppPortafirmas**:  Son las credenciales de acceso al portafirmas.


### En caso de éxito

Devuelve el ID del documento ENI dado de altqa

### En caso de error

En caso de error devuelve alguno de los errores indicados **[aquí](comunes/Errores)**
Uno de los errores que puede darse es que el documento indicado no este firmado.


