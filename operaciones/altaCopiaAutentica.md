(sandra-suite-v1.0.22 PRO 16/07/2020) nueva operación

Solo las aplicaciones EA puede dar de alta las copias autentica que han generado. Deben hacerlo mientras se siga firmando en formato XAdES, en PAdES podrán incorporar la copia autentica a la imagen del documento original.

El interfaz es similar al de `altaDocumentoOtros`. Se añade en el interfaz la referencia ENI del documento ORIGINAL al que se vincula la copia auténtica** y ademas,el elemento **`csv` es obligatorio**.

Internamente el documento queda almacenado con el estado de elaboración EE02 (Copia electrónica auténtica con cambio de formato) que se aplica en este caso.

Controles específicos de esta operación:

* `referenciaOrigen` debe existir en al maestro de documentos (no verificamos que pertenece al mismo procedimiento o departamento tramitador) y tampoco verificamos que sea un documento original (podemos confiar en que la aplicación EA solo hace copias de originales).
* el ámbito por defecto de la referencia origen del documento copia auténtica, si no se rellena en la petición, es `copia-autentica`.