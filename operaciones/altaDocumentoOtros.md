[[_TOC_]]

## Introducción

Permite la incorporación de documentos no originales al expediente. Su estado de elaboración es EE99 (otros)

> Un documento firmado electrónicamente no tiene porque ser original, puede proceder de la digitalización (y por tanto la firma simplemente acredita la fidelidad de la copia). En este caso sería un EE99 (otros) si la veracidad de la copia no esta comprobada o un EE03 (copia electrónica autentica de documento papel) si sí lo está.  

La operación debe utilizarse teniendo en cuenta las restricciones de este tipo de documentos en el expediente que señala la política de documentos electrónicos de la CARM. 

## Uso general

Su interfaz es similar al altaDocumentoOriginal salvo que no requiere CSV, aunque el documento esté firmado electrónicamente.

## Parámetros de invocación

Las credenciales (**aplicacion**, **apikey** e **idTransacción**) y los parámetros **codigoProcedimiento**, **departamentoTramitador** y **clase de documento** son validados como se indica **[aquí](/comunes/Credenciales y Validación)**

El parametro **sufijoNombreNatural** sirve para añadir un texto al *"nombre natural"* del documento. El nombre natural es un metadato obligatorio ENI, que se obtiene de la *clase de documento* definida en DEXEL.

> Por ejemplo: si el documento que se da de alta es un DA036, el nombre natural por defecto es *"Informe"*. Se puede añadir el **sufijoNombreNatural** " de fiscalización" (SANDRA no añade el espacio por defecto al concatenar, por si se quieren añadir signos de puntuación, por ejemplo). El nombre natural que se incorporara al documento y que verá el gestor en el expediente será *"Informe de fiscalizacion"*. También en expedientes con pluralidad de interesados, se puede utilizar para facilitar la identificación visual en el expediente de los documentos que solo afecten a alguno de ellos, añadiendo el nombre o nif como sufijo del nombre natural.

En este caso hay que indicar el expediente (parámetro **referenciaExpediente**) y opcionalmente la carpeta (parámetro **carpeta**).

En el parámetro **referenciaOrigen** se debe indicar una referencia única y propia de la aplicación que da alta y que permita agrupar todos documento que se están dando de alta en la misma presentación (por ejemplo, la referencia de la solicitud).

En el parámetro **fichero** se indica el documento PDF en base64. Este parámetro tiene dos atributos: 

*  **nombreFormato**: No es necesario indicarlo en las peticiones.  Este atributo solo se devuelve en las respuestas con el formato detectado por SANDRA.
El formato devuelto será necesariamente uno de los admitidos (PDF, JPG, JPEG, PNG, TIF, DOC, DOCX, XLS, XLSX, RTF, TXT, XML, ODT, ODS, ODP, ODG)
*  **nombreFichero**: Se debe indicar el nombre del fichero y  debe incluir su extensión (p.e. Memoria_Proyecto_23423-2019.DOCX)


El nombre del fichero y su extensión pueden consultarse a través de la operación de `consultaDocumentos` en el campo **nombre documento**.

### En caso de éxito

Se indica que la operación se ha realizado con éxito y devuelve la referencia del documento ENI (campo identificador)

### En caso de error

En caso de error devuelve alguno de los errores indicados **[aquí](/comunes/Errores)**


# Uso por parte de la aplicaciones sectoriales en procesos de digitalización
Las aplicaciones sectoriales pueden utilizar altaDocumentoDigitalizado y altaDocumentoOtros para incorporar documentos digitalizados a expedientes electrónicos.
Su uso debe hacerse conforme al procedimiento de digitalización de la Política de Gestión y Archivo de Documentos Electrónicos de la CARM.
*  **altaDocumentoDigitalizado**: EE03 Copia electrónica auténtica de documento papel, cuando se firma  avala la digitalización de un documento en papel original o una copia auténtica verificada.
*  **altaDocumentoOtros**: EE99 Otros. Cuando la firma avala la digitalización de un documento en papel, fotocopia o documento no firmado. Es decir, un documento sin ningún valor legal.
