README – Documentación de cambios realizados

1.  Descripción general

Se recibió un modelo de datos para Power BI construido a partir de
archivos Excel con un esquema tipo estrella.

Fuentes de datos entregadas: 
- FactArriendos.xlsx 
- DimClientes.xlsx 
-DimPeliculas.xlsx

Tablas dentro del modelo Power BI:

Tabla de hechos: 
- Datos (proveniente de FactArriendos.xlsx)

Tablas de dimensión: 
- Clientes (desde DimClientes.xlsx) 
- Peliculas
(desde DimPeliculas.xlsx) 
- Calendario (desde script proporcionado)

El modelo original presentaba problemas en cálculos temporales,
seguridad y visualización, los cuales fueron corregidos en la versión
modificada.

2.  Archivos del proyecto

-   caso_migracion.pbip → versión original entregada

3.  Origen de los datos

Archivos fuente: 
-DimClientes.xlsx → dimensión de clientes 
-DimPeliculas.xlsx → dimensión de películas 
-FactArriendos.xlsx → tabla de hechos de arriendos

Tipo de modelo: Esquema tipo estrella

Tabla de hechos central: - Datos (FactArriendos)

Dimensiones conectadas: - Clientes - Peliculas - Calendario

4.  Cambios realizados

4.1 Carga de tabla calendario Se cargó la tabla Calendario utilizando el
script proporcionado en el caso.

Problema en la versión original: 
- No existía una tabla de fechas activa. 
- No funcionaban las comparaciones de año anterior.

Acción realizada: 
- Se cargó el script de calendario en Power Query. 
- Se integró la tabla al modelo semántico.

4.2 Relación entre tablas Se creó la relación: 
Calendario[Date] →Datos[Fecha_Arriendo]

Motivo: Permitir el uso correcto de funciones de inteligencia de tiempo.

4.3 Validación de medida principal Se validó la medida:

Total Arriendos = SUMX( Datos, Datos[Valor Arriendo Diario] * Datos[Días Arriendo] )

Resultado: El total coincide con los datos del Excel.

4.4 Corrección de cálculo de año anterior Se implementó la medida:

Problema original: El gráfico no mostraba correctamente el valor del año
anterior.

Resultado: Comparación temporal funcionando correctamente.

4.5 Corrección de rol de seguridad (RLS) Se detectó un problema en la
configuración del rol de seguridad.

Problema en la versión original: 
- Filtro incorrecto. 
- Valor no coincidía con los datos reales.

Acción realizada: Se corrigió el filtro utilizando la expresión:
UPPER(TRIM(Datos[Nombre Categoría])) = “NORMAL”

Resultado: - El rol filtra correctamente los datos. - La seguridad a
nivel de fila funciona como se espera.

4.6 Construcción de dashboard de referencia Se construyó el dashboard
siguiendo el diseño solicitado.

Elementos implementados: KPIs superiores: 
- Total Arriendos 
- Promedio Arriendos 
- Cantidad de Arriendos

Filtros: 
- Género 
- Año

Visualizaciones: 
- Gráfico de torta por categoría. 
- Gráfico de barras con comparación de año anterior. 
- Tabla detallada por comuna y género.

4.7 Migración a nuevo Look & Feel (Version UI) Se realizó la
actualización visual solicitada.

Acciones realizadas: 
- Se creó una nueva página llamada “Version UI”. 
- Se simplificó la página original. 
- Se rediseñó el layout según la maqueta.

Mejoras aplicadas: 
- Organización clara de KPIs en la parte superior. 
- Distribución equilibrada de gráficos. 
- Consistencia visual en colores y tipografías. 
- Layout limpio y legible.

5.  Ajustes en el modelo semántico

Estructura final del modelo:

Tabla de hechos: 
- Datos (FactArriendos)

Tablas de dimensión: 
- Clientes 
- Peliculas 
- Calendario 
- Tabla Dólar

Tabla técnica: 
- Medidas (contiene las medidas DAX)

Relaciones principales:

Calendario[Date] → Datos[Fecha_Arriendo] 
Clientes[RUT] → Datos[RUT]
Peliculas[Id_Pelicula] → Datos[Id_Pelicula]

Resultado: - Modelo tipo estrella. - Relaciones uno a muchos
correctamente definidas. - Medidas centralizadas en tabla técnica.

6.  Recursos proporcionados en el caso

Archivos de recursos: 
- resources/referente.png → maqueta visual del dashboard. 
- resources/Script Calendario.txt → script de Power Query
para la tabla calendario.

Ambos fueron utilizados en la versión final del modelo.

7.  Resultado final

En la versión modificada: 
- El modelo soporta inteligencia de tiempo. 
- El cálculo de año anterior funciona correctamente. 
- El rol de seguridad está operativo. 
- El dashboard coincide con el diseño de referencia. 
- Se implementó la página Version UI. 
- El modelo quedó estructurado como esquema estrella.

