# Fitness functions y runner de validaciones de arquitectura

Leer al **proponer los criterios de cumplimiento (CR)** de un requerimiento nuevo o actualizado, cuando un
CR es **apto para automatizar** y hay que crear/registrar su fitness function, o cuando hay que
crear/tocar el runner. Cubre tres cosas: (1) la **propuesta de criterios** que el usuario selecciona,
(2) la fitness function del CR y (3) el runner que las orquesta.

**El objetivo:** las fitness functions definen **resultados arquitectónicos medibles, no decisiones
de implementación**. Especifican **qué debe lograr la arquitectura y qué umbral debe cumplir**; la
tecnología, librería, framework o herramienta utilizada para lograrlo o verificarlo pertenece a la
implementación, **salvo que dicha tecnología sea explícitamente una restricción arquitectónica** (p. ej.
fijada por un ADR). Este principio rige tanto la **redacción de los CR** (resultado + umbral, no "usar X")
como la propuesta: la herramienta de verificación es el *mecanismo*, nunca el criterio en sí.

**El modelo, en una línea:** los scripts de verificación se escriben en el **lenguaje del stack del
repositorio** (Node en un proyecto Angular/React/Vue/Node, Python en uno Python, PHP en uno PHP… —
tabla en "Runner de validaciones"), hay
**un archivo de checks por estándar** (no por criterio) en `scripts/arch/checks/<slug-estándar>.<ext>`,
y un **runner** único (`scripts/arch/verify.<ext>`) que ejecuta todos los estándares por defecto o solo
uno pasado por argumento.

> **`scripts/arch/` es solo para scripts propios.** Aloja únicamente las verificaciones con `Mecanismo:
> Script propio`: las que se escriben a mano porque **no existe una suite o herramienta específica** de
> pruebas de arquitectura que exprese la regla. Cuando el mecanismo es una suite o herramienta dedicada
> —**clases de prueba** (p. ej. ArchUnit), configuración de una herramienta (dependency-cruiser,
> import-linter…) o un test del framework del repo— la verificación **vive donde esa herramienta la
> espera** (p. ej. `src/test/java/...`, o su archivo de configuración), **no se copia ni se envuelve en
> `scripts/arch/`**, y su `Implementación` enlaza a ese archivo o clase. Se ejecuta con la tarea de su propia suite.

> **`scripts/arch/` cuelga de la raíz de arquitectura (`<raíz-arq>`)**, igual que `docs/standards/`: si el
> estándar vive en un submódulo, sus checks y su runner viven en el `scripts/arch/` de **ese** submódulo, se
> versionan con él y se ejecutan desde su raíz. El lenguaje del runner es el del stack de esa raíz, que puede
> diferir del stack del repo principal. Nunca mezclar en un mismo runner checks de estándares de raíces
> distintas. Ver [`${PLUGIN_ROOT}/references/artifacts.md`](../../../references/artifacts.md#raíz-de-arquitectura-adr-estándares-y-fitness-functions).

## Propuesta de criterios y selección del usuario

Cada **criterio de cumplimiento** (`CR-XXX`) de un estándar es una regla **verificable**. Al añadir un
requerimiento (o al ampliar uno existente), **no se escriben los CR directamente**: primero se **propone**
al usuario el conjunto de criterios candidatos —cada uno con el **mecanismo concreto** con el que se
verificaría— y el usuario **elige cuáles quiere crear**. Solo lo seleccionado se escribe en el estándar
y se implementa.

> **Ningún criterio se escribe ni se instala nada antes de la selección.** Esta fase es de propuesta:
> el bloque `## <Requerimiento>` del estándar puede escribirse antes (es la norma, no el criterio), pero
> **ninguna fila `CR-XXX`** de la tabla `## Criterios de cumplimiento`, ni nada en `scripts/arch/`, ni
> ninguna instalación con el gestor de paquetes, hasta que el usuario haya elegido.

### 1. Derivar los criterios candidatos

A partir del requerimiento, listar los CR candidatos: cada aspecto **medible y comprobable** de forma
independiente. Un requerimiento casi siempre da más de uno (p. ej. «Unit testing» → cobertura mínima,
framework obligatorio, ubicación/nombrado de los archivos de test). Preferir criterios **atómicos**
(uno mide una sola cosa) frente a uno grande que mezcla varias comprobaciones.

Redactar cada candidato como **resultado arquitectónico + umbral** («la cobertura de unit tests MUST ser
≥ 80%»), no como decisión de implementación («usar Jest»). Una tecnología concreta solo aparece **dentro
del criterio** cuando es en sí misma una restricción arquitectónica explícita (como el «framework
obligatorio» del ejemplo, fijado por su ADR); en el resto de casos la herramienta pertenece al
**mecanismo de verificación** que se investiga en el punto 2, no al criterio.

Numerar los candidatos como `C1`, `C2`… **solo para la conversación** — el `CR-XXX` definitivo se asigna
después, al escribir en el estándar, y solo a los criterios que el usuario haya seleccionado (para no
quemar números en criterios descartados).

### 2. Clasificar aptitud e investigar el mecanismo de cada candidato

Para **cada candidato**, y **antes de presentar la propuesta**, resolver dos cosas:

**a) ¿Es apto para automatizar?** ¿Su cumplimiento es objetivo y comprobable con una prueba/regla
determinista?

- **No apto** (depende de criterio humano o evidencia externa, p. ej. "el código debe ser legible",
  "TLS en producción"): `Mecanismo: Manual`, `Etapa: PR/Review`. Su "mecanismo" en la propuesta es la **verificación
  manual** (revisión en PR, evidencia en un job de CI, documento…). Sigue apareciendo en la propuesta:
  el usuario también decide si ese criterio entra en el estándar.
- **Apto**: continuar con (b).

**b) ¿Con qué mecanismo se verificaría?** Investigar la forma **más común, robusta y de menor
mantenimiento** de verificar ese criterio en ese stack — nunca improvisar un script propio cuando ya
existe una manera establecida de hacerlo. Esta investigación va **aquí**, antes de preguntar: la
propuesta debe mostrarle al usuario el mecanismo real (herramienta + comando), no un "ya veremos".

- Detectar el stack (manifiestos: `package.json`, `pom.xml`/`build.gradle`, `pyproject.toml`,
  `composer.json`, `*.csproj`, `go.mod`, `Cargo.toml`, `Gemfile`, `pubspec.yaml`, etc.). El stack
  detectado determina también el **lenguaje** del runner y de los archivos de checks (ver "Runner de
  validaciones" más abajo).
- **Si no hay ningún manifiesto de dependencias en el repo** (no hay ecosistema de paquetes que
  instalar — p. ej. un repo de scripts sueltos, de infraestructura pura, o de documentación): no
  hay gestor de paquetes con el que instalar una herramienta externa. En ese caso, el **script
  propio** (`grep`/`find`/comando nativo del shell) deja de ser el último recurso y pasa a ser la
  opción por defecto — explicarlo así al usuario en vez de ofrecer instalar una herramienta que no
  tiene dónde vivir. Si el criterio referencia un ecosistema concreto que sí se puede inferir del
  contenido (p. ej. Terraform por `*.tf`, Ansible por `playbooks/`), tratar esa señal como el
  "manifiesto" para el resto de este paso.
- Primero comprobar si el repo **ya tiene** configurada una herramienta apta para este tipo de
  chequeo (p. ej. ya usa `dependency-cruiser` para otra regla, o ya hay tests con ArchUnit) — en
  ese caso, **añadir la regla ahí**, no montar una herramienta nueva en paralelo.
- Investigar además si esa herramienta corre ya como **compuerta de calidad propia del proyecto** —
  tiene su propia tarea en el manifiesto del stack (`package.json`, `composer.json`, Gradle/Maven,
  `pyproject.toml`…), `Makefile` o CI (`lint`, `test`, cobertura…). Si es así, el mecanismo de
  verificación del CR es **auditar la configuración**, no **re-ejecutar la herramienta**: la fitness function comprueba de forma estática que la regla o el umbral está
  correctamente cableado en la configuración (registrado, con la severidad o el umbral esperado), y
  deja que sea esa otra compuerta la que reporte los incumplimientos reales del código. Re-ejecutarla
  desde el check de arch duplica el trabajo (la misma suite o el mismo linter corren varias veces por
  corrida del runner) y acopla dos compuertas que deben poder correr por separado.
- Si no hay nada montado, identificar la herramienta **más común y eficiente** para ese tipo de
  chequeo en ese stack: dependency-cruiser / ESLint boundaries (JS/TS), ArchUnit (JVM),
  import-linter (Python), NetArchTest (.NET), deptrac / PHPArkitect (PHP), `go-arch-lint` (Go),
  packwerk (Ruby), un runner del propio framework (p. ej. cobertura de PHPUnit), o el mecanismo
  nativo equivalente de otros stacks.
- Si el tipo de chequeo no encaja con claridad en ese catálogo, o hay duda real sobre cuál es la
  opción más establecida, **investigar** (documentación oficial de las herramientas candidatas, o
  delegar en un subagente con el mismo criterio que usa `work-research`) antes de decidir — no
  elegir a ciegas.
- Un script propio (`grep`/`find` a medida, chequeo manual en `scripts/`) es el **último recurso**:
  solo cuando de verdad no existe una herramienta o convención establecida para ese chequeo en el
  stack del proyecto. No inventar un script cuando ya hay una forma reconocida de hacerlo.
- Anotar además si la herramienta **ya está instalada** en el repo o **habría que instalarla** — eso se
  muestra en la propuesta para que el usuario decida con el coste a la vista.

También proponer el **Enfoque** de cada candidato: `bloqueante` (por defecto) hace fallar el runner si
el CR se viola; `warning` solo lo reporta sin tumbar el gate — y se implementa **dentro** del script del
estándar, por chequeo (no en el nombre del archivo). Usar `warning` cuando el criterio es deseable pero
su incumplimiento no debería frenar un merge (p. ej. umbrales en adopción progresiva).

### 3. Presentar la tabla de propuesta

Mostrar **todos** los candidatos en una tabla **simplificada**, antes de preguntar nada. La tabla se lee
en el chat: su único propósito es que el usuario identifique y seleccione opciones, no documentar la
implementación. Solo cuatro columnas (el ejemplo es de un repo Node; en otro stack la columna
Mecanismo nombra las herramientas de ese stack — pytest-cov, JaCoCo, PHPUnit, ArchUnit…):

| # | Criterio propuesto | Etapa | Enfoque | Mecanismo |
|---|--------------------|-------|---------|-----------|
| 1 | La cobertura de líneas **DEBE** ser ≥ 80% | CI/CD | bloqueante | Vitest *(ya instalado)* |
| 2 | Las pruebas unitarias **DEBEN** implementarse con Vitest | Local | bloqueante | dependency-cruiser *(requiere instalar)* |
| 3 | Cada módulo público **DEBERÍA** tener su archivo de test junto al fuente | Local | warning | Script propio *(no hay herramienta establecida)* |
| 4 | Los tests **DEBEN** ser legibles y describir comportamiento, no implementación | PR/Review | — | Manual: revisión en pull request |

Reglas de la tabla:

- **Una fila por candidato**, redactada ya con RFC 2119 en el idioma del estándar — es el texto que
  acabará en la columna `Descripción` del CR.
- **Sin columnas `Requerimiento`, `Implementación` ni `Automatizable`.** El requerimiento es el mismo para toda la tanda (ya
  quedó claro en la conversación), la implementación aún no existe y la aptitud para automatizar se deduce de la columna
  `Mecanismo`: si dice `Manual`, no es automatizable. La clasificación del paso 2a se sigue
  haciendo y se usa internamente para la ronda 2 de preguntas y para las filas del estándar, pero
  **no se muestra** en esta tabla.
- La columna **Etapa** usa el enum `Local` / `CI/CD` / `Ambos` / `PR/Review` (definición en
  [`conventions.md`](conventions.md)). Proponer `Local` por defecto cuando el chequeo es rápido y local; `CI/CD`
  cuando requiere un entorno integrado o es pesado.
- **`Alcance` no se muestra** en esta tabla. Si el repo tiene código legacy que incumpliría el criterio
  (el estándar tiene o necesita `## Estrategia de Línea Base`), preguntar aparte si el criterio aplica a
  `Todo`, a `Código nuevo` o a `Legacy` (no degradar) y registrar la respuesta en la fila del CR. Si no hay
  legacy, el valor es `Todo`.
- La columna **Mecanismo** nombra **solo la herramienta** (o `Manual` / `Script propio`), con una
  nota entre paréntesis de si ya está instalada, hay que instalarla, o por qué es script propio.
  **Nada de comandos, rutas de archivos, configuración ni fragmentos de código**: todavía no existe
  nada de eso y mostrarlo satura la tabla. El detalle del mecanismo investigado en el paso 2b se
  reserva para cuando se cree la fitness function (o para explicarlo si el usuario pregunta por una
  fila concreta).
- **Enfoque** va en `bloqueante` / `warning`, y `—` para los criterios de verificación manual.
- Si algún candidato es **dudoso** (solape con un CR existente, umbral sin acordar), señalarlo en la
  fila en vez de omitirlo — el usuario decide.

### 4. Preguntar qué se crea

Con la herramienta de preguntas estructuradas, en **dos rondas**:

1. **Qué criterios entran en el estándar.** Pregunta `multiSelect` con los candidatos como opciones
   (`C1 · cobertura ≥ 80%`, `C2 · framework Vitest`…). Máx. 4 opciones por pregunta: si hay más
   candidatos, repartirlos en varias preguntas de la misma tanda. Si son muchos (> 8), ofrecer primero
   opciones agregadas (`Todos`, `Solo los bloqueantes`, `Solo los que no requieren instalar nada`,
   `Elegir uno a uno`) y detallar solo si pide elegir uno a uno.
2. **Para cuáles se crea la fitness function ahora.** Solo entre los criterios **seleccionados** en la
   ronda 1 que sean automatizables (`Mecanismo` distinto de `Manual`). Otra pregunta `multiSelect`, con la misma regla de 4 opciones.
   Si en la ronda 1 se seleccionó un solo candidato automatizable, basta una pregunta sí/no.

No crear, escribir ni instalar nada sin esta aprobación explícita.

### 5. Registrar el resultado de la selección

> **Regla dura:** **solo los CR que el usuario selecciona se crean y se registran** como filas en la
> tabla `## Criterios de cumplimiento` del estándar. Un candidato no elegido no se escribe en ninguna
> parte: ni fila, ni CR-XXX asignado, ni mención en el ADR, ni chequeo, ni nota de «pendiente». La
> tabla de propuesta es conversación, no borrador del documento — si el usuario selecciona 2 de 6
> candidatos, en el estándar aparecen exactamente 2 filas nuevas.

- **Candidato no seleccionado** → no se escribe: no entra en la tabla del estándar y no deja rastro. Si
  el usuario lo descartó por desacuerdo de fondo (no por prioridad), vale la pena mencionarlo en
  `### Excepciones` del requerimiento.
- **Seleccionado, no automatizable** → fila del CR con `Etapa: PR/Review` y `Mecanismo: Manual`; en `Implementación`, el
  enlace al archivo o job de la evidencia externa registrada en el requerimiento si la hay, `Pending` si no
  la hay; explicar en el requerimiento cómo se verifica manualmente.
- **Seleccionado y automatizable, sin fitness function ahora** → `Etapa` y `Mecanismo` según la propuesta,
  `Implementación: Pending`. `arch-audit` lo reportará como sugerencia.
- **Seleccionado y con fitness function** → crear la fitness function (siguiente sección) y registrarla.

Asignar los `CR-XXX` definitivos en este momento, correlativos dentro del estándar, solo a los
seleccionados.

## Crear la fitness function del criterio (CR)

Solo para los criterios que el usuario seleccionó con fitness function en la ronda 2. La herramienta y
el comando ya están decididos (paso 2b de la propuesta) — aquí se instalan y se escriben.

1. **Instalar y configurar la herramienta elegida, si hace falta.** Si la herramienta propuesta no
   está instalada, resolverlo **aquí mismo** — no dejarlo pendiente ni delegarlo al paso 8 del flujo
   principal (ese paso cubre las dependencias que la *decisión* referencia en general; esta es la
   herramienta de *verificación* del criterio, y se resuelve al crear su fitness function). Preguntar
   explícitamente con la herramienta de preguntas estructuradas:

   > "Para verificar este criterio de la forma más eficiente hace falta instalar `<herramienta>`. ¿Quieres que la instale y configure ahora?"
   > Opciones: [Sí, instalar y configurar] / [Prefiero otra forma] (texto libre, revisa el mecanismo) / [No, dejar el criterio pendiente]

   Si el usuario ya aceptó instalarla al seleccionar el criterio (la propuesta indicaba «requiere
   instalar»), no repreguntar. Al instalar: usar el gestor de paquetes del ecosistema detectado
   (`npm`/`pnpm`/`yarn`, `pip`/`poetry`/`uv`, Maven/Gradle, `composer`, `dotnet add package`, `go get`,
   `cargo add`, `bundle add`, etc.), como dependencia de desarrollo, y aplicar la **configuración
   mínima** para que quede operativa (mismo criterio que [`references/dependencies.md`](dependencies.md),
   pero resuelto en este paso — no repetir la pregunta en el paso 8 del flujo principal para esta
   misma herramienta). Si rechaza instalar pero quiere seguir, volver al paso 2b de la propuesta con
   la alternativa que proponga y **reproponerle el mecanismo**; si no hay ninguna viable sin instalar
   nada, dejar el criterio con `Implementación: Pending`.

2. **Escribir el chequeo.** Si ya existe configuración de la herramienta en el repo, **añadir la
   nueva regla** ahí en vez de duplicar setup; si no, crear el archivo mínimo (test/script + config) en
   una ubicación convencional (`tests/arch/`, `arch/`, `scripts/`, etc.). Escribir el chequeo que
   corresponde a la **descripción del CR** (p. ej. cobertura ≥ 80%; prohibir imports que violen la capa;
   fallar si hay tests unit fuera de PHPUnit; fallar si no hay specs de Playwright para los flujos
   marcados) invocando la herramienta elegida — no reimplementar en un script propio una regla que la
   herramienta ya sabe expresar de forma nativa.

   **Excepción: la herramienta ya es una compuerta propia del repo** (resuelto en el paso 2b de la
   propuesta). En ese caso el chequeo **no invoca la herramienta** para buscar violaciones vivas —
   nada de lanzar el linter como subproceso para contar mensajes (`npx eslint . --format json`,
   `ruff check --output-format json`, `mvn checkstyle:check`…), ni de correr la suite con cobertura
   (`ng test --coverage`, `pytest --cov`, `mvn verify`…) para leer el resultado. En su lugar, **lee o
   importa su configuración de forma estática** y verifica el cableado: que la regla esté registrada
   con la severidad esperada, o que el umbral configurado sea ≥ el que exige el CR. El patrón es el
   mismo en cualquier stack; solo cambia el archivo de configuración que se lee:

   | Stack | Regla de linter cableada | Umbral de cobertura cableado |
   |---|---|---|
   | JS/TS | `eslint.config.*` importado en memoria (severidad de la regla) | `coverage.thresholds` de `vitest.config.*`, `coverageThreshold` de `jest.config.*`, `check` de `karma.conf.js` |
   | Python | `[tool.ruff.lint]` de `pyproject.toml`, `.flake8`, `pylintrc` | `fail_under` en `[tool.coverage.report]` de `pyproject.toml` o en `.coveragerc` |
   | JVM | `checkstyle.xml`, `detekt.yml`, reglas PMD | `jacocoTestCoverageVerification` en `build.gradle`, `jacoco:check` en `pom.xml` |
   | PHP | `phpstan.neon`, `.php-cs-fixer.php`, `phpcs.xml` | sin umbral nativo en PHPUnit: el script de Composer o de CI que lo impone |
   | .NET | severidades `dotnet_diagnostic.*` en `.editorconfig`, `Directory.Build.props` | propiedad `Threshold` de coverlet en el `.csproj` |
   | Go / Rust | `.golangci.yml` / `clippy.toml` y `[lints]` de `Cargo.toml` | sin umbral nativo: el script o job de CI que lo impone |

   La tabla orienta dónde buscar; el archivo que cuenta es **el que el repo usa de verdad** para esa
   compuerta (confirmarlo leyendo su tarea de `lint`/`test`), y en un stack no listado se aplica el
   mismo patrón sobre su archivo de configuración equivalente. Si el umbral o la regla **no están
   declarados en ningún archivo** (viven solo como bandera en un comando de CI), el chequeo lee ese
   comando del manifiesto o del pipeline; si tampoco es legible de forma estática, el criterio queda
   con `Implementación: Pending` y se le explica al usuario.

   Cuando varios CR auditan el mismo archivo de configuración, extraer la lectura a un helper
   reutilizable en `scripts/arch/lib/` (p. ej., en un repo Node, `lib/eslint-config.mjs` con
   `requireRuleSeverity(config, ruleId, minSeverity, { contains, label })`; en otro stack, el módulo
   equivalente en su lenguaje). Las violaciones reales las reporta la compuerta dueña de la herramienta
   (`lint`, `test`…), no el check de arch — y la **descripción que imprime el chequeo** debe dejar
   claro que audita cableado, no comportamiento (ver «Redacción de la descripción», a continuación):
   son la misma idea vista desde el código y desde el texto que se imprime.

   **Redacción de la descripción (lo que imprime la línea de protocolo).** La descripción de un
   `check()` debe decir la verdad sobre **qué** se validó:

   - Un chequeo que **audita cableado** (una regla de lint registrada en la severidad correcta, un
     umbral declarado en un archivo de config) lo dice con un patrón consistente: `«regla de <qué
     exige> activa»` o `«<umbral/config> configurado»` — nunca fraseado como si validara el
     comportamiento directamente. «path alias obligatorio» es ambiguo: quien lee `PASS` asume que el
     código se validó, cuando solo se validó que la regla sigue registrada; «regla de path alias
     obligatorio activa» no lo es. Los chequeos que **sí verifican estado real** (corren la
     herramienta de verdad, leen el filesystem, ejecutan un comando) conservan su redacción directa
     de siempre — esto aplica solo a los que auditan cableado.
   - Cuando el mecanismo auditado es una **regla de una herramienta de lint/análisis estático**
     (ESLint, ArchUnit, ruff, clippy, el equivalente del stack), la línea indica **cuál regla es**,
     con un sufijo `[regla <herramienta>: <id-de-la-regla>]` (o `[reglas <herramienta>: id1, id2]` si
     son varias) — así se sabe qué regla audita cada CR sin tener que abrir el archivo de checks. El
     sufijo se arma con los identificadores de regla que este mismo paso ya conoce (el mecanismo de
     verificación decidido en la propuesta), no es nada que haya que inventar aparte; un helper de una
     línea (tipo `ruleTag(...ids)`) es razonable si el stack lo hace cómodo, pero no hace falta un
     asset compartido — cada stack formatea el sufijo como le resulte natural.

   Ejemplo real del patrón completo:
   `PASS architecture/CR-004 — regla de path alias obligatorio activa [regla ESLint: project-rules/require-layer-path-alias]`

3. **Confirmar con el usuario el comando acotado** para ejecutar el chequeo. No ejecutar build ni suites
   completas por iniciativa propia.

4. **Registrar la fitness function.** Según el mecanismo:
   - **Suite o herramienta dedicada** (clases ArchUnit, configuración de dependency-cruiser, test del
     framework…): el chequeo ya quedó en su ubicación natural (paso 2). **No** se crea ni se toca nada en
     `scripts/arch/`; saltar al paso 5 enlazando ese archivo o clase.
   - **Script propio** (no hay suite específica): registrarlo en el archivo de checks de su estándar —
   `scripts/arch/checks/<slug-estándar>.<ext>` (p. ej. `checks/testing.mjs` en un repo Node), **un
   archivo por estándar**, no por criterio:
   - **Si el archivo del estándar ya existe**: añadir dentro el chequeo de este CR — un bloque
     `check('CR-XXX', '<enfoque>', '<descripción corta>', …)` que invoca el comando acotado confirmado
     en el paso 3, precedido de un **comentario de trazabilidad** con la referencia del criterio y su
     descripción. No tocar los chequeos de los demás CR.
   - **Si no existe** (primer CR automatizable del estándar): crearlo a partir de la plantilla de
     referencia (`assets/arch-fitness/checks/example.mjs.template` si el stack es Node; en otro stack,
     el equivalente con el mismo contrato) con el nombre `<slug-estándar>.<ext>`.
   - El **Enfoque** del CR (`bloqueante`/`warning`) se implementa **dentro del chequeo**: un chequeo
     `bloqueante` que falla imprime `FAIL` y hace que el script del estándar salga con código ≠ 0; uno
     `warning` imprime `WARN` sin cambiar el código de salida.
   - Asegurar el runner (`scripts/arch/verify.<ext>`) si aún no existe — ver "Runner de validaciones".

5. **Referenciar en la fila del CR:** poner la `Etapa`, el `Enfoque` (`bloqueante`/`warning`), el `Mecanismo` (herramienta) y,
   en `Implementación`, el **enlace markdown al archivo donde vive el chequeo**, con ruta relativa desde el documento del estándar:
   - **Script propio:** el archivo de checks, p. ej.
     `[checks/testing.mjs](../../scripts/arch/checks/testing.mjs)` (repo Node; `testing.py`, `testing.php`…
     en otro stack) desde `docs/standards/<slug>.md` (un `../` adicional en la forma de carpeta). El archivo sigue
     viviendo en su ubicación por convención (`scripts/arch/checks/<slug-estándar>.<ext>`) y dentro el chequeo del CR se identifica por su
     referencia `CR-XXX`. Así `arch-audit` lo descubre y lo ejecuta, y además queda incluido en el runner.
   - **Suite o herramienta dedicada:** la clase de prueba o el archivo de configuración donde está la regla (p. ej. `src/test/java/.../ArchitectureTest.java`), identificando el CR por su `CR-XXX` en un comentario o nombre de prueba. No pasa por el runner de `scripts/arch/`: se ejecuta con la tarea de su propia suite.

> **En invocación en lote** (p. ej. desde `arch-discover`), acumular los candidatos de todos los
> requerimientos del lote y presentar **una sola tabla de propuesta** al final —con una columna extra
> `Estándar`— en vez de una tabla por requerimiento. Las dos rondas de selección y la pregunta de instalar
> herramientas de verificación ausentes se hacen también **una sola vez** para todo el lote (con las
> opciones agregadas del paso 4). Los chequeos del lote se registran cada uno en el archivo de checks
> de su estándar (`checks/<slug-estándar>.<ext>`).

## Runner de validaciones de arquitectura

Las fitness functions individuales tienden a quedar dispersas (una en `tests/arch/`, otra en un
`.dependency-cruiser.js`, otra en un script suelto), y entonces no hay un único comando que las
ejecute todas. Por eso el proyecto mantiene **un punto de entrada único** — el runner
`scripts/arch/verify.<ext>` — que ejecuta las validaciones de arquitectura registradas: **todas por
defecto**, o **solo las de un estándar** pasando su slug como argumento. La fitness function individual
puede seguir existiendo en su ubicación natural; el runner no la reemplaza, la **orquesta**. El runner
orquesta únicamente los **scripts propios** de `scripts/arch/checks/`; las suites y herramientas
dedicadas (clases ArchUnit, etc.) se ejecutan con su propia tarea de pruebas y no se registran allí.

**El runner y los checks se escriben en el lenguaje del stack del repositorio** — no en shell por
defecto. Así el script es multiplataforma por naturaleza (el mismo archivo corre en macOS, Linux y
Windows con el runtime que el equipo ya tiene instalado) y no hay que mantener pares por sistema
operativo. El archivo se llama **siempre `verify.<ext>`** (en minúsculas, con la extensión del
lenguaje): `quality-check` y `arch-audit` lo descubren por ese nombre (`scripts/arch/verify.*`).

| Stack del repo | Runner | Comando |
|---|---|---|
| Node / JS / TS (Angular, React, Vue…) | `verify.mjs` | `node scripts/arch/verify.mjs` |
| Python | `verify.py` | `python scripts/arch/verify.py` |
| PHP | `verify.php` | `php scripts/arch/verify.php` |
| Ruby | `verify.rb` | `ruby scripts/arch/verify.rb` |
| Go | `verify.go` | `go run scripts/arch/verify.go` |
| JVM (JDK 11+) | `verify.java` (un solo archivo fuente) | `java scripts/arch/verify.java` |
| Dart / Flutter | `verify.dart` | `dart run scripts/arch/verify.dart` |

Reglas para lo que la tabla no cubre:

- **Stack no listado con runtime capaz de ejecutar un archivo suelto** → mismo patrón: `verify.<ext>`
  ejecutado con ese runtime.
- **Stack cuyo tooling no ejecuta un archivo suelto** (p. ej. .NET o Rust sin soporte de scripts en la
  versión que usa el repo, o un JDK anterior a 11) → **preguntar al usuario** con qué runtime ya
  disponible en el repo y en su CI quiere el runner; no elegir uno por él ni añadir un proyecto
  compilable solo para esto.
- **Repo sin ningún runtime de stack** (p. ej. documentación o infraestructura pura) → POSIX shell
  (`verify.sh` + `checks/<slug>.sh`) como último recurso, con el mismo contrato.

### Convención

Ejemplo en un repo Node (en otro stack cambia solo la extensión):

```
scripts/arch/
├── verify.mjs             # Runner: ejecuta los checks/<slug>.<ext>
└── checks/
    ├── testing.mjs        # UN archivo por ESTÁNDAR (nombre = slug del estándar en docs/standards/)
    └── frontend.mjs       # Dentro, un chequeo por CR con su trazabilidad (CR-XXX en salida y comentarios)
```

- **`scripts/arch/verify.<ext>`** — el runner. Sin argumentos ejecuta **todos** los estándares
  (p. ej. `node scripts/arch/verify.mjs`, `python scripts/arch/verify.py`); con argumento, **solo** el
  estándar indicado (`node scripts/arch/verify.mjs testing`, `python scripts/arch/verify.py testing`)
  — un slug sin check registrado es un error. Reenvía la salida de cada check, imprime un resumen
  (criterios `PASS`/`WARN`/`FAIL`) y sale con código `0` salvo que algún check salga `≠ 0` (es decir, salvo que algún CR **bloqueante** haya fallado; los `WARN` no
  cambian el código de salida). Apto como gate de CI o local. **Descubre los checks por convención: no
  se edita al añadir validaciones.**
- **`scripts/arch/checks/<slug-estándar>.<ext>`** — las fitness functions de **un estándar** completo
  (p. ej. `testing.mjs` en Node, `testing.py` en Python), un chequeo por cada CR automatizable.
  Contrato del check: imprime una línea de protocolo por criterio
  (`PASS|FAIL|WARN <slug-estándar>/CR-XXX — detalle`) y sale con código `0` si ningún CR bloqueante falló, `≠ 0` si alguno falló. La **trazabilidad al criterio** va en el propio
  chequeo: su referencia `CR-XXX` en la línea de salida y un comentario junto al chequeo. Solo contiene
  chequeos de **script propio** (sin suite específica de arquitectura) y los de auditoría de cableado de
  configuración; una regla que ya expresa una suite dedicada (p. ej. clases ArchUnit) vive en esa suite, no aquí.

Los archivos de referencia de esta convención están en `assets/arch-fitness/` (`verify.mjs`,
`checks/example.mjs.template` y un `README.md` con el contrato) — son la **implementación de referencia
en Node**. **Leerlos antes de crear o modificar el runner.** En un repo Node se copian tal cual
(respetando las rutas); en otro stack se genera el equivalente en ese lenguaje respetando el mismo
contrato, y se copia igualmente el `README.md` adaptando los comandos.

### Cómo registrar una fitness function

Al crear una fitness function seleccionada (sección anterior), registrarla:

1. **Asegurar el runner.** Si `scripts/arch/verify.<ext>` no existe, crearlo: en un repo Node, copiar
   `assets/arch-fitness/verify.mjs` **y** `assets/arch-fitness/lib/colors.mjs` (creando `scripts/arch/lib/`
   si falta), más el `README.md` de esa carpeta, tal cual — el runner importa `lib/colors.mjs` para la
   salida coloreada de PASS/WARN/FAIL. En otro stack, generar el equivalente en el lenguaje del repo con
   el mismo contrato; ahí colorear es opcional y se resuelve con el mecanismo de color propio de ese
   ecosistema (o se omite) — el contrato es el texto `PASS|FAIL|WARN`, no el color. Crear el directorio
   `scripts/arch/checks/` si falta. Si el runner ya existe, no tocarlo — descubre los checks solo.
2. **Añadir el chequeo al archivo de su estándar** (solo si el mecanismo es `Script propio`; con una suite
   o herramienta dedicada este paso y el runner no aplican). Si `scripts/arch/checks/<slug-estándar>.<ext>` ya
   existe, añadir dentro el bloque del CR (comentario de trazabilidad + `check('CR-XXX', …)` con el
   comando acotado confirmado). Si no, crearlo a partir de
   `assets/arch-fitness/checks/example.mjs.template` (o el equivalente del stack), renombrándolo al slug
   del estándar y reemplazando el chequeo de ejemplo por el real. El `Enfoque` del CR se pasa como
   argumento del chequeo (`'bloqueante'` / `'warning'`), no en el nombre del archivo.
3. **Cablear las tareas `test:arch` y `test:all`.** Se hace **solo si el repo ya tiene un mecanismo de
   tareas con nombre** — scripts de `package.json` o `composer.json`, targets de `Makefile`/`justfile`,
   tareas de Gradle, entornos de `tox`/`nox`, etc. Si no lo tiene (p. ej. Maven, Go, Rust o .NET sin
   `Makefile` ni equivalente), **no introducir uno solo para esto**: el runner queda como comando único
   y este paso se omite. Los pipelines de CI no se tocan en este paso: si conviene enganchar el runner
   al CI, se le sugiere al usuario en la confirmación final.

   Cuando hay mecanismo, crear dos tareas que solo **invocan** (no duplican lógica):

   - **`test:arch`** — llama al runner. El nombre es fijo en cualquier stack, para que todas las
     tareas de pruebas del repo compartan el prefijo `test` (`test`, `test:it`, `test:e2e`,
     `test:arch`…); nunca `arch`, `verify:arch` ni otra variante. Solo cambia el **separador**, según
     lo que el mecanismo admita: `test:arch` donde `:` es válido (npm/pnpm/yarn, Composer),
     `test-arch` donde no lo es (`Makefile`, `just`, `tox`/`nox`), `testArch` en Gradle. Si las tareas
     de pruebas que el repo ya tiene usan otro separador válido, seguir el del repo.
   - **`test:all`** (`test-all` / `testAll` con el mismo criterio) — el compuesto que ejecuta **todas
     las suites de pruebas** del repo, con corte al primer fallo. Lo forman la tarea `test`, cada
     tarea `test:<suite>` que ya exista y `test:arch`. No son suites y quedan fuera: las variantes de
     ejecución de una misma suite (`test:watch`, `test:coverage`, `test:debug`, `test:ui`…) y el
     propio `test:all`. Ante una tarea `test:<algo>` que no se sepa si es suite o variante,
     **preguntar al usuario**. No inventar suites que el repo no tiene.
     - **Si no existe:** crearlo con `test` primero, luego las demás suites en el orden en que
       aparecen en el manifiesto, y `test:arch` al final.
     - **Si ya existe:** añadir al final `test:arch` (y cualquier suite que le falte), sin reordenar ni
       quitar lo que ya tenía.

   | Mecanismo | `test:arch` | `test:all` |
   |---|---|---|
   | `package.json` | `"test:arch": "node scripts/arch/verify.mjs"` | `"test:all": "npm run test && npm run test:it && npm run test:arch"` (con el gestor del repo: `npm`/`pnpm`/`yarn`) |
   | `composer.json` | `"test:arch": "php scripts/arch/verify.php"` | `"test:all": ["@test", "@test:it", "@test:arch"]` |
   | `Makefile` | target `test-arch` cuya receta es `python scripts/arch/verify.py` | `test-all: test test-it test-arch` |
   | Gradle | tarea `testArch` de tipo `Exec` que lanza el runner | tarea `testAll` con `dependsOn` de `test`, las demás suites y `testArch` |

   **Si el repo ya tiene un alias del runner con otro nombre** (p. ej. `arch`): proponer al usuario
   renombrarlo a `test:arch` y actualizar sus referencias (CI, README); no dejar dos alias.

   `test:all` es un atajo **para personas y CI**. Los skills del plugin no lo usan para resolver
   checks: `quality-check` y `arch-audit` ejecutan el runner directamente y cada suite por su propia
   tarea.
4. **No ejecutar** el runner ni el check por iniciativa propia si requiere instalar dependencias o
   correr suites pesadas; ofrecer el comando acotado y dejar que el usuario decida.

> **El stack manda.** El runner y los checks se ejecutan con el runtime que el proyecto ya usa — no se
> introducen pares de scripts por sistema operativo ni un lenguaje ajeno al repo. Un solo archivo por
> estándar y un solo runner: la trazabilidad fina (por criterio) vive dentro del archivo, en las líneas
> de protocolo y los comentarios de cada chequeo.
