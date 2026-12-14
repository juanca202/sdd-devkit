# Tipo de implementacion: Automatizacion de casos de prueba

Flujo para **ejecutar en codigo** los casos de prueba ya documentados por `test-define`. Cubre **dos puntos de entrada**:

- **`TC-XXX`** — el usuario indica uno o varios casos de prueba concretos; se automatizan esos TC.
- **`FT-XXX`** — el usuario indica un feature (funcionalidad ya implementada, `<currentPath>/`); se automatizan **todos los `TC-XXX` asociados a los `AC-XXX` que contiene**.

Esta referencia se carga desde `SKILL.md` cuando la seleccion de tipo resuelve a cualquiera de esos dos casos. Asume ya resueltos el mecanismo de preguntas, el idioma, la validacion de repositorio y el ritmo de confirmacion (ver `SKILL.md`).

> **Un `FT-XXX` NO es un plan de implementacion.** Es el **registro de funcionalidad que ya existe en el codigo**: describe lo que el sistema hace hoy, no algo por construir. No tiene plan de implementacion, ni subtareas `IT-XX`, ni nada que "desarrollar". Lo unico que este skill produce a partir de el son **las pruebas que cubren sus `TC-XXX`**. Si alguien espera funcionalidad nueva de un `FT-XXX`, el artefacto esta mal entendido o mal clasificado: **parar y avisar** — la funcionalidad nueva se especifica como `US-XXX` (via `work-define`/`work-plan`) o como `WI-XXX`, nunca como feature.
>
> **Naturaleza del trabajo:** el entregable son **pruebas automatizadas**, no funcionalidad nueva. El `TC-XXX` es la especificacion de la prueba (precondiciones, datos, pasos, resultado esperado) y se traduce 1:1 a codigo de prueba. El comportamiento bajo prueba **ya esta implementado** — por eso el ciclo no arranca en rojo por diseno (ver *Prueba en rojo* en el Paso 3).
>
> **El codigo de produccion solo se toca de forma correctiva.** No se escribe funcionalidad nueva, no se anaden capacidades, no se "completa" lo que el feature describe. La unica modificacion admisible de codigo de produccion es la **correccion puntual** que hace falta para que una prueba ya escrita —y fiel a su `TC-XXX`— refleje el comportamiento correcto, cuando la discrepancia resulta ser un defecto real del codigo. Y aun asi: **nunca por iniciativa propia**, siempre con la evidencia sobre la mesa y la decision explicita del usuario (ver Paso 3.4), registrada en `Decisiones adicionales` del `progress.md`. Si la correccion deja de ser puntual y se convierte en desarrollo, **parar** y escalar a `work-plan` como `WI-XXX` de tipo bug.
>
> **Unidad de confirmacion:**
> - Entrada `FT-XXX` => **el `FT-XXX` completo** (todos sus TC automatizables). Se implementa el feature entero como una unidad; al terminarlo se actualiza `progress.md` y se pide confirmacion antes de pasar al siguiente FT (si el alcance incluye varios).
> - Entrada `TC-XXX` => **un `TC-XXX` por turno.** Al terminar cada TC, detenerse y preguntar si continuar con el siguiente.
> - **[Modo pruebas](#modo-pruebas-implementationscope-tests) (`scope: tests`), con cualquier entrada => el artefacto padre completo** (`US-XXX` / `WI-XXX` / `FT-XXX`): todos sus TC del alcance se automatizan como **una sola unidad**, con una sola pausa y un solo commit al confirmar. Si el alcance cubre varios padres, una unidad —y un commit— por cada uno, nunca por TC: en un repositorio de pruebas puede haber decenas de TC por historia y cada prueba toca archivos muy acotados, asi que un commit por TC fragmenta el historial sin aportar una ventana de revision util.
>
> **Excepcion:** si el alcance tiene varias unidades y la politica resuelta no exige pausar entre ellas (`confirmByUnit: never`, o peticion explicita del usuario en el turno), se activa el **modo de ejecucion paralela** del `SKILL.md` (analisis de dependencias, subagentes con worktree — hasta `maxParallel` — y merge secuencial), que omite estas pausas.
>
> **Subagente:** si el proyecto define el subagente **`quality-specialist`**, ejecutar la escritura de las pruebas bajo ese subagente (es el autor de pruebas del harness). Si no existe, escribir las pruebas directamente.

---

## Ubicacion de archivos

El `TC-XXX` siempre vive en la carpeta `test-cases/` de un **artefacto padre**. La ubicacion depende de cual sea:

| Artefacto padre | Especificacion | Test cases | Progreso |
| --------------- | -------------- | ---------- | -------- |
| **Feature** | `<currentPath>/FT-XXX-[slug]/README.md` | `<currentPath>/FT-XXX-[slug]/test-cases/` | `<currentPath>/FT-XXX-[slug]/progress.md` |
| **Historia de usuario** | `<changesPath>/user-stories/US-XXX-[nombre-corto]/README.md` | `.../test-cases/` | `.../progress.md` |
| **Tarea de mantenimiento** | `<changesPath>/work-items/WI-XXX-[kebab-case]/README.md` | `.../test-cases/` | `.../progress.md` |

| Otros artefactos | Ruta |
| ---------------- | ---- |
| Indice de test cases | `[carpeta del padre]/test-cases/README.md` |
| Reporte de trazabilidad | `[carpeta del padre]/criteria-coverage.md` (lo produce `coverage-verify`, no este skill) |
| Padre ya archivado (fallback) | `<archivedPath>/user-stories/US-XXX-…/` · `<archivedPath>/work-items/WI-XXX-…/`, con la misma estructura interna |
| ADR | `docs/adr/` |
| Glosario | `docs/glossary.md` |

> **Si la carpeta del padre no esta en la ruta activa, buscarla bajo `<archivedPath>/`** antes de darla por inexistente: el usuario puede haberla archivado con el modificador `archive` de `work-define`/`work-plan`. Un padre archivado significa que ese trabajo **ya se cerro**: parar y avisar en vez de escribir dentro, y **nunca** recrear la carpeta en la ruta activa — dejaria dos artefactos con el mismo identificador y la numeracion de los `TC-XXX` reiniciaria en `001`.
>
> **Excepcion — modo correccion.** En la correccion delegada desde `quality-check` (ver [modo correccion](correction-mode.md)) un padre archivado es **esperable**, no un error: ahi se continua, pero sin escribir nada dentro de la carpeta archivada — la nota de retrabajo va en el informe de `quality-check`. Importa especialmente en este flujo, porque `quality-check` senala la rama `test/` como el caso donde delegar es **mas** importante, y ahi el padre archivado es lo habitual.
>
> Aparte de eso, el unico skill que escribe dentro de un artefacto archivado es `coverage-verify`, y solo su `criteria-coverage.md`. Ver [`${PLUGIN_ROOT}/references/archive.md`](../../../references/archive.md#contrato-para-el-resto-del-catálogo).

**Rama de trabajo:** `test/[ID del artefacto padre]-[slug]` — p. ej. `test/FT-003-carga-masiva`, `test/US-042-login`, `test/WI-018-migracion-logs`. **Una rama por artefacto padre**, aunque se automaticen varios TC de el. No asumir la rama base; acordarla con el usuario.

> Cuando el repo esta vinculado a un tracker externo, el numero del TC es el ID del work item; sin tracker es un secuencial local. Respetar el numero tal cual aparece en el archivo.

---

## Informacion requerida antes de implementar

| Dato | Como obtenerlo | Si no esta disponible |
| ---- | -------------- | --------------------- |
| **Punto de entrada** | Del mensaje: `FT-XXX` (feature completo) o lista de `TC-XXX` | Preguntar si hay ambiguedad; no asumir |
| **Artefacto padre** | Para `FT-XXX` es el propio feature; para un `TC-XXX` suelto, la carpeta que lo contiene | Preguntar a que artefacto pertenece (ver *Flujo: TC indicado sin artefacto padre*) |
| **Alcance** | Todos los TC del padre, los TC de un `AC-XXX` concreto, o una lista explicita | Por defecto: todos los TC `Ready` y automatizables del padre |
| **Repositorio** | Campo `Repositorio` del artefacto padre, si lo tiene | Leer del archivo; si no existe, preguntar |
| **Rama** | `test/[ID del padre]-[slug]` | Crear desde la rama base acordada |
| **Stack de pruebas** | Descubrimiento del repo: manifest, configs del runner, tests vecinos, `AGENTS.md` | No inventar runner, helpers ni imports; adaptarse al stack real |

---

## Modo pruebas (`implementation.scope: tests`)

Aplica **solo** cuando la politica de implementacion (`${PLUGIN_ROOT}/references/implementation.md`) resolvio `scope = tests`: el repositorio es un **proyecto de pruebas** contra un sistema ya desplegado cuyo codigo fuente **no** esta aqui (caja negra: API, UI, visual). Con `scope = code` (por defecto, o clave ausente sin que la deteccion de respaldo confirme lo contrario) **nada de esta seccion aplica** y el flujo es el descrito en el resto del documento, sin cambios. En una solucion multi-repo, `scope = tests` puede venir de `implementation.repositories.<repo>` (repositorio de pruebas dentro de una solucion `code`): este modo aplica igual al escribir en ese repositorio, con una diferencia — el codigo del sistema SI esta en la solucion, asi que el hallazgo de una prueba en rojo, tras registrarse como incidente `BUG-XXX`, continua en un `WI` `bug-fix` sobre el repositorio de codigo (nunca corrigiendolo desde esta unidad ni relajando la prueba).

El origen de los criterios y de los TC **no cambia**: las US/WI/FT y sus `test-cases/` viven donde siempre (mono o multirepo, con o sin tracker), los produce `test-define`, y este skill los consume igual. Lo que cambia son estas reglas, que **sustituyen** a las equivalentes del flujo normal:

| Regla | `scope: code` (flujo normal) | `scope: tests` |
|-------|--------------------------------|--------------------|
| **Tipos admitidos** | TK, WI, TC, FT | **Solo TC y FT.** Un TK/WI referenciado en este repo => parar: no hay codigo de aplicacion que implementar aqui. |
| **Unidad de confirmacion y commit** | `FT-XXX` completo, o **un `TC-XXX`** con entrada de TC sueltos | **El artefacto padre completo** (`US-XXX` / `WI-XXX` / `FT-XXX`), con cualquier entrada: sus TC del alcance se implementan seguidos, sin pausa ni commit entre ellos; la pausa de confirmacion y `/git-commit` llegan al terminar el padre. Varios padres en el alcance => una unidad y un commit por padre. La lista de to-dos del agente sigue mostrando un item por TC dentro de la unidad. |
| **Stack y acceso al sistema** | Descubierto del repo (manifest, tests vecinos, `AGENTS.md`) | Igual, pero del **proyecto de pruebas**: el stack lo declara `AGENTS.md` (`# Stack tecnologico`). Las URLs (`BASE_URL`, `API_BASE_URL`) y toda credencial salen del `.env` **a traves del modulo de configuracion del proyecto**; ninguna prueba lee variables de entorno por su cuenta ni hardcodea URLs, usuarios o tokens. Si una prueba necesita una variable que `.env.example` no declara, **anadirla a `.env.example` sin valor** y avisar al usuario para que la complete en su `.env`. **Nunca** leer, imprimir ni registrar los valores del `.env`. |
| **Exploracion del sistema bajo prueba** | No aplica: el codigo bajo prueba esta en el repo y los selectores, rutas y contratos se leen de el | **Obligatoria antes de escribir una prueba `E2E`, `Content Test` o `Style Test`**, y solo a traves de un MCP de exploracion disponible en el cliente: para una **app web**, el MCP de **Playwright** o el de **Chrome DevTools**; para una **app movil**, el MCP de **Maestro**. Sin el MCP correspondiente **no se inventa nada** (selectores, rutas, pantallas, textos, flujos) y se avisa al usuario. Detalle en [Exploracion del sistema bajo prueba](#exploracion-del-sistema-bajo-prueba-modo-pruebas). |
| **Registro del avance** | `progress.md` en la carpeta del padre | **`progress.md` no se crea ni se toca.** En su lugar, `test-cases-automation.md` en la **raíz de la carpeta del padre** — junto a `README.md` y `test-cases/`, **no dentro** de `test-cases/`, que es solo de `test-define` — (desde [`assets/test-cases-automation-template.md`](../assets/test-cases-automation-template.md)). **No lleva marcas ocultas** `<!-- unit:… -->`: el estado de cada unidad es el valor de su linea `**Estado:**` (`Pending` / `In Progress` / `Done`, siempre en ingles), que es lo que `work-integrate` verifica en las ramas `test/` de este tipo de repo. Toda referencia a `progress.md` en los Pasos 1-4 se lee como `test-cases-automation.md`; sus secciones son `Pruebas`, `Cobertura de test cases` y `Hallazgos` (no hay `Archivos`, `Notas` ni `Decisiones adicionales`). |
| **Niveles de prueba** | `Unit`, `Integration`, `API Test`, `Content Test`, `Style Test`, `E2E` | Solo `API Test`, `Content Test`, `Style Test`, `E2E`. Un TC con `testType` `Unit` o `Integration` **no se excluye en silencio**: por cada uno, **preguntar** (herramienta estructurada) — Opciones: [Automatizar como API] / [Automatizar como E2E] / [Excluir y devolver a test-define]. Si se automatiza, registrar la desviacion de nivel en `Cobertura de test cases`; si se excluye, anotarlo con motivo y ofrecer el handoff a `test-define` al cerrar. |
| **Prueba en rojo (Paso 3.4)** | Cuatro opciones, incluida corregir produccion o la prueba | **No existe codigo de produccion que corregir.** Verificar primero que la prueba es fiel al TC y que el fallo no es de entorno (URL, credencial, dato de precondicion no disponible): eso se arregla en la prueba o en la configuracion sin preguntar, porque no es una discrepancia con el TC. Si la prueba es fiel y el sistema se comporta distinto a lo documentado, parar y preguntar con la evidencia — **Opciones: [Registrar como hallazgo] / [El TC esta mal: parar]**. *Registrar como hallazgo* => **la prueba se queda en rojo, tal cual**: no se marca como `skip`/`todo`/`fixme`/`fail` ni con ninguna otra anotacion del runner que la oculte o la convierta en «esperada», no se relaja la asercion y no se borra. Detectar ese rojo es precisamente el objetivo de este repositorio, y el reporte del runner debe mostrarlo como fallo. El TC cuenta como **cubierto** (existe prueba fiel): no va a `Cobertura de test cases`, va a `Hallazgos`. Anotar la linea en `Hallazgos` de `test-cases-automation.md`, y **ofrecer registrar el hallazgo** como **incidente `BUG-XXX`** via `/work-plan` (tipo de plan *Incidente*: que esta mal: esperado/observado, pasos, evidencia con el `TC-XXX` y el nombre de la prueba — nunca la solucion; en este modo `work-plan` redacta el incidente con forma de caso de prueba —`work-plan/assets/incident-tests-template.md`—, asi que al hacer el handoff **pasarle** el `TC-XXX`, el nombre y la ruta del spec, lo observado en cada paso, lo que hizo falta para reproducirlo y las **rutas de los artefactos que el runner registro** para esa prueba (capturas, video, traza, reporte, log), sin borrarlos ni re-ejecutar encima antes de que `work-plan` los copie a `assets/` del incidente; con la integracion activa, `work-plan` crea ademas el work item `Bug`). Al volver, anotar `seguimiento: BUG-XXX` en esa linea de `Hallazgos`. En modo pruebas **no se planifica la remediacion** (`bug-fix`): eso ocurre en el repositorio de la aplicacion, citando este incidente. *El TC esta mal* => handoff a `test-define`; este skill no edita el TC. |
| **Ejecucion en iteracion** | Unit e integracion en cada vuelta; e2e diferidas al cierre | Todas las pruebas son API/E2E/Content/Style, asi que **no se difieren**: cada prueba recien escrita se ejecuta **sola** (archivo o caso filtrado) contra el ambiente del `.env`, y el cierre de unidad corre los specs **del padre**. Nunca la suite completa del proyecto: esa sigue siendo de `quality-check`. Ver [`scoped-tests.md` § Modo pruebas](scoped-tests.md#modo-pruebas-implementationscope-tests). |
| **Datos de prueba** | Fixtures/factories del stack real | Sin acceso a la base de datos del sistema: las precondiciones del TC se satisfacen **por la interfaz publica** (API de alta, UI) o con datos ya sembrados en el ambiente que el `.env` identifica. Si una precondicion no se puede construir desde fuera, el TC se registra en `Cobertura de test cases` como no automatizable con motivo, no se simula con mocks del sistema bajo prueba. |
| **`quality-specialist`** | Escribe las pruebas si el proyecto lo define | Igual. |
| **Cierre y handoffs** | `coverage-verify` => `pr-create` / `work-integrate` | Igual. `coverage-verify` cruza TC con las pruebas del repo sin cambios. `quality-check` audita **solo el plano del repositorio** (tipado, lint, build, configuracion del runner y pruebas unitarias de helpers/page objects si existen) y **no ejecuta los specs contra el sistema bajo prueba** ni los cuenta en su veredicto: un rojo de un spec API/E2E/Content/Style es un hallazgo del sistema externo, no un fallo de este repo, y **nunca bloquea** `work-integrate`/`pr-create`. `coverage-verify` toma la ejecucion de esos specs de `test-cases-automation.md` (`Pruebas` + `Hallazgos`), no de `quality-check-run.json`: un TC con prueba fiel en rojo queda `COVERED` con resultado `FAIL` y el hallazgo enlazado. |

### Exploracion del sistema bajo prueba (modo pruebas)

En `scope: tests` el codigo de la aplicacion **no esta en el repo**, asi que la unica fuente verificable de selectores, rutas, pantallas, textos visibles y secuencias de navegacion es **el sistema desplegado**. Para una prueba `E2E`, `Content Test` o `Style Test` se explora **antes de escribir el spec**, y solo con una herramienta que permita observar la aplicacion real. Una prueba `API Test` no necesita exploracion de UI: su contrato (endpoint, metodo, payload, respuesta) sale del `TC-XXX`, del `README.md` del padre o de la documentacion de la API que el proyecto declare; si falta, **preguntar**, no deducirlo.

**1. Determinar el tipo de aplicacion.** Leer `# Stack tecnologico` de `AGENTS.md` del proyecto de pruebas y el `TC-XXX` (plataforma, `Perspectiva`, pasos). Resolver **web** (navegador) o **movil** (iOS/Android, nativa o hibrida). Si no queda claro, **preguntar** (herramienta estructurada): *"¿Sobre que tipo de aplicacion corren estas pruebas?"* — Opciones: [Aplicacion web] / [App movil]. No asumir.

**2. Verificar el MCP de exploracion disponible en el cliente actual** (mismo criterio que la verificacion del MCP del tracker en `${PLUGIN_ROOT}/references/project-managers/`): comprobar que existen herramientas con ese prefijo, no asumir por el nombre del stack ni por lo que el repo declare como dependencia (tener `@playwright/test` instalado como runner **no** es tener el MCP de Playwright).

| Tipo de app | MCP valido | Herramientas esperadas (p. ej.) | Uso |
|-------------|-----------|---------------------------------|-----|
| **Web** | **Playwright MCP** | `mcp__playwright__browser_navigate`, `browser_snapshot`, `browser_click`, `browser_type` o similares | Navegar a la URL del `.env`, recorrer los pasos del TC, leer el snapshot de accesibilidad/DOM y obtener de ahi los selectores (roles, labels, `data-testid`) y la secuencia real de pantallas. |
| **Web** | **Chrome DevTools MCP** | `mcp__chrome-devtools__navigate_page`, `take_snapshot`, `click`, `fill`, `list_network_requests` o similares | Igual que el anterior; ademas permite observar las llamadas de red que dispara cada paso (util para API/E2E hibridas). |
| **Movil** | **Maestro MCP** | `mcp__maestro__list_devices`, `inspect_view_hierarchy`, `take_screenshot`, `tap_on`, `run_flow` o similares | Lanzar la app en el dispositivo/emulador, recorrer los pasos del TC, leer la jerarquia de vistas y obtener de ahi los `id`/`text`/`accessibilityLabel` reales. |

Basta **uno** de los MCP validos para el tipo de app. Con los dos de web disponibles, usar el que coincida con el runner del proyecto (Playwright si el runner es Playwright); si no coincide ninguno, cualquiera.

**3. Con MCP disponible** => explorar **en modo lectura**: navegar o abrir la app con las credenciales que el modulo de configuracion lee del `.env` (sin imprimirlas ni pegarlas en el chat), reproducir los `Pasos de ejecucion` del TC y registrar lo observado (selector o `id` de cada elemento, pantalla/ruta en la que aparece, textos exactos de los mensajes esperados). La exploracion **no crea, modifica ni borra datos** del sistema mas alla de lo que el propio TC describe como precondicion construible por su interfaz publica. Lo observado es la unica fuente de los selectores del spec; si existen page objects o helpers en el repo, reutilizarlos y **verificar** contra la app que siguen vigentes.

**4. Sin ningun MCP valido** => **parar antes de escribir el spec y avisar al usuario**; no construir el spec a partir de supuestos. Mensaje (sin bloquear el resto del flujo):

`
WARNING No puedo explorar el sistema bajo prueba:
- Tipo de app: <web | movil>. No hay ningun MCP de exploracion conectado (<Playwright / Chrome DevTools | Maestro>).
- Sin el, no puedo verificar selectores, rutas, pantallas ni textos de la aplicacion, y no voy a inventarlos.
- Para habilitarlo, conecta el MCP correspondiente desde el menu de herramientas y vuelve a invocar el skill.
`

Despues **preguntar** (herramienta estructurada): *"¿Como quieres continuar con los TC E2E/Content/Style de esta unidad?"* — Opciones: [Conectar el MCP y reintentar] / [Continuar solo con lo verificable] / [Detener aqui].

- **Conectar y reintentar** => esperar a que el usuario confirme y repetir el paso 2.
- **Continuar solo con lo verificable** => se escriben unicamente las pruebas cuyos elementos estan **documentados de forma verificable**: en el `TC-XXX` o en el `README.md` del padre (selectores, `data-testid`, rutas o textos explicitos) o en page objects/helpers **ya existentes en el repo**. Todo TC E2E/Content/Style que requiera un elemento no documentado queda **sin automatizar** y se registra en `Cobertura de test cases` de `test-cases-automation.md` con motivo `sin MCP de exploracion (<web|movil>): selectores no verificables`. Nunca se escribe un selector «probable», un `TODO` con un selector inventado ni una prueba en `skip` cuyo cuerpo sea una suposicion. Los TC `API Test` de la unidad **si** se automatizan con normalidad.
- **Detener aqui** => cerrar el turno sin escribir pruebas; la unidad queda `Pending`.

> La verificacion se hace **una vez por ejecucion** del skill (no por TC) y se repite solo si el usuario indica que conecto el MCP. Un MCP que existe pero falla al conectar con la app (URL inaccesible, dispositivo no encontrado) se trata como fallo de entorno: avisar con el error de la herramienta y preguntar, sin inventar lo que no se pudo observar.

> **Que no cambia, explicitamente:** la rama `test/[ID del padre]-[slug]`, el ritmo por unidad (`confirmByUnit` — con la unidad redefinida como el padre, ver la tabla), worktrees, la matriz de alcance del Paso 2, la trazabilidad del ID del TC en el nombre de la prueba, la prohibicion de editar la especificacion, `/git-commit`, la integracion con Azure DevOps y la ubicacion de artefactos en mono o multirepo.

---

## Validacion especifica

Ademas de la validacion de repositorio transversal (`SKILL.md`):

- **Artefacto padre existente y en `Ready`:** su `README.md` tiene `status: Ready`. Un `FT-XXX` en `Draft` **no** es ejecutable — devolver al flujo «Analizar legado» de `work-research` (o a quien lo registro) para completarlo.
- **El `FT-XXX` no se lee como plan:** de su `README.md` solo interesan los **`AC-XXX`** y su linea `Casos de prueba:`. Si el feature contuviera algo con aspecto de plan de implementacion, subtareas o trabajo pendiente, **ignorarlo y avisar al usuario**: ese contenido no pertenece a un feature y no se ejecuta desde aqui.
- **Criterios de aceptacion presentes:** el padre tiene `AC-XXX` verificables. Sin ellos no hay nada que automatizar; parar.
- **Carpeta `test-cases/` con contenido:** debe existir con al menos un `TC-XXX-*.md`. Si no existe o esta vacia, **preguntar al usuario** (herramienta estructurada) antes de continuar:

  > "Este artefacto no tiene test cases definidos. ¿Como quieres continuar?"
  > Opciones: [Definir test cases primero] / [No, detener aqui]

  - **Definir test cases primero** => handoff a `test-define` sobre el artefacto padre; al completarse, retomar esta verificacion.
  - **Detener** => parar y sugerir ejecutar `test-define` primero.

  A diferencia de los tipos `TK`/`WI`, aqui **no existe la opcion «continuar sin test cases»**: sin TC no hay unidad que implementar.

- **Indice de test cases:** leer `test-cases/README.md` (columnas `TC · Perspectiva · Tecnica · Tipo de prueba · Estado · Prioridad · Criterio de aceptacion · Plan · Suites`; un indice anterior puede no traer `Tecnica`, `Plan` ni `Suites`, y las dos ultimas son solo organizacion). Es la fuente para construir el alcance. Si el indice no existe pero hay archivos `TC-XXX-*.md`, leer los propios test cases.
- **Estado de cada TC:** tomarlo de la columna `status` del indice; solo abrir el `TC-XXX-*.md` si el indice no la trae (formato anterior a esa convencion). Solo se automatizan los TC en `status: Ready`. Los `Draft` se excluyen (devolver a `test-define`); los `Obsolete` se excluyen sin mas.
- **`test_type` del TC** (clave de su frontmatter): un TC con `test_type: [Manual]` **no es automatizable por diseno** — se excluye del alcance y se registra en `Cobertura de test cases` del `progress.md`. Para el resto, el campo (`Unit`, `Integration`, `API Test`, `Content Test`, `Style Test`, `E2E`, o una combinacion) determina **que nivel de prueba escribir**.
- **AC sin TC:** si algun `AC-XXX` del padre no tiene ningun `TC-XXX` que lo cubra, **avisar al usuario** antes de continuar y ofrecer handoff a `test-define` para completar la cobertura, o continuar dejando constancia del hueco en `progress.md`. Este skill **no inventa** casos de prueba que `test-define` no documento.

---

## Flujo de implementacion

### Paso 1 - Preparar repositorio y rama

1. Verificar working tree limpio; si no, parar y avisar.
2. Resolver nombre de rama: `test/[ID del artefacto padre]-[slug]`. **Sin worktrees**, `git checkout` si existe; si no, `git checkout -b` desde la rama base acordada (no asumir `main`/`develop`). **Con worktrees**, ver la nota de abajo.
3. Leer o crear `progress.md` en la carpeta del artefacto padre (desde `assets/progress-template.md`). Al crearlo, anadir **una entrada por unidad**: una sola entrada `FT-XXX` si la entrada es un feature, o una entrada por cada `TC-XXX` del alcance si la entrada son test cases sueltos. **En [modo pruebas](#modo-pruebas-implementationscope-tests):** en lugar de `progress.md`, leer o crear `test-cases-automation.md` del padre desde `assets/test-cases-automation-template.md`, con **una sola unidad: el padre** (`### <ID del padre>: …`), aunque la entrada sean TC sueltos; `progress.md` no se crea.
4. **Descubrir el stack de pruebas** del repositorio antes de escribir nada: runner y scripts de test del manifest, configs, convenciones de los tests vecinos y reglas de testing en `AGENTS.md`. No inventar infraestructura que el repo no tenga. **En modo pruebas**, ademas: localizar el modulo de configuracion que lee el `.env` y comprobar que `.env.example` declara las variables que el alcance va a necesitar (`BASE_URL`, `API_BASE_URL`, credenciales) — solo nombres; si falta `.env`, avisar al usuario antes de ejecutar nada. Y, si el alcance incluye algun TC `E2E`, `Content Test` o `Style Test`, **resolver el tipo de app (web/movil) y verificar el MCP de exploracion** segun [Exploracion del sistema bajo prueba](#exploracion-del-sistema-bajo-prueba-modo-pruebas); si no hay ninguno, avisar y preguntar **antes** del Paso 2, para que la matriz de alcance ya refleje que TC quedan sin automatizar por ese motivo.

> **Con worktrees (`workTree: always`, `ask` afirmativo o modo paralelo), este paso NO hace `git checkout` en el arbol principal.** Se cumple creando el worktree del artefacto (`git worktree add <workTreePath>/<artefacto> [-b <rama>] <rama-base>`) y el resto del flujo corre dentro de el. **El punto 1 (working tree limpio) sigue siendo sobre el arbol principal y va antes:** con cambios sin commitear se aplica `uncommittedChanges` (`commit` / `stash` / `ask`) igual que sin worktrees, y solo despues se crea el worktree. Regla completa en [`SKILL.md` → Arbol principal intocable](../SKILL.md#arbol-principal-intocable-cuando-se-usan-worktrees-transversal).

### Paso 2 - Presentar alcance

1. Leer **completo** el `README.md` del artefacto padre (criterios de aceptacion con su linea `Casos de prueba:`) y cada `TC-XXX-*.md` del alcance.
2. Construir la **matriz de alcance** y mostrarla:

   | AC | TC | Tipo de prueba | Estado | ¿Automatizable? |
   |----|----|----------------|--------|-----------------|
   | AC-001 | TC-001 | Unit | Ready | Si |
   | AC-001 | TC-002 | Manual | Ready | No — manual por diseno |
   | AC-002 | — | — | — | Sin TC: hueco de cobertura |

3. Construir dos listas explicitas:
   - **Automatizables:** TC `Ready` con `Tipo de prueba` distinto de `Manual`, no marcados como `Done` en `progress.md` (en modo pruebas, en `test-cases-automation.md`; ahi los TC `Unit`/`Integration` se listan aparte como **«a decidir»**, ver [Modo pruebas](#modo-pruebas-implementationscope-tests)).
   - **Excluidos:** el resto, con su motivo entre parentesis — p. ej. `TC-007 (Manual)`, `TC-009 (Draft)`, `TC-011 (Obsolete)`, `TC-004 (ya Done)`.
4. **No ejecutar codigo en este turno.** Preguntar si continuar y **esperar confirmacion**.

### Paso 3 - Implementar la unidad

> IMPORTANTE **Una unidad por turno, con `confirmByUnit: always`.** Con entrada `FT-XXX`, la unidad es el feature completo; con entrada `TC-XXX`, la unidad es cada TC. **En modo pruebas, la unidad es siempre el artefacto padre** (todos sus TC del alcance), con cualquier entrada. Al terminar la unidad, detenerse y preguntar antes de la siguiente.

Por cada `TC-XXX` automatizable de la unidad, en el orden del indice:

1. **Leer el TC completo:** Perspectiva, Tecnica, Tipo de prueba, Criterio de aceptacion, Precondiciones, Datos de prueba, Pasos de ejecucion, Resultado esperado final y Observaciones.
2. **Elegir el nivel de prueba** segun el campo `Tipo de prueba`. Si se decide escribir un nivel distinto al que sugiere el TC (p. ej. cubrir con integracion un TC pensado como unit), **registrarlo en `Cobertura de test cases`** del `progress.md` — no editar el TC.
3. **Escribir la prueba como traduccion fiel del TC**, alineada a las convenciones de los tests vecinos:
   - `Precondiciones` + `Datos de prueba` => *arrange* (fixtures, factories, mocks del stack real).
   - `Pasos de ejecucion` => *act*.
   - `Resultado esperado del paso` y `Resultado esperado final` => *assert* sobre **comportamiento observable**, nunca sobre detalle de implementacion interna.
   - **Trazabilidad obligatoria:** el nombre del bloque o del caso incluye el ID del TC (p. ej. `TC-004: should reject login when password is invalid`), o la anotacion/tag equivalente del framework. Sin ese identificador la prueba no es trazable al TC.
   - Un `TC-XXX` => al menos una prueba; si el TC lista varios tipos (`Unit, E2E`), escribir una prueba por nivel.
   - **En [modo pruebas](#modo-pruebas-implementationscope-tests), para `E2E`/`Content Test`/`Style Test`:** cada selector, ruta, pantalla y texto del spec sale de lo **observado** en la exploracion con el MCP (Playwright / Chrome DevTools para web, Maestro para movil) o de lo documentado de forma verificable (TC, README del padre, page objects del repo). Si un elemento que el paso del TC necesita no se pudo observar ni esta documentado, **no se inventa**: parar y preguntar, o registrar el TC como no automatizable con motivo (ver [Exploracion del sistema bajo prueba](#exploracion-del-sistema-bajo-prueba-modo-pruebas)).
4. **Ejecutar la prueba — solo esa.** El archivo (o el caso, con el filtro del runner) que se acaba de escribir: nunca la suite del paquete ni la del repo, ver [`scoped-tests.md`](scoped-tests.md).
   - **Verde a la primera** => la prueba confirma el comportamiento documentado. Continuar con el siguiente TC. Esto es lo **esperado**, no una senal de error: el comportamiento ya estaba implementado.
   - **Rojo** => hay una discrepancia real entre el TC y el codigo. **Antes de tocar nada**, revisar si la prueba es fiel al TC; si lo es, **parar y preguntar al usuario** (herramienta estructurada) con la evidencia (que se esperaba, que ocurrio):

     > "TC-XXX falla contra la implementacion actual. [evidencia]. ¿Que corrijo?"
     > Opciones: [Corregir el codigo de produccion] / [Corregir la prueba] / [El TC esta mal: parar] / [Registrar como hallazgo y continuar]

     > **En [modo pruebas](#modo-pruebas-implementationscope-tests) las opciones son solo [Registrar como hallazgo] / [El TC esta mal: parar]**: no hay codigo de produccion en este repo y un fallo de entorno (URL, credencial, dato) se corrige en la prueba o la configuracion sin preguntar, porque no es una discrepancia con el TC.

     - **Corregir el codigo de produccion** => la prueba en rojo *es* el paso Red: corregir con el **minimo codigo necesario** para que el comportamiento coincida con el TC (Green), refactorizar respetando Clean Architecture y la documentacion de codigo que exija el ADR vigente, y registrar la correccion en `Decisiones adicionales` y `Notas` del `progress.md`. Todo dentro de la misma unidad. **Es una correccion, no un desarrollo:** si arreglarlo implica funcionalidad nueva, cambios de diseno o tocar mas alla del defecto puntual, **parar** y escalar a `work-plan` como `WI-XXX` de tipo bug en vez de seguir aqui.
     - **Corregir la prueba** => solo cuando el fallo es de la prueba (fixture mal montado, selector, dato de entorno). **Nunca relajar la asercion** para que pase.
     - **El TC esta mal** => handoff a `test-define` para corregir la especificacion; este skill **no edita el TC**. La unidad queda con ese TC pendiente y el motivo en `progress.md`.
     - **Registrar como hallazgo y continuar** => dejar el TC sin cubrir, anotarlo en `Cobertura de test cases` con la evidencia, y seguir con el resto. La unidad no se cierra como `Done` si quedan pruebas en rojo en el arbol: la prueba fallida se retira o se marca como pendiente segun la convencion del repo (`skip`/`todo`), dejando constancia. **En [modo pruebas](#modo-pruebas-implementationscope-tests) es al reves:** la prueba **se queda en rojo y sin marcar** (nada de `skip`/`todo`/`fixme`), el TC cuenta como cubierto y la linea va a `Hallazgos`, no a `Cobertura de test cases`; la unidad **si** cierra `Done` con ese rojo registrado.
5. Al terminar todos los TC de la unidad, ejecutar lint/typecheck/build y las **pruebas unitarias y de integracion** escritas para la unidad, **acotadas exclusivamente al cambio** — nunca la suite completa de un nivel ni la bateria del repo. **Unit e integracion estan al mismo nivel.** **E2E se difiere al cierre** (Paso 4). Ver [Uso escalonado de pruebas](../SKILL.md#uso-escalonado-de-pruebas-optimizacion) en `SKILL.md`. **En modo pruebas** no hay nada que diferir: se corren los specs API/E2E/Content/Style **del padre** escritos en la unidad (no la suite del proyecto).
6. Actualizar el artefacto y el progreso:
   - **Al iniciar la unidad:** cambiar su estado en `progress.md` a `In Progress` y **poblar la lista de to-dos del agente**: la **primera entrada es el titulo de la unidad** (`FT-XXX` o `TC-XXX` + su titulo), seguida de **una entrada por cada `TC-XXX` automatizable**, en el orden del indice. Cada entrada muestra solo `TC-XXX` + su titulo corto, no el detalle del caso.
   - **Al iniciar cada TC:** marcar su entrada de to-do como `in_progress`. Solo un TC en curso a la vez.
   - **Por cada TC cubierto:** marcar su entrada de to-do como `completed`.
   - **Al cerrar la unidad:** estado `Done` en `progress.md`, con el campo **Archivos** relleno (rutas tocadas, una por linea, sin vineta, prefijadas `+`/`~`/`-`), con todos los TC `completed` y la primera entrada tambien `completed`; registrar `Decisiones adicionales` si hubo decisiones nuevas en la sesion. Completar `Cobertura de test cases` **solo con observaciones puntuales**: TC no automatizados (con motivo: `Manual`, `Draft`, TC erroneo, hallazgo abierto), TC cubiertos con un nivel de prueba distinto al del campo `Tipo de prueba`, y AC sin TC. Si todo se automatizo como se esperaba, dejar el campo sin comentarios.

   > **En modo pruebas**, todo lo anterior se aplica sobre `test-cases-automation.md` del padre (secciones `Pruebas`, `Cobertura de test cases`, `Hallazgos`, y el valor de `**Estado:**` de la unidad); `progress.md` no existe en este repo y no se crea.

   > **No se marcan checkboxes:** un `TC-XXX` no tiene subtareas. La *excepcion de checkboxes* del `SKILL.md` no aplica a este tipo; el `TC-XXX-*.md`, el indice `test-cases/README.md` y el `README.md` del padre **no se modifican** desde aqui.

7. **Detenerse y preguntar** (herramienta estructurada), **sin commitear todavia**: "FT-XXX completado. Continuo con FT-YYY - [titulo]?" (o el TC siguiente; en modo pruebas, el padre siguiente). Opciones: [Si, continuar] / [No, detener aqui]. Con `confirmByUnit: always`, aunque el alcance sea una sola unidad, confirmar antes del cierre; con `confirmByUnit: never` no hay pausa y se encadena el cierre. Esta pausa, con el working tree sin commitear, es la ventana para que el usuario revise las pruebas escritas antes de que queden commiteadas.
8. Solo si confirma: **invocar `/git-commit`** sobre los cambios de la unidad, delegando en ese skill la agrupacion, el mensaje y el staging. Recien despues, pasar a la siguiente unidad. Si detiene, registrar nota y pasar al Paso 4 — la invocacion a `/git-commit` se hace ahi.

### Paso 4 - Cierre

1. Si la ultima unidad quedo sin commitear, **invocar `/git-commit` sobre sus cambios ahora**. Verificar que las pruebas **de los archivos afectados** pasen limpias (unitarias e integracion, acotadas al cambio) y, **una sola vez sobre el codigo consolidado, correr las pruebas e2e** escritas en esta ejecucion si el repo las soporta (en modo pruebas: los specs del padre escritos en esta ejecucion, una vez, contra el ambiente del `.env`). **La bateria completa no se corre aqui:** la ejecuta `quality-check` al integrar (`work-integrate`) o crear el PR (`pr-create`).
2. **Validar cobertura:** con las pruebas ya escritas, **ofrecer handoff a `/coverage-verify`** sobre el artefacto padre para generar la matriz de trazabilidad `AC-XXX` => `TC-XXX` => artefacto de prueba y obtener el veredicto de cobertura. Es el cierre natural de este tipo de implementacion.
3. **Handoff:** preguntar al usuario (herramienta estructurada) como continuar:

   > "Automatizacion completada. ¿Que quieres hacer ahora?"
   > Opciones: [Validar cobertura] / [Integrar el trabajo] / [Crear un PR] / [Terminar aqui]

   - **Validar cobertura** => **invocar `/coverage-verify`** sobre el artefacto padre.
   - **Integrar el trabajo** => **invocar `/work-integrate`** (no hacer el merge a la rama base directamente).
   - **Crear un PR** => **invocar `/pr-create`** (no crear el PR directamente).
   - **Terminar aqui** => cerrar sin handoff; el trabajo queda commiteado en la rama.

   Si quedan unidades pendientes, indicar que falta cerrar antes de ofrecer estas opciones.

---

## Flujo: TC indicado sin artefacto padre

Un `TC-XXX` siempre vive bajo la carpeta `test-cases/` de una US, un WI o un FT. Si el usuario indica solo el numero del caso:

1. **Buscar** el archivo `TC-XXX-*.md` en las carpetas `test-cases/` de `docs/specs/`. Si aparece en una sola, resolver el padre por la ruta y confirmarlo con el usuario.
2. Si aparece en **varias** (numeracion local repetida entre artefactos) o en **ninguna**, **preguntar** a que artefacto pertenece antes de continuar.
3. Si no se encuentra, **parar** e informar:

`
WARNING No es posible continuar con la implementacion:
- TC-XXX no se encontro en ninguna carpeta test-cases/ de docs/specs/.
- Verificar el numero del caso y el artefacto padre antes de continuar.
`

4. **No** automatizar hasta confirmar la relacion TC => artefacto padre: sin el padre no hay `AC-XXX` de referencia, ni rama, ni `progress.md`.

---

## Checklist

**Repositorio:** working tree limpio; rama `test/[ID del padre]-[slug]` activa o creada; `progress.md` leido o creado (modo pruebas: `test-cases-automation.md`, y `progress.md` **no** creado); stack de pruebas descubierto del repo real (modo pruebas: de `AGENTS.md`, con modulo de configuracion y `.env.example` verificados, sin leer valores).

**Alcance:** `README.md` del padre e indice `test-cases/README.md` leidos; cada `TC-XXX-*.md` del alcance leido completo; matriz AC => TC presentada con automatizables y excluidos; confirmacion recibida antes de escribir la primera prueba.

**Por cada unidad:** padre `Ready` con `AC-XXX`; TC `Ready` y no `Manual`; prueba fiel al TC (precondiciones/datos => arrange, pasos => act, resultado esperado => assert) con el ID del TC en el nombre; nivel de prueba segun `Tipo de prueba` o desviacion registrada; pruebas **unitarias y de integracion** en verde (o hallazgo acordado con el usuario y documentado; las **e2e escritas se difieren al cierre** y no bloquean el `Done` de la unidad si quedan registradas); `quality-specialist` usado si el proyecto lo define; lint/typecheck/build en verde; `progress.md` a `Done` con `Cobertura de test cases`; especificacion (TC, indice, README del padre) **sin modificar**; **confirmacion explicita antes de la siguiente unidad**; `/git-commit` invocado recien al confirmar el avance.

**Cierre:** pruebas de los archivos afectados en verde y e2e corridas una vez sobre el codigo consolidado; working tree limpio; handoff ofrecido a `coverage-verify`, `pr-create` o `work-integrate`.

**Modo pruebas, ademas:** ningun TK/WI implementado en este repo; tipo de app (web/movil) resuelto y MCP de exploracion verificado (Playwright / Chrome DevTools o Maestro) antes de escribir cualquier `E2E`/`Content Test`/`Style Test`, o aviso al usuario y decision registrada si no habia ninguno; ningun selector, ruta, pantalla ni texto inventado; TC `Unit`/`Integration` decididos uno a uno; ninguna URL, credencial ni valor del `.env` en pruebas, en `test-cases-automation.md` ni en el chat; cada rojo fiel al TC resuelto como hallazgo (prueba **en rojo y sin marcar** —nunca `skip`/`todo`/`fixme`—, linea en `Hallazgos`, seguimiento ofrecido) o devuelto a `test-define`; `**Estado:**` de cada unidad de `test-cases-automation.md` en `Done` al cerrar.

---

## Ejemplos

**Ejemplo 1 - Feature completo**
- *Entrada:* "Implementa las pruebas del FT-003."
- *Salida:* checkout a `test/FT-003-[slug]`; lee el README del feature y su `test-cases/README.md`; presenta la matriz AC => TC con automatizables y excluidos; tras confirmacion escribe las pruebas de todos los TC `Ready` no manuales bajo `quality-specialist`; lint/build/tests en verde; `progress.md` a `Done` con la cobertura anotada; ofrece `coverage-verify`.

**Ejemplo 2 - TC sueltos**
- *Entrada:* "Automatiza TC-004 y TC-007 de la US-042."
- *Comportamiento:* rama `test/US-042-[nombre-corto]`; una entrada por TC en `progress.md`; implementa TC-004, ejecuta, **pausa y pregunta** si continuar con TC-007.

**Ejemplo 3 - TC manual en el alcance**
- *Entrada:* "Implementa las pruebas del FT-005" y TC-012 tiene `Tipo de prueba: Manual`.
- *Comportamiento:* `TC-012 (Manual)` aparece en excluidos; no se automatiza; queda registrado en `Cobertura de test cases` del `progress.md` con el motivo.

**Ejemplo 4 - Prueba en rojo sobre codigo ya implementado**
- *Entrada:* "Implementa las pruebas del FT-002"; TC-006 falla contra la implementacion actual.
- *Comportamiento:* verificar que la prueba es fiel al TC; parar y presentar la evidencia al usuario con las opciones (corregir produccion / corregir la prueba / el TC esta mal / registrar hallazgo). Si el usuario elige corregir produccion, el rojo actua como paso Red y la correccion se hace dentro de la unidad, registrada en `Decisiones adicionales`.

**Ejemplo 5 - AC sin test cases**
- *Entrada:* "Implementa las pruebas del FT-007" y AC-004 no tiene ningun TC.
- *Comportamiento:* avisar del hueco antes de continuar y ofrecer handoff a `test-define`; nunca inventar el caso faltante desde este skill.

**Ejemplo 7 - Modo pruebas: prueba en rojo contra el sistema desplegado**
- *Entrada:* repo de pruebas con `implementation.scope: tests`; "Implementa las pruebas de la US-042"; TC-005 (API Test) falla porque la API responde 200 donde el TC espera 422.
- *Comportamiento:* verificar que la prueba es fiel al TC y que `API_BASE_URL` apunta al ambiente correcto (sin mostrar su valor); preguntar con la evidencia — [Registrar como hallazgo] / [El TC esta mal: parar]. Con *hallazgo*: la prueba de `TC-005` **se queda en rojo** (sin `skip`/`fixme`: el reporte del runner debe mostrar el fallo), linea en `Hallazgos` de `test-cases-automation.md`, y ofrecer registrar el incidente `BUG-XXX` via `/work-plan` (que crea ademas el work item `Bug` si la integracion esta activa). `progress.md` no se crea.

**Ejemplo 8 - Modo pruebas: TC clasificado Unit**
- *Entrada:* mismo repo; TC-003 tiene `Tipo de prueba: Unit`.
- *Comportamiento:* no se excluye en silencio: preguntar [Automatizar como API] / [Automatizar como E2E] / [Excluir y devolver a test-define]. Si se automatiza como API, registrar la desviacion en `Cobertura de test cases` de `test-cases-automation.md`.

**Ejemplo 9 - Modo pruebas: sin MCP de exploracion**
- *Entrada:* repo de pruebas web (`AGENTS.md`: Playwright como runner) con `implementation.scope: tests`; "Automatiza las pruebas de la US-050"; el alcance tiene TC-002 (API Test) y TC-003 (E2E). En el cliente no hay herramientas `mcp__playwright__*` ni `mcp__chrome-devtools__*`.
- *Comportamiento:* en el Paso 1 avisar con el `WARNING` de [Exploracion del sistema bajo prueba](#exploracion-del-sistema-bajo-prueba-modo-pruebas) y preguntar [Conectar el MCP y reintentar] / [Continuar solo con lo verificable] / [Detener aqui]. Con *continuar*: TC-002 se automatiza con normalidad; TC-003 solo si el TC o un page object del repo ya documentan sus selectores; si no, queda en `Cobertura de test cases` con motivo `sin MCP de exploracion (web): selectores no verificables`. En ningun caso se escribe un spec con selectores supuestos.

**Ejemplo 10 - Modo pruebas: app movil con Maestro**
- *Entrada:* repo de pruebas de una app Android con `scope: tests`; TC-004 (E2E). Existe `mcp__maestro__*`.
- *Comportamiento:* abrir la app en el dispositivo/emulador, recorrer los pasos de TC-004, leer la jerarquia de vistas y escribir el flow con los `id`/`text` observados; nunca con nombres deducidos del wireframe o del titulo del TC.

**Ejemplo 6 - Feature en Draft**
- *Entrada:* "Implementa las pruebas del FT-009" y el feature esta en `Draft`.
- *Salida:* `FT-009 (Draft)` en excluidos; no se implementa; devolver al flujo «Analizar legado» de `work-research` para completarlo a `Ready`.

---

## Anti-patterns (especificos del tipo)

- Tratar el `FT-XXX` como un plan de implementacion y construir funcionalidad a partir de el: el feature documenta codigo que **ya existe**; lo unico que se implementa son sus pruebas.
- Escribir codigo de produccion nuevo (funcionalidad, capacidades, "completar" lo que el feature describe) en vez de limitarse a la correccion puntual que exige una prueba en rojo ya acordada con el usuario.
- Convertir una correccion puntual en un desarrollo (rediseno, funcionalidad adicional) sin escalar: registrar el incidente `BUG-XXX` via `work-plan` y planificar la correccion como `bug-fix`.
- Inventar casos de prueba que `test-define` no documento, o ampliar el alcance de un TC mas alla de lo que su archivo describe.
- Modificar el `TC-XXX-*.md`, el indice `test-cases/README.md` o el `README.md` del artefacto padre desde este skill; la especificacion de prueba es de `test-define`.
- Automatizar un TC con `Tipo de prueba: Manual`, o uno en `Draft`/`Obsolete`.
- Relajar o vaciar una asercion para que una prueba en rojo pase.
- Corregir el codigo de produccion por iniciativa propia cuando una prueba falla, sin presentar la evidencia y sin la decision explicita del usuario.
- Escribir la prueba sin el ID del `TC-XXX` en su nombre o anotacion: rompe la trazabilidad que `coverage-verify` necesita.
- Asertar sobre detalle de implementacion interna en vez de comportamiento observable.
- Inventar runner, helpers, factories o infraestructura de prueba que el repositorio no tiene.
- Interpretar el verde a la primera como error del proceso: el comportamiento **ya esta implementado**, ese es el resultado esperado.
- Automatizar TC de mas de un artefacto padre en la misma rama.
- Cerrar la unidad como `Done` con pruebas en rojo en el arbol (en `scope: code`; en modo pruebas el rojo fiel al TC **registrado en `Hallazgos`** no impide el `Done`), o con TC no cubiertos sin registrarlos en `Cobertura de test cases`.
- Escribir las pruebas en el hilo principal cuando el proyecto define `quality-specialist` y la delegacion via Task esta disponible.
- **Modo pruebas:** escribir una prueba `E2E`/`Content Test`/`Style Test` con selectores, rutas, pantallas o textos no observados con el MCP de exploracion (Playwright / Chrome DevTools / Maestro) ni documentados de forma verificable; dar por disponible un MCP porque el runner o la dependencia tienen el mismo nombre; seguir sin avisar al usuario cuando no hay MCP de exploracion; crear o editar `progress.md`; hardcodear URLs o credenciales en una prueba, o leer `process.env`/`os.environ` fuera del modulo de configuracion; imprimir o registrar valores del `.env`; marcar como `skip`/`todo`/`fixme`/`fail` (o el equivalente del runner) una prueba fiel al TC que falla contra el sistema, para que el reporte salga en verde: ese rojo es el resultado que el repo existe para producir; ofrecer «corregir el codigo de produccion» o «corregir la prueba» ante un rojo fiel al TC; mockear el sistema bajo prueba para forzar una precondicion; traducir los valores `Pending`/`In Progress`/`Done` de `test-cases-automation.md`; aplicar cualquiera de estas reglas con `scope: code`.

---

## Handoffs del ciclo

Posicion: **implementacion de pruebas** - entre `test-define` y `coverage-verify`.

| | |
|--|--|
| **Entrada** | Artefacto padre (`FT-XXX`, `US-XXX` o `WI-XXX`) en `status: Ready` con `AC-XXX`, y su carpeta `test-cases/` poblada por `test-define` con TC en `Ready`. |
| **Salida** | Pruebas automatizadas commiteadas y en verde (modo pruebas: commiteadas tal cual, con los rojos fieles al TC registrados como hallazgos, no ocultos); `progress.md` con cada unidad en `Done` y su `Cobertura de test cases` (modo pruebas: `test-cases-automation.md` con cada unidad en `Done`, su `Cobertura de test cases` y sus `Hallazgos`); working tree limpio. |
| **Siguiente paso** | `coverage-verify` sobre el artefacto padre (matriz de cobertura y veredicto) => `pr-create` (opcional) => `work-integrate`. Nota: `work-integrate` ejecutara las tres puertas de cierre (`quality-check`, `code-review` y `coverage-verify`) y exigira veredicto `APPROVED` en las tres antes de integrar. |
| **Regreso a definicion** | TC ambiguo, erroneo o AC sin cobertura => volver a `test-define`. Si el hueco es del propio artefacto (criterio no testeable o mal definido), volver a quien lo registro: `work-define`/`work-plan` para US/WI, el flujo «Analizar legado» de `work-research` para un `FT-XXX`. |
| **Bug detectado** | Discrepancia real entre TC y codigo que el usuario no quiere corregir en el momento => registrar el incidente `BUG-XXX` via `work-plan` (solo que esta mal, con evidencia) y, cuando toque, flujo «Analizar issue» de `work-research` sobre ese incidente para el `bug-fix`. En modo pruebas el rojo fiel al TC se registra como incidente `BUG-XXX` (solo reporte, sin plan de remediacion): es la **unica** salida, y el `bug-fix` se planifica en el repositorio de la aplicacion. |
