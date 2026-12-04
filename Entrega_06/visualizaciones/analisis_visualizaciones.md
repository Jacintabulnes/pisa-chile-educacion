
# Análisis de las visualizaciones

## Lectura en Chile: La paradoja de la lectura femenina

**Integrantes:** Jacinta Bulnes y Sofía Martínez.

## 1. Propuesta de visualización

Las visualizaciones de nuestra webstory buscan acompañar el recorrido periodístico y permitir que el lector participe en el descubrimiento de los resultados.

Durante las primeras entregas, nuestra propuesta se concentraba principalmente en mostrar el deterioro del rendimiento lector en Chile. Sin embargo, a medida que profundizamos en las bases de datos, encontramos resultados que nos llevaron a modificar tanto la historia como sus recursos gráficos.

Decidimos utilizar PISA como punto de partida para posteriormente explorar los hábitos lectores de las jóvenes chilenas.

Nuestra propuesta definitiva incorpora diez visualizaciones interactivas, un esquema explicativo de los quintiles socioeconómicos y dos collages de portadas literarias.

Nos interesaba que cada recurso visual respondiera a una pregunta y, al mismo tiempo, abriera una nueva interrogante que permitiera continuar con el relato.

## 2. Explicación de los quintiles socioeconómicos

**Tipo de visualización:** esquema infográfico.

Antes de presentar los resultados de PISA, consideramos necesario explicar qué son los quintiles socioeconómicos.

El esquema representa cinco grupos de aproximadamente igual tamaño, ordenados según el índice socioeconómico de PISA (ESCS).

Utilizamos una distribución horizontal para representar el orden de los grupos, desde los menos favorecidos hasta los más favorecidos. Destacamos el tercer quintil porque es el grupo en el que profundizamos posteriormente.

Este recurso no busca presentar un hallazgo estadístico, sino entregar las herramientas necesarias para interpretar las siguientes visualizaciones.

## 3. Evolución de las brechas de género

**Tipo de visualización:** gráfico de líneas interactivo desarrollado mediante Altair.

**Fuente:** PISA 2012, 2015, 2018 y 2022.

**Indicador:** diferencia entre el puntaje femenino y masculino de comprensión lectora.

Este gráfico permite observar cómo ha evolucionado la distancia entre hombres y mujeres dentro de los cinco quintiles socioeconómicos.

Elegimos un gráfico de líneas porque permite comparar las trayectorias de los distintos grupos a lo largo del tiempo.

Incorporamos una línea horizontal en el valor cero para identificar los momentos en que la ventaja femenina desaparece en las estimaciones.

La interactividad permite seleccionar los quintiles desde la leyenda y consultar los valores específicos de cada período.

Su función dentro del reportaje es presentar el problema inicial: entre 2012 y 2022, la brecha se redujo en los cinco quintiles. Sin embargo, esto no necesariamente significa que ambos grupos hayan mejorado.

[Visualización interactiva de Altair](../../docs/brechas_pisa_altair.html)

## 4. Evolución de los puntajes de comprensión lectora

**Tipo de visualización:** gráfico comparativo interactivo.

**Fuente:** PISA 2012-2022.

**Base procesada:** `tabla_puntajes.csv`.

Después de observar la reducción de las brechas, quisimos entender qué estaba ocurriendo con los puntajes de hombres y mujeres por separado.

En el tercer quintil, entre 2018 y 2022, los hombres aumentaron aproximadamente diez puntos, mientras que las mujeres perdieron casi dieciséis.

La comparación de ambas trayectorias permite entender que la disminución de una brecha puede estar acompañada por el retroceso de uno de los grupos.

Los controles interactivos permiten explorar otros quintiles y períodos, evitando que el lector tenga acceso únicamente al caso seleccionado por nosotras.

Esta visualización nos permite pasar de una observación general sobre las brechas a un análisis más específico de los resultados que las componen.

## 5. Estudiantes bajo el nivel básico de comprensión lectora

**Tipo de visualización:** gráfico comparativo interactivo.

**Fuente:** PISA 2012-2022.

**Base procesada:** `tabla_nivel2.csv`.

Los puntajes promedio no necesariamente permiten dimensionar las dificultades lectoras de los estudiantes. Por eso decidimos incorporar el porcentaje de quienes se encuentran bajo el nivel 2 de PISA.

En el caso de las mujeres del tercer quintil, esta proporción aumentó del 24,7% al 34,6% entre 2018 y 2022.

La visualización permite comparar los resultados de hombres y mujeres y explorar otros grupos socioeconómicos.

Su función narrativa es mostrar que el retroceso femenino observado en los puntajes también se refleja en la proporción de estudiantes que no alcanza el nivel básico de desempeño lector.

A partir de este resultado surge la pregunta que orienta la siguiente parte del reportaje: ¿están las jóvenes perdiendo el interés por la lectura?

## 6. Frecuencia lectora según nivel socioeconómico

**Tipo de visualización:** gráfico de barras comparativo e interactivo.

**Fuente:** ENPCCL 2024.

**Base procesada:** `tabla_jovenes.csv`.

**Población analizada:** jóvenes de 15 a 29 años.

Esta visualización compara el porcentaje de hombres y mujeres que declara leer libros al menos una vez a la semana.

Elegimos las barras porque permiten comparar directamente las proporciones de ambos grupos.

El usuario puede seleccionar entre los niveles socioeconómicos alto, medio y bajo.

En el nivel medio encontramos que el 52,4% de las mujeres declara leer libros al menos semanalmente, frente al 39,9% de los hombres.

Este resultado introduce una aparente contradicción dentro de la historia: pese al retroceso femenino observado en PISA, las jóvenes encuestadas en 2024 presentan indicadores favorables de frecuencia lectora.

Los niveles socioeconómicos de esta encuesta no equivalen a los quintiles de PISA. Por lo tanto, la comparación tiene una finalidad exploratoria.

## 7. Motivaciones lectoras

**Tipo de visualización:** gráfico de barras comparativo e interactivo.

**Fuente:** ENPCCL 2024.

**Base procesada:** `tabla_motivos_jovenes.csv`.

Además de conocer la frecuencia con la que leen las jóvenes, nos interesaba explorar sus motivaciones.

La visualización permite alternar entre el gusto personal y la lectura por estudios, aprendizaje u obtención de información.

Entre las jóvenes de nivel socioeconómico medio, un 42% menciona el gusto como su principal motivación para leer, frente a un 30,5% de los hombres.

Este indicador considera la motivación principal para leer distintos tipos de textos, no exclusivamente libros.

Decidimos mantener el mismo formato gráfico utilizado en la visualización anterior para facilitar la comparación y dar continuidad visual al relato.

Si las jóvenes parecen mantener una relación favorable con la lectura, ¿qué ocurre cuando observamos la cantidad de libros que declaran leer?

## 8. Una década de cambios: promedio y mediana

**Tipo de visualización:** representación pictográfica interactiva mediante estanterías de libros.

**Fuente:** ECL 2014 y ENPCCL 2024.

**Base procesada:** `tabla_ocio_jovenes.csv`.

**Población analizada:** lectores por ocio de 15 a 19 años, residentes en zonas urbanas, con una cantidad positiva y válida de libros leídos.

Esta visualización representa el promedio y la mediana de libros leídos durante el último año.

En lugar de utilizar un gráfico estadístico convencional, decidimos representar los resultados mediante dos estanterías, una correspondiente a 2014 y otra a 2024.

El objetivo es que el lector pueda observar de manera intuitiva cómo cambia la cantidad de libros entre ambos períodos.

La interacción permite alternar entre:

- Promedio de mujeres.
- Mediana de mujeres.
- Promedio de hombres.
- Mediana de hombres.

Al seleccionar el promedio femenino, la segunda estantería contiene considerablemente más libros que la primera. Sin embargo, al seleccionar la mediana, ocurre lo contrario.

El promedio femenino pasó de 5,4 a 9,7 libros, mientras que la mediana disminuyó de cuatro a tres.

Esta interacción es fundamental para el relato, porque permite que el lector descubra por sí mismo que dos indicadores calculados a partir de los mismos datos pueden comunicar historias diferentes.

## 9. Distribución de la cantidad de libros leídos

**Tipo de visualización:** gráfico de barras interactivo.

**Fuente:** ECL 2014 y ENPCCL 2024.

**Base procesada:** `tabla_distribucion_ocio_jovenes.csv`.

Después de encontrar diferencias entre el promedio y la mediana, decidimos observar la distribución de los libros leídos.

Agrupamos a los lectores en tres categorías:

- Entre uno y dos libros.
- Entre tres y diez libros.
- Once libros o más.

Esta agrupación permite identificar los cambios en los extremos y en el centro de la distribución.

Entre las mujeres, la proporción de lectoras de uno o dos libros aumentó del 27,6% al 35,7%, mientras que la de lectoras de once libros o más pasó del 6% al 16,9%.

El usuario puede alternar entre los resultados femeninos y masculinos.

La función de esta visualización es mostrar que el aumento del promedio femenino no representa necesariamente una transformación homogénea de los hábitos lectores.

A partir de este resultado nos preguntamos cuánto influyen las lectoras más intensivas en el promedio general.

## 10. Concentración del volumen de lectura

**Tipo de visualización:** cuadrículas pictográficas interactivas.

**Fuente:** ENPCCL 2024.

**Base procesada:** `tabla_concentracion_lectora.csv`.

Esta visualización presenta uno de los principales hallazgos obtenidos mediante nuestro procesamiento de los registros individuales de la encuesta.

Calculamos qué proporción de lectores declaró haber leído más de 24 libros durante el último año y qué porcentaje del volumen estimado de libros correspondía a este grupo.

Entre las mujeres, encontramos que aproximadamente el 6% de las lectoras concentra cerca del 50% del volumen estimado de libros leídos.

Decidimos utilizar dos cuadrículas de cien unidades para representar visualmente la diferencia entre la proporción de lectoras y la proporción de libros.

Las unidades coloreadas permiten dimensionar la concentración sin depender exclusivamente de la lectura de los porcentajes. La representación gráfica utiliza valores redondeados, mientras que los porcentajes permiten consultar las estimaciones con mayor precisión.

El usuario también puede seleccionar los resultados masculinos.

Esta visualización permite comprender por qué una proporción reducida de lectores puede tener una influencia considerable en el promedio.

## 11. Ejercicio interactivo de sensibilidad

**Tipo de visualización:** estanterías interactivas con escenarios hipotéticos.

**Fuente:** ECL 2014 y ENPCCL 2024.

**Base procesada:** `tabla_sensibilidad.csv`.

A partir del hallazgo anterior, quisimos observar qué ocurriría con el promedio femenino si redujéramos la influencia de las cantidades más elevadas.

Diseñamos tres escenarios:

- Promedio original, sin límite.
- Promedio con un máximo de 50 libros por persona.
- Promedio con un máximo de 24 libros por persona.

Los límites fueron aplicados a ambas encuestas, manteniendo a todas las personas consideradas en el análisis.

Los resultados muestran que el crecimiento del promedio pasa del 78,4% original al 33,7% con un máximo de 50 libros y al 16,1% con un máximo de 24.

Recuperamos el recurso de las estanterías utilizado anteriormente para mantener la continuidad visual y facilitar la comparación.

La interacción permite que el lector participe en el ejercicio, seleccione distintos escenarios y observe cómo se modifica el resultado.

No buscamos cuestionar la veracidad de las respuestas ni establecer una cantidad adecuada de libros. El objetivo es mostrar la sensibilidad del promedio frente a las cantidades más elevadas.

## 12. ¿Todos los libros cuentan la misma historia?

**Tipo de recurso:** collages de portadas literarias.

Después de analizar la cantidad de libros leídos, decidimos cuestionar qué significa contabilizar un libro como una unidad.

Incorporamos dos collages: uno compuesto por clásicos literarios y otro por novelas nacidas en Wattpad.

La intención es abrir una reflexión sobre las distintas experiencias lectoras y sobre aspectos que quedan fuera de los indicadores cuantitativos, como la extensión, la complejidad y la profundidad de la lectura.

No buscamos establecer que un tipo de literatura sea superior a otro.

Las portadas seleccionadas son ejemplos ilustrativos. Las encuestas no permiten identificar qué títulos específicos leyeron las jóvenes ni evaluar su dificultad.

Este recurso funciona como una transición entre el análisis de la cantidad de libros y la discusión sobre la comprensión lectora.

## 13. Dificultades lectoras autopercibidas

**Tipo de visualización:** gráfico de barras comparativo e interactivo.

**Fuente:** ENPCCL 2024.

**Base procesada:** `tabla_percepcion_jovenes.csv`.

**Población analizada:** jóvenes de 15 a 29 años de nivel socioeconómico medio.

Esta visualización permite explorar cinco dimensiones:

- Comprensión.
- Concentración.
- Paciencia.
- Ritmo de lectura.
- Visión.

Encontramos que las mujeres declaran menos dificultades de concentración y paciencia que los hombres.

Sin embargo, las dificultades autopercibidas de comprensión presentan porcentajes muy similares: un 11,2% entre las mujeres y un 10,6% entre los hombres.

Decidimos cerrar el recorrido de visualizaciones con este resultado porque permite recuperar la pregunta inicial del reportaje desde otra perspectiva.

Quizás disfrutar de la lectura, leer frecuentemente y comprender lo leído sean dimensiones que no siempre avanzan juntas.

Es importante considerar que estos indicadores corresponden a percepciones personales y no a evaluaciones de competencias lectoras.

## 14. Identidad visual

Mantuvimos una identidad visual común a lo largo de toda la webstory, utilizando fondos claros y tonalidades burdeos, rojas y coral.

Las tipografías con serifas se utilizan principalmente en los titulares y las cifras destacadas, mientras que las tipografías sin serifas facilitan la lectura de los textos, las etiquetas y los datos.

Buscamos que las visualizaciones se integraran al relato y no parecieran elementos independientes.

La incorporación de estanterías, cuadrículas y portadas literarias responde a nuestra intención de construir un lenguaje visual relacionado directamente con el tema de la investigación.

## 15. Interactividad y recorrido narrativo

La interactividad cumple una función exploratoria y narrativa dentro de nuestra propuesta.

En las primeras visualizaciones, permite comparar quintiles, períodos y grupos.

Posteriormente, adquiere un papel más importante: el lector puede alternar entre el promedio y la mediana, explorar la distribución de libros y modificar los límites utilizados en el análisis de sensibilidad.

Estas interacciones no fueron incorporadas únicamente como recursos técnicos. Buscamos que cada una permitiera descubrir algo que no necesariamente resultaba evidente al observar una cifra aislada.

La historia comienza con una pregunta sobre las brechas de comprensión lectora y termina cuestionando los indicadores que utilizamos para describir los hábitos lectores.

## 16. Procesamiento de datos y desarrollo

El procesamiento de las bases de datos se realizó mediante Python en Google Colab, utilizando Pandas.

Para PISA trabajamos con estimaciones previamente procesadas, a partir de las cuales calculamos las brechas y variaciones presentadas en el reportaje.

En las encuestas de comportamiento lector trabajamos con registros individuales y aplicamos los factores de expansión para calcular promedios, medianas, porcentajes y distribuciones ponderadas.

También desarrollamos los análisis de concentración y sensibilidad.

Los resultados fueron exportados en formato CSV.

Para el desarrollo de las visualizaciones utilizamos Altair, SVG, HTML y JavaScript. La identidad visual y la disposición de los elementos fueron implementadas mediante CSS.

- [Bases de datos procesadas](base_datos/)
- [Notebook definitivo](codigo/Investigacion_lectura_Chile.ipynb)
- [Imágenes de las visualizaciones](imagenes/)
- [Código de la webstory](../../docs/index.html)
- [Webstory publicada](https://jacintabulnes.github.io/pisa-chile-educacion/)

## 17. Limitaciones del análisis

Las visualizaciones presentan resultados descriptivos y exploratorios.

Las comparaciones de PISA están sujetas a incertidumbre estadística y no permiten afirmar que todas las diferencias observadas sean significativas.

Las encuestas de comportamiento lector presentan diferencias metodológicas y no siguen a las mismas personas a lo largo del tiempo.

Además, las poblaciones analizadas en PISA y en las encuestas culturales son distintas.

Por lo tanto, las visualizaciones no permiten establecer una relación causal entre los hábitos lectores y el rendimiento escolar.

El análisis de sensibilidad representa escenarios hipotéticos y no una corrección de las respuestas originales.

## 18. Conclusión

Durante el desarrollo del proyecto comprendimos que una visualización no solo permite comunicar un resultado, sino también cuestionar la manera en que estamos interpretando los datos.

La comparación entre el promedio y la mediana, el análisis de la distribución y el ejercicio de sensibilidad nos permitieron encontrar aspectos de los hábitos lectores que inicialmente no habíamos considerado.

A través de estos recursos buscamos que el lector participe en el mismo recorrido de descubrimiento que realizamos durante nuestra investigación.

Más que entregar una respuesta definitiva sobre la comprensión lectora en Chile, nuestra propuesta busca abrir preguntas sobre quiénes están leyendo más, qué están leyendo y qué significa comprender lo que leen.
