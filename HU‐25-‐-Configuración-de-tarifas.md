### HU-25 — Configuración de tarifas
*(RF-19)*
 
| Campo | Valor |
|---|---|
| **Número** | HU-25 |
| **Usuario** | Administrador |
| **Nombre historia** | Configuración de tarifas |
| **Prioridad en negocio** | Media |
| **Riesgo en desarrollo** | Bajo |
| **Puntos estimados** | 2 |
| **Iteración asignada** | 2 |
| **Programador responsable** | Javier |
| **Estado** | ✅ Hecha |
 
**Descripción:**
Como administrador quiero definir y modificar las tarifas de mi parqueadero, por hora o por día, para que los clientes vean el precio correcto al buscar y reservar.
 
**Validación:**
- El administrador puede definir y modificar tarifas por hora y/o por día.
- Las nuevas tarifas se reflejan únicamente en búsquedas y reservas posteriores a la modificación.
**Implementación actual:** Tarifas de carro por hora, día y noche, y de moto por hora, día y noche, editables; solo afectan reservas y búsquedas posteriores.
 
**INVEST:**
 
| I | N | V | E | S | T |
|:-:|:-:|:-:|:-:|:-:|:-:|
| ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
 
Historia pequeña y autocontenida; el criterio "no afecta reservas ya hechas" la hace fácilmente testeable con un caso antes/después del cambio.