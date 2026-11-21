### HU-20 — Edición del parqueadero con trazabilidad de cambios
*(RF-14)*
 
| Campo | Valor |
|---|---|
| **Número** | HU-20 |
| **Usuario** | Administrador |
| **Nombre historia** | Edición del parqueadero con trazabilidad de cambios |
| **Prioridad en negocio** | Alta |
| **Riesgo en desarrollo** | Medio |
| **Puntos estimados** | 5 |
| **Iteración asignada** | 2 |
| **Programador responsable** | Javier |
| **Estado** | Hecha |
 
**Descripción:**
Como administrador quiero modificar la información de mi parqueadero (nombre, dirección, ubicación, capacidad, tarifas, horario) y que los cambios relevantes queden registrados en un historial para tener trazabilidad.
 
**Validación:**
- El administrador puede modificar nombre, dirección, ubicación geográfica, capacidad total, tarifas y horario.
- Cada cambio relevante queda registrado en un historial mínimo de trazabilidad.
**Implementación actual:** Edición con historial de cambios (`PUT /parqueaderos/{id}` y `GET /parqueaderos/{id}/historial`).
 
**INVEST:**
 
| I | N | V | E | S | T |
|:-:|:-:|:-:|:-:|:-:|:-:|
| ⚠️ | ✅ | ✅ | ✅ | ✅ | ✅ |
 
Depende de que exista el parqueadero (HU-18); "historial mínimo" es negociable en cuanto a qué campos se versionan.