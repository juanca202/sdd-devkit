# Planes y suites de prueba

Referencia de `test-define`. Cuándo se crea un **plan de pruebas** (`TP-XXX`), cómo se asigna cada
`TC-XXX` a un plan y a una o varias **suites**, cómo queda escrito y cómo se refleja en el gestor de
proyectos.

## El modelo

- **Plan** — agrupa las suites de un alcance de prueba (una entrega, un ciclo, el proyecto entero). Cada
  caso pertenece a **un** plan.
- **Suite** — conjunto de casos **dentro de un plan**. Las suites cuelgan **directamente del plan**, no unas
  de otras, de modo que una misma suite (p. ej. «Regresión») reúne casos de varias historias.
- **Un caso puede estar en varias suites** del mismo plan (p. ej. «Smoke» y «Regresión»).

Plan y suites son organización: no cambian la cobertura (cada caso sigue trazando a su `criterion`) ni el
identificador del caso.

## Dónde se escriben: el archivo `TP-XXX`

Cada plan es **un archivo** en `<changesPath>/test-plans/TP-XXX-[slug].md`, con la plantilla
[`assets/test-plan-template.md`](../assets/test-plan-template.md). Lista sus suites y, en la tabla «Casos de
prueba», cada caso con la o las suites a las que pertenece. Es la **única fuente local** de la pertenencia:
el TC no lleva `plan` ni `suites` en su frontmatter, y el índice `test-cases/README.md` no tiene columnas
para ellos.

- **Numeración:** `TP-XXX` es un secuencial global de tres dígitos sobre `<changesPath>/test-plans/` (reglas
  comunes en [`${PLUGIN_ROOT}/references/artifacts.md`](../../../references/artifacts.md)). Con gestor de
  proyectos el número sigue siendo local; el id del Test Plan va en `work_item`.
- **Slug:** el nombre del plan en kebab-case (`Release 2.4` → `TP-003-release-2-4.md`).
- **Un plan, un archivo.** Antes de crear, leer los `TP-*.md` de la carpeta y buscar uno cuyo `name` coincida
  con el plan resuelto: si existe, se **actualiza** (filas nuevas, suites nuevas, `updated`); si no, se crea
  con el siguiente número. Crear la carpeta `test-plans/` si no existe.
- **Filas:** una por caso, con su enlace (relativo a `test-plans/`), el título, el artefacto padre, el
  criterio, la prioridad y las suites separadas por ` · `. Como `TC-XXX` se numera por artefacto padre, la
  columna del padre es la que distingue dos `TC-001` de historias distintas. Ordenar por padre y luego por TC.
- **Columna «Casos» de la tabla de suites:** el número de filas que la citan; se recalcula en cada corrida.
- **Enlace de vuelta:** el índice `test-cases/README.md` de cada padre con casos en el plan lleva bajo su
  tabla la línea `Planes de prueba:` con el enlace al `TP-XXX` (ver
  [`writing-test-cases.md`](writing-test-cases.md#índice-test-casesreadmemd)).


## Cuándo se resuelven

**En toda corrida de creación** (Pasos 1-5 de `SKILL.md`): cada TC nuevo queda en un plan y en al menos
una suite, y el `TP-XXX` se crea o se actualiza en el Paso 4. Tres momentos, cada uno con su regla:

| Qué | Cuándo | Cómo |
|-----|--------|------|
| **Plan** | Paso 2 (entrevista) | Se **infiere del requerimiento**; si no se puede, se **pide** |
| **Suites del plan** | Paso 2 (entrevista) | Se **piden** al usuario y se crean las que nombre |
| **Suites de cada caso** | Paso 3, al redactar cada TC | Se **infieren**; el usuario las corrige después si quiere |

Antes de nada, **conocer lo que ya existe**: los `TP-*.md` de `<changesPath>/test-plans/` (su `name`, su
alcance y sus suites) y, con la integración activa, los Test Plans y Test Suites del gestor.

`sync` sigue su propia regla: el plan y las suites se leen del gestor (ver [En el gestor de
proyectos](#en-el-gestor-de-proyectos)). El flujo de actualización de un TC no los toca salvo que el
usuario lo pida ([Cambios posteriores](#cambios-posteriores)).

### 1. El plan: inferido del requerimiento o pedido

1. **Lo que indique el usuario manda**: el modificador `plan "<nombre>"` o lo que diga en la conversación.
   Si no existe, se crea.
2. **Si no lo indica, inferirlo del requerimiento**, en este orden, quedándose con el primero que aplique:

   | El artefacto… | Plan |
   |---------------|------|
   | Ya tiene casos en un `TP-XXX` (sus TC figuran en la tabla de un plan) | Ese plan |
   | Es un `RQ-XXX`, `PRD-XXX` o `SRS-XXX` | El plan con su identificador y título (`SRS-003: Pagos`) |
   | Deriva de un `RQ`/`PRD`/`SRS` (lo declara su `README.md` o su frontmatter) | El plan de ese requerimiento: el `TP-XXX` existente cuyo `name` o «Alcance» lo cita, o uno nuevo con su identificador y título |
   | Declara una entrega, versión o iteración | El `TP-XXX` existente cuyo `name` la nombra, o uno nuevo con ese nombre |

   Un plan inferido **no se pregunta**: se aplica y se muestra en la entrevista y en el resumen («Plan:
   `SRS-003: Pagos` (inferido del requerimiento de origen)»), de modo que el usuario pueda cambiarlo.
3. **Si no se puede inferir, pedirlo** en la tanda de la entrevista, mostrando los planes existentes y
   proponiendo el nombre del proyecto (con gestor, el `project` resuelto) como opción por defecto.
   Con `createDetailsMode: never` no se pregunta: se usa el nombre del proyecto, **anotado como supuesto**.

### 2. Las suites: se piden y se crean

**Siempre se pide al usuario qué suites tiene el plan**, en la misma tanda de la entrevista, salvo que las
haya dado con el modificador `suites "<a>, <b>"` o en la conversación:

- Mostrar las suites que el plan ya tiene (de su `TP-XXX` y, con gestor, del Test Plan) y proponer las que
  falten para este artefacto: como mínimo, una suite con el **título del artefacto padre**
  (`US-003: Endpoint de autenticación`); además, si encaja, suites habituales como «Smoke» o «Regresión».
- El usuario elige las existentes que se usan, acepta o descarta las propuestas y nombra las nuevas. Puede
  decir, para cada suite, **qué casos reúne** («Smoke: solo los críticos del flujo principal»); esa regla se
  guarda en la columna «Descripción» de la tabla de suites y guía la inferencia del paso 3.
- Se **crean** las suites que el usuario confirmó y no existían (en el `TP-XXX` y, con gestor, como Test Suite
  bajo la raíz del plan). No se crea ninguna otra.
- Con `createDetailsMode: never` no se pregunta: se usan las suites que ya tenga el plan y, si no tiene
  ninguna, la del título del artefacto padre, **anotado como supuesto**.

### 3. Las suites de cada caso: inferidas al crear el TC

Al redactar cada TC (Paso 3), asignarle **todas** las suites del plan que le correspondan, sin preguntar.
Evaluar cada suite por separado y acumular:

| La suite… | Entra el caso si… |
|-----------|-------------------|
| Tiene una regla en su «Descripción» (la dio el usuario) | Cumple esa regla |
| Nombra el artefacto padre (identificador o título) | Es de ese padre |
| Nombra una entrega, iteración o requerimiento | Su padre declara esa entrega, iteración o requerimiento |
| Nombra un tipo de prueba («API», «E2E», «Contenido», «Manual»…) | Su `test_type` lo incluye |
| Nombra una funcionalidad o módulo («Pagos», «Autenticación») | Su criterio es de esa funcionalidad |
| Es «Smoke» o «Sanity», sin regla propia | Es `Happy Path` con `priority: High` |
| Es «Regresión», sin regla propia | No es `Obsolete` (todos los casos del plan) |

- **Ningún caso queda sin suite.** Si ninguna fila aplica, va a la suite del artefacto padre; si el plan
  no la tiene, a la primera suite confirmada en el paso 2.
- Una suite cuyo nombre no encaja en ninguna fila y no tiene regla **no recibe casos por inferencia**: se
  avisa en el resumen para que el usuario indique cuáles van.
- El resumen del Paso 4 muestra la asignación agrupada por suite (suite → TC), marcando que es inferida.

## Cambios posteriores

El usuario puede pedir **cualquier cambio** de plan o de suites, en la aceptación del Paso 4 (cuenta como
ajuste puntual) o en una invocación posterior («mueve TC-003 de US-003 a Smoke», «quita la suite Sanity»,
«estos casos van al plan Release 2.5»). Se aplica sin repetir el resto del flujo:

| Petición | Qué se edita |
|----------|--------------|
| Añadir o quitar un caso de una suite | Su fila en el `TP-XXX`. Si quitarla lo deja sin suites, preguntar a cuál va |
| Crear una suite | Fila nueva en la tabla «Suites»; si el usuario da una regla, ofrecer aplicarla a los casos existentes del plan |
| Renombrar una suite | Su fila y todas las filas de casos que la citan |
| Eliminar una suite | Su fila; los casos que solo estaban en ella se reasignan (preguntar a cuál) |
| Mover casos a otro plan | Sacar las filas del `TP-XXX` de origen y añadirlas al de destino (crearlo si no existe); actualizar la línea `Planes de prueba:` de los índices afectados |
| Renombrar el plan | `name`, título del `TP-XXX` y slug del archivo (el número no cambia) |

En cada cambio se recalcula la columna «Casos» y `updated`. Con gestor de proyectos, el mismo cambio se
propone en el tracker (mover el caso entre suites/ciclos/conjuntos, crear o renombrar la suite o el plan) y se
aplica tras confirmación; si no se confirma, queda solo en local y aparecerá en el diff del próximo `sync`.

## En el gestor de proyectos

Un mismo `TC-XXX` local debe producir **lo mismo** en Azure DevOps y en Jira: el mismo título, los mismos
pasos, el mismo plan y las mismas suites. Cada herramienta nombra las cosas a su manera, pero el flujo es
uno solo —listar lo existente, resolver, reutilizar o crear lo que el usuario confirmó, crear el caso,
añadirlo a cada suite y escribir el `TP-XXX`— y la referencia de cada herramienta solo dice **con qué
objeto** se hace:

| Concepto del TC / `TP-XXX` | Azure DevOps | Jira con Zephyr | Jira con casos como issues (Xray u otra app) |
|----------------------------|--------------|-----------------|-----------------------------------------------|
| **Título** (resumen GWT) | `System.Title` | Nombre del caso | `summary` |
| **Pasos de ejecución** (acción + resultado esperado, uno a uno) | `Microsoft.VSTS.TCM.Steps` | Guion paso a paso | Campo de pasos de la app |
| **Precondiciones** · **datos de prueba** · **prioridad** | Sus campos, o la descripción | Precondición, datos del paso, prioridad | Sus campos, o la descripción |
| **Plan** (`TP-XXX`; `work_item` del plan) | Test Plan | Test Plan de Zephyr | Issue de tipo plan de pruebas (p. ej. `Test Plan`) |
| **Suite** (fila de la tabla «Suites») | Test Suite bajo la raíz del plan | **Ciclo de prueba** enlazado al plan | Issue de tipo conjunto de pruebas (p. ej. `Test Set`), asociado al plan |
| **Pertenencia a varias suites** | El caso se añade a cada suite | El caso se añade a cada ciclo | El caso se asocia a cada conjunto |
| **Vínculo con el artefacto padre** | Relación «Tests» / «Tested By» | Enlace de trazabilidad al issue | Vínculo `tests` |

- **Lo que una herramienta no tiene, se degrada igual en todas**, y solo ese concepto: sin planes, el plan
  queda solo en el `TP-XXX` local; sin suites (o si la conexión no expone la operación), cada suite va como
  **etiqueta** del caso; sin campo de pasos, los pasos van en la descripción como tabla. Se avisa una vez,
  diciendo qué concepto no se pudo reflejar y por qué; el resto se crea con normalidad.
- **Nunca se degrada por comodidad**: si la herramienta tiene planes, suites y pasos, se usan. No vale
  dejar las suites como etiquetas o los pasos en la descripción cuando el objeto propio existe y la
  conexión lo permite.
- **Solo organización, nunca ejecución**: añadir un caso a una suite no registra resultados. En las
  herramientas donde la pertenencia se representa con una ejecución pendiente (Zephyr), se crea **sin
  resultado**; este skill no marca casos como pasados o fallidos.
- **Reutilizar siempre lo existente**: buscar por nombre antes de crear, tanto en el gestor como en `test-plans/`.
- **Al sincronizar (`sync`)**, el plan y las suites se **leen del gestor** y se escriben en el `TP-XXX` del
  plan (creándolo si no existe); si el usuario los cambió en local, la diferencia aparece en el diff y solo
  sube con `push`. El TC local **no** recibe `plan` ni `suites` en su frontmatter.

## Formato anterior: `plan` / `suites` en el TC

Si al leer los TC del artefacto (o su índice) aparecen las claves `plan` / `suites` en el frontmatter, o
columnas **Plan** / **Suites** en `test-cases/README.md`, **no migrar aquí**: parar y derivar a
`/plugin-migrate` (familia 15 de
[`${PLUGIN_ROOT}/skills/plugin-migrate/references/migrations.md`](../../plugin-migrate/references/migrations.md)).
Ese skill crea o actualiza los `TP-XXX` y quita las claves/columnas obsoletas. Este skill solo trabaja con
la estructura vigente.

## Lo que no se hace

- Escribir `plan` o `suites` en el frontmatter del TC, o añadir columnas de plan o suites al índice `test-cases/README.md`.
- Migrar TCs con `plan`/`suites` en el frontmatter por cuenta propia — eso es de `/plugin-migrate`.
- Dejar un TC nuevo sin plan o sin suite.
- Preguntar el plan cuando se puede inferir del requerimiento, o no preguntar las suites (salvo con `createDetailsMode: never` o si ya vinieron en la invocación).
- Preguntar caso por caso a qué suite va: se infiere y el usuario corrige después.
- Crear una suite que el usuario no confirmó, fuera de la inicial con `createDetailsMode: never`.
- Crear un segundo `TP-XXX` para un plan que ya tiene archivo.
- Guardar un plan o una suite «por defecto» en `settings.json`.
- Anidar suites dentro de otras, o crear una suite fuera de su plan.
- Duplicar un caso para que aparezca en dos suites: es una sola fila con dos suites.
- Usar el plan o la suite como criterio de cobertura, o dejar un criterio sin caso porque «no entra en la suite».
