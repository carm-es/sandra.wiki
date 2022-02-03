Si el servicio se completa correctamente devuelve la respuesta definida.
Si el procedimiento da error, devuelve un código y mensaje tipificado.

Los errores se agrupan en rangos según el tipo de la siguiente forma:

* S-0xx Error de autenticación/autorización. Credenciales erróneas u operación no permitida
* S-1xx Error de Sintaxis en la llamada WS
* S-2xx Omisión de alguno de los parámetros de entrada
* S-3xx Error en el rango de alguno de los parámetros de entrada
* S-4xx Errores diversos motivados por algún error en la petición
* S-5xx Error interno de Sandra

**ERRORES**

**S-0xx Error de autenticación/autorización. Credenciales erróneas u operación no permitida**



* S-001: La aplicación o apikey no son válidas.
* S-002: La apikey no está autorizada al procedimiento.
* S-003: Aplicación no autorizada al departamento tramitador / procedimiento.
* S-004: Aplicación no autorizada para la clase de documento especial.
* S-005: Aplicación no autorizada a generar CSV.
* S-006: Departamento tramitador no autorizado a este procedimiento. 
* S-007: Aplicación no autorizada a cambiar el evento al estado seleccionado.
* S-008: Evento no autorizado.


**S-1xx Error de Sintaxis en la llamada WS**


* S-101: Error en los datos de entrada/salida. Posiblemente falte algún campo obligatorio o el xml de la petición esté mal formado. Compruebe el WSDL y los campos obligatorios.
* S-102: Error parseando xml.

**S-2xx Omisión de alguno de los parámetros de entrada**

* S-201: Se requiere un identificador de apikey en las credenciales.
* S-202: Se requiere un identificador de aplicación en las credenciales.
* S-203: El procedimiento no puede ser nulo ni estar vacío.
* S-204: El departamento tramitador no puede ser nulo ni estar vacío.
* S-205: Clase documento no puede ser nulo ni estar vacío.
* S-206: El expediente no puede ser nulo ni estar vacío.
* S-207: Se requiere un número de evento.
* S-208: Se requiere un NIF/CIF/NIE.
* S-209: Se requiere una dirección.

**S-3xx Error en el rango de alguno de los parámetros de entrada**

* S-301: Evento incoherente.
* S-302: El estado indicado es incorrecto.
* S-303: Formato de documento no soportado.
* S-304: Se esperaba otra clase de documento.
* S-305: Sincronización de evento necesaria.
* S-306: Solo se pueden enviar a firma documentos creados por una administración.
* S-307: La clase de documento es contradictoria.
* S-308: El campo {0} supera el tamaño máximo {1}.
* S-309: El campo {0} es obligatorio.

**S-4xx Errores diversos motivados por algún error en la petición**

* S-401: No existe procedimiento activo.
* S-402: No existe el procedimiento / departamento tramitador destino.
* S-403: No existe clase de documento/anexo/certificado para este procedimiento.
* S-404: No se puede modificar un evento rechazado o reasignado.
* S-405: Los documentos ya están incorporados a un expediente.
* S-406: No existen documentos con esa referencia de origen.
* S-407: No se encuentra el evento indicado.
* S-408: No existen los documentos para el expediente indicado.
* S-409: No se puede aportar expediente o carpeta en esta operación.
* S-410: No se ha encontrado ningún documento.
* S-411: El expediente indicado no existe.
* S-412: No se encuentra el evento indicado para ese procedimiento y departamento tramitador.
* S-413: El documento no pertenece a su procedimiento o departamento tramitador.
* S-414: El expediente no existe para ese procedimiento o departamento tramitador.
* S-415: No se puede modificar un expediente cerrado.
* S-416: Portafirmas iniciaSolicitud: {0}
* S-417: Portafirmas guardaDocumento: {0}
* S-418: Portafirmas finalizaSolicitud: {0}
* S-419: Portafirmas ConsultaEstadoSolicitud: {0}
* S-420: Es necesario especificar un procedimiento y departamento tramitador válido.
* S-421: El evento ya pertenece al procedimiento y departamento tramitador especificados.
* S-422: Únicamente las aplicaciones eA pueden introducir los interesados en forma de mención.
* S-423: El evento de la bandeja de entrada no se encuentra en estado {0}.
* S-424: El evento de la bandeja de entrada no se encuentra en fase {0}.
* S-425: Fallo al dar de alta la carpeta en el expediente.
* S-426: El/los documento(s) ya ha(n) sido incorporado(s) al expediente, se ha rechazado/anulado su firma o no se encuentran asociados a la solicitud de firma.
* S-427: Las aplicaciones sectoriales sólo pueden modificar eventos de tipo solicitud o trámite.
* S-428: Las aplicaciones sectoriales no pueden modificar eventos ya iniciados.
* S-429: El justificante especificado no se encuentra en el maestro de documentos.
* S-430: Sólo se permite presentar para un procedimiento sujeto a tasas si tiene un evento en fase PAGADO SIN VERIFICAR, PAGADO, EXENTO DE PAGO o PAGO BONIFICADO.
* S-431: Se requiere aportar la referencia a un documento de clase AN54 (escritura de apoderamiento/poder de representación).
* S-432: Portafirmas RecuperaContenidoDocumento: {0}
* S-433: No se permite registrar tasas en un evento asociado a un documento exento de pago.
* S-434: El número de tasas y/o la suma de los importes no pueden ser inferiores a los que ya tiene asignados el evento.
* S-435: No se acepta pago por vulnerar datos mínimos o condiciones importe de tasa (no puede ser negativo y solo puede ser cero si el pago es bonificado).
* S-436: La definición del procedimiento o servicio no cubre los metadatos mínimos obligatorios para expediente ENI.
* S-437: Portafirmas RecuperaInformacionBasicaDocumento: {0}
* S-438: eCertificados: {0}
* S-439: Registr@-RM: codigoEstadoHttp={0} ; resultado={1} ; mensaje={2}
* S-440: SNMC solicitarNotificacion: codigoSolicitud={0} ; codigoEstado={1} ; fechaEstado={2} ; resultMajor={3} ; resultMinor={4} ; resultMessage={5}
* S-441: SNMC solicitarEstadoNotificacion: codigoSolicitud={0} ; codigoEstado={1} ; fechaEstado={2} ; resultMajor={3} ; resultMinor={4} ; resultMessage={5}


**S-5xx Error interno de Sandra**

* S-500: Error interno de Sandra.
* S-501: Error interno de Sandra: la inconsistencia de los datos impide la terminación normal de la operación.
* S-502: Error interno de Sandra: operación interrumpida para evitar duplicidad de datos.
* S-503: Error interno de Sandra: sincronización necesaria, la terminación anormal de la operación ha generado inconsistencias.));
