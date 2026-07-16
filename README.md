# Conflicto Armado en Colombia: Análisis Histórico

Este repositorio contiene un dashboard analítico e interactivo desarrollado como un ejercicio pedagógico de ciencia de datos. Su propósito es permitir a los usuarios explorar las fluctuaciones del conflicto armado en Colombia a través de diferentes periodos presidenciales (1982-2026).

## Descripción del Proyecto

El dashboard, implementado en un único archivo HTML (`dashboard_conflicto_colombia.html`), visualiza datos históricos del conflicto, contrastando hitos importantes con las cifras de muertes y diferenciando el impacto entre la población civil y la fuerza militar. Utiliza Tailwind CSS para el diseño visual y Chart.js para los gráficos interactivos.

## Contexto del Desarrollo

Este proyecto fue desarrollado bajo el siguiente marco académico e investigativo:
- **Propósito:** Ejercicio sobre visualización de datos en series de tiempo para el curso de analítica de datos.
- **Facilitador:** David Murcia (Tecnoacademia Itagüí) - [davidmurcia001@gmail.com](mailto:davidmurcia001@gmail.com).
- **Investigación:** Semillero de investigación SITAI.
- **Institución:** Centro Tecnológico del Mobiliario SENA - Complejo Sur.

## Funcionalidades del Dashboard

- **Métricas Clave:** Visualización inmediata del total estimado de víctimas, proporción civil afectada, picos históricos y descensos en las fatalidades.
- **Gráfico Interactivo:** Un gráfico de barras que muestra la cantidad de víctimas (civiles y militares) por periodo presidencial. Permite alternar entre vista acumulada (apilada) y comparativa (lado a lado).
- **Análisis Contextual:** Al hacer clic en las barras del gráfico o usar el menú desplegable, el panel de análisis se actualiza para mostrar un resumen detallado y los hitos históricos del periodo seleccionado.
- **Exportación de Datos:** Botón integrado para descargar un archivo CSV con los datos visualizados en el dashboard.
- **Guía Metodológica:** Sección orientada a aprendices de ciencia de datos, con pasos sugeridos (como procesos ETL, detección de atípicos e ingeniería de características) para analizar este tipo de datos en Python.

## Instrucciones de Uso

1. **Clonar o descargar:** Clona este repositorio o descarga los archivos.
2. **Abrir el dashboard:** Simplemente haz doble clic en el archivo `dashboard_conflicto_colombia.html` para abrirlo en tu navegador web de preferencia. No se requiere de un servidor local, ya que utiliza librerías a través de CDNs (conexión a internet es necesaria para cargar estilos y gráficos).
3. **Interactuar:**
   - Observa las métricas principales en la parte superior.
   - Pasa el cursor sobre el gráfico para ver cifras exactas.
   - Haz clic en las barras del gráfico o selecciona un periodo en el menú desplegable de la derecha para actualizar el contexto histórico.
   - Usa los botones "Acumulado" y "Comparativo" para cambiar el modo de visualización del gráfico.
   - Haz clic en "Descargar Datos en CSV" si deseas trabajar con la base de datos subyacente.

## Tecnologías Utilizadas

- HTML5 / CSS3
- JavaScript (Vanilla)
- [Tailwind CSS](https://tailwindcss.com/) (vía CDN)
- [Chart.js](https://www.chartjs.org/) (vía CDN)
