# Diagramas 4+1 — Vistas Frontend (03-vistas-frontend.md)

Documento con los diagramas 4+1 para la capa de presentacion del sistema EvalUA. Cubre los componentes React, la navegacion, el estado global y las interacciones del usuario.

---

## 1. Vista Logica

> **Descripcion**: Componentes React, jerarquia de renderizado, y estructura de la interfaz de usuario.

### 1.1 Jerarquia de Componentes

```mermaid
graph TD
    subgraph "Nivel Raiz"
        ROOT["layout.tsx<br/>(RootLayout + Providers)"]
        PAGE["page.tsx<br/>(Home — Componente Principal)"]
    end

    subgraph "Componentes Tab"
        NAV["HomeNav<br/>(Barra de Navegacion)"]
        PANEL["PanelTab<br/>(Dashboard)"]
        CARR["CarrerasTab<br/>(Gestion Carreras)"]
        CURS["CursosTab<br/>(Gestion Cursos)"]
        RUBR["RubricasTab<br/>(Visualizacion Rúbricas)"]
        EVAL["EvaluacionesTab<br/>(Consulta Evaluaciones)"]
        NUEV["NuevaEvalTab<br/>(Wizard 4 Pasos)"]
    end

    subgraph "Componentes Compartidos"
        SHADCN["Componentes shadcn/ui"]
        ICONS["Lucide React Icons"]
        FRAMER["Framer Motion<br/>(Animaciones)"]
    end

    subgraph "shadcn/ui Components"
        CARD["Card, CardHeader,<br/>CardContent, CardTitle"]
        INPUT["Input, Select,<br/>Slider, Label"]
        FEEDBACK["Badge, Progress,<br/>Toast, Separator"]
        OVERLAY["Dialog, Tooltip,<br/>ScrollArea"]
    end

    ROOT --> PAGE
    PAGE --> NAV
    PAGE -->|"activeTab"| PANEL
    PAGE -->|"activeTab"| CARR
    PAGE -->|"activeTab"| CURS
    PAGE -->|"activeTab"| RUBR
    PAGE -->|"activeTab"| EVAL
    PAGE -->|"activeTab"| NUEV

    PANEL --> SHADCN
    CARR --> SHADCN
    CURS --> SHADCN
    RUBR --> SHADCN
    EVAL --> SHADCN
    NUEV --> SHADCN

    NAV --> ICONS
    PAGE --> FRAMER

    SHADCN --> CARD
    SHADCN --> INPUT
    SHADCN --> FEEDBACK
    SHADCN --> OVERLAY
```

### 1.2 Diagrama de Clases: Zustand Store

```mermaid
classDiagram
    class AppState {
        +activeTab: TabKey
        +carreras: Carrera[]
        +cursos: Curso[]
        +secciones: SeccionCurso[]
        +mallas: MallaCurricular[]
        +rubricas: RubricaVersionada[]
        +evaluaciones: EvaluacionHistorica[]
        +isLoading: boolean
        +isSeeded: boolean
        +selectedRubricaId: string
        +rubricaContextCarrera: string
        +rubricaContextEstudiantes: number
        +nuevaEvalStep: number
        +nuevaEvalUsuario: string
        +nuevaEvalMallaId: string
        +nuevaEvalAnio: number
        +nuevaEvalSemestre: number
        +nuevaEvalCarreraId: string
        +nuevaEvalRubricaId: string
        +nuevaEvalCantidadEstudiantes: number
        +nuevaEvalNotas: Record~string,number~
        +setActiveTab(tab)
        +setCarreras(data)
        +setCursos(data)
        +setNuevaEvalStep(step)
        +setNuevaEvalNotas(notas)
        +resetNuevaEval()
    }

    class TabKey {
        <<type>>
        "panel"
        "carreras"
        "cursos"
        "rubricas"
        "evaluaciones"
        "nueva"
    }

    class HomeProps {
        +carreras: Carrera[]
        +cursos: Curso[]
        +secciones: SeccionCurso[]
        +mallas: MallaCurricular[]
        +rubricas: RubricaVersionada[]
        +evaluaciones: EvaluacionHistorica[]
    }

    AppState --> TabKey : usa
```

---

## 2. Vista de Proceso

> **Descripcion**: Flujos de interaccion del usuario, navegacion y actualizacion de estado.

### 2.1 Navegacion entre Tabs

```mermaid
sequenceDiagram
    actor U as Usuario
    participant NAV as HomeNav
    participant PAGE as page.tsx
    participant STORE as Zustand Store
    participant TAB as Tab Activo

    U->>NAV: Click en tab
    NAV->>STORE: setActiveTab(tabKey)
    STORE-->>NAV: Estado actualizado
    NAV-->>PAGE: Re-render
    PAGE->>STORE: Lee activeTab
    STORE-->>PAGE: tabKey actual

    alt Tab = "panel"
        PAGE->>PANEL: Render PanelTab
        PANEL-->>PAGE: Dashboard con estadisticas
    else Tab = "carreras"
        PAGE->>CARR: Render CarrerasTab
        CARR-->>PAGE: Lista de carreras
    else Tab = "cursos"
        PAGE->>CURS: Render CursosTab
        CURS-->>PAGE: Lista de cursos y secciones
    else Tab = "rubricas"
        PAGE->>RUBR: Render RubricasTab
        RUBR-->>PAGE: Lista + detalle de rúbricas
    else Tab = "evaluaciones"
        PAGE->>EVAL: Render EvaluacionesTab
        EVAL-->>PAGE: Lista + detalle de evaluaciones
    else Tab = "nueva"
        PAGE->>NUEV: Render NuevaEvalTab
        NUEV-->>PAGE: Wizard de nueva evaluacion
    end

    PAGE-->>U: UI actualizada
```

### 2.2 Wizard de Nueva Evaluacion (4 Pasos)

```mermaid
sequenceDiagram
    actor E as Evaluador
    participant UI as NuevaEvalTab
    participant S as Zustand Store
    participant A as API

    Note over E,A: === PASO 1: Datos Basicos ===
    E->>UI: Ingresa usuario
    UI->>S: setNuevaEvalUsuario()
    E->>UI: Selecciona malla
    UI->>S: setNuevaEvalMallaId()
    E->>UI: Define año y semestre
    UI->>S: setNuevaEvalAnio/Semestre()
    E->>UI: Selecciona carrera
    UI->>S: setNuevaEvalCarreraId()
    E->>UI: Define cantidad estudiantes
    UI->>S: setNuevaEvalCantidadEstudiantes()
    E->>UI: Click "Continuar"
    UI->>S: setNuevaEvalStep(2)

    Note over E,A: === PASO 2: Seleccionar Rúbrica ===
    E->>UI: Selecciona rúbrica activa
    UI->>A: GET /api/rubricas/{id}
    A-->>UI: Rúbrica con items y descriptores
    UI->>S: setNuevaEvalRubricaId()
    E->>UI: Click "Continuar"
    UI->>S: setNuevaEvalStep(3)

    Note over E,A: === PASO 3: Evaluar por Criterios (Mecánica Completa) ===
    loop Para cada item (columna izquierda)
        E->>UI: Ve item actual con 7 tarjetas de descriptores (1-7)
        alt Click en tarjeta (entero 1-7)
            E->>UI: handleSelectNota(itemId, nota)
            UI->>S: setNuevaEvalNotas({itemId: nota})
            UI->>UI: scoredItemIds.add(itemId)
            UI->>UI: Tarjeta destacada (ring + checkmark)
            Note right of UI: Auto-avance 350ms al siguiente item
        else Ajuste con slider (decimal step=0.5)
            E->>UI: Drag slider en panel derecho
            UI->>S: setNuevaEvalNotas({itemId: v})
            UI->>UI: scoredItemIds.add(itemId)
        end
    end
    UI->>UI: Nota estimada en tiempo real (footer panel derecho)
    Note right of UI: totalPond = Σ(nota × ponderación)<br/>Items no evaluados asumen 4.0<br/>Indicador: Aprobación / Reprobación / Gatekeeper
    E->>UI: Click "Continuar" (habilitado cuando allItemsScored)
    UI->>S: setNuevaEvalStep(4)

    Note over E,A: === PASO 4: Revisar y Calcular ===
    UI->>UI: Muestra resumen de evaluacion
    E->>UI: Revisa tabla de puntajes
    E->>UI: Click "Crear y Calcular"
    UI->>A: POST /api/evaluaciones {puntajes}
    A-->>UI: Evaluacion creada con resultado
    UI->>A: POST /api/evaluaciones/calcular
    A-->>UI: Resultado final
    UI->>E: Muestra nota, estado, regla aplicada, alertas
    UI->>S: resetNuevaEval()
```

### 2.3 Flujo de Visualizacion de Rúbrica con Contexto

```mermaid
sequenceDiagram
    actor U as Usuario
    participant R as RubricasTab
    participant S as Zustand Store
    participant A as API
    participant F as findDescriptor()

    U->>R: Click en rúbrica para expandir
    R->>A: GET /api/rubricas/{id}
    A-->>R: Rubrica completa con items/descriptores

    U->>R: Cambia contexto carrera (ICI/IEI/ANONIMO)
    R->>S: setRubricaContextCarrera()
    R->>F: Busca descriptores con nuevo contexto
    F->>F: Cadena de fallback:<br/>1. [carrera, estudiantes]<br/>2. [carrera, 0]<br/>3. [ANONIMO, estudiantes]<br/>4. [ANONIMO, 0]
    F-->>R: Descriptores contextualizados
    R-->>U: Muestra matriz actualizada

    U->>R: Cambia contexto estudiantes (1/2/Genérico)
    R->>S: setRubricaContextEstudiantes()
    R->>F: Re-ejecuta busqueda
    F-->>R: Descriptores actualizados
    R-->>U: Muestra matriz actualizada
```

---

## 3. Vista de Desarrollo (Implementacion)

> **Descripcion**: Estructura del codigo frontend, organizacion de componentes y convenciones.

### 3.1 Arquitectura del Frontend

```mermaid
graph TD
    subgraph "Capa de Pagina"
        LAYOUT["app/layout.tsx<br/>(Providers + Theme)"]
        PAGE["app/page.tsx<br/>(Home — 1573+ lineas)"]
    end

    subgraph "Capa de Componentes"
        COMP_PANEL["PanelTab"]
        COMP_CARR["CarrerasTab"]
        COMP_CURS["CursosTab"]
        COMP_RUBR["RubricasTab"]
        COMP_EVAL["EvaluacionesTab"]
        COMP_NUEV["NuevaEvalTab"]
        COMP_NAV["HomeNav"]
    end

    subgraph "Capa de Estado"
        STORE["lib/store.ts<br/>(Zustand)"]
        API_CLIENT["lib/api.ts<br/>(Fetch wrapper)"]
        ETL["lib/etl/parse-rubrica-html.ts"]
    end

    subgraph "Capa de UI"
        SHADCN["@/components/ui/*"]
        ICONS["lucide-react"]
        FRAMER["framer-motion"]
    end

    LAYOUT --> PAGE
    PAGE --> COMP_NAV
    PAGE --> COMP_PANEL
    PAGE --> COMP_CARR
    PAGE --> COMP_CURS
    PAGE --> COMP_RUBR
    PAGE --> COMP_EVAL
    PAGE --> COMP_NUEV

    COMP_PANEL --> API_CLIENT
    COMP_CARR --> API_CLIENT
    COMP_CURS --> API_CLIENT
    COMP_RUBR --> API_CLIENT
    COMP_EVAL --> API_CLIENT
    COMP_NUEV --> API_CLIENT

    COMP_PANEL --> STORE
    COMP_RUBR --> STORE
    COMP_NUEV --> STORE
    PAGE --> STORE

    COMP_NAV --> ICONS
    COMP_RUBR --> SHADCN
    COMP_NUEV --> SHADCN
    PAGE --> FRAMER

    API_CLIENT -->|"fetch()"| API_ROUTES["/api/*<br/>(Route Handlers)"]
```

### 3.2 Estructura de Navegacion y Estado por Tab

```mermaid
graph LR
    subgraph "HomeNav"
        T1["Panel"]
        T2["Carreras"]
        T3["Cursos"]
        T4["Rúbricas"]
        T5["Evaluaciones"]
        T6["Nueva Eval."]
    end

    subgraph "Estado Global (Zustand)"
        SHARED["Datos compartidos:<br/>carreras[], cursos[],<br/>secciones[], mallas[],<br/>rubricas[], evaluaciones[]"]
        NAV["activeTab: TabKey"]
    end

    subgraph "Estado Local"
        L_PANEL["Ninguno"]
        L_CARR["Ninguno"]
        L_CURS["Ninguno"]
        L_RUBR["loadingDetail"]
        L_EVAL["Ninguno"]
        L_NUEV["detailedRubrica,<br/>currentItemIdx,<br/>scoredItemIds"]
    end

    T1 -->|"Muestra"| L_PANEL
    T2 -->|"Muestra"| L_CARR
    T3 -->|"Muestra"| L_CURS
    T4 -->|"Muestra"| L_RUBR
    T5 -->|"Muestra"| L_EVAL
    T6 -->|"Muestra"| L_NUEV

    NAV -.->|"Controla"| T1
    NAV -.->|"Controla"| T2
    NAV -.->|"Controla"| T3
    NAV -.->|"Controla"| T4
    NAV -.->|"Controla"| T5
    NAV -.->|"Controla"| T6

    SHARED -.->|"Alimenta"| T1
    SHARED -.->|"Alimenta"| T2
    SHARED -.->|"Alimenta"| T3
    SHARED -.->|"Alimenta"| T4
    SHARED -.->|"Alimenta"| T5
```

---

## 4. Vista Fisica (Despliegue)

> **Descripcion**: Entorno de renderizado del frontend, arquitectura de Next.js App Router.

### 4.1 Arquitectura de Renderizado

```mermaid
graph TB
    subgraph "Cliente (Browser)"
        BROWSER["Navegador"]
        JS_ENGINE["V8 JavaScript Engine"]
        REACT["React 19<br/>(Client Components)"]
        DOM["DOM Virtual + Real"]
    end

    subgraph "Servidor (Node.js)"
        NEXT["Next.js 16<br/>(App Router)"]
        RSC["React Server Components<br/>(Server-Side)"]
        SSR["SSR / Hydration"]
    end

    subgraph "Bundle de Cliente"
        BUNDLE["JavaScript Bundle<br/>(webpack/turbopack)"]
        CHUNK_UI["Chunk: UI Components<br/>(shadcn + framer-motion)"]
        CHUNK_APP["Chunk: App Logic<br/>(tabs + store)"]
        CHUNK_API["Chunk: API Client<br/>(fetch wrapper)"]
    end

    BROWSER -->|"Request"| NEXT
    NEXT --> RSC
    RSC --> SSR
    SSR -->|"HTML + Hydration"| BROWSER

    BROWSER --> JS_ENGINE
    JS_ENGINE --> BUNDLE
    BUNDLE --> CHUNK_UI
    BUNDLE --> CHUNK_APP
    BUNDLE --> CHUNK_API
    CHUNK_APP --> REACT
    CHUNK_UI --> REACT
    REACT --> DOM

    style BROWSER fill:#E07A5F,stroke:#3D405B,color:#fff
    style NEXT fill:#81B29A,stroke:#3D405B,color:#1A1A1A
```

---

## 5. Vista de Escenarios (+1)

> **Descripcion**: Escenarios de uso tipicos que recorren multiples componentes del frontend.

### 5.1 Escenario: Primera Carga de la Aplicacion

```mermaid
flowchart LR
    START(["Accede a URL"]) --> SSR["Server-Side Render<br/>(layout + page shell)"]
    SSR --> HYDRATE["Hydration<br/>(React hidrata componentes)"]
    HYDRATE --> LOADING["Pantalla de carga<br/>(isLoading = true)"]
    LOADING --> SEED["POST /api/seed<br/>(si no hay datos)"]
    SEED --> LOAD["loadAllData()<br/>(7 llamadas API en paralelo)"]
    LOAD --> STORE["Zustand Store<br/>(6 arrays poblados)"]
    STORE --> RENDER["Render tabs habilitados"]
    RENDER --> PANEL["Muestra PanelTab<br/>(dashboard resumen)"]
    PANEL --> ENDD(["Aplicacion lista"])

    style START fill:#81B29A,stroke:#3D405B
    style ENDD fill:#81B29A,stroke:#3D405B
    style LOADING fill:#F2CC8F,stroke:#3D405B
```

### 5.2 Escenario: Evaluacion de Proyecto Paso a Paso

```mermaid
graph TD
    subgraph "Paso 1: Contexto"
        S1["Ingresa usuario"]
        S2["Selecciona malla"]
        S3["Define año/semestre"]
        S4["Selecciona carrera"]
        S5["Cantidad estudiantes"]
    end

    subgraph "Paso 2: Rúbrica"
        S6["Selecciona rúbrica activa"]
        S7["Revisa criterios y ponderaciones"]
    end

    subgraph "Paso 3: Evaluacion (Mecánica Completa)"
        S8["Ver item actual con 7 tarjetas (1-7)"]
        S8a["Click tarjeta → handleSelectNota"]
        S8b["Auto-avance 350ms al siguiente"]
        S9["Ajustar con slider (step=0.5) en panel derecho"]
        S10["Nota estimada real-time (footer)<br/>Σ(nota × ponderación), no-eval = 4.0"]
    end

    subgraph "Paso 4: Resultado"
        S11["Revisa resumen"]
        S12["Crear y calcular"]
        S13["Ver nota final, estado, alertas"]
    end

    S1 --> S2 --> S3 --> S4 --> S5
    S5 -->|"Continuar"| S6
    S6 --> S7 -->|"Continuar"| S8
    S8 --> S8a --> S8b
    S8b --> S9
    S8a --> S10
    S9 --> S10
    S10 -->|"Continuar"| S11
    S11 --> S12 --> S13

    style S8 fill:#F2CC8F,stroke:#3D405B
    style S8a fill:#F2CC8F,stroke:#3D405B
    style S9 fill:#F2CC8F,stroke:#3D405B
    style S13 fill:#81B29A,stroke:#3D405B
```

### 5.3 Escenario: Analisis de Rendimiento

```mermaid
flowchart TD
    START(["Navega a Analytics"]) --> LOAD["GET /api/analytics?cursoId"]
    LOAD --> CALC["AnalizadorRendimiento"]
    
    CALC --> PROM["Promedio General<br/>Σ(notas) / N"]
    CALC --> TASA["Tasa Aprobacion<br/>aprobadas / total"]
    CALC --> CRIT["Items Criticos<br/>promedio &lt; 4.0 o excluyentes"]
    CALC --> DISP["Dispersion<br/>σ de notas finales"]
    CALC --> REC["Recomendaciones<br/>(reglas automaticas)"]
    
    PROM --> RENDER["Render panel"]
    TASA --> RENDER
    CRIT --> RENDER
    DISP --> RENDER
    REC --> RENDER
    RENDER --> ENDD(["Panel completo"])

    style START fill:#81B29A,stroke:#3D405B
    style ENDD fill:#81B29A,stroke:#3D405B
    style CALC fill:#F2CC8F,stroke:#3D405B
```

---

## Resumen de Diagramas

| Vista | Diagrama | Descripcion |
|-------|----------|-------------|
| **Logica** | Jerarquia de componentes | 6 tabs + shadcn/ui + Framer Motion |
| **Logica** | Clases Zustand Store | 30+ propiedades, 6 tabs, wizard |
| **Proceso** | Navegacion entre tabs | 6 tabs con render condicional |
| **Proceso** | Wizard 4 pasos | Flujo completo de nueva evaluacion |
| **Proceso** | Contexto de rúbrica | Fallback de descriptores ICI/IEI/ANONIMO |
| **Desarrollo** | Arquitectura frontend | 4 capas: Pagina, Componentes, Estado, UI |
| **Desarrollo** | Estado por tab | Global (Zustand) vs Local (useState) |
| **Fisica** | Arquitectura renderizado | RSC + SSR + Hydration + Client |
| **Escenarios** | Primera carga | SSR → Seed → Load → Render |
| **Escenarios** | Evaluacion paso a paso | 4 pasos con decisiones |
| **Escenarios** | Analisis rendimiento | 5 metricas calculadas |
