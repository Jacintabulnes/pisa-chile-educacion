# Fichas técnicas de las bases de datos

## 1. Presentación

Para el desarrollo de nuestra webstory, *Lectura en Chile: cuando cerrar las brechas no significa avanzar*, trabajamos con datos de PISA y encuestas nacionales sobre comportamiento lector.

El objetivo fue analizar la evolución de la comprensión lectora en Chile, considerando las diferencias de género y nivel socioeconómico, además de explorar los cambios en los hábitos lectores de los jóvenes.

A partir de las bases disponibles, realizamos un proceso de selección, limpieza, reorganización, comparación y análisis de datos mediante Python y Google Colab. Posteriormente, seleccionamos los resultados que mejor contribuían a responder nuestra pregunta de investigación.

## 2. Base de evolución histórica de PISA

**Nombre del archivo:** `pisa_chile_evolucion_2000_2025_limpia.csv`

- Fuente: Programa para la Evaluación Internacional de los Estudiantes (PISA), OCDE.
- Cobertura geográfica: Chile.
- Población: estudiantes de 15 años evaluados por PISA.
- Formato: CSV.
- Número de observaciones: 8.
- Número de variables: 6.
- Unidad de observación: ciclo de evaluación PISA.
- Período utilizado en la webstory: 2015-2022.

### Variables

| Variable | Descripción |
|---|---|
| anio | Año de aplicación de PISA. |
| puntaje_lectura | Puntaje promedio nacional en Lectura. |
| bajo_nivel_2_pct | Porcentaje de estudiantes bajo el nivel 2. |
| nivel_5_o_superior_pct | Porcentaje de estudiantes en el nivel 5 o superior. |
| desviacion_estandar | Medida de dispersión de los puntajes. |
| rango_interdecil | Diferencia entre los percentiles 90 y 10. |

### Procesamiento

La construcción de esta base comenzó con la revisión de distintas tablas estadísticas de PISA. Se seleccionaron los indicadores correspondientes a Chile y se reorganizaron en una única estructura, utilizando el año como identificador de cada observación.

Se estandarizaron los nombres de las variables y se eliminaron encabezados y elementos innecesarios. No se imputaron datos para los años sin información disponible.

### Uso en la webstory

Esta base se utilizó para construir la primera visualización, que presenta la evolución del rendimiento lector de Chile.

Los puntajes seleccionados fueron:

| Año | Puntaje original | Puntaje presentado |
|---|---:|---:|
| 2015 | 458,57 | 459 |
| 2018 | 452,27 | 452 |
| 2022 | 447,98 | 448 |

Estos resultados permiten contextualizar la investigación y mostrar que la disminución del rendimiento lector nacional comenzó antes de la pandemia.

### Limitaciones

La base permite identificar tendencias históricas, pero no establecer las causas de los cambios observados.

Aunque el archivo contiene una observación identificada como 2025, esta no fue incorporada a la webstory, debido a que su procedencia y publicación oficial no fueron verificadas.

## 3. Bases de PISA por género y nivel socioeconómico

**Fuente:** PISA, OCDE.

**Base de entrada:** `pisa_chile_lectura_2012_2022.csv`.

- Cobertura geográfica: Chile.
- Población: estudiantes de 15 años evaluados por PISA.
- Años disponibles: 2012, 2015, 2018 y 2022.
- Período principal de comparación: 2018-2022.
- Variables de segmentación: sexo y quintil socioeconómico.
- Formato de exportación: CSV.

Los quintiles socioeconómicos permiten dividir a los estudiantes en cinco grupos ordenados según su posición en el índice económico, social y cultural de PISA (ESCS). El primer quintil corresponde al grupo de menor nivel socioeconómico y el quinto al de mayor nivel socioeconómico.

Trabajamos con estimaciones previamente agrupadas. Nuestro procesamiento consistió en reorganizar estas estimaciones, calcular variaciones entre ciclos y comparar los resultados de los distintos grupos.

### 3.1. tabla_puntajes.csv

- Número de observaciones: 10.
- Número de columnas: 10.
- Indicador principal: puntaje promedio en Lectura.
- Unidad de medida: puntos PISA.

Contiene los puntajes promedio de hombres y mujeres de cada quintil para los cuatro ciclos analizados, junto con las variaciones entre distintos períodos.

La utilizamos para construir la visualización sobre las brechas de género según nivel socioeconómico.

El principal hallazgo fue que, entre 2018 y 2022, las mujeres del tercer quintil disminuyeron su puntaje de 461,4 a 445,7 puntos, mientras que los hombres aumentaron de 438,8 a 448,8 puntos.

### 3.2. analisis_cambios.csv

- Número de observaciones: 10.
- Número de columnas: 6.
- Período: 2018-2022.
- Unidad de medida: puntos PISA.

Esta tabla fue elaborada a partir de `tabla_puntajes.csv`.

Calculamos la diferencia entre el puntaje de 2022 y el de 2018 para cada combinación de sexo y quintil socioeconómico. Posteriormente, clasificamos los resultados según la dirección del cambio observado.

Este procedimiento permitió identificar que la disminución de la brecha de género en el tercer quintil no se produjo únicamente por una mejora de los hombres, sino también por una caída del rendimiento femenino.

### 3.3. tabla_nivel2.csv

- Número de observaciones: 10.
- Número de columnas: 10.
- Indicador principal: porcentaje de estudiantes bajo el nivel 2 de Lectura.
- Unidad de medida: porcentaje.

Esta tabla permite complementar el análisis de los puntajes promedio con información sobre los estudiantes que no alcanzan el nivel básico de desempeño definido por PISA.

Fue utilizada para construir la visualización sobre estudiantes bajo el nivel 2 y para respaldar la cifra destacada correspondiente a los hombres del primer quintil.

En 2022, el 49,8% de los hombres de ese quintil se encontraba bajo el nivel 2.

### 3.4. analisis_nivel2.csv

- Número de observaciones: 10.
- Número de columnas: 6.
- Período: 2018-2022.
- Unidad de variación: puntos porcentuales.

Esta tabla fue elaborada a partir de `tabla_nivel2.csv`.

Calculamos la diferencia entre los porcentajes de estudiantes bajo el nivel 2 de ambos años y clasificamos los resultados según su aumento o disminución.

En el tercer quintil, el porcentaje de mujeres bajo el nivel básico aumentó de 24,7% a 34,6%. La variación calculada con los valores originales, antes de redondearlos, fue de aproximadamente 10 puntos porcentuales.

Este resultado permitió profundizar el hallazgo central de nuestra investigación.

### 3.5. tabla_errores.csv

- Número de observaciones: 10.
- Número de columnas: 6.
- Indicador: error estándar de los puntajes promedio.
- Años: 2012, 2015, 2018 y 2022.

Esta tabla reorganiza los errores estándar disponibles en la base de entrada según año, sexo y quintil socioeconómico.

Su función es conservar información sobre la incertidumbre de las estimaciones de los puntajes.

### 3.6. errores_nivel2.csv

- Número de observaciones: 10.
- Número de columnas: 6.
- Indicador: error estándar de los porcentajes bajo el nivel 2.
- Años: 2012, 2015, 2018 y 2022.

Esta tabla reorganiza los errores estándar correspondientes a las estimaciones de estudiantes bajo el nivel básico de Lectura.

Al igual que el archivo anterior, se conserva como respaldo metodológico de la investigación.

### Limitaciones del análisis de PISA

Las comparaciones realizadas son descriptivas. No reconstruimos las estimaciones originales a partir de los microdatos individuales de PISA ni incorporamos el error de enlace entre ciclos.

Por esta razón, no afirmamos que las variaciones observadas sean estadísticamente significativas.

La comparación entre 2018 y 2022 permite observar cambios entre un período anterior y uno posterior al inicio de la pandemia, pero no demuestra que esta haya sido la causa de dichos cambios.

## 4. Bases sobre evolución de los hábitos lectores

**Fuentes:**

- Encuesta de Comportamiento Lector 2014 (ECL).
- Encuesta Nacional de Participación Cultural y Comportamiento Lector 2024 (ENPCCL).

**Base de entrada:** `lectura_ocio_2014_2024.csv`.

- Cobertura geográfica: Chile.
- Período: 2014-2024.
- Población seleccionada: jóvenes de 15 a 19 años que declararon haber leído una cantidad positiva de libros por ocio durante los últimos 12 meses.

### Procesamiento

En Google Colab seleccionamos el tramo etario de interés y trabajamos con las respuestas válidas sobre cantidad de libros leídos por ocio.

Utilizamos los factores de expansión disponibles en las encuestas para calcular promedios, medianas y distribuciones ponderadas.

También realizamos una revisión de los valores extremos para observar cuánto influían las cantidades particularmente altas de libros en los promedios obtenidos.

### 4.1. tabla_distribucion_ocio_jovenes.csv

- Número de observaciones: 5.
- Número de columnas: 5.
- Unidad de medida: porcentaje ponderado.

Agrupa la cantidad de libros leídos por ocio en cinco categorías:

- 1 a 2 libros.
- 3 a 5 libros.
- 6 a 10 libros.
- 11 a 20 libros.
- 21 libros o más.

Los porcentajes fueron calculados por sexo y año, utilizando los factores de expansión correspondientes.

Esta base se utilizó para construir las cifras destacadas sobre hábitos lectores al final de la webstory.

Entre las jóvenes lectoras, la proporción que declaró leer entre uno y dos libros aumentó de 27,6% en 2014 a 35,7% en 2024.

Por otro lado, al sumar las categorías de 11 a 20 libros y 21 libros o más, observamos que la proporción que declaró leer once o más libros aumentó de 6,0% a 16,9%.

Estos resultados muestran cambios en ambos extremos de la distribución, lo que permite observar una transformación más compleja de los hábitos lectores.

### 4.2. tabla_ocio_jovenes.csv

- Número de observaciones: 4.
- Número de columnas: 5.
- Indicadores: promedio ponderado, mediana ponderada y cantidad de encuestados.

Esta tabla complementa el análisis de la distribución de libros leídos.

| Año | Sexo | Promedio ponderado | Mediana ponderada | Encuestados |
|---|---|---:|---:|---:|
| 2014 | Hombre | 3,07 | 2 | 65 |
| 2014 | Mujer | 5,41 | 4 | 79 |
| 2024 | Hombre | 3,96 | 2 | 223 |
| 2024 | Mujer | 9,66 | 3 | 259 |

Observamos que, entre las mujeres, el promedio aumentó mientras que la mediana disminuyó.

Decidimos priorizar la distribución por cantidad de libros en lugar del promedio, ya que permite representar mejor las diferencias dentro de este grupo y reduce la influencia visual de los valores extremos.

Esta tabla se conserva como respaldo del análisis complementario.

### Limitaciones

Las encuestas de 2014 y 2024 corresponden a muestras distintas. Además, los porcentajes presentados consideran a jóvenes que declararon haber leído libros por ocio y no al conjunto de la población juvenil.

Estas encuestas no siguen a los mismos estudiantes evaluados por PISA y tampoco corresponden exactamente al mismo rango etario.

Por lo tanto, sus resultados se utilizan como contexto y no como una explicación directa de las variaciones en comprensión lectora.

## 5. Base sobre dificultades lectoras y nivel socioeconómico

**Nombre del archivo:** `tabla_percepcion_nse.csv`.

- Fuente: Encuesta Nacional de Participación Cultural y Comportamiento Lector 2024.
- Base de entrada: `enpccl_2024_lectura.csv`.
- Número de observaciones: 3.
- Número de columnas: 6.
- Unidad de medida: porcentaje ponderado.
- Grupos: nivel socioeconómico alto, medio y bajo.

### Variables

- Dificultad de ritmo.
- Dificultad de comprensión.
- Dificultad de concentración.
- Falta de paciencia.
- Dificultad de visión.

### Procesamiento

Se seleccionaron cinco dimensiones relacionadas con la autopercepción lectora y se recodificaron las respuestas de acuerdo y desacuerdo.

Posteriormente, se calcularon porcentajes ponderados por nivel socioeconómico, considerando las respuestas válidas y los factores de expansión positivos.

En las cinco dimensiones, los valores obtenidos fueron mayores en el nivel socioeconómico bajo que en los niveles medio y alto.

### Decisión editorial

Esta base fue explorada durante la investigación, pero no se incorporó como una visualización en la versión definitiva de la webstory.

Decidimos conservarla como respaldo del proceso de análisis, priorizando una narrativa centrada en los resultados de PISA y en los cambios observados en el tercer quintil.

### Limitaciones

Los indicadores corresponden a respuestas declaradas por los encuestados y no a pruebas objetivas de comprensión lectora.

La interpretación de las categorías recodificadas debe considerar la formulación original de las preguntas de la encuesta.

## 6. Código y reproducibilidad

El código utilizado para procesar las bases de PISA por género y nivel socioeconómico, así como las encuestas de hábitos lectores, se encuentra en el siguiente archivo:

[Notebook de procesamiento de datos](../codigo/procesamiento_datos.ipynb)

En este notebook se documentan los procedimientos de carga de archivos, selección de variables, filtros, cruces, ponderaciones, cálculos de variaciones y exportación de resultados.

Para ejecutar nuevamente el notebook es necesario disponer de las bases de entrada y sus respectivos diccionarios de variables.

## 7. Relación entre las bases y los recursos de la webstory

| Recurso | Base de respaldo |
|---|---|
| Evolución nacional del rendimiento lector | pisa_chile_evolucion_2000_2025_limpia.csv |
| Brechas de género según quintil | tabla_puntajes.csv y analisis_cambios.csv |
| Estudiantes bajo el nivel 2 | tabla_nivel2.csv y analisis_nivel2.csv |
| Esquema explicativo de los quintiles | Clasificación socioeconómica utilizada en la base PISA |
| Cifras sobre hábitos lectores | tabla_distribucion_ocio_jovenes.csv |
| Cifra destacada del primer quintil | tabla_nivel2.csv |

## 8. Fuentes de información

- [Programa para la Evaluación Internacional de los Estudiantes — PISA, OCDE](https://www.oecd.org/pisa/)
- [Ministerio de las Culturas, las Artes y el Patrimonio](https://www.cultura.gob.cl/)
- Encuesta de Comportamiento Lector 2014.
- Encuesta Nacional de Participación Cultural y Comportamiento Lector 2024.
- [Repositorio del proyecto](https://github.com/Jacintabulnes/pisa-chile-educacion)

## 9. Consideraciones finales

El análisis de las bases nos permitió identificar que una disminución de las brechas educativas no necesariamente representa una mejora general de los aprendizajes.

En particular, los resultados del tercer quintil muestran que el acercamiento entre los puntajes de hombres y mujeres coincide con un retroceso del rendimiento femenino.

La selección de los indicadores, la comparación de los resultados y su interpretación periodística constituyen el eje central de nuestro trabajo.

La inteligencia artificial fue utilizada como herramienta de apoyo técnico y de documentación. 
La investigación, las decisiones editoriales y la interpretación periodística de los resultados fueron desarrolladas por las integrantes del grupo.
## Resultados de las pruebas finales

El 2 de diciembre de 2026 realizamos una revisión final de la webstory publicada en GitHub Pages.

- Comprobamos el funcionamiento de los gráficos interactivos y sus selectores.
- Revisamos la navegación, los enlaces y la carga de imágenes.
- Verificamos la visualización en computador y celular.
- Contrastamos las principales cifras de la webstory con las bases de datos procesadas.
- Revisamos la organización de los archivos y la documentación del proyecto.

Durante las pruebas detectamos que uno de los gráficos no cargaba al abrir directamente el archivo HTML desde el computador. Sin embargo, comprobamos que funcionaba correctamente en la versión publicada en GitHub Pages.

Queda pendiente verificar nuevamente la publicación después de subir los cambios definitivos.
## 10. Respaldo de las bases de entrada

Las bases utilizadas para el procesamiento en Google Colab y sus respectivos diccionarios se encuentran disponibles en la carpeta [bases_entrada de la Entrega 05](../../../Entrega_05/visualizaciones/base_datos/bases_entrada/).

Los archivos originales de la serie histórica de PISA se conservan en la carpeta [datos_originales](../../../Martinez_PISA_evolucion/datos_originales/).