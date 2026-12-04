
# Fichas técnicas de las bases de datos

## Lectura en Chile: La paradoja de la lectura femenina

**Integrantes:** Jacinta Bulnes y Sofía Martínez.

## 1. Presentación

Para el desarrollo de nuestra webstory trabajamos con tres bases de entrada, construidas a partir de los resultados de PISA y las encuestas nacionales de comportamiento lector de 2014 y 2024.

Nuestra investigación comenzó con el análisis de las brechas de género en comprensión lectora y posteriormente se orientó hacia la exploración de los hábitos lectores de las jóvenes chilenas.

Mediante Python y Google Colab realizamos procedimientos de selección, reorganización, filtrado, ponderación, comparación y análisis de datos.

Es importante distinguir entre las estimaciones previamente procesadas de PISA y los registros individuales de las encuestas de comportamiento lector. En estas últimas pudimos desarrollar nuestros propios indicadores a partir de las respuestas de los encuestados.

## 2. Inventario de las bases de entrada

| Archivo | Observaciones | Variables |
|---|---:|---:|
| pisa_chile_lectura_2012_2022.csv | 48 | 13 |
| lectura_ocio_2014_2024.csv | 7.787 | 11 |
| enpccl_2024_lectura.csv | 12.263 | 34 |

Cada base cuenta con un diccionario de variables que permite consultar el significado de sus campos y los criterios utilizados en su preparación.

## 3. Base de resultados PISA

**Archivo:** `pisa_chile_lectura_2012_2022.csv`.

- Fuente: Programa para la Evaluación Internacional de Estudiantes (PISA), OCDE.
- Cobertura geográfica: Chile.
- Población: estudiantes de 15 años evaluados por PISA.
- Ciclos disponibles: 2012, 2015, 2018 y 2022.
- Formato: CSV.
- Observaciones: 48.
- Variables: 13.
- Unidad de observación: estimación agrupada por año, sexo y categoría socioeconómica.

### 3.1. Variables

| Variable | Descripción |
|---|---|
| anio_pisa | Año de evaluación. |
| sexo | Sexo registrado en la base. |
| quintil_escs_chile | Quintil socioeconómico según el índice ESCS. |
| n_estudiantes | Cantidad de estudiantes considerados en la estimación. |
| estudiantes_representados | Población estudiantil representada. |
| puntaje_lectura_promedio | Puntaje promedio en comprensión lectora. |
| error_estandar_puntaje | Error estándar del puntaje promedio. |
| ic95_puntaje_inferior | Límite inferior del intervalo de confianza del puntaje. |
| ic95_puntaje_superior | Límite superior del intervalo de confianza del puntaje. |
| porcentaje_bajo_nivel_2 | Porcentaje de estudiantes bajo el nivel 2. |
| error_estandar_porcentaje | Error estándar del porcentaje estimado. |
| ic95_porcentaje_inferior | Límite inferior del intervalo de confianza del porcentaje. |
| ic95_porcentaje_superior | Límite superior del intervalo de confianza del porcentaje. |

### 3.2. Procesamiento

Seleccionamos los cinco quintiles socioeconómicos y reorganizamos las estimaciones según año y sexo.

Calculamos las brechas de género restando el puntaje masculino al femenino.

Un resultado positivo indica una ventaja femenina estimada, mientras que un resultado negativo indica una ventaja masculina estimada.

También calculamos las variaciones de puntaje y los cambios en el porcentaje de estudiantes bajo el nivel 2 entre distintos ciclos.

### 3.3. Tablas de resultados

| Archivo | Filas | Columnas | Contenido |
|---|---:|---:|---|
| tabla_puntajes.csv | 10 | 10 | Puntajes promedio y variaciones entre ciclos. |
| analisis_cambios.csv | 10 | 6 | Cambios de puntaje entre 2018 y 2022. |
| tabla_nivel2.csv | 10 | 10 | Porcentajes bajo el nivel 2 y variaciones. |
| analisis_nivel2.csv | 10 | 6 | Cambios en los porcentajes bajo el nivel 2. |
| tabla_errores.csv | 10 | 6 | Errores estándar de los puntajes. |
| errores_nivel2.csv | 10 | 6 | Errores estándar de los porcentajes. |

### 3.4. Principales resultados

Entre 2012 y 2022, la brecha de género se redujo en los cinco quintiles socioeconómicos.

El tercer quintil presentó un comportamiento especialmente llamativo entre 2018 y 2022:

| Indicador | 2018 | 2022 |
|---|---:|---:|
| Puntaje femenino | 461,4 | 445,7 |
| Puntaje masculino | 438,8 | 448,8 |
| Brecha de género | 22,6 | -3,1 |
| Mujeres bajo el nivel 2 | 24,7% | 34,6% |
| Hombres bajo el nivel 2 | 38,6% | 33,5% |

Los cambios observados nos permitieron cuestionar si la disminución de una brecha necesariamente representa una mejora en los aprendizajes.

### 3.5. Incertidumbre estadística

Revisamos los errores estándar y los intervalos de confianza disponibles para las estimaciones del tercer quintil.

| Año | Sexo | Puntaje | Error estándar |
|---|---|---:|---:|
| 2018 | Hombre | 438,76 | 4,99 |
| 2018 | Mujer | 461,37 | 4,97 |
| 2022 | Hombre | 448,84 | 4,92 |
| 2022 | Mujer | 445,70 | 5,98 |

Los intervalos de confianza individuales de los puntajes masculinos y femeninos se superponen en 2022.

Esta revisión no constituye una prueba formal de significancia de la brecha ni de su variación entre ciclos.

No reconstruimos las estimaciones originales mediante los microdatos de PISA ni incorporamos todos los componentes de incertidumbre necesarios para realizar comparaciones inferenciales, incluido el error de enlace.

Por lo tanto, presentamos los resultados como diferencias descriptivas y no afirmamos que la inversión de la brecha sea estadísticamente significativa.

## 4. Base de evolución de los hábitos lectores

**Archivo:** `lectura_ocio_2014_2024.csv`.

**Fuentes:**

- Encuesta de Comportamiento Lector 2014 (ECL).
- Encuesta Nacional de Participación Cultural y Comportamiento Lector 2024 (ENPCCL).

- Cobertura geográfica: población urbana de Chile.
- Años: 2014 y 2024.
- Formato: CSV.
- Observaciones: 7.787.
- Variables: 11.
- Unidad de observación: persona encuestada.

### 4.1. Variables

| Variable | Descripción |
|---|---|
| anio_encuesta | Año de la encuesta. |
| id_persona | Identificador de la persona encuestada. |
| sexo | Sexo registrado. |
| tramo_edad | Tramo etario. |
| nivel_educacional_agrupado | Categoría de nivel educacional. |
| nivel_socioeconomico | Clasificación socioeconómica disponible. |
| libros_ocio_12_meses | Cantidad declarada de libros leídos por ocio durante los últimos doce meses. |
| tramo_libros_ocio | Categoría según cantidad de libros leídos. |
| factor_expansion_persona | Ponderador de la persona encuestada. |
| estrato | Estrato del diseño muestral. |
| conglomerado | Identificador del conglomerado muestral. |

### 4.2. Selección de la población analizada

Para la comparación presentada en la webstory seleccionamos:

- Jóvenes de 15 a 19 años.
- Residentes en zonas urbanas.
- Personas que declararon una cantidad positiva y válida de libros leídos por ocio durante los últimos doce meses.
- Registros con factores de expansión positivos.

La muestra seleccionada quedó compuesta por:

| Año | Hombres | Mujeres | Total |
|---|---:|---:|---:|
| 2014 | 65 | 79 | 144 |
| 2024 | 223 | 259 | 482 |

Estas cantidades corresponden a personas efectivamente encuestadas y no a estimaciones de población.

### 4.3. Ponderación de los datos

Utilizamos los factores de expansión de cada encuesta para calcular los indicadores.

El promedio ponderado se obtuvo multiplicando la cantidad de libros declarada por cada persona por su factor de expansión, sumando estos productos y dividiendo el resultado por la suma de los factores de expansión.

Para calcular la mediana ponderada, ordenamos las cantidades de libros y acumulamos sus ponderadores hasta alcanzar el 50% del peso total.

Los porcentajes ponderados se calcularon dividiendo la suma de los factores de expansión del grupo de interés por la suma de los factores de expansión de la población seleccionada.

### 4.4. Promedio y mediana

**Archivo:** `tabla_ocio_jovenes.csv`.

- Observaciones: 4.
- Columnas: 5.
- Indicadores: promedio ponderado, mediana ponderada y cantidad de encuestados.

| Año | Sexo | Promedio ponderado | Mediana ponderada | Encuestados |
|---|---|---:|---:|---:|
| 2014 | Hombre | 3,07 | 2 | 65 |
| 2014 | Mujer | 5,41 | 4 | 79 |
| 2024 | Hombre | 3,96 | 2 | 223 |
| 2024 | Mujer | 9,66 | 3 | 259 |

El promedio femenino aumentó un 78,4%, mientras que la mediana disminuyó de cuatro a tres libros.

Este resultado constituye uno de los principales hallazgos de nuestra investigación.

### 4.5. Distribución de los libros leídos

**Archivo:** `tabla_distribucion_ocio_jovenes.csv`.

- Observaciones: 5.
- Columnas: 5.
- Unidad de medida: porcentaje ponderado.

La tabla original agrupa a los lectores en cinco categorías:

- 1 a 2 libros.
- 3 a 5 libros.
- 6 a 10 libros.
- 11 a 20 libros.
- 21 libros o más.

Para facilitar la interpretación en la webstory, reunimos estas categorías en tres grupos.

| Cantidad de libros | Mujeres 2014 | Mujeres 2024 |
|---|---:|---:|
| 1 a 2 libros | 27,6% | 35,7% |
| 3 a 10 libros | 66,4% | 47,4% |
| 11 libros o más | 6,0% | 16,9% |

Esta comparación permitió identificar cambios en ambos extremos de la distribución.

### 4.6. Concentración del volumen de lectura

**Archivo:** `tabla_concentracion_lectora.csv`.

Para profundizar en el comportamiento del promedio, calculamos qué proporción de lectores declaró haber leído más de 24 libros durante el último año.

Posteriormente, calculamos qué porcentaje del volumen total estimado de libros correspondía a este grupo.

La proporción de lectores intensivos se obtuvo dividiendo la suma de sus factores de expansión por la suma de los factores de expansión de todos los lectores seleccionados.

La concentración del volumen de lectura se obtuvo dividiendo la suma ponderada de libros del grupo intensivo por la suma ponderada de libros de todos los lectores seleccionados.

| Sexo | Lectores sobre 24 libros | Proporción ponderada de lectores | Proporción del volumen de libros |
|---|---:|---:|---:|
| Mujer | 12 | 5,92% | 49,92% |
| Hombre | 5 | 1,12% | 10,24% |

Resultados correspondientes a 2024.

También exploramos el umbral de más de 50 libros anuales.

Entre las mujeres, seis encuestadas superaron ese umbral. Representan aproximadamente el 2,71% de las lectoras seleccionadas y concentran el 39,11% del volumen estimado de libros.

Los resultados de concentración se refieren exclusivamente a la población seleccionada de lectores por ocio, no al conjunto de jóvenes de Chile.

### 4.7. Análisis de sensibilidad

**Archivo:** `tabla_sensibilidad.csv`.

- Observaciones: 4.
- Columnas: 10.

Para observar cuánto influyen las cantidades más elevadas en el promedio, construimos dos escenarios hipotéticos:

- Contabilizar un máximo de 50 libros por persona.
- Contabilizar un máximo de 24 libros por persona.

Aplicamos los mismos límites a ambas encuestas.

El procedimiento consiste en reemplazar, únicamente para el ejercicio, cada cantidad que supera el límite por el valor máximo correspondiente.

No eliminamos personas ni modificamos sus factores de expansión.

| Escenario | Promedio femenino 2014 | Promedio femenino 2024 | Crecimiento |
|---|---:|---:|---:|
| Sin límite | 5,41 | 9,66 | 78,4% |
| Máximo de 50 libros | 5,41 | 7,24 | 33,7% |
| Máximo de 24 libros | 5,39 | 6,26 | 16,1% |

El crecimiento porcentual se calculó utilizando los valores originales de los promedios, antes de redondearlos.

Este procedimiento permitió observar que el aumento del promedio persiste, aunque su magnitud disminuye considerablemente cuando se reduce la influencia de las cantidades más elevadas.

### 4.8. Comprobaciones adicionales

Como parte de la revisión de los resultados, exploramos la influencia de la observación con mayor aporte ponderado al volumen de libros de las lectoras jóvenes de 2024.

Al excluirla únicamente como ejercicio de comprobación, el promedio femenino disminuyó de 9,66 a aproximadamente 8,35 libros.

También revisamos la disponibilidad de los factores de expansión, estratos y conglomerados en las muestras seleccionadas.

Calculamos el tamaño efectivo de muestra según la aproximación de Kish, considerando la desigualdad de los ponderadores.

Estos procedimientos se utilizaron como comprobaciones complementarias y no reemplazan una estimación de varianza que incorpore completamente el diseño muestral de las encuestas.

### 4.9. Limitaciones

Las encuestas de 2014 y 2024 presentan diferencias metodológicas y corresponden a muestras independientes.

Los indicadores analizados se restringen a lectores por ocio con cantidades positivas y válidas.

Por lo tanto, el aumento del promedio no debe interpretarse como un aumento equivalente de la lectura entre todos los jóvenes del país.

Las cantidades de libros son declaradas por los propios encuestados y pueden estar sujetas a errores de recuerdo o estimación.

Los resultados de concentración dependen de un número reducido de observaciones, por lo que deben interpretarse con cautela.

No realizamos pruebas inferenciales completas para determinar la significancia estadística de los cambios entre ambas encuestas.

## 5. Base de comportamiento lector 2024

**Archivo:** `enpccl_2024_lectura.csv`.

- Fuente: Encuesta Nacional de Participación Cultural y Comportamiento Lector 2024.
- Cobertura: población urbana de Chile.
- Población de la base: personas de 15 años o más.
- Observaciones: 12.263.
- Variables: 34.
- Formato: CSV.
- Unidad de observación: persona encuestada.

Para las visualizaciones de la webstory seleccionamos el grupo de 15 a 29 años.

### 5.1. Principales variables utilizadas

| Variable | Descripción |
|---|---|
| sexo | Sexo registrado. |
| grupo_edad | Grupo etario. |
| nivel_socioeconomico | Clasificación socioeconómica del hogar. |
| frecuencia_libros | Frecuencia declarada de lectura de libros. |
| motivo_principal_lectura | Principal motivación declarada para leer. |
| acuerdo_ritmo_lectora | Respuesta relacionada con el ritmo de lectura. |
| acuerdo_comprension_lectora | Respuesta relacionada con la comprensión lectora. |
| acuerdo_concentracion_lectora | Respuesta relacionada con la concentración. |
| acuerdo_paciencia_lectora | Respuesta relacionada con la paciencia al leer. |
| acuerdo_vision_lectora | Respuesta relacionada con la visión durante la lectura. |
| factor_expansion_persona | Ponderador individual. |
| estrato | Estrato del diseño muestral. |
| conglomerado | Identificador del conglomerado muestral. |

Las restantes variables y sus categorías se encuentran descritas en el diccionario de la base.

### 5.2. Frecuencia lectora

**Archivo:** `tabla_jovenes.csv`.

- Observaciones: 6.
- Columnas: 5.
- Unidad de medida: porcentaje ponderado.

Agrupamos las respuestas válidas sobre frecuencia de lectura de libros en tres categorías:

- Lectores frecuentes: leen al menos una vez a la semana.
- Lectores ocasionales: leen con una frecuencia inferior a una vez por semana.
- Personas que declaran no leer libros.

Excluimos las respuestas no válidas y utilizamos los factores de expansión correspondientes.

| Nivel socioeconómico | Mujeres lectoras frecuentes | Hombres lectores frecuentes |
|---|---:|---:|
| Alto | 55,2% | 53,2% |
| Medio | 52,4% | 39,9% |
| Bajo | 44,8% | 38,5% |

Los resultados muestran que las mujeres presentan una mayor frecuencia lectora declarada en los tres niveles socioeconómicos.

### 5.3. Motivaciones lectoras

**Archivo:** `tabla_motivos_jovenes.csv`.

- Observaciones: 6.
- Columnas: 9.
- Unidad de medida: porcentaje ponderado.

Utilizamos la variable correspondiente a la motivación principal para leer.

El indicador considera a personas con respuestas válidas a esta pregunta y se refiere a distintos tipos de textos, no exclusivamente libros.

En la webstory destacamos dos motivaciones:

| Motivación principal | Mujeres | Hombres |
|---|---:|---:|
| Gusto personal | 42,0% | 30,5% |
| Estudios, aprendizaje u obtención de información | 47,7% | 56,4% |

Resultados correspondientes a jóvenes de 15 a 29 años de nivel socioeconómico medio.

### 5.4. Dificultades lectoras autopercibidas

**Archivo:** `tabla_percepcion_jovenes.csv`.

- Observaciones: 6.
- Columnas: 7.
- Unidad de medida: porcentaje ponderado.

Seleccionamos cinco dimensiones relacionadas con la autopercepción lectora.

Recodificamos las respuestas de desacuerdo y mucho desacuerdo con las afirmaciones sobre las capacidades lectoras como indicadores de dificultades declaradas.

Para calcular los porcentajes utilizamos las respuestas válidas de cada dimensión y los factores de expansión positivos.

| Dificultad | Mujeres | Hombres |
|---|---:|---:|
| Comprensión | 11,2% | 10,6% |
| Concentración | 18,2% | 24,6% |
| Paciencia | 16,1% | 24,0% |
| Ritmo | 5,2% | 9,0% |
| Visión | 13,1% | 7,5% |

Resultados correspondientes a jóvenes de 15 a 29 años de nivel socioeconómico medio.

Estos resultados nos permitieron observar que, pese a presentar indicadores favorables de frecuencia y motivación lectora, las mujeres no declaran una ventaja igualmente clara en comprensión.

### 5.5. Limitaciones

Los niveles socioeconómicos de esta encuesta corresponden a una clasificación distinta del índice ESCS utilizado por PISA.

Por lo tanto, el nivel socioeconómico medio no equivale directamente al tercer quintil de PISA.

Las dificultades lectoras corresponden a percepciones personales y no a evaluaciones objetivas de competencias.

Las personas encuestadas tampoco corresponden necesariamente a los estudiantes evaluados por PISA.

## 6. Relación entre las bases y las visualizaciones

| Visualización | Tabla de respaldo |
|---|---|
| Evolución de las brechas de género | tabla_puntajes.csv |
| Evolución de los puntajes | tabla_puntajes.csv |
| Estudiantes bajo el nivel 2 | tabla_nivel2.csv |
| Frecuencia lectora | tabla_jovenes.csv |
| Motivaciones lectoras | tabla_motivos_jovenes.csv |
| Promedio y mediana | tabla_ocio_jovenes.csv |
| Distribución de libros leídos | tabla_distribucion_ocio_jovenes.csv |
| Concentración del volumen de lectura | tabla_concentracion_lectora.csv |
| Ejercicio de sensibilidad | tabla_sensibilidad.csv |
| Dificultades lectoras | tabla_percepcion_jovenes.csv |

El esquema de los quintiles cumple una función explicativa.

Los collages de portadas literarias son recursos ilustrativos y no corresponden a información extraída de las encuestas.

## 7. Bases exploradas y decisiones editoriales

Durante el semestre trabajamos también con una serie histórica de los resultados nacionales de PISA y con otras tablas relacionadas con las dificultades lectoras según nivel socioeconómico.

Decidimos no incorporar todas estas visualizaciones en la versión definitiva, porque buscábamos construir un recorrido más enfocado en nuestra pregunta de investigación.

La serie histórica nacional y las tablas complementarias forman parte del proceso de exploración, pero no constituyen los principales insumos de la webstory definitiva.

No utilizamos resultados correspondientes a PISA 2025, debido a que su procedencia y publicación oficial no fueron verificadas durante nuestra investigación.

## 8. Código y reproducibilidad

El procesamiento fue realizado mediante Python y Pandas en Google Colab.

[Notebook definitivo de investigación](../codigo/Investigacion_lectura_Chile.ipynb)

En el notebook se documentan los procedimientos de carga de archivos, selección de variables, filtros, ponderaciones, cruces, cálculos y exportación de resultados.

Para ejecutar nuevamente el notebook es necesario disponer de las tres bases de entrada y sus respectivos diccionarios.

Las visualizaciones fueron implementadas mediante Altair, SVG, HTML y JavaScript.

- [Código HTML de la webstory](../../../docs/index.html)
- [Visualización de Altair](../../../docs/brechas_pisa_altair.html)
- [Webstory publicada](https://jacintabulnes.github.io/pisa-chile-educacion/)

## 9. Fuentes de información

### PISA

- [Programa PISA — OCDE](https://www.oecd.org/en/about/programmes/pisa.html)

### Encuesta de Comportamiento Lector 2014

- [Base de datos](https://plandelectura.cultura.gob.cl/wp-content/files_mf/1557520923BaseMaestraECL2014.sav)
- [Manual de análisis de datos](https://plandelectura.cultura.gob.cl/wp-content/uploads/2015/04/ManualAnalisisdeDatos.pdf)

### Encuesta Nacional de Participación Cultural y Comportamiento Lector 2024

- [Base de datos](https://www.cultura.gob.cl/wp-content/uploads/2025/08/enpccl_puf.dta)
- [Diccionario de variables](https://observatorio.cultura.gob.cl/wp-content/uploads/2025/10/Diccionario-de-Variables-ENPCCL-2024.pdf)
- [Manual de usuario](https://observatorio.cultura.gob.cl/wp-content/uploads/2025/10/Manual-de-Usuario-de-la-BBDD-ENPCCL-2024.pdf)

## 10. Consideraciones finales

El procesamiento de las bases nos permitió identificar resultados que no eran visibles al observar únicamente las brechas de género o los promedios de libros leídos.

En particular, encontramos que el aumento del promedio femenino de libros convive con una disminución de la mediana y una concentración importante del volumen de lectura.

Sin embargo, las fuentes utilizadas estudian poblaciones distintas y presentan diferencias metodológicas.

Por esta razón, nuestra investigación tiene un carácter exploratorio y descriptivo. Los resultados permiten plantear preguntas sobre los hábitos lectores y la comprensión lectora, pero no establecer relaciones causales entre ambos fenómenos.

## 11. Respaldo de las bases de entrada


Para facilitar la revisión y reproducción de la investigación, incorporamos las bases de entrada, sus diccionarios y los resultados del procesamiento dentro de la Entrega 06.

- [Bases de entrada y diccionarios](bases_entrada/)
- [Resultados del procesamiento](resultados_webstory_definitivo/)
- [Análisis complementarios y comprobaciones](analisis_complementarios/)
- [Notebook definitivo](../codigo/Investigacion_lectura_Chile.ipynb)
- [Repositorio general del proyecto](https://github.com/Jacintabulnes/pisa-chile-educacion)


## 12. Revisión final

Durante el desarrollo de la webstory revisamos el funcionamiento de los gráficos interactivos, los selectores y la carga de imágenes.

También contrastamos las principales cifras del reportaje con las tablas obtenidas mediante el procesamiento de los datos.

Después de publicar los cambios definitivos, corresponde comprobar nuevamente el funcionamiento de la webstory, sus enlaces y la disponibilidad de los archivos de respaldo.
