# Diagramas 4+1 — Gobierno de Datos (06-gobierno-de-datos.md)

Documento con los diagramas 4+1 para el gobierno de datos del sistema EvalUA. Cubre clasificacion de datos, ciclo de vida, convenciones de nomenclatura y politicas de retencion.

---

## 1. Vista Logica

> **Descripcion**: Modelo de gobierno de datos, clasificacion por sensibilidad, y relaciones entre entidades.

### 1.1 Clasificacion de Datos por Sensibilidad

```mermaid
graph TD
    subgraph "Publica [Sin restriccion]"
        P1["Carrera.codigo"]
        P2["Carrera.nombre"]
        P3["Carrera.descripcion"]
        P4["Curso.codigoCurso"]
        P5["Curso.nombre"]
        P6["MallaCurricular.anioVersion"]
        P7["SeccionCurso.periodoAcademico"]
        P8["SeccionCurso.paralelo"]
        P9["DescriptorDesempeno.etiqueta"]
        P10["RubricaVersionada.titulo"]
        P11["RubricaVersionada.version"]
    end

    subgraph "Interna [Uso interno]"
        I1["Carrera.perfilEgreso"]
        I2["Estadisticas de rendimiento"]
        I3["Recomendaciones analizador"]
        I4["RubricaVersionada.metadata"]
        I5["EvaluacionHistorica.metadata"]
        I6["EvaluacionHistorica.estado"]
        I7["ItemCriterio.ponderacion"]
        I8["ItemCriterio.tipo"]
    end

    subgraph "Confidencial [Proteccion requerida]"
        C1["EvaluacionHistorica.usuario"]
        C2["EvaluacionHistorica.notaFinal"]
        C3["EvaluacionHistorica.observaciones"]
        C4["EvaluacionHistorica.nombreProyecto"]
        C5["EvaluacionHistorica.nombreEstudiante1"]
        C6["EvaluacionHistorica.nombreEstudiante2"]
        C7["PuntajeItem.notaAsignada"]
        C8["PuntajeItem.observaciones"]
    end

    style P1 fill:#81B29A,stroke:#3D405B
    style I1 fill:#F2CC8F,stroke:#3D405B
        C1 fill:#E07A5F,stroke:#3D405B,color:#fff
```

### 1.2 Ciclo de Vida de Entidades

```mermaid
graph LR
    subgraph "Carrera"
        C_C["POST /api/carreras"]
        C_R["GET /api/carreras"]
        C_U["PUT /api/carreras/[id]"]
        C_D["DELETE /api/carreras/[id]"]
    end

    subgraph "MallaCurricular"
        M_C["Seed"]
        M_R["GET /api/mallas"]
        M_U["desactivar()"]
    end

    subgraph "Curso"
        CR_C["POST /api/cursos"]
        CR_R["GET /api/cursos"]
    end

    subgraph "SeccionCurso"
        S_C["POST /api/secciones"]
        S_R["GET /api/secciones"]
    end

    subgraph "RubricaVersionada"
        R_C["POST /api/rubricas"]
        R_R["GET /api/rubricas"]
        R_U["PUT /api/rubricas/[id]<br/>POST /api/rubricas/[id]/clonar"]
    end

    subgraph "EvaluacionHistorica"
        E_C["POST /api/evaluaciones"]
        E_R["GET /api/evaluaciones"]
        E_U["POST /api/evaluaciones/calcular"]
        E_NOTE["[Inmutable — no DELETE]"]
    end

    subgraph "PuntajeItem"
        P_C["Dentro de evaluacion"]
        P_U["registrarPuntaje()<br/>(reemplaza si existe)"]
    end

    style C_C fill:#81B29A,stroke:#3D405B
    style C_R fill:#F2CC8F,stroke:#3D405B
    style C_U fill:#F2CC8F,stroke:#3D405B
    style C_D fill:#E07A5F,stroke:#3D405B,color:#fff
    style E_NOTE fill:#E07A5F,stroke:#3D405B,color:#fff
```

---

## 2. Vista de Proceso

> **Descripcion**: Flujos de datos a traves del sistema, validaciones y transformaciones.

### 2.1 Flujo de Datos: Transformacion Entre Capas

```mermaid
flowchart LR
    subgraph "Base de Datos"
        DB_CARR["carreras<br/>(SQL/Prisma)"]
    end

    subgraph "Repositorio Prisma"
        REPO_CARR["PrismaCarreraRepository"]
        T1["toDomain():<br/>JSON.parse(perfilEgreso)<br/>Cast codigo → CodigoCarrera"]
        T2["toPrisma():<br/>JSON.stringify(perfilEgreso)"]
    end

    subgraph "Entidad Dominio"
        DOM_CARR["Carrera<br/>perfilEgreso: string[]<br/>codigo: CodigoCarrera"]
    end

    subgraph "Servicio Aplicacion"
        SVC_CARR["CarreraApplicationService"]
        T3["toResult():<br/>Serializa fechas a ISO"]
    end

    subgraph "API Response"
        API_CARR["CarreraResultDTO<br/>perfilEgreso: string[]<br/>createdAt: ISO string"]
    end

    subgraph "Frontend"
        UI_CARR["React Component<br/>Muestra perfilEgreso[]"]
    end

    DB_CARR -->|"SELECT"| REPO_CARR
    REPO_CARR --> T1 --> DOM_CARR
    DOM_CARR --> SVC_CARR --> T3 --> API_CARR
    API_CARR -->|"JSON"| UI_CARR

    UI_CARR -->|"POST"| API_CARR --> SVC_CARR
    SVC_CARR --> DOM_CARR --> T2 --> REPO_CARR
    REPO_CARR -->|"INSERT"| DB_CARR
```

### 2.2 Clave Compuesta: usuario + mallaId + anio + semestre

```mermaid
flowchart TD
    subgraph "Definicion"
        K["@@unique([usuario, mallaId, anio, semestre])"]
    end

    subgraph "Componentes"
        U["usuario: String<br/>¿Quien evalua?"]
        M["mallaId: FK → MallaCurricular<br/>¿Que curriculum?"]
        A["anio: Int<br/>¿Que año?"]
        S["semestre: Int<br/>¿Que semestre?"]
    end

    subgraph "Validos"
        V1["prof.martinez + malla-001 + 2026 + 1 ✅"]
        V2["prof.martinez + malla-001 + 2026 + 2 ✅"]
        V3["prof.martinez + malla-002 + 2026 + 1 ✅"]
        V4["prof.soto + malla-001 + 2026 + 1 ✅"]
    end

    subgraph "Invalidos"
        I1["prof.martinez + malla-001 + 2026 + 1 ❌<br/>(Duplicado)"]
    end

    K --> U
    K --> M
    K --> A
    K --> S
    U --> V1
    M --> V1
    A --> V1
    S --> V1

    style I1 fill:#E07A5F,stroke:#3D405B,color:#fff
```

---

## 3. Vista de Desarrollo (Implementacion)

> **Descripcion**: Convenciones de nomenclatura y estructura del codigo.

### 3.1 Convenciones de Nomenclatura

```mermaid
graph TD
    subgraph "Convenciones del Sistema"
        C1["Endpoints: /api/{recurso}<br/>plural, kebab-case"]
        C2["Endpoints ID: /api/{recurso}/[id]"]
        C3["Acciones: /api/{recurso}/[id]/{accion}"]
        C4["Campos BD: camelCase"]
        C5["Tablas BD: snake_case + @@map"]
        C6["Enums: UPPER_SNAKE_CASE"]
        C7["Clases: PascalCase"]
        C8["DTOs: PascalCase + DTO"]
        C9["Metodos: camelCase"]
        C10["Store vars: camelCase"]
    end

    subgraph "Ejemplos"
        E1["/api/evaluaciones"]
        E2["/api/rubricas/abc-123"]
        E3["/api/rubricas/[id]/clonar"]
        E4["fechaInicioValidez"]
        E5["rubricas_versionadas"]
        E6["EN_PROGRESO"]
        E7["EvaluacionHistorica"]
        E8["CrearCarreraDTO"]
        E9["calcularNotaFinal()"]
        E10["nuevaEvalStep"]
    end

    C1 --> E1
    C2 --> E2
    C3 --> E3
    C4 --> E4
    C5 --> E5
    C6 --> E6
    C7 --> E7
    C8 --> E8
    C9 --> E9
    C10 --> E10
```

---

## 4. Vista Fisica (Despliegue)

> **Descripcion**: Infraestructura de datos y persistencia fisica.

### 4.1 Arquitectura de Persistencia

```mermaid
graph TB
    subgraph "Aplicacion"
        PRISMA["Prisma Client"]
        SCHEMA["schema.prisma<br/>(Definicion de modelos)"]
    end

    subgraph "SQLite"
        DB_FILE["dev.db<br/>(Archivo binario)"]
        TABLES["Tablas:<br/>carreras, mallas_curriculares,<br/>programas_asignatura, cursos,<br/>secciones_cursos, rubricas_versionadas,<br/>items_criterio, descriptores_desempeno,<br/>evaluaciones_historicas, puntajes_items"]
    end

    subgraph "Archivos"
        ENV[".env<br/>DATABASE_URL"]
        MIGRATIONS["prisma/migrations/"]
        SEED_FILE["upload/rubrica_proyecto_ingenieria_v3.html"]
    end

    PRISMA -->|"Query Engine"| DB_FILE
    SCHEMA -->|"Define"| PRISMA
    DB_FILE --> TABLES
    ENV --> PRISMA
    MIGRATIONS -->|"Versionan"| DB_FILE
    SEED_FILE -->|"ETL"| PRISMA

    style DB_FILE fill:#E5E0D8,stroke:#3D405B,stroke-width:3px
```

---

## 5. Vista de Escenarios (+1)

> **Descripcion**: Escenarios de gobierno de datos que integran todas las vistas.

### 5.1 Escenario: Ciclo Completo de una Evaluacion

```mermaid
flowchart TD
    subgraph "Creacion"
        A1["Evaluador inicia sesion"]
        A2["Crea evaluacion<br/>clave compuesta validada"]
        A3["Registra puntajes<br/>VO Nota valida rango [1,7]"]
    end

    subgraph "Calculo"
        B1["Estrategia calcula nota final"]
        B2["Metadata almacena:<br/>regla aplicada, desglose, alertas"]
        B3["Estado:<br/>EN_PROGRESO → APROBADO/RECHAZADO"]
    end

    subgraph "Retencion"
        C1["Evaluacion inmutable<br/>(no se modifica ni elimina)"]
        C2["Datos confidenciales protegidos"]
        C3["Registro historico permanente"]
    end

    subgraph "Analisis"
        D1["Administrador consulta analytics"]
        D2["Analizador calcula metricas"]
        D3["Genera recomendaciones"]
    end

    A1 --> A2 --> A3
    A3 --> B1 --> B2 --> B3
    B3 --> C1 --> C2 --> C3
    C3 --> D1 --> D2 --> D3

    style A2 fill:#F2CC8F,stroke:#3D405B
    style B1 fill:#F2CC8F,stroke:#3D405B
    style C1 fill:#E07A5F,stroke:#3D405B,color:#fff
    style D3 fill:#81B29A,stroke:#3D405B
```

### 5.2 Escenario: Auditoria de Versionado de Rúbrica

```mermaid
sequenceDiagram
    participant ADMIN as Administrador
    participant SVC as RubricaAppService
    participant EV as RubricaModificadaEvent
    participant REPO as Repository
    participant DB as SQLite

    ADMIN->>SVC: actualizarRubricaPorCambioCurricular()
    Note over ADMIN,SVC: Motivo: "Ajuste ponderacion 2026"

    SVC->>REPO: findActivaByCursoId()
    REPO-->>SVC: RubricaVersionada v1

    SVC->>SVC: clonarParaNuevaVersion()
    SVC->>SVC: desactivar() v1

    SVC->>REPO: update(v1) + save(v2)
    REPO->>DB: UPDATE + INSERT
    DB-->>REPO: OK

    SVC->>EV: new RubricaModificadaEvent(
    Note over EV: rubricaId: v2.id<br/>cursoId: v1.cursoId<br/>versionAnterior: 1<br/>versionNueva: 2<br/>motivo: "Ajuste ponderacion 2026"

    SVC->>SVC: domainEvents.push(event)
    SVC-->>ADMIN: RubricaResultDTO v2

    Note over ADMIN,DB: Auditoria:<br/>- v1: inactiva, fechaFinValidez = now<br/>- v2: activa, version = 2<br/>- Evento: RUBRICA_MODIFICADA registrado
```

---

## Resumen de Diagramas

| Vista | Diagrama | Descripcion |
|-------|----------|-------------|
| **Logica** | Clasificacion de datos | 3 niveles: Publica/Interna/Confidencial |
| **Logica** | Ciclo de vida | CRUD por entidad con restricciones |
| **Proceso** | Transformacion capas | DB → Repo → Dominio → DTO → UI |
| **Proceso** | Clave compuesta | usuario+mallaId+anio+semestre |
| **Desarrollo** | Convenciones | 10 reglas de nomenclatura |
| **Fisica** | Persistencia SQLite | Archivo dev.db con 10 tablas |
| **Escenarios** | Ciclo evaluacion | Creacion → Calculo → Retencion → Analisis |
| **Escenarios** | Auditoria versionado | Trail completo de cambio de rúbrica |
