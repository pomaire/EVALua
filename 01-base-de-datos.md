# Base de Datos — EvalUA

> **Versión del documento:** 1.0.0  
> **ORM:** Prisma  
> **Motor:** SQLite  
> **Total de modelos:** 11 (9 entidades principales + 2 junctions derivados)  
> **Convención de nombres:** `PascalCase` para modelos Prisma, `snake_case` para tablas físicas.

---

## 1. Visión General

EvalUA es un sistema de evaluación de competencias profesionales para estudiantes universitarios, centrado en las carreras de **Ingeniería Civil Informática (ICI)**, **Ingeniería de Ejecución Informática (IEI)** y un modo **ANÓNIMO** para evaluaciones ciegas. La base de datos modela:

1. **Estructura académica** — Carreras → Mallas Curriculares → Programas de Asignatura → Cursos → Secciones.
2. **Rúbricas versionadas** — Instrumentos de evaluación con criterios, descriptores de desempeño y control de vigencia temporal.
3. **Evaluaciones históricas** — Registros de evaluación por usuario/periodo con puntajes por ítem y estados de aprobación.

El diseño garantiza trazabilidad completa: cada evaluación queda vinculada a una carrera, malla, rúbrica y —opcionalmente— una sección específica, permitiendo análisis longitudinales del desempeño estudiantil.

---

## 2. Diagrama Entidad-Relación (Mermaid)

```mermaid
erDiagram
    Carrera ||--o{ MallaCurricular : "tiene mallas"
    Carrera ||--o{ EvaluacionHistorica : "recibe evaluaciones"

    MallaCurricular }o--|| Carrera : "pertenece a"
    MallaCurricular ||--o{ ProgramaAsignatura : "contiene programas"
    MallaCurricular ||--o{ EvaluacionHistorica : "evaluada en"

    ProgramaAsignatura }o--|| MallaCurricular : "pertenece a"
    ProgramaAsignatura ||--|| Curso : "define a"

    Curso }o--|| ProgramaAsignatura : "derivado de"
    Curso ||--o{ SeccionCurso : "se dicta en"
    Curso ||--o{ RubricaVersionada : "es evaluado con"

    SeccionCurso }o--|| Curso : "pertenece a"
    SeccionCurso ||--o{ EvaluacionHistorica : "SeccionEvaluaciones"

    RubricaVersionada }o--|| Curso : "pertenece a"
    RubricaVersionada ||--o{ ItemCriterio : "contiene items"
    RubricaVersionada ||--o{ EvaluacionHistorica : "se aplica en"

    ItemCriterio }o--|| RubricaVersionada : "pertenece a"
    ItemCriterio ||--o{ DescriptorDesempeno : "describe niveles"
    ItemCriterio ||--o{ PuntajeItem : "recibe puntajes"

    DescriptorDesempeno }o--|| ItemCriterio : "pertenece a"

    EvaluacionHistorica }o--|| MallaCurricular : "referencia"
    EvaluacionHistorica }o--o| SeccionCurso : "referencia (opcional)"
    EvaluacionHistorica }o--|| RubricaVersionada : "usa"
    EvaluacionHistorica }o--|| Carrera : "pertenece a"
    EvaluacionHistorica ||--o{ PuntajeItem : "genera"

    PuntajeItem }o--|| EvaluacionHistorica : "pertenece a"
    PuntajeItem }o--|| ItemCriterio : "evalua"
```

### Leyenda de cardinalidad

| Notación Mermaid | Significado |
|---|---|
| `\|\| -- \|\|` | Uno a uno (obligatorio) |
| `\|\| -- o{` | Uno a muchos (lado "uno" obligatorio) |
| `}o -- \|\|` | Muchos a uno (FK obligatorio) |
| `}o -- o\|` | Muchos a uno (FK opcional / nullable) |

---

## 3. Detalle de Modelos

### 3.1 Carrera

**Tabla física:** `carreras`

Representa una carrera universitaria. El sistema está diseñado inicialmente para ICI e IEI, pero el campo `codigo` admite cualquier valor, incluyendo `ANONIMO` para evaluaciones sin contexto de carrera específico.

| Campo | Tipo Prisma | Tipo SQLite | Restricciones | Default | Descripción |
|---|---|---|---|---|---|
| `id` | `String @id` | `TEXT` | PK, UUID autogenerado | `uuid()` | Identificador único de la carrera |
| `codigo` | `String @unique` | `TEXT` | UNIQUE, Index | — | Código corto de la carrera (`ICI`, `IEI`, `ANONIMO`) |
| `nombre` | `String` | `TEXT` | NOT NULL | — | Nombre completo de la carrera |
| `descripcion` | `String?` | `TEXT` | Nullable | `null` | Descripción libre de la carrera |
| `perfilEgreso` | `String?` | `TEXT` | Nullable, JSON | `null` | Perfil de egreso como arreglo JSON de textos (ver §8.1) |
| `createdAt` | `DateTime` | `DATETIME` | NOT NULL | `now()` | Marca temporal de creación |
| `updatedAt` | `DateTime` | `DATETIME` | NOT NULL, auto-update | `now()` | Marca temporal de última modificación |

**Relaciones:**

| Nombre | Tipo | Target | Cardinalidad | Descripción |
|---|---|---|---|---|
| `mallas` | 1:N | `MallaCurricular` | Una carrera tiene muchas mallas | Estructura curricular de la carrera a lo largo del tiempo |
| `evaluaciones` | 1:N | `EvaluacionHistorica` | Una carrera recibe muchas evaluaciones | Todas las evaluaciones registradas para la carrera |

**Índices:**

| Nombre | Campos | Tipo | Justificación |
|---|---|---|---|
| implícito | `codigo` | UNIQUE | Garantiza que no existan dos carreras con el mismo código; usado como referencia rápida en descriptores |

---

### 3.2 MallaCurricular

**Tabla física:** `mallas_curriculares`

Una malla curricular representa la versión del plan de estudios vigente en un año determinado. Cada carrera puede tener múltiples mallas (históricas y vigentes), pero solo una debe marcarse como `esVigente = true` por carrera.

| Campo | Tipo Prisma | Tipo SQLite | Restricciones | Default | Descripción |
|---|---|---|---|---|---|
| `id` | `String @id` | `TEXT` | PK, UUID | `uuid()` | Identificador único de la malla |
| `carreraId` | `String` | `TEXT` | FK → `carreras.id`, NOT NULL | — | Referencia a la carrera a la que pertenece |
| `anioVersion` | `String` | `TEXT` | NOT NULL | — | Año de la versión de la malla (ej. `"2022"`) |
| `esVigente` | `Boolean` | `INTEGER` | NOT NULL | `true` | Indica si la malla está vigente actualmente |
| `createdAt` | `DateTime` | `DATETIME` | NOT NULL | `now()` | Marca temporal de creación |
| `updatedAt` | `DateTime` | `DATETIME` | NOT NULL, auto-update | `now()` | Marca temporal de última modificación |

**Relaciones:**

| Nombre | Tipo | Target | Cardinalidad | Descripción |
|---|---|---|---|---|
| `carrera` | N:1 | `Carrera` | Muchas mallas pertenecen a una carrera | Vinculación con la carrera |
| `programasAsignatura` | 1:N | `ProgramaAsignatura` | Una malla contiene muchos programas | Asignaturas que componen la malla |
| `evaluaciones` | 1:N | `EvaluacionHistorica` | Una malla recibe muchas evaluaciones | Evaluaciones registradas bajo esta malla |

> **Regla de negocio:** Solo una malla por carrera debe tener `esVigente = true`. Esta restricción debe aplicarse a nivel de aplicación, ya que SQLite no soporta partial unique indexes de forma nativa a través de Prisma.

---

### 3.3 ProgramaAsignatura

**Tabla física:** `programas_asignatura`

El programa de asignatura contiene los objetivos y contenidos de una asignatura dentro de una malla curricular. Es el nexo entre la estructura curricular (malla) y la instancia de dictado (curso).

| Campo | Tipo Prisma | Tipo SQLite | Restricciones | Default | Descripción |
|---|---|---|---|---|---|
| `id` | `String @id` | `TEXT` | PK, UUID | `uuid()` | Identificador único del programa |
| `mallaId` | `String` | `TEXT` | FK → `mallas_curriculares.id`, NOT NULL | — | Referencia a la malla curricular |
| `objetivosContenido` | `String` | `TEXT` | NOT NULL | — | Objetivos y contenidos del programa (texto libre) |
| `createdAt` | `DateTime` | `DATETIME` | NOT NULL | `now()` | Marca temporal de creación |
| `updatedAt` | `DateTime` | `DATETIME` | NOT NULL, auto-update | `now()` | Marca temporal de última modificación |

**Relaciones:**

| Nombre | Tipo | Target | Cardinalidad | Descripción |
|---|---|---|---|---|
| `malla` | N:1 | `MallaCurricular` | Muchos programas pertenecen a una malla | Vinculación con la malla curricular |
| `curso` | 1:1 | `Curso` | Un programa define exactamente un curso | Cada programa tiene un curso asociado de forma exclusiva |

---

### 3.4 Curso

**Tabla física:** `cursos`

Un curso es la entidad docente con código oficial. Se relaciona 1:1 con un programa de asignatura (el programa define *qué* se enseña, el curso define *quién* lo dicta y *cómo* se identifica).

| Campo | Tipo Prisma | Tipo SQLite | Restricciones | Default | Descripción |
|---|---|---|---|---|---|
| `id` | `String @id` | `TEXT` | PK, UUID | `uuid()` | Identificador único del curso |
| `programaAsignaturaId` | `String @unique` | `TEXT` | FK → `programas_asignatura.id`, UNIQUE, NOT NULL | — | Referencia al programa de asignatura (relación 1:1) |
| `codigoCurso` | `String` | `TEXT` | NOT NULL | — | Código oficial del curso (ej. `"IND-412"`) |
| `nombre` | `String` | `TEXT` | NOT NULL | — | Nombre del curso |
| `createdAt` | `DateTime` | `DATETIME` | NOT NULL | `now()` | Marca temporal de creación |
| `updatedAt` | `DateTime` | `DATETIME` | NOT NULL, auto-update | `now()` | Marca temporal de última modificación |

**Relaciones:**

| Nombre | Tipo | Target | Cardinalidad | Descripción |
|---|---|---|---|---|
| `programaAsignatura` | 1:1 | `ProgramaAsignatura` | Un curso se deriva de un programa | La relación 1:1 se implementa con FK única en el lado Curso |
| `secciones` | 1:N | `SeccionCurso` | Un curso tiene muchas secciones | Diferentes paralelos y periodos |
| `rubricas` | 1:N | `RubricaVersionada` | Un curso tiene muchas rúbricas | Rúbricas versionadas para evaluar el curso |

> **Nota de diseño:** La relación 1:1 se implementa colocando `@unique` en `programaAsignaturaId` del lado `Curso`. Esto significa que cada programa puede tener máximo un curso, cumpliendo la restricción de cardinalidad.

---

### 3.5 SeccionCurso

**Tabla física:** `secciones_curso`

Una sección representa una instancia de dictado específica: un curso, en un periodo académico y paralelo determinados. Permite vincular evaluaciones a un grupo de estudiantes concreto.

| Campo | Tipo Prisma | Tipo SQLite | Restricciones | Default | Descripción |
|---|---|---|---|---|---|
| `id` | `String @id` | `TEXT` | PK, UUID | `uuid()` | Identificador único de la sección |
| `cursoId` | `String` | `TEXT` | FK → `cursos.id`, NOT NULL | — | Referencia al curso |
| `periodoAcademico` | `String` | `TEXT` | NOT NULL | — | Periodo académico (ej. `"2026-1"`, `"2025-2"`) |
| `paralelo` | `String` | `TEXT` | NOT NULL | — | Número de paralelo (ej. `"1"`, `"2"`) |
| `createdAt` | `DateTime` | `DATETIME` | NOT NULL | `now()` | Marca temporal de creación |
| `updatedAt` | `DateTime` | `DATETIME` | NOT NULL, auto-update | `now()` | Marca temporal de última modificación |

**Relaciones:**

| Nombre | Tipo | Target | Cardinalidad | Descripción |
|---|---|---|---|---|
| `curso` | N:1 | `Curso` | Muchas secciones pertenecen a un curso | Vinculación con el curso |
| `SeccionEvaluaciones` | 1:N | `EvaluacionHistorica` | Una sección tiene muchas evaluaciones | Evaluaciones realizadas en esta sección. El nombre de la relación usa PascalCase para distinguirla de la relación `evaluaciones` de Carrera/Malla |

> **Convención de nombres:** La relación se nombra `SeccionEvaluaciones` (PascalCase) en el modelo `EvaluacionHistorica` para evitar colisiones con otros campos `evaluaciones` en modelos relacionados, ya que una evaluación puede estar vinculada a múltiples entidades (carrera, malla, sección, rúbrica).

---

### 3.6 RubricaVersionada

**Tabla física:** `rubricas_versionadas`

Una rúbrica versionada es el instrumento de evaluación compuesto por múltiples criterios (ítems). Soporta versionamiento: cuando se actualiza una rúbrica, se crea una nueva versión con fechas de vigencia y se desactiva la anterior.

| Campo | Tipo Prisma | Tipo SQLite | Restricciones | Default | Descripción |
|---|---|---|---|---|---|
| `id` | `String @id` | `TEXT` | PK, UUID | `uuid()` | Identificador único de la rúbrica |
| `cursoId` | `String` | `TEXT` | FK → `cursos.id`, NOT NULL | — | Referencia al curso evaluado |
| `titulo` | `String` | `TEXT` | NOT NULL | — | Título descriptivo de la rúbrica |
| `version` | `Int` | `INTEGER` | NOT NULL | `1` | Número de versión (incremental) |
| `fechaInicioValidez` | `DateTime` | `DATETIME` | NOT NULL | — | Fecha desde la cual la rúbrica está vigente |
| `fechaFinValidez` | `DateTime?` | `DATETIME` | Nullable | `null` | Fecha hasta la cual la rúbrica está vigente; `null` = vigente indefinidamente |
| `esActiva` | `Boolean` | `INTEGER` | NOT NULL | `true` | Indica si la rúbrica es la versión activa actualmente |
| `metadata` | `String?` | `TEXT` | Nullable, JSON | `null` | Metadatos adicionales en formato JSON (ver §8.3) |
| `createdAt` | `DateTime` | `DATETIME` | NOT NULL | `now()` | Marca temporal de creación |
| `updatedAt` | `DateTime` | `DATETIME` | NOT NULL, auto-update | `now()` | Marca temporal de última modificación |

**Relaciones:**

| Nombre | Tipo | Target | Cardinalidad | Descripción |
|---|---|---|---|---|
| `curso` | N:1 | `Curso` | Muchas rúbricas pertenecen a un curso | Vinculación con el curso |
| `items` | 1:N | `ItemCriterio` | Una rúbrica contiene muchos ítems | Criterios de evaluación de la rúbrica |
| `evaluaciones` | 1:N | `EvaluacionHistorica` | Una rúbrica se aplica en muchas evaluaciones | Evaluaciones que usan esta versión de rúbrica |

**Índices:**

| Nombre | Campos | Tipo | Justificación |
|---|---|---|---|
| compuesto | `[cursoId, esActiva, fechaInicioValidez]` | COMPOSITE INDEX | Optimiza la consulta "rúbrica activa de un curso en una fecha dada". Permite resolver rápidamente qué versión de rúbrica aplicar para una evaluación en curso, filtrando por curso, estado activo y rango de fechas. |

---

### 3.7 ItemCriterio

**Tabla física:** `items_criterio`

Un ítem de criterio es cada dimensión evaluativa dentro de una rúbrica. Define qué se evalúa, con qué ponderación y de qué tipo es (estructural o complementario).

| Campo | Tipo Prisma | Tipo SQLite | Restricciones | Default | Descripción |
|---|---|---|---|---|---|
| `id` | `String @id` | `TEXT` | PK, UUID | `uuid()` | Identificador único del ítem |
| `rubricaId` | `String` | `TEXT` | FK → `rubricas_versionadas.id`, ON DELETE CASCADE, NOT NULL | — | Referencia a la rúbrica (eliminación en cascada) |
| `nombre` | `String` | `TEXT` | NOT NULL | — | Nombre del criterio (ej. "Calidad del código") |
| `ponderacion` | `Float` | `REAL` | NOT NULL, rango [0.00–1.00] | — | Peso del criterio en la nota final. La suma de ponderaciones de todos los ítems de una rúbrica debe ser 1.00 |
| `tipo` | `String` | `TEXT` | NOT NULL, enum semántico | — | Tipo de criterio: `ESTRUCTURAL` (obligatorio, afecta nota) o `COMPLEMENTARIO` (informativo, puede no afectar nota) |
| `esExcluyente` | `Boolean` | `INTEGER` | NOT NULL | `false` | Si es `true`, un puntaje bajo en este ítem puede causar rechazo automático de la evaluación completa |
| `descripcion` | `String?` | `TEXT` | Nullable | `null` | Nota de contexto o explicación adicional del criterio |
| `minPalabras` | `Int?` | `INTEGER` | Nullable | `null` | Cantidad mínima de palabras esperada para este criterio (validación) |
| `maxPalabras` | `Int?` | `INTEGER` | Nullable | `null` | Cantidad máxima de palabras esperada para este criterio (validación) |
| `orden` | `Int` | `INTEGER` | NOT NULL | `0` | Posición de presentación del ítem dentro de la rúbrica |
| `createdAt` | `DateTime` | `DATETIME` | NOT NULL | `now()` | Marca temporal de creación |
| `updatedAt` | `DateTime` | `DATETIME` | NOT NULL, auto-update | `now()` | Marca temporal de última modificación |

**Relaciones:**

| Nombre | Tipo | Target | Cardinalidad | Descripción |
|---|---|---|---|---|
| `rubrica` | N:1 | `RubricaVersionada` | Muchos ítems pertenecen a una rúbrica | Vinculación con la rúbrica |
| `descriptores` | 1:N | `DescriptorDesempeno` | Un ítem tiene muchos descriptores | Descriptores de desempeño por nivel de nota |
| `puntajes` | 1:N | `PuntajeItem` | Un ítem recibe muchos puntajes | Puntajes asignados en evaluaciones |

**Índices:**

| Nombre | Campos | Tipo | Justificación |
|---|---|---|---|
| compuesto | `[rubricaId, ponderacion]` | COMPOSITE INDEX | Optimiza consultas que listan ítems de una rúbrica ordenados por ponderación. También permite detectar duplicados de ponderación dentro de una rúbrica. |

**Reglas de negocio:**

- La suma de `ponderacion` de todos los ítems de una misma rúbrica debe totalizar `1.00`. Esta restricción se valida a nivel de aplicación.
- Los campos `minPalabras` y `maxPalabras` permiten validar la extensión de las respuestas de los evaluadores en cada criterio.
- Si `esExcluyente = true` y el puntaje asignado está por debajo del umbral, la evaluación debe marcarse automáticamente como `RECHAZADO`.

---

### 3.8 DescriptorDesempeno

**Tabla física:** `descriptores_desempeno`

Los descriptores de desempeño definen qué significa cada nivel de nota (1 a 7) para un criterio específico, en un contexto de carrera y tipo de estudiante determinado. Esto permite que la misma rúbrica tenga descripciones adaptadas a ICI, IEI o ANONIMO, y a estudiantes genéricos (0) o de años específicos (1, 2).

| Campo | Tipo Prisma | Tipo SQLite | Restricciones | Default | Descripción |
|---|---|---|---|---|---|
| `id` | `String @id` | `TEXT` | PK, UUID | `uuid()` | Identificador único del descriptor |
| `itemId` | `String` | `TEXT` | FK → `items_criterio.id`, ON DELETE CASCADE, NOT NULL | — | Referencia al ítem de criterio (eliminación en cascada) |
| `notaNivel` | `Int` | `INTEGER` | NOT NULL, rango [1–7] | — | Nivel de nota que describe (escala chilena 1-7) |
| `etiqueta` | `String` | `TEXT` | NOT NULL | — | Etiqueta textual del nivel (ej. `"Excelente"`, `"Suficiente"`, `"Insuficiente"`) |
| `contextoCarrera` | `String` | `TEXT` | NOT NULL, enum semántico | — | Carrera a la que aplica: `ICI`, `IEI` o `ANONIMO` |
| `contextoEstudiantes` | `Int` | `INTEGER` | NOT NULL | — | Contexto de estudiantes: `0` = genérico (aplica a todos), `1` = primer año, `2` = segundo año |
| `bulletPoints` | `String` | `TEXT` | NOT NULL, JSON | — | Arreglo JSON de textos con los puntos de descripción del desempeño (ver §8.2) |
| `createdAt` | `DateTime` | `DATETIME` | NOT NULL | `now()` | Marca temporal de creación |
| `updatedAt` | `DateTime` | `DATETIME` | NOT NULL, auto-update | `now()` | Marca temporal de última modificación |

**Relaciones:**

| Nombre | Tipo | Target | Cardinalidad | Descripción |
|---|---|---|---|---|
| `item` | N:1 | `ItemCriterio` | Muchos descriptores pertenecen a un ítem | Vinculación con el criterio |

**Índices:**

| Nombre | Campos | Tipo | Justificación |
|---|---|---|---|
| compuesto | `[itemId, notaNivel, contextoCarrera, contextoEstudiantes]` | COMPOSITE UNIQUE INDEX | Garantiza unicidad: para un ítem, nivel de nota y contexto determinados, existe exactamente un descriptor. Esto previene duplicados y optimiza la búsqueda del descriptor adecuado durante la evaluación. |

**Semántica del contexto:**

| `contextoCarrera` | `contextoEstudiantes` | Significado |
|---|---|---|
| `ICI` | `0` | Descriptor genérico para Ingeniería Civil Informática |
| `ICI` | `1` | Descriptor para estudiantes de 1er año de ICI |
| `ICI` | `2` | Descriptor para estudiantes de 2do año de ICI |
| `IEI` | `0` | Descriptor genérico para Ingeniería de Ejecución Informática |
| `IEI` | `1` | Descriptor para estudiantes de 1er año de IEI |
| `IEI` | `2` | Descriptor para estudiantes de 2do año de IEI |
| `ANONIMO` | `0` | Descriptor genérico para evaluación anónima |

---

### 3.9 EvaluacionHistorica

**Tabla física:** `evaluaciones_historicas`

Registro principal de una evaluación. Cada evaluación está vinculada a un usuario (evaluador), una malla curricular, un año y semestre específicos, una rúbrica y una carrera. Opcionalmente puede estar asociada a una sección específica.

| Campo | Tipo Prisma | Tipo SQLite | Restricciones | Default | Descripción |
|---|---|---|---|---|---|
| `id` | `String @id` | `TEXT` | PK, UUID | `uuid()` | Identificador único de la evaluación |
| `usuario` | `String` | `TEXT` | NOT NULL | — | Identificador del evaluador (RUT, email o nombre de usuario) |
| `mallaId` | `String` | `TEXT` | FK → `mallas_curriculares.id`, NOT NULL | — | Referencia a la malla curricular bajo la cual se evalúa |
| `anio` | `Int` | `INTEGER` | NOT NULL | — | Año de la evaluación (ej. `2026`) |
| `semestre` | `Int` | `INTEGER` | NOT NULL | — | Semestre de la evaluación (`1` o `2`) |
| `seccionId` | `String?` | `TEXT` | FK → `secciones_curso.id`, Nullable | `null` | Referencia opcional a la sección; `null` si la evaluación no está vinculada a una sección específica |
| `rubricaId` | `String` | `TEXT` | FK → `rubricas_versionadas.id`, NOT NULL | — | Referencia a la rúbrica aplicada |
| `carreraId` | `String` | `TEXT` | FK → `carreras.id`, NOT NULL | — | Referencia a la carrera evaluada |
| `fechaRegistro` | `DateTime` | `DATETIME` | NOT NULL | `now()` | Fecha y hora en que se registró la evaluación |
| `cantidadEstudiantes` | `Int` | `INTEGER` | NOT NULL | `1` | Número de estudiantes evaluados (individual o grupal) |
| `nombreProyecto` | `String?` | `TEXT` | Nullable | `null` | Nombre del proyecto evaluado (si aplica) |
| `nombreEstudiante1` | `String?` | `TEXT` | Nullable | `null` | Nombre del primer estudiante |
| `nombreEstudiante2` | `String?` | `TEXT` | Nullable | `null` | Nombre del segundo estudiante (trabajo en pareja) |
| `estado` | `String` | `TEXT` | NOT NULL, enum semántico | `"EN_PROGRESO"` | Estado de la evaluación: `EN_PROGRESO`, `APROBADO` o `RECHAZADO` |
| `notaFinal` | `Float?` | `REAL` | Nullable | `null` | Nota final calculada; `null` si la evaluación aún no se completa |
| `observaciones` | `String?` | `TEXT` | Nullable | `null` | Observaciones generales del evaluador |
| `metadata` | `String?` | `TEXT` | Nullable, JSON | `null` | Metadatos adicionales en formato JSON (ver §8.3) |
| `createdAt` | `DateTime` | `DATETIME` | NOT NULL | `now()` | Marca temporal de creación |
| `updatedAt` | `DateTime` | `DATETIME` | NOT NULL, auto-update | `now()` | Marca temporal de última modificación |

**Relaciones:**

| Nombre | Tipo | Target | Cardinalidad | Descripción |
|---|---|---|---|---|
| `malla` | N:1 | `MallaCurricular` | Muchas evaluaciones referencian una malla | Vinculación curricular |
| `seccion` | N:1 | `SeccionCurso` | Muchas evaluaciones pueden referenciar una sección (opcional) | Vinculación con sección si aplica |
| `rubrica` | N:1 | `RubricaVersionada` | Muchas evaluaciones usan una rúbrica | Instrumento de evaluación utilizado |
| `carrera` | N:1 | `Carrera` | Muchas evaluaciones pertenecen a una carrera | Vinculación con la carrera |
| `puntajes` | 1:N | `PuntajeItem` | Una evaluación genera muchos puntajes | Puntajes por cada ítem de la rúbrica |

> ### 🔑 Clave Única Compuesta: `@@unique([usuario, mallaId, anio, semestre])`
>
> Esta restricción es **fundamental** para la integridad del sistema. Garantiza que **un evaluador (`usuario`) solo puede tener una evaluación por malla curricular, por año y por semestre**.
>
> **Significado de negocio:**
> - Un docente evalúa un proyecto/trabajo en el contexto de una malla curricular específica, en un periodo académico determinado.
> - No puede existir dos evaluaciones del mismo evaluador para la misma malla, año y semestre; esto previene duplicaciones accidentales.
> - La combinación `usuario + mallaId + anio + semestre` constituye el identificador natural de una evaluación dentro del sistema.
> - **Nota:** La `seccionId` NO forma parte de la clave única porque un evaluador podría no estar asignado a una sección específica, pero sí está obligado a una malla y periodo.

**Campos de estudiantes:**

| Escenario | `cantidadEstudiantes` | `nombreEstudiante1` | `nombreEstudiante2` |
|---|---|---|---|
| Evaluación individual | `1` | Obligatorio | `null` |
| Trabajo en pareja | `2` | Obligatorio | Obligatorio |
| Evaluación anónima | `1` o `2` | `null` | `null` |

**Estados de evaluación:**

| Estado | Significado | Transiciones válidas |
|---|---|---|
| `EN_PROGRESO` | Evaluación en curso, aún no completada | → `APROBADO` o `RECHAZADO` |
| `APROBADO` | Evaluación completada y aprobada | Terminal (no hay transiciones salientes) |
| `RECHAZADO` | Evaluación rechazada (por ítem excluyente u otra causa) | → `EN_PROGRESO` (si se permite corrección) |

---

### 3.10 PuntajeItem

**Tabla física:** `puntajes_item`

Cada registro representa la calificación asignada a un criterio específico dentro de una evaluación. La nota final de la evaluación se calcula como la suma ponderada de todos los puntajes.

| Campo | Tipo Prisma | Tipo SQLite | Restricciones | Default | Descripción |
|---|---|---|---|---|---|
| `id` | `String @id` | `TEXT` | PK, UUID | `uuid()` | Identificador único del puntaje |
| `evaluacionId` | `String` | `TEXT` | FK → `evaluaciones_historicas.id`, ON DELETE CASCADE, NOT NULL | — | Referencia a la evaluación (eliminación en cascada) |
| `itemId` | `String` | `TEXT` | FK → `items_criterio.id`, NOT NULL | — | Referencia al ítem de criterio evaluado |
| `notaAsignada` | `Float` | `REAL` | NOT NULL | — | Nota asignada al ítem (escala 1.0–7.0) |
| `observaciones` | `String?` | `TEXT` | Nullable | `null` | Observaciones específicas del evaluador para este criterio |
| `createdAt` | `DateTime` | `DATETIME` | NOT NULL | `now()` | Marca temporal de creación |
| `updatedAt` | `DateTime` | `DATETIME` | NOT NULL, auto-update | `now()` | Marca temporal de última modificación |

**Relaciones:**

| Nombre | Tipo | Target | Cardinalidad | Descripción |
|---|---|---|---|---|
| `evaluacion` | N:1 | `EvaluacionHistorica` | Muchos puntajes pertenecen a una evaluación | Vinculación con la evaluación |
| `item` | N:1 | `ItemCriterio` | Muchos puntajes referencian un ítem | Criterio que se está calificando |

**Cálculo de nota final:**

```
notaFinal = Σ (puntaje.notaAsignada × item.ponderacion)
```

Para cada `PuntajeItem` donde `puntaje.evaluacionId = evaluacion.id`, y su `item` correspondiente donde `item.rubricaId = evaluacion.rubricaId`.

---

## 4. Resumen de Relaciones

| Origen | Destino | Tipo | FK en Origen | Nombre relación (Origen→Destino) | Nombre relación (Destino→Origen) | On Delete |
|---|---|---|---|---|---|---|
| `MallaCurricular` | `Carrera` | N:1 | `carreraId` | `carrera` | `mallas` | RESTRICT |
| `ProgramaAsignatura` | `MallaCurricular` | N:1 | `mallaId` | `malla` | `programasAsignatura` | RESTRICT |
| `Curso` | `ProgramaAsignatura` | 1:1 | `programaAsignaturaId` (UNIQUE) | `programaAsignatura` | `curso` | RESTRICT |
| `SeccionCurso` | `Curso` | N:1 | `cursoId` | `curso` | `secciones` | RESTRICT |
| `RubricaVersionada` | `Curso` | N:1 | `cursoId` | `curso` | `rubricas` | RESTRICT |
| `ItemCriterio` | `RubricaVersionada` | N:1 | `rubricaId` | `rubrica` | `items` | **CASCADE** |
| `DescriptorDesempeno` | `ItemCriterio` | N:1 | `itemId` | `item` | `descriptores` | **CASCADE** |
| `EvaluacionHistorica` | `MallaCurricular` | N:1 | `mallaId` | `malla` | `evaluaciones` | RESTRICT |
| `EvaluacionHistorica` | `SeccionCurso` | N:1 | `seccionId` (nullable) | `seccion` | `SeccionEvaluaciones` | SET NULL |
| `EvaluacionHistorica` | `RubricaVersionada` | N:1 | `rubricaId` | `rubrica` | `evaluaciones` | RESTRICT |
| `EvaluacionHistorica` | `Carrera` | N:1 | `carreraId` | `carrera` | `evaluaciones` | RESTRICT |
| `PuntajeItem` | `EvaluacionHistorica` | N:1 | `evaluacionId` | `evaluacion` | `puntajes` | **CASCADE** |
| `PuntajeItem` | `ItemCriterio` | N:1 | `itemId` | `item` | `puntajes` | RESTRICT |

---

## 5. Índices y Restricciones de Unicidad

### 5.1 Índices simples (implícitos por PK/FK)

Prisma crea automáticamente índices para:
- Todas las claves primarias (`@id`)
- Todas las claves foráneas (campos con `@relation`)
- Campos marcados con `@unique`

### 5.2 Índices explícitos

| Modelo | Campos | Tipo | Justificación de negocio |
|---|---|---|---|
| `Carrera` | `codigo` | UNIQUE | Código de carrera como identificador natural; evita duplicados |
| `Curso` | `programaAsignaturaId` | UNIQUE | Garantiza la relación 1:1 entre programa y curso |
| `RubricaVersionada` | `[cursoId, esActiva, fechaInicioValidez]` | COMPOSITE INDEX | Optimiza búsqueda de rúbrica activa para un curso en una fecha dada |
| `ItemCriterio` | `[rubricaId, ponderacion]` | COMPOSITE INDEX | Optimiza listado de ítems por rúbrica ordenados por ponderación |
| `DescriptorDesempeno` | `[itemId, notaNivel, contextoCarrera, contextoEstudiantes]` | COMPOSITE UNIQUE | Garantiza que existe exactamente un descriptor por combinación ítem+nota+contexto |
| `EvaluacionHistorica` | `[usuario, mallaId, anio, semestre]` | COMPOSITE UNIQUE | **Clave de negocio**: un evaluador, una malla, un periodo = una evaluación |

### 5.3 Justificación detallada de índices compuestos

#### `RubricaVersionada: [cursoId, esActiva, fechaInicioValidez]`

**Consulta optimizada:**
```sql
SELECT * FROM rubricas_versionadas
WHERE cursoId = ? AND esActiva = true AND fechaInicioValidez <= ?
ORDER BY fechaInicioValidez DESC
LIMIT 1;
```
Esta consulta se ejecuta cada vez que se inicia una evaluación para determinar qué versión de rúbrica aplicar. Sin el índice, SQLite realizaría un escaneo completo de la tabla.

#### `ItemCriterio: [rubricaId, ponderacion]`

**Consulta optimizada:**
```sql
SELECT * FROM items_criterio
WHERE rubricaId = ?
ORDER BY ponderacion DESC;
```
Permite listar los criterios de una rúbrica ordenados por su peso relativo, facilitando la visualización jerárquica.

#### `DescriptorDesempeno: [itemId, notaNivel, contextoCarrera, contextoEstudiantes]`

**Consulta optimizada:**
```sql
SELECT * FROM descriptores_desempeno
WHERE itemId = ? AND notaNivel = ? AND contextoCarrera = ? AND contextoEstudiantes = ?;
```
Esta es la consulta más frecuente durante la evaluación: dado un ítem, un nivel de nota y un contexto, obtener el descriptor apropiado. La restricción UNIQUE evita que existan descriptores duplicados para la misma combinación.

#### `EvaluacionHistorica: [usuario, mallaId, anio, semestre]`

**Consulta optimizada:**
```sql
SELECT * FROM evaluaciones_historicas
WHERE usuario = ? AND mallaId = ? AND anio = ? AND semestre = ?;
```
Verifica si ya existe una evaluación para el evaluador en el periodo y malla especificados. Es la consulta de validación previa al inicio de una evaluación.

---

## 6. Reglas de Integridad de Datos

### 6.1 Eliminación en cascada (CASCADE)

Se aplica **CASCADE** en las siguientes relaciones para mantener consistencia cuando se elimina un registro padre:

| Relación | Padre | Hijo | Justificación |
|---|---|---|---|
| `RubricaVersionada` → `ItemCriterio` | Rúbrica eliminada | Todos sus ítems se eliminan | Un ítem sin rúbrica no tiene sentido |
| `ItemCriterio` → `DescriptorDesempeno` | Ítem eliminado | Todos sus descriptores se eliminan | Un descriptor sin ítem no tiene sentido |
| `EvaluacionHistorica` → `PuntajeItem` | Evaluación eliminada | Todos sus puntajes se eliminan | Un puntaje sin evaluación no tiene sentido |

### 6.2 Restricción (RESTRICT)

Por defecto, Prisma aplica `RESTRICT` en las demás relaciones. Esto significa que **no se puede eliminar un registro padre si tiene registros hijos dependientes**. Las eliminaciones deben hacerse en orden: primero los hijos, luego los padres.

Entidades con dependientes RESTRICT:
- `Carrera` → no se puede eliminar si tiene mallas o evaluaciones
- `MallaCurricular` → no se puede eliminar si tiene programas o evaluaciones
- `Curso` → no se puede eliminar si tiene secciones o rúbricas
- `SeccionCurso` → no se puede eliminar si tiene evaluaciones
- `RubricaVersionada` → no se puede eliminar si tiene evaluaciones (aunque sus ítems se eliminan en cascada)
- `ItemCriterio` → no se puede eliminar si tiene puntajes

### 6.3 SET NULL

| Relación | Comportamiento | Justificación |
|---|---|---|
| `EvaluacionHistorica.seccionId` → `SeccionCurso` | Si se elimina la sección, `seccionId` se establece en `null` | La evaluación sigue siendo válida sin la referencia a la sección; la sección es información complementaria |

### 6.4 Reglas de nulabilidad

| Campo | Nullable | Razón |
|---|---|---|
| `Carrera.descripcion` | ✅ | Descripción opcional |
| `Carrera.perfilEgreso` | ✅ | Puede no estar definido inicialmente |
| `MallaCurricular` — todos los campos | ❌ | Todos obligatorios |
| `ProgramaAsignatura` — todos los campos | ❌ | Todos obligatorios |
| `Curso` — todos los campos | ❌ | Todos obligatorios |
| `SeccionCurso` — todos los campos | ❌ | Todos obligatorios |
| `RubricaVersionada.fechaFinValidez` | ✅ | `null` = vigente indefinidamente |
| `RubricaVersionada.metadata` | ✅ | Metadatos opcionales |
| `ItemCriterio.descripcion` | ✅ | Nota de contexto opcional |
| `ItemCriterio.minPalabras` | ✅ | Validación opcional |
| `ItemCriterio.maxPalabras` | ✅ | Validación opcional |
| `DescriptorDesempeno` — ningún campo | ❌ | Todos obligatorios (incluido `bulletPoints`) |
| `EvaluacionHistorica.seccionId` | ✅ | La sección es opcional |
| `EvaluacionHistorica.nombreProyecto` | ✅ | Puede no haber proyecto |
| `EvaluacionHistorica.nombreEstudiante1` | ✅ | Evaluación anónima |
| `EvaluacionHistorica.nombreEstudiante2` | ✅ | Trabajo individual o anónimo |
| `EvaluacionHistorica.notaFinal` | ✅ | `null` si está en progreso |
| `EvaluacionHistorica.observaciones` | ✅ | Observaciones opcionales |
| `EvaluacionHistorica.metadata` | ✅ | Metadatos opcionales |
| `PuntajeItem.observaciones` | ✅ | Observaciones opcionales |

---

## 7. Convenciones de Campos JSON

Los campos JSON en SQLite se almacenan como `TEXT` y se serializan/deserializan mediante `JSON.stringify()` / `JSON.parse()`. A continuación se detallan los esquemas esperados.

### 7.1 `Carrera.perfilEgreso`

**Tipo:** Arreglo de textos (string array)  
**Nullable:** Sí  
**Esquema:**

```typescript
type PerfilEgreso = string[] | null;

// Ejemplo:
[
  "Diseñar y desarrollar soluciones informáticas innovadoras",
  "Aplicar metodologías de ingeniería de software",
  "Gestionar proyectos tecnológicos con responsabilidad ética"
]
```

**Uso:** Define las competencias esperadas al egresar de la carrera. Se utiliza como contexto para la generación de descriptores de desempeño y la alineación de rúbricas con el perfil profesional.

### 7.2 `DescriptorDesempeno.bulletPoints`

**Tipo:** Arreglo de textos (string array)  
**Nullable:** No (siempre debe contener al menos un elemento)  
**Esquema:**

```typescript
type BulletPoints = string[];

// Ejemplo:
[
  "El estudiante demuestra dominio completo del framework",
  "Implementa patrones de diseño apropiados sin errores",
  "Documenta el código de manera exhaustiva y clara",
  "Aplica principios SOLID en todo el proyecto"
]
```

**Uso:** Lista de puntos específicos que describen el nivel de desempeño esperado para la combinación de criterio + nota + contexto. Cada bullet point es una afirmación verificable sobre el trabajo del estudiante.

### 7.3 `RubricaVersionada.metadata` / `EvaluacionHistorica.metadata`

**Tipo:** Objeto JSON flexible  
**Nullable:** Sí  
**Esquema genérico:**

```typescript
type Metadata = Record<string, unknown> | null;

// Ejemplo para RubricaVersionada.metadata:
{
  "creadoPor": "profesor.garcia@universidad.cl",
  "aprobadoPor": "director.departamento@universidad.cl",
  "motivoVersion": "Actualización por cambio en malla 2024",
  "tags": ["examen", "proyecto-final", "escritura"]
}

// Ejemplo para EvaluacionHistorica.metadata:
{
  "ipRegistro": "192.168.1.100",
  "navegador": "Chrome/120.0",
  "tiempoEvaluacion": 1847,  // segundos
  "fueCorregido": true,
  "correccionOriginalId": "uuid-de-evaluacion-original"
}
```

**Uso:** Campo de extensibilidad para almacenar información adicional sin modificar el esquema. No se usa para consultas estructuradas; si un campo necesita ser consultable, debe promoverse a columna propia.

---

## 8. Esquema Prisma Completo (Referencia)

A continuación se presenta el esquema Prisma completo para replicación directa:

```prisma
generator client {
  provider = "prisma-client-js"
}

datasource db {
  provider = "sqlite"
  url      = env("DATABASE_URL")
}

model Carrera {
  id            String   @id @default(uuid())
  codigo        String   @unique
  nombre        String
  descripcion   String?
  perfilEgreso  String?  /// JSON: string[]
  createdAt     DateTime @default(now())
  updatedAt     DateTime @updatedAt

  mallas       MallaCurricular[]
  evaluaciones EvaluacionHistorica[]
}

model MallaCurricular {
  id          String   @id @default(uuid())
  carreraId   String
  anioVersion String
  esVigente   Boolean  @default(true)
  createdAt   DateTime @default(now())
  updatedAt   DateTime @updatedAt

  carrera             Carrera              @relation(fields: [carreraId], references: [id])
  programasAsignatura ProgramaAsignatura[]
  evaluaciones        EvaluacionHistorica[]
}

model ProgramaAsignatura {
  id                   String   @id @default(uuid())
  mallaId              String
  objetivosContenido   String
  createdAt            DateTime @default(now())
  updatedAt            DateTime @updatedAt

  malla MallaCurricular @relation(fields: [mallaId], references: [id])
  curso Curso?
}

model Curso {
  id                    String   @id @default(uuid())
  programaAsignaturaId  String   @unique
  codigoCurso           String
  nombre                String
  createdAt             DateTime @default(now())
  updatedAt             DateTime @updatedAt

  programaAsignatura ProgramaAsignatura @relation(fields: [programaAsignaturaId], references: [id])
  secciones          SeccionCurso[]
  rubricas           RubricaVersionada[]
}

model SeccionCurso {
  id               String   @id @default(uuid())
  cursoId          String
  periodoAcademico String
  paralelo         String
  createdAt        DateTime @default(now())
  updatedAt        DateTime @updatedAt

  curso                Curso                @relation(fields: [cursoId], references: [id])
  SeccionEvaluaciones  EvaluacionHistorica[]
}

model RubricaVersionada {
  id                  String    @id @default(uuid())
  cursoId             String
  titulo              String
  version             Int       @default(1)
  fechaInicioValidez  DateTime
  fechaFinValidez     DateTime?
  esActiva            Boolean   @default(true)
  metadata            String?   /// JSON: Record<string, unknown>
  createdAt           DateTime  @default(now())
  updatedAt           DateTime  @updatedAt

  curso       Curso              @relation(fields: [cursoId], references: [id])
  items       ItemCriterio[]
  evaluaciones EvaluacionHistorica[]

  @@index([cursoId, esActiva, fechaInicioValidez])
}

model ItemCriterio {
  id            String   @id @default(uuid())
  rubricaId     String
  nombre        String
  ponderacion   Float
  tipo          String   /// ESTRUCTURAL | COMPLEMENTARIO
  esExcluyente  Boolean  @default(false)
  descripcion   String?
  minPalabras   Int?
  maxPalabras   Int?
  orden         Int      @default(0)
  createdAt     DateTime @default(now())
  updatedAt     DateTime @updatedAt

  rubrica     RubricaVersionada     @relation(fields: [rubricaId], references: [id], onDelete: Cascade)
  descriptores DescriptorDesempeno[]
  puntajes    PuntajeItem[]

  @@index([rubricaId, ponderacion])
}

model DescriptorDesempeno {
  id                  String   @id @default(uuid())
  itemId              String
  notaNivel           Int      /// 1-7
  etiqueta            String
  contextoCarrera     String   /// ICI | IEI | ANONIMO
  contextoEstudiantes Int      /// 0=genérico, 1, 2
  bulletPoints        String   /// JSON: string[]
  createdAt           DateTime @default(now())
  updatedAt           DateTime @updatedAt

  item ItemCriterio @relation(fields: [itemId], references: [id], onDelete: Cascade)

  @@unique([itemId, notaNivel, contextoCarrera, contextoEstudiantes])
}

model EvaluacionHistorica {
  id                  String    @id @default(uuid())
  usuario             String
  mallaId             String
  anio                Int
  semestre            Int
  seccionId           String?
  rubricaId           String
  carreraId           String
  fechaRegistro       DateTime  @default(now())
  cantidadEstudiantes Int       @default(1)
  nombreProyecto      String?
  nombreEstudiante1   String?
  nombreEstudiante2   String?
  estado              String    @default("EN_PROGRESO") /// EN_PROGRESO | APROBADO | RECHAZADO
  notaFinal           Float?
  observaciones       String?
  metadata            String?   /// JSON: Record<string, unknown>
  createdAt           DateTime  @default(now())
  updatedAt           DateTime  @updatedAt

  malla    MallaCurricular     @relation(fields: [mallaId], references: [id])
  seccion  SeccionCurso?       @relation(fields: [seccionId], references: [id])
  rubrica  RubricaVersionada   @relation(fields: [rubricaId], references: [id])
  carrera  Carrera             @relation(fields: [carreraId], references: [id])
  puntajes PuntajeItem[]

  @@unique([usuario, mallaId, anio, semestre])
}

model PuntajeItem {
  id            String   @id @default(uuid())
  evaluacionId  String
  itemId        String
  notaAsignada  Float
  observaciones String?
  createdAt     DateTime @default(now())
  updatedAt     DateTime @updatedAt

  evaluacion EvaluacionHistorica @relation(fields: [evaluacionId], references: [id], onDelete: Cascade)
  item       ItemCriterio        @relation(fields: [itemId], references: [id])
}
```

---

## 9. Convenciones Generales

### 9.1 Identificadores

- Todos los IDs son UUID v4 autogenerados (`@default(uuid())`).
- No se usan IDs auto-incrementales para evitar enumeración y mejorar la seguridad.

### 9.2 Marcas temporales

- Todos los modelos incluyen `createdAt` (inicializado con `now()`) y `updatedAt` (actualizado automáticamente con `@updatedAt`).
- `EvaluacionHistorica.fechaRegistro` es adicional a las marcas estándar y representa el momento de la evaluación, que puede diferir del momento de creación del registro.

### 9.3 Enumeraciones semánticas

Las enumeraciones se modelan como `String` (no como `enum` de Prisma) para máxima flexibilidad en SQLite. Los valores válidos se documentan aquí y se validan a nivel de aplicación:

| Modelo | Campo | Valores válidos |
|---|---|---|
| `ItemCriterio` | `tipo` | `"ESTRUCTURAL"`, `"COMPLEMENTARIO"` |
| `DescriptorDesempeno` | `contextoCarrera` | `"ICI"`, `"IEI"`, `"ANONIMO"` |
| `EvaluacionHistorica` | `estado` | `"EN_PROGRESO"`, `"APROBADO"`, `"RECHAZADO"` |

### 9.4 Escala de notas

- La escala de notas chilena se usa en todo el sistema: **1.0 (mínimo) a 7.0 (máximo)**.
- La nota de aprobación es **4.0**.
- Los niveles discretos en `DescriptorDesempeno.notaNivel` usan enteros 1–7.
- Los puntajes en `PuntajeItem.notaAsignada` y `EvaluacionHistorica.notaFinal` admiten decimales.

---

## 10. Diagrama de Ciclo de Vida de una Evaluación

```mermaid
stateDiagram-v2
    [*] --> EN_PROGRESO: Inicio de evaluación

    EN_PROGRESO --> APROBADO: Todos los ítems evaluados\nNota final ≥ 4.0\nSin ítems excluyentes fallidos
    EN_PROGRESO --> RECHAZADO: Ítem excluyente fallido\no nota final < 4.0

    RECHAZADO --> EN_PROGRESO: Corrección permitida

    APROBADO --> [*]: Registro archivado
```

---

> **Fin del documento.** Este documento permite a un desarrollador replicar completamente la base de datos EvalUA desde cero, incluyendo la estructura de tablas, relaciones, índices, restricciones y convenciones de datos.
