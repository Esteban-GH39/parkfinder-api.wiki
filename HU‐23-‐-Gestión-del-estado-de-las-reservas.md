### HU-23 — Gestión del estado de las reservas
*(RF-17)*
 
| Campo | Valor |
|---|---|
| **Número** | HU-23 |
| **Usuario** | Administrador |
| **Nombre historia** | Gestión del estado de las reservas |
| **Prioridad en negocio** | Media |
| **Riesgo en desarrollo** | Bajo |
| **Puntos estimados** | 3 |
| **Iteración asignada** | 5 |
| **Programador responsable** | Esteban |
| **Estado** | Hecha |
 
**Descripción:**
Como administrador quiero consultar el detalle de las reservas y marcarlas como atendida/completada cuando el cliente llegue y ocupe el cupo, para mantener el estado real del parqueadero.
 
**Validación:**
- El administrador puede consultar el detalle de cualquier reserva de su parqueadero.
- El administrador puede marcar una reserva como atendida/completada.
**Implementación actual:** El dueño valida el código de reserva (`POST /reservas/{id}/validar`), registra el ingreso por reserva y la salida; con la salida la reserva queda completada.
 
**INVEST:**
 
| I | N | V | E | S | T |
|:-:|:-:|:-:|:-:|:-:|:-:|
| ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
 
Habilita el estado "completada" que usa el historial del cliente (HU-12) y la calificación (HU-13); es pequeña y verificable con un solo caso de uso.