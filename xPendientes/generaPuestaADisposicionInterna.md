Se plantea un servicio interno de puesta a disposición utilizando nuestro propio INSIDE (https://inside.carm.es/ ) y con la misma filosofía que el del estado. ver [`generaPuestaDisposiciónNube`](xPendientes/generaPuestaDisposiciónNube)


Cuando un departamento de la CARM quiera poner a disposición de otro un expediente, se le envían las credenciales. 

> Se ha añadido a la tabla ADAN.DEL_CLASE_DOCUMENTO_PARAMS el documento XDA100 donde guardar el fichero XML con con 'Clave de acceso para puesta a disposición'. Dicho fichero contiene las credenciales que se remiten al destinatario. 

El otro departamento puede acceder al expediente con el cliente web de nuestro INSIDE (si quieren hacerlo desde su aplicación, que lo dudo,  también se podría implementar más adelante los servicios, pero no en este contrato).

El cliente web de acceso a INSIDE estará modificado para permitir solo  la consulta por credenciales. No tiene sentido dar de alta en dicho INSIDE los DIR3 de la CARM (a nivel de dirección general) para hacer las puestas a disposición desde el propio INSIDE (como en el estado) ya que en la CARM los expedientes se gestionan a nivel de servicio.

El acceso al INSIDE local, por tanto, solo se realizaría para acceder a un expediente a partir de las credenciales remitidas.
