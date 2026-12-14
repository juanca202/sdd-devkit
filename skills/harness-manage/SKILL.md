---
name: harness-manage
description: "Crear, consultar y modificar la configuración del harness: `.sdd-devkit/settings.json` (idioma, rutas de especificaciones, casos de prueba, modo del proyecto `implementation.scope`: code / tests / none, integración con Azure DevOps o Jira, y el resto de opciones) y el `AGENTS.md` de la raíz (fuentes de contexto, reglas generales, stack). No crea repositorios, no instala stack ni toca código: el bootstrap de un proyecto de código es de `/arch-init`. Es el punto de entrada de un proyecto solo de planificación. Activar cuando el usuario pida \"configurar el proyecto\", \"crear el settings\", \"cambiar el idioma\", \"conectar con Azure DevOps/Jira\", \"usa este proyecto de ADO/Jira\", \"modo planificación\", \"qué opciones tiene el settings\", \"agregar una regla a AGENTS.md\", \"actualizar las fuentes de contexto\", o mencione \"harness-manage\" o \"/harness-manage\"."
license: MIT
---

# Skill: Configurar el harness

Gobierna los **dos archivos de configuración** del harness: `.sdd-devkit/settings.json` y el `AGENTS.md` de la raíz principal. Los crea si faltan, muestra su estado, cambia cualquier opción validándola contra el schema y mantiene las secciones de `AGENTS.md`. El contrato de ambos archivos vive en [`${PLUGIN_ROOT}/references/harness.md`](../../references/harness.md): este skill lo aplica, no lo redefine.

> **Solo configuración.** No inicializa git, no clona ni crea repositorios, no detecta ni instala stack, no crea índices de arquitectura, ADRs ni estándares, y no toca código. En un proyecto de código o de pruebas ese bootstrap es de `arch-init`; los ADRs y estándares, de `arch-manage`.

> **Punto de entrada del modo planificación.** En un proyecto **solo de planificación** (`implementation.scope: none`) `arch-init` no interviene: este skill crea por sí solo la configuración mínima y deja el proyecto listo para `requirement-refine`, `work-define`, `test-define`, `design-define`, `work-research` y `arch-manage`. Contrato del modo en [`${PLUGIN_ROOT}/references/scope-none.md`](../../references/scope-none.md).

## Mapa de referencias

| Necesitas… | Archivo |
| ---------- | ------- |
| Reglas de creación, completado y conformidad de `settings.json` y `AGENTS.md`; la regla de `# Fuentes de contexto` | [`${PLUGIN_ROOT}/references/harness.md`](../../references/harness.md) — *lectura obligatoria antes de escribir* |
| Qué significa cada opción de `settings.json` y qué skill la consume | [`${PLUGIN_ROOT}/SETTINGS.md`](../../SETTINGS.md) — al explicar una opción o antes de cambiarla |
| Plantillas | [`${PLUGIN_ROOT}/assets/settings-template.json`](../../assets/settings-template.json) · [`${PLUGIN_ROOT}/assets/agents-template.md`](../../assets/agents-template.md) |
| Conexión por API: qué debe documentar el proyecto en `AGENTS.md` y cómo se comprueba | [`${PLUGIN_ROOT}/references/project-managers/api.md`](../../references/project-managers/api.md) |
| Claves y valores admitidos (lista viva) | [`schemas/settings.schema.json`](../../schemas/settings.schema.json) |

### Referencias compartidas del plugin

- [`${PLUGIN_ROOT}/references/language.md`](../../references/language.md): **Idioma** — resolución obligatoria del idioma de artefactos, documentos y mensajes. *Lectura obligatoria antes de ejecutar el skill.*
- [`${PLUGIN_ROOT}/references/linking.md`](../../references/linking.md): **Enlaces** — toda referencia a un archivo del proyecto se escribe como enlace que lo abre. *Lectura obligatoria antes de ejecutar el skill.*
- [`${PLUGIN_ROOT}/references/asking.md`](../../references/asking.md): **Preguntas** — mecanismo estructurado, ritmo, fallback. *Antes de la primera pregunta.*
- [`${PLUGIN_ROOT}/references/harness.md`](../../references/harness.md): **Archivos del harness** — contrato de `settings.json` y `AGENTS.md`. *Lectura obligatoria antes de escribir cualquiera de los dos.*
- [`${PLUGIN_ROOT}/references/implementation.md`](../../references/implementation.md): **Modo del proyecto** — qué cambia en el catálogo con `scope` `code` / `tests` / `none`. *Al fijar o cambiar el modo.*
- [`${PLUGIN_ROOT}/references/project-management.md`](../../references/project-management.md): **Gestor de proyectos** — cómo se lee la integración que este skill escribe. *Al conectar o desconectar el gestor.*

---

## Cómo preguntar al usuario

Mecanismo, ritmo y fallback compartidos: [`${PLUGIN_ROOT}/references/asking.md`](../../references/asking.md).

Cada vez que este skill diga *preguntar*, *pedir* o *confirmar* algo al usuario, asume ese mecanismo. No repreguntar lo que ya conste en los archivos o en la conversación.

---

## Rutas de las referencias compartidas

`${PLUGIN_ROOT}` es la **raíz del plugin instalado** (la carpeta que contiene `skills/`, `agents/` y `references/`): dos niveles por encima de este archivo, en la ubicación que el cliente anuncia al cargarlo («Base directory for this skill: …»). Si no la anuncia, localizarla con `PLUGIN_ROOT="$(dirname "$(grep -rl '\"name\": *\"sdd-devkit\"' "$HOME/.claude/plugins" --include=plugin.json 2>/dev/null | head -1)")"` y comprobar que `$PLUGIN_ROOT/references/language.md` existe. Las referencias compartidas se leen **desde ahí, nunca desde el proyecto**: el destino relativo de cada enlace (`../../references/…`) solo sirve para navegar el repositorio, y un `references/` que «no existe» en el proyecto es una ruta mal resuelta, no un archivo que falte.

## Resolución de idioma

Antes de ejecutar este skill, DEBES leer [`${PLUGIN_ROOT}/references/language.md`](../../references/language.md).

Las reglas de `language.md` son obligatorias y tienen prioridad para determinar el idioma de todos los artefactos, documentos y mensajes generados por este skill.

No continúes hasta haber leído y aplicado `language.md`.

**Excepción deliberada: este skill escribe el archivo donde `language.md` lee el idioma.** Al crear `settings.json`, el idioma resuelto se **persiste** en la clave `language`; al cambiarla (`set language …`), el valor nuevo rige desde la siguiente invocación de cualquier skill.

**Enlaces a archivos del proyecto:** DEBES leer y aplicar [`${PLUGIN_ROOT}/references/linking.md`](../../references/linking.md) — todo archivo o carpeta existente del proyecto que este skill mencione en un artefacto, documento o mensaje (identificadores como `US-XXX` o `WF-XXX`, rutas, índices) se escribe como enlace Markdown que lo abre.

---

## Modificadores de invocación

Las **claves** son en inglés; el usuario puede pedir lo mismo en su idioma («configura el proyecto», «conecta con ADO», «pon el modo planificación») y se mapea. **Sin modificador**, el skill muestra el estado (`show`) y, si falta alguno de los dos archivos, ofrece crearlo (`init`).

| Modificador | Efecto |
|-------------|--------|
| `init [code \| tests \| planning]` | Crear lo que falte de `settings.json` y `AGENTS.md`. La palabra fija el modo: `code` y `tests` escriben ese mismo valor en `implementation.scope`; `planning` (proyecto solo de planificación) escribe `"scope": "none"`. Ver [Flujo: inicializar](#flujo-inicializar-init). |
| `show [clave]` | Mostrar la configuración vigente, o una clave con su significado. No escribe nada. Ver [Flujo: consultar](#flujo-consultar-show). |
| `set <clave> <valor>` | Cambiar una opción de `settings.json` (ruta con puntos: `specification.testCases.createMode never`). Ver [Flujo: cambiar una opción](#flujo-cambiar-una-opción-set). |
| `connect <URL> [api]` · `disconnect` | Activar la integración con el gestor de proyectos a partir de la URL del proyecto o de un work item —por MCP (por defecto) o por API—, o desactivarla. Ver [Flujo: gestor de proyectos](#flujo-gestor-de-proyectos-connect--disconnect). |
| `sync` | Poner `# Fuentes de contexto` de `AGENTS.md` al día con los índices que existen. Ver [Flujo: AGENTS.md](#flujo-agentsmd). |
| `rule <texto>` | Añadir o editar una regla del proyecto en `# Reglas generales`. Ver [Flujo: AGENTS.md](#flujo-agentsmd). |

---

## Paso 0 — Localizar los archivos

1. **Raíz principal.** `settings.json` se busca subiendo desde el directorio de trabajo, como hace todo el catálogo; si aparece más de uno, es válido el más alto y se avisa del sobrante. Si no existe, la raíz es la del repositorio git (o el directorio de trabajo si no hay repositorio). Dentro de un submódulo **nunca** se crea `settings.json`: avisar y operar sobre la raíz principal.
2. **Estado de cada archivo:** no existe · conforme · le faltan claves obligatorias (`settings.json`) o secciones (`AGENTS.md`) · tiene claves o estructura que el contrato rechaza.
3. **Formato de una versión anterior** (claves que el schema rechaza, `AGENTS.md` sin las tres secciones): no corregir en el sitio. Sugerir `/plugin-migrate` si está disponible; si no, mostrar la diferencia y preguntar al usuario cómo proceder. Completar claves obligatorias **que faltan** sí es de este skill.

---

## Flujo: inicializar (`init`)

1. **Resolver el modo** si no vino en la invocación ni está ya escrito. Una sola pregunta: `[Planificación — solo especificar (none)]` / `[Código — este proyecto implementa (code)]` / `[Pruebas — solo automatiza pruebas de un sistema externo (tests)]`.
2. **Modo `code` o `tests` sin harness previo:** el bootstrap completo (repositorio, stack, índices, compuerta de calidad) es de `arch-init`. Si está disponible, ofrecerlo como opción recomendada; si el usuario solo quiere los dos archivos, o `arch-init` no está disponible, continuar aquí y decir qué queda sin hacer.
3. **Preguntar en una sola tanda** solo lo que no se pueda resolver:
   - **Idioma**, si `language.md` no lo resolvió.
   - **Gestor de proyectos** (opcional): la URL del proyecto, o `[Sin gestor por ahora]`.
   - **Stack objetivo** (solo `none`): el que declare el usuario, o `[Sin decidir]`.
   Las demás opciones se escriben con el valor de la plantilla y **no se preguntan**: se mencionan en el cierre como ajustables con `set`.
4. **Escribir `settings.json`** con las reglas de `harness.md` (crear desde la plantilla, o completar sin sobrescribir), con `language`, `implementation.scope` y, si hubo URL válida, `projectManagement`.
5. **Escribir `AGENTS.md`** desde su plantilla si no existe: `# Fuentes de contexto` según los índices que existan (regla de `harness.md`), la regla fija de `# Reglas generales`, y `# Stack tecnológico` — en `none`, el stack objetivo declarado o «No aplica — proyecto solo de planificación»; en `code`/`tests`, la sección sin rellenar (la escribe `arch-init`).
6. **`.gitignore`:** si el proyecto es un repositorio git, asegurar la línea `.sdd-devkit/.env`. No crear el `.env` ni inicializar git.
7. **Cerrar** con el resumen de [Mensaje al usuario](#mensaje-al-usuario) y el siguiente paso según el modo.

---

## Flujo: consultar (`show`)

- **Sin clave:** tabla compacta agrupada por bloque con el valor vigente de cada opción, marcando las que difieren de la plantilla; debajo, el estado de `AGENTS.md` (fuentes de contexto presentes, número de reglas del proyecto, si el stack está escrito). Si no hay `settings.json`, decirlo y mostrar los valores por defecto que el catálogo aplica mientras tanto.
- **Con clave:** su valor, los valores admitidos y qué cambia en el catálogo ([`${PLUGIN_ROOT}/SETTINGS.md`](../../SETTINGS.md)).
- Nunca mostrar el contenido de `.sdd-devkit/.env`.

---

## Flujo: cambiar una opción (`set`)

1. **Resolver la clave.** Ruta con puntos sobre el schema. Si el usuario la describe en lenguaje natural («que no pregunte antes de crear los casos de prueba»), mapearla con `${PLUGIN_ROOT}/SETTINGS.md` y **confirmar la clave y el valor** antes de escribir. Si no existe en el schema, informar y listar las cercanas; no inventar claves.
2. **Validar el valor** contra el schema. Si no es admitido, no escribir e indicar los valores válidos.
3. **Avisar del efecto** cuando el cambio altera el flujo de otros skills — en particular `implementation.scope` (cambia el catálogo entero), las rutas de `specification` (los artefactos existentes **no se mueven**: decirlo y preguntar antes de cambiar) y `projectManagement`.
4. **Escribir solo esa clave**, conservando el resto del archivo, y confirmar el valor anterior y el nuevo.
5. Varias claves en una misma petición se validan todas antes de escribir ninguna.

**Cambiar el modo (`set implementation.scope …`).** Además de escribir la clave: al pasar a `none`, revisar `# Stack tecnológico` de `AGENTS.md` (paso 5 de `init`); al pasar de `none` a `code` o `tests`, avisar que falta el bootstrap de `arch-init` (repositorio, stack, índices, compuerta de calidad) y ofrecerlo si está disponible. **Modo de un repositorio** (multi-repo): `set implementation.repositories.<repo>.scope tests` marca un submódulo como repositorio de pruebas de una solución `code`; comprobar antes que `<repo>` es el nombre git de un repositorio de la solución (`.gitmodules`) y, si no lo es, no escribir. Para quitar la excepción se elimina la entrada de ese repositorio, no se deja vacía.

---

## Flujo: gestor de proyectos (`connect` · `disconnect`)

- **`connect <URL> [api]`** — también cuando el usuario lo pide con sus palabras («usa el proyecto Pagos de ADO», «trabajemos con este tablero de Jira»). Seguir, en orden y **sin escribir nada hasta el final**, los pasos de «Conectar el gestor de proyectos» de `harness.md`: derivar los datos de la URL (pedirla con una sola pregunta si falta), comprobar la conexión y el acceso al proyecto, y solo entonces mostrar, confirmar y escribir. Lo propio de este skill:
  - **Conexión:** `mcp` por defecto. `api` solo si el usuario la pide («por API», «con token»); exige que `AGENTS.md` documente su uso ([`${PLUGIN_ROOT}/references/project-managers/api.md`](../../references/project-managers/api.md)), porque el plugin no trae esa implementación.
  - **Si la conexión no funciona, no se escribe el bloque:** decir qué falta y preguntar `[Ya está: reintentar]` / `[Usar la otra conexión (MCP ↔ API)]` / `[Cancelar]`. Solo si el usuario pide expresamente guardarla de todos modos, escribir y avisar de que no funcionará en esta sesión.
  - **Jira:** preguntar la herramienta de casos de prueba (`testManagement`) solo si el schema la admite y el usuario va a sincronizar casos de prueba.
- **Tras conectar:** recordar que las credenciales van en `.sdd-devkit/.env` o en la configuración del MCP, nunca en `settings.json`.
- **`disconnect`:** dejar el bloque en `{ "enabled": false }` (las demás claves se omiten). Los artefactos ya sincronizados conservan su `work_item`. La regla «Gestor de proyectos por API» de `AGENTS.md`, si existe, **no se toca**: es del proyecto.
- **Cambiar de conexión** (`set projectManagement.connection api|mcp`): repetir la comprobación del paso 2 para la conexión nueva antes de escribir. Pasar a `api` sin que `AGENTS.md` documente su uso no se escribe.

---

## Flujo: `AGENTS.md`

- **`sync` — fuentes de contexto.** Aplicar la regla de `harness.md`: comparar las líneas de `# Fuentes de contexto` con los índices que existen en la raíz (`docs/adr/README.md`, `docs/standards/README.md`), **añadir** las que falten en el orden de la plantilla y **proponer** quitar las que apunten a un archivo inexistente. Las líneas propias del usuario se conservan. `arch-manage` ya añade la línea cuando crea un índice; `sync` es la reconciliación para lo demás (índices creados a mano, líneas huérfanas).
- **`rule` — reglas generales.** Añadir la regla con la redacción del usuario, debajo de la regla fija; para editar o quitar una existente, mostrarla y confirmar. La regla fija «Especificaciones archivadas: solo lectura» no se toca. Si la regla documenta la conexión por API del proyecto, escribirla **tal como la dicta el usuario** y precedida por el marcador `<!-- sdd-devkit:pm-api -->`; no inventar comandos.
- **Stack.** Solo en modo `none`: escribir o actualizar el stack objetivo que declare el usuario. En `code`/`tests` la sección es de `arch-init`; si el usuario pide cambiarla, hacerlo a su dictado sin inferir nada del código.
- **Si `AGENTS.md` no existe**, crearlo primero (paso 5 de `init`).

---

## Mensaje al usuario

Solo resultados: qué archivo se creó o cambió, con el valor anterior y el nuevo de cada clave tocada, y lo que quede pendiente. No narrar el flujo interno.

Tras `init`, sugerir el siguiente paso **según el modo y solo entre los skills disponibles en la sesión**:

| Modo | Siguiente paso |
|------|----------------|
| `none` | `requirement-refine` (formalizar un requerimiento) · `work-define` (historias; con gestor conectado, `work-define sync`) · `arch-manage` (registrar una decisión o un estándar) |
| `code` · `tests` | `arch-init`, si el bootstrap no se hizo; si ya existe, los que ofrece `arch-init` al cerrar |

---

## Handoffs

| | |
|--|--|
| **Entrada** | El usuario; cualquier skill que necesite un cambio de configuración (`harness.md` → «Quién escribe»). |
| **Salida** | `.sdd-devkit/settings.json` y `AGENTS.md` conformes. |
| **A `arch-init`** | Bootstrap de un proyecto de código o de pruebas (si está disponible). |
| **A `plugin-migrate`** | Archivos con formato de una versión anterior (si está disponible). |

---

## Anti-patterns

- **Narrar el flujo interno**: anunciar que se resuelve el idioma, que se lee el schema o que se carga una referencia.
- Sobrescribir un `settings.json` existente, o reescribirlo entero para cambiar una clave.
- **Activar `projectManagement` sin haber comprobado que la conexión elegida funciona** (el MCP del proveedor, o `check` con `api`) y que el proyecto es accesible: una integración activada que no puede conectarse es peor que una desactivada. Tampoco instalar ni configurar el MCP desde este skill.
- **Pedir, escribir, leer o mostrar credenciales** (tokens, PAT). Tampoco elegir `api` sin que el usuario lo pida, ni cambiar de conexión por cuenta propia cuando una falla.
- **Activar `connection: "api"` cuando `AGENTS.md` no documenta el uso de la API**, o suplir esa falta implementando el script, redactando los comandos por cuenta propia o escribiendo llamadas HTTP: la implementación y su documentación son del proyecto; este skill solo añade la regla al dictado del usuario.
- Escribir una clave o un valor que el schema no admite, o dejar claves de `projectManagement` con `enabled: false`.
- Preguntar una por una las opciones que tienen valor de plantilla durante `init`.
- Inicializar git, crear repositorios, instalar dependencias, crear índices de arquitectura, ADRs o estándares, o tocar código: nada de eso es configuración.
- Crear `settings.json` dentro de un submódulo.
- Inferir o proponer el stack: se escribe el que declara el usuario.
- Dejar en `# Fuentes de contexto` una línea a un índice que no existe, u omitir la de uno que sí existe.
- Eliminar o reformular la regla fija «Especificaciones archivadas: solo lectura».
- Escribir credenciales o tokens en `settings.json`, o mostrar el contenido de `.sdd-devkit/.env`.
- Ofrecer como siguiente paso un skill que no está disponible en la sesión o que el modo del proyecto excluye.
- Corregir en el sitio un archivo con formato de una versión anterior en vez de derivarlo a `plugin-migrate`.
- Lanzar preguntas como prosa libre cuando el cliente expone herramienta de preguntas estructuradas.
