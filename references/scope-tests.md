# Modo pruebas (`implementation.scope: tests`) — contrato para el catálogo

Referencia transversal del plugin. Se lee **solo** cuando [`implementation.md`](implementation.md) resolvió
`scope = tests` (para la solución, o para el repositorio afectado: [`scope-repositories.md`](scope-repositories.md)).

Un repositorio con `scope: tests` **no es un proyecto de implementación**: existe exclusivamente para
**automatizar pruebas** contra un sistema desplegado cuyo código vive en otro lugar (el *sistema bajo
prueba*). Esa frontera reordena el catálogo entero. La regla general es una sola — **en este repositorio no
se diseña ni se implementa código funcional, ni del sistema bajo prueba ni «de apoyo»; solo pruebas y lo
que las sostiene (runner, clientes, page objects, fixtures, configuración)** — y cada skill la aplica así:

| Skill | En modo pruebas |
|---|---|
| `arch-init` | Clasifica el proyecto y escribe `"scope": "tests"`. Handoff del Paso 5.3 hacia `requirement-refine` (tipo RQ, cuando hay un requerimiento que probar) o `work-define sync`, nunca hacia `work-plan` ni hacia `requirement-refine` como arranque de desarrollo. |
| `arch-discover` · `arch-audit` · `arch-manage` | Describen, auditan y gestionan **la arquitectura del repositorio de pruebas** (estructura de specs, page objects, configuración, estándares). La arquitectura del **sistema bajo prueba** (modelos, diagramas, flujos, contratos de API) **no se diseña ni se infiere**: si hace falta para escribir pruebas, se **solicita al usuario** y se documenta **tal cual la entrega** en `docs/` como material de referencia, marcando su origen. |
| `design-define` | **No produce wireframes ni diseño de alta fidelidad.** Si una prueba visual o E2E necesita conocer la UI, se piden al usuario los wireframes/diseños existentes (o acceso al Figma / al sistema desplegado vía MCP) y se referencian; nunca se dibujan ni se proponen. |
| `requirement-refine` | Único punto de entrada de requerimientos también aquí. Con `scope: tests` y un documento definido por un tercero, su Paso 0 fija **`RQ-XXX` sin preguntar**: `AC-XXX` trazados a la fuente y Cobertura de la fuente, **como insumo para `test-define`**. Con `sync` (o delegado por `work-define sync`) descarga una épica del gestor de proyectos como `RQ`. No produce PRD/SRS salvo que el usuario lo elija explícitamente, y en ese caso advierte que de ahí no sale trabajo de implementación en este repo. |
| `work-define` | Crea o sincroniza `US-XXX` con sus `AC-XXX` **como fuente de los casos de prueba**. **No crea `TK-XXX`**: no hay tareas de implementación que planificar. El campo **Repositorios:** no se pregunta: se autocompleta con el nombre del propio repositorio de pruebas. Al quedar `Ready`, el único handoff es `test-define`. Al sincronizar una historia con un requerimiento enlazado (una épica), delega además en `requirement-refine` su descarga como `RQ` y lo enlaza en `requirement`. |
| `work-research` | Investiga **cómo probar** (herramientas, estrategias de automatización, datos de prueba, acceso al sistema). **No investiga soluciones técnicas ni de diseño del sistema bajo prueba**; si el usuario las necesita, se le remite al repositorio de la aplicación. |
| `work-plan` | **Solo crea incidentes `BUG-XXX`** (`<changesPath>/incidents/`): el reporte de un hallazgo detectado por un `TC-XXX`, con la plantilla `incident-tests-template.md`. Nunca `WI-XXX` de ningún tipo (`bug-fix`, `refactor`, `spike`, `test-improvement`…) ni tareas de historias. La remediación se planifica en el repositorio de la aplicación. |
| `test-define` | Único skill que **diseña** en este repo: los `TC-XXX`. Tipos admitidos `Manual` / `API Test` / `Content Test` / `Style Test` / `E2E` (nunca `Unit` ni `Integration`). |
| `work-implement` | Solo tipos `TC-XXX` / `FT-XXX`: traduce casos de prueba a código. Una prueba en rojo contra el sistema **se queda en rojo** y se registra como hallazgo; no se corrige producción ni se relaja la prueba. Registro en `test-cases-automation.md` (sin `progress.md`). Detalle en `work-implement/references/test-cases.md § Modo pruebas`. |
| `quality-check` | Audita **solo el código propio del repositorio** (tipado, lint, build, unit de helpers). Los specs contra el sistema externo son el producto, no suites a ejecutar: `N/A` en su veredicto. **Sí es puerta de cierre** del repo propio. |
| `code-review` | Revisa **solo el código propio del repositorio** (specs, page objects, helpers, configuración): fidelidad al `TC-XXX`, aislamiento, manejo de credenciales desde `.env`, estabilidad. No evalúa ni propone cambios al sistema bajo prueba. **Sí es puerta de cierre** del repo propio. |
| `coverage-verify` | **No es puerta de cierre y el cierre no lo invoca.** Lo que trazaría es la cobertura **AC-XXX ↔ TC-XXX del sistema bajo prueba** —valida la aplicación probada, no este repositorio—, así que `pr-create` y `work-integrate` **no lo ejecutan** y lo reportan `N/A` por política (igual que en un PR de promoción). Solo corre **a mano, a petición expresa del usuario**, como informe de cobertura, leyendo la ejecución de `test-cases-automation.md` (un `FAIL` fiel al TC cuenta como criterio cubierto con hallazgo). |
| `pr-create` · `work-integrate` | Cierre del repo propio con **dos** puertas: `quality-check` + `code-review`. `coverage-verify` **no se invoca** (`N/A`, motivo «repositorio solo de pruebas»). Unidad `Done` a verificar: el artefacto padre en `test-cases-automation.md`. |

> **Qué hacer cuando algo exige diseñar.** Si una tarea en este repositorio solo puede completarse
> diseñando o implementando algo del sistema bajo prueba (un endpoint que falta, una pantalla que no
> existe, un modelo que hay que suponer), **parar**, explicar la frontera y ofrecer: (a) pedir al usuario el
> artefacto o la información que falta y documentarla tal cual; (b) registrar el hueco como hallazgo
> (incidente `BUG-XXX`, o nota en `Hallazgos` de `test-cases-automation.md`); (c) remitir al repositorio
> de la aplicación. Nunca la opción «lo diseño yo».

## Detalle por skill

Lo que cada skill aplica además de su fila de la tabla. Leer solo el apartado del skill en curso.

### `arch-manage`

**Repositorio solo de pruebas (`implementation.scope: tests`).** Los ADRs y estándares que se gestionan aquí son los **del repositorio de pruebas** (elección de runner, estrategia de page objects, política de datos de prueba, manejo de credenciales). **No se redactan decisiones ni estándares del sistema bajo prueba**, ni se proponen cambios a su arquitectura; si el usuario aporta documentación de ese sistema, se guarda como material de referencia tal cual, marcando el origen, no como ADR propio.

### `code-review`

**Repositorio solo de pruebas (`implementation.scope: tests`).** Se revisa **únicamente el código propio de este repositorio** —specs, page objects, clientes, fixtures, helpers, configuración—: fidelidad de cada spec a su `TC-XXX`, aislamiento entre pruebas, credenciales y URLs tomadas del `.env` vía el módulo de configuración, estabilidad (sin esperas ciegas ni selectores frágiles), y que ninguna prueba en rojo haya sido relajada con `skip`/`fixme`/aserciones laxas. **No se evalúa ni se propone nada sobre el sistema bajo prueba** (su diseño, su API, sus pantallas): una discrepancia observada ahí es un hallazgo que reporta `work-plan` como `WI-XXX` de tipo `bug`, no un comentario de revisión. Sigue siendo **puerta de cierre** del repo propio.

### `design-define`

**Repositorio solo de pruebas (`implementation.scope: tests`): este skill NO diseña.** No se producen wireframes `WF-XXX`, ni diseño de alta fidelidad, ni modelos, diagramas, flujos o `API-XXX` del **sistema bajo prueba**: ese sistema se diseña e implementa en otro repositorio y aquí no se infiere nada sobre él. Si una prueba visual, E2E o de API necesita conocer una pantalla, un flujo o un contrato, se **solicita al usuario** el material existente (wireframes, diseños, Figma, especificación de API, acceso al sistema desplegado vía MCP) y se **documenta tal cual lo entrega** en `docs/architecture/` como material de referencia, marcando su origen («aportado por el usuario el <fecha>, no diseñado aquí») y sin completar huecos. Si el usuario no dispone del material, se registra la carencia en Observaciones del artefacto que lo pedía y se continúa; nunca se dibuja ni se propone una alternativa. Lo único que este skill puede describir por cuenta propia es la **arquitectura del propio repositorio de pruebas** (estructura de specs, page objects, configuración).

### `work-research`

**Repositorio solo de pruebas (`implementation.scope: tests`).** La investigación se limita a **cómo probar** el sistema bajo prueba: herramientas y estrategias de automatización, datos y entornos de prueba, acceso (MCP, credenciales vía `.env`), reproducción y análisis de un hallazgo para documentarlo como **incidente `BUG-XXX`** (flujo *Analizar issue*, que en este modo hace *handoff* a `work-plan` para registrarlo, no para planificar un `bug-fix`). **No se investigan soluciones técnicas, de diseño ni de arquitectura del sistema bajo prueba** (cómo debería implementarse un endpoint, qué modelo conviene, cómo corregir el defecto): eso pertenece al repositorio de la aplicación y allí se remite al usuario. Si para probar hace falta conocer un contrato de API, un flujo o un modelo, se **pide al usuario** y se documenta tal cual lo entrega, marcando el origen. **Solución multi-repo con repositorio de pruebas** (`implementation.repositories`): el código del sistema está en la solución, así que *Analizar issue* corre completo y su *handoff* es `work-plan` → `WI` `bug-fix` en el repositorio de código, con `origin` → el `BUG-XXX` que registró la prueba ([`${PLUGIN_ROOT}/references/scope-repositories.md`](scope-repositories.md)).

### `arch-discover`

**Repositorio solo de pruebas (`implementation.scope: tests`).** Lo que se descubre es la arquitectura **del repositorio de pruebas** (runner, organización de specs, page objects, clientes, fixtures, configuración, manejo de credenciales). **No se infiere ni se documenta la arquitectura del sistema bajo prueba** a partir de lo que las pruebas observan (respuestas de API, pantallas): si hace falta describirla como referencia, se **pide al usuario** y se documenta tal cual, marcando el origen.

### `work-plan`

**Repositorio solo de pruebas (`implementation.scope: tests`).** Aquí **no hay trabajo de implementación que planificar**: este skill produce **exclusivamente incidentes `BUG-XXX`** — el reporte de un hallazgo detectado por un `TC-XXX` contra el sistema bajo prueba, con `assets/incident-tests-template.md` (ver [`references/incidents.md § Variante modo pruebas`](../skills/work-plan/references/incidents.md#variante-modo-pruebas-implementationscope-tests)). **No se crean tareas `TK-XXX` de historias ni `WI-XXX` de ningún tipo** (`bug-fix`, `refactor`, `spike`, `test-improvement`…); si el usuario pide planificar la corrección, remitirlo al repositorio de la aplicación. Tampoco se delega a `design-define` por «elementos técnicos sin especificación»: lo que haga falta saber del sistema bajo prueba se **solicita al usuario** y se documenta tal cual. **Solución multi-repo con repositorio de pruebas** (`implementation.repositories.<repo>.scope: tests` en una solución `code`): la restricción vale solo para ese repositorio — ninguna `TK`/`WI` lleva `repository` igual al de pruebas —; el resto de la solución se planifica con normalidad, y un incidente nacido de una prueba en rojo **sí** continúa en un `WI` `bug-fix` sobre el repositorio de código, con `origin` → `BUG-XXX` ([`${PLUGIN_ROOT}/references/scope-repositories.md`](scope-repositories.md)).

### `arch-audit`

**Repositorio solo de pruebas (`implementation.scope: tests`).** Se audita el **código propio del repositorio de pruebas** contra sus normas (estructura de specs, aislamiento, credenciales desde `.env`, convenciones del runner). **No se audita el sistema bajo prueba**: una discrepancia observada en él no es una brecha de arquitectura de este repo, sino un hallazgo que se reporta vía `work-plan` como `WI-XXX` de tipo `bug`.

### `work-define`

**Repositorio solo de pruebas (`implementation.scope: tests`).** La US se crea o sincroniza **como fuente de los casos de prueba** del sistema bajo prueba, no como trabajo a implementar: su valor está en los `AC-XXX` verificables. En consecuencia, **no se crean ni se sugieren `TK-XXX`** (no hay tareas de implementación en este repo) y el handoff al quedar `Ready` es **únicamente `test-define`** —`work-plan` no aparece como opción—. Si la US toca UI, **no se delegan wireframes a `design-define`**: se piden al usuario los wireframes/diseños existentes (o acceso al Figma / al sistema desplegado) y se enlazan desde Referencias tal cual; si no existen, se anota en Observaciones. La clave `repositories` del frontmatter **no se pregunta**: la historia no se implementa en ningún repositorio de aplicación, así que se pobla automáticamente con el nombre del propio repositorio de pruebas (del remoto git `origin`, o de la carpeta raíz si no hay remoto) y la fila **Repositorios definidos** del DoR queda `Met`; tampoco se verifica harness ni se ofrece `/arch-init` (el repo actual ya lo tiene). El `progress.md` tampoco existe aquí: el parte de estado lee `test-cases-automation.md`. **Solución multi-repo con repositorio de pruebas** (`implementation.repositories`): la solución sigue siendo `code` — la US se crea con normalidad y sus `TK-XXX` se planifican para los repositorios de código; el repositorio de pruebas puede figurar en `repositories`, pero no recibe `TK` ([`${PLUGIN_ROOT}/references/scope-repositories.md`](scope-repositories.md)).
