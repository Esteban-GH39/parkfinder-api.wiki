### HU-16 — Registro de cuenta de administrador
*(RF-13)*
 
| Campo | Valor |
|---|---|
| **Número** | HU-16 |
| **Usuario** | Administrador |
| **Nombre historia** | Registro de cuenta de administrador |
| **Prioridad en negocio** | Alta |
| **Riesgo en desarrollo** | Bajo |
| **Puntos estimados** | 3 |
| **Iteración asignada** | 1 |
| **Programador responsable** | Esteban |
| **Estado** | Hecha |
 
**Descripción:**
Como administrador quiero crear una cuenta de negocio con el nombre del establecimiento, correo y contraseña para poder gestionar mi parqueadero en la plataforma.
 
**Validación:**
- El registro exige nombre del establecimiento, correo electrónico y contraseña.
- La cuenta creada queda asociada al rol Administrador, independiente del rol Cliente.
**Implementación actual:** La cuenta de administrador se crea con `POST /clientes` enviando `rol: ADMIN`, además de teléfono y cédula (obligatorios para ese rol). El rol siempre se valida en el servidor.
 
**INVEST:**
 
| I | N | V | E | S | T |
|:-:|:-:|:-:|:-:|:-:|:-:|
| ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
 
Análoga a HU-01 pero para el rol Administrador; independiente del flujo de cliente, testeable con los mismos criterios de unicidad y política de contraseña.