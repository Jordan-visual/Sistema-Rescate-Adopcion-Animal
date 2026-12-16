# Sistema de Control de Rescate y Adopción Animal

Proyecto académico de análisis y diseño para la asignatura Desarrollo de Sistemas Informáticos, Unidad 1.

## Alcance

Este repositorio documenta la arquitectura lógica propuesta. No contiene una aplicación funcional ni código de producción.

## Contenido

* `docs/`: análisis, patrones y el informe académico.
* `diagramas/`: fuentes PlantUML y diagramas exportados.
* `evidencias/`: capturas reales de la ejecución de Git y del repositorio.

## Patrones documentados

* Singleton: `GestorCasos`.
* Observer: `NotificadorRescate` y `SuscriptorRescate`.
* Factory Method: `AnimalFactory` y fábricas concretas.

## Arquitectura

MVC organiza presentación, control y dominio. El dominio utiliza los patrones indicados y una abstracción `CasoRepository` para la persistencia.

## Gitflow

Ramas solicitadas:

* `master`: versión estable.
* `develop`: integración.
* `feature/*`: avances por funcionalidad.

## Importante

Completar `evidencias/` con capturas auténticas tomadas después de ejecutar `git add`, `git commit`, `git push`, y verificar la URL pública antes de entregar.







## Actividad 5: Biblioteca de componentes UI (Design System)



### Presentación

Se desarrolló TRAZA, una biblioteca de componentes visuales reutilizables para el sistema de control de rescates y adopciones animales, utilizando CSS3 puro.



### Archivos principales

- `index.html`: contiene la demostración visual de los componentes.

- `style.css`: contiene las variables corporativas y los estilos reutilizables.



### Componentes disponibles



**1. Botones**

- `.btn-primary`: botón de acción principal.

- `.btn-secondary`: botón de acción secundaria.

- `.btn-danger`: botón para acciones de riesgo.



**2. Formularios**

- `.form-control`: estilos para campos de texto y listas desplegables.

- Incluye estados visuales al pasar el cursor y al recibir el foco.



**3. Tarjetas**

- `.animal-card`: contenedor para presentar información de animales.

- Incluye bordes redondeados y sombras.



**4. Alertas y etiquetas**

- `.badge-high`: identifica urgencia alta.

- `.badge-medium`: identifica urgencia media.

- `.badge-low`: identifica urgencia baja.



### Identidad visual

Los colores corporativos se gestionan mediante variables CSS declaradas en `:root`, incluyendo colores primarios, secundarios, éxito, error y advertencia.



### Cómo visualizar el proyecto

1. Descargar o clonar el repositorio.

2. Abrir `index.html` en un navegador.

3. Verificar los componentes y sus estados de interacción.

4. Consultar `style.css` para revisar los estilos.



### Tecnologías utilizadas

- HTML5.

- CSS3 puro.

- Variables CSS.

- Flexbox y CSS Grid.

- Pseudoclases y Media Queries.



### Objetivo

Mantener una interfaz visual consistente, reutilizable, accesible y adaptable para el sistema de rescate y adopción animal.






## Actividad 5: Biblioteca de Componentes UI

### Presentación
Se desarrolló TRAZA, una biblioteca de componentes visuales reutilizables para el sistema de control de rescates y adopciones animales, utilizando HTML5 y CSS3 puro.

### Componentes implementados
- Botones primarios, secundarios y de peligro con estados hover y focus.
- Formularios con campos de texto y listas desplegables.
- Tarjetas para mostrar información de animales.
- Alertas para identificar urgencia alta, media y baja.

### Características técnicas
- Variables CSS mediante :root.
- Modelo de cajas box-sizing: border-box.
- Flexbox y CSS Grid.
- Pseudoclases de interacción.
- Media Queries.
- Diseño adaptable y accesible.
- Sin utilización de frameworks CSS.

### Archivos
- index.html: demostración de los componentes.
- style.css: biblioteca de estilos reutilizables.

### Visualización
Abrir index.html en un navegador para visualizar y probar los componentes.

### Repositorio
https://github.com/Jordan-visual/Sistema-Rescate-Adopcion-Animal



## Actividad 6: Diseño adaptable y layout responsivo

Se integró la biblioteca visual TRAZA en tres pantallas del sistema:

- `index.html`: Dashboard con indicadores, casos recientes y accesos directos.
- `reportar.html`: formulario demostrativo para registrar información de un rescate.
- `rescates.html`: listado de casos con filtros visuales y tabla adaptable.
- `ui-kit.html`: conserva la biblioteca de componentes desarrollada en la Actividad 5.
- `style.css`: hoja de estilos compartida por las pantallas.

### Técnicas aplicadas

- Metaetiqueta `viewport` en las páginas HTML.
- Flexbox para navegación, encabezados, formularios y distribución de elementos.
- CSS Grid para indicadores, paneles, tarjetas y campos de formulario.
- Media Queries para adaptar el contenido a escritorio, tablet y móvil.
- Tabla de rescates que cambia a tarjetas apiladas en pantallas pequeñas.
- Estados `:hover` y `:focus-visible` para mejorar la interacción y accesibilidad.

### Alcance

Las pantallas son una demostración académica de interfaz desarrollada con HTML5 y CSS3 puro. Los datos presentados son ilustrativos; no existe conexión con una base de datos ni servicios de backend.

### Comprobación

Abrir `index.html` en un navegador y navegar entre Dashboard, Reportar rescate y Casos de rescate. Para revisar los puntos de adaptación, utilizar las herramientas de desarrollador del navegador (F12) y probar anchos de escritorio, tablet y móvil.
