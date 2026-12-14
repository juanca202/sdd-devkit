# Opciones de `.sdd-devkit/settings.json`

Referencia completa de cada opción de `.sdd-devkit/settings.json`: para qué sirve y qué skill o regla transversal la resuelve. `arch-init` crea este archivo al inicializar un proyecto de código o de pruebas, y `harness-manage` lo crea en un proyecto solo de planificación y es quien lo consulta y modifica después (`/harness-manage show`, `set`, `connect`). Existe **una sola vez por solución**, en la raíz principal (no en el plugin): en un repo único, su raíz; en una solución multi-repo, la raíz del **repo de especificaciones** — **nunca** dentro de un submódulo, ni duplicado ahí. Los skills lo localizan subiendo desde el directorio de trabajo hasta encontrarlo, así que un agente que trabaja dentro de un submódulo lee el del repo principal; si aparece más de uno, gana el más alto y el sobrante debe eliminarse. Ver la introducción en el [README](README.md#configuración-del-proyecto) y [`references/README.md`](references/README.md#bloques--ejecutar-no-interpretar). El schema formal —tipos, enums y campos obligatorios— vive en [schemas/settings.schema.json](schemas/settings.schema.json); la plantilla mínima en [assets/settings-template.json](assets/settings-template.json).

---

## `language`

| Campo | Valores | Para qué sirve |
|-------|---------|-----------------|
| `language` | `es` · `en` · `fr` · `de` · `it` | Idioma en el que cada skill redacta artefactos y mensajes al usuario. Sin este valor, el skill lo infiere del contexto o pregunta — ver [references/language.md](references/language.md). |

## `specification`

Rutas de las especificaciones (cambios, estado actual y archivado) y política de casos de prueba al planificar. Las tres rutas son la **fuente de verdad del layout**: cada ruta literal del catálogo (`docs/specs/changes/…`, `docs/specs/current/…`, `docs/specs/archived/…`) es el valor por defecto de su clave y se sustituye por el valor del repo — ver [references/artifacts.md](references/artifacts.md).

| Campo | Valores | Para qué sirve |
|-------|---------|-----------------|
| `changesPath` | ruta relativa (ej. `docs/specs/changes/`) | Dónde viven las especificaciones que **cambian** el sistema: `user-stories/US-XXX-…` (con sus `TK-XXX` y `TC-XXX`), `work-items/WI-XXX-…`, los incidentes `incidents/BUG-XXX-…`, `requirements/SRS-XXX-…` y las investigaciones sueltas `research/RS-XXX-…`. Reemplaza a `basePath`. |
| `currentPath` | ruta relativa (ej. `docs/specs/current/`) | Dónde viven los features `FT-XXX-…` que describen el sistema **tal como está**: los que descubre `work-research` (flujo *Analizar legado*) o documentan funcionalidad existente. Cuelgan directamente de esta ruta, sin subcarpeta. |
| `archivedPath` | ruta relativa (ej. `docs/specs/archived/`) | Dónde el skill que produce cada artefacto lo archiva cuando el usuario lo pide con el modificador `archive` (`work-define`, `work-plan`, `requirement-refine`, `work-research`), espejando las subcarpetas de `changesPath`; `work-integrate`/`pr-create` no archivan. Reemplaza a `archivePath`. Ver el contrato de archivado en [references/artifacts.md](references/artifacts.md). |
| `testCases.createMode` | `ask` · `always` · `never` | Si `work-define`/`work-plan` ofrecen `test-define` al dejar una historia o sus tareas en `Ready`: preguntando, invocándolo directo o sin ofrecerlo. Detalle en [references/planning.md](references/planning.md). |
| `testCases.createDetailsMode` | `ask` · `never` | Si `test-define` entrevista al usuario (entorno, roles, datos, escenarios de error) antes de generar los `TC-XXX`, o aplica valores por defecto documentados y anota los supuestos. No cambia el alcance: siempre cubre todos los criterios de aceptación. |

## `implementation`

Ritmo de confirmación y control de flujo durante `work-implement`. Detalle en [references/implementation.md](references/implementation.md).

| Campo | Valores | Para qué sirve |
|-------|---------|-----------------|
| `confirmByUnit` | `always` · `never` | Si se pide confirmación del usuario por cada unidad de trabajo implementada. |
| `uncommittedChanges` | `commit` · `stash` · `ask` | Qué hacer con cambios sin commitear al iniciar o reanudar una sesión de implementación. |
| `workTree` | `ask` · `always` · `never` | Si el trabajo se aísla en un git worktree temporal. Con worktrees, **el árbol principal no se toca**: la rama del artefacto se crea y se usa desde su propio worktree, y la rama en la que estás al empezar es la misma al terminar (ver [`work-implement/references/worktrees.md`](skills/work-implement/references/worktrees.md)). |
| `workTreePath` | ruta (por defecto `.worktrees/`) | Dónde crear los worktrees, **relativa a la raíz del repositorio de código afectado**: el repo principal en un repo único o monorepo; **cada submódulo afectado** en multi-repo (un worktree por repositorio tocado). El repositorio de especificaciones nunca se clona en un worktree. Detalle en [`work-implement/references/worktrees.md`](skills/work-implement/references/worktrees.md). |
| `maxParallel` | entero, `-1` = sin límite | Máximo de tareas ejecutándose en paralelo. |
| `handoff` | `always` · `ask` | Al cerrar el alcance implementado, si se invoca directo el siguiente skill del ciclo o se presentan las opciones y se espera la elección del usuario. |
| `scope` | `code` · `tests` · `none` | Qué implementa este repositorio. `code` (por defecto si se omite): código de aplicación con sus pruebas — los cuatro tipos de `work-implement`. `tests`: **solo pruebas automatizadas** (API, E2E, de contenido y de estilo) contra un sistema desplegado cuyo código vive en otro lugar — solo tipos `TC-XXX`/`FT-XXX`, URLs y credenciales desde `.env` vía el módulo de configuración, registro en `test-cases-automation.md` en vez de `progress.md`, unidad de confirmación y commit = el artefacto padre (US/WI/FT) completo y no cada TC, una prueba en rojo contra el sistema **se queda en rojo** y se registra como hallazgo (nunca se marca `skip`/`fixme` ni se corrige: detectar ese error es el objetivo del repo), `quality-check` audita solo el código propio del repo (tipado, lint, build, unit de helpers) y no ejecuta ni cuenta esos specs en su veredicto, `coverage-verify` lee su ejecución de `test-cases-automation.md` y un `FAIL` fiel al TC cuenta como criterio cubierto con hallazgo, `test-define` solo asigna tipos `Manual`/`API Test`/`Content Test`/`Style Test`/`E2E` (nunca `Unit` ni `Integration`, que son pruebas de desarrollo y viven junto al código), y las pruebas `E2E`/`Content Test`/`Style Test` exigen explorar el sistema desplegado con un MCP (Playwright o Chrome DevTools en web; Maestro en móvil) — sin él, `work-implement` avisa y no inventa selectores. Lo escribe `arch-init` al clasificar un proyecto de pruebas; sin la clave, `work-implement` puede detectarlo por `.env` y preguntar una vez. Detalle en [`work-implement/references/test-cases.md`](skills/work-implement/references/test-cases.md#modo-pruebas-implementationscope-tests). **El modo reordena todo el catálogo, no solo `work-implement`:** el repositorio no es de implementación, así que no se diseña ni implementa código funcional; `work-define` no crea `TK-XXX` (su único handoff es `test-define`, más la descarga del requerimiento enlazado —una épica— como `RQ` vía `requirement-refine` al sincronizar); `work-plan` solo registra incidentes `BUG-XXX` (nunca `WI-XXX`); `quality-check` y `code-review` auditan el código propio del repo y son las puertas de cierre; `coverage-verify` **no es puerta y el cierre no lo invoca** (`pr-create`/`work-integrate` lo reportan `N/A`; solo corre a mano si el usuario pide el informe de cobertura `AC↔TC` del sistema bajo prueba); `design-define`, `arch-*` y `work-research` no diseñan ni infieren nada del sistema bajo prueba — wireframes, diseños, modelos, diagramas, flujos o APIs se **solicitan al usuario y se documentan tal cual**. Contrato completo en [`references/scope-tests.md`](references/scope-tests.md). `none`: proyecto **solo de planificación** — aquí solo se especifica y la implementación ocurre fuera; solo aplican `harness-manage`, `requirement-refine`, `work-define`, `test-define`, `design-define`, `work-research` y `arch-manage`, no se crean `TK-XXX` y ningún skill ofrece pasos de implementación o de cierre. Contrato en [`references/scope-none.md`](references/scope-none.md). |
| `repositories.<repo>.scope` | `code` · `tests` (opcional) | **Solo multi-repo.** Excepción de modo para un repositorio concreto, identificado por su nombre git: su valor sustituye a `scope` cuando se trabaja sobre ese repositorio. Caso típico: una solución `code` cuyo submódulo `pagos-e2e` es el **repositorio de pruebas** — `"repositories": { "pagos-e2e": { "scope": "tests" } }`. Ahí solo se automatizan casos de prueba; una prueba en rojo se registra como incidente y su corrección se planifica como `bug-fix` en el repositorio de código. Contrato en [`references/scope-repositories.md`](references/scope-repositories.md). |

## `verification`

Puertas de cierre que ejecuta `work-integrate` antes del merge. Detalle en [references/verification.md](references/verification.md).

| Campo | Valores | Para qué sirve |
|-------|---------|-----------------|
| `qualityCheck.enabled` | `true` · `false` | Si la puerta `quality-check` corre antes del merge. |
| `qualityCheck.confirmFix` | `always` · `never` | Si `quality-check` pide confirmación antes de corregir un fallo, o corrige directo. |
| `codeReview.enabled` | `true` · `false` | Si la puerta `code-review` corre antes del merge. |
| `codeReview.confirmFix` | `always` · `never` | Si `code-review` pide confirmación antes de aplicar la corrección de un hallazgo bloqueante, o la aplica directo. |
| `requirementCoverage.enabled` | `true` · `false` | Si la puerta `coverage-verify` corre antes del merge. |
| `requirementCoverage.confirmFix` | `always` · `never` | Reservado por consistencia con las otras puertas — `coverage-verify` no corrige por sí mismo (solo reporta y delega la ejecución en `quality-check`), así que hoy no tiene efecto. |
| `handoff` | `always` · `ask` | Dentro de `work-integrate`, tras un veredicto de cierre que deja pasar (puertas activas en `APPROVED`/`APPROVED_WITH_NOTES`): continuar con archivado y merge sin preguntar, o pedir confirmación. |

Una puerta con `enabled: false` no bloquea el merge, pero tampoco cuenta como aprobada.

## `escalation`

Límite de intentos ante un problema que no se resuelve, y qué hacer al agotarlo. Corta el bucle de reintentos en los skills que **implementan código o verifican pruebas** (`work-implement`, `quality-check`, `code-review`, `coverage-verify`, `work-integrate`, `arch-audit`) y en los agentes especialistas. Detalle en [references/escalation.md](references/escalation.md).

| Campo | Valores | Para qué sirve |
|-------|---------|-----------------|
| `maxAttempts` | entero, `-1` = sin límite | Intentos consecutivos —diagnóstico → cambio → reverificación— sobre el **mismo** problema antes de escalar. El contador es **por problema** (identificado por su firma: test + assert, regla + archivo), no global, y se reinicia cuando el problema se resuelve o el error pasa a ser genuinamente distinto. |
| `onLimit` | `ask` · `report` | Al agotarlos: presentar el parte de bloqueo y **preguntar** al usuario cómo seguir, sin avanzar hasta su respuesta (`ask`); o registrar el problema como `BLOCKED` en el informe, seguir con lo que no dependa de él y terminar informando lo bloqueado, sin preguntar (`report`, pensado para ejecuciones desatendidas). |

Bloque **opcional**: si falta en `settings.json` se aplican los valores por defecto (`maxAttempts: 3`, `onLimit: ask`), así que una configuración anterior a esta opción sigue siendo válida. El límite es un techo, no una cuota: si al planificar un intento no hay una hipótesis nueva que lo justifique, se escala ya. Un bloqueo abierto nunca cierra en `APPROVED`, y nunca se "resuelve" desactivando el test, saltándolo o relajando el assert.

## `git`

Comportamiento del skill `git-commit`. Detalle en [references/git.md](references/git.md).

| Campo | Valores | Para qué sirve |
|-------|---------|-----------------|
| `commitConfirmation` | `always` · `never` | Si se muestra la propuesta de división en varios commits y se espera confirmación antes de ejecutar el lote. Un commit único nunca se confirma: el mensaje se infiere y se ejecuta tras la validación. |
| `push` | `ask` · `always` · `never` | Política de push tras completar el/los commits. Solo aplica en invocación directa del usuario, nunca cuando `git-commit` es invocado por otro skill (`work-integrate`, `pr-create`). |
| `integrationBranches` | lista de `{ name, commitPolicy }` | Ramas de integración o despliegue del repositorio. Vacía o ausente ⇒ ningún skill asume `main`/`develop`: pregunta cuando necesite resolver una. `commitPolicy: merge` admite commit y merge en local sin confirmación extra; `commitPolicy: pull_request` no admite commit ni merge en local — solo entra trabajo vía pull request. |

## `projectManagement`

Integración opcional con un sistema de tickets externo, usada por `work-plan`, `test-define` y `work-research`. Detalle en [references/project-management.md](references/project-management.md).

| Campo | Valores | Para qué sirve |
|-------|---------|-----------------|
| `enabled` | `true` · `false` | Activa o desactiva la integración. Desactivada ⇒ los artefactos usan ID secuencial local. |
| `provider` | `jira` · `azure-devops` | Proveedor del sistema de tickets. Obligatorio cuando `enabled: true`. |
| `host` | URL | URL base de la instancia (ej. `https://tu-organizacion.atlassian.net`). Obligatorio cuando `enabled: true`. |
| `workspace` | texto | Organización o subdominio en el servicio externo. Obligatorio cuando `enabled: true`. |
| `project` | texto | Clave del proyecto (Jira) o nombre del proyecto (Azure DevOps). Obligatorio cuando `enabled: true`. |
| `connection` | `mcp` · `api` | Cómo se conecta el plugin al gestor. `mcp` (por defecto si se omite): con el MCP del proveedor que tenga el cliente. `api`: con una **implementación propia del proyecto** (un script o una CLI) — el plugin no trae ninguna. Quien elige `api` la implementa y **documenta su uso en el `AGENTS.md` del proyecto**, en una regla con el marcador `<!-- sdd-devkit:pm-api -->`; si ese uso no está documentado, **no hay conexión** y los skills siguen con numeración local. Es explícita: nunca se cambia de una a otra por cuenta propia. Qué debe documentarse, en [references/project-managers/api.md](references/project-managers/api.md). |
| `testManagement` | `zephyr` · `issue-type` | Solo con `provider: jira`, que no trae casos de prueba de serie: qué herramienta los gestiona. `zephyr` (por defecto si se omite): Zephyr de SmartBear, donde los casos son objetos propios con clave `PAG-T123` y requieren una herramienta MCP de Zephyr. `issue-type`: los casos son issues de Jira (Xray, Zephyr Squad antiguo o un tipo de issue propio). Opcional; con `azure-devops` se ignora. Para añadir otra herramienta, ver [`skills/test-define/references/jira.md`](skills/test-define/references/jira.md). |

Los secretos nunca van en `settings.json`: credenciales del gestor de proyectos o de cualquier herramienta local viven en `.sdd-devkit/.env` (no versionado; `arch-init` lo deja en `.gitignore`).
