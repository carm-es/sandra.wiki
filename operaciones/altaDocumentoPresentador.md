[[_TOC_]]

## Introducción

Esta operación se utiliza para dar de alta documentos en SANDRA desde los FORMULARIOS ESPECÍFICOS y desde el PRESENTADOR. Los documentos se dan de alta con el estado de elaboración **otros EE99** .


## Uso general

Estos documentos (DI005, XDI005, AN*, CE*) que se dan de alta por esta vía no están firmados y no son visibles desde DELFOS (o aplicaciones sectoriales) hasta que se realiza completamente la presentación de las solicitudes

Las credenciales (**aplicacion**, **apikey** e **idTransacción**)  y los parámetros **codigoProcedimiento**, **departamentoTramitador** y **clase de documento** son validados como se indica **[aquí](/comunes/Credenciales y Validación)**

El parámetro **sufijoNombreNatural** sirve para añadir un texto al *"nombre natural"* del documento. El nombre natural es un metadato obligatorio ENI, que se obtiene de la *clase de documento* definida en DEXEL.

> Por ejemplo: si el documento que se da de alta es un DA036, el nombre natural por defecto es *"Informe"*.
> Se puede añadir el **sufijoNombreNatural** " de fiscalización" (SANDRA no añade el espacio por defecto al concatenar, por si se quieren añadir signos de puntuación, por ejemplo). El nombre natural que se incorporara al documento y que verá el gestor en el expediente será *"Informe de fiscalizacion"*.
> También en expedientes con pluralidad de interesados, se puede utilizar para facilitar la identificación visual en el expediente de los documentos que solo afecten a alguno de ellos, añadiendo el nombre o nif como sufijo del nombre natural.

En este caso no hay que indicar ni el expediente (parámetro **referenciaExpediente**) ni la carpeta (parámetro **carpeta**).

En el parámetro **referenciaOrigen** se debe indicar una referencia única y propia de la aplicación que da alta y que permita agrupar todos documento que se estan dando de alta en la misma presentación (por ejemplo, la referencia de la solicitud).

En el parámetro **fichero** se indica el documento PDF en base64. Este parámetro tiene dos atributos: 

*  **nombreFormato**: No es necesario indicarlo en las peticiones.  Este atributo solo se devuelve en las respuestas con el formato detectado por SANDRA.
El formato devuelto será necesariamente uno de los admitidos (PDF, JPG, JPEG, PNG, TIF, DOC, DOCX, XLS, XLSX, RTF, TXT, XML, ODT, ODS, ODP, ODG)
*  **nombreFichero**: Se debe indicar el nombre del fichero y  debe incluir su extensión (p.e. Memoria_Proyecto_23423-2019.DOCX)


El nombre del fichero y su extensión pueden consultarse a través de la operación de `consultaDocumentos` en el campo **nombre documento**.

### En caso de éxito

Se indica que la operación se ha realizado con éxito y devuelve la referencia del documento ENI (campo identificador)

### En caso de error

En caso de error devuelve alguno de los errores indicados **[aquí](/comunes/Errores)**



## Uso para la digitalización por la aplicación de Registro.

La operación `altaDocumentoPresentador` se utilizará también en la digitalización de documentos por parte de la aplicación de registro, cuando el documento a dar de alta no sea una copia autentica de documento papel.   Este servicio da de alta el documento (aunque esté firmado como ocurren en la digitalización) con el estado de elaboración **otros EE99** y también lo dejará en **preSandra**.
 
`altaDocumentoDigitalizado` se utilizara cuando el documento digitalizado sea una copia autentica de documento papel y la aplicación sea la de "registro" y los documentos sean de origen "ciudadano". El documento en este caso se quedará en pre-SANDRA.
Este servicio dará de alta el documento (aunque esté firmado como ocurren en la digitalización) con el estado de elaboración **copia autentica de documento papel EE03** y también lo dejará en **preSandra**. 

Las aplicaciones sectoriales que quieran usar la digitalización para sus archivos, el alta no pasan por "preSandra" y por tanto tienen que indicar un expediente donde se almacenan los documentos. 

Utilizarán `altaDocumentoOtros `y `altaDocumentoDigitalizado`


*  `altaDocumentoDigitalizado`: EE03 Copia electrónica auténtica de documento papel, cuando se firma  avala la digitalización de un documento en papel original o una copia auténtica verificada.

*  `altaDocumentoOtros`: EE99 Otros. Cuando la firma avala la digitalización de un documento en papel, fotocopia o documento no firmado. Es decir, un documento sin ningún valor legal.


**Para más información revise el **procedimiento de digitalización** de la Política de Gestión y Archivo de Documentos Electrónicos de la CARM.** 
