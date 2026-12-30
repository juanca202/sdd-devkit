---
name: test-define
description: "Crear casos de prueba (TC-XXX), con técnicas ISTQB/ISO 29119-4, a partir de los criterios de aceptación de un artefacto con identificador codificado: US-XXX, WI-XXX, FT-XXX, RQ-XXX/PRD-XXX/SRS-XXX o cualquier documento con criterios numerados (AC-001, 1.1, R-3…). Un requerimiento en texto crudo no se formaliza aquí: se pide al usuario que lo formalice con criterios identificados y vuelva con el ID. No archiva nada. Activar cuando el usuario pida \"definir test cases\", \"crear casos de prueba\", \"generar TCs\", \"pruebas para la US/WI/FT\", o mencione \"test-define\" o \"/test-define\". Con gestor de proyectos activo, también para sincronizar Test Cases del tracker con el modificador explícito `sync` (código o URL de un Test Case o de su historia): crea los TC locales que falten y actualiza los existentes; `sync … push` sube cambios locales. Un `#id` o URL sin modificador NO sincroniza: se pregunta. Si el artefacto está archivado en <archivedPath>/, se detiene."
license: MIT
---

# Skill: Definir casos de prueba

Genera **casos de prueba documentados** (`TC-XXX`) a partir de los criterios de aceptación de un artefacto ya especificado, con la estructura de documentación de ISO/IEC/IEEE 29119-3 y las técnicas de diseño de ISTQB e ISO/IEC/IEEE 29119-4. Cada criterio se analiza según su **riesgo** y su **forma**: el riesgo fija cuánta profundidad merece y la forma (rangos, reglas, estados, flujo…) elige la **técnica** con la que se derivan los casos. Las tres perspectivas —**happy path**, **error** y **límite**— clasifican cada caso resultante (ver Paso 3).

> **Requerimiento único sobre el artefacto:** que sus criterios de aceptación tengan un **identificador codificado y único** dentro del documento. El **formato del identificador es indiferente** (`AC-001`, `1.1`, `2.4`, `R-3`, `CA-07`…) y el artefacto **no necesita pertenecer a este plugin**: puede ser una US/WI/FT del repo o cualquier otro documento de especificación, sea cual sea su origen, herramienta o formato. Ver [Selección del artefacto](#selección-del-artefacto) y Paso 1.

> **Solo documentación de prueba:** este skill produce archivos `TC-XXX-{slug}.md` más un índice `test-cases/README.md` y el plan de pruebas `<changesPath>/test-plans/TP-XXX-{slug}.md` con las suites de cada caso. No implementa código de prueba ni ejecuta tests. La única modificación permitida sobre el artefacto origen es agregar, bajo cada criterio de aceptación, la lista de casos de prueba que lo cubren (ver Paso 5); no altera ningún otro contenido del artefacto ni otros archivos existentes.

> **Estados admitidos:** el `status` del frontmatter de un `TC-XXX` admite **únicamente** `Draft`, `Ready` u `Obsolete`. `Done`, `Pending`, `In Progress` o `Passed` **no existen** para este artefacto: el resultado de ejecutar o automatizar la prueba se registra en `test-cases-automation.md` (`work-implement`), nunca en este campo.

## Mapa de referencias

El flujo de creación son los Pasos 1-5 de este archivo. El detalle vive en `references/` y se lee **solo cuando llega su momento**:

| Cuándo | Archivo |
| ------ | ------- |
| El origen no es una US o un WI en su ruta activa (`FT`, `RQ`/`PRD`/`SRS`, requerimiento en bruto, archivado, documento externo) | [`references/sources.md`](references/sources.md) |
| Paso 2 con `createDetailsMode: never` | [`references/defaults.md`](references/defaults.md) |
| Paso 3, siempre: técnica por criterio, profundidad por riesgo, frenos, huecos de especificación, charters | [`references/techniques.md`](references/techniques.md) |
| Paso 3, criterios de riesgo alto: errores típicos por área | [`references/checklists.md`](references/checklists.md) |
| Paso 3, antes de redactar el primer TC: numeración, campos, tipo de prueba, índice | [`references/writing-test-cases.md`](references/writing-test-cases.md) · plantilla [`assets/test-case-template.md`](assets/test-case-template.md) |
| Paso 2 (plan y suites), Paso 3 (suites de cada caso), Paso 4 (escribir el `TP-XXX`) y cualquier cambio posterior de plan o suites | [`references/plans-and-suites.md`](references/plans-and-suites.md) · plantilla [`assets/test-plan-template.md`](assets/test-plan-template.md) |
| Integración con el gestor de proyectos activa | `references/<proveedor>.md` (p. ej. [`references/azure-devops.md`](references/azure-devops.md); Jira delega en un módulo de `references/test-managers/`) |
| Invocación con `sync` | [`references/sync.md`](references/sync.md) |
| Corregir o ampliar un TC existente | [`references/update.md`](references/update.md) |

### Referencias compartidas del plugin

Reglas transversales del catálogo; viven en la raíz del plugin, no en este skill.

- [`${PLUGIN_ROOT}/references/language.md`](../../references/language.md): **Idioma** — resolución obligatoria del idioma de artefactos, documentos y mensajes. *Lectura obligatoria antes de ejecutar el skill.*
- [`${PLUGIN_ROOT}/references/linking.md`](../../references/linking.md): **Enlaces** — toda referencia a un archivo del proyecto se escribe como enlace que lo abre. *Lectura obligatoria antes de ejecutar el skill.*
- [`${PLUGIN_ROOT}/references/asking.md`](../../references/asking.md): **Preguntas** — mecanismo estructurado, ritmo, fallback. *Antes de la primera pregunta.*
- [`${PLUGIN_ROOT}/references/planning.md`](../../references/planning.md): **Casos de prueba** — de ahí sale `createDetailsMode`, que decide si este skill entrevista o aplica valores por defecto. *Lectura obligatoria antes de ejecutar el skill.*
- [`${PLUGIN_ROOT}/references/artifacts.md`](../../references/artifacts.md): **Artefactos** — rutas del harness, identificadores, archivado. *Al resolver una ruta o calcular un ID.*
- [`${PLUGIN_ROOT}/references/project-management.md`](../../references/project-management.md): **Gestor de proyectos** — si la integración está activa, proveedor y datos de conexión. *Lectura obligatoria antes de ejecutar el skill.*
- [`${PLUGIN_ROOT}/references/project-managers/azure-devops.md`](../../references/project-managers/azure-devops.md): **Azure DevOps** — MCP, URL, límites, sincronización. *Solo si el `provider` resuelto es `azure-devops`.*
- [`${PLUGIN_ROOT}/references/project-managers/jira.md`](../../references/project-managers/jira.md): **Jira** — MCP, clave del issue, URL, límites, sincronización. *Solo si el `provider` resuelto es `jira`.*

---

## Cómo preguntar al usuario

Mecanismo, ritmo y fallback compartidos: [`${PLUGIN_ROOT}/references/asking.md`](../../references/asking.md).

Cada vez que este skill o sus referencias digan *preguntar*, *pedir*, *confirmar*, *validar* o *sugerir* algo al usuario, asume ese mecanismo; no se repite allí.

No repreguntar lo que ya conste en el artefacto origen.

---

## Rutas de las referencias compartidas

`${PLUGIN_ROOT}` es la **raíz del plugin instalado** (la carpeta que contiene `skills/`, `agents/` y `references/`): dos niveles por encima de este archivo, en la ubicación que el cliente anuncia al cargarlo («Base directory for this skill: …»). Si no la anuncia, localizarla con `PLUGIN_ROOT="$(dirname "$(grep -rl '\"name\": *\"sdd-devkit\"' "$HOME/.claude/plugins" --include=plugin.json 2>/dev/null | head -1)")"` y comprobar que `$PLUGIN_ROOT/references/language.md` existe. Las referencias compartidas se leen **desde ahí, nunca desde el proyecto**: el destino relativo de cada enlace (`../../references/…`) solo sirve para navegar el repositorio, y un `references/` que «no existe» en el proyecto es una ruta mal resuelta, no un archivo que falte.

## Resolución de idioma

Antes de ejecutar este skill, DEBES leer [`${PLUGIN_ROOT}/references/language.md`](../../references/language.md).

Las reglas de `language.md` son obligatorias y tienen prioridad para determinar el idioma de todos los artefactos, documentos y mensajes generados por este skill.

No continúes hasta haber leído y aplicado `language.md`.

**Excepción deliberada:** redactar los TC **en el idioma del artefacto origen** — un TC que no hable el idioma de los criterios que traza se lee mal junto a ellos. Si hay conflicto con el idioma resuelto o ambigüedad, preguntar al usuario antes de generar.

**Enlaces a archivos del proyecto:** DEBES leer y aplicar [`${PLUGIN_ROOT}/references/linking.md`](../../references/linking.md) — todo archivo o carpeta existente del proyecto que este skill mencione en un artefacto, documento o mensaje (identificadores como `US-XXX` o `WF-XXX`, rutas, índices) se escribe como enlace Markdown que lo abre.

---

## Política de definición de casos de prueba

Antes de ejecutar este skill, DEBES leer [`${PLUGIN_ROOT}/references/planning.md`](../../references/planning.md).

De ese bloque, este skill consume **`specification.testCases.createDetailsMode`**, **`specification.testCases.createMode`** y **`implementation.scope`**:

| Clave | Valor | Comportamiento |
|-------|-------|----------------|
| `createDetailsMode` | `ask` | **Hacer la entrevista de clarificación** del [Paso 2](#paso-2--entrevista-de-clarificación) antes de generar los TC. |
| `createDetailsMode` | `never` | **No preguntar nada** en el Paso 2: aplicar los [valores por defecto](references/defaults.md#valores-por-defecto-createdetailsmode-never) y dejar constancia de los supuestos en los propios TC. |
| `createMode` | `always` | **No pedir aceptación final** en el [Paso 4, punto 5](#paso-4--guardar-y-reportar): mostrar el resumen, dar el resultado por aceptado y cerrar el skill directamente. |
| `createMode` | `ask` / `never` (o sin `settings.json`) | Pedir aceptación final como hoy (Paso 4, punto 5). |
| `implementation.scope` | `tests` | Repositorio **solo de pruebas** contra un sistema desplegado. El campo **Tipo de prueba** solo admite `Manual` o combinaciones de `API Test`, `Content Test`, `Style Test`, `E2E`: `Unit` e `Integration` **no se asignan, no se ofrecen ni se preguntan** — ver **Tipo de prueba** en el [Paso 3](#paso-3--generar-casos-de-prueba). |
| `implementation.scope` | `code` (o sin la clave) · `none` | Los seis tipos de prueba están disponibles. Con `none` (proyecto solo de planificación), además, al cerrar **no** se sugiere `work-implement` ni `coverage-verify`: el ciclo termina con los TC en `Ready`. |

Las tres claves se aplican igual venga este skill invocado por la planificación o directamente por el usuario.
**Ninguna afecta al alcance:** con cualquier valor, los TC cubren **todos** los criterios de aceptación.

---

## Resolución de la integración con el gestor de proyectos

Antes de ejecutar este skill, DEBES leer [`${PLUGIN_ROOT}/references/project-management.md`](../../references/project-management.md).

Las reglas de `project-management.md` son obligatorias y tienen prioridad para determinar si hay integración con un gestor de proyectos, con qué proveedor y con qué datos de conexión.

No continúes hasta haber leído y aplicado `project-management.md`.

**Delta de este skill:**

- **Desactivada** → continuar con la numeración local secuencial (ver [Numeración y nombres de archivo](references/writing-test-cases.md#numeración-y-nombres-de-archivo)); no leer ninguna referencia de proveedor.
- **Activada** → además de la referencia compartida del proveedor, cargar `references/<proveedor>.md` de este skill (p. ej. [`references/azure-devops.md`](references/azure-devops.md)) y seguir **únicamente** sus pasos antes de guardar cualquier archivo local (Paso 4). Algunos proveedores exigen resolver una jerarquía propia (un plan y una suite de pruebas) antes de crear el work item del caso de prueba; esos pasos viven íntegramente en esa referencia. Si este skill no tiene referencia para ese proveedor, informar al usuario y continuar con numeración local secuencial. Con `connection = api` los casos de prueba se crean en el tracker **solo si el `AGENTS.md` del proyecto documenta esas operaciones**; si no, numeración local secuencial, avisándolo.

Todo el detalle propio de cada proveedor (herramienta MCP, campos, tipo de work item, límites de formato) vive exclusivamente en esos archivos.

**Regla de fidelidad (transversal a cualquier sistema):** toda la información del TC debe quedar representada en el work item externo — los pasos de ejecución en un campo dedicado si el sistema lo expone, el resto en la descripción si no lo expone. Ninguna sección del `.md` puede omitirse al sincronizar; el objetivo es poder reconstruir el TC completo a partir del work item si el archivo local se perdiera. Qué campo usa cada sistema para qué sección es detalle de su archivo de referencia. **Regla de paridad:** el mismo TC produce lo mismo en Azure DevOps y en Jira —título, pasos, plan y suites, con el objeto propio de cada herramienta— y lo que una no tenga se degrada igual en todas; la pertenencia a plan/suites se escribe en el `TP-XXX` local (no en el frontmatter del TC). Tabla de equivalencias en [`references/plans-and-suites.md`](references/plans-and-suites.md#en-el-gestor-de-proyectos).

---

## Modificadores de invocación

Las **claves** son en inglés (estándar); el usuario puede nombrarlas en español («importa», «trae de Azure», «sincroniza con ADO») y se mapean. **Sin modificador, el skill genera** TCs desde los criterios del artefacto (Pasos 1-5) o corrige los existentes (flujo de actualización), como siempre.

| Modificador | Efecto |
|-------------|--------|
| `sync <#id \| URL \| TC-XXX \| US-XXX> […]` · `sync … push` | **Sincronizar** con el gestor de proyectos: por defecto **baja** (tracker → repo) los TC indicados o los de una historia; `push` **sube** cambios locales solo a petición explícita. Detalle en [`references/sync.md`](references/sync.md). |
| `plan "<nombre>"` · `suites "<a>, <b>"` | Fijar de antemano el plan de pruebas y las suites de esta corrida; lo que se nombre y no exista, se crea. Sin ellos, el plan se infiere del requerimiento (o se pregunta) y las suites se preguntan en el Paso 2 ([`references/plans-and-suites.md`](references/plans-and-suites.md)). En ambos casos, a qué suites va cada caso se infiere al crearlo. |

> **Un `#id` o una URL de work item sin modificador nunca dispara una sincronización ni sirve de número para un TC nuevo.** Si la entrada trae algo que parece un identificador del tracker, o palabras como «importa», «trae», «sincroniza», «los test cases de Azure/ADO», **preguntar** (herramienta estructurada) antes de hacer nada: Opciones: [Sincronizar desde <Sistema>] / [Generar TCs nuevos desde los criterios (el número es solo contexto)]. Con integración desactivada, la pregunta se reduce a confirmar que se generan TCs nuevos.

## Selección del artefacto

El usuario indica un artefacto: puede ser un identificador conocido del repo (`US-XXX`, `WI-XXX`, `FT-XXX`, `RQ-XXX`, `PRD-XXX`, `SRS-XXX`), **una ruta/nombre de cualquier otro documento** de especificación que ya existe en el proyecto, **o un requerimiento en bruto** (texto en la conversación o documento adjunto que no vive en el proyecto) — este último **no se procesa aquí**: ver [Requerimiento en bruto](references/sources.md#requerimiento-en-bruto). La única condición para procesar un artefacto es la del Paso 1: que tenga criterios de aceptación con identificador codificado. Si el artefacto es ambiguo (varios candidatos, o no está clara la ruta), **preguntar** antes de continuar.

| Tipo | Ubicación del artefacto | Ubicación de los TCs |
|------|------------------------|----------------------|
| Historia de usuario | `<changesPath>/user-stories/US-XXX-{nombre}/README.md` | `<changesPath>/user-stories/US-XXX-{nombre}/test-cases/` |
| Work item | `<changesPath>/work-items/WI-XXX-{kebab-case}/README.md` | `<changesPath>/work-items/WI-XXX-{kebab-case}/test-cases/` |
| Feature (funcionalidad ya implementada) | `<currentPath>/FT-XXX-{slug}/README.md` | `<currentPath>/FT-XXX-{slug}/test-cases/` |
| Requerimiento externo (RQ) | `<changesPath>/requirements/RQ-XXX-{slug}/README.md` — criterios en su tabla **Criterios de aceptación** | `<changesPath>/requirements/RQ-XXX-{slug}/test-cases/` |
| PRD o SRS | `<changesPath>/requirements/PRD-XXX-{slug}/README.md` o `SRS-XXX-{slug}/README.md` — criterios `AC-XXX` en la **sección 12** | `test-cases/` dentro de esa misma carpeta |
| **Cualquier otro artefacto** de especificación que ya existe en el proyecto, sea cual sea su origen o formato | La ruta que indique el usuario (buscarla en el repo si solo da un nombre) | `test-cases/` dentro de la carpeta que contiene el artefacto; si el artefacto es un archivo suelto, `test-cases/` junto a él. Confirmar la ruta con el usuario antes de escribir. |

> **Casos particulares del origen** — un `FT-XXX`, un `RQ-XXX`/`PRD-XXX`/`SRS-XXX` (o una US que deriva de uno), un requerimiento **en bruto**, un artefacto **archivado** o un documento externo: leer [`references/sources.md`](references/sources.md) antes del Paso 1. Lo esencial: un requerimiento en bruto **no se formaliza aquí**; un artefacto archivado **detiene** el flujo; y este skill **no archiva** nada.

---

## Paso 1 — Leer y extraer criterios

1. **Ubicar y leer el artefacto completo**, sea cual sea su formato. Localizar la sección de criterios de aceptación: normalmente titulada «Criterios de aceptación» / «Acceptance Criteria», pero puede llamarse «Requerimientos», «Requirements», «Comportamiento esperado» o similar. En artefactos del repo:
   - **US / WI / FT / RQ:** el `README.md` del artefacto; los criterios están en la sección **Criterios de aceptación**.
   - **PRD / SRS:** el `README.md` del artefacto; los criterios son los `AC-XXX` de la columna `AC` de la **sección 12** (PRD: «Criterios de aceptación y trazabilidad»; SRS: «Verificación y trazabilidad») (ver [Requerimientos formalizados](references/sources.md#requerimientos-formalizados-rq-xxx-prd-xxx-srs-xxx)).
   - **Cualquier otro artefacto:** la sección equivalente dentro del documento indicado por el usuario. Si hay dudas sobre cuál sección contiene los criterios, preguntar en vez de asumir.
2. **Verificar el estado del artefacto — solo si el artefacto declara un campo de estado** (`status` / `Status:`). Es un campo propio de los artefactos de este plugin; **su ausencia no es un motivo para parar** y no debe pedirse al usuario que lo agregue.
   - Sin campo de estado → continuar (el artefacto es externo al plugin).
   - `status: Ready` → continuar.
   - `status: Draft` → parar: el artefacto no está listo para producir TCs.
   - `status: Obsolete` → parar: el artefacto fue descartado; no generar TCs sobre él.
   - Cualquier otro estado → parar e informar: "El artefacto tiene estado [X], que no es soportado. Solo se procesan artefactos en estado `Ready`."
3. Si no hay criterios de aceptación definidos (sección ausente o vacía), **parar** e indicar que el artefacto necesita criterios antes de poder generar TCs.
4. **Verificar que cada criterio tenga un identificador codificado y único dentro del documento.** El requerimiento es la **existencia** del identificador, **no su formato**: `AC-001`, `AC-1`, `1.1`, `2.4`, `R-3`, `CA-07` y equivalentes son todos válidos mientras identifiquen unívocamente al criterio. **No exigir el formato `AC-XXX`** ni rechazar un artefacto por no seguir las convenciones de este plugin.
   - Registrar el **esquema de identificación detectado** (p. ej. «numérico jerárquico `N.M`») y **usarlo tal cual** en todo el resto del flujo: los TCs referencian el identificador **verbatim**, sin renombrarlo ni normalizarlo.
   - Si el documento numera los criterios de forma implícita (lista ordenada sin código escrito, viñetas sin marca), eso **no** cuenta como identificador codificado: aplica el error de abajo.
   - Si uno o más criterios carecen de identificador, **parar** e informar al usuario:

   ```
   ERROR Trazabilidad incompleta:
   Los siguientes criterios no tienen identificador: [lista].
   Cada criterio de aceptación debe tener un identificador único (en el formato que use
   el documento) antes de generar TCs.
   Agrégalos en el artefacto y reinicia el proceso.
   ```

   No continuar hasta que todos los criterios tengan identificador. No asignar identificadores automáticamente sobre ningún artefacto: este skill nunca redacta criterios (los de una US los redacta `work-define`; los de un `RQ`/`PRD`/`SRS`, quien redactó el requerimiento).
5. Registrar los criterios encontrados (identificador tal como aparece y título). **No se pide confirmación en este punto**: el alcance por defecto son **todos** los criterios de aceptación, salvo que el usuario haya pedido explícitamente un subconjunto (ver [Paso 2](#paso-2--entrevista-de-clarificación), «El alcance no se pregunta»). El listado completo se comunica en el resumen del Paso 4.

---

## Paso 2 — Entrevista de clarificación

> **Con `specification.testCases.createDetailsMode: never` este paso no pregunta nada:** cada punto se resuelve con [`references/defaults.md`](references/defaults.md) —primero lo que diga el artefacto, después el valor por defecto—, lo que salga de un valor por defecto se **marca como supuesto** en el TC, y se pasa al Paso 3. Solo se pregunta si un valor por defecto haría el TC **incorrecto** (no meramente incompleto).

Antes de generar ningún TC, resolver las dudas que puedan afectar la calidad de los casos. Las preguntas a continuación son el conjunto estándar; **omitir las que ya estén respondidas en el artefacto o en la conversación** para no interrogar innecesariamente al usuario.

> **El alcance no se pregunta: son siempre TODOS los criterios de aceptación del artefacto.** Es el
> comportamiento por defecto y no admite una pregunta de confirmación — un criterio sin TC es un hueco de
> cobertura que `coverage-verify` reportará después, así que cubrirlos todos es lo que el usuario espera al
> pedir casos de prueba. **Solo** se genera un subconjunto si el usuario lo **pide explícitamente** («solo
> AC-002», «únicamente los criterios de pago»); en ese caso se respeta su selección y se anota en el índice
> qué criterios quedaron sin TC. No ofrecer «¿todos o un subconjunto?»: la respuesta ya está decidida.

Preguntar usando la herramienta de preguntas estructuradas sobre:

1. **Entorno de referencia**: ¿desarrollo, staging o producción? Afecta URLs, datos de prueba y configuraciones.
2. **Roles de usuario involucrados**: si el artefacto no los especifica, listar los inferidos y confirmar.
3. **Datos de prueba**: ¿hay juegos de datos ya definidos o se proponen dentro del TC? Opciones: [Ya existen] / [Proponer en el TC].
4. **Escenarios de error críticos**: ¿el negocio prioriza algún error específico que el artefacto no detalla?
5. **Zonas frágiles o defectos históricos**: ¿hay partes de esta funcionalidad que ya hayan fallado antes o que el equipo considere delicadas? Sube el riesgo de los criterios afectados y alimenta la predicción de errores (ver [`references/techniques.md`](references/techniques.md)).
6. **Charters exploratorios** (opcional): ¿generar además guías de prueba exploratoria para las zonas de mayor riesgo? Opciones: [No] / [Sí]. No son TC ni cuentan como cobertura.
7. **Plan de pruebas**: inferirlo del requerimiento (el propio `RQ`/`PRD`/`SRS`, el requerimiento del que deriva el artefacto, su entrega o el plan donde ya están sus casos) y mostrarlo; **preguntarlo solo si no se puede inferir** ni vino en la invocación ([`references/plans-and-suites.md`](references/plans-and-suites.md#1-el-plan-inferido-del-requerimiento-o-pedido)).
8. **Suites del plan**: **preguntar siempre** qué suites se usan y cuáles se crean —mostrando las existentes y proponiendo la del título del artefacto padre— y, opcionalmente, qué casos reúne cada una; salvo que vinieran en la invocación ([`references/plans-and-suites.md`](references/plans-and-suites.md#2-las-suites-se-piden-y-se-crean)). A qué suites va cada caso **no se pregunta**: se infiere en el Paso 3.

No avanzar al Paso 3 hasta recibir respuesta a las preguntas que apliquen.

---

## Paso 3 — Generar casos de prueba

Antes de generar, DEBES leer [`references/techniques.md`](references/techniques.md): ahí está el detalle de cada técnica, la tabla completa de selección y los frenos. Por cada criterio del artefacto —**todos**, salvo que el usuario haya pedido explícitamente un subconjunto—, seguir este orden:

1. **Asignar el riesgo** del criterio (Alto / Medio / Bajo) por impacto y probabilidad de fallo, con lo que diga el artefacto y lo resuelto en el Paso 2; no se pregunta criterio a criterio. El riesgo fija la **profundidad** (sección 1 de la referencia): cobertura completa de la técnica solo en riesgo Alto, un único TC en riesgo Bajo.
2. **Elegir una técnica principal** según la forma del criterio —una, no todas— con la tabla de selección de la referencia (sección 2).
3. **Derivar los casos** con esa técnica hasta la profundidad que marca el riesgo, y clasificar cada caso en una perspectiva (tabla siguiente).
4. **Aplicar los frenos** de `references/techniques.md` (sección 4) antes de dar un caso por bueno: un representante por partición, tablas de decisión colapsadas, variantes de datos como filas de «Datos de prueba» y no como TC aparte. **Si dos TC fallarían por el mismo defecto, son uno solo.**
5. **Predicción de errores** (`Error Guessing`), solo en criterios de riesgo Alto —o Medio si el Paso 2 señaló defectos históricos—: repasar las áreas de `references/checklists.md` que el criterio toque y añadir un TC únicamente cuando el ítem aplique, no esté ya cubierto y su comportamiento esperado esté definido.
6. **Registrar los huecos de especificación**: un caso derivado cuyo resultado esperado el artefacto no define **no se escribe con un resultado inventado**. Con `createDetailsMode: ask` se pregunta en una sola tanda; si no se resuelve (o con `never`), el TC no se genera y el hueco va al índice y al resumen del Paso 4.
7. **Asignar las suites del caso**, sin preguntar: las del plan que le correspondan según la regla de cada suite, su padre, su `test_type`, su funcionalidad, su perspectiva y su prioridad ([`references/plans-and-suites.md`](references/plans-and-suites.md#3-las-suites-de-cada-caso-inferidas-al-crear-el-tc)). Ningún caso queda sin suite.

No hay un número fijo de TCs por criterio: un criterio simple o de riesgo bajo se cubre con uno; una regla de negocio de riesgo alto puede necesitar varios. Las tres perspectivas **clasifican** los casos que la técnica deriva y sirven de comprobación final de que no se quedó un lado del criterio sin mirar:

| Perspectiva | Qué cubre | Ejemplo de slug |
|-------------|-----------|-----------------|
| **Happy path** | Flujo exitoso con datos válidos; el criterio se cumple completamente. | `login-credenciales-validas-happy` |
| **Error** | Entrada inválida, permiso denegado, servicio caído, o cualquier desvío que el sistema debe manejar con un error controlado. | `login-password-incorrecto-error` |
| **Límite** | Valores en el borde del dominio: máximo/mínimo permitido, longitud exacta, fecha límite, concurrencia, campo vacío. | `nombre-255-caracteres-limite` |

Un TC nuevo se justifica cuando cambia el **resultado esperado**, los **pasos** o la **precondición**: dos tipos de error con comportamientos diferentes son dos TC; cinco datos inválidos de la misma partición con el mismo mensaje son uno. Si una perspectiva no aplica al criterio —o su riesgo no la justifica— se omite; la constancia queda en el resumen del Paso 4, que informa por criterio el riesgo, la técnica y el número de TC.

**Antes de redactar el primer TC**, leer [`references/writing-test-cases.md`](references/writing-test-cases.md): numeración y nombre de archivo (secuencial local, o el identificador del gestor de proyectos si la integración está activa), reglas de cada campo del frontmatter y del cuerpo (incluida la tabla para decidir `test_type`) y el formato del índice. No regenerar TCs que ya existen salvo instrucción explícita.

---

## Paso 4 — Guardar y reportar

1. Crear la carpeta `test-cases/` si no existe. Si la integración con el gestor de proyectos está activa (ver [Resolución de la integración con el gestor de proyectos](#resolución-de-la-integración-con-el-gestor-de-proyectos)), los work items ya deben estar creados y sus identificadores resueltos antes de este paso.
2. Escribir cada `TC-XXX-{slug}.md` en la ruta correcta según la tabla de Selección del artefacto. Guardar cada TC con `status: Ready` salvo que el usuario indique lo contrario. Si se pidieron charters exploratorios, escribir además `test-cases/exploratory-charters.md` con el formato de `references/techniques.md` (sección 7).
3. Crear o actualizar el índice `test-cases/README.md` con **todos** los TCs de la carpeta, con las columnas y reglas de [`references/writing-test-cases.md`](references/writing-test-cases.md#índice-test-casesreadmemd). La columna de estado no es opcional: `work-implement` y `coverage-verify` filtran por ella.
   - Crear o actualizar el plan `<changesPath>/test-plans/TP-XXX-{slug}.md` con [`assets/test-plan-template.md`](assets/test-plan-template.md): las suites confirmadas en el Paso 2 y una fila por caso con las suites inferidas en el Paso 3. Enlazarlo desde el índice con la línea `Planes de prueba:` (reglas en [`references/plans-and-suites.md`](references/plans-and-suites.md#dónde-se-escriben-el-archivo-tp-xxx)).
4. Mostrar al usuario un resumen:
   - Criterios procesados, cada uno con su riesgo, la técnica aplicada y el número de TCs.
   - TCs generados: ID · título · perspectiva.
   - TCs omitidos con justificación.
   - Huecos de especificación detectados (criterio y pregunta concreta), si los hay, y a qué skill corresponde resolverlos.
   - Charters exploratorios generados, si se pidieron.
   - Plan `TP-XXX` creado o actualizado (indicando si se infirió), suites creadas y la asignación inferida agrupada por suite (suite → TC), recordando que el usuario puede cambiarla.
5. **Aceptación del resultado.** Con `specification.testCases.createMode: always` no se pregunta: el resultado se da por aceptado. Con `ask` / `never` (o sin `settings.json`) se pregunta si el usuario lo acepta:
   - **Acepta** → cerrar.
   - **Ajuste puntual** (campo incorrecto, dato de prueba erróneo, cambio de plan o de suites) → aplicar la corrección y volver a este punto. Los cambios de plan y suites siguen [Cambios posteriores](references/plans-and-suites.md#cambios-posteriores).
   - **Cambio estructural** (nuevos criterios, redefinición del alcance) → reiniciar desde el Paso 1.

   Al cerrar, sugerir como siguiente paso `work-implement` (tipo `TC-XXX`/`FT-XXX`) para automatizar los TCs en `Ready` y `coverage-verify` para el veredicto de cobertura — salvo con `implementation.scope: none`, donde no se ofrece ninguno.

---

## Paso 5 — Actualizar el artefacto origen con la trazabilidad

Una vez guardados y aceptados los TCs, editar el artefacto origen (el `README.md` de la US, del WI, del FT, del RQ, del PRD o del SRS — en estos dos últimos bajo la tabla de la sección 12 —, **o el archivo del artefacto externo procesado**) para dejar registrada la trazabilidad directa: bajo cada criterio de aceptación, agregar la lista de los casos de prueba que lo cubren.

> Si el artefacto no pertenece al repo (documento externo, spec de otra herramienta, archivo de solo lectura), **pedir confirmación al usuario antes de modificarlo**; si no autoriza la edición, omitir este paso y reportar la trazabilidad en el resumen y en el índice `test-cases/README.md`.

Reglas:

- La **única** modificación permitida sobre el artefacto es agregar esta línea de trazabilidad. No reescribir, reordenar ni alterar el texto de los criterios ni ninguna otra sección.
- Para cada criterio, inmediatamente debajo de su enunciado, agregar una línea `Casos de prueba:` con los TCs que lo referencian, enlazados por ruta relativa a la carpeta `test-cases/`. Separar múltiples TCs con ` · `. Respetar el estilo y la indentación del documento origen (si los criterios son ítems de una lista anidada, la línea va al mismo nivel del ítem).
- El texto del enlace es el ID del TC (`TC-XXX`); el destino es el archivo `TC-XXX-{slug}.md` correspondiente.
- Un TC aparece **solo** bajo su `criterion`. Los criterios que figuran en su `related_criteria` **no** lo listan: ese TC no los cubre y cada uno tiene sus propios casos.
- Si un criterio no tiene TCs (perspectiva omitida por completo), no agregar la línea o dejarla como `Casos de prueba: —` según convenga a la legibilidad.
- Si el criterio ya tenía una línea `Casos de prueba:` de una corrida anterior, reemplazarla por la lista completa y actualizada (no duplicar).

Formato (ejemplo):

```
AC-008 (Observabilidad): El logging estructurado con Pino está activo y registra al menos el inicio del servidor y los errores de autenticación.
Casos de prueba: [TC-019](./test-cases/TC-019-log-arranque-servidor-happy.md) · [TC-020](./test-cases/TC-020-log-error-autenticacion-error.md)
```

Tras editar, informar al usuario qué criterios quedaron enlazados con qué TCs.

---

## Otros flujos

Cada uno tiene su propia referencia; **no** se leen en el flujo de creación (Pasos 1-5).

| Cuándo | Qué leer |
|--------|----------|
| La invocación trae `sync` o `sync … push` (solo con la integración activa) | [`references/sync.md`](references/sync.md): trae los TC del gestor tal como están —crea los locales que falten, actualiza los que existan—; **no** sustituye a los Pasos 1-5. |
| Hay que corregir o ampliar un TC que ya existe (lo devuelve `work-implement`, o lo pide el usuario) | [`references/update.md`](references/update.md): se edita conservando identificador y archivo; es el único punto que emite `Draft` u `Obsolete`. |

---

## Handoffs del ciclo

Posición: **definición de pruebas** — después de que el artefacto tenga criterios de aceptación, antes de automatizarlos.

| | |
|--|--|
| **Entrada** | Un artefacto con criterios de aceptación **identificados**: `US-XXX` (de `work-define`) o `WI-XXX` en `Ready`, un `FT-XXX`, un `RQ-XXX`, `PRD-XXX` o `SRS-XXX` en `Ready`, o cualquier documento del proyecto con criterios codificados. Un **requerimiento en bruto** **no** es entrada: se pide al usuario que lo formalice y vuelva con el ID. |
| **Salida** | `test-cases/` junto al artefacto, con un `TC-XXX-{slug}.md` por caso, su índice `test-cases/README.md`, y la línea `Casos de prueba:` bajo cada criterio del artefacto origen. Además, el plan `<changesPath>/test-plans/TP-XXX-{slug}.md` con los casos y sus suites. |
| **Siguiente paso** | **`work-implement`** en su tipo `TC-XXX` / `FT-XXX`, que automatiza los TCs en `Ready`. Después, **`coverage-verify`** para el veredicto de cobertura. | Con `scope: none`, ninguno.
| **Vuelta desde `work-implement`** | Al automatizar se descubre que el TC está mal especificado → [Flujo: actualizar TCs existentes](references/update.md#flujo-actualizar-tcs-existentes). |
| **Escalada** | El artefacto no tiene criterios, o los tiene sin identificador → devolver a `work-define` (US) o a quien redactó el artefacto (WI, RQ/PRD/SRS, FT). No inventar criterios aquí. |

---

## Trazabilidad

Cada TC referencia exactamente un criterio de aceptación en el campo **Criterio de aceptación** (`criterion`) del encabezado. Un TC sin ese campo completo es inválido.

**`related_criteria` no es trazabilidad de cobertura.** Un TC —normalmente de escenario— puede recorrer otros criterios del artefacto como paso previo y dejarlo anotado en `related_criteria`. Esa lista responde a «¿qué más toca este caso?» (útil para saber qué TC revisar cuando cambia un criterio), no a «¿qué criterios cubre?». Un recorrido con datos válidos no prueba las reglas del criterio que atraviesa: ese criterio se cubre con sus propios TC, y `coverage-verify` ignora `related_criteria` al calcular la cobertura.

La trazabilidad inversa (de un criterio a sus TCs) se obtiene buscando el identificador del criterio —en el formato del artefacto origen— en los archivos de la carpeta `test-cases/` del artefacto. La trazabilidad directa (de un criterio a sus TCs) queda registrada en el propio artefacto origen mediante la línea `Casos de prueba:` que se agrega en el Paso 5.

---

## Anti-patterns

Los propios de cada parte están en su referencia (`sources.md`, `writing-test-cases.md`, `techniques.md`, `sync.md`, `update.md`). Los del flujo principal:

- **Narrar el flujo interno**: anunciar que se resuelve el idioma o la política, que se lee `settings.json`, que se carga una referencia, o ir enumerando los pasos en voz alta. Al usuario se le comunica el resultado, las preguntas que el flujo exija y lo que quede pendiente — no la maquinaria.
- **Preguntar lo que ya está decidido, o callar lo que hay que preguntar.** No se pregunta el alcance (son todos los criterios; `createDetailsMode` quita preguntas, no criterios), ni se confirma la lista del Paso 1, ni se hace la entrevista con `createDetailsMode: never` (se aplican los valores por defecto y se **marcan los supuestos**), ni se pide aceptación con `createMode: always`. Y con `createDetailsMode: ask` no se generan TCs sin la entrevista, aunque parezca obvio.
- **Tocar lo que no es de este skill en el artefacto origen**: renombrar o normalizar identificadores de criterio (`1.1` → `AC-001`), asignarlos cuando faltan, seguir adelante con un estado declarado distinto de `Ready` o sin criterios, o editar algo más que la línea `Casos de prueba:` del Paso 5.
- Crear un TC que cubra más de un criterio de aceptación.
- **Tratar `related_criteria` como cobertura**: listar el TC bajo un criterio relacionado (línea `Casos de prueba:`, columna del índice) o dejar ese criterio sin TC propio porque «ya lo recorre» un escenario.
- Tratar un `#id` o URL de work item **sin modificador `sync`** como orden de sincronizar, o usar ese número para un TC generado desde los criterios — preguntar siempre qué se espera.
- **Dejar un criterio sin TC en una corrida de alcance completo** — aunque parezca trivial, redundante o difícil de probar. Si de verdad no admite un caso de prueba, generar igual el TC y dejar constancia del motivo, en vez de omitirlo en silencio.
- Omitir una perspectiva que evidentemente debería existir sin dejar constancia del motivo (una perspectiva que no aplica al criterio, o que su riesgo no justifica, puede omitirse; el resumen del Paso 4 informa el riesgo y la técnica de cada criterio).
- Escribir código de prueba (Jest, Cypress, etc.); ese trabajo corresponde a `work-implement` (tipos `TC-XXX` / `FT-XXX`).
- Lanzar preguntas como prosa libre cuando el cliente expone herramienta de preguntas estructuradas.
