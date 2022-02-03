Esta operación solo está permitida a las aplicaciones **PRESENTADOR** Y **REGISTRO**. Se describe de todas formas.

Su función es hacer accesibles los documentos asociados a una presentación una vez que esta se ha completado correctamente. Estos documentos aparecerán asociados al evento correspondiente en la bandeja de eventos.  Lo relevante de esta función es que es la única forma de incorporar documentos del interesado (DI) a SANDRA. Las aplicaciones sectoriales no pueden incorporar directamente los DI a los expedientes. 

Los documentos son dados de alta inicialmente en la tabla maestroDocumentos con el estadoMaestroDocumentos  como “Presandra”. El servicio modifica todos los documentos asociados a una referencia de origen (por ejemplo el nº de solicitud) y los pasa a un estado “Entregados”. 

El servicio también sirve para incorporar al evento el nº y fecha de registro una vez que la presentación se ha completado correctamente. 

La operación `entregaDocumentosPresentados` cambia el **estado** del evento de **00-SIN EFECTO** a **01-PENDIENTE DE LEER** haciéndolo visible en la bandeja de eventos.

La fase del evento quedará en fase 01-INICIADA salvo si tiene pago asociado y no ha sido completado. En este caso el evento puede quedar en otras fases como se explica a continuación.

**Eventos con pago asociado:**

Cuando el evento requiere el pago, el **PRESENTADOR** hace el alta del evento (`bandejaAltaEvento`) antes de invocar a la pasarela de pagos. Lo hace con un estado 00-SIN EFECTO solo es accesible por el PRESENTADOR y sirve para ir registrando las fase que se realizan en el tramitación del pago (las modificaciones de la fases se hacen con `bandejaModificaEvento`). 

Esta modificación del evento durante la presentación, para recoger las distintas fases del pago, las hace con la operación bandejaModificaEvento.

Estas  **fases** por las que puede pasar evento con pago son:
* 14-PENDIENTE DE PAGO
* 15-PAGADO PARCIALMENTE
* 16-PAGADO SIN VERIFICAR
* 17-PAGADO
* 18-EXENTO DE PAGO
* 19-PAGO BONIFICADO

Así, en caso de error durante la presentación, el evento aunque no es accesible, ya existe y contiene la fase en la que se queda el pago, siendo posible recuperarla y no volver a requerirlo al ciudadano. 

> Esto solo aplica a la presentación telemática, puesto que presencialmente no se registran las distintas situaciones del pago. Es posible que un futuro además del pago con tarjeta, se registren otras situaciones. 

Durante esas fases previas a la presentación el **estado** del evento es **00-SIN EFECTO** 

La operación `entregaDocumentosPresentados` cambia el **estado** del evento de **00-SIN EFECTO** a **01-PENDIENTE DE LEER** haciéndolo visible en la bandeja de eventos.

Cuando se finaliza la presentación, el evento se hace visible con la operación `entregaDocumentosPresentados` cambiando el estado 00-SIN EFECTO a 01-PENDIENTE DE LEER. 

La fase del evento quedará con uno de los siguientes valores.

* 01-INICIADA: Presentación realizada correctamente y si tiene pago, este ha sido realizado.
* 16-PAGADO SIN VERIFICAR: Se ha aportado un justificante de pago (puede que hay pagado previamente en le banco, esto podría evitarse si no se publica el formulario de generación de tasas).
* 14-PENDIENTE DE PAGO: El tramite tiene tasa, pero no requiere el pago previo a la presentación. El ciudadano puede pagarlo en el banco. Le corresponde al gestor comprobar que el pago ha sido realizado para prestar el servicio.




[Aquí](/comunes/Eventos) puede encontrar más información sobre los estados de los eventos, sus estados y sus fases.
[Aquí](https://gitlab.carm.es/SIAC/PAECARM/sandra/issues/40#actualizaci%C3%B3n-tabla-estados-y-fases-para-la-presentaci%C3%B3n-de-solicitudes-y-tr%C3%A1mites) se puede ver una tabla con el detalle estas fases.