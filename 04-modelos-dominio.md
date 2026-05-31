# 04 — Modelos de Dominio (DDD)

> **EvalUA — Sistema de Evaluación Curricular**
> Capa de Dominio completa según los principios de Domain-Driven Design.

---

## Tabla de Contenidos

1. [Visión General de la Arquitectura](#1-visión-general-de-la-arquitectura)
2. [Entidades](#2-entidades)
3. [Value Objects](#3-value-objects)
4. [Enums](#4-enums)
5. [Eventos de Dominio](#5-eventos-de-dominio)
6. [Strategies](#6-strategies)
7. [Servicios de Dominio](#7-servicios-de-dominio)
8. [Servicios de Aplicación](#8-servicios-de-aplicación)
9. [DTOs](#9-dtos)
10. [Interfaces de Repositorio](#10-interfaces-de-repositorio)
11. [Infraestructura — Repositorios Prisma](#11-infraestructura--repositorios-prisma)
12. [Patrones de Diseño Empleados](#12-patrones-de-diseño-empleados)

---

## 1. Visión General de la Arquitectura

### 1.1 Arquitectura por Capas DDD

El sistema EvalUA sigue una arquitectura por capas estricta según los principios de Domain-Driven Design. Cada capa tiene responsabilidades bien definidas y las dependencias fluyen de forma unidireccional:

```
┌─────────────────────────────────────────────────────────┐
│                   PRESENTATION LAYER                     │
│           (Next.js Pages / API Routes)                   │
│  src/app/page.tsx · src/app/api/*/route.ts               │
├─────────────────────────────────────────────────────────┤
│                  APPLICATION LAYER                       │
│    (Application Services, DTOs, Repository Interfaces)   │
│  src/application/services/ · src/application/dto/        │
│  src/application/repositories/                           │
├─────────────────────────────────────────────────────────┤
│                    DOMAIN LAYER                          │
│  (Entities, Value Objects, Enums, Events, Strategies,    │
│   Domain Services)                                       │
│  src/domain/entities/ · src/domain/value-objects/        │
│  src/domain/enums/ · src/domain/events/                  │
│  src/domain/strategies/ · src/domain/services/           │
├─────────────────────────────────────────────────────────┤
│               INFRASTRUCTURE LAYER                       │
│        (Prisma Repositories, DB Client)                  │
│  src/infrastructure/repositories/ · src/lib/db.ts        │
│  prisma/schema.prisma                                    │
└─────────────────────────────────────────────────────────┘
```

**Regla de dependencia**: Las capas internas **nunca** dependen de las capas externas. El dominio no conoce Prisma, HTTP ni React.

| Capa | Ruta base | Responsabilidad |
|------|-----------|----------------|
| **Dominio** | `src/domain/` | Lógica de negocio pura: entidades, VOs, invariantes, reglas |
| **Aplicación** | `src/application/` | Orquestación de casos de uso, DTOs, contratos de repositorio |
| **Infraestructura** | `src/infrastructure/` | Persistencia (Prisma), mapeo registro ↔ entidad |
| **Presentación** | `src/app/` | API Routes, páginas Next.js, componentes UI |

### 1.2 Bounded Context

**Contexto Delimitado**: `Evaluación Curricular`

Actualmente el sistema opera bajo un único Bounded Context que engloba toda la lógica de negocio:

- Gestión de carreras y mallas curriculares
- Versionamiento de rúbricas de evaluación
- Registro y cálculo de evaluaciones históricas
- Análisis de rendimiento académico

> **Nota de evolución**: Si el sistema crece para incluir contextos como `Gestión Académica` (matrículas, prerequisitos) o `Acreditación Institucional`, se deberán delimitar nuevos Bounded Contexts con sus propios modelos.

### 1.3 Mapa de Dependencias del Dominio

```
Carrera ──────── CodigoCarrera (enum)
Curso ────────── SeccionCurso
DescriptorDesempeno ── CodigoCarrera (enum)
EvaluacionHistorica ── Nota (VO), EstadoEvaluacion (enum),
                       IEvaluacionStrategy, PuntajeItem, ItemCriterio
ItemCriterio ─── TipoItem (enum), DescriptorDesempeno, CodigoCarrera (enum)
MallaCurricular ── (sin dependencias de dominio)
ProgramaAsignatura ── (sin dependencias de dominio)
PuntajeItem ──── Nota (VO)
RubricaVersionada ── ItemCriterio
SeccionCurso ─── (sin dependencias de dominio)
```

---

## 2. Entidades

> **Ubicación**: `src/domain/entities/`

### 2.1 Carrera

**Archivo**: `src/domain/entities/carrera.ts`

Representa una carrera universitaria (ej: Ingeniería Civil Industrial, Ingeniería de Ejecución Industrial).

```typescript
class Carrera {
  constructor(
    public readonly id: string,
    public readonly codigo: CodigoCarrera,
    public readonly nombre: string,
    public readonly descripcion: string | null,
    public readonly perfilEgreso: string[],
    public readonly createdAt: Date,
    public readonly updatedAt: Date,
  )
}
```

#### Propiedades

| Propiedad | Tipo | Restricciones | Descripción |
|-----------|------|---------------|-------------|
| `id` | `string` | UUID v4, readonly | Identificador único |
| `codigo` | `CodigoCarrera` | Enum: `ICI`, `IEI`, `ANONIMO` | Código único de la carrera (VO implícito) |
| `nombre` | `string` | Requerido | Nombre completo de la carrera |
| `descripcion` | `string \| null` | Opcional | Descripción breve del enfoque de la carrera |
| `perfilEgreso` | `string[]` | Requerido | Lista de competencias del perfil de egreso |
| `createdAt` | `Date` | Auto-generado, readonly | Fecha de creación |
| `updatedAt` | `Date` | Auto-generado, readonly | Fecha de última actualización |

#### Factory Method

```typescript
static create(params: {
  codigo: CodigoCarrera;
  nombre: string;
  descripcion?: string | null;
  perfilEgreso: string[];
}): Carrera
```

- Genera `id` con `crypto.randomUUID()`
- Inicializa `descripcion` como `null` si no se provee
- Establece `createdAt` y `updatedAt` a `new Date()`

#### Invariantes

- `codigo` debe ser un valor válido del enum `CodigoCarrera`
- `perfilEgreso` no debe estar vacío (validación a nivel de aplicación)
- `nombre` no debe estar vacío (validación a nivel de aplicación)

#### Patrón de diseño

- **Entity**: Identidad propia por `id`
- **Factory Method**: Creación controlada con `create()`

---

### 2.2 Curso

**Archivo**: `src/domain/entities/curso.ts`

Representa un curso dentro de un programa de asignatura.

```typescript
class Curso {
  constructor(
    public readonly id: string,
    public readonly programaAsignaturaId: string,
    public readonly codigoCurso: string,
    public readonly nombre: string,
    public readonly createdAt: Date,
    public readonly updatedAt: Date,
  )
}
```

#### Propiedades

| Propiedad | Tipo | Restricciones | Descripción |
|-----------|------|---------------|-------------|
| `id` | `string` | UUID v4, readonly | Identificador único |
| `programaAsignaturaId` | `string` | FK, readonly | Referencia al programa de asignatura |
| `codigoCurso` | `string` | Requerido, readonly | Código del curso (ej: "IND-412") |
| `nombre` | `string` | Requerido, readonly | Nombre del curso (ej: "Proyecto de Ingeniería") |
| `createdAt` | `Date` | Auto-generado, readonly | Fecha de creación |
| `updatedAt` | `Date` | Auto-generado, readonly | Fecha de última actualización |

#### Factory Method

```typescript
static create(params: {
  programaAsignaturaId: string;
  codigoCurso: string;
  nombre: string;
}): Curso
```

#### Métodos de Dominio

```typescript
crearSeccion(params: {
  periodoAcademico: string;
  paralelo: string;
}): SeccionCurso
```

- Crea una nueva `SeccionCurso` asociada a este curso
- Delega la creación a `SeccionCurso.create()` con `cursoId: this.id`
- El curso actúa como **Factory** de sus secciones

#### Invariantes

- Un curso pertenece a exactamente un programa de asignatura
- Un curso puede tener múltiples secciones

#### Patrón de diseño

- **Entity**: Identidad propia por `id`
- **Factory Method**: `create()` para creación; `crearSeccion()` como factory de entidad hija

---

### 2.3 DescriptorDesempeno

**Archivo**: `src/domain/entities/descriptor-desempeno.ts`

Descriptor de desempeño que define los criterios de evaluación para un nivel de nota específico, en un contexto de carrera y número de estudiantes.

```typescript
class DescriptorDesempeno {
  constructor(
    public readonly id: string,
    public readonly itemId: string,
    public readonly notaNivel: number,
    public readonly etiqueta: string,
    public readonly contextoCarrera: CodigoCarrera,
    public readonly contextoEstudiantes: number,
    public readonly bulletPoints: string[],
    public readonly createdAt: Date,
    public readonly updatedAt: Date,
  )
}
```

#### Propiedades

| Propiedad | Tipo | Restricciones | Descripción |
|-----------|------|---------------|-------------|
| `id` | `string` | UUID v4, readonly | Identificador único |
| `itemId` | `string` | FK, readonly | Referencia al ItemCriterio padre |
| `notaNivel` | `number` | **1–7** (entero) | Nivel de nota que describe (1=mínimo, 7=máximo) |
| `etiqueta` | `string` | Requerido, readonly | Etiqueta descriptiva (ej: "Excelente", "Satisfactorio") |
| `contextoCarrera` | `CodigoCarrera` | Enum: `ICI`, `IEI`, `ANONIMO` | Carrera a la que aplica este descriptor |
| `contextoEstudiantes` | `number` | Entero ≥ 0 | Número de estudiantes (1, 2, o 0 para genérico) |
| `bulletPoints` | `string[]` | Requerido, readonly | Lista de puntos de desempeño |
| `createdAt` | `Date` | Auto-generado, readonly | Fecha de creación |
| `updatedAt` | `Date` | Auto-generado, readonly | Fecha de última actualización |

#### Factory Method

```typescript
static create(params: {
  itemId: string;
  notaNivel: number;
  etiqueta: string;
  contextoCarrera: CodigoCarrera;
  contextoEstudiantes: number;
  bulletPoints: string[];
}): DescriptorDesempeno
```

#### Reglas de Validación

| Regla | Condición | Error |
|-------|-----------|-------|
| Rango de notaNivel | `notaNivel < 1 \|\| notaNivel > 7` | `"notaNivel debe estar entre 1 y 7"` |

#### Invariantes

- La combinación `(itemId, notaNivel, contextoCarrera, contextoEstudiantes)` debe ser única dentro de un ItemCriterio
- `notaNivel` es un valor entero entre 1 y 7 (escala chilena)

#### Patrón de diseño

- **Entity**: Identidad propia por `id`
- Pertenece al agregado de `RubricaVersionada` a través de `ItemCriterio`

---

### 2.4 EvaluacionHistorica (AGGREGATE ROOT)

**Archivo**: `src/domain/entities/evaluacion-historica.ts`

Registro histórico de una evaluación de proyecto. Es el **Aggregate Root** del agregado de evaluación, encapsulando los puntajes individuales, el estado, la nota final y la metadata.

```typescript
class EvaluacionHistorica {
  private _puntajes: PuntajeItem[] = [];
  private _estado: EstadoEvaluacion;
  private _notaFinal: Nota | null = null;
  private _observaciones: string | null = null;
  private _metadata: Record<string, unknown> | null = null;

  constructor(
    public readonly id: string,
    public readonly usuario: string,
    public readonly mallaId: string,
    public readonly anio: number,
    public readonly semestre: number,
    public readonly rubricaId: string,
    public readonly carreraId: string,
    public readonly fechaRegistro: Date,
    public readonly cantidadEstudiantes: number,
    estado: EstadoEvaluacion,
    notaFinal: number | null,
    observaciones: string | null,
    metadata: Record<string, unknown> | null,
    public readonly createdAt: Date,
    public readonly updatedAt: Date,
    public readonly seccionId: string | null = null,
    public readonly nombreProyecto: string | null = null,
    public readonly nombreEstudiante1: string | null = null,
    public readonly nombreEstudiante2: string | null = null,
  )
}
```

#### Propiedades Públicas (readonly)

| Propiedad | Tipo | Restricciones | Descripción |
|-----------|------|---------------|-------------|
| `id` | `string` | UUID v4 | Identificador único |
| `usuario` | `string` | Requerido | Identificador del evaluador (ej: "profesor.juan") |
| `mallaId` | `string` | FK | Referencia a la malla curricular |
| `anio` | `number` | Entero ≥ 2000 | Año de la evaluación |
| `semestre` | `number` | 1 o 2 | Semestre de la evaluación |
| `rubricaId` | `string` | FK | Referencia a la rúbrica utilizada |
| `carreraId` | `string` | FK | Referencia a la carrera |
| `fechaRegistro` | `Date` | Auto-generado | Fecha en que se registró la evaluación |
| `cantidadEstudiantes` | `number` | ≥ 1, default 1 | Número de estudiantes evaluados |
| `seccionId` | `string \| null` | FK, opcional | Referencia a la sección del curso |
| `nombreProyecto` | `string \| null` | Opcional | Título del proyecto de titulación |
| `nombreEstudiante1` | `string \| null` | Opcional | Nombre del primer estudiante |
| `nombreEstudiante2` | `string \| null` | Opcional | Nombre del segundo estudiante |
| `createdAt` | `Date` | Auto-generado | Fecha de creación del registro |
| `updatedAt` | `Date` | Auto-generado | Fecha de última actualización |

#### Propiedades Privadas (encapsuladas)

| Propiedad | Tipo | Getter | Descripción |
|-----------|------|--------|-------------|
| `_puntajes` | `PuntajeItem[]` | `get puntajes()` → copia defensiva `[...this._puntajes]` | Puntajes asignados a cada criterio |
| `_estado` | `EstadoEvaluacion` | `get estado()` | Estado actual de la evaluación |
| `_notaFinal` | `Nota \| null` | `get notaFinal()` | Nota final calculada (VO) |
| `_observaciones` | `string \| null` | `get observaciones()` | Observaciones generales |
| `_metadata` | `Record<string, unknown> \| null` | `get metadata()` | Metadata extendida (alertas, coherencia) |

#### Factory Method

```typescript
static create(params: {
  usuario: string;
  mallaId: string;
  anio: number;
  semestre: number;
  rubricaId: string;
  carreraId: string;
  seccionId?: string | null;
  cantidadEstudiantes?: number;
  nombreProyecto?: string | null;
  nombreEstudiante1?: string | null;
  nombreEstudiante2?: string | null;
}): EvaluacionHistorica
```

- Genera `id` con `crypto.randomUUID()`
- `_estado` inicial = `EstadoEvaluacion.EN_PROGRESO`
- `_notaFinal` inicial = `null`
- `_observaciones` inicial = `null`
- `_metadata` inicial = `null`
- `cantidadEstudiantes` default = `1`
- `fechaRegistro` = `new Date()`

#### Métodos de Dominio

##### `registrarPuntaje(itemId: string, nota: Nota, observaciones?: string): void`

Registra o reemplaza un puntaje para un item de criterio.

| Comportamiento | Detalle |
|----------------|---------|
| Si existe puntaje previo para `itemId` | Se elimina el puntaje anterior y se agrega el nuevo |
| Si no existe puntaje previo | Se agrega directamente |
| Creación del PuntajeItem | Usa `PuntajeItem.create({ evaluacionId, itemId, notaAsignada, observaciones })` |

**Regla de negocio**: Solo puede existir un puntaje por `itemId` dentro de una evaluación.

##### `calcularNotaFinal(strategy: IEvaluacionStrategy, criterios: ItemCriterio[]): Nota`

Calcula la nota final usando la estrategia de evaluación provista.

| Paso | Acción |
|------|--------|
| 1 | Ejecuta `strategy.calcular(this._puntajes, criterios)` |
| 2 | Asigna el resultado a `_notaFinal` |
| 3 | Establece `_estado` según `nota.esAprobatoria()`: |
| | → `true`: `EstadoEvaluacion.APROBADO` |
| | → `false`: `EstadoEvaluacion.RECHAZADO` |
| 4 | Retorna la `Nota` calculada |

**Regla de negocio**: Una evaluación con nota ≥ 4.0 es APROBADO; < 4.0 es RECHAZADO.

##### `establecerMetadata(metadata: Record<string, unknown>): void`

Establece la metadata de la evaluación. Usada para almacenar alertas del strategy y datos de coherencia.

##### `establecerObservaciones(obs: string | null): void`

Establece o limpia las observaciones generales de la evaluación.

#### Invariantes

| Invariante | Descripción |
|------------|-------------|
| **Clave única compuesta** | La combinación `(usuario, mallaId, anio, semestre)` debe ser única en el sistema |
| **Estado inicial** | Toda evaluación nueva comienza en `EN_PROGRESO` |
| **Nota final solo por cálculo** | `_notaFinal` solo se establece a través de `calcularNotaFinal()` |
| **Puntaje único por item** | Solo un `PuntajeItem` por `itemId` |
| **Transición de estado** | El estado pasa de `EN_PROGRESO` a `APROBADO` o `RECHAZADO` tras el cálculo |

#### Patrón de diseño

- **Aggregate Root**: Controla el acceso a `PuntajeItem` a través de la raíz
- **Factory Method**: `create()` para creación controlada
- **Strategy**: `calcularNotaFinal()` delega el algoritmo a `IEvaluacionStrategy`

---

### 2.5 ItemCriterio

**Archivo**: `src/domain/entities/item-criterio.ts`

Criterio de evaluación dentro de una rúbrica. Contiene descriptores de desempeño para cada nivel de nota.

```typescript
class ItemCriterio {
  private _descriptores: DescriptorDesempeno[] = [];

  constructor(
    public readonly id: string,
    public readonly rubricaId: string,
    public readonly nombre: string,
    public readonly ponderacion: number,
    public readonly tipo: TipoItem,
    public readonly esExcluyente: boolean,
    public readonly descripcion: string | null,
    public readonly minPalabras: number | null,
    public readonly maxPalabras: number | null,
    public readonly orden: number,
    public readonly createdAt: Date,
    public readonly updatedAt: Date,
  )
}
```

#### Propiedades

| Propiedad | Tipo | Restricciones | Descripción |
|-----------|------|---------------|-------------|
| `id` | `string` | UUID v4, readonly | Identificador único |
| `rubricaId` | `string` | FK, readonly | Referencia a la rúbrica padre |
| `nombre` | `string` | Requerido, readonly | Nombre del criterio |
| `ponderacion` | `number` | **0 ≤ ponderacion ≤ 1** | Peso del criterio en la nota final |
| `tipo` | `TipoItem` | `ESTRUCTURAL` \| `COMPLEMENTARIO` | Clasificación del criterio |
| `esExcluyente` | `boolean` | Default `false` | Si es true, nota < 4.0 implica rechazo |
| `descripcion` | `string \| null` | Opcional | Nota contextual / guía de evaluación |
| `minPalabras` | `number \| null` | Opcional | Mínimo de palabras esperado |
| `maxPalabras` | `number \| null` | Opcional | Máximo de palabras esperado |
| `orden` | `number` | Default `0` | Posición ordinal del criterio |
| `createdAt` | `Date` | Auto-generado, readonly | Fecha de creación |
| `updatedAt` | `Date` | Auto-generado, readonly | Fecha de última actualización |

#### Propiedad Privada

| Propiedad | Tipo | Getter | Descripción |
|-----------|------|--------|-------------|
| `_descriptores` | `DescriptorDesempeno[]` | `get descriptores()` → copia defensiva `[...this._descriptores]` | Descriptores de desempeño asociados |

#### Factory Method

```typescript
static create(params: {
  rubricaId: string;
  nombre: string;
  ponderacion: number;
  tipo: TipoItem;
  esExcluyente?: boolean;
  descripcion?: string | null;
  minPalabras?: number | null;
  maxPalabras?: number | null;
  orden?: number;
}): ItemCriterio
```

#### Reglas de Validación

| Regla | Condición | Error |
|-------|-----------|-------|
| Rango de ponderación | `ponderacion < 0 \|\| ponderacion > 1` | `"Ponderación debe estar entre 0 y 1"` |

#### Métodos de Dominio

##### `agregarDescriptor(descriptor: DescriptorDesempeno): void`

Agrega un descriptor de desempeño al item.

##### `establecerDescriptores(descriptores: DescriptorDesempeno[]): void`

Reemplaza todos los descriptores existentes. Crea una copia defensiva del array.

##### `obtenerDescriptorContextual(notaNivel: number, contextoCarrera: CodigoCarrera, contextoEstudiantes: number): DescriptorDesempeno | null`

Busca un descriptor que coincida exactamente con los tres parámetros contextuales.

| Parámetro | Tipo | Descripción |
|-----------|------|-------------|
| `notaNivel` | `number` | Nivel de nota (1-7) |
| `contextoCarrera` | `CodigoCarrera` | Carrera objetivo |
| `contextoEstudiantes` | `number` | Número de estudiantes |

**Retorna**: El descriptor coincidente o `null` si no existe.

#### Invariantes

- La suma de ponderaciones de todos los items de una rúbrica debe ser 1.0 (validado en `RubricaVersionada`)
- Un item excluyente con nota < 4.0 provoca el rechazo automático de la evaluación

#### Patrón de diseño

- **Entity**: Identidad propia por `id`
- Pertenece al agregado de `RubricaVersionada`

---

### 2.6 MallaCurricular

**Archivo**: `src/domain/entities/malla-curricular.ts`

Representa una versión de malla curricular para una carrera.

```typescript
class MallaCurricular {
  constructor(
    public readonly id: string,
    public readonly carreraId: string,
    public readonly anioVersion: string,
    public esVigente: boolean,
    public readonly createdAt: Date,
    public readonly updatedAt: Date,
  )
}
```

#### Propiedades

| Propiedad | Tipo | Restricciones | Descripción |
|-----------|------|---------------|-------------|
| `id` | `string` | UUID v4, readonly | Identificador único |
| `carreraId` | `string` | FK, readonly | Referencia a la carrera |
| `anioVersion` | `string` | Requerido, readonly | Año de la versión (ej: "2022") |
| `esVigente` | `boolean` | Default `true`, mutable | Indica si la malla está vigente |
| `createdAt` | `Date` | Auto-generado, readonly | Fecha de creación |
| `updatedAt` | `Date` | Auto-generado, readonly | Fecha de última actualización |

#### Factory Method

```typescript
static create(params: {
  carreraId: string;
  anioVersion: string;
}): MallaCurricular
```

- Inicializa `esVigente` como `true`

#### Métodos de Dominio

##### `desactivar(): void`

Marca la malla como no vigente estableciendo `esVigente = false`.

#### Invariantes

- Solo una malla por carrera debería estar vigente (validación a nivel de aplicación)
- `anioVersion` es un string para flexibilidad (ej: "2022", "2022-R2")

#### Patrón de diseño

- **Entity**: Identidad propia por `id`

---

### 2.7 ProgramaAsignatura

**Archivo**: `src/domain/entities/programa-asignatura.ts`

Representa el programa de una asignatura dentro de una malla curricular.

```typescript
class ProgramaAsignatura {
  constructor(
    public readonly id: string,
    public readonly mallaId: string,
    public readonly objetivosContenido: string,
    public readonly createdAt: Date,
    public readonly updatedAt: Date,
  )
}
```

#### Propiedades

| Propiedad | Tipo | Restricciones | Descripción |
|-----------|------|---------------|-------------|
| `id` | `string` | UUID v4, readonly | Identificador único |
| `mallaId` | `string` | FK, readonly | Referencia a la malla curricular |
| `objetivosContenido` | `string` | Requerido, readonly | Texto con objetivos y contenido |
| `createdAt` | `Date` | Auto-generado, readonly | Fecha de creación |
| `updatedAt` | `Date` | Auto-generado, readonly | Fecha de última actualización |

#### Factory Method

```typescript
static create(params: {
  mallaId: string;
  objetivosContenido: string;
}): ProgramaAsignatura
```

#### Patrón de diseño

- **Entity**: Identidad propia por `id`
- Relación 1:1 con `Curso` (a través de `programaAsignaturaId` en `Curso`)

---

### 2.8 PuntajeItem

**Archivo**: `src/domain/entities/puntaje-item.ts`

Registro del puntaje asignado a un criterio específico dentro de una evaluación.

```typescript
class PuntajeItem {
  constructor(
    public readonly id: string,
    public readonly evaluacionId: string,
    public readonly itemId: string,
    public readonly notaAsignada: Nota,
    public readonly observaciones: string | null,
    public readonly createdAt: Date,
    public readonly updatedAt: Date,
  )
}
```

#### Propiedades

| Propiedad | Tipo | Restricciones | Descripción |
|-----------|------|---------------|-------------|
| `id` | `string` | UUID v4, readonly | Identificador único |
| `evaluacionId` | `string` | FK, readonly | Referencia a la evaluación |
| `itemId` | `string` | FK, readonly | Referencia al criterio evaluado |
| `notaAsignada` | `Nota` | VO, readonly | Nota asignada (1.0–7.0, 2 decimales) |
| `observaciones` | `string \| null` | Opcional, readonly | Observaciones específicas del puntaje |
| `createdAt` | `Date` | Auto-generado, readonly | Fecha de creación |
| `updatedAt` | `Date` | Auto-generado, readonly | Fecha de última actualización |

#### Factory Method

```typescript
static create(params: {
  evaluacionId: string;
  itemId: string;
  notaAsignada: Nota;
  observaciones: string | null;
}): PuntajeItem
```

#### Invariantes

- Solo puede existir un `PuntajeItem` por `(evaluacionId, itemId)` — garantizado por `EvaluacionHistorica.registrarPuntaje()`
- `notaAsignada` siempre es un `Nota` válido (1.0–7.0)

#### Patrón de diseño

- **Entity**: Identidad propia por `id`
- Pertenece al agregado de `EvaluacionHistorica`

---

### 2.9 RubricaVersionada (AGGREGATE ROOT)

**Archivo**: `src/domain/entities/rubrica-versionada.ts`

Rúbrica versionada que define los criterios de evaluación para un curso. Soporta versionamiento: al modificar una rúbrica, se clona en una nueva versión y la anterior se desactiva.

```typescript
class RubricaVersionada {
  private _items: ItemCriterio[] = [];
  public metadata: string | null;

  constructor(
    public readonly id: string,
    public readonly cursoId: string,
    public readonly titulo: string,
    public version: number,
    public fechaInicioValidez: Date,
    public fechaFinValidez: Date | null,
    public esActiva: boolean,
    metadata: string | null,
    public readonly createdAt: Date,
    public readonly updatedAt: Date,
  )
}
```

#### Propiedades Públicas

| Propiedad | Tipo | Restricciones | Descripción |
|-----------|------|---------------|-------------|
| `id` | `string` | UUID v4, readonly | Identificador único |
| `cursoId` | `string` | FK, readonly | Curso al que pertenece la rúbrica |
| `titulo` | `string` | Requerido, mutable | Título de la rúbrica |
| `version` | `number` | ≥ 1, mutable | Número de versión |
| `fechaInicioValidez` | `Date` | Auto-generado, mutable | Fecha de inicio de vigencia |
| `fechaFinValidez` | `Date \| null` | Opcional, mutable | Fecha de fin de vigencia |
| `esActiva` | `boolean` | Default `true`, mutable | Indica si es la versión activa |
| `metadata` | `string \| null` | Público, mutable | JSON con metadatos extendidos |
| `createdAt` | `Date` | Auto-generado, readonly | Fecha de creación |
| `updatedAt` | `Date` | Auto-generado, readonly | Fecha de última actualización |

#### Propiedad Privada

| Propiedad | Tipo | Getter | Descripción |
|-----------|------|--------|-------------|
| `_items` | `ItemCriterio[]` | `get items()` → copia defensiva `[...this._items]` | Criterios de la rúbrica |

#### Factory Method

```typescript
static create(params: {
  cursoId: string;
  titulo: string;
  version?: number;
  metadata?: string | null;
}): RubricaVersionada
```

- `version` default = `1`
- `fechaInicioValidez` = `new Date()`
- `fechaFinValidez` = `null`
- `esActiva` = `true`

#### Métodos de Dominio

##### `agregarItem(item: ItemCriterio): void`

Agrega un criterio a la rúbrica y **valida inmediatamente** que las ponderaciones sumen 1.0.

| Comportamiento | Detalle |
|----------------|---------|
| Agrega `item` a `_items` | — |
| Ejecuta `validarPonderaciones()` | Lanza error si la suma ≠ 1.0 |

##### `establecerItems(items: ItemCriterio[]): void`

Reemplaza todos los criterios y valida ponderaciones.

| Comportamiento | Detalle |
|----------------|---------|
| Crea copia defensiva | `_items = [...items]` |
| Ejecuta `validarPonderaciones()` | Lanza error si la suma ≠ 1.0 |

##### `validarPonderaciones(): void` (privado)

| Regla | Condición | Error |
|-------|-----------|-------|
| Suma de ponderaciones | `Math.abs(redondeado - 1.0) > 0.001` cuando hay items | `"La suma de ponderaciones debe ser 1.0, pero es {suma}"` |

- La suma se redondea a 3 decimales para tolerancia de punto flotante
- Si no hay items (`_items.length === 0`), no se valida

##### `ordenarCriteriosPorPonderacion(): ItemCriterio[]`

Retorna los criterios ordenados de mayor a menor ponderación. No modifica el estado interno.

##### `clonarParaNuevaVersion(nuevoTitulo?: string): RubricaVersionada`

Crea una nueva versión de la rúbrica, copiando todos los items y sus propiedades.

| Paso | Acción |
|------|--------|
| 1 | Crea nueva `RubricaVersionada` con `version = this.version + 1` |
| 2 | Genera nuevo `id` con `crypto.randomUUID()` |
| 3 | Usa `nuevoTitulo ?? this.titulo` |
| 4 | Copia `metadata` de la versión original |
| 5 | Clona cada `ItemCriterio` usando `ItemCriterio.create()` con nuevo `rubricaId` |
| 6 | Establece los items clonados con `establecerItems()` |

**Nota**: Los descriptores **no** se clonan automáticamente. Solo se copian las propiedades del item.

##### `desactivar(): void`

Marca la rúbrica como inactiva.

| Propiedad | Nuevo valor |
|-----------|-------------|
| `esActiva` | `false` |
| `fechaFinValidez` | `new Date()` |

##### `setMetadata(metadata: string | null): void`

Establece la metadata de la rúbrica.

#### Invariantes

| Invariante | Descripción |
|------------|-------------|
| **Suma de ponderaciones = 1.0** | La suma de `ponderacion` de todos los items debe ser 1.0 (tolerancia ±0.001) |
| **Una sola rúbrica activa por curso** | Solo una rúbrica con `esActiva = true` por `cursoId` (validación a nivel de aplicación) |
| **Versionado secuencial** | Cada nueva versión incrementa el número de versión en 1 |

#### Patrón de diseño

- **Aggregate Root**: Controla el acceso a `ItemCriterio` y sus `DescriptorDesempeno`
- **Factory Method**: `create()` y `clonarParaNuevaVersion()`
- **Invariant Protection**: `validarPonderaciones()` se ejecuta en cada modificación de items

---

### 2.10 SeccionCurso

**Archivo**: `src/domain/entities/seccion-curso.ts`

Representa una sección específica de un curso en un período académico.

```typescript
class SeccionCurso {
  constructor(
    public readonly id: string,
    public readonly cursoId: string,
    public readonly periodoAcademico: string,
    public readonly paralelo: string,
    public readonly createdAt: Date,
    public readonly updatedAt: Date,
  )
}
```

#### Propiedades

| Propiedad | Tipo | Restricciones | Descripción |
|-----------|------|---------------|-------------|
| `id` | `string` | UUID v4, readonly | Identificador único |
| `cursoId` | `string` | FK, readonly | Referencia al curso |
| `periodoAcademico` | `string` | Requerido, readonly | Período académico (ej: "2026-1") |
| `paralelo` | `string` | Requerido, readonly | Paralelo de la sección (ej: "1") |
| `createdAt` | `Date` | Auto-generado, readonly | Fecha de creación |
| `updatedAt` | `Date` | Auto-generado, readonly | Fecha de última actualización |

#### Factory Method

```typescript
static create(params: {
  cursoId: string;
  periodoAcademico: string;
  paralelo: string;
}): SeccionCurso
```

#### Patrón de diseño

- **Entity**: Identidad propia por `id`
- Creada a través de `Curso.crearSeccion()` (Factory delegado)

---

## 3. Value Objects

> **Ubicación**: `src/domain/value-objects/`

### 3.1 Nota

**Archivo**: `src/domain/value-objects/nota.ts`

Value Object inmutable que representa una nota en la escala chilena (1.0 a 7.0).

```typescript
class Nota {
  private constructor(private readonly _valor: number)

  static create(valor: number): Nota

  get valor(): number

  esAprobatoria(): boolean

  equals(other: Nota): boolean
}
```

#### Propiedades

| Propiedad | Tipo | Restricciones | Descripción |
|-----------|------|---------------|-------------|
| `_valor` | `number` | **1.0 ≤ valor ≤ 7.0**, 2 decimales, readonly | Valor numérico de la nota |

#### Factory Method

```typescript
static create(valor: number): Nota
```

- Redondea `valor` a 2 decimales: `Math.round(valor * 100) / 100`
- Constructor privado: solo se puede crear a través de `create()`

#### Reglas de Validación

| Regla | Condición | Error |
|-------|-----------|-------|
| Rango válido | `valor < 1.0 \|\| valor > 7.0` | `"Nota debe estar entre 1.0 y 7.0"` |

#### Métodos

| Método | Firma | Retorno | Descripción |
|--------|-------|---------|-------------|
| `esAprobatoria` | `(): boolean` | `_valor >= 4.0` | Determina si la nota es aprobatoria |
| `equals` | `(other: Nota): boolean` | `_valor === other._valor` | Comparación por valor |

#### Invariantes

- **Inmutabilidad**: El valor no puede modificarse después de la creación
- **Rango**: Siempre entre 1.0 y 7.0
- **Precisión**: Siempre redondeado a 2 decimales
- **Igualdad por valor**: Dos Nota con el mismo `_valor` son iguales

#### Patrón de diseño

- **Value Object**: Identidad definida por sus atributos, no por un ID
- **Private Constructor**: Forza el uso del factory method
- **Self-Validating**: Se valida al momento de la creación

---

## 4. Enums

> **Ubicación**: `src/domain/enums/`

### 4.1 CodigoCarrera

**Archivo**: `src/domain/enums/codigo-carrera.ts`

Código identificador de una carrera universitaria.

```typescript
enum CodigoCarrera {
  ICI      = 'ICI',       // Ingeniería Civil Industrial
  IEI      = 'IEI',       // Ingeniería de Ejecución Industrial
  ANONIMO  = 'ANONIMO',   // Carrera anónima / genérica
}
```

| Valor | Significado | Uso |
|-------|-------------|-----|
| `ICI` | Ingeniería Civil Industrial | Contexto de descriptores y evaluaciones |
| `IEI` | Ingeniería de Ejecución Industrial | Contexto de descriptores y evaluaciones |
| `ANONIMO` | Carrera anónima | Evaluaciones sin contexto de carrera específico |

### 4.2 EstadoEvaluacion

**Archivo**: `src/domain/enums/estado-evaluacion.ts`

Estado del ciclo de vida de una evaluación.

```typescript
enum EstadoEvaluacion {
  EN_PROGRESO = 'EN_PROGRESO',  // Evaluación en curso
  APROBADO    = 'APROBADO',     // Evaluación aprobada (nota ≥ 4.0)
  RECHAZADO   = 'RECHAZADO',    // Evaluación rechazada (nota < 4.0 o gatekeeper)
}
```

| Valor | Significado | Transición |
|-------|-------------|------------|
| `EN_PROGRESO` | Evaluación creada, pendiente de cálculo | Estado inicial de toda evaluación |
| `APROBADO` | Nota final ≥ 4.0 | Transición desde `EN_PROGRESO` |
| `RECHAZADO` | Nota final < 4.0 o item excluyente reprobado | Transición desde `EN_PROGRESO` |

**Máquina de estados**:
```
EN_PROGRESO ──calcularNotaFinal()──→ APROBADO  (nota ≥ 4.0)
EN_PROGRESO ──calcularNotaFinal()──→ RECHAZADO (nota < 4.0)
```

### 4.3 TipoItem

**Archivo**: `src/domain/enums/tipo-item.ts`

Clasificación de un criterio de evaluación.

```typescript
enum TipoItem {
  ESTRUCTURAL     = 'ESTRUCTURAL',       // Criterio estructural / principal
  COMPLEMENTARIO  = 'COMPLEMENTARIO',    // Criterio complementario / secundario
}
```

| Valor | Significado | Uso |
|-------|-------------|-----|
| `ESTRUCTURAL` | Criterio principal | Pilar fundamental de la evaluación |
| `COMPLEMENTARIO` | Criterio secundario | Aspectos complementarios del proyecto |

**Uso en análisis**: `AnalizadorRendimiento.analizarPorCriterio()` filtra por `TipoItem`.

---

## 5. Eventos de Dominio

> **Ubicación**: `src/domain/events/`

### 5.1 DomainEvent (Abstract)

**Archivo**: `src/domain/events/domain-event.ts`

Clase base abstracta para todos los eventos de dominio del sistema.

```typescript
abstract class DomainEvent {
  public readonly eventId: string;
  public readonly occurredOn: Date;

  constructor(
    public readonly eventType: string,
  )
}
```

#### Propiedades

| Propiedad | Tipo | Descripción |
|-----------|------|-------------|
| `eventId` | `string` | Identificador único del evento (`crypto.randomUUID()`) |
| `occurredOn` | `Date` | Momento en que ocurrió el evento (`new Date()`) |
| `eventType` | `string` | Tipo/nombre del evento (definido por cada subclase) |

#### Comportamiento

- Se genera automáticamente `eventId` y `occurredOn` al instanciar
- `eventType` es el discriminador que permite identificar el tipo de evento

### 5.2 RubricaModificadaEvent

**Archivo**: `src/domain/events/rubrica-modificada-event.ts`

Evento emitido cuando una rúbrica es modificada por cambio curricular.

```typescript
class RubricaModificadaEvent extends DomainEvent {
  constructor(
    public readonly rubricaId: string,
    public readonly cursoId: string,
    public readonly versionAnterior: number,
    public readonly versionNueva: number,
    public readonly motivo: string,
  )
}
```

#### Propiedades

| Propiedad | Tipo | Descripción |
|-----------|------|-------------|
| `rubricaId` | `string` | ID de la nueva rúbrica creada |
| `cursoId` | `string` | ID del curso afectado |
| `versionAnterior` | `number` | Número de versión de la rúbrica anterior |
| `versionNueva` | `number` | Número de versión de la nueva rúbrica |
| `motivo` | `string` | Motivo del cambio (ej: "Cambio curricular") |

#### Constante de Tipo

| Propiedad | Valor |
|-----------|-------|
| `eventType` | `'RUBRICA_MODIFICADA'` |

#### Disparo

Este evento se publica en `RubricaApplicationService.actualizarRubricaPorCambioCurricular()`:

1. Se clona la rúbrica actual → nueva versión
2. Se desactiva la rúbrica anterior
3. Se guarda la nueva rúbrica
4. Se instancia `RubricaModificadaEvent` y se almacena en `domainEvents[]`
5. Los eventos pueden recuperarse con `getDomainEvents()` y limpiarse con `clearDomainEvents()`

#### Patrón de diseño

- **Domain Event**: Comunicación de Side Effects entre agregados
- **Event Sourcing (parcial)**: Los eventos se acumulan en el Application Service para su posterior procesamiento

---

## 6. Strategies

> **Ubicación**: `src/domain/strategies/`

### 6.1 IEvaluacionStrategy (Interface)

**Archivo**: `src/domain/strategies/ievaluacion-strategy.ts`

Interfaz que define el contrato para las estrategias de cálculo de evaluación.

```typescript
interface IEvaluacionStrategy {
  calcular(puntajes: PuntajeItem[], criterios: ItemCriterio[]): Nota;
}
```

#### Método

| Método | Parámetros | Retorno | Descripción |
|--------|------------|---------|-------------|
| `calcular` | `puntajes: PuntajeItem[]`, `criterios: ItemCriterio[]` | `Nota` | Calcula la nota final a partir de puntajes y criterios |

#### Patrón de diseño

- **Strategy**: Permite intercambiar el algoritmo de cálculo sin modificar las entidades

---

### 6.2 EvaluacionEstandarStrategy

**Archivo**: `src/domain/strategies/evaluacion-estandar-strategy.ts`

Implementación estándar de la estrategia de evaluación con reglas de Gatekeeper y Cascade.

```typescript
class EvaluacionEstandarStrategy implements IEvaluacionStrategy {
  private alerts: EvaluacionAlert[] = [];

  getAlerts(): EvaluacionAlert[]

  calcular(puntajes: PuntajeItem[], criterios: ItemCriterio[]): Nota
}
```

#### Tipo Auxiliar: EvaluacionAlert

```typescript
interface EvaluacionAlert {
  tipo: 'GATEKEEPER' | 'CASCADE' | 'NORMAL';
  mensaje: string;
  itemId?: string;
}
```

| Campo | Tipo | Descripción |
|-------|------|-------------|
| `tipo` | `'GATEKEEPER' \| 'CASCADE' \| 'NORMAL'` | Tipo de alerta |
| `mensaje` | `string` | Descripción legible de la alerta |
| `itemId` | `string?` | ID del item relacionado (opcional) |

#### Algoritmo de Cálculo

El método `calcular()` ejecuta tres fases secuenciales:

```
┌─────────────────────────────────────────────────┐
│  FASE 1: GATEKEEPER                             │
│  Si algún item excluyente tiene nota < 4.0      │
│  → Return Nota(1.0), evaluación RECHAZADA       │
├─────────────────────────────────────────────────┤
│  FASE 2: CASCADE (detección de inconsistencias) │
│  Si item[2] reprueba pero items[3,4,5] ≥ 5.5   │
│  → Registra alerta CASCADE (no altera nota)     │
├─────────────────────────────────────────────────┤
│  FASE 3: CÁLCULO NORMAL                         │
│  Suma ponderada Σ(nota × ponderación)           │
│  Clamp a [1.0, 7.0]                             │
│  → Return Nota(resultado)                       │
└─────────────────────────────────────────────────┘
```

##### Fase 1: GATEKEEPER

| Condición | Acción |
|-----------|--------|
| Existe un item con `esExcluyente = true` y su `notaAsignada.esAprobatoria() = false` | Registrar alerta `GATEKEEPER`, retornar `Nota.create(1.0)` |
| No hay items excluyentes reprobados | Continuar a Fase 2 |

**Alerta generada**:
```typescript
{
  tipo: 'GATEKEEPER',
  mensaje: `Item excluyente "${nombre}" con nota ${valor} < 4.0. Evaluación RECHAZADA.`,
  itemId: itemExcluyente.id
}
```

**Efecto**: La evaluación se RECHAZA automáticamente con nota 1.0, sin importar los demás puntajes.

##### Fase 2: CASCADE

| Condición | Acción |
|-----------|--------|
| Hay ≥ 6 items ordenados, item[2] (índice 2) reprobado, y promedio de items[3,4,5] ≥ 5.5 | Registrar alerta `CASCADE` |
| No se cumple la condición | Continuar a Fase 3 |

**Lógica detallada**:
1. Se ordenan los criterios por `orden` ascendente
2. Se verifica si hay al menos 6 items
3. Se obtiene el item en posición 2 (tercer criterio)
4. Si ese item tiene nota < 4.0 (no aprobatoria)
5. Se calcula el promedio de los items metodológicos (posiciones 3, 4, 5)
6. Si ese promedio ≥ 5.5, se detecta inconsistencia

**Alerta generada**:
```typescript
{
  tipo: 'CASCADE',
  mensaje: `Inconsistencia detectada: Item 3 "${nombre}" tiene nota baja (${nota}) pero items metodológicos (4,5,6) tienen promedio alto (${promedio}). Posible inconsistencia de evaluación.`,
  itemId: item3.id
}
```

**Efecto**: Solo registra una alerta. **No altera la nota final**. El cálculo continúa normalmente.

##### Fase 3: CÁLCULO NORMAL

| Paso | Operación |
|------|-----------|
| 1 | Para cada criterio, buscar su puntaje correspondiente en el mapa |
| 2 | Calcular `sumaPonderada = Σ(notaAsignada.valor × ponderacion)` |
| 3 | Aplicar clamp: `notaValor = max(1.0, min(7.0, sumaPonderada))` |
| 4 | Registrar alerta `NORMAL` |
| 5 | Retornar `Nota.create(notaValor)` |

**Alerta generada**:
```typescript
{
  tipo: 'NORMAL',
  mensaje: `Evaluación calculada normalmente. Nota final: ${notaValor.toFixed(2)}`
}
```

#### Método: getAlerts()

```typescript
getAlerts(): EvaluacionAlert[]
```

Retorna una copia de las alertas generadas en la última ejecución de `calcular()`. Se reinician al inicio de cada cálculo.

#### Invariantes

| Invariante | Descripción |
|------------|-------------|
| Gatekeeper es terminal | Si se activa, la nota es 1.0 y no se ejecutan las fases posteriores |
| Cascade es informativo | No altera la nota, solo genera una alerta |
| Nota siempre en rango | El resultado se clamp a [1.0, 7.0] |
| Alerts se resetean | Cada llamada a `calcular()` limpia las alertas previas |

#### Patrón de diseño

- **Strategy**: Implementa `IEvaluacionStrategy`
- **Chain of Responsibility (parcial)**: Las fases se ejecutan en secuencia, cada una puede cortocircuitar

---

## 7. Servicios de Dominio

> **Ubicación**: `src/domain/services/`

### 7.1 AnalizadorRendimiento

**Archivo**: `src/domain/services/analizador-rendimiento.ts`

Servicio de dominio encargado de analizar el rendimiento académico a partir de evaluaciones históricas.

```typescript
class AnalizadorRendimiento {
  analizarEvaluaciones(
    evaluaciones: EvaluacionHistorica[],
    criterios: ItemCriterio[],
  ): ResultadoAnalisis

  analizarPorCriterio(
    evaluaciones: EvaluacionHistorica[],
    tipo: TipoItem,
    criterios: ItemCriterio[],
  ): ItemAnalisis[]
}
```

#### Tipos Auxiliares

```typescript
interface ResultadoAnalisis {
  promedioGeneral: number;
  tasaAprobacion: number;
  itemsCriticos: ItemAnalisis[];
  dispersionNotas: number;
  recomendaciones: string[];
}

interface ItemAnalisis {
  itemId: string;
  nombre: string;
  promedio: number;
  desviacionEstandar: number;
  esCritico: boolean;
}
```

#### Método: analizarEvaluaciones()

```typescript
analizarEvaluaciones(
  evaluaciones: EvaluacionHistorica[],
  criterios: ItemCriterio[],
): ResultadoAnalisis
```

**Caso vacío**: Si `evaluaciones.length === 0`, retorna valores por defecto con recomendación `"No hay evaluaciones para analizar."`.

**Cálculos**:

| Métrica | Fórmula | Redondeo |
|---------|---------|----------|
| `promedioGeneral` | `Σ(notas) / len(notas)` | 2 decimales |
| `tasaAprobacion` | `aprobadas / total` | 3 decimales |
| `dispersionNotas` | `√(Σ(n - prom)² / N)` | 2 decimales |
| `itemsCriticos` | Items con `promedio < 4.0` o `esExcluyente = true` | — |

**Cálculo por item**:

| Métrica | Fórmula |
|---------|---------|
| `promedio` | `Σ(puntajesItem) / len(puntajesItem)` |
| `desviacionEstandar` | `√(Σ(n - prom)² / N)` |
| `esCritico` | `promedio < 4.0 \|\| criterio.esExcluyente` |

**Generación de recomendaciones**:

| Condición | Recomendación |
|-----------|---------------|
| `tasaAprobacion < 0.5` | "La tasa de aprobación es baja. Considere revisar los criterios de evaluación." |
| `dispersionNotas > 1.5` | "Alta dispersión en las notas. Revise la consistencia de la evaluación." |
| Item crítico con `promedio < 4.0` | `Item "${nombre}" tiene promedio bajo (${promedio}). Considere ajustar los descriptores o la enseñanza.` |
| Ninguna condición anterior | "Los resultados de evaluación son satisfactorios." |

#### Método: analizarPorCriterio()

```typescript
analizarPorCriterio(
  evaluaciones: EvaluacionHistorica[],
  tipo: TipoItem,
  criterios: ItemCriterio[],
): ItemAnalisis[]
```

Filtra los criterios por `TipoItem` y delega a `analizarEvaluaciones()`, retornando solo los `itemsCriticos` del resultado.

#### Invariantes

| Invariante | Descripción |
|------------|-------------|
| Sin efectos secundarios | El análisis no modifica las entidades de entrada |
| Solo evalúa notas finalizadas | Filtra evaluaciones con `notaFinal !== null` |
| Recomendaciones siempre presentes | El array `recomendaciones` nunca está vacío |

#### Patrón de diseño

- **Domain Service**: Lógica de dominio que no pertenece a una entidad específica
- **Pure Function (casi)**: No tiene estado; el resultado depende solo de los parámetros

---

## 8. Servicios de Aplicación

> **Ubicación**: `src/application/services/`

### 8.1 CarreraApplicationService

**Archivo**: `src/application/services/carrera-application-service.ts`

Servicio de aplicación para la gestión de carreras.

```typescript
class CarreraApplicationService {
  constructor(private readonly carreraRepo: ICarreraRepository)
}
```

#### Dependencias

| Dependencia | Tipo | Descripción |
|-------------|------|-------------|
| `carreraRepo` | `ICarreraRepository` | Repositorio de carreras (inyectado) |

#### Métodos

| Método | Firma | Retorno | Descripción |
|--------|-------|---------|-------------|
| `crearCarrera` | `(dto: CrearCarreraDTO)` | `Promise<CarreraResultDTO>` | Crea una nueva carrera |
| `obtenerCarrera` | `(id: string)` | `Promise<CarreraResultDTO \| null>` | Obtiene carrera por ID |
| `listarCarreras` | `()` | `Promise<CarreraResultDTO[]>` | Lista todas las carreras |
| `actualizarCarrera` | `(id: string, dto: ActualizarCarreraDTO)` | `Promise<CarreraResultDTO>` | Actualiza carrera existente |
| `eliminarCarrera` | `(id: string)` | `Promise<void>` | Elimina carrera por ID |

#### Detalle: crearCarrera()

1. Convierte `dto.codigo` a `CodigoCarrera`
2. Crea entidad con `Carrera.create()`
3. Persiste con `carreraRepo.save()`
4. Convierte a `CarreraResultDTO`

#### Detalle: actualizarCarrera()

1. Busca la carrera existente (`carreraRepo.findById()`)
2. Si no existe, lanza `Error("Carrera ${id} no encontrada")`
3. Crea nueva instancia con campos actualizados (merge: `dto ?? valorActual`)
4. Actualiza `updatedAt` a `new Date()`
5. Persiste con `carreraRepo.update()`

**Patrón de actualización**: Crear nueva instancia en lugar de mutar (inmutabilidad parcial).

#### Mapper privado

```typescript
private toResult(carrera: Carrera): CarreraResultDTO
```

Convierte entidad → DTO. Serializa `createdAt` y `updatedAt` a ISO string.

---

### 8.2 CursoApplicationService

**Archivo**: `src/application/services/curso-application-service.ts`

Servicio de aplicación para la gestión de cursos y secciones.

```typescript
class CursoApplicationService {
  constructor(
    private readonly cursoRepo: ICursoRepository,
    private readonly seccionRepo: ISeccionRepository,
  )
}
```

#### Dependencias

| Dependencia | Tipo | Descripción |
|-------------|------|-------------|
| `cursoRepo` | `ICursoRepository` | Repositorio de cursos |
| `seccionRepo` | `ISeccionRepository` | Repositorio de secciones |

#### Métodos

| Método | Firma | Retorno | Descripción |
|--------|-------|---------|-------------|
| `crearCurso` | `(dto: CrearCursoDTO)` | `Promise<CursoResultDTO>` | Crea un nuevo curso |
| `obtenerCurso` | `(id: string)` | `Promise<CursoResultDTO \| null>` | Obtiene curso por ID |
| `listarCursos` | `()` | `Promise<CursoResultDTO[]>` | Lista todos los cursos |
| `eliminarCurso` | `(id: string)` | `Promise<void>` | Elimina curso por ID |
| `crearSeccion` | `(dto: CrearSeccionDTO)` | `Promise<SeccionResultDTO>` | Crea sección usando `Curso.crearSeccion()` |
| `listarSeccionesPorCurso` | `(cursoId: string)` | `Promise<SeccionResultDTO[]>` | Lista secciones de un curso |
| `obtenerSeccion` | `(id: string)` | `Promise<SeccionResultDTO \| null>` | Obtiene sección por ID |
| `eliminarSeccion` | `(id: string)` | `Promise<void>` | Elimina sección por ID |

#### Detalle: crearSeccion()

1. Busca el curso por `dto.cursoId`
2. Si no existe, lanza `Error("Curso ${dto.cursoId} no encontrado")`
3. Delega la creación al método de dominio `curso.crearSeccion()`
4. Persiste la sección con `seccionRepo.save()`

**Importante**: La lógica de creación de la sección reside en la entidad `Curso`, no en el servicio de aplicación. El servicio solo orquesta.

#### Mappers privados

```typescript
private toCursoResult(curso: Curso): CursoResultDTO
private toSeccionResult(seccion: SeccionCurso): SeccionResultDTO
```

---

### 8.3 EvaluacionApplicationService

**Archivo**: `src/application/services/evaluacion-application-service.ts`

Servicio de aplicación para consultas de evaluaciones y análisis de rendimiento.

```typescript
class EvaluacionApplicationService {
  constructor(
    private readonly evaluacionRepo: IEvaluacionRepository,
    private readonly rubricaRepo: IRubricaRepository,
    private readonly carreraRepo: ICarreraRepository,
  )
}
```

#### Dependencias

| Dependencia | Tipo | Descripción |
|-------------|------|-------------|
| `evaluacionRepo` | `IEvaluacionRepository` | Repositorio de evaluaciones |
| `rubricaRepo` | `IRubricaRepository` | Repositorio de rúbricas (para obtener criterios) |
| `carreraRepo` | `ICarreraRepository` | Repositorio de carreras (inyectado, disponible) |

#### Métodos

| Método | Firma | Retorno | Descripción |
|--------|-------|---------|-------------|
| `obtenerEvaluacion` | `(id: string)` | `Promise<EvaluacionResultDTO \| null>` | Obtiene evaluación por ID |
| `listarEvaluacionesPorSeccion` | `(seccionId: string)` | `Promise<EvaluacionResultDTO[]>` | Lista evaluaciones de una sección |
| `listarEvaluacionesPorRubrica` | `(rubricaId: string)` | `Promise<EvaluacionResultDTO[]>` | Lista evaluaciones por rúbrica |
| `listarEvaluacionesPorCurso` | `(cursoId: string)` | `Promise<EvaluacionResultDTO[]>` | Lista evaluaciones históricas de un curso |
| `analizarRendimiento` | `(cursoId: string)` | `Promise<ResultadoAnalisis>` | Analiza rendimiento de un curso |

#### Detalle: analizarRendimiento()

1. Obtiene evaluaciones históricas por curso (`evaluacionRepo.findHistoricasPorCurso()`)
2. Si hay evaluaciones, obtiene la rúbrica de la primera para extraer criterios
3. Instancia `AnalizadorRendimiento` y ejecuta `analizarEvaluaciones()`
4. Retorna `ResultadoAnalisis`

**Nota**: Usa la rúbrica de la primera evaluación como referencia para los criterios. Esto asume que todas las evaluaciones de un curso usan la misma rúbrica (o una versión compatible).

#### Mapper privado

```typescript
private toResult(ev: EvaluacionHistorica): EvaluacionResultDTO
```

Incluye mapeo de `puntajes` con `itemId`, `notaAsignada.valor`, y `observaciones`.

---

### 8.4 RubricaApplicationService

**Archivo**: `src/application/services/rubrica-application-service.ts`

Servicio de aplicación para la gestión de rúbricas y evaluaciones de proyectos. Es el servicio más complejo del sistema.

```typescript
class RubricaApplicationService {
  private domainEvents: DomainEvent[] = [];

  constructor(
    private readonly rubricaRepo: IRubricaRepository,
    private readonly evaluacionRepo: IEvaluacionRepository,
  )
}
```

#### Dependencias

| Dependencia | Tipo | Descripción |
|-------------|------|-------------|
| `rubricaRepo` | `IRubricaRepository` | Repositorio de rúbricas |
| `evaluacionRepo` | `IEvaluacionRepository` | Repositorio de evaluaciones |

#### Estado Interno

| Propiedad | Tipo | Descripción |
|-----------|------|-------------|
| `domainEvents` | `DomainEvent[]` | Acumulador de eventos de dominio generados |

#### Métodos

| Método | Firma | Retorno | Descripción |
|--------|-------|---------|-------------|
| `crearRubrica` | `(dto: CrearRubricaDTO)` | `Promise<RubricaResultDTO>` | Crea rúbrica con items y descriptores |
| `actualizarRubricaPorCambioCurricular` | `(cursoId: string, jsonDef: ActualizarRubricaDTO)` | `Promise<RubricaResultDTO>` | Versiona la rúbrica por cambio curricular |
| `evaluarProyectoAlumno` | `(dto: EvaluarProyectoDTO)` | `Promise<EvaluacionResultDTO>` | Evalúa un proyecto de alumno |
| `obtenerRubrica` | `(id: string)` | `Promise<RubricaResultDTO \| null>` | Obtiene rúbrica por ID |
| `listarRubricasPorCurso` | `(cursoId: string)` | `Promise<RubricaResultDTO[]>` | Lista rúbricas de un curso |
| `obtenerEvaluacion` | `(id: string)` | `Promise<EvaluacionResultDTO \| null>` | Obtiene evaluación por ID |
| `listarEvaluacionesPorSeccion` | `(seccionId: string)` | `Promise<EvaluacionResultDTO[]>` | Lista evaluaciones por sección |
| `getDomainEvents` | `()` | `DomainEvent[]` | Retorna copia de eventos acumulados |
| `clearDomainEvents` | `()` | `void` | Limpia los eventos acumulados |

#### Detalle: crearRubrica()

1. Crea `RubricaVersionada` con `RubricaVersionada.create()`
2. Para cada `itemDto` en `dto.items`:
   a. Crea `ItemCriterio` con `ItemCriterio.create()`
   b. Si hay `itemDto.descriptores`, crea cada `DescriptorDesempeno` y los agrega al item
3. Establece todos los items con `rubrica.establecerItems()` → valida ponderaciones
4. Persiste con `rubricaRepo.save()`
5. Retorna `RubricaResultDTO`

#### Detalle: actualizarRubricaPorCambioCurricular()

Flujo de versionamiento:

```
┌──────────────────────────────────────────────────────────────┐
│ 1. Buscar rúbrica activa para el curso                      │
│    → rubricaRepo.findActivaByCursoId(cursoId)                │
│    → Error si no existe                                      │
├──────────────────────────────────────────────────────────────┤
│ 2. Guardar versionAnterior = rubricaActual.version           │
├──────────────────────────────────────────────────────────────┤
│ 3. Clonar para nueva versión                                │
│    → rubricaActual.clonarParaNuevaVersion(titulo)            │
│    → Si jsonDef.items existe, reemplazar items en el clon   │
├──────────────────────────────────────────────────────────────┤
│ 4. Desactivar rúbrica anterior                              │
│    → rubricaActual.desactivar()                              │
│    → rubricaRepo.update(rubricaActual)                       │
├──────────────────────────────────────────────────────────────┤
│ 5. Guardar nueva rúbrica                                    │
│    → rubricaRepo.save(nuevaRubrica)                          │
├──────────────────────────────────────────────────────────────┤
│ 6. Publicar evento de dominio                               │
│    → new RubricaModificadaEvent(...)                         │
│    → this.domainEvents.push(event)                           │
├──────────────────────────────────────────────────────────────┤
│ 7. Retornar RubricaResultDTO de la nueva versión            │
└──────────────────────────────────────────────────────────────┘
```

**Evento publicado**:
```typescript
new RubricaModificadaEvent(
  saved.id,          // rubricaId
  cursoId,           // cursoId
  versionAnterior,   // versionAnterior
  saved.version,     // versionNueva
  jsonDef.motivo ?? 'Cambio curricular'  // motivo
)
```

#### Detalle: evaluarProyectoAlumno()

Flujo completo de evaluación:

```
┌──────────────────────────────────────────────────────────────┐
│ 1. Buscar rúbrica                                           │
│    → rubricaRepo.findById(dto.rubricaId)                     │
│    → Error si no existe                                      │
├──────────────────────────────────────────────────────────────┤
│ 2. Crear evaluación                                         │
│    → EvaluacionHistorica.create({...dto})                    │
│    → Estado inicial: EN_PROGRESO                             │
├──────────────────────────────────────────────────────────────┤
│ 3. Registrar puntajes                                       │
│    → Para cada notaDto en dto.notas:                         │
│      - Nota.create(notaDto.nota)                             │
│      - evaluacion.registrarPuntaje(itemId, nota, obs)        │
├──────────────────────────────────────────────────────────────┤
│ 4. Calcular nota final                                      │
│    → strategy = new EvaluacionEstandarStrategy()             │
│    → evaluacion.calcularNotaFinal(strategy, rubrica.items)   │
│    → Estado cambia a APROBADO o RECHAZADO                    │
├──────────────────────────────────────────────────────────────┤
│ 5. Almacenar alertas en metadata                            │
│    → if (strategy.getAlerts().length > 0)                    │
│      → evaluacion.establecerMetadata({ alerts })             │
├──────────────────────────────────────────────────────────────┤
│ 6. Persistir evaluación                                     │
│    → evaluacionRepo.save(evaluacion)                         │
├──────────────────────────────────────────────────────────────┤
│ 7. Retornar EvaluacionResultDTO                             │
└──────────────────────────────────────────────────────────────┘
```

#### Mappers privados

```typescript
private toRubricaResult(rubrica: RubricaVersionada): RubricaResultDTO
private toItemCriterioResult(item: ItemCriterio): ItemCriterioResultDTO
private toDescriptorResult(desc: DescriptorDesempeno): DescriptorResultDTO
private toEvaluacionResult(ev: EvaluacionHistorica): EvaluacionResultDTO
private toPuntajeResult(p: PuntajeItem): PuntajeResultDTO
```

---

## 9. DTOs

> **Ubicación**: `src/application/dto/`

### 9.1 Carrera DTOs

**Archivo**: `src/application/dto/carrera-dto.ts`

#### CrearCarreraDTO

```typescript
interface CrearCarreraDTO {
  codigo: string;           // Valores: 'ICI' | 'IEI' | 'ANONIMO'
  nombre: string;           // Requerido
  descripcion?: string | null;
  perfilEgreso: string[];   // Requerido, al menos un elemento
}
```

#### ActualizarCarreraDTO

```typescript
interface ActualizarCarreraDTO {
  nombre?: string;
  descripcion?: string | null;
  perfilEgreso?: string[];
}
```

**Nota**: Todos los campos son opcionales. Se usa merge con valores existentes.

#### CarreraResultDTO

```typescript
interface CarreraResultDTO {
  id: string;
  codigo: string;
  nombre: string;
  descripcion: string | null;
  perfilEgreso: string[];
  createdAt: string;   // ISO 8601
  updatedAt: string;   // ISO 8601
}
```

---

### 9.2 Curso DTOs

**Archivo**: `src/application/dto/curso-dto.ts`

#### CrearCursoDTO

```typescript
interface CrearCursoDTO {
  programaAsignaturaId: string;  // FK requerida
  codigoCurso: string;           // Requerido
  nombre: string;                // Requerido
}
```

#### CrearSeccionDTO

```typescript
interface CrearSeccionDTO {
  cursoId: string;              // FK requerida
  periodoAcademico: string;     // Requerido, ej: "2026-1"
  paralelo: string;             // Requerido, ej: "1"
}
```

#### CursoResultDTO

```typescript
interface CursoResultDTO {
  id: string;
  programaAsignaturaId: string;
  codigoCurso: string;
  nombre: string;
  createdAt: string;   // ISO 8601
  updatedAt: string;   // ISO 8601
}
```

#### SeccionResultDTO

```typescript
interface SeccionResultDTO {
  id: string;
  cursoId: string;
  periodoAcademico: string;
  paralelo: string;
  createdAt: string;   // ISO 8601
  updatedAt: string;   // ISO 8601
}
```

---

### 9.3 Evaluación DTOs

**Archivo**: `src/application/dto/evaluacion-dto.ts`

#### CrearEvaluacionDTO

```typescript
interface CrearEvaluacionDTO {
  usuario: string;               // Requerido
  mallaId: string;               // FK requerida
  anio: number;                  // Requerido
  semestre: number;              // 1 | 2
  rubricaId: string;             // FK requerida
  carreraId: string;             // FK requerida
  seccionId?: string | null;     // Opcional
  cantidadEstudiantes?: number;  // Default 1
}
```

#### RegistrarPuntajeDTO

```typescript
interface RegistrarPuntajeDTO {
  itemId: string;               // FK al criterio
  nota: number;                 // 1.0–7.0
  observaciones?: string;       // Opcional
}
```

#### EvaluarProyectoDTO

```typescript
interface EvaluarProyectoDTO {
  usuario: string;
  mallaId: string;
  anio: number;
  semestre: number;
  rubricaId: string;
  carreraId: string;
  seccionId?: string | null;
  notas: RegistrarPuntajeDTO[];           // Array de puntajes
  cantidadEstudiantes?: number;
  nombreProyecto?: string | null;
  nombreEstudiante1?: string | null;
  nombreEstudiante2?: string | null;
}
```

#### EvaluacionResultDTO

```typescript
interface EvaluacionResultDTO {
  id: string;
  usuario: string;
  mallaId: string;
  anio: number;
  semestre: number;
  seccionId: string | null;
  rubricaId: string;
  carreraId: string;
  estado: string;                          // 'EN_PROGRESO' | 'APROBADO' | 'RECHAZADO'
  notaFinal: number | null;                // null si EN_PROGRESO
  observaciones: string | null;
  metadata: Record<string, unknown> | null; // Contiene alerts si existen
  puntajes: PuntajeResultDTO[];
  fechaRegistro: string;                   // ISO 8601
  nombreProyecto: string | null;
  nombreEstudiante1: string | null;
  nombreEstudiante2: string | null;
}
```

#### PuntajeResultDTO

```typescript
interface PuntajeResultDTO {
  itemId: string;
  notaAsignada: number;       // Valor numérico del VO Nota
  observaciones: string | null;
}
```

---

### 9.4 Rúbrica DTOs

**Archivo**: `src/application/dto/rubrica-dto.ts`

#### CrearRubricaDTO

```typescript
interface CrearRubricaDTO {
  cursoId: string;                    // FK requerida
  titulo: string;                     // Requerido
  items: CrearItemCriterioDTO[];      // Al menos un item
}
```

#### CrearItemCriterioDTO

```typescript
interface CrearItemCriterioDTO {
  nombre: string;
  ponderacion: number;               // 0–1
  tipo: string;                       // 'ESTRUCTURAL' | 'COMPLEMENTARIO'
  esExcluyente?: boolean;             // Default false
  descripcion?: string | null;
  minPalabras?: number | null;
  maxPalabras?: number | null;
  orden?: number;                     // Default: índice del array
  descriptores?: CrearDescriptorDTO[];
}
```

#### CrearDescriptorDTO

```typescript
interface CrearDescriptorDTO {
  notaNivel: number;                  // 1–7
  etiqueta: string;                   // Ej: "Excelente", "Satisfactorio"
  contextoCarrera: string;            // 'ICI' | 'IEI' | 'ANONIMO'
  contextoEstudiantes: number;        // 0, 1, 2
  bulletPoints: string[];
}
```

#### ActualizarRubricaDTO

```typescript
interface ActualizarRubricaDTO {
  titulo?: string;
  items?: CrearItemCriterioDTO[];
  motivo?: string;                    // Motivo del cambio curricular
}
```

#### RubricaResultDTO

```typescript
interface RubricaResultDTO {
  id: string;
  cursoId: string;
  titulo: string;
  version: number;
  esActiva: boolean;
  fechaInicioValidez: string;         // ISO 8601
  fechaFinValidez: string | null;     // ISO 8601
  metadata: string | null;            // JSON string
  items: ItemCriterioResultDTO[];
}
```

#### ItemCriterioResultDTO

```typescript
interface ItemCriterioResultDTO {
  id: string;
  nombre: string;
  ponderacion: number;
  tipo: string;
  esExcluyente: boolean;
  descripcion: string | null;
  minPalabras: number | null;
  maxPalabras: number | null;
  orden: number;
  descriptores: DescriptorResultDTO[];
}
```

#### DescriptorResultDTO

```typescript
interface DescriptorResultDTO {
  id: string;
  notaNivel: number;
  etiqueta: string;
  contextoCarrera: string;
  contextoEstudiantes: number;
  bulletPoints: string[];
}
```

---

### 9.5 Resumen Completo de DTOs

| DTO | Tipo | Archivo | Uso |
|-----|------|---------|-----|
| `CrearCarreraDTO` | Input | `carrera-dto.ts` | Crear carrera |
| `ActualizarCarreraDTO` | Input | `carrera-dto.ts` | Actualizar carrera |
| `CarreraResultDTO` | Output | `carrera-dto.ts` | Resultado de carrera |
| `CrearCursoDTO` | Input | `curso-dto.ts` | Crear curso |
| `CrearSeccionDTO` | Input | `curso-dto.ts` | Crear sección |
| `CursoResultDTO` | Output | `curso-dto.ts` | Resultado de curso |
| `SeccionResultDTO` | Output | `curso-dto.ts` | Resultado de sección |
| `CrearEvaluacionDTO` | Input | `evaluacion-dto.ts` | Crear evaluación |
| `RegistrarPuntajeDTO` | Input | `evaluacion-dto.ts` | Registrar puntaje |
| `EvaluarProyectoDTO` | Input | `evaluacion-dto.ts` | Evaluar proyecto completo |
| `EvaluacionResultDTO` | Output | `evaluacion-dto.ts` | Resultado de evaluación |
| `PuntajeResultDTO` | Output | `evaluacion-dto.ts` | Resultado de puntaje |
| `CrearRubricaDTO` | Input | `rubrica-dto.ts` | Crear rúbrica |
| `CrearItemCriterioDTO` | Input | `rubrica-dto.ts` | Item dentro de crear rúbrica |
| `CrearDescriptorDTO` | Input | `rubrica-dto.ts` | Descriptor dentro de crear item |
| `ActualizarRubricaDTO` | Input | `rubrica-dto.ts` | Actualizar rúbrica por cambio curricular |
| `RubricaResultDTO` | Output | `rubrica-dto.ts` | Resultado de rúbrica |
| `ItemCriterioResultDTO` | Output | `rubrica-dto.ts` | Resultado de item criterio |
| `DescriptorResultDTO` | Output | `rubrica-dto.ts` | Resultado de descriptor |

---

## 10. Interfaces de Repositorio

> **Ubicación**: `src/application/repositories/`

### 10.1 ICarreraRepository

**Archivo**: `src/application/repositories/icarrera-repository.ts`

```typescript
interface ICarreraRepository {
  findById(id: string): Promise<Carrera | null>;
  findByCodigo(codigo: string): Promise<Carrera | null>;
  findAll(): Promise<Carrera[]>;
  save(carrera: Carrera): Promise<Carrera>;
  update(carrera: Carrera): Promise<Carrera>;
  delete(id: string): Promise<void>;
}
```

| Método | Descripción | Notas |
|--------|-------------|-------|
| `findById` | Búsqueda por ID | Retorna `null` si no existe |
| `findByCodigo` | Búsqueda por código de carrera | Usa el índice `@@index([codigo])` |
| `findAll` | Obtener todas las carreras | Sin paginación |
| `save` | Crear nueva carrera | Retorna la entidad persistida |
| `update` | Actualizar carrera existente | Retorna la entidad actualizada |
| `delete` | Eliminar carrera por ID | Eliminación física |

---

### 10.2 ICursoRepository

**Archivo**: `src/application/repositories/icurso-repository.ts`

```typescript
interface ICursoRepository {
  findById(id: string): Promise<Curso | null>;
  findAll(): Promise<Curso[]>;
  save(curso: Curso): Promise<Curso>;
  update(curso: Curso): Promise<Curso>;
  delete(id: string): Promise<void>;
}
```

| Método | Descripción | Notas |
|--------|-------------|-------|
| `findById` | Búsqueda por ID | Retorna `null` si no existe |
| `findAll` | Obtener todos los cursos | Sin paginación |
| `save` | Crear nuevo curso | Retorna la entidad persistida |
| `update` | Actualizar curso existente | Retorna la entidad actualizada |
| `delete` | Eliminar curso por ID | Eliminación física |

---

### 10.3 IEvaluacionRepository

**Archivo**: `src/application/repositories/ievaluacion-repository.ts`

```typescript
interface IEvaluacionRepository {
  findById(id: string): Promise<EvaluacionHistorica | null>;
  findBySeccionId(seccionId: string): Promise<EvaluacionHistorica[]>;
  findByRubricaId(rubricaId: string): Promise<EvaluacionHistorica[]>;
  findHistoricasPorCurso(cursoId: string): Promise<EvaluacionHistorica[]>;
  save(evaluacion: EvaluacionHistorica): Promise<EvaluacionHistorica>;
  update(evaluacion: EvaluacionHistorica): Promise<EvaluacionHistorica>;
  delete(id: string): Promise<void>;
}
```

| Método | Descripción | Notas |
|--------|-------------|-------|
| `findById` | Búsqueda por ID | Incluye puntajes asociados |
| `findBySeccionId` | Evaluaciones de una sección | Ordenado por `fechaRegistro DESC` |
| `findByRubricaId` | Evaluaciones por rúbrica | Ordenado por `fechaRegistro DESC` |
| `findHistoricasPorCurso` | Evaluaciones de un curso (a través de secciones) | Usa `seccion.cursoId` como filtro |
| `save` | Crear evaluación con puntajes | Cascade create de `PuntajeItem` |
| `update` | Actualizar evaluación y puntajes | Delete + recreate de puntajes |
| `delete` | Eliminar evaluación | Cascade delete de puntajes (Prisma) |

---

### 10.4 IRubricaRepository

**Archivo**: `src/application/repositories/irubrica-repository.ts`

```typescript
interface IRubricaRepository {
  findById(id: string): Promise<RubricaVersionada | null>;
  findActivaByCursoId(cursoId: string): Promise<RubricaVersionada | null>;
  findVigentePorCurso(cursoId: string, fecha: Date): Promise<RubricaVersionada | null>;
  findByCursoId(cursoId: string): Promise<RubricaVersionada[]>;
  save(rubrica: RubricaVersionada): Promise<RubricaVersionada>;
  update(rubrica: RubricaVersionada): Promise<RubricaVersionada>;
  delete(id: string): Promise<void>;
}
```

| Método | Descripción | Notas |
|--------|-------------|-------|
| `findById` | Búsqueda por ID | Incluye items y descriptores |
| `findActivaByCursoId` | Rúbrica activa de un curso | `esActiva = true`, ordenada por `version DESC` |
| `findVigentePorCurso` | Rúbrica vigente en una fecha | `esActiva = true` y `fechaInicioValidez <= fecha` |
| `findByCursoId` | Todas las rúbricas de un curso | Ordenadas por `version DESC` |
| `save` | Crear rúbrica con items y descriptores | Cascade create |
| `update` | Actualizar datos de la rúbrica | No actualiza items (solo header) |
| `delete` | Eliminar rúbrica | Cascade delete de items y descriptores (Prisma) |

---

### 10.5 ISeccionRepository

**Archivo**: `src/application/repositories/iseccion-repository.ts`

```typescript
interface ISeccionRepository {
  findById(id: string): Promise<SeccionCurso | null>;
  findByCursoId(cursoId: string): Promise<SeccionCurso[]>;
  save(seccion: SeccionCurso): Promise<SeccionCurso>;
  update(seccion: SeccionCurso): Promise<SeccionCurso>;
  delete(id: string): Promise<void>;
}
```

| Método | Descripción | Notas |
|--------|-------------|-------|
| `findById` | Búsqueda por ID | Retorna `null` si no existe |
| `findByCursoId` | Secciones de un curso | Sin ordenamiento definido |
| `save` | Crear nueva sección | Retorna la entidad persistida |
| `update` | Actualizar sección existente | Retorna la entidad actualizada |
| `delete` | Eliminar sección por ID | Eliminación física |

---

## 11. Infraestructura — Repositorios Prisma

> **Ubicación**: `src/infrastructure/repositories/`

### 11.1 PrismaCarreraRepository

**Archivo**: `src/infrastructure/repositories/prisma-carrera-repository.ts`

```typescript
class PrismaCarreraRepository implements ICarreraRepository
```

#### Mapeo Registro Prisma → Entidad Dominio

| Campo Prisma | Tipo Prisma | Campo Entidad | Tipo Dominio | Transformación |
|--------------|-------------|---------------|--------------|----------------|
| `id` | `String` | `id` | `string` | Directa |
| `codigo` | `String` | `codigo` | `CodigoCarrera` | Cast `as CodigoCarrera` |
| `nombre` | `String` | `nombre` | `string` | Directa |
| `descripcion` | `String?` | `descripcion` | `string \| null` | Directa |
| `perfilEgreso` | `String` | `perfilEgreso` | `string[]` | **`JSON.parse()`** — parseado de JSON text |
| `createdAt` | `DateTime` | `createdAt` | `Date` | Directa |
| `updatedAt` | `DateTime` | `updatedAt` | `Date` | Directa |

#### Mapeo Entidad Dominio → Registro Prisma (save/update)

| Campo Entidad | Transformación a Prisma |
|---------------|------------------------|
| `perfilEgreso` | **`JSON.stringify()`** — serializado a JSON text |

#### Manejo de Errores

- Si `JSON.parse(record.perfilEgreso)` falla, se usa `[]` como valor por defecto
- Esto garantiza que la reconstrucción del dominio nunca falla por datos corruptos

---

### 11.2 PrismaCursoRepository

**Archivo**: `src/infrastructure/repositories/prisma-curso-repository.ts`

```typescript
class PrismaCursoRepository implements ICursoRepository
```

#### Mapeo Registro Prisma → Entidad Dominio

| Campo Prisma | Tipo Prisma | Campo Entidad | Tipo Dominio | Transformación |
|--------------|-------------|---------------|--------------|----------------|
| `id` | `String` | `id` | `string` | Directa |
| `programaAsignaturaId` | `String` | `programaAsignaturaId` | `string` | Directa |
| `codigoCurso` | `String` | `codigoCurso` | `string` | Directa |
| `nombre` | `String` | `nombre` | `string` | Directa |
| `createdAt` | `DateTime` | `createdAt` | `Date` | Directa |
| `updatedAt` | `DateTime` | `updatedAt` | `Date` | Directa |

**Nota**: Este repositorio no requiere transformaciones especiales. Mapeo 1:1.

---

### 11.3 PrismaEvaluacionRepository

**Archivo**: `src/infrastructure/repositories/prisma-evaluacion-repository.ts`

```typescript
class PrismaEvaluacionRepository implements IEvaluacionRepository
```

#### Mapeo Registro Prisma → Entidad Dominio

| Campo Prisma | Tipo Prisma | Campo Entidad | Tipo Dominio | Transformación |
|--------------|-------------|---------------|--------------|----------------|
| `id` | `String` | `id` | `string` | Directa |
| `usuario` | `String` | `usuario` | `string` | Directa |
| `mallaId` | `String` | `mallaId` | `string` | Directa |
| `anio` | `Int` | `anio` | `number` | Directa |
| `semestre` | `Int` | `semestre` | `number` | Directa |
| `rubricaId` | `String` | `rubricaId` | `string` | Directa |
| `carreraId` | `String` | `carreraId` | `string` | Directa |
| `fechaRegistro` | `DateTime` | `fechaRegistro` | `Date` | Directa |
| `cantidadEstudiantes` | `Int` | `cantidadEstudiantes` | `number` | Directa |
| `estado` | `String` | `_estado` | `EstadoEvaluacion` | Cast `as EstadoEvaluacion` |
| `notaFinal` | `Float?` | `_notaFinal` | `Nota \| null` | **`Nota.create(notaFinal)`** si no es null |
| `observaciones` | `String?` | `_observaciones` | `string \| null` | Directa |
| `metadata` | `String?` | `_metadata` | `Record<string, unknown> \| null` | **`JSON.parse()`** |
| `seccionId` | `String?` | `seccionId` | `string \| null` | Directa |
| `nombreProyecto` | `String?` | `nombreProyecto` | `string \| null` | Directa |
| `nombreEstudiante1` | `String?` | `nombreEstudiante1` | `string \| null` | Directa |
| `nombreEstudiante2` | `String?` | `nombreEstudiante2` | `string \| null` | Directa |
| `createdAt` | `DateTime` | `createdAt` | `Date` | Directa |
| `updatedAt` | `DateTime` | `updatedAt` | `Date` | Directa |

#### Mapeo de Puntajes (Cascade)

**Reconstrucción de puntajes** (`toDomain`):

1. Se incluye `puntajes: true` en las consultas Prisma
2. Para cada registro de puntaje:
   - Se reconstruye el VO `Nota` con `Nota.create(puntajeRecord.notaAsignada)`
   - Se llama a `evaluacion.registrarPuntaje(itemId, nota, observaciones)` para poblar `_puntajes`

**Creación de puntajes** (`save`):

1. Se crea la evaluación principal
2. Para cada `PuntajeItem` en `evaluacion.puntajes`:
   - Se crea registro individual con `db.puntajeItem.create()`
   - `notaAsignada.valor` se almacena como `Float`

**Actualización de puntajes** (`update`):

1. Se elimina todos los puntajes existentes: `db.puntajeItem.deleteMany({ where: { evaluacionId } })`
2. Se recrean los puntajes actualizados

> **Optimización pendiente**: La estrategia delete-all + recreate podría reemplazarse por upsert individual para mejor rendimiento.

#### Mapeo Entidad → Prisma (save/update)

| Campo Entidad | Transformación a Prisma |
|---------------|------------------------|
| `notaFinal` | `notaFinal?.valor ?? null` — extrae valor numérico del VO |
| `metadata` | `JSON.stringify(metadata)` si no es null |
| `puntajes` | Creación secuencial de registros individuales |

#### Consultas Especiales

| Método | Query Prisma |
|--------|-------------|
| `findHistoricasPorCurso` | `where: { seccion: { cursoId } }` — navega a través de la relación SeccionCurso |

---

### 11.4 PrismaRubricaRepository

**Archivo**: `src/infrastructure/repositories/prisma-rubrica-repository.ts`

```typescript
class PrismaRubricaRepository implements IRubricaRepository
```

#### Mapeo Registro Prisma → Entidad Dominio

**Nivel Rúbrica**:

| Campo Prisma | Tipo Prisma | Campo Entidad | Tipo Dominio | Transformación |
|--------------|-------------|---------------|--------------|----------------|
| `id` | `String` | `id` | `string` | Directa |
| `cursoId` | `String` | `cursoId` | `string` | Directa |
| `titulo` | `String` | `titulo` | `string` | Directa |
| `version` | `Int` | `version` | `number` | Directa |
| `fechaInicioValidez` | `DateTime` | `fechaInicioValidez` | `Date` | Directa |
| `fechaFinValidez` | `DateTime?` | `fechaFinValidez` | `Date \| null` | Directa |
| `esActiva` | `Boolean` | `esActiva` | `boolean` | Directa |
| `metadata` | `String?` | `metadata` | `string \| null` | Directa (ya es string en dominio) |
| `createdAt` | `DateTime` | `createdAt` | `Date` | Directa |
| `updatedAt` | `DateTime` | `updatedAt` | `Date` | Directa |

**Nivel ItemCriterio** (incluido en consulta):

| Campo Prisma | Tipo Prisma | Campo Entidad | Tipo Dominio | Transformación |
|--------------|-------------|---------------|--------------|----------------|
| `id` | `String` | `id` | `string` | Directa |
| `rubricaId` | `String` | `rubricaId` | `string` | Directa |
| `nombre` | `String` | `nombre` | `string` | Directa |
| `ponderacion` | `Float` | `ponderacion` | `number` | Directa |
| `tipo` | `String` | `tipo` | `TipoItem` | Cast `as TipoItem` |
| `esExcluyente` | `Boolean` | `esExcluyente` | `boolean` | Directa |
| `descripcion` | `String?` | `descripcion` | `string \| null` | Directa |
| `minPalabras` | `Int?` | `minPalabras` | `number \| null` | Directa |
| `maxPalabras` | `Int?` | `maxPalabras` | `number \| null` | Directa |
| `orden` | `Int` | `orden` | `number` | Directa |
| `createdAt` | `DateTime` | `createdAt` | `Date` | Directa |
| `updatedAt` | `DateTime` | `updatedAt` | `Date` | Directa |

**Nivel DescriptorDesempeno** (incluido en consulta):

| Campo Prisma | Tipo Prisma | Campo Entidad | Tipo Dominio | Transformación |
|--------------|-------------|---------------|--------------|----------------|
| `id` | `String` | `id` | `string` | Directa |
| `itemId` | `String` | `itemId` | `string` | Directa |
| `notaNivel` | `Int` | `notaNivel` | `number` | Directa |
| `etiqueta` | `String` | `etiqueta` | `string` | Directa |
| `contextoCarrera` | `String` | `contextoCarrera` | `CodigoCarrera` | Cast `as CodigoCarrera` |
| `contextoEstudiantes` | `Int` | `contextoEstudiantes` | `number` | Directa |
| `bulletPoints` | `String` | `bulletPoints` | `string[]` | **`JSON.parse()`** |
| `createdAt` | `DateTime` | `createdAt` | `Date` | Directa |
| `updatedAt` | `DateTime` | `updatedAt` | `Date` | Directa |

#### Cascade Create (save)

La creación de una rúbrica implica tres niveles de inserción secuencial:

```
1. db.rubricaVersionada.create({...})         → Rúbrica
2. Para cada item:
   db.itemCriterio.create({...})               → Item
3. Para cada descriptor del item:
   db.descriptorDesempeno.create({...})         → Descriptor
```

**Transformaciones en create**:
- `desc.bulletPoints` → `JSON.stringify(desc.bulletPoints)` (string[] → string)

#### Reconstrucción del Dominio (toDomain)

1. Instanciar `RubricaVersionada` con constructor
2. Para cada item:
   a. Instanciar `ItemCriterio` con constructor (no usa `create()` para evitar re-validación)
   b. Para cada descriptor:
      - Parsear `bulletPoints` con `JSON.parse()` (con fallback a `[]`)
      - Instanciar `DescriptorDesempeno` con constructor
   c. Establecer descriptores con `item.establecerDescriptores(descriptores)`
3. Establecer items con `rubrica.establecerItems(items)`

**Nota**: `establecerItems()` ejecuta `validarPonderaciones()`, lo cual es redundante para datos que ya fueron validados. Esto es aceptable como protección de invariantes.

#### Consultas con Includes

Todas las consultas usan includes anidados para reconstruir el agregado completo:

```typescript
include: {
  items: {
    orderBy: { orden: 'asc' },
    include: {
      descriptores: true,
    },
  },
}
```

---

### 11.5 PrismaSeccionRepository

**Archivo**: `src/infrastructure/repositories/prisma-seccion-repository.ts`

```typescript
class PrismaSeccionRepository implements ISeccionRepository
```

#### Mapeo Registro Prisma → Entidad Dominio

| Campo Prisma | Tipo Prisma | Campo Entidad | Tipo Dominio | Transformación |
|--------------|-------------|---------------|--------------|----------------|
| `id` | `String` | `id` | `string` | Directa |
| `cursoId` | `String` | `cursoId` | `string` | Directa |
| `periodoAcademico` | `String` | `periodoAcademico` | `string` | Directa |
| `paralelo` | `String` | `paralelo` | `string` | Directa |
| `createdAt` | `DateTime` | `createdAt` | `Date` | Directa |
| `updatedAt` | `DateTime` | `updatedAt` | `Date` | Directa |

**Nota**: Mapeo 1:1 sin transformaciones especiales.

---

## 12. Patrones de Diseño Empleados

### 12.1 Resumen de Patrones

| Patrón | Elementos | Descripción |
|--------|-----------|-------------|
| **Aggregate Root** | `EvaluacionHistorica`, `RubricaVersionada` | Controlan la consistencia de sus agregados; toda operación pasa por la raíz |
| **Value Object** | `Nota` | Inmutable, identidad por valor, auto-validante |
| **Factory Method** | `Carrera.create()`, `Curso.create()`, `EvaluacionHistorica.create()`, `ItemCriterio.create()`, `DescriptorDesempeno.create()`, `MallaCurricular.create()`, `ProgramaAsignatura.create()`, `PuntajeItem.create()`, `RubricaVersionada.create()`, `SeccionCurso.create()`, `Nota.create()` | Encapsulan la creación con validación y generación de ID |
| **Strategy** | `IEvaluacionStrategy`, `EvaluacionEstandarStrategy` | Intercambio de algoritmos de cálculo |
| **Domain Event** | `DomainEvent`, `RubricaModificadaEvent` | Comunicación de efectos secundarios entre agregados |
| **Repository** | `ICarreraRepository`, `ICursoRepository`, `IEvaluacionRepository`, `IRubricaRepository`, `ISeccionRepository` | Abstracción de persistencia; contrato en capa de aplicación |
| **Application Service** | `CarreraApplicationService`, `CursoApplicationService`, `EvaluacionApplicationService`, `RubricaApplicationService` | Orquestación de casos de uso, sin lógica de negocio |
| **DTO** | 19 DTOs | Transferencia de datos entre capas; sin lógica |
| **Mapper (Implícito)** | `toDomain()`, `toResult()` | Conversión entre modelos de capas (Prisma ↔ Dominio ↔ DTO) |

### 12.2 Diagrama de Agregados

```
┌─────────────────────────────────────────────────────────────┐
│ AGREGADO: Evaluación                                         │
│                                                              │
│  ┌──────────────────────────┐    ┌────────────────────┐     │
│  │ EvaluacionHistorica ◉    │───→│ PuntajeItem        │     │
│  │  (Aggregate Root)        │ 1..*│  - notaAsignada:Nota│    │
│  │  - _estado               │     │  - observaciones    │    │
│  │  - _notaFinal: Nota      │     └────────────────────┘     │
│  │  - _observaciones        │                                 │
│  │  - _metadata             │                                 │
│  └──────────────────────────┘                                 │
└─────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────┐
│ AGREGADO: Rúbrica                                            │
│                                                              │
│  ┌──────────────────────────┐    ┌────────────────────┐     │
│  │ RubricaVersionada ◉      │───→│ ItemCriterio       │     │
│  │  (Aggregate Root)        │ 1..*│  - ponderacion     │     │
│  │  - _items                │     │  - tipo: TipoItem  │     │
│  │  - metadata              │     │  - esExcluyente    │     │
│  └──────────────────────────┘     │  - _descriptores ──│──┐  │
│                                   └────────────────────┘  │  │
│                                                           │  │
│                                   ┌────────────────────┐  │  │
│                                   │ DescriptorDesempeno│←─┘  │
│                                   │  - notaNivel       │     │
│                                   │  - contextoCarrera │     │
│                                   │  - bulletPoints    │     │
│                                   └────────────────────┘     │
└─────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────┐
│ ENTIDADES INDEPENDIENTES            │
│                                     │
│  Carrera    MallaCurricular         │
│  Curso      ProgramaAsignatura      │
│  SeccionCurso                       │
└─────────────────────────────────────┘
```

### 12.3 Reglas de Negocio Cruzadas

| Regla | Entidades Involucradas | Validación |
|-------|----------------------|------------|
| Clave única `usuario-mallaId-anio-semestre` | `EvaluacionHistorica` | `@@unique` en Prisma; validación en capa de aplicación |
| Suma de ponderaciones = 1.0 | `RubricaVersionada` + `ItemCriterio` | `validarPonderaciones()` en dominio |
| Una sola rúbrica activa por curso | `RubricaVersionada` | `findActivaByCursoId()` + lógica de aplicación |
| Gatekeeper (excluyente < 4.0 → rechazo) | `EvaluacionEstandarStrategy` + `ItemCriterio.esExcluyente` | Strategy en dominio |
| Cascade (inconsistencia items 3-6) | `EvaluacionEstandarStrategy` + `ItemCriterio.orden` | Strategy en dominio |
| Nota aprobatoria ≥ 4.0 | `Nota.esAprobatoria()` | VO en dominio |

### 12.4 Convenciones de Código

| Convención | Aplicación |
|------------|------------|
| IDs con `crypto.randomUUID()` | Todas las entidades |
| `readonly` en propiedades inmutables | Constructor params de entidades |
| Cópia defensiva en getters de colecciones | `get items()`, `get puntajes()`, `get descriptores()` |
| Factory Method estático `create()` | Creación de todas las entidades y VOs |
| Constructor privado en VOs | `Nota` |
| JSON stringify/parse en campos array | `perfilEgreso`, `bulletPoints`, `metadata` |
| ISO 8601 para fechas en DTOs | Todos los DTOs de resultado |
| Mapper privado `toResult()` | Todos los Application Services |
| Mapper privado `toDomain()` | Todos los repositorios Prisma |

---

> **Fin del documento** — Este documento permite a un desarrollador replicar completamente la capa de dominio del sistema EvalUA desde cero, incluyendo todas las entidades, value objects, enums, eventos, estrategias, servicios, DTOs y repositorios con sus reglas de validación, invariantes y patrones de diseño.
