# Historias de Usuario — EvalUA

> Documento de referencia que describe todas las interacciones posibles entre los usuarios y el sistema EvalUA,
> organizadas por etapas funcionales. Cada historia sigue el formato estándar: rol → acción → valor,
> acompañada de criterios de aceptación, flujo principal, reglas de negocio y dependencias.

---

## Etapa 1: Panel de Control (Dashboard)

---

### HU-01: Ver resumen del sistema

**Como** evaluador administrativo
**Quiero** ver un panel de control con un resumen general del estado del sistema EvalUA
**Para** tener una visión inmediata del estado de las evaluaciones, carreras y rúbricas sin necesidad de navegar múltiples secciones

**Criterios de Aceptación:**
1. El panel de control se muestra como la página principal al iniciar sesión en el sistema.
2. Se muestran tarjetas de resumen con los siguientes contadores: total de evaluaciones, evaluaciones completadas, evaluaciones pendientes, evaluaciones reprobadas.
3. Se muestra el número total de carreras registradas y rúbricas activas.
4. Cada tarjeta de resumen incluye un icono representativo y un valor numérico destacado.
5. Los datos se actualizan cada vez que se carga la página (no se requiere auto-refresh en tiempo real).
6. Si no hay datos en el sistema, se muestran ceros con un mensaje informativo de bienvenida.

**Flujo Principal:**
1. El usuario accede a la ruta principal del sistema (`/`).
2. El sistema consulta las tablas de evaluaciones, carreras y rúbricas.
3. Se calculan los totales y contadores agregados.
4. Se renderiza el panel con tarjetas de resumen.

**Reglas de Negocio:**
- Los contadores reflejan únicamente los datos del sistema completo (no filtrados por usuario en esta vista).
- Una evaluación "pendiente" es aquella cuyo estado es `PENDIENTE` (sin cálculo de resultado).
- Una evaluación "completada" es aquella con estado `COMPLETADA`.
- Una evaluación "reprobada" es aquella con estado `REPROBADA`.

**Dependencias:**
- Tabla `Evaluation` con campo `status`.
- Tabla `Career` con registros activos.
- Tabla `Rubric` con campo `status` (ACTIVA / CERRADA).

---

### HU-02: Consultar estadísticas de evaluaciones

**Como** evaluador administrativo
**Quiero** consultar estadísticas detalladas de las evaluaciones realizadas
**Para** comprender tendencias de rendimiento y tomar decisiones informadas sobre el proceso de acreditación

**Criterios de Aceptación:**
1. El panel muestra un bloque de estadísticas que incluye: promedio general de notas, nota máxima, nota mínima, desviación estándar.
2. Se despliega un gráfico de barras con la distribución de evaluaciones por carrera.
3. Se despliega un gráfico de línea o barras con la distribución de evaluaciones por semestre/año.
4. Los gráficos son responsivos y se adaptan a pantallas pequeñas.
5. Si no hay evaluaciones completadas, se muestra un placeholder con mensaje "Sin datos suficientes".

**Flujo Principal:**
1. El usuario navega a la sección de estadísticas dentro del panel de control.
2. El sistema agrega los datos de evaluaciones completadas.
3. Se calculan las métricas estadísticas (promedio, máx, mín, desviación).
4. Se renderizan los gráficos de distribución.

**Reglas de Negocio:**
- Solo se consideran evaluaciones con estado `COMPLETADA` o `REPROBADA` para las estadísticas (las pendientes se excluyen).
- El promedio se calcula sobre el campo `finalScore` de las evaluaciones.
- La desviación estándar se calcula con la fórmula poblacional (no muestral).

**Dependencias:**
- Tabla `Evaluation` con `finalScore` y `status`.
- Tabla `Career` para agrupación por carrera.
- Librería de gráficos (Recharts o equivalente de shadcn/ui).

---

### HU-03: Ver distribución de estados

**Como** evaluador administrativo
**Quiero** ver la distribución de estados de las evaluaciones en un gráfico visual
**Para** identificar rápidamente cuántas evaluaciones están en cada estado y detectar cuellos de botella

**Criterios de Aceptación:**
1. Se muestra un gráfico circular (donut chart) con los estados posibles: COMPLETADA, REPROBADA, PENDIENTE.
2. Cada segmento tiene un color distintivo: verde para completada, rojo para reprobada, amarillo para pendiente.
3. Al pasar el cursor sobre un segmento, se muestra el porcentaje y la cantidad absoluta.
4. Debajo del gráfico se muestra una leyenda con los colores y etiquetas.
5. Si no hay evaluaciones, se muestra un mensaje "Sin evaluaciones registradas".

**Flujo Principal:**
1. El usuario visualiza el panel de control.
2. El sistema consulta los estados de todas las evaluaciones.
3. Se calculan los conteos por estado.
4. Se renderiza el gráfico de donut con la distribución.

**Reglas de Negocio:**
- Los estados válidos son: `COMPLETADA`, `REPROBADA`, `PENDIENTE`.
- Los porcentajes se calculan sobre el total de evaluaciones.
- Si un estado no tiene evaluaciones, no se muestra su segmento en el gráfico.

**Dependencias:**
- Tabla `Evaluation` con campo `status`.
- Librería de gráficos (Recharts o equivalente).

---

## Etapa 2: Gestión de Carreras

---

### HU-04: Listar carreras

**Como** evaluador administrativo
**Quiero** ver una lista de todas las carreras registradas en el sistema
**Para** tener visibilidad de los programas académicos que están siendo evaluados

**Criterios de Aceptación:**
1. Se muestra una tabla o lista con todas las carreras registradas.
2. Cada fila muestra: código de la carrera, nombre, cantidad de cursos asociados, estado (activa/inactiva).
3. La lista es ordenable por nombre y código.
4. Se puede filtrar la lista por nombre usando un campo de búsqueda.
5. Cada fila tiene un botón de acción para ver el perfil de egreso y otro para editar.
6. Si no hay carreras, se muestra un estado vacío con un botón para crear la primera carrera.

**Flujo Principal:**
1. El usuario navega a la sección de Gestión de Carreras.
2. El sistema consulta la tabla `Career` incluyendo el conteo de cursos relacionados.
3. Se renderiza la tabla con las carreras y sus datos agregados.
4. El usuario puede filtrar u ordenar la lista interactivamente.

**Reglas de Negocio:**
- Solo se muestran carreras activas por defecto; existe un toggle para ver inactivas.
- El código de carrera es único e inmutable una vez creado.
- El conteo de cursos incluye tanto cursos activos como inactivos.

**Dependencias:**
- Tabla `Career` con campos `code`, `name`, `status`.
- Tabla `Course` con relación a `Career`.

---

### HU-05: Ver perfil de egreso de una carrera

**Como** evaluador administrativo
**Quiero** consultar el perfil de egreso de una carrera específica
**Para** comprender las competencias esperadas de los egresados y alinear las evaluaciones con dichas competencias

**Criterios de Aceptación:**
1. Al seleccionar una carrera, se abre una vista detallada con el perfil de egreso.
2. Se muestra el nombre y código de la carrera en la cabecera.
3. El perfil de egreso se presenta como una lista de competencias o declaraciones de resultado.
4. Cada competencia puede tener descriptores o sub-competencias expandibles.
5. Se muestra la malla curricular asociada (año de la malla).
6. Se listan los cursos vinculados a la carrera con sus respectivos semestres.

**Flujo Principal:**
1. El usuario hace clic en "Ver perfil" de una carrera en la lista.
2. El sistema consulta la carrera, su perfil de egreso y sus cursos.
3. Se renderiza la vista detallada del perfil de egreso.
4. El usuario puede expandir cada competencia para ver detalles.

**Reglas de Negocio:**
- El perfil de egreso es un campo de texto estructurado (o JSON) asociado a la carrera.
- Si la carrera no tiene perfil de egreso definido, se muestra un mensaje indicando que debe configurarse.

**Dependencias:**
- Tabla `Career` con campo `graduateProfile` (texto/JSON).
- Tabla `Course` con relación a `Career` y campo `semester`.

---

### HU-06: Crear carrera

**Como** evaluador administrativo
**Quiero** crear una nueva carrera en el sistema
**Para** incorporar un programa académico al proceso de evaluación de acreditación

**Criterios de Aceptación:**
1. Existe un botón "Nueva Carrera" que abre un formulario modal o página dedicada.
2. El formulario solicita: código de carrera (obligatorio, único), nombre (obligatorio), descripción (opcional), perfil de egreso (opcional), año de malla curricular (obligatorio).
3. El código de carrera se valida en tiempo real para evitar duplicados.
4. Al guardar exitosamente, la carrera aparece en la lista y se muestra un toast de confirmación.
5. Si hay errores de validación, se resaltan los campos con mensajes de error específicos.
6. El botón "Cancelar" cierra el formulario sin guardar.

**Flujo Principal:**
1. El usuario hace clic en "Nueva Carrera".
2. Se abre el formulario de creación.
3. El usuario completa los campos requeridos.
4. El sistema valida los datos en tiempo real.
5. El usuario hace clic en "Guardar".
6. El sistema persiste la carrera y muestra confirmación.

**Reglas de Negocio:**
- El código de carrera debe ser único en el sistema.
- El código no puede contener espacios ni caracteres especiales (solo alfanuméricos y guiones).
- El nombre no puede exceder los 200 caracteres.
- El año de malla debe ser un año válido (entre 2000 y el año actual + 1).
- La carrera se crea con estado "activa" por defecto.

**Dependencias:**
- Tabla `Career` con campos `code`, `name`, `description`, `graduateProfile`, `curriculumYear`, `status`.

---

### HU-07: Actualizar carrera

**Como** evaluador administrativo
**Quiero** actualizar los datos de una carrera existente
**Para** mantener la información del programa académico al día con cambios curriculares o correcciones

**Criterios de Aceptación:**
1. Desde la lista de carreras, el usuario puede hacer clic en "Editar" para abrir un formulario precargado.
2. El formulario muestra los datos actuales de la carrera y permite editar: nombre, descripción, perfil de egreso, año de malla, estado.
3. El código de carrera NO es editable (es inmutable).
4. Al guardar, se muestra un toast de confirmación y la lista se actualiza.
5. Si se desactiva una carrera, se muestra un diálogo de confirmación advirtiendo que no estará disponible para nuevas evaluaciones.

**Flujo Principal:**
1. El usuario selecciona "Editar" en la fila de una carrera.
2. Se abre el formulario con los datos actuales.
3. El usuario modifica los campos deseados.
4. El usuario hace clic en "Guardar".
5. El sistema valida y persiste los cambios.
6. Se muestra confirmación y la vista se actualiza.

**Reglas de Negocio:**
- El código de carrera es inmutable después de la creación.
- Si la carrera tiene evaluaciones asociadas, no se puede eliminar (solo desactivar).
- Si la carrera tiene evaluaciones en estado PENDIENTE, se advierte al desactivar.

**Dependencias:**
- Tabla `Career` con campos editables.
- Tabla `Evaluation` para verificar dependencias.

---

### HU-08: Eliminar carrera

**Como** evaluador administrativo
**Quiero** eliminar una carrera del sistema
**Para** remover programas académicos que ya no son relevantes o fueron registrados por error

**Criterios de Aceptación:**
1. Desde la lista de carreras, el usuario puede seleccionar "Eliminar" en una carrera.
2. Se muestra un diálogo de confirmación con el nombre de la carrera.
3. Si la carrera tiene evaluaciones o cursos asociados, se muestra una advertencia y el botón de eliminación se deshabilita, sugiriendo desactivar en su lugar.
4. Si la carrera no tiene dependencias, se elimina correctamente y se muestra toast de confirmación.
5. Tras la eliminación, la carrera desaparece de la lista.

**Flujo Principal:**
1. El usuario selecciona "Eliminar" en una carrera.
2. El sistema verifica si la carrera tiene evaluaciones o cursos asociados.
3. Si tiene dependencias: se muestra advertencia y se bloquea la eliminación.
4. Si no tiene dependencias: se muestra diálogo de confirmación.
5. El usuario confirma la eliminación.
6. El sistema elimina la carrera y muestra confirmación.

**Reglas de Negocio:**
- No se puede eliminar una carrera con evaluaciones asociadas (en cualquier estado).
- No se puede eliminar una carrera con cursos asociados.
- La eliminación es permanente (no hay papelera de reciclaje).
- Se recomienda desactivar la carrera como alternativa a la eliminación.

**Dependencias:**
- Tabla `Career` con relación a `Course` y `Evaluation`.

---

## Etapa 3: Gestión de Cursos y Secciones

---

### HU-09: Listar cursos con su contexto curricular

**Como** evaluador administrativo
**Quiero** ver una lista de cursos con su información curricular contextual
**Para** comprender la ubicación de cada curso dentro de la malla curricular de su carrera

**Criterios de Aceptación:**
1. Se muestra una tabla con los cursos registrados.
2. Cada fila incluye: código del curso, nombre, carrera a la que pertenece, semestre en la malla, cantidad de secciones activas.
3. La tabla es filtrable por carrera y por semestre.
4. La tabla es ordenable por nombre, código y semestre.
5. Se puede buscar cursos por nombre o código.
6. Si no hay cursos, se muestra un estado vacío con botón para crear el primer curso.

**Flujo Principal:**
1. El usuario navega a la sección de Gestión de Cursos.
2. El sistema consulta la tabla `Course` con las relaciones a `Career` y `Section`.
3. Se renderiza la tabla con los datos de cada curso.
4. El usuario puede filtrar, ordenar y buscar.

**Reglas de Negocio:**
- Cada curso pertenece a exactamente una carrera.
- El semestre indica la posición del curso en la malla (1-10 típicamente).
- Un curso puede tener cero o más secciones.

**Dependencias:**
- Tabla `Course` con campos `code`, `name`, `semester`, `careerId`.
- Tabla `Career` para mostrar nombre de la carrera.
- Tabla `Section` para conteo de secciones.

---

### HU-10: Ver secciones de un curso

**Como** evaluador administrativo
**Quiero** ver las secciones asociadas a un curso específico
**Para** conocer los grupos en que se imparte el curso y su docente responsable

**Criterios de Aceptación:**
1. Al seleccionar un curso, se expande o navega a una vista con sus secciones.
2. Cada sección muestra: número o identificador de sección, nombre del docente, año y semestre académico, cantidad de estudiantes, cantidad de evaluaciones realizadas.
3. Las secciones se agrupan por año y semestre.
4. Se puede filtrar por año y semestre.
5. Desde la vista de sección se puede iniciar una nueva evaluación.

**Flujo Principal:**
1. El usuario selecciona un curso de la lista.
2. El sistema consulta las secciones del curso.
3. Se renderiza la lista de secciones agrupadas por periodo académico.
4. El usuario puede filtrar y seleccionar una sección para ver más detalles o iniciar evaluación.

**Reglas de Negocio:**
- Una sección pertenece a exactamente un curso y un periodo académico (año + semestre).
- El identificador de sección es único dentro de un curso y periodo.
- La cantidad de estudiantes es informativa y se define al momento de crear la sección.

**Dependencias:**
- Tabla `Section` con campos `code`, `professor`, `year`, `semester`, `studentCount`, `courseId`.
- Tabla `Evaluation` para conteo de evaluaciones por sección.

---

### HU-11: Crear curso

**Como** evaluador administrativo
**Quiero** crear un nuevo curso en el sistema
**Para** incorporar una asignatura a la malla curricular de una carrera para su evaluación

**Criterios de Aceptación:**
1. Existe un botón "Nuevo Curso" que abre un formulario.
2. El formulario solicita: código del curso (obligatorio, único), nombre (obligatorio), carrera (selector desplegable, obligatorio), semestre en la malla (obligatorio), descripción (opcional).
3. El código se valida en tiempo real para evitar duplicados.
4. Al guardar, el curso aparece en la lista y se muestra toast de confirmación.
5. El formulario permite crear inmediatamente una sección para el curso recién creado.

**Flujo Principal:**
1. El usuario hace clic en "Nuevo Curso".
2. Se abre el formulario de creación.
3. El usuario completa los campos.
4. El sistema valida los datos.
5. El usuario guarda el curso.
6. El sistema persiste y muestra confirmación.
7. Opcionalmente, el usuario puede crear una sección asociada.

**Reglas de Negocio:**
- El código de curso debe ser único en todo el sistema.
- El semestre debe ser un número entero positivo (típicamente entre 1 y 10).
- La carrera seleccionada debe existir y estar activa.

**Dependencias:**
- Tabla `Course` con campos `code`, `name`, `semester`, `careerId`, `description`.
- Tabla `Career` para el selector.

---

### HU-12: Crear sección

**Como** evaluador administrativo
**Quiero** crear una sección para un curso existente
**Para** registrar un grupo específico de estudiantes que será evaluado en un periodo académico determinado

**Criterios de Aceptación:**
1. Desde la vista de secciones de un curso, existe un botón "Nueva Sección".
2. El formulario solicita: identificador de sección (obligatorio), docente (obligatorio), año (obligatorio), semestre (obligatorio, 1 o 2), cantidad de estudiantes (obligatorio, entero positivo).
3. El año y semestre se pre-llenan con el periodo actual.
4. Al guardar, la sección aparece en la lista y se muestra toast de confirmación.
5. Se valida que no exista otra sección con el mismo identificador en el mismo curso y periodo.

**Flujo Principal:**
1. El usuario navega a las secciones de un curso.
2. Hace clic en "Nueva Sección".
3. Completa el formulario.
4. El sistema valida los datos.
5. El usuario guarda la sección.
6. El sistema persiste y muestra confirmación.

**Reglas de Negocio:**
- El identificador de sección debe ser único dentro del mismo curso, año y semestre.
- El año debe ser un valor válido (entre 2000 y el año actual + 1).
- El semestre debe ser 1 o 2.
- La cantidad de estudiantes debe ser un entero mayor a 0.

**Dependencias:**
- Tabla `Section` con campos `code`, `professor`, `year`, `semester`, `studentCount`, `courseId`.
- Tabla `Course` para la relación.

---

## Etapa 4: Visualización de Rúbricas Versionadas

---

### HU-13: Listar rúbricas activas y cerradas

**Como** evaluador
**Quiero** ver una lista de todas las rúbricas disponibles, diferenciando las activas de las cerradas
**Para** identificar qué rúbricas puedo utilizar en una nueva evaluación y cuáles son versiones históricas

**Criterios de Aceptación:**
1. Se muestra una lista/tabla de rúbricas con: nombre, versión, estado (ACTIVA / CERRADA), fecha de creación, cantidad de criterios.
2. Existe un filtro toggle para ver solo activas, solo cerradas, o todas.
3. Las rúbricas activas tienen un indicador visual verde; las cerradas, gris.
4. Las rúbricas se pueden ordenar por fecha de creación o nombre.
5. Cada rúbrica muestra su versión (ej: v1, v2) para identificar versiones de la misma rúbrica.
6. Se puede expandir una rúbrica para ver su contenido completo.

**Flujo Principal:**
1. El usuario navega a la sección de Rúbricas.
2. El sistema consulta las rúbricas con sus criterios asociados.
3. Se renderiza la lista con filtros de estado.
4. El usuario puede filtrar y ordenar.

**Reglas de Negocio:**
- Solo puede haber una rúbrica activa por cada combinación de nombre/contexto.
- Una rúbrica cerrada no puede ser utilizada en nuevas evaluaciones pero se mantiene para referencia histórica.
- La versión se incrementa automáticamente al clonar una rúbrica.

**Dependencias:**
- Tabla `Rubric` con campos `name`, `version`, `status`, `createdAt`.
- Tabla `RubricCriteria` para conteo de criterios.

---

### HU-14: Expandir rúbrica para ver matriz de descriptores

**Como** evaluador
**Quiero** expandir una rúbrica para ver su matriz completa de criterios y descriptores por nivel
**Para** entender en detalle qué se evalúa y cómo se califica cada criterio en cada nivel

**Criterios de Aceptación:**
1. Al hacer clic en una rúbrica (o en un botón "Expandir"), se despliega la matriz completa.
2. La matriz muestra filas (criterios) y columnas (niveles 1-7).
3. Cada celda contiene el descriptor correspondiente al criterio y nivel.
4. Los descriptores se presentan como texto con bullets (items clave).
5. Se indica la ponderación de cada criterio en la primera columna.
6. Los items excluyentes (gatekeeper) se resaltan visualmente con un icono o badge.
7. La matriz es responsiva: en pantallas pequeñas se permite scroll horizontal.

**Flujo Principal:**
1. El usuario selecciona una rúbrica de la lista.
2. El sistema consulta los criterios y descriptores de la rúbrica.
3. Se renderiza la matriz con criterios en filas y niveles en columnas.
4. El usuario puede leer cada descriptor y revisar las ponderaciones.

**Reglas de Negocio:**
- Los niveles van del 1 al 7, donde 1 es el más bajo y 7 el más alto.
- La ponderación de todos los criterios debe sumar 100%.
- Un criterio excluyente (gatekeeper) se marca con un flag `isExcluding`.

**Dependencias:**
- Tabla `Rubric` con relación a `RubricCriteria`.
- Tabla `RubricCriteria` con campos `name`, `weight`, `isExcluding`, `type`.
- Tabla `RubricDescriptor` con campos `criteriaId`, `level`, `description`, `bullets`.

---

### HU-15: Cambiar contexto de carrera (ICI/IEI/ANONIMO)

**Como** evaluador
**Quiero** cambiar el contexto de carrera al visualizar una rúbrica
**Para** ver los descriptores específicos que aplican a cada carrera (ICI, IEI) o una versión genérica/anónima

**Criterios de Aceptación:**
1. Existe un selector de contexto de carrera en la vista de rúbrica.
2. Las opciones disponibles son: ICI (Ingeniería Civil Informática), IEI (Ingeniería de Ejecución Informática), ANÓNIMO (genérico).
3. Al cambiar el contexto, los descriptores se actualizan según la carrera seleccionada.
4. Si no hay descriptores específicos para la carrera, se muestra el descriptor genérico (fallback).
5. El selector mantiene su valor mientras se navega entre criterios de la misma rúbrica.
6. Se indica visualmente cuando un descriptor es específico de la carrera vs. genérico.

**Flujo Principal:**
1. El usuario visualiza la rúbrica expandida.
2. Selecciona un contexto de carrera en el selector.
3. El sistema consulta los descriptores para el contexto seleccionado.
4. Se actualiza la matriz con los descriptores correspondientes.
5. Si no hay descriptores específicos, se cargan los genéricos con indicador de fallback.

**Reglas de Negocio:**
- El contexto de carrera determina qué descriptor se muestra para cada par (criterio, nivel).
- La prioridad de búsqueda es: descriptor específico de la carrera > descriptor genérico.
- El contexto ANÓNIMO siempre muestra descriptores genéricos.
- Si se cambia de contexto, la selección no afecta evaluaciones ya realizadas.

**Dependencias:**
- Tabla `RubricDescriptor` con campo `careerContext` (ICI/IEI/GENERIC).
- Tabla `Career` para las opciones del selector.

---

### HU-16: Cambiar contexto de estudiantes (Genérico/1/2)

**Como** evaluador
**Quiero** cambiar el contexto de estudiantes al visualizar una rúbrica
**Para** ver descriptores específicos según el perfil de estudiante evaluado (genérico, estudiante tipo 1, estudiante tipo 2)

**Criterios de Aceptación:**
1. Existe un selector de contexto de estudiantes en la vista de rúbrica.
2. Las opciones disponibles son: Genérico, Estudiante 1, Estudiante 2.
3. Al cambiar el contexto, los descriptores se actualizan según el perfil seleccionado.
4. Si no hay descriptores específicos para el perfil de estudiante, se muestra el descriptor genérico (fallback).
5. El selector funciona en combinación con el selector de carrera (ambos contextos son ortogonales).
6. Se muestra indicador visual cuando se está usando un descriptor fallback.

**Flujo Principal:**
1. El usuario visualiza la rúbrica expandida.
2. Selecciona un contexto de estudiante en el selector.
3. El sistema consulta los descriptores para la combinación de carrera y estudiante seleccionados.
4. Se actualiza la matriz con los descriptores correspondientes.

**Reglas de Negocio:**
- La búsqueda de descriptores sigue esta prioridad: (carrera + estudiante) > (carrera + genérico) > (genérico + estudiante) > (genérico + genérico).
- El contexto de estudiante es independiente del contexto de carrera.
- Los perfiles de estudiante 1 y 2 representan tipos diferenciados dentro de una carrera.

**Dependencias:**
- Tabla `RubricDescriptor` con campos `careerContext`, `studentContext`.
- Lógica de fallback encadenado.

---

### HU-17: Ver fallback de descriptores cuando no hay coincidencia exacta

**Como** evaluador
**Quiero** ver el descriptor de fallback cuando no existe una coincidencia exacta para la combinación carrera/estudiante seleccionada
**Para** entender qué descriptor se aplicará y verificar que es apropiado para mi evaluación

**Criterios de Aceptación:**
1. Cuando el descriptor mostrado es un fallback (no coincide exactamente con la combinación seleccionada), se muestra un badge o indicador "Fallback" junto al descriptor.
2. Al hacer hover o clic en el indicador, se muestra un tooltip que indica qué combinación se buscó y cuál se está usando en su lugar.
3. Si el descriptor es una coincidencia exacta, no se muestra ningún indicador de fallback.
4. La lógica de fallback es transparente para el usuario: siempre se muestra algún descriptor, nunca queda vacío.

**Flujo Principal:**
1. El usuario selecciona una combinación de carrera y estudiante.
2. El sistema busca el descriptor exacto.
3. Si no existe, aplica la cadena de fallback.
4. Se muestra el descriptor encontrado con su indicador correspondiente.
5. El usuario puede ver qué fallback se aplicó al consultar el tooltip.

**Reglas de Negocio:**
- Cadena de fallback: (carrera + estudiante) → (carrera + genérico) → (genérico + estudiante) → (genérico + genérico).
- Siempre debe existir al menos el descriptor genérico + genérico para cada par (criterio, nivel).
- El fallback se calcula en tiempo de visualización, no se almacena.

**Dependencias:**
- Tabla `RubricDescriptor` con campos contextuales.
- Lógica de resolución de fallback.

---

### HU-18: Clonar rúbrica para nueva versión

**Como** evaluador administrativo
**Quiero** clonar una rúbrica existente para crear una nueva versión
**Para** actualizar los criterios o descriptores de una rúbrica manteniendo el historial de versiones anteriores

**Criterios de Aceptación:**
1. En la vista de una rúbrica (activa o cerrada), existe un botón "Clonar como nueva versión".
2. Al hacer clic, se crea una copia exacta de la rúbrica con versión incrementada (ej: v1 → v2).
3. La rúbrica original se marca como CERRADA automáticamente si estaba ACTIVA.
4. La nueva versión se crea en estado ACTIVA.
5. Se muestra un diálogo de confirmación indicando que la rúbrica original será cerrada.
6. La nueva versión hereda todos los criterios y descriptores de la original.
7. Tras la clonación, se puede editar la nueva versión antes de usarla en evaluaciones.

**Flujo Principal:**
1. El usuario visualiza una rúbrica y hace clic en "Clonar como nueva versión".
2. Se muestra un diálogo de confirmación.
3. El usuario confirma la clonación.
4. El sistema cierra la rúbrica original (si estaba activa).
5. El sistema crea una nueva rúbrica con versión incrementada y copia todos los criterios y descriptores.
6. Se muestra toast de confirmación con enlace a la nueva versión.

**Reglas de Negocio:**
- Solo puede haber una rúbrica activa por nombre; al clonar, la original se cierra.
- La versión se incrementa automáticamente en +1.
- Las evaluaciones existentes que referencian la rúbrica original no se ven afectadas.
- La nueva versión puede ser editada antes de ser utilizada.
- No se puede clonar una rúbrica que ya tiene una versión activa más reciente.

**Dependencias:**
- Tabla `Rubric` con campos `name`, `version`, `status`.
- Tabla `RubricCriteria` y `RubricDescriptor` para la copia.
- Transacción atómica para garantizar consistencia.

---

## Etapa 5: Consulta de Evaluaciones Históricas

---

### HU-19: Listar evaluaciones con filtros

**Como** evaluador
**Quiero** ver una lista de evaluaciones históricas con capacidad de filtrado
**Para** encontrar evaluaciones específicas y revisar resultados pasados

**Criterios de Aceptación:**
1. Se muestra una tabla con las evaluaciones realizadas.
2. Cada fila muestra: clave de evaluación, carrera, curso, sección, fecha, estado, nota final.
3. Existen filtros por: carrera, curso, estado (COMPLETADA/REPROBADA/PENDIENTE), rango de fechas, evaluador.
4. La tabla es paginada (10/25/50 por página).
5. Se puede ordenar por fecha, nota y estado.
6. Las evaluaciones reprobadas se resaltan visualmente en rojo.
7. Las evaluaciones pendientes se muestran con badge amarillo y botón para completar.

**Flujo Principal:**
1. El usuario navega a la sección de Evaluaciones.
2. El sistema consulta las evaluaciones con relaciones.
3. Se renderiza la tabla con filtros y paginación.
4. El usuario aplica filtros según necesidad.
5. La tabla se actualiza con los resultados filtrados.

**Reglas de Negocio:**
- Las evaluaciones se muestran ordenadas por fecha de creación descendente por defecto.
- Los filtros son acumulativos (AND lógico).
- La clave de evaluación es única y se genera al momento de crear la evaluación.

**Dependencias:**
- Tabla `Evaluation` con campos `key`, `status`, `finalScore`, `createdAt`, `evaluatorId`.
- Tabla `Career`, `Course`, `Section` para datos contextuales.
- Tabla `User` para el evaluador.

---

### HU-20: Expandir evaluación para ver puntajes detallados

**Como** evaluador
**Quiero** expandir una evaluación para ver los puntajes detallados por criterio
**Para** entender cómo se compone la nota final y qué criterios fortalecen o debilitan el resultado

**Criterios de Aceptación:**
1. Al hacer clic en una evaluación, se expande un panel detallado o se navega a una vista dedicada.
2. Se muestra una tabla con cada criterio evaluado: nombre, ponderación, calificación asignada, nota ponderada.
3. Se muestran los descriptores seleccionados para cada criterio.
4. Se indica claramente qué criterios son excluyentes (gatekeeper).
5. Se muestra la nota final calculada, el estado y la regla aplicada.
6. Si hay alertas (Gatekeeper, Cascada), se muestran destacadas.

**Flujo Principal:**
1. El usuario selecciona una evaluación de la lista.
2. El sistema consulta los puntajes detallados y los criterios asociados.
3. Se renderiza la vista detallada con la tabla de puntajes.
4. El usuario revisa la información por criterio.

**Reglas de Negocio:**
- La nota ponderada de cada criterio = calificación × ponderación.
- La suma de notas ponderadas constituye la nota base antes de aplicar reglas.
- Si se aplicó una regla de Gatekeeper o Cascada, se indica explícitamente.

**Dependencias:**
- Tabla `EvaluationScore` con campos `criteriaId`, `score`, `weightedScore`.
- Tabla `RubricCriteria` para nombres y ponderaciones.
- Tabla `Evaluation` para resultado final y regla aplicada.

---

### HU-21: Calcular resultado de evaluación pendiente

**Como** evaluador
**Quiero** calcular el resultado de una evaluación que está en estado pendiente
**Para** obtener la nota final y el estado de aprobación/reprobación de una evaluación que fue iniciada pero no calculada

**Criterios de Aceptación:**
1. Las evaluaciones en estado PENDIENTE muestran un botón "Calcular Resultado".
2. Al hacer clic, el sistema aplica las reglas de negocio (Ponderación Normal, Gatekeeper, Cascada) para obtener la nota final.
3. Se muestra el resultado en un diálogo: nota final, estado (COMPLETADA/REPROBADA), regla aplicada, alertas.
4. El estado de la evaluación cambia de PENDIENTE al resultado correspondiente.
5. Si faltan puntajes por asignar, se muestra un error indicando que no se puede calcular.

**Flujo Principal:**
1. El usuario identifica una evaluación pendiente en la lista.
2. Hace clic en "Calcular Resultado".
3. El sistema verifica que todos los criterios tengan puntaje asignado.
4. El sistema aplica las reglas de negocio y calcula la nota final.
5. Se muestra el resultado y se actualiza el estado de la evaluación.

**Reglas de Negocio:**
- No se puede calcular si algún criterio no tiene puntaje asignado.
- El cálculo aplica las reglas en orden: Gatekeeper → Cascada → Ponderación Normal.
- La nota final se clamp entre 1.0 y 7.0.
- Una vez calculada, la evaluación no puede volver a estado PENDIENTE.

**Dependencias:**
- Tabla `Evaluation` con campo `status`.
- Tabla `EvaluationScore` con puntajes.
- Lógica de cálculo con reglas de negocio.

---

### HU-22: Ver alertas (Gatekeeper, Cascada)

**Como** evaluador
**Quiero** ver las alertas generadas por las reglas de Gatekeeper y Cascada en una evaluación
**Para** entender por qué una evaluación fue reprobada o tuvo una nota modificada, más allá de la ponderación simple

**Criterios de Aceptación:**
1. En la vista detallada de una evaluación, las alertas se muestran en un panel destacado.
2. Las alertas de tipo Gatekeeper se muestran en rojo con icono de exclamación, indicando el criterio excluyente y su calificación.
3. Las alertas de tipo Cascada se muestran en naranja con icono de advertencia, indicando el criterio metodológico bajo y si fue compensado.
4. Cada alerta incluye: tipo, criterio involucrado, calificación obtenida, umbral definido, efecto en la nota.
5. Si no hay alertas, se muestra un mensaje "Sin alertas".
6. Las alertas son informativas y no editables.

**Flujo Principal:**
1. El usuario abre el detalle de una evaluación.
2. El sistema identifica las alertas asociadas a la evaluación.
3. Se renderiza el panel de alertas con la información correspondiente.
4. El usuario revisa las alertas y su impacto en el resultado.

**Reglas de Negocio:**
- Una alerta Gatekeeper se genera cuando un criterio excluyente tiene calificación < 4.0.
- Una alerta Cascada se genera cuando un criterio metodológico tiene calificación < 4.0 pero existe compensación.
- Las alertas se calculan y almacenan al momento de calcular el resultado de la evaluación.
- Las alertas no se pueden modificar manualmente.

**Dependencias:**
- Tabla `EvaluationAlert` con campos `type`, `criteriaId`, `threshold`, `actualScore`, `effect`.
- Tabla `RubricCriteria` con campo `isExcluding` y `isMethodological`.
- Lógica de generación de alertas.

---

### HU-23: Ver desglose de nota ponderada

**Como** evaluador
**Quiero** ver el desglose detallado de cómo se calcula la nota ponderada de una evaluación
**Para** verificar la transparencia del cálculo y entender la contribución de cada criterio al resultado final

**Criterios de Aceptación:**
1. En la vista detallada de la evaluación, se muestra una sección "Desglose de Nota".
2. Para cada criterio se muestra: nombre del criterio, ponderación (%), calificación asignada (1-7), nota ponderada (calificación × ponderación / 100).
3. Se muestra una fila de subtotal con la suma de notas ponderadas (nota base).
4. Se muestra la regla aplicada y el ajuste realizado (si aplica).
5. Se muestra la nota final después del ajuste y clamping.
6. El desglose se presenta en formato de tabla y opcionalmente como gráfico de barras apiladas.

**Flujo Principal:**
1. El usuario abre el detalle de una evaluación completada.
2. Navega a la sección "Desglose de Nota".
3. El sistema calcula y muestra el desglose paso a paso.
4. El usuario puede revisar cada componente del cálculo.

**Reglas de Negocio:**
- Nota ponderada por criterio = (calificación × ponderación) / 100.
- Nota base = suma de todas las notas ponderadas.
- Nota final = aplicar regla (Gatekeeper/Cascada/Ponderación Normal) + clamp [1.0, 7.0].
- Los decimales se manejan con precisión de 2 lugares.

**Dependencias:**
- Tabla `EvaluationScore` con `score` y `weightedScore`.
- Tabla `RubricCriteria` con `weight`.
- Tabla `Evaluation` con `finalScore`, `appliedRule`.

---

## Etapa 6: Nueva Evaluación — Paso 1: Contexto

---

### HU-24: Ingresar evaluador (usuario)

**Como** evaluador
**Quiero** ingresar mi identificación como evaluador al iniciar una nueva evaluación
**Para** registrar quién realiza la evaluación y mantener la trazabilidad del proceso

**Criterios de Aceptación:**
1. En el Paso 1 de nueva evaluación, existe un campo para ingresar el evaluador.
2. El campo puede ser un selector de usuario registrado o un campo de texto libre para evaluadores externos.
3. Si el usuario está autenticado, el campo se pre-llena con su nombre.
4. El campo es obligatorio para continuar al siguiente paso.
5. Se muestra validación si el campo está vacío al intentar continuar.

**Flujo Principal:**
1. El usuario inicia una nueva evaluación.
2. Se muestra el formulario del Paso 1.
3. El campo evaluador se pre-llena si el usuario está autenticado.
4. El usuario confirma o modifica el evaluador.
5. El sistema valida el campo antes de permitir continuar.

**Reglas de Negocio:**
- El evaluador es obligatorio.
- Si se usa selector de usuario, debe ser un usuario registrado en el sistema.
- Si se usa campo libre, se registra como evaluador externo.
- El evaluador se asocia a la evaluación y no se puede modificar después de creada.

**Dependencias:**
- Tabla `User` para el selector de usuarios.
- Tabla `Evaluation` con campo `evaluatorId` o `evaluatorName`.

---

### HU-25: Seleccionar malla curricular

**Como** evaluador
**Quiero** seleccionar la malla curricular correspondiente a la evaluación
**Para** contextualizar la evaluación dentro del plan de estudios vigente

**Criterios de Aceptación:**
1. En el Paso 1, existe un selector de malla curricular.
2. Las opciones se obtienen de las carreras registradas y sus años de malla.
3. El selector muestra: nombre de carrera + año de malla (ej: "ICI - Malla 2023").
4. La selección de malla filtra las carreras y cursos disponibles en pasos posteriores.
5. El campo es obligatorio.

**Flujo Principal:**
1. El usuario abre el selector de malla.
2. El sistema consulta las carreras con sus años de malla.
3. El usuario selecciona la malla correspondiente.
4. El sistema actualiza las opciones disponibles en los campos dependientes.

**Reglas de Negocio:**
- Cada malla está asociada a una carrera y un año.
- Solo se muestran mallas de carreras activas.
- La malla seleccionada determina los cursos disponibles para evaluación.

**Dependencias:**
- Tabla `Career` con campo `curriculumYear`.
- Selector dependiente en cascada con carrera.

---

### HU-26: Definir año y semestre

**Como** evaluador
**Quiero** definir el año y semestre académico de la evaluación
**Para** ubicar temporalmente la evaluación y asociarla al periodo correcto

**Criterios de Aceptación:**
1. En el Paso 1, existen campos para año y semestre.
2. El año se puede ingresar como número o seleccionar de un dropdown (años recientes).
3. El semestre se selecciona entre las opciones 1 y 2.
4. Por defecto, se sugiere el año y semestre actual.
5. Ambos campos son obligatorios.
6. El año debe ser un valor válido (no futuro ni anterior a 2000).

**Flujo Principal:**
1. El usuario completa los campos de año y semestre.
2. Los valores por defecto se pre-llenan con el periodo actual.
3. El usuario puede modificar si la evaluación corresponde a un periodo anterior.
4. El sistema valida los valores antes de continuar.

**Reglas de Negocio:**
- El año debe estar entre 2000 y el año actual + 1.
- El semestre solo puede ser 1 o 2.
- La combinación año + semestre se utiliza como parte de la clave de evaluación.

**Dependencias:**
- Campos de formulario con validación.
- Tabla `Evaluation` con campos `year`, `semester`.

---

### HU-27: Seleccionar carrera

**Como** evaluador
**Quiero** seleccionar la carrera a la que pertenece la evaluación
**Para** asociar la evaluación al programa académico correcto y activar los descriptores contextuales correspondientes

**Criterios de Aceptación:**
1. En el Paso 1, existe un selector de carrera.
2. Las opciones se cargan dinámicamente según la malla curricular seleccionada.
3. Si no se ha seleccionado malla, se muestran todas las carreras activas.
4. El selector muestra: código de carrera + nombre (ej: "ICI - Ingeniería Civil Informática").
5. La carrera seleccionada influye en los descriptores de la rúbrica (contexto de carrera).
6. El campo es obligatorio.

**Flujo Principal:**
1. El usuario selecciona la malla curricular.
2. El sistema filtra las carreras disponibles.
3. El usuario selecciona la carrera.
4. El sistema actualiza las opciones de cursos y el contexto de descriptores.

**Reglas de Negocio:**
- Solo se muestran carreras activas.
- La selección de carrera es persistente durante toda la evaluación.
- La carrera determina el contexto de descriptores en la rúbrica.

**Dependencias:**
- Tabla `Career` con campos `code`, `name`, `status`.
- Selector dependiente de malla curricular.

---

### HU-28: Definir cantidad de estudiantes

**Como** evaluador
**Quiero** definir la cantidad de estudiantes que serán evaluados
**Para** registrar el tamaño del grupo evaluado y contextualizar los resultados

**Criterios de Aceptación:**
1. En el Paso 1, existe un campo numérico para la cantidad de estudiantes.
2. El valor por defecto es 1.
3. El campo acepta números enteros positivos.
4. Se muestra validación si se ingresa un valor no numérico o menor a 1.
5. El campo es obligatorio.
6. La cantidad puede ser un estimado para evaluaciones de tipo genérico.

**Flujo Principal:**
1. El usuario ingresa la cantidad de estudiantes.
2. El sistema valida que sea un entero positivo.
3. El valor se almacena como parte del contexto de la evaluación.

**Reglas de Negocio:**
- La cantidad debe ser un entero mayor o igual a 1.
- Este valor es informativo y no afecta el cálculo de la nota.
- Si se selecciona una sección, este campo puede pre-llenarse con el valor de la sección.

**Dependencias:**
- Campo numérico con validación.
- Tabla `Evaluation` con campo `studentCount`.
- Tabla `Section` con campo `studentCount` para pre-llenado.

---

### HU-29: Previsualizar clave única de evaluación

**Como** evaluador
**Quiero** previsualizar la clave única que se asignará a la evaluación antes de crearla
**Para** verificar que los datos contextuales son correctos y la evaluación será identificable adecuadamente

**Criterios de Aceptación:**
1. En el Paso 1, se muestra un campo de previsualización de la clave de evaluación.
2. La clave se genera dinámicamente a partir de: código de carrera + año + semestre + código de sección + timestamp o correlativo.
3. La clave se actualiza en tiempo real conforme el usuario modifica los campos del contexto.
4. El formato de la clave es legible y consistente (ej: "ICI-2024-S1-SEC1-001").
5. La clave se marca como "preliminar" hasta que la evaluación sea creada.

**Flujo Principal:**
1. El usuario completa los campos del Paso 1.
2. El sistema genera la clave preliminar en tiempo real.
3. El usuario verifica la clave generada.
4. Si la clave no es la esperada, el usuario puede ajustar los campos.
5. Al crear la evaluación, la clave se confirma y se vuelve inmutable.

**Reglas de Negocio:**
- La clave debe ser única en el sistema.
- La clave se genera automáticamente; no es editable manualmente.
- El formato incluye componentes identificables (carrera, año, semestre, sección, correlativo).
- Una vez creada la evaluación, la clave no puede modificarse.

**Dependencias:**
- Tabla `Evaluation` con campo `key` (único).
- Lógica de generación de claves.
- Campos de contexto (carrera, año, semestre, sección).

---

## Etapa 7: Nueva Evaluación — Paso 2: Rúbrica

---

### HU-30: Seleccionar rúbrica activa

**Como** evaluador
**Quiero** seleccionar una rúbrica activa para mi evaluación
**Para** definir los criterios con los que se evaluará el desempeño estudiantil

**Criterios de Aceptación:**
1. En el Paso 2, se muestra un selector de rúbricas activas.
2. Solo se muestran rúbricas con estado ACTIVA.
3. Cada opción muestra: nombre de la rúbrica, versión y cantidad de criterios.
4. Al seleccionar una rúbrica, se cargan sus criterios y descriptores.
5. El selector es obligatorio para continuar.
6. Se muestra una vista previa resumida de la rúbrica seleccionada.

**Flujo Principal:**
1. El usuario accede al Paso 2 tras completar el Paso 1.
2. El sistema consulta las rúbricas activas.
3. El usuario selecciona una rúbrica.
4. El sistema carga los criterios y descriptores asociados.
5. Se muestra una vista previa de la rúbrica seleccionada.

**Reglas de Negocio:**
- Solo se pueden seleccionar rúbricas en estado ACTIVA.
- La rúbrica seleccionada determina los criterios y ponderaciones de la evaluación.
- Una vez seleccionada, no se puede cambiar la rúbrica en pasos posteriores (requiere reiniciar la evaluación).

**Dependencias:**
- Tabla `Rubric` con `status = 'ACTIVA'`.
- Tabla `RubricCriteria` y `RubricDescriptor` para la vista previa.

---

### HU-31: Ver criterios de evaluación con ponderaciones

**Como** evaluador
**Quiero** ver los criterios de evaluación con sus respectivas ponderaciones antes de comenzar a evaluar
**Para** entender qué aspectos se evaluarán y cuánto aporta cada uno al resultado final

**Criterios de Aceptación:**
1. Tras seleccionar una rúbrica, se muestra una lista de los criterios incluidos.
2. Cada criterio muestra: nombre, descripción breve, ponderación (%), tipo (normal/excluyente/metodológico).
3. Se muestra una barra de progreso visual que indica cómo se distribuyen las ponderaciones.
4. La suma total de ponderaciones debe ser 100% (se muestra advertencia si no lo es).
5. Los criterios excluyentes se resaltan con un icono de candado o badge "Gatekeeper".
6. Los criterios metodológicos se marcan con un badge específico.

**Flujo Principal:**
1. El usuario selecciona la rúbrica.
2. El sistema carga los criterios con sus ponderaciones.
3. Se renderiza la lista de criterios con la información completa.
4. El usuario revisa la distribución de ponderaciones antes de continuar.

**Reglas de Negocio:**
- La suma de ponderaciones de todos los criterios debe ser 100%.
- Si la suma no es 100%, se muestra un error y no se puede continuar.
- Los criterios excluyentes tienen un comportamiento especial en el cálculo (Gatekeeper).
- Los criterios metodológicos pueden activar la regla de Cascada.

**Dependencias:**
- Tabla `RubricCriteria` con `name`, `description`, `weight`, `isExcluding`, `isMethodological`.
- Validación de suma de ponderaciones.

---

### HU-32: Identificar items excluyentes (gatekeeper)

**Como** evaluador
**Quiero** identificar claramente qué items son excluyentes (gatekeeper) en la rúbrica seleccionada
**Para** ser consciente de que una calificación baja en estos items puede resultar en reprobación automática, independientemente de las otras calificaciones

**Criterios de Aceptación:**
1. Los criterios excluyentes se muestran con un indicador visual destacado (badge rojo "Excluyente" o icono de candado).
2. Al pasar el cursor sobre el indicador, se muestra un tooltip explicativo: "Un puntaje inferior a 4.0 en este criterio resultará en nota final 1.0, independientemente de las otras calificaciones".
3. Los criterios excluyentes se listan también en un recuadro resumen aparte, indicando el umbral (4.0).
4. Se muestra una advertencia general si la rúbrica contiene criterios excluyentes.

**Flujo Principal:**
1. El usuario visualiza los criterios de la rúbrica.
2. Los criterios excluyentes se destacan visualmente.
3. El usuario puede consultar el tooltip para entender la implicación.
4. El usuario revisa el resumen de criterios excluyentes antes de continuar.

**Reglas de Negocio:**
- Un criterio excluyente con calificación < 4.0 activa la regla Gatekeeper.
- La regla Gatekeeper reemplaza la nota final por 1.0, ignorando las otras calificaciones.
- Puede haber múltiples criterios excluyentes en una misma rúbrica.
- Basta con que un solo criterio excluyente esté bajo 4.0 para activar la regla.

**Dependencias:**
- Tabla `RubricCriteria` con campo `isExcluding = true`.
- Campo `gatekeeperThreshold` (por defecto 4.0).

---

## Etapa 8: Nueva Evaluación — Paso 3: Evaluación por Criterios

---

### HU-33: Ver item actual con su información (tipo, ponderación, excluyencia)

**Como** evaluador
**Quiero** ver la información completa del item/criterio actual que estoy evaluando
**Para** entender qué estoy evaluando, su importancia relativa y si tiene implicaciones excluyentes

**Criterios de Aceptación:**
1. Se muestra un panel principal con el nombre y descripción del criterio actual.
2. Se indica el tipo de criterio (Normal, Excluyente/Gatekeeper, Metodológico).
3. Se muestra la ponderación del criterio (porcentaje y representación visual).
4. Si es excluyente, se muestra el umbral y la advertencia correspondiente.
5. Se muestra el número de item actual y el total (ej: "Item 3 de 8").
6. La información es clara y está siempre visible durante la evaluación del item.

**Flujo Principal:**
1. El sistema presenta el primer criterio de la rúbrica.
2. Se muestra toda la información del criterio en el panel principal.
3. El evaluador revisa la información antes de asignar una calificación.
4. Tras calificar, el sistema avanza al siguiente item presentando su información.

**Reglas de Negocio:**
- Los items se presentan en el orden definido en la rúbrica.
- El evaluador no puede saltar items sin calificar (debe asignar un puntaje a cada uno).
- La información del item es de solo lectura durante la evaluación.

**Dependencias:**
- Tabla `RubricCriteria` con todos los campos informativos.
- Orden de presentación definido por campo `order` en la tabla.

---

### HU-34: Seleccionar calificación desde tarjetas de descriptores (niveles 1-7)

**Como** evaluador
**Quiero** seleccionar la calificación de un criterio haciendo clic en una tarjeta de descriptor (niveles 1-7)
**Para** asignar una calificación fundamentada al leer el descriptor que mejor describe el nivel de desempeño observado

**Criterios de Aceptación:**
1. Para cada criterio, se muestran **7 tarjetas clickeables** correspondientes a los niveles 1-7, dispuestas en un grid de 3 columnas en desktop (`md:grid-cols-3`) y 1 columna en móvil.
2. Cada tarjeta es un `motion.button` que muestra: **badge de nivel** (1-7), **etiqueta** (Insuficiente→Excelente), y **hasta 3 bullets** del descriptor con `line-clamp-2`. Si hay más de 3 bullets, muestra `+N más`.
3. Las tarjetas están ordenadas de menor (1) a mayor (7), de izquierda a derecha y de arriba abajo.
4. Al hacer **clic** en una tarjeta, se ejecuta `handleSelectNota(item.id, nivel)` que:
   - Actualiza el store: `store.setNuevaEvalNotas({ ...notas, [itemId]: nota })`
   - Marca el item como evaluado: `scoredItemIds.add(itemId)`
   - Programa auto-avance al siguiente item tras 350ms (ver HU-36)
5. La tarjeta seleccionada se destaca visualmente con: `ring-2 ring-offset-1 ring-[#E07A5F]`, fondo coloreado según nivel (`notaColors[nivel].bg`), borde coloreado (`notaColors[nivel].border`), y un icono `Check` en la esquina.
6. Se puede volver a hacer clic en otra tarjeta del mismo item para **cambiar la selección** en cualquier momento (no hay bloqueo).
7. Las tarjetas usan colores semánticos por nivel: 1=red, 2=orange, 3=amber, 4=yellow, 5=lime, 6=emerald, 7=verde (#81B29A).
8. Si no hay descriptor para un nivel, la tarjeta muestra `"Sin descriptor"` en itálica.
9. Cada tarjeta tiene `min-h-[100px]`, animación `whileHover={{ y: -1 }}` y `whileTap={{ scale: 0.97 }}`.
10. Los descriptores mostrados dependen del contexto de carrera y estudiante seleccionado, resueltos mediante `findDescriptor()` con cadena de fallback.

**Flujo Principal:**
1. El evaluador lee el criterio actual (nombre, tipo, ponderación, excluyencia).
2. Revisa las 7 tarjetas de descriptores, leyendo los bullets de cada nivel.
3. Compara el desempeño observado con los descriptores.
4. Hace clic en la tarjeta que mejor representa el nivel observado.
5. La tarjeta se destaca visualmente (ring, fondo, checkmark).
6. La nota se registra en el store y el item se marca como evaluado.
7. Tras 350ms, el sistema avanza automáticamente al siguiente item.

**Reglas de Negocio:**
- La calificación inicial al hacer clic en tarjeta es un **entero** entre 1 y 7.
- La selección es obligatoria para cada criterio (se requiere para avanzar al Paso 4).
- Se puede cambiar la selección haciendo clic en otra tarjeta o ajustando el slider.
- Los descriptores se resuelven por contexto: `findDescriptor(descriptores, notaNivel, ctxCarrera, cantidadEstudiantes)` con fallback.
- Si el item ya estaba evaluado, hacer clic en otra tarjeta actualiza la nota inmediatamente.

**Dependencias:**
- Modelo `DescriptorDesempeno` con campos `notaNivel`, `etiqueta`, `contextoCarrera`, `contextoEstudiantes`, `bulletPoints` (JSON array).
- Store: `nuevaEvalNotas` (Record<string, number>), `nuevaEvalCarreraId`, `nuevaEvalCantidadEstudiantes`.
- Función `findDescriptor()` con cadena de fallback.
- Función `notaColors` para mapeo de colores por nivel.

---

### HU-35: Ver bullets del descriptor en cada tarjeta de nivel

**Como** evaluador
**Quiero** ver los bullets (items clave) del descriptor dentro de cada tarjeta de nivel
**Para** comprender rápidamente lo que significa cada nivel sin necesidad de expandir nada

**Criterios de Aceptación:**
1. Cada tarjeta muestra los bullets del descriptor como texto con prefijo `•`, en tamaño `text-[11px]` con `line-clamp-2`.
2. Se muestran **máximo 3 bullets** por tarjeta. Si hay más, se muestra `+N más` en `text-[10px]` itálica.
3. Los bullets son específicos del contexto de carrera y estudiante seleccionado, obtenidos vía `findDescriptor()`.
4. Si no hay bullets definidos para un nivel (descriptor vacío), se muestra `"Sin descriptor"` en itálica.
5. Los bullets de la tarjeta seleccionada se muestran en `text-[#1A1A1A]/80`; los no seleccionados en `text-[#8A8578]`.

**Flujo Principal:**
1. El evaluador lee los bullets de cada tarjeta de nivel.
2. Compara los bullets con el desempeño observado.
3. Selecciona la tarjeta cuyos bullets mejor describen el desempeño.

**Reglas de Negocio:**
- Los bullets se almacenan como JSON array (`bulletPoints`) en la tabla `descriptores_desempeno`.
- Se parsean con `parseJsonSafe<string[]>(desc.bulletPoints, [])`.
- Si el array está vacío o el descriptor no existe, se muestra `"Sin descriptor"`.
- No existe funcionalidad de hover-expand ni scroll dentro de la tarjeta; el contenido se trunca con `line-clamp-2`.

**Dependencias:**
- Modelo `DescriptorDesempeno.bulletPoints` (JSON string → string[]).
- Contexto de evaluación (carrera, cantidad estudiantes) para resolver descriptores.

---

### HU-36: Auto-avance al siguiente item tras selección de tarjeta

**Como** evaluador
**Quiero** que el sistema avance automáticamente al siguiente item después de seleccionar una calificación
**Para** agilizar el proceso de evaluación sin necesidad de clics adicionales

**Criterios de Aceptación:**
1. Al hacer clic en una tarjeta, se ejecuta `handleSelectNota()` que programa un `setTimeout(() => setCurrentItemIdx(currentIdx + 1), 350)`.
2. El delay es de **350ms** — suficiente para que el evaluador vea la confirmación visual (tarjeta destacada) antes de la transición.
3. El auto-avance **solo ocurre si el item actual no es el último** (`currentIdx < sortedItems.length - 1`).
4. Si es el último item, **no hay auto-avance al Paso 4**. El evaluador permanece en el Paso 3 y debe hacer clic en "Continuar" manualmente.
5. No existe configuración para desactivar el auto-avance; siempre está activo.
6. No existe botón "Deshacer" ni mecanismo de cancelación del auto-avance.
7. Si el evaluador navega manualmente a otro item durante los 350ms (ej: clic en indicador de progreso), el `setCurrentItemIdx` del timeout puede sobreescribir la navegación manual.

**Flujo Principal:**
1. El evaluador hace clic en una tarjeta de descriptor.
2. La tarjeta se destaca visualmente confirmando la selección.
3. La nota se registra en `store.nuevaEvalNotas` y el item se marca en `scoredItemIds`.
4. Tras 350ms, el sistema cambia `currentItemIdx` al siguiente item.
5. La columna izquierda se actualiza mostrando el nuevo item con sus 7 tarjetas.
6. El proceso se repite hasta llegar al último item.

**Reglas de Negocio:**
- El auto-avance es incondicional: no se puede desactivar.
- El delay es fijo en 350ms (no configurable).
- Si el evaluador cambia la selección del mismo item antes de los 350ms, el auto-avance ya está programado y se ejecutará igual.
- El auto-avance NO navega al Paso 4 automáticamente al completar el último item.

**Dependencias:**
- Estado local `currentItemIdx` y `scoredItemIds` en `NuevaEvalTab`.
- Store: `nuevaEvalNotas` para registrar la calificación.
- `sortedItems` para determinar el índice del siguiente item.

---

### HU-37: Ajustar notas con sliders en panel de resultados acumulados

**Como** evaluador
**Quiero** ajustar las calificaciones usando sliders en el panel derecho de resultados acumulados
**Para** refinar las calificaciones de forma precisa (incluyendo valores decimales) sin necesidad de volver a hacer clic en las tarjetas

**Criterios de Aceptación:**
1. En desktop, existe un **panel derecho** (`lg:col-span-2`) que muestra los resultados acumulados, **sticky** en la vista con `sticky top-20`, altura máxima `max-h-[calc(100vh-8rem)]`.
2. En móvil, el panel aparece debajo de las tarjetas como una sección separada.
3. **Todos los items** (evaluados y pendientes) se muestran en el panel, dentro de un `ScrollArea` envuelto en un `div.relative.flex-1.min-h-0`.
4. Cada item muestra: icono de estado (✓ evaluado / ○ pendiente), nombre, icono Shield si es excluyente, nota ponderada, nota actual, y un **slider**.
5. El slider usa el componente `Slider` de shadcn/ui con: `min=1`, `max=7`, **`step=0.5`** (no 0.1), thumb `bg-[#E07A5F]` de 12px.
6. Al mover el slider, se ejecuta `onValueChange` que:
   - Actualiza el store: `store.setNuevaEvalNotas({ ...notas, [item.id]: v })`
   - Si el item no estaba evaluado, lo marca: `scoredItemIds.add(item.id)`
7. La nota estimada en el footer se **recalcula en tiempo real** con cada cambio de slider.
8. Los items evaluados muestran un resumen del descriptor: `notaLabels[round(nota)] — etiqueta` + máx 2 bullets.
9. Los items pendientes se muestran con `opacity-60`, slider en posición 4.0 (default).
10. Hacer clic en cualquier item del panel derecho navega a ese item: `setCurrentItemIdx(idx)`.
11. El item actualmente visible en la columna izquierda se destaca en el panel derecho con `border-[#E07A5F]/40 bg-[#FAF9F6] shadow-sm`.

**Flujo Principal:**
1. El evaluador selecciona una calificación haciendo clic en una tarjeta (columna izquierda).
2. El resultado aparece inmediatamente en el panel derecho con el slider en la posición correspondiente.
3. Si desea refinar, mueve el slider a un valor decimal (ej: 4.5, 5.5).
4. La nota estimada se actualiza en tiempo real en el footer del panel.
5. El evaluador puede hacer clic en cualquier item del panel derecho para navegar a él.
6. Repite el proceso para todos los items.

**Reglas de Negocio:**
- El slider permite valores **decimales con granularidad 0.5** (ej: 4.0, 4.5, 5.0, 5.5...), a diferencia de las tarjetas que solo asignan enteros.
- Mover el slider marca automáticamente el item como evaluado (no requiere clic en tarjeta).
- El ajuste por slider **sobreescribe** la selección de tarjeta para ese item.
- Los items no evaluados asumen nota 4.0 por defecto para el cálculo de la nota estimada.
- La nota ponderada se calcula como `Math.round(nota * ponderacion * 100) / 100`.

**Dependencias:**
- Store: `nuevaEvalNotas`, `nuevaEvalCantidadEstudiantes`.
- Estado local: `scoredItemIds`, `currentItemIdx`.
- Componente `Slider` de shadcn/ui.
- Componente `ScrollArea` de shadcn/ui para contener los items con scroll.

---

### HU-38: Navegar entre items mediante indicadores de progreso y clic en panel derecho

**Como** evaluador
**Quiero** navegar entre los items de evaluación usando los indicadores de progreso y haciendo clic en items del panel derecho
**Para** ir a un item específico sin tener que pasar por todos los intermedios

**Criterios de Aceptación:**
1. Debajo de las tarjetas de descriptores (columna izquierda) hay una barra de navegación con:
   - Botón "Atrás" → `setNuevaEvalStep(2)` (vuelve al Paso 2)
   - **Indicadores circulares**: un punto por cada item, con estados:
     - Item actual: `bg-[#E07A5F]` con ancho expandido `w-5`
     - Item evaluado: `bg-[#81B29A]` tamaño `w-2 h-2`
     - Item pendiente: `bg-[#E5E0D8]` tamaño `w-2 h-2`
   - Hacer clic en un círculo → `setCurrentItemIdx(idx)`
   - Botón previo (ChevronLeft) → `setCurrentItemIdx(currentIdx - 1)`, solo visible si `currentIdx > 0`
   - Botón siguiente (ArrowRight) → `setCurrentItemIdx(currentIdx + 1)`, solo visible si `currentIdx < length - 1`, **deshabilitado** si el item actual no está evaluado
2. En el panel derecho, hacer clic en cualquier item → `setCurrentItemIdx(idx)` — esto navega al item correspondiente en la columna izquierda.

**Flujo Principal:**
1. El evaluador identifica items pendientes (gris) y completados (verde) en los indicadores.
2. Hace clic en un indicador o en un item del panel derecho para navegar.
3. El sistema presenta el item seleccionado con sus 7 tarjetas de descriptores.
4. El evaluador puede revisar o modificar la calificación (tarjeta o slider).

**Reglas de Negocio:**
- Se puede navegar libremente entre items ya evaluados y pendientes mediante los círculos.
- El botón "siguiente" (flecha derecha) está deshabilitado si el item actual no ha sido evaluado.
- La navegación no elimina las calificaciones ya asignadas.
- No existe indicador visual de excluyencia en los círculos de navegación.

**Dependencias:**
- Estado local: `currentItemIdx`, `scoredItemIds`.
- `sortedItems` para determinar el orden de items.

---

### HU-39: Ver nota estimada en tiempo real

**Como** evaluador
**Quiero** ver la nota estimada actualizada en tiempo real mientras asigno calificaciones
**Para** tener una idea inmediata del resultado que obtendrá la evaluación

**Criterios de Aceptación:**
1. En el **footer del panel derecho** (sección `shrink-0` debajo del ScrollArea), se muestra un componente "Nota estimada".
2. La nota se **recalcula instantáneamente** al cambiar cualquier calificación (tarjeta o slider).
3. Se muestra el valor numérico con 2 decimales: `Math.round(totalPond * 100) / 100`.
4. El cálculo es: `totalPond = Σ(notaAsignada × ponderacion)` para todos los items, donde items no evaluados asumen nota 4.0.
5. Junto a la nota se muestra un **indicador de estado**:
   - Si `hasExcluyenteBajo` (algún item excluyente con nota ≤ 3): `AlertTriangle` + "Gatekeeper" en color `text-[#E07A5F]`
   - Si `totalPond >= 4` (sin excluyente bajo): `CheckCircle2` + "Aprobación" en `text-[#81B29A]`
   - Si `totalPond < 4` (sin excluyente bajo): `XCircle` + "Reprobación" en `text-[#E07A5F]`
6. La nota estimada es **preliminar** — el cálculo final (con reglas Gatekeeper, Cascada y clamping) se realiza en el backend al crear la evaluación.
7. El indicador Gatekeeper del panel derecho compara con umbral `≤ 3` (no `< 4`), lo cual es más estricto que la regla real del backend (`< 4.0`).

**Flujo Principal:**
1. El evaluador asigna una calificación a un item (tarjeta o slider).
2. El store se actualiza con la nueva nota.
3. React re-renderiza el componente de nota estimada con el nuevo cálculo.
4. El evaluador observa el impacto de cada calificación en el resultado.

**Reglas de Negocio:**
- El cálculo del panel es una **estimación simplificada** (suma ponderada). No aplica la regla Gatekeeper real del backend (que forzaría nota 1.0), solo muestra un indicador visual.
- Si un item no tiene calificación, se asume 4.0 para el cálculo estimado.
- El cálculo final real (con estrategias Gatekeeper/Cascada/Normal) se ejecuta en el backend al llamar `POST /api/evaluaciones/calcular`.

**Dependencias:**
- Store: `nuevaEvalNotas`.
- `sortedItems` con `ponderacion` y `esExcluyente` de cada item.
- Lógica de cálculo de nota con reglas de negocio.
- Componente visual de nota estimada.

---

### HU-40: Ver indicador de gatekeeper cuando item excluyente está bajo umbral

**Como** evaluador
**Quiero** ver un indicador de alerta cuando un item excluyente tiene calificación baja
**Para** ser consciente de que la evaluación podría resultar en reprobación automática si no se mejora esa calificación

**Criterios de Aceptación:**
1. En el footer del panel derecho, cuando algún item con `esExcluyente=true` tiene nota ≤ 3, se muestra `AlertTriangle` + "Gatekeeper" en color `text-[#E07A5F]`.
2. **Nota importante**: El umbral del indicador en el frontend es `≤ 3` (nota ≤ 3.0), mientras que la regla real del backend Gatekeeper es `< 4.0`. El indicador frontend es una advertencia temprana, no el cálculo oficial.
3. La nota estimada en el frontend **no se fuerza a 1.0** — solo muestra la suma ponderada real. La forzadura a 1.0 ocurre solo en el backend al calcular (`EvaluacionEstandarStrategy`).
4. No se especifica qué item activó el Gatekeeper en el indicador del panel derecho (solo muestra el icono general).
5. El indicador desaparece si todos los items excluyentes suben de 3.0.
6. En el item header (columna izquierda), si el item está evaluado, se muestra "Evaluado con nota X" con color verde; no hay indicador Gatekeeper específico por item en la columna izquierda.

**Flujo Principal:**
1. El evaluador asigna una calificación ≤ 3.0 a un criterio excluyente (ej: nota 3.0 o menos).
2. El panel derecho detecta `hasExcluyenteBajo` y muestra `AlertTriangle` + "Gatekeeper".
3. La nota estimada muestra la suma ponderada real (no 1.0).
4. El evaluador puede ajustar la calificación (tarjeta o slider) para subir el item excluyente sobre 3.0.

**Reglas de Negocio:**
- El indicador frontend usa umbral `≤ 3` (diferente del backend que usa `< 4.0`).
- El indicador es **visual/informativo** — no modifica la nota estimada.
- La regla Gatekeeper real (nota final = 1.0) se aplica solo en el backend al crear la evaluación.
- Si hay múltiples items excluyentes bajo el umbral, el indicador es único (no discrimina cuáles).

**Dependencias:**
- Store: `nuevaEvalNotas`.
- `sortedItems` con `esExcluyente` de cada item.
- Cálculo `hasExcluyenteBajo` en el footer del panel derecho.

---

### HU-41: Ver indicador de aprobación/reprobación en tiempo real

**Como** evaluador
**Quiero** ver un indicador claro de aprobación o reprobación mientras evalúo
**Para** saber de un vistazo si, con las calificaciones actuales, el resultado sería aprobatorio o reprobatorio

**Criterios de Aceptación:**
1. En el footer del panel derecho, junto a la nota estimada, se muestra un indicador de estado:
   - `CheckCircle2` + "Aprobación" en `text-[#81B29A]` si `totalPond >= 4` y no hay Gatekeeper.
   - `XCircle` + "Reprobación" en `text-[#E07A5F]` si `totalPond < 4` y no hay Gatekeeper.
   - `AlertTriangle` + "Gatekeeper" en `text-[#E07A5F]` si hay algún excluyente bajo (prioridad sobre los otros).
2. El indicador se actualiza en **tiempo real** con cada cambio de calificación.
3. No existe indicador de "Cascada" en el frontend del Paso 3. La regla de Cascada solo se evalúa en el backend.
4. No se muestra texto "APROBADO" ni "REPROBADO" en mayúsculas — se usan las etiquetas "Aprobación", "Reprobación" o "Gatekeeper".

**Flujo Principal:**
1. El evaluador asigna calificaciones (tarjeta o slider).
2. El sistema recalcula la nota estimada y el indicador de estado.
3. Se muestra el indicador correspondiente: Aprobación / Reprobación / Gatekeeper.
4. El indicador cambia dinámicamente según las calificaciones.

**Reglas de Negocio:**
- El indicador Gatekeeper tiene **prioridad** sobre Aprobación/Reprobación.
- Aprobación: suma ponderada ≥ 4.0 sin items excluyentes bajos.
- Reprobación: suma ponderada < 4.0 sin items excluyentes bajos.
- Gatekeeper: al menos un item excluyente con nota ≤ 3.0 (umbral frontend).
- Estos indicadores son **estimaciones visuales** — el resultado oficial se calcula en el backend.

**Dependencias:**
- Store: `nuevaEvalNotas`.
- `sortedItems` con `ponderacion` y `esExcluyente` de cada item.

---

## Etapa 9: Nueva Evaluación — Paso 4: Revisar y Calcular

---

### HU-42: Revisar resumen de evaluación

**Como** evaluador
**Quiero** revisar un resumen completo de la evaluación antes de calcular el resultado final
**Para** verificar que todos los datos son correctos y las calificaciones asignadas reflejan mi evaluación

**Criterios de Aceptación:**
1. Se muestra un resumen con toda la información de contexto: evaluador, carrera, curso, sección, año, semestre, cantidad de estudiantes, rúbrica utilizada.
2. Se muestra la clave de evaluación generada.
3. Se listan todos los criterios con sus calificaciones asignadas y descriptores seleccionados.
4. Se indica la nota estimada con el estado de aprobación/reprobación.
5. Se muestran las alertas activas (Gatekeeper, Cascada) si las hay.
6. Existe un botón "Editar" que permite volver a pasos anteriores para corregir datos.

**Flujo Principal:**
1. El evaluador completa todos los items de calificación.
2. El sistema presenta el resumen completo de la evaluación.
3. El evaluador revisa los datos de contexto y las calificaciones.
4. Si encuentra errores, puede navegar al paso correspondiente para corregir.
5. Si todo es correcto, procede a calcular el resultado.

**Reglas de Negocio:**
- No se puede calcular el resultado si hay items sin calificar.
- El resumen muestra la nota estimada, que puede diferir de la nota final si se aplican reglas.
- Los datos de contexto son editables solo volviendo al Paso 1.

**Dependencias:**
- Estado completo de la evaluación (contexto + calificaciones).
- Tabla `RubricCriteria` y `RubricDescriptor` para los descriptores seleccionados.
- Cálculo de nota estimada.

---

### HU-43: Ver tabla de puntajes asignados

**Como** evaluador
**Quiero** ver una tabla detallada con los puntajes asignados a cada criterio
**Para** tener una visión consolidada de todas las calificaciones y sus contribuciones a la nota final

**Criterios de Aceptación:**
1. Se muestra una tabla con columnas: Criterio, Ponderación (%), Calificación (1-7), Nota Ponderada, Tipo (Normal/Excluyente/Metodológico).
2. Los criterios excluyentes se resaltan en la tabla.
3. Se muestra una fila de total con la nota base (suma de notas ponderadas).
4. Se muestra la nota final estimada con la regla aplicada.
5. Las celdas con calificaciones bajas (< 4.0) se resaltan en rojo.
6. La tabla es clara y fácil de escanear visualmente.

**Flujo Principal:**
1. El evaluador accede al Paso 4.
2. El sistema genera la tabla de puntajes con las calificaciones asignadas.
3. El evaluador revisa la tabla completa.
4. Identifica criterios con calificaciones bajas o alertas.

**Reglas de Negocio:**
- La nota ponderada por criterio = (calificación × ponderación) / 100.
- La nota base = suma de notas ponderadas.
- La nota final puede diferir de la base según la regla aplicada.
- Se muestran dos decimales en todos los cálculos.

**Dependencias:**
- Estado de evaluación con calificaciones.
- Tabla `RubricCriteria` con ponderaciones y tipos.
- Cálculos de nota ponderada.

---

### HU-44: Crear evaluación y calcular resultado

**Como** evaluador
**Quiero** crear la evaluación y calcular el resultado final
**Para** confirmar la evaluación y obtener la nota definitiva con el estado correspondiente

**Criterios de Aceptación:**
1. Existe un botón "Crear Evaluación y Calcular" en el Paso 4.
2. Al hacer clic, se muestra un diálogo de confirmación: "¿Confirma que desea crear esta evaluación? La acción no se puede deshacer."
3. Tras confirmar, el sistema persiste la evaluación con todos sus datos.
4. El sistema aplica las reglas de negocio y calcula la nota final.
5. Se muestra el resultado final en pantalla: nota, estado, regla aplicada, alertas.
6. Tras la creación, no se pueden modificar las calificaciones (solo se puede crear una nueva evaluación).

**Flujo Principal:**
1. El evaluador revisa el resumen y la tabla de puntajes.
2. Hace clic en "Crear Evaluación y Calcular".
3. Confirma en el diálogo.
4. El sistema persiste la evaluación y calcula el resultado.
5. Se muestra el resultado final.
6. Se habilita la opción de ver la evaluación en el historial o iniciar una nueva.

**Reglas de Negocio:**
- La evaluación se crea con estado COMPLETADA o REPROBADA según el resultado.
- La nota final se calcula aplicando las reglas en orden: Gatekeeper → Cascada → Ponderación Normal.
- La nota final se clampa entre 1.0 y 7.0.
- Una vez creada, la evaluación es inmutable (no se pueden modificar calificaciones).
- Se genera un registro de auditoría con timestamp y evaluador.

**Dependencias:**
- Transacción de base de datos para crear `Evaluation` + `EvaluationScore` + `EvaluationAlert`.
- Lógica de cálculo con todas las reglas de negocio.
- Tabla `Evaluation` con `finalScore`, `status`, `appliedRule`.

---

### HU-45: Ver resultado final con nota, estado, regla aplicada y alertas

**Como** evaluador
**Quiero** ver el resultado final de la evaluación con toda la información relevante
**Para** conocer el desenlace completo de la evaluación, incluyendo la nota, el estado, la regla que se aplicó y las alertas generadas

**Criterios de Aceptación:**
1. Tras crear la evaluación, se muestra una pantalla de resultado.
2. Se muestra la nota final en grande (ej: "5.2") con indicador de color (rojo/amarillo/verde).
3. Se muestra el estado: "COMPLETADA" (aprobado) o "REPROBADA" con badge de color.
4. Se muestra la regla aplicada: "Ponderación Normal", "Gatekeeper", o "Cascada".
5. Se muestran las alertas generadas (si las hay) con detalle del criterio y calificación.
6. Se muestra un botón "Ver Detalle Completo" que navega a la evaluación en el historial.
7. Se muestra un botón "Nueva Evaluación" para reiniciar el proceso.
8. Se puede descargar o imprimir el resultado (futuro).

**Flujo Principal:**
1. El evaluador confirma la creación de la evaluación.
2. El sistema calcula y persiste el resultado.
3. Se muestra la pantalla de resultado final.
4. El evaluador revisa la nota, estado, regla y alertas.
5. Puede ver el detalle completo o iniciar una nueva evaluación.

**Reglas de Negocio:**
- La pantalla de resultado muestra los datos calculados de forma definitiva.
- Si se aplicó Gatekeeper: nota = 1.0, estado = REPROBADA, se muestra alerta Gatekeeper.
- Si se aplicó Cascada: nota ajustada según compensación, se muestra alerta Cascada.
- Si se aplicó Ponderación Normal: nota = suma ponderada (clamped), sin alertas especiales.

**Dependencias:**
- Tabla `Evaluation` con resultado final.
- Tabla `EvaluationAlert` con alertas generadas.
- Tabla `EvaluationScore` con puntajes detallados.
- Componente visual de resultado final.

---

## Etapa 10: Estrategia de Evaluación (Reglas de Negocio)

---

### HU-46: Regla de Ponderación Normal (suma ponderada)

**Como** sistema
**Quiero** calcular la nota final de una evaluación usando la regla de ponderación normal (suma ponderada) cuando no se activan reglas especiales
**Para** obtener un resultado justo que refleje la contribución proporcional de cada criterio al desempeño general

**Criterios de Aceptación:**
1. La regla se aplica cuando ningún criterio excluyente está bajo 4.0 y no se activa la regla de Cascada.
2. La nota final = Σ(calificación_i × ponderación_i / 100) para todos los criterios.
3. La nota final se clamp entre 1.0 y 7.0.
4. El resultado se almacena con `appliedRule = "PONDERACION_NORMAL"`.
5. El estado es COMPLETADA si la nota ≥ 4.0, REPROBADA si < 4.0.
6. No se generan alertas especiales bajo esta regla.

**Flujo Principal:**
1. El sistema recibe las calificaciones de todos los criterios.
2. Verifica que ningún criterio excluyente esté bajo 4.0.
3. Verifica que no se active la regla de Cascada.
4. Calcula la suma ponderada.
5. Aplica clamping [1.0, 7.0].
6. Determina el estado según la nota.
7. Almacena el resultado con la regla aplicada.

**Reglas de Negocio:**
- Nota base = Σ(score_i × weight_i / 100).
- Nota final = max(1.0, min(7.0, nota_base)).
- Aprobado si nota_final ≥ 4.0.
- Reprobado si nota_final < 4.0.
- Los decimales se redondean a 2 lugares.

**Dependencias:**
- Tabla `EvaluationScore` con calificaciones.
- Tabla `RubricCriteria` con ponderaciones.
- Función de cálculo con clamping.

---

### HU-47: Regla Gatekeeper (item excluyente < 4.0 → nota 1.0)

**Como** sistema
**Quiero** aplicar la regla Gatekeeper cuando un criterio excluyente tiene calificación inferior a 4.0
**Para** garantizar que el incumplimiento de criterios críticos resulte en reprobación automática, reflejando la importancia de esos aspectos fundamentales

**Criterios de Aceptación:**
1. La regla se activa cuando cualquier criterio con `isExcluding = true` tiene calificación < 4.0.
2. Al activarse, la nota final se establece en 1.0, independientemente de las otras calificaciones.
3. El estado es REPROBADA.
4. Se genera una alerta de tipo Gatekeeper indicando el criterio y la calificación.
5. El resultado se almacena con `appliedRule = "GATEKEEPER"`.
6. Si múltiples criterios excluyentes están bajo 4.0, se generan múltiples alertas.
7. La regla tiene prioridad sobre la Ponderación Normal y la Cascada.

**Flujo Principal:**
1. El sistema recibe las calificaciones de todos los criterios.
2. Identifica criterios excluyentes con calificación < 4.0.
3. Si encuentra al menos uno, activa la regla Gatekeeper.
4. Establece la nota final en 1.0.
5. Genera alertas para cada criterio excluyente bajo el umbral.
6. Almacena el resultado con la regla aplicada y las alertas.

**Reglas de Negocio:**
- Nota final = 1.0 (sin importar las otras calificaciones).
- Estado = REPROBADA.
- El umbral por defecto es 4.0, pero puede configurarse por criterio.
- La regla Gatekeeper tiene la máxima prioridad en el cálculo.
- Basta un solo criterio excluyente bajo el umbral para activar la regla.

**Dependencias:**
- Tabla `RubricCriteria` con `isExcluding` y `gatekeeperThreshold`.
- Tabla `EvaluationScore` con calificaciones.
- Tabla `EvaluationAlert` para registrar alertas.

---

### HU-48: Regla de Cascada (item metodológico bajo pero compensado)

**Como** sistema
**Quiero** aplicar la regla de Cascada cuando un criterio metodológico tiene calificación baja pero puede ser compensado por buen desempeño en otros criterios
**Para** reconocer que una debilidad metodológica puede ser mitigada por fortalezas en otros aspectos, sin ignorar la alerta

**Criterios de Aceptación:**
1. La regla se evalúa cuando un criterio con `isMethodological = true` tiene calificación < 4.0.
2. Si la nota base (suma ponderada sin ajuste) es ≥ 4.0, se considera que hay compensación.
3. Con compensación: la nota final se calcula como nota_base - penalización (ej: -0.5 puntos).
4. Si la nota ajustada sigue ≥ 4.0, el estado es COMPLETADA con alerta de Cascada.
5. Si la nota ajustada cae < 4.0, el estado es REPROBADA con alerta de Cascada.
6. Si no hay compensación (nota base < 4.0), se aplica Ponderación Normal (sin penalización adicional).
7. Se genera una alerta de tipo Cascada indicando el criterio metodológico y la penalización.
8. El resultado se almacena con `appliedRule = "CASCADA"`.

**Flujo Principal:**
1. El sistema recibe las calificaciones de todos los criterios.
2. Verifica que no se active el Gatekeeper (prioridad superior).
3. Identifica criterios metodológicos con calificación < 4.0.
4. Calcula la nota base (suma ponderada).
5. Si hay criterios metodológicos bajos y nota base ≥ 4.0, aplica compensación.
6. Calcula la nota ajustada (nota base - penalización).
7. Determina el estado según la nota ajustada.
8. Genera alertas de Cascada.
9. Almacena el resultado.

**Reglas de Negocio:**
- La penalización por Cascada es configurable (por defecto 0.5 puntos).
- La regla de Cascada solo aplica si no se activó el Gatekeeper.
- La nota ajustada se clamp entre 1.0 y 7.0.
- Si la nota base ya es < 4.0, no se aplica penalización adicional (ya está reprobado).
- El estado "COMPLETADA con compensación" se refleja en la alerta de Cascada.
- Prioridad de reglas: Gatekeeper > Cascada > Ponderación Normal.

**Dependencias:**
- Tabla `RubricCriteria` con `isMethodological`.
- Tabla `EvaluationScore` con calificaciones.
- Configuración de penalización por Cascada.
- Tabla `EvaluationAlert` para registrar alertas.

---

### HU-49: Cálculo de nota final con clamping [1.0, 7.0]

**Como** sistema
**Quiero** asegurar que la nota final de cualquier evaluación esté siempre dentro del rango [1.0, 7.0]
**Para** mantener la consistencia del sistema de calificación chileno y evitar resultados fuera de escala

**Criterios de Aceptación:**
1. Toda nota final se clamp entre 1.0 (mínimo) y 7.0 (máximo).
2. Si la suma ponderada resulta en un valor < 1.0, la nota final es 1.0.
3. Si la suma ponderada resulta en un valor > 7.0, la nota final es 7.0.
4. El clamping se aplica DESPUÉS de cualquier ajuste de regla (Gatekeeper, Cascada).
5. La nota final siempre se presenta con 1 decimal (redondeo estándar).
6. Se registra si el clamping fue aplicado (nota original vs. nota clampada).

**Flujo Principal:**
1. El sistema calcula la nota base o ajustada según las reglas.
2. Aplica clamping: nota_final = max(1.0, min(7.0, nota_calculada)).
3. Redondea a 1 decimal.
4. Almacena la nota final y el indicador de clamping (si aplica).

**Reglas de Negocio:**
- Rango válido: [1.0, 7.0].
- El redondeo es estándar (0.05 → 0.1, 0.04 → 0.0).
- La regla Gatekeeper siempre resulta en 1.0 (ya está dentro del rango).
- No se pueden generar notas negativas ni mayores a 7.0 bajo ninguna circunstancia.

**Dependencias:**
- Función de clamping en la lógica de cálculo.
- Configuración de rango (podría ser parametrizable en el futuro).

---

## Etapa 11: Análisis de Rendimiento

---

### HU-50: Ver análisis por curso

**Como** evaluador administrativo
**Quiero** ver un análisis de rendimiento por curso
**Para** identificar qué cursos tienen mejor o peor desempeño en las evaluaciones y tomar medidas correctivas

**Criterios de Aceptación:**
1. Se muestra una vista de análisis con una lista de cursos que tienen evaluaciones.
2. Cada curso muestra: nombre, promedio de notas, nota máxima, nota mínima, cantidad de evaluaciones, tasa de aprobación.
3. Los cursos se pueden ordenar por promedio, tasa de aprobación o cantidad de evaluaciones.
4. Se muestra un gráfico de barras comparativo entre cursos (promedio de notas).
5. Los cursos con promedio bajo (< 4.0) se resaltan en rojo.
6. Se puede filtrar por carrera, año y semestre.
7. Al hacer clic en un curso, se puede ver el análisis detallado de sus items.

**Flujo Principal:**
1. El usuario navega a la sección de Análisis de Rendimiento.
2. El sistema agrega los datos de evaluaciones por curso.
3. Se calculan las métricas (promedio, máx, mín, tasa de aprobación).
4. Se renderiza la lista y el gráfico comparativo.
5. El usuario filtra y ordena según su necesidad.

**Reglas de Negocio:**
- Solo se consideran evaluaciones con estado COMPLETADA o REPROBADA (no pendientes).
- La tasa de aprobación = (evaluaciones aprobadas / total evaluaciones) × 100.
- El promedio se calcula sobre `finalScore` de las evaluaciones.
- Un curso debe tener al menos 1 evaluación para aparecer en el análisis.

**Dependencias:**
- Tabla `Evaluation` con `finalScore`, `status`, `courseId`.
- Tabla `Course` para nombres y datos.
- Librería de gráficos para la visualización comparativa.

---

### HU-51: Consultar items críticos

**Como** evaluador administrativo
**Quiero** consultar los items/criterios más críticos del sistema
**Para** identificar qué criterios tienen las calificaciones más bajas en promedio y requieren atención prioritaria

**Criterios de Aceptación:**
1. Se muestra una lista de criterios ordenados por promedio de calificación (de menor a mayor).
2. Cada criterio muestra: nombre, rúbrica a la que pertenece, promedio de calificación, porcentaje de veces que estuvo bajo 4.0, indicador de excluyencia.
3. Los criterios con promedio < 4.0 se marcan como "Críticos" en rojo.
4. Los criterios con promedio entre 4.0 y 5.0 se marcan como "En observación" en amarillo.
5. Los criterios con promedio ≥ 5.0 se marcan como "Adecuados" en verde.
6. Se puede filtrar por carrera y por rúbrica.
7. Se muestra el porcentaje de activaciones de Gatekeeper y Cascada por criterio.

**Flujo Principal:**
1. El usuario navega a la sección de Items Críticos dentro del Análisis.
2. El sistema agrega los puntajes por criterio a través de todas las evaluaciones.
3. Se calculan los promedios y porcentajes.
4. Se renderiza la lista ordenada con indicadores de criticidad.
5. El usuario filtra y analiza los resultados.

**Reglas de Negocio:**
- El promedio se calcula sobre todas las evaluaciones completadas que usan el criterio.
- El porcentaje bajo 4.0 = (calificaciones < 4.0 / total de calificaciones) × 100.
- Un criterio es "Crítico" si su promedio es < 4.0.
- Un criterio es "En observación" si su promedio está entre 4.0 y 5.0.
- Los criterios excluyentes con alta tasa de activación de Gatekeeper son especialmente críticos.

**Dependencias:**
- Tabla `EvaluationScore` con `score` y `criteriaId`.
- Tabla `RubricCriteria` para nombres y tipos.
- Tabla `Evaluation` para filtrar por estado y carrera.

---

### HU-52: Ver tasa de aprobación

**Como** evaluador administrativo
**Quiero** ver la tasa de aprobación global y por desgloses
**Para** entender el nivel general de cumplimiento de los estándares de acreditación

**Criterios de Aceptación:**
1. Se muestra la tasa de aprobación global: (evaluaciones COMPLETADAS / total evaluaciones) × 100%.
2. Se muestra la tasa de aprobación por carrera.
3. Se muestra la tasa de aprobación por semestre/año.
4. Se muestra la tasa de aprobación por curso.
5. Las tasas se presentan en tarjetas numéricas y en gráficos de barras.
6. Se incluye una línea base de referencia (ej: 70% como objetivo de acreditación).
7. Las tasas por debajo de la línea base se resaltan en rojo.

**Flujo Principal:**
1. El usuario navega a la sección de Tasa de Aprobación.
2. El sistema calcula las tasas a nivel global, por carrera, por periodo y por curso.
3. Se renderizan las tarjetas y gráficos.
4. El usuario revisa y compara con la línea base.

**Reglas de Negocio:**
- Tasa de aprobación = (evaluaciones con nota ≥ 4.0 y sin Gatekeeper) / total × 100.
- Solo se consideran evaluaciones con estado COMPLETADA o REPROBADA.
- La línea base de referencia es configurable (por defecto 70%).
- Una evaluación con Gatekeeper activo siempre cuenta como reprobada, independientemente de la nota base.

**Dependencias:**
- Tabla `Evaluation` con `finalScore`, `status`, `appliedRule`.
- Tabla `Career`, `Course` para desgloses.
- Configuración de línea base.

---

### HU-53: Ver recomendaciones del sistema

**Como** evaluador administrativo
**Quiero** ver recomendaciones generadas por el sistema basadas en el análisis de rendimiento
**Para** recibir orientación accionable sobre qué áreas requieren intervención y qué medidas sugerir

**Criterios de Aceptación:**
1. Se muestra un panel de recomendaciones generado automáticamente.
2. Las recomendaciones se basan en los datos de evaluaciones: items críticos, tasas de aprobación bajas, activaciones frecuentes de Gatekeeper/Cascada.
3. Cada recomendación incluye: título, descripción del problema detectado, gravedad (alta/media/baja), acción sugerida, datos que respaldan la recomendación.
4. Las recomendaciones se ordenan por gravedad (alta primero).
5. Se muestran categorías de recomendaciones: "Criterios Críticos", "Cursos con Bajo Rendimiento", "Alertas Frecuentes", "Tendencias Negativas".
6. Las recomendaciones se recalculan cada vez que se accede al panel (no se almacenan en caché largo).

**Flujo Principal:**
1. El usuario navega a la sección de Recomendaciones.
2. El sistema analiza los datos de evaluaciones y calcula métricas de rendimiento.
3. Genera recomendaciones basadas en reglas predefinidas.
4. Se renderiza el panel de recomendaciones ordenado por gravedad.
5. El usuario revisa las recomendaciones y las acciones sugeridas.

**Reglas de Negocio:**
- Las recomendaciones se generan con las siguientes reglas:
  - Si un criterio tiene promedio < 4.0: "Revisar el criterio [X] — promedio de [Y] está bajo el umbral de aprobación".
  - Si un curso tiene tasa de aprobación < 70%: "El curso [X] tiene una tasa de aprobación de [Y]%, por debajo del objetivo del 70%".
  - Si un criterio excluyente activa Gatekeeper en > 30% de las evaluaciones: "Alta frecuencia de Gatekeeper en [X] — considerar refuerzo en este aspecto".
  - Si la tasa de aprobación general es < 70%: "La tasa de aprobación general ([X]%) está por debajo del objetivo de acreditación".
  - Si un criterio metodológico activa Cascada frecuentemente: "Frecuente compensación por Cascada en [X] — revisar metodología del curso".
- La gravedad se determina automáticamente:
  - Alta: tasa de aprobación < 50% o Gatekeeper en > 50% de evaluaciones.
  - Media: tasa de aprobación entre 50% y 70% o promedio de criterio < 4.0.
  - Baja: tendencias negativas o criterios en observación.
- Se requieren al menos 3 evaluaciones para generar recomendaciones significativas.

**Dependencias:**
- Tabla `Evaluation` con datos agregados.
- Tabla `EvaluationScore` para análisis por criterio.
- Tabla `EvaluationAlert` para frecuencia de alertas.
- Tabla `RubricCriteria` para tipos de criterios.
- Motor de reglas para la generación de recomendaciones.

---

## Resumen de Historias de Usuario

| # | Código | Título | Etapa |
|---|--------|--------|-------|
| 1 | HU-01 | Ver resumen del sistema | Panel de Control |
| 2 | HU-02 | Consultar estadísticas de evaluaciones | Panel de Control |
| 3 | HU-03 | Ver distribución de estados | Panel de Control |
| 4 | HU-04 | Listar carreras | Gestión de Carreras |
| 5 | HU-05 | Ver perfil de egreso de una carrera | Gestión de Carreras |
| 6 | HU-06 | Crear carrera | Gestión de Carreras |
| 7 | HU-07 | Actualizar carrera | Gestión de Carreras |
| 8 | HU-08 | Eliminar carrera | Gestión de Carreras |
| 9 | HU-09 | Listar cursos con su contexto curricular | Gestión de Cursos y Secciones |
| 10 | HU-10 | Ver secciones de un curso | Gestión de Cursos y Secciones |
| 11 | HU-11 | Crear curso | Gestión de Cursos y Secciones |
| 12 | HU-12 | Crear sección | Gestión de Cursos y Secciones |
| 13 | HU-13 | Listar rúbricas activas y cerradas | Visualización de Rúbricas |
| 14 | HU-14 | Expandir rúbrica para ver matriz de descriptores | Visualización de Rúbricas |
| 15 | HU-15 | Cambiar contexto de carrera (ICI/IEI/ANONIMO) | Visualización de Rúbricas |
| 16 | HU-16 | Cambiar contexto de estudiantes (Genérico/1/2) | Visualización de Rúbricas |
| 17 | HU-17 | Ver fallback de descriptores cuando no hay coincidencia exacta | Visualización de Rúbricas |
| 18 | HU-18 | Clonar rúbrica para nueva versión | Visualización de Rúbricas |
| 19 | HU-19 | Listar evaluaciones con filtros | Consulta de Evaluaciones |
| 20 | HU-20 | Expandir evaluación para ver puntajes detallados | Consulta de Evaluaciones |
| 21 | HU-21 | Calcular resultado de evaluación pendiente | Consulta de Evaluaciones |
| 22 | HU-22 | Ver alertas (Gatekeeper, Cascada) | Consulta de Evaluaciones |
| 23 | HU-23 | Ver desglose de nota ponderada | Consulta de Evaluaciones |
| 24 | HU-24 | Ingresar evaluador (usuario) | Nueva Evaluación — Paso 1 |
| 25 | HU-25 | Seleccionar malla curricular | Nueva Evaluación — Paso 1 |
| 26 | HU-26 | Definir año y semestre | Nueva Evaluación — Paso 1 |
| 27 | HU-27 | Seleccionar carrera | Nueva Evaluación — Paso 1 |
| 28 | HU-28 | Definir cantidad de estudiantes | Nueva Evaluación — Paso 1 |
| 29 | HU-29 | Previsualizar clave única de evaluación | Nueva Evaluación — Paso 1 |
| 30 | HU-30 | Seleccionar rúbrica activa | Nueva Evaluación — Paso 2 |
| 31 | HU-31 | Ver criterios de evaluación con ponderaciones | Nueva Evaluación — Paso 2 |
| 32 | HU-32 | Identificar items excluyentes (gatekeeper) | Nueva Evaluación — Paso 2 |
| 33 | HU-33 | Ver item actual con su información | Nueva Evaluación — Paso 3 |
| 34 | HU-34 | Seleccionar calificación desde tarjetas de descriptores | Nueva Evaluación — Paso 3 |
| 35 | HU-35 | Ver descriptor con bullets para cada nivel | Nueva Evaluación — Paso 3 |
| 36 | HU-36 | Auto-avance al siguiente item tras selección | Nueva Evaluación — Paso 3 |
| 37 | HU-37 | Ajustar notas con sliders en panel de resultados acumulados | Nueva Evaluación — Paso 3 |
| 38 | HU-38 | Navegar entre items mediante indicadores de progreso | Nueva Evaluación — Paso 3 |
| 39 | HU-39 | Ver nota estimada en tiempo real | Nueva Evaluación — Paso 3 |
| 40 | HU-40 | Ver indicador de gatekeeper cuando item excluyente está bajo 4.0 | Nueva Evaluación — Paso 3 |
| 41 | HU-41 | Ver indicador de aprobación/reprobación | Nueva Evaluación — Paso 3 |
| 42 | HU-42 | Revisar resumen de evaluación | Nueva Evaluación — Paso 4 |
| 43 | HU-43 | Ver tabla de puntajes asignados | Nueva Evaluación — Paso 4 |
| 44 | HU-44 | Crear evaluación y calcular resultado | Nueva Evaluación — Paso 4 |
| 45 | HU-45 | Ver resultado final con nota, estado, regla aplicada y alertas | Nueva Evaluación — Paso 4 |
| 46 | HU-46 | Regla de Ponderación Normal (suma ponderada) | Estrategia de Evaluación |
| 47 | HU-47 | Regla Gatekeeper (item excluyente < 4.0 → nota 1.0) | Estrategia de Evaluación |
| 48 | HU-48 | Regla de Cascada (item metodológico bajo pero compensado) | Estrategia de Evaluación |
| 49 | HU-49 | Cálculo de nota final con clamping [1.0, 7.0] | Estrategia de Evaluación |
| 50 | HU-50 | Ver análisis por curso | Análisis de Rendimiento |
| 51 | HU-51 | Consultar items críticos | Análisis de Rendimiento |
| 52 | HU-52 | Ver tasa de aprobación | Análisis de Rendimiento |
| 53 | HU-53 | Ver recomendaciones del sistema | Análisis de Rendimiento |

---

> **Total**: 53 historias de usuario cubriendo 11 etapas funcionales del sistema EvalUA.
> Cada historia es trazable a componentes de UI, APIs y modelos de datos específicos.
