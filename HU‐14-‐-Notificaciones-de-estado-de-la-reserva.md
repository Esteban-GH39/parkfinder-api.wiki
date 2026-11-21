### HU-14 — Notificaciones de estado de la reserva
*(RF-12)*
 
| Campo | Valor |
|---|---|
| **Número** | HU-14 |
| **Usuario** | Cliente |
| **Nombre historia** | Notificaciones de estado de la reserva |
| **Prioridad en negocio** | Media |
| **Riesgo en desarrollo** | Medio |
| **Puntos estimados** | 5 |
| **Iteración asignada** | 7 |
| **Programador responsable** | Por asignar |
| **Estado** | Pendiente |
 
**Descripción:**
Como cliente quiero recibir notificaciones sobre confirmación, cancelación automática y proximidad al vencimiento de mis reservas para estar informado sin tener que consultar manualmente.
 
**Validación:**
- Se notifica al cliente cuando su reserva se confirma.
- Se notifica al cliente cuando su reserva se cancela automáticamente.
- Se notifica al cliente cuando su reserva está próxima a vencer.
**Implementación actual:** No hay mecanismo de notificaciones. Solo existe el estado visible en "Mis reservas".
 
**INVEST:**
 
| I | N | V | E | S | T |
|:-:|:-:|:-:|:-:|:-:|:-:|
| ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
 
Se separó de las alertas de disponibilidad (HU-15) porque son dos disparadores y audiencias distintas dentro del mismo RF-12.