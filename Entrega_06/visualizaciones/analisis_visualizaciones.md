
# Análisis de las visualizaciones

## Lectura en Chile: cuando cerrar las brechas no significa avanzar

**Integrantes:** Jacinta Bulnes y Sofía Martínez.

## 1. Propuesta de visualización

Las visualizaciones de nuestra webstory buscan acompañar el relato y facilitar la comprensión de los resultados que obtuvimos a partir del procesamiento de las bases de datos.

Decidimos organizar la información desde lo más general hacia lo más específico. Primero presentamos el deterioro del rendimiento lector en Chile, para luego profundizar en las diferencias por género y nivel socioeconómico. Finalmente, incorporamos información sobre los hábitos lectores que permite ampliar la discusión.

Nuestra propuesta combina tres gráficos estadísticos, dos recursos de cifras destacadas y un esquema explicativo.

## 2. Evolución del rendimiento lector nacional

![Evolución nacional](imagenes/01_evolucion_nacional.png)

**Tipo de visualización:** gráfico de líneas.

**Fuente:** serie histórica de resultados PISA en Chile.

Este gráfico muestra la evolución del puntaje promedio nacional en comprensión lectora entre 2015 y 2022. Durante este período, Chile pasó de obtener 459 puntos a 448, lo que representa una disminución de 11 puntos según las cifras redondeadas.

Elegimos un gráfico de líneas porque permite identificar fácilmente la trayectoria descendente de los resultados. Incorporamos los valores sobre cada punto para facilitar su lectura y utilizamos el rojo para destacar la tendencia.

Su función dentro de la historia es contextualizar el problema antes de profundizar en las diferencias entre grupos. Nos interesa que el lector comprenda que la reducción de algunas brechas ocurre en un escenario de deterioro general del rendimiento lector.

## 3. Explicación de los quintiles socioeconómicos

![Esquema de quintiles](imagenes/04_esquema_quintiles.png)

**Tipo de visualización:** esquema infográfico.

Antes de presentar los resultados desagregados por nivel socioeconómico, consideramos necesario explicar qué son los quintiles y cómo se organizan.

El esquema divide a los estudiantes en cinco grupos de aproximadamente igual tamaño, ordenados según el índice socioeconómico de PISA (ESCS).

Utilizamos una distribución horizontal para representar el orden de los grupos, desde los menos favorecidos hasta los más favorecidos. Destacamos el tercer quintil en rojo porque es el grupo en el que profundizamos durante la investigación.

Este recurso no busca presentar un hallazgo estadístico, sino entregar las herramientas necesarias para interpretar las siguientes visualizaciones.

## 4. Evolución de la brecha de género por quintiles

![Brecha de género](imagenes/02_brecha_genero_quintiles.png)

**Tipo de visualización:** gráfico de líneas interactivo.

**Fuente:** elaboración propia a partir de los datos PISA.

**Base procesada:** `tabla_puntajes.csv`.

Esta visualización presenta el principal hallazgo de nuestra investigación. Al comparar los resultados de hombres y mujeres según nivel socioeconómico, observamos que en el tercer quintil la ventaja femenina desapareció entre 2018 y 2022.

Mientras los hombres pasaron de 438,8 a 448,8 puntos, las mujeres descendieron de 461,4 a 445,7 puntos.

Lo interesante de este resultado es que la disminución de la brecha no se produjo únicamente por una mejora del grupo que inicialmente obtenía menores puntajes, sino también por el retroceso de quienes presentaban mejores resultados.

Elegimos un gráfico de líneas porque permite observar simultáneamente las trayectorias de ambos grupos y el cruce que se produce entre ellas.

Incorporamos filtros de quintil y período para que el usuario pueda explorar otros resultados y comparar lo ocurrido en distintos grupos socioeconómicos.

La selección inicial corresponde al tercer quintil y al período 2018-2022, ya que permite visualizar directamente nuestro hallazgo principal.

## 5. Estudiantes bajo el nivel básico de comprensión lectora

![Estudiantes bajo el nivel 2](imagenes/03_bajo_nivel_2.png)

**Tipo de visualización:** gráfico de líneas interactivo.

**Fuente:** elaboración propia a partir de los datos PISA.

**Base procesada:** `tabla_nivel2.csv`.

Después de analizar los puntajes promedio, quisimos observar qué ocurría con los estudiantes que no alcanzaban el nivel 2 de comprensión lectora, considerado por PISA como un umbral básico de desempeño.

En el caso de las mujeres del tercer quintil, el porcentaje de estudiantes bajo este nivel aumentó de 24,7% en 2018 a 34,6% en 2022.

Esto significa que el grupo pasó de tener aproximadamente una de cada cuatro estudiantes bajo el nivel básico a una de cada tres.

Utilizamos una escala porcentual de 0 a 100 para representar la proporción de estudiantes y facilitar la interpretación de los resultados.

La incorporación de filtros de quintil, período y género permite explorar las diferencias entre grupos y complementar el análisis de los puntajes promedio.

Esta visualización nos permite mostrar que el retroceso observado en el tercer quintil también se refleja en el porcentaje de estudiantes que no alcanza las competencias lectoras básicas.

## 6. Desigualdad socioeconómica y competencias lectoras básicas

![Cifra destacada Q1](imagenes/06_cifra_nivel_basico_Q1.png)

**Tipo de visualización:** cifra destacada.

**Fuente:** elaboración propia a partir de PISA 2022.

**Base procesada:** `tabla_nivel2.csv`.

Además de profundizar en el tercer quintil, consideramos importante mostrar que las dificultades lectoras siguen afectando especialmente a los grupos socioeconómicos menos favorecidos.

En 2022, el 49,8% de los hombres del primer quintil se encontraba bajo el nivel 2 de comprensión lectora.

Decidimos destacar esta cifra mediante un recurso tipográfico de gran tamaño, utilizando una aproximación al 50% para facilitar su comprensión. El valor exacto se mantiene en la referencia de la visualización.

Optamos por este formato en lugar de incorporar otro gráfico, ya que queríamos destacar un dato puntual sin interrumpir el flujo de la narración.

## 7. Evolución de los hábitos lectores

![Hábitos lectores](imagenes/05_cifras_habitos_lectores.png)

**Tipo de visualización:** cifras destacadas comparativas.

**Fuente:** elaboración propia a partir de ECL 2014 y ENPCCL 2024.

Este recurso compara los porcentajes de jóvenes que declaran leer determinadas cantidades de libros al año.

Entre 2014 y 2024, el porcentaje de quienes leen uno o dos libros al año pasó de 27,6% a 35,7%, mientras que el de quienes leen once libros o más aumentó de 6,0% a 16,9%.

Utilizamos cifras de gran tamaño y flechas para facilitar la comparación entre ambos años, sin incorporar un gráfico adicional.

Decidimos incluir estos resultados porque permiten ampliar la discusión sobre la relación de los jóvenes con la lectura.

Aunque estas encuestas no siguen a los mismos estudiantes de PISA y no permiten explicar directamente la caída del rendimiento, plantean la necesidad de considerar dimensiones más profundas y estructurales en nuestra relación con la lectura.

## 8. Identidad visual

Mantuvimos una identidad visual común a lo largo de toda la webstory, utilizando fondos claros, tonalidades burdeos y rojas, y una combinación de tipografías con y sin serifas.

Las tipografías con serifas se utilizan principalmente en los titulares y las cifras destacadas, mientras que las tipografías sin serifas facilitan la lectura de los textos, las etiquetas y los datos.

Buscamos que las visualizaciones se integraran al relato y no parecieran elementos independientes. Por eso evitamos sobrecargar los gráficos con colores, decoraciones o información que no fuera necesaria para comprender los resultados.

## 9. Interactividad

La interactividad cumple una función exploratoria dentro de nuestra propuesta.

Los filtros permiten que el lector no se limite a observar el caso que seleccionamos, sino que pueda comparar distintos quintiles, períodos y grupos.

De esta manera, presentamos una lectura inicial guiada por nuestro hallazgo periodístico, pero también entregamos al usuario la posibilidad de explorar los datos por su cuenta.

## 10. Procesamiento de datos y desarrollo

El procesamiento de las bases de datos se realizó mediante Python en Google Colab. A partir de este trabajo obtuvimos tablas que permitieron comparar los resultados según género, nivel socioeconómico y año.

El desarrollo de la webstory se realizó utilizando HTML, CSS y JavaScript.

En esta entrega incorporamos los archivos de código, las tablas procesadas y las imágenes referenciales de las visualizaciones, con el objetivo de documentar el proceso de trabajo.

- [Bases de datos procesadas](base_datos/)
- [Código y notebook de procesamiento](codigo/)
- [Imágenes de las visualizaciones](imagenes/)

## 11. Limitaciones del análisis

Los resultados permiten identificar cambios y diferencias entre grupos, pero no establecer relaciones causales directas.

La comparación entre 2018 y 2022 permite observar lo ocurrido antes y después del período de interrupciones educativas asociado a la pandemia, pero no atribuir exclusivamente a esta los cambios en el rendimiento.

Asimismo, las encuestas de hábitos lectores corresponden a fuentes distintas de PISA, por lo que su incorporación tiene una finalidad complementaria y contextual.

Las diferencias de puntajes y porcentajes presentadas corresponden a cambios observados. Su significancia estadística requiere considerar los errores de estimación correspondientes.

## 12. Conclusión

La disminución de las brechas de comprensión lectora en Chile no necesariamente refleja una mejora en los aprendizajes.

Lo ocurrido en el tercer quintil muestra que parte de esta reducción responde al retroceso de quienes anteriormente obtenían mejores resultados.

A través de las visualizaciones buscamos comunicar esta paradoja y mostrar que, más allá de las diferencias de género y nivel socioeconómico, existe un problema de fondo relacionado con el deterioro de las competencias lectoras.
