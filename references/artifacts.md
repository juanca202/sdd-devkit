# Artefactos: rutas, identificadores y archivado (compartida)

Referencia transversal del plugin. Es la **fuente única** del layout del harness: dónde
vive cada artefacto y cada documento, cómo se numera y qué pasa cuando se archiva. Cada `SKILL.md` apunta aquí en lugar
de repetir la tabla completa, y solo lista **las filas que él escribe o lee** cuando aporta algo
específico (una salida propia, una excepción de ruta).

> **Qué es un artefacto.** Se llama **artefacto** únicamente a las especificaciones que pueden derivar
> en una implementación: requerimientos (`SRS-XXX`), historias de usuario (`US-XXX`) con sus tareas
> (`TK-XXX`), tareas de mantenimiento (`WI-XXX`), features (`FT-XXX`) e investigaciones (`RS-XXX`), más
> sus casos de prueba (`TC-XXX`). Viven bajo `docs/specs/` y son lo que se numera con `XXX`, se archiva
> y se traza. Los **incidentes** (`BUG-XXX`) viven junto a ellos bajo `docs/specs/`, se numeran y se
> archivan igual, pero **no son implementables**: registran un hallazgo (qué está mal, con evidencia) y
> son el **insumo** de un `WI-XXX` de tipo `bug-fix`, que es el artefacto que sí se implementa. Todo lo
> demás — la documentación técnica de capability (`docs/architecture/`), el glosario, los ADRs, los
> estándares, los informes y las políticas — es **documentación**: describe, gobierna o verifica, pero
> no deriva una implementación por sí misma.

> **Notación de placeholders.** `[nombre-corto]`, `[kebab-case]`, `[slug]`, `[capability]`, `XXX`.
> **Notación de rutas configurables.** `<changesPath>`, `<currentPath>` y `<archivedPath>` son las tres claves de
> `specification` en `.sdd-devkit/settings.json` **ya resueltas** (por defecto `docs/specs/changes/`, `docs/specs/current/` y
> `docs/specs/archived/`; ver la tabla de abajo). Cuando el catálogo escribe `<archivedPath>/user-stories/US-042-…` quiere decir
> «la ruta que declare el repo, o el default si no hay `settings.json` o falta la clave» — nunca el literal a ciegas. Las rutas
> `docs/specs/changes/…` y `docs/specs/current/…` que aparecen literales en el catálogo son igualmente el **valor por defecto** de
> su clave y se resuelven del mismo modo.
> En documentos antiguos aparece la forma equivalente `{slug}` / `{nombre}`; significan lo mismo.
> `XXX` es un secuencial de **tres dígitos** (`001`, `002`, …). **Excepción:** cuando el artefacto se crea
> en un tracker externo, `XXX` es el `id` que asigna ese sistema **completado con ceros a la izquierda hasta tres dígitos** (`1` → `001`, `45` → `045`; con tres o más dígitos queda igual: `3456`). El relleno es solo del identificador local (carpeta, archivo, `id`, título); `work_item.id` guarda el identificador real del tracker — ver
> [`project-managers/azure-devops.md`](project-managers/azure-devops.md) o [`project-managers/jira.md`](project-managers/jira.md) (en Jira, la parte numérica de la clave).

> **Resolución de la raíz.** Las rutas de esta tabla son **relativas a una raíz**, no al directorio desde
> el que se invoca el skill. Cuál es esa raíz depende de la familia: la documentación de **arquitectura**
> (ADR, estándares, fitness functions, informe de `arch-audit`) cuelga de la **raíz de arquitectura** —
> ver [Raíz de arquitectura](#raíz-de-arquitectura-adr-estándares-y-fitness-functions); los de
> **especificación** (`docs/specs/…`) cuelgan de la raíz del repositorio principal según las tres rutas
> de `specification` en `.sdd-devkit/settings.json` (ver abajo), y **no** se ven afectados por la
> resolución de arquitectura.

> **Resolución de las rutas de especificación.** `specification` en `.sdd-devkit/settings.json` declara
> **tres raíces**, y cada ruta literal `docs/specs/…` de esta tabla y del resto del catálogo es el
> **valor por defecto** de una de ellas:
>
> | Clave | Default (literal en el catálogo) | Qué cuelga de ella |
> |-------|----------------------------------|--------------------|
> | `specification.changesPath` | `docs/specs/changes/` | Lo que **cambia** el sistema: `user-stories/US-XXX-…/` (con `TK-XXX`, `test-cases/`, `research/`, `progress.md`), `work-items/WI-XXX-…/`, `incidents/BUG-XXX-…/`, `requirements/RQ-XXX-…/`, `requirements/PRD-XXX-…/` y `requirements/SRS-XXX-…/` (los tres con `test-cases/`, un solo secuencial), `test-plans/TP-XXX-…/` (planes de prueba con suites; un secuencial global), `research/RS-XXX-…/` (investigaciones sueltas). |
> | `specification.currentPath` | `docs/specs/current/` | El sistema **tal como está**: `FT-XXX-[slug]/` directamente bajo la raíz, sin subcarpeta. |
> | `specification.archivedPath` | `docs/specs/archived/` | Trabajo **cerrado** movido por `work-integrate`/`pr-create`, espejando las subcarpetas de `changesPath` (`user-stories/`, `work-items/`, `incidents/`, `research/`). |
>
> **Antes de leer, escribir, mover o escanear IDs bajo cualquiera de estas rutas**, leer las tres claves:
> si el repo declaró un valor distinto del default, sustituir la raíz literal por ese valor conservando
> la subcarpeta (`docs/specs/changes/user-stories/US-042-…` con `changesPath: "specs/"` es
> `specs/user-stories/US-042-…`). Si no hay `settings.json`, o la clave falta, aplica el default. Las tres
> son independientes: pueden apuntar a raíces distintas (incluso fuera de `docs/specs/`), pero
> `archivedPath` siempre espeja la estructura de `changesPath`. Lo que **no** es configurable son los
> nombres de las subcarpetas (`user-stories/`, `work-items/`, `incidents/`, `requirements/`, `research/`, `test-cases/`, `test-plans/`)
> ni el patrón `PREFIJO-XXX-[slug]/` de las carpetas de artefacto.
>
> Versiones anteriores del plugin usaban `basePath` (`docs/specs/`) y `archivePath` (`docs/archive/`),
> con `user-stories/`, `work-items/`, `features/`, `requirements/` y `research/` directamente bajo
> `docs/specs/`. Un repo con esas claves o ese layout se normaliza con `/plugin-migrate` (familia 9);
> ningún otro skill lo traduce por cuenta propia.

## Layout del harness

| Artefacto | Ruta | Skill propietario |
|-----------|------|-------------------|
| Configuración del plugin (incluye el idioma) | `.sdd-devkit/settings.json` | `harness-manage` (dueño) · `arch-init` lo crea en el bootstrap — contrato en [`harness.md`](harness.md) |
| Instrucciones para agentes (reglas y memoria persistente del proyecto) | `AGENTS.md` | `harness-manage` (dueño del de la raíz principal) · `arch-init` lo crea en el bootstrap, y los de los submódulos |
| ADR | `<raíz-arq>/docs/adr/ADR-XXX-[slug].md` | `arch-manage` · índice `<raíz-arq>/docs/adr/README.md`: lo crea y lo mantiene `arch-manage` (puede no existir hasta el primer ADR) |
| Estándar de dominio | `<raíz-arq>/docs/standards/[slug].md` (o `<raíz-arq>/docs/standards/[slug]/README.md`) | `arch-manage` · índice `<raíz-arq>/docs/standards/README.md`: lo crea y lo mantiene `arch-manage` (puede no existir hasta el primer estándar) |
| Fitness functions | `<raíz-arq>/scripts/arch/verify.<ext>` + `<raíz-arq>/scripts/arch/checks/[slug-estándar].<ext>` | `arch-manage` |
| Definition of Done | `docs/policies/definition-of-done.md` | **Ninguno — lo escribe y lo mantiene el equipo.** Los skills lo leen; ningún skill del plugin lo genera ni ofrece generarlo. |
| Documento de producto (PRD) | `docs/specs/changes/requirements/PRD-XXX-[nombre-corto]/README.md` | `requirement-refine` (el insumo original queda en `references/`; `test-define` añade `test-cases/`). Al promoverse pasa a `SRS-XXX-…` con el mismo número |
| Especificación de requerimientos (SRS) | `docs/specs/changes/requirements/SRS-XXX-[nombre-corto]/README.md` | `requirement-refine` (idem) |
| Requerimiento externo (RQ) — solo certificar lo que un tercero definió | `docs/specs/changes/requirements/RQ-XXX-[slug]/README.md` | `requirement-refine` (tipo RQ; el documento fuente queda en `references/`, una copia por versión; `test-define` añade `test-cases/`) |
| Historia de usuario | `docs/specs/changes/user-stories/US-XXX-[nombre-corto]/README.md` | `work-define` |
| Tarea técnica de una US | `docs/specs/changes/user-stories/US-XXX-[nombre-corto]/TK-XXX-[kebab-case].md` | `work-plan` |
| Tarea de mantenimiento | `docs/specs/changes/work-items/WI-XXX-[kebab-case]/README.md` | `work-plan` |
| Incidente (registro de un hallazgo: qué está mal, con evidencia; **no implementable**, insumo de un `WI` de tipo `bug-fix`) | `docs/specs/changes/incidents/BUG-XXX-[kebab-case]/README.md` (evidencias en `assets/`) | `work-plan` (tipo de plan *Incidente*; lo piden `work-implement` o `work-research` vía handoff, o el usuario; en `implementation.scope: tests` es el **único** documento que `work-plan` produce) |
| Feature ya implementada | `docs/specs/current/FT-XXX-[slug]/README.md` | `work-research` (flujo *Analizar legado*) |
| Casos de prueba | `test-cases/TC-XXX-[slug].md` **dentro de la carpeta del artefacto padre**, con índice `test-cases/README.md` | `test-define` |
| Plan de pruebas | `docs/specs/changes/test-plans/TP-XXX-[slug].md` (suites y filas de casos; el TC no repite `plan`/`suites`) | `test-define` |
| Documentación técnica de capability | `docs/architecture/[capability]/` — `README.md` (índice), `models/MD-XXX-[slug].md`, `apis/API-XXX-[slug].md` (un archivo por **grupo** de endpoints: entidad o funcionalidad), `flows/FL-XXX-[slug].md`, `diagrams/DG-XXX-[slug].md`, apoyo en `assets/` | `design-define` |
| Wireframes de pantalla | `wireframes/WF-XXX-[slug].md` + `WF-XXX-[slug].svg` (SVG hermano, enlazado) **dentro de la carpeta del artefacto que los origina** (`SRS-XXX-…/`, `US-XXX-…/` o `WI-XXX-…/`), indexados en la tabla de wireframes del `README.md` de ese artefacto. **Los escribe únicamente `design-define`** (flujo «Wireframes», plantilla en su `assets/`), invocado vía subagente por `requirement-refine` o `work-define`, que solo indexan las rutas y estados devueltos. Son un **recurso del artefacto de implementación, no documentación de arquitectura**: nunca van bajo `docs/architecture/`. `WF-XXX` es secuencial **dentro de esa carpeta**; un artefacto derivado (una US de un SRS) los **enlaza** en la carpeta de origen, no los copia; se archivan con su artefacto | `design-define` (flujo «Wireframes», plantilla en `skills/design-define/assets/wireframe-template.md`), invocado vía subagente por `requirement-refine` (en un SRS) o `work-define` (en una US que toca UI y no hereda wireframes); en un WI, los que aporte el usuario |
| Glosario | `docs/glossary.md` (opcional) | `design-define` |
| Investigación | `research/RS-XXX-[slug]/README.md` **dentro de la carpeta del artefacto vinculado**; suelta: `docs/specs/changes/research/RS-XXX-[slug]/README.md` | `work-research` |
| Progreso de un trabajo | `progress.md` dentro de la carpeta del trabajo (US / WI / FT) — un `BUG-XXX` no lo tiene: no se implementa | `work-implement` |
| Informe de resultados de un spike | `spike-report.md` dentro de la carpeta del `WI-XXX` de tipo `spike` (`docs/specs/changes/work-items/WI-XXX-[kebab-case]/spike-report.md`), junto a su `README.md` (la investigación propuesta), `progress.md` y la evidencia en `assets/`; viaja con el WI al archivarse. Marca oculta `spike:verdict` | `work-implement` (lo redacta) · `work-define` / `work-plan` (lo leen para formalizar el desarrollo definitivo) |
| Registro de automatización de pruebas (solo `implementation.scope: tests`) | `test-cases-automation.md` dentro de la carpeta del artefacto padre (US / WI / FT), **junto a** `test-cases/`, no dentro; sustituye a `progress.md` en repositorios solo de pruebas | `work-implement` (tipos TC / FT) |
| Archivos de apoyo | `assets/` dentro de la carpeta del artefacto; enlazar con rutas relativas | — |
| Reporte de trazabilidad | `criteria-coverage.md` dentro de la carpeta del artefacto | `coverage-verify` |
| Informe de calidad | `docs/audits/quality-check.md` (+ histórico `docs/audits/quality-check-<YYYYMMDD-HHMMSS>.md`) | `quality-check` |
| Informe de code review | `docs/audits/code-review.md` (+ histórico `docs/audits/code-review-<YYYYMMDD-HHMMSS>.md`) | `code-review` |
| Informe de auditoría de arquitectura | `<raíz-arq>/docs/audits/arch-audit-YYYY-MM-DD.md` (con sufijo `-HHMM` si ya hay uno de ese día) | `arch-audit` |
| Caché de corrida de checks deterministas (pruebas + validaciones de arquitectura + checks estáticos de la corrida completa) | `.sdd-devkit/quality-check-run.json` (**ubicación fija**, no por unidad) | `quality-check` (productor único; la consumen `coverage-verify` y `arch-audit`) |

## Raíz de arquitectura (ADR, estándares y fitness functions)

La documentación de arquitectura describe **el código de un repositorio concreto**: sus decisiones, sus
normas y los chequeos que las verifican. Por eso **no viven siempre en la raíz del repo principal**, sino
en la raíz del repositorio al que pertenece el código del que trata la decisión — el **`<raíz-arq>`** de la
tabla de arriba. Un submódulo con su propio stack tiene sus propios ADR, sus propios estándares y su propio
runner de fitness functions, versionados junto a su código.

> **Esto no afecta a las especificaciones.** `docs/specs/…` (US, WI, FT, TC, investigaciones) se
> resuelve siempre contra `specification.changesPath` / `currentPath` / `archivedPath` de
> `.sdd-devkit/settings.json`, sobre el repositorio principal; la documentación técnica (`docs/architecture/`) y el glosario (`docs/glossary.md`) cuelgan
> directamente de `docs/` del repositorio principal y tampoco se ven afectados. Un skill de arquitectura
> que escriba en un submódulo **no** mueve ni duplica nada bajo `docs/specs/` ni bajo `docs/architecture/`.

### Cómo se resuelve

1. **Detectar los repositorios candidatos** desde la raíz del repo principal:
   - `git submodule status` (o leer `.gitmodules`) lista los submódulos declarados.
   - Adicionalmente, un directorio con su propio `.git` que no esté declarado como submódulo también es
     un repositorio anidado válido.
   - Si no hay ninguno, la raíz de arquitectura **es la raíz del repo principal**: `docs/adr/`,
     `docs/standards/`, `scripts/arch/`. Fin — no se pregunta nada.
2. **Si hay uno o más repositorios anidados**, resolver el destino **preguntando al usuario** con la
   herramienta de preguntas estructuradas del cliente: presentar la raíz principal y cada submódulo
   detectado (ruta relativa + stack detectado, si se conoce) y dejar que elija dónde vive el documento.
   No inferirlo en silencio: un mismo ADR puede pertenecer legítimamente a la raíz (decisión transversal)
   o a un submódulo (decisión de ese componente).
3. **Preguntar una sola vez por invocación.** Resuelta la raíz, todos los documentos de esa corrida
   —ADR, estándar, checks, runner, índices— se escriben bajo ella. En invocaciones en lote (p. ej.
   `arch-discover` generando varios ADR) se resuelve una vez para todo el lote, salvo que el propio lote
   abarque explícitamente varios repositorios.
4. **Todo se resuelve relativo a esa raíz**, sin excepción: los índices (`README.md` de `docs/adr/` y
   `docs/standards/`), la numeración y el runner.

### Consecuencias sobre numeración y auditoría

- **Los secuenciales `ADR-XXX` son globales por raíz de arquitectura**, no por workspace. El repo
  principal y cada submódulo llevan su propia serie: puede existir `ADR-001` en ambos y no es un
  conflicto. Al calcular el siguiente número, leer **solo** el `docs/adr/` de la raíz resuelta.
- Lo mismo vale para los `CR-XXX`: su alcance es el estándar, y el estándar vive en una raíz concreta.
- **`arch-audit` audita una raíz de arquitectura a la vez.** Lee los estándares de esa raíz y ejecuta su
  runner (`<raíz-arq>/scripts/arch/verify.<ext>`), escribiendo el informe en el `docs/audits/` de la
  misma raíz. Auditar varias raíces implica varias corridas.
- **Referencias entre raíces:** un ADR de un submódulo puede citar un ADR de la raíz principal (o al
  revés). Como el mismo número existe en ambas series, el identificador solo no basta: citar **el nombre
  de la raíz** junto al ID (p. ej. `ADR-004 de la raíz principal`) y, si se añade ruta, contarla desde el
  archivo que la escribe hasta la otra raíz (`../../../docs/adr/ADR-004-….md` desde un submódulo de
  primer nivel; un nivel más por cada carpeta intermedia). Ese enlace **no navega en GitHub** —cruza el
  límite entre dos repositorios—, así que el nombre de la raíz es lo que hace legible la referencia.

> **Excepción: `arch-init`.** Al bootstrapear una solución multi-repo decide con el usuario qué raíces
> reciben índices y **delega su creación en `arch-manage`** (`init-indexes`), que los crea para **varias**
> raíces en una sola corrida. Si el proyecto es multi-repo, esas raíces pueden no existir
> todavía: `arch-init` también puede crear el propio repositorio de especificaciones (la raíz principal) y
> los submódulos que originan el resto de raíces, no solo detectar los ya existentes — ver
> `skills/arch-init/references/multi-repo.md`. El resto de skills de arquitectura —`arch-manage`,
> `arch-discover`, `arch-audit`— operan siempre sobre **una** raíz por invocación.

## Identificadores y numeración

| Prefijo | Artefacto | Alcance del secuencial |
|---------|-----------|------------------------|
| `ADR-XXX` | Architecture Decision Record | Global, sobre el `docs/adr/` **de su raíz de arquitectura** |
| `RQ-XXX` · `PRD-XXX` · `SRS-XXX` | Requerimiento externo · Documento de producto · Especificación de requerimientos | **Un solo secuencial** compartido por los tres prefijos, sobre todas las carpetas `RQ-*`, `PRD-*` y `SRS-*` de `docs/specs/changes/requirements/` **+ el archivo**. Un PRD promovido conserva el número como `SRS-XXX`; un número nunca se reutiliza |
| `AC-XXX` | Criterio de aceptación | Por documento padre (`US`, `WI`, `FT`, `RQ`, `SRS`); inmutable. Un `BUG-XXX` no tiene `AC-XXX` |
| `H-XX` · `EV-XX` | Hallazgo · Evidencia de un incidente | Por documento `BUG-XXX` |
| `OB-XX` · `SC-XX` | Objetivo con métrica · Escenario de uso (PRD/SRS) | Por documento `PRD-XXX`/`SRS-XXX` |
| `US-XXX` | Historia de usuario | Global, sobre `docs/specs/changes/user-stories/` **+ el archivo** |
| `TK-XXX` | Tarea técnica | Por historia de usuario padre |
| `WI-XXX` | Tarea de mantenimiento | Global, sobre `docs/specs/changes/work-items/` **+ el archivo** |
| `BUG-XXX` | Incidente | Global, sobre `docs/specs/changes/incidents/` **+ el archivo** |
| `FT-XXX` | Feature ya implementada | Global, sobre `docs/specs/current/` |
| `TC-XXX` | Caso de prueba | Por artefacto padre, sobre su `test-cases/` |
| `TP-XXX` | Plan de pruebas | Global, sobre `docs/specs/changes/test-plans/` |
| `RS-XXX` | Informe de investigación | Por carpeta base de destino, **+ el archivo** cuando la base es `docs/specs/changes/research/` |

Los alcances «global» de esta tabla se calculan sobre la raíz **resuelta** (`changesPath` para SRS/US/WI/BUG/RS/TP, `currentPath` para FT, `archivedPath` para el archivo), no sobre el literal.
| `CR-XXX` | Criterio de cumplimiento de un estándar | Por estándar (y por tanto por raíz de arquitectura); se referencia como `<estándar>/CR-XXX` |

Reglas comunes:

- **Prefijo en MAYÚSCULAS**, secuencial de tres dígitos.
- **Slug / nombre corto:** minúsculas, kebab-case, sin artículos ni palabras vacías; máximo ~5 palabras.
- **Nunca reutilizar un secuencial** ya existente en el alcance correspondiente: leer las carpetas o
  archivos presentes, tomar el número más alto y continuar desde el siguiente.
- **No renumerar ni sustituir** un identificador ya emitido al corregir el artefacto: rompe los índices,
  las líneas de trazabilidad y los reportes que lo citaban. Se edita conservando el ID.
- **No borrar** un artefacto que dejó de aplicar: marcarlo `Obsolete` / `Superseded` / `Deprecated`
  según su ciclo, y conservar la fila por trazabilidad.
- **Límite de longitud del tracker externo:** si el artefacto se vincula a un work item de un sistema
  externo, el nombre completo (`US-XXX-[nombre-corto]`, `TC-XXX-[slug]`…) debe respetar el límite de
  título de ese sistema; si lo supera, acortar el slug antes de crear la carpeta y conservar el título
  completo en el encabezado del documento. Ver [`project-managers/azure-devops.md`](project-managers/azure-devops.md) y [`project-managers/jira.md`](project-managers/jira.md).

## Archivado

El archivado lo hace **el skill que produce el artefacto**, a petición explícita del usuario con el modificador
`archive` (`/work-define US-042 archive`, `/work-plan archive`, `/work-plan BUG-003 archive`, `/requirement-refine SRS-003 archive`,
`/work-research RS-003 archive`); `work-integrate` y `pr-create` **no archivan**. El estado del artefacto no lo
restringe, pero se valida y se informa antes de pedir confirmación. Destino: `<archivedPath>` espejando la
subcarpeta de `<changesPath>`:

| Origen | Destino de archivado |
|--------|----------------------|
| `<changesPath>/requirements/SRS-XXX-[nombre-corto]/` | `<archivedPath>/requirements/SRS-XXX-[nombre-corto]/` |
| `<changesPath>/user-stories/US-XXX-[nombre-corto]/` | `<archivedPath>/user-stories/US-XXX-[nombre-corto]/` |
| `<changesPath>/work-items/WI-XXX-[kebab-case]/` | `<archivedPath>/work-items/WI-XXX-[kebab-case]/` |
| `<changesPath>/incidents/BUG-XXX-[kebab-case]/` | `<archivedPath>/incidents/BUG-XXX-[kebab-case]/` |
| `<changesPath>/research/RS-XXX-[slug]/` (investigación suelta huérfana) | `<archivedPath>/research/RS-XXX-[slug]/` |

**Contrato para el resto del catálogo** — archivar **no** libera el identificador ni hace invisible el
trabajo:

1. **El ID sigue ocupado.** El siguiente secuencial libre se calcula sobre `<changesPath>` **y** `<archivedPath>`.
2. **La carpeta se busca en ambas rutas.** Antes de reportar que un artefacto no existe, buscarlo bajo
   `<archivedPath>`. **No** recrear la carpeta en la ruta activa.
3. **La estructura interna se conserva** intacta (`README.md`, `TK-XXX-*.md`, `test-cases/`,
   `research/`, `progress.md`, `assets/`), así que todo se resuelve relativo a la carpeta encontrada.
4. **Solo `coverage-verify` escribe dentro de un artefacto archivado**, y solo su propio
   `criteria-coverage.md`: es un derivado del artefacto, no trabajo nuevo.

Procedimiento completo, validación de estado, confirmación y reporte: [`archive.md`](archive.md).
