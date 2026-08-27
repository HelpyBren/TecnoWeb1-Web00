# Hoja de vida - HTML5

## Nombre del estudiante
Brenett Eichentopf Sanchez

## Carrera
Ingeniería de Sistemas — Universidad Católica Boliviana "San Pablo"

## Descripción
Página web personal (hoja de vida) desarrollada con HTML5 nativo, sin frameworks ni
librerías externas de CSS o JavaScript. Presenta el perfil profesional, formación
académica, experiencia, habilidades, certificaciones, idiomas, proyectos, un
portafolio multimedia y un formulario de contacto.

## Etiquetas HTML5 utilizadas
- Estructura: `header`, `nav`, `main`, `section`, `article`, `footer`
- Texto: `h1`-`h3`, `p`, `strong`, `em`, `mark`, `small`, `time`
- Listas: `ul`, `li`
- Tablas: `table`, `caption`, `thead`, `tbody`, `tr`, `th`, `td`
- Multimedia: `figure`, `figcaption`, `img`, `audio`, `video`, `track`
- Formularios: `form`, `fieldset`, `legend`, `label`, `input`, `textarea`, `select`, `option`, `button`
- Otros: `address`, `details`, `summary`, `progress`, `meter`, `picture`, `source`, `dialog`

## Reto adicional implementado
- `<picture>` con `<source>` para la imagen de portada y la foto de perfil (responsive)
- `<details>`/`<summary>` en la sección de habilidades
- `<dialog>` para mostrar la información de contacto (se muestra con el atributo `open`, ya que el proyecto no usa JavaScript)
- `<progress>` para el avance de semestres de la carrera
- `<meter>` para el nivel de dominio en tecnologías
- `<nav>` con navegación interna por anclas (`#id`) a cada sección
- Enlace de descarga del CV en PDF (`download`) en el encabezado

## Elementos de accesibilidad implementados
- Atributo `lang="es"` en la etiqueta `html`
- Enlace "Saltar al contenido principal"
- `alt` descriptivo en todas las imágenes
- `label` asociado a cada campo del formulario mediante `for`/`id`
- Jerarquía de encabezados: un solo `h1` por página, `h2` para secciones, `h3` para subsecciones
- Atributos `aria-label`, `aria-labelledby` y `aria-describedby`
- Campos obligatorios marcados con `required`, y validación con `pattern`, `minlength`, `maxlength`

## Instrucciones para visualizar el proyecto
1. Descargar o clonar el repositorio.
2. Colocar tus propias imágenes en `assets/images/` (foto.jpg, proyecto.jpg, nether.png),
   tu audio en `assets/audio/presentacion.mp3` y tu video en `assets/video/proyecto.mp4`.
3. Abrir el archivo `index.html` directamente en cualquier navegador moderno
   (no requiere servidor ni instalación de dependencias).
