
# Proceso de desarrollo y uso de inteligencia artificial

**Proyecto:** Lectura en Chile: La paradoja de la lectura femenina.

**Integrantes:** Jacinta Bulnes y Sofía Martínez.

## 1. Proceso de investigación

Nuestro proyecto comenzó con el interés de investigar las desigualdades educativas en Chile y las posibles consecuencias de la pandemia en los resultados de comprensión lectora.

Durante las primeras entregas exploramos distintas bases de datos y fuentes de información. Decidimos trabajar con PISA, ya que nos permitía comparar los resultados de distintos años e incorporar variables como género y nivel socioeconómico.

A medida que avanzamos en la investigación y recibimos retroalimentación de la profesora, comprendimos que nuestro enfoque inicial era demasiado amplio y que necesitábamos identificar hallazgos más específicos.

Una de las principales observaciones fue que estábamos dependiendo demasiado de resultados publicados en otros informes, en lugar de obtener nuestras propias conclusiones mediante el procesamiento de las bases de datos.

Esta observación fue especialmente importante para la evolución del proyecto. Nos llevó a revisar nuestras fuentes, profundizar en las variables disponibles y desarrollar nuevos análisis.

## 2. Evolución de la hipótesis

### 2.1. Planteamiento inicial

Nuestra hipótesis inicial planteaba que la pandemia pudo haber profundizado las desigualdades en las oportunidades de aprendizaje.

Sin embargo, comprendimos que nuestras bases de datos no permitían establecer una relación causal directa entre la pandemia y los cambios en el rendimiento lector.

### 2.2. Primera reformulación

Al comparar los resultados de PISA, observamos que algunas brechas de género habían disminuido, aunque esto no necesariamente representaba una mejora en los aprendizajes.

Decidimos cruzar las variables de género y nivel socioeconómico, lo que nos permitió identificar el caso del tercer quintil.

Entre 2018 y 2022, los puntajes femeninos disminuyeron mientras que los masculinos aumentaron. Como resultado, la ventaja femenina observada en 2018 desapareció en las estimaciones de 2022.

Este hallazgo nos llevó a cuestionar la idea de que cerrar una brecha siempre representa un avance educativo.

### 2.3. Reformulación definitiva

Posteriormente, incorporamos las encuestas de comportamiento lector de 2014 y 2024 para explorar otras dimensiones de la lectura.

Al procesar estas bases encontramos que el promedio de libros leídos por las jóvenes había aumentado considerablemente, mientras que la mediana había disminuido.

Este resultado nos llevó a desarrollar nuevos análisis sobre la distribución y la concentración de los libros leídos.

Nuestra pregunta dejó de centrarse exclusivamente en las brechas educativas y comenzó a explorar qué significa realmente que las jóvenes estén leyendo más.

El planteamiento definitivo propone que el aumento del promedio de libros leídos podría estar ocultando diferencias importantes en los hábitos lectores femeninos.

A partir de esta observación, exploramos la aparente contradicción entre los hábitos de lectura y los resultados de comprensión lectora, reconociendo que las fuentes utilizadas no permiten establecer una relación causal entre ambos fenómenos.

## 3. Procesamiento y análisis de datos

Trabajamos con Google Colab, Python y Pandas para organizar y procesar las tres bases de entrada utilizadas en la investigación.

### 3.1. Análisis de PISA

Trabajamos con estimaciones previamente procesadas correspondientes a los ciclos 2012, 2015, 2018 y 2022.

A partir de estas estimaciones realizamos los siguientes procedimientos:

- Comparación de resultados entre distintos ciclos.
- Cruce de las variables de sexo y quintil socioeconómico.
- Cálculo de las brechas de género.
- Cálculo de variaciones de puntajes.
- Comparación de los porcentajes de estudiantes bajo el nivel 2.
- Revisión de los errores estándar e intervalos de confianza disponibles.

Estos procedimientos nos permitieron identificar el caso del tercer quintil y utilizarlo como punto de partida de la historia.

### 3.2. Análisis de las encuestas de comportamiento lector

A diferencia de la base de PISA, las bases de comportamiento lector contienen registros individuales de las personas encuestadas.

Esto nos permitió desarrollar nuestros propios indicadores mediante el procesamiento de las respuestas.

Para comparar los hábitos lectores entre 2014 y 2024 seleccionamos a jóvenes de 15 a 19 años que declararon una cantidad positiva y válida de libros leídos por ocio.

Utilizamos los factores de expansión de las encuestas para calcular promedios, medianas, distribuciones y porcentajes ponderados.

También analizamos la frecuencia, las motivaciones y las dificultades lectoras autopercibidas de jóvenes de 15 a 29 años mediante la encuesta de 2024.

### 3.3. Nuevos análisis a partir de los resultados

Uno de los momentos más importantes de la investigación fue observar que el promedio y la mediana de libros leídos por las mujeres evolucionaban en direcciones diferentes.

A partir de este resultado surgieron nuevas preguntas:

- ¿Cómo se distribuyen las cantidades de libros leídos?
- ¿Qué proporción de lectoras declara leer cantidades especialmente elevadas?
- ¿Cuánto representan estas lectoras dentro del volumen total estimado de libros?
- ¿Cuánto cambia el promedio si reducimos la influencia de las cantidades más elevadas?

Para explorar estas preguntas desarrollamos análisis de distribución, concentración y sensibilidad.

Encontramos que aproximadamente el 6% de las lectoras jóvenes por ocio concentra cerca del 50% del volumen estimado de libros leídos en 2024.

También observamos que el crecimiento del promedio femenino disminuye considerablemente al aplicar límites hipotéticos de 24 y 50 libros por persona.

Estos hallazgos fueron fundamentales para reorganizar la historia.

### 3.4. Comprobaciones adicionales

Antes de finalizar la investigación realizamos procedimientos complementarios para revisar nuestros resultados.

Entre ellos:

- Revisión de las cantidades de personas encuestadas.
- Comprobación de los factores de expansión.
- Revisión de estratos y conglomerados.
- Cálculo del tamaño efectivo de muestra mediante la aproximación de Kish.
- Evaluación de la influencia de la observación con mayor aporte ponderado al volumen de libros.
- Revisión de los errores estándar disponibles en PISA.
- Comprobación de los porcentajes de frecuencia, motivaciones y dificultades lectoras.

Estos ejercicios nos ayudaron a comprender mejor las limitaciones de nuestras estimaciones.

Sin embargo, no reemplazan pruebas estadísticas que incorporen completamente los diseños muestrales de las encuestas ni permiten establecer significancia estadística entre ciclos de PISA.

## 4. Incorporación de la retroalimentación de la profesora

La retroalimentación recibida durante el semestre fue fundamental para transformar nuestra propuesta inicial.

En un comienzo, las subhistorias sobre género y nivel socioeconómico funcionaban de manera relativamente independiente y terminaban comunicando conclusiones similares.

Decidimos cruzar ambas variables para identificar resultados más específicos.

Posteriormente, la profesora nos señaló la necesidad de fortalecer el procesamiento propio de las bases de datos y evitar que el reportaje dependiera principalmente de análisis realizados por otras personas.

Esto nos llevó a profundizar en las encuestas de comportamiento lector y desarrollar nuevos indicadores.

Durante la última etapa también revisamos el tono del reportaje.

Dado que PISA y las encuestas culturales estudian poblaciones diferentes y utilizan metodologías distintas, no podíamos presentar sus resultados como una explicación directa del deterioro lector.

Decidimos construir una historia más exploratoria, en la que cada resultado permitiera plantear nuevas preguntas.

También buscamos que la investigación fuera más visual y que las interacciones permitieran al lector participar en el descubrimiento de los resultados.

## 5. Especificación de la webstory

Para la versión definitiva establecimos los siguientes objetivos:

- Presentar PISA como punto de partida de la investigación.
- Explicar por qué una reducción de las brechas no necesariamente representa una mejora.
- Explorar los hábitos lectores de las jóvenes mediante el procesamiento de registros individuales.
- Comunicar las diferencias entre promedio, mediana y distribución.
- Representar visualmente la concentración del volumen de lectura.
- Incorporar ejercicios interactivos que permitan explorar distintos escenarios.
- Mantener una intención narrativa de principio a fin.
- Reconocer las limitaciones metodológicas de las fuentes.
- Facilitar el acceso a los datos, el código y la documentación.
- Mantener una identidad visual coherente con el tema de la investigación.

La webstory debía funcionar como un reportaje periodístico en el que los textos, las visualizaciones y las interacciones se complementaran.

## 6. Desarrollo de la identidad visual

Durante las entregas anteriores desarrollamos un manual de identidad, arquetipos de usuarios y wireframes.

Estos recursos nos permitieron definir una propuesta gráfica antes de avanzar hacia la implementación de la página.

Mantuvimos la paleta de colores cálidos y la combinación de tipografías con y sin serifas.

Sin embargo, durante la última etapa decidimos incorporar recursos visuales más relacionados con el tema de la investigación.

Las estanterías de libros permiten representar las diferencias entre promedio y mediana.

Las cuadrículas pictográficas permiten comunicar la concentración del volumen de lectura.

Los collages de clásicos literarios y novelas nacidas en Wattpad introducen una reflexión sobre las distintas experiencias lectoras.

Estos últimos recursos tienen una función ilustrativa. No representan títulos efectivamente leídos por las personas encuestadas ni buscan establecer una jerarquía entre tipos de literatura.

## 7. Implementación técnica

Para desarrollar la webstory utilizamos las siguientes herramientas:

| Herramienta | Función |
|---|---|
| Google Colab | Procesamiento y análisis de datos |
| Python | Organización, filtrado y cálculo de indicadores |
| Pandas | Manipulación y análisis de las bases |
| Altair | Desarrollo del gráfico interactivo de brechas de género |
| SVG | Representación de elementos gráficos |
| HTML | Estructura y contenido de la webstory |
| CSS | Identidad visual y distribución de los elementos |
| JavaScript | Interactividad y actualización de las visualizaciones |
| Visual Studio Code | Edición de los archivos del proyecto |
| GitHub Desktop | Gestión de los cambios del repositorio |
| GitHub Pages | Publicación de la webstory |
| ChatGPT | Asistencia en análisis, programación, redacción, diseño y documentación |

La implementación fue un proceso progresivo en el que realizamos modificaciones tanto en el contenido como en la estructura y el funcionamiento de la página.

La visualización de Altair fue desarrollada en Google Colab, exportada como archivo HTML e incorporada posteriormente a la webstory.

Las demás visualizaciones interactivas fueron implementadas mediante recursos web.

## 8. Uso de inteligencia artificial

Durante el desarrollo del proyecto utilizamos ChatGPT como herramienta de apoyo en distintas etapas de la investigación.

Su participación incluyó propuestas de análisis, generación de código, organización narrativa y desarrollo de recursos visuales.

### 8.1. Principales encargos realizados a la IA

| Encargo | Participación de la IA |
|---|---|
| Revisión de bases de datos | Apoyo en la identificación de variables e indicadores relevantes |
| Google Colab | Orientación paso a paso para cargar, procesar y exportar archivos |
| Código Python | Generación, explicación y corrección de código |
| Análisis estadístico | Propuestas de cálculos, cruces, ponderaciones y comprobaciones |
| Interpretación de resultados | Apoyo en la identificación de patrones y posibles interpretaciones |
| Visualizaciones | Propuestas gráficas y generación de código para su implementación |
| Altair | Asistencia en la construcción, corrección y exportación del gráfico |
| HTML | Generación y modificación de la estructura de la webstory |
| CSS | Propuestas e implementación de estilos visuales |
| JavaScript | Generación y corrección de interacciones |
| Narrativa periodística | Propuestas de estructura, preguntas y secuencias de descubrimiento |
| Redacción | Generación de borradores, reformulaciones y revisión de textos |
| Diseño | Propuestas de recursos visuales y formas de presentar los resultados |
| Resolución de errores | Identificación de problemas y propuestas de solución |
| Organización del repositorio | Orientación para organizar archivos y gestionar cambios |
| Documentación | Generación y actualización de documentos Markdown |

### 8.2. Forma de trabajo

El trabajo con ChatGPT se desarrolló mediante un proceso de intercambio y revisión.

Compartimos bases de datos, resultados obtenidos en Google Colab, documentos, capturas de pantalla y observaciones de la profesora.

A partir de estos materiales, la herramienta generó propuestas de código, análisis y soluciones técnicas.

Ejecutamos los procedimientos en Google Colab, revisamos los resultados obtenidos y realizamos modificaciones cuando las propuestas no coincidían con nuestras necesidades.

También utilizamos la herramienta para generar versiones del código de la webstory y de su documentación.

No todas las propuestas fueron incorporadas. Durante el desarrollo descartamos análisis, visualizaciones y textos que no contribuían al enfoque definitivo.

### 8.3. Ejemplos concretos de uso

Uno de los principales ejemplos fue el procesamiento de los hábitos lectores.

Con asistencia de ChatGPT desarrollamos procedimientos para calcular promedios y medianas ponderadas, analizar la distribución de libros y estimar la concentración del volumen de lectura.

También utilizamos la herramienta para desarrollar el ejercicio de sensibilidad mediante límites hipotéticos de libros.

Otro ejemplo fue la implementación de las visualizaciones interactivas. ChatGPT generó propuestas de código para representar estanterías, cuadrículas y gráficos que pudieran actualizarse mediante selectores.


Finalmente, utilizamos ChatGPT para actualizar la documentación académica de manera coherente con la versión definitiva de la investigación.

### 8.4. Limitaciones y revisión de las propuestas de IA

Durante el proceso comprendimos que las respuestas generadas por inteligencia artificial requieren revisión.

En distintas ocasiones fue necesario corregir errores de código, ajustar nombres de variables, revisar interpretaciones y modificar propuestas que no respondían adecuadamente a nuestros objetivos.

También fue necesario evitar conclusiones demasiado categóricas sobre la relación entre las distintas fuentes.

Por esta razón, utilizamos los resultados obtenidos en Google Colab y las bases de datos como respaldo de las cifras presentadas en el reportaje.

La utilización de IA no constituye por sí misma una validación de los procedimientos estadísticos ni garantiza la exactitud de sus interpretaciones.

### 8.5. Responsabilidad del equipo

Como equipo definimos el tema de investigación, incorporamos la retroalimentación de la profesora y tomamos las decisiones editoriales sobre el enfoque definitivo.

Participamos en la ejecución de los procedimientos, la revisión de los resultados, la selección de recursos y la implementación del proyecto.

Reconocemos que la inteligencia artificial tuvo una participación importante en la generación de código y las propuestas de análisis.

La responsabilidad sobre los datos, las interpretaciones y el contenido publicado corresponde a las integrantes del equipo.

## 9. Modificaciones e iteraciones

| Etapa | Modificación realizada | Motivo |
|---|---|---|
| Investigación inicial | Reformulación de la hipótesis sobre la pandemia | Las fuentes no permitían establecer causalidad |
| Primer análisis de PISA | Cruce de género y nivel socioeconómico | Las comparaciones separadas resultaban demasiado generales |
| Selección del tercer quintil | Profundización en un caso específico | Identificación de una reducción de la brecha acompañada por un retroceso femenino |
| Incorporación de encuestas culturales | Análisis de registros individuales | Necesidad de fortalecer el procesamiento propio |
| Comparación histórica | Incorporación de promedio y mediana | Identificación de resultados aparentemente contradictorios |
| Análisis de distribución | Comparación de distintos tramos de libros | Comprender las diferencias dentro del grupo |
| Análisis de concentración | Cálculo del aporte de las lectoras intensivas | Explorar su influencia en el volumen de lectura |
| Análisis de sensibilidad | Aplicación de límites hipotéticos | Evaluar cuánto cambia el promedio |
| Diseño definitivo | Incorporación de estanterías, cuadrículas y collages | Fortalecer el carácter visual de la investigación |
| Documentación | Actualización de fichas, análisis y README | Mantener la coherencia con la versión publicada |

## 10. Problemas encontrados y soluciones

| Problema | Solución aplicada |
|---|---|
| Hipótesis inicial demasiado amplia | Reformulación a partir de los resultados disponibles |
| Dependencia de análisis publicados | Mayor trabajo con registros individuales |
| Repetición de conclusiones entre subhistorias | Construcción de un recorrido narrativo único |
| Diferencias metodológicas entre fuentes | Explicitación de sus limitaciones y uso de un enfoque exploratorio |
| Influencia de cantidades elevadas de libros | Análisis de concentración y sensibilidad |
| Dificultades para interpretar indicadores | Incorporación de explicaciones y ejercicios visuales |
| Errores en Google Colab | Revisión del código, los archivos y las variables |
| Problemas de visualización en HTML | Corrección de rutas e integración de recursos |
| Integración del gráfico Altair | Exportación como HTML e incorporación mediante iframe |
| Documentación desactualizada | Revisión de los documentos de la Entrega 06 |
| Archivos distribuidos entre distintas entregas | Organización de las bases y resultados en la entrega definitiva |

## 11. Pruebas finales

Durante la implementación realizamos comprobaciones de los resultados obtenidos en Google Colab y del funcionamiento de la webstory en el navegador.

### Comprobaciones realizadas durante el desarrollo

- [x] Revisión de las principales cifras obtenidas mediante el procesamiento de datos.
- [x] Comprobación del gráfico de Altair.
- [x] Revisión del funcionamiento de los gráficos interactivos en computador.
- [x] Incorporación de los collages literarios.
- [x] Actualización de la metodología de la webstory.
- [x] Exportación del notebook definitivo.
- [x] Exportación de los análisis complementarios.
- [x] Actualización de los documentos principales de la Entrega 06.

### Comprobaciones de la publicación definitiva

- [ ] Verificar el funcionamiento de la última versión publicada en GitHub Pages.
- [ ] Comprobar la visualización desde un dispositivo móvil.
- [ ] Revisar los enlaces a las fuentes y documentos.
- [ ] Confirmar la disponibilidad de las bases de entrada y los CSV de resultados.
- [ ] Verificar que los últimos cambios estén incorporados al repositorio.
- [ ] Contrastar la entrega definitiva con los requisitos del enunciado.

## 12. Decisiones editoriales

Las principales decisiones editoriales del proyecto fueron:

- Dejar de utilizar la pandemia como explicación central.
- Cruzar las variables de género y nivel socioeconómico.
- Utilizar el tercer quintil como punto de partida.
- Dar mayor protagonismo a las encuestas de comportamiento lector.
- Profundizar en las diferencias entre promedio y mediana.
- Incorporar los análisis de distribución, concentración y sensibilidad.
- Descartar dimensiones que no contribuían directamente al recorrido narrativo.
- Utilizar la interactividad como parte del descubrimiento de los resultados.
- Incorporar recursos gráficos relacionados con los libros.
- Evitar establecer relaciones causales que las fuentes no permiten demostrar.
- Construir una conclusión abierta que retome las preguntas de la investigación.

Estas decisiones fueron desarrolladas considerando los resultados obtenidos, las propuestas de asistencia de IA y la retroalimentación recibida durante el semestre.

## 13. Reflexión final

El desarrollo de esta webstory nos permitió comprender que una investigación periodística puede cambiar considerablemente a medida que se profundiza en los datos.

La historia que presentamos en la entrega final es distinta de la que imaginamos al comienzo del semestre.

Inicialmente buscábamos explicar las desigualdades educativas y las posibles consecuencias de la pandemia. Sin embargo, los resultados nos llevaron a cuestionar también la manera en que medimos y comprendemos los hábitos lectores.

Uno de nuestros principales aprendizajes fue reconocer que un indicador aparentemente positivo puede ocultar realidades muy distintas.

También comprendimos la importancia de distinguir entre aquello que podemos afirmar a partir de los datos y aquello que solo podemos plantear como una posible interpretación.

El uso de herramientas digitales y de inteligencia artificial facilitó el desarrollo del proyecto, pero también nos enfrentó a la necesidad de revisar críticamente sus propuestas y reconocer sus limitaciones.

Nuestra intención final fue construir una investigación visual que invitara al lector a participar en el descubrimiento de los resultados y a cuestionar lo que aparentemente muestran los números.

## 14. Enlaces y documentación

- [Webstory publicada](https://jacintabulnes.github.io/pisa-chile-educacion/)
- [Repositorio del proyecto](https://github.com/Jacintabulnes/pisa-chile-educacion)
- [README de la Entrega 06](README.md)
- [Análisis de las visualizaciones](visualizaciones/analisis_visualizaciones.md)
- [Análisis del diseño](diseno-historia/analisis_diseno.md)
- [Fichas técnicas](visualizaciones/base_datos/fichas_tecnicas.md)
- [Bases de entrada y diccionarios](visualizaciones/base_datos/bases_entrada/)
- [Resultados de la investigación](visualizaciones/base_datos/resultados_webstory_definitivo/)
- [Análisis complementarios](visualizaciones/base_datos/analisis_complementarios/)
- [Notebook definitivo](visualizaciones/codigo/Investigacion_lectura_Chile.ipynb)
- [Código HTML de la webstory](../docs/index.html)
- [Visualización de Altair](../docs/brechas_pisa_altair.html)
