# Catálogo de migraciones conocidas

Detección y normalización, **por familia**, del contenido que versiones anteriores de SDD Devkit dejaron
con otra estructura. La detección es siempre **estructural** (comparar contra el layout de
`${PLUGIN_ROOT}/references/artifacts.md` y las plantillas vigentes de cada skill) — los artefactos no
llevan marca de versión del plugin. Las reglas transversales (conservar ids, no reescribir redacción,
confirmar antes de escribir) están en el `SKILL.md` y aplican a todas las familias.

En multi-repo, cada familia se evalúa **por repositorio** (repo de especificaciones y cada submódulo),
cada copia contra la plantilla que le corresponde.

---

## 1. Archivos del harness fuera del formato de su plantilla

**Plantillas vigentes:** `${PLUGIN_ROOT}/assets/agents-template.md` (raíz),
`${PLUGIN_ROOT}/skills/arch-init/assets/agents-submodule-template.md` (submódulo) y, para los índices,
`${PLUGIN_ROOT}/skills/arch-manage/assets/` — `adr-index-template.md`, `standards-index-template.md`. Un
índice **ausente** no es un archivo fuera de formato: lo crea `arch-manage` con el primer documento. **`CLAUDE.md` y `.agents/MEMORY.md` ya no tienen plantilla: dejaron de ser parte
del harness** — ver las familias 7 y 11.

**Detección:** `AGENTS.md`, `docs/adr/README.md` o
`docs/standards/README.md` existe pero es **reconociblemente el mismo archivo** (mismo propósito) con
otro formato: le faltan secciones de la plantilla, tiene otros títulos u otro orden, o perdió los
comentarios-marcador (`<!-- … -->` que `arch-manage` usa como punto de inserción en los índices).
Un archivo con un **propósito distinto** al del harness no es un hallazgo de esta familia: mostrarlo y
preguntar si fusionar, reemplazar o dejar como está.

**Normalización** — imponer la estructura de la plantilla sin perder contenido:

1. **Estructura desde la plantilla:** secciones, títulos exactos, orden y comentarios-marcador.
   Restaurar todo marcador que falte — sin ellos `arch-manage` no tiene punto de inserción.
2. **Reubicar el contenido propio** en la sección equivalente: reglas sueltas de un `AGENTS.md`
   artesanal → `# Reglas generales`;
   entradas ya listadas en un índice → **filas de la tabla** del marcador, con el `status` leído del
   frontmatter de cada documento — nunca inferido del índice anterior: en el índice de ADR,
   `| ADR | Estado |` con filas `| [ADR-XXX: Título](ADR-XXX-slug.md) | <status> |` ordenadas por id; en
   el de estándares, `| Nombre | Estado |` con filas `| [Nombre del estándar](<slug>.md) | <status> |`
   (o `<slug>/README.md`), en el orden en que ya estaban. Un índice que todavía lista sus entradas como
   `- [ADR-XXX: Título](…)` / `- [Nombre del estándar](…)` (formato de versiones anteriores) o en una
   tabla sin la columna `Estado` **es un hallazgo de esta familia** aunque conserve título y marcador:
   se convierte a la tabla.
3. **Excepción del stack:** si el `AGENTS.md` original ya describía el stack, ese contenido se
   **preserva** bajo `# Stack tecnológico` (reemplaza el comentario de la plantilla). Si no decía nada
   del stack, la sección queda con el comentario de la plantilla — la rellena `arch-init` en su cierre,
   nunca este skill.
4. **Contenido sin sección equivalente:** conservarlo al final bajo un encabezado propio, nunca
   descartarlo, y mencionarlo al presentar el diff.
5. **Líneas de los índices en `# Fuentes de contexto`:** la plantilla ya no las trae — hay una por índice
   **que exista** (`${PLUGIN_ROOT}/references/harness.md`). Las que el `AGENTS.md` original tenga y
   apunten a un índice existente se **conservan**; no se añade la de un índice que no existe (la añade
   `arch-manage` al crearlo) y la que apunte a un índice ausente se muestra en el diff para quitarla.

Si el usuario declina la normalización de un archivo, dejarlo intacto y registrar en el cierre que queda
fuera de formato — el resto del catálogo lee estos archivos por sus títulos de sección y puede no verlos.

## 2. `.sdd-devkit/settings.json` con claves de versiones anteriores

**Detección:** el archivo existe y su contenido no valida contra
`${PLUGIN_ROOT}/schemas/settings.schema.json` — típicamente por **claves obsoletas** que versiones
anteriores escribían (p. ej. `trackingEnabled` y `trackingUrl` en la raíz, o `specification.artifactRoot`, restos del antiguo CLI de tracking, o `implementation.archiveMode`, que dejó de existir cuando el archivado pasó de los skills de cierre a los skills que producen cada artefacto, que el schema vigente rechaza
por `additionalProperties: false`), o por claves obligatorias que entonces no existían.

**Normalización:** eliminar las claves que el schema rechaza y añadir las obligatorias que falten con los
valores de `${PLUGIN_ROOT}/assets/settings-template.json` — **sin tocar ningún valor
que el usuario ya fijó**. El archivo nunca se reescribe entero.

**Renombres con valor conservado** (no se pierden ajustes del usuario): `specification.testCases.mode` →
`createMode` (mismo valor); `specification.testCases.askDetails` → `createDetailsMode` (`true` → `ask`,
`false` → `never`); `specification.basePath` / `archivePath` → ver la familia 9.

## 3. Glosario en la ruta antigua

**Detección:** existe `docs/specs/glossary.md` (ruta de versiones anteriores) y no `docs/glossary.md`.

**Normalización:** `git mv docs/specs/glossary.md docs/glossary.md` y reescribir las referencias
internas del repo que citaban la ruta antigua. Si ambos existen, no fusionar por cuenta propia:
mostrar ambos y preguntar.

## 4. Documentación técnica de capability en estructura anterior

**Estructura vigente:** `docs/architecture/[capability]/` con `README.md` (propósito, tablas índice y
Observaciones — **sin contratos ni definiciones**), `models/MD-XXX-{slug}.md`, `apis/API-XXX-{slug}.md`
(un archivo por **grupo** de endpoints de una entidad o funcionalidad, con ancla explícita de método+ruta
`<a id="post-invoices">` por operación), `flows/FL-XXX-{slug}.md`, `diagrams/DG-XXX-{slug}.md` y
`assets/`.

**Detección** (cualquiera de estas señales):

- Existe `docs/specs/technical-docs/` (ruta de versiones anteriores), con archivos o carpetas dentro.
- Existe `docs/architecture/[capability].md` como **archivo suelto**, sin carpeta.
- Una carpeta de capability define modelos, flujos o diagramas **dentro del README** (encabezados
  `### MD-…`/`### FL-…`/`### DG-…`) en vez de en sus archivos, o sus archivos no siguen
  `MD-XXX-{slug}.md` / `FL-XXX-{slug}.md` / `DG-XXX-{slug}.md`, o faltan las tablas índice.
- Las **APIs viven en el README** (encabezados `### API-XXX: …` con o sin ancla `<a id="api-xxx">`) en vez
  de en `apis/API-XXX-{slug}.md`.
- Existe `apis/` pero con **un `API-XXX` por operación** (`API-001-crear-factura.md`,
  `API-002-listar-facturas.md`) en vez de un grupo por entidad o funcionalidad, o sus operaciones no llevan
  el ancla de método+ruta.

**Normalización:** mover a `docs/architecture/[capability]/`; extraer cada modelo, flujo y diagrama a su
archivo en `models/`/`flows/`/`diagrams/`, nombrado con su **id heredado tal cual** (un `MD-01` de 2
dígitos → `MD-01-{slug}.md`; no renumerar ni rellenar a 3 dígitos) y el slug kebab-case de su nombre
vigente (congelado desde la migración); crear las tablas índice del README enlazando cada archivo;
conservar fechas y Observaciones.

**Las APIs se reagrupan**, y es el único punto donde los ids **no** se conservan uno a uno: los
`API-XXX` de la estructura anterior eran una operación cada uno, y la vigente es un archivo por **grupo**
de entidad o funcionalidad. Proponer la agrupación al usuario (por el recurso que manipula cada ruta;
`/auth/*` y similares como funcionalidad) y **confirmarla antes de escribir**; luego crear
`apis/API-XXX-{slug}.md` por grupo con ids nuevos que continúan la secuencia de la capability, mover
cada operación intacta a su grupo y darle su ancla de método+ruta sin prefijo de versión. El mapeo
`README.md#api-004` → `apis/API-001-facturas.md#post-invoices` es parte obligatoria del reporte,
porque es el que rompe enlaces entrantes. Si el hallazgo es solo un `apis/` con un archivo por operación,
la reagrupación es la misma sin mover nada de sitio.

Reescribir las referencias internas (secciones Referencias de US/TK/WI) según el mapeo y reportar el
mapeo completo — los consumidores externos al repo no se pueden reescribir desde aquí.

## 5. Artefactos con cabecera visible y marca oculta de estado (anterior al frontmatter)

**Contrato vigente:** `${PLUGIN_ROOT}/references/frontmatter.md` y la plantilla de cada artefacto
(`${PLUGIN_ROOT}/skills/<skill>/assets/*-template.md`): la cabecera de todo artefacto documental es un
**frontmatter YAML en la línea 1**, con claves y valores enumerados en inglés; no existe la cabecera visible
(`**Estado:**`, `**Fecha de creación:**`, `**Repositorios:**`, `**Work Item (ADO):**`…) ni la marca oculta
`<!-- <prefijo>:status=… -->` (`us`, `tk`, `wi`, `bug`, `tc`, `srs`, `rq`, `ft`, `rs`, `diagnosis`,
`discovery`, `validation`, `wireframe`, `work`).

**Alcance:** `README.md` de `US-XXX`, `TK-XXX`, `WI-XXX` (incluido `kind: spike`), `BUG-XXX`, `SRS-XXX` /
`PRD-XXX` / `RQ-XXX`, `FT-XXX`, `RS-XXX`; `TC-XXX-*.md`; `WF-XXX-*.md`; `discovery.md`, `validation.md` y el
dossier de diagnóstico de una `RS-XXX`; `progress.md` y `test-cases-automation.md`. En la ruta activa **y**
en `<archivedPath>` (ahí solo se normaliza si el usuario lo aprueba expresamente: lo archivado se lee, no se
edita, salvo migración).

**Detección:** el archivo **no abre con `---` en la línea 1**, o abre con frontmatter pero conserva debajo
del título líneas `**Campo:**` de cabecera o una marca `<!-- <prefijo>:status=… -->`. Un `progress.md` con
marca `<!-- work:id=… -->` también es un hallazgo (las marcas `<!-- unit:… -->` de cada unidad **se
conservan**: siguen vigentes).

**Normalización** (por archivo, con diff):

1. Construir el frontmatter con las claves de la plantilla vigente del tipo, **mapeando cada línea de la
   cabecera antigua a su clave** — etiqueta visible en cualquier idioma → clave en inglés — sin inventar
   lo que no esté:
   `Estado`/`Status` → `status` · `Fecha de creación`/`Fecha` → `created` · `Última actualización` →
   `updated` · `Repositorio(s)` → `repository` / `repositories` (lista) · `Tipo` del WI → `kind` ·
   `Subtipo` → `subtype` (`técnico` → `technical`, `funcional` → `functional`) · `Timebox` → `timebox` ·
   `Resolución` del spike → `resolution` · `Origen` → `origin` (ruta, sin enlace markdown) · `Historia` /
   `Historia de usuario` → `story` · `Caso de prueba` → `test_case` · `Criterio de aceptación` →
   `criterion` · `Artefacto padre` → `parent` · `Tipo de prueba` → `test_type` (lista) · `Perspectiva` →
   `perspective` (`Límite` → `Boundary`) · `Prioridad` → `priority` (`Alta`/`Media`/`Baja` →
   `High`/`Medium`/`Low`) · `Severidad` del diagnóstico → `severity` (`Crítico`/`Alto`/`Medio`/`Bajo` →
   `Critical`/`High`/`Medium`/`Low`) · `Reproducibilidad` → `reproducibility` · `Asignado a` → `assignee` ·
   `Creado por` / `Reportado por` → `created_by` / `reported_by` · `Requerimiento` → `requirement` ·
   `Spike de origen` → `spike` · `Promovido a SRS` → `promoted_from` + `promoted_at` · `Aprobación de
   negocio` → `business_approval` · `Dueño de la definición` → `definition_owner` · `Documento fuente` →
   `source_document` (`name`, `path`) · `Tipo de solución` → `solution_type` + `responsive` · `Requerimientos
   relacionados` → `related` · `Work Item (<Sistema>)` → `work_item` (`system` = el nombre corto entre
   paréntesis, `id` = el número, `url` = el destino del enlace) · `INVEST` / `DoR` (indicadores 🟢/🟡/🔴)
   → `invest` / `dor` (`met`, `partial`, `not_met`, `total`).
   Añadir siempre `id` (del título o del nombre de carpeta/archivo) y `type` (según la plantilla). Los
   valores enumerados se escriben en inglés aunque la cabecera antigua estuviera en otro idioma; el texto
   libre se copia tal cual.
2. Si la marca oculta y la línea visible discrepan en el `status`, prevalece la **marca oculta** (era la
   que leían los skills) y se reporta.
3. Eliminar la cabecera visible y la marca oculta; el título `# <ID>: …` queda como primera línea del
   cuerpo. Todo lo demás del documento se conserva byte a byte.
4. **US además:** si el `README.md` trae la sección `## Validación` (Complejidad sugerida, INVEST, DoR),
   **moverla** a un `story-validation.md` hermano según
   `${PLUGIN_ROOT}/skills/work-define/assets/story-validation-template.md` (frontmatter `type:
   story-validation`, `story: ./README.md`, `updated`, `story_points`), conservando las tablas tal cual y
   recalculando `invest` / `dor` del frontmatter del `README.md` desde ellas. Si la US no tenía Validación,
   crear el `story-validation.md` con las tablas en blanco (marcadores de la plantilla) y `invest`/`dor` a
   0: es una laguna para `work-define`, no se rellena aquí.
5. Verificar que el bloque resultante es YAML válido (sin `{{…}}`, textos con `:` o `#` entrecomillados)
   antes de escribir.

Lo no derivable (una clave obligatoria de la plantilla sin línea equivalente en la cabecera antigua) se
omite y queda como laguna reportada, para cerrarse con el skill dueño. Los consumidores de este repo
(índices `test-cases/README.md`, tablas de US derivadas) no cambian: siguen citando ids y rutas.

## 6. Estándares de dominio con formato anterior

**Detección:** un `docs/standards/…` con tablas de criterios **por requerimiento** en vez de la tabla única
`## Criterios de cumplimiento`, sin columna `Requerimiento`, con las columnas anteriores `Automatizable` y
`Verificación` en lugar de `Etapa` · `Alcance` · `Mecanismo` · `Implementación`, o con
`yes`/`no`/`TODO`/`N/A` en vez de **enlace o `Pending`**.

**Normalización:** consolidar en la tabla única (ids `CR-XXX` conservados), con las columnas vigentes
`ID | Requerimiento | Descripción | Etapa | Alcance | Enfoque | Mecanismo | Implementación`
(plantilla `${PLUGIN_ROOT}/skills/arch-manage/assets/standard-template.md`). Las columnas anteriores se
convierten así, sin inventar lo que no se pueda derivar:

| Antes | Ahora |
|-------|-------|
| `Automatizable: no` | `Mecanismo: Manual` · `Etapa: PR/Review` |
| `Automatizable: yes` con `Verificación` enlazando `scripts/arch/checks/…` | `Mecanismo: Script propio` · `Etapa: Local` |
| `Automatizable: yes` con otro enlace (clase de pruebas, configuración de una herramienta, job de CI) | `Mecanismo`: el nombre de esa herramienta si el enlace lo deja claro; `Etapa`: `CI/CD` si enlaza un job o pipeline, `Local` si no. Lo que no sea evidente **se pregunta** en la tanda de confirmación |
| `Automatizable: yes` con `Verificación: Pending` | `Mecanismo`: se pregunta (o `Script propio` si el usuario no lo sabe aún) · `Implementación: Pending` |
| `Verificación` (enlace o `Pending`) | `Implementación`, con el mismo valor |
| — | `Alcance: Todo` (un estándar anterior no tiene `## Estrategia de Línea Base`) |

En `Implementación`, si el
chequeo del CR existe en el archivo de checks localizado por convención
(`scripts/arch/checks/<slug-estándar>.<ext>`, con el `CR-XXX` en su contenido), escribir el **enlace**
relativo a ese archivo; si no existe, `Pending`. No crear fitness functions aquí — eso es de
`arch-manage`.

## 7. `CLAUDE.md` heredado del harness

**Estructura vigente:** el harness **no incluye `CLAUDE.md`**. Versiones anteriores de `arch-init` creaban
en cada repositorio un `CLAUDE.md` con una sola línea (`@AGENTS.md`) como puntero de compatibilidad;
`AGENTS.md` es hoy la única fuente de instrucciones para agentes.

**Detección** (por repositorio — raíz principal y cada submódulo):

- Existe un `CLAUDE.md` cuyo contenido útil es **solo** el puntero (`@AGENTS.md`, con o sin líneas en
  blanco o comentarios): es el que dejó una versión anterior del plugin.
- Existe un `CLAUDE.md` **con contenido propio** (reglas, comandos, notas del equipo): no es el puntero del
  plugin, es material del usuario.

**Normalización:**

- **Puntero solo:** proponer **eliminarlo** y hacerlo si el usuario confirma. Antes de proponerlo, verificar
  que ese repositorio tiene su `AGENTS.md` — si no lo tiene, no borrar nada: informarlo y sugerir
  `/arch-init` primero, porque borrar el puntero sin el archivo al que apunta deja al repositorio sin
  instrucciones.
- **Contenido propio:** **nunca borrarlo sin más.** Proponer reubicar su contenido en las secciones
  equivalentes de `AGENTS.md` (misma mecánica que la familia 1: reglas sueltas → `# Reglas generales`,
  contenido sin sección equivalente al final bajo su propio encabezado) y, una vez vaciado y confirmado el
  diff, eliminar el archivo. Si el usuario declina la reubicación, dejarlo intacto y registrar en el cierre
  que su contenido no lo verá el resto del catálogo, que lee `AGENTS.md`.
- En ambos casos la eliminación va en el plan con su propia confirmación, y en multi-repo se evalúa **una
  vez por repositorio** — el usuario puede querer conservarlo en uno y no en otro.

## 8. Referencias internas a rutas movidas

**Detección:** tras aplicar las familias 3, 4, 6, 7, 9, 10, 11 o 15, quedan en el repositorio citas a las rutas antiguas
(secciones Referencias de US/TK/WI, índices, prosa de documentos del proyecto).

**Normalización:** reescribirlas según el mapeo viejo → nuevo de esta corrida. Es el **último paso** de
toda migración que mueva rutas, no una familia opcional. Lo que cite esas rutas desde fuera del repo
(tracker externo, wikis) solo puede reportarse en el mapeo del cierre.

## 9. Layout de especificaciones anterior (`basePath` / `archivePath`) y `coverage.md`

**Layout vigente** (`${PLUGIN_ROOT}/references/artifacts.md` § Resolución de las rutas de especificación):
tres raíces en `.sdd-devkit/settings.json` → `specification.changesPath` (default `docs/specs/changes/`:
`user-stories/`, `work-items/`, `incidents/`, `requirements/`, `research/`, `test-plans/`), `specification.currentPath` (default
`docs/specs/current/`: los `FT-XXX-…/` directamente) y `specification.archivedPath` (default
`docs/specs/archived/`, espejo de `changesPath`).

**Detección** (cualquiera de estas señales; en multi-repo, sobre el repo de especificaciones):

- `settings.json` trae `specification.basePath` o `specification.archivePath` (claves que el schema
  vigente rechaza), o le faltan `changesPath` / `currentPath` / `archivedPath`.
- Existe algún `coverage.md` dentro de la carpeta de un artefacto (nombre anterior del reporte de `coverage-verify`, hoy `criteria-coverage.md`).
- Existe alguna de las carpetas del layout anterior con contenido: `docs/specs/user-stories/`,
  `docs/specs/work-items/`, `docs/specs/requirements/`, `docs/specs/research/`, `docs/specs/features/`
  o `docs/archive/` (o sus equivalentes bajo un `basePath`/`archivePath` no default).

**Normalización** — dos partes, cada una con su propia confirmación en el plan:

1. **Claves.** En `settings.json`, sin reescribir el archivo entero: `basePath` → se elimina y su valor
   pasa a ser la base de `changesPath` (`docs/specs/` → `docs/specs/changes/`; un valor no default
   `X/` → `X/changes/`) y de `currentPath` (`X/current/`); `archivePath` → `archivedPath`, conservando
   el valor si el usuario lo había personalizado (`docs/archive/` default → `docs/specs/archived/`).
   Mostrar el antes/después de las tres claves. Esta parte es la familia 2 aplicada a un caso concreto,
   y se hace **aunque el usuario decline mover las carpetas** — en ese caso las claves nuevas apuntan a
   las rutas antiguas (`changesPath: "docs/specs/"`, `currentPath: "docs/specs/features/"`,
   `archivedPath: "docs/archive/"`), que es un layout válido: el resto del catálogo lo resuelve por las
   claves.
2. **Carpetas.** Proponer, y aplicar solo si se confirma, con `git mv` y en este orden:
   `docs/specs/user-stories/` → `<changesPath>/user-stories/`; `docs/specs/work-items/` →
   `<changesPath>/work-items/`; `docs/specs/requirements/` → `<changesPath>/requirements/`;
   `docs/specs/research/` → `<changesPath>/research/`; `docs/specs/features/*` → `<currentPath>/`
   (los `FT-XXX-…/` quedan directamente bajo la raíz, sin subcarpeta `features/`); `docs/archive/*` →
   `<archivedPath>/` (conservando `user-stories/`, `work-items/`, `research/`). Si el destino ya existe
   con contenido, no fusionar por cuenta propia: mostrar ambos y preguntar. Las carpetas se mueven
   **completas y tal cual** — `README.md`, `TK-XXX-*.md`, `test-cases/`, `research/`, `progress.md`,
   `criteria-coverage.md`, `assets/` — sin renumerar ni editar nada dentro. Dejar `docs/specs/` sin las carpetas
   antiguas vacías.

3. **Reportes de cobertura con el nombre anterior.** Un `coverage.md` dentro de la carpeta de una US, WI o FT
   (activa o archivada) es el reporte de `coverage-verify` con su nombre antiguo: proponer `git mv` a
   `criteria-coverage.md` en la misma carpeta, conservando el contenido y su marca de pie
   `<!-- coverage-verify:verdict=… -->` tal cual (la caché de frescura sigue siendo válida). Esta parte se
   detecta y aplica aunque las carpetas ya estén en el layout vigente.

Después, la familia 8 reescribe las referencias internas (`docs/specs/user-stories/…` →
`docs/specs/changes/user-stories/…`, `docs/specs/features/…` → `docs/specs/current/…`, `docs/archive/…`
→ `docs/specs/archived/…`, y los enlaces relativos entre artefactos que cambiaron de profundidad) y
reporta el mapeo viejo → nuevo; los trackers externos que citaban rutas del repo solo pueden
reportarse.

## 10. Wireframes guardados en la carpeta de capability

**Ubicación vigente** (`${PLUGIN_ROOT}/references/artifacts.md` § Layout del harness): un `WF-XXX` es un
recurso del **artefacto de implementación** que lo origina y vive en `wireframes/WF-XXX-{slug}.md` (+ su
`.svg` hermano) **dentro de la carpeta de ese artefacto** (`SRS-XXX-…/`, `US-XXX-…/` o `WI-XXX-…/`). No es
documentación de arquitectura: `docs/architecture/[capability]/` no tiene `wireframes/` ni tabla índice
«Wireframes».

**Detección** (cualquiera de estas señales):

- Existe `docs/architecture/[capability]/wireframes/` con archivos `WF-*`.
- El `README.md` de una capability tiene una sección o tabla índice «Wireframes».

**Normalización:**

1. **Resolver el artefacto de origen de cada wireframe**: el campo **Origen** del frontmatter de su `.md`, o
   la columna Origen de su fila en el índice de la capability; si falta o apunta a un artefacto que no
   existe, buscar qué SRS/US/WI lo enlaza. Si lo enlazan varios, el origen es el más antiguo de la cadena
   (el SRS antes que sus US). **Si no se puede determinar, no adivinar:** listarlo en el plan y preguntar.
2. **Mover con `git mv`** cada par `.md` + `.svg` (y sus variantes de estado `WF-XXX-{slug}-*.svg`) a
   `<carpeta del artefacto de origen>/wireframes/`, esté el artefacto en `changesPath` o ya archivado en
   `archivedPath`. El **id heredado se conserva tal cual** aunque la secuencia de la carpeta destino quede
   con huecos o no empiece en `001`; solo si dos wireframes con el mismo id caen en la misma carpeta,
   mostrar el choque y preguntar cuál se renumera. Actualizar el enlace **Origen** del `.md` a `../README.md`.
3. **Limpiar la capability:** quitar la sección «Wireframes» de su `README.md` y la carpeta `wireframes/`
   vacía. Si la capability queda sin ningún elemento (`models/`, `apis/`, `flows/`, `diagrams/` vacíos o
   inexistentes y un README con solo Propósito y Observaciones), proponer eliminarla con su propia
   confirmación — no borrarla en silencio.
4. **Reescribir los enlaces** (familia 8): sección 11 y «Enlaces y archivos de apoyo» de los SRS,
   Referencias de US/TK/WI y cualquier documento de `docs/architecture/` que los citara, según el mapeo
   `docs/architecture/[capability]/wireframes/WF-XXX-…` → `<artefacto>/wireframes/WF-XXX-…`. En los SRS,
   quitar además la columna «Capability» de la tabla de la sección 11. El mapeo completo va en el reporte.

## 11. `.agents/MEMORY.md` heredado del harness

**Estructura vigente:** el harness **no incluye `.agents/MEMORY.md`**. Versiones anteriores de `arch-init`
creaban ese archivo en la raíz principal como memoria de preferencias del proyecto, y lo incluían desde la
sección Fuentes de contexto de `AGENTS.md` (`@.agents/MEMORY.md`; `@../.agents/MEMORY.md` en un submódulo).
Hoy las reglas y la memoria persistente del proyecto viven **solo** en `AGENTS.md`, bajo
`# Reglas generales`.

**Detección** (cualquiera de estas señales; en multi-repo, por repositorio):

- Existe `.agents/MEMORY.md`.
- La sección Fuentes de contexto de un `AGENTS.md` conserva la línea `@.agents/MEMORY.md` (raíz) o
  `@../.agents/MEMORY.md` (submódulo, a cualquier profundidad de `../`).

**Normalización:**

1. **Reubicar el contenido** de `.agents/MEMORY.md` en el `AGENTS.md` del **mismo repositorio**, con la
   mecánica de la familia 1: preferencias y reglas operativas → `# Reglas generales`, conservando la
   redacción; contenido sin sección equivalente → al final bajo su propio encabezado. Si el archivo describía
   el stack y `AGENTS.md` no, aplica la excepción del stack de la familia 1; si ambos lo describen y
   discrepan, no fusionar por cuenta propia: mostrar ambos y preguntar. Un `MEMORY.md` que es solo el stub
   de la plantilla anterior (título, párrafo introductorio y comentario, sin entradas) no tiene nada que
   reubicar.
2. **Actualizar Fuentes de contexto:** quitar la línea `@.agents/MEMORY.md` del `AGENTS.md` de la raíz; en
   el de cada submódulo, sustituir la línea `@../.agents/MEMORY.md` por la vigente de
   `agents-submodule-template.md` (`@../AGENTS.md`, con la misma profundidad de `../`).
3. **Eliminar `.agents/MEMORY.md`** una vez vaciado y confirmado el diff, y la carpeta `.agents/` si queda
   vacía (si tiene otro contenido, es del usuario: no tocarla). La eliminación va en el plan con su propia
   confirmación. Antes de proponerla, verificar que ese repositorio tiene su `AGENTS.md` — si no lo tiene, no
   borrar nada: informarlo y sugerir `/arch-init` primero.

Si el usuario declina, dejar el archivo intacto y registrar en el cierre que su contenido no lo verá el
resto del catálogo, que lee `AGENTS.md`.

## 12. Referencias a archivos del proyecto sin enlace

**Regla vigente** (`${PLUGIN_ROOT}/references/linking.md`): en artefactos, documentos e informes, toda
mención a un archivo o carpeta existente del proyecto —un identificador con archivo propio (`US-XXX`,
`TK-XXX`, `WI-XXX`, `FT-XXX`, `RS-XXX`, `RQ-XXX`, `TC-XXX`, `TP-XXX`, `SRS-XXX`, `ADR-XXX`, `MD-XXX`, `API-XXX`,
`FL-XXX`, `DG-XXX`, `WF-XXX`), una ruta, «el README de X»— es un enlace Markdown que lo abre. Versiones
anteriores del catálogo escribían el identificador o la ruta en código (`` `WF-001` ``,
`` `docs/architecture/core/` ``) sin enlace.

**Detección** (bajo `<changesPath>`, `<currentPath>`, `<archivedPath>`, `docs/architecture/`, `docs/adr/`,
`docs/standards/` y `docs/audits/`): un identificador de la lista, o una ruta relativa a la raíz del
repo, que aparece **fuera de un enlace** (`[...](...)`), fuera de un bloque de código o de un comando, y
cuyo archivo **existe** en el repositorio. Se excluyen las marcas ocultas y el frontmatter, los campos
que leen los scripts del harness, los nombres de rama y los mensajes de commit, y los identificadores sin
archivo propio (`AC-XXX`, `FR-XXX`, `NFR-XXX`, `BR-XXX`, `CR-XXX`) — ver «Qué no se enlaza» en
`linking.md`.

**Normalización:** envolver cada mención en su enlace, con el identificador o la ruta como texto y la
ruta **relativa al archivo que contiene el enlace** como destino, resolviendo siempre el archivo real en
disco (`WF-001` → el único `WF-001-*.md` que exista en la carpeta que corresponda; una ruta en código →
esa ruta). Si el identificador es ambiguo (dos artefactos con el mismo id en carpetas distintas, p. ej.
uno activo y uno archivado), no adivinar: listar las opciones y preguntar. Dentro de un mismo párrafo
basta enlazar la primera aparición; en tablas y listas, cada celda. **No se cambia la redacción**, solo
se añade el enlace. Una mención cuyo archivo no existe no es un hallazgo de esta familia: se reporta
como enlace roto o referencia huérfana en el cierre, sin inventar destino.

Esta familia corre **después** de todas las que mueven rutas (3, 4, 6, 7, 9, 10, 15) y de la 8, para enlazar
contra el layout ya vigente. Como puede tocar muchos archivos, el plan la presenta con el **conteo por
carpeta** y una muestra del antes/después; el usuario puede aprobarla por carpeta.

## 13. `AGENTS.md` sin la regla de especificaciones archivadas

**Estructura vigente:** el `AGENTS.md` de la **raíz principal** (el repositorio que contiene
`.sdd-devkit/settings.json`; en multi-repo, el de especificaciones) trae bajo `# Reglas generales` la regla
fija «Especificaciones archivadas: solo lectura» de `agents-template.md`. Como `AGENTS.md` se carga en
toda sesión, la regla protege `<archivedPath>` también cuando se trabaja **sin invocar ningún skill** —
la prohibición de escribir de `${PLUGIN_ROOT}/references/archive.md` solo la leen los skills. Versiones
anteriores de `arch-init` no la incluían.

**Detección:** ese `AGENTS.md` existe y su sección `# Reglas generales` no contiene la regla de la
plantilla ni una regla propia equivalente (una que declare de solo lectura la carpeta de
`specification.archivedPath` o su ruta literal). Los `AGENTS.md` de los submódulos **no** son hallazgo:
heredan la regla por `@../AGENTS.md` y la plantilla de submódulo no la lleva. Si no hay `AGENTS.md` en la
raíz principal, tampoco: sugerir `/arch-init`.

**Normalización:** insertar la regla, copiada **tal cual** de
`${PLUGIN_ROOT}/assets/agents-template.md` (con su comentario-marcador), como **primera**
regla de `# Reglas generales`, sin tocar ni reordenar las reglas del usuario. Si el usuario ya tenía una
regla propia sobre el mismo tema que la contradice (p. ej. «mantener sincronizados los specs archivados»),
no decidir por cuenta propia: mostrar ambas y preguntar cuál queda. Cuando la familia 1 ya va a normalizar
ese mismo `AGENTS.md`, la regla entra con la estructura de la plantilla y esta familia no añade un
hallazgo aparte.

Si el usuario declina, registrar en el cierre que los specs archivados quedan protegidos solo dentro de
los skills del catálogo, no en el trabajo libre con el agente.

## 14. Casos de prueba con el tipo `Visual Test`

**Valores vigentes de `test_type`** (`${PLUGIN_ROOT}/skills/test-define/references/writing-test-cases.md`): `Manual`, o uno
o varios de `Unit`, `Integration`, `API Test`, `Content Test`, `Style Test`, `E2E`. Versiones anteriores
tenían un único tipo `Visual Test` para toda verificación de interfaz que no fuera un recorrido completo;
hoy se separa en `Content Test` (qué se muestra: textos, etiquetas, mensajes, datos visibles) y
`Style Test` (cómo se ve: layout, colores, tipografía, espaciado, snapshots).

**Detección** (bajo `<changesPath>`, `<currentPath>` y `<archivedPath>`): un `TC-XXX-*.md` cuyo
`test_type` contiene `Visual Test`, la columna «Tipo de prueba» de un índice `test-cases/README.md` que lo
lista, la columna `Tipo` de un `criteria-coverage.md` que lo usa, o el `test_type` del frontmatter de un
incidente (`incidents/BUG-XXX-*/README.md`).

**Normalización:** por cada TC, decidir el reemplazo **leyendo sus pasos y su resultado esperado**, no el
título: `Style Test` si solo verifica apariencia; `Content Test` si solo verifica el contenido mostrado;
`[Content Test, Style Test]` si verifica ambas cosas. Si el TC no permite decidirlo, **preguntar** en vez
de asumir (por defecto se propone `Style Test`, que es lo que `Visual Test` describía). Se conserva la
posición del tipo en la lista (entre `API Test` y `E2E`) y no se toca nada más del TC. Después, regenerar
el índice `test-cases/README.md` de cada carpeta afectada con el valor nuevo y reemplazar el tipo en las
filas de los informes que lo citaban (en un incidente, por el tipo con el que realmente se ejecutó la prueba); un TC que pasa a dos tipos **no** añade filas a un
`criteria-coverage.md` ya emitido: eso lo recalcula `coverage-verify` en su siguiente corrida.

Si el usuario declina, registrar en el cierre que esos TC quedan con un tipo que `work-implement` y
`coverage-verify` ya no reconocen.

## 15. Plan y suites en el frontmatter del TC (anterior a `TP-XXX`)

**Estructura vigente** (`${PLUGIN_ROOT}/skills/test-define/references/plans-and-suites.md` y
`${PLUGIN_ROOT}/skills/test-define/assets/test-plan-template.md`): la pertenencia de un caso a un plan y a
sus suites vive **solo** en `<changesPath>/test-plans/TP-XXX-[slug].md`. El `TC-XXX` **no** lleva `plan`
ni `suites` en su frontmatter; el índice `test-cases/README.md` **no** tiene columnas Plan/Suites — bajo
la tabla lleva la línea `Planes de prueba:` con el enlace al `TP-XXX`.

Versiones anteriores guardaban `plan: "…"` y `suites: […]` en el frontmatter de cada TC y copiaban esos
valores a columnas del índice.

**Detección** (bajo `<changesPath>`, `<currentPath>` y `<archivedPath>`):

- Un `TC-XXX-*.md` cuyo frontmatter declara la clave `plan` y/o `suites`.
- Un índice `test-cases/README.md` cuya tabla tiene columnas **Plan** y/o **Suites**.

Un TC o un índice sin esas claves/columnas no es hallazgo de esta familia, aunque el proyecto aún no tenga
`test-plans/` (los planes se crean al generar TCs nuevos con `test-define`).

**Normalización:**

1. **Agrupar** los TC detectados por el valor de `plan` (tal cual, sin renombrar). Si un TC trae `suites`
   y no `plan`, agruparlo bajo el nombre del proyecto (`projectManagement.project` resuelto, o el nombre
   de la carpeta raíz del repo) y anotarlo en el plan de la corrida; si hay varios candidatos de nombre,
   **preguntar** en vez de inventar.
2. **Por cada nombre de plan distinto**, buscar en `<changesPath>/test-plans/` un `TP-*.md` cuyo `name`
   coincida: si existe, se **actualiza**; si no, se crea el siguiente `TP-XXX` (secuencial global de tres
   dígitos sobre esa carpeta; crear `test-plans/` si no existe) con la plantilla vigente. `status: Ready`;
   `created` / `updated` = fecha de la corrida; `created_by` = `git config user.name` (vacío si no hay);
   `work_item` se omite salvo que el usuario aporte el id del Test Plan del gestor — **no** se inventa.
3. **Suites del `TP-XXX`:** la unión de los nombres en `suites` de los TC del grupo (y los que el plan
   ya listaba). Descripción: `—` (no inventar reglas); la columna «Casos» se recalcula al final. No se
   anidan suites.
4. **Filas de «Casos de prueba»:** una por TC del grupo, con enlace relativo desde `test-plans/` al
   archivo del TC (aunque esté bajo `<archivedPath>/`), título del TC, enlace al artefacto padre, criterio,
   prioridad y suites separadas por ` · `. Ordenar por padre y luego por TC. No duplicar un TC que ya
   figure en el plan: actualizar su fila.
5. **Alcance** del `TP-XXX` nuevo: dejar el marcador de la plantilla si el original no aporta texto; no
   redactar alcance aquí.
6. **Quitar** del frontmatter de cada TC migrado las claves `plan` y `suites` enteras. No tocar el resto
   del TC (id, pasos, criterio, redacción).
7. **Índices `test-cases/README.md`:** quitar las columnas Plan y Suites; bajo la tabla, asegurar la línea
   `Planes de prueba:` con el enlace relativo a cada `TP-XXX` que contenga casos de esa carpeta
   (reemplazar si ya existía una lista incompleta). Regenerar solo esas partes — no reescribir títulos ni
   otras columnas.
8. **Familia 8** después: reescribir citas internas si algún enlace quedó roto por la creación de
   `test-plans/` (poco frecuente; el mapeo viejo → nuevo de esta familia es «claves `plan`/`suites` del
   TC → fila en `TP-XXX`»).

Si el usuario declina, registrar en el cierre que esos TC siguen con `plan`/`suites` en el frontmatter —
`test-define` y el resto del catálogo ya no los leen como fuente de pertenencia y pueden sugerir de nuevo
`/plugin-migrate`.
