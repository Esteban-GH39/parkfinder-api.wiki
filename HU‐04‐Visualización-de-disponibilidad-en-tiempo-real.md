### HU-04 — Visualización de disponibilidad en tiempo real
*(RF-03)*
 
| Campo | Valor |
|---|---|
| **Número** | HU-04 |
| **Usuario** | Cliente |
| **Nombre historia** | Visualización de disponibilidad en tiempo real |
| **Prioridad en negocio** | Alta |
| **Riesgo en desarrollo** | Alto |
| **Puntos estimados** | 8 |
| **Iteración asignada** | 3 |
| **Programador responsable** | Dylan |
| **Estado** | Hecha |
 
**Descripción:**
Como cliente quiero ver la cantidad de cupos disponibles de cada parqueadero al momento de consultarlo para tomar una decisión de reserva con información actualizada.
 
**Validación:**
- Cada parqueadero muestra su cantidad de cupos disponibles al momento de la consulta.
- La disponibilidad se actualiza ante reservas, cancelaciones y actualizaciones del administrador.
- No se muestra información de disponibilidad desactualizada al cliente.
**Implementación actual:** Cada parqueadero devuelve `cuposDisponibles` (y cupos de carro y moto por separado), que descuentan reservas retenidas, confirmadas, estadías y ajustes manuales. El cliente lo ve al consultar o volver a la lista; el panel del dueño se refresca solo cada 5 s (no hay websockets).
 
**INVEST:**
 
| I | N | V | E | S | T |
|:-:|:-:|:-:|:-:|:-:|:-:|
| ⚠️ | ✅ | ✅ | ✅ | ✅ | ✅ |
 
Depende de que exista el registro de ocupación del administrador (HU-21); se documenta la dependencia para el sprint planning, el resto de criterios INVEST se cumple.