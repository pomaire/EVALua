# Gobierno de Datos — EvalUA

## Diccionario de Métodos y Parámetros

> **Versión**: 1.0  
> **Última actualización**: 2026-03-05  
> **Alcance**: Este documento constituye la referencia autoritativa para todos los contratos de datos del sistema EvalUA — Sistema de Evaluación Curricular y Rúbricas Versionadas. Toda modificación a endpoints, entidades de dominio, servicios de aplicación, estrategias de cálculo o estado del store DEBE reflejarse aquí.

---

## Tabla de Contenidos

1. [Diccionario de Endpoints API](#1-diccionario-de-endpoints-api)
2. [Diccionario de Métodos de Dominio](#2-diccionario-de-métodos-de-dominio)
3. [Diccionario de Servicios de Aplicación](#3-diccionario-de-servicios-de-aplicación)
4. [Diccionario de Estrategias](#4-diccionario-de-estrategias)
5. [Diccionario de Estado del Store](#5-diccionario-de-estado-del-store)
6. [Clasificación de Datos](#6-clasificación-de-datos)
7. [Convención de Clave Compuesta](#7-convención-de-clave-compuesta)

---

## 1. Diccionario de Endpoints API

### 1.1 POST /api/seed

| Campo | Valor |
|-------|-------|
| Endpoint | `/api/seed` |
| Método | `POST` |
| Descripción | Ejecuta el pipeline ETL completo: lee la rúbrica HTML fuente, elimina todos los datos existentes en orden inverso de dependencia, y carga datos de demostración (carreras, mallas, programas, cursos, secciones, rúbrica con ítems y descriptores, y 7 evaluaciones diversas) |
| Content-Type | `application/json` |

#### Parámetros de Query

No aplica.

#### Parámetros de Body

No aplica (no requiere body).

#### Respuesta Exitosa (200)

| Campo | Tipo | Descripción |
|-------|------|-------------|
| `message` | `string` | Mensaje de confirmación: `"Base de datos poblada exitosamente via ETL desde HTML"` |
| `data.carreras` | `{ count: number, ids: string[] }` | Cantidad y IDs de carreras creadas |
| `data.mallas` | `{ count: number, ids: string[] }` | Cantidad y IDs de mallas curriculares creadas |
| `data.programas` | `{ count: number, ids: string[] }` | Cantidad y IDs de programas de asignatura creados |
| `data.cursos` | `{ count: number, ids: string[] }` | Cantidad y IDs de cursos creados |
| `data.secciones` | `{ count: number, ids: string[] }` | Cantidad y IDs de secciones creadas |
| `data.rubricas` | `{ count: number, ids: string[], itemsCount: number, descriptorsCount: number }` | Cantidad, IDs, conteo de ítems y descriptores de la rúbrica creada |
| `data.evaluaciones` | `{ count: number }` | Cantidad de evaluaciones de demostración creadas |
| `data.etl.source` | `string` | Ruta del archivo HTML fuente |
| `data.etl.extracted` | `{ items: number, descriptors: number, carreras: number, metadataFields: number }` | Resumen de datos extraídos del HTML |

#### Códigos de Error

| Código | Condición | Mensaje |
|--------|-----------|---------|
| 500 | Error durante el pipeline ETL (archivo HTML no encontrado, error de parseo, error de base de datos) | `"Error poblando base de datos"` + detalles |

#### Reglas de Negocio

- La operación es **destructiva**: elimina TODOS los registros existentes antes de insertar nuevos, en orden inverso de dependencia (puntajes → evaluaciones → descriptores → ítems → rúbricas → secciones → cursos → programas → mallas → carreras).
- La fuente de datos es un archivo HTML de rúbrica procesado por `parseRubricaHtmlFile()`.
- Se crean exactamente 7 evaluaciones de demostración con diversidad de estados (APROBADO, RECHAZADO, EN_PROGRESO) y reglas aplicadas (PONDERACION_NORMAL, GATEKEEPER, CASCADA).
- Los puntajes con nota 0 en evaluaciones EN_PROGRESO no se persisten como registros de PuntajeItem.
- La nota final de evaluaciones EN_PROGRESO se almacena como `null`; las demás se calculan con suma ponderada.

---

### 1.2 GET /api/carreras

| Campo | Valor |
|-------|-------|
| Endpoint | `/api/carreras` |
| Método | `GET` |
| Descripción | Lista todas las carreras ordenadas por fecha de creación descendente, incluyendo conteo de mallas y evaluaciones asociadas |
| Content-Type | `application/json` |

#### Parámetros de Query

No aplica.

#### Parámetros de Body

No aplica.

#### Respuesta Exitosa (200)

Retorna un arreglo de objetos `Carrera`:

| Campo | Tipo | Descripción |
|-------|------|-------------|
| `id` | `string (UUID)` | Identificador único de la carrera |
| `codigo` | `string` | Código único de la carrera (ICI, IEI, ANONIMO) |
| `nombre` | `string` | Nombre completo de la carrera |
| `descripcion` | `string \| null` | Descripción breve del enfoque de la carrera |
| `perfilEgreso` | `string` | Arreglo JSON de strings serializado como texto con los perfiles de egreso |
| `createdAt` | `string (ISO 8601)` | Fecha de creación |
| `updatedAt` | `string (ISO 8601)` | Fecha de última actualización |
| `_count.mallas` | `number` | Cantidad de mallas curriculares asociadas |
| `_count.evaluaciones` | `number` | Cantidad de evaluaciones asociadas |

#### Códigos de Error

| Código | Condición | Mensaje |
|--------|-----------|---------|
| 500 | Error interno del servidor | `"Error al obtener carreras"` |

#### Reglas de Negocio

- El ordenamiento por defecto es `createdAt` descendente.
- El campo `perfilEgreso` se almacena como string JSON; el consumidor debe parsearlo si necesita el arreglo.

---

### 1.3 POST /api/carreras

| Campo | Valor |
|-------|-------|
| Endpoint | `/api/carreras` |
| Método | `POST` |
| Descripción | Crea una nueva carrera con código único, nombre y perfil de egreso |
| Content-Type | `application/json` |

#### Parámetros de Query

No aplica.

#### Parámetros de Body

| Nombre | Tipo | Requerido | Default | Restricciones | Descripción |
|--------|------|-----------|---------|---------------|-------------|
| `codigo` | `string` | **Sí** | — | Valores permitidos: `ICI`, `IEI`, `ANONIMO`. Debe ser único. | Código identificador de la carrera |
| `nombre` | `string` | **Sí** | — | No vacío | Nombre completo de la carrera |
| `descripcion` | `string` | No | `null` | — | Descripción breve del enfoque |
| `perfilEgreso` | `string[]` o `string` | **Sí** | — | Si es `string[]`, se serializa a JSON | Arreglo de perfiles de egreso |

#### Respuesta Exitosa (201)

| Campo | Tipo | Descripción |
|-------|------|-------------|
| `id` | `string (UUID)` | Identificador único generado |
| `codigo` | `string` | Código de la carrera |
| `nombre` | `string` | Nombre de la carrera |
| `descripcion` | `string \| null` | Descripción proporcionada |
| `perfilEgreso` | `string` | Perfil de egreso serializado como JSON |
| `createdAt` | `string (ISO 8601)` | Fecha de creación |
| `updatedAt` | `string (ISO 8601)` | Fecha de actualización |

#### Códigos de Error

| Código | Condición | Mensaje |
|--------|-----------|---------|
| 400 | Faltan campos requeridos (`codigo`, `nombre` o `perfilEgreso`) | `"codigo, nombre y perfilEgreso son requeridos"` |
| 409 | Ya existe una carrera con el mismo `codigo` | `"Ya existe una carrera con código \"{codigo}\""` |
| 500 | Error interno del servidor | `"Error al crear carrera"` |

#### Reglas de Negocio

- El `codigo` es único a nivel de base de datos (constraint `@unique`).
- Si `perfilEgreso` es un arreglo de strings, se serializa automáticamente a JSON string.
- Si `perfilEgreso` ya es un string, se almacena directamente.

---

### 1.4 GET /api/carreras/[id]

| Campo | Valor |
|-------|-------|
| Endpoint | `/api/carreras/[id]` |
| Método | `GET` |
| Descripción | Obtiene una carrera específica por su ID, incluyendo mallas curriculares con programas de asignatura y evaluaciones asociadas |
| Content-Type | `application/json` |

#### Parámetros de Query

No aplica.

#### Parámetros de Body

No aplica.

#### Parámetros de Path

| Nombre | Tipo | Requerido | Descripción |
|--------|------|-----------|-------------|
| `id` | `string (UUID)` | **Sí** | Identificador único de la carrera |

#### Respuesta Exitosa (200)

| Campo | Tipo | Descripción |
|-------|------|-------------|
| `id` | `string` | Identificador único |
| `codigo` | `string` | Código de la carrera |
| `nombre` | `string` | Nombre de la carrera |
| `descripcion` | `string \| null` | Descripción |
| `perfilEgreso` | `string` | Perfil de egreso (JSON serializado) |
| `createdAt` | `string` | Fecha de creación |
| `updatedAt` | `string` | Fecha de actualización |
| `mallas` | `MallaCurricular[]` | Mallas curriculares asociadas (incluye `programasAsignatura`) |
| `evaluaciones` | `EvaluacionHistorica[]` | Evaluaciones asociadas |

#### Códigos de Error

| Código | Condición | Mensaje |
|--------|-----------|---------|
| 404 | Carrera no encontrada | `"Carrera no encontrada"` |
| 500 | Error interno del servidor | `"Error al obtener carrera"` |

---

### 1.5 PUT /api/carreras/[id]

| Campo | Valor |
|-------|-------|
| Endpoint | `/api/carreras/[id]` |
| Método | `PUT` |
| Descripción | Actualiza los campos de una carrera existente. Solo los campos proporcionados serán modificados (actualización parcial) |
| Content-Type | `application/json` |

#### Parámetros de Query

No aplica.

#### Parámetros de Path

| Nombre | Tipo | Requerido | Descripción |
|--------|------|-----------|-------------|
| `id` | `string (UUID)` | **Sí** | Identificador único de la carrera |

#### Parámetros de Body

| Nombre | Tipo | Requerido | Default | Restricciones | Descripción |
|--------|------|-----------|---------|---------------|-------------|
| `codigo` | `string` | No | Sin cambio | Debe ser único si se cambia | Nuevo código de la carrera |
| `nombre` | `string` | No | Sin cambio | No vacío si se proporciona | Nuevo nombre |
| `descripcion` | `string` | No | Sin cambio | — | Nueva descripción |
| `perfilEgreso` | `string[]` o `string` | No | Sin cambio | Se serializa a JSON si es arreglo | Nuevo perfil de egreso |

#### Respuesta Exitosa (200)

Objeto `Carrera` actualizado con los mismos campos que la respuesta de creación.

#### Códigos de Error

| Código | Condición | Mensaje |
|--------|-----------|---------|
| 404 | Carrera no encontrada | `"Carrera no encontrada"` |
| 409 | El nuevo `codigo` ya existe en otra carrera | `"Ya existe una carrera con código \"{codigo}\""` |
| 500 | Error interno del servidor | `"Error al actualizar carrera"` |

#### Reglas de Negocio

- Solo los campos explícitamente proporcionados en el body se actualizan.
- Si se cambia `codigo`, se verifica unicidad contra otras carreras (excluyendo la actual).
- Si `perfilEgreso` es un arreglo, se serializa a JSON string antes de almacenar.

---

### 1.6 DELETE /api/carreras/[id]

| Campo | Valor |
|-------|-------|
| Endpoint | `/api/carreras/[id]` |
| Método | `DELETE` |
| Descripción | Elimina una carrera por su ID. La eliminación es en cascada según las relaciones definidas en el esquema Prisma |
| Content-Type | `application/json` |

#### Parámetros de Query

No aplica.

#### Parámetros de Path

| Nombre | Tipo | Requerido | Descripción |
|--------|------|-----------|-------------|
| `id` | `string (UUID)` | **Sí** | Identificador único de la carrera |

#### Parámetros de Body

No aplica.

#### Respuesta Exitosa (200)

| Campo | Tipo | Descripción |
|-------|------|-------------|
| `message` | `string` | `"Carrera eliminada correctamente"` |

#### Códigos de Error

| Código | Condición | Mensaje |
|--------|-----------|---------|
| 404 | Carrera no encontrada | `"Carrera no encontrada"` |
| 500 | Error interno del servidor (ej. violación de FK si hay datos dependientes sin cascade) | `"Error al eliminar carrera"` |

#### Reglas de Negocio

- Se verifica la existencia del registro antes de eliminar.
- La eliminación puede fallar si existen mallas o evaluaciones asociadas sin eliminación en cascada configurada.

---

### 1.7 GET /api/cursos

| Campo | Valor |
|-------|-------|
| Endpoint | `/api/cursos` |
| Método | `GET` |
| Descripción | Lista todos los cursos ordenados por fecha de creación descendente, con información del programa de asignatura, malla y carrera asociada. Permite filtrar por carrera |
| Content-Type | `application/json` |

#### Parámetros de Query

| Nombre | Tipo | Requerido | Default | Restricciones | Descripción |
|--------|------|-----------|---------|---------------|-------------|
| `carreraId` | `string (UUID)` | No | — | Debe ser un UUID válido | Filtra cursos pertenecientes a la carrera especificada |

#### Parámetros de Body

No aplica.

#### Respuesta Exitosa (200)

Retorna un arreglo de objetos `Curso`:

| Campo | Tipo | Descripción |
|-------|------|-------------|
| `id` | `string` | Identificador único |
| `programaAsignaturaId` | `string` | ID del programa de asignatura asociado |
| `codigoCurso` | `string` | Código del curso (ej. `IND-412`) |
| `nombre` | `string` | Nombre del curso |
| `createdAt` | `string` | Fecha de creación |
| `updatedAt` | `string` | Fecha de actualización |
| `programaAsignatura` | `object` | Incluye `malla.carrera` anidada |
| `_count.secciones` | `number` | Cantidad de secciones |
| `_count.rubricas` | `number` | Cantidad de rúbricas |

#### Códigos de Error

| Código | Condición | Mensaje |
|--------|-----------|---------|
| 500 | Error interno del servidor | `"Error al obtener cursos"` |

---

### 1.8 POST /api/cursos

| Campo | Valor |
|-------|-------|
| Endpoint | `/api/cursos` |
| Método | `POST` |
| Descripción | Crea un nuevo curso asociado a un programa de asignatura existente |
| Content-Type | `application/json` |

#### Parámetros de Query

No aplica.

#### Parámetros de Body

| Nombre | Tipo | Requerido | Default | Restricciones | Descripción |
|--------|------|-----------|---------|---------------|-------------|
| `programaAsignaturaId` | `string (UUID)` | **Sí** | — | Debe existir en la tabla `programas_asignatura` | ID del programa de asignatura |
| `codigoCurso` | `string` | **Sí** | — | No vacío | Código del curso (ej. `IND-412`) |
| `nombre` | `string` | **Sí** | — | No vacío | Nombre del curso |

#### Respuesta Exitosa (201)

| Campo | Tipo | Descripción |
|-------|------|-------------|
| `id` | `string` | Identificador único generado |
| `programaAsignaturaId` | `string` | ID del programa de asignatura |
| `codigoCurso` | `string` | Código del curso |
| `nombre` | `string` | Nombre del curso |
| `createdAt` | `string` | Fecha de creación |
| `updatedAt` | `string` | Fecha de actualización |
| `programaAsignatura` | `object` | Incluye `malla.carrera` anidada |

#### Códigos de Error

| Código | Condición | Mensaje |
|--------|-----------|---------|
| 400 | Faltan campos requeridos | `"programaAsignaturaId, codigoCurso y nombre son requeridos"` |
| 404 | Programa de asignatura no encontrado | `"Programa de asignatura no encontrado"` |
| 500 | Error interno del servidor | `"Error al crear curso"` |

#### Reglas de Negocio

- El `programaAsignaturaId` debe existir; se verifica antes de la creación.
- La relación `programaAsignaturaId` es `@unique`, por lo que un programa de asignatura solo puede tener un curso asociado.

---

### 1.9 GET /api/cursos/[id]

| Campo | Valor |
|-------|-------|
| Endpoint | `/api/cursos/[id]` |
| Método | `GET` |
| Descripción | Obtiene un curso específico por su ID, incluyendo programa de asignatura con malla y carrera, secciones ordenadas por periodo descendente, y rúbricas ordenadas por versión descendente |
| Content-Type | `application/json` |

#### Parámetros de Query

No aplica.

#### Parámetros de Path

| Nombre | Tipo | Requerido | Descripción |
|--------|------|-----------|-------------|
| `id` | `string (UUID)` | **Sí** | Identificador único del curso |

#### Parámetros de Body

No aplica.

#### Respuesta Exitosa (200)

| Campo | Tipo | Descripción |
|-------|------|-------------|
| `id` | `string` | Identificador único |
| `programaAsignaturaId` | `string` | ID del programa de asignatura |
| `codigoCurso` | `string` | Código del curso |
| `nombre` | `string` | Nombre del curso |
| `createdAt` | `string` | Fecha de creación |
| `updatedAt` | `string` | Fecha de actualización |
| `programaAsignatura` | `object` | Incluye `malla.carrera` |
| `secciones` | `SeccionCurso[]` | Secciones ordenadas por `periodoAcademico` desc |
| `rubricas` | `RubricaVersionada[]` | Rúbricas ordenadas por `version` desc |

#### Códigos de Error

| Código | Condición | Mensaje |
|--------|-----------|---------|
| 404 | Curso no encontrado | `"Curso no encontrado"` |
| 500 | Error interno del servidor | `"Error al obtener curso"` |

---

### 1.10 GET /api/mallas

| Campo | Valor |
|-------|-------|
| Endpoint | `/api/mallas` |
| Método | `GET` |
| Descripción | Lista mallas curriculares ordenadas por año de versión descendente, con información de carrera y conteo de evaluaciones. Permite filtrar por carrera |
| Content-Type | `application/json` |

#### Parámetros de Query

| Nombre | Tipo | Requerido | Default | Restricciones | Descripción |
|--------|------|-----------|---------|---------------|-------------|
| `carreraId` | `string (UUID)` | No | — | Debe ser un UUID válido | Filtra mallas pertenecientes a la carrera especificada |

#### Parámetros de Body

No aplica.

#### Respuesta Exitosa (200)

Retorna un arreglo de objetos `MallaCurricular`:

| Campo | Tipo | Descripción |
|-------|------|-------------|
| `id` | `string` | Identificador único |
| `carreraId` | `string` | ID de la carrera asociada |
| `anioVersion` | `string` | Año de la versión de la malla (ej. `"2022"`) |
| `esVigente` | `boolean` | Indica si la malla está vigente |
| `createdAt` | `string` | Fecha de creación |
| `updatedAt` | `string` | Fecha de actualización |
| `carrera` | `{ id, codigo, nombre }` | Datos básicos de la carrera asociada |
| `_count.evaluaciones` | `number` | Cantidad de evaluaciones asociadas |

#### Códigos de Error

| Código | Condición | Mensaje |
|--------|-----------|---------|
| 500 | Error interno del servidor | `"Error al obtener mallas curriculares"` |

---

### 1.11 GET /api/secciones

| Campo | Valor |
|-------|-------|
| Endpoint | `/api/secciones` |
| Método | `GET` |
| Descripción | Lista secciones de curso ordenadas por periodo académico descendente y paralelo ascendente, con información del curso, programa, malla y carrera. Permite filtrar por curso y/o periodo |
| Content-Type | `application/json` |

#### Parámetros de Query

| Nombre | Tipo | Requerido | Default | Restricciones | Descripción |
|--------|------|-----------|---------|---------------|-------------|
| `cursoId` | `string (UUID)` | No | — | UUID válido | Filtra secciones del curso especificado |
| `periodoAcademico` | `string` | No | — | Formato: `YYYY-S` (ej. `"2026-1"`) | Filtra por periodo académico |

#### Parámetros de Body

No aplica.

#### Respuesta Exitosa (200)

Retorna un arreglo de objetos `SeccionCurso`:

| Campo | Tipo | Descripción |
|-------|------|-------------|
| `id` | `string` | Identificador único |
| `cursoId` | `string` | ID del curso asociado |
| `periodoAcademico` | `string` | Periodo académico (ej. `"2026-1"`) |
| `paralelo` | `string` | Número de paralelo (ej. `"1"`) |
| `createdAt` | `string` | Fecha de creación |
| `updatedAt` | `string` | Fecha de actualización |
| `curso` | `object` | Incluye `programaAsignatura.malla.carrera` |
| `_count.evaluaciones` | `number` | Cantidad de evaluaciones asociadas |

#### Códigos de Error

| Código | Condición | Mensaje |
|--------|-----------|---------|
| 500 | Error interno del servidor | `"Error al obtener secciones"` |

---

### 1.12 POST /api/secciones

| Campo | Valor |
|-------|-------|
| Endpoint | `/api/secciones` |
| Método | `POST` |
| Descripción | Crea una nueva sección de curso asociada a un curso existente |
| Content-Type | `application/json` |

#### Parámetros de Query

No aplica.

#### Parámetros de Body

| Nombre | Tipo | Requerido | Default | Restricciones | Descripción |
|--------|------|-----------|---------|---------------|-------------|
| `cursoId` | `string (UUID)` | **Sí** | — | Debe existir en la tabla `cursos` | ID del curso |
| `periodoAcademico` | `string` | **Sí** | — | Formato: `YYYY-S` | Periodo académico |
| `paralelo` | `string` | **Sí** | — | No vacío | Número de paralelo |

#### Respuesta Exitosa (201)

| Campo | Tipo | Descripción |
|-------|------|-------------|
| `id` | `string` | Identificador único generado |
| `cursoId` | `string` | ID del curso |
| `periodoAcademico` | `string` | Periodo académico |
| `paralelo` | `string` | Paralelo |
| `createdAt` | `string` | Fecha de creación |
| `updatedAt` | `string` | Fecha de actualización |
| `curso` | `object` | Datos del curso asociado |

#### Códigos de Error

| Código | Condición | Mensaje |
|--------|-----------|---------|
| 400 | Faltan campos requeridos | `"cursoId, periodoAcademico y paralelo son requeridos"` |
| 404 | Curso no encontrado | `"Curso no encontrado"` |
| 500 | Error interno del servidor | `"Error al crear sección"` |

#### Reglas de Negocio

- Se verifica que el `cursoId` exista antes de crear la sección.

---

### 1.13 GET /api/rubricas

| Campo | Valor |
|-------|-------|
| Endpoint | `/api/rubricas` |
| Método | `GET` |
| Descripción | Lista rúbricas versionadas ordenadas por versión descendente, con datos del curso y conteo de ítems y evaluaciones. Permite filtrar por curso y estado activo |
| Content-Type | `application/json` |

#### Parámetros de Query

| Nombre | Tipo | Requerido | Default | Restricciones | Descripción |
|--------|------|-----------|---------|---------------|-------------|
| `cursoId` | `string (UUID)` | No | — | UUID válido | Filtra rúbricas del curso especificado |
| `esActiva` | `string` | No | — | Valores: `"true"` o `"false"` | Filtra por estado activo de la rúbrica |

#### Parámetros de Body

No aplica.

#### Respuesta Exitosa (200)

Retorna un arreglo de objetos `RubricaVersionada`:

| Campo | Tipo | Descripción |
|-------|------|-------------|
| `id` | `string` | Identificador único |
| `cursoId` | `string` | ID del curso |
| `titulo` | `string` | Título de la rúbrica |
| `version` | `number` | Número de versión |
| `fechaInicioValidez` | `string` | Fecha de inicio de validez |
| `fechaFinValidez` | `string \| null` | Fecha de fin de validez |
| `esActiva` | `boolean` | Estado activo |
| `metadata` | `string \| null` | Metadata JSON de la rúbrica |
| `createdAt` | `string` | Fecha de creación |
| `updatedAt` | `string` | Fecha de actualización |
| `curso` | `{ id, codigoCurso, nombre }` | Datos básicos del curso |
| `_count.items` | `number` | Cantidad de ítems de criterio |
| `_count.evaluaciones` | `number` | Cantidad de evaluaciones |

#### Códigos de Error

| Código | Condición | Mensaje |
|--------|-----------|---------|
| 500 | Error interno del servidor | `"Error al obtener rúbricas"` |

---

### 1.14 POST /api/rubricas

| Campo | Valor |
|-------|-------|
| Endpoint | `/api/rubricas` |
| Método | `POST` |
| Descripción | Crea una nueva rúbrica versionada usando el flujo DDD (RubricaApplicationService.crearRubrica). Incluye ítems de criterio y descriptores de desempeño. La versión se autoincrementa si no se proporciona |
| Content-Type | `application/json` |

#### Parámetros de Query

No aplica.

#### Parámetros de Body

| Nombre | Tipo | Requerido | Default | Restricciones | Descripción |
|--------|------|-----------|---------|---------------|-------------|
| `cursoId` | `string (UUID)` | **Sí** | — | Debe existir en `cursos` | ID del curso |
| `titulo` | `string` | **Sí** | — | No vacío | Título de la rúbrica |
| `version` | `number` | No | Autoincremento | Entero positivo | Versión de la rúbrica |
| `items` | `object[]` | No | `[]` | Ver estructura abajo | Ítems de criterio con descriptores |
| `items[].nombre` | `string` | **Sí** | — | No vacío | Nombre del ítem |
| `items[].ponderacion` | `number` | **Sí** | — | Entre 0 y 1 | Ponderación del ítem |
| `items[].tipo` | `string` | No | `"ESTRUCTURAL"` | `"ESTRUCTURAL"` o `"COMPLEMENTARIO"` | Tipo del ítem |
| `items[].esExcluyente` | `boolean` | No | `false` | — | Si el ítem es excluyente (gatekeeper) |
| `items[].descripcion` | `string` | No | `null` | — | Nota contextual del ítem |
| `items[].minPalabras` | `number` | No | `null` | — | Mínimo de palabras |
| `items[].maxPalabras` | `number` | No | `null` | — | Máximo de palabras |
| `items[].orden` | `number` | No | Índice del arreglo | Entero ≥ 0 | Orden de presentación |
| `items[].descriptores` | `object[]` | No | `[]` | Ver estructura abajo | Descriptores de desempeño |
| `items[].descriptores[].notaNivel` | `number` | **Sí** | — | Entero entre 1 y 7 | Nivel de nota del descriptor |
| `items[].descriptores[].etiqueta` | `string` | **Sí** | — | No vacío | Etiqueta del nivel (ej. "Excelente") |
| `items[].descriptores[].contextoCarrera` | `string` | **Sí** | — | `ICI`, `IEI` o `ANONIMO` | Contexto de carrera |
| `items[].descriptores[].contextoEstudiantes` | `number` | **Sí** | — | 0, 1 o 2 | Contexto de estudiantes (0=genérico) |
| `items[].descriptores[].bulletPoints` | `string[]` o `string` | **Sí** | — | Si es string, se parsea como JSON | Puntos del descriptor |

#### Respuesta Exitosa (201)

Objeto `RubricaVersionada` con ítems y descriptores incluidos:

| Campo | Tipo | Descripción |
|-------|------|-------------|
| `id` | `string` | Identificador único generado |
| `cursoId` | `string` | ID del curso |
| `titulo` | `string` | Título |
| `version` | `number` | Versión asignada |
| `esActiva` | `boolean` | `true` (rúbrica recién creada) |
| `fechaInicioValidez` | `string` | Fecha de inicio (ahora) |
| `fechaFinValidez` | `null` | Sin fin de validez |
| `metadata` | `string \| null` | Metadata de la rúbrica |
| `items` | `ItemCriterio[]` | Ítems con descriptores, ordenados por `orden` asc |
| `curso` | `{ id, codigoCurso, nombre }` | Datos del curso |
| `_count.items` | `number` | Cantidad de ítems |
| `_count.evaluaciones` | `number` | Cantidad de evaluaciones (0) |

#### Códigos de Error

| Código | Condición | Mensaje |
|--------|-----------|---------|
| 400 | Faltan `cursoId` o `titulo` | `"cursoId y titulo son requeridos"` |
| 404 | Curso no encontrado | `"Curso no encontrado"` |
| 500 | Error interno (ej. ponderaciones no suman 1.0) | `"Error al crear rúbrica"` |

#### Reglas de Negocio

- La versión se autoincrementa: si no se proporciona, se consulta la versión más alta existente para el curso y se suma 1.
- La suma de ponderaciones de los ítems DEBE ser exactamente 1.0 (tolerancia ±0.001); de lo contrario, la entidad de dominio lanza un error.
- Los descriptores se crean dentro del mismo flujo transaccional del servicio de aplicación.
- El `bulletPoints` puede enviarse como string JSON o como arreglo de strings; la API lo normaliza.

---

### 1.15 GET /api/rubricas/[id]

| Campo | Valor |
|-------|-------|
| Endpoint | `/api/rubricas/[id]` |
| Método | `GET` |
| Descripción | Obtiene una rúbrica específica por su ID, incluyendo ítems con descriptores ordenados y datos del curso asociado |
| Content-Type | `application/json` |

#### Parámetros de Path

| Nombre | Tipo | Requerido | Descripción |
|--------|------|-----------|-------------|
| `id` | `string (UUID)` | **Sí** | Identificador único de la rúbrica |

#### Respuesta Exitosa (200)

| Campo | Tipo | Descripción |
|-------|------|-------------|
| `id` | `string` | Identificador único |
| `cursoId` | `string` | ID del curso |
| `titulo` | `string` | Título de la rúbrica |
| `version` | `number` | Número de versión |
| `fechaInicioValidez` | `string` | Fecha de inicio de validez |
| `fechaFinValidez` | `string \| null` | Fecha de fin de validez |
| `esActiva` | `boolean` | Estado activo |
| `metadata` | `string \| null` | Metadata JSON |
| `createdAt` | `string` | Fecha de creación |
| `updatedAt` | `string` | Fecha de actualización |
| `curso` | `{ id, codigoCurso, nombre }` | Datos del curso |
| `items` | `ItemCriterio[]` | Ítems con descriptores, ordenados por `orden` asc |

Los descriptores dentro de cada ítem están ordenados por `contextoCarrera` asc, `contextoEstudiantes` asc, `notaNivel` asc.

#### Códigos de Error

| Código | Condición | Mensaje |
|--------|-----------|---------|
| 404 | Rúbrica no encontrada | `"Rúbrica no encontrada"` |
| 500 | Error interno del servidor | `"Error al obtener rúbrica"` |

---

### 1.16 PUT /api/rubricas/[id]

| Campo | Valor |
|-------|-------|
| Endpoint | `/api/rubricas/[id]` |
| Método | `PUT` |
| Descripción | Actualiza una rúbrica. Si se proporcionan `items`, ejecuta el flujo DDD de cambio curricular (clona la rúbrica a nueva versión, desactiva la anterior y publica evento de dominio). Si no hay items, actualiza propiedades simples directamente |
| Content-Type | `application/json` |

#### Parámetros de Path

| Nombre | Tipo | Requerido | Descripción |
|--------|------|-----------|-------------|
| `id` | `string (UUID)` | **Sí** | Identificador único de la rúbrica |

#### Parámetros de Body

| Nombre | Tipo | Requerido | Default | Restricciones | Descripción |
|--------|------|-----------|---------|---------------|-------------|
| `titulo` | `string` | No | Sin cambio | — | Nuevo título de la rúbrica |
| `esActiva` | `boolean` | No | Sin cambio | — | Cambiar estado activo |
| `fechaFinValidez` | `string` | No | Sin cambio | ISO 8601 o `null` | Nueva fecha de fin de validez |
| `items` | `object[]` | No | Sin cambio | Si se envía, debe ser un arreglo no vacío. Misma estructura que en POST /api/rubricas | Ítems de criterio actualizados (dispara cambio curricular DDD) |
| `motivo` | `string` | No | `"Actualización de rúbrica"` | — | Motivo del cambio curricular (se registra en el evento de dominio) |

#### Respuesta Exitosa (200)

Objeto `RubricaVersionada` actualizada (o nueva versión si hubo cambio curricular), con ítems y descriptores incluidos.

#### Códigos de Error

| Código | Condición | Mensaje |
|--------|-----------|---------|
| 404 | Rúbrica no encontrada | `"Rúbrica no encontrada"` |
| 500 | Error interno (ej. no hay rúbrica activa para el curso, ponderaciones inválidas) | `"Error al actualizar rúbrica"` |

#### Reglas de Negocio

- **Flujo de cambio curricular (con items)**: Se clona la rúbrica actual con `clonarParaNuevaVersion()`, se desactiva la original (`desactivar()`), se reemplazan los ítems con los nuevos, y se publica un `RubricaModificadaEvent`.
- **Flujo simple (sin items)**: Se actualizan directamente las propiedades `titulo`, `esActiva` y/o `fechaFinValidez` en la base de datos.
- La nueva versión siempre tiene `version = versionAnterior + 1`.
- La rúbrica desactivada recibe `fechaFinValidez = now()`.

---

### 1.17 POST /api/rubricas/[id]/clonar

| Campo | Valor |
|-------|-------|
| Endpoint | `/api/rubricas/[id]/clonar` |
| Método | `POST` |
| Descripción | Clona una rúbrica existente a una nueva versión usando la entidad de dominio `clonarParaNuevaVersion()`. La rúbrica original se desactiva y la nueva versión se crea con estado activo |
| Content-Type | `application/json` |

#### Parámetros de Path

| Nombre | Tipo | Requerido | Descripción |
|--------|------|-----------|-------------|
| `id` | `string (UUID)` | **Sí** | Identificador único de la rúbrica a clonar |

#### Parámetros de Body

| Nombre | Tipo | Requerido | Default | Restricciones | Descripción |
|--------|------|-----------|---------|---------------|-------------|
| `titulo` | `string` | No | Título de la rúbrica original | — | Nuevo título para la versión clonada |

#### Respuesta Exitosa (201)

Objeto `RubricaVersionada` clonada, con ítems y descriptores incluidos.

| Campo | Tipo | Descripción |
|-------|------|-------------|
| `id` | `string` | ID de la nueva rúbrica (diferente al original) |
| `version` | `number` | `versionOriginal + 1` |
| `esActiva` | `boolean` | `true` |
| `fechaInicioValidez` | `string` | Fecha actual |
| `fechaFinValidez` | `null` | Sin fin de validez |
| `items` | `ItemCriterio[]` | Ítems clonados con los mismos datos estructurales |

#### Códigos de Error

| Código | Condición | Mensaje |
|--------|-----------|---------|
| 404 | Rúbrica original no encontrada | `"Rúbrica no encontrada"` |
| 500 | Error interno del servidor | `"Error al clonar rúbrica"` |

#### Reglas de Negocio

- La rúbrica original se desactiva (`esActiva = false`, `fechaFinValidez = now()`).
- La nueva versión hereda `cursoId`, `metadata` y la estructura completa de ítems (sin descriptores; los descriptores se clonan como nuevos registros).
- Los ítems clonados tienen nuevos IDs pero conservan `nombre`, `ponderacion`, `tipo`, `esExcluyente`, `descripcion`, `minPalabras`, `maxPalabras` y `orden`.

---

### 1.18 GET /api/evaluaciones

| Campo | Valor |
|-------|-------|
| Endpoint | `/api/evaluaciones` |
| Método | `GET` |
| Descripción | Lista evaluaciones históricas con filtros opcionales múltiples, ordenadas por fecha de registro descendente. Incluye datos de sección, malla, carrera, rúbrica y puntajes con ítems |
| Content-Type | `application/json` |

#### Parámetros de Query

| Nombre | Tipo | Requerido | Default | Restricciones | Descripción |
|--------|------|-----------|---------|---------------|-------------|
| `seccionId` | `string (UUID)` | No | — | UUID válido | Filtra por sección |
| `carreraId` | `string (UUID)` | No | — | UUID válido | Filtra por carrera |
| `estado` | `string` | No | — | `"EN_PROGRESO"`, `"APROBADO"`, `"RECHAZADO"` | Filtra por estado |
| `usuario` | `string` | No | — | — | Filtra por nombre de usuario evaluador |
| `mallaId` | `string (UUID)` | No | — | UUID válido | Filtra por malla curricular |
| `anio` | `number` | No | — | Entero (ej. 2026) | Filtra por año |
| `semestre` | `number` | No | — | 1 o 2 | Filtra por semestre |

#### Parámetros de Body

No aplica.

#### Respuesta Exitosa (200)

Retorna un arreglo de objetos `EvaluacionHistorica`:

| Campo | Tipo | Descripción |
|-------|------|-------------|
| `id` | `string` | Identificador único |
| `usuario` | `string` | Evaluador |
| `mallaId` | `string` | ID de la malla curricular |
| `anio` | `number` | Año de la evaluación |
| `semestre` | `number` | Semestre (1 o 2) |
| `seccionId` | `string \| null` | ID de la sección (opcional) |
| `rubricaId` | `string` | ID de la rúbrica utilizada |
| `carreraId` | `string` | ID de la carrera |
| `fechaRegistro` | `string` | Fecha de registro |
| `cantidadEstudiantes` | `number` | Cantidad de estudiantes evaluados |
| `nombreProyecto` | `string \| null` | Título del proyecto |
| `nombreEstudiante1` | `string \| null` | Nombre del primer estudiante |
| `nombreEstudiante2` | `string \| null` | Nombre del segundo estudiante |
| `estado` | `string` | Estado de la evaluación |
| `notaFinal` | `number \| null` | Nota final calculada |
| `observaciones` | `string \| null` | Observaciones |
| `metadata` | `string \| null` | Metadata JSON |
| `seccion` | `object` | Incluye `curso` |
| `malla` | `object` | Incluye `carrera` |
| `rubrica` | `{ id, titulo, version }` | Datos básicos de la rúbrica |
| `carrera` | `{ id, codigo, nombre }` | Datos básicos de la carrera |
| `puntajes` | `object[]` | Incluye `item` con `{ id, nombre, ponderacion, orden }` |

#### Códigos de Error

| Código | Condición | Mensaje |
|--------|-----------|---------|
| 500 | Error interno del servidor | `"Error al obtener evaluaciones"` |

---

### 1.19 POST /api/evaluaciones

| Campo | Valor |
|-------|-------|
| Endpoint | `/api/evaluaciones` |
| Método | `POST` |
| Descripción | Crea una nueva evaluación histórica. Si se proporcionan `puntajes`, ejecuta el flujo DDD completo (RubricaApplicationService.evaluarProyectoAlumno) con cálculo de nota final mediante estrategia. Si no hay puntajes, crea una evaluación en estado EN_PROGRESO |
| Content-Type | `application/json` |

#### Parámetros de Query

No aplica.

#### Parámetros de Body

| Nombre | Tipo | Requerido | Default | Restricciones | Descripción |
|--------|------|-----------|---------|---------------|-------------|
| `usuario` | `string` | **Sí** | — | No vacío | Identificador del evaluador |
| `mallaId` | `string (UUID)` | **Sí** | — | Debe existir en `mallas_curriculares` | ID de la malla curricular |
| `anio` | `number` | **Sí** | — | Entero positivo | Año de la evaluación |
| `semestre` | `number` | **Sí** | — | 1 o 2 | Semestre |
| `rubricaId` | `string (UUID)` | **Sí** | — | Debe existir en `rubricas_versionadas` | ID de la rúbrica |
| `carreraId` | `string (UUID)` | **Sí** | — | Debe existir en `carreras` | ID de la carrera |
| `seccionId` | `string (UUID)` | No | `null` | — | ID de la sección |
| `cantidadEstudiantes` | `number` | No | `1` | 1 o 2 | Cantidad de estudiantes |
| `nombreProyecto` | `string` | No | `null` | — | Título del proyecto |
| `nombreEstudiante1` | `string` | No | `null` | — | Nombre del primer estudiante |
| `nombreEstudiante2` | `string` | No | `null` | — | Nombre del segundo estudiante |
| `observaciones` | `string` | No | `null` | — | Observaciones generales |
| `puntajes` | `object[]` | No | `[]` | Si se envía, debe ser no vacío | Puntajes de los ítems |
| `puntajes[].itemId` | `string (UUID)` | **Sí*** | — | Debe existir en `items_criterio` | ID del ítem evaluado |
| `puntajes[].notaAsignada` | `number` | **Sí*** | — | Entre 1.0 y 7.0, redondeado a 2 decimales | Nota asignada al ítem |
| `puntajes[].observaciones` | `string` | No | `null` | — | Observaciones del puntaje |

> *Requerido solo si se envía el arreglo `puntajes`.

#### Respuesta Exitosa (201)

Objeto `EvaluacionHistorica` completo con puntajes, rúbrica, sección, malla y carrera incluidos.

#### Códigos de Error

| Código | Condición | Mensaje |
|--------|-----------|---------|
| 400 | Faltan campos requeridos | `"usuario, mallaId, anio, semestre, rubricaId y carreraId son requeridos"` |
| 404 | Rúbrica o carrera no encontrada (flujo sin puntajes) | `"Rúbrica no encontrada"` / `"Carrera no encontrada"` |
| 500 | Error interno (ej. ponderaciones inválidas, nota fuera de rango) | `"Error al crear evaluación"` |

#### Reglas de Negocio

- **Con puntajes**: Se ejecuta `RubricaApplicationService.evaluarProyectoAlumno()` que: (1) crea la evaluación en EN_PROGRESO, (2) registra cada puntaje, (3) calcula nota final con `EvaluacionEstandarStrategy`, (4) actualiza estado a APROBADO o RECHAZADO según resultado, (5) almacena alertas en metadata.
- **Sin puntajes**: Se crea directamente en base de datos con estado `EN_PROGRESO` y `notaFinal = null`.
- La clave compuesta `usuario-mallaId-anio-semestre` garantiza unicidad (ver Sección 7).
- Cada nota se valida como `Nota.create()` que exige rango [1.0, 7.0] y redondea a 2 decimales.

---

### 1.20 GET /api/evaluaciones/[id]

| Campo | Valor |
|-------|-------|
| Endpoint | `/api/evaluaciones/[id]` |
| Método | `GET` |
| Descripción | Obtiene una evaluación específica por su ID, incluyendo sección con curso, rúbrica con ítems y descriptores, carrera, y puntajes con información de ítems ordenados |
| Content-Type | `application/json` |

#### Parámetros de Path

| Nombre | Tipo | Requerido | Descripción |
|--------|------|-----------|-------------|
| `id` | `string (UUID)` | **Sí** | Identificador único de la evaluación |

#### Respuesta Exitosa (200)

| Campo | Tipo | Descripción |
|-------|------|-------------|
| `id` | `string` | Identificador único |
| `usuario` | `string` | Evaluador |
| `mallaId` | `string` | ID de la malla |
| `anio` | `number` | Año |
| `semestre` | `number` | Semestre |
| `seccionId` | `string \| null` | ID de la sección |
| `rubricaId` | `string` | ID de la rúbrica |
| `carreraId` | `string` | ID de la carrera |
| `fechaRegistro` | `string` | Fecha de registro |
| `cantidadEstudiantes` | `number` | Cantidad de estudiantes |
| `nombreProyecto` | `string \| null` | Nombre del proyecto |
| `nombreEstudiante1` | `string \| null` | Nombre del primer estudiante |
| `nombreEstudiante2` | `string \| null` | Nombre del segundo estudiante |
| `estado` | `string` | Estado |
| `notaFinal` | `number \| null` | Nota final |
| `observaciones` | `string \| null` | Observaciones |
| `metadata` | `string \| null` | Metadata JSON |
| `seccion` | `object` | Incluye `curso` |
| `rubrica` | `object` | Incluye `items` con `descriptores` |
| `carrera` | `{ id, codigo, nombre }` | Datos de la carrera |
| `puntajes` | `object[]` | Incluye `item` con `{ id, nombre, ponderacion, tipo, esExcluyente, orden }` |

#### Códigos de Error

| Código | Condición | Mensaje |
|--------|-----------|---------|
| 404 | Evaluación no encontrada | `"Evaluación no encontrada"` |
| 500 | Error interno del servidor | `"Error al obtener evaluación"` |

---

### 1.21 POST /api/evaluaciones/calcular

| Campo | Valor |
|-------|-------|
| Endpoint | `/api/evaluaciones/calcular` |
| Método | `POST` |
| Descripción | Calcula la nota final de una evaluación existente usando la estrategia de dominio `EvaluacionEstandarStrategy`. Aplica las reglas GATEKEEPER, CASCADE y NORMAL. Actualiza la evaluación en la base de datos |
| Content-Type | `application/json` |

#### Parámetros de Query

No aplica.

#### Parámetros de Body

| Nombre | Tipo | Requerido | Default | Restricciones | Descripción |
|--------|------|-----------|---------|---------------|-------------|
| `evaluacionId` | `string (UUID)` | **Sí** | — | Debe existir en `evaluaciones_historicas` | ID de la evaluación a calcular |

#### Respuesta Exitosa (200)

| Campo | Tipo | Descripción |
|-------|------|-------------|
| `notaFinal` | `number` | Nota final calculada (1.0-7.0, 2 decimales) |
| `estado` | `string` | Estado resultante: `"APROBADO"` o `"RECHAZADO"` |
| `reglaAplicada` | `string` | Regla que determinó la nota: `"GATEKEEPER"`, `"CASCADA"` o `"PONDERACION_NORMAL"` |
| `alertas` | `object[] \| null` | Alertas de coherencia (solo si se detectó CASCADE) |
| `alertas[].tipo` | `string` | `"ALERTA_COHERENCIA"` |
| `alertas[].descripcion` | `string` | Descripción de la inconsistencia |
| `alertas[].itemBajo` | `object \| undefined` | `{ orden, nombre, nota }` del ítem con nota baja |
| `alertas[].itemsAltos` | `object[] \| undefined` | `{ orden, nombre, nota }[]` de los ítems metodológicos altos |
| `desglose` | `object[]` | Desglose de notas por ítem |
| `desglose[].itemNombre` | `string` | Nombre del ítem |
| `desglose[].orden` | `number` | Orden del ítem |
| `desglose[].ponderacion` | `number` | Ponderación del ítem |
| `desglose[].notaAsignada` | `number` | Nota asignada al ítem |
| `desglose[].notaPonderada` | `number` | Nota × ponderación (redondeada a 2 decimales) |
| `evaluacion` | `object` | Evaluación actualizada con todos sus campos y puntajes |

#### Códigos de Error

| Código | Condición | Mensaje |
|--------|-----------|---------|
| 400 | No se proporcionó `evaluacionId` | `"evaluacionId es requerido"` |
| 400 | La evaluación no tiene puntajes registrados | `"La evaluación no tiene puntajes registrados"` |
| 404 | Evaluación no encontrada | `"Evaluación no encontrada"` |
| 404 | Rúbrica no encontrada | `"Rúbrica no encontrada"` |
| 500 | Error interno del servidor | `"Error al calcular evaluación"` |

#### Reglas de Negocio

- Se carga la evaluación desde el repositorio de dominio.
- Se carga la rúbrica para obtener los criterios (ítems).
- Se instancia `EvaluacionEstandarStrategy` y se ejecuta `calcularNotaFinal()`.
- Las reglas se aplican en orden de precedencia: **GATEKEEPER** → **CASCADE** (alerta) → **NORMAL**.
- La evaluación se persiste con la nota final, el estado actualizado y la metadata enriquecida.
- Ver Sección 4 para el detalle completo de las reglas de la estrategia.

---

### 1.22 GET /api/analytics

| Campo | Valor |
|-------|-------|
| Endpoint | `/api/analytics` |
| Método | `GET` |
| Descripción | Analiza el rendimiento de evaluaciones para un curso específico usando el servicio de dominio `AnalizadorRendimiento`. Retorna promedio general, tasa de aprobación, ítems críticos, dispersión y recomendaciones |
| Content-Type | `application/json` |

#### Parámetros de Query

| Nombre | Tipo | Requerido | Default | Restricciones | Descripción |
|--------|------|-----------|---------|---------------|-------------|
| `cursoId` | `string (UUID)` | **Sí** | — | Debe existir en `cursos` | ID del curso a analizar |

#### Parámetros de Body

No aplica.

#### Respuesta Exitosa (200)

| Campo | Tipo | Descripción |
|-------|------|-------------|
| `promedioGeneral` | `number` | Promedio de notas finales (redondeado a 2 decimales) |
| `tasaAprobacion` | `number` | Proporción de evaluaciones aprobadas (0.0-1.0, redondeado a 3 decimales) |
| `itemsCriticos` | `object[]` | Ítems con promedio < 4.0 o que son excluyentes |
| `itemsCriticos[].itemId` | `string` | ID del ítem |
| `itemsCriticos[].nombre` | `string` | Nombre del ítem |
| `itemsCriticos[].promedio` | `number` | Promedio de notas del ítem |
| `itemsCriticos[].desviacionEstandar` | `number` | Desviación estándar de las notas del ítem |
| `itemsCriticos[].esCritico` | `boolean` | `true` si promedio < 4.0 o ítem es excluyente |
| `dispersionNotas` | `number` | Desviación estándar de las notas finales (redondeada a 2 decimales) |
| `recomendaciones` | `string[]` | Recomendaciones generadas por el analizador |

#### Códigos de Error

| Código | Condición | Mensaje |
|--------|-----------|---------|
| 400 | No se proporcionó `cursoId` | `"cursoId es requerido"` |
| 500 | Error interno del servidor | `"Error al analizar rendimiento"` |

#### Reglas de Negocio

- Si no hay evaluaciones para el curso, retorna valores en cero con recomendación `"No hay evaluaciones para analizar."`.
- Un ítem se marca como crítico si su promedio es < 4.0 **o** si es excluyente (`esExcluyente = true`).
- Se generan recomendaciones automáticas:
  - Tasa de aprobación < 50% → revisar criterios de evaluación.
  - Dispersión > 1.5 → revisar consistencia.
  - Ítem con promedio < 4.0 → ajustar descriptores o enseñanza.
  - Si todo es satisfactorio → `"Los resultados de evaluación son satisfactorios."`.

---

## 2. Diccionario de Métodos de Dominio

### 2.1 Carrera

| Método | Clase | Parámetros | Retorna | Invariante/Regla |
|--------|-------|------------|---------|------------------|
| `Carrera.create` | `Carrera` | `{ codigo: CodigoCarrera, nombre: string, descripcion?: string \| null, perfilEgreso: string[] }` | `Carrera` | Genera UUID automático; `descripcion` default `null`; timestamps = `new Date()` |
| `constructor` | `Carrera` | `(id, codigo, nombre, descripcion, perfilEgreso, createdAt, updatedAt)` | `Carrera` | Todos los campos son `readonly`; `perfilEgreso` es `string[]` en dominio (JSON en persistencia) |

### 2.2 Curso

| Método | Clase | Parámetros | Retorna | Invariante/Regla |
|--------|-------|------------|---------|------------------|
| `Curso.create` | `Curso` | `{ programaAsignaturaId: string, codigoCurso: string, nombre: string }` | `Curso` | Genera UUID automático; timestamps = `new Date()` |
| `crearSeccion` | `Curso` | `{ periodoAcademico: string, paralelo: string }` | `SeccionCurso` | Delegado a `SeccionCurso.create()` con `cursoId = this.id` |

### 2.3 SeccionCurso

| Método | Clase | Parámetros | Retorna | Invariante/Regla |
|--------|-------|------------|---------|------------------|
| `SeccionCurso.create` | `SeccionCurso` | `{ cursoId: string, periodoAcademico: string, paralelo: string }` | `SeccionCurso` | Genera UUID automático; timestamps = `new Date()` |

### 2.4 DescriptorDesempeno

| Método | Clase | Parámetros | Retorna | Invariante/Regla |
|--------|-------|------------|---------|------------------|
| `DescriptorDesempeno.create` | `DescriptorDesempeno` | `{ itemId: string, notaNivel: number, etiqueta: string, contextoCarrera: CodigoCarrera, contextoEstudiantes: number, bulletPoints: string[] }` | `DescriptorDesempeno` | **Invariante**: `notaNivel` DEBE estar entre 1 y 7 (inclusive). Lanza `Error('notaNivel debe estar entre 1 y 7')` si no cumple. Genera UUID automático. |
| `constructor` | `DescriptorDesempeno` | `(id, itemId, notaNivel, etiqueta, contextoCarrera, contextoEstudiantes, bulletPoints, createdAt, updatedAt)` | `DescriptorDesempeno` | Todos los campos son `readonly`. |

### 2.5 EvaluacionHistorica

| Método | Clase | Parámetros | Retorna | Invariante/Regla |
|--------|-------|------------|---------|------------------|
| `EvaluacionHistorica.create` | `EvaluacionHistorica` | `{ usuario, mallaId, anio, semestre, rubricaId, carreraId, seccionId?, cantidadEstudiantes?, nombreProyecto?, nombreEstudiante1?, nombreEstudiante2? }` | `EvaluacionHistorica` | **Invariante**: Estado inicial = `EN_PROGRESO`; `notaFinal` = `null`; `observaciones` = `null`; `metadata` = `null`; `cantidadEstudiantes` default 1. Genera UUID automático. |
| `registrarPuntaje` | `EvaluacionHistorica` | `(itemId: string, nota: Nota, observaciones?: string)` | `void` | Si ya existe un puntaje para el `itemId`, se reemplaza. Se agrega un nuevo `PuntajeItem` al arreglo interno. |
| `calcularNotaFinal` | `EvaluacionHistorica` | `(strategy: IEvaluacionStrategy, criterios: ItemCriterio[])` | `Nota` | Delegado a `strategy.calcular()`. Actualiza `_notaFinal` con el resultado. **Invariante**: Si `nota.esAprobatoria()` → estado = `APROBADO`; si no → estado = `RECHAZADO`. |
| `establecerMetadata` | `EvaluacionHistorica` | `(metadata: Record<string, unknown>)` | `void` | Reemplaza la metadata interna. |
| `establecerObservaciones` | `EvaluacionHistorica` | `(obs: string \| null)` | `void` | Reemplaza las observaciones internas. |

### 2.6 ItemCriterio

| Método | Clase | Parámetros | Retorna | Invariante/Regla |
|--------|-------|------------|---------|------------------|
| `ItemCriterio.create` | `ItemCriterio` | `{ rubricaId, nombre, ponderacion, tipo, esExcluyente?, descripcion?, minPalabras?, maxPalabras?, orden? }` | `ItemCriterio` | **Invariante**: `ponderacion` DEBE estar entre 0 y 1. Lanza `Error('Ponderación debe estar entre 0 y 1')`. `esExcluyente` default `false`; `orden` default 0. Genera UUID automático. |
| `agregarDescriptor` | `ItemCriterio` | `(descriptor: DescriptorDesempeno)` | `void` | Agrega el descriptor al arreglo interno (no valida duplicados). |
| `establecerDescriptores` | `ItemCriterio` | `(descriptores: DescriptorDesempeno[])` | `void` | Reemplaza todo el arreglo de descriptores con una copia. |
| `obtenerDescriptorContextual` | `ItemCriterio` | `(notaNivel: number, contextoCarrera: CodigoCarrera, contextoEstudiantes: number)` | `DescriptorDesempeno \| null` | Busca descriptor que coincida en los tres campos. Retorna `null` si no hay coincidencia. |

### 2.7 MallaCurricular

| Método | Clase | Parámetros | Retorna | Invariante/Regla |
|--------|-------|------------|---------|------------------|
| `MallaCurricular.create` | `MallaCurricular` | `{ carreraId: string, anioVersion: string }` | `MallaCurricular` | `esVigente` = `true` por defecto. Genera UUID automático. |
| `desactivar` | `MallaCurricular` | — | `void` | Establece `esVigente = false`. **Nota**: No establece fecha de fin de validez (ese comportamiento está en `RubricaVersionada.desactivar()`). |

### 2.8 Nota (Value Object)

| Método | Clase | Parámetros | Retorna | Invariante/Regla |
|--------|-------|------------|---------|------------------|
| `Nota.create` | `Nota` | `(valor: number)` | `Nota` | **Invariante**: `valor` DEBE estar entre 1.0 y 7.0. Lanza `Error('Nota debe estar entre 1.0 y 7.0')` si no cumple. **Redondeo**: `Math.round(valor * 100) / 100` (2 decimales). Constructor privado — solo se puede crear vía `Nota.create()`. |
| `esAprobatoria` | `Nota` | — | `boolean` | Retorna `true` si `_valor >= 4.0`. |
| `equals` | `Nota` | `(other: Nota)` | `boolean` | Comparación estricta de `_valor`. |
| `valor` (getter) | `Nota` | — | `number` | Retorna el valor numérico almacenado. |

### 2.9 RubricaVersionada

| Método | Clase | Parámetros | Retorna | Invariante/Regla |
|--------|-------|------------|---------|------------------|
| `RubricaVersionada.create` | `RubricaVersionada` | `{ cursoId, titulo, version?, metadata? }` | `RubricaVersionada` | `version` default 1; `fechaInicioValidez` = now; `fechaFinValidez` = null; `esActiva` = true. Genera UUID automático. |
| `agregarItem` | `RubricaVersionada` | `(item: ItemCriterio)` | `void` | Agrega ítem y luego ejecuta `validarPonderaciones()`. Si la suma ≠ 1.0, lanza error. |
| `establecerItems` | `RubricaVersionada` | `(items: ItemCriterio[])` | `void` | Reemplaza todos los ítems y luego ejecuta `validarPonderaciones()`. |
| `validarPonderaciones` | `RubricaVersionada` | — | `void` | **Invariante**: La suma de ponderaciones DEBE ser 1.0 (tolerancia ±0.001). Lanza `Error('La suma de ponderaciones debe ser 1.0, pero es {suma}')`. Se omite la validación si no hay ítems. |
| `ordenarCriteriosPorPonderacion` | `RubricaVersionada` | — | `ItemCriterio[]` | Retorna copia ordenada de mayor a menor ponderación. No modifica el arreglo interno. |
| `clonarParaNuevaVersion` | `RubricaVersionada` | `(nuevoTitulo?: string)` | `RubricaVersionada` | Crea nueva instancia con `version = this.version + 1`, mismo `cursoId`, nuevo UUID, `esActiva = true`, `fechaInicioValidez = now`, misma `metadata`. Clona todos los ítems con `ItemCriterio.create()` (nuevos IDs, misma estructura). **No clona descriptores** — se debe hacer por separado si se requiere. |
| `desactivar` | `RubricaVersionada` | — | `void` | Establece `esActiva = false` y `fechaFinValidez = new Date()`. |
| `setMetadata` | `RubricaVersionada` | `(metadata: string \| null)` | `void` | Reemplaza la metadata (string JSON o null). |

### 2.10 PuntajeItem

| Método | Clase | Parámetros | Retorna | Invariante/Regla |
|--------|-------|------------|---------|------------------|
| `PuntajeItem.create` | `PuntajeItem` | `{ evaluacionId: string, itemId: string, notaAsignada: Nota, observaciones: string \| null }` | `PuntajeItem` | Genera UUID automático; `notaAsignada` es un Value Object `Nota` ya validado; timestamps = `new Date()`. |

### 2.11 DomainEvent (Abstracta)

| Método | Clase | Parámetros | Retorna | Invariante/Regla |
|--------|-------|------------|---------|------------------|
| `constructor` | `DomainEvent` | `(eventType: string)` | `DomainEvent` | Genera `eventId` (UUID) y `occurredOn` (Date) automáticamente. |

### 2.12 RubricaModificadaEvent

| Método | Clase | Parámetros | Retorna | Invariante/Regla |
|--------|-------|------------|---------|------------------|
| `constructor` | `RubricaModificadaEvent` | `(rubricaId, cursoId, versionAnterior, versionNueva, motivo)` | `RubricaModificadaEvent` | Hereda de `DomainEvent` con `eventType = 'RUBRICA_MODIFICADA'`. |

---

## 3. Diccionario de Servicios de Aplicación

### 3.1 CarreraApplicationService

| Método | Servicio | Parámetros | Retorna | Efectos Secundarios |
|--------|----------|------------|---------|---------------------|
| `crearCarrera` | `CarreraApplicationService` | `dto: CrearCarreraDTO { codigo, nombre, descripcion?, perfilEgreso }` | `CarreraResultDTO` | Crea `Carrera` vía `Carrera.create()`, persiste vía `ICarreraRepository.save()` |
| `obtenerCarrera` | `CarreraApplicationService` | `id: string` | `CarreraResultDTO \| null` | Lectura desde repositorio |
| `listarCarreras` | `CarreraApplicationService` | — | `CarreraResultDTO[]` | Lectura desde repositorio |
| `actualizarCarrera` | `CarreraApplicationService` | `id: string, dto: ActualizarCarreraDTO { nombre?, descripcion?, perfilEgreso? }` | `CarreraResultDTO` | Reconstruye `Carrera` con campos actualizados, persiste vía `ICarreraRepository.update()`. Lanza `Error` si no existe. |
| `eliminarCarrera` | `CarreraApplicationService` | `id: string` | `void` | Elimina vía `ICarreraRepository.delete()` |

### 3.2 CursoApplicationService

| Método | Servicio | Parámetros | Retorna | Efectos Secundarios |
|--------|----------|------------|---------|---------------------|
| `crearCurso` | `CursoApplicationService` | `dto: CrearCursoDTO { programaAsignaturaId, codigoCurso, nombre }` | `CursoResultDTO` | Crea `Curso` vía `Curso.create()`, persiste vía `ICursoRepository.save()` |
| `obtenerCurso` | `CursoApplicationService` | `id: string` | `CursoResultDTO \| null` | Lectura desde repositorio |
| `listarCursos` | `CursoApplicationService` | — | `CursoResultDTO[]` | Lectura desde repositorio |
| `eliminarCurso` | `CursoApplicationService` | `id: string` | `void` | Elimina vía `ICursoRepository.delete()` |
| `crearSeccion` | `CursoApplicationService` | `dto: CrearSeccionDTO { cursoId, periodoAcademico, paralelo }` | `SeccionResultDTO` | Carga `Curso` desde repositorio; lanza `Error` si no existe. Delega a `curso.crearSeccion()`, persiste vía `ISeccionRepository.save()` |
| `listarSeccionesPorCurso` | `CursoApplicationService` | `cursoId: string` | `SeccionResultDTO[]` | Lectura desde repositorio |
| `obtenerSeccion` | `CursoApplicationService` | `id: string` | `SeccionResultDTO \| null` | Lectura desde repositorio |
| `eliminarSeccion` | `CursoApplicationService` | `id: string` | `void` | Elimina vía `ISeccionRepository.delete()` |

### 3.3 EvaluacionApplicationService

| Método | Servicio | Parámetros | Retorna | Efectos Secundarios |
|--------|----------|------------|---------|---------------------|
| `obtenerEvaluacion` | `EvaluacionApplicationService` | `id: string` | `EvaluacionResultDTO \| null` | Lectura desde repositorio |
| `listarEvaluacionesPorSeccion` | `EvaluacionApplicationService` | `seccionId: string` | `EvaluacionResultDTO[]` | Lectura desde repositorio |
| `listarEvaluacionesPorRubrica` | `EvaluacionApplicationService` | `rubricaId: string` | `EvaluacionResultDTO[]` | Lectura desde repositorio |
| `listarEvaluacionesPorCurso` | `EvaluacionApplicationService` | `cursoId: string` | `EvaluacionResultDTO[]` | Lectura vía `IEvaluacionRepository.findHistoricasPorCurso()` |
| `analizarRendimiento` | `EvaluacionApplicationService` | `cursoId: string` | `ResultadoAnalisis` | Carga evaluaciones y rúbrica; ejecuta `AnalizadorRendimiento.analizarEvaluaciones()`. Retorna promedios, tasa de aprobación, ítems críticos, dispersión y recomendaciones. |

### 3.4 RubricaApplicationService

| Método | Servicio | Parámetros | Retorna | Efectos Secundarios |
|--------|----------|------------|---------|---------------------|
| `crearRubrica` | `RubricaApplicationService` | `dto: CrearRubricaDTO { cursoId, titulo, items[] }` | `RubricaResultDTO` | Crea `RubricaVersionada` vía `RubricaVersionada.create()`, crea `ItemCriterio` y `DescriptorDesempeno` para cada ítem, ejecuta `establecerItems()` (valida ponderaciones), persiste vía `IRubricaRepository.save()` |
| `actualizarRubricaPorCambioCurricular` | `RubricaApplicationService` | `cursoId: string, jsonDef: ActualizarRubricaDTO { titulo?, items[], motivo? }` | `RubricaResultDTO` | Busca rúbrica activa del curso; clona vía `clonarParaNuevaVersion()`; reemplaza ítems si se proporcionan; desactiva rúbrica original; persiste ambas; publica `RubricaModificadaEvent`. Lanza `Error` si no hay rúbrica activa. |
| `evaluarProyectoAlumno` | `RubricaApplicationService` | `dto: EvaluarProyectoDTO { usuario, mallaId, anio, semestre, rubricaId, carreraId, seccionId?, cantidadEstudiantes?, nombreProyecto?, nombreEstudiante1?, nombreEstudiante2?, notas[] }` | `EvaluacionResultDTO` | Carga rúbrica; crea `EvaluacionHistorica`; registra puntajes vía `registrarPuntaje()`; calcula nota final con `EvaluacionEstandarStrategy`; almacena alertas en metadata; persiste evaluación. Lanza `Error` si rúbrica no encontrada. |
| `obtenerRubrica` | `RubricaApplicationService` | `id: string` | `RubricaResultDTO \| null` | Lectura desde repositorio |
| `listarRubricasPorCurso` | `RubricaApplicationService` | `cursoId: string` | `RubricaResultDTO[]` | Lectura desde repositorio |
| `obtenerEvaluacion` | `RubricaApplicationService` | `id: string` | `EvaluacionResultDTO \| null` | Lectura desde repositorio |
| `listarEvaluacionesPorSeccion` | `RubricaApplicationService` | `seccionId: string` | `EvaluacionResultDTO[]` | Lectura desde repositorio |
| `getDomainEvents` | `RubricaApplicationService` | — | `DomainEvent[]` | Retorna copia de eventos de dominio acumulados |
| `clearDomainEvents` | `RubricaApplicationService` | — | `void` | Limpia la lista de eventos de dominio |

---

## 4. Diccionario de Estrategias

### 4.1 IEvaluacionStrategy (Interfaz)

```typescript
interface IEvaluacionStrategy {
  calcular(puntajes: PuntajeItem[], criterios: ItemCriterio[]): Nota;
}
```

### 4.2 EvaluacionEstandarStrategy

| Aspecto | Detalle |
|---------|---------|
| **Clase** | `EvaluacionEstandarStrategy` |
| **Implementa** | `IEvaluacionStrategy` |
| **Input** | `puntajes: PuntajeItem[]` — puntajes registrados en la evaluación |
| **Input** | `criterios: ItemCriterio[]` — ítems de criterio de la rúbrica |
| **Output** | `Nota` — nota final calculada |
| **Estado interno** | `alerts: EvaluacionAlert[]` — alertas generadas durante el cálculo |

#### EvaluacionAlert

| Campo | Tipo | Descripción |
|-------|------|-------------|
| `tipo` | `'GATEKEEPER' \| 'CASCADE' \| 'NORMAL'` | Tipo de alerta |
| `mensaje` | `string` | Descripción legible de la alerta |
| `itemId` | `string` (opcional) | ID del ítem que disparó la alerta |

#### Regla 1: GATEKEEPER (Precedencia máxima)

| Aspecto | Detalle |
|---------|---------|
| **Condición** | Existe un ítem con `esExcluyente = true` Y su nota asignada es < 4.0 (no aprobatoria) |
| **Resultado** | `Nota.create(1.0)` — nota final = 1.0 (rechazo absoluto) |
| **Alerta** | `tipo: 'GATEKEEPER'`, mensaje: `Item excluyente "{nombre}" con nota {valor} < 4.0. Evaluación RECHAZADA.` |
| **Efecto** | La evaluación se establece en estado `RECHAZADO` |
| **Semántica** | Si el proyecto no cumple el criterio de pertinencia (ítem excluyente), se rechaza automáticamente con nota mínima sin importar otros puntajes |

#### Regla 2: CASCADE (Alerta de coherencia)

| Aspecto | Detalle |
|---------|---------|
| **Condición** | Hay al menos 6 ítems ordenados; el ítem en posición 3 (orden 3, índice 2) tiene nota < 4.0; y el promedio de los ítems en posiciones 4-6 (índices 3-5) es ≥ 5.5 |
| **Resultado** | No modifica la nota; solo genera alerta |
| **Alerta** | `tipo: 'CASCADE'`, mensaje: `Inconsistencia detectada: Item 3 "{nombre}" tiene nota baja ({nota}) pero items metodológicos (4,5,6) tienen promedio alto ({promedio}). Posible inconsistencia de evaluación.` |
| **Semántica** | Detecta posible incoherencia: si el problema está mal formulado (nota baja) pero los ítems metodológicos posteriores tienen notas altas, puede indicar una evaluación inconsistente. Es una alerta, no un rechazo. |

#### Regla 3: NORMAL (Cálculo ponderado)

| Aspecto | Detalle |
|---------|---------|
| **Condición** | No se disparó GATEKEEPER (se aplica siempre que GATEKEEPER no rechace) |
| **Cálculo** | `sumaPonderada = Σ(puntaje.notaAsignada.valor × criterio.ponderacion)` para cada criterio con puntaje registrado |
| **Clamp** | `notaValor = Math.max(1.0, Math.min(7.0, sumaPonderada))` — la nota se limita al rango [1.0, 7.0] |
| **Resultado** | `Nota.create(notaValor)` |
| **Alerta** | `tipo: 'NORMAL'`, mensaje: `Evaluación calculada normalmente. Nota final: {notaValor.toFixed(2)}` |
| **Nota** | Los ítems sin puntaje registrado no contribuyen a la suma (ponderación × 0 implícito) |

#### Orden de evaluación

```
1. GATEKEEPER → Si se activa, retorna Nota(1.0) inmediatamente
2. CASCADE → Si se detecta, genera alerta (no interrumpe el flujo)
3. NORMAL → Calcula suma ponderada y retorna Nota(clamp(suma))
```

#### Método auxiliar

| Método | Retorna | Descripción |
|--------|---------|-------------|
| `getAlerts()` | `EvaluacionAlert[]` | Retorna copia de las alertas generadas en la última ejecución de `calcular()` |

---

## 5. Diccionario de Estado del Store

El store global de la aplicación se implementa con Zustand (`useAppStore`). A continuación se documentan todos los campos de estado, sus valores por defecto, setters y descripciones.

### 5.1 Navegación

| Campo | Tipo | Default | Setter | Descripción |
|-------|------|---------|--------|-------------|
| `activeTab` | `TabKey` | `"panel"` | `setActiveTab(tab)` | Pestaña activa en la interfaz. Valores posibles: `"panel"` \| `"carreras"` \| `"cursos"` \| `"rubricas"` \| `"evaluaciones"` \| `"nueva"` |

### 5.2 Datos de Entidades

| Campo | Tipo | Default | Setter | Descripción |
|-------|------|---------|--------|-------------|
| `carreras` | `Carrera[]` | `[]` | `setCarreras(data)` | Lista de carreras cargadas desde la API |
| `cursos` | `Curso[]` | `[]` | `setCursos(data)` | Lista de cursos cargados desde la API |
| `secciones` | `SeccionCurso[]` | `[]` | `setSecciones(data)` | Lista de secciones cargadas desde la API |
| `mallas` | `MallaCurricular[]` | `[]` | `setMallas(data)` | Lista de mallas curriculares cargadas desde la API |
| `rubricas` | `RubricaVersionada[]` | `[]` | `setRubricas(data)` | Lista de rúbricas versionadas cargadas desde la API |
| `evaluaciones` | `EvaluacionHistorica[]` | `[]` | `setEvaluaciones(data)` | Lista de evaluaciones históricas cargadas desde la API |

### 5.3 Estado de UI

| Campo | Tipo | Default | Setter | Descripción |
|-------|------|---------|--------|-------------|
| `isLoading` | `boolean` | `true` | `setIsLoading(loading)` | Indica si la aplicación está cargando datos iniciales |
| `isSeeded` | `boolean` | `false` | `setIsSeeded(seeded)` | Indica si la base de datos ha sido poblada con datos de demostración (seed) |

### 5.4 Detalle de Rúbrica

| Campo | Tipo | Default | Setter | Descripción |
|-------|------|---------|--------|-------------|
| `selectedRubricaId` | `string \| null` | `null` | `setSelectedRubricaId(id)` | ID de la rúbrica seleccionada para visualización detallada |
| `rubricaContextCarrera` | `string` | `"ANONIMO"` | `setRubricaContextCarrera(ctx)` | Contexto de carrera para mostrar descriptores contextualizados (ICI, IEI, ANONIMO) |
| `rubricaContextEstudiantes` | `number` | `0` | `setRubricaContextEstudiantes(ctx)` | Contexto de cantidad de estudiantes para descriptores (0=genérico, 1=un estudiante, 2=dos estudiantes) |

### 5.5 Nueva Evaluación — Clave Compuesta

Estos campos conforman la clave compuesta `usuario-mallaId-anio-semestre` que identifica unívocamente una evaluación.

| Campo | Tipo | Default | Setter | Descripción |
|-------|------|---------|--------|-------------|
| `nuevaEvalStep` | `number` | `1` | `setNuevaEvalStep(step)` | Paso actual del wizard de nueva evaluación |
| `nuevaEvalUsuario` | `string` | `""` | `setNuevaEvalUsuario(v)` | Identificador del evaluador (ej. `"profesor.martinez"`) |
| `nuevaEvalMallaId` | `string \| null` | `null` | `setNuevaEvalMallaId(id)` | ID de la malla curricular seleccionada |
| `nuevaEvalAnio` | `number` | Año actual | `setNuevaEvalAnio(n)` | Año de la evaluación (ej. 2026) |
| `nuevaEvalSemestre` | `number` | `1` | `setNuevaEvalSemestre(n)` | Semestre de la evaluación (1 o 2) |
| `nuevaEvalCarreraId` | `string \| null` | `null` | `setNuevaEvalCarreraId(id)` | ID de la carrera seleccionada |
| `nuevaEvalRubricaId` | `string \| null` | `null` | `setNuevaEvalRubricaId(id)` | ID de la rúbrica seleccionada |
| `nuevaEvalCantidadEstudiantes` | `number` | `1` | `setNuevaEvalCantidadEstudiantes(n)` | Cantidad de estudiantes (1 o 2) |
| `nuevaEvalNotas` | `Record<string, number>` | `{}` | `setNuevaEvalNotas(notas)` | Mapa de `itemId → nota` para los puntajes ingresados |

### 5.6 Acción de Reset

| Método | Descripción |
|--------|-------------|
| `resetNuevaEval()` | Restablece todos los campos de nueva evaluación a sus valores iniciales (`step=1`, `usuario=""`, `mallaId=null`, `anio=año actual`, `semestre=1`, `carreraId=null`, `rubricaId=null`, `cantidadEstudiantes=1`, `notas={}`) |

---

## 6. Clasificación de Datos

### 6.1 Criterios de Clasificación

| Nivel | Definición | Ejemplo |
|-------|------------|---------|
| **Pública** | Datos que pueden ser expuestos sin restricción | Catálogos de carreras, códigos de curso |
| **Interna** | Datos de uso interno que no deben exponerse públicamente | Estadísticas de rendimiento, recomendaciones del analizador |
| **Confidencial** | Datos sensibles que requieren protección | Nombres de estudiantes, notas individuales, observaciones de evaluación |

### 6.2 Clasificación por Entidad

#### Carrera

| Atributo | Sensibilidad | Política de Retención | Propietario | Ciclo de Vida |
|----------|-------------|----------------------|-------------|---------------|
| `id` | Interna | Permanente mientras existan dependencias | Carrera | Creado con `Carrera.create()`; eliminable si no tiene mallas/evaluaciones |
| `codigo` | Pública | Permanente | Carrera | Inmutable tras creación; único global |
| `nombre` | Pública | Permanente | Carrera | Actualizable vía `PUT /api/carreras/[id]` |
| `descripcion` | Pública | Permanente | Carrera | Opcional; actualizable |
| `perfilEgreso` | Interna | Permanente | Carrera | Actualizable; serializado como JSON string |
| `createdAt` / `updatedAt` | Interna | Permanente | Sistema | Automáticos; no modificables directamente |

#### MallaCurricular

| Atributo | Sensibilidad | Política de Retención | Propietario | Ciclo de Vida |
|----------|-------------|----------------------|-------------|---------------|
| `id` | Interna | Permanente mientras existan evaluaciones asociadas | MallaCurricular | Creada con seed o manualmente |
| `carreraId` | Interna | Permanente | Carrera | FK inmutable |
| `anioVersion` | Pública | Permanente | MallaCurricular | Inmutable tras creación |
| `esVigente` | Interna | Permanente | MallaCurricular | Cambia vía `desactivar()` |

#### Curso

| Atributo | Sensibilidad | Política de Retención | Propietario | Ciclo de Vida |
|----------|-------------|----------------------|-------------|---------------|
| `id` | Interna | Permanente mientras existan secciones/rúbricas | Curso | Creado con `Curso.create()` |
| `programaAsignaturaId` | Interna | Permanente | ProgramaAsignatura | FK inmutable; relación 1:1 |
| `codigoCurso` | Pública | Permanente | Curso | Inmutable tras creación |
| `nombre` | Pública | Permanente | Curso | Inmutable tras creación |

#### SeccionCurso

| Atributo | Sensibilidad | Política de Retención | Propietario | Ciclo de Vida |
|----------|-------------|----------------------|-------------|---------------|
| `id` | Interna | Permanente mientras existan evaluaciones | SeccionCurso | Creada vía `Curso.crearSeccion()` |
| `cursoId` | Interna | Permanente | Curso | FK inmutable |
| `periodoAcademico` | Pública | Permanente | SeccionCurso | Inmutable tras creación |
| `paralelo` | Pública | Permanente | SeccionCurso | Inmutable tras creación |

#### RubricaVersionada

| Atributo | Sensibilidad | Política de Retención | Propietario | Ciclo de Vida |
|----------|-------------|----------------------|-------------|---------------|
| `id` | Interna | Permanente (versiones inactivas se conservan para auditoría) | RubricaVersionada | Creada con `RubricaVersionada.create()` o `clonarParaNuevaVersion()` |
| `cursoId` | Interna | Permanente | Curso | FK inmutable |
| `titulo` | Pública | Permanente | RubricaVersionada | Actualizable |
| `version` | Pública | Permanente | RubricaVersionada | Autoincremento; inmutable |
| `fechaInicioValidez` | Interna | Permanente | RubricaVersionada | Establecida en creación |
| `fechaFinValidez` | Interna | Permanente | RubricaVersionada | Establecida al `desactivar()` |
| `esActiva` | Interna | Permanente | RubricaVersionada | `true` al crear; `false` al desactivar |
| `metadata` | Interna | Permanente | RubricaVersionada | JSON configurable vía `setMetadata()` |

#### ItemCriterio

| Atributo | Sensibilidad | Política de Retención | Propietario | Ciclo de Vida |
|----------|-------------|----------------------|-------------|---------------|
| `id` | Interna | Permanente (se conserva en evaluaciones históricas) | ItemCriterio | Creado con `ItemCriterio.create()` o clonado |
| `rubricaId` | Interna | Permanente | RubricaVersionada | FK con cascade delete |
| `nombre` | Pública | Permanente | ItemCriterio | Inmutable tras creación |
| `ponderacion` | Interna | Permanente | ItemCriterio | Validada [0,1]; invariante: suma = 1.0 |
| `tipo` | Interna | Permanente | ItemCriterio | `ESTRUCTURAL` o `COMPLEMENTARIO` |
| `esExcluyente` | Interna | Permanente | ItemCriterio | Determina regla GATEKEEPER |
| `descripcion` | Interna | Permanente | ItemCriterio | Nota contextual opcional |
| `minPalabras` / `maxPalabras` | Interna | Permanente | ItemCriterio | Rango de extensión esperada |
| `orden` | Interna | Permanente | ItemCriterio | Determina posición en la rúbrica |

#### DescriptorDesempeno

| Atributo | Sensibilidad | Política de Retención | Propietario | Ciclo de Vida |
|----------|-------------|----------------------|-------------|---------------|
| `id` | Interna | Permanente | DescriptorDesempeno | Creado con `DescriptorDesempeno.create()` |
| `itemId` | Interna | Permanente | ItemCriterio | FK con cascade delete |
| `notaNivel` | Interna | Permanente | DescriptorDesempeno | 1-7; invariante validada en creación |
| `etiqueta` | Pública | Permanente | DescriptorDesempeno | Etiqueta del nivel (ej. "Excelente") |
| `contextoCarrera` | Interna | Permanente | DescriptorDesempeno | ICI, IEI o ANONIMO |
| `contextoEstudiantes` | Interna | Permanente | DescriptorDesempeno | 0 (genérico), 1 o 2 |
| `bulletPoints` | Interna | Permanente | DescriptorDesempeno | Arreglo serializado como JSON string |

#### EvaluacionHistorica

| Atributo | Sensibilidad | Política de Retención | Propietario | Ciclo de Vida |
|----------|-------------|----------------------|-------------|---------------|
| `id` | Interna | Permanente (registro histórico inmutable) | EvaluacionHistorica | Creada con `EvaluacionHistorica.create()` |
| `usuario` | **Confidencial** | Permanente | EvaluacionHistorica | Identifica al evaluador; parte de clave compuesta |
| `mallaId` | Interna | Permanente | MallaCurricular | FK; parte de clave compuesta |
| `anio` | Interna | Permanente | EvaluacionHistorica | Parte de clave compuesta; no es FK |
| `semestre` | Interna | Permanente | EvaluacionHistorica | 1 o 2; parte de clave compuesta; no es FK |
| `seccionId` | Interna | Permanente | SeccionCurso | FK opcional |
| `rubricaId` | Interna | Permanente | RubricaVersionada | FK |
| `carreraId` | Interna | Permanente | Carrera | FK |
| `fechaRegistro` | Interna | Permanente | EvaluacionHistorica | Establecida en creación |
| `cantidadEstudiantes` | Interna | Permanente | EvaluacionHistorica | 1 o 2 |
| `nombreProyecto` | **Confidencial** | Permanente | EvaluacionHistorica | Título del proyecto de titulación |
| `nombreEstudiante1` | **Confidencial** | Permanente | EvaluacionHistorica | Dato personal identificable |
| `nombreEstudiante2` | **Confidencial** | Permanente | EvaluacionHistorica | Dato personal identificable |
| `estado` | Interna | Permanente | EvaluacionHistorica | `EN_PROGRESO` → `APROBADO`/`RECHAZADO` |
| `notaFinal` | **Confidencial** | Permanente | EvaluacionHistorica | Calculada por estrategia; rango [1.0, 7.0] |
| `observaciones` | **Confidencial** | Permanente | EvaluacionHistorica | Observaciones del evaluador |
| `metadata` | Interna | Permanente | EvaluacionHistorica | JSON con regla aplicada, alertas, desglose |

#### PuntajeItem

| Atributo | Sensibilidad | Política de Retención | Propietario | Ciclo de Vida |
|----------|-------------|----------------------|-------------|---------------|
| `id` | Interna | Permanente | PuntajeItem | Creado con `PuntajeItem.create()` |
| `evaluacionId` | Interna | Permanente | EvaluacionHistorica | FK con cascade delete |
| `itemId` | Interna | Permanente | ItemCriterio | FK |
| `notaAsignada` | **Confidencial** | Permanente | PuntajeItem | Value Object `Nota`; rango [1.0, 7.0] |
| `observaciones` | **Confidencial** | Permanente | PuntajeItem | Observaciones del puntaje |

### 6.3 Reglas de Ciclo de Vida

| Entidad | Creación | Actualización | Eliminación |
|---------|----------|---------------|-------------|
| **Carrera** | `POST /api/carreras` o seed | `PUT /api/carreras/[id]` | `DELETE /api/carreras/[id]` (verificar dependencias) |
| **MallaCurricular** | Seed o vía servicio | `desactivar()` | No se expone endpoint de eliminación |
| **Curso** | `POST /api/cursos` o seed | No se expone endpoint PUT | No se expone endpoint DELETE (usar servicio) |
| **SeccionCurso** | `POST /api/secciones` o seed | No se expone endpoint PUT | No se expone endpoint DELETE (usar servicio) |
| **RubricaVersionada** | `POST /api/rubricas` o seed | `PUT /api/rubricas/[id]` o `clonar` | No se elimina; se desactiva |
| **ItemCriterio** | Dentro de creación de rúbrica | Dentro de actualización de rúbrica (nueva versión) | Cascade con rúbrica |
| **DescriptorDesempeno** | Dentro de creación de ítem | Dentro de actualización de rúbrica (nueva versión) | Cascade con ítem |
| **EvaluacionHistorica** | `POST /api/evaluaciones` o seed | `POST /api/evaluaciones/calcular` (nota final y estado) | No se expone endpoint DELETE (registro histórico inmutable) |
| **PuntajeItem** | Dentro de creación de evaluación | Reemplazo vía `registrarPuntaje()` si itemId ya existe | Cascade con evaluación |

---

## 7. Convención de Clave Compuesta

### 7.1 Definición

La clave compuesta única de `EvaluacionHistorica` se define como:

```
@@unique([usuario, mallaId, anio, semestre])
```

### 7.2 Significado de Negocio

Esta clave compuesta garantiza que **un evaluador (`usuario`) solo puede tener una evaluación por malla curricular (`mallaId`) por periodo académico (`anio` + `semestre`)**.

| Componente | Tipo DB | Tipo Dominio | Descripción |
|------------|---------|-------------|-------------|
| `usuario` | `String` | `string` | Identificador del evaluador (ej. `"profesor.martinez"`) |
| `mallaId` | `String` (FK) | `string` | Referencia a `MallaCurricular.id` — define qué currículo se evalúa |
| `anio` | `Int` | `number` | Año del periodo académico (ej. 2026). **No es FK** — es un valor escalar |
| `semestre` | `Int` | `number` | Semestre del periodo académico: **1** o **2**. **No es FK** — es un valor escalar |

### 7.3 Restricciones

| Regla | Detalle |
|-------|---------|
| **Unicidad** | La combinación `usuario + mallaId + anio + semestre` debe ser única en toda la tabla `evaluaciones_historicas`. Prisma lo garantiza con `@@unique`. |
| **`anio` como Int** | Se almacena como entero, no como FK a ninguna tabla. Representa directamente el año calendario. |
| **`semestre` como Int** | Se almacena como entero (1 o 2), no como FK. Representa directamente el semestre académico. |
| **`mallaId` como FK** | Referencia a `MallaCurricular.id`. A diferencia de `anio` y `semestre`, sí es una relación foránea. |
| **Inmutabilidad** | Una vez creada la evaluación, los campos de la clave compuesta NO deben modificarse (son `readonly` en la entidad de dominio). |

### 7.4 Garantía de Unicidad

```
UNA evaluación por evaluador por malla por periodo académico
```

Ejemplos válidos:

| usuario | mallaId | anio | semestre | ¿Único? |
|---------|---------|------|----------|---------|
| profesor.martinez | malla-001 | 2026 | 1 | ✅ |
| profesor.martinez | malla-001 | 2026 | 2 | ✅ (semestre diferente) |
| profesor.martinez | malla-002 | 2026 | 1 | ✅ (malla diferente) |
| profesor.soto | malla-001 | 2026 | 1 | ✅ (usuario diferente) |

Ejemplos inválidos:

| usuario | mallaId | anio | semestre | ¿Único? |
|---------|---------|------|----------|---------|
| profesor.martinez | malla-001 | 2026 | 1 | ❌ Duplicado — viola constraint |

### 7.5 Implicaciones para la API

- **`POST /api/evaluaciones`**: Si se intenta crear una evaluación con una clave compuesta que ya existe, la base de datos lanzará un error de constraint único que se propaga como error 500.
- **`POST /api/evaluaciones/calcular`**: Opera sobre una evaluación existente (identificada por `id`), no por clave compuesta.
- **Store (`nuevaEvalUsuario`, `nuevaEvalMallaId`, `nuevaEvalAnio`, `nuevaEvalSemestre`)**: Los campos del wizard de nueva evaluación corresponden directamente a los componentes de la clave compuesta. El frontend DEBE validar que no exista una evaluación con la misma clave antes de enviar el POST.

### 7.6 Mapa de Contexto de la Clave Compuesta

```
┌─────────────────────────────────────────────────────────────┐
│              CLAVE COMPUESTA: usuario-mallaId-anio-semestre  │
├─────────────┬─────────────────┬──────────┬──────────────────┤
│  usuario    │    mallaId      │   anio   │    semestre      │
│  (String)   │    (FK→Malla)   │  (Int)   │     (Int)        │
├─────────────┼─────────────────┼──────────┼──────────────────┤
│ ¿Quién     │ ¿Qué currículo  │ ¿Qué año │ ¿Qué semestre    │
│ evalúa?    │ se aplica?      │ es?      │ es?              │
└─────────────┴─────────────────┴──────────┴──────────────────┘
```

---

## Apéndice A: Enumeraciones del Sistema

### A.1 CodigoCarrera

| Valor | Descripción |
|-------|-------------|
| `ICI` | Ingeniería Civil Industrial |
| `IEI` | Ingeniería de Ejecución Industrial |
| `ANONIMO` | Contexto genérico/sin carrera específica |

### A.2 EstadoEvaluacion

| Valor | Descripción |
|-------|-------------|
| `EN_PROGRESO` | Evaluación en proceso; no tiene nota final calculada |
| `APROBADO` | Evaluación completada con nota ≥ 4.0 |
| `RECHAZADO` | Evaluación completada con nota < 4.0 o rechazada por GATEKEEPER |

### A.3 TipoItem

| Valor | Descripción |
|-------|-------------|
| `ESTRUCTURAL` | Ítem estructural del proyecto (pertinencia, problema, objetivos, metodología, etc.) |
| `COMPLEMENTARIO` | Ítem complementario (formato, presentación, etc.) |

---

## Apéndice B: Tabla de Relaciones entre Entidades

```
Carrera ──1:N──→ MallaCurricular
Carrera ──1:N──→ EvaluacionHistorica

MallaCurricular ──1:N──→ ProgramaAsignatura
MallaCurricular ──1:N──→ EvaluacionHistorica

ProgramaAsignatura ──1:1──→ Curso

Curso ──1:N──→ SeccionCurso
Curso ──1:N──→ RubricaVersionada

SeccionCurso ──1:N──→ EvaluacionHistorica

RubricaVersionada ──1:N──→ ItemCriterio (cascade delete)
RubricaVersionada ──1:N──→ EvaluacionHistorica

ItemCriterio ──1:N──→ DescriptorDesempeno (cascade delete)
ItemCriterio ──1:N──→ PuntajeItem

EvaluacionHistorica ──1:N──→ PuntajeItem (cascade delete)
```

---

## Apéndice C: Convenciones de Nomenclatura

| Elemento | Convención | Ejemplo |
|----------|------------|---------|
| Endpoints API | `/api/{recurso}` (plural, kebab-case) | `/api/evaluaciones` |
| Endpoints con ID | `/api/{recurso}/[id]` | `/api/rubricas/abc-123` |
| Acciones especiales | `/api/{recurso}/[id]/{accion}` | `/api/rubricas/[id]/clonar` |
| Campos de BD | camelCase | `fechaInicioValidez` |
| Tablas de BD | snake_case con `@@map` | `rubricas_versionadas` |
| Enums | UPPER_SNAKE_CASE | `EN_PROGRESO` |
| Clases de dominio | PascalCase | `EvaluacionHistorica` |
| DTOs | PascalCase con sufijo `DTO` | `CrearCarreraDTO` |
| Métodos de dominio | camelCase | `calcularNotaFinal()` |
| Variables de store | camelCase | `nuevaEvalStep` |

---

> **Fin del documento** — Gobierno de Datos EvalUA v1.0  
> Toda modificación al sistema que afecte los contratos documentados aquí debe actualizar este documento en la misma PR o commit.
