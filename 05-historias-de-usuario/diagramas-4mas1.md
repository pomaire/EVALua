# Diagramas 4+1 — Historias de Usuario (05-historias-de-usuario.md)

Documento con los diagramas 4+1 para las historias de usuario del sistema EvalUA. Cubre los 53 casos de uso organizados en 11 etapas funcionales.

---

## 1. Vista Logica

> **Descripcion**: Organizacion logica de las historias de usuario por etapas funcionales y su relacion con componentes del sistema.

### 1.1 Mapa de Historias de Usuario por Etapa

```mermaid
graph TD
    subgraph "Etapa 1: Panel de Control [HU-01..03]"
        E1_HU1["HU-01: Ver resumen del sistema"]
        E1_HU2["HU-02: Estadísticas de evaluaciones"]
        E1_HU3["HU-03: Distribucion de estados"]
    end

    subgraph "Etapa 2: Gestion de Carreras [HU-04..08]"
        E2_HU4["HU-04: Listar carreras"]
        E2_HU5["HU-05: Ver perfil de egreso"]
        E2_HU6["HU-06: Crear carrera"]
        E2_HU7["HU-07: Actualizar carrera"]
        E2_HU8["HU-08: Eliminar carrera"]
    end

    subgraph "Etapa 3: Cursos y Secciones [HU-09..12]"
        E3_HU9["HU-09: Listar cursos"]
        E3_HU10["HU-10: Ver secciones"]
        E3_HU11["HU-11: Crear curso"]
        E3_HU12["HU-12: Crear seccion"]
    end

    subgraph "Etapa 4: Visualizacion de Rúbricas [HU-13..18]"
        E4_HU13["HU-13: Listar rúbricas"]
        E4_HU14["HU-14: Expandir matriz descriptores"]
        E4_HU15["HU-15: Cambiar contexto carrera"]
        E4_HU16["HU-16: Cambiar contexto estudiantes"]
        E4_HU17["HU-17: Fallback descriptores"]
        E4_HU18["HU-18: Clonar rúbrica"]
    end

    subgraph "Etapa 5: Consulta de Evaluaciones [HU-19..23]"
        E5_HU19["HU-19: Listar evaluaciones"]
        E5_HU20["HU-20: Expandir puntajes"]
        E5_HU21["HU-21: Calcular resultado pendiente"]
        E5_HU22["HU-22: Ver alertas"]
        E5_HU23["HU-23: Ver desglose nota ponderada"]
    end

    subgraph "Etapa 6: Nueva Eval. Paso 1 [HU-24..29]"
        E6_HU24["HU-24: Ingresar evaluador"]
        E6_HU25["HU-25: Seleccionar malla"]
        E6_HU26["HU-26: Definir año/semestre"]
        E6_HU27["HU-27: Seleccionar carrera"]
        E6_HU28["HU-28: Cantidad estudiantes"]
        E6_HU29["HU-29: Previsualizar clave unica"]
    end

    subgraph "Etapa 7: Nueva Eval. Paso 2 [HU-30..32]"
        E7_HU30["HU-30: Seleccionar rúbrica activa"]
        E7_HU31["HU-31: Ver criterios con ponderaciones"]
        E7_HU32["HU-32: Identificar items excluyentes"]
    end

    subgraph "Etapa 8: Nueva Eval. Paso 3 [HU-33..41]"
        E8_HU33["HU-33: Ver item actual"]
        E8_HU34["HU-34: Seleccionar calificacion"]
        E8_HU35["HU-35: Ver descriptor con bullets"]
        E8_HU36["HU-36: Auto-avance"]
        E8_HU37["HU-37: Ajustar con sliders"]
        E8_HU38["HU-38: Navegar items"]
        E8_HU39["HU-39: Nota estimada tiempo real"]
        E8_HU40["HU-40: Indicador gatekeeper"]
        E8_HU41["HU-41: Indicador aprobacion/reprobacion"]
    end

    subgraph "Etapa 9: Nueva Eval. Paso 4 [HU-42..45]"
        E9_HU42["HU-42: Revisar resumen"]
        E9_HU43["HU-43: Tabla puntajes"]
        E9_HU44["HU-44: Crear y calcular"]
        E9_HU45["HU-45: Ver resultado final"]
    end

    subgraph "Etapa 10: Estrategia [HU-46..49]"
        E10_HU46["HU-46: Ponderacion Normal"]
        E10_HU47["HU-47: Gatekeeper"]
        E10_HU48["HU-48: Cascada"]
        E10_HU49["HU-49: Clamping [1.0, 7.0]"]
    end

    subgraph "Etapa 11: Analisis [HU-50..53]"
        E11_HU50["HU-50: Analisis por curso"]
        E11_HU51["HU-51: Items criticos"]
        E11_HU52["HU-52: Tasa aprobacion"]
        E11_HU53["HU-53: Recomendaciones"]
    end

    E1_HU1 --> E2_HU4
    E2_HU8 --> E3_HU9
    E3_HU12 --> E4_HU13
    E4_HU18 --> E5_HU19
    E5_HU23 --> E6_HU24
    E6_HU29 --> E7_HU30
    E7_HU32 --> E8_HU33
    E8_HU41 --> E9_HU42
    E9_HU45 --> E10_HU46
    E10_HU49 --> E11_HU50

    style E1_HU1 fill:#81B29A,stroke:#3D405B
    style E8_HU34 fill:#F2CC8F,stroke:#3D405B
    style E10_HU47 fill:#E07A5F,stroke:#3D405B,color:#fff
    style E11_HU53 fill:#81B29A,stroke:#3D405B
```

---

## 2. Vista de Proceso

> **Descripcion**: Flujos de usuario a traves del sistema, interacciones y transiciones.

### 2.1 Flujo de Usuario: Primera Sesion Completa

```mermaid
sequenceDiagram
    actor U as Usuario
    participant P as PanelTab
    participant C as CarrerasTab
    participant R as RubricasTab
    participant E as NuevaEvalTab
    participant A as API

    Note over U,A: === FASE 1: Exploracion ===
    U->>P: Accede al sistema
    P-->>U: Ve resumen: carreras, cursos, evaluaciones
    U->>C: Navega a Carreras
    C-->>U: Lista ICI, IEI, ANONIMO
    U->>C: Expande ICI → ve perfil de egreso
    U->>R: Navega a Rúbricas
    R-->>U: Lista rúbricas activas/cerradas
    U->>R: Expande rúbrica → ve matriz de descriptores
    U->>R: Cambia contexto a ICI
    R-->>U: Descriptores contextualizados

    Note over U,A: === FASE 2: Evaluacion ===
    U->>E: Click "Nueva Evaluación"
    E-->>U: Paso 1: Datos basicos
    U->>E: Ingresa datos del contexto
    U->>E: Paso 2: Selecciona rúbrica
    E->>A: GET /api/rubricas/{id}
    A-->>E: Rúbrica con items y descriptores
    E-->>U: Paso 3: Evaluacion por criterios (mecánica completa)
    
    loop Para cada item
        U->>E: Ve item con 7 tarjetas de descriptores (1-7)
        alt Click en tarjeta (entero)
            U->>E: handleSelectNota(itemId, nota)
            E-->>U: Tarjeta destacada + auto-avance 350ms
        else Ajuste con slider (decimal step=0.5)
            U->>E: Drag slider en panel derecho
            E-->>U: Nota actualizada
        end
    end
    
    E-->>U: Nota estimada en tiempo real (Σ nota × ponderación)
    U->>E: Paso 4: Revisar y Calcular
    E->>A: POST /api/evaluaciones
    A-->>E: Resultado final
    E-->>U: Muestra nota, estado, regla aplicada

    Note over U,A: === FASE 3: Analisis ===
    U->>P: Vuelve al Panel
    P-->>U: Estadisticas actualizadas
```

### 2.2 Flujo del Wizard de Nueva Evaluacion

```mermaid
stateDiagram-v2
    [*] --> Paso1: Click "Nueva Evaluación"
    
    Paso1: "Paso 1: Datos Básicos"
    Paso1 --> Paso1: Ingresa datos
    Paso1 --> Paso2: Click "Continuar"
    
    Paso2: "Paso 2: Seleccionar Rúbrica"
    Paso2 --> Paso2: Selecciona rúbrica
    Paso2 --> Paso3: Click "Continuar"
    
    Paso3: "Paso 3: Evaluar Criterios"
    Paso3 --> Paso3: Click tarjeta (entero 1-7)
    Paso3 --> Paso3: Ajusta slider (decimal 0.5)
    Paso3 --> Paso3: Auto-avance 350ms
    Paso3 --> Paso4: Click "Continuar"
    
    Paso4: "Paso 4: Revisar y Calcular"
    Paso4 --> Paso4: Revisa resumen
    Paso4 --> Resultado: Click "Crear y Calcular"
    
    Resultado: "Resultado Final"
    Resultado --> [*]: Nueva evaluación
    Resultado --> [*]: Salir

    note right of Paso3
        Mecánica de evaluación:
        - Ver item actual con 7 tarjetas (1-7)
        - Click tarjeta: handleSelectNota
        - Slider panel derecho: step=0.5
        - Auto-avance 350ms (no en último item)
        - Nota estimada: Σ(nota × ponderación)
        - Items no evaluados asumen 4.0
    end note
```

---

## 3. Vista de Desarrollo (Implementacion)

> **Descripcion**: Trazabilidad entre historias de usuario, componentes y APIs.

### 3.1 Matriz de Trazabilidad: Historias → Componentes → APIs

```mermaid
graph LR
    subgraph "Historias"
        HU_PANEL["HU-01..03<br/>Panel"]
        HU_CARR["HU-04..08<br/>Carreras"]
        HU_CURS["HU-09..12<br/>Cursos"]
        HU_RUBR["HU-13..18<br/>Rúbricas"]
        HU_EVAL["HU-19..23<br/>Evaluaciones"]
        HU_NUEV["HU-24..45<br/>Nueva Eval."]
        HU_ANAL["HU-50..53<br/>Análisis"]
    end

    subgraph "Componentes Frontend"
        C_PANEL["PanelTab"]
        C_CARR["CarrerasTab"]
        C_CURS["CursosTab"]
        C_RUBR["RubricasTab"]
        C_EVAL["EvaluacionesTab"]
        C_NUEV["NuevaEvalTab"]
    end

    subgraph "API Endpoints"
        A_CARR["/api/carreras"]
        A_CURS["/api/cursos"]
        A_RUBR["/api/rubricas"]
        A_EVAL["/api/evaluaciones"]
        A_CALC["/api/evaluaciones/calcular"]
        A_ANAL["/api/analytics"]
    end

    HU_PANEL --> C_PANEL
    HU_CARR --> C_CARR
    HU_CURS --> C_CURS
    HU_RUBR --> C_RUBR
    HU_EVAL --> C_EVAL
    HU_NUEV --> C_NUEV
    HU_ANAL --> C_PANEL

    C_PANEL --> A_EVAL
    C_CARR --> A_CARR
    C_CURS --> A_CURS
    C_RUBR --> A_RUBR
    C_EVAL --> A_EVAL
    C_EVAL --> A_CALC
    C_NUEV --> A_RUBR
    C_NUEV --> A_EVAL
    C_NUEV --> A_CALC
```

---

## 4. Vista Fisica (Despliegue)

> **Descripcion**: Acceso de los usuarios al sistema desplegado.

### 4.1 Acceso de Usuarios al Sistema

```mermaid
graph TB
    subgraph "Usuarios"
        EVAL["Evaluador<br/>(Profesor/Académico)"]
        ADMIN["Administrador<br/>(Coordinador)"]
    end

    subgraph "Dispositivos"
        DESK["Escritorio<br/>(Monitor grande)"]
        LAP["Laptop"]
        TAB["Tablet"]
    end

    subgraph "Infraestructura"
        WEB["Servidor Web<br/>(Next.js)"]
        DB[("Base de Datos<br/>(SQLite)")]
    end

    EVAL -->|"Usa"| DESK
    EVAL -->|"Usa"| LAP
    ADMIN -->|"Usa"| DESK
    ADMIN -->|"Usa"| TAB

    DESK -->|"HTTPS"| WEB
    LAP -->|"HTTPS"| WEB
    TAB -->|"HTTPS"| WEB
    WEB -->|"SQL"| DB

    style EVAL fill:#E07A5F,stroke:#3D405B,color:#fff
    style ADMIN fill:#3D405B,stroke:#3D405B,color:#fff
    style WEB fill:#81B29A,stroke:#3D405B
```

---

## 5. Vista de Escenarios (+1)

> **Descripcion**: Escenarios integrales que conectan todas las vistas.

### 5.1 Escenario: Evaluador Realiza Primera Evaluacion

```mermaid
flowchart TD
    subgraph "Inicio"
        A["Accede a EvalUA"]
        B["Ve Panel de Control"]
        C{"¿Datos cargados?"}
        C -->|"NO"| D["Ejecuta Seed"]
        C -->|"SÍ"| E["Explora carreras y cursos"]
        D --> E
    end

    subgraph "Preparacion"
        F["Navega a Nueva Evaluación"]
        G["Paso 1: Ingresa contexto"]
        H["Paso 2: Selecciona rúbrica"]
        I["Revisa criterios y ponderaciones"]
        J{"¿Todo correcto?"}
        J -->|"NO"| K["Cancela y reporta"]
        J -->|"SÍ"| L["Continua a evaluacion"]
    end

    subgraph "Evaluacion (Mecánica Completa)"
        M["Ver item actual con 7 tarjetas (1-7)"]
        M1{"¿Click tarjeta o slider?"}
        M2["Click tarjeta: handleSelectNota<br/>(entero, auto-avance 350ms)"]
        M3["Slider panel derecho:<br/>(decimal step=0.5)"]
        N{"¿Gatekeeper activo?"}
        N -->|"SÍ"| O["Ve alerta roja<br/>Nota = 1.0"]
        N -->|"NO"| P["Nota estimada real-time<br/>Σ(nota × ponderación)"]
        O --> Q["Ajusta calificacion"]
        P --> R["Todos los items calificados"]
        Q --> M
    end

    subgraph "Resultado"
        S["Paso 4: Revisa resumen"]
        T["Click Crear y Calcular"]
        U["Sistema aplica reglas"]
        V["Muestra resultado final"]
        W["Evaluacion guardada"]
    end

    A --> B --> C
    E --> F --> G --> H --> I --> J --> L
    L --> M --> M1
    M1 -->|"Tarjeta"| M2 --> N
    M1 -->|"Slider"| M3 --> N
    R --> S --> T --> U --> V --> W

    style K fill:#E07A5F,stroke:#3D405B,color:#fff
    style V fill:#81B29A,stroke:#3D405B
    style O fill:#E07A5F,stroke:#3D405B,color:#fff
```

### 5.2 Escenario: Administrador Analiza Rendimiento

```mermaid
flowchart LR
    subgraph "Acceso"
        A1["Login como Admin"]
        A2["Navega a Panel"]
    end

    subgraph "Analisis"
        B1["Selecciona curso"]
        B2["GET /api/analytics?cursoId"]
        B3["AnalizadorRendimiento<br/>ejecuta calculos"]
        B4["Muestra metricas"]
    end

    subgraph "Decision"
        C1{"¿Tasa aprobacion<br/>&lt; 70%?"}
        C2["Revisa items criticos"]
        C3["Lee recomendaciones"]
        C4["Ajusta descriptores<br/>de rúbrica"]
        C5["Versiona rúbrica"]
        C6["Todo satisfactorio"]
    end

    A1 --> A2 --> B1
    B1 --> B2 --> B3 --> B4
    B4 --> C1
    C1 -->|"SÍ"| C2 --> C3 --> C4 --> C5
    C1 -->|"NO"| C6

    style C4 fill:#F2CC8F,stroke:#3D405B
    style C5 fill:#F2CC8F,stroke:#3D405B
```

---

## Resumen de Diagramas

| Vista | Diagrama | Descripcion |
|-------|----------|-------------|
| **Logica** | Mapa de 53 HUs | 11 etapas funcionales |
| **Proceso** | Primera sesion completa | Exploracion → Evaluacion → Analisis |
| **Proceso** | Wizard 4 pasos (state diagram) | Maquina de estados del wizard |
| **Desarrollo** | Trazabilidad HU→Comp→API | 7 historias → 6 componentes → 6 APIs |
| **Fisica** | Acceso usuarios | 2 roles × 3 dispositivos |
| **Escenarios** | Primera evaluacion | Flujo completo con decisiones |
| **Escenarios** | Analisis de rendimiento | Metricas → decision → accion |
