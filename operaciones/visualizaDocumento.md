[[_TOC_]]


## Uso general

Con la operación `visualizaDocumento` es posible obtener un documento PDF de cualquier documento ENI almacenado, con independencia del formato del documento (PDF,DOC, XML) y en caso de estar firmado, con independencia del formato de firma (XAdES, PAdES o CAdES). 

> La desventaja de esta operación, es que es más lenta que obtenDocumento, pues tiene que convertir el formato del documento, y si esta firmado, obtener los firmantes de la firma incluida. 


### Primera página
En una primera página la referencia ENI del documento, sus metadatos y la descripción de los firmantes.
![image](uploads/8c45c70ac558b8e45721dfbae5e7fc7b/image.png)


Uno de los metadatos mas relevantes es el estado de elaboración. Los valores **EE01**, **EE02**, **EE03** implican que los documentos tienen plena validez legal. El **EE99** es un documento sin validez legal.

* **EE01**: Original
* **EE02**: Copia electrónica auténtica (de un documento original de la CARM). Es imprimible y conserva su valor legal en papel pues contiene un código seguro de verificación (CSV).
* **EE03**: Copia electrónica auténtica de documento papel (procedente de la digitalización certificada de un original
* **EE99**: Otros

En el caso de que el documento este firmado, se muestran también los *firmantes* y la firma empleada.
 
### Siguientes págimas

En las páginas siguientes se muestra el documento almacenado en SANDRA encabezado con la referencia ENI.

![image](uploads/de3572e43152a6600352b9c5a79f78cd/image.png)


Este documento NO es una copia autentica, aunque en algunos casos la puede incluir (en formatos de firma PAdES). En el caso de que incluya la copia autentica, junto con los firmantes del documento que aparecen en la primera página aparecerá el CSV de la copia.

En cualquier caso, si se requiera comunicar o notificar en papel, existirá un método de SANDRA (obtenCopiaAutentica) para recuperar las copias auténticas de los documentos originales generados por la administración que se describe [aquí](operaciones/obtenCopiaAutentica).   


## Parámetros de invocación

Las credenciales (**aplicacion**, **apikey** e **idTransacción**) y los parámetros **codigoProcedimiento**, **departamentoTramitador**  son validados como se indica **[aquí](/comunes/Credenciales y Validación)**

Además, en `referenciaDocumento `hay que indicar la referencia ENI del documento del que se quiere obtener la visualización.

### En caso de éxito

Devuelve la copia autentica del documento ENI en formato PDF

### En caso de error

En caso de error devuelve alguno de los errores indicados **[aquí](/comunes/Errores)**
