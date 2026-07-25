# Historias de Usuario — WorkSync ATS
## Módulo: Candidatos

---

## HU-26 — Registrar postulante

**Como** recruiter autenticado
**Quiero** registrar un nuevo postulante en el ATS
**Para** iniciar su ficha y comenzar el seguimiento del proceso de selección.

### Criterios de aceptación

1. Cuando el recruiter envía una solicitud válida a `POST /api/candidates`, el sistema crea el postulante y responde con **201 Created**.
2. La solicitud debe incluir como mínimo: nombres, apellidos y email.
3. El sistema permite registrar opcionalmente en la misma solicitud:
   - Datos de contacto (teléfono, código de país, documento de identidad).
   - Perfil profesional (headline, resumen, último cargo, años de experiencia, rango de experiencia) — *ver HU-35*.
   - Estudios (nivel, título, institución, fechas) — *ver HU-36*.
   - Habilidades técnicas (`hardSkillId`, nivel de dominio, años de experiencia) — *ver HU-37*.
   - Habilidades blandas (`softSkillId`) — *ver HU-38*.
4. El email del postulante debe ser único en el sistema. Si ya existe, responde con **409 Conflict**.
5. Si un `hardSkillId` o `softSkillId` enviado no existe o está inactivo, responde con **400 Bad Request**.
6. El postulante se crea con estado inicial `NEW` y activo por defecto.
7. La respuesta incluye la ficha completa del postulante creado, incluyendo todas las secciones registradas.
8. Si la solicitud es inválida o faltan campos obligatorios, responde con **400 Bad Request**.
9. Si no se envía token o el token es inválido, responde con **401 Unauthorized**.
10. Si el usuario no tiene permiso `RECRUITER_WRITE`, responde con **403 Forbidden**.

**Endpoint:** `POST /api/candidates`

---

## HU-27 — Consultar ficha completa del postulante

**Como** recruiter autenticado
**Quiero** consultar la ficha completa de un postulante por su identificador
**Para** revisar toda su información personal, profesional, curricular y documentos asociados.

### Criterios de aceptación

1. Cuando el recruiter consulta `GET /api/candidates/{id}`, el sistema responde con **200 OK**.
2. La respuesta incluye:
   - Datos personales: nombres, apellidos, email, teléfono, código de país y documento de identidad.
   - Perfil profesional: headline, resumen, último cargo, años de experiencia y rango de experiencia.
   - Estudios: nivel, título, institución y fechas.
   - Idiomas: idioma y nivel de dominio.
   - Habilidades técnicas: skill, nivel de dominio y años de experiencia.
   - Habilidades blandas: skill asociado.
   - Adjuntos: archivos cargados con su metadata.
   - Estado actual y metadatos del registro (fechas de creación y modificación).
3. Si el postulante no existe, responde con **404 Not Found**.
4. Si no se envía token o el token es inválido, responde con **401 Unauthorized**.
5. Si el usuario no tiene permiso `RECRUITER_READ`, responde con **403 Forbidden**.

**Endpoint:** `GET /api/candidates/{id}`

---

## HU-28 — Actualizar ficha del postulante

**Como** recruiter autenticado
**Quiero** actualizar la información de un postulante
**Para** mantener su ficha al día.

### Criterios de aceptación

1. Cuando el recruiter envía una solicitud válida a `PUT /api/candidates/{id}`, el sistema actualiza la ficha y responde con **200 OK**.
2. El sistema permite actualizar: datos de contacto, perfil profesional, experiencia, habilidades técnicas, habilidades blandas y observaciones.
3. Si el postulante no existe, responde con **404 Not Found**.
4. Si la solicitud es inválida o los datos no cumplen las reglas de negocio, responde con **400 Bad Request**.
5. Si no se envía token o el token es inválido, responde con **401 Unauthorized**.
6. Si el usuario no tiene permiso `RECRUITER_WRITE`, responde con **403 Forbidden**.

**Endpoint:** `PUT /api/candidates/{id}`

---

## HU-29 — Cambiar estado del postulante

**Como** recruiter autenticado
**Quiero** cambiar el estado de un postulante
**Para** reflejar el avance en el proceso de selección.

### Criterios de aceptación

1. Cuando el recruiter envía una solicitud válida a `PATCH /api/candidates/{id}/status`, el sistema actualiza el estado y responde con **200 OK**.
2. Los estados permitidos son: `NEW`, `IN_REVIEW`, `INTERVIEW`, `SHORTLIST`, `REJECTED`, `HIRED`.
3. Si el estado enviado no pertenece al catálogo permitido, responde con **400 Bad Request**.
4. Si el postulante no existe, responde con **404 Not Found**.
5. Si no se envía token o el token es inválido, responde con **401 Unauthorized**.
6. Si el usuario no tiene permiso `RECRUITER_WRITE`, responde con **403 Forbidden**.

**Endpoint:** `PATCH /api/candidates/{id}/status`

---

## HU-30 — Desactivar postulante

**Como** administrador o recruiter con permiso de escritura
**Quiero** desactivar un postulante
**Para** ocultarlo del flujo activo sin eliminarlo físicamente de la base de datos.

### Criterios de aceptación

1. Cuando el usuario autorizado envía `DELETE /api/candidates/{id}`, el sistema realiza borrado lógico y responde con **204 No Content**.
2. El postulante no se elimina físicamente; solo se marca como inactivo.
3. El postulante desactivado no aparece en los listados activos.
4. Si el postulante no existe, responde con **404 Not Found**.
5. Si no se envía token o el token es inválido, responde con **401 Unauthorized**.
6. Si el usuario no tiene permiso `RECRUITER_WRITE`, responde con **403 Forbidden**.

**Endpoint:** `DELETE /api/candidates/{id}`

---

## HU-31 — Listar postulantes

**Como** recruiter autenticado
**Quiero** listar los postulantes registrados en el ATS
**Para** revisar, buscar y filtrar candidatos dentro del sistema.

### Criterios de aceptación

1. Cuando el recruiter consulta `GET /api/candidates`, el sistema responde con **200 OK**.
2. El sistema retorna una lista paginada de postulantes.
3. El sistema permite filtrar por estado activo/inactivo usando el parámetro `active=true` o `active=false`.
4. El sistema permite buscar por texto libre usando el parámetro `search`, con coincidencias en nombre, apellido y email (sin distinción de mayúsculas).
5. Si no hay resultados, responde con **200 OK** y una lista vacía.
6. La respuesta incluye información básica del postulante: nombres, apellidos, email, estado y fecha de creación.
7. Si no se envía token o el token es inválido, responde con **401 Unauthorized**.
8. Si el usuario no tiene permiso `RECRUITER_READ`, responde con **403 Forbidden**.

**Endpoint:** `GET /api/candidates?active={true|false}&search={texto}&page={n}&size={n}`

> **Nota:** Esta historia consolida HU-47 (Listar) y HU-32 (Buscar por texto) en un único endpoint con filtros combinables.

---

## HU-32 — Subir CV del postulante

**Como** recruiter autenticado
**Quiero** subir el CV en PDF de un postulante
**Para** mantener su documento curricular asociado a la ficha dentro del ATS.

### Criterios de aceptación

1. Cuando el recruiter envía un archivo válido a `POST /api/candidates/{candidateId}/attachments`, el sistema guarda el CV y responde con **201 Created**.
2. El archivo debe enviarse como `multipart/form-data` con el campo `file`.
3. El sistema acepta únicamente archivos PDF (extensión `.pdf` y content-type `application/pdf`).
4. El sistema valida que el archivo no esté vacío.
5. El sistema valida que el postulante exista antes de guardar el archivo.
6. El sistema guarda la siguiente metadata del archivo: nombre, URL o ruta, tipo, tamaño, checksum SHA-256, fecha de carga, recruiter que cargó el archivo y estado de parseo.
7. El archivo se crea con estado de parseo inicial `PENDING`.
8. Si el postulante no existe, responde con **404 Not Found**.
9. Si el archivo no es válido (tipo, extensión o vacío), responde con **400 Bad Request**.
10. Si ocurre un error al almacenar el archivo, responde con **500 Internal Server Error**.
11. Si no se envía token o el token es inválido, responde con **401 Unauthorized**.
12. Si el usuario no tiene permiso `RECRUITER_WRITE`, responde con **403 Forbidden**.

**Endpoint:** `POST /api/candidates/{candidateId}/attachments`

---

## HU-33 — Listar adjuntos del postulante

**Como** recruiter autenticado
**Quiero** listar los archivos adjuntos de un postulante
**Para** revisar los documentos cargados en su ficha.

### Criterios de aceptación

1. Cuando el recruiter consulta `GET /api/candidates/{candidateId}/attachments`, el sistema responde con **200 OK**.
2. El sistema valida que el postulante exista.
3. La respuesta incluye por cada adjunto: `id`, `candidateId`, `fileName`, `fileUrl`, `fileType`, `fileSize`, `checksum`, `uploadedAt`, `uploadedBy` y `parseStatus`.
4. Si el postulante no tiene adjuntos, responde con **200 OK** y una lista vacía.
5. Si el postulante no existe, responde con **404 Not Found**.
6. Si no se envía token o el token es inválido, responde con **401 Unauthorized**.
7. Si el usuario no tiene permiso `RECRUITER_READ`, responde con **403 Forbidden**.

**Endpoint:** `GET /api/candidates/{candidateId}/attachments`

---

## HU-34 — Consultar catálogo de estados del postulante

**Como** recruiter autenticado
**Quiero** consultar los estados posibles de un postulante
**Para** usarlos correctamente en el seguimiento del proceso.

### Criterios de aceptación

1. Cuando el recruiter consulta `GET /api/candidates/statuses`, el sistema responde con **200 OK**.
2. La respuesta retorna el catálogo completo de estados disponibles: `NEW`, `IN_REVIEW`, `INTERVIEW`, `SHORTLIST`, `REJECTED`, `HIRED`.
3. Cada estado incluye su código y etiqueta descriptiva.
4. Si no se envía token o el token es inválido, responde con **401 Unauthorized**.
5. Si el usuario no tiene permiso `RECRUITER_READ`, responde con **403 Forbidden**.

**Endpoint:** `GET /api/candidates/statuses`

---

## HU-35 — Registrar perfil profesional del postulante

**Como** recruiter autenticado
**Quiero** registrar el perfil profesional del candidato
**Para** conocer su último cargo y experiencia dentro de la ficha del ATS.

### Criterios de aceptación

1. El perfil profesional se registra junto con el alta del candidato (`POST /api/candidates`) — *ver HU-26*.
2. Permite guardar: headline, resumen, último cargo, años de experiencia y rango de experiencia.
3. El rango de experiencia debe corresponder a un id válido del catálogo de rangos — *ver HU-40*.
4. El perfil queda asociado al candidato creado.
5. Si el `experienceRangeId` no existe, responde con **400 Bad Request**.
6. Todos los campos del perfil son opcionales al momento del alta.

**Endpoint relacionado:** `POST /api/candidates`

---

## HU-36 — Registrar estudios del postulante

**Como** recruiter autenticado
**Quiero** registrar los estudios del candidato
**Para** clasificar su formación académica dentro de la ficha del ATS.

### Criterios de aceptación

1. Los estudios se registran junto con el alta del candidato (`POST /api/candidates`) — *ver HU-26*.
2. Permite asociar uno o más estudios al candidato.
3. Cada estudio incluye: nivel de estudios (`educationLevelId`), título, institución, fecha de inicio y fecha de término (opcional).
4. El `educationLevelId` debe corresponder a un nivel activo del catálogo — *ver HU-41*.
5. Los estudios quedan asociados al candidato creado.
6. Si el `educationLevelId` no existe o está inactivo, responde con **400 Bad Request**.

**Endpoint relacionado:** `POST /api/candidates`

---

## HU-37 — Registrar habilidades técnicas del postulante

**Como** recruiter autenticado
**Quiero** registrar las habilidades técnicas de un postulante
**Para** identificar sus competencias técnicas dentro de la ficha del ATS.

### Criterios de aceptación

1. Las habilidades técnicas se registran junto con el alta del candidato (`POST /api/candidates`) — *ver HU-26*.
2. Permite registrar una o más habilidades técnicas al crear la ficha.
3. Cada habilidad técnica debe estar asociada a un `hardSkillId` existente y activo.
4. Permite registrar nivel de dominio, si viene informado.
5. Permite registrar años de experiencia por habilidad, si viene informado.
6. Si se informa un `hardSkillId` inexistente o inactivo, responde con **400 Bad Request**.
7. Las habilidades técnicas quedan asociadas al postulante creado.
8. La respuesta del postulante incluye las habilidades técnicas registradas.

**Endpoint relacionado:** `POST /api/candidates`

---

## HU-38 — Registrar habilidades blandas del postulante

**Como** recruiter autenticado
**Quiero** registrar las habilidades blandas de un postulante
**Para** complementar su evaluación profesional dentro del ATS.

### Criterios de aceptación

1. Las habilidades blandas se registran junto con el alta del candidato (`POST /api/candidates`) — *ver HU-26*.
2. Permite registrar una o más habilidades blandas al crear la ficha.
3. Cada habilidad blanda debe estar asociada a un `softSkillId` existente y activo.
4. Si se informa un `softSkillId` inexistente o inactivo, responde con **400 Bad Request**.
5. Las habilidades blandas quedan asociadas al postulante creado.
6. La respuesta del postulante incluye las habilidades blandas registradas.

**Endpoint relacionado:** `POST /api/candidates`

---

## HU-39 — Consultar códigos de país

**Como** frontend
**Quiero** consultar los códigos telefónicos de país activos
**Para** llenar el dropdown de código de país en la ficha del postulante.

### Criterios de aceptación

1. Cuando el frontend consulta `GET /api/country-codes`, el sistema responde con **200 OK**.
2. El sistema retorna solo códigos de país activos.
3. La respuesta incluye por cada registro: `id`, `countryName`, `isoCode` y `phoneCode`.
4. Los resultados vienen ordenados por `orderNumber` y luego por nombre de país.

**Endpoint:** `GET /api/country-codes`

---

## HU-40 — Consultar rangos de experiencia

**Como** frontend
**Quiero** consultar los rangos de experiencia activos
**Para** llenar el dropdown de años de experiencia en la ficha del postulante.

### Criterios de aceptación

1. Cuando el frontend consulta `GET /api/experience-ranges`, el sistema responde con **200 OK**.
2. El sistema retorna solo rangos activos.
3. La respuesta incluye por cada registro: `id`, `label`, `minYears` y `maxYears`.
4. Los resultados vienen ordenados por `orderNumber`.

**Endpoint:** `GET /api/experience-ranges`

---

## HU-41 — Consultar niveles de estudios

**Como** frontend
**Quiero** consultar los niveles de estudios activos
**Para** llenar el dropdown de nivel de estudios en la ficha del postulante.

### Criterios de aceptación

1. Cuando el frontend consulta `GET /api/education-levels`, el sistema responde con **200 OK**.
2. El sistema retorna solo niveles de estudio activos.
3. La respuesta incluye por cada registro: `id` y `name`.
4. Los resultados vienen ordenados por `orderNumber`.

**Endpoint:** `GET /api/education-levels`

---

## HU-42 — Consultar idiomas

**Como** frontend
**Quiero** consultar los idiomas activos
**Para** llenar el dropdown de idiomas en la ficha del postulante.

### Criterios de aceptación

1. Cuando el frontend consulta `GET /api/languages`, el sistema responde con **200 OK**.
2. El sistema retorna solo idiomas activos.
3. La respuesta incluye por cada registro: `id`, `name` e `isoCode`.
4. Los resultados vienen ordenados alfabéticamente por nombre.

**Endpoint:** `GET /api/languages`

---

## HU-43 — Consultar niveles de idioma

**Como** frontend
**Quiero** consultar los niveles de idioma activos
**Para** llenar el dropdown de nivel del idioma en la ficha del postulante.

### Criterios de aceptación

1. Cuando el frontend consulta `GET /api/language-levels`, el sistema responde con **200 OK**.
2. El sistema retorna solo niveles de idioma activos.
3. La respuesta incluye por cada registro: `id`, `code` y `name`.
4. Los resultados vienen ordenados por `orderNumber`.

**Endpoint:** `GET /api/language-levels`

---

## HU-44 — Parseo automático del CV

**Como** recruiter autenticado
**Quiero** que al subir el CV de un postulante el sistema extraiga automáticamente sus datos
**Para** pre-llenar la ficha y reducir el ingreso manual de información.

### Criterios de aceptación

1. Al completarse la carga del CV (*ver HU-32*), el sistema dispara automáticamente el proceso de parseo sobre el archivo.
2. El sistema extrae e intenta pre-llenar los siguientes campos de la ficha:
   - Datos personales: nombre, apellido, email, teléfono.
   - Perfil profesional: último cargo, headline, resumen.
   - Estudios: nivel, título, institución, fechas.
   - Habilidades técnicas y blandas.
3. Los campos que no se pudieron extraer quedan en blanco y editables por el recruiter.
4. El estado de parseo del adjunto cambia de `PENDING` a `COMPLETED` si el proceso fue exitoso, o `FAILED` si ocurrió un error.
5. Si el PDF no tiene texto legible, el estado queda en `FAILED` y se notifica al recruiter.
6. Los datos extraídos no sobreescriben campos ya completados en la ficha; solo llenan los que están vacíos.
7. El recruiter puede revisar y corregir cualquier campo antes de guardar.

**Endpoint:** `POST /api/candidates/{candidateId}/attachments/{attachmentId}/parse`

---

## HU-45 — API de autenticación y gestión de usuarios (Backend)

**Como** desarrollador backend
**Quiero** exponer los endpoints de autenticación y CRUD de usuarios
**Para** que el frontend pueda consumirlos de forma segura.

### Criterios de aceptación

**Login**

1. `POST /api/auth/login` recibe email y contraseña.
2. Si las credenciales son correctas, retorna un JWT con el rol del usuario y **200 OK**.
3. Si las credenciales son incorrectas, responde con **401 Unauthorized** y mensaje de error.

**CRUD de usuarios**

4. `GET /api/users` retorna la lista de usuarios registrados con **200 OK**.
5. `POST /api/users` crea un nuevo usuario (nombre, email, contraseña, rol) y retorna **201 Created**.
6. `PUT /api/users/{id}` actualiza los datos de un usuario existente y retorna **200 OK**.
7. `DELETE /api/users/{id}` desactiva el usuario sin eliminarlo físicamente y retorna **200 OK**.

**Asignación de roles**

8. Al crear o editar un usuario, el campo `rol` debe existir en el catálogo; si no, responde **400 Bad Request**.

**Seguridad**

9. Todos los endpoints (excepto login) requieren token JWT válido; sin token responde **401 Unauthorized**.
10. Solo usuarios con rol `ADMIN` pueden acceder a la gestión de usuarios; de lo contrario **403 Forbidden**.

**Endpoints:** `POST /api/auth/login`, `GET /api/users`, `POST /api/users`, `PUT /api/users/{id}`, `DELETE /api/users/{id}`

---

## HU-46 — Gestión de usuarios desde el panel web (Frontend)

**Como** administrador autenticado
**Quiero** gestionar usuarios desde el panel web
**Para** crear, editar, desactivar y asignar roles sin acceder directamente a la base de datos.

### Criterios de aceptación

**Login**

1. El administrador ve un formulario de login con campos de email y contraseña.
2. Al ingresar credenciales correctas, el sistema guarda el JWT en memoria y redirige al panel según su rol.
3. Si las credenciales son incorrectas, se muestra un mensaje de error visible en el formulario.
4. El token se envía en cada request posterior como `Authorization: Bearer <token>`.

**Listado de usuarios**

5. El panel muestra una tabla con todos los usuarios: nombre, email, rol y estado (activo/inactivo).
6. La tabla se carga al ingresar al módulo consumiendo `GET /api/users`.

**Crear usuario**

7. El administrador puede abrir un formulario para crear un nuevo usuario con campos: nombre, email, contraseña y rol (dropdown).
8. Al guardar, se llama a `POST /api/users` y el nuevo usuario aparece en la tabla sin recargar la página.
9. Si hay error de validación, se muestra el mensaje correspondiente bajo el campo.

**Editar usuario**

10. El administrador puede hacer clic en un usuario de la tabla y editar sus datos en un formulario.
11. Al guardar, se llama a `PUT /api/users/{id}` y la tabla se actualiza.

**Desactivar usuario**

12. El administrador puede desactivar un usuario con un botón de acción en la tabla.
13. Se muestra un modal de confirmación antes de ejecutar la acción.
14. Al confirmar, se llama a `DELETE /api/users/{id}` y el usuario aparece como inactivo en la tabla.

**Asignación de roles**

15. El dropdown de roles se llena con los roles disponibles del sistema (Admin, Recruiter).
16. El rol del usuario determina a qué secciones del panel tiene acceso.

---

## HU-47 — Recruiter gestiona ficha del candidato

**Como** recruiter autenticado
**Quiero** subir el CV y completar la ficha de un candidato en el sistema
**Para** registrar su información y hacer seguimiento dentro del proceso de selección.

### Criterios de aceptación

**Autenticación y acceso**

1. El recruiter inicia sesión en `ats-usuarios` con su email y contraseña y recibe un JWT con rol `RECRUITER`.
2. El JWT se envía en cada request a `ats-candidate` como `Authorization: Bearer <token>`.
3. Si el token es inválido o expirado, `ats-candidate` responde con **401 Unauthorized**.
4. Si el usuario no tiene rol `RECRUITER`, `ats-candidate` responde con **403 Forbidden**.

**Subir CV y pre-llenado**

5. El recruiter puede subir el CV del candidato en formato PDF desde el formulario.
6. Al subirse el CV, el sistema extrae automáticamente y pre-llena los campos disponibles (*ver HU-44*):
   - Datos personales: nombre, apellido, email, teléfono.
   - Perfil profesional: último cargo, headline, resumen.
   - Estudios: nivel, título, institución, fechas.
   - Habilidades técnicas y blandas.
7. Los campos que no se pudieron extraer quedan en blanco y editables.
8. Los datos extraídos no sobreescriben campos ya completados; solo llenan los vacíos.

**Completar y guardar ficha**

9. El recruiter puede revisar y editar cualquier campo antes de guardar.
10. Al guardar, se llama a `POST /api/candidates` con el JWT y los datos de la ficha.
11. Si la ficha se guarda correctamente, el sistema responde con **201 Created** y muestra confirmación.
12. Si hay errores de validación, se muestran bajo el campo correspondiente.

**Editar ficha existente**

13. El recruiter puede buscar un candidato ya registrado y editar su ficha.
14. Al guardar los cambios, se llama a `PUT /api/candidates/{id}` y la ficha se actualiza.

**Cambio de estado**

15. El recruiter puede cambiar el estado del candidato: `NEW` → `IN_REVIEW` → `INTERVIEW` → `SHORTLIST` → `REJECTED` / `HIRED`.
16. Cada cambio de estado queda registrado con fecha y usuario que lo realizó.

**Endpoints involucrados:**
- `POST /api/auth/login` (ats-usuarios)
- `POST /api/candidates` (ats-candidate)
- `PUT /api/candidates/{id}` (ats-candidate)
- `POST /api/candidates/{candidateId}/attachments/{attachmentId}/parse` (ats-candidate)
- `PATCH /api/candidates/{id}/status` (ats-candidate)

---

## HU-48 — Crear solicitud

**Como** recruiter autenticado
**Quiero** crear una solicitud de búsqueda de candidatos
**Para** iniciar un proceso de selección asociado a un cargo y empresa.

### Criterios de aceptación

1. El recruiter puede crear una solicitud enviando a `POST /api/requests` los datos principales.
2. Los campos obligatorios son: empresa (`companies_idcompanies`), tipo de búsqueda (`search_types_idsearch_types`), cargo (`job_titles_idjob_titles`) y estado inicial.
3. Los campos opcionales son: proyecto (`project_idproject`) y ubicación.
4. La solicitud se crea con estado inicial `OPEN` y queda registrada con el usuario que la creó.
5. El sistema responde con **201 Created** y retorna la solicitud creada con su `idrequest`.
6. Si faltan campos obligatorios, responde con **400 Bad Request**.
7. Si el token es inválido o expirado, responde con **401 Unauthorized**.
8. Si el usuario no tiene rol `RECRUITER`, responde con **403 Forbidden**.

**Endpoint:** `POST /api/requests`

---

## HU-49 — Agregar condiciones laborales a la solicitud

**Como** recruiter autenticado
**Quiero** registrar las condiciones laborales de una solicitud
**Para** especificar la modalidad, frecuencia de asistencia y horario del cargo.

### Criterios de aceptación

1. El recruiter puede registrar las condiciones laborales de una solicitud existente enviando a `POST /api/requests/{id}/work-conditions`.
2. Los campos son: modalidad de trabajo (`work_modalities`), frecuencia de asistencia (`attendance_frequencies`) y horario (`work_schedules`).
3. Si la solicitud no existe, responde con **404 Not Found**.
4. Si ya existen condiciones laborales para esa solicitud, se actualizan con `PUT /api/requests/{id}/work-conditions`.
5. Si el token es inválido o expirado, responde con **401 Unauthorized**.
6. Si el usuario no tiene rol `RECRUITER`, responde con **403 Forbidden**.

**Endpoints:** `POST /api/requests/{id}/work-conditions`, `PUT /api/requests/{id}/work-conditions`

---

## HU-50 — Agregar términos de contrato y compensación

**Como** recruiter autenticado
**Quiero** registrar los términos del contrato y la compensación de una solicitud
**Para** definir el tipo de contrato, duración, prioridad, nivel de experiencia y rango salarial.

### Criterios de aceptación

**Términos del contrato**

1. El recruiter puede registrar los términos del contrato enviando a `POST /api/requests/{id}/contract-terms`.
2. Los campos son: tipo de contrato (`type_contract`), duración del servicio (`service_durations`), prioridad (`priority`) y nivel de experiencia requerido (`experience_levels`).
3. Si la solicitud no existe, responde con **404 Not Found**.

**Compensación**

4. El recruiter puede registrar la compensación enviando a `POST /api/requests/{id}/compensation`.
5. Los campos son: moneda (`currency`), monto mínimo y monto máximo.
6. El historial de cambios de moneda queda registrado en `currency_request_history`.
7. Si `min_amount` es mayor que `max_amount`, responde con **400 Bad Request**.

**General**

8. Si el token es inválido o expirado, responde con **401 Unauthorized**.
9. Si el usuario no tiene rol `RECRUITER`, responde con **403 Forbidden**.

**Endpoints:** `POST /api/requests/{id}/contract-terms`, `POST /api/requests/{id}/compensation`

---

## HU-51 — Gestionar estado de la solicitud

**Como** recruiter autenticado
**Quiero** cambiar el estado de una solicitud
**Para** reflejar en qué etapa del proceso de selección se encuentra.

### Criterios de aceptación

1. Los estados posibles de una solicitud son: `OPEN`, `IN_PROGRESS`, `ON_HOLD`, `CLOSED`, `CANCELLED`.
2. El recruiter puede cambiar el estado enviando a `PATCH /api/requests/{id}/status`.
3. Cada cambio de estado queda registrado en `state_request_history` con fecha y usuario que lo realizó.
4. Si la solicitud está en estado `CLOSED` o `CANCELLED`, no se puede cambiar de estado; responde con **409 Conflict**.
5. Si la solicitud no existe, responde con **404 Not Found**.
6. Si el token es inválido o expirado, responde con **401 Unauthorized**.
7. Si el usuario no tiene rol `RECRUITER`, responde con **403 Forbidden**.

**Endpoint:** `PATCH /api/requests/{id}/status`

---

## HU-52 — Asociar candidato a una solicitud

**Como** recruiter autenticado
**Quiero** asociar un candidato a una solicitud de búsqueda
**Para** hacer seguimiento de su postulación dentro del proceso de selección.

### Criterios de aceptación

1. El recruiter puede asociar un candidato a una solicitud enviando a `POST /api/requests/{requestId}/candidates/{candidateId}`.
2. El candidato debe existir en `ats-candidate`; si no, responde con **404 Not Found**.
3. La solicitud debe existir y estar en estado `OPEN` o `IN_PROGRESS`; si no, responde con **409 Conflict**.
4. Un candidato no puede estar asociado dos veces a la misma solicitud; si ya existe la asociación, responde con **409 Conflict**.
5. La asociación se crea con estado inicial `IN_REVIEW`.
6. El recruiter puede ver la lista de candidatos asociados a una solicitud con `GET /api/requests/{requestId}/candidates`.
7. El recruiter puede desasociar un candidato de una solicitud con `DELETE /api/requests/{requestId}/candidates/{candidateId}`.
8. Si el token es inválido o expirado, responde con **401 Unauthorized**.
9. Si el usuario no tiene rol `RECRUITER`, responde con **403 Forbidden**.

**Endpoints:** `POST /api/requests/{requestId}/candidates/{candidateId}`, `GET /api/requests/{requestId}/candidates`, `DELETE /api/requests/{requestId}/candidates/{candidateId}`

---

## HU-53 — Catálogos de solicitud

**Como** frontend
**Quiero** consultar los catálogos necesarios para crear y gestionar solicitudes
**Para** poblar los dropdowns y formularios del panel del recruiter.

### Criterios de aceptación

1. `GET /api/search-types` retorna los tipos de búsqueda activos con `id` y `name`.
2. `GET /api/job-titles` retorna los cargos disponibles con `id` y `name`.
3. `GET /api/work-modalities` retorna las modalidades de trabajo activas con `id` y `name`.
4. `GET /api/attendance-frequencies` retorna las frecuencias de asistencia con `id` y `name`.
5. `GET /api/work-schedules` retorna los horarios disponibles con `id` y `name`.
6. `GET /api/type-contracts` retorna los tipos de contrato con `id` y `name`.
7. `GET /api/service-durations` retorna las duraciones de servicio con `id` y `name`.
8. `GET /api/priorities` retorna las prioridades con `id` y `name`.
9. `GET /api/experience-levels` retorna los niveles de experiencia con `id` y `name`.
10. `GET /api/currencies` retorna las monedas disponibles con `id`, `name` y `code`.
11. Todos los endpoints responden con **200 OK** y retornan solo registros activos.
12. Si el token es inválido o expirado, responden con **401 Unauthorized**.

---

## HU-54 — API Gateway con Spring Cloud Gateway

**Como** equipo de desarrollo
**Quiero** implementar un API Gateway centralizado con Spring Cloud Gateway
**Para** que el frontend tenga un único punto de entrada a todos los microservicios, con enrutamiento, validación de JWT y control de CORS.

### Criterios de aceptación

**Enrutamiento**

1. El gateway enruta las peticiones al microservicio correspondiente según el prefijo de la URL:
   - `/api/auth/**` → `ats-usuarios`
   - `/api/users/**` → `ats-usuarios`
   - `/api/candidates/**` → `ats-candidate`
   - `/api/requests/**` → `ats-request`
2. El gateway elimina el prefijo de ruta antes de reenviar la petición al microservicio.
3. Si la ruta no coincide con ningún microservicio, responde con **404 Not Found**.

**Seguridad y JWT**

4. El gateway valida el JWT en todos los endpoints excepto `POST /api/auth/login`.
5. Si el token es inválido o expirado, responde con **401 Unauthorized** sin reenviar la petición.
6. Si el token es válido, reenvía la petición al microservicio correspondiente con el header `Authorization` intacto.
7. El gateway comparte el mismo secret JWT que `ats-usuarios` y `ats-candidate`.

**CORS**

8. El gateway configura CORS globalmente para permitir peticiones desde el frontend (`http://localhost:5173` en desarrollo).
9. Los métodos permitidos son: `GET`, `POST`, `PUT`, `PATCH`, `DELETE`, `OPTIONS`.
10. Los headers permitidos incluyen: `Authorization`, `Content-Type`.

**Disponibilidad**

11. El gateway corre en el puerto `8082`.
12. `ats-usuarios` corre en el puerto `8083`.
13. `ats-candidate` corre en el puerto `8084`.
14. `ats-request` corre en el puerto `8085`.
15. Todos los servicios están en la misma red Docker (`worksync-net`).

---

## HU-55 — Configuración de Kafka en WorkSync

**Como** equipo de desarrollo
**Quiero** configurar Apache Kafka como broker de mensajería entre los microservicios
**Para** habilitar la comunicación asíncrona y desacoplada entre ats-usuarios, ats-candidate y ats-request.

### Criterios de aceptación

1. Kafka corre en el puerto `9092` dentro de la red Docker `worksync-net`.
2. Zookeeper corre en el puerto `2181` dentro de la misma red.
3. Cada microservicio tiene configurado en su `application.yml` el `bootstrap-servers` apuntando a `kafka:9092`.
4. Se crean los siguientes topics al iniciar el sistema:
   - `user.created`
   - `candidate.created`
   - `candidate.status.changed`
   - `candidate.cv.parsed`
   - `request.created`
   - `request.status.changed`
   - `request.candidate.linked`
   - `request.candidate.unlinked`
5. Cada topic tiene mínimo 1 partición y factor de replicación 1 (ambiente local).
6. Se agrega Kafka y Zookeeper al `docker-compose` unificado de WorkSync.

---

## HU-56 — Eventos Kafka en ats-usuarios

**Como** microservicio ats-usuarios
**Quiero** publicar eventos en Kafka cuando ocurren cambios relevantes en usuarios
**Para** que otros microservicios puedan reaccionar sin acoplarme a ellos.

### Criterios de aceptación

1. Cuando se crea un usuario exitosamente, se publica un evento en el topic `user.created` con: `userId`, `email`, `role`, `createdAt`.
2. Cuando se cambia el rol de un usuario, se publica un evento en el topic `user.role.changed` con: `userId`, `oldRole`, `newRole`, `changedAt`.
3. Cuando se desactiva un usuario, se publica un evento en el topic `user.deactivated` con: `userId`, `deactivatedAt`.
4. Si la publicación del evento falla, la operación principal (crear/actualizar usuario) no se revierte; el error se registra en el log.
5. Los eventos se publican de forma asíncrona para no bloquear el response al frontend.

**Topics producidos:** `user.created`, `user.role.changed`, `user.deactivated`

---

## HU-57 — Eventos Kafka en ats-candidate

**Como** microservicio ats-candidate
**Quiero** publicar y consumir eventos de Kafka relacionados a candidatos
**Para** comunicarme con ats-request sin llamadas HTTP directas.

### Criterios de aceptación

**Eventos que publica:**

1. Cuando se crea un candidato, publica en `candidate.created` con: `candidateId`, `name`, `email`, `createdAt`.
2. Cuando cambia el estado de un candidato, publica en `candidate.status.changed` con: `candidateId`, `oldStatus`, `newStatus`, `changedAt`, `changedBy`.
3. Cuando el CV es parseado exitosamente, publica en `candidate.cv.parsed` con: `candidateId`, `attachmentId`, `parsedFields`, `parsedAt`.
4. Si la publicación del evento falla, la operación principal no se revierte; el error se registra en el log.

**Eventos que consume:**

5. Escucha el topic `request.candidate.linked` y cuando lo recibe, actualiza el estado del candidato a `IN_REVIEW` si estaba en `NEW`.
6. Escucha el topic `request.candidate.unlinked` y registra en el log la desvinculación.

**Topics producidos:** `candidate.created`, `candidate.status.changed`, `candidate.cv.parsed`
**Topics consumidos:** `request.candidate.linked`, `request.candidate.unlinked`

---

## HU-58 — Eventos Kafka en ats-request

**Como** microservicio ats-request
**Quiero** publicar y consumir eventos de Kafka relacionados a solicitudes
**Para** comunicarme con ats-candidate sin llamadas HTTP directas.

### Criterios de aceptación

**Eventos que publica:**

1. Cuando se crea una solicitud, publica en `request.created` con: `requestId`, `jobTitle`, `companyId`, `createdAt`, `createdBy`.
2. Cuando cambia el estado de una solicitud, publica en `request.status.changed` con: `requestId`, `oldStatus`, `newStatus`, `changedAt`, `changedBy`.
3. Cuando se asocia un candidato a una solicitud, publica en `request.candidate.linked` con: `requestId`, `candidateId`, `linkedAt`, `linkedBy`.
4. Cuando se desasocia un candidato de una solicitud, publica en `request.candidate.unlinked` con: `requestId`, `candidateId`, `unlinkedAt`, `unlinkedBy`.
5. Si la publicación del evento falla, la operación principal no se revierte; el error se registra en el log.

**Eventos que consume:**

6. Escucha el topic `candidate.status.changed` y cuando el estado es `HIRED` o `REJECTED`, actualiza el estado de la postulación en la solicitud correspondiente.
7. Escucha el topic `user.deactivated` y reasigna las solicitudes activas del usuario desactivado a un estado `ON_HOLD`.

**Topics producidos:** `request.created`, `request.status.changed`, `request.candidate.linked`, `request.candidate.unlinked`
**Topics consumidos:** `candidate.status.changed`, `user.deactivated`

---

## HU-59 — Parseo de CV con IA (sugerencia previa al registro) ⭐ NUEVA

**Como** recruiter autenticado
**Quiero** subir el CV de un candidato y recibir los datos extraídos por IA antes de crear la ficha
**Para** pre-llenar el formulario de registro con información sugerida, revisarla y confirmarla antes de guardar.

### Criterios de aceptación

**Subida y extracción**

1. El recruiter envía el archivo PDF a `POST /api/candidates/cv/parse` como `multipart/form-data` con el campo `file`.
2. El sistema extrae el texto del PDF usando Apache PDFBox.
3. El sistema envía el texto extraído a un LLM (Claude API) con un prompt estructurado para obtener los datos del candidato en formato JSON.
4. El sistema responde con **200 OK** y un objeto `ParsedCvResponse` con los campos sugeridos.
5. El endpoint **no crea ningún candidato** ni guarda nada en base de datos; es una operación de solo lectura/análisis.

**Campos extraídos**

6. La respuesta incluye los siguientes campos (con `null` si no fue posible extraerlos):
   - `firstName`, `lastName`, `email`, `phone`
   - `headline`, `summary`, `latestPosition`
   - `hardSkills[]`, `softSkills[]`
   - `educations[]` (nivel, título, institución, fechas)
   - `confidenceScore` (valor entre 0.0 y 1.0 indicando la confianza del parseo)

**Validaciones**

7. El archivo debe ser PDF (extensión `.pdf` y content-type `application/pdf`); si no, responde con **400 Bad Request**.
8. El archivo no puede estar vacío; si lo está, responde con **400 Bad Request**.
9. Si el PDF no contiene texto legible (escaneado sin OCR), responde con **422 Unprocessable Entity** y mensaje descriptivo.
10. Si el LLM no está disponible, el sistema intenta el parseo por regex como fallback; si también falla, responde con **503 Service Unavailable**.

**Seguridad**

11. Si no se envía token o el token es inválido, responde con **401 Unauthorized**.
12. Si el usuario no tiene permiso `RECRUITER_WRITE`, responde con **403 Forbidden**.

**Endpoint:** `POST /api/candidates/cv/parse`

> **Relación con otras HUs:** Este endpoint es el **Paso 1** del flujo de creación. El resultado se usa para pre-llenar el formulario antes de llamar a `POST /api/candidates` (HU-26).

---

## HU-60 — Guardar resultado de parseo como trazabilidad ⭐ NUEVA

**Como** sistema ats-candidate
**Quiero** registrar el resultado del parseo del CV en la ficha del candidato al momento de su creación
**Para** tener trazabilidad de qué datos fueron extraídos por IA y cuáles fueron ingresados manualmente por el recruiter.

### Criterios de aceptación

**Registro automático al crear candidato**

1. Cuando el recruiter crea un candidato a través de `POST /api/candidates` e incluye el campo opcional `parsedCvAttachmentId` en el request, el sistema asocia el resultado de parseo previo a la ficha creada.
2. El sistema guarda un registro `CandidateParseResult` con los siguientes datos:
   - `source`: origen del parseo (`LLM` o `REGEX_FALLBACK`)
   - `parsedData`: JSON con los campos sugeridos por la IA
   - `confidenceScore`: score retornado por el parseo
   - `createdAt`: fecha y hora del parseo
   - `attachmentId`: referencia al CV parseado
3. El `CandidateParseResult` queda asociado al candidato recién creado.
4. Si no se envía `parsedCvAttachmentId`, el candidato se crea normalmente sin registro de parseo.

**Consulta del resultado**

5. El resultado de parseo es visible en la ficha completa del candidato (`GET /api/candidates/{id}`) dentro de la sección `parseResults`.
6. Cada registro incluye: `id`, `source`, `confidenceScore`, `parsedData` y `createdAt`.

**Integridad**

7. Si el `parsedCvAttachmentId` enviado no existe o no pertenece al candidato, responde con **400 Bad Request**.
8. Un candidato puede tener múltiples registros de parseo si su CV fue resubido y reprocesado en el tiempo.

**Seguridad**

9. Si no se envía token o el token es inválido, responde con **401 Unauthorized**.
10. Si el usuario no tiene permiso `RECRUITER_WRITE`, responde con **403 Forbidden**.

**Endpoint relacionado:** `POST /api/candidates` (campo adicional: `parsedCvAttachmentId`)

> **Relación con otras HUs:** Complementa HU-59 (parseo previo) y HU-26 (creación de candidato). Cierra el ciclo del flujo "IA sugiere → recruiter confirma → sistema guarda con trazabilidad".

---

## HU-61 — Protección de rutas por rol en el frontend ⭐ NUEVA

**Como** sistema WorkSync
**Quiero** proteger las rutas del frontend según el rol del usuario autenticado
**Para** garantizar que cada usuario acceda únicamente a las secciones que le corresponden según su rol.

### Criterios de aceptación

**Protección de rutas**

1. Las rutas bajo `/admin/**` solo son accesibles para usuarios con rol `ADMIN`. Si un usuario sin ese rol intenta acceder, el sistema lo redirige automáticamente a su dashboard correspondiente.
2. Las rutas bajo `/recruiter/**` solo son accesibles para usuarios con rol `RECRUITER`. Si un usuario sin ese rol intenta acceder, el sistema lo redirige automáticamente a su dashboard correspondiente.
3. Si el usuario no tiene token almacenado, cualquier ruta protegida redirige a `/login`.
4. Si el token existe pero el rol no corresponde a ninguna ruta conocida, el sistema redirige a `/login`.

**Redirección inteligente post-login**

5. Una vez autenticado, el sistema decodifica el JWT del `localStorage` y extrae el campo `roles[]`.
6. Si el rol es `ADMIN`, el sistema redirige automáticamente a `/admin`.
7. Si el rol es `RECRUITER`, el sistema redirige automáticamente a `/recruiter`.

**Componente `RequireRole`**

8. El sistema implementa un componente `RequireRole` que recibe `allowedRoles: string[]` y protege cualquier ruta declarada en el router.
9. Durante la carga del usuario desde `localStorage`, el componente no renderiza nada (evita flash de redirección).
10. El componente utiliza `decodeJwt` para extraer los roles del token sin verificar la firma (la verificación se realiza en el backend).

**Limpieza de rutas**

11. Existe una única ruta canónica para el módulo recruiter: `/recruiter/**`. La ruta `/recluiter/**` (con typo) es eliminada.
12. El fallback `*` redirige a `/login` para cualquier ruta no reconocida.

**Seguridad**

13. La protección por rol en el frontend es complementaria a la validación del token en el backend; no reemplaza los controles de autorización en los microservicios.

**Componentes afectados:** `AppRouter.tsx`, `RequireRole.tsx`

> **Relación con otras HUs:** Complementa HU-50 (API Gateway y validación de JWT) asegurando que el enrutamiento del frontend sea coherente con los roles emitidos por `ats-usuarios`.

---

## HU-62 — Mapeo de rol RECRUITER a permisos granulares en ats-candidate ⭐ NUEVA

**Como** microservicio ats-candidate
**Quiero** mapear el claim `role` del JWT a los permisos granulares correspondientes
**Para** que un recruiter autenticado pueda acceder a los endpoints de candidatos sin necesitar permisos explícitos en el token.

### Criterios de aceptación

**Mapeo de rol a permisos**

1. Cuando el JWT contiene el claim `role: "RECRUITER"`, el sistema asigna automáticamente las siguientes autoridades: `CANDIDATE_READ`, `CANDIDATE_CREATE`, `CANDIDATE_UPDATE`, `CANDIDATE_DELETE`, `RECRUITER_READ`, `RECRUITER_WRITE`.
2. Cuando el JWT contiene el claim `role: "ADMIN"`, el sistema asigna todas las autoridades disponibles del sistema, no solo las del rol `RECRUITER`. Esto garantiza que endpoints futuros no requieran actualizar el mapeo de `ADMIN` manualmente.
3. El mapeo es complementario — si el JWT ya incluye permisos granulares en el claim `permissions`, estos se suman a los mapeados desde el rol.
4. El mapeo se realiza en el `JwtAuthenticationConverter` dentro de `SecurityConfig`, sin modificar la lógica de validación del token.

**Consolidación de extractores**

5. Existe un único mecanismo de extracción de autoridades activo: el método `extractAuthorities()` dentro de `SecurityConfig`. Si existe una clase separada `JwtAuthorityExtractor` con la misma responsabilidad, esta debe ser eliminada o migrada a `SecurityConfig` para evitar duplicación y confusión.
6. El sistema no debe tener dos mecanismos de extracción coexistiendo; uno debe ser el canónico y el otro eliminado.

**Compatibilidad con permisos explícitos**

7. Si el JWT contiene el claim `permissions: ["CANDIDATE_READ", ...]`, el sistema los registra directamente como autoridades (comportamiento existente).
8. Si el JWT contiene los claims `authorities` o `roles` (array), el sistema los registra directamente como autoridades (comportamiento existente).
9. Ambos mecanismos (mapeo por `role` y permisos explícitos por `permissions`) pueden coexistir sin conflicto.

**Seguridad**

10. El mapeo de roles es insensible a mayúsculas (`RECRUITER`, `recruiter`, `Recruiter` son equivalentes).
11. Si el claim `role` contiene un valor no reconocido (ej: `"VIEWER"`), el sistema no concede autoridades adicionales por mapeo y registra un warning en el log. El acceso queda determinado únicamente por los permisos explícitos del JWT.
12. La validación de firma y expiración del JWT no se ve afectada por este cambio.

**Testabilidad**

13. Si se requiere testear el mapeo de roles unitariamente, el método `extractAuthorities()` debe extraerse a una clase separada (ej: `JwtAuthorityExtractor`) con visibilidad pública, dejando `SecurityConfig` como orquestador.

**Archivo afectado:** `infrastructure/config/SecurityConfig.java` — método `extractAuthorities(Jwt jwt)`

> **Relación con otras HUs:** Resuelve la deuda técnica identificada en HU-47. Complementa HU-61 (protección de rutas por rol en el frontend) cerrando el ciclo de autorización extremo a extremo: frontend valida rol → backend valida permisos granulares.

---

---

## Deuda Técnica — ats-user

> Generado desde auditoría técnica: 2026-06-10
> Microservicio: `ats-user` · Spring Boot 4.0.2 / Java 21 / Hexagonal Architecture

---

## 🔴 HU-67 — Externalizar JWT secret a variable de entorno

**Como** equipo de desarrollo,
**quiero** que el JWT secret no esté hardcodeado en `application.yml`,
**para** evitar exposición de credenciales en el repositorio y cumplir con buenas prácticas de seguridad.

### Criterios de aceptación

1. El JWT secret se lee desde variable de entorno `JWT_SECRET` (o Spring property `${JWT_SECRET}`).
2. `application.yml` no contiene ningún valor de secret en texto plano.
3. El servicio arranca correctamente cuando la variable está definida y falla con mensaje claro cuando no lo está.
4. El secret no aparece en ningún log.

**Archivos afectados:** `application.yml` línea 22
**Prioridad:** 🔴 Crítico

---

## 🔴 HU-68 — Externalizar credenciales de base de datos a variables de entorno

**Como** equipo de infraestructura,
**quiero** que las credenciales de PostgreSQL no estén hardcodeadas en el código fuente,
**para** poder rotar contraseñas sin tocar el repositorio y evitar filtraciones.

### Criterios de aceptación

1. `spring.datasource.username` y `spring.datasource.password` se leen desde variables de entorno (`DB_USER`, `DB_PASSWORD`).
2. `application.yml` no contiene credenciales en texto plano.
3. La app falla al arrancar con mensaje descriptivo si las variables no están definidas.
4. El `docker-compose.yml` pasa las variables correspondientes al contenedor.

**Archivos afectados:** `application.yml` líneas 5–7
**Prioridad:** 🔴 Crítico

---

## 🔴 HU-69 — Refactorizar AuthController para respetar arquitectura hexagonal

**Como** equipo técnico,
**quiero** que `AuthController` no inyecte `UserJpaRepository` directamente,
**para** respetar la arquitectura hexagonal y que toda la lógica pase por puertos y casos de uso.

### Criterios de aceptación

1. `AuthController` solo inyecta puertos de entrada (input ports / use cases), sin ninguna referencia a `UserJpaRepository`.
2. Existe un `AuthUseCase` (o equivalente) que encapsula la lógica de login/refresh.
3. Los tests existentes de `AuthController` siguen pasando.
4. No hay imports de paquete `infrastructure` dentro de `AuthController`.

**Archivos afectados:** `AuthController.java` líneas 40, 71–101
**Prioridad:** 🔴 Crítico

---

## 🔴 HU-70 — Agregar .gitignore al proyecto

**Como** desarrollador,
**quiero** que el proyecto tenga un `.gitignore` configurado correctamente,
**para** que artefactos de build (`build/`, `.gradle/`, `bin/`, `*.class`) no sean versionados en Git.

### Criterios de aceptación

1. Existe un `.gitignore` en la raíz del proyecto con exclusiones para `build/`, `.gradle/`, `bin/`, `*.class`, `*.jar`, archivos `.env`.
2. Los artefactos ya versionados se eliminan del índice de Git (`git rm --cached`).
3. El pipeline de CI no falla por archivos ignorados.

**Archivos afectados:** raíz del proyecto
**Prioridad:** 🔴 Crítico

---

## 🟠 HU-71 — Agregar @Transactional a todos los servicios de dominio

**Como** desarrollador,
**quiero** que todos los servicios tengan la anotación `@Transactional` correctamente configurada,
**para** garantizar rollback ante errores y evitar `LazyInitializationException`.

### Criterios de aceptación

1. `UserService`, `RoleService`, `MenuService`, `ModuleService` y `PermissionService` tienen `@Transactional` a nivel de clase o método según corresponda.
2. Operaciones de escritura tienen `@Transactional`; lecturas tienen `@Transactional(readOnly = true)`.
3. Se agrega al menos un test que valide rollback ante excepción en operación de escritura.

**Archivos afectados:** `UserService.java`, `RoleService.java`, `MenuService.java`, `ModuleService.java`, `PermissionService.java`
**Prioridad:** 🟠 Alta

---

## 🟠 HU-72 — Corregir typo ModuleUserCase → ModuleUseCase

**Como** desarrollador,
**quiero** que la interfaz `ModuleUserCase` sea renombrada a `ModuleUseCase`,
**para** mantener consistencia de nomenclatura en todos los puertos del sistema.

### Criterios de aceptación

1. La interfaz se llama `ModuleUseCase` en todos los archivos que la referencian.
2. `ModuleController` y `ModuleService` usan el nombre corregido.
3. El proyecto compila sin errores y todos los tests pasan.
4. No quedan referencias al nombre anterior en el codebase.

**Archivos afectados:** `ModuleUserCase.java`, `ModuleController.java`, `ModuleService.java`
**Prioridad:** 🟠 Alta

---

## 🟠 HU-73 — Unificar mapeo de entidades con MapStruct en adapters

**Como** desarrollador,
**quiero** que `PermissionRepositoryAdapter`, `MenuRepositoryAdapter` y `ModuleRepositoryAdapter` usen MapStruct en lugar de mapeo manual,
**para** reducir duplicación y mantener consistencia con `UserMapper` y `RoleMapper`.

### Criterios de aceptación

1. Existen interfaces `PermissionMapper`, `MenuMapper` y `ModuleMapper` anotadas con `@Mapper(componentModel = "spring")`.
2. Los adapters correspondientes inyectan sus mappers y eliminan los métodos `toDomain()` manuales.
3. Los tests de adapters existentes siguen pasando con la nueva implementación.

**Archivos afectados:** `PermissionRepositoryAdapter.java`, `MenuRepositoryAdapter.java`, `ModuleRepositoryAdapter.java`
**Prioridad:** 🟠 Alta

---

## 🟠 HU-74 — Unificar estrategia de autorización en SecurityConfig

**Como** equipo de seguridad,
**quiero** que todos los endpoints usen la misma estrategia de autorización (roles vs. authorities granulares),
**para** evitar inconsistencias y simplificar el razonamiento sobre permisos.

### Criterios de aceptación

1. Se define una estrategia única: authorities granulares (`USER_READ`, `USER_CREATE`, etc.) para todos los recursos.
2. `/api/users/**` abandona `hasRole("ADMIN")` y adopta authorities específicas.
3. Existe documentación inline en `SecurityConfig` que explica la convención elegida.
4. Los tests de seguridad existentes se actualizan para reflejar el nuevo esquema.

**Archivos afectados:** `SecurityConfig.java` línea 56
**Prioridad:** 🟠 Alta

---

## 🟠 HU-75 — Agregar tests funcionales a controladores Menu, Module, Role y Permission

**Como** equipo de calidad,
**quiero** que los controladores Menu, Module, Role y Permission tengan tests funcionales completos,
**para** garantizar que cada endpoint responde con el status code y body correcto.

### Criterios de aceptación

1. Existe al menos un test por cada operación CRUD (GET, POST, PUT, DELETE) en `MenuControllerTest`, `ModuleControllerTest`, `RoleControllerTest` y `PermissionControllerTest`.
2. Los tests usan `@WebMvcTest` con `@MockitoBean` para aislar la capa web.
3. Cobertura de rama de happy path y al menos un caso de error (404, 400) por controlador.

**Archivos afectados:** `src/test/.../controller/`
**Prioridad:** 🟠 Alta

---

## 🟠 HU-76 — Agregar tests de adapters para User, Menu, Module y Permission

**Como** equipo de calidad,
**quiero** que los adapters de repositorio tengan tests unitarios,
**para** validar que el mapeo entre entidades JPA y objetos de dominio es correcto.

### Criterios de aceptación

1. Existen `UserRepositoryAdapterTest`, `MenuRepositoryAdapterTest`, `ModuleRepositoryAdapterTest` y `PermissionRepositoryAdapterTest`.
2. Cada test valida al menos: guardado, búsqueda por ID y comportamiento ante entidad no encontrada.
3. Los tests siguen el patrón de `RoleRepositoryAdapterTest` existente.

**Archivos afectados:** `src/test/.../adapter/`
**Prioridad:** 🟠 Alta

---

## 🟡 HU-77 — Cambiar inyección de @Value a constructor injection en AuthController

**Como** desarrollador,
**quiero** que `AuthController` use constructor injection en lugar de `@Value` en campos,
**para** facilitar la testeabilidad y seguir las convenciones del proyecto.

### Criterios de aceptación

1. Los campos anotados con `@Value` en `AuthController` se mueven al constructor.
2. La clase sigue siendo un `@RestController` válido y arranca sin errores.
3. Los tests existentes pasan sin modificación.

**Archivos afectados:** `AuthController.java` líneas 42–43
**Prioridad:** 🟡 Media

---

## 🟡 HU-78 — Mejorar manejo de excepciones genéricas en GlobalExceptionHandler

**Como** desarrollador,
**quiero** que el handler genérico de excepciones loguee el stack trace y devuelva un identificador de error,
**para** poder correlacionar errores en producción sin exponer internals al cliente.

### Criterios de aceptación

1. El handler loguea la excepción completa con `log.error(...)` incluyendo stack trace.
2. La respuesta al cliente incluye un campo `errorId` (UUID) para correlación.
3. El mensaje al cliente sigue siendo genérico ("Unexpected error") pero el log contiene el detalle real.
4. Existe un test que verifica que el `errorId` está presente en la respuesta 500.

**Archivos afectados:** `GlobalExceptionHandler.java` líneas 167–172
**Prioridad:** 🟡 Media

---

## 🟡 HU-79 — Implementar logging de requests y responses

**Como** equipo de operaciones,
**quiero** que cada request HTTP quede registrado con método, URI, status y tiempo de respuesta,
**para** facilitar el diagnóstico de problemas en producción.

### Criterios de aceptación

1. Existe un `LoggingFilter` o interceptor que loguea método, URI, status code y duración en ms.
2. Los logs no incluyen body de requests con credenciales (ej. `/api/auth/login`).
3. El nivel de log es `INFO` para requests normales y `WARN` para 4xx/5xx.

**Archivos afectados:** nuevo filter/interceptor
**Prioridad:** 🟡 Media

---

## 🟡 HU-80 — Agregar rate limiting al endpoint de login

**Como** equipo de seguridad,
**quiero** que `/api/auth/login` tenga protección contra ataques de fuerza bruta,
**para** limitar intentos fallidos por IP o usuario.

### Criterios de aceptación

1. Se implementa rate limiting con Bucket4j o Spring's `RateLimiter` (máximo 5 intentos por minuto por IP).
2. Superar el límite devuelve `429 Too Many Requests` con header `Retry-After`.
3. El límite es configurable via properties (`auth.rate-limit.requests-per-minute`).

**Archivos afectados:** nuevo filter o configuración de seguridad
**Prioridad:** 🟡 Media

---

## 🟡 HU-81 — Reemplazar ddl-auto: update por migraciones con Flyway o Liquibase

**Como** equipo de infraestructura,
**quiero** que el esquema de BD se gestione con herramienta de migraciones,
**para** evitar pérdida de datos y tener un historial versionado del schema.

### Criterios de aceptación

1. `ddl-auto` se cambia a `validate` (o `none`).
2. Existe al menos un script de migración inicial con el schema actual.
3. La app arranca y pasa migraciones en entorno local via Docker Compose.
4. El comentario `# OJO: ddl, no dll` es eliminado del `application.yml`.

**Archivos afectados:** `application.yml` línea 13
**Prioridad:** 🟡 Media

---

## 🟡 HU-82 — Configurar spring.sql.init.mode para ejecutar seeds automáticamente

**Como** desarrollador,
**quiero** que los scripts SQL de seed se ejecuten automáticamente al iniciar la aplicación en dev,
**para** no tener que poblar la BD manualmente después de cada reset.

### Criterios de aceptación

1. `spring.sql.init.mode=always` (o `embedded`) configurado en `application-dev.yml`.
2. Los scripts en `src/main/resources/` se ejecutan correctamente al arrancar.
3. En perfil `prod` los seeds no se ejecutan.

**Archivos afectados:** `application.yml`
**Prioridad:** 🟡 Media

---

## 🟡 HU-83 — Agregar caché para consultas de permisos y roles

**Como** desarrollador,
**quiero** que las consultas frecuentes de permisos y roles sean cacheadas,
**para** reducir la carga sobre la base de datos en cada request autenticado.

### Criterios de aceptación

1. `@EnableCaching` habilitado y al menos Redis o Caffeine configurado como proveedor.
2. Los métodos de consulta de roles y permisos tienen `@Cacheable`.
3. Operaciones de escritura invalidan el caché con `@CacheEvict`.
4. Existe un test que verifica que una segunda llamada no golpea la BD.

**Archivos afectados:** servicios de roles y permisos, `application.yml`
**Prioridad:** 🟡 Media

---

## 🟡 HU-84 — Corregir RoleMapper para incluir campos createdBy y updatedBy

**Como** desarrollador,
**quiero** que `RoleMapper` mapee correctamente `createdBy` y `updatedBy`,
**para** que la auditoría de roles sea completa en el dominio.

### Criterios de aceptación

1. `RoleMapper.toDomain()` incluye `createdBy` y `updatedBy` en el objeto de dominio resultante.
2. Los tests de `RoleMapper` validan estos campos.
3. No se rompe ningún test existente.

**Archivos afectados:** `RoleMapper.java` líneas 18–19
**Prioridad:** 🟡 Media

---

## 🟡 HU-85 — Corregir status code de DELETE en UserController a 204

**Como** consumidor de la API,
**quiero** que `DELETE /api/users/{id}` devuelva `204 No Content`,
**para** seguir las convenciones REST y mantener consistencia con el resto de los endpoints.

### Criterios de aceptación

1. El endpoint de delete retorna `ResponseEntity<Void>` con status `204`.
2. Existe un test que verifica el status code `204` en la respuesta.
3. El contrato de la Postman collection se actualiza si aplica.

**Archivos afectados:** `UserController.java` líneas 142–145
**Prioridad:** 🟡 Media

---

## 🟢 HU-86 — Corregir dependencia de test en build.gradle

**Como** desarrollador,
**quiero** que la dependencia de testing esté correctamente declarada como `spring-boot-starter-test`,
**para** que el build sea estable y no dependa de un artefacto inexistente.

### Criterios de aceptación

1. `build.gradle` usa `testImplementation 'org.springframework.boot:spring-boot-starter-test'`.
2. El build pasa sin warnings relacionados a esta dependencia.

**Archivos afectados:** `build.gradle` líneas 64–65
**Prioridad:** 🟢 Baja

---

## 🟢 HU-87 — Crear Dockerfile para ats-user

**Como** equipo de infraestructura,
**quiero** que `ats-user` tenga un `Dockerfile` multi-stage,
**para** poder construir y desplegar la aplicación en contenedores de forma estándar.

### Criterios de aceptación

1. Existe un `Dockerfile` multi-stage (build + runtime) en la raíz del proyecto.
2. La imagen resultante usa `eclipse-temurin:21-jre` como base runtime.
3. `docker build` y `docker run` funcionan correctamente en local.
4. El `docker-compose.yml` incluye el servicio `ats-user` con sus variables de entorno.

**Archivos afectados:** raíz del proyecto
**Prioridad:** 🟢 Baja

---

## 🟢 HU-88 — Configurar pipeline de CI/CD con GitHub Actions

**Como** equipo de desarrollo,
**quiero** que exista un pipeline de CI que compile, testee y construya la imagen Docker automáticamente,
**para** detectar regresiones en cada PR antes de mergear.

### Criterios de aceptación

1. Existe `.github/workflows/ci.yml` que ejecuta `./gradlew test` en cada push a `main` y en PRs.
2. El pipeline falla si algún test falla.
3. Opcionalmente: publica imagen a Docker Hub o GHCR en push a `main`.

**Archivos afectados:** `.github/workflows/`
**Prioridad:** 🟢 Baja

---

## 🟢 HU-89 — Crear perfiles de configuración por entorno

**Como** desarrollador,
**quiero** tener archivos `application-dev.yml` y `application-prod.yml` separados,
**para** tener configuraciones diferenciadas sin mezclar valores de cada entorno en un solo archivo.

### Criterios de aceptación

1. Existe `application-dev.yml` con configuración local (logs verbose, seeds activos, etc.).
2. Existe `application-prod.yml` con configuración segura (logs INFO, seeds desactivados, `ddl-auto: validate`).
3. El `application.yml` base solo contiene valores comunes.

**Archivos afectados:** `src/main/resources/`
**Prioridad:** 🟢 Baja

---

## 🟢 HU-90 — Externalizar CORS origins a configuración

**Como** desarrollador,
**quiero** que los CORS origins sean configurables via properties,
**para** poder ajustarlos por entorno sin modificar código.

### Criterios de aceptación

1. `CorsConfig` lee los origins desde `app.cors.allowed-origins` (lista en `application.yml`).
2. `application-dev.yml` incluye `localhost:3000`, `localhost:5173`.
3. `application-prod.yml` incluye el dominio de producción real.

**Archivos afectados:** `CorsConfig.java` líneas 17–24
**Prioridad:** 🟢 Baja

---

## 🟢 HU-91 — Completar Postman collection con todos los endpoints

**Como** desarrollador o QA,
**quiero** que la Postman collection cubra User, Menu, Module, Permission y Auth,
**para** poder probar manualmente todos los endpoints sin construir los requests desde cero.

### Criterios de aceptación

1. La collection incluye carpetas: Auth, Users, Roles, Menus, Modules, Permissions.
2. Cada carpeta tiene requests para GET (listado e individual), POST, PUT y DELETE.
3. Existe una variable `{{base_url}}` y `{{token}}` configuradas en el environment.

**Archivos afectados:** `postman/`
**Prioridad:** 🟢 Baja

---

## 🟢 HU-92 — Cascada de desactivación de menús al eliminar módulo

**Como** administrador,
**quiero** que al eliminar un módulo se desactiven automáticamente los menús asociados,
**para** evitar menús huérfanos sin módulo padre activo.

### Criterios de aceptación

1. `ModuleService.deleteModuleById` desactiva (o elimina en cascada) todos los menús del módulo.
2. Existe un test que verifica este comportamiento.
3. La operación está cubierta por `@Transactional` para garantizar atomicidad.

**Archivos afectados:** `ModuleService.java` líneas 77–83
**Prioridad:** 🟢 Baja

---

## 🟢 HU-93 — Configurar exposición de endpoints de Actuator

**Como** equipo de operaciones,
**quiero** que Actuator tenga configurados explícitamente los endpoints expuestos,
**para** no exponer información sensible por defecto en producción.

### Criterios de aceptación

1. `management.endpoints.web.exposure.include` configurado explícitamente (ej. `health,info`).
2. En producción, `/actuator/health` es público y el resto requiere autenticación o está deshabilitado.
3. El endpoint `/actuator/health` responde correctamente en local.

**Archivos afectados:** `application.yml`
**Prioridad:** 🟢 Baja

---

## 🟢 HU-94 — Eliminar HELP.md boilerplate de Spring Initializr

**Como** desarrollador,
**quiero** que el archivo `HELP.md` generado por Spring Initializr sea eliminado del repositorio,
**para** mantener el proyecto limpio y profesional.

### Criterios de aceptación

1. `HELP.md` no existe en el repositorio.
2. El `README.md` del proyecto tiene contenido relevante (descripción, instrucciones de setup, variables de entorno requeridas).

**Archivos afectados:** raíz del proyecto
**Prioridad:** 🟢 Baja

---
HU-95: Rediseño del formulario de creación de candidato como wizard de 3 pasos

Historia de usuario

Como recruiter de WorkSync
Quiero crear un candidato a través de un flujo guiado de 3 pasos (subir CV, datos personales, perfil profesional)
Para completar el registro de forma más rápida, ordenada y con menos errores que en el formulario actual de una sola página

Contexto / Problema actual

El formulario "Nuevo Candidato" muestra todos los campos en una sola vista larga (ficha personal, perfil profesional, estudios, habilidades técnicas y blandas, idiomas, y carga de CV). Esto genera:


Fatiga visual y sensación de tarea pesada antes de empezar.
El CV se sube al final, cuando en realidad debería ser el punto de partida (ya que WorkSync tiene parsing de CV para sugerir datos).
No hay indicación de progreso ni de cuánto falta.

Propuesta

Dividir el formulario en un wizard de 3 pasos:

Paso 1 — Subir CV
Paso 2 — Datos personales
Paso 3 — Perfil profesional (último cargo, años de experiencia, estudios, habilidades técnicas, habilidades blandas, idiomas)


Criterios de aceptación

Escenario 1: Navegación general del wizard


Dado que el recruiter accede a "Nuevo Candidato"
Cuando se carga la vista
Entonces se muestra un indicador de progreso (ej. "Paso 1 de 3") y solo los campos del paso actual son visibles.


Escenario 2: Paso 1 - Subida de CV


Dado que el recruiter está en el paso 1
Cuando selecciona un archivo PDF y lo sube
Entonces el sistema ejecuta el parsing automático y muestra un estado de carga ("Analizando CV...")
Y al finalizar, avanza habilitando el botón "Siguiente".
Dado que el recruiter no tiene el CV a mano
Cuando intenta avanzar sin subir archivo
Entonces el sistema permite continuar igualmente (CV opcional), mostrando un aviso de que podrá completar los datos manualmente.


Escenario 3: Paso 2 - Datos personales (prellenado desde CV)


Dado que el CV fue parseado exitosamente en el paso 1
Cuando el recruiter llega al paso 2
Entonces los campos Nombre, Apellido, Email, Documento y Teléfono aparecen prellenados con los datos sugeridos por el parser, editables y claramente marcados como "sugerido por CV".
Dado que el recruiter modifica algún campo prellenado
Cuando guarda o avanza
Entonces el valor editado manualmente prevalece sobre el sugerido.
Dado que faltan campos obligatorios (Nombre, Apellido, Email)
Cuando el recruiter intenta pasar al paso 3
Entonces el sistema bloquea el avance y resalta los campos faltantes con mensaje de error.


Escenario 4: Paso 3 - Perfil profesional


Dado que el recruiter está en el paso 3
Cuando la vista se carga
Entonces se muestran, prellenados si el parser los detectó: último cargo, años de experiencia, nivel de estudios, habilidades técnicas, habilidades blandas e idiomas.
Dado que el recruiter completa o corrige estos campos
Cuando presiona "Crear candidato"
Entonces el sistema valida los campos obligatorios y, si todo es correcto, crea el candidato y muestra confirmación de éxito.


Escenario 5: Navegación hacia atrás


Dado que el recruiter está en el paso 2 o 3
Cuando presiona "Atrás"
Entonces vuelve al paso anterior sin perder los datos ya ingresados en el paso actual.


Escenario 6: Cancelar flujo


Dado que el recruiter está en cualquier paso del wizard
Cuando presiona "Cancelar"
Entonces se muestra una confirmación ("¿Descartar los datos ingresados?") antes de salir del flujo, para evitar pérdidas accidentales.


Escenario 7: Persistencia entre pasos


Dado que el recruiter avanza y retrocede entre pasos
Cuando vuelve a un paso ya visitado
Entonces los datos ingresados previamente en ese paso se mantienen sin necesidad de volver a escribirlos.


Notas de UX / Diseño


Mantener el estilo visual actual (blanco/gradiente azul-morado, fuente Inter).
El indicador de progreso puede ser un stepper horizontal simple (1-2-3) con el paso activo resaltado en el morado de marca.
Considerar un botón "Guardar como borrador" en el futuro (fuera de alcance de esta HU) para candidatos que quedan a medio completar.


Fuera de alcance


Cambios en la lógica de parsing del CV en sí (ya existente).
Guardado de borradores parciales en backend (se documentará en una HU futura si se requiere).
--

HU-96: Edición de candidato con formato wizard (sin paso de CV)

Historia de usuario

Como recruiter de WorkSync
Quiero editar la información de un candidato existente a través de un wizard de 2 pasos (datos personales y perfil profesional), sin pasar por el paso de subida de CV
Para actualizar los datos del candidato de forma rápida y consistente con el flujo de creación, sin repetir un paso que no aplica en edición

Contexto

La HU-95 definió el wizard de creación de candidato en 3 pasos (CV → datos personales → perfil profesional). Para la edición, el CV ya fue cargado y parseado previamente (o el recruiter decidió no subirlo), por lo que no tiene sentido mostrar ese paso de nuevo. El wizard de edición debe reutilizar el mismo diseño visual (stepper, estilos, validaciones) pero comenzando directamente en "Datos personales".

Propuesta

Wizard de edición con 2 pasos:


Paso 1 — Datos personales (Nombre, Apellido, Email, Documento, Código de país, Teléfono)
Paso 2 — Perfil profesional (último cargo, años de experiencia, estudios, habilidades técnicas, habilidades blandas, idiomas)


Criterios de aceptación

Escenario 1: Acceso al wizard de edición


Dado que el recruiter selecciona "Editar" sobre un candidato existente
Cuando se abre la vista de edición
Entonces se muestra el wizard directamente en el paso 1 ("Datos personales"), con el indicador de progreso mostrando "Paso 1 de 2" y sin ninguna referencia al paso de CV.


Escenario 2: Datos precargados


Dado que el candidato ya tiene datos guardados
Cuando se carga el paso 1
Entonces todos los campos (Nombre, Apellido, Email, Documento, Código de país, Teléfono) aparecen prellenados con los valores actuales del candidato, sin marca de "sugerido por CV" (a diferencia de creación).


Escenario 3: Edición y validación en paso 1


Dado que el recruiter modifica uno o más campos del paso 1
Cuando intenta avanzar al paso 2
Entonces el sistema valida los campos obligatorios (Nombre, Apellido, Email) y bloquea el avance con mensaje de error si falta alguno o el formato es inválido (ej. email mal escrito).


Escenario 4: Paso 2 - Perfil profesional precargado


Dado que el recruiter avanza al paso 2
Cuando se carga la vista
Entonces los campos último cargo, años de experiencia, nivel de estudios, habilidades técnicas, habilidades blandas e idiomas aparecen con los valores actuales guardados del candidato.


Escenario 5: Guardar cambios


Dado que el recruiter completa la edición en el paso 2
Cuando presiona "Guardar cambios"
Entonces el sistema valida los campos obligatorios y, si todo es correcto, actualiza el registro del candidato y muestra una confirmación de éxito ("Candidato actualizado").


Escenario 6: Navegación hacia atrás


Dado que el recruiter está en el paso 2
Cuando presiona "Atrás"
Entonces vuelve al paso 1 sin perder los cambios ya realizados en el paso 2.


Escenario 7: Cancelar edición


Dado que el recruiter está en cualquier paso del wizard de edición
Cuando presiona "Cancelar"
Entonces el sistema muestra una confirmación ("¿Descartar los cambios realizados?") antes de salir, si es que hubo modificaciones sin guardar. Si no hubo cambios, sale directamente sin mostrar confirmación.


Escenario 8: Sin acceso al paso de CV desde edición


Dado que el recruiter está en el wizard de edición
Cuando navega entre los pasos disponibles
Entonces en ningún momento se muestra el paso de "Subir CV"; si el recruiter necesita reemplazar el CV, debe hacerlo desde una acción separada (ej. botón "Reemplazar CV" en la ficha del candidato, fuera de alcance de esta HU).


Notas de UX / Diseño


Reutilizar el mismo stepper visual de la HU-95, pero con 2 nodos en lugar de 3.
Mantener consistencia de estilos (blanco/gradiente morado, fuente Inter) y mismos componentes de validación.
El botón final debe decir "Guardar cambios" en vez de "Crear candidato".


Fuera de alcance


Reemplazo o re-subida del CV desde este flujo (se definirá en una HU separada si se requiere).
Historial de cambios / auditoría de ediciones (posible HU futura).
## Tabla de cambios respecto a la versión anterior

| HU | Cambio aplicado |
|---|---|
| HU-26 a HU-58 | Sin cambios respecto a la versión anterior |
| **HU-59** | **NUEVA** — Parseo de CV con IA antes de crear la ficha (Paso 1 del flujo) |
| **HU-60** | **NUEVA** — Trazabilidad del parseo al guardar la ficha del candidato (Paso 2 del flujo) |
| **HU-61** | **NUEVA** — Protección de rutas por rol en el frontend (`RequireRole`, limpieza de rutas duplicadas) |
| **HU-62** | **NUEVA** — Mapeo de rol `RECRUITER` a permisos granulares en `ats-candidate` (`SecurityConfig`) |
| **HU-67** | **NUEVA** 🔴 — Externalizar JWT secret a variable de entorno (`ats-user`) |
| **HU-68** | **NUEVA** 🔴 — Externalizar credenciales de base de datos a variables de entorno (`ats-user`) |
| **HU-69** | **NUEVA** 🔴 — Refactorizar `AuthController` para respetar arquitectura hexagonal (`ats-user`) |
| **HU-70** | **NUEVA** 🔴 — Agregar `.gitignore` al proyecto (`ats-user`) |
| **HU-71** | **NUEVA** 🟠 — Agregar `@Transactional` a todos los servicios de dominio (`ats-user`) |
| **HU-72** | **NUEVA** 🟠 — Corregir typo `ModuleUserCase` → `ModuleUseCase` (`ats-user`) |
| **HU-73** | **NUEVA** 🟠 — Unificar mapeo de entidades con MapStruct en adapters (`ats-user`) |
| **HU-74** | **NUEVA** 🟠 — Unificar estrategia de autorización en `SecurityConfig` (`ats-user`) |
| **HU-75** | **NUEVA** 🟠 — Agregar tests funcionales a controladores Menu, Module, Role y Permission (`ats-user`) |
| **HU-76** | **NUEVA** 🟠 — Agregar tests de adapters para User, Menu, Module y Permission (`ats-user`) |
| **HU-77** | **NUEVA** 🟡 — Cambiar inyección `@Value` a constructor injection en `AuthController` (`ats-user`) |
| **HU-78** | **NUEVA** 🟡 — Mejorar manejo de excepciones genéricas en `GlobalExceptionHandler` (`ats-user`) |
| **HU-79** | **NUEVA** 🟡 — Implementar logging de requests y responses (`ats-user`) |
| **HU-80** | **NUEVA** 🟡 — Agregar rate limiting al endpoint de login (`ats-user`) |
| **HU-81** | **NUEVA** 🟡 — Reemplazar `ddl-auto: update` por migraciones con Flyway o Liquibase (`ats-user`) |
| **HU-82** | **NUEVA** 🟡 — Configurar `spring.sql.init.mode` para ejecutar seeds automáticamente (`ats-user`) |
| **HU-83** | **NUEVA** 🟡 — Agregar caché para consultas de permisos y roles (`ats-user`) |
| **HU-84** | **NUEVA** 🟡 — Corregir `RoleMapper` para incluir campos `createdBy` y `updatedBy` (`ats-user`) |
| **HU-85** | **NUEVA** 🟡 — Corregir status code de DELETE en `UserController` a 204 (`ats-user`) |
| **HU-86** | **NUEVA** 🟢 — Corregir dependencia de test en `build.gradle` (`ats-user`) |
| **HU-87** | **NUEVA** 🟢 — Crear `Dockerfile` para `ats-user` |
| **HU-88** | **NUEVA** 🟢 — Configurar pipeline de CI/CD con GitHub Actions (`ats-user`) |
| **HU-89** | **NUEVA** 🟢 — Crear perfiles de configuración por entorno (`ats-user`) |
| **HU-90** | **NUEVA** 🟢 — Externalizar CORS origins a configuración (`ats-user`) |
| **HU-91** | **NUEVA** 🟢 — Completar Postman collection con todos los endpoints (`ats-user`) |
| **HU-92** | **NUEVA** 🟢 — Cascada de desactivación de menús al eliminar módulo (`ats-user`) |
| **HU-93** | **NUEVA** 🟢 — Configurar exposición de endpoints de Actuator (`ats-user`) |
| **HU-94** | **NUEVA** 🟢 — Eliminar `HELP.md` boilerplate de Spring Initializr (`ats-user`) |
