# Diagramas 4+1 — Base de Datos (01-base-de-datos.md)

Documento que contiene los diagramas 4+1 para la capa de persistencia del sistema EvalUA. Cubre el esquema Prisma, relaciones entre entidades, flujos de transaccion y la infraestructura de almacenamiento.

---

## 1. Vista Logica

> **Descripcion**: Modelo entidad-relacion, agregados de dominio y value objects persistidos.

### 1.1 Diagrama Entidad-Relacion Completo

```mermaid
erDiagram
    Carrera {
        String id PK
        String codigo UK
        String nombre
        String descripcion
        String perfilEgreso
        DateTime createdAt
        DateTime updatedAt
    }
    MallaCurricular {
        String id PK
        String carreraId FK
        String anioVersion
        Boolean esVigente
        DateTime createdAt
        DateTime updatedAt
    }
    ProgramaAsignatura {
        String id PK
        String mallaId FK
        String codigo
        String nombre
        DateTime createdAt
        DateTime updatedAt
    }
    Curso {
        String id PK
        String programaAsignaturaId FK,UK
        String codigoCurso
        String nombre
        DateTime createdAt
        DateTime updatedAt
    }
    SeccionCurso {
        String id PK
        String cursoId FK
        String periodoAcademico
        String paralelo
        DateTime createdAt
        DateTime updatedAt
    }
    RubricaVersionada {
        String id PK
        String cursoId FK
        String titulo
        Int version
        DateTime fechaInicioValidez
        DateTime fechaFinValidez "nullable"
        Boolean esActiva
        String metadata "nullable"
        DateTime createdAt
        DateTime updatedAt
    }
    ItemCriterio {
        String id PK
        String rubricaId FK
        String nombre
        Float ponderacion
        String tipo
        Boolean esExcluyente
        String descripcion "nullable"
        Int minPalabras "nullable"
        Int maxPalabras "nullable"
        Int orden
        DateTime createdAt
        DateTime updatedAt
    }
    DescriptorDesempeno {
        String id PK
        String itemId FK
        Int notaNivel
        String etiqueta
        String contextoCarrera
        Int contextoEstudiantes
        String bulletPoints
        DateTime createdAt
        DateTime updatedAt
    }
    EvaluacionHistorica {
        String id PK
        String usuario
        String mallaId FK
        Int anio
        Int semestre
        String seccionId FK "nullable"
        String rubricaId FK
        String carreraId FK
        DateTime fechaRegistro
        Int cantidadEstudiantes
        String nombreProyecto "nullable"
        String nombreEstudiante1 "nullable"
        String nombreEstudiante2 "nullable"
        String estado
        Float notaFinal "nullable"
        String observaciones "nullable"
        String metadata "nullable"
        DateTime createdAt
        DateTime updatedAt
    }
    PuntajeItem {
        String id PK
        String evaluacionId FK
        String itemId FK
        Float notaAsignada
        String observaciones "nullable"
        DateTime createdAt
        DateTime updatedAt
    }

    Carrera ||--o{ MallaCurricular : contiene
    Carrera ||--o{ EvaluacionHistorica : evaluada_en
    MallaCurricular ||--o{ ProgramaAsignatura : incluye
    MallaCurricular ||--o{ EvaluacionHistorica : evalua_con
    ProgramaAsignatura ||--|| Curso : asocia
    Curso ||--o{ SeccionCurso : tiene
    Curso ||--o{ RubricaVersionada : define
    SeccionCurso ||--o{ EvaluacionHistorica : agrupa
    RubricaVersionada ||--o{ ItemCriterio : compuesta_de
    RubricaVersionada ||--o{ EvaluacionHistorica : utiliza
    ItemCriterio ||--o{ DescriptorDesempeno : describe_con
    ItemCriterio ||--o{ PuntajeItem : calificado_en
    EvaluacionHistorica ||--o{ PuntajeItem : contiene
```

### 1.2 Agregados de Dominio y Entidades Independientes

```mermaid
graph TB
    subgraph "Agregado: Rúbrica [RA]"
        RUBR["RubricaVersionada<br/>(Aggregate Root)"]
        RUBR -->|"1..*"| ITEM["ItemCriterio"]
        ITEM -->|"1..*"| DESC["DescriptorDesempeno"]
        RUBR -.->|"valida"| VAL["Suma ponderaciones = 1.0"]
    end

    subgraph "Agregado: Evaluación [EA]"
        EVAL["EvaluacionHistorica<br/>(Aggregate Root)"]
        EVAL -->|"1..*"| PUNT["PuntajeItem"]
        PUNT -->|"usa VO"| NOTA["Nota (Value Object)"]
        EVAL -.->|"calcula"| CALC["calcularNotaFinal()"]
    end

    subgraph "Entidades Independientes"
        CAR["Carrera"]
        MALL["MallaCurricular"]
        PROG["ProgramaAsignatura"]
        CURS["Curso"]
        SECC["SeccionCurso"]
    end

    subgraph "Relaciones entre Agregados"
        RUBR -.->|"pertenece a"| CURS
        EVAL -.->|"evalúa con"| RUBR
        EVAL -.->|"asociada a"| CAR
        EVAL -.->|"agrupada en"| SECC
        EVAL -.->|"usa malla"| MALL
        CURS -.->|"tiene"| SECC
        MALL -.->|"contiene"| PROG
        PROG -.->|"1:1"| CURS
    end
```

### 1.3 Value Objects y Enums

```mermaid
classDiagram
    class Nota {
        -_valor: number
        +create(valor) Nota
        +esAprobatoria() boolean
        +equals(other) boolean
        +valor number
    }
    
    class CodigoCarrera {
        <<enumeration>>
        ICI
        IEI
        ANONIMO
    }
    
    class EstadoEvaluacion {
        <<enumeration>>
        EN_PROGRESO
        APROBADO
        RECHAZADO
    }
    
    class TipoItem {
        <<enumeration>>
        ESTRUCTURAL
        COMPLEMENTARIO
    }
    
    class EvaluacionAlert {
        <<type>>
        +tipo: GATEKEEPER | CASCADE | NORMAL
        +mensaje: string
        +itemId: string
    }
    
    Nota --> EvaluacionHistorica : value object
    EvaluacionAlert --> EvaluacionEstandarStrategy : genera
```

---

## 2. Vista de Proceso

> **Descripcion**: Flujos de transaccion, operaciones CRUD, y patrones de persistencia.

### 2.1 Flujo de Transaccion: Crear Rúbrica con Items y Descriptores

```mermaid
sequenceDiagram
    participant API as POST /api/rubricas
    participant SVC as RubricaApplicationService
    participant DOM as RubricaVersionada
    participant ITEM as ItemCriterio
    participant DESC as DescriptorDesempeno
    participant REPO as PrismaRubricaRepository
    participant DB as Prisma/SQLite

    API->>SVC: crearRubrica(dto)
    
    SVC->>DOM: RubricaVersionada.create(params)
    DOM-->>SVC: rubrica (root)
    
    loop Para cada itemDto
        SVC->>ITEM: ItemCriterio.create(itemDto)
        ITEM-->>SVC: item
        
        opt Si tiene descriptores
            loop Para cada descriptorDto
                SVC->>DESC: DescriptorDesempeno.create(descDto)
                DESC-->>SVC: descriptor
                SVC->>ITEM: item.agregarDescriptor(desc)
            end
        end
        
        SVC->>DOM: rubrica.agregarItem(item)
    end
    
    DOM->>DOM: validarPonderaciones()
    Note over DOM: Suma ponderaciones = 1.0
    
    SVC->>REPO: save(rubrica)
    REPO->>DB: rubricaVersionada.create()
    REPO->>DB: itemCriterio.create() x N
    REPO->>DB: descriptorDesempeno.create() x M
    DB-->>REPO: OK
    REPO-->>SVC: Rubrica persistida
    SVC-->>API: RubricaResultDTO
```

### 2.2 Flujo de Transaccion: Evaluar Proyecto (Cascada Completa)

```mermaid
sequenceDiagram
    participant API as POST /api/evaluaciones
    participant SVC as RubricaApplicationService
    participant EV as EvaluacionHistorica
    participant NS as Nota
    participant ST as EvaluacionEstandarStrategy
    participant REPO as PrismaEvaluacionRepository
    participant DB as SQLite

    API->>SVC: evaluarProyectoAlumno(dto)
    SVC->>EV: EvaluacionHistorica.create(params)
    Note over EV: Estado = EN_PROGRESO

    loop Para cada puntaje
        SVC->>NS: Nota.create(notaDto.nota)
        NS-->>SVC: Nota validada
        SVC->>EV: registrarPuntaje(itemId, nota, obs)
    end

    SVC->>ST: new EvaluacionEstandarStrategy()
    SVC->>EV: calcularNotaFinal(strategy, criterios)
    EV->>ST: calcular(puntajes, criterios)

    rect rgb(255,200,200)
        Note over ST: Fase 1: GATEKEEPER
        ST->>ST: ¿Item excluyente con nota &lt; 4.0?
        alt Gatekeeper activo
            ST-->>EV: Nota(1.0) + alerta
            Note over EV: Estado = RECHAZADO
        end
    end

    rect rgb(255,240,200)
        Note over ST: Fase 2: CASCADE
        ST->>ST: ¿Item[2] &lt; 4.0 AND items[3,4,5] ≥ 5.5?
        alt Cascada detectada
            ST->>ST: Registra alerta CASCADE
        end
    end

    rect rgb(200,255,200)
        Note over ST: Fase 3: PONDERACION NORMAL
        ST->>ST: sumaPonderada = Σ(nota × ponderacion)
        ST->>ST: clamp(1.0, 7.0)
        ST-->>EV: Nota(resultado)
        Note over EV: Estado = APROBADO/RECHAZADO
    end

    SVC->>SVC: strategy.getAlerts()
    SVC->>EV: establecerMetadata({alerts})
    SVC->>REPO: save(evaluacion)
    REPO->>DB: INSERT evaluacion + puntajes (cascade)
    DB-->>REPO: OK
    REPO-->>SVC: Evaluacion persistida
    SVC-->>API: EvaluacionResultDTO
```

### 2.3 Patron de Persistencia: Re-fetch con Prisma

```mermaid
sequenceDiagram
    participant API as Route Handler
    participant SVC as Application Service
    participant REPO as Domain Repository
    participant P_DB as Prisma Directo
    participant DB as SQLite

    Note over API,DB: Patron usado en endpoints DDD

    API->>SVC: Operacion DDD (crear/actualizar)
    SVC->>REPO: save/update entidad
    REPO->>DB: INSERT/UPDATE
    DB-->>REPO: OK
    REPO-->>SVC: Entidad dominio
    SVC-->>API: ResultDTO (plano)

    Note over API,DB: Re-fetch para relaciones ricas

    API->>P_DB: prisma.findUnique({ include: {...} })
    P_DB->>DB: SELECT con JOINs
    DB-->>P_DB: Registro completo con relaciones
    P_DB-->>API: JSON con datos enriquecidos

    Note over API: Response incluye datos que<br/>los repos de dominio no retornan
```

---

## 3. Vista de Desarrollo (Implementacion)

> **Descripcion**: Estructura del esquema Prisma, migraciones, repositorios y transformaciones.

### 3.1 Esquema Prisma — Modelos y Relaciones

```mermaid
graph TD
    subgraph "schema.prisma"
        MODEL_CARR["model Carrera"]
        MODEL_MALL["model MallaCurricular"]
        MODEL_PROG["model ProgramaAsignatura"]
        MODEL_CURS["model Curso"]
        MODEL_SECC["model SeccionCurso"]
        MODEL_RUBR["model RubricaVersionada"]
        MODEL_ITEM["model ItemCriterio"]
        MODEL_DESC["model DescriptorDesempeno"]
        MODEL_EVAL["model EvaluacionHistorica"]
        MODEL_PUNT["model PuntajeItem"]
    end

    subgraph "Relaciones Prisma"
        MODEL_CARR -->|"mallas"| MODEL_MALL
        MODEL_MALL -->|"programas"| MODEL_PROG
        MODEL_PROG -->|"curso?"| MODEL_CURS
        MODEL_CURS -->|"secciones"| MODEL_SECC
        MODEL_CURS -->|"rubricas"| MODEL_RUBR
        MODEL_RUBR -->|"items"| MODEL_ITEM
        MODEL_ITEM -->|"descriptores"| MODEL_DESC
        MODEL_EVAL -->|"puntajes"| MODEL_PUNT
        MODEL_EVAL -->|"rubrica"| MODEL_RUBR
        MODEL_EVAL -->|"carrera"| MODEL_CARR
        MODEL_EVAL -->|"malla"| MODEL_MALL
        MODEL_EVAL -->|"seccion?"| MODEL_SECC
    end

    subgraph "Decoradores de Relacion"
        R1["@@index([codigo])"]
        R2["@@unique([usuario, mallaId, anio, semestre])"]
        R3["@@map('tabla_snake_case')"]
        R4["@relation(fields:[fk], references:[id])"]
    end

    MODEL_CARR --> R1
    MODEL_EVAL --> R2
```

### 3.2 Arquitectura de Repositorios

```mermaid
graph TD
    subgraph "Interfaces (Capa Aplicacion)"
        I_CARR["ICarreraRepository"]
        I_CURS["ICursoRepository"]
        I_EVAL["IEvaluacionRepository"]
        I_RUBR["IRubricaRepository"]
        I_SECC["ISeccionRepository"]
    end

    subgraph "Implementaciones (Capa Infraestructura)"
        P_CARR["PrismaCarreraRepository"]
        P_CURS["PrismaCursoRepository"]
        P_EVAL["PrismaEvaluacionRepository"]
        P_RUBR["PrismaRubricaRepository"]
        P_SECC["PrismaSeccionRepository"]
    end

    subgraph "Operaciones CRUD"
        OP1["findById()"]
        OP2["findAll()"]
        OP3["save()"]
        OP4["update()"]
        OP5["delete()"]
    end

    subgraph "Transformaciones"
        T1["toDomain(): Prisma → Entidad"]
        T2["toPrisma(): Entidad → Prisma"]
    end

    I_CARR -->|"implements"| P_CARR
    I_CURS -->|"implements"| P_CURS
    I_EVAL -->|"implements"| P_EVAL
    I_RUBR -->|"implements"| P_RUBR
    I_SECC -->|"implements"| P_SECC

    P_CARR --> OP1
    P_CARR --> T1
    P_CARR --> T2
    P_EVAL --> T1
    P_EVAL --> T2
```

---

## 4. Vista Fisica (Despliegue)

> **Descripcion**: Infraestructura de almacenamiento, configuracion de Prisma y entorno de ejecucion.

### 4.1 Arquitectura de Persistencia SQLite

```mermaid
graph TB
    subgraph "Aplicacion Next.js"
        PRISMA_CLIENT["@prisma/client<br/>(Query Engine)"]
        
        subgraph "Query Engine"
            QE_SQLITE["SQLite Connector"]
            QE_QBUILD["Query Builder"]
            QE_MIGR["Migration Engine"]
        end
    end

    subgraph "Sistema de Archivos"
        DB_FILE["dev.db<br/>(Base de datos SQLite)"]
        SCHEMA["prisma/schema.prisma"]
        MIG_DIR["prisma/migrations/<br/>(Historial de cambios)"]
        ENV[".env<br/>DATABASE_URL=file:./dev.db"]
    end

    subgraph "Datos Almacenados"
        TBL_CARR["carreras"]
        TBL_MALL["mallas_curriculares"]
        TBL_PROG["programas_asignatura"]
        TBL_CURS["cursos"]
        TBL_SECC["secciones_cursos"]
        TBL_RUBR["rubricas_versionadas"]
        TBL_ITEM["items_criterio"]
        TBL_DESC["descriptores_desempeno"]
        TBL_EVAL["evaluaciones_historicas"]
        TBL_PUNT["puntajes_items"]
    end

    PRISMA_CLIENT --> QE_SQLITE
    QE_SQLITE --> DB_FILE
    QE_MIGR --> DB_FILE
    SCHEMA --> QE_QBUILD
    MIG_DIR --> QE_MIGR
    ENV --> QE_SQLITE
    DB_FILE --> TBL_CARR
    DB_FILE --> TBL_MALL
    DB_FILE --> TBL_PROG
    DB_FILE --> TBL_CURS
    DB_FILE --> TBL_SECC
    DB_FILE --> TBL_RUBR
    DB_FILE --> TBL_ITEM
    DB_FILE --> TBL_DESC
    DB_FILE --> TBL_EVAL
    DB_FILE --> TBL_PUNT

    style DB_FILE fill:#E5E0D8,stroke:#3D405B
    style SCHEMA fill:#81B29A,stroke:#3D405B
```

### 4.2 Mapeo Entidad-Dominio a Esquema Prisma

```mermaid
graph LR
    subgraph "Entidad de Dominio"
        EVAL_DOM["EvaluacionHistorica"]
        EVAL_FIELDS["- usuario: string<br/>- mallaId: string<br/>- notaFinal: Nota \| null<br/>- metadata: Record<br/>- estado: EstadoEvaluacion"]
    end

    subgraph "Transformaciones"
        TO_P["→ Prisma"]
        TO_D["→ Dominio"]
    end

    subgraph "Registro Prisma"
        EVAL_PRIS["evaluaciones_historicas"]
        EVAL_P_FIELDS["- usuario: String<br/>- mallaId: String (FK)<br/>- notaFinal: Float?<br/>- metadata: String?<br/>- estado: String"]
    end

    EVAL_DOM -->|"JSON.stringify()<br/>notaFinal?.valor<br/>toString()"| TO_P
    TO_P --> EVAL_PRIS
    EVAL_PRIS -->|"JSON.parse()<br/>Nota.create()<br/>as EstadoEvaluacion"| TO_D
    TO_D --> EVAL_DOM

    style EVAL_DOM fill:#F2CC8F,stroke:#3D405B
    style EVAL_PRIS fill:#E5E0D8,stroke:#3D405B
```

---

## 5. Vista de Escenarios (+1)

> **Descripcion**: Escenarios de uso que integran todas las vistas, mostrando operaciones tipicas sobre la base de datos.

### 5.1 Caso de Uso: Seed Completo de la Base de Datos

```mermaid
flowchart TB
    START(["Inicio"]) --> OPEN["Abrir archivo HTML de rúbrica"]
    OPEN --> PARSE["parseRubricaHtml()<br/>Extraer items y descriptores"]
    PARSE --> TX1["Transaccion 1:<br/>Carreras + Mallas"]
    TX1 --> TX2["Transaccion 2:<br/>Programas + Cursos + Secciones"]
    TX2 --> TX3["Transaccion 3:<br/>Rúbrica + Items + Descriptores"]
    TX3 --> TX4["Transaccion 4:<br/>Evaluaciones + Puntajes"]
    TX4 --> COMMIT["Confirmar todas las transacciones"]
    COMMIT --> ENDD(["Fin — 9 tablas pobladas"])

    style START fill:#81B29A,stroke:#3D405B
    style ENDD fill:#81B29A,stroke:#3D405B
    style TX1 fill:#F2CC8F,stroke:#3D405B
    style TX2 fill:#F2CC8F,stroke:#3D405B
    style TX3 fill:#F2CC8F,stroke:#3D405B
    style TX4 fill:#F2CC8F,stroke:#3D405B
```

### 5.2 Caso de Uso: Versionado de Rúbrica

```mermaid
flowchart LR
    A(["Rúbrica v1 activa"]) -->|"PUT /api/rubricas/id"| B["Cargar rúbrica actual"]
    B --> C["clonarParaNuevaVersion()<br/>→ nueva rúbrica v2"]
    C --> D["desactivar() rúbrica v1<br/>esActiva=false"]
    D --> E["Guardar v2 (activa)"]
    E --> F["Publicar RubricaModificadaEvent"]
    F --> G(["Rúbrica v1: inactiva<br/>Rúbrica v2: activa"])

    style A fill:#E5E0D8,stroke:#3D405B
    style G fill:#81B29A,stroke:#3D405B
    style D fill:#E07A5F,stroke:#3D405B,color:#fff
```

### 5.3 Diagrama de Estados: EvaluacionHistorica

```mermaid
stateDiagram-v2
    [*] --> EN_PROGRESO: create()
    EN_PROGRESO --> APROBADO: calcularNotaFinal()<br/>nota ≥ 4.0, sin Gatekeeper
    EN_PROGRESO --> RECHAZADO: calcularNotaFinal()<br/>nota &lt; 4.0 o Gatekeeper
    APROBADO --> [*]
    RECHAZADO --> [*]

    note right of EN_PROGRESO
        Estado inicial al crear
        la evaluación. Los puntajes
        se registran progresivamente.
    end note

    note right of APROBADO
        Nota final calculada,
        resultado ≥ 4.0 sin
        items excluyentes reprobados
    end note

    note right of RECHAZADO
        Gatekeeper activado o
        nota final &lt; 4.0
    end note
```

---

## Resumen de Diagramas

| Vista | Diagrama | Descripcion |
|-------|----------|-------------|
| **Logica** | Entidad-Relacion completo | 10 tablas con relaciones y cardinalidades |
| **Logica** | Agregados de dominio | 2 agregados (Rúbrica, Evaluacion) + 5 entidades |
| **Logica** | Value Objects y Enums | Nota, CodigoCarrera, EstadoEvaluacion, TipoItem |
| **Proceso** | Crear rúbrica (cascada) | 3 niveles de insercion: rubrica → items → descriptores |
| **Proceso** | Evaluar proyecto completo | Flujo DDD con 3 fases: Gatekeeper → Cascade → Normal |
| **Proceso** | Patron re-fetch | DDD + Prisma directo para relaciones ricas |
| **Desarrollo** | Esquema Prisma | 10 modelos con decoradores de relacion |
| **Desarrollo** | Arquitectura de repositorios | 5 interfaces + 5 implementaciones Prisma |
| **Fisica** | Persistencia SQLite | Query Engine + archivo dev.db |
| **Fisica** | Mapeo Entidad-Prisma | Transformaciones bidireccionales |
| **Escenarios** | Seed completo | 4 transacciones para poblar 9 tablas |
| **Escenarios** | Versionado de rúbrica | Clone + desactivar + nueva version |
| **Escenarios** | Estados de evaluacion | Máquina de 3 estados con transiciones |
