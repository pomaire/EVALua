# Diagramas 4+1 — Modelos de Dominio (04-modelos-dominio.md)

Documento con los diagramas 4+1 para la capa de dominio DDD del sistema EvalUA. Cubre entidades, value objects, agregados, estrategias, eventos y servicios de dominio.

---

## 1. Vista Logica

> **Descripcion**: Modelo de dominio completo con entidades, value objects, agregados y sus relaciones.

### 1.1 Diagrama de Clases del Dominio

```mermaid
classDiagram
    class Carrera {
        +string id
        +CodigoCarrera codigo
        +string nombre
        +string descripcion
        +string[] perfilEgreso
        +Date createdAt
        +Date updatedAt
        +create(params) Carrera
    }

    class Curso {
        +string id
        +string programaAsignaturaId
        +string codigoCurso
        +string nombre
        +Date createdAt
        +Date updatedAt
        +create(params) Curso
        +crearSeccion(params) SeccionCurso
    }

    class SeccionCurso {
        +string id
        +string cursoId
        +string periodoAcademico
        +string paralelo
        +Date createdAt
        +Date updatedAt
        +create(params) SeccionCurso
    }

    class MallaCurricular {
        +string id
        +string carreraId
        +string anioVersion
        +boolean esVigente
        +Date createdAt
        +Date updatedAt
        +create(params) MallaCurricular
        +desactivar()
    }

    class RubricaVersionada {
        +string id
        +string cursoId
        +string titulo
        +number version
        +Date fechaInicioValidez
        +Date fechaFinValidez
        +boolean esActiva
        +ItemCriterio[] items
        +create(params) RubricaVersionada
        +agregarItem(item)
        +establecerItems(items)
        +validarPonderaciones()
        +clonarParaNuevaVersion() RubricaVersionada
        +desactivar()
        +ordenarCriteriosPorPonderacion()
    }

    class ItemCriterio {
        +string id
        +string rubricaId
        +string nombre
        +number ponderacion
        +TipoItem tipo
        +boolean esExcluyente
        +DescriptorDesempeno[] descriptores
        +create(params) ItemCriterio
        +agregarDescriptor(desc)
        +obtenerDescriptorContextual(nota, carrera, estudiantes)
    }

    class DescriptorDesempeno {
        +string id
        +string itemId
        +number notaNivel
        +string etiqueta
        +CodigoCarrera contextoCarrera
        +number contextoEstudiantes
        +string[] bulletPoints
        +create(params) DescriptorDesempeno
    }

    class EvaluacionHistorica {
        +string id
        +string usuario
        +string mallaId
        +number anio
        +number semestre
        +string rubricaId
        +string carreraId
        +EstadoEvaluacion _estado
        +Nota _notaFinal
        +PuntajeItem[] _puntajes
        +create(params) EvaluacionHistorica
        +registrarPuntaje(itemId, nota, obs)
        +calcularNotaFinal(strategy, criterios) Nota
        +establecerMetadata(metadata)
    }

    class PuntajeItem {
        +string id
        +string evaluacionId
        +string itemId
        +Nota notaAsignada
        +create(params) PuntajeItem
    }

    class Nota {
        -number _valor
        +create(valor) Nota
        +esAprobatoria() boolean
        +equals(other) boolean
        +valor number
    }

    class EvaluacionEstandarStrategy {
        -EvaluacionAlert[] alerts
        +calcular(puntajes, criterios) Nota
        +getAlerts() EvaluacionAlert[]
    }

    class AnalizadorRendimiento {
        +analizarEvaluaciones(evs, criterios) ResultadoAnalisis
        +analizarPorCriterio(evs, tipo, criterios) ItemAnalisis[]
    }

    class DomainEvent {
        <<abstract>>
        +string eventId
        +Date occurredOn
        +string eventType
    }

    class RubricaModificadaEvent {
        +string rubricaId
        +string cursoId
        +number versionAnterior
        +number versionNueva
        +string motivo
    }

    Carrera "1" --> "*" MallaCurricular
    Carrera "1" --> "*" EvaluacionHistorica
    MallaCurricular "1" --> "*" EvaluacionHistorica
    Curso "1" --> "*" SeccionCurso
    Curso "1" --> "*" RubricaVersionada
    SeccionCurso "1" --> "*" EvaluacionHistorica
    RubricaVersionada "1" --> "*" ItemCriterio
    ItemCriterio "1" --> "*" DescriptorDesempeno
    EvaluacionHistorica "1" --> "*" PuntajeItem
    PuntajeItem --> Nota
    EvaluacionHistorica ..> EvaluacionEstandarStrategy : usa
    RubricaVersionada ..> RubricaModificadaEvent : genera
```

### 1.2 Agregados de Dominio

```mermaid
graph TB
    subgraph "Agregado: RÚBRICA [RubricaVersionada]"
        direction TB
        RUBR["◉ RubricaVersionada<br/>(Aggregate Root)"]
        
        subgraph "Entidades internas"
            ITEM1["ItemCriterio: Pertinencia<br/>ponderacion: 0.25"]
            ITEM2["ItemCriterio: Planteamiento<br/>ponderacion: 0.25"]
            ITEM3["ItemCriterio: Objetivos<br/>ponderacion: 0.10"]
            ITEM4["ItemCriterio: Metodología<br/>ponderacion: 0.25"]
            ITEM5["ItemCriterio: Alcance<br/>ponderacion: 0.15"]
        end
        
        subgraph "Descriptores"
            D1["DescriptorDesempeno<br/>notaNivel: 1-7"]
            D2["DescriptorDesempeno<br/>notaNivel: 1-7"]
        end
        
        RUBR --> ITEM1
        RUBR --> ITEM2
        RUBR --> ITEM3
        RUBR --> ITEM4
        RUBR --> ITEM5
        ITEM1 --> D1
        ITEM2 --> D2
    end

    subgraph "Agregado: EVALUACIÓN [EvaluacionHistorica]"
        direction TB
        EVAL["◉ EvaluacionHistorica<br/>(Aggregate Root)"]
        
        subgraph "Puntajes"
            P1["PuntajeItem<br/>nota: Nota(6.0)"]
            P2["PuntajeItem<br/>nota: Nota(5.5)"]
            P3["PuntajeItem<br/>nota: Nota(4.0)"]
        end
        
        EVAL --> P1
        EVAL --> P2
        EVAL --> P3
    end

    subgraph "Entidades Independientes"
        CAR["Carrera<br/>(ICI | IEI | ANONIMO)"]
        MALL["MallaCurricular"]
        CUR["Curso"]
        SEC["SeccionCurso"]
    end

    subgraph "Value Objects"
        NOTA["Nota<br/>[1.0 - 7.0]"]
    end

    style RUBR fill:#F2CC8F,stroke:#3D405B,stroke-width:3px
    style EVAL fill:#81B29A,stroke:#3D405B,stroke-width:3px
```

---

## 2. Vista de Proceso

> **Descripcion**: Flujos dinamicos del dominio, algoritmos de calculo y maquinas de estado.

### 2.1 Algoritmo: EvaluacionEstandarStrategy (3 Fases)

```mermaid
flowchart TD
    START(["calcular(puntajes, criterios)"]) --> F1["FASE 1: GATEKEEPER"]
    
    F1 --> CHECK_GK{"¿Item excluyente<br/>con nota &lt; 4.0?"}
    CHECK_GK -->|"SÍ"| GK_ALERT["Alerta GATEKEEPER"]
    GK_ALERT --> GK_RET["Return Nota(1.0)<br/>Estado = RECHAZADO"]
    GK_RET --> ENDD(["FIN"])
    
    CHECK_GK -->|"NO"| F2["FASE 2: CASCADE"]
    
    F2 --> CHECK_CAS{"¿Item[2] &lt; 4.0<br/>AND items[3,4,5] ≥ 5.5?"}
    CHECK_CAS -->|"SÍ"| CAS_ALERT["Alerta CASCADE<br/>(incoherencia detectada)"]
    CAS_ALERT --> F3
    CHECK_CAS -->|"NO"| F3["FASE 3: PONDERACIÓN NORMAL"]
    
    F3 --> CALC["sumaPonderada =<br/>Σ(nota × ponderacion)"]
    CALC --> CLAMP["clamp(sumaPonderada)<br/>[1.0, 7.0]"]
    CLAMP --> NORMAL["Alerta NORMAL"]
    NORMAL --> END2(["FIN"])
    
    style F1 fill:#E07A5F,stroke:#3D405B,color:#fff
    style F2 fill:#F2CC8F,stroke:#3D405B
    style F3 fill:#81B29A,stroke:#3D405B,color:#1A1A1A
    style GK_RET fill:#E07A5F,stroke:#3D405B,color:#fff
    style END2 fill:#81B29A,stroke:#3D405B
```

### 2.2 Flujo: Versionar Rúbrica

```mermaid
sequenceDiagram
    participant SVC as RubricaApplicationService
    participant OLD as RubricaVersionada (v1)
    participant NEW as RubricaVersionada (v2)
    participant EVT as RubricaModificadaEvent
    participant REPO as Repository

    SVC->>OLD: findActivaByCursoId()
    OLD-->>SVC: rubricaActual

    SVC->>OLD: clonarParaNuevaVersion(titulo)
    OLD->>NEW: new RubricaVersionada(...)
    Note over NEW: version = v1.version + 1<br/>esActiva = true<br/>nuevo UUID
    NEW-->>OLD: nuevaRubrica
    OLD-->>SVC: nuevaRubrica

    opt Si hay nuevos items
        SVC->>NEW: establecerItems(nuevosItems)
        NEW->>NEW: validarPonderaciones()
    end

    SVC->>OLD: desactivar()
    Note over OLD: esActiva = false<br/>fechaFinValidez = now()

    SVC->>REPO: update(rubricaActual)
    SVC->>REPO: save(nuevaRubrica)

    SVC->>EVT: new RubricaModificadaEvent(...)
    Note over EVT: eventType = 'RUBRICA_MODIFICADA'<br/>versionAnterior, versionNueva
    SVC->>SVC: domainEvents.push(event)
```

---

## 3. Vista de Desarrollo (Implementacion)

> **Descripcion**: Estructura de codigo del dominio, patrones de diseno y convenciones.

### 3.1 Estructura de Carpetas del Dominio

```mermaid
graph TD
    ROOT["src/domain/"]
    
    E["entities/"]
    VO["value-objects/"]
    EN["enums/"]
    ST["strategies/"]
    EV["events/"]
    SV["services/"]

    E --> E_CARR["carrera.ts"]
    E --> E_CURS["curso.ts"]
    E --> E_SECC["seccion-curso.ts"]
    E --> E_MALL["malla-curricular.ts"]
    E --> E_PROG["programa-asignatura.ts"]
    E --> E_RUBR["rubrica-versionada.ts"]
    E --> E_ITEM["item-criterio.ts"]
    E --> E_DESC["descriptor-desempeno.ts"]
    E --> E_EVAL["evaluacion-historica.ts"]
    E --> E_PUNT["puntaje-item.ts"]

    VO --> VO_NOTA["nota.ts"]

    EN --> EN_COD["codigo-carrera.ts"]
    EN --> EN_EST["estado-evaluacion.ts"]
    EN --> EN_TIP["tipo-item.ts"]

    ST --> ST_STRAT["evaluacion-estandar-strategy.ts"]
    ST --> ST_INTF["ievaluacion-strategy.ts"]

    EV --> EV_BASE["domain-event.ts"]
    EV --> EV_RUBR["rubrica-modificada-event.ts"]

    SV --> SV_ANAL["analizador-rendimiento.ts"]

    ROOT --> E
    ROOT --> VO
    ROOT --> EN
    Root --> ST
    ROOT --> EV
    ROOT --> SV

    style ROOT fill:#F2CC8F,stroke:#3D405B
    style E fill:#E07A5F,stroke:#3D405B,color:#fff
    style VO fill:#81B29A,stroke:#3D405B,color:#1A1A1A
    style ST fill:#3D405B,stroke:#3D405B,color:#fff
    style EV fill:#8A8578,stroke:#3D405B,color:#fff
    style SV fill:#E5E0D8,stroke:#3D405B
```

### 3.2 Patrones de Diseno Aplicados

```mermaid
graph LR
    subgraph "Patrones en el Dominio"
        P1["Aggregate Root"]
        P2["Value Object"]
        P3["Factory Method"]
        P4["Strategy"]
        P5["Domain Event"]
        P6["Repository"]
        P7["Application Service"]
        P8["DTO"]
    end

    subgraph "Implementacion"
        I1["RubricaVersionada<br/>EvaluacionHistorica"]
        I2["Nota"]
        I3["*.create() en todas las entidades"]
        I4["IEvaluacionStrategy<br/>EvaluacionEstandarStrategy"]
        I5["RubricaModificadaEvent"]
        I6["ICarreraRepository<br/>... (5 interfaces)"]
        I7["RubricaAppService<br/>... (4 servicios)"]
        I8["CrearCarreraDTO<br/>... (19 DTOs)"]
    end

    P1 --> I1
    P2 --> I2
    P3 --> I3
    P4 --> I4
    P5 --> I5
    P6 --> I6
    P7 --> I7
    P8 --> I8
```

---

## 4. Vista Fisica (Despliegue)

> **Descripcion**: Ubicacion del codigo de dominio en la arquitectura desplegada.

### 4.1 Capa de Dominio en el Runtime

```mermaid
graph TB
    subgraph "Servidor Next.js"
        subgraph "Codigo Ejecutable"
            DOM_TS["src/domain/<br/>(TypeScript)"]
            APP_TS["src/application/<br/>(TypeScript)"]
            INF_TS["src/infrastructure/<br/>(TypeScript)"]
        end
        
        subgraph "Compilacion"
            TSC["tsc<br/>(TypeScript Compiler)"]
            JS_DOM["dist/domain/<br/>(JavaScript)"]
        end
        
        subgraph "Runtime Node.js"
            VM["V8 VM"]
            DOM_EXEC["Dominio ejecutandose<br/>en memoria"]
        end
    end

    DOM_TS -->|"import"| APP_TS
    APP_TS -->|"import"| INF_TS
    DOM_TS -->|"compila"| TSC
    TSC -->|"genera"| JS_DOM
    JS_DOM -->|"ejecuta"| VM
    VM -->|"instancia"| DOM_EXEC

    style DOM_TS fill:#F2CC8F,stroke:#3D405B,stroke-width:3px
    style DOM_EXEC fill:#F2CC8F,stroke:#3D405B,stroke-width:3px
```

---

## 5. Vista de Escenarios (+1)

> **Descripcion**: Escenarios que integran todas las vistas del dominio.

### 5.1 Escenario: Crear y Evaluar una Rúbrica

```mermaid
flowchart TD
    subgraph "Fase 1: Crear Rúbrica"
        A1["RubricaVersionada.create()"] --> A2["ItemCriterio.create() x N"]
        A2 --> A3["DescriptorDesempeno.create() x M"]
        A3 --> A4["rubrica.establecerItems()"]
        A4 --> A5{"validarPonderaciones()<br/>Suma = 1.0?"}
        A5 -->|"SÍ"| A6["Guardar en DB"]
        A5 -->|"NO"| ERR["Error: Lanza excepcion"]
    end

    subgraph "Fase 2: Versionar"
        A6 --> B1["Cambio curricular detectado"]
        B1 --> B2["actualizarRubricaPorCambioCurricular()"]
        B2 --> B3["clonarParaNuevaVersion()"]
        B2 --> B4["desactivar() original"]
        B3 --> B5["RubricaModificadaEvent"]
    end

    subgraph "Fase 3: Evaluar"
        B5 --> C1["EvaluacionHistorica.create()"]
        C1 --> C2["registrarPuntaje() x N"]
        C2 --> C3["EvaluacionEstandarStrategy.calcular()"]
        C3 --> C4{"Gatekeeper?"}
        C4 -->|"SÍ"| C5["Nota = 1.0, RECHAZADO"]
        C4 -->|"NO"| C6{"Cascade?"}
        C6 -->|"SÍ"| C7["Alerta CASCADE + Normal"]
        C6 -->|"NO"| C8["Ponderacion Normal"]
    end

    style A1 fill:#F2CC8F,stroke:#3D405B
    style A6 fill:#81B29A,stroke:#3D405B
    style ERR fill:#E07A5F,stroke:#3D405B,color:#fff
    style C5 fill:#E07A5F,stroke:#3D405B,color:#fff
    style C8 fill:#81B29A,stroke:#3D405B
```

### 5.2 Escenario: Analizar Rendimiento

```mermaid
sequenceDiagram
    actor A as Administrador
    participant SVC as EvaluacionAppService
    participant DOM as AnalizadorRendimiento
    participant DB as EvaluacionRepository

    A->>SVC: analizarRendimiento(cursoId)
    SVC->>DB: findHistoricasPorCurso(cursoId)
    DB-->>SVC: EvaluacionHistorica[]

    SVC->>DOM: new AnalizadorRendimiento()
    SVC->>DOM: analizarEvaluaciones(evs, criterios)

    DOM->>DOM: Filtrar completadas<br/>(notaFinal !== null)
    DOM->>DOM: promedioGeneral = Σ(notas) / N
    DOM->>DOM: tasaAprobacion = aprobadas / total
    DOM->>DOM: dispersion = σ(notas)
    DOM->>DOM: itemsCriticos =<br/>promedio &lt; 4.0 OR esExcluyente
    DOM->>DOM: recomendaciones =<br/>reglas automaticas

    DOM-->>SVC: ResultadoAnalisis
    SVC-->>A: JSON con metricas
```

---

## Resumen de Diagramas

| Vista | Diagrama | Descripcion |
|-------|----------|-------------|
| **Logica** | Clases del dominio | 11 clases + relaciones |
| **Logica** | Agregados | 2 agregados (Rubrica, Evaluacion) |
| **Proceso** | Estrategia 3 fases | Gatekeeper → Cascade → Normal |
| **Proceso** | Versionar rúbrica | Clone + desactivar + evento |
| **Desarrollo** | Estructura carpetas | 7 directorios, 21 archivos |
| **Desarrollo** | Patrones de diseno | 8 patrones implementados |
| **Fisica** | Runtime | Compilacion TS → ejecucion V8 |
| **Escenarios** | Crear + Versionar + Evaluar | 3 fases integradas |
| **Escenarios** | Analizar rendimiento | 5 metricas calculadas |
