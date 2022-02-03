Los datos asociados a cada procedimiento se pueden revisar accediendo a DEXEL (en modo consulta solo se requiere certificado electrónico).  
También se pueden consultar desde un índice elastic lo que puede ser útil para las aplicaciones. 

Todas las consultas son https://elastic.carm.es/.../_search?... es decir solo se permiten consultas.

Solo se incluyen los cambios validados por el SAC (en aquellos casos que requieren validación).

> Ejemplo: Información procedimiento 7 https://elastic.carm.es/dexel/procedimientos/_search?pretty=true&q=id:7 

Algunas consideraciones sobre las llamadas:
* Las consultas a elastic pueden lanzarse con GET o POST y ser tan complejas como se quieran.
* Con el parámetro size limitas el nº de “registros” devueltos.
* Con el parámetro pretty formateas el Json devuelto.

