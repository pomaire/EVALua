# Diagramas 4+1 — Documento Indice (00-indice.md)

Este documento contiene los diagramas 4+1 para la vision general y el indice del sistema EvalUA. Aqui se describe la arquitectura de alto nivel, los componentes principales y como se organiza el proyecto.

---

## 1. Vista Logica

> **Descripcion**: Muestra los componentes funcionales del sistema, sus relaciones y dependencias. En esta vista se identifican las capas de la arquitectura DDD.

### 1.1 Diagrama de Componentes de Alto Nivel

```mermaid
graph TB
    subgraph "Capa de Presentacion"
        UI["Frontend SPA<br/>Next.js 16 + React + TypeScript"]
        subgraph "Tabs UI"
            PANEL["Tab Panel"]
            CARR["Tab Carreras"]
            CURS["Tab Cursos"]
            RUBR["Tab Rúbricas"]
            EVAL["Tab Evaluaciones"]
            NUEV["Tab Nueva Eval."]
        end
    end

    subgraph "Capa de Aplicacion — API Routes"
        API["API REST<br/>Next.js Route Handlers"]
        subgraph "Endpoints"
            SEED["POST /api/seed"]
            E_CARR["/api/carreras"]
            E_CURS["/api/cursos"]
            E_SECC["/api/secciones"]
            E_MALL["/api/mallas"]
            E_RUBR["/api/rubricas"]
            E_EVAL["/api/evaluaciones"]
            E_ANAL["/api/analytics"]
        end
    end

    subgraph "Capa de Aplicacion — Servicios"
        SVC["Application Services"]
        CASVC["CarreraApplicationService"]
        CUSVC["CursoApplicationService"]
        EVSVC["EvaluacionApplicationService"]
        RUSVC["RubricaApplicationService"]
    end

    subgraph "Capa de Dominio"
        DOM["Domain Layer"]
        subgraph "Entidades"
            E_CARRENT["Carrera"]
            E_CURSOENT["Curso"]
            E_SECENT["SeccionCurso"]
            E_MALLENT["MallaCurricular"]
            E_RUBENT["RubricaVersionada"]
            E_ITMENT["ItemCriterio"]
            E_DESCENT["DescriptorDesempeno"]
            E_EVALENT["EvaluacionHistorica"]
            E_PUNENT["PuntajeItem"]
        end
        subgraph "Value Objects"
            VO_NOTA["Nota"]
            VO_COD["CodigoCarrera"]
        end
        subgraph "Strategies"
            STRAT["EvaluacionEstandarStrategy"]
        end
        subgraph "Servicios de Dominio"
            DOMSVC["AnalizadorRendimiento"]
        end
        subgraph "Eventos"
            EVT["RubricaModificadaEvent"]
        end
    end

    subgraph "Capa de Infraestructura"
        INF["Infrastructure"]
        subgraph "Repositorios Prisma"
            R_CARR["PrismaCarreraRepository"]
            R_CURS["PrismaCursoRepository"]
            R_EVAL["PrismaEvaluacionRepository"]
            R_RUBR["PrismaRubricaRepository"]
            R_SECC["PrismaSeccionRepository"]
        end
        subgraph "Persistencia"
            DB[("SQLite<br/>via Prisma ORM")]
        end
        subgraph "ETL"
            ETL["parseRubricaHtml()"]
        end
    end

    UI --> API
    API --> SVC
    SVC --> DOM
    DOM --> INF
    INF --> DB
    ETL --> DB
```

### 1.2 Diagrama de Arquitectura de Capas DDD

```mermaid
graph LR
    subgraph "Arquitectura de Capas DDD"
        direction TB
        
        L1["**Capa de Presentacion**<br/>React Components + Zustand Store<br/>src/app/page.tsx, src/lib/store.ts"]
        L2["**Capa de Infraestructura (API)**<br/>Next.js Route Handlers<br/>src/app/api/*/route.ts"]
        L3["**Capa de Aplicacion**<br/>Services + DTOs + Interfaces<br/>src/application/*"]
        L4["**Capa de Dominio**<br/>Entities + VOs + Strategies + Events<br/>src/domain/*"]
        L5["**Capa de Infraestructura (Data)**<br/>Prisma Repositories<br/>src/infrastructure/*"]
        L6["**Base de Datos**<br/>SQLite + Prisma ORM<br/>prisma/schema.prisma"]
        
        L1 -->|"HTTP/REST"| L2
        L2 -->|"Orquesta"| L3
        L3 -->|"Usa"| L4
        L4 -->|"Persiste via"| L5
        L5 -->|"SQL/Prisma"| L6
    end

    style L1 fill:#E07A5F,stroke:#3D405B,color:#fff
    style L2 fill:#3D405B,stroke:#3D405B,color:#fff
    style L3 fill:#81B29A,stroke:#3D405B,color:#1A1A1A
    style L4 fill:#F2CC8F,stroke:#3D405B,color:#1A1A1A
    style L5 fill:#8A8578,stroke:#3D405B,color:#fff
    style L6 fill:#E5E0D8,stroke:#3D405B,color:#1A1A1A
```

---

## 2. Vista de Proceso

> **Descripcion**: Muestra los flujos dinamicos del sistema, interacciones entre componentes durante la ejecucion de las operaciones principales.

### 2.1 Flujo de Inicializacion del Sistema (Seed)

```mermaid
sequenceDiagram
    actor U as Usuario
    participant UI as Frontend
    participant API as POST /api/seed
    participant ETL as parseRubricaHtml
    participant DB as Prisma/SQLite

    U->>UI: Accede a la aplicacion
    UI->>API: POST /api/seed
    API->>ETL: getDefaultRubricPath()
    ETL->>ETL: parseRubricaHtml(html)
    ETL-->>API: EtlRubrica { items[], descriptores[] }
    
    API->>DB: prisma.carrera.createMany()
    API->>DB: prisma.mallaCurricular.create()
    API->>DB: prisma.programaAsignatura.create()
    API->>DB: prisma.curso.create()
    API->>DB: prisma.seccionCurso.createMany()
    API->>DB: prisma.rubricaVersionada.create()
    API->>DB: prisma.itemCriterio.createMany()
    API->>DB: prisma.descriptorDesempeno.createMany()
    API->>DB: prisma.evaluacionHistorica.create()
    API->>DB: prisma.puntajeItem.createMany()
    
    DB-->>API: OK
    API-->>UI: { success: true }
    UI-->>U: Datos cargados, pestanas habilitadas
```

### 2.2 Flujo de Carga de Datos (loadAllData)

```mermaid
sequenceDiagram
    participant UI as Frontend (Home)
    participant API as API Routes
    participant SVC as Application Services
    participant REPO as Prisma Repositories
    participant DB as SQLite

    UI->>API: fetchCarreras()
    API->>SVC: carreraSvc.listarCarreras()
    SVC->>REPO: findAll()
    REPO->>DB: SELECT * FROM carreras
    DB-->>REPO: registros
    REPO-->>SVC: Carrera[]
    SVC-->>API: CarreraResultDTO[]
    API-->>UI: JSON

    UI->>API: fetchCursos()
    API->>SVC: cursoSvc.listarCursos()
    SVC->>REPO: findAll()
    REPO->>DB: SELECT * FROM cursos
    DB-->>REPO: registros
    REPO-->>SVC: Curso[]
    SVC-->>API: CursoResultDTO[]
    API-->>UI: JSON

    UI->>API: fetchSecciones()
    UI->>API: fetchMallas()
    UI->>API: fetchRubricas()
    UI->>API: fetchEvaluaciones()
    Note over UI,DB: Todos siguen el mismo patron<br/>Service → Repository → Prisma → SQLite
```

---

## 3. Vista de Desarrollo (Implementacion)

> **Descripcion**: Muestra la organizacion del codigo fuente, modulos, paquetes y su estructura de directorios.

### 3.1 Estructura de Directorios del Proyecto

```mermaid
graph TD
    ROOT["src/"]
    
    APP["app/"]
    API["app/api/"]
    LIB["lib/"]
    DOMAIN["domain/"]
    APPLICATION["application/"]
    INFRA["infrastructure/"]
    
    ROOT --> APP
    ROOT --> LIB
    ROOT --> DOMAIN
    ROOT --> APPLICATION
    ROOT --> INFRA
    
    APP --> PAGE["page.tsx<br/>(Componente principal)"]
    APP --> LAYOUT["layout.tsx"]
    APP --> GLOBAL["globals.css"]
    
    API --> SEED_R["seed/route.ts"]
    API --> CARR_R["carreras/route.ts"]
    API --> CURS_R["cursos/route.ts"]
    API --> SECC_R["secciones/route.ts"]
    API --> MALL_R["mallas/route.ts"]
    API --> RUBR_R["rubricas/route.ts"]
    API --> EVAL_R["evaluaciones/route.ts"]
    API --> ANAL_R["analytics/route.ts"]
    API --> EVAL_ID["evaluaciones/[id]/route.ts"]
    API --> RUBR_ID["rubricas/[id]/route.ts"]
    API --> RUBR_CL["rubricas/[id]/clonar/route.ts"]
    API --> EVAL_CL["evaluaciones/calcular/route.ts"]
    
    LIB --> STORE["store.ts<br/>(Zustand)"]
    LIB --> API_CLIENT["api.ts<br/>(Cliente HTTP)"]
    LIB --> ETL_LIB["etl/parse-rubrica-html.ts"]
    LIB --> UTILS["utils.ts"]
    
    DOMAIN --> ENTITIES["entities/"]
    DOMAIN --> VO["value-objects/"]
    DOMAIN --> ENUMS["enums/"]
    DOMAIN --> STRATEGIES["strategies/"]
    DOMAIN --> EVENTS["events/"]
    DOMAIN --> SERVICES["services/"]
    
    ENTITIES --> E_CARR["carrera.ts"]
    ENTITIES --> E_CURS["curso.ts"]
    ENTITIES --> E_SECC["seccion-curso.ts"]
    ENTITIES --> E_MALL["malla-curricular.ts"]
    ENTITIES --> E_RUBR["rubrica-versionada.ts"]
    ENTITIES --> E_ITEM["item-criterio.ts"]
    ENTITIES --> E_DESC["descriptor-desempeno.ts"]
    ENTITIES --> E_EVAL["evaluacion-historica.ts"]
    ENTITIES --> E_PUNT["puntaje-item.ts"]
    
    VO --> VO_NOTA["nota.ts"]
    ENUMS --> EN_COD["codigo-carrera.ts"]
    ENUMS --> EN_EST["estado-evaluacion.ts"]
    ENUMS --> EN_TIP["tipo-item.ts"]
    STRATEGIES --> ST_EVAL["evaluacion-estandar-strategy.ts"]
    STRATEGIES --> ST_INTEF["ievaluacion-strategy.ts"]
    EVENTS --> EV_DOM["domain-event.ts"]
    EVENTS --> EV_RUBR["rubrica-modificada-event.ts"]
    SERVICES --> S_ANAL["analizador-rendimiento.ts"]
    
    APPLICATION --> APP_SVC["services/"]
    APPLICATION --> APP_DTO["dto/"]
    APPLICATION --> APP_REPO["repositories/"]
    
    APP_SVC --> S_CARR["carrera-app-service.ts"]
    APP_SVC --> S_CURS["curso-app-service.ts"]
    APP_SVC --> S_EVAL["evaluacion-app-service.ts"]
    APP_SVC --> S_RUBR["rubrica-app-service.ts"]
    
    INFRA --> INF_REPO["repositories/"]
    INF_REPO --> R_CARR["prisma-carrera-repo.ts"]
    INF_REPO --> R_CURS["prisma-curso-repo.ts"]
    INF_REPO --> R_EVAL["prisma-evaluacion-repo.ts"]
    INF_REPO --> R_RUBR["prisma-rubrica-repo.ts"]
    INF_REPO --> R_SECC["prisma-seccion-repo.ts"]

    style DOMAIN fill:#F2CC8F,stroke:#3D405B
    style APPLICATION fill:#81B29A,stroke:#3D405B
    style INFRA fill:#8A8578,stroke:#3D405B,color:#fff
    style APP fill:#E07A5F,stroke:#3D405B,color:#fff
    style LIB fill:#3D405B,stroke:#3D405B,color:#fff
    style API fill:#E5E0D8,stroke:#3D405B
```

### 3.2 Dependencias Entre Modulos

```mermaid
graph TD
    subgraph "Presentacion"
        PAGE_M["page.tsx"]
        STORE_M["store.ts (Zustand)"]
        API_CLI["api.ts"]
    end
    
    subgraph "Infraestructura API"
        ROUTES["Route Handlers"]
    end
    
    subgraph "Aplicacion"
        SVC_M["App Services"]
        DTO_M["DTOs"]
        IREPO_M["Repo Interfaces"]
    end
    
    subgraph "Dominio"
        ENT_M["Entities"]
        VO_M["Value Objects"]
        STR_M["Strategies"]
        EVT_M["Events"]
        DSVC_M["Domain Services"]
    end
    
    subgraph "Infraestructura Data"
        PREPO_M["Prisma Repos"]
        PRISMA["Prisma ORM"]
        DB_M[("SQLite")]
    end
    
    PAGE_M --> STORE_M
    PAGE_M --> API_CLI
    STORE_M --> API_CLI
    API_CLI --> ROUTES
    ROUTES --> SVC_M
    ROUTES --> DTO_M
    SVC_M --> DTO_M
    SVC_M --> IREPO_M
    SVC_M --> ENT_M
    SVC_M --> STR_M
    SVC_M --> DSVC_M
    ENT_M --> VO_M
    ENT_M --> EVT_M
    STR_M --> VO_M
    STR_M --> ENT_M
    DSVC_M --> ENT_M
    DSVC_M --> VO_M
    PREPO_M --> IREPO_M
    PREPO_M --> ENT_M
    PREPO_M --> PRISMA
    PRISMA --> DB_M
```

---

## 4. Vista Fisica (Despliegue)

> **Descripcion**: Muestra la distribucion fisica del sistema en nodos de hardware/software, incluyendo el entorno de ejecucion y las dependencias externas.

### 4.1 Diagrama de Despliegue

```mermaid
graph TB
    subgraph "Cliente — Navegador Web"
        BROWSER["Navegador<br/>(Chrome, Firefox, Safari, Edge)"]
        subgraph "Frontend"
            JS["JavaScript Bundle<br/>(Next.js App Router)"]
            DOM_RENDER["React DOM Renderer"]
        end
    end

    subgraph "Servidor — Next.js Runtime"
        NODE["Node.js Runtime<br/>(Server Components + API Routes)"]
        subgraph "Next.js 16"
            RSC["React Server Components"]
            API_RH["API Route Handlers"]
            SSR["Server-Side Rendering"]
        end
        subgraph "Dependencias"
            PRISMA_R["Prisma ORM<br/>(@prisma/client)"]
            CHEERIO["Cheerio<br/>(Parsing HTML ETL)"]
        end
    end

    subgraph "Persistencia"
        DB_FILE[("SQLite Database<br/>dev.db (archivo local)")]
        SCHEMA["Prisma Schema<br/>(schema.prisma)"]
        MIGRATIONS["Prisma Migrations<br/>(migrations/)"]
    end

    subgraph "Archivos Estaticos"
        UPLOAD["Directorio upload/<br/>(rubrica HTML de entrada)"]
        PUBLIC["public/<br/>(assets estaticos)"]
    end

    BROWSER -->|"HTTPS/HTTP"| NODE
    JS -->|"fetch()"| API_RH
    API_RH --> PRISMA_R
    PRISMA_R --> DB_FILE
    RSC --> PRISMA_R
    API_RH --> CHEERIO
    CHEERIO --> UPLOAD
    SCHEMA -.->|"Define"| DB_FILE
    MIGRATIONS -.->|"Aplican"| DB_FILE
    NODE -->|"Sirve"| PUBLIC

    style DB_FILE fill:#E5E0D8,stroke:#3D405B
    style NODE fill:#81B29A,stroke:#3D405B,color:#1A1A1A
    style BROWSER fill:#E07A5F,stroke:#3D405B,color:#fff
```

---

## 5. Vista de Escenarios (+1)

> **Descripcion**: Une todas las vistas mediante escenarios/casos de uso representativos. Muestra como el sistema responde ante las acciones principales del usuario.

### 5.1 Diagrama de Casos de Uso Principal

```mermaid
graph LR
    subgraph "Actores"
        EVAL["Evaluador"]
        ADMIN["Administrador<br/Académico"]
    end

    subgraph "Sistema EvalUA — Casos de Uso"
        UC1["UC-01: Inicializar sistema<br/>(Seed de datos)"]
        UC2["UC-02: Gestionar carreras<br/>(CRUD)"]
        UC3["UC-03: Gestionar cursos y secciones"]
        UC4["UC-04: Visualizar rúbricas<br/>con contexto"]
        UC5["UC-05: Versionar rúbrica"]
        UC6["UC-06: Crear evaluación<br/>de proyecto"]
        UC7["UC-07: Calcular resultado<br/>con reglas de negocio"]
        UC8["UC-08: Analizar rendimiento"]
    end

    EVAL --> UC1
    EVAL --> UC4
    EVAL --> UC6
    EVAL --> UC7
    ADMIN --> UC2
    ADMIN --> UC3
    ADMIN --> UC5
    ADMIN --> UC8

    style EVAL fill:#E07A5F,stroke:#3D405B,color:#fff
    style ADMIN fill:#3D405B,stroke:#3D405B,color:#fff
    style UC6 fill:#81B29A,stroke:#3D405B,color:#1A1A1A
    style UC7 fill:#81B29A,stroke:#3D405B,color:#1A1A1A
```

### 5.2 Escenario Integrador: Evaluacion Completa de un Proyecto

```mermaid
sequenceDiagram
    actor E as Evaluador
    participant F as Frontend
    participant API as API Routes
    participant SVC as RubricaApplicationService
    participant DOM as EvaluacionHistorica
    participant STR as EvaluacionEstandarStrategy
    participant REPO as PrismaEvaluacionRepository
    participant DB as SQLite

    Note over E,DB: --- PASO 1: Configurar contexto ---
    E->>F: Ingresa usuario, malla, año, semestre, carrera
    F->>F: Almacena en Zustand store

    Note over E,DB: --- PASO 2: Seleccionar rúbrica ---
    E->>F: Selecciona rúbrica activa
    F->>API: GET /api/rubricas/{id}
    API-->>F: Rubrica con items y descriptores

    Note over E,DB: --- PASO 3: Asignar puntajes (Mecánica Completa) ---
    loop Para cada item
        E->>F: Ve item con 7 tarjetas de descriptores (1-7)
        alt Click en tarjeta (entero 1-7)
            E->>F: handleSelectNota(itemId, nota)
            F->>F: Acumula nota + scoredItemIds.add(itemId)
            Note right of F: Auto-avance 350ms al siguiente
        else Ajuste con slider (decimal step=0.5)
            E->>F: Drag slider en panel derecho
            F->>F: Acumula nota decimal + scoredItemIds.add
        end
    end
    Note right of F: Nota estimada: Σ(nota × ponderación)<br/>Items no evaluados asumen 4.0

    Note over E,DB: --- PASO 4: Crear y calcular ---
    E->>F: Click "Crear y Calcular"
    F->>API: POST /api/evaluaciones {puntajes}
    API->>SVC: evaluarProyectoAlumno(dto)
    
    SVC->>DOM: EvaluacionHistorica.create(params)
    SVC->>DOM: registrarPuntaje() x N
    SVC->>STR: new EvaluacionEstandarStrategy()
    SVC->>DOM: calcularNotaFinal(strategy, items)
    DOM->>STR: calcular(puntajes, criterios)
    
    alt Gatekeeper activado
        STR-->>DOM: Nota(1.0), alerta GATEKEEPER
    else Cascada detectada
        STR-->>DOM: Nota(ponderada), alerta CASCADE
    else Normal
        STR-->>DOM: Nota(ponderada), alerta NORMAL
    end
    
    SVC->>REPO: save(evaluacion)
    REPO->>DB: INSERT evaluaciones_historicas + puntajes
    DB-->>REPO: OK
    REPO-->>SVC: Evaluacion persistida
    SVC-->>API: EvaluacionResultDTO
    API-->>F: { notaFinal, estado, reglaAplicada, alertas, desglose }

    Note over E,DB: --- PASO 5: Ver resultado ---
    F->>E: Muestra nota final, estado y alertas
```

---

## Resumen de Diagramas

| Vista | Diagrama | Descripcion |
|-------|----------|-------------|
| **Logica** | Componentes de alto nivel | Arquitectura en 4 capas con 13 entidades |
| **Logica** | Arquitectura de capas DDD | Flujo de dependencias entre 6 capas |
| **Proceso** | Flujo de inicializacion | Secuencia de seed con 9 tablas |
| **Proceso** | Flujo de carga de datos | Patron comun Service→Repository→DB |
| **Desarrollo** | Estructura de directorios | Arbol completo src/ con 40+ archivos |
| **Desarrollo** | Dependencias entre modulos | Grafo de dependencias inter-capa |
| **Fisica** | Diagrama de despliegue | Cliente/Servidor/Persistencia |
| **Escenarios** | Casos de uso principales | 8 casos de uso con 2 actores |
| **Escenarios** | Escenario integrador | Flujo completo de evaluacion end-to-end |

> **Nota**: Este documento de indice establece la vision general. Cada documento tecnico (01-06) tiene su propio directorio con diagramas 4+1 especificos para su dominio.
