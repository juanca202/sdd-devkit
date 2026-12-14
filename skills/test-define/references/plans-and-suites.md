# Planes y suites de prueba

Referencia de `test-define`. Cómo se asigna cada `TC-XXX` a un **plan de pruebas** y a una o varias
**suites**, cómo queda en el caso y en el índice, y cómo se refleja en el gestor de proyectos.

## El modelo

- **Plan** — agrupa las suites de un alcance de prueba (una entrega, un ciclo, el proyecto entero). Cada
  caso pertenece a **un** plan.
- **Suite** — conjunto de casos **dentro de un plan**. Las suites cuelgan **directamente del plan**, no unas
  de otras, de modo que una misma suite (p. ej. «Regresión») reúne casos de varias historias.
- **Un caso puede estar en varias suites** del mismo plan (p. ej. «Smoke» y «Regresión»).

En el frontmatter del TC: `plan: "<nombre>"` y `suites: ["<suite>", …]`, con los nombres **tal como los
escribe el usuario o existen en el gestor**. Son organización: no cambian la cobertura (cada caso sigue
trazando a su `criterion`) ni el identificador del caso.

**No hay plan ni suite por defecto guardados en la configuración.** Se resuelven en cada corrida, con las
reglas de abajo.

## Cómo se resuelven

Antes de asignar nada, **conocer lo que ya existe**: los planes y suites del gestor de proyectos (con la
integración activa) y los que ya figuran en el índice `test-cases/README.md` del artefacto padre.

1. **Lo que indique el usuario manda.** En la invocación (`plan "Release 2.4"`, `suites "Smoke, Regresión"`),
   en la entrevista o en una regla de reparto («los casos de prioridad alta van además a Smoke»). Un plan o
   una suite que el usuario nombra y **no existe, se crea**.
2. **Si no lo indica y solo hay una opción**, se usa: un único plan existente; una única suite que
   corresponda al artefacto padre.
3. **Si hay varios planes o suites, inferir por el nombre** cuando este señala de forma inequívoca a qué
   pertenece el caso:

   | El nombre del plan o de la suite nombra… | Se asigna cuando… |
   |-------------------------------------------|-------------------|
   | El artefacto padre (su identificador o su título) | El caso es de ese padre |
   | La entrega, iteración o requerimiento | El padre declara esa entrega, iteración o requerimiento de origen |
   | Un tipo de prueba («API», «E2E», «Contenido», «Manual»…) | El `test_type` del caso lo incluye |
   | Una funcionalidad o módulo («Pagos», «Autenticación») | El criterio del caso es de esa funcionalidad |
   | Un alcance de ejecución («Smoke», «Regresión», «Sanity») | **No se infiere** qué casos entran: lo dice el usuario, o su regla |

   Un caso puede acabar en varias suites por inferencias distintas (la de su historia y la de su tipo).
4. **Si la inferencia no es clara, preguntar** — una sola tanda para todo el lote, mostrando los planes y
   suites existentes y, por cada grupo de casos, la asignación propuesta. Con
   `createDetailsMode: never` no se pregunta: se aplica lo inferible y, para lo que no lo sea, el valor
   inicial del punto 5, **anotando el supuesto** en Observaciones del TC y en el resumen.
5. **Si no existe ningún plan ni suite** (proyecto nuevo): con gestor de proyectos, se crean los iniciales —
   plan con el **nombre del proyecto** y una suite con el **título del artefacto padre**—; sin gestor, las
   claves `plan` y `suites` se **omiten** salvo que el usuario las indique.

Nunca se crea un plan o una suite por inferencia: solo los que el usuario nombra, o los iniciales del punto 5.

## En el índice

`test-cases/README.md` lleva dos columnas al final de su tabla, copiadas del frontmatter de cada TC:

- **Plan** — el nombre del plan, o `—` si el caso no tiene.
- **Suites** — los nombres separados por ` · `, o `—`.

Al regenerar el índice se actualizan con el resto de columnas. Los skills que leen el índice para calcular
alcance o cobertura no usan estas columnas.

## En el gestor de proyectos: mismo comportamiento en todos

Un mismo `TC-XXX` local debe producir **lo mismo** en Azure DevOps y en Jira: el mismo título, los mismos
pasos, el mismo plan y las mismas suites. Cada herramienta nombra las cosas a su manera, pero el flujo es
uno solo —listar lo existente, resolver, reutilizar o crear lo que el usuario nombró, crear el caso y
añadirlo a cada suite— y la referencia de cada herramienta solo dice **con qué objeto** se hace:

| Concepto del TC | Azure DevOps | Jira con Zephyr | Jira con casos como issues (Xray u otra app) |
|-----------------|--------------|-----------------|-----------------------------------------------|
| **Título** (resumen GWT) | `System.Title` | Nombre del caso | `summary` |
| **Pasos de ejecución** (acción + resultado esperado, uno a uno) | `Microsoft.VSTS.TCM.Steps` | Guion paso a paso | Campo de pasos de la app |
| **Precondiciones** · **datos de prueba** · **prioridad** | Sus campos, o la descripción | Precondición, datos del paso, prioridad | Sus campos, o la descripción |
| **Plan** | Test Plan | Test Plan de Zephyr | Issue de tipo plan de pruebas (p. ej. `Test Plan`) |
| **Suite** | Test Suite bajo la raíz del plan | **Ciclo de prueba** enlazado al plan | Issue de tipo conjunto de pruebas (p. ej. `Test Set`), asociado al plan |
| **Pertenencia a varias suites** | El caso se añade a cada suite | El caso se añade a cada ciclo | El caso se asocia a cada conjunto |
| **Vínculo con el artefacto padre** | Relación «Tests» / «Tested By» | Enlace de trazabilidad al issue | Vínculo `tests` |

- **Lo que una herramienta no tiene, se degrada igual en todas**, y solo ese concepto: sin planes, `plan`
  queda en el TC local; sin suites (o si la conexión no expone la operación), cada suite va como
  **etiqueta** del caso; sin campo de pasos, los pasos van en la descripción como tabla. Se avisa una vez,
  diciendo qué concepto no se pudo reflejar y por qué; el resto se crea con normalidad.
- **Nunca se degrada por comodidad**: si la herramienta tiene planes, suites y pasos, se usan. No vale
  dejar las suites como etiquetas o los pasos en la descripción cuando el objeto propio existe y la
  conexión lo permite.
- **Solo organización, nunca ejecución**: añadir un caso a una suite no registra resultados. En las
  herramientas donde la pertenencia se representa con una ejecución pendiente (Zephyr), se crea **sin
  resultado**; este skill no marca casos como pasados o fallidos.
- **Reutilizar siempre lo existente**: buscar por nombre antes de crear.
- **Al sincronizar (`sync`)**, el plan y las suites se **leen del gestor** y se escriben en el TC; si el
  usuario los cambió en local, la diferencia aparece en el diff y solo sube con `push`.
- **Cambiar la asignación de un caso ya creado** (moverlo de plan, añadirlo o quitarlo de una suite) es
  una actualización: se edita el frontmatter, se regenera el índice y, con gestor, se aplica con `push`.

## Lo que no se hace

- Guardar un plan o una suite «por defecto» en `settings.json`.
- Crear un plan o una suite que el usuario no nombró, fuera de los iniciales de un proyecto sin ninguno.
- Decidir por cuenta propia qué casos son «Smoke», «Regresión» o cualquier otro alcance de ejecución.
- Anidar suites dentro de otras, o crear una suite fuera de su plan.
- Duplicar un caso para que aparezca en dos suites: es un solo caso con dos suites.
- Usar el plan o la suite como criterio de cobertura, o dejar un criterio sin caso porque «no entra en la suite».
