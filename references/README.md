# `references/` — recursos compartidos del plugin

Contenido **transversal a varios skills** del plugin. Vive aquí, y no duplicado en cada
`SKILL.md`, para que exista una sola fuente de verdad por regla.

Los skills y los agentes lo referencian con **dos rutas en cada enlace**: el texto lleva la ruta que el
agente resuelve, y el destino la ruta que navega en GitHub o en un editor:

```markdown
[`${PLUGIN_ROOT}/references/<archivo>.md`](../../references/<archivo>.md)   # desde skills/<nombre>/SKILL.md
[`${PLUGIN_ROOT}/references/<archivo>.md`](../../../references/<archivo>.md) # desde skills/<nombre>/references/*.md
[`${PLUGIN_ROOT}/references/<archivo>.md`](../references/<archivo>.md)      # desde agents/<nombre>.md
```

**`${PLUGIN_ROOT}` es la raíz del plugin instalado** —la carpeta que contiene `skills/`, `agents/` y
`references/`— y es un **placeholder del catálogo, no una variable de ningún cliente**: el agente lo
sustituye siguiendo la regla que cada `SKILL.md` y cada agente llevan en su sección **Rutas de las
referencias compartidas** (antes de «Resolución de idioma»): la raíz es la **carpeta desde la que se
cargó el archivo** — dos niveles arriba de `skills/<nombre>/SKILL.md`, uno arriba de
`agents/<nombre>.md`; el cliente anuncia esa ubicación al invocar el skill (p. ej. «Base directory for
this skill: …»). Si no está disponible, localizar la instalación buscando el manifiesto del plugin:
`PLUGIN_ROOT="$(dirname "$(grep -rl '\"name\": *\"sdd-devkit\"' "$HOME/.claude/plugins" --include=plugin.json 2>/dev/null | head -1)")"`
En ambos casos, verificar antes de usarla que `<raíz>/references/language.md` existe. Por qué un placeholder y no la
variable de Claude a secas: el catálogo se instala también en clientes que no la definen, y un nombre
propio evita que otro cliente lo interprete como suyo.

**El destino relativo del enlace existe solo para navegar el repositorio.** Un skill corre con el
directorio de trabajo en el **proyecto del usuario**; resolver `../../references/language.md` desde ahí
busca `<proyecto>/references/language.md` (o sube por encima del proyecto) y no lo encuentra. Es el
error que el placeholder existe para eliminar: un `references/` que «no existe» en el proyecto no es
un archivo que falte, es una ruta mal resuelta, y la lectura obligatoria sigue siéndolo.
Lo que sí exige el plugin instalado es que la carpeta `references/` viaje junto a `skills/` y
`agents/`: un skill copiado suelto pierde sus referencias.

## Catálogo

| Archivo | Qué contiene | Skills que lo consumen |
|---------|--------------|------------------------|
| [`language.md`](language.md) | Regla única de resolución del idioma de artefactos, documentos y mensajes: lectura obligatoria antes de ejecutar cualquier skill o agente | **Los 19 skills y los 3 agentes** |
| [`linking.md`](linking.md) | Regla única de enlaces: toda referencia a un archivo o carpeta existente del proyecto (identificadores `US-XXX`/`WF-XXX`/`ADR-XXX`…, rutas, índices) en artefactos, documentos y mensajes se escribe como enlace Markdown que lo abre; cómo se construye el destino y qué no se enlaza: lectura obligatoria antes de ejecutar cualquier skill o agente | **Los 19 skills y los 3 agentes** |
| [`requirement-criteria.md`](requirement-criteria.md) | Vocabulario para enunciar y clasificar requerimientos y criterios: tabla RFC 2119 (es/en) y catálogos de categorías funcionales y no funcionales (ISO/IEC 25010) | `work-define`, `requirement-refine`, `quality-check` |
| [`fingerprint.md`](fingerprint.md) | `FINGERPRINT` canónico de la tubería de cierre: receta, exclusiones y por qué existe cada una. Las copias ejecutables en los skills se validan contra este archivo | `quality-check`, `code-review`, `coverage-verify`, `arch-audit` |
| [`quality-check-run.md`](quality-check-run.md) | Contrato de la caché `.sdd-devkit/quality-check-run.json`: productor único, esquema, semántica de campos y reglas de frescura para los lectores | `quality-check` (productor) · `coverage-verify`, `arch-audit` (lectores) |
| [`planning.md`](planning.md) | Política de definición de casos de prueba resuelta desde `.sdd-devkit/settings.json`: `testCases.createMode` decide si se pregunta, se invoca automáticamente o nunca se sugiere `test-define` al cerrar la planificación; `testCases.createDetailsMode`, si `test-define` entrevista o aplica valores por defecto | `work-define`, `work-plan` (`mode`) · `test-define` (`createDetailsMode`) |
| [`implementation.md`](implementation.md) | Política de implementación resuelta desde `.sdd-devkit/settings.json`: ritmo de confirmación por unidad, qué hacer con cambios sin commitear al iniciar, worktrees y su ubicación, concurrencia máxima, handoff de cierre y ubicación del código bajo prueba (`scope`: `code` / `tests`, con detección de respaldo por `.env`) y el **contrato del modo pruebas para todo el catálogo** (qué hace y qué no hace cada skill cuando el repositorio es solo de pruebas) | `work-implement` · todos los skills, en `scope: tests` |
| [`scope-tests.md`](scope-tests.md) | Contrato del modo pruebas (`implementation.scope: tests`): tabla por skill, qué hacer cuando algo exige diseñar y el detalle de cada skill. Se lee solo si `implementation.md` resolvió ese modo | Los que leen `implementation.md` |
| [`scope-none.md`](scope-none.md) | Contrato del modo planificación (`implementation.scope: none`): qué skills forman el modo, qué hace cada uno y las reglas comunes (siguientes pasos, configuración, git). Se lee solo si `implementation.md` resolvió ese modo | `harness-manage`, `requirement-refine`, `work-define`, `test-define`, `design-define`, `work-research`, `arch-manage` |
| [`scope-repositories.md`](scope-repositories.md) | Modo por repositorio (`implementation.repositories`): solución multi-repo con un repositorio de pruebas; regla de resolución y cadena completa de un hallazgo. Se lee solo si hay excepciones declaradas | Los que leen `implementation.md` |
| [`git.md`](git.md) | Política de commit y push resuelta desde `.sdd-devkit/settings.json`: si se confirma la división en varios commits, si se hace push tras completarlo (no aplica en invocación delegada) y qué ramas son de integración con su `commitPolicy` | `git-commit` · `work-implement`, `work-integrate` (`integrationBranches`) |
| [`verification.md`](verification.md) | Puertas de cierre (`quality-check`, `code-review`, `coverage-verify`) resueltas desde `.sdd-devkit/settings.json`: si cada una corre antes del merge (`enabled`, lo resuelve `work-integrate`) y si pide confirmación antes de corregir lo que encuentre (`confirmFix`, lo resuelve cada puerta); omitida ≠ aprobada | `quality-check`, `code-review`, `work-integrate` |
| [`escalation.md`](escalation.md) | Límite de intentos consecutivos sobre un mismo problema que no se resuelve (prueba en rojo, build roto, regla violada) resuelto desde `.sdd-devkit/settings.json`: `maxAttempts` fija el techo por problema y `onLimit` decide si al agotarlo se presenta el parte de bloqueo y se pregunta al usuario (`ask`) o se registra como `BLOCKED` y se continúa (`report`) | `work-implement`, `quality-check`, `code-review`, `coverage-verify`, `work-integrate`, `arch-audit` y los 3 agentes |
| [`asking.md`](asking.md) | Mecanismo de preguntas estructuradas, ritmo de las tandas, fallback en prosa y qué hacer si falta una herramienta | `arch-init`, `design-define`, `git-commit`, `plugin-migrate`, `quality-check`, `test-define`, `coverage-verify`, `work-implement`, `work-integrate`, `work-plan`, `work-research` |
| [`frontmatter.md`](frontmatter.md) | Cabecera YAML de los artefactos: claves y valores enumerados en inglés, claves comunes, cómo la lee un consumidor; sustituye a la cabecera visible y a la marca oculta de estado | todos los skills que crean o leen artefactos; `plugin-migrate` para normalizar contenido anterior |
| [`verdicts.md`](verdicts.md) | Vocabulario de veredictos y estados de los informes: valor canónico, símbolo y etiqueta en el idioma resuelto; cómo los lee un consumidor | `quality-check`, `code-review`, `coverage-verify`, `arch-audit`, `work-integrate`, `pr-create` |
| [`artifacts.md`](artifacts.md) | Layout del harness (rutas de cada artefacto), **resolución de la raíz de arquitectura** (repo principal vs. submódulo), identificadores y numeración, y el contrato de archivado | Todo el ciclo de trabajo y de arquitectura |
| [`harness.md`](harness.md) | Contrato de los dos archivos de configuración del harness, `.sdd-devkit/settings.json` y el `AGENTS.md` de la raíz: quién los escribe, cómo se crean y completan, conformidad con el schema, conexión del gestor de proyectos y la regla de `# Fuentes de contexto` | `harness-manage` (dueño) · `arch-init` (bootstrap) · `arch-manage` (línea de `# Fuentes de contexto` al crear un índice) |
| [`project-management.md`](project-management.md) | Integración con el gestor de proyectos resuelta desde `.sdd-devkit/settings.json`: si está activada, con qué proveedor y con qué datos de conexión (`host`, `workspace`, `project`) | `work-plan`, `test-define`, `work-research`, `work-define`, `requirement-refine` |
| [`project-managers/azure-devops.md`](project-managers/azure-devops.md) | Delta del proveedor Azure DevOps: verificación del MCP, URL del work item, el ID de ADO sobre el secuencial local, límites de formato y contrato de sincronización | `work-plan`, `test-define`, `work-research`, `work-define`, `requirement-refine` |
| [`project-managers/jira.md`](project-managers/jira.md) | Delta del proveedor Jira: verificación del MCP, clave del issue y número local, URL, tipos de issue y estados por proyecto, límites de formato y contrato de sincronización | `work-plan`, `test-define`, `work-research`, `work-define`, `requirement-refine` |
| [`project-managers/api.md`](project-managers/api.md) | Conexión por API (`projectManagement.connection: "api"`): la implementa el proyecto, no el plugin; qué operaciones debe documentar en su `AGENTS.md` (marcador `sdd-devkit:pm-api`), cómo las usan los skills y qué pasa si no está documentada | Los mismos que integran con el gestor, solo con `connection = api` · `harness-manage` al conectar |

## Cómo referenciarlo desde un `SKILL.md`

Un puntero, no una copia. La sección **Resolución de idioma** es la **única regla de idioma vigente**
en todo artefacto — `SKILL.md` o agente — y se escribe **literalmente así**, sin variantes. Solo si el
skill o el agente tiene una **excepción explícita**, se añade **dentro de esa misma sección**; no puede
existir ninguna otra regla de idioma en el resto del archivo ni en sus `references/`:

```markdown
## Resolución de idioma

Antes de ejecutar este skill, DEBES leer [`${PLUGIN_ROOT}/references/language.md`](../../references/language.md).

Las reglas de `language.md` son obligatorias y tienen prioridad para determinar el idioma de todos los artefactos, documentos y mensajes generados por este skill.

No continúes hasta haber leído y aplicado `language.md`.

**Excepción deliberada:** <solo si existe; describir aquí y en ningún otro lugar>.
```

En un archivo de `agents/`, el destino del enlace es `../references/language.md` y el texto dice
«este agente» en vez de «este skill».

El texto del enlace lleva siempre `${PLUGIN_ROOT}/references/<archivo>.md` (lo que el agente resuelve) y el
destino la ruta relativa (lo que navega el lector): las dos nombran el mismo archivo.

## Bloques ` ```! `: ejecutar, no interpretar

`language.md`, `git.md`, `planning.md`, `implementation.md`, `verification.md`, `escalation.md` y `project-management.md` resuelven su política con un bloque marcado ` ```! ` que contiene un script (`node -e` en todos los casos actuales, leyendo `.sdd-devkit/settings.json`). Ese bloque **es el mecanismo de resolución, no una explicación en prosa para razonar a mano**: se ejecuta con Bash —igual que un bloque ` ```bash ` — y lo que imprime por stdout **es** la política ya resuelta, lista para usar tal cual.

**Dónde está `settings.json`.** Es un archivo **único por solución**: vive solo en la raíz principal (la del repo único, o la del repo de especificaciones en multi-repo) y **nunca** dentro de un submódulo. Los siete scripts lo localizan **subiendo desde el directorio de trabajo** (`process.cwd()`) hasta encontrarlo, de modo que funcionan igual invocados desde la raíz principal que desde dentro de un submódulo; si encuentran más de uno, usan el más alto y avisan de que el otro sobra. Ningún skill ni agente debe buscar, crear ni referenciar un `.sdd-devkit/settings.json` en la raíz de un submódulo, ni tratar su ausencia ahí como «repo sin configuración»: la configuración está arriba. Al añadir un script nuevo con este patrón, copiar el mismo bloque de resolución de ruta en vez de `path.join(process.cwd(), '.sdd-devkit', 'settings.json')`.

Leer el bloque como texto y reconstruir la lógica manualmente (parsear el JSON, inferir la conclusión) reintroduce el margen de error de interpretación que el script existe para eliminar, aunque se llegue al mismo resultado — y es más lento. Cada uno de estos siete archivos trae, justo antes de su bloque, un recordatorio de una línea con esta misma regla; **al añadir un archivo nuevo con este patrón, replicar ese recordatorio** en vez de asumir que se sobreentiende.

## Cuándo añadir algo aquí

Cuando una regla aplique a **tres o más skills** y su redacción sea sustancialmente la misma. Si aplica
a uno o dos, vive en el `SKILL.md` o en su `references/`. Al añadir un archivo, registrarlo en la tabla
de arriba y en [`AGENTS.md`](../AGENTS.md).
