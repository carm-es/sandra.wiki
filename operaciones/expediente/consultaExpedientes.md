[[_TOC_]]

## Uso general

Permite recuperar hasta 999 registros con información de los expedientes. La respuesta  muestra el número de entradas devueltas.  Si el **numeroRegistros** es mayor que de 999 se debe entender que la consulta ha encontrado ese nº de coincidencias aunque solo devolverá los 999 primeros. Si el **numeroRegistros** es 0 se entiende que no se han encontrado coincidencias con esa selección.

Esta operación no devuelve expedientes o documentos sino que devuelve un conjunto de **metadatos**  asociados a cada expediente. El índice a su vez contiene las referencias de los documentos y metadatos asociados a cada expediente.

>  Si la consulta se hace por referencia de expediente, debe devolver una única ocurrencia con el índice que contiene los metadatos del indice que indica los documentos de dicho expediente.




## Parámetros de invocación

Las credenciales (**aplicacion**, **apikey** e **idTransacción**) y los parámetros **codigoProcedimiento**, **departamentoTramitador** son validados como se indica **[aquí](/comunes/Credenciales y Validación)** . Excepto idTransaccion, estos campos son obligatorios en cualquier consulta.

**referenciaExpediente**: indica la referencia ENI del expediente que se quiere consultar.   
**estado**: E01 (abierto) o E02 (cerrado).    
**organo**: referencia DIR3 del productor del expediente.   
**fechaAperturaDesde**: fecha menor de apertura del expediente.    
**fechaAperturaHasta**: fecha mayor de apertura del expediente.   
**fechaFinDesde**: fecha menor de cierre del expediente.   
**fechaFinHasta**: fecha mayor de cierre del expediente.   
**clasificacion**: codigo SIA asociado al procedimiento.   
**interesadoId**: identificación (NIF) del interesado asociado al expediente.   
**confidencialidad**: nivel de sensibilidad (alto, medio, bajo) asociado al documento.     
**tipoAcceso**: nivel de acceso permitido (restringido, parcialmente restringido, libre).     

 

### En caso de éxito

En **numeroRegistros** devuelve el numero de expedientes que cumplen la condición de búsqueda (0 si no hay ninguno)

Por cada expediente devuelve:   
**referenciaExpediente**: Referencia ENI del expediente.   
**version**: Nº de versión del expediente. Cada modificación del expediente registra un cambio de versión. Aquí siempre se devolverá la última versión. No es relevante para las aplicaciones sectoriales.    
**fechaVersion**: Fecha de la última versión.    
**estado**: E01 abierto o E02 cerrado.    
**organo**: DIR3 del productor del expediente
**fechaApertura**: fecha apertura del expediente.   
**clasificacion**: Código SIA del Procedimiento.   
**codigoProcedimiento**: Código del procedimiento   
**departamentoTramitador**: Departamento tramitador.   
**denominacion**: denominación del expediente.   
**tipoAcceso**: nivel de accceso permitido (restringido, parcialmente restringido, libre).   
**estadoExpedienteMaestro**: Entregado: Expedientes visibles por las aplicaciones DELFOS o aplicaciones. Eliminado (no disponible).
**comentarios**: los comentarios indicados en el alta del expediente.


Además en caso de que la consulta devuelva solo un expediente (por ejemplo, cuando se consulta por **referenciaExpediente**) la consulta devolverá el elemento **indice** 

El elemento indice contiene una secuencia de carpetas, documentos y firmas, que forman parte del índice

**CarpetaIndizada**: Es una carpeta que puede contener otras carpetas o documentos. Solo tiene un elemento:
*  **IdentificadorCarpeta**: Es el nombre de la caperta.

**DocumentoIndizado**: Información del documento. Contiene los siguiente elementos: 
* **IdentificadorDocumento**: Referencia ENI del documento incorporado.
* **ValorHuella**: Valor de la huella electrónica que se genera con el algoritmo indicado en el siguiente campo.
* **FuncionResumen**: Algoritmo utilizado para generar la huella.
* **FechaIncorporacionExpediente**: Fecha de incorporación del documento al expediente
* **OrdenDocumentoExpediente**: Orden del documento en el expediente. Es independiente de la carpeta, si está contenido en alguna.

**Firmas**: contiene la firma que se ha realizado sobre el indice del expediente en la versión actual (en este servicio siempre mostrará la última). En general, no lo requieren las aplicaciones sectoriales.

### En caso de error

En caso de error devuelve alguno de los errores indicados **[aquí](/comunes/Errores)**


