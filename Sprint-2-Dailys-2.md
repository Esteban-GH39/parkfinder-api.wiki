
## Daily 5. Fecha: 26/10/2026 - Hora: 7:00 p.m.

**Invitados:** -
**Asistentes:** (Developers) Esteban Giron / Javier Niño / Dylan Martinez

| HU | Development 1 | ¿Qué ha hecho? | ¿Existe algún bloqueante? | ¿Qué voy a hacer? |
|----|--------------|----------------|--------------------------|-------------------|
| [HU-03](HU-03) | Esteban Giron | Terminé y probé el backend de la búsqueda por zona y del listado de zonas, y el inicio de sesión con rol (HU-02). Ajusté la estructura de la respuesta y completé los tests. | La búsqueda por dirección y GPS con orden por distancia necesita coordenadas, que `parqueaderos` todavía no tiene. | Conectar el frontend con la búsqueda y mostrar el mensaje cuando no hay resultados. Abrir los PR de HU-03 y HU-02 hacia `developBase` y **cerrarlas**. Acordar con el equipo si se agregan latitud y longitud para la parte de GPS. |
| [HU-21](HU-21) | Javier Niño | Terminé la pantalla del admin para actualizar la ocupación manual y la conecté con el backend. Ajusté el cálculo de `cuposdisponibles` para que descuente las reservas retenidas que registra HU-06. Completé los tests. | Ninguno | Abrir el PR hacia `developBase`, atender los comentarios y **cerrar HU-21**. Si queda tiempo, apoyar con HU-07 (pago), que es opcional. |
| [HU-06](HU-06) | Dylan Martinez | Quedó la liberación automática del cupo cuando vence la retención, que devuelve el cupo a `cuposdisponibles`. Conecté la pantalla de reserva con el backend y probé de punta a punta. | Ninguno | Abrir el PR hacia `developBase`, atender los comentarios y **cerrar HU-06**. Si queda tiempo, empezar HU-07 reutilizando la tabla `comprobante` que ya existe, que es opcional. |


---

## Daily 4. Fecha: 24/10/2026 - Hora: 7:00 p.m.

**Invitados:** -
**Asistentes:** (Developers) Esteban Giron / Javier Niño / Dylan Martinez

| HU | Development 1 | ¿Qué ha hecho? | ¿Existe algún bloqueante? | ¿Qué voy a hacer? |
|----|--------------|----------------|--------------------------|-------------------|
| [HU-03](HU-03) | Esteban Giron | Terminé el endpoint de búsqueda por zona y agregué el ordenamiento por distancia. Escribí los primeros tests (con resultados y sin resultados). Empecé la pantalla de búsqueda en el frontend. | Ninguno | Conectar el frontend con el endpoint y mostrar el mensaje cuando no hay resultados. |
| [HU-21](HU-21) | Javier Niño | Terminé los endpoints de ocupación manual. Validan que la ocupación no supere la capacidad total del parqueadero. Hice pruebas con casos válidos y no válidos. | Ninguno | Hacer la pantalla del admin para actualizar los puestos ocupados y calcular la disponibilidad final. |
| [HU-06](HU-06) | Dylan Martinez | Terminé los endpoints de la reserva. Cuando hay cupo, el cupo queda retenido por un tiempo limitado. Cuando no hay, se informa al cliente y no se genera retención. Hice pruebas de ambos casos. | Hay que decidir qué pasa con la retención al vencerse el tiempo. | Implementar la liberación automática del cupo cuando vence la retención y empezar la pantalla de reserva. |

---

## Daily 3. Fecha: 21/10/2026 - Hora: 12:00 m.

**Invitados:** -
**Asistentes:** (Developers) Esteban Giron / Javier Niño / Dylan Martinez

| HU | Development 1 | ¿Qué ha hecho? | ¿Existe algún bloqueante? | ¿Qué voy a hacer? |
|----|--------------|----------------|--------------------------|-------------------|
| [HU-03](HU-03)| Esteban Giron | Avancé en el endpoint para la consulta de parqueaderos por zona y realicé pruebas iniciales para verificar la respuesta del backend. | Se presentaron algunos ajustes menores en la consulta y estructura de respuesta, pero fueron solucionados. | Continuar con las pruebas del endpoint y ajustar la respuesta para que pueda ser consumida posteriormente por el frontend. |
| [HU-21](HU-21)| Javier Niño |Continué con el desarrollo de los modelos y componentes del backend. También realicé pruebas de comunicación con la base de datos y revisé las relaciones entre las entidades. | Se me presento un inconveniente con la tabla de parqueaderos, al final se lograron resolver. | Finalizar los componentes principales de la HU y comenzar las pruebas de los endpoints implementados.|
| [HU-06](HU-06) | Dylan Martinez |Avancé en la lógica de negocio de la HU y comencé a implementar los endpoints necesarios para exponer la funcionalidad.  | Ningún bloqueante | Completar los endpoints y realizar pruebas para validar el funcionamiento de la HU. |

---

## Daily 2. Fecha: 19/10/2026 - Hora: 7:00 p.m.

**Invitados:** -
**Asistentes:** (Developers) Esteban Giron / Javier Niño / Dylan Martinez

| HU | Development 1 | ¿Qué ha hecho? | ¿Existe algún bloqueante? | ¿Qué voy a hacer? |
|----|--------------|----------------|--------------------------|-------------------|
| [HU-03](HU-03)| Esteban Giron | Inicié el desarrollo de la HU, revisando la estructura del backend y realizando la configuración inicial necesaria para consultar los parqueaderos por zona. | Ninguno al momento | Continuar con la implementación del endpoint y realizar las primeras pruebas de consulta por zona. |
| [HU-21](HU-21)| Javier Niño |Inicié la implementación del backend, creando los modelos y revisando la estructura de las entidades necesarias para la funcionalidad. | Al momento no se ha presentado ningún bloqueante | CContinuar con el desarrollo de los componentes del backend y realizar las primeras pruebas de conexión con la base de datos.|
| [HU-06](HU-06) | Dylan Martinez | Comencé el desarrollo de la HU en el backend, revisando la estructura existente y definiendo los componentes necesarios para la funcionalidad.  | Ningún bloqueante | Continuar con la implementación de la lógica de negocio y los endpoints correspondientes a la HU. |

---

## Daily 1. Fecha: 18/10/2026 - Hora: 3:00 p.m.

**Invitados:** -
**Asistentes:** (Developers) Esteban Giron / Javier Niño / Dylan Martinez

| HU | Development 1 | ¿Qué ha hecho? | ¿Existe algún bloqueante? | ¿Qué voy a hacer? |
|----|--------------|----------------|--------------------------|-------------------|
| [HU-03](HU-03)| Esteban Giron |  Revisar las hu existentes para comenzar la implementación | Ninguno al momento | desarrollo inicial de hu, consulta de parqueadero por zona |
| [HU-21](HU-21)| Javier Niño | Revisé la HU junto con sus criterios. Analicé la información necesaria para implementar la funcionalidad en el backend. Y platee la idea del mockup para la pantalla del frontend | Al momento no se ha presentado ningún bloqueante | Continuar con el desarrollo del backend, creando los modelos y componentes necesarios|
| [HU-06](HU-06) | Dylan Martinez | Revisar a detalle la HU asignada  | Ningún bloqueante | Empezar con el desarrollo de la HU con el backend |
