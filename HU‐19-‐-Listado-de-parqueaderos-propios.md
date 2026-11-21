### HU-19 — Listado de parqueaderos propios
*(Nueva — derivada de RF-14)*
 
| Campo | Valor |
|---|---|
| **Número** | HU-19 |
| **Usuario** | Administrador |
| **Nombre historia** | Listado de parqueaderos propios |
| **Prioridad en negocio** | Media |
| **Riesgo en desarrollo** | Bajo |
| **Puntos estimados** | 3 |
| **Iteración asignada** | 2 |
| **Programador responsable** | Dylan |
| **Estado** | ✅ Hecha |
 
**Descripción:**
Como administrador quiero ver el listado de todos los parqueaderos que he registrado para gestionar cada uno desde un solo panel, especialmente si administro más de un parqueadero.
 
**Validación:**
- El listado muestra únicamente los parqueaderos registrados por el administrador autenticado.
- Cada ítem del listado permite acceder a la edición y gestión de ese parqueadero específico.
- Si el administrador no tiene parqueaderos registrados, el sistema lo informa explícitamente e invita a registrar el primero.
**Implementación actual:** Panel del dueño con sus parqueaderos, cupos libres y acceso a editar y gestionar cupos; avisa cuando no tiene ninguno (`GET /parqueaderos/admin/{id}`).
 
**INVEST:**
 
| I | N | V | E | S | T |
|:-:|:-:|:-:|:-:|:-:|:-:|
| ⚠️ | ✅ | ✅ | ✅ | ✅ | ✅ |
 
**Historia nueva**, incorporada a solicitud del equipo para diferenciar la vista propia del administrador (sus parqueaderos) de la búsqueda pública del cliente (HU-03). Depende de que exista al menos un parqueadero registrado (HU-18).