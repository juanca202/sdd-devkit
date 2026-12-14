# Convenciones de identidad, numeración y frontmatter

Referencia de consulta al **escribir el frontmatter y los identificadores** de un ADR, un estándar, un
requerimiento o un criterio (CR). Leer al redactar/editar cualquiera de estos artefactos.

> **Todas las rutas de este documento (`docs/adr/`, `docs/standards/`, `scripts/arch/`) son relativas a la
> raíz de arquitectura (`<raíz-arq>`)** — el repositorio (principal o submódulo) al que pertenece el código
> de la decisión, resuelto antes de escribir nada. La **numeración también es por raíz**: el correlativo
> `ADR-XXX` se calcula sobre el `docs/adr/` de esa raíz y nunca continúa la serie de otra. Ver
> [`${PLUGIN_ROOT}/references/artifacts.md`](../../../references/artifacts.md#raíz-de-arquitectura-adr-estándares-y-fitness-functions).

## Identidad y numeración

| | ADR | Estándar (dominio) | Requerimiento (dentro de un estándar) | Criterio de cumplimiento (dentro del estándar, ligado a un requerimiento) |
|---|---|---|---|---|
| Vive en | `docs/adr/` | `docs/standards/` | Una sección `## <Requerimiento>` dentro del `.md` del estándar | Una fila `CR-XXX` en la tabla única `## Criterios de cumplimiento`, al final del `.md` del estándar (columna `Requerimiento` indica a cuál pertenece) |
| Ubicación | `ADR-XXX-<slug>.md` (prefijo + 3 dígitos; p. ej. `ADR-002-vitest-testing-library.md`) | **Sin código, por nombre.** Simple: `docs/standards/<slug>.md` (p. ej. `testing.md`). Con documentos adicionales: carpeta `docs/standards/<slug>/` con el estándar en `README.md` + los archivos extra dentro | — | — |
| Identidad | `id: ADR-XXX` (p. ej. `ADR-002`) | `name` (p. ej. `Testing Standards`) + `<slug>` de dominio (`testing`) = nombre del archivo/carpeta. **No lleva código.** | `ID` = slug del requerimiento (p. ej. `unit-testing`); referencia legible `<slug-estándar>/<slug-requerimiento>` (p. ej. `testing/unit-testing`) | `CR-XXX` (prefijo + 3 dígitos), **único en el estándar**; referencia global `<slug-estándar>/CR-XXX` (p. ej. `testing/CR-001`) |
| Cómo se numera/nombra | Correlativo en `docs/adr/` + 1; empezar en `001` | El `<slug>` del dominio (kebab-case), único en `docs/standards/`. Hay **pocos** (uno por dominio); no hay correlativo | El `<slug>` del requerimiento (kebab-case), único dentro de su estándar | Correlativo dentro del estándar (a través de **todos** sus requerimientos); empezar en `001` |

- Los `slug` son kebab-case, minúsculas y cortos. El número del ADR y el número de CR son zero-padded a 3 dígitos.
- **Nunca pedir el número del ADR al usuario**: se calcula listando `docs/adr/`. El número del CR se calcula releyendo los `CR-XXX` ya usados en el estándar.
- La **unidad verificable y trazable es el criterio de cumplimiento (CR)**, no el requerimiento. La **referencia global del CR** (`<slug-estándar>/CR-XXX`, p. ej. `testing/CR-001`) es lo que un ADR referencia en `emits`; su fitness function, si es un **script propio** (no hay suite específica de arquitectura; con ArchUnit u otra suite dedicada vive en esa suite, no en `scripts/arch/`), vive en el **archivo de checks de su estándar** (`scripts/arch/checks/<slug-estándar>.<ext>`, p. ej. `checks/testing.mjs` en un repo Node — un archivo por estándar, en el lenguaje del stack del repo), donde el chequeo del CR se localiza por su referencia `CR-XXX` en comentarios y líneas de salida. El requerimiento es la agrupación legible que da contexto a sus CR.
- Si se crean varios ADR en una tanda (p. ej. desde `arch-discover`), **recalcular** el número releyendo `docs/adr/` antes de cada nuevo ADR.

## Frontmatter

### ADR

| Campo | Regla |
|-------|-------|
| `id` | `ADR-XXX` (prefijo + 3 dígitos) |
| `status` | `Draft` · `Proposed` · `Accepted` · `Deprecated` · `Superseded` |
| `last_update` | Fecha de hoy en cada escritura sustantiva |
| `deciders` | Lista de nombres o roles |
| `tags` | Lista de palabras clave (tecnología, dominio) |
| `supersedes` / `superseded_by` | `null` o `ADR-XXX` |
| `emits` | Lista de **referencias de criterio (CR)** que fija, p. ej. `[testing/CR-001]` (o `[]`) |

### Estándar (documento de dominio)

| Campo | Regla |
|-------|-------|
| `name` | Nombre del estándar, p. ej. `Testing Standards`. **El estándar se identifica por su nombre, no lleva código.** |
| `domain` | Slug del dominio **técnico o funcional**, del catálogo canónico (`functional-domains.md`, en esta misma carpeta): `testing`, `architecture`, `api`, `security`, `coding-style`, `frontend`, `persistence`, `devops`, `observability`; otro solo si no encaja = nombre del archivo `<slug>.md` o de la carpeta `<slug>/`. Un aspecto de arquitectura, no un dominio de negocio/DDD ni de internet |
| `status` | `Draft` · `Active` · `Deprecated` · `Superseded` (con `superseded_by: <slug>`) |
| `last_update` | Fecha de hoy en cada escritura |
| `source_adrs` | Lista de **todos** los ADR que aportaron ≥ 1 criterio de cumplimiento (recíproco de `emits`) |
| `tags` | Lista de palabras clave |

### Requerimiento (bloque dentro del estándar)

| Campo | Regla |
|-------|-------|
| `ID` | Slug del requerimiento (p. ej. `unit-testing`), único en su estándar. Referencia legible: `<slug-estándar>/<slug-requerimiento>` (p. ej. `testing/unit-testing`) |
| `status` | `Active` · `Deprecated` · `Superseded`. Es lo que permite retirar **un requerimiento suelto** sin tumbar el estándar entero — el caso habitual cuando un ADR queda superseded. Un requerimiento que no está `Active` **no** se audita (`arch-audit` lo lista y no lo cuenta para el veredicto), pero se conserva en el documento por trazabilidad. Si falta el campo, tratarlo como `Active` |
| Descripción | Párrafo de qué es / cómo se usa / cómo se implementa. **Debe** incluir el enunciado normativo redactado con RFC 2119 / RFC 8174, en MAYÚSCULAS y en el idioma de preferencia (MUST/DEBE, SHOULD/DEBERÍA, MAY/PUEDE… — ver "Resolución de idioma" en `SKILL.md`) |
| `Excepciones` | Casos permitidos, o «Ninguna» |

> Los criterios de cumplimiento (`CR-XXX`) del requerimiento **no** van dentro de este bloque: se listan,
> junto con los de todos los demás requerimientos del estándar, en la tabla única `## Criterios de
> cumplimiento`, al final del documento del estándar (ver siguiente).

### Criterio de cumplimiento (fila `CR-XXX` en la tabla única `## Criterios de cumplimiento`)

| Columna | Regla |
|-------|-------|
| `ID` | `CR-XXX` (prefijo + 3 dígitos), **único en el estándar** (correlativo a través de todos sus requerimientos). Referencia global: `<slug-estándar>/CR-XXX` (p. ej. `testing/CR-001`) |
| `Requerimiento` | El `ID` (slug) del requerimiento al que pertenece este criterio (p. ej. `unit-testing`) — traza la fila de vuelta a su bloque `## <Requerimiento>` |
| `Descripción` | Qué se mide (umbral, check, evidencia); si es normativa, usar RFC 2119 en MAYÚSCULAS y en el idioma de preferencia (MUST/DEBE, SHOULD/DEBERÍA, MAY/PUEDE…) |
| `Etapa` | Dónde y cuándo se valida. Enum fijo: `Local` (local/build, antes de subir cambios: lo corre el desarrollador o el agente), `CI/CD` (pipeline, por ser pesado o requerir entorno integrado), `Ambos` (local para feedback rápido y revalidado en el pipeline como compuerta), `PR/Review` (regla semántica sin runner automatizado, validada por una persona o un LLM en el pull request) |
| `Alcance` | A qué código aplica. Enum fijo: `Todo` (todo el repositorio; con línea base, la deuda existente se tolera solo según `## Estrategia de Línea Base`), `Código nuevo` (solo código nuevo o modificado, p. ej. quality gate sobre New Code), `Legacy` (código existente: criterio de no degradación, la métrica actual no puede empeorar). Sin sección de línea base, todos los CR llevan `Todo` |
| `Enfoque` | `bloqueante` (por defecto) = su incumplimiento hace fallar el gate; `warning` = se reporta sin tumbar el gate. Se implementa **dentro del chequeo del CR** en el archivo de checks de su estándar (no en el nombre del archivo) |
| `Mecanismo` | Con qué se verifica: nombre de la herramienta (p. ej. ArchUnit, JaCoCo, SonarQube), `Script propio` o `Manual`. Reemplaza a la antigua columna `Automatizable`: `Manual` = criterio no automatizable (su `Etapa` es `PR/Review`); cualquier otro valor = automatizable como fitness function |
| `Implementación` | Si la verificación existe, **enlace markdown al archivo donde vive**. Con una suite o herramienta dedicada (clases ArchUnit, configuración de dependency-cruiser…), la clase o el archivo de configuración donde está la regla; **`scripts/arch/` es solo para `Script propio`**, cuando no hay suite específica. Con `Script propio`: el archivo de checks de su estándar (`scripts/arch/checks/<slug-estándar>.<ext>`, p. ej. `[checks/testing.<ext>](../../scripts/arch/checks/testing.<ext>)` desde `docs/standards/<slug>.md`; un `../` adicional en la forma de carpeta), donde el chequeo se identifica por su `CR-XXX`; o el archivo/URL de la evidencia externa registrada en el requerimiento (checklist de PR, prompt de validación, job CI, configuración de la herramienta…). `Pending` = la verificación aún no existe; puede anotarse entre paréntesis la regla prevista |
