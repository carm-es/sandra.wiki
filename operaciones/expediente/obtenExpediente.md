[[_TOC_]]

## Introducción

Este servicio devuelve un documento PDF que muestra el índice los  metadatos del expediente y de los documentos que contiene. 

Cada vez que se incorpora un documento al expediente se modifica su índice (incluyendo como metadatos la referencia del  documento, la fecha de incorporación al expediente y su huella electrónica o hash). 

Con independencia de la aplicación que realiza la modificación, el expediente es firmado electrónicamente por SANDRA en cada caso, generando una nueva version firmada del expediente.  


Con este servicio siempre se recupera la última versión. 


## Parámetros de invocación

Las credenciales (**aplicacion**, **apikey** e **idTransacción**) y los parámetros **codigoProcedimiento**, **departamentoTramitador** y **clase de documento** son validados como se indica **[aquí](/comunes/Credenciales y Validación)**

En *referenciaExpediente** se debe indicar la referencia del expediente a obtener.

### En caso de éxito

Se indica que la operación se ha realizado con éxito y devuelve el PDF con el índice en BASE64.

![image](uploads/e2867f53432f7f0a0e7c30e6af1333c1/image.png)



### En caso de error

En caso de error devuelve alguno de los errores indicados **[aquí](/comunes/Errores)**


