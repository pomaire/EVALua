# Diagramas 4+1 — Controladores API (02-controladores-api.md)

Documento con los diagramas 4+1 para la capa de controladores y endpoints REST del sistema EvalUA. Cubre los Route Handlers de Next.js, flujos de request/response, y la integracion con servicios de aplicacion.

---

## 1. Vista Logica

> **Descripcion**: Componentes funcionales de la API, endpoints, DTOs y servicios de aplicacion.

### 1.1 Diagrama de Endpoints REST

```mermaid
graph TD
    subgraph "API REST — Next.js Route Handlers"
        SEED["POST /api/seed"]
        
        subgraph "Carreras [/api/carreras]"
            CARR_GET["GET /"]
            CARR_POST["POST /"]
            CARR_ID_GET["GET /[id]"]
            CARR_ID_PUT["PUT /[id]"]
            CARR_ID_DEL["DELETE /[id]"]
        end
        
        subgraph "Cursos [/api/cursos]"
            CURS_GET["GET /"]
            CURS_POST["POST /"]
            CURS_ID_GET["GET /[id]"]
        end
        
        subgraph "Secciones [/api/secciones]"
            SECC_GET["GET /"]
            SECC_POST["POST /"]
        end
        
        subgraph "Mallas [/api/mallas]"
            MALL_GET["GET /"]
        end
        
        subgraph "Rubricas [/api/rubricas]"
            RUBR_GET["GET /"]
            RUBR_POST["POST /"]
            RUBR_ID_GET["GET /[id]"]
            RUBR_ID_PUT["PUT /[id]"]
            RUBR_CLON["POST /[id]/clonar"]
        end
        
        subgraph "Evaluaciones [/api/evaluaciones]"
            EVAL_GET["GET /"]
            EVAL_POST["POST /"]
            EVAL_ID_GET["GET /[id]"]
            EVAL_CALC["POST /calcular"]
        end
        
        subgraph "Analytics [/api/analytics]"
            ANAL_GET["GET /?cursoId={id}"]
        end
    end

    subgraph "Servicios de Aplicacion"
        SVC_CARR["CarreraApplicationService"]
        SVC_CURS["CursoApplicationService"]
        SVC_EVAL["EvaluacionApplicationService"]
        SVC_RUBR["RubricaApplicationService"]
    end

    CARR_GET --> SVC_CARR
    CARR_POST --> SVC_CARR
    CARR_ID_GET --> SVC_CARR
    CARR_ID_PUT --> SVC_CARR
    CARR_ID_DEL --> SVC_CARR

    CURS_GET --> SVC_CURS
    CURS_POST --> SVC_CURS
    CURS_ID_GET --> SVC_CURS
    SECC_POST --> SVC_CURS

    RUBR_POST --> SVC_RUBR
    RUBR_ID_PUT --> SVC_RUBR
    RUBR_CLON --> SVC_RUBR
    EVAL_POST --> SVC_RUBR

    ANAL_GET --> SVC_EVAL
```

### 1.2 Diagrama de Componentes: API + Servicios + Repositorios

```mermaid
graph TB
    subgraph "Frontend"
        UI["React SPA<br/>api.ts (fetch wrapper)"]
    end

    subgraph "API Routes (Infraestructura)"
        direction LR
        RH["Route Handler<br/>src/app/api/*/route.ts"]
        VAL["Validacion de params<br/>parseInt, JSON.parse"]
        ERR["Manejo de errores<br/>400/404/409/500"]
    end

    subgraph "Servicios de Aplicacion"
        direction LR
        CAS["CarreraAppService"]
        CUS["CursoAppService"]
        EVS["EvaluacionAppService"]
        RUS["RubricaAppService"]
    end

    subgraph "Repositorios (Interfaces)"
        direction LR
        ICR["ICarreraRepository"]
        ICU["ICursoRepository"]
        IEV["IEvaluacionRepository"]
        IRU["IRubricaRepository"]
        ISE["ISeccionRepository"]
    end

    subgraph "Repositorios (Implementacion)"
        PCR["PrismaCarreraRepo"]
        PCU["PrismaCursoRepo"]
        PEV["PrismaEvaluacionRepo"]
        PRU["PrismaRubricaRepo"]
        PSE["PrismaSeccionRepo"]
    end

    subgraph "Persistencia"
        DB[("SQLite")]
    end

    UI -->|"HTTP/JSON"| RH
    RH --> VAL
    RH --> ERR
    RH --> CAS
    RH --> CUS
    RH --> EVS
    RH --> RUS

    CAS --> ICR
    CUS --> ICU
    CUS --> ISE
    EVS --> IEV
    EVS --> IRU
    RUS --> IRU
    RUS --> IEV

    ICR -->|"implements"| PCR
    ICU -->|"implements"| PCU
    IEV -->|"implements"| PEV
    IRU -->|"implements"| PRU
    ISE -->|"implements"| PSE

    PCR --> DB
    PCU --> DB
    PEV --> DB
    PRU --> DB
    PSE --> DB
```

---

## 2. Vista de Proceso

> **Descripcion**: Flujos de request/response, patrones de operacion y manejo de errores.

### 2.1 Patron de Operacion CRUD Completo

```mermaid
sequenceDiagram
    actor C as Cliente (Frontend)
    participant RH as Route Handler
    participant V as Validacion
    participant S as App Service
    participant R as Repository
    participant DB as SQLite

    C->>RH: Request HTTP (GET/POST/PUT/DELETE)
    
    alt GET
        RH->>S: listar() / obtener(id)
        S->>R: findAll() / findById()
        R->>DB: SELECT
        DB-->>R: registros
        R-->>S: Entidades[] / Entidad
        S-->>RH: DTO[] / DTO
        RH-->>C: 200 OK + JSON
        
    else POST
        RH->>V: Validar body
        alt Validacion falla
            V-->>RH: Error
            RH-->>C: 400 Bad Request
        else OK
            V-->>RH: DTO valido
            RH->>S: crear(dto)
            S->>R: save(entidad)
            R->>DB: INSERT
            DB-->>R: OK
            R-->>S: Entidad persistida
            S-->>RH: ResultDTO
            RH-->>C: 201 Created + JSON
        end
        
    else PUT
        RH->>S: actualizar(id, dto)
        S->>R: findById(id)
        alt No encontrado
            R-->>S: null
            S-->>RH: Error
            RH-->>C: 404 Not Found
        else Encontrado
            R-->>S: Entidad
            S->>R: update(entidad)
            R->>DB: UPDATE
            DB-->>R: OK
            R-->>S: Entidad actualizada
            S-->>RH: ResultDTO
            RH-->>C: 200 OK + JSON
        end
        
    else DELETE
        RH->>S: eliminar(id)
        S->>R: findById(id)
        alt No encontrado
            R-->>S: null
            RH-->>C: 404 Not Found
        else Encontrado
            S->>R: delete(id)
            R->>DB: DELETE
            DB-->>R: OK
            RH-->>C: 200 OK
        end
    end
```

### 2.2 Flujo Dual: Modo DDD vs Modo Prisma Directo

```mermaid
sequenceDiagram
    participant C as Cliente
    participant RH as Route Handler
    participant DDD as "Modo DDD"
    participant PRM as "Modo Prisma"
    participant DB as SQLite

    Note over C,DB: Ejemplo: POST /api/evaluaciones
    
    C->>RH: POST { datos + puntajes }
    RH->>RH: ¿Body tiene puntajes?

    alt Modo DDD (con puntajes)
        RH->>DDD: RubricaAppService.<br/>evaluarProyectoAlumno(dto)
        DDD->>DDD: Carga rúbrica
        DDD->>DDD: Crea EvaluacionHistorica
        DDD->>DDD: Registra puntajes
        DDD->>DDD: EvaluacionEstandarStrategy.<br/>calcular()
        DDD->>DDD: Determina estado (APROBADO/RECHAZADO)
        DDD->>DB: Persiste evaluacion + puntajes
        DB-->>DDD: OK
        DDD-->>RH: EvaluacionResultDTO
    else Modo Prisma (sin puntajes)
        RH->>PRM: prisma.evaluacion.create()
        PRM->>DB: INSERT (sin puntajes)
        DB-->>PRM: OK
        PRM-->>RH: Registro plano
    end

    Note over RH,DB: Re-fetch Prisma para relaciones ricas
    RH->>PRM: prisma.findUnique({ include: {...} })
    PRM->>DB: SELECT con joins
    DB-->>PRM: Registro completo
    PRM-->>RH: JSON enriquecido

    RH-->>C: 201 Created + JSON completo
```

### 2.3 Manejo de Errores Global

```mermaid
flowchart TD
    REQ["Request HTTP"] --> TRY["try/catch"]
    TRY --> OP["Operacion"]
    
    OP -->|"Campos faltantes"| E400["400 Bad Request<br/>'{campos} son requeridos'"]
    OP -->|"No encontrado"| E404["404 Not Found<br/>'{Entidad} no encontrada'"]
    OP -->|"Duplicado"| E409["409 Conflict<br/>'Ya existe con código X'"]
    OP -->|"Error DB"| E500_DB["500 Internal Error<br/>'Error al {operar} {entidad}'"]
    OP -->|"Error inesperado"| E500_GEN["500 Internal Error"]
    
    E400 --> RESP["Response JSON<br/>{ error: mensaje }"]
    E404 --> RESP
    E409 --> RESP
    E500_DB --> RESP
    E500_GEN --> RESP
    
    OP -->|"Exito"| OK["200/201 + JSON"]

    style E400 fill:#F2CC8F,stroke:#3D405B
    style E404 fill:#F2CC8F,stroke:#3D405B
    style E409 fill:#F2CC8F,stroke:#3D405B
    style E500_DB fill:#E07A5F,stroke:#3D405B,color:#fff
    style E500_GEN fill:#E07A5F,stroke:#3D405B,color:#fff
    style OK fill:#81B29A,stroke:#3D405B
```

---

## 3. Vista de Desarrollo (Implementacion)

> **Descripcion**: Estructura de archivos de la API, patrones de implementacion y convenciones.

### 3.1 Estructura de Route Handlers

```mermaid
graph TD
    subgraph "src/app/api/"
        API_ROOT["api/"]
        
        SEED_DIR["seed/route.ts"]
        CARR_DIR["carreras/"]
        CURS_DIR["cursos/"]
        SECC_DIR["secciones/"]
        MALL_DIR["mallas/"]
        RUBR_DIR["rubricas/"]
        EVAL_DIR["evaluaciones/"]
        ANAL_DIR["analytics/route.ts"]
    end

    subgraph "Carreras"
        CARR_R["route.ts<br/>GET list, POST create"]
        CARR_ID["[id]/route.ts<br/>GET, PUT, DELETE"]
    end

    subgraph "Cursos"
        CURS_R["route.ts<br/>GET list, POST create"]
        CURS_ID["[id]/route.ts<br/>GET"]
    end

    subgraph "Rubricas"
        RUBR_R["route.ts<br/>GET list, POST create"]
        RUBR_ID["[id]/route.ts<br/>GET, PUT"]
        RUBR_CL["[id]/clonar/route.ts<br/>POST"]
    end

    subgraph "Evaluaciones"
        EVAL_R["route.ts<br/>GET list, POST create"]
        EVAL_ID["[id]/route.ts<br/>GET"]
        EVAL_CL["calcular/route.ts<br/>POST"]
    end

    API_ROOT --> SEED_DIR
    API_ROOT --> CARR_DIR
    API_ROOT --> CURS_DIR
    API_ROOT --> SECC_DIR
    API_ROOT --> MALL_DIR
    API_ROOT --> RUBR_DIR
    API_ROOT --> EVAL_DIR
    API_ROOT --> ANAL_DIR

    CARR_DIR --> CARR_R
    CARR_DIR --> CARR_ID
    CURS_DIR --> CURS_R
    CURS_DIR --> CURS_ID
    RUBR_DIR --> RUBR_R
    RUBR_DIR --> RUBR_ID
    RUBR_DIR --> RUBR_CL
    EVAL_DIR --> EVAL_R
    EVAL_DIR --> EVAL_ID
    EVAL_DIR --> EVAL_CL

    style SEED_DIR fill:#81B29A,stroke:#3D405B
    style ANAL_DIR fill:#81B29A,stroke:#3D405B
```

### 3.2 Patron de Implementacion de un Route Handler

```mermaid
graph TD
    subgraph "Template Route Handler"
        IMP["import { NextRequest } from 'next/server'<br/>import { ServicioApp } from '@/application'"]
        
        GET["export async function GET(request)<br/>→ Extrae query params<br/>→ Llama a servicio.listar()<br/>→ Retorna 200 + JSON"]
        
        POST["export async function POST(request)<br/>→ await request.json()<br/>→ Valida body<br/>→ Llama a servicio.crear(dto)<br/>→ Retorna 201 + JSON"]
        
        PUT["export async function PUT(request, { params })<br/>→ Extrae id de params<br/>→ await request.json()<br/>→ Llama a servicio.actualizar(id, dto)<br/>→ Retorna 200 + JSON"]
        
        DEL["export async function DELETE(request, { params })<br/>→ Extrae id de params<br/>→ Llama a servicio.eliminar(id)<br/>→ Retorna 200"]
        
        ERR["Bloque try/catch global<br/>→ 400: validacion<br/>→ 404: not found<br/>→ 409: conflict<br/>→ 500: internal"]
    end

    IMP --> GET
    IMP --> POST
    IMP --> PUT
    IMP --> DEL
    GET --> ERR
    POST --> ERR
    PUT --> ERR
    DEL --> ERR
```

---

## 4. Vista Fisica (Despliegue)

> **Descripcion**: Entorno de ejecucion de los Route Handlers, runtime de Next.js.

### 4.1 Runtime de Next.js App Router

```mermaid
graph TB
    subgraph "Cliente"
        BROWSER["Navegador"]
        JS["Bundle JS<br/>(React + fetch)"]
    end

    subgraph "Servidor Next.js"
        subgraph "App Router Runtime"
            RSC["Server Components<br/>(Server-Side)"]
            RH["Route Handlers<br/>(API Routes)"]
            MW["Middleware<br/>(opcional)"]
        end
        
        subgraph "Node.js Process"
            V8["V8 Engine"]
            LIBUV["libuv<br/>(Event Loop)"]
            FS["File System Access"]
        end
    end

    subgraph "Base de Datos"
        PRISMA["Prisma Client<br/>(Query Engine)"]
        DB[("SQLite<br/>file:./dev.db")]
    end

    BROWSER -->|"HTTP Request<br/>GET/POST/PUT/DELETE"| MW
    MW --> RH
    JS -->|"fetch() API"| RH
    RH -->|"Business Logic"| V8
    V8 --> LIBUV
    LIBUV --> FS
    V8 -->|"Prisma Queries"| PRISMA
    PRISMA -->|"SQL"| DB
    FS -->|"Lee archivo"| DB

    style RH fill:#E07A5F,stroke:#3D405B,color:#fff
    style V8 fill:#3D405B,stroke:#3D405B,color:#fff
```

---

## 5. Vista de Escenarios (+1)

> **Descripcion**: Escenarios representativos que recorren toda la API.

### 5.1 Caso de Uso: Evaluacion Completa End-to-End

```mermaid
sequenceDiagram
    actor E as Evaluador
    participant UI as Frontend
    participant A1 as /api/evaluaciones
    participant S1 as RubricaAppService
    participant A2 as /api/evaluaciones/calcular
    participant S2 as EvaluacionAppService
    participant DB as SQLite

    Note over E,DB: PASO 1: Crear evaluacion con puntajes
    E->>UI: Completa wizard (4 pasos)
    UI->>A1: POST { usuario, malla, anio, semestre,<br/>rubrica, carrera, puntajes[] }
    A1->>S1: evaluarProyectoAlumno(dto)
    S1->>S1: Crea entidad + registra puntajes
    S1->>S1: Strategy calcularNotaFinal()
    S1->>DB: INSERT evaluacion + puntajes
    DB-->>S1: OK
    S1-->>A1: EvaluacionResultDTO
    A1-->>UI: 201 + JSON
    UI->>E: Muestra resultado

    Note over E,DB: PASO 2: Recalcular posteriormente
    E->>UI: Click "Calcular" en evaluacion existente
    UI->>A2: POST /calcular { evaluacionId }
    A2->>S2: (Orquesta recalculo)
    S2->>DB: UPDATE evaluacion SET notaFinal, estado, metadata
    DB-->>S2: OK
    S2-->>A2: CalcularResult
    A2-->>UI: 200 + JSON
    UI->>E: Muestra nota actualizada

    Note over E,DB: PASO 3: Analizar rendimiento
    E->>UI: Ver analytics de curso
    UI->>A3: GET /api/analytics?cursoId=X
    A3->>S2: analizarRendimiento(cursoId)
    S2->>DB: SELECT evaluaciones del curso
    DB-->>S2: registros
    S2->>S2: AnalizadorRendimiento.<br/>analizarEvaluaciones()
    S2-->>A3: ResultadoAnalisis
    A3-->>UI: 200 + JSON
    UI->>E: Muestra promedios, tasas, items criticos
```

### 5.2 Caso de Uso: Gestion de Rúbricas y Versionado

```mermaid
sequenceDiagram
    actor A as Administrador
    participant UI as Frontend
    participant API as API Routes
    participant SVC as RubricaAppService
    participant DB as SQLite

    Note over A,DB: Fase 1: Crear rúbrica
    A->>UI: Define items con ponderaciones y descriptores
    UI->>API: POST /api/rubricas { cursoId, titulo, items[] }
    API->>SVC: crearRubrica(dto)
    SVC->>SVC: valida suma ponderaciones = 1.0
    SVC->>DB: INSERT rubrica + items + descriptores
    DB-->>SVC: OK
    SVC-->>API: RubricaResultDTO
    API-->>UI: 201
    UI->>A: Rúbrica creada

    Note over A,DB: Fase 2: Versionar por cambio curricular
    A->>UI: Modifica rúbrica activa
    UI->>API: PUT /api/rubricas/{id} { items[], motivo }
    API->>SVC: actualizarRubricaPorCambioCurricular(cursoId, dto)
    SVC->>SVC: Busca rúbrica activa
    SVC->>SVC: clonarParaNuevaVersion()
    SVC->>SVC: desactivar() original
    SVC->>DB: UPDATE original + INSERT nueva
    DB-->>SVC: OK
    SVC->>SVC: RubricaModificadaEvent
    SVC-->>API: RubricaResultDTO (nueva)
    API-->>UI: 200
    UI->>A: Nueva version activa, anterior cerrada

    Note over A,DB: Fase 3: Clonar explicitamente
    A->>UI: Click "Clonar rúbrica"
    UI->>API: POST /api/rubricas/{id}/clonar
    API->>SVC: clonar
    SVC->>DB: INSERT nueva version
    DB-->>SVC: OK
    SVC-->>API: RubricaResultDTO
    API-->>UI: 201
    UI->>A: Clon creado
```

### 5.3 Matriz de Endpoints por Operacion

```mermaid
graph LR
    subgraph "Entidades"
        E_CARR["Carrera"]
        E_CURS["Curso"]
        E_SECC["Seccion"]
        E_RUBR["Rúbrica"]
        E_EVAL["Evaluacion"]
    end

    subgraph "Operaciones HTTP"
        O_GET["GET<br/>(listar/ver)"]
        O_POST["POST<br/>(crear)"]
        O_PUT["PUT<br/>(actualizar)"]
        O_DEL["DELETE<br/>(eliminar)"]
        O_ACT["Accion<br/>(clonar/calcular)"]
    end

    E_CARR -->|"/api/carreras"| O_GET
    E_CARR -->|"/api/carreras"| O_POST
    E_CARR -->|"/api/carreras/[id]"| O_PUT
    E_CARR -->|"/api/carreras/[id]"| O_DEL

    E_CURS -->|"/api/cursos"| O_GET
    E_CURS -->|"/api/cursos"| O_POST

    E_SECC -->|"/api/secciones"| O_GET
    E_SECC -->|"/api/secciones"| O_POST

    E_RUBR -->|"/api/rubricas"| O_GET
    E_RUBR -->|"/api/rubricas"| O_POST
    E_RUBR -->|"/api/rubricas/[id]"| O_PUT
    E_RUBR -->|"/api/rubricas/[id]/clonar"| O_ACT

    E_EVAL -->|"/api/evaluaciones"| O_GET
    E_EVAL -->|"/api/evaluaciones"| O_POST
    E_EVAL -->|"/api/evaluaciones/calcular"| O_ACT
```

---

## Resumen de Diagramas

| Vista | Diagrama | Descripcion |
|-------|----------|-------------|
| **Logica** | Endpoints REST | 22 endpoints organizados por recurso |
| **Logica** | Componentes API→Servicios→Repos | 4 capas con flujo de datos |
| **Proceso** | Patron CRUD completo | GET/POST/PUT/DELETE con validacion |
| **Proceso** | Flujo dual DDD/Prisma | 2 modos de operacion para evaluaciones |
| **Proceso** | Manejo de errores | 5 codigos de error estandarizados |
| **Desarrollo** | Estructura Route Handlers | 15 archivos route.ts organizados |
| **Desarrollo** | Template de implementacion | Patron comun para cada handler |
| **Fisica** | Runtime Next.js App Router | Server Components + Route Handlers |
| **Escenarios** | Evaluacion end-to-end | 3 pasos: crear → calcular → analizar |
| **Escenarios** | Gestion de rúbricas | Crear → versionar → clonar |
| **Escenarios** | Matriz endpoints | CRUD por entidad con rutas |
