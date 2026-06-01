# Diagramas 4+1 Integradores — Sistema EvalUA

Este documento contiene diagramas que relacionan e integran las 7 partes del proyecto: indice, base de datos, controladores API, vistas frontend, modelos de dominio, historias de usuario y gobierno de datos.

---

## 1. Vista Logica

> **Descripcion**: Vision global de todo el sistema, sus componentes principales y las relaciones entre los 7 documentos tecnicos.

### 1.1 Mapa Conceptual del Sistema Completo

```mermaid
graph TB
    subgraph "EVALUA — Sistema de Evaluacion Curricular"
        
        subgraph "Doc 00: Indice"
            D00["Indice del Proyecto<br/>Arquitectura general<br/>Stack tecnologico"]
        end
        
        subgraph "Doc 01: Base de Datos"
            D01["Base de Datos<br/>10 tablas (Prisma/SQLite)<br/>Relaciones y constraints"]
        end
        
        subgraph "Doc 02: Controladores API"
            D02["Controladores API<br/>22 endpoints REST<br/>Route Handlers Next.js"]
        end
        
        subgraph "Doc 03: Vistas Frontend"
            D03["Vistas Frontend<br/>6 tabs + Wizard 4 pasos<br/>React + Zustand + shadcn"]
        end
        
        subgraph "Doc 04: Modelos de Dominio"
            D04["Modelos de Dominio<br/>11 entidades + VOs<br/>DDD: Agregados, Strategies, Events"]
        end
        
        subgraph "Doc 05: Historias de Usuario"
            D05["Historias de Usuario<br/>53 HUs en 11 etapas<br/>2 actores"]
        end
        
        subgraph "Doc 06: Gobierno de Datos"
            D06["Gobierno de Datos<br/>Clasificacion de datos<br/>Ciclo de vida, convenciones"]
        end
    end

    D00 -->|"Define arquitectura"| D04
    D00 -->|"Especifica stack"| D01
    D00 -->|"Organiza funcionalidad"| D05
    
    D01 -->|"Persiste datos para"| D02
    D01 -->|"Esquema para"| D04
    D01 -->|"Define tablas para"| D06
    
    D02 -->|"Expone endpoints a"| D03
    D02 -->|"Implementa"| D04
    D02 -->|"Valida datos segun"| D06
    
    D03 -->|"Consume API de"| D02
    D03 -->|"Implementa"| D05
    D03 -->|"Usa store definido en"| D04
    
    D04 -->|"Modela reglas de negocio para"| D05
    D04 -->|"Define entidades para"| D01
    D04 -->|"Usa convenciones de"| D06
    
    D05 -->|"Validan"| D03
    D05 -->|"Requieren"| D02
    D05 -->|"Generan datos en"| D01
    
    D06 -->|"Gobierna datos de"| D01
    D06 -->|"Aplica a"| D04
    D06 -->|"Protege"| D05

    style D00 fill:#E07A5F,stroke:#3D405B,color:#fff
    style D01 fill:#81B29A,stroke:#3D405B,color:#1A1A1A
    style D02 fill:#3D405B,stroke:#3D405B,color:#fff
    style D03 fill:#F2CC8F,stroke:#3D405B
    style D04 fill:#8A8578,stroke:#3D405B,color:#fff
    style D05 fill:#E5E0D8,stroke:#3D405B
    style D06 fill:#E07A5F,stroke:#3D405B,color:#fff
```

### 1.2 Arquitectura Integrada de Componentes

```mermaid
graph TB
    subgraph "Capa 1: Presentacion [Doc 03]"
        UI1["PanelTab"]
        UI2["CarrerasTab"]
        UI3["CursosTab"]
        UI4["RubricasTab"]
        UI5["EvaluacionesTab"]
        UI6["NuevaEvalTab<br/>(Wizard 4 pasos)"]
        UI7["Zustand Store"]
    end

    subgraph "Capa 2: API [Doc 02]"
        API1["/api/carreras"]
        API2["/api/cursos"]
        API3["/api/secciones"]
        API4["/api/rubricas"]
        API5["/api/evaluaciones"]
        API6["/api/analytics"]
        API7["/api/seed"]
    end

    subgraph "Capa 3: Aplicacion [Doc 04]"
        SVC1["CarreraAppService"]
        SVC2["CursoAppService"]
        SVC3["RubricaAppService"]
        SVC4["EvaluacionAppService"]
    end

    subgraph "Capa 4: Dominio [Doc 04]"
        DOM_ENT["Entidades"]
        DOM_VO["Value Objects"]
        DOM_STRAT["Strategies<br/>EvaluacionEstandar"]
        DOM_EVT["Domain Events"]
        DOM_SVC["AnalizadorRendimiento"]
    end

    subgraph "Capa 5: Persistencia [Doc 01]"
        REPO["Prisma Repositories"]
        PRISMA["Prisma ORM"]
        DB[("SQLite<br/>10 tablas")]
    end

    subgraph "Capa 6: Gobierno [Doc 06]"
        GOV_CLASS["Clasificacion de datos"]
        GOV_LIFE["Ciclo de vida"]
        GOV_CONV["Convenciones"]
    end

    UI1 -->|"fetch"| API7
    UI2 -->|"fetch"| API1
    UI3 -->|"fetch"| API2
    UI3 -->|"fetch"| API3
    UI4 -->|"fetch"| API4
    UI5 -->|"fetch"| API5
    UI6 -->|"fetch"| API4
    UI6 -->|"fetch"| API5
    UI5 -->|"fetch"| API6
    UI7 -.->|"estado global"| UI6

    API1 --> SVC1
    API2 --> SVC2
    API3 --> SVC2
    API4 --> SVC3
    API5 --> SVC3
    API5 --> SVC4
    API6 --> SVC4
    API7 -->|"ETL"| PRISMA

    SVC1 --> DOM_ENT
    SVC2 --> DOM_ENT
    SVC3 --> DOM_ENT
    SVC3 --> DOM_STRAT
    SVC3 --> DOM_EVT
    SVC4 --> DOM_ENT
    SVC4 --> DOM_SVC

    DOM_ENT --> REPO
    DOM_VO --> DOM_ENT
    DOM_STRAT --> DOM_VO

    REPO --> PRISMA
    PRISMA --> DB

    GOV_CLASS -.->|"protege"| DB
    GOV_LIFE -.->|"regula"| DB
    GOV_CONV -.->|"nombra"| DB
```

### 1.3 Entidades Cruzadas por Documento

```mermaid
graph LR
    subgraph "Entidades Principales"
        E_CARR["Carrera"]
        E_CURS["Curso"]
        E_RUBR["RubricaVersionada"]
        E_EVAL["EvaluacionHistorica"]
    end

    subgraph "Documentos que las Definen"
        D01["01: Base de Datos"]
        D02["02: Controladores API"]
        D04["04: Modelos de Dominio"]
        D06["06: Gobierno de Datos"]
    end

    subgraph "Documentos que las Usan"
        D03["03: Vistas Frontend"]
        D05["05: Historias de Usuario"]
    end

    E_CARR --> D01
    E_CARR --> D02
    E_CARR --> D04
    E_CARR --> D06
    E_CURS --> D01
    E_CURS --> D02
    E_CURS --> D04
    E_RUBR --> D01
    E_RUBR --> D02
    E_RUBR --> D04
    E_RUBR --> D06
    E_EVAL --> D01
    E_EVAL --> D02
    E_EVAL --> D04
    E_EVAL --> D06

    D03 --> E_CARR
    D03 --> E_CURS
    D03 --> E_RUBR
    D03 --> E_EVAL
    D05 --> E_CARR
    D05 --> E_CURS
    D05 --> E_RUBR
    D05 --> E_EVAL
```

---

## 2. Vista de Proceso

> **Descripcion**: Flujos end-to-end que recorren todas las capas y documentos del sistema.

### 2.1 Flujo Integral: Evaluacion de Proyecto (Todas las Capas)

```mermaid
sequenceDiagram
    actor E as Evaluador
    
    box "Doc 03: Frontend"
    participant UI as NuevaEvalTab
    participant ST as Zustand Store
    end

    box "Doc 02: API"
    participant API_R as Route Handlers
    end

    box "Doc 04: Dominio + Aplicacion"
    participant SVC as RubricaAppService
    participant DOM as EvaluacionHistorica
    participant STRAT as EvaluacionEstandarStrategy
    end

    box "Doc 01: Datos + Doc 06: Gobierno"
    participant REPO as Prisma Repository
    participant DB as SQLite
    end

    Note over E,DB: === ETAPA 1: Configurar Contexto [HU-24..29] ===
    E->>UI: Ingresa datos del evaluador
    UI->>ST: setNuevaEvalUsuario/Anio/Semestre
    E->>UI: Selecciona malla y carrera
    UI->>ST: setNuevaEvalMallaId/CarreraId

    Note over E,DB: === ETAPA 2: Seleccionar Rúbrica [HU-30..32] ===
    E->>UI: Selecciona rúbrica activa
    UI->>API_R: GET /api/rubricas/{id}
    API_R->>REPO: findById(id)
    REPO->>DB: SELECT con items + descriptores
    DB-->>REPO: Registro completo
    REPO-->>API_R: RubricaResultDTO
    API_R-->>UI: JSON con matriz de descriptores

    Note over E,DB: === ETAPA 3: Evaluar Criterios — Mecánica Completa [HU-33..41] ===
    loop Para cada ItemCriterio
        E->>UI: Ve item actual con 7 tarjetas de descriptores (1-7)
        Note over UI: findDescriptor(): fallback ICI/IEI/ANONIMO
        alt Click en tarjeta (entero 1-7)
            E->>UI: handleSelectNota(itemId, nota)
            UI->>ST: setNuevaEvalNotas({itemId: nota})
            UI->>UI: scoredItemIds.add(itemId)
            UI->>UI: Tarjeta destacada (ring + checkmark)
            Note right of UI: Auto-avance 350ms al siguiente item
        else Ajuste con slider (decimal step=0.5)
            E->>UI: Drag slider en panel derecho
            UI->>ST: setNuevaEvalNotas({itemId: v})
            UI->>UI: scoredItemIds.add(itemId)
        end
        UI->>UI: Nota estimada en tiempo real
        Note right of UI: totalPond = Σ(nota × ponderación)<br/>Items no evaluados asumen 4.0
        
        alt Gatekeeper activo (item excluyente < 4.0)
            UI-->>E: Alerta roja: "Nota será 1.0"
        end
    end

    Note over E,DB: === ETAPA 4: Crear y Calcular [HU-42..45] ===
    E->>UI: Click "Crear y Calcular"
    UI->>API_R: POST /api/evaluaciones {puntajes}
    API_R->>SVC: evaluarProyectoAlumno(dto)
    
    SVC->>DOM: EvaluacionHistorica.create(params)
    Note over DOM: Estado inicial: EN_PROGRESO<br/>Clave: usuario+mallaId+anio+semestre
    
    loop Registrar puntajes
        SVC->>DOM: registrarPuntaje(itemId, Nota, obs)
    end
    
    SVC->>STRAT: new EvaluacionEstandarStrategy()
    SVC->>DOM: calcularNotaFinal(strategy, items)
    DOM->>STRAT: calcular(puntajes, criterios)
    
    rect rgb(255,200,200)
        Note over STRAT: Fase 1: GATEKEEPER
        alt Excluyente &lt; 4.0
            STRAT-->>DOM: Nota(1.0) + alerta GK
        else
            Note over STRAT: Fase 2: CASCADE
            alt Inconsistencia items 3-6
                STRAT->>STRAT: Alerta CASCADE
            end
            Note over STRAT: Fase 3: PONDERACION NORMAL
            STRAT-->>DOM: Nota ponderada [1.0, 7.0]
        end
    end
    
    STRAT-->>SVC: Nota final + alertas
    SVC->>SVC: getDomainEvents()
    
    SVC->>REPO: save(evaluacion)
    REPO->>DB: INSERT evaluacion + puntajes
    Note over DB: Datos confidenciales:<br/>usuario, notas, nombres estudiantes
    DB-->>REPO: OK
    REPO-->>SVC: Evaluacion persistida
    SVC-->>API_R: EvaluacionResultDTO
    API_R-->>UI: { notaFinal, estado, regla, alertas, desglose }
    
    UI-->>E: Muestra resultado final con colores semánticos

    Note over E,DB: === ETAPA 5: Analisis [HU-50..53] ===
    E->>UI: Navega a Panel/Analytics
    UI->>API_R: GET /api/analytics?cursoId=X
    API_R->>SVC: analizarRendimiento(cursoId)
    SVC->>DB: SELECT evaluaciones completadas
    DB-->>SVC: registros
    SVC->>SVC: AnalizadorRendimiento
    SVC-->>API_R: ResultadoAnalisis
    API_R-->>UI: { promedio, tasa, criticos, recomendaciones }
    UI-->>E: Panel de analytics con graficos
```

### 2.2 Flujo de Datos: Seed → Evaluacion → Analisis

```mermaid
flowchart LR
    subgraph "Doc 00+01: Inicializacion"
        SEED["POST /api/seed"]
        ETL["parseRubricaHtml()"]
        DB_INIT["SQLite poblada<br/>9 tablas"]
    end

    subgraph "Doc 03+05: Evaluacion"
        WIZARD["Wizard 4 pasos<br/>(53 HUs)"]
        STORE["Zustand Store"]
    end

    subgraph "Doc 02+04: Procesamiento"
        API["API Routes"]
        STRAT["EvaluacionEstandarStrategy"]
        DOM["Entidades DDD"]
    end

    subgraph "Doc 01+06: Persistencia"
        DB_EVAL["evaluaciones_historicas<br/>+ puntajes_items"]
        GOV["Clasificacion<br/>Confidencial"]
    end

    subgraph "Doc 03+04: Analisis"
        ANAL["AnalizadorRendimiento"]
        PANEL["PanelTab"]
    end

    SEED --> ETL --> DB_INIT
    DB_INIT --> WIZARD
    WIZARD --> STORE --> API
    API --> STRAT --> DOM
    DOM --> DB_EVAL
    DB_EVAL --> GOV
    DB_EVAL --> ANAL
    ANAL --> PANEL

    style SEED fill:#81B29A,stroke:#3D405B
    style STRAT fill:#F2CC8F,stroke:#3D405B
    style GOV fill:#E07A5F,stroke:#3D405B,color:#fff
    style PANEL fill:#81B29A,stroke:#3D405B
```

---

## 3. Vista de Desarrollo (Implementacion)

> **Descripcion**: Estructura del proyecto completo, archivos y dependencias entre documentos.

### 3.1 Arbol de Archivos Integral

```mermaid
graph TD
    ROOT["evalua/"]
    
    subgraph "Configuracion"
        CFG_PKG["package.json"]
        CFG_TS["tsconfig.json"]
        CFG_TW["tailwind.config.ts"]
        CFG_NEXT["next.config.ts"]
    end
    
    subgraph "Prisma [Doc 01]"
        PRISMA["prisma/"]
        PRISMA_S["schema.prisma"]
        PRISMA_M["migrations/"]
    end
    
    subgraph "Codigo Fuente"
        SRC["src/"]
        
        subgraph "Frontend [Doc 03]"
            APP["app/"]
            PAGE["page.tsx"]
            LAYOUT["layout.tsx"]
            STYLE["globals.css"]
        end
        
        subgraph "API [Doc 02]"
            API["app/api/"]
            API_DIRS["carreras/<br/>cursos/<br/>secciones/<br/>rubricas/<br/>evaluaciones/<br/>analytics/<br/>seed/"]
        end
        
        subgraph "Dominio [Doc 04]"
            DOM["domain/"]
            DOM_E["entities/"]
            DOM_VO["value-objects/"]
            DOM_EN["enums/"]
            DOM_ST["strategies/"]
            DOM_EV["events/"]
            DOM_SV["services/"]
        end
        
        subgraph "Aplicacion [Doc 04]"
            APP_SVC["application/"]
            APP_SS["services/"]
            APP_DT["dto/"]
            APP_RP["repositories/"]
        end
        
        subgraph "Infraestructura [Doc 01+02]"
            INF["infrastructure/"]
            INF_RP["repositories/"]
        end
        
        subgraph "Librerias [Doc 03]"
            LIB["lib/"]
            LIB_S["store.ts"]
            LIB_A["api.ts"]
            LIB_E["etl/parse-rubrica-html.ts"]
            LIB_U["utils.ts"]
        end
    end
    
    subgraph "Datos ETL [Doc 06]"
        UPL["upload/"]
        UPL_F["rubrica_proyecto_ingenieria_v3.html"]
    end

    ROOT --> CFG_PKG
    ROOT --> CFG_TS
    ROOT --> CFG_TW
    ROOT --> PRISMA
    ROOT --> SRC
    ROOT --> UPL

    SRC --> APP
    SRC --> DOM
    SRC --> APP_SVC
    SRC --> INF
    SRC --> LIB

    APP --> PAGE
    APP --> LAYOUT
    APP --> STYLE
    APP --> API
    API --> API_DIRS

    PRISMA --> PRISMA_S
    PRISMA --> PRISMA_M
    UPL --> UPL_F

    DOM --> DOM_E
    DOM --> DOM_VO
    DOM --> DOM_EN
    DOM --> DOM_ST
    DOM --> DOM_EV
    DOM --> DOM_SV

    APP_SVC --> APP_SS
    APP_SVC --> APP_DT
    APP_SVC --> APP_RP

    INF --> INF_RP

    LIB --> LIB_S
    LIB --> LIB_A
    LIB --> LIB_E
    LIB --> LIB_U

    style PAGE fill:#F2CC8F,stroke:#3D405B
    style DOM fill:#81B29A,stroke:#3D405B
    style API fill:#E07A5F,stroke:#3D405B,color:#fff
    style PRISMA_S fill:#E5E0D8,stroke:#3D405B
```

### 3.2 Dependencias Entre Documentos

```mermaid
graph TD
    D00["00: Indice"] 
    D01["01: Base de Datos"]
    D02["02: Controladores API"]
    D03["03: Vistas Frontend"]
    D04["04: Modelos de Dominio"]
    D05["05: Historias de Usuario"]
    D06["06: Gobierno de Datos"]

    D00 -->|"Arquitectura"| D04
    D00 -->|"Stack"| D01
    D00 -->|"Funcionalidad"| D05

    D04 -->|"Entidades → Tablas"| D01
    D04 -->|"Servicios → Endpoints"| D02
    D04 -->|"Store → UI"| D03

    D01 -->|"Schema"| D06
    D01 -->|"Persistencia"| D02

    D02 -->|"API"| D03
    D02 -->|"Validacion"| D06

    D05 -->|"Requisitos"| D03
    D05 -->|"Casos de uso"| D02

    D06 -->|"Convenciones"| D04
    D06 -->|"Clasificacion"| D01
    D06 -->|"Privacidad"| D05

    style D00 fill:#E07A5F,stroke:#3D405B,color:#fff
    style D04 fill:#81B29A,stroke:#3D405B,color:#1A1A1A
    style D05 fill:#F2CC8F,stroke:#3D405B
    style D06 fill:#3D405B,stroke:#3D405B,color:#fff
```

---

## 4. Vista Fisica (Despliegue)

> **Descripcion**: Vision completa de la infraestructura fisica del sistema.

### 4.1 Arquitectura de Despliegue Completa

```mermaid
graph TB
    subgraph "Usuario — Dispositivo"
        BROWSER["Navegador Web<br/>(Chrome, Firefox, Safari)"]
        JS["React App Bundle<br/>(JavaScript)"]
        CSS["Tailwind CSS<br/>(Estilos)"]
    end

    subgraph "Servidor — Next.js 16"
        NODE["Node.js Runtime"]
        
        subgraph "Server Components"
            RSC["React Server Components"]
        end
        
        subgraph "API Routes [Doc 02]"
            RH["Route Handlers"]
            MIDDLE["Middleware (opcional)"]
        end
        
        subgraph "Dominio [Doc 04]"
            ENTITIES["Entidades"]
            STRATEGIES["Strategies"]
            EVENTS["Domain Events"]
        end
        
        subgraph "Prisma ORM [Doc 01]"
            PC["@prisma/client"]
            QE["Query Engine"]
            ME["Migration Engine"]
        end
    end

    subgraph "Persistencia [Doc 01+06]"
        DB_FILE["dev.db<br/>(SQLite — archivo local)"]
        SCHEMA["schema.prisma"]
        MIGS["migrations/"]
        ENV[".env"]
    end

    subgraph "Archivos Estaticos [Doc 06]"
        UPL_DIR["upload/<br/>(rubrica HTML)"]
        PUB_DIR["public/<br/>(assets)"]
    end

    BROWSER -->|"HTTPS"| NODE
    JS -->|"fetch()"| RH
    CSS -->|"styles"| BROWSER

    NODE --> RSC
    RSC --> PC
    RH --> ENTITIES
    RH --> PC
    ENTITIES --> STRATEGIES
    ENTITIES --> EVENTS

    PC --> QE
    QE --> DB_FILE
    ME --> DB_FILE
    ME --> MIGS
    SCHEMA --> QE
    ENV --> PC

    NODE -->|"Lee"| UPL_DIR
    NODE -->|"Sirve"| PUB_DIR

    style BROWSER fill:#E07A5F,stroke:#3D405B,color:#fff
    style NODE fill:#81B29A,stroke:#3D405B,color:#1A1A1A
    style DB_FILE fill:#E5E0D8,stroke:#3D405B,stroke-width:3px
    style RH fill:#F2CC8F,stroke:#3D405B
    style ENTITIES fill:#F2CC8F,stroke:#3D405B
```

---

## 5. Vista de Escenarios (+1)

> **Descripcion**: Escenarios principales que recorren todo el sistema integrando los 7 documentos.

### 5.1 Escenario Principal: Evaluacion Curricular Completa

```mermaid
flowchart TD
    subgraph "Doc 00+05: Inicio"
        A["Evaluador accede a EvalUA"]
        B{"¿Datos cargados?"}
        C["Ejecuta Seed [Doc 01]"]
        D["Panel de Control [Doc 03]"]
    end

    subgraph "Doc 03+05: Configuracion"
        E["Nueva Evaluación"]
        F["Paso 1: Contexto<br/>usuario, malla, año, semestre"]
        G["Paso 2: Rúbrica<br/>selecciona activa"]
    end

    subgraph "Doc 03+04+05: Evaluacion"
        H["Paso 3: Criterios<br/>descriptores contextualizados"]
        H1["Click tarjeta (1-7) o Slider (0.5)"]
        I["Registra puntajes con handleSelectNota"]
        J{"Gatekeeper?"}
        K["Alerta: nota = 1.0"]
        L["Nota estimada real-time<br/>Σ(nota × ponderación), no-eval = 4.0"]
    end

    subgraph "Doc 02+04+01: Calculo"
        M["Paso 4: Crear y Calcular"]
        N["EvaluacionEstandarStrategy"]
        O["Persiste en SQLite"]
        P["Resultado: nota, estado, regla, alertas"]
    end

    subgraph "Doc 03+04+06: Resultado"
        Q["Panel con evaluaciones"]
        R{"¿Admin?"}
        S["Analytics [HU-50..53]"]
        T["Recomendaciones"]
    end

    A --> B
    B -->|"NO"| C --> D
    B -->|"SÍ"| D
    D --> E --> F --> G --> H --> H1 --> I --> J
    J -->|"SÍ"| K --> I
    J -->|"NO"| L --> M
    M --> N --> O --> P --> Q --> R
    R -->|"SÍ"| S --> T
    R -->|"NO"| ENDD(["Fin"])
    T --> ENDD

    style A fill:#81B29A,stroke:#3D405B
    style K fill:#E07A5F,stroke:#3D405B,color:#fff
    style P fill:#81B29A,stroke:#3D405B
    style N fill:#F2CC8F,stroke:#3D405B
```

### 5.2 Escenario: Gestion de Rúbricas con Versionado

```mermaid
flowchart LR
    subgraph "Doc 03+05"
        A["Admin visualiza rúbricas"]
        B["Selecciona rúbrica activa"]
        C["Modifica items/ponderaciones"]
    end

    subgraph "Doc 02+04"
        D["PUT /api/rubricas/[id]"]
        E["actualizarRubricaPorCambioCurricular()"]
        F["clonarParaNuevaVersion()"]
        G["desactivar() original"]
        H["RubricaModificadaEvent"]
    end

    subgraph "Doc 01+06"
        I["UPDATE + INSERT en SQLite"]
        J["Auditoria: v1 inactiva, v2 activa"]
        K["Clasificacion: datos internos"]
    end

    subgraph "Doc 03"
        L["Admin ve nueva version activa"]
        M["Historial de versiones"]
    end

    A --> B --> C --> D --> E --> F --> G --> H --> I --> J --> K --> L --> M

    style E fill:#F2CC8F,stroke:#3D405B
    style F fill:#F2CC8F,stroke:#3D405B
    style H fill:#E07A5F,stroke:#3D405B,color:#fff
    style J fill:#81B29A,stroke:#3D405B
```

### 5.3 Escenario: Gobierno de Datos en Accion

```mermaid
flowchart TD
    subgraph "Clasificacion [Doc 06]"
        A["Datos Publicos:<br/>carreras, cursos, codigos"]
        B["Datos Internos:<br/>estadisticas, metadata"]
        C["Datos Confidenciales:<br/>nombres, notas, observaciones"]
    end

    subgraph "Proteccion"
        D["Clave compuesta:<br/>usuario+mallaId+anio+semestre"]
        E["Validacion en API:<br/>400/404/409/500"]
        F["Inmutabilidad:<br/>evaluaciones no se eliminan"]
    end

    subgraph "Ciclo de Vida [Doc 01+06]"
        G["Crear: POST + validacion"]
        H["Leer: GET con filtros"]
        I["Actualizar: PUT/Versionar"]
        J["Eliminar: Solo carreras/cursos<br/>(verificar dependencias)"]
    end

    subgraph "Auditoria"
        K["Versionado de rúbricas"]
        L["Timestamps automaticos"]
        M["Domain Events"]
    end

    A --> D
    B --> E
    C --> F
    D --> G
    E --> H
    F --> I
    F --> J
    I --> K --> L --> M

    style C fill:#E07A5F,stroke:#3D405B,color:#fff
    style F fill:#E07A5F,stroke:#3D405B,color:#fff
    style M fill:#81B29A,stroke:#3D405B
```

---

## Resumen de Diagramas Integradores

| Vista | Diagrama | Documentos Relacionados |
|-------|----------|------------------------|
| **Logica** | Mapa conceptual del sistema | Todos (00-06) |
| **Logica** | Arquitectura integrada 6 capas | 01, 02, 03, 04, 06 |
| **Logica** | Entidades cruzadas por documento | Todos |
| **Proceso** | Evaluacion integral end-to-end | Todos |
| **Proceso** | Seed → Evaluacion → Analisis | Todos |
| **Desarrollo** | Arbol de archivos integral | Todos |
| **Desarrollo** | Dependencias entre documentos | Todos |
| **Fisica** | Arquitectura de despliegue | 01, 02, 03, 04, 06 |
| **Escenarios** | Evaluacion curricular completa | Todos |
| **Escenarios** | Gestion de rúbricas | 02, 03, 04, 06 |
| **Escenarios** | Gobierno de datos en accion | 01, 04, 06 |

> **Nota**: Los diagramas integradores demuestran como los 7 documentos técnicos del sistema EvalUA se interconectan para formar un sistema cohesivo de evaluación curricular con versionado de rúbricas, cumpliendo con los estándares DDD y las mejores prácticas de gobierno de datos.
