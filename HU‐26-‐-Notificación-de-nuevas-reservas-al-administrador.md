### HU-26 — Notificación de nuevas reservas al administrador
*(RF-20)*
 
| Campo | Valor |
|---|---|
| **Número** | HU-26 |
| **Usuario** | Administrador |
| **Nombre historia** | Notificación de nuevas reservas al administrador |
| **Prioridad en negocio** | Media |
| **Riesgo en desarrollo** | Medio |
| **Puntos estimados** | 3 |
| **Iteración asignada** | 7 |
| **Programador responsable** | Por asignar |
| **Estado** | Parcial |
 
**Descripción:**
Como administrador quiero recibir una notificación cada vez que se confirme una nueva reserva en mi parqueadero para anticipar la llegada del cliente.
 
**Validación:**
- Se notifica al administrador cada vez que se confirma una nueva reserva.
- La notificación incluye cliente, parqueadero, fecha, hora, valor y estado de la reserva.
**Implementación actual:** El dueño ve las nuevas reservas en su panel sin recargar (HU-22), pero **no** hay notificación activa (push, correo o mensaje).
 
**INVEST:**
 
| I | N | V | E | S | T |
|:-:|:-:|:-:|:-:|:-:|:-:|
| ⚠️ | ✅ | ✅ | ✅ | ✅ | ✅ |
 
Depende del evento de confirmación de reserva (HU-08); comparte mecanismo de notificaciones con HU-14, por lo que conviene desarrollarlas sobre el mismo servicio de mensajería.