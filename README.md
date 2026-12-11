# Sistema de Control de Rescate y Adopción Animal

Proyecto académico de análisis y diseño para la asignatura Desarrollo de Sistemas Informáticos, Unidad 1.

## Alcance
Este repositorio documenta la arquitectura lógica propuesta. No contiene una aplicación funcional ni código de producción.

## Contenido
- `docs/`: análisis, patrones y el informe académico.
- `diagramas/`: fuentes PlantUML y diagramas exportados.
- `evidencias/`: capturas reales de la ejecución de Git y del repositorio.

## Patrones documentados
- Singleton: `GestorCasos`.
- Observer: `NotificadorRescate` y `SuscriptorRescate`.
- Factory Method: `AnimalFactory` y fábricas concretas.

## Arquitectura
MVC organiza presentación, control y dominio. El dominio utiliza los patrones indicados y una abstracción `CasoRepository` para la persistencia.

## Gitflow
Ramas solicitadas:
- `master`: versión estable.
- `develop`: integración.
- `feature/*`: avances por funcionalidad.

## Importante
Completar `evidencias/` con capturas auténticas tomadas después de ejecutar `git add`, `git commit`, `git push`, y verificar la URL pública antes de entregar.
