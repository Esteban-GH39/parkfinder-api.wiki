### HU-18 — Registro del parqueadero (con representante)
*(RF-14 — actualizada)*
 
| Campo | Valor |
|---|---|
| **Número** | HU-18 |
| **Usuario** | Administrador |
| **Nombre historia** | Registro del parqueadero (con representante) |
| **Prioridad en negocio** | Alta |
| **Riesgo en desarrollo** | Bajo |
| **Puntos estimados** | 5 |
| **Iteración asignada** | 2 |
| **Programador responsable** | Javier |
| **Estado** | Hecha |
 
**Descripción:**
Como administrador quiero registrar mi parqueadero con nombre, dirección, ubicación geográfica, capacidad total, tarifas, horario y el nombre del representante o responsable del negocio para que quede disponible en las búsquedas de los clientes y tenga un contacto principal asociado.
 
**Validación:**
- El registro exige nombre, dirección, ubicación geográfica, capacidad total, tarifas y horario de atención.
- El registro exige además el nombre del representante o responsable del parqueadero.
- El representante queda asociado como contacto principal del parqueadero registrado.
- Un parqueadero registrado correctamente queda disponible para ser encontrado en las búsquedas del cliente (HU-03).
**Implementación actual:** Registro de parqueadero con representante, capacidades de carro y moto, tarifas y horario (`POST /parqueaderos`).
 
**INVEST:**
 
| I | N | V | E | S | T |
|:-:|:-:|:-:|:-:|:-:|:-:|
| ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
 
Precondición de todo el módulo de búsqueda/reserva del cliente; se separó de la edición (HU-20) porque son dos operaciones (creación vs. modificación) con criterios de aceptación distintos. **Actualizada** respecto a la versión anterior para incluir el dato del representante, solicitado por el equipo — sigue siendo un único flujo de registro, por lo que no se dividió en dos historias.