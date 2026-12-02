
# Proceso de desarrollo y uso de inteligencia artificial

**Proyecto:** Lectura en Chile: cuando cerrar las brechas no significa avanzar.

**Integrantes:** Jacinta Bulnes y Sofía Martínez.

## 1. Proceso de investigación

Nuestro proyecto comenzó con el interés de investigar las desigualdades educativas en Chile y las posibles consecuencias de la pandemia en los resultados de comprensión lectora.

Durante las primeras entregas exploramos distintas bases de datos y fuentes de información. Finalmente, decidimos concentrarnos en PISA, ya que nos permitía comparar los resultados de distintos años e incorporar variables como género y nivel socioeconómico.

A medida que avanzamos en la investigación y recibimos retroalimentación de la profesora, comprendimos que nuestro enfoque inicial era demasiado amplio y que necesitábamos identificar hallazgos más específicos.

También reconocimos que debíamos fortalecer el análisis propio de las bases de datos, en lugar de depender principalmente de conclusiones publicadas en otros informes.

## 2. Evolución de la hipótesis

Nuestra hipótesis inicial planteaba que la pandemia pudo haber profundizado las desigualdades en las oportunidades de aprendizaje.

Sin embargo, durante el desarrollo del proyecto identificamos que algunas brechas de comprensión lectora habían disminuido, aunque esto no necesariamente representaba una mejora en los resultados.

Este hallazgo nos llevó a reformular nuestro enfoque:

**La disminución de algunas brechas de comprensión lectora en Chile no necesariamente representa una mejora general del aprendizaje, ya que parte de esa reducción coincide con el retroceso de grupos que anteriormente obtenían mejores resultados.**

Decidimos dejar de lado la pandemia como explicación central, debido a que nuestras bases de datos no permiten establecer una relación causal directa.

## 3. Procesamiento y análisis de datos

Trabajamos con Google Colab y Python para organizar, limpiar y procesar las bases de datos utilizadas durante la investigación.

El análisis estuvo orientado principalmente a:

- Comparar los resultados de comprensión lectora entre distintos años.
- Desagregar los resultados según género y nivel socioeconómico.
- Identificar variaciones en los puntajes promedio.
- Analizar los porcentajes de estudiantes bajo el nivel 2 de comprensión lectora.
- Identificar casos específicos que permitieran profundizar en nuestra historia.

Uno de los resultados más relevantes fue lo ocurrido en el tercer quintil socioeconómico entre 2018 y 2022.

Mientras los hombres mejoraron sus puntajes, las mujeres experimentaron un retroceso. Esto provocó que la ventaja femenina observada en 2018 desapareciera en los resultados de 2022.

Este hallazgo se convirtió en el eje central de nuestra webstory.

Complementamos la investigación con información sobre hábitos lectores, utilizando las encuestas de comportamiento lector de 2014 y 2024.

Estas últimas fuentes fueron incorporadas como información contextual y no como una explicación causal de los resultados de PISA.

## 4. Especificación de la webstory

Antes de finalizar la implementación, definimos que nuestra webstory debía cumplir los siguientes objetivos:

- Comunicar de manera clara el deterioro de la comprensión lectora en Chile.
- Explicar por qué una reducción de las brechas no necesariamente representa una mejora.
- Presentar el tercer quintil como un caso concreto que permite comprender esta paradoja.
- Explicar conceptos estadísticos y educativos mediante recursos accesibles.
- Permitir que el usuario explore los resultados de distintos grupos.
- Incorporar información metodológica y acceso a las fuentes.
- Mantener una identidad visual coherente con el tema de la investigación.
- Facilitar la lectura desde diferentes dispositivos.

La webstory debía funcionar como un reportaje periodístico en el que los textos, las visualizaciones y los elementos interactivos se complementaran.

## 5. Desarrollo de la identidad visual

Durante las entregas anteriores desarrollamos un manual de identidad, arquetipos de usuarios y wireframes.

Estos recursos nos permitieron definir una propuesta gráfica antes de avanzar hacia la implementación de la página.

Buscamos construir una estética editorial relacionada con la lectura y la educación, utilizando colores cálidos, tipografías legibles y una jerarquía visual que permitiera distinguir los textos, los gráficos y las cifras destacadas.

En la versión final mantuvimos esta propuesta como referencia, realizando modificaciones para adaptarla a las necesidades de la historia.

## 6. Implementación técnica

Para desarrollar la webstory utilizamos las siguientes herramientas:

| Herramienta | Función |
|---|---|
| Google Colab | Procesamiento y análisis de datos |
| Python | Limpieza, organización y cálculo de resultados |
| Altair | Desarrollo de visualizaciones durante el semestre |
| HTML | Estructura y contenido de la webstory |
| CSS | Diseño visual y distribución de los elementos |
| JavaScript | Interactividad y comportamiento de la página |
| Visual Studio Code | Edición de los archivos del proyecto |
| GitHub Desktop | Gestión de los cambios del repositorio |
| GitHub Pages | Publicación de la webstory |
| ChatGPT | Apoyo técnico y asistencia durante el desarrollo |

La implementación fue un proceso progresivo, en el que realizamos modificaciones tanto en el contenido como en la estructura y el funcionamiento de la página.

## 7. Uso de inteligencia artificial

Durante el desarrollo del proyecto utilizamos ChatGPT como herramienta de apoyo.

La inteligencia artificial nos permitió resolver dificultades técnicas y avanzar en aspectos del proyecto que requerían conocimientos de programación y manejo de herramientas digitales.

Su utilización también nos ayudó a comprender procedimientos, organizar archivos y revisar distintas alternativas de implementación.

### 7.1. Principales encargos realizados a la IA

| Encargo | Finalidad |
|---|---|
| Orientación en Google Colab | Comprender cómo cargar y procesar las bases de datos |
| Asistencia con código Python | Realizar operaciones y resolver errores de programación |
| Apoyo en visualizaciones | Implementar gráficos a partir de los datos seleccionados |
| Asistencia con HTML | Organizar la estructura de la webstory |
| Asistencia con CSS | Adaptar la identidad visual al medio web |
| Asistencia con JavaScript | Incorporar elementos interactivos |
| Resolución de errores | Identificar problemas de funcionamiento y posibles soluciones |
| Organización del repositorio | Mantener una estructura ordenada de archivos |
| Apoyo en la documentación | Organizar y revisar la presentación del proceso |


### 7.2. Responsabilidad periodística del equipo

La investigación, la selección de las fuentes, la interpretación de los resultados, el análisis periodístico y las decisiones editoriales fueron responsabilidad de ambas integrantes.

Utilizamos la inteligencia artificial como una herramienta complementaria, sin reemplazar nuestro criterio periodístico.

Las propuestas recibidas fueron consideradas en función de los objetivos de nuestra investigación y de las observaciones realizadas por la profesora durante el semestre.

La responsabilidad sobre los datos, las conclusiones y el contenido publicado corresponde al equipo.

## 8. Modificaciones e iteraciones

Durante el desarrollo de la webstory realizamos distintas modificaciones a partir de los resultados de la investigación y de la retroalimentación recibida.

### 8.1. Reorganización de la historia

En una primera versión, la webstory estaba dividida en dos subhistorias: género y nivel socioeconómico.

Sin embargo, ambas terminaban comunicando conclusiones similares.

Decidimos reemplazar esta estructura por un recorrido más lineal, que comienza con el contexto nacional y avanza hacia el caso específico del tercer quintil.

### 8.2. Fortalecimiento del análisis de datos

Una de las principales observaciones recibidas durante el semestre fue la necesidad de trabajar directamente con las bases de datos.

A partir de esta retroalimentación, profundizamos en el procesamiento de los resultados y en las comparaciones entre grupos.

Esto nos permitió identificar hallazgos más específicos y fortalecer el respaldo de nuestra historia.

### 8.3. Simplificación de las visualizaciones

Durante las primeras versiones incorporamos una mayor cantidad de gráficos y dimensiones de análisis.

Para la versión final decidimos priorizar aquellos recursos que contribuían directamente a explicar el hallazgo principal.

También reemplazamos algunas comparaciones extensas por cifras destacadas y recursos explicativos.

### 8.4. Incorporación de explicaciones

Identificamos que algunos conceptos podían resultar difíciles de comprender para un lector sin conocimientos previos sobre PISA.

Por esta razón, incorporamos explicaciones sobre los quintiles socioeconómicos y el nivel básico de comprensión lectora.

### 8.5. Modificaciones en la implementación

La reorganización de la historia requirió modificar la estructura HTML, la distribución de los elementos visuales y las interacciones de los gráficos.

También fue necesario reorganizar los archivos del repositorio para distinguir los recursos de publicación de la documentación académica.

## 9. Problemas encontrados y soluciones

| Problema | Solución aplicada |
|---|---|
| Hipótesis inicial demasiado amplia | Reformulación del enfoque a partir de los resultados |
| Dependencia de análisis publicados | Mayor trabajo directo con las bases de datos |
| Repetición de conclusiones entre subhistorias | Construcción de una narrativa central |
| Dificultades para interpretar conceptos estadísticos | Incorporación de explicaciones y recursos gráficos |
| Errores durante el procesamiento en Google Colab | Revisión del código y de la carga de archivos |
| Exceso de información en algunas secciones | Selección de los resultados más relevantes |
| Dificultades en la organización del repositorio | Separación de datos, código, imágenes y documentación |
| Dificultades durante la implementación web | Revisión y modificación progresiva del código |

## 10. Pruebas finales

Para comprobar la calidad y el funcionamiento de la webstory, definimos los siguientes aspectos de revisión:

- [ ] Verificar que las cifras coincidan con las bases de datos procesadas.
- [ ] Comprobar que las fuentes estén correctamente identificadas.
- [ ] Revisar la coherencia entre los textos y las visualizaciones.
- [ ] Comprobar el funcionamiento de los selectores interactivos.
- [ ] Verificar los enlaces de navegación y metodología.
- [ ] Revisar la carga de imágenes y recursos gráficos.
- [ ] Comprobar la visualización desde un computador.
- [ ] Comprobar la visualización desde un dispositivo móvil.
- [ ] Revisar los archivos de documentación.
- [ ] Verificar el funcionamiento de la versión definitiva publicada en GitHub Pages.

## 11. Decisiones tomadas por el equipo

Las principales decisiones periodísticas y editoriales fueron:

- Seleccionar la comprensión lectora como tema central de la investigación.
- Trabajar principalmente con los resultados de PISA.
- Reformular la hipótesis inicial.
- Cruzar las variables de género y nivel socioeconómico.
- Seleccionar el tercer quintil como caso principal.
- Incorporar los resultados bajo el nivel 2 para dimensionar el problema.
- Utilizar los hábitos lectores como información contextual.
- Construir una estructura narrativa lineal.
- Seleccionar las visualizaciones que mejor respaldan la historia.
- Definir la identidad visual y el enfoque editorial del reportaje.

Estas decisiones fueron tomadas considerando los resultados de la investigación, los objetivos del proyecto y la retroalimentación recibida durante el semestre.

## 12. Reflexión final

El desarrollo de esta webstory nos permitió comprender la importancia de combinar el trabajo periodístico con el análisis de datos y el diseño de información.

Uno de nuestros principales aprendizajes fue reconocer que una investigación puede cambiar considerablemente a medida que se profundiza en los datos.

La historia que presentamos en la entrega final es distinta de la que imaginamos al comienzo del semestre, precisamente porque los resultados nos permitieron identificar una dimensión más específica del problema.

El uso de herramientas digitales y de inteligencia artificial facilitó distintas etapas del desarrollo, mientras que la investigación y las decisiones periodísticas se mantuvieron como el centro de nuestro trabajo.

## 13. Enlaces y documentación

- [Webstory publicada](https://jacintabulnes.github.io/pisa-chile-educacion/)
- [Repositorio del proyecto](https://github.com/Jacintabulnes/pisa-chile-educacion)
- [README de la Entrega 06](README.md)
- [Análisis de las visualizaciones](visualizaciones/analisis_visualizaciones.md)
- [Análisis del diseño](diseno-historia/analisis_diseno.md)
- [Bases de datos procesadas](visualizaciones/base_datos/)
- [Código y notebook](visualizaciones/codigo/)
