# Metodología PRESUME — Herramientas y Materiales Abiertos (ARU / IPLANEG Guanajuato)

Repositorio público de apoyo al curso de capacitación municipal de la **Metodología PRESUME** (*Patrimonio, Riesgos, Ecosistema, Servicios e Infraestructura, Uso de Suelo, Movilidad y Economía*), desarrollada por la **Alianza para la Regeneración Urbana (ARU)** en colaboración con el **Instituto de Planeación, Estadística y Geografía del Estado de Guanajuato (IPLANEG)**.

## Contenido del sitio (GitHub Pages)

* **`index.html`**: Visor territorial interactivo paso a paso para georreferenciar proyectos municipales (1 clic por localidad/AGEB, múltiples puntos editables, trazo de líneas/corredores, dibujo de polígonos o importación masiva de `.csv` / `.geojson`), cargar expedientes `.json` previos para editarlos y exportar el expediente `.json` con la cadena de valor público y la autoevaluación justificada en las 7 dimensiones PRESUME.
  * **Flujo por etapas (Coursebox):** Por defecto inicia en modo de 2 pasos (`?etapa=geo`) para entregar solo la georreferenciación (`_geo.json`). Para completar la justificación y las 7 dimensiones con texto explicativo (`_completo.json`), se puede activar el modo de 4 pasos desde el botón superior o abriendo con `?etapa=completa`.
  * **Continuidad entre etapas:** El botón **Cargar expediente (.json)** restaura municipio, datos básicos, geometrías (incluyendo puntos, líneas y polígonos) y respuestas previas.
* **`docs/manual_presume_2026.pdf`**: Booklet oficial *PRESUME: Metodología para evaluar el impacto territorial de proyectos estratégicos. Manual para gobiernos locales*.
* **`prompts.html`**: Banco interactivo con los **6 Tips de aplicación con Inteligencia Artificial** del manual, listos para copiar en un clic.
* **`presentacion.html`**: Presentación ejecutiva en *Reveal.js* sobre la metodología, las 7 dimensiones y los 6 pasos.
* **`plantillas/plantilla_puntos_presume.csv`**: Plantilla de ejemplo para carga masiva de proyectos multi-sede.

## Cómo citar la metodología

> David, L., y Ochoa, R. (2026). *PRESUME: Metodología para evaluar el impacto territorial de proyectos estratégicos. Manual para gobiernos locales*. Alianza para la Regeneración Urbana (ARU).

## Licencia

Este material se distribuye bajo la licencia **Creative Commons Atribución 4.0 Internacional (CC BY 4.0)**. Consulta el archivo `LICENSE`.
