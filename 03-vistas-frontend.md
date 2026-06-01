# 03 — Vistas y Componentes del Frontend

> **Documento de Ingeniería de Software — EvalUA**  
> Última actualización: 2025  
> Archivo fuente principal: `src/app/page.tsx` (2477 líneas)  
> Store central: `src/lib/store.ts`  
> Cliente API: `src/lib/api.ts`

---

## Tabla de Contenidos

1. [Arquitectura General del Frontend](#1-arquitectura-general-del-frontend)
2. [Home — Layout Principal](#2-home--layout-principal)
3. [PanelTab — Dashboard](#3-paneltab--dashboard)
4. [CarrerasTab](#4-carrerastab)
5. [CursosTab](#5-cursostab)
6. [RubricasTab](#6-rubricastab)
7. [EvaluacionesTab](#7-evaluacionestab)
8. [NuevaEvalTab — Wizard de 4 Pasos](#8-nuevaevaltab--wizard-de-4-pasos)
9. [Componentes y Helpers Compartidos](#9-componentes-y-helpers-compartidos)
10. [Paleta de Colores](#10-paleta-de-colores)
11. [Gestión de Estado (Zustand Store)](#11-gestión-de-estado-zustand-store)
12. [Dependencias de API](#12-dependencias-de-api)

---

## 1. Arquitectura General del Frontend

### 1.1 Estructura de Archivos

| Archivo | Propósito |
|---|---|
| `src/app/page.tsx` | Componente raíz (`Home`) + 6 sub-componentes de tab |
| `src/lib/store.ts` | Store Zustand con estado global de la aplicación |
| `src/lib/api.ts` | Cliente API con tipos y funciones de fetch |
| `src/components/ui/*` | Componentes shadcn/ui reutilizados |

### 1.2 Patrón de Renderizado

```
Home (page.tsx:189)
├── Loading Screen (isLoading === true)
│   └── Spinner con "Cargando datos de demostración..."
│
└── Layout Principal (isLoading === false)
    ├── <header> — Logo + Navegación por tabs
    ├── <main> — Contenido dinámico por tab
    │   └── <AnimatePresence mode="wait">
    │       ├── PanelTab
    │       ├── CarrerasTab
    │       ├── CursosTab
    │       ├── RubricasTab
    │       ├── EvaluacionesTab
    │       └── NuevaEvalTab
    └── <footer> — Copyright
```

### 1.3 Flujo de Inicialización

```mermaid
sequenceDiagram
    participant U as Usuario
    participant H as Home()
    participant S as Zustand Store
    participant API as /api/*

    U->>H: Accede a la aplicación
    H->>S: isLoading = true
    H->>API: Promise.all([carreras, cursos, secciones, mallas, rubricas, evaluaciones])
    API-->>H: Datos de entidades
    
    alt carreras.length === 0
        H->>API: POST /api/seed (seeding inicial)
        API-->>H: SeedResult
        H->>API: Promise.all(...) (recargar datos)
    end
    
    H->>S: setCarreras, setCursos, setSecciones, setMallas, setRubricas, setEvaluaciones
    H->>S: isLoading = false
    H-->>U: Renderizado completo
```

### 1.4 Transiciones entre Tabs

Cada cambio de tab activa una animación `AnimatePresence` con las propiedades:

| Propiedad | Valor | Efecto |
|---|---|---|
| `mode` | `"wait"` | Espera que la animación de salida termine antes de la de entrada |
| `initial` | `{ opacity: 0, y: 12 }` | Entra desde abajo con transparencia |
| `animate` | `{ opacity: 1, y: 0 }` | Posición final visible |
| `exit` | `{ opacity: 0, y: -12 }` | Sale hacia arriba con transparencia |
| `transition.duration` | `0.3` | 300ms de duración |
| `transition.ease` | `[0.16, 1, 0.3, 1]` | Curva de aceleración suave (ease-out-expo) |

---

## 2. Home — Layout Principal

**Archivo:** `src/app/page.tsx`  
**Líneas:** 189–412  
**Componente:** `export default function Home()`

### 2.1 Propósito

Componente raíz de la SPA. Gestiona la inicialización de datos, la navegación entre las 6 pestañas del sistema y la disposición general del layout (header + main + footer).

### 2.2 Estado Local

| Variable | Tipo | Propósito |
|---|---|---|
| `calcularResult` | `CalcularResult \| null` | Resultado de cálculo en EvaluacionesTab |
| `calcularLoading` | `boolean` | Indicador de carga para cálculo |
| `expandedRubrica` | `RubricaVersionada \| null` | Rúbrica expandida en RubricasTab |
| `expandedEval` | `EvaluacionHistorica \| null` | Evaluación expandida en EvaluacionesTab |
| `evalResult` | `CalcularResult \| null` | Resultado de cálculo para evaluación existente |
| `newEvalCreating` | `boolean` | Indicador de creación de nueva evaluación |
| `newEvalResult` | `CalcularResult \| null` | Resultado de nueva evaluación calculada |

### 2.3 Estado del Store utilizado

| Propiedad Store | Uso |
|---|---|
| `activeTab` | Determina qué tab renderizar |
| `isLoading` | Muestra pantalla de carga |
| `carreras`, `cursos`, `secciones`, `mallas`, `rubricas`, `evaluaciones` | Datos pasados a sub-componentes |
| `rubricaContextCarrera`, `rubricaContextEstudiantes` | Contexto de rúbrica pasada a RubricasTab |
| `nuevaEvalRubricaId` | Para calcular `activeRubricaForNueva` |

### 2.4 Valores Derivados (useMemo)

| Nombre | Cálculo | Dependencias |
|---|---|---|
| `stats` | Agregaciones: totalCarreras, cursosActivos, rubricasVigentes, evaluacionesRegistradas, aprobadas, rechazadas, enProgreso | `store.carreras`, `store.cursos`, `store.rubricas`, `store.evaluaciones` |
| `activeRubricaForNueva` | Busca rúbrica por ID en la lista | `store.nuevaEvalRubricaId`, `store.rubricas` |

### 2.5 Header

```
┌──────────────────────────────────────────────────────────────┐
│  EvalUA │ Sistema de Evaluación Curricular                   │
├──────────────────────────────────────────────────────────────┤
│  [Panel] [Carreras] [Cursos] [Rúbricas] [Evaluaciones] [+]  │
└──────────────────────────────────────────────────────────────┘
```

| Elemento | Detalle |
|---|---|
| Logo "EvalUA" | `font-heading text-2xl text-[#E07A5F]` |
| Separador | `Separator` vertical `h-5 bg-[#E5E0D8]` |
| Subtítulo | `"Sistema de Evaluación Curricular"` en `text-xs text-[#8A8578] uppercase` |
| Navegación | 6 botones con icono Lucide + label (label oculto en mobile con `hidden sm:inline`) |
| Tab activo | `bg-[#E07A5F] text-white shadow-sm` |
| Tab inactivo | `text-[#8A8578] hover:text-[#1A1A1A] hover:bg-[#F0EDE8]` |
| Sticky | `sticky top-0 z-50` con `backdrop-blur-sm` |

### 2.6 Configuración de Tabs

| key | label | Icono Lucide |
|---|---|---|
| `panel` | Panel | `LayoutDashboard` |
| `carreras` | Carreras | `GraduationCap` |
| `cursos` | Cursos | `BookOpen` |
| `rubricas` | Rúbricas | `FileText` |
| `evaluaciones` | Evaluaciones | `ClipboardCheck` |
| `nueva` | Nueva Eval. | `PlusCircle` |

### 2.7 Footer

- Borde superior: `border-t border-[#E5E0D8]`
- Fondo: `bg-[#FAF9F6]`
- Sticky al fondo: `mt-auto` (dentro de layout `min-h-screen flex flex-col`)
- Texto: `"EvalUA © 2025 · Sistema de Evaluación Curricular"` en `text-xs text-[#8A8578] text-center`

### 2.8 Pantalla de Carga

Renderizada cuando `store.isLoading === true`:

- Contenedor: `min-h-screen flex flex-col items-center justify-center bg-[#FAF9F6]`
- Logo: `font-heading text-4xl text-[#1A1A1A]`
- Spinner: `Loader2` con `animate-spin` + texto `"Cargando datos de demostración..."`
- Animación de entrada: `initial={{ opacity: 0, scale: 0.9 }}` → `animate={{ opacity: 1, scale: 1 }}`

### 2.9 Manejo de Errores

| Escenario | Tratamiento |
|---|---|
| Error de inicialización | Toast `destructive`: `"Error de inicialización"` / `"No se pudo cargar la base de datos de demostración."` |
| Error en loadAllData | `console.error("Error loading data:", err)` — silencioso, no muestra UI |
| Base de datos vacía | Auto-seed vía `POST /api/seed`, luego recarga datos |

---

## 3. PanelTab — Dashboard

**Archivo:** `src/app/page.tsx`  
**Líneas:** 417–609  
**Componente:** `function PanelTab({ stats, evaluaciones })`

### 3.1 Propósito

Vista de resumen del sistema. Muestra métricas clave (carreras, cursos, rúbricas, evaluaciones), distribución de estados y evaluaciones recientes.

### 3.2 Props

| Prop | Tipo | Origen |
|---|---|---|
| `stats` | Objeto con 7 métricas numéricas | `useMemo` en `Home()` |
| `evaluaciones` | `EvaluacionHistorica[]` | `store.evaluaciones` |

Estructura de `stats`:

```typescript
{
  totalCarreras: number;
  cursosActivos: number;
  rubricasVigentes: number;
  evaluacionesRegistradas: number;
  aprobadas: number;
  rechazadas: number;
  enProgreso: number;
}
```

### 3.3 Sub-componentes

#### 3.3.1 Tarjetas de Resumen (4 cards)

| Tarjeta | Valor | Icono | Color Icono | Fondo Icono |
|---|---|---|---|---|
| Carreras | `stats.totalCarreras` | `GraduationCap` | `text-[#3D405B]` | `bg-[#3D405B]/8` |
| Cursos Activos | `stats.cursosActivos` | `BookOpen` | `text-[#E07A5F]` | `bg-[#E07A5F]/8` |
| Rúbricas Vigentes | `stats.rubricasVigentes` | `FileText` | `text-[#81B29A]` | `bg-[#81B29A]/8` |
| Evaluaciones | `stats.evaluacionesRegistradas` | `ClipboardCheck` | `text-[#8A8578]` | `bg-[#8A8578]/8` |

- **Layout:** `grid grid-cols-2 lg:grid-cols-4 gap-4`
- **Animación:** `fadeUp` con stagger (delay = índice × 60ms)
- **Interacción:** `hover:shadow-md transition-shadow duration-300`

#### 3.3.2 Distribución de Evaluaciones

| Estado | Color Barra | Color Texto |
|---|---|---|
| Aprobadas | `bg-[#81B29A]` | `text-[#81B29A]` |
| Rechazadas | `bg-[#E07A5F]` | `text-[#E07A5F]` |
| En Progreso | `bg-amber-500` | `text-amber-600` |

- Cada barra muestra: label + conteo + porcentaje + componente `Progress` (h-2)
- El porcentaje se calcula como `(cantidad / total) * 100`, redondeado
- Layout: `grid grid-cols-1 lg:grid-cols-2 gap-6` (comparte fila con Evaluaciones Recientes)

#### 3.3.3 Evaluaciones Recientes

- Muestra las últimas 5 evaluaciones (`evaluaciones.slice(0, 5)`)
- Cada fila contiene:
  - Badge de estado (vía `estadoBadge()`)
  - Nombre del proyecto o código de carrera
  - Estudiantes, nota final, regla aplicada
  - Fecha formateada (`toLocaleDateString("es-CL")`)
- Contenedor: `ScrollArea` con `max-h-64`
- Regla se traduce: `PONDERACION_NORMAL` → "Normal", `GATEKEEPER` → "Gatekeeper", `CASCADA` → "Cascada"

### 3.4 Layout Responsivo

```
Móvil (< lg):
┌──────────────┐
│ Card 1       │ Card 2       │  (2 columnas)
├──────────────┼──────────────┤
│ Card 3       │ Card 4       │
├──────────────┴──────────────┤
│ Distribución                │  (1 columna)
├─────────────────────────────┤
│ Recientes                   │
└─────────────────────────────┘

Desktop (≥ lg):
┌─────┬─────┬─────┬─────┐
│  1  │  2  │  3  │  4  │  (4 columnas)
├─────┴─────┴─────┴─────┤
│ Distribución │ Recientes│  (2 columnas)
└─────────────┴──────────┘
```

### 3.5 Manejo de Errores

- No hay manejo explícito de errores dentro de PanelTab
- Los datos provienen del store ya cargados; si están vacíos, muestra 0s y listas vacías
- `parseJsonSafe` previene crashes por metadata malformada

---

## 4. CarrerasTab

**Archivo:** `src/app/page.tsx`  
**Líneas:** 614–679  
**Componente:** `function CarrerasTab({ carreras })`

### 4.1 Propósito

Muestra todas las carreras del sistema en una cuadrícula de tarjetas con su perfil de egreso.

### 4.2 Props

| Prop | Tipo | Origen |
|---|---|---|
| `carreras` | `Carrera[]` | `store.carreras` |

### 4.3 Estructura de Cada Tarjeta

```
┌─────────────────────────────────────┐
│ [ICI]                    2 mallas   │
│ Ingeniería Civil Industrial  5 eval.│
│                         ─────────── │
│ PERFIL DE EGRESO                    │
│ › Competencia 1                     │
│ › Competencia 2                     │
│ › Competencia 3                     │
└─────────────────────────────────────┘
```

| Elemento | Implementación |
|---|---|
| Badge código | `Badge variant="outline"` con `text-[#E07A5F] border-[#E07A5F]/30` |
| Nombre | `CardTitle font-heading text-xl` |
| Conteo mallas | `carrera._count?.mallas \|\| 0` |
| Conteo evaluaciones | `carrera._count?.evaluaciones \|\| 0` |
| Perfil de egreso | `parseJsonSafe<string[]>(carrera.perfilEgreso, [])` → lista con `ChevronRight` |
| Hover | `hover:shadow-md hover:-translate-y-0.5` con transición 300ms |

### 4.4 Layout Responsivo

- Móvil: `grid-cols-1` (1 columna)
- Desktop (≥ md): `md:grid-cols-2` (2 columnas)

### 4.5 Animación

- Contenedor: `stagger` + `fadeUp`
- Cada tarjeta tiene delay incremental de `i * 60ms`

---

## 5. CursosTab

**Archivo:** `src/app/page.tsx`  
**Líneas:** 684–792  
**Componente:** `function CursosTab({ cursos, secciones, rubricas })`

### 5.1 Propósito

Lista jerárquica de cursos con sus secciones asociadas y rúbricas disponibles.

### 5.2 Props

| Prop | Tipo | Origen |
|---|---|---|
| `cursos` | `Curso[]` | `store.cursos` |
| `secciones` | `SeccionCurso[]` | `store.secciones` |
| `rubricas` | `RubricaVersionada[]` | `store.rubricas` |

### 5.3 Procesamiento Local

Para cada curso se filtran:

```typescript
const cursoSecciones = secciones.filter(s => s.cursoId === curso.id);
const cursoRubricas  = rubricas.filter(r => r.cursoId === curso.id);
const activeRubricas = cursoRubricas.filter(r => r.esActiva);
```

### 5.4 Estructura de Cada Tarjeta

```
┌──────────────────────────────────────────┐
│ [INF234] [ICI]                 2 secciones
│ Nombre del Curso               3 rúbricas (1 vigentes)
│ Ingeniería Civil Industrial
│ ──────────────────────────────────────── │
│ SECCIONES
│ ┌──────────────────────────────────────┐ │
│ │ (1)  Paralelo 1           5 eval.   │ │
│ │      2024-1                          │ │
│ └──────────────────────────────────────┘ │
│ ┌──────────────────────────────────────┐ │
│ │ (2)  Paralelo 2           3 eval.   │ │
│ │      2024-1                          │ │
│ └──────────────────────────────────────┘ │
└──────────────────────────────────────────┘
```

| Elemento | Implementación |
|---|---|
| Badge código curso | `Badge bg-[#3D405B]/10 text-[#3D405B]` |
| Badge código carrera | `Badge variant="outline text-[#8A8578]"` |
| Nombre curso | `CardTitle font-heading text-xl` |
| Nombre carrera | `CardDescription` desde `programaAsignatura?.malla?.carrera?.nombre` |
| Secciones | Sub-lista filtrada; cada seccion muestra paralelo, periodo y evaluaciones |
| Círculo paralelo | `w-8 h-8 rounded-full bg-[#E07A5F]/10 text-[#E07A5F]` |
| Sin secciones | Mensaje `"Sin secciones registradas"` |

### 5.5 Layout Responsivo

- Layout: `space-y-4` (lista vertical, sin grid)
- Las secciones dentro de cada tarjeta se apilan verticalmente

---

## 6. RubricasTab

**Archivo:** `src/app/page.tsx`  
**Líneas:** 797–1089  
**Componente:** `function RubricasTab({...})`

### 6.1 Propósito

Visualización de rúbricas versionadas con su matriz de descriptores, permitiendo cambiar el contexto de visualización (carrera y número de estudiantes).

### 6.2 Props

| Prop | Tipo | Origen |
|---|---|---|
| `rubricas` | `RubricaVersionada[]` | `store.rubricas` |
| `expandedRubrica` | `RubricaVersionada \| null` | Estado local de `Home()` |
| `setExpandedRubrica` | `(r: RubricaVersionada \| null) => void` | Setter del estado local |
| `contextCarrera` | `string` | `store.rubricaContextCarrera` |
| `setContextCarrera` | `(v: string) => void` | `store.setRubricaContextCarrera` |
| `contextEstudiantes` | `number` | `store.rubricaContextEstudiantes` |
| `setContextEstudiantes` | `(v: number) => void` | `store.setRubricaContextEstudiantes` |

### 6.3 Estado Local

| Variable | Tipo | Propósito |
|---|---|---|
| `loadingDetail` | `boolean` | Indica si se está cargando el detalle de una rúbrica |

### 6.4 Flujo de Interacción — Expandir Rúbrica

```mermaid
sequenceDiagram
    participant U as Usuario
    participant RT as RubricasTab
    participant API as fetchRubrica()

    U->>RT: Click en CardHeader de rúbrica
    alt Misma rúbrica ya expandida
        RT->>RT: setExpandedRubrica(null) — colapsar
    else Nueva rúbrica
        RT->>RT: loadingDetail = true
        RT->>API: fetchRubrica(rubrica.id)
        API-->>RT: RubricaVersionada con items + descriptores
        RT->>RT: setExpandedRubrica(detail)
        RT->>RT: loadingDetail = false
    end
```

### 6.5 Estructura de Cada Rúbrica (Colapsada)

```
┌──────────────────────────────────────────────────────────────┐
│ [v3] [✓ Vigente]                                ▼ / ⟳      │
│ Rúbrica Proyecto de Ingeniería                               │
│ INF234 — Proyecto de Ingeniería · 7 items · 12 evaluaciones │
└──────────────────────────────────────────────────────────────┘
```

| Elemento | Implementación |
|---|---|
| Badge versión | `Badge bg-[#E07A5F] text-white` |
| Badge vigente | `Badge bg-[#81B29A]/15 text-[#81B29A]` + icono `CheckCircle2` |
| Badge cerrada | `Badge variant="outline text-[#8A8578]"` + icono `Clock` |
| Chevron | `ChevronDown` con rotación 180° al expandir |
| Ring al expandir | `ring-1 ring-[#E07A5F]/20` en Card |
| Loading spinner | `Loader2 animate-spin text-[#E07A5F]` durante carga |

### 6.6 Vista Expandida — Selectores de Contexto

Dos selectores en `flex flex-wrap gap-4`:

| Selector | Opciones | Valor almacenado en |
|---|---|---|
| Contexto Carrera | Genérico (`ANONIMO`), ICI, IEI | `store.rubricaContextCarrera` |
| Nº Estudiantes | Genérico (`0`), 1 estudiante (`1`), 2 estudiantes (`2`) | `store.rubricaContextEstudiantes` |

> **Nota:** Los selectores de contexto son **globales** — afectan la visualización de todas las rúbricas porque se almacenan en el store Zustand.

### 6.7 Matriz de Rúbrica (Rubric Matrix)

Tabla con estructura:

| Columna | Ancho mínimo | Contenido |
|---|---|---|
| Criterio | 140px | Nombre del item + tipo + excluyente + conteo descriptores |
| Pond. | 16px | Ponderación en porcentaje |
| Nota 1–7 | 120px c/u | Bullets del descriptor para ese nivel |

**Colores de celda según nivel:**

| Rango de nota | Color de fondo |
|---|---|
| nota ≥ 5 | `bg-[#81B29A]/5` (verde suave) |
| nota ≤ 3 | `bg-[#E07A5F]/5` (terracota suave) |
| nota 4 | Sin color especial |

**Contenido de cada celda:**

- Busca descriptor vía `findDescriptor(item.descriptores, nota, contextCarrera, contextEstudiantes)`
- Si encuentra: muestra bullets como lista `• bullet`
- Si no encuentra: muestra `"—"` en `text-[#8A8578]`

**Iconos en columna Criterio:**

- Item excluyente: icono `Shield` en `text-[#E07A5F]` junto al nombre
- Texto `"· Excluyente"` en la línea de tipo

### 6.8 Historial de Versiones

Sección al final de la rúbrica expandida:

- Contenedor: `bg-[#3D405B]/5 border border-[#E5E0D8]`
- Icono `Info` + badge de versión actual
- Texto: `"Vigente desde {fechaInicioValidez}"` y opcionalmente `"hasta {fechaFinValidez}"`
- Fechas formateadas con `toLocaleDateString("es-CL")`

### 6.9 Animación de Expansión

```typescript
initial={{ height: 0, opacity: 0 }}
animate={{ height: "auto", opacity: 1 }}
exit={{ height: 0, opacity: 0 }}
transition={{ duration: 0.3, ease: [0.16, 1, 0.3, 1] }}
```

Envuelta en `<AnimatePresence>` para animar colapso/expansión.

### 6.10 Manejo de Errores

- Error en `fetchRubrica`: `console.error` — no muestra UI de error al usuario
- Descriptores faltantes: celdas muestran `"—"` como fallback visual
- El `loadingDetail` previene múltiples clicks durante la carga

---

## 7. EvaluacionesTab

**Archivo:** `src/app/page.tsx`  
**Líneas:** 1094–1436  
**Componente:** `function EvaluacionesTab({...})`

### 7.1 Propósito

Historial completo de evaluaciones con posibilidad de expandir cada una para ver detalle, desglose de puntajes y calcular la nota final de evaluaciones en progreso.

### 7.2 Props

| Prop | Tipo | Origen |
|---|---|---|
| `evaluaciones` | `EvaluacionHistorica[]` | `store.evaluaciones` |
| `expandedEval` | `EvaluacionHistorica \| null` | Estado local de `Home()` |
| `setExpandedEval` | `(e: EvaluacionHistorica \| null) => void` | Setter |
| `evalResult` | `CalcularResult \| null` | Estado local de `Home()` |
| `setEvalResult` | `(r: CalcularResult \| null) => void` | Setter |
| `calcularLoading` | `boolean` | Estado local de `Home()` |
| `setCalcularLoading` | `(v: boolean) => void` | Setter |

### 7.3 Estado Derivado por Evaluación

Para cada evaluación se parsea la metadata:

```typescript
const meta    = parseJsonSafe<Record<string, unknown>>(eval_.metadata, {});
const regla   = meta?.reglaAplicada as string;
const alertas = meta?.alertas as AlertasArray | null;
const desglose = meta?.desglose as DesgloseArray | null;
```

### 7.4 Estructura de Cada Evaluación (Colapsada)

```
┌─────────────────────────────────────────────────────────────┐
│ [✓ Aprobado] Proyecto Título         Nota: 5.2       ▼     │
│              Juan Pérez & María · ICI · 2024-1 ·            │
│              profesor.martinez · 2 est. · 15/01/2025        │
└─────────────────────────────────────────────────────────────┘
```

| Elemento | Implementación |
|---|---|
| Badge estado | `estadoBadge()` con icono y color semántico |
| Proyecto/estudiantes | `nombreProyecto \|\| carrera.codigo` |
| Info línea 2 | Estudiantes, código carrera, año-semestre, usuario, cantidad, fecha |
| Nota final | `font-heading text-xl` |
| Borde izquierdo | `border-l-4` rojo si RECHAZADO, ámbar si hay alertas |

### 7.5 Vista Expandida

#### 7.5.1 Información de Proyecto y Estudiantes

Contenedor `bg-[#FAF9F6]` con campos:

| Campo | Condición de visibilidad |
|---|---|
| Proyecto | `eval_.nombreProyecto` existe |
| Estudiante | `eval_.nombreEstudiante1` existe |
| Co-estudiante | `eval_.nombreEstudiante2` existe |
| Carrera | Siempre visible |

#### 7.5.2 Alerta Gatekeeper

Condición: `regla === "GATEKEEPER"`

```
┌────────────────────────────────────────────────────────────┐
│ 🛡️ REGLA GATEKEEPER ACTIVADA                              │
│ Item excluyente "Nombre del Item" con nota 3.0 < 4.0 →    │
│ Nota final = 1.0                                          │
└────────────────────────────────────────────────────────────┘
```

- Contenedor: `bg-[#E07A5F]/10 border border-[#E07A5F]/30`
- Icono: `Shield` + texto en `text-[#E07A5F]`

#### 7.5.3 Alerta de Coherencia (Cascada)

Condición: `alertas && alertas.length > 0`

```
┌────────────────────────────────────────────────────────────┐
│ ⚠️ ALERTA DE COHERENCIA                                   │
│ Descripción de la alerta...                               │
│ Item bajo: Nombre (nota X)                                │
│ Items altos: Nombre1 (X), Nombre2 (Y)                     │
└────────────────────────────────────────────────────────────┘
```

- Contenedor: `bg-amber-500/10 border border-amber-500/30`
- Icono: `AlertTriangle` + texto en `text-amber-600`

#### 7.5.4 Tabla de Desglose

| Columna | Alineación | Contenido |
|---|---|---|
| Item | Izquierda | `itemNombre` |
| Ponderación | Centro | `ponderacion * 100`% |
| Nota | Centro | `notaAsignada` (rojo si < 4, verde si ≥ 5) |
| Nota Ponderada | Centro | `notaPonderada` |

- Fuente de datos: `desglose` desde metadata, o cálculo desde `eval_.puntajes`
- Los puntajes se ordenan por `item.orden`
- La nota ponderada se calcula como `notaAsignada * ponderacion`

#### 7.5.5 Botón Calcular (solo EN_PROGRESO)

- Visible solo si `eval_.estado === "EN_PROGRESO"`
- Al hacer click: `handleCalcular(eval_.id)` → `POST /api/evaluaciones/calcular`
- Botón: `bg-[#E07A5F]` con icono `Calculator` o spinner `Loader2`
- Deshabilitado durante `calcularLoading`

#### 7.5.6 Resultado del Cálculo

Mostrado si `evalResult.evaluacion?.id === eval_.id`:

```
┌────────────────────────────────────────┐
│ 5.2  [✓ Aprobado]                      │
│ Regla aplicada: Ponderación Normal     │
│ ⚠️ Alerta de coherencia detectada      │
└────────────────────────────────────────┘
```

- Animación de entrada: `initial={{ opacity: 0, y: 8 }}` → `animate={{ opacity: 1, y: 0 }}`
- Contenedor: `bg-[#FAF9F6] border border-[#E5E0D8]`

#### 7.5.7 Observaciones

- Condición: `eval_.observaciones` existe
- Muestra: `"Observaciones: {texto}"`

### 7.6 Flujo de Cálculo

```mermaid
sequenceDiagram
    participant U as Usuario
    participant ET as EvaluacionesTab
    participant API as /api/evaluaciones/calcular

    U->>ET: Click "Calcular Nota Final"
    ET->>ET: calcularLoading = true, evalResult = null
    ET->>API: POST { evaluacionId }
    API-->>ET: CalcularResult { notaFinal, estado, reglaAplicada, alertas, desglose }
    ET->>ET: evalResult = result
    ET->>U: Toast: "Nota Final: X" / "Estado: Y · Regla: Z"
    ET->>ET: calcularLoading = false
    
    alt Error
        API-->>ET: Error
        ET->>U: Toast destructivo: mensaje de error
        ET->>ET: calcularLoading = false
    end
```

### 7.7 Manejo de Errores

| Escenario | Tratamiento |
|---|---|
| Error en cálculo | Toast `destructive` con `String(err)` |
| Metadata malformada | `parseJsonSafe` retorna objeto vacío → valores default |
| Evaluación sin puntajes | Tabla no se renderiza (condición `desglose \|\| eval_.puntajes`) |

---

## 8. NuevaEvalTab — Wizard de 4 Pasos

**Archivo:** `src/app/page.tsx`  
**Líneas:** 1441–2477  
**Componente:** `function NuevaEvalTab({...})`

### 8.1 Propósito

Componente más complejo del sistema. Implementa un wizard de 4 pasos para crear y calcular una nueva evaluación curricular.

### 8.2 Props

| Prop | Tipo | Origen |
|---|---|---|
| `store` | `ReturnType<typeof useAppStore>` | Store completo |
| `activeRubrica` | `RubricaVersionada \| null` | `useMemo` en `Home()` |
| `newEvalCreating` | `boolean` | Estado local de `Home()` |
| `setNewEvalCreating` | `(v: boolean) => void` | Setter |
| `newEvalResult` | `CalcularResult \| null` | Estado local de `Home()` |
| `setNewEvalResult` | `(v: CalcularResult \| null) => void` | Setter |
| `loadAllData` | `() => Promise<void>` | Callback de `Home()` |

### 8.3 Estado Local

| Variable | Tipo | Propósito |
|---|---|---|
| `detailedRubrica` | `RubricaVersionada \| null` | Rúbrica con items+descriptores cargada vía API |
| `currentItemIdx` | `number` | Índice del item actual en Step 3 |
| `scoredItemIds` | `Set<string>` | IDs de items que ya fueron calificados |

### 8.4 Valores Derivados (useMemo)

| Nombre | Cálculo | Dependencias |
|---|---|---|
| `sortedItems` | `[...detailedRubrica.items].sort((a,b) => a.orden - b.orden)` | `detailedRubrica?.items` |
| `allItemsScored` | `sortedItems.every(item => scoredItemIds.has(item.id))` | `sortedItems`, `scoredItemIds` |
| `ctxCarrera` | Código de carrera seleccionada o `"ICI"` como fallback | `store.carreras`, `store.nuevaEvalCarreraId` |
| `availableRubricas` | `store.rubricas.filter(r => r.esActiva)` | `store.rubricas` |

### 8.5 Efectos (useEffect)

| Efecto | Trigger | Acción |
|---|---|---|
| Reset scoring | `detailedRubrica?.id` cambia | `currentItemIdx = 0`, `scoredItemIds = new Set()` |
| Load detailed rubrica | `store.nuevaEvalRubricaId` cambia | `fetchRubrica(id).then(setDetailedRubrica)` |
| Initialize notas | `detailedRubrica?.id` cambia | Inicializa todas las notas a 4.0 (valor default) |

### 8.6 Indicador de Pasos

```
 [① Contexto] ── [② Rúbrica] ── [③ Notas] ── [④ Revisar]
```

| Estado | Estilo |
|---|---|
| Paso activo | `bg-[#E07A5F] text-white`, círculo interior `bg-white/20` |
| Paso completado | `bg-[#81B29A]/15 text-[#81B29A]`, círculo `bg-[#81B29A] text-white` con "✓" |
| Paso pendiente | `bg-[#F0EDE8] text-[#8A8578]`, círculo `bg-[#E5E0D8]` |
| Separadores | `w-6 h-px bg-[#E5E0D8]` |
| Navegación | Click en paso completado → `setNuevaEvalStep(stepNum)` |
| Labels | Ocultos en mobile (`hidden sm:inline`) |

---

### 8.7 Paso 1: Contexto de Evaluación

**Líneas:** 1639–1777  
**Condición:** `store.nuevaEvalStep === 1`

#### Formulario

| Campo | Tipo | Control | Validación |
|---|---|---|---|
| Evaluador (usuario) | `input text` | `store.nuevaEvalUsuario` | Requerido (no vacío tras trim) |
| Malla Curricular | `Select` | `store.nuevaEvalMallaId` | Requerido |
| Año | `Select` | `store.nuevaEvalAnio` | Default: año actual |
| Semestre | `Select` | `store.nuevaEvalSemestre` | Default: 1 |
| Carrera | `Select` | `store.nuevaEvalCarreraId` | Requerido |
| Cantidad Estudiantes | `Select` | `store.nuevaEvalCantidadEstudiantes` | Default: 1 |

#### Opciones de Selects

| Campo | Opciones |
|---|---|
| Malla | Dinámicas desde `store.mallas` — formato: `"ICI — Malla 2024 (Vigente)"` |
| Año | `[2024, 2025, 2026, 2027]` |
| Semestre | `["1° Semestre", "2° Semestre"]` |
| Carrera | Dinámicas desde `store.carreras` — formato: `"ICI — Ingeniería Civil Industrial"` |
| Estudiantes | `["1 estudiante", "2 estudiantes"]` |

#### Auto-selección de Carrera

Cuando el usuario selecciona una malla:

```typescript
const malla = store.mallas.find(m => m.id === v);
if (malla?.carreraId) {
  store.setNuevaEvalCarreraId(malla.carreraId); // Auto-selección
}
store.setNuevaEvalRubricaId(null); // Reset rúbrica
```

#### Vista Previa de Clave Única

Condición: `nuevaEvalUsuario && nuevaEvalMallaId`

```
┌─────────────────────────────────────────┐
│ CLAVE ÚNICA                             │
│ profesor.martinez · ICI · 2024-1        │
└─────────────────────────────────────────┘
```

- Contenedor: `bg-[#3D405B]/5 border border-[#3D405B]/10`
- Formato: `{usuario} · {carrera_codigo} · {año}-{semestre}`
- Tipografía: `font-mono text-sm text-[#3D405B]`

#### Botón Continuar

- Condición de deshabilitación: `!nuevaEvalUsuario.trim() || !nuevaEvalMallaId || !nuevaEvalCarreraId`
- Acción: `setNuevaEvalStep(2)`
- Estilo: `bg-[#E07A5F]` full-width con icono `ArrowRight`

---

### 8.8 Paso 2: Rúbrica Activa

**Líneas:** 1780–1865  
**Condición:** `store.nuevaEvalStep === 2`

#### Selector de Rúbrica

- `Select` con opciones de `availableRubricas` (solo rúbricas con `esActiva === true`)
- Formato: `"{titulo} (v{version})"`
- Al seleccionar, se dispara el `useEffect` que carga la rúbrica detallada

#### Previsualización de Criterios

Condición: `detailedRubrica?.items` existe

```
┌────────────────────────────────────────────────────┐
│ CRITERIOS DE EVALUACIÓN (7 items)                  │
│                                                    │
│ Nombre del Item 1              [25%] [Excluyente]  │
│ Nombre del Item 2              [20%]               │
│ Nombre del Item 3              [15%]               │
│ ...                                                │
└────────────────────────────────────────────────────┘
```

- Contenedor: `bg-[#FAF9F6] border border-[#E5E0D8]`
- Items ordenados por `orden`
- Cada item muestra: nombre, ponderación (Badge), badge "Excluyente" si aplica
- Icono `Shield` en items excluyentes

#### Navegación

| Botón | Acción | Estilo |
|---|---|---|
| Atrás | `setNuevaEvalStep(1)` | `variant="outline" border-[#E5E0D8]` |
| Continuar | `setNuevaEvalStep(3)` | `bg-[#E07A5F]`, deshabilitado si `!nuevaEvalRubricaId` |

---

### 8.9 Paso 3: Evaluación por Criterios

**Líneas:** 1868–2244  
**Condición:** `store.nuevaEvalStep === 3 && sortedItems.length > 0`

> **Este es el paso central y más complejo del wizard.**

#### 8.9.1 Barra de Progreso

```
PASO 3 — EVALUACIÓN POR CRITERIOS            3/7 evaluados
[████████████░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░]
```

- Label: `text-xs text-[#8A8578] uppercase tracking-wider`
- Contador: `{scoredItemIds.size}/{sortedItems.length} evaluados`
- Progress: `h-1.5 bg-[#E5E0D8] [&>div]:bg-[#E07A5F]`
- Valor: `(scoredItemIds.size / sortedItems.length) * 100`

#### 8.9.2 Layout de Dos Columnas

```
Desktop (≥ lg):
┌──────────────────────────┬─────────────────────┐
│  COLUMNA IZQUIERDA       │  COLUMNA DERECHA    │
│  lg:col-span-3           │  lg:col-span-2      │
│                          │                     │
│  [Card Header Item]      │  [Resultado         │
│                          │   Acumulado]        │
│  [Grid 3×3 de cards     │                     │
│   de descriptores]       │  ScrollArea con     │
│                          │  items evaluados    │
│  [Navegación items]      │  + sliders          │
│                          │                     │
│                          │  [Nota estimada]    │
│                          │  [Botón Continuar]  │
└──────────────────────────┴─────────────────────┘

Móvil:
┌─────────────────────────┐
│  Card Header Item       │
│  Grid 1 col de cards   │
│  Navegación items       │
│  (scroll horizontal)    │
├─────────────────────────┤
│  Resultado Acumulado    │
│  (debajo, no sticky)    │
└─────────────────────────┘
```

- Grid: `grid grid-cols-1 lg:grid-cols-5 gap-6`
- Izquierda: `lg:col-span-3`
- Derecha: `lg:col-span-2`

#### 8.9.3 Columna Izquierda — Header del Item Actual

```
┌─────────────────────────────────────────┐
│ [FORMATIVO] [🛡️ Excluyente]    25%     │
│ Nombre del Criterio            Pond.    │
│ ✓ Evaluado con nota 5                   │
└─────────────────────────────────────────┘
```

| Elemento | Implementación |
|---|---|
| Badge tipo | `Badge bg-[#3D405B]/10 text-[#3D405B]` |
| Badge excluyente | `Badge bg-[#E07A5F]/10 text-[#E07A5F]` + icono `Shield` |
| Nombre | `CardTitle font-heading text-lg` |
| Ponderación | `font-heading text-xl text-[#E07A5F]` |
| Indicador evaluado | Si `isScored`: barra verde `bg-[#81B29A]/10 border-[#81B29A]/30` con icono `Check` |

#### 8.9.4 Columna Izquierda — Cards de Descriptores (7 niveles)

**Grid:** `grid grid-cols-1 md:grid-cols-3 gap-2.5`

Cada card es un `motion.button`:

```
┌─────────────────────────┐
│ [5] Notable         ✓  │  ← nota badge + label + checkmark si seleccionado
│ • Bullet 1              │
│ • Bullet 2              │  ← máx 3 bullets, "+N más" si exceden
│ • Bullet 3              │
└─────────────────────────┘
```

| Propiedad | Implementación |
|---|---|
| Click | `handleSelectNota(item.id, nivel)` |
| Min height | `min-h-[100px]` |
| Animación hover | `whileHover={{ y: -1 }}` |
| Animación tap | `whileTap={{ scale: 0.97 }}` |
| Seleccionado | `${colors.bg} ${colors.border} ring-2 ring-offset-1 ring-[#E07A5F] shadow-md` |
| No seleccionado | `bg-[#FAF9F6] border-[#E5E0D8]` |
| Badge nivel | `w-7 h-7 rounded-md` con colores de `notaColors` |
| Bullets | Máximo 3, texto `text-[11px] line-clamp-2` |
| Sin descriptor | Texto italic `"Sin descriptor"` |

#### 8.9.5 Mecánica de Evaluación — Flujo Completo de Interacción

> **Esta sección documenta el flujo exacto de interacción entre tarjetas, sliders y panel acumulado.**

```
┌──────────────────────────────────────────────────────────────────────┐
│                    FLUJO DE INTERACCIÓN — PASO 3                     │
├──────────────────────────────────────────────────────────────────────┤
│                                                                      │
│  1. EVALUADOR VE ITEM ACTUAL (columna izquierda)                    │
│     ┌──────────────────────────────────────┐                         │
│     │ Header: nombre, tipo, ponderación    │                         │
│     │ + 7 tarjetas de descriptores (1-7)   │                         │
│     └──────────────────────────────────────┘                         │
│                    │                                                  │
│                    ▼                                                  │
│  2. CLICK EN TARJETA → handleSelectNota(itemId, nota)                │
│     • Store: setNuevaEvalNotas({...notas, [itemId]: nota})           │
│     • scoredItemIds.add(itemId)                                       │
│     • Tarjeta destacada: ring + fondo + checkmark                    │
│     • Panel derecho: slider se posiciona en nota, item marcado ✓     │
│                    │                                                  │
│                    ▼  350ms setTimeout                                │
│  3. AUTO-AVANCE al siguiente item (si no es el último)               │
│     • setCurrentItemIdx(currentIdx + 1)                              │
│     • Columna izquierda muestra nuevo item con sus 7 tarjetas        │
│     • Panel derecho destaca el nuevo item como "actual"              │
│                    │                                                  │
│                    ▼                                                  │
│  4. REPETIR hasta completar todos los items                          │
│     (o navegar manualmente con círculos / clic en panel derecho)     │
│                    │                                                  │
│          ┌─────────┴──────────┐                                      │
│          ▼                    ▼                                      │
│  5a. AJUSTE CON SLIDER    5b. RE-SELECCIÓN TARJETA                  │
│  (panel derecho)           (columna izquierda)                       │
│  • min=1, max=7,           • Sobreescribe nota                       │
│    step=0.5                • Auto-avance 350ms                       │
│  • Permite decimales                                                │
│    (4.5, 5.5, etc)                                                   │
│  • Marca item como evaluado                                          │
│  • Recalcula nota estimada                                           │
│          │                    │                                      │
│          └─────────┬──────────┘                                      │
│                    ▼                                                  │
│  6. NOTA ESTIMADA EN TIEMPO REAL (footer panel derecho)              │
│     • totalPond = Σ(nota × ponderación)                             │
│     • Items no evaluados asumen 4.0                                  │
│     • Indicador: Aprobación / Reprobación / Gatekeeper               │
│                    │                                                  │
│                    ▼                                                  │
│  7. BOTÓN CONTINUAR (habilitado cuando allItemsScored)               │
│     • Texto: "Continuar" o "Faltan N items"                         │
│     • Navega a Paso 4                                                │
│                                                                      │
└──────────────────────────────────────────────────────────────────────┘
```

**Código fuente del handler central:**

```typescript
const handleSelectNota = (itemId: string, nota: number) => {
  const newNotas = { ...store.nuevaEvalNotas, [itemId]: nota };
  store.setNuevaEvalNotas(newNotas);
  const newScored = new Set(scoredItemIds);
  newScored.add(itemId);
  setScoredItemIds(newScored);
  // Auto-avance al siguiente item tras 350ms
  const currentIdx = sortedItems.findIndex((item) => item.id === itemId);
  if (currentIdx < sortedItems.length - 1) {
    setTimeout(() => setCurrentItemIdx(currentIdx + 1), 350);
  }
  // NOTA: No avanza al Paso 4 automáticamente, incluso en el último item
};
```

**Código fuente del slider (panel derecho):**

```typescript
<Slider
  value={[nota]}
  min={1}
  max={7}
  step={0.5}  // Permite decimales: 4.0, 4.5, 5.0, 5.5...
  onValueChange={([v]) => {
    store.setNuevaEvalNotas({ ...store.nuevaEvalNotas, [item.id]: v });
    if (!scoredItemIds.has(item.id)) {
      const newScored = new Set(scoredItemIds);
      newScored.add(item.id);
      setScoredItemIds(newScored);
    }
  }}
/>
```

**Diferencias entre tarjeta y slider:**

| Aspecto | Tarjeta (columna izquierda) | Slider (panel derecho) |
|---------|----------------------------|------------------------|
| Valores | Enteros (1-7) | Decimales step=0.5 (1.0-7.0) |
| Trigger | Click en botón | Drag del thumb |
| Auto-avance | Sí (350ms) | No |
| Marca evaluado | Sí | Sí |
| Sobreescribe | Sí | Sí |
| Descriptor visible | Bullets completos (3 máx) | Resumen (etiqueta + 2 bullets) |

#### 8.9.6 Auto-avance al Seleccionar Nota

**Comportamiento:**
- Delay: **350ms** (no configurable)
- Solo avanza si `currentIdx < sortedItems.length - 1`
- **No** avanza al Paso 4 en el último item
- No se puede cancelar ni desactivar
- Si el evaluador navega manualmente durante los 350ms, el timeout puede sobreescribir la navegación

#### 8.9.7 Navegación entre Items

Debajo de las cards de descriptores:

| Elemento | Implementación |
|---|---|
| Botón Atrás | `ChevronLeft` → `setNuevaEvalStep(2)` |
| Indicadores de posición | Círculos: activo (`bg-[#E07A5F] w-5`), evaluado (`bg-[#81B29A]`), pendiente (`bg-[#E5E0D8]`) |
| Click en círculo | `setCurrentItemIdx(idx)` |
| Botón previo | `ChevronLeft` → `setCurrentItemIdx(currentItemIdx - 1)` |
| Botón siguiente | `ArrowRight` → `setCurrentItemIdx(currentItemIdx + 1)`, deshabilitado si item actual no evaluado |

#### 8.9.8 Columna Derecha — Resultado Acumulado

**Card sticky:** `sticky top-20 max-h-[calc(100vh-8rem)] flex flex-col overflow-hidden`

**Estructura interna (3 capas):**

```
┌─────────────────────────────┐
│ Resultado Acumulado         │  ← CardHeader (shrink-0)
│ Ajuste las notas con sliders│
├─────────────────────────────┤
│ ┌─────────────────────────┐ │
│ │<div.relative.flex-1    >│ │  ← Contenedor con overflow constraint
│ │ ┌─────────────────────┐ │ │
│ │ │ ScrollArea (h-full) │ │ │  ← Items con sliders (scrollable)
│ │ │                     │ │ │
│ │ │ ✓ Item 1   1.25 5.0│ │ │
│ │ │ [─────●──────────]  │ │ │
│ │ │ Notable — etiqueta  │ │ │
│ │ │ • Bullet 1 • B. 2  │ │ │
│ │ │                     │ │ │
│ │ │ ✓ Item 2   0.80 4.0│ │ │
│ │ │ [────────●────────] │ │ │
│ │ │                     │ │ │
│ │ │ ○ Item 3  (pend.)  │ │ │
│ │ │ [─────────●───────] │ │ │
│ │ └─────────────────────┘ │ │
│ │</div>                    │ │
│ └─────────────────────────┘ │
├─────────────────────────────┤
│ Nota estimada: 5.2          │  ← Footer (shrink-0, border-t)
│ [✓ Aprobación]              │
│                             │
│ [Continuar]                 │
└─────────────────────────────┘
```

> **Importante:** El `ScrollArea` está envuelto en `<div className="relative flex-1 min-h-0">` para
> evitar que los items se desborden sobre el footer (nota estimada y botón). Sin este wrapper,
> el contenido scrolleable flotaría sobre los elementos inferiores.

**Cada item en el panel derecho:**

| Elemento | Implementación |
|---|---|
| Check/Círculo | `Check` verde si evaluado, círculo vacío si pendiente |
| Nombre | `text-xs font-medium truncate` |
| Shield | Icono si es excluyente |
| Nota ponderada | `text-[10px] text-[#8A8578]` |
| Nota | `font-heading text-sm`, color según rango |
| Slider | `Slider` min=1, max=7, step=0.5, thumb `bg-[#E07A5F]` |
| Descriptor | `notaLabels[round(nota)] — etiqueta`, máx 2 bullets |
| Click | `setCurrentItemIdx(idx)` para navegar al item |
| Estado visual | Actual: `border-[#E07A5F]/40 shadow-sm`, Evaluado: `border-[#81B29A]/30`, Pendiente: `opacity-60` |

**Slider — Modificación de Nota:**

```typescript
onValueChange={([v]) => {
  store.setNuevaEvalNotas({ ...store.nuevaEvalNotas, [item.id]: v });
  if (!scoredItemIds.has(item.id)) {
    scoredItemIds.add(item.id);
    setScoredItemIds(new Set(scoredItemIds));
  }
}}
```

**Nota Estimada (footer del panel):**

```typescript
const totalPond = sortedItems.reduce((sum, item) => 
  sum + (store.nuevaEvalNotas[item.id] ?? 4.0) * item.ponderacion, 0);
const hasExcluyenteBajo = sortedItems.some(item => 
  item.esExcluyente && (store.nuevaEvalNotas[item.id] ?? 4.0) <= 3);
```

| Condición | Indicador | Color |
|---|---|---|
| `hasExcluyenteBajo` | `AlertTriangle` + "Gatekeeper" | `text-[#E07A5F]` |
| `totalPond >= 4` (sin excluyente bajo) | `CheckCircle2` + "Aprobación" | `text-[#81B29A]` |
| `totalPond < 4` | `XCircle` + "Reprobación" | `text-[#E07A5F]` |

**Botón Continuar:**

- Deshabilitado si `!allItemsScored`
- Texto dinámico: `"Faltan N items"` o `"Continuar"` con `ArrowRight`

---

### 8.10 Paso 4: Revisar y Calcular

**Líneas:** 2247–2477  
**Condición:** `store.nuevaEvalStep === 4 && detailedRubrica?.items`

#### 8.10.1 Tarjetas de Resumen

Grid `grid-cols-2 gap-3`:

| Tarjeta | Contenido |
|---|---|
| Sección | Código curso + paralelo (desde `store.secciones`) |
| Carrera | Código + nombre (desde `store.carreras`) |
| Rúbrica | Título + versión (desde `activeRubrica`) |
| Estudiantes | `store.nuevaEvalCantidadEstudiantes` |

#### 8.10.2 Tabla de Puntajes

| Columna | Alineación | Contenido |
|---|---|---|
| Criterio | Izquierda | `item.nombre` + icono `Shield` si excluyente |
| Ponderación | Centro | `ponderacion * 100`% |
| Nota | Centro | `nota.toFixed(1)`, color según rango |
| Ponderada | Centro | `nota * ponderacion` |

**Pie de tabla:**

| Columna | Contenido |
|---|---|
| Criterio–Ponderación | `"Total Estimado"` (colSpan=3) |
| Ponderada | Suma ponderada total en `text-[#E07A5F] font-heading` |

#### 8.10.3 Resultado del Cálculo

Condición: `newEvalResult` existe

**Colores de contenedor según resultado:**

| Estado | Fondo | Borde |
|---|---|---|
| RECHAZADO | `bg-[#E07A5F]/10` | `border-[#E07A5F]/30` |
| Con alertas | `bg-amber-500/10` | `border-amber-500/30` |
| Aprobado (sin alertas) | `bg-[#81B29A]/10` | `border-[#81B29A]/30` |

**Contenido:**

| Elemento | Implementación |
|---|---|
| Nota final | `font-heading text-4xl` |
| Badge estado | `estadoBadge()` |
| Regla aplicada | Texto traducido: Normal / Gatekeeper (Excluyente) / Cascada (Coherencia) |
| Detalle Gatekeeper | Si `reglaAplicada === "GATEKEEPER"`: barra roja con nombre y nota del item |
| Alerta | Si `alertas.length > 0`: barra ámbar con descripción |
| Desglose | Grid `grid-cols-3 gap-2` con items `{notaAsignada} → {notaPonderada}` |

Animación de entrada: `initial={{ opacity: 0, y: 12 }}` → `animate={{ opacity: 1, y: 0 }}`

#### 8.10.4 Botones

| Botón | Condición | Acción | Estilo |
|---|---|---|---|
| Atrás | Siempre | `setNuevaEvalStep(3)` | `variant="outline"` |
| Crear y Calcular | `!newEvalResult` | `handleCreateAndCalculate()` | `bg-[#E07A5F]` |
| Nueva Evaluación | `newEvalResult` existe | `resetNuevaEval()`, `setNewEvalResult(null)` | `bg-[#3D405B]` + icono `RotateCcw` |

#### 8.10.5 Flujo de Creación y Cálculo

```mermaid
sequenceDiagram
    participant U as Usuario
    participant NE as NuevaEvalTab
    participant API1 as POST /api/evaluaciones
    participant API2 as POST /api/evaluaciones/calcular

    U->>NE: Click "Crear y Calcular"
    NE->>NE: Validar campos obligatorios
    NE->>NE: newEvalCreating = true
    
    NE->>API1: createEvaluacion({ usuario, mallaId, anio, semestre, rubricaId, carreraId, cantidadEstudiantes, puntajes })
    API1-->>NE: EvaluacionHistorica creada
    
    NE->>API2: calcularEvaluacion(eval_.id)
    API2-->>NE: CalcularResult { notaFinal, estado, reglaAplicada, alertas, desglose }
    
    NE->>NE: newEvalResult = result
    NE->>NE: loadAllData() — refrescar datos del store
    NE->>U: Toast: "Evaluación creada — Nota: X"
    NE->>NE: newEvalCreating = false
    
    alt Error en creación o cálculo
        API1/API2-->>NE: Error
        NE->>U: Toast destructivo
        NE->>NE: newEvalCreating = false
    end
```

**Estructura de puntajes enviados:**

```typescript
const puntajes = Object.entries(store.nuevaEvalNotas).map(([itemId, notaAsignada]) => ({
  itemId,
  notaAsignada,
}));
```

---

## 9. Componentes y Helpers Compartidos

### 9.1 `findDescriptor()`

**Archivo:** `src/app/page.tsx` líneas 111–156

**Propósito:** Busca el descriptor de desempeño más específico disponible usando una cadena de fallback progresiva.

**Firma:**

```typescript
function findDescriptor(
  descriptores: DescriptorLike[] | undefined,
  notaNivel: number,
  carrera: string,
  estudiantes: number
): DescriptorLike | undefined
```

**Cadena de fallback para carrera específica (ICI/IEI):**

```
1. [carrera, estudiantes]     → Ej: [ICI, 1]
2. [carrera, 0]               → Ej: [ICI, 0] (genérico de la carrera)
3. [ANONIMO, estudiantes]     → Ej: [ANONIMO, 1]
4. [ANONIMO, 0]               → Ej: [ANONIMO, 0] (genérico absoluto)
5. [ANONIMO, alt_estudiantes] → Ej: [ANONIMO, 0] o [ANONIMO, 1]
6. [ANONIMO, alt2_estudiantes]→ Ej: [ANONIMO, 2] o [ANONIMO, 1]
7. [otra_carrera, 0]          → Ej: [IEI, 0]
8. [otra_carrera, estudiantes]→ Ej: [IEI, 1]
```

**Cadena de fallback para ANONIMO:**

```
1. [ANONIMO, estudiantes]
2. [ANONIMO, 0]
3. [ANONIMO, 1]
4. [ANONIMO, 2]
5. [ICI, 0]
6. [IEI, 0]
7. [ICI, estudiantes]
8. [IEI, estudiantes]
```

**Interfaz `DescriptorLike`:**

```typescript
interface DescriptorLike {
  notaNivel: number;
  contextoCarrera: string;
  contextoEstudiantes: number;
  bulletPoints: string;
  etiqueta: string;
}
```

### 9.2 `estadoBadge()`

**Archivo:** `src/app/page.tsx` líneas 158–184

**Propósito:** Renderiza un Badge semántico para el estado de una evaluación.

| Estado | Icono | Texto | Color Badge |
|---|---|---|---|
| `APROBADO` | `CheckCircle2` | "Aprobado" | `bg-[#81B29A]/15 text-[#81B29A] border-[#81B29A]/30` |
| `RECHAZADO` | `XCircle` | "Rechazado" | `bg-[#E07A5F]/15 text-[#E07A5F] border-[#E07A5F]/30` |
| `EN_PROGRESO` | `Clock` | "En Progreso" | `bg-amber-500/15 text-amber-600 border-amber-500/30` |
| Otro | — | `estado` literal | `Badge variant="secondary"` |

### 9.3 `notaColors`

**Archivo:** `src/app/page.tsx` líneas 1514–1522

**Propósito:** Mapa de colores para los 7 niveles de nota, usado en las cards de descriptores del Step 3.

| Nivel | Label | `bg` | `border` | `text` | `badge` |
|---|---|---|---|---|---|
| 1 | Insuficiente | `bg-red-50` | `border-red-200` | `text-red-700` | `bg-red-100 text-red-700` |
| 2 | Deficiente | `bg-orange-50` | `border-orange-200` | `text-orange-700` | `bg-orange-100 text-orange-700` |
| 3 | Regular | `bg-amber-50` | `border-amber-200` | `text-amber-700` | `bg-amber-100 text-amber-700` |
| 4 | Suficiente | `bg-yellow-50` | `border-yellow-200` | `text-yellow-700` | `bg-yellow-100 text-yellow-700` |
| 5 | Notable | `bg-lime-50` | `border-lime-200` | `text-lime-700` | `bg-lime-100 text-lime-700` |
| 6 | Muy Bueno | `bg-emerald-50` | `border-emerald-200` | `text-emerald-700` | `bg-emerald-100 text-emerald-700` |
| 7 | Excelente | `bg-[#81B29A]/10` | `border-[#81B29A]/40` | `text-[#81B29A]` | `bg-[#81B29A]/15 text-[#81B29A]` |

**Gradiente visual:** Rojo → Naranja → Ámbar → Amarillo → Lima → Esmeralda → Verde institucional

### 9.4 `notaLabels`

**Archivo:** Usado en `RubricasTab` (línea 834) y `NuevaEvalTab` (línea 1503)

```typescript
const notaLabels: Record<number, string> = {
  1: "Insuficiente",
  2: "Deficiente",
  3: "Regular",
  4: "Suficiente",
  5: "Notable",
  6: "Muy Bueno",
  7: "Excelente",
};
```

### 9.5 `parseJsonSafe<T>()`

**Archivo:** `src/app/page.tsx` líneas 89–96

**Propósito:** Parseo seguro de JSON con tipo genérico y valor fallback.

```typescript
function parseJsonSafe<T>(val: string | null | undefined, fallback: T): T {
  if (!val) return fallback;
  try {
    return JSON.parse(val) as T;
  } catch {
    return fallback;
  }
}
```

**Usos principales:**

- Parsear `perfilEgreso` de carreras → `string[]`
- Parsear `metadata` de evaluaciones → `Record<string, unknown>`
- Parsear `bulletPoints` de descriptores → `string[]`

### 9.6 Variantes de Animación

**`fadeUp`** (líneas 67–78):

```typescript
const fadeUp = {
  hidden: { opacity: 0, y: 16 },
  visible: (i: number) => ({
    opacity: 1, y: 0,
    transition: { delay: i * 0.06, duration: 0.4, ease: [0.16, 1, 0.3, 1] }
  }),
};
```

**`stagger`** (líneas 80–84):

```typescript
const stagger = {
  visible: { transition: { staggerChildren: 0.06 } },
};
```

---

## 10. Paleta de Colores

### 10.1 Colores Institucionales

| Nombre | Hex | Uso principal |
|---|---|---|
| Terracota (primario) | `#E07A5F` | Acciones principales, logo, tabs activos, acentos |
| Verde institucional | `#81B29A` | Estados aprobatorios, items vigentes, confirmaciones |
| Navy | `#3D405B` | Badges de código, información, headers secundarios |
| Muted | `#8A8578` | Texto secundario, labels, descripciones |
| Dark | `#1A1A1A` | Texto principal, títulos |
| Background | `#FAF9F6` | Fondo general de la aplicación |
| Warm Gray | `#F0EDE8` | Fondo de cards (60% opacidad) |
| Border | `#E5E0D8` | Bordes de cards, separadores, tabs inactivos |

### 10.2 Mapeo Semántico

| Contexto | Color | Ejemplo |
|---|---|---|
| Aprobación / Éxito | `#81B29A` | Badge "Aprobado", "Vigente" |
| Rechazo / Alerta | `#E07A5F` | Badge "Rechazado", "Excluyente", Gatekeeper |
| Progreso / Pendiente | `amber-500/600` | Badge "En Progreso", alertas cascada |
| Información | `#3D405B` | Badges de código, panels informativos |
| Deshabilitado | `#E5E0D8` / `#8A8578` | Botones deshabilitados, tabs inactivos |

### 10.3 Nota Color Mapping

```
Nota 1 ██████  Rojo       (Insuficiente)
Nota 2 ██████  Naranja    (Deficiente)
Nota 3 ██████  Ámbar      (Regular)
Nota 4 ██████  Amarillo   (Suficiente)
Nota 5 ██████  Lima       (Notable)
Nota 6 ██████  Esmeralda  (Muy Bueno)
Nota 7 ██████  #81B29A    (Excelente)
```

---

## 11. Gestión de Estado (Zustand Store)

**Archivo:** `src/lib/store.ts`

### 11.1 Estructura Completa del Store

```typescript
interface AppState {
  // ── Navegación ──
  activeTab: TabKey;                    // Tab activo: panel | carreras | cursos | rubricas | evaluaciones | nueva
  setActiveTab: (tab: TabKey) => void;

  // ── Datos del dominio ──
  carreras: Carrera[];
  cursos: Curso[];
  secciones: SeccionCurso[];
  mallas: MallaCurricular[];
  rubricas: RubricaVersionada[];
  evaluaciones: EvaluacionHistorica[];
  // + setters individuales

  // ── Estado de UI ──
  isLoading: boolean;                   // Pantalla de carga global
  isSeeded: boolean;                    // Si ya se ejecutó el seed

  // ── Contexto de rúbrica ──
  selectedRubricaId: string | null;
  rubricaContextCarrera: string;        // Default: "ANONIMO"
  rubricaContextEstudiantes: number;    // Default: 0

  // ── Nueva evaluación ──
  nuevaEvalStep: number;                // Default: 1
  nuevaEvalUsuario: string;             // Default: ""
  nuevaEvalMallaId: string | null;      // Default: null
  nuevaEvalAnio: number;                // Default: año actual
  nuevaEvalSemestre: number;            // Default: 1
  nuevaEvalCarreraId: string | null;    // Default: null
  nuevaEvalRubricaId: string | null;    // Default: null
  nuevaEvalCantidadEstudiantes: number; // Default: 1
  nuevaEvalNotas: Record<string, number>; // Default: {}
  resetNuevaEval: () => void;           // Resetea todos los campos de nueva evaluación
}
```

### 11.2 Tipo TabKey

```typescript
export type TabKey = "panel" | "carreras" | "cursos" | "rubricas" | "evaluaciones" | "nueva";
```

### 11.3 Valores Iniciales

| Campo | Valor Default |
|---|---|
| `activeTab` | `"panel"` |
| `isLoading` | `true` |
| `rubricaContextCarrera` | `"ANONIMO"` |
| `rubricaContextEstudiantes` | `0` |
| `nuevaEvalStep` | `1` |
| `nuevaEvalAnio` | `new Date().getFullYear()` |
| `nuevaEvalSemestre` | `1` |
| `nuevaEvalCantidadEstudiantes` | `1` |
| Todas las colecciones | `[]` |

### 11.4 Distribución del Estado por Componente

| Componente | Estado del Store | Estado Local |
|---|---|---|
| **Home** | `activeTab`, `isLoading`, `carreras`, `cursos`, `secciones`, `mallas`, `rubricas`, `evaluaciones`, `rubricaContext*` | `calcularResult`, `calcularLoading`, `expandedRubrica`, `expandedEval`, `evalResult`, `newEvalCreating`, `newEvalResult` |
| **PanelTab** | Ninguno (recibe datos por props) | Ninguno |
| **CarrerasTab** | Ninguno | Ninguno |
| **CursosTab** | Ninguno | Ninguno |
| **RubricasTab** | `rubricaContextCarrera`, `rubricaContextEstudiantes` | `loadingDetail` |
| **EvaluacionesTab** | Ninguno | Ninguno (recibe por props) |
| **NuevaEvalTab** | `nuevaEval*` (todos los campos) | `detailedRubrica`, `currentItemIdx`, `scoredItemIds` |

---

## 12. Dependencias de API

**Archivo:** `src/lib/api.ts`

### 12.1 Endpoints Utilizados

| Función | Método | Endpoint | Usado en |
|---|---|---|---|
| `seedDatabase()` | POST | `/api/seed` | `Home` (inicialización) |
| `fetchCarreras()` | GET | `/api/carreras` | `Home.loadAllData()` |
| `fetchCursos()` | GET | `/api/cursos` | `Home.loadAllData()` |
| `fetchSecciones()` | GET | `/api/secciones` | `Home.loadAllData()` |
| `fetchMallas()` | GET | `/api/mallas` | `Home.loadAllData()` |
| `fetchRubricas()` | GET | `/api/rubricas` | `Home.loadAllData()` |
| `fetchEvaluaciones()` | GET | `/api/evaluaciones` | `Home.loadAllData()` |
| `fetchRubrica(id)` | GET | `/api/rubricas/{id}` | `RubricasTab.handleExpand()`, `NuevaEvalTab` useEffect |
| `createEvaluacion(data)` | POST | `/api/evaluaciones` | `NuevaEvalTab.handleCreateAndCalculate()` |
| `calcularEvaluacion(id)` | POST | `/api/evaluaciones/calcular` | `EvaluacionesTab.handleCalcular()`, `NuevaEvalTab.handleCreateAndCalculate()` |

### 12.2 Tipos de Respuesta Clave

**`CalcularResult`** — Resultado del motor de evaluación:

```typescript
interface CalcularResult {
  notaFinal: number;
  estado: EstadoEvaluacion;       // "EN_PROGRESO" | "APROBADO" | "RECHAZADO"
  reglaAplicada: string;          // "PONDERACION_NORMAL" | "GATEKEEPER" | "CASCADA"
  alertas?: Array<{
    tipo: string;
    descripcion: string;
    itemBajo?: { orden: number; nombre: string; nota: number };
    itemsAltos?: Array<{ orden: number; nombre: string; nota: number }>;
  }> | null;
  desglose?: Array<{
    itemNombre: string;
    orden: number;
    ponderacion: number;
    notaAsignada: number;
    notaPonderada: number;
  }>;
  evaluacion: EvaluacionHistorica;
}
```

**`EstadoEvaluacion`**:

```typescript
type EstadoEvaluacion = "EN_PROGRESO" | "APROBADO" | "RECHAZADO";
```

### 12.3 Cliente API Genérico

```typescript
async function apiFetch<T>(url: string, options?: RequestInit): Promise<T> {
  const res = await fetch(url, {
    headers: { "Content-Type": "application/json" },
    ...options,
  });
  if (!res.ok) {
    const error = await res.json().catch(() => ({ error: "Network error" }));
    throw new Error(error.error || `HTTP ${res.status}`);
  }
  return res.json();
}
```

- Content-Type siempre `application/json`
- Error parsing: intenta leer `error` del body, fallback a `"Network error"`
- Lanza `Error` con mensaje del servidor o código HTTP

---

## Apéndice A: Mapa de Componentes shadcn/ui Utilizados

| Componente | Uso |
|---|---|
| `Card`, `CardContent`, `CardHeader`, `CardTitle`, `CardDescription` | Todos los tabs — tarjetas contenedoras |
| `Badge` | Códigos, estados, versiones, excluyentes, notas |
| `Button` | Acciones (Continuar, Atrás, Calcular, Crear) |
| `Select`, `SelectTrigger`, `SelectValue`, `SelectContent`, `SelectItem` | Dropdowns en RubricasTab y NuevaEvalTab |
| `Slider` | Ajuste de notas en panel derecho del Step 3 |
| `Label` | Etiquetas de formularios |
| `Separator` | Divisores en header y expanded views |
| `Progress` | Barras de progreso en dashboard y Step 3 |
| `ScrollArea` | Evaluaciones recientes, items evaluados en Step 3 |

## Apéndice B: Iconos Lucide Utilizados

| Icono | Uso |
|---|---|
| `LayoutDashboard` | Tab Panel |
| `GraduationCap` | Tab Carreras, card Carreras |
| `BookOpen` | Tab Cursos, card Cursos |
| `FileText` | Tab Rúbricas, card Rúbricas |
| `ClipboardCheck` | Tab Evaluaciones, card Evaluaciones |
| `PlusCircle` | Tab Nueva Eval. |
| `ChevronDown` | Indicador de expansión |
| `ChevronRight` | Bullets de perfil de egreso |
| `ChevronLeft` | Navegación atrás en wizard |
| `ArrowRight` | Botones Continuar |
| `CheckCircle2` | Badge Aprobado, Vigente |
| `XCircle` | Badge Rechazado |
| `Clock` | Badge En Progreso, Cerrada |
| `Shield` | Items excluyentes, Gatekeeper |
| `AlertTriangle` | Alertas de coherencia, Gatekeeper en Step 3 |
| `Check` | Items evaluados, card seleccionada |
| `Users` | Conteo de secciones |
| `Info` | Historial de versiones |
| `Loader2` | Spinners de carga |
| `Calculator` | Botón Calcular |
| `RotateCcw` | Botón Nueva Evaluación (reset) |

---

*Fin del documento.*
