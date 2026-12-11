# Análisis del sistema

## Problema
La información de rescates puede quedar dispersa y dificultar el seguimiento de animales, responsables, tratamientos y adopciones. Se propone centralizar expedientes y registrar cada cambio.

## Actores
- Ciudadano/reportante: informa de un animal en riesgo.
- Voluntario: apoya el rescate y registra novedades.
- Veterinario: evalúa y registra tratamientos.
- Administrador: registra casos, asigna responsables y supervisa adopciones.
- Adoptante: presenta una solicitud.

## Requerimientos funcionales
RF01 reportar; RF02 crear expediente; RF03 registrar animal; RF04 clasificar especie; RF05 asignar responsables; RF06 consultar casos; RF07 registrar novedades; RF08 registrar tratamientos; RF09 actualizar estado; RF10 gestionar adopción; RF11 notificar eventos; RF12 administrar usuarios.

## Requerimientos no funcionales
Seguridad, mantenibilidad, escalabilidad, trazabilidad, usabilidad, integridad y disponibilidad.

## Estados
Reportado, Rescatado, En evaluación, En tratamiento, Disponible para adopción, Adoptado y Cerrado.
