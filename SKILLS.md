# Uso de los skills

Guía práctica de cuándo y cómo usar cada skill de **SDD Devkit**. Para el flujo completo, ver el [README](README.md).

Invocación típica: `/nombre-skill` o una frase que describa lo que quieres hacer. Si tienes un artefacto de referencia (una historia, una tarea, un caso de prueba), pásalo en el mismo mensaje.

---

## Harness

Skills que preparan y mantienen la base del proyecto — arquitectura y control de versiones —, independientes del requerimiento en el que estés trabajando.



### arch-init

**Cuándo:** preparar un proyecto (nuevo o existente, uno o varios repositorios) para trabajar con el plugin.

**Produce:** los archivos base del proyecto (`AGENTS.md`, configuración) y una compuerta de calidad mínima; las primeras decisiones de arquitectura y sus índices los registra `arch-manage`, al que delega. Al terminar sugiere el siguiente paso: en un proyecto de código, iniciar un requerimiento (`requirement-refine`), `work-define` o `work-plan`; en un proyecto de pruebas (`implementation.scope: tests`), conectar el gestor de proyectos (con su URL) para traer historias y planificar sus casos de prueba, o crear casos de prueba desde un requerimiento (`requirement-refine` tipo RQ → `test-define`).

**Según el punto de partida:**


| Situación              | Qué hace                                                              |
| ----------------------- | ----------------------------------------------------------------------- |
| **Sin código**         | Te ayuda a definir el stack tecnológico.                                |
| **Con código base**    | Detecta el stack directamente del scaffold.                             |
| **Con implementación** | Además propone decisiones de arquitectura ya implícitas en el código.   |
| **Solo specs**         | Repositorio de solo documentación: no pasa por stack ni arquitectura propia. |

**Si tu solución tiene varios repositorios**, crea uno de especificaciones que agrupa a los demás como submódulos, y repite la preparación en cada uno.

**Ejemplos de invocación:**

```text
/arch-init
/arch-init este repo ya tiene código; completa lo que falte
/arch-init la solución tendrá un backend y un frontend en repos separados
/arch-init base https://github.com/mi-org/plantilla-api.git
/arch-init existing https://github.com/mi-org/pedidos-api.git
/arch-init existing https://github.com/mi-org/pedidos-api.git base https://github.com/mi-org/plantilla-web.git
```

**Si pasas URLs como argumento**, cada una lleva un indicador: `base` es un proyecto base (plantilla o semilla) — se clona y queda como remote `upstream`, no como `origin` —; `existing` es el repositorio del proyecto, que se clona tal cual. Una URL → monorepo; dos o más → multirepo (cada una es un submódulo del repo de especificaciones). Sin indicador, el skill pregunta cuál de los dos es.

- «Inicializa el proyecto para agentes»
- «Prepara este repo: AGENTS.md y arquitectura»
- «Bootstrapea el harness; queremos una API en NestJS con Postgres»

---



### harness-manage

**Cuándo:** crear, consultar o cambiar la configuración del proyecto — `.sdd-devkit/settings.json` y el `AGENTS.md` de la raíz — sin tocar repositorios ni código. Es el **punto de entrada de un proyecto solo de planificación**, donde `arch-init` no interviene.

**Produce:** `settings.json` conforme al schema (creado desde la plantilla, o completado sin sobrescribir lo que ya tenías) y `AGENTS.md` con sus fuentes de contexto, reglas y stack. Cada cambio se valida antes de escribirse y toca solo la opción pedida. Al pedirle usar un proyecto de Azure DevOps o Jira, comprueba primero que el MCP de ese gestor está conectado y que el proyecto es accesible; si no, no activa la integración.

**Modo del proyecto (`implementation.scope`):** `code` (implementa código), `tests` (solo automatiza pruebas de un sistema externo) o `none` (solo especifica). Con `none` quedan en juego únicamente `harness-manage`, `requirement-refine`, `work-define`, `test-define`, `design-define`, `work-research` y `arch-manage`: no se crean tareas técnicas (`TK-XXX`), ni ramas ni commits, y ningún skill ofrece pasos de implementación o de cierre.

**Ejemplos de invocación:**

```text
/harness-manage                                   ← muestra la configuración; si falta, ofrece crearla
/harness-manage init planning                     ← proyecto solo de planificación
/harness-manage show specification.testCases
/harness-manage set language en
/harness-manage set specification.testCases.createDetailsMode never
/harness-manage set implementation.repositories.pagos-e2e.scope tests   ← multi-repo: marca el repo de pruebas
/harness-manage connect https://dev.azure.com/mi-org/Pagos
/harness-manage connect https://dev.azure.com/mi-org/Pagos api    ← por API: exige que AGENTS.md documente el script del proyecto
/harness-manage disconnect
/harness-manage sync                              ← pone al día las fuentes de contexto de AGENTS.md
/harness-manage rule No usar abreviaturas en los títulos de las historias
```

---

### plugin-migrate

**Cuándo:** después de actualizar el plugin, para normalizar el contenido que una versión anterior dejó con otra estructura (rutas, plantillas, cabeceras, formatos). También cuando otro skill detecta contenido de una versión anterior y lo deriva aquí — ningún otro skill migra.

**Produce:** el contenido del proyecto en la estructura vigente, con confirmación previa, ids y redacción conservados, referencias internas actualizadas y un mapeo viejo → nuevo de las rutas movidas (incluye pasar `plan`/`suites` del frontmatter de un TC a `test-plans/TP-XXX`).

**Ejemplos de invocación:**

```text
/plugin-migrate
/plugin-migrate revisa la documentación técnica
```

- «Acabo de actualizar el plugin, normaliza el proyecto»
- «Este estándar tiene el formato viejo de Verificación, arréglalo»

### arch-manage

**Cuándo:** documentar o cambiar una decisión de arquitectura (ADR) o una norma del proyecto (estándar).

**Produce:** un documento de decisión (`docs/adr/`) y/o un criterio de cumplimiento en un estándar del dominio correspondiente (`docs/standards/`, p. ej. *Testing Standards*). Es además el dueño de los índices de ambas carpetas: los crea con el primer documento, los mantiene al día y enlaza cada uno en `AGENTS.md`.

**Según el caso:**


| Caso                  | Cuándo aplica                                 | Resultado                                                     |
| --------------------- | ---------------------------------------------- | -------------------------------------------------------------- |
| **Solo decisión**     | Elección puntual, sin regla que verificar      | Documento de decisión                                          |
| **Decisión + norma**  | La decisión fija una regla verificable         | Documento de decisión + criterio en el estándar del dominio    |
| **Solo norma**        | Regla nueva sin una decisión detrás            | Criterio en un estándar existente (o uno nuevo)                |

**Ejemplos de invocación:**

```text
/arch-manage
/arch-manage documenta que usamos GraphQL y cobertura unitaria ≥ 80%
/arch-manage marca ADR-003 como superada por ADR-012
/arch-manage añade al Testing Standards: e2e obligatorio con Playwright
```

- «Registra la decisión de migrar de MySQL a Postgres»
- «Documenta por qué las APIs son GraphQL y la norma que lo exige»
- «Cambia ADR-007 a Aceptado»

---



### arch-discover

**Cuándo:** ya tienes código y quieres identificar qué decisiones y normas de arquitectura ya están implícitas en él, para documentarlas.

**Produce:** una lista de candidatos a decisión/estándar; al aprobarlos, los documenta con `arch-manage`.

**Ejemplos de invocación:**

```text
/arch-discover
/arch-discover enfócate en testing y api
/arch-discover solo el módulo src/payments
```

- «¿Qué decisiones arquitectónicas tiene este proyecto?»
- «Descubre decisiones y estándares implícitos en el repo»
- «Analiza la arquitectura; prioriza seguridad y persistencia»

---



### arch-audit

**Cuándo:** comprobar si el código cumple los estándares y reglas ya documentados del proyecto.

**Produce:** un informe con hallazgos priorizados y un veredicto (`docs/audits/`).

**Si ya existe una auditoría previa**, puedes revalidarla (solo revisa los hallazgos anteriores) o pedir una nueva desde cero.

**Veredicto:** Aprobado · Rechazado · Aprobado con observaciones.

**Ejemplos de invocación:**

```text
/arch-audit
/arch-audit revalida la última auditoría
/arch-audit nueva auditoría desde cero
```

- «¿El código respeta los estándares?»
- «Audita el cumplimiento del proyecto»
- «Chequea las reglas del repo»

---



### git-commit

**Cuándo:** comitear cambios pendientes con un mensaje claro.

**Produce:** el o los commits en tu rama actual; hace push solo si el proyecto está configurado para eso.

**Cómo trabaja:** si el cambio es un único tema, comitea directo con un mensaje inferido del diff. Si mezcla varios temas sin relación, te propone dividirlo en varios commits antes de continuar. Si un pre-commit hook falla, corrige y crea un commit nuevo (nunca reescribe uno anterior).

**Ejemplos de invocación:**

```text
/git-commit
/commit
/git-commit separa docs y feat en commits distintos
/git-commit Closes #42
```

- «Haz commit de lo pendiente»
- «Separa los cambios en varios commits»
- «Commit con footer Closes #128» (si tienes el número del issue)

---



## Specs

Skills del ciclo de vida de un requerimiento: de la idea a un Pull Request mergeado.



### work-research

**Cuándo:** investigar algo antes de especificarlo, planificarlo o implementarlo.

**Produce:** un informe (`<changesPath>/research/`), y a veces artefactos adicionales según lo que investigues.

**Según lo que le pidas:**


| Situación                          | Qué te entrega                                                                                          |
| ------------------------------------ | ------------------------------------------------------------------------------------------------------- |
| Un tema o pregunta abierta          | Hallazgos de producto, arquitectura, técnica, o el impacto de un cambio                                  |
| Una historia o tarea con lagunas    | Qué falta decidir antes de continuar                                                                     |
| Un bug o defecto (o un incidente `BUG-XXX`) | Reproducción, causa raíz y una tarea de corrección lista para planificar; en un repo solo de pruebas, el incidente para registrar |
| Un caso de prueba existente         | Un veredicto sobre si está bien planteado                                                                |
| Código legado sin documentación     | Las funcionalidades que descubre, listas para definirles casos de prueba                                 |
| Una migración entre proyectos       | Un plan de qué migrar y cómo validarlo                                                                   |

**Ejemplos de invocación:**

```text
/work-research
/work-research US-004
/work-research TK-012 ¿qué falta por decidir antes de implementar?
/work-research el bug #4821
/work-research diagnostica el BUG-004
/work-research revisa TC-001-user-login
/work-research migrar ../legacy-app → este repo
/work-research analiza el módulo src/billing (legacy)
/work-research ¿monolito o microservicios para el catálogo?
/work-research RS-003 archive
```

- «¿Es viable usar Temporal para orquestación?»
- «Investiga las lagunas de US-007»
- «El login falla con contraseñas de más de 64 caracteres»
- «Documenta las funcionalidades del código en src/orders»
- «Migración de proyecto-origen a proyecto-destino»

---



### requirement-refine

**Cuándo:** tienes un requerimiento en bruto (idea, ticket, correo, wireframes, documento del cliente) y quieres formalizarlo. **Es el único punto de entrada de requerimientos**: `test-define` no formaliza nada por su cuenta. Paso opcional para implementar: si el requerimiento ya está claro, puedes ir directo a `work-define`.

**Produce** uno de tres documentos en `<changesPath>/requirements/`, elegido al inicio con una pregunta (o fijado con el modificador `rq` / `prd` / `srs`):

| | ¿Para qué? | `Ready` significa | Siguiente |
|---|---|---|---|
| **`RQ-XXX` — solo certificar** | La definición es de un tercero (cliente, documento aprobado); solo se prueba. `AC-XXX` trazados a la fuente + Cobertura de la fuente. | El dueño del documento puede firmar qué se certifica | `test-define` |
| **`PRD-XXX` — aprobar producto** | Problema, objetivos y métricas, actores y escenarios, alcance, `FR-XXX` priorizados y `AC-XXX` de negocio; sin decisiones técnicas. | Negocio aprobó alcance y prioridades | `work-define`, `test-define`, promover a SRS |
| **`SRS-XXX` — implementar** | PRD + stack, repositorios, NFR con umbral, interfaces, datos, método de verificación. | Se puede implementar sin repreguntar | `work-define`, `work-plan`, `test-define`, `arch-init` |

Cada tipo tiene su plantilla; PRD y SRS comparten numeración de secciones. Si hay interfaz, wireframes `WF-XXX` en `wireframes/` dentro de la carpeta del documento, generados y revisados por `design-define` vía subagente. Con el gestor de proyectos vinculado, `sync #id` **descarga una épica** como `RQ-<id>` (el número es el id del gestor); también lo hace `work-define sync` cuando la historia sincronizada tiene una épica enlazada. Los tres prefijos comparten **un solo secuencial**; un PRD se **promueve** a SRS completando solo el bloque de ingeniería y conservando el número (`PRD-004` → `SRS-004`). Los tres se archivan aquí.

**Estados:** `Draft` (quedan cosas por resolver) · `Ready` (según el DoR de cada tipo).

**Ejemplos de invocación:**

```text
/requirement-refine
/requirement-refine portal de proveedores para subir facturas
/requirement-refine prd app de disputas de cargos para socios
/requirement-refine rq <adjuntar DTG-003 del cliente>
/requirement-refine srs PRD-004          ← promover a SRS-004
/requirement-refine sync #4500           ← descargar la épica #4500 del gestor como RQ-4500
/requirement-refine actualiza SRS-002: cambia el stack a Auth0
/requirement-refine estructura este requerimiento: <pegar ticket>
/requirement-refine SRS-003 archive
/requirement-refine archive RQ-001
```

- «Refina este requerimiento antes de armar las historias»
- «Necesito que el comité apruebe el alcance antes de definir con qué lo construimos» (→ PRD)
- «El cliente ya definió esto; solo necesito certificarlo» (→ RQ)

---



### work-define

**Cuándo:** crear o actualizar una historia de usuario. Puede partir de una necesidad descrita por ti, de una especificación ya resuelta con `requirement-refine`, o del informe de un spike viable (`spike-report.md`): en ese caso mapea las preguntas validadas a criterios de aceptación sin volver a preguntarte lo que el informe ya responde. Con el gestor de proyectos vinculado, también **sincroniza** una historia que ya existe allí (`sync #id`): la crea localmente si falta o la actualiza si existe, y si tiene una épica enlazada la registra como su requerimiento (`requirement`) y la descarga como `RQ-XXX` con `requirement-refine` — solo con ese modificador explícito; un `#id` suelto no sincroniza nada, pregunta.

**Produce:** una historia de usuario (`<changesPath>/user-stories/`) con criterios de aceptación; si toca UI y no hereda wireframes, los pide a `design-define` vía subagente, que los genera en `wireframes/` dentro de la carpeta de la historia (`WF-XXX`), y los enlaza desde la historia. Con un gestor de proyectos conectado (Azure DevOps o Jira), la historia se crea primero allí y su identificador real es el número de la US.

**Estados:** `Draft` (quedan cosas por resolver) · `Ready` (lista para planificar tareas o definir casos de prueba).

**Ejemplos de invocación:**

```text
/work-define
/work-define como comprador quiero guardar favoritos
/work-define actualiza US-003: añade criterio de timeout 3s
/work-define a partir de RS-002
/work-define arma las historias de SRS-003
/work-define crea la historia a partir del spike WI-014
/work-define sync #4821
/work-define sync #4821 #4822 #4830
/work-define sync US-4821
/work-define sync US-4821 push
/work-define US-042 archive
/work-define archive
```

- «Crea una historia de usuario para el checkout con tarjeta»
- «Refina US-011: faltan criterios de accesibilidad»
- «Sincroniza la historia #4821 de Azure DevOps» · «Trae los cambios de la US-4821 desde ADO»

---



### design-define

**Cuándo:** documentar el diseño técnico de una historia o tarea — modelos de datos, endpoints, flujos o diagramas — como referencia para implementarla; o generar y revisar los wireframes de pantalla de un SRS, una historia o un work item (normalmente lo invocan `requirement-refine` y `work-define` vía subagente, pero también se puede pedir directo).

**Produce:** documentación técnica (`docs/architecture/`), enlazable desde la historia o tarea correspondiente; y wireframes `WF-XXX` (`.md` + `.svg` en escala de grises) en `wireframes/` dentro de la carpeta del SRS/US/WI de origen, revisados con el usuario por lote.

**Ejemplos de invocación:**

```text
/design-define
/design-define modelo de Factura y API de pagos
/design-define diagrama de contenedores para billing
/design-define detalle técnico de TK-004 (flujo de aprobación)
/design-define enlázalo desde US-008
/design-define wireframes de las pantallas de la US-012
```

- «Documenta el modelo de datos de Pedido»
- «Especifica los endpoints REST de autenticación»
- «Dame más detalle del flujo de reembolso de la TK-004»
- «Haz el wireframe de la pantalla de login del SRS-003»

---



### test-define

**Cuándo:** documentar casos de prueba a partir de los criterios de aceptación de una historia, tarea o funcionalidad. No implementa ni ejecuta las pruebas — solo las documenta.

**Produce:** casos de prueba junto al artefacto de origen (historia, tarea de mantenimiento, funcionalidad, o un `RQ-XXX`/`SRS-XXX` de `requirement-refine` — en un PRD/SRS, sobre los `AC-XXX` de su sección 12, como pruebas de aceptación del requerimiento) y el plan de pruebas `<changesPath>/test-plans/TP-XXX-{slug}.md` con las suites de cada caso (el TC **no** lleva `plan`/`suites` en su frontmatter). Si recibe un requerimiento en texto crudo (o un documento adjunto que no vive en el proyecto) **no lo formaliza**: ofrece crear la historia con `/work-define` o pedir al usuario que incorpore el documento con criterios identificados y vuelva con el ID. Un documento que ya existe en el proyecto se procesa en su sitio. No archiva nada.

Cada criterio se analiza según su **riesgo** (que fija cuántos casos merece) y su **forma** (que elige la técnica ISTQB con la que se derivan: partición de equivalencia, valores límite, tabla de decisión, transición de estados, CRUD, escenarios, combinatoria), y cada caso se marca como manual o automatizable. Un caso de escenario puede anotar en `related_criteria` los criterios que recorre de paso, sin que cuente como cobertura de ellos. Los resultados esperados que la especificación no define se reportan como huecos en vez de inventarse. Opcionalmente genera charters de prueba exploratoria. El plan se infiere del requerimiento; las suites se preguntan; a qué suite va cada caso se infiere.

**Ejemplos de invocación:**

```text
/test-define
/test-define US-005
/test-define WI-003
/test-define FT-002
/test-define RQ-001
/test-define PRD-004
/test-define SRS-004
/test-define el cliente pide que el login bloquee la cuenta tras 5 intentos fallidos   ← no formaliza; pide formalizar y volver
/test-define US-005 solo criterios AC-001 y AC-003
/test-define US-005 plan "Release 2.4" suites "Smoke, Regresión"   ← fija plan/suites; escribe TP-XXX (no en el frontmatter del TC)
/test-define sync #4821
/test-define sync #4830 #4831
/test-define sync US-4821
/test-define sync TC-4830 push
```

- «Crea casos de prueba para US-009»
- «Genera casos de prueba desde los criterios de WI-014»
- «Documenta pruebas para la funcionalidad legacy FT-001»

---



### work-plan

**Cuándo:** planificar el trabajo técnico antes de implementarlo, sin escribir código ni pruebas todavía; o registrar un hallazgo (prueba en rojo, defecto observado) como incidente.

**Produce:**


| Situación                          | Qué crea                                        |
| ------------------------------------- | ------------------------------------------------- |
| Hay una historia de usuario asociada | Tareas técnicas dentro de esa historia            |
| No hay historia (bug-fix, deuda, mantenimiento) | Una tarea de mantenimiento independiente (`WI-XXX`); un `bug-fix` cita el incidente que corrige en `origin` → `BUG-XXX` |
| Hay una incertidumbre que impide planificar o estimar y solo se resuelve construyendo o midiendo («no sabemos si», «¿es viable?», «prueba de concepto») | Un work item de tipo `spike`: pregunta de investigación, hipótesis, preguntas `Q-XX` con criterios de éxito/fallo, timebox y enfoque del experimento; sin `AC-XXX` ni casos de prueba. Su entregable es el `spike-report.md` que `work-implement` deja en la carpeta del WI; después, `work-plan` crea el WI definitivo a partir del informe (o `work-define` la historia) |
| El work item ya existe en el gestor de proyectos (`sync #id`, solo con integración activa) | Lo trae a local o lo actualiza, según su tipo: un `Task` como `TK-<id>` (bajo su US local) o `WI-<id>`; un `Bug` como incidente `BUG-<id>` en `incidents/`, nunca como WI. Por defecto solo baja; con `sync … push` sube los cambios locales al work item (diff inverso y confirmación) |
| Hay un hallazgo que reportar (prueba en rojo, defecto observado) | Un **incidente** `BUG-XXX` en `<changesPath>/incidents/`: solo qué está mal, con evidencia; sin plan de corrección. No es implementable: es el insumo de un `WI` de tipo `bug-fix`. Único documento que produce en un repo con `implementation.scope: tests`, donde toma la forma del caso de prueba: sus pasos con lo observado y los comentarios para reproducirlo, los hallazgos y las evidencias de la suite adjuntas en `assets/`. Con la integración activa, es lo único que se crea como `Bug` en el tracker |

**Ejemplos de invocación:**

```text
/work-plan
/work-plan US-007
/work-plan planifica tareas para US-004 agrupadas por repo
/work-plan WI: actualizar Spring Boot a 3.3
/work-plan registra el bug: la API devuelve 200 en vez de 422 con tarjeta vencida (TC-4830)
/work-plan planifica la corrección del BUG-004
/work-plan sync #4821
/work-plan sync #4821 #4833 (un Task → TK/WI, un Bug → BUG-XXX)
/work-plan sync BUG-004 push
/work-plan spike: ¿aguanta el motor de reglas 500 pólizas/s? timebox 2 días
/work-plan WI definitivo a partir del informe del spike WI-014
/work-plan WI-007 archive
/work-plan BUG-003 archive
/work-plan archive
```

- «Planifica US-007»
- «Tareas para esta historia»
- «Plan de mantenimiento: refactor del módulo de auth»
- «Descompón el bug de timeouts en una tarea»
- «Registra el incidente: la prueba TC-005 falla contra QA»

---



### work-implement

**Cuándo:** codificar trabajo ya planificado y listo (`Ready`).

**Produce:**


| Recibe                          | Entrega                                                    |
| ---------------------------------- | ------------------------------------------------------------ |
| Una tarea técnica de una historia | La funcionalidad de esa tarea (código + pruebas)             |
| Una tarea de mantenimiento         | La funcionalidad completa de esa tarea (código + pruebas)    |
| Un spike (WI de tipo `spike`)      | El experimento ejecutado dentro de su timebox en una rama `spike/`, con evidencia, y el `spike-report.md` en la carpeta del WI. No se integra: al cerrar pregunta cómo formalizar el resultado (historia, work item definitivo, descartar o nuevo spike) |
| Casos de prueba ya documentados    | Las pruebas automatizadas de esos casos                      |
| Una funcionalidad legacy (FT)      | Las pruebas automatizadas que la cubren                      |

Por defecto implementa de a una unidad, pausando para tu confirmación entre cada una — puedes pedir que continúe sin pausas si prefieres avanzar de corrido.

**Ejemplos de invocación:**

```text
/work-implement
/work-implement TK-003
/work-implement US-006
/work-implement WI-002
/work-implement WI-014 (spike)
/work-implement TC-004
/work-implement US-006 de corrido (sin preguntar entre tareas)
```

- «Implementa TK-011»
- «Desarrolla las tareas listas de US-006»
- «Automatiza TC-004 y TC-007 de la US-042»

---



### quality-check

**Cuándo:** correr las verificaciones automáticas del proyecto antes de integrar un cambio (tipado, linter, validaciones de arquitectura, pruebas, cobertura, build, e2e, análisis estático).

**Produce:** un informe con el resultado de cada verificación y un veredicto: Aprobado · Rechazado · Incompleto.

**Alcance:** todo el proyecto en el estado actual de tu rama, no solo lo que cambiaste.

Si algo falla y confirmas corregirlo, aplica el arreglo y vuelve a verificar — con un tope de intentos configurable: si tras varios no lo resuelve, te lo devuelve con el detalle de lo que probó en vez de seguir en bucle.

Si el repo tiene un runner de validaciones de arquitectura (`scripts/arch/verify.*`, que crea `arch-manage`), lo corre como un check más y **cachea su resultado**: `arch-audit` reutiliza esa corrida si el código no cambió, en lugar de volver a ejecutarla.

**Puedes acotar qué se ejecuta** al invocarlo:

```text
/quality-check
/quality-check only build
/quality-check no-tests
/quality-check no-e2e no-arch include-linter-warnings
/quality-check blocking-only save-report
```

- «Corre solo el build antes del merge»
- «Ejecuta los checks sin el análisis estático y guarda el informe»

---



### code-review

**Cuándo:** revisión de código antes de integrar un cambio — intención, arquitectura y diseño. No ejecuta pruebas ni checks automáticos, eso lo hace `quality-check`.

**Produce:** un informe con hallazgos (`docs/audits/code-review.md`) sobre el diff de tu rama.

**Severidad de los hallazgos:** 🔴 Crítico · 🟠 Mayor (bloquean el merge) · 🟡 Menor · 💡 Sugerencia.

**Veredicto:** Aprobado · Rechazado · Incompleto.

**Puedes acotar la revisión** al invocarlo:

```text
/code-review
/code-review base develop
/code-review working-tree
/code-review scope src/domain
/code-review blocking-only save-report
```

- «Revisa la arquitectura y el diseño del cambio»
- «Revisa solo lo que bloquea el merge»
- «Revisa lo que llevo antes de commitear»

---



### coverage-verify

**Cuándo:** verificar que el código implementado cubre —alcanza— los criterios de aceptación de una historia, tarea o funcionalidad, con pruebas automatizadas, casos de prueba o ambos.

**Produce:** una matriz de cobertura (`criteria-coverage.md`) con el estado de cada criterio: cubierto, parcial o sin cubrir, y un veredicto general.

**Ejemplos de invocación:**

```text
/coverage-verify
/coverage-verify US-012
/coverage-verify WI-004
/coverage-verify FT-001
/coverage-verify US-012 solo AC-002 y AC-005
```

- «Genera la matriz de trazabilidad de US-012»
- «¿Los criterios de WI-004 están cubiertos por pruebas?»
- «Valida cobertura del feature legacy FT-003»

---



### work-integrate

**Cuándo:** cerrar e integrar tu trabajo directamente a la rama de desarrollo (sin pasar por un Pull Request).

**Produce:** el merge de tu rama, ya verificado.

**Antes de integrar, corre en orden:** `quality-check` → `code-review` → `coverage-verify`. Si tienes cambios sin commitear, los comitea primero automáticamente.

**Después del merge**, marca el trabajo como `Done` en su `progress.md` en un commit de cierre propio sobre la rama base. Va después del merge a propósito: primero integras y pruebas, luego cierras. No archiva la historia o tarea: eso lo pides tú, tras revisarla, con `/work-define US-XXX archive` o `/work-plan WI-XXX archive`.

**Ejemplos de invocación:**

```text
/work-integrate
/work-integrate US-006
/work-integrate WI-002
/work-integrate integra la rama test/FT-003
```

- «Cierra e integra US-006»
- «Haz merge de esta rama a la base»
- «Finaliza el WI-002 e intégralo»

---



### pr-create

**Cuándo:** abrir un Pull/Merge Request hacia una rama destino (te la pregunta si no la indicas).

**Produce:** el PR/MR creado, con título y descripción generados automáticamente. Detecta la plataforma (GitHub, GitLab, Bitbucket, Azure Repos, Gitea).

**Antes de crear el PR, corre:** `quality-check`, `code-review` y `coverage-verify` — salvo que sea una promoción entre ramas de despliegue (por ejemplo `develop` → `main`), donde cada trabajo ya pasó esas puertas al integrarse y solo corre `quality-check`.

**No archiva** la historia o tarea: el archivado se pide, tras la revisión del PR, con `/work-define US-XXX archive` o `/work-plan WI-XXX archive`.

**Ejemplos de invocación:**

```text
/pr-create
/pr-create hacia develop
/pr-create base main
```

- «Crea el PR»
- «Abre un MR a develop»
- «Promueve develop a master»
