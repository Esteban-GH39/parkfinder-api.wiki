### HU-12 — Historial de reservas del cliente
*(RF-10)*
 
| Campo | Valor |
|---|---|
| **Número** | HU-12 |
| **Usuario** | Cliente |
| **Nombre historia** | Historial de reservas del cliente |
| **Prioridad en negocio** | Media |
| **Riesgo en desarrollo** | Bajo |
| **Puntos estimados** | 3 |
| **Iteración asignada** | 6 |
| **Programador responsable** | Esteban |
| **Estado** | Parcial |
 
**Descripción:**
Como cliente quiero consultar el historial de mis reservas para revisar parqueadero, fecha, hora, valor y estado de cada una.
 
**Validación:**
- El historial muestra parqueadero, fecha, hora, valor y estado de cada reserva.
- Los estados posibles incluyen como mínimo: pendiente, confirmada, cancelada, expirada y completada.
**Implementación actual:** Pantalla "Mis reservas" separada de la búsqueda, con filtros Por pagar, Confirmadas y Pasadas (`GET /reservas/cliente/{id}`), código de reserva y botón Pagar. **Ajuste pendiente:** mostrar el valor de cada reserva y distinguir "Cancelada" de "Vencida" en la tarjeta (hoy ambas salen como Vencida).
 
**INVEST:**
 
| I | N | V | E | S | T |
|:-:|:-:|:-:|:-:|:-:|:-:|
| ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
 
Historia de solo consulta, fácilmente testeable creando reservas en distintos estados y verificando su listado.