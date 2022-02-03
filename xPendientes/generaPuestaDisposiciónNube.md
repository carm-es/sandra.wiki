
El **PROTOCOLO DE REMISIÓN EN LA NUBE** es el mecanismo para el intercambio de expedientes electrónicos en formato ENI (Esquema Nacional de Interoperabilidad) entre dos administraciones públicas cualesquiera, sean estas administrativas o judiciales. Se puede descargar [**aquí**](https://administracionelectronica.gob.es/ctt/resources/Soluciones/323/Descargas/Protocolo%20RemisionNube-v1-16.docx?idIniciativa=323&idElemento=11975).

Técnicamente consiste en un INSIDE en la nube que actúa como concentrador de expedientes para el intercambio entre administraciones. Las aplicaciones emisoras o receptoras pueden acceder a través de servicios SOAP o directamente a través del cliente WEB (https://inside.seap.minhap.es/ ).  

En el caso de la CARM  aún estamos usando el interfaz web para la remisión de expedientes, y aunque este momento solo lo hacemos con Justicia, lo podríamos hacer con cualquiera otra (esto mejor cuando lo integremos a través de los servicios web de SANDRA)

Este servicio se puede plantear en dos fases:


1.  Que desde SANDRA solo se traslade una copia del expediente desde  a INSIDE en la NUBE. Los gestores que tienen acceso a INSIDE en la nube remiten el expediente a la otra administración. Permite revisar el expediente antes de su remisión.

> Se puede remitir a justicia o a cualquier otra administración. En todo caso la administración receptora tiene que estar dada de alta en INSIDE en la NUBE. La puesta a disposición se hace en este caso  enviándo (desde el propio INSIDE en la nube) las credenciales de acceso.

2. Desde SANDRA además de trasladar la copia se hace la remisión del expediente. Esto tienen la dificultad de que actualmente la remisión a justicia es distinta del resto de administraciones y la complejidad del servicio parece alta.


