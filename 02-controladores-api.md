# Documentación de Controladores API — EvalUA

> Especificación de ingeniería completa de todos los endpoints HTTP del sistema EvalUA.
> Este documento permite a un desarrollador replicar la API desde cero sin ambigüedades.

---

## Tabla de Contenidos

1. [Convenciones Generales](#convenciones-generales)
2. [POST /api/seed](#post-apispeed)
3. [GET/POST /api/carreras](#getpost-apicarreras)
4. [GET/PUT/DELETE /api/carreras/[id]](#getputdelete-apicarrerasid)
5. [GET/POST /api/cursos](#getpost-apicursos)
6. [GET /api/cursos/[id]](#get-apicursosid)
7. [GET /api/mallas](#get-apimallas)
8. [GET/POST /api/secciones](#getpost-apisecciones)
9. [GET/POST /api/rubricas](#getpost-apirubricas)
10. [GET/PUT /api/rubricas/[id]](#getput-apirubricasid)
11. [POST /api/rubricas/[id]/clonar](#post-apirubricasidclonar)
12. [GET/POST /api/evaluaciones](#getpost-apievaluaciones)
13. [GET /api/evaluaciones/[id]](#get-apievaluacionesid)
14. [POST /api/evaluaciones/calcular](#post-apievaluacionescalcular)
15. [GET /api/analytics](#get-apianalytics)
16. [Apéndice A: Tipos compartidos](#apéndice-a-tipos-compartidos)
17. [Apéndice B: Integración DDD](#apéndice-b-integración-ddd)
18. [Apéndice C: Códigos de error](#apéndice-c-códigos-de-error)

---

## Convenciones Generales

| Aspecto | Convención |
|---|---|
| **Framework** | Next.js 16 App Router — Route Handlers (`route.ts`) |
| **Formato de respuesta** | JSON (`application/json`) |
| **IDs** | UUID v4 generados con `crypto.randomUUID()` |
| **Paginación** | No implementada — los endpoints GET retornan todos los registros |
| **Ordenamiento por defecto** | `createdAt: 'desc'` (más recientes primero) |
| **Fechas** | ISO 8601 (`YYYY-MM-DDTHH:mm:ss.sssZ`) |
| **Validación de entrada** | Manual en cada Route Handler (no se usa Zod/Joi) |
| **Base de datos** | SQLite vía Prisma ORM |
| **Notas** | Escala 1.0–7.0, aprobación ≥ 4.0 |

### Estructura de error estándar

```typescript
interface ApiError {
  error: string   // Mensaje legible en español
  details?: string // Solo presente en errores 500 con contexto adicional
}
```

---

## POST /api/seed

Ejecuta el pipeline ETL completo para poblar la base de datos desde un archivo HTML de rúbrica. Elimina **todos** los datos existentes antes de insertar.

### Descripción del flujo

1. **EXTRACT**: Lee `upload/rubrica_proyecto_ingenieria_v3.html` y lo parsea con `parseRubricaHtmlFile()`.
2. **CLEAN**: Elimina todos los registros en orden inverso de dependencia (`puntajeItem → evaluacionHistorica → descriptorDesempeno → itemCriterio → rubricaVersionada → seccionCurso → curso → programaAsignatura → mallaCurricular → carrera`).
3. **TRANSFORM & LOAD**: Crea las entidades en orden de dependencia:
   - 2 Carreras (ICI, IEI)
   - 2 MallasCurriculares (una por carrera, `anioVersion: "2022"`, `esVigente: true`)
   - 2 ProgramasAsignatura (uno por malla)
   - 1 Curso (`IND-412`, vinculado al primer programa)
   - 2 Secciones (`2026-1`, paralelos `1` y `2`)
   - 1 RubricaVersionada con todos los items y descriptores extraídos del HTML
   - 7 Evaluaciones de demostración (diversos escenarios: aprobado, rechazado gatekeeper, alerta cascada, en progreso, borderline, rechazado por nota, excelente)

### Request

```http
POST /api/seed
Content-Type: application/json
```

Sin cuerpo de petición ni parámetros.

### Response

#### 200 — Éxito

```typescript
interface SeedResult {
  message: string  // "Base de datos poblada exitosamente via ETL desde HTML"
  data: {
    carreras: { count: number; ids: string[] }
    mallas: { count: number; ids: string[] }
    programas: { count: number; ids: string[] }
    cursos: { count: number; ids: string[] }
    secciones: { count: number; ids: string[] }
    rubricas: {
      count: number
      ids: string[]
      itemsCount: number
      descriptorsCount: number
    }
    evaluaciones: { count: number }
    etl: {
      source: string   // Ruta absoluta del archivo HTML
      extracted: {
        items: number
        descriptors: number
        carreras: number
        metadataFields: number
      }
    }
  }
}
```

#### 500 — Error

```typescript
{ error: "Error poblando base de datos", details: string }
```

### Reglas de negocio

| Regla | Detalle |
|---|---|
| Destrucción total | Se eliminan **todos** los registros de todas las tablas antes de insertar. No es idempotente de forma parcial. |
| Archivo requerido | El archivo `upload/rubrica_proyecto_ingenieria_v3.html` debe existir en el directorio raíz del proyecto. Si no existe, lanza error 500. |
| Demo evaluaciones | Se crean exactamente 7 evaluaciones con escenarios predefinidos (ver código fuente para detalle de cada escenario). |
| Perfil de egreso | Se almacena como `JSON.stringify(perfilEgreso[])` en el campo `perfilEgreso` de texto. |
| Cálculo de nota final | Para evaluaciones completadas (no `EN_PROGRESO`), la nota final se calcula como `Σ(nota_i × ponderacion_i)`. Evaluaciones `EN_PROGRESO` tienen `notaFinal: null`. |

### Notas de integración DDD

| Componente | Rol |
|---|---|
| `parseRubricaHtmlFile()` | Función ETL en `src/lib/etl/parse-rubrica-html.ts`. Parsea el HTML con Cheerio y retorna `EtlRubrica`. |
| Prisma directo | No utiliza repositorios DDD ni servicios de aplicación. Opera directamente con `db` (Prisma Client) para maximizar control del seeding. |

---

## GET/POST /api/carreras

### GET — Listar todas las carreras

Retorna todas las carreras con conteos de relaciones.

```http
GET /api/carreras
```

#### Parámetros de consulta

Ninguno.

#### Response 200

```typescript
interface CarreraListItem {
  id: string
  codigo: string        // Único, ej: "ICI", "IEI"
  nombre: string
  descripcion: string | null
  perfilEgreso: string  // JSON stringificado
  createdAt: string
  updatedAt: string
  _count: {
    mallas: number
    evaluaciones: number
  }
}[]
```

#### Ordenamiento

`createdAt` descendente.

---

### POST — Crear carrera

```http
POST /api/carreras
Content-Type: application/json
```

#### Cuerpo de la petición

| Campo | Tipo | Requerido | Restricciones | Descripción |
|---|---|---|---|---|
| `codigo` | `string` | **Sí** | Único (case-sensitive) | Código de la carrera, ej: `"ICI"`, `"IEI"` |
| `nombre` | `string` | **Sí** | — | Nombre completo de la carrera |
| `descripcion` | `string` | No | — | Descripción breve del enfoque de la carrera |
| `perfilEgreso` | `string \| string[]` | **Sí** | — | Perfil de egreso. Si es `string[]`, se serializa a JSON automáticamente |

#### Response 201

```typescript
interface CarreraCreated {
  id: string
  codigo: string
  nombre: string
  descripcion: string | null
  perfilEgreso: string  // Siempre JSON stringificado
  createdAt: string
  updatedAt: string
}
```

#### Response 400

```typescript
{ error: "codigo, nombre y perfilEgreso son requeridos" }
```

#### Response 409

```typescript
{ error: "Ya existe una carrera con código \"ICI\"" }
```

#### Response 500

```typescript
{ error: "Error al crear carrera" }
```

### Reglas de negocio

| Regla | Detalle |
|---|---|
| Unicidad de código | Se verifica con `findUnique({ where: { codigo } })` antes de crear. Retorna 409 si ya existe. |
| Serialización de perfilEgreso | Si el cuerpo envía un array, se convierte con `JSON.stringify()`. Si es string, se almacena directamente. |

---

## GET/PUT/DELETE /api/carreras/[id]

### GET — Obtener carrera por ID

```http
GET /api/carreras/{id}
```

#### Parámetros de ruta

| Parámetro | Tipo | Descripción |
|---|---|---|
| `id` | `string` (UUID) | Identificador único de la carrera |

#### Response 200

```typescript
interface CarreraDetail {
  id: string
  codigo: string
  nombre: string
  descripcion: string | null
  perfilEgreso: string
  createdAt: string
  updatedAt: string
  mallas: {
    id: string
    carreraId: string
    anioVersion: string
    esVigente: boolean
    createdAt: string
    updatedAt: string
    programasAsignatura: {
      id: string
      mallaId: string
      objetivosContenido: string
      createdAt: string
      updatedAt: string
    }[]
  }[]
  evaluaciones: EvaluacionHistorica[]
}
```

#### Response 404

```typescript
{ error: "Carrera no encontrada" }
```

---

### PUT — Actualizar carrera

```http
PUT /api/carreras/{id}
Content-Type: application/json
```

#### Cuerpo de la petición

| Campo | Tipo | Requerido | Restricciones | Descripción |
|---|---|---|---|---|
| `codigo` | `string` | No | Único si se cambia | Nuevo código de la carrera |
| `nombre` | `string` | No | — | Nuevo nombre |
| `descripcion` | `string` | No | — | Nueva descripción (puede ser `null` para limpiar) |
| `perfilEgreso` | `string \| string[]` | No | — | Nuevo perfil de egreso. Se serializa a JSON si es array |

#### Response 200

Retorna la carrera actualizada (mismo esquema que `CarreraCreated`).

#### Response 404

```typescript
{ error: "Carrera no encontrada" }
```

#### Response 409

```typescript
{ error: "Ya existe una carrera con código \"XXX\"" }
```

### Reglas de negocio

| Regla | Detalle |
|---|---|
| Verificación de existencia | Se busca la carrera antes de actualizar. 404 si no existe. |
| Unicidad de código solo si cambia | Solo se verifica unicidad del `codigo` si es diferente al actual. |
| Actualización parcial | Solo se incluyen en el `data` los campos que estén definidos en el body (no `undefined`). |

---

### DELETE — Eliminar carrera

```http
DELETE /api/carreras/{id}
```

#### Response 200

```typescript
{ message: "Carrera eliminada correctamente" }
```

#### Response 404

```typescript
{ error: "Carrera no encontrada" }
```

### Reglas de negocio

| Regla | Detalle |
|---|---|
| Verificación previa | Se verifica existencia antes de eliminar. |
| Eliminación en cascada | Prisma elimina en cascada las relaciones configuradas con `onDelete: Cascade`. Para carreras, las evaluaciones y mallas asociadas también se eliminan si la FK tiene cascade. **Precaución**: verificar el schema Prisma para relaciones sin cascade — puede fallar con error de integridad referencial si hay registros dependientes. |

---

## GET/POST /api/cursos

### GET — Listar cursos

```http
GET /api/cursos?carreraId={carreraId}
```

#### Parámetros de consulta

| Parámetro | Tipo | Requerido | Descripción |
|---|---|---|---|
| `carreraId` | `string` (UUID) | No | Filtra cursos cuya malla pertenece a esta carrera |

#### Response 200

```typescript
interface CursoListItem {
  id: string
  programaAsignaturaId: string
  codigoCurso: string   // ej: "IND-412"
  nombre: string        // ej: "Proyecto de Ingeniería"
  createdAt: string
  updatedAt: string
  programaAsignatura: {
    id: string
    mallaId: string
    objetivosContenido: string
    malla: {
      id: string
      carreraId: string
      anioVersion: string
      esVigente: boolean
      carrera: {
        id: string
        codigo: string
        nombre: string
        // ...campos de Carrera
      }
    }
  }
  _count: {
    secciones: number
    rubricas: number
  }
}[]
```

---

### POST — Crear curso

```http
POST /api/cursos
Content-Type: application/json
```

#### Cuerpo de la petición

| Campo | Tipo | Requerido | Restricciones | Descripción |
|---|---|---|---|---|
| `programaAsignaturaId` | `string` (UUID) | **Sí** | Debe existir en BD | ID del programa de asignatura al que pertenece |
| `codigoCurso` | `string` | **Sí** | — | Código del curso, ej: `"IND-412"` |
| `nombre` | `string` | **Sí** | — | Nombre del curso |

#### Response 201

Retorna el curso creado con `programaAsignatura→malla→carrera` incluidos.

```typescript
interface CursoCreated {
  id: string
  programaAsignaturaId: string
  codigoCurso: string
  nombre: string
  createdAt: string
  updatedAt: string
  programaAsignatura: {
    id: string
    mallaId: string
    objetivosContenido: string
    malla: {
      id: string
      carreraId: string
      carrera: { id: string; codigo: string; nombre: string; /* ... */ }
    }
  }
}
```

#### Response 400

```typescript
{ error: "programaAsignaturaId, codigoCurso y nombre son requeridos" }
```

#### Response 404

```typescript
{ error: "Programa de asignatura no encontrado" }
```

### Reglas de negocio

| Regla | Detalle |
|---|---|
| Validación de FK | Se verifica que `programaAsignaturaId` exista antes de crear. Retorna 404 si no existe. |
| Relación 1:1 | Un `ProgramaAsignatura` tiene como máximo un `Curso` (relación `@unique` en `programaAsignaturaId`). |

---

## GET /api/cursos/[id]

### GET — Obtener curso por ID

```http
GET /api/cursos/{id}
```

#### Parámetros de ruta

| Parámetro | Tipo | Descripción |
|---|---|---|
| `id` | `string` (UUID) | Identificador único del curso |

#### Response 200

```typescript
interface CursoDetail {
  id: string
  programaAsignaturaId: string
  codigoCurso: string
  nombre: string
  createdAt: string
  updatedAt: string
  programaAsignatura: {
    id: string
    mallaId: string
    objetivosContenido: string
    malla: {
      id: string
      carreraId: string
      carrera: { id: string; codigo: string; nombre: string; /* ... */ }
    }
  }
  secciones: {
    id: string
    cursoId: string
    periodoAcademico: string
    paralelo: string
    createdAt: string
    updatedAt: string
  }[]  // ordenados por periodoAcademico DESC
  rubricas: {
    id: string
    cursoId: string
    titulo: string
    version: number
    esActiva: boolean
    // ...
  }[]  // ordenados por version DESC
}
```

#### Response 404

```typescript
{ error: "Curso no encontrado" }
```

---

## GET /api/mallas

### GET — Listar mallas curriculares

```http
GET /api/mallas?carreraId={carreraId}
```

#### Parámetros de consulta

| Parámetro | Tipo | Requerido | Descripción |
|---|---|---|---|
| `carreraId` | `string` (UUID) | No | Filtra mallas por carrera |

#### Response 200

```typescript
interface MallaListItem {
  id: string
  carreraId: string
  anioVersion: string
  esVigente: boolean
  createdAt: string
  updatedAt: string
  carrera: {
    id: string
    codigo: string
    nombre: string
  }
  _count: {
    evaluaciones: number
  }
}[]
```

#### Ordenamiento

`anioVersion` descendente.

### Notas

- Este endpoint solo soporta GET. No existen endpoints POST/PUT/DELETE para mallas.
- La creación de mallas se realiza a través del endpoint de seed.

---

## GET/POST /api/secciones

### GET — Listar secciones

```http
GET /api/secciones?cursoId={cursoId}&periodoAcademico={periodoAcademico}
```

#### Parámetros de consulta

| Parámetro | Tipo | Requerido | Descripción |
|---|---|---|---|
| `cursoId` | `string` (UUID) | No | Filtra secciones por curso |
| `periodoAcademico` | `string` | No | Filtra por periodo académico, ej: `"2026-1"` |

#### Response 200

```typescript
interface SeccionListItem {
  id: string
  cursoId: string
  periodoAcademico: string
  paralelo: string
  createdAt: string
  updatedAt: string
  curso: {
    id: string
    codigoCurso: string
    nombre: string
    programaAsignatura: {
      id: string
      mallaId: string
      malla: {
        id: string
        carreraId: string
        carrera: { id: string; codigo: string; nombre: string; /* ... */ }
      }
    }
  }
  _count: {
    evaluaciones: number
  }
}[]
```

#### Ordenamiento

Primario: `periodoAcademico` descendente. Secundario: `paralelo` ascendente.

---

### POST — Crear sección

```http
POST /api/secciones
Content-Type: application/json
```

#### Cuerpo de la petición

| Campo | Tipo | Requerido | Restricciones | Descripción |
|---|---|---|---|---|
| `cursoId` | `string` (UUID) | **Sí** | Debe existir en BD | ID del curso al que pertenece la sección |
| `periodoAcademico` | `string` | **Sí** | — | Periodo académico, ej: `"2026-1"` |
| `paralelo` | `string` | **Sí** | — | Número de paralelo, ej: `"1"`, `"2"` |

#### Response 201

```typescript
interface SeccionCreated {
  id: string
  cursoId: string
  periodoAcademico: string
  paralelo: string
  createdAt: string
  updatedAt: string
  curso: { id: string; codigoCurso: string; nombre: string; /* ... */ }
}
```

#### Response 400

```typescript
{ error: "cursoId, periodoAcademico y paralelo son requeridos" }
```

#### Response 404

```typescript
{ error: "Curso no encontrado" }
```

### Reglas de negocio

| Regla | Detalle |
|---|---|
| Validación de FK | Se verifica que `cursoId` exista. Retorna 404 si no existe. |

---

## GET/POST /api/rubricas

### GET — Listar rúbricas

```http
GET /api/rubricas?cursoId={cursoId}&esActiva={esActiva}
```

#### Parámetros de consulta

| Parámetro | Tipo | Requerido | Descripción |
|---|---|---|---|
| `cursoId` | `string` (UUID) | No | Filtra rúbricas por curso |
| `esActiva` | `string` (`"true"` \| `"false"`) | No | Filtra por estado activo. Si no se especifica, retorna todas |

> **Nota**: `esActiva` se evalúa como string. Cualquier valor que no sea `"true"` se interpreta como filtro inactivo o se omite. El parámetro solo filtra si está explícitamente presente en la URL.

#### Response 200

```typescript
interface RubricaListItem {
  id: string
  cursoId: string
  titulo: string
  version: number
  fechaInicioValidez: string
  fechaFinValidez: string | null
  esActiva: boolean
  metadata: string | null
  createdAt: string
  updatedAt: string
  curso: {
    id: string
    codigoCurso: string
    nombre: string
  }
  _count: {
    items: number
    evaluaciones: number
  }
}[]
```

#### Ordenamiento

`version` descendente.

---

### POST — Crear rúbrica (DDD)

```http
POST /api/rubricas
Content-Type: application/json
```

Crea una rúbrica utilizando el servicio de aplicación `RubricaApplicationService.crearRubrica()` del dominio DDD.

#### Cuerpo de la petición

| Campo | Tipo | Requerido | Restricciones | Descripción |
|---|---|---|---|---|
| `cursoId` | `string` (UUID) | **Sí** | Debe existir en BD | ID del curso al que pertenece la rúbrica |
| `titulo` | `string` | **Sí** | — | Título de la rúbrica |
| `version` | `number` | No | Default: última versión + 1 | Número de versión |
| `items` | `ItemInput[]` | No | Default: `[]` | Array de items de criterio |
| `metadata` | `object` | No | — | Metadatos adicionales (no se pasa al servicio DDD actualmente, pero existe en el DTO) |

#### Esquema de `ItemInput`

| Campo | Tipo | Requerido | Restricciones | Descripción |
|---|---|---|---|---|
| `nombre` | `string` | **Sí** | — | Nombre del criterio |
| `ponderacion` | `number` | **Sí** | 0–1, Σ items debe sumar 1.0 | Peso relativo del ítem |
| `tipo` | `string` | No | Default: `"ESTRUCTURAL"` | `"ESTRUCTURAL"` o `"COMPLEMENTARIO"` |
| `esExcluyente` | `boolean` | No | Default: `false` | Si es true y nota < 4.0, el proyecto se rechaza |
| `descripcion` | `string` | No | — | Nota de contexto para el evaluador |
| `minPalabras` | `number` | No | — | Extensión mínima en palabras |
| `maxPalabras` | `number` | No | — | Extensión máxima en palabras |
| `orden` | `number` | No | Default: índice del array | Posición ordinal del ítem |
| `descriptores` | `DescriptorInput[]` | No | — | Descriptores de desempeño por nivel |

#### Esquema de `DescriptorInput`

| Campo | Tipo | Requerido | Restricciones | Descripción |
|---|---|---|---|---|
| `notaNivel` | `number` | **Sí** | 1–7 | Nivel de nota que describe |
| `etiqueta` | `string` | **Sí** | — | Etiqueta del nivel, ej: `"Excelente"` |
| `contextoCarrera` | `string` | **Sí** | `"ICI"`, `"IEI"`, `"ANONIMO"` | Contexto de carrera del descriptor |
| `contextoEstudiantes` | `number` | **Sí** | `0` (genérico), `1`, `2` | Cantidad de estudiantes que aplica |
| `bulletPoints` | `string[] \| string` | **Sí** | Si es string, se parsea como JSON | Lista de criterios del nivel |

#### Response 201

Retorna la rúbrica creada con `items→descriptores` (ordenados por `orden` ASC), `curso` y `_count`.

```typescript
interface RubricaCreated {
  id: string
  cursoId: string
  titulo: string
  version: number
  fechaInicioValidez: string
  fechaFinValidez: string | null
  esActiva: boolean
  metadata: string | null
  createdAt: string
  updatedAt: string
  items: {
    id: string
    rubricaId: string
    nombre: string
    ponderacion: number
    tipo: string
    esExcluyente: boolean
    descripcion: string | null
    minPalabras: number | null
    maxPalabras: number | null
    orden: number
    descriptores: {
      id: string
      itemId: string
      notaNivel: number
      etiqueta: string
      contextoCarrera: string
      contextoEstudiantes: number
      bulletPoints: string  // JSON stringificado
    }[]
  }[]
  curso: { id: string; codigoCurso: string; nombre: string }
  _count: { items: number; evaluaciones: number }
}
```

#### Response 400

```typescript
{ error: "cursoId y titulo son requeridos" }
```

#### Response 404

```typescript
{ error: "Curso no encontrado" }
```

### Reglas de negocio

| Regla | Detalle |
|---|---|
| Validación de FK | Se verifica que `cursoId` exista antes de crear. |
| Auto-versionado | Si `version` no se proporciona, se busca la última versión para ese curso y se incrementa en 1. |
| Validación de ponderaciones | La entidad de dominio `RubricaVersionada.establecerItems()` valida que Σ ponderaciones = 1.0 (tolerancia ±0.001). Lanza error si no cumple. |
| Valores default | `tipo` default = `"ESTRUCTURAL"`, `esExcluyente` default = `false`. |

### Notas de integración DDD

| Componente | Ruta | Rol |
|---|---|---|
| `RubricaApplicationService.crearRubrica()` | `src/application/services/rubrica-application-service.ts` | Orquesta la creación usando entidades de dominio |
| `RubricaVersionada.create()` | `src/domain/entities/rubrica-versionada.ts` | Factory method de la entidad raíz |
| `ItemCriterio.create()` | `src/domain/entities/item-criterio.ts` | Factory method para items |
| `DescriptorDesempeno.create()` | `src/domain/entities/descriptor-desempeno.ts` | Factory method para descriptores |
| `PrismaRubricaRepository` | `src/infrastructure/repositories/prisma-rubrica-repository.ts` | Implementación concreta del repositorio |
| `PrismaEvaluacionRepository` | `src/infrastructure/repositories/prisma-evaluacion-repository.ts` | Requerido por constructor del servicio de aplicación |

**Flujo**: `Route Handler → RubricaApplicationService.crearRubrica(dto) → RubricaVersionada.create() → ItemCriterio.create() × N → Repository.save() → Re-fetch Prisma con includes`

---

## GET/PUT /api/rubricas/[id]

### GET — Obtener rúbrica por ID

```http
GET /api/rubricas/{id}
```

#### Parámetros de ruta

| Parámetro | Tipo | Descripción |
|---|---|---|
| `id` | `string` (UUID) | Identificador único de la rúbrica |

#### Response 200

```typescript
interface RubricaDetail {
  id: string
  cursoId: string
  titulo: string
  version: number
  fechaInicioValidez: string
  fechaFinValidez: string | null
  esActiva: boolean
  metadata: string | null
  createdAt: string
  updatedAt: string
  curso: { id: string; codigoCurso: string; nombre: string }
  items: {
    id: string
    rubricaId: string
    nombre: string
    ponderacion: number
    tipo: string
    esExcluyente: boolean
    descripcion: string | null
    minPalabras: number | null
    maxPalabras: number | null
    orden: number
    descriptores: {
      id: string
      itemId: string
      notaNivel: number
      etiqueta: string
      contextoCarrera: string
      contextoEstudiantes: number
      bulletPoints: string  // JSON stringificado
    }[]  // ordenados por contextoCarrera ASC, contextoEstudiantes ASC, notaNivel ASC
  }[]  // ordenados por orden ASC
}
```

#### Response 404

```typescript
{ error: "Rúbrica no encontrada" }
```

---

### PUT — Actualizar rúbrica (dual: DDD o Prisma directo)

```http
PUT /api/rubricas/{id}
Content-Type: application/json
```

Este endpoint tiene **dos modos de operación** dependiendo de si se envían items:

1. **Con items** → Flujo DDD completo (nueva versión, desactivación de la anterior, evento de dominio).
2. **Sin items** → Actualización simple de propiedades vía Prisma directo.

#### Cuerpo de la petición

| Campo | Tipo | Requerido | Restricciones | Descripción |
|---|---|---|---|---|
| `titulo` | `string` | No | — | Nuevo título |
| `esActiva` | `boolean` | No | — | Estado activo |
| `fechaFinValidez` | `string \| null` | No | ISO 8601 o `null` para limpiar | Fecha de fin de validez |
| `items` | `ItemInput[]` | No | Si existe y tiene length > 0, activa flujo DDD | Nuevos items de criterio |
| `motivo` | `string` | No | Solo relevante con items | Motivo del cambio curricular |

> Si se envía `items` con al menos un elemento, se ejecuta el flujo de cambio curricular DDD. Los campos `titulo`, `esActiva`, `fechaFinValidez` se ignoran en el flujo DDD (se usan los del body o los de la rúbrica existente).

#### Response 200

Retorna la rúbrica resultante con `items→descriptores` incluidos.

**Modo DDD**: Retorna la **nueva** rúbrica creada (la versión incrementada).

**Modo Prisma directo**: Retorna la rúbrica actualizada.

#### Response 404

```typescript
{ error: "Rúbrica no encontrada" }
```

### Reglas de negocio

| Regla | Detalle |
|---|---|
| Detección de modo | `if (items && Array.isArray(items) && items.length > 0)` → DDD, sino → Prisma directo |
| Validación de ponderaciones (DDD) | `RubricaVersionada.establecerItems()` valida Σ = 1.0 |
| No DELETE | No existe endpoint DELETE para rúbricas. Se desactivan mediante `esActiva: false` o creación de nueva versión. |

### Notas de integración DDD (modo items)

| Componente | Rol |
|---|---|
| `RubricaApplicationService.actualizarRubricaPorCambioCurricular(cursoId, dto)` | Orquesta: clona la rúbrica activa, establece nuevos items, desactiva la original, publica evento |
| `RubricaVersionada.clonarParaNuevaVersion(titulo)` | Clona la entidad con versión incrementada, copia items sin descriptores |
| `RubricaVersionada.desactivar()` | Establece `esActiva = false` y `fechaFinValidez = new Date()` |
| `RubricaModificadaEvent` | Evento de dominio con `{ rubricaId, cursoId, versionAnterior, versionNueva, motivo }` |

**Flujo DDD completo**:
```
Route Handler
  → Busca rúbrica existente
  → RubricaApplicationService.actualizarRubricaPorCambioCurricular(cursoId, dto)
    → rubricaRepo.findActivaByCursoId(cursoId)
    → rubricaActual.clonarParaNuevaVersion(titulo)
    → ItemCriterio.create() × N (nuevos items)
    → nuevaRubrica.establecerItems(items)
    → rubricaActual.desactivar()
    → rubricaRepo.update(rubricaActual)  // desactiva original
    → rubricaRepo.save(nuevaRubrica)      // guarda nueva versión
    → new RubricaModificadaEvent(...)     // evento de dominio
  → Re-fetch Prisma con rich includes
```

---

## POST /api/rubricas/[id]/clonar

Clona una rúbrica existente creando una nueva versión activa. La rúbrica original se desactiva.

```http
POST /api/rubricas/{id}/clonar
Content-Type: application/json
```

#### Parámetros de ruta

| Parámetro | Tipo | Descripción |
|---|---|---|
| `id` | `string` (UUID) | ID de la rúbrica a clonar |

#### Cuerpo de la petición

| Campo | Tipo | Requerido | Restricciones | Descripción |
|---|---|---|---|---|
| `titulo` | `string` | No | Default: título original | Nuevo título para la versión clonada |

#### Response 201

Retorna la nueva rúbrica clonada con `items→descriptores` incluidos.

```typescript
interface RubricaClonada {
  id: string          // Nuevo ID
  cursoId: string
  titulo: string      // Nuevo título o el original
  version: number     // versión original + 1
  fechaInicioValidez: string  // Fecha actual (nueva)
  fechaFinValidez: string | null  // null (activa)
  esActiva: boolean   // true
  metadata: string | null
  createdAt: string
  updatedAt: string
  items: {
    id: string        // Nuevos IDs para cada item
    rubricaId: string // ID de la nueva rúbrica
    nombre: string
    ponderacion: number
    tipo: string
    esExcluyente: boolean
    descripcion: string | null
    minPalabras: number | null
    maxPalabras: number | null
    orden: number
    descriptores: {
      id: string
      itemId: string
      notaNivel: number
      etiqueta: string
      contextoCarrera: string
      contextoEstudiantes: number
      bulletPoints: string
    }[]
  }[]
}
```

#### Response 404

```typescript
{ error: "Rúbrica no encontrada" }
```

### Reglas de negocio

| Regla | Detalle |
|---|---|
| Versión incrementada | La nueva rúbrica tiene `version = original.version + 1`. |
| Original desactivada | Se llama `original.desactivar()` que establece `esActiva = false` y `fechaFinValidez = now()`. |
| Items clonados | Los items se clonan con nuevos IDs pero conservan nombre, ponderación, tipo, esExcluyente, descripcion, minPalabras, maxPalambres, orden. **Los descriptores NO se clonan** (el método `clonarParaNuevaVersion` solo clona items). |
| Nueva rúbrica activa | La nueva versión se crea con `esActiva = true` y `fechaInicioValidez = now()`. |

### Notas de integración DDD

| Componente | Rol |
|---|---|
| `PrismaRubricaRepository` | Carga y persiste las entidades de dominio |
| `RubricaVersionada.clonarParaNuevaVersion(titulo?)` | Método de la entidad que encapsula la lógica de clonación |
| `RubricaVersionada.desactivar()` | Desactiva la rúbrica original |

**Flujo**:
```
Route Handler
  → rubricaRepo.findById(id)
  → original.clonarParaNuevaVersion(titulo || undefined)
  → original.desactivar()
  → rubricaRepo.update(original)
  → rubricaRepo.save(nuevaRubrica)
  → Re-fetch Prisma con rich includes
```

---

## GET/POST /api/evaluaciones

### GET — Listar evaluaciones

```http
GET /api/evaluaciones?seccionId={seccionId}&carreraId={carreraId}&estado={estado}&usuario={usuario}&mallaId={mallaId}&anio={anio}&semestre={semestre}
```

#### Parámetros de consulta

| Parámetro | Tipo | Requerido | Descripción |
|---|---|---|---|
| `seccionId` | `string` (UUID) | No | Filtra por sección |
| `carreraId` | `string` (UUID) | No | Filtra por carrera |
| `estado` | `string` | No | Filtra por estado: `"EN_PROGRESO"`, `"APROBADO"`, `"RECHAZADO"` |
| `usuario` | `string` | No | Filtra por usuario evaluador |
| `mallaId` | `string` (UUID) | No | Filtra por malla curricular |
| `anio` | `number` | No | Filtra por año (se parsea con `parseInt()`) |
| `semestre` | `number` | No | Filtra por semestre (se parsea con `parseInt()`) |

> Todos los filtros son combinables (AND lógico).

#### Response 200

```typescript
interface EvaluacionListItem {
  id: string
  usuario: string
  mallaId: string
  anio: number
  semestre: number
  seccionId: string | null
  rubricaId: string
  carreraId: string
  fechaRegistro: string
  cantidadEstudiantes: number
  nombreProyecto: string | null
  nombreEstudiante1: string | null
  nombreEstudiante2: string | null
  estado: string        // "EN_PROGRESO" | "APROBADO" | "RECHAZADO"
  notaFinal: number | null
  observaciones: string | null
  metadata: string | null
  createdAt: string
  updatedAt: string
  seccion: {
    id: string
    periodoAcademico: string
    paralelo: string
    curso: { id: string; codigoCurso: string; nombre: string }
  }
  malla: {
    id: string
    carreraId: string
    carrera: { id: string; codigo: string; nombre: string }
  }
  rubrica: { id: string; titulo: string; version: number }
  carrera: { id: string; codigo: string; nombre: string }
  puntajes: {
    id: string
    evaluacionId: string
    itemId: string
    notaAsignada: number
    observaciones: string | null
    item: { id: string; nombre: string; ponderacion: number; orden: number }
  }[]
}[]
```

#### Ordenamiento

`fechaRegistro` descendente.

---

### POST — Crear evaluación (dual: DDD o Prisma directo)

```http
POST /api/evaluaciones
Content-Type: application/json
```

Al igual que PUT de rúbricas, este endpoint tiene **dos modos de operación**:

1. **Con puntajes** → Flujo DDD completo con estrategia de evaluación (`RubricaApplicationService.evaluarProyectoAlumno()`). Calcula nota final, aplica reglas gatekeeper/cascada, y guarda la evaluación en estado `APROBADO` o `RECHAZADO`.
2. **Sin puntajes** → Creación simple en estado `EN_PROGRESO` vía Prisma directo.

#### Cuerpo de la petición

| Campo | Tipo | Requerido | Restricciones | Descripción |
|---|---|---|---|---|
| `usuario` | `string` | **Sí** | — | Identificador del evaluador |
| `mallaId` | `string` (UUID) | **Sí** | Debe existir | ID de la malla curricular |
| `anio` | `number` | **Sí** | — | Año de la evaluación |
| `semestre` | `number` | **Sí** | 1 o 2 | Semestre |
| `rubricaId` | `string` (UUID) | **Sí** | Debe existir | ID de la rúbrica utilizada |
| `carreraId` | `string` (UUID) | **Sí** | Debe existir | ID de la carrera |
| `seccionId` | `string` (UUID) | No | — | ID de la sección (opcional) |
| `cantidadEstudiantes` | `number` | No | Default: 1 | Cantidad de estudiantes del proyecto |
| `observaciones` | `string` | No | — | Observaciones generales |
| `nombreProyecto` | `string` | No | — | Título del proyecto |
| `nombreEstudiante1` | `string` | No | — | Nombre del primer estudiante |
| `nombreEstudiante2` | `string` | No | — | Nombre del segundo estudiante |
| `puntajes` | `PuntajeInput[]` | No | Si existe y length > 0 → flujo DDD | Puntajes por item |

#### Esquema de `PuntajeInput`

| Campo | Tipo | Requerido | Restricciones | Descripción |
|---|---|---|---|---|
| `itemId` | `string` (UUID) | **Sí** | Debe existir en la rúbrica | ID del item de criterio |
| `notaAsignada` | `number` | **Sí** | 1.0–7.0 | Nota asignada al item |
| `observaciones` | `string` | No | — | Observaciones del puntaje |

#### Response 201

Retorna la evaluación creada con includes ricos.

**Modo DDD** (con puntajes):
```typescript
interface EvaluacionCreatedDDD {
  id: string
  usuario: string
  // ... todos los campos de EvaluacionHistorica
  estado: "APROBADO" | "RECHAZADO"  // Determinado por la estrategia
  notaFinal: number                  // Calculada
  puntajes: {
    id: string
    evaluacionId: string
    itemId: string
    notaAsignada: number
    observaciones: string | null
    item: { id: string; nombre: string; ponderacion: number; orden: number }
  }[]
  rubrica: { id: string; titulo: string; version: number }
  seccion: { id: string; periodoAcademico: string; paralelo: string } | null
  malla: { id: string; carreraId: string; carrera: { id: string; codigo: string; nombre: string } }
  carrera: { id: string; codigo: string; nombre: string }
}
```

**Modo Prisma** (sin puntajes):
Mismo esquema pero con `estado: "EN_PROGRESO"` y `notaFinal: null`.

#### Response 400

```typescript
{ error: "usuario, mallaId, anio, semestre, rubricaId y carreraId son requeridos" }
```

#### Response 404 (modo Prisma)

```typescript
{ error: "Rúbrica no encontrada" }
// o
{ error: "Carrera no encontrada" }
```

### Reglas de negocio

| Regla | Detalle |
|---|---|
| Restricción única | El schema Prisma define `@@unique([usuario, mallaId, anio, semestre])` — un usuario solo puede tener una evaluación por malla/año/semestre. Si se viola, Prisma lanza error (retorna 500). |
| Nota final calculada (DDD) | Se calcula mediante `EvaluacionEstandarStrategy` con las reglas de gatekeeper, cascada y ponderación normal. |
| Estado automático (DDD) | `APROBADO` si `notaFinal >= 4.0`, `RECHAZADO` si `< 4.0`. Gatekeeper fuerza `RECHAZADO` con nota 1.0. |
| Modo sin puntajes | Se verifica existencia de rubrica y carrera antes de crear. |

### Notas de integración DDD (modo con puntajes)

| Componente | Rol |
|---|---|
| `RubricaApplicationService.evaluarProyectoAlumno(dto)` | Orquesta la evaluación completa |
| `EvaluacionHistorica.create(params)` | Crea la entidad en estado `EN_PROGRESO` |
| `Nota.create(valor)` | Value object que valida rango 1.0–7.0 |
| `evaluacion.registrarPuntaje(itemId, nota, obs)` | Registra cada puntaje en la entidad |
| `evaluacion.calcularNotaFinal(strategy, rubrica.items)` | Ejecuta la estrategia y determina estado |
| `EvaluacionEstandarStrategy.calcular()` | Implementa las 3 reglas: Gatekeeper → Cascada → Normal |
| `PrismaRubricaRepository` / `PrismaEvaluacionRepository` | Persistencia |

**Flujo DDD completo**:
```
Route Handler
  → RubricaApplicationService.evaluarProyectoAlumno(dto)
    → rubricaRepo.findById(rubricaId)           // Carga rúbrica
    → EvaluacionHistorica.create(params)          // Crea entidad
    → Nota.create(nota) × N                       // Crea value objects
    → evaluacion.registrarPuntaje() × N           // Registra puntajes
    → EvaluacionEstandarStrategy                  // Instancia estrategia
    → evaluacion.calcularNotaFinal(strategy, items) // Calcula nota + estado
    → strategy.getAlerts()                        // Obtiene alertas
    → evaluacion.establecerMetadata({ alerts })   // Guarda alertas
    → evaluacionRepo.save(evaluacion)             // Persiste
  → Re-fetch Prisma con rich includes
```

---

## GET /api/evaluaciones/[id]

### GET — Obtener evaluación por ID

```http
GET /api/evaluaciones/{id}
```

#### Parámetros de ruta

| Parámetro | Tipo | Descripción |
|---|---|---|
| `id` | `string` (UUID) | Identificador único de la evaluación |

#### Response 200

```typescript
interface EvaluacionDetail {
  id: string
  usuario: string
  mallaId: string
  anio: number
  semestre: number
  seccionId: string | null
  rubricaId: string
  carreraId: string
  fechaRegistro: string
  cantidadEstudiantes: number
  nombreProyecto: string | null
  nombreEstudiante1: string | null
  nombreEstudiante2: string | null
  estado: string
  notaFinal: number | null
  observaciones: string | null
  metadata: string | null
  createdAt: string
  updatedAt: string
  seccion: {
    id: string
    periodoAcademico: string
    paralelo: string
    curso: { id: string; codigoCurso: string; nombre: string }
  } | null
  rubrica: {
    id: string
    titulo: string
    version: number
    items: {
      id: string
      nombre: string
      ponderacion: number
      tipo: string
      esExcluyente: boolean
      orden: number
      descriptores: {
        id: string
        notaNivel: number
        etiqueta: string
        contextoCarrera: string
        contextoEstudiantes: number
        bulletPoints: string
      }[]
    }[]  // ordenados por orden ASC
  }
  carrera: { id: string; codigo: string; nombre: string }
  puntajes: {
    id: string
    evaluacionId: string
    itemId: string
    notaAsignada: number
    observaciones: string | null
    item: {
      id: string
      nombre: string
      ponderacion: number
      tipo: string
      esExcluyente: boolean
      orden: number
    }
  }[]  // ordenados por item.orden ASC
}
```

#### Response 404

```typescript
{ error: "Evaluación no encontrada" }
```

### Notas

- La rúbrica se incluye completa con items y descriptores, lo que permite al frontend mostrar el detalle completo de la evaluación sin llamadas adicionales.
- Los puntajes se ordenan por `item.orden` ascendente para corresponder con el orden lógico de los criterios.

---

## POST /api/evaluaciones/calcular

Calcula (o recalcula) la nota final de una evaluación existente usando la estrategia de dominio `EvaluacionEstandarStrategy`. Actualiza la evaluación en la base de datos con la nota calculada, el estado y los metadatos.

```http
POST /api/evaluaciones/calcular
Content-Type: application/json
```

#### Cuerpo de la petición

| Campo | Tipo | Requerido | Restricciones | Descripción |
|---|---|---|---|---|
| `evaluacionId` | `string` (UUID) | **Sí** | Debe existir, debe tener puntajes | ID de la evaluación a calcular |

#### Response 200

```typescript
interface CalcularResult {
  notaFinal: number             // Nota final calculada (1.0–7.0)
  estado: string                // "APROBADO" o "RECHAZADO"
  reglaAplicada: string         // "GATEKEEPER" | "CASCADA" | "PONDERACION_NORMAL"
  alertas: {
    tipo: "ALERTA_COHERENCIA"
    descripcion: string
    itemBajo?: {
      orden: number
      nombre: string
      nota: number
    }
    itemsAltos?: {
      orden: number
      nombre: string
      nota: number
    }[]
  } | null                      // null si no hay alerta de cascada
  desglose: {
    itemNombre: string
    orden: number
    ponderacion: number
    notaAsignada: number
    notaPonderada: number       // Redondeado a 2 decimales
  }[]
  evaluacion: {
    id: string
    usuario: string
    mallaId: string
    anio: number
    semestre: number
    seccionId: string | null
    rubricaId: string
    carreraId: string
    estado: string
    notaFinal: number | null
    observaciones: string | null
    metadata: string | null     // JSON stringificado con reglaAplicada, desglose, alerts
    fechaRegistro: string
    createdAt: string
    updatedAt: string
    puntajes: {
      id: string
      evaluacionId: string
      itemId: string
      notaAsignada: number
      observaciones: string | null
    }[]
  }
}
```

#### Response 400

```typescript
{ error: "evaluacionId es requerido" }
// o
{ error: "La evaluación no tiene puntajes registrados" }
```

#### Response 404

```typescript
{ error: "Evaluación no encontrada" }
// o
{ error: "Rúbrica no encontrada" }
```

### Reglas de negocio

| Regla | Detalle |
|---|---|
| Puntajes requeridos | La evaluación debe tener al menos un puntaje registrado. Si no, retorna 400. |
| Efecto secundario | **Modifica la evaluación en la base de datos**. Actualiza `notaFinal`, `estado`, y `metadata` con regla aplicada, desglose y alertas. |
| Determinación de regla | Se evalúan en orden: (1) si hay alerta GATEKEEPER → `"GATEKEEPER"`, (2) si hay alerta CASCADE → `"CASCADA"`, (3) si ninguna → `"PONDERACION_NORMAL"`. |
| Gatekeeper | Si un item con `esExcluyente = true` tiene nota < 4.0, se retorna nota 1.0 y estado RECHAZADO. |
| Cascada | Si el item 3 (orden 2) tiene nota < 4.0 pero los items metodológicos (4, 5, 6) tienen promedio ≥ 5.5, se genera alerta de incoherencia. La nota se calcula normalmente (no se modifica), pero se registra la alerta. |
| Normal | Σ(nota_i × ponderacion_i), acotado al rango [1.0, 7.0]. |

### Notas de integración DDD

| Componente | Rol |
|---|---|
| `EvaluacionEstandarStrategy` | Implementa `IEvaluacionStrategy.calcular(puntajes, criterios)` |
| `evaluacion.calcularNotaFinal(strategy, rubrica.items)` | Delegación de la entidad al strategy |
| `strategy.getAlerts()` | Obtiene alertas generadas durante el cálculo |
| `evaluacion.establecerMetadata(metadata)` | Actualiza metadata de la entidad |
| `PrismaEvaluacionRepository.update()` | Persiste los cambios |
| `PrismaRubricaRepository.findById()` | Carga items de criterio de la rúbrica |

**Flujo**:
```
Route Handler
  → evalRepo.findById(evaluacionId)           // Carga evaluación
  → rubricaRepo.findById(evaluacion.rubricaId) // Carga rúbrica
  → new EvaluacionEstandarStrategy()
  → evaluacion.calcularNotaFinal(strategy, rubrica.items)
  → strategy.getAlerts()
  → Construye metadata con regla, desglose, alertas
  → evaluacion.establecerMetadata(metadata)
  → evalRepo.update(evaluacion)               // Persiste
  → Construye CalcularResult para respuesta
```

### Detalle de las reglas de la estrategia `EvaluacionEstandarStrategy`

```
┌─────────────────────────────────────────────────────────┐
│  REGLA 1: GATEKEEPER                                    │
│  Si item.esExcluyente && puntaje < 4.0                  │
│  → notaFinal = 1.0, estado = RECHAZADO                  │
│  → Alerta tipo GATEKEEPER                               │
├─────────────────────────────────────────────────────────┤
│  REGLA 2: PRINCIPIO DE CASCADA                          │
│  Si item[2] (orden 3) < 4.0                             │
│  && promedio(items[3,4,5]) >= 5.5                       │
│  → notaFinal = cálculo normal (NO se modifica)          │
│  → Alerta tipo CASCADE (incoherencia sospechosa)        │
├─────────────────────────────────────────────────────────┤
│  REGLA 3: PONDERACIÓN NORMAL                            │
│  notaFinal = Σ(puntaje.nota × item.ponderacion)         │
│  → Clamp a [1.0, 7.0]                                   │
│  → estado = notaFinal >= 4.0 ? APROBADO : RECHAZADO     │
└─────────────────────────────────────────────────────────┘
```

> Las reglas se evalúan en secuencia. Gatekeeper tiene prioridad absoluta. Cascada no modifica la nota pero registra una alerta.

---

## GET /api/analytics

Analiza el rendimiento de las evaluaciones de un curso utilizando el servicio de dominio `AnalizadorRendimiento`.

```http
GET /api/analytics?cursoId={cursoId}
```

#### Parámetros de consulta

| Parámetro | Tipo | Requerido | Descripción |
|---|---|---|---|
| `cursoId` | `string` (UUID) | **Sí** | ID del curso a analizar |

#### Response 200

```typescript
interface ResultadoAnalisis {
  promedioGeneral: number          // Redondeado a 2 decimales
  tasaAprobacion: number           // 0.0–1.0, redondeado a 3 decimales
  itemsCriticos: ItemAnalisis[]
  dispersionNotas: number          // Desviación estándar, redondeado a 2 decimales
  recomendaciones: string[]
}

interface ItemAnalisis {
  itemId: string
  nombre: string
  promedio: number
  desviacionEstandar: number
  esCritico: boolean               // true si promedio < 4.0 o esExcluyente
}
```

#### Response 400

```typescript
{ error: "cursoId es requerido" }
```

#### Response 500

```typescript
{ error: "Error al analizar rendimiento" }
```

### Reglas de negocio

| Regla | Detalle |
|---|---|
| Solo evaluaciones completadas | Solo se consideran evaluaciones con `notaFinal !== null` para el promedio general y tasa de aprobación. |
| Item crítico | Un item es crítico si su `promedio < 4.0` o si tiene `esExcluyente = true`. |
| Sin evaluaciones | Si no hay evaluaciones para el curso, retorna valores en cero y la recomendación `"No hay evaluaciones para analizar."`. |
| Recomendaciones automáticas | Se generan según: tasa de aprobación < 50%, dispersión > 1.5, items con promedio < 4.0. Si todo es satisfactorio, retorna `"Los resultados de evaluación son satisfactorios."`. |

### Notas de integración DDD

| Componente | Rol |
|---|---|
| `EvaluacionApplicationService.analizarRendimiento(cursoId)` | Servicio de aplicación que orquesta el análisis |
| `PrismaEvaluacionRepository.findHistoricasPorCurso(cursoId)` | Busca evaluaciones por curso |
| `PrismaRubricaRepository.findById()` | Carga la rúbrica para obtener los criterios |
| `PrismaCarreraRepository` | Requerido por constructor del servicio de aplicación |
| `AnalizadorRendimiento.analizarEvaluaciones(evaluaciones, criterios)` | Servicio de dominio que ejecuta el análisis estadístico |

**Flujo**:
```
Route Handler
  → EvaluacionApplicationService.analizarRendimiento(cursoId)
    → evaluacionRepo.findHistoricasPorCurso(cursoId)
    → rubricaRepo.findById(evaluaciones[0].rubricaId)  // Si hay evaluaciones
    → new AnalizadorRendimiento()
    → analizador.analizarEvaluaciones(evaluaciones, criterios)
      → Calcula promedio general
      → Calcula tasa de aprobación (Nota.esAprobatoria())
      → Calcula desviación estándar por item
      → Identifica items críticos
      → Genera recomendaciones
    → Retorna ResultadoAnalisis
```

---

## Apéndice A: Tipos compartidos

### Enum: EstadoEvaluacion

```typescript
enum EstadoEvaluacion {
  EN_PROGRESO = "EN_PROGRESO",
  APROBADO = "APROBADO",
  RECHAZADO = "RECHAZADO",
}
```

### Enum: TipoItem

```typescript
enum TipoItem {
  ESTRUCTURAL = "ESTRUCTURAL",
  COMPLEMENTARIO = "COMPLEMENTARIO",
}
```

### Value Object: Nota

```typescript
class Nota {
  // Rango válido: 1.0–7.0
  // Aprobación: ≥ 4.0
  // Se redondea a 2 decimales al crear
  static create(valor: number): Nota
  get valor(): number
  esAprobatoria(): boolean
  equals(other: Nota): boolean
}
```

### Contexto de carrera en descriptores

| Valor | Significado |
|---|---|
| `"ICI"` | Ingeniería Civil Industrial |
| `"IEI"` | Ingeniería en Industrias |
| `"ANONIMO"` | Genérico / sin contexto de carrera específico |

### Contexto de estudiantes en descriptores

| Valor | Significado |
|---|---|
| `0` | Genérico (aplica a cualquier cantidad) |
| `1` | Proyecto de 1 estudiante |
| `2` | Proyecto de 2 estudiantes |

---

## Apéndice B: Integración DDD

### Arquitectura de capas

```
┌───────────────────────────────────────────────────────────────┐
│  INFRAESTRUCTURA (API Routes + Prisma Repositories)           │
│  src/app/api/*       src/infrastructure/repositories/*        │
│  ┌──────────────────────────────────────────────────────────┐ │
│  │  APLICACIÓN (Application Services + DTOs + Interfaces)   │ │
│  │  src/application/services/*  src/application/dto/*        │ │
│  │  src/application/repositories/*                           │ │
│  │  ┌──────────────────────────────────────────────────────┐ │ │
│  │  │  DOMINIO (Entities + VOs + Strategies + Events)      │ │ │
│  │  │  src/domain/entities/*   src/domain/value-objects/*   │ │ │
│  │  │  src/domain/strategies/*  src/domain/events/*         │ │ │
│  │  │  src/domain/services/*    src/domain/enums/*          │ │ │
│  │  └──────────────────────────────────────────────────────┘ │ │
│  └──────────────────────────────────────────────────────────┘ │
└───────────────────────────────────────────────────────────────┘
```

### Servicios de aplicación

| Servicio | Métodos usados por la API | Archivo |
|---|---|---|
| `RubricaApplicationService` | `crearRubrica()`, `actualizarRubricaPorCambioCurricular()`, `evaluarProyectoAlumno()` | `src/application/services/rubrica-application-service.ts` |
| `EvaluacionApplicationService` | `analizarRendimiento()` | `src/application/services/evaluacion-application-service.ts` |

### Estrategias de dominio

| Estrategia | Interface | Archivo |
|---|---|---|
| `EvaluacionEstandarStrategy` | `IEvaluacionStrategy` | `src/domain/strategies/evaluacion-estandar-strategy.ts` |

### Eventos de dominio

| Evento | Campos | Disparado por |
|---|---|---|
| `RubricaModificadaEvent` | `rubricaId`, `cursoId`, `versionAnterior`, `versionNueva`, `motivo` | `actualizarRubricaPorCambioCurricular()` |

### Repositorios (interfaces)

| Interface | Implementación |
|---|---|
| `IRubricaRepository` | `PrismaRubricaRepository` |
| `IEvaluacionRepository` | `PrismaEvaluacionRepository` |
| `ICursoRepository` | `PrismaCursoRepository` |
| `ICarreraRepository` | `PrismaCarreraRepository` |
| `ISeccionRepository` | `PrismaSeccionRepository` |

### Patrón de re-fetch

Varios endpoints que usan servicios DDD realizan un **re-fetch con Prisma** después de la operación para incluir relaciones ricas que los repositorios de dominio no retornan (los repositorios retornan entidades de dominio planas). Este patrón es consistente en:

- `POST /api/rubricas` → Re-fetch con `curso` + `_count`
- `PUT /api/rubricas/[id]` → Re-fetch con `items→descriptores`
- `POST /api/rubricas/[id]/clonar` → Re-fetch con `items→descriptores`
- `POST /api/evaluaciones` → Re-fetch con `puntajes→item`, `rubrica`, `seccion`, `malla→carrera`, `carrera`

### ETL Pipeline

| Componente | Archivo | Rol |
|---|---|---|
| `parseRubricaHtml(html)` | `src/lib/etl/parse-rubrica-html.ts` | Parsea HTML con Cheerio y retorna `EtlRubrica` |
| `parseRubricaHtmlFile(path)` | `src/lib/etl/parse-rubrica-html.ts` | Lee archivo y delega a `parseRubricaHtml()` |
| `getDefaultRubricPath()` | `src/lib/etl/parse-rubrica-html.ts` | Retorna ruta a `upload/rubrica_proyecto_ingenieria_v3.html` |

---

## Apéndice C: Códigos de error

### Resumen de códigos HTTP por endpoint

| Endpoint | 200 | 201 | 400 | 404 | 409 | 500 |
|---|---|---|---|---|---|---|
| `POST /api/seed` | ✅ | — | — | — | — | ✅ |
| `GET /api/carreras` | ✅ | — | — | — | — | ✅ |
| `POST /api/carreras` | — | ✅ | ✅ | — | ✅ | ✅ |
| `GET /api/carreras/[id]` | ✅ | — | — | ✅ | — | ✅ |
| `PUT /api/carreras/[id]` | ✅ | — | — | ✅ | ✅ | ✅ |
| `DELETE /api/carreras/[id]` | ✅ | — | — | ✅ | — | ✅ |
| `GET /api/cursos` | ✅ | — | — | — | — | ✅ |
| `POST /api/cursos` | — | ✅ | ✅ | ✅ | — | ✅ |
| `GET /api/cursos/[id]` | ✅ | — | — | ✅ | — | ✅ |
| `GET /api/mallas` | ✅ | — | — | — | — | ✅ |
| `GET /api/secciones` | ✅ | — | — | — | — | ✅ |
| `POST /api/secciones` | — | ✅ | ✅ | ✅ | — | ✅ |
| `GET /api/rubricas` | ✅ | — | — | — | — | ✅ |
| `POST /api/rubricas` | — | ✅ | ✅ | ✅ | — | ✅ |
| `GET /api/rubricas/[id]` | ✅ | — | — | ✅ | — | ✅ |
| `PUT /api/rubricas/[id]` | ✅ | — | — | ✅ | — | ✅ |
| `POST /api/rubricas/[id]/clonar` | — | ✅ | — | ✅ | — | ✅ |
| `GET /api/evaluaciones` | ✅ | — | — | — | — | ✅ |
| `POST /api/evaluaciones` | — | ✅ | ✅ | ✅ | — | ✅ |
| `GET /api/evaluaciones/[id]` | ✅ | — | — | ✅ | — | ✅ |
| `POST /api/evaluaciones/calcular` | ✅ | — | ✅ | ✅ | — | ✅ |
| `GET /api/analytics` | ✅ | — | ✅ | — | — | ✅ |

### Mensajes de error estándar

| Código | Condición | Mensaje |
|---|---|---|
| 400 | Campos requeridos faltantes | `"{campo1}, {campo2} y {campo3} son requeridos"` |
| 400 | Evaluación sin puntajes | `"La evaluación no tiene puntajes registrados"` |
| 404 | Registro no encontrado | `"{Entidad} no encontrad{o|a}"` |
| 409 | Código de carrera duplicado | `"Ya existe una carrera con código \"XXX\""` |
| 500 | Error interno | `"Error al {operación} {entidad}"` |

---

> **Última actualización**: Basado en el código fuente de `src/app/api/` y `src/domain/` del proyecto EvalUA.
> Todas las interfaces TypeScript representan las respuestas JSON reales devueltas por la API.
