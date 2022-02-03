Los siguientes índices elastic contiene codificaciones que pueden ser utilizadas libremente por las aplicaciones sectoriales

**Codificaciones comunes:**

* Tipo 0 Países
* Tipo 1 Provincias
* Tipo 2 Municipios
* Tipo 3 Localidades
* Tipo 4 Materias
* Tipo 5 Familias
* Tipo 6 Tipos de vía
* Tipo 8 Fases de evento
* Tipo 9 Tipos de persona
* Tipo 11 Festivos por Municipio

> Por ejemplo, información Tipos de vía\
> <https://elastic.carm.es/comunes/datos_generales/_search?size=10000&pretty=true&q=tipo:6>

**Datos de Gesper**

Información orgánica Gesper empleada en Dexel (orgánica aplanada hasta nivel de servicio).

> Por ejemplo, Orgánica Dexel completa\
> <https://elastic.carm.es/departamento/gesper/_search?pretty=true&size=3000>

**Datos de DIR3:**

Información orgánica DIR3 de todo el Estado. Procede de la sincronización con el Registro.

> Por ejemplo:\
> <https://elastic.carm.es/directorio/dir3/_search?pretty=true&size=10000>

Algunas consideraciones sobre las llamadas:

* Todas las consultas son <https://elastic.carm.es/.../_search>?... es decir solo se permiten consultas.
* Las consultas a elastic pueden lanzarse con GET o POST y ser tan complejas como se quieran.
* Con el parámetro size limitas el nº de “registros” devueltos.
* Con el parámetro pretty formateas el Json devuelto.