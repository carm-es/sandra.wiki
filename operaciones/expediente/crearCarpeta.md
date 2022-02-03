
[[_TOC_]]

## Introducción
Esta operación se usa para crear una carpeta en el expediente. Por defecto los documentos se crean en la raíz `/` si no se especifica un carpeta o una ruta hacia una carpeta existente. 

Con esta operación se puede crear:
*  Una carpeta,  por ejemplo "informes"
*  Una ruta de carpetas, por ejemplo "informes/inspección". En este caso se crean ambas carpetas anidadas. Ambas carpetas pueden contener documentos.


## Parámetros de invocación

Las credenciales (**aplicacion**, **apikey** e **idTransacción**) y los parámetros **codigoProcedimiento** y **departamentoTramitador** son validados como se indica **[aquí](/comunes/Credenciales y Validación)**

También hay que indicar el expediente  donde se creará la carpta (parámetro **referenciaExpediente**) y el nombre de la carpeta o ruta de carpetas a crear (parámetro **carpeta**).


### En caso de éxito

Se indica que la operación se ha realizado con éxito

### En caso de error

En caso de error devuelve alguno de los errores indicados **[aquí](/comunes/Errores)**