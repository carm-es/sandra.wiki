La relación de la notificacion con el expediente electrónico en SANDRA es la siguiente:
 
En `envioNotificación` se indica el documento ENI a notificar (y anexos) de un determinado expediente.
El servicio de notificaciones envía la notificación con dichos documentos y además:
* Genera un evento del notificación con el estado “enviado”. 
* Da de alta el documento “acuse de envío” en el expediente.

Se devuelve:

* referenciaOrigen: String  Referencia de la notificación 
* evento:	String 	Número de evento obtenido de SANDRA@bandejaAltaEvento 
* ubicación: Ubicación 	Conjunto de datos de ubicación 
 
El código de evento sería suficiente para vincular la notificación con vuestra gestión.
La ubicación la habéis pasado vosotros (procedimiento, departamento tramitador, expediente, carpeta)
 
Posteriormente, la notificación es aceptada, rehusada, caducada etc… 

El servicio de Notificaciones, cuando detecta esto:
 • Modificará el evento con la fecha y estado correspondiente (por ejemplo: notificación aceptada, reusada). Lo cambiar a descargado = false para que os enteréis del cambio de estado.
• Además, dará de alta en el expediente el documento “acuse de recibo” correspondiente vinculado al evento.
 
 
Las aplicaciones se enteran de los cambios de estado de las notificaciones a través de la bandeja, que es donde se concentran todos los eventos relacionados con expedientes electrónicos, independientemente del servicio que lo genera. No hay que consultar al servicio de notificaciones ni tenéis que implementar un servicio advisor.
 
 
Aquí se pueden ver los estados y fases asociados a la notificación.
https://gitlab.carm.es/SIAC/PAECARM/sandra/-/wikis/comunes/Eventos
 
 
En la nueva notificación se incluye el DIR3 o DIRe opcional.
 
DIRe es el directorio común de empresas, similar al DIR3 que  es directorio de unidades de la administración. 
En la notificación habrá que indicar un DIR3 si se notifica a una administración o un dirE si se notifica a una empresa.
 
Aun no es obligatorio su uso en la notificación (por eso es opcional), pero está preparado para cuando lo sea. También habrá que pedirlo en los formularios, etc.. 
 
Las empresas grandes y la administración tienen el mismo problema. Cuando se notifica a la persona jurídica (por ejemplo, la CARM) ¿a quién deber llegar la notificación). ¿Cuándo se notifica al Corte Ingles quien lo recibe?. Hay cientos de tributos autonómicos o locales que los gestionan en cada centro. El campo sirve para complementar CIF y que la notificación llegue a quien debe.
 
En un futuro se pondrá obligatorio para la administración y probablemente para las empresas.
 
