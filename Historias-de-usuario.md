 Historias de Usuario — Sistema de Reserva de Parqueaderos
 
> Generadas a partir de los requisitos funcionales (RF-01 a RF-26).
> Algunos RF se dividieron en más de una HU cuando agruparlos violaba INVEST (principalmente **Small** e **Independent**); esto no cambia el alcance funcional, solo lo organiza en unidades entregables por separado.
>
 
> **Actualización (noviembre 2026):** se agregó a cada historia su **Estado** y una nota de **Implementación actual** según el código de `parkfinder-api` (rama `developBase`) y `parkfinder-app` (rama `develop`). Se agregaron las historias **HU-29 a HU-33**, que describen funcionalidad construida durante el desarrollo y que no estaba en el análisis inicial.
>
> **Estados:** Hecha · Parcial · Pendiente.
 
**Leyenda INVEST:** I = Independiente · N = Negociable · V = Valiosa · E = Estimable · S = Pequeña (Small) · T = Testeable
 
---
 
## Módulo Cliente
 
---
 
### HU-01 — Registro de cuenta de cliente
*(RF-01)*
 
| Campo | Valor |
|---|---|
| **Número** | HU-01 |
| **Usuario** | Cliente |
| **Nombre historia** | Registro de cuenta de cliente |
| **Prioridad en negocio** | Alta |
| **Riesgo en desarrollo** | Bajo |
| **Puntos estimados** | 3 |
| **Iteración asignada** | 1 |
| **Programador responsable** | Esteban |
| **Estado** | Hecha |
 
**Descripción:**
Como cliente quiero crear una cuenta con nombre, correo electrónico y contraseña para poder acceder posteriormente a las funcionalidades de búsqueda, reserva y pago del sistema.
 
**Validación:**
- El sistema exige nombre, correo electrónico y contraseña para completar el registro.
- El correo electrónico debe ser único en el sistema; si ya existe, se rechaza el registro con un mensaje claro.
- La contraseña debe tener mínimo 8 caracteres, incluyendo al menos una letra y un número.
- Al finalizar el registro exitoso, la cuenta queda creada y disponible para iniciar sesión.
**Implementación actual:** Registro con nombre, correo único y contraseña de 8+ caracteres con letra y número (`POST /clientes`). Pantalla de registro en la app.
 
**INVEST:**
 
| I | N | V | E | S | T |
|:-:|:-:|:-:|:-:|:-:|:-:|
| ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
 
No depende de otra historia, se puede negociar la política de contraseña, entrega valor al habilitar el acceso, es estimable, acotada a un solo flujo y fácilmente testeable (casos válidos/duplicado/contraseña débil).
 
---
 
### HU-02 — Inicio de sesión de cliente
*(RF-01)*
 
| Campo | Valor |
|---|---|
| **Número** | HU-02 |
| **Usuario** | Cliente |
| **Nombre historia** | Inicio de sesión de cliente |
| **Prioridad en negocio** | Alta |
| **Riesgo en desarrollo** | Bajo |
| **Puntos estimados** | 2 |
| **Iteración asignada** | 1 |
| **Programador responsable** | Esteban |
| **Estado** | Hecha |
 
**Descripción:**
Como cliente quiero iniciar sesión con mi correo y contraseña para tener una sesión activa que me permita buscar, reservar y pagar en el sistema.
 
**Validación:**
- El sistema valida las credenciales ingresadas contra las registradas.
- Si las credenciales son correctas, se crea una sesión activa para el usuario.
- Si son incorrectas, se muestra un mensaje de error sin indicar cuál dato falló.
- Las funcionalidades de búsqueda, reserva y pago solo están disponibles con sesión activa.
**Implementación actual:** `POST /auth/login`. Ante credenciales inválidas responde siempre el mismo mensaje, sin indicar cuál dato falló. La sesión vive en la app (sin token; ver HU-28).
 
**INVEST:**
 
| I | N | V | E | S | T |
|:-:|:-:|:-:|:-:|:-:|:-:|
| ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
 
Se separa del registro (HU-01) para poder desarrollarse/probarse de forma independiente; es pequeña y con criterios de aceptación binarios fácilmente testeables.
 
---
 
### HU-03 — Búsqueda de parqueaderos
*(RF-02)*
 
| Campo | Valor |
|---|---|
| **Número** | HU-03 |
| **Usuario** | Cliente |
| **Nombre historia** | Búsqueda de parqueaderos |
| **Prioridad en negocio** | Alta |
| **Riesgo en desarrollo** | Medio |
| **Puntos estimados** | 5 |
| **Iteración asignada** | 3 |
| **Programador responsable** | Esteban |
| **Estado** | Parcial |
 
**Descripción:**
Como cliente quiero buscar parqueaderos por zona, dirección o mi ubicación GPS actual para encontrar opciones cercanas antes de reservar.
 
**Validación:**
- El sistema acepta como criterio de búsqueda una zona, una dirección o la ubicación GPS actual.
- Los resultados se muestran en lista y/o mapa.
- Los resultados quedan ordenados por distancia respecto al punto de búsqueda.
- Si no hay resultados, el sistema lo informa explícitamente.
**Implementación actual:** Búsqueda por zona (parcial, sin distinguir mayúsculas) con chips de zonas (`GET /parqueaderos?zona=` y `/parqueaderos/zonas`). **Falta:** buscar por dirección y ordenar la lista por distancia con la ubicación GPS. El GPS hoy se usa para calcular la ruta hacia el parqueadero (HU-32).
 
**INVEST:**
 
| I | N | V | E | S | T |
|:-:|:-:|:-:|:-:|:-:|:-:|
| ✅ | ✅ | ✅ | ✅ | ⚠️ | ✅ |
 
Ligeramente grande por combinar 3 criterios de búsqueda y 2 formatos de resultado; puede dividirse por sub-tarea técnica en el sprint si el equipo lo requiere, sin afectar el resto de historias.
 
---
 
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
 
---
 
### HU-05 — Consulta del detalle del parqueadero
*(RF-04)*
 
| Campo | Valor |
|---|---|
| **Número** | HU-05 |
| **Usuario** | Cliente |
| **Nombre historia** | Consulta del detalle del parqueadero |
| **Prioridad en negocio** | Alta |
| **Riesgo en desarrollo** | Bajo |
| **Puntos estimados** | 3 |
| **Iteración asignada** | 3 |
| **Programador responsable** | Javier |
| **Estado** | Hecha |
 
**Descripción:**
Como cliente quiero ver el detalle completo de un parqueadero (nombre, dirección, mapa, tarifas, horario, capacidad, disponibilidad, calificación y comentarios) para decidir si reservo en él.
 
**Validación:**
- El detalle muestra nombre, dirección exacta, ubicación en mapa, tarifas por hora y/o día, horario, capacidad, disponibilidad, calificación promedio y comentarios.
- Si el parqueadero no tiene opiniones registradas, el sistema informa explícitamente que no hay calificaciones aún.
**Implementación actual:** `GET /parqueaderos/{id}/detalle` y pantalla de detalle: tarifas, horario, capacidad, disponibilidad, mapa/ruta, promedio y comentarios; avisa cuando no hay calificaciones.
 
**INVEST:**
 
| I | N | V | E | S | T |
|:-:|:-:|:-:|:-:|:-:|:-:|
| ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
 
Historia autocontenida de solo lectura, con criterios de aceptación verificables por checklist de campos mostrados.
 
---
 
### HU-06 — Reserva de un cupo con retención temporal
*(RF-05)*
 
| Campo | Valor |
|---|---|
| **Número** | HU-06 |
| **Usuario** | Cliente |
| **Nombre historia** | Reserva de un cupo con retención temporal |
| **Prioridad en negocio** | Alta |
| **Riesgo en desarrollo** | Alto |
| **Puntos estimados** | 8 |
| **Iteración asignada** | 4 |
| **Programador responsable** | Dylan |
| **Estado** | Hecha |
 
**Descripción:**
Como cliente quiero seleccionar un parqueadero, fecha y hora de llegada para reservar un cupo, con la garantía de que el sistema lo retiene temporalmente mientras completo el pago.
 
**Validación:**
- El sistema valida disponibilidad para el horario solicitado antes de continuar al pago.
- Si hay disponibilidad, el cupo queda retenido temporalmente durante el proceso de pago.
- Si no hay disponibilidad, se informa al cliente y no se genera retención.
**Implementación actual:** Reserva de cupos de carro y de moto en una sola reserva, con retención temporal configurable (`parkfinder.reserva.retencion-minutos`, 10 min) y validación de horario.
 
**INVEST:**
 
| I | N | V | E | S | T |
|:-:|:-:|:-:|:-:|:-:|:-:|
| ⚠️ | ✅ | ✅ | ✅ | ✅ | ✅ |
 
Depende de HU-04 (disponibilidad) y del catálogo de parqueaderos (HU-18); riesgo alto por el manejo de concurrencia de la retención temporal, se recomienda spike técnico previo.
 
---
 
### HU-07 — Pago mediante pasarela simulada
*(RF-06)*
 
| Campo | Valor |
|---|---|
| **Número** | HU-07 |
| **Usuario** | Cliente |
| **Nombre historia** | Pago mediante pasarela simulada |
| **Prioridad en negocio** | Alta |
| **Riesgo en desarrollo** | Medio |
| **Puntos estimados** | 5 |
| **Iteración asignada** | 4 |
| **Programador responsable** | Dylan |
| **Estado** | Hecha |
 
**Descripción:**
Como cliente quiero pagar el valor de mi reserva a través de una pasarela de pago simulada para completar el proceso sin usar dinero real.
 
**Validación:**
- El cliente puede seleccionar un medio de pago e ingresar los datos requeridos.
- La pasarela valida la información ingresada.
- La pasarela retorna un resultado de pago aprobado o rechazado.
- No se realiza ninguna transacción bancaria real.
**Implementación actual:** Pasarela simulada con tarjeta, PSE y Nequi, y además pago con saldo de la billetera (HU-29). Aprueba o rechaza sin transacciones reales.
 
**INVEST:**
 
| I | N | V | E | S | T |
|:-:|:-:|:-:|:-:|:-:|:-:|
| ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
 
Componente aislado (mock de pasarela), se puede desarrollar y probar con datos de prueba definidos de antemano (aprobado/rechazado).
 
---
 
### HU-08 — Confirmación de reserva según resultado del pago
*(RF-07)*
 
| Campo | Valor |
|---|---|
| **Número** | HU-08 |
| **Usuario** | Cliente |
| **Nombre historia** | Confirmación de reserva según resultado del pago |
| **Prioridad en negocio** | Alta |
| **Riesgo en desarrollo** | Medio |
| **Puntos estimados** | 5 |
| **Iteración asignada** | 4 |
| **Programador responsable** | Dylan |
| **Estado** | Hecha |
 
**Descripción:**
Como cliente quiero que mi reserva se confirme solo si el pago fue aprobado, y que el cupo se libere automáticamente si el pago fue rechazado, para no perder mi cupo por un cobro fallido.
 
**Validación:**
- Si la pasarela retorna pago aprobado, la reserva pasa a estado confirmada.
- Si la pasarela retorna pago rechazado, la reserva no se confirma.
- Ante pago rechazado, el cupo retenido vuelve a estar disponible para otros usuarios.
**Implementación actual:** La reserva se confirma solo con pago aprobado. Al agotarse los intentos de pago la reserva pasa a CANCELADA y el cupo se libera.
 
**INVEST:**
 
| I | N | V | E | S | T |
|:-:|:-:|:-:|:-:|:-:|:-:|
| ⚠️ | ✅ | ✅ | ✅ | ✅ | ✅ |
 
Depende directamente del resultado de HU-07; se separó del comprobante (HU-09) porque son dos entregables distintos (estado de la reserva vs. documento generado).
 
---
 
### HU-09 — Generación de comprobante de reserva
*(RF-07)*
 
| Campo | Valor |
|---|---|
| **Número** | HU-09 |
| **Usuario** | Cliente |
| **Nombre historia** | Generación de comprobante de reserva |
| **Prioridad en negocio** | Alta |
| **Riesgo en desarrollo** | Bajo |
| **Puntos estimados** | 3 |
| **Iteración asignada** | 4 |
| **Programador responsable** | Dylan |
| **Estado** | Hecha |
 
**Descripción:**
Como cliente quiero recibir un comprobante cuando mi pago sea aprobado para tener constancia de mi reserva.
 
**Validación:**
- El comprobante se genera únicamente cuando el pago fue aprobado.
- El comprobante incluye como mínimo: reserva, parqueadero, fecha y hora, valor pagado, medio de pago y estado de la transacción.
**Implementación actual:** `GET /comprobante/{id}` con reserva, parqueadero, fecha y hora, valor, medio de pago y estado.
 
**INVEST:**
 
| I | N | V | E | S | T |
|:-:|:-:|:-:|:-:|:-:|:-:|
| ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
 
Historia pequeña y testeable por checklist de campos obligatorios del comprobante.
 
---
 
### HU-10 — Cancelación de reserva
*(RF-08)*
 
| Campo | Valor |
|---|---|
| **Número** | HU-10 |
| **Usuario** | Cliente |
| **Nombre historia** | Cancelación de reserva |
| **Prioridad en negocio** | Media |
| **Riesgo en desarrollo** | Bajo |
| **Puntos estimados** | 3 |
| **Iteración asignada** | 5 |
| **Programador responsable** | Dylan |
| **Estado** | Hecha |
 
**Descripción:**
Como cliente quiero cancelar una reserva confirmada antes del tiempo límite establecido para liberar el cupo cuando ya no lo necesite.
 
**Validación:**
- Si la solicitud de cancelación se hace antes del límite de tiempo, la reserva se cancela y el cupo se libera.
- Si se supera el límite de tiempo, el sistema impide la cancelación y lo informa al cliente.
**Implementación actual:** `POST /reservas/{id}/cancelar`, permitido hasta N minutos antes de la llegada (`parkfinder.reserva.cancelacion-minutos-antes`, 60). Devuelve el costo a la billetera (HU-30).
 
**INVEST:**
 
| I | N | V | E | S | T |
|:-:|:-:|:-:|:-:|:-:|:-:|
| ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
 
El "tiempo límite" es un parámetro negociable/configurable, no un valor fijo en el código; testeable con casos antes/después del límite.
 
---
 
### HU-11 — Liberación automática de reservas no pagadas
*(RF-09)*
 
| Campo | Valor |
|---|---|
| **Número** | HU-11 |
| **Usuario** | Cliente |
| **Nombre historia** | Liberación automática de reservas no pagadas |
| **Prioridad en negocio** | Alta |
| **Riesgo en desarrollo** | Medio |
| **Puntos estimados** | 5 |
| **Iteración asignada** | 5 |
| **Programador responsable** | Dylan |
| **Estado** | Hecha |
 
**Descripción:**
Como sistema quiero cancelar automáticamente las reservas que quedan pendientes de pago por más del tiempo máximo permitido para liberar el cupo retenido y que otros clientes puedan reservarlo.
 
**Validación:**
- Si una reserva supera el tiempo máximo de pago pendiente, se cancela automáticamente.
- El cupo retenido por esa reserva vuelve a estar disponible.
**Implementación actual:** Job programado (`LiberacionReservasJob`, cada 30 s) que libera las retenciones vencidas y devuelve el cupo.
 
**INVEST:**
 
| I | N | V | E | S | T |
|:-:|:-:|:-:|:-:|:-:|:-:|
| ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
 
Requiere un proceso/job programado; el tiempo máximo es un parámetro negociable y el resultado es verificable automatizando la espera en pruebas.
 
---
 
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
 
---
 
### HU-13 — Calificación y comentarios del parqueadero
*(RF-11)*
 
| Campo | Valor |
|---|---|
| **Número** | HU-13 |
| **Usuario** | Cliente |
| **Nombre historia** | Calificación y comentarios del parqueadero |
| **Prioridad en negocio** | Media |
| **Riesgo en desarrollo** | Bajo |
| **Puntos estimados** | 3 |
| **Iteración asignada** | 6 |
| **Programador responsable** | Esteban |
| **Estado** | Hecha |
 
**Descripción:**
Como cliente quiero calificar un parqueadero de 1 a 5 estrellas y dejar un comentario opcional después de haber completado una reserva para compartir mi experiencia con otros usuarios.
 
**Validación:**
- La calificación acepta valores de 1 a 5 estrellas.
- El comentario es opcional.
- Solo se puede calificar un parqueadero si el cliente completó una reserva en él.
**Implementación actual:** Calificación de 1 a 5 y comentario opcional, solo si el cliente tiene una estadía con la salida ya registrada y una sola vez por parqueadero (`/calificaciones`). El cliente ve promedio y comentarios en el detalle y el dueño los ve en "Opiniones".
 
**INVEST:**
 
| I | N | V | E | S | T |
|:-:|:-:|:-:|:-:|:-:|:-:|
| ⚠️ | ✅ | ✅ | ✅ | ✅ | ✅ |
 
Depende de que exista al menos una reserva en estado "completada" (HU-23); el resto de criterios INVEST se cumple sin restricciones.
 
---
 
### HU-14 — Notificaciones de estado de la reserva
*(RF-12)*
 
| Campo | Valor |
|---|---|
| **Número** | HU-14 |
| **Usuario** | Cliente |
| **Nombre historia** | Notificaciones de estado de la reserva |
| **Prioridad en negocio** | Media |
| **Riesgo en desarrollo** | Medio |
| **Puntos estimados** | 5 |
| **Iteración asignada** | 7 |
| **Programador responsable** | Por asignar |
| **Estado** | Pendiente |
 
**Descripción:**
Como cliente quiero recibir notificaciones sobre confirmación, cancelación automática y proximidad al vencimiento de mis reservas para estar informado sin tener que consultar manualmente.
 
**Validación:**
- Se notifica al cliente cuando su reserva se confirma.
- Se notifica al cliente cuando su reserva se cancela automáticamente.
- Se notifica al cliente cuando su reserva está próxima a vencer.
**Implementación actual:** No hay mecanismo de notificaciones. Solo existe el estado visible en "Mis reservas".
 
**INVEST:**
 
| I | N | V | E | S | T |
|:-:|:-:|:-:|:-:|:-:|:-:|
| ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
 
Se separó de las alertas de disponibilidad (HU-15) porque son dos disparadores y audiencias distintas dentro del mismo RF-12.
 
---
 
### HU-15 — Alertas de disponibilidad por zona o parqueadero
*(RF-12)*
 
| Campo | Valor |
|---|---|
| **Número** | HU-15 |
| **Usuario** | Cliente |
| **Nombre historia** | Alertas de disponibilidad por zona o parqueadero |
| **Prioridad en negocio** | Media |
| **Riesgo en desarrollo** | Medio |
| **Puntos estimados** | 5 |
| **Iteración asignada** | 7 |
| **Programador responsable** | Por asignar |
| **Estado** | Pendiente |
 
**Descripción:**
Como cliente quiero suscribirme a alertas de disponibilidad de un parqueadero o zona cuando no haya cupos, para enterarme apenas se libere uno sin tener que revisar constantemente.
 
**Validación:**
- El cliente puede solicitar una alerta para un parqueadero o zona sin disponibilidad actual.
- El sistema notifica al cliente cuando detecta disponibilidad en el parqueadero o zona solicitado.
**Implementación actual:** No implementada.
 
**INVEST:**
 
| I | N | V | E | S | T |
|:-:|:-:|:-:|:-:|:-:|:-:|
| ⚠️ | ✅ | ✅ | ✅ | ✅ | ✅ |
 
Depende de HU-04/HU-21 para detectar el cambio de disponibilidad que dispara la alerta.
 
---
 
## Módulo Parqueadero / Administrador
 
---
 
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
 
---
 
### HU-17 — Inicio de sesión de administrador
*(RF-13)*
 
| Campo | Valor |
|---|---|
| **Número** | HU-17 |
| **Usuario** | Administrador |
| **Nombre historia** | Inicio de sesión de administrador |
| **Prioridad en negocio** | Alta |
| **Riesgo en desarrollo** | Bajo |
| **Puntos estimados** | 2 |
| **Iteración asignada** | 1 |
| **Programador responsable** | Dylan |
| **Estado** | Hecha |
 
**Descripción:**
Como administrador quiero iniciar sesión de forma independiente al rol Cliente para acceder a un panel administrativo diferenciado.
 
**Validación:**
- El inicio de sesión de administrador es independiente del de cliente.
- Al autenticarse, el administrador accede a un panel administrativo diferenciado del panel de cliente.
**Implementación actual:** Un único `POST /auth/login` devuelve el rol y, si es ADMIN, su `adminId`; la app lleva a cada rol a su panel (cliente o dueño).
 
**INVEST:**
 
| I | N | V | E | S | T |
|:-:|:-:|:-:|:-:|:-:|:-:|
| ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
 
Separada de HU-16 por el mismo motivo que HU-01/HU-02: registro e inicio de sesión son entregables independientes y testeables por separado.
 
---
 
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
 
---
 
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
| **Estado** | Hecha |
 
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
 
---
 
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
 
---
 
### HU-21 — Gestión manual de ocupación y disponibilidad
*(RF-15)*
 
| Campo | Valor |
|---|---|
| **Número** | HU-21 |
| **Usuario** | Administrador |
| **Nombre historia** | Gestión manual de ocupación y disponibilidad |
| **Prioridad en negocio** | Alta |
| **Riesgo en desarrollo** | Alto |
| **Puntos estimados** | 8 |
| **Iteración asignada** | 2 |
| **Programador responsable** | Javier |
| **Estado** | Hecha |
 
**Descripción:**
Como administrador quiero actualizar manualmente la cantidad de puestos ocupados de mi parqueadero para que la disponibilidad mostrada a los clientes sea correcta.
 
**Validación:**
- El sistema valida que la ocupación manual registrada no supere la capacidad total configurada.
- La disponibilidad final se calcula combinando ocupación manual, reservas confirmadas, cancelaciones y cupos temporalmente retenidos.
**Implementación actual:** El dueño ajusta cupos y registra ingresos y salidas de vehículos (`/estadias`), y la disponibilidad combina ocupación manual, reservas, cancelaciones y retenciones.
 
**INVEST:**
 
| I | N | V | E | S | T |
|:-:|:-:|:-:|:-:|:-:|:-:|
| ✅ | ✅ | ✅ | ✅ | ⚠️ | ✅ |
 
Riesgo y tamaño altos por combinar cuatro fuentes de datos en un solo cálculo de disponibilidad; candidata a dividirse en sub-tareas técnicas (validación de capacidad vs. cálculo agregado) sin afectar otras historias.
 
---
 
### HU-22 — Visualización de reservas en tiempo real (administrador)
*(RF-16)*
 
| Campo | Valor |
|---|---|
| **Número** | HU-22 |
| **Usuario** | Administrador |
| **Nombre historia** | Visualización de reservas en tiempo real |
| **Prioridad en negocio** | Alta |
| **Riesgo en desarrollo** | Alto |
| **Puntos estimados** | 8 |
| **Iteración asignada** | 5 |
| **Programador responsable** | Dylan |
| **Estado** | Hecha |
 
**Descripción:**
Como administrador quiero ver las nuevas reservas confirmadas de mi parqueadero a medida que se generan, sin tener que actualizar manualmente la pantalla, para anticipar la llegada de clientes.
 
**Validación:**
- Las reservas confirmadas aparecen en el panel del administrador sin recargar manualmente la página.
- La actualización ocurre a medida que se generan nuevas reservas confirmadas.
**Implementación actual:** El panel del dueño consulta las reservas cada 5 s sin recargar manualmente. Se resolvió con consulta periódica, no con websockets.
 
**INVEST:**
 
| I | N | V | E | S | T |
|:-:|:-:|:-:|:-:|:-:|:-:|
| ⚠️ | ✅ | ✅ | ✅ | ✅ | ✅ |
 
Depende del flujo de confirmación de reserva del cliente (HU-08); riesgo alto por requerir un mecanismo de actualización en tiempo real (websockets/polling).
 
---
 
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
 
---
 
### HU-24 — Historial de reservas e ingresos
*(RF-18)*
 
| Campo | Valor |
|---|---|
| **Número** | HU-24 |
| **Usuario** | Administrador |
| **Nombre historia** | Historial de reservas e ingresos |
| **Prioridad en negocio** | Media |
| **Riesgo en desarrollo** | Medio |
| **Puntos estimados** | 5 |
| **Iteración asignada** | 6 |
| **Programador responsable** | Dylan |
| **Estado** | Hecha |
 
**Descripción:**
Como administrador quiero consultar el historial de reservas recibidas y el total de ingresos generados por día, semana o mes para usarlos como base del modelo de comisión de la plataforma.
 
**Validación:**
- El administrador puede filtrar el historial de reservas por día, semana o mes.
- El sistema muestra el total de ingresos generados en el periodo consultado.
**Implementación actual:** `GET /historial/admin/{id}` con reservas e ingresos filtrables por día, semana o mes, y pantalla "Historial e ingresos".
 
**INVEST:**
 
| I | N | V | E | S | T |
|:-:|:-:|:-:|:-:|:-:|:-:|
| ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
 
Historia de reporte, negociable en los rangos de fecha exactos a soportar; testeable comparando el total calculado contra reservas de prueba conocidas.
 
---
 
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
| **Estado** | Hecha |
 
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
 
---
 
### HU-26 — Notificación de nuevas reservas al administrador
*(RF-20)*
 
| Campo | Valor |
|---|---|
| **Número** | HU-26 |
| **Usuario** | Administrador |
| **Nombre historia** | Notificación de nuevas reservas al administrador |
| **Prioridad en negocio** | Media |
| **Riesgo en desarrollo** | Medio |
| **Puntos estimados** | 3 |
| **Iteración asignada** | 7 |
| **Programador responsable** | Por asignar |
| **Estado** | Parcial |
 
**Descripción:**
Como administrador quiero recibir una notificación cada vez que se confirme una nueva reserva en mi parqueadero para anticipar la llegada del cliente.
 
**Validación:**
- Se notifica al administrador cada vez que se confirma una nueva reserva.
- La notificación incluye cliente, parqueadero, fecha, hora, valor y estado de la reserva.
**Implementación actual:** El dueño ve las nuevas reservas en su panel sin recargar (HU-22), pero **no** hay notificación activa (push, correo o mensaje).
 
**INVEST:**
 
| I | N | V | E | S | T |
|:-:|:-:|:-:|:-:|:-:|:-:|
| ⚠️ | ✅ | ✅ | ✅ | ✅ | ✅ |
 
Depende del evento de confirmación de reserva (HU-08); comparte mecanismo de notificaciones con HU-14, por lo que conviene desarrollarlas sobre el mismo servicio de mensajería.
 
---
 
### HU-27 — Cálculo de comisión de la plataforma
*(RF-21)*
 
| Campo | Valor |
|---|---|
| **Número** | HU-27 |
| **Usuario** | Sistema / Administrador |
| **Nombre historia** | Cálculo de comisión de la plataforma |
| **Prioridad en negocio** | Alta |
| **Riesgo en desarrollo** | Medio |
| **Puntos estimados** | 5 |
| **Iteración asignada** | 6 |
| **Programador responsable** | Esteban |
| **Estado** | Pendiente |
 
**Descripción:**
Como plataforma quiero calcular automáticamente la comisión correspondiente a cada reserva confirmada y pagada para poder identificar por separado el ingreso de la plataforma y el del parqueadero.
 
**Validación:**
- La comisión se calcula para cada reserva confirmada y pagada, usando el porcentaje o valor definido para el proyecto.
- El ingreso del parqueadero y la comisión de la plataforma quedan identificados por separado.
**Implementación actual:** No hay cálculo de comisión. Se necesita definir el porcentaje y guardar por separado el ingreso del parqueadero y la comisión.
 
**INVEST:**
 
| I | N | V | E | S | T |
|:-:|:-:|:-:|:-:|:-:|:-:|
| ⚠️ | ✅ | ✅ | ✅ | ✅ | ✅ |
 
Depende de que la reserva esté confirmada y pagada (HU-08); el porcentaje/valor de comisión es un parámetro negociable del negocio, no un valor fijo en código.
 
---
 
### HU-28 — Control de acceso y permisos por rol
*(RF-22)*
 
| Campo | Valor |
|---|---|
| **Número** | HU-28 |
| **Usuario** | Sistema |
| **Nombre historia** | Control de acceso y permisos por rol |
| **Prioridad en negocio** | Alta |
| **Riesgo en desarrollo** | Medio |
| **Puntos estimados** | 5 |
| **Iteración asignada** | 1 |
| **Programador responsable** | Esteban |
| **Estado** | Parcial |
 
**Descripción:**
Como sistema quiero restringir el acceso a las funcionalidades según el rol autenticado para que cada usuario solo pueda usar lo que le corresponde.
 
**Validación:**
- Un usuario con rol Cliente solo puede acceder a las funcionalidades del módulo Cliente.
- Un usuario con rol Administrador solo puede acceder a las funcionalidades de gestión de sus propios parqueaderos.
- Cualquier intento de acceso fuera del rol autorizado es rechazado.
**Implementación actual:** El rol se asigna y valida en el servidor (la cuenta solo puede ser ADMIN si se registra como tal) y la app muestra un panel distinto por rol. **Falta** proteger los endpoints: no hay token (JWT) ni verificación del rol en cada petición.
 
**INVEST:**
 
| I | N | V | E | S | T |
|:-:|:-:|:-:|:-:|:-:|:-:|
| ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
 
Historia transversal pero implementable de forma independiente (middleware/guard de autorización); crítica para la seguridad del resto de historias, por eso se ubica en la primera iteración.
 
---
 
## Historias agregadas durante el desarrollo
 
---
 
### HU-29 — Billetera de saldo: recarga, movimientos y pago con saldo
*(Nueva — RF-23)*
 
| Campo | Valor |
|---|---|
| **Número** | HU-29 |
| **Usuario** | Cliente |
| **Nombre historia** | Billetera de saldo: recarga, movimientos y pago con saldo |
| **Prioridad en negocio** | Alta |
| **Riesgo en desarrollo** | Medio |
| **Puntos estimados** | 5 |
| **Iteración asignada** | 6 |
| **Programador responsable** | Esteban |
| **Estado** | Hecha |
 
**Descripción:**
Como cliente quiero tener una billetera con saldo que pueda recargar y usar para pagar mis reservas para no tener que ingresar los datos del medio de pago cada vez.
 
**Validación:**
- El cliente consulta su saldo y su lista de movimientos (`GET /billetera/{clienteId}` y `/movimientos`).
- El cliente recarga saldo con un medio de pago de la pasarela simulada (`POST /billetera/{clienteId}/recargas`), con monto mínimo y máximo configurables.
- El saldo se puede elegir como medio de pago de una reserva; si no alcanza, el pago se rechaza y la reserva sigue pendiente.
- Cada recarga y cada pago quedan registrados como movimiento.
**Implementación actual:** Hecha. Pantalla `BilleteraScreen`; el medio de pago SALDO no pide datos y solo sirve para pagar reservas, no para recargar.
 
---
 
### HU-30 — Reembolso al saldo al cancelar una reserva
*(Nueva — RF-23 y RF-08)*
 
| Campo | Valor |
|---|---|
| **Número** | HU-30 |
| **Usuario** | Cliente |
| **Nombre historia** | Reembolso al saldo al cancelar una reserva |
| **Prioridad en negocio** | Media |
| **Riesgo en desarrollo** | Bajo |
| **Puntos estimados** | 3 |
| **Iteración asignada** | 6 |
| **Programador responsable** | Esteban |
| **Estado** | Hecha |
 
**Descripción:**
Como cliente quiero que al cancelar una reserva confirmada el valor pagado vuelva a mi billetera para recuperar mi dinero sin trámites.
 
**Validación:**
- Al cancelar dentro del tiempo permitido, el costo de la reserva se acredita al saldo en la misma transacción.
- La respuesta de cancelación trae la cabecera `X-Reembolso` con los pesos devueltos y la app se lo muestra al cliente.
- El reembolso se puede desactivar con `parkfinder.reserva.reembolsar-al-cancelar`.
- No puede quedar una reserva cancelada sin su devolución, ni al revés.
**Implementación actual:** Hecha.
 
---
 
### HU-31 — Perfil del cliente
*(Nueva — RF-24)*
 
| Campo | Valor |
|---|---|
| **Número** | HU-31 |
| **Usuario** | Cliente / Administrador |
| **Nombre historia** | Perfil del cliente |
| **Prioridad en negocio** | Media |
| **Riesgo en desarrollo** | Bajo |
| **Puntos estimados** | 3 |
| **Iteración asignada** | 6 |
| **Programador responsable** | Esteban |
| **Estado** | Hecha |
 
**Descripción:**
Como usuario quiero ver y editar mi perfil y cambiar mi contraseña para mantener mis datos al día.
 
**Validación:**
- El usuario ve nombre, correo y rol (y teléfono y cédula si es dueño).
- Puede cambiar su nombre y, siendo dueño, su teléfono; el correo y el rol no se pueden cambiar.
- El cambio de contraseña pide la actual y exige la misma política de 8+ caracteres con letra y número.
**Implementación actual:** Hecha (`GET/PUT /clientes/{id}` y `PUT /clientes/{id}/contrasena`; pantalla `PerfilScreen`).
 
---
 
### HU-32 — Ruta y ubicación hacia el parqueadero
*(Nueva — RF-25)*
 
| Campo | Valor |
|---|---|
| **Número** | HU-32 |
| **Usuario** | Cliente |
| **Nombre historia** | Ruta y ubicación hacia el parqueadero |
| **Prioridad en negocio** | Media |
| **Riesgo en desarrollo** | Medio |
| **Puntos estimados** | 5 |
| **Iteración asignada** | 6 |
| **Programador responsable** | Esteban |
| **Estado** | Hecha |
 
**Descripción:**
Como cliente quiero ver cómo llegar desde mi ubicación actual hasta el parqueadero para llegar a tiempo a mi reserva.
 
**Validación:**
- La app pide permiso de ubicación y obtiene la posición GPS del cliente.
- Desde el detalle del parqueadero se muestra la ruta hasta su ubicación (servicio de rutas OSRM; direcciones con Nominatim cuando no hay coordenadas).
- Si no hay permiso o no se obtiene la ruta, el sistema lo informa y ofrece abrir el mapa externo.
**Implementación actual:** Hecha. Es la base para completar la búsqueda por distancia de HU-03.
 
---
 
### HU-33 — Ingreso, cobro y salida de vehículos con placa
*(Nueva — RF-26)*
 
| Campo | Valor |
|---|---|
| **Número** | HU-33 |
| **Usuario** | Administrador |
| **Nombre historia** | Ingreso, cobro y salida de vehículos con placa |
| **Prioridad en negocio** | Alta |
| **Riesgo en desarrollo** | Medio |
| **Puntos estimados** | 8 |
| **Iteración asignada** | 6 |
| **Programador responsable** | Javier |
| **Estado** | Hecha |
 
**Descripción:**
Como administrador quiero registrar el ingreso y la salida de cada vehículo con su placa y cobrar la estadía para controlar la ocupación real y los ingresos.
 
**Validación:**
- El dueño registra el ingreso de un vehículo con su placa, por reserva (con código) o directo.
- El sistema calcula el cobro de la estadía según las tarifas del parqueadero y registra la salida.
- El dueño ve los vehículos activos del parqueadero (`GET /estadias/parqueadero/{id}/activas`).
- Una vez registrada la salida, el cliente puede calificar el parqueadero (HU-13).
**Implementación actual:** Hecha (`/estadias/ingreso`, `/ingreso-reserva`, `/cobro` y `/salida`). Incluye parte de lo que cubre HU-21.
 
---
 
## Resumen de trazabilidad RF → HU
 
| RF | HU asociadas |
|---|---|
| RF-01 | HU-01, HU-02 |
| RF-02 | HU-03, HU-32 |
| RF-03 | HU-04 |
| RF-04 | HU-05 |
| RF-05 | HU-06 |
| RF-06 | HU-07 |
| RF-07 | HU-08, HU-09 |
| RF-08 | HU-10, HU-30 |
| RF-09 | HU-11 |
| RF-10 | HU-12 |
| RF-11 | HU-13 |
| RF-12 | HU-14, HU-15 |
| RF-13 | HU-16, HU-17 |
| RF-14 | HU-18 (actualizada), HU-19 (nueva), HU-20 |
| RF-15 | HU-21 |
| RF-16 | HU-22 |
| RF-17 | HU-23 |
| RF-18 | HU-24 |
| RF-19 | HU-25 |
| RF-20 | HU-26 |
| RF-21 | HU-27 |
| RF-22 | HU-28 |
| RF-23 (nuevo) | HU-29, HU-30 |
| RF-24 (nuevo) | HU-31 |
| RF-25 (nuevo) | HU-32 |
| RF-26 (nuevo) | HU-33 |