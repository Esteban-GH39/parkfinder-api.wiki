# Dailys Sprint 1
 
## Daily 5. Fecha: 30/09/2026 - Hora: _:__ p.m.
 
**Invitados:** -
**Asistentes:** (Developers) Esteban Giron / Javier Niño / Dylan Martinez
 
| HU | Development 1 | ¿Qué ha hecho? | ¿Existe algún bloqueante? | ¿Qué voy a hacer? |
|----|--------------|----------------|--------------------------|-------------------|
| [HU001](https://github.com/Esteban-GH39/parkfinder-api/wiki/HU%E2%80%9001-%E2%80%90-Registro-de-cuenta-de-cliente) | Esteban Giron | Migró el registro de cliente a la arquitectura nueva (`org.parkfinder`, por capas) conectado a Neon. Retiró el código de la arquitectura anterior. Su PR #4 quedó mergeado en `developBase` | La búsqueda de parqueaderos (HU-03) que tenía en la arquitectura anterior no pasó a la nueva: el frontend ya tiene la pantalla, pero el backend no tiene el `GET` de búsqueda | Reimplementar la búsqueda en la arquitectura nueva, con filtro por zona, sobre el listado `GET /parqueaderos`. Agregar tests del registro (correo repetido y contraseña débil). **Cerrar HU-01** |
| [HU018](https://github.com/Esteban-GH39/parkfinder-api/wiki/HU%E2%80%9018-%E2%80%90-Registro-del-parqueadero-%28con-representante%29) | Javier Niño | Actualizó el registro de parqueadero con `zona` y las tarifas por hora, día y noche. Habilitó CORS para cualquier puerto del frontend y resolvió los conflictos de merge con `developBase`, que ya incluye HU-01 y HU-18 | `capacidadTotal` es un `int` con `@NotNull`, que nunca falla: si no la envían se guarda 0 sin error. Los tests de `ParqueaderoServicioTest` y `ParqueaderoRecursoTest` están vacíos | Validar que la capacidad sea mayor que 0 y completar los tests de HU-18. Revisar `schema-management: drop-and-create` en `application.yml`, que borra la base de Neon en cada arranque, y dejarlo en `update`. **Cerrar HU-18** |
| [HU019](https://github.com/Esteban-GH39/parkfinder-api/wiki/HU%E2%80%9019-%E2%80%90-Listado-de-parqueaderos-propios) | Dylan Martinez | Integró su HU con `developBase` y adaptó la edición a los campos nuevos. Agregó la consulta por id y el listado, y una pantalla para elegir qué parqueadero editar. Probó contra Neon la edición con historial y las validaciones. Dejó 15 tests de backend y 23 en total en frontend. Abrió los PR hacia `developBase` y `develop` | Que solo el dueño edite su parqueadero depende del login y los roles (HU-17 y HU-27), que no están | Atender los comentarios de los PR, resolver conflictos del merge y **cerrar HU-19** al aprobarse |
 
---
## Daily 4. Fecha: 28/09/2026 - Hora: 7:00 p.m.
 
**Invitados:** -
**Asistentes:** (Developers) Esteban Giron / Javier Niño / Dylan Martinez
 
| HU | Development 1 | ¿Qué ha hecho? | ¿Existe algún bloqueante? | ¿Qué voy a hacer? |
|----|--------------|----------------|--------------------------|-------------------|
| [HU001](https://github.com/Esteban-GH39/parkfinder-api/wiki/HU%E2%80%9001-%E2%80%90-Registro-de-cuenta-de-cliente) | Esteban Giron | Continuó trabajando en la implementación de la bd al registro de cliente y búsqueda de parqueaderos | Ninguno | Migrar a la arquitectura nueva y conectar a Neon |
| [HU018](https://github.com/Esteban-GH39/parkfinder-api/wiki/HU%E2%80%9018-%E2%80%90-Registro-del-parqueadero-%28con-representante%29) | Javier Niño | Implementó la creación de parqueadero (`POST /parqueaderos`) en la arquitectura por capas, con validaciones y conexión a Neon por variables de entorno | La columna `capacidadTotal` en Neon quedó como texto, no como número, lo que hace fallar la migración de esquema al arrancar | Completar los tests del backend y corregir el tipo de `capacidadTotal` |
| [HU019](https://github.com/Esteban-GH39/parkfinder-api/wiki/HU%E2%80%9019-%E2%80%90-Listado-de-parqueaderos-propios) | Dylan Martinez | Reconstruyó su HU sobre la arquitectura nueva. Detectó y corrigió una incompatibilidad entre Lombok y JDK 25 que impedía compilar todo el proyecto. Verificó en vivo contra Neon (creación, edición con historial, validaciones y manejo de errores) y migró el frontend a la API nueva, con 11 pruebas automatizadas | Ninguno propio | Escribir tests automatizados del backend y abrir el PR hacia la rama de HU-18 |
 
---
 
## Daily 3. Fecha: 27/09/2026 - Hora: 7:00 p.m.
 
**Invitados:** -
**Asistentes:** (Developers) Esteban Giron / Javier Niño / Dylan Martinez
 
| HU | Development 1 | ¿Qué ha hecho? | ¿Existe algún bloqueante? | ¿Qué voy a hacer? |
|----|--------------|----------------|--------------------------|-------------------|
| [HU001](https://github.com/Esteban-GH39/parkfinder-api/wiki/HU%E2%80%9001-%E2%80%90-Registro-de-cuenta-de-cliente) | Esteban Giron | Ajuste del registro y búsqueda de parqueaderos según la nueva bd | Ninguno | Validar que su HU quede funcionando con Neon |
| [HU018](https://github.com/Esteban-GH39/parkfinder-api/wiki/HU%E2%80%9018-%E2%80%90-Registro-del-parqueadero-%28con-representante%29) | Javier Niño | Desarrollo del frontend, parte backend y configuración de la BD en Neon | Ninguno | Apoyar a los demás con la conexión a la nueva base de datos |
| [HU019](https://github.com/Esteban-GH39/parkfinder-api/wiki/HU%E2%80%9019-%E2%80%90-Listado-de-parqueaderos-propios) | Dylan Martinez | Ajuste de su HU con la nueva base de datos | Ninguno | Migrar las consultas de su HU a Neon |
 
---
 
## Daily 2. Fecha: 23/09/2026 - Hora: 7:00 p.m.
 
**Invitados:** -
**Asistentes:** (Developers) Esteban Giron / Javier Niño / Dylan Martinez
 
| HU | Development 1 | ¿Qué ha hecho? | ¿Existe algún bloqueante? | ¿Qué voy a hacer? |
|----|--------------|----------------|--------------------------|-------------------|
| [HU001](https://github.com/Esteban-GH39/parkfinder-api/wiki/HU%E2%80%9001-%E2%80%90-Registro-de-cuenta-de-cliente) | Esteban Giron | Avanzó en el desarrollo del registro y busqueda de parqueadero con las pruebas | Ninguno | Continuar con la lógica de su HU |
| [HU018](https://github.com/Esteban-GH39/parkfinder-api/wiki/HU%E2%80%9018-%E2%80%90-Registro-del-parqueadero-%28con-representante%29) | Javier Niño | Inicio del desarrollo del backend | Ninguno | Avanzar en la estructura del backend |
| [HU019](https://github.com/Esteban-GH39/parkfinder-api/wiki/HU%E2%80%9019-%E2%80%90-Listado-de-parqueaderos-propios) | Dylan Martinez | Continuación del desarrollo, avanzando en la creación de la base de datos | Ninguno | Terminar el diseño de la base de datos |
 
---
 
## Daily 1. Fecha: 21/09/2026 - Hora: 9:05 p.m.
 
**Invitados:** -
**Asistentes:** (Developers) Esteban Giron / Javier Niño / Dylan Martinez
 
| HU | Development 1 | ¿Qué ha hecho? | ¿Existe algún bloqueante? | ¿Qué voy a hacer? |
|----|--------------|----------------|--------------------------|-------------------|
| [HU001](https://github.com/Esteban-GH39/parkfinder-api/wiki/HU%E2%80%9001-%E2%80%90-Registro-de-cuenta-de-cliente) | Esteban Giron | Implementó el registro de cliente y la búsqueda de parqueaderos | Ninguno | Refinar la lógica ya implementada y validarla con pruebas |
| [HU018](https://github.com/Esteban-GH39/parkfinder-api/wiki/HU%E2%80%9018-%E2%80%90-Registro-del-parqueadero-%28con-representante%29) | Javier Niño | Preparación del entorno de trabajo | Ninguno | Iniciar con la HU |
| [HU019](https://github.com/Esteban-GH39/parkfinder-api/wiki/HU%E2%80%9019-%E2%80%90-Listado-de-parqueaderos-propios) | Dylan Martinez | Implementó en el backend la edición del parqueadero con su historial de trazabilidad (entidad, DTO y endpoints), y en el frontend la pantalla de edición con su vista de historial | Ninguno | Creación de Base de Datos |