## Daily 5. Fecha: 30/09/2026 - Hora: 10:00 p.m.

**Invitados:** -
**Asistentes:** (Developers) Esteban Giron / Javier Niño / Dylan Martinez

| HU | Development 1 | ¿Qué ha hecho? | ¿Existe algún bloqueante? | ¿Qué voy a hacer? |
|----|--------------|----------------|--------------------------|-------------------|
| [HU001](https://github.com/Esteban-GH39/parkfinder-api/wiki/HU-01) | Esteban Giron | Migró el registro de cliente a la arquitectura nueva (`org.parkfinder`, por capas) conectado a Neon, y retiró del repo el código de la arquitectura anterior. Su PR #4 fue mergeado a `developBase` | (completar) | (completar) |
| [HU018](https://github.com/Esteban-GH39/parkfinder-api/wiki/HU-18) | Javier Niño | Actualizó el registro de parqueadero con `zona` y las tarifas por hora, día y noche, y habilitó CORS para cualquier puerto del frontend. Resolvió los conflictos de merge con `developBase`, que ya incluye HU-01 y HU-18 | (completar) | (completar) |
| [HU019](https://github.com/Esteban-GH39/parkfinder-api/wiki/HU-19) | Dylan Martinez | Integró su HU con `developBase` y adaptó la edición a los campos nuevos. Agregó `GET /parqueaderos/{id}` y el listado, y una pantalla con la lista para elegir cuál editar. Verificó contra Neon la edición con historial, el 404 y las validaciones 400. Escribió 15 tests de backend y 23 en total en frontend (todos pasan). Abrió los PR hacia `developBase` (backend) y `develop` (frontend) | `application.yml` en `developBase` tiene `drop-and-create`, que borra todas las tablas de Neon en cada arranque, incluido el historial. El control de dueño depende de HU-17 y HU-27 | Atender los comentarios de los PR, resolver conflictos del merge y cerrar la HU al aprobarse. Proponer volver a `update` en `application.yml` |

---
## Daily 4. Fecha: 28/09/2026 - Hora: 7:00 p.m.

**Invitados:** -
**Asistentes:** (Developers) Esteban Giron / Javier Niño / Dylan Martinez

| HU | Development 1 | ¿Qué ha hecho? | ¿Existe algún bloqueante? | ¿Qué voy a hacer? |
|----|--------------|----------------|--------------------------|-------------------|
| [HU001](https://github.com/Esteban-GH39/parkfinder-api/wiki/HU-01) | Esteban Giron | Continuó trabajando en la implementación de la bd al registro de cliente y búsqueda de parqueaderos | Ninguno | Migrar a la arquitectura nueva y conectar a Neon |
| [HU018](https://github.com/Esteban-GH39/parkfinder-api/wiki/HU-18) | Javier Niño | Implementó la creación de parqueadero (`POST /parqueaderos`) en la arquitectura por capas, con validaciones y conexión a Neon por variables de entorno | La columna `capacidadTotal` en Neon quedó como texto, no como número, lo que hace fallar la migración de esquema al arrancar | Completar los tests del backend y corregir el tipo de `capacidadTotal` |
| [HU019](https://github.com/Esteban-GH39/parkfinder-api/wiki/HU-19) | Dylan Martinez | Reconstruyó su HU sobre la arquitectura nueva. Detectó y corrigió una incompatibilidad entre Lombok y JDK 25 que impedía compilar todo el proyecto. Verificó en vivo contra Neon (creación, edición con historial, validaciones y manejo de errores) y migró el frontend a la API nueva, con 11 pruebas automatizadas | Ninguno propio | Escribir tests automatizados del backend y abrir el PR hacia la rama de HU-18 |

---

## Daily 3. Fecha: 27/09/2026 - Hora: 7:00 p.m.

**Invitados:** -
**Asistentes:** (Developers) Esteban Giron / Javier Niño / Dylan Martinez

| HU | Development 1 | ¿Qué ha hecho? | ¿Existe algún bloqueante? | ¿Qué voy a hacer? |
|----|--------------|----------------|--------------------------|-------------------|
| [HU001](https://github.com/Esteban-GH39/parkfinder-api/wiki/HU-01) | Esteban Giron | Ajuste del registro y búsqueda de parqueaderos según la nueva bd | Ninguno | Validar que su HU quede funcionando con Neon |
| [HU018](https://github.com/Esteban-GH39/parkfinder-api/wiki/HU-18) | Javier Niño | Desarrollo del frontend y configuración de la BD en Neon | Ninguno | Apoyar a los demás con la conexión a la nueva base de datos |
| [HU019](https://github.com/Esteban-GH39/parkfinder-api/wiki/HU-19) | Dylan Martinez | Ajuste de su HU con la nueva base de datos | Ninguno | Migrar las consultas de su HU a Neon |

---

## Daily 2. Fecha: 23/09/2026 - Hora: 7:00 p.m.

**Invitados:** -
**Asistentes:** (Developers) Esteban Giron / Javier Niño / Dylan Martinez

| HU | Development 1 | ¿Qué ha hecho? | ¿Existe algún bloqueante? | ¿Qué voy a hacer? |
|----|--------------|----------------|--------------------------|-------------------|
| [HU001](https://github.com/Esteban-GH39/parkfinder-api/wiki/HU-01) | Esteban Giron | Avanzó en el desarrollo del registro y busqueda de parqueadero con las pruebas | Ninguno | Continuar con la lógica de su HU |
| [HU018](https://github.com/Esteban-GH39/parkfinder-api/wiki/HU-18) | Javier Niño | Inicio del desarrollo del backend | Ninguno | Avanzar en la estructura del backend |
| [HU019](https://github.com/Esteban-GH39/parkfinder-api/wiki/HU-19) | Dylan Martinez | Continuación del desarrollo, avanzando en la creación de la base de datos | Ninguno | Terminar el diseño de la base de datos |

---

## Daily 1. Fecha: 21/09/2026 - Hora: 9:05 p.m.

**Invitados:** -
**Asistentes:** (Developers) Esteban Giron / Javier Niño / Dylan Martinez

| HU | Development 1 | ¿Qué ha hecho? | ¿Existe algún bloqueante? | ¿Qué voy a hacer? |
|----|--------------|----------------|--------------------------|-------------------|
| [HU001](https://github.com/Esteban-GH39/parkfinder-api/wiki/HU-01) | Esteban Giron | Implementó el registro de cliente y la búsqueda de parqueaderos | Ninguno | Refinar la lógica ya implementada y validarla con pruebas |
| [HU018](https://github.com/Esteban-GH39/parkfinder-api/wiki/HU-18) | Javier Niño | Preparación del entorno de trabajo | Ninguno | Iniciar con la HU |
| [HU019](https://github.com/Esteban-GH39/parkfinder-api/wiki/HU-19) | Dylan Martinez | Implementó en el backend la edición del parqueadero con su historial de trazabilidad (entidad, DTO y endpoints), y en el frontend la pantalla de edición con su vista de historial | Ninguno | Creación de Base de Datos |
