# Escribir los casos de prueba: numeración, campos e índice

Referencia de `test-define`. Leer en el Paso 3, **antes de redactar el primer `TC-XXX`**, y en el Paso 4 al escribir el índice. También la usan los flujos de sincronización y de actualización para los campos que tocan.

## Numeración y nombres de archivo

> Reglas comunes de identificadores y secuenciales: [`${PLUGIN_ROOT}/references/artifacts.md`](../../../references/artifacts.md). Lo específico de los TC:

- **Sin tracker externo vinculado**: el secuencial `XXX` (tres dígitos: 001, 002, …) es por artefacto padre, siguiendo el orden criterio-a-criterio (happy → error → límite). Si la carpeta `test-cases/` ya existe con TCs previos, leer los archivos presentes, determinar el número más alto y continuar desde el siguiente. El escaneo se hace sobre el `test-cases/` del padre **realmente resuelto**, no sobre una ruta activa que se dé por vacía sin haberla comprobado: si el padre no aparece ahí, la regla de artefacto archivado ya obligó a parar (ver [Selección del artefacto](../SKILL.md#selección-del-artefacto)). Reiniciar en `001` dentro de una carpeta recién creada porque «no había nada» duplicaría identificadores.
- **Con la integración activa**: `XXX` es el identificador que asigna ese proveedor al work item «Test Case» creado; siempre con mínimo tres dígitos (`7` → `007`); el resto de su formato lo define el archivo de referencia del proveedor. Ver [Resolución de la integración con el gestor de proyectos](../SKILL.md#resolución-de-la-integración-con-el-gestor-de-proyectos).
- No regenerar TCs ya existentes salvo instrucción explícita del usuario.
- Nombre de archivo: `TC-XXX-{slug}.md`, donde el slug sigue el patrón `{criterio-resumido}-{perspectiva}` (ver columna Ejemplo arriba). Un TC por archivo.
- El nombre completo del archivo (`TC-XXX-{slug}.md`) y, si hay un tracker externo vinculado, el título usado al crear el work item deben respetar cualquier límite de longitud propio de ese sistema (ver su archivo de referencia); si el título GWT completo lo supera, usar una versión abreviada como título del work item y conservar el título completo en el encabezado del TC (`# TC-{{XXX}} — ...`).

## Estructura de cada TC

Usar `assets/test-case-template.md` para todos los campos. La cabecera del TC es su **frontmatter** (`${PLUGIN_ROOT}/references/frontmatter.md`): claves `id`, `type: test-case`, `status`, `test_type`, `created`, `perspective`, `technique`, `priority`, `criterion`, `related_criteria`, `parent`, `created_by`, `work_item` — claves y valores en inglés, sin líneas `**Campo:**` bajo el título. El TC **no** lleva `plan` ni `suites`: la pertenencia a planes y suites vive en el plan de pruebas `TP-XXX` ([`references/plans-and-suites.md`](plans-and-suites.md)), que se crea o actualiza en cada corrida de creación.

- **`parent` (artefacto padre):** el identificador del artefacto del que salen los criterios (`US-XXX`, `WI-XXX`, `FT-XXX`, `RQ-XXX`, `PRD-XXX`, `SRS-XXX`) o, si es externo al plugin, su identificador o su ruta. Es lo que permite reencontrar el origen de un TC leído en aislamiento; no dejarlo vacío.
- **`status`:** `Ready` al crearlo, salvo indicación contraria del usuario. Ver [Flujo: actualizar TCs existentes](update.md#flujo-actualizar-tcs-existentes) para cuándo pasa a `Draft` u `Obsolete`.
- **`perspective`:** registrar la perspectiva de cobertura del caso (`Happy Path`, `Error` o `Boundary`), coherente con el sufijo del slug del archivo. No confundir con el o los tipos de prueba de `test_type` (Unit/Integration/E2E…).
- **`technique`:** la técnica de diseño de la que salió el caso, con su valor canónico en inglés: `Direct` · `Equivalence Partitioning` · `Boundary Value Analysis` · `Decision Table` · `State Transition` · `CRUD` · `Scenario` · `Combinatorial` · `Error Guessing`. Un solo valor (ver `references/techniques.md`, sección 2). Hace auditable por qué existe el TC y permite detectar redundantes; no dejarlo vacío en un TC generado por este skill. Un TC anterior a este campo, o sincronizado de un tracker que no lo declara, puede no traerlo: se omite la clave, no se inventa.
- **`priority`:** `High` · `Medium` · `Low`.
- **Título descriptivo:** redactarlo en formato Given–When–Then (GWT), **respetando el idioma del artefacto origen**: en español usar `Dado {{contexto/precondición}}, Cuando {{acción/evento}}, Entonces {{resultado esperado}}`; en inglés usar `Given {{context/precondition}}, When {{action/event}}, Then {{expected result}}`. Debe describir el escenario concreto que valida el TC, coherente con las precondiciones, los pasos y el resultado esperado final.
- **`criterion` (criterio de aceptación):** referenciar el identificador del criterio **exactamente como aparece en el artefacto origen** (`AC-012`, `1.3`, `R-3`…). **No normalizar ni reescribir** el identificador a otro formato: el vínculo de trazabilidad debe ser buscable literalmente en el artefacto. Este campo no puede estar vacío ni ser genérico.
- **`related_criteria` (opcional):** lista YAML con los identificadores **verbatim** de otros criterios del mismo artefacto que el caso **recorre como camino sin validarlos** (típico de un TC `Scenario`). Es solo informativo —no cuenta como cobertura de esos criterios; ver [Trazabilidad](../SKILL.md#trazabilidad)— y `criterion` sigue siendo el que valida el resultado esperado final. Omitir la clave si no aplica.
- **`test_type` (tipo de prueba):** lista YAML (`[Unit, E2E]`, `[Manual]`) que declara la **intención de diseño** del caso, no su estado de ejecución. Como los TC se escriben **antes de implementar**, el valor es `Manual` (no se automatiza, requiere ejecución humana por diseño) **o** uno o varios tipos de entre `Unit`, `Integration`, `API Test`, `Content Test`, `Style Test`, `E2E`, separados por coma y ordenados de menor a mayor nivel (p. ej. `Unit, E2E`) — ver la tabla siguiente para inferirlos. `Manual` no se combina con tipos. Este campo es la fuente que consume `coverage-verify` para distinguir "manual por diseño" de "pendiente de automatizar"; no dejarlo vacío. Ante la duda entre `Manual` y automatizable, o sobre qué tipo(s) asignar, preguntar al usuario.
  - Para determinar el o los tipos de prueba (cuando el valor no es `Manual`), recorrer esta tabla de arriba hacia abajo **evaluando cada fila de forma independiente** — a diferencia de una tabla de decisión que se detiene en la primera coincidencia, aquí se **acumulan todos los tipos cuya pregunta aplique**: un mismo TC puede necesitar más de un tipo (p. ej. una API que conviene cubrir tanto a nivel de unidad como end-to-end).

    | Pregunta | ¿Aplica? → agrega |
    |----------|--------------------|
    | ¿Puede probarse de forma aislada, sin dependencias externas ni servicios reales? | Unit |
    | ¿Necesita verificar la interacción real entre dos o más componentes/servicios (DB, colas, otros servicios)? | Integration |
    | ¿Solo verifica el contrato de un endpoint (request/response), sin recorrer la lógica interna completa? | API Test |
    | ¿Solo valida el contenido que se muestra (textos, etiquetas, mensajes, datos visibles), sin juzgar su apariencia? | Content Test |
    | ¿Solo valida el estilo o la apariencia (layout, colores, tipografía, espaciado, snapshots)? | Style Test |
    | ¿Debe validar la experiencia completa del usuario de punta a punta? | E2E |

    El valor final de `test_type` es la lista de tipos marcados como aplicables, escrita de menor a mayor nivel según el orden de la tabla (`[Unit, Integration, API Test, Content Test, Style Test, E2E]`). Si ninguna pregunta aplica, reconsiderar si el caso es en realidad `Manual`. Para los TC `Manual` no aplica ningún tipo (el campo queda solo en `Manual`).

    **Con `implementation.scope: tests`** las dos primeras filas (`Unit`, `Integration`) **no se evalúan**: son pruebas de desarrollo que viven junto al código, y el código no está en este repositorio. Un criterio que a primera vista "necesita verificar la interacción real entre componentes" se cubre aquí por su **efecto observable desde fuera** — la respuesta del endpoint (`API Test`) o el recorrido del usuario (`E2E`) — y, si no es observable desde fuera, queda `Manual` con la razón en Observaciones. Nunca `Integration`.
- **`work_item`:** objeto `{ system, id, url }` del work item creado — solo si el TC se creó vía el tracker vinculado (formato exacto en su archivo de referencia, p. ej. `references/azure-devops.md`); omitir la clave si no aplica.
- **Prioridad:** derivar del **riesgo del criterio** (paso 1 de arriba): Alta si el criterio es de riesgo Alto —bloqueante, o afecta dinero, seguridad o datos—; Media si es funcional importante; Baja si es cosmético. Dentro de un mismo criterio, el caso principal hereda ese nivel y una variante secundaria (un límite poco probable, un ítem de checklist) puede bajar un nivel. Si no hay suficiente contexto, preguntar al usuario.
- **Creado por:** usar `git config user.name` del repositorio. Si no está disponible, dejar el campo vacío.
- **Precondiciones:** ser específico — incluir estado del sistema, datos existentes y permisos requeridos.
- **Datos de prueba:** usar los confirmados en el Paso 2 o, con `createDetailsMode: never`, los propuestos según los [valores por defecto](defaults.md#valores-por-defecto-createdetailsmode-never); si se proponen, marcarlos con `[propuesto]`. Cuando varias variantes comparten pasos y resultado esperado (valores de una misma partición, combinaciones de parámetros), van como **filas** de esta tabla en un solo TC, no como un TC por valor.
- **Pasos:** acciones atómicas y observables; cada fila incluye actor + acción + resultado esperado del paso.
- **Resultado esperado final:** estado observable del sistema (UI, código HTTP, mensaje, evento publicado), no estado interno. Debe ser **específico y comprobable** (el mensaje, el código, el valor concretos): si el artefacto no lo define, no se inventa — es un hueco de especificación (paso 6 de arriba).

## Índice `test-cases/README.md`

Crear o actualizar el índice `test-cases/README.md` con una tabla que liste **todos** los TCs de la carpeta (los recién creados más los que ya existieran), ordenados por número de TC. La tabla lleva estas columnas:

```markdown
| TC | Perspectiva | Técnica | Tipo de prueba | Estado | Prioridad | Criterio de aceptación |
|----|-------------|---------|----------------|--------|-----------|------------------------|
| [TC-001](./TC-001-{slug}.md) | Happy Path | Decision Table | Unit, E2E | Ready | Alta | AC-001 |
```

Reglas del índice:
- **TC:** ID enlazado por ruta relativa a su archivo `TC-XXX-{slug}.md`.
- **Perspectiva**, **Técnica**, **Tipo de prueba**, **Estado** y **Prioridad:** copiar el valor tal como quedó en el encabezado del TC (Tipo de prueba se copia tal cual, con todos los tipos separados por coma si son varios; Técnica queda en `—` si el TC no declara `technique`).
- **Sin columnas de plan ni de suites.** Si los casos de la carpeta están en uno o más planes `TP-XXX`, añadir bajo la tabla una línea `Planes de prueba:` con el enlace a cada uno; la asignación caso por caso se consulta en el propio `TP-XXX`.
- **La columna `status` no es opcional:** `work-implement` construye su matriz de alcance desde este índice y filtra por ella (`Ready` se automatiza, `Draft` vuelve a `test-define`, `Obsolete` se descarta), y `coverage-verify` la usa para decidir si un TC cuenta como cobertura plena. Sin esa columna, el consumidor tendría que abrir los TCs uno a uno.
- **Criterio de aceptación:** mostrar **solo el identificador** tal como aparece en el artefacto (`AC-001`, `1.1`, …), sin el título. (En el encabezado del TC sí va identificador **+ título corto**; el índice se queda en el identificador para que la columna sea legible y comparable.)
- **`related_criteria` no va en la tabla:** la columna «Criterio de aceptación» lleva únicamente el `criterion` del TC. Listar ahí los criterios que el caso solo recorre los haría pasar por cubiertos.
- **Huecos de especificación:** si el Paso 3 registró alguno, añadir bajo la tabla una sección «Huecos de especificación» con una fila por hueco (criterio · pregunta concreta · técnica que lo reveló). Se regenera en cada corrida: un hueco resuelto desaparece.
- **Charters:** si existe `exploratory-charters.md`, enlazarlo en una línea bajo la tabla; sus charters no son filas del índice.
- Regenerar el índice completo en cada corrida para reflejar el estado actual de la carpeta; redactarlo en el idioma del artefacto origen.

## Anti-patterns

- Asignar, ofrecer o preguntar `Unit` o `Integration` en un repositorio con `implementation.scope: tests`: ahí solo existen `Manual`, `API Test`, `Content Test`, `Style Test` y `E2E`. Que un criterio involucre varios componentes no lo convierte en prueba de integración — se verifica por su efecto observable desde fuera del sistema.
- Dejar el campo **Criterio de aceptación** vacío o con un valor genérico ("criterio 1").
- Reutilizar un número de secuencia ya existente en `test-cases/`.
- Dejar el índice `test-cases/README.md` desactualizado tras crear o regenerar TCs (debe reflejar siempre todos los TCs de la carpeta).
- Crear el archivo TC local con ID secuencial cuando el repo tiene un tracker externo vinculado y su herramienta MCP está disponible — siempre crear el work item en el tracker primero y usar su identificador (ver el archivo de referencia del sistema).
- Omitir el campo `work_item` en el encabezado del TC cuando fue creado vía MCP.
- Ignorar los límites de formato (p. ej. longitud de título) que imponga el sistema vinculado; ver su archivo de referencia.
