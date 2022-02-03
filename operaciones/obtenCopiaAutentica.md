[[_TOC_]]

# Uso General

Si un documento firmado tiene una **copia autentica**, es posible obtenerla a partir de su referencia ENI. 

>  Puede haber documentos firmados entregados por otras administraciones o presentados por el ciudadano, que no tienen copia autentica.

La copia autentica es un documento distinto del documento original cuya finalidad es la impresión en papel. En la CARM se ha empleado habitualmente el formato de firma XAdES que no es legible directamente por los usuarios. Para facilitar la implantación de portafirmas se optó por facilitar la copia autentica de todos los documentos firmados. Ese documento es el que se ha manejado en general por los gestores, con la ventaja de que al no existir el expediente electrónico,  también era valido para incorporarlo en el expediente papel.   

Portafirmas y Dumas han seguido estrategias diferentes:

* En los documentos **firmados con portafirmas**, el documento original se almacena en un dispositivo seguro (Centera) y la copia autentica en un repositorio de la SEDE, disponible para la verificación por CSV.   
* En los documentos **firmados con sello** tanto el original como la copia autentica se devuelve al solicitante, que es el responsable de su custodia.

Con la implantación de SANDRA, el documento original se debe almacenar en el expediente y la copia autentica en una serie auxiliar. Además, deben coexistir con las otras copias autenticas de documentos más antiguos, que como hemos indicado están almacenadas en el repositorio de la sede.

La operación `obtenCopiaAutentica`, recupera la copia autentica de los **documentos firmados con portafirmas**, con independencia de sean antiguas (almacenadas en SEDE) o recientes (almancenadas en SANDRA).

Una vez se extienda el uso de PAdES a DUMAS y Portafirmas,  el documento original contendrá una capa con el CSV y los firmantes del documento. De esta forma el mismo documento original, contendrá una copia autentica "imprimible" del documento original.  Así lo hace ya PRESENTADOR y REGISTRO en la firma con sello de los justificantes de presentación.

A partir de ese momento la operación `obtenCopiaAutentica`, recupera la copia autentica de los documentos firmados con portafirmas o DUMAS y con independencia de que los documentos sean PAdES o XAdES, o sean antiguas (almacenadas en SEDE) o recientes (almancenadas en SANDRA).


El servicio no devolverá la copia autentica de documentos no firmados o documentos firmados entregados por otras administraciones. 

Si lo que se quiere es obtener, en cualquier caso, una **copia papel** sea autentica o no,  es preferible utilizar la operación `obtenCopiaPapel`, que devuelve la copia autentica si existe y en caso contrario el documento original.



## Parámetros de invocación


Las credenciales (**aplicacion**, **apikey** e **idTransacción**) y los parámetros **codigoProcedimiento**, **departamentoTramitador**  son validados como se indica **[aquí](/comunes/Credenciales y Validación)**

Además, en `referenciaDocumento `hay que indicar la referencia ENI del documento del que se quiere obtener la copia autentica.

### En caso de éxito

Devuelve la copia autentica del documento ENI en formato PDF

### En caso de error

En caso de error devuelve alguno de los errores indicados **[aquí](/comunes/Errores)**

