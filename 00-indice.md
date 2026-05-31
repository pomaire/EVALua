# Documentacion Tecnica — EvalUA

## Sistema de Evaluacion Curricular y Rubricas Versionadas

**Version:** 2.0  
**Fecha:** Marzo 2025  
**Arquitectura:** DDD (Domain-Driven Design) con Next.js 16 + Prisma ORM + SQLite

---

## Indice de Documentos

| # | Documento | Lineas | Descripcion |
|---|-----------|--------|-------------|
| 01 | [Base de Datos](./01-base-de-datos.md) | 871 | Esquema Prisma completo, diagrama ER, detalle de modelos, relaciones, indices, integridad referencial y convenciones JSON |
| 02 | [Controladores API](./02-controladores-api.md) | 1,763 | Diccionario completo de endpoints REST, parametros de query/body, esquemas de respuesta, codigos de error e integracion DDD |
| 03 | [Vistas Frontend](./03-vistas-frontend.md) | 1,573 | Componentes de UI, flujos de interaccion, estado por componente, layout responsive, paleta de colores y dependencias de API |
| 04 | [Modelos de Dominio](./04-modelos-dominio.md) | 2,484 | Entidades, value objects, enums, eventos de dominio, estrategias de evaluacion, servicios de aplicacion, DTOs, repositorios y patrones de diseno |
| 05 | [Historias de Usuario](./05-historias-de-usuario.md) | 1,873 | 53 historias de usuario (HU-01 a HU-53) cubriendo las 11 etapas del sistema con criterios de aceptacion, flujos principales y reglas de negocio |
| 06 | [Gobierno de Datos](./06-gobierno-de-datos.md) | 1,680 | Diccionario de metodos y parametros, clasificacion de datos por sensibilidad, convencion de clave compuesta, politicas de retencion y ciclo de vida |

**Total:** 10,244 lineas de documentacion tecnica

---

## Guia de Lectura por Rol

### Arquitecto de Software
1. `04-modelos-dominio.md` — Arquitectura DDD completa
2. `01-base-de-datos.md` — Diseno de datos y relaciones
3. `06-gobierno-de-datos.md` — Gobernanza y clasificacion

### Desarrollador Backend
1. `02-controladores-api.md` — Contratos API completos
2. `04-modelos-dominio.md` — Entidades, estrategias, servicios
3. `01-base-de-datos.md` — Esquema y migraciones

### Desarrollador Frontend
1. `03-vistas-frontend.md` — Componentes y flujos de UI
2. `02-controladores-api.md` — Endpoints y esquemas de respuesta
3. `05-historias-de-usuario.md` — Requisitos funcionales

### QA / Analista de Negocio
1. `05-historias-de-usuario.md` — Criterios de aceptacion
2. `06-gobierno-de-datos.md` — Reglas de negocio y validaciones
3. `02-controladores-api.md` — Codigos de error

### DBA / Administrador de Datos
1. `01-base-de-datos.md` — Esquema completo con DDL
2. `06-gobierno-de-datos.md` — Clasificacion, retencion, integridad
3. `04-modelos-dominio.md` — Mapeo objeto-relacional

---

## Stack Tecnologico

| Capa | Tecnologia |
|------|-----------|
| Framework | Next.js 16 (App Router) |
| Lenguaje | TypeScript 5 |
| ORM | Prisma 6 (SQLite) |
| Estado | Zustand 5 |
| UI | shadcn/ui + Tailwind CSS 4 |
| Animaciones | Framer Motion |
| Iconos | Lucide React |
| Validacion | Zod (disponible) |

---

## Convenciones del Proyecto

- **Clave unica de evaluacion:** `usuario-mallaId-anio-semestre` (anio y semestre son Int, no FKs)
- **Escala de notas:** 1.0 a 7.0 con aprobacion en 4.0
- **Estrategias de evaluacion:** Gatekeeper > Cascada > Normal (orden de prioridad)
- **Contexto de descriptores:** Triple eje (notaNivel, contextoCarrera, contextoEstudiantes) con cadena de fallback
- **Versionado de rubricas:** Inmutable una vez creada; cambios crean nueva version via clonacion
