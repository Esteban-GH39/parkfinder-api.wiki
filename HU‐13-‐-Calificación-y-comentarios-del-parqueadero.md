### HU-13 — Calificación y comentarios del parqueadero
*(RF-11)*
 
| Campo | Valor |
|---|---|
| **Número** | HU-13 |
| **Usuario** | Cliente |
| **Nombre historia** | Calificación y comentarios del parqueadero |
| **Prioridad en negocio** | Media |
| **Riesgo en desarrollo** | Bajo |
| **Puntos estimados** | 3 |
| **Iteración asignada** | 6 |
| **Programador responsable** | Esteban |
| **Estado** | Hecha |
 
**Descripción:**
Como cliente quiero calificar un parqueadero de 1 a 5 estrellas y dejar un comentario opcional después de haber completado una reserva para compartir mi experiencia con otros usuarios.
 
**Validación:**
- La calificación acepta valores de 1 a 5 estrellas.
- El comentario es opcional.
- Solo se puede calificar un parqueadero si el cliente completó una reserva en él.
**Implementación actual:** Calificación de 1 a 5 y comentario opcional, solo si el cliente tiene una estadía con la salida ya registrada y una sola vez por parqueadero (`/calificaciones`). El cliente ve promedio y comentarios en el detalle y el dueño los ve en "Opiniones".
 
**INVEST:**
 
| I | N | V | E | S | T |
|:-:|:-:|:-:|:-:|:-:|:-:|
| ⚠️ | ✅ | ✅ | ✅ | ✅ | ✅ |
 
Depende de que exista al menos una reserva en estado "completada" (HU-23); el resto de criterios INVEST se cumple sin restricciones.