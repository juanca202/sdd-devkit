# Modo planificación (`implementation.scope: none`) — contrato para el catálogo

Referencia transversal del plugin. Se lee **solo** cuando [`implementation.md`](implementation.md) resolvió
`scope = none`.

Un proyecto con `scope: none` **solo especifica**: requerimientos, historias de usuario, casos de
prueba, diseño, investigación y decisiones de arquitectura. La implementación ocurre en otro lugar, con otras
herramientas o por otro equipo, y queda fuera de este proyecto. La regla general es una sola — **aquí no se
implementa, no se versiona código ni se cierra trabajo: el ciclo termina cuando el artefacto queda `Ready`** —
y la aplican los siete skills que forman el modo:

| Skill | En modo planificación |
|---|---|
| `harness-manage` | **Punto de entrada.** Crea `.sdd-devkit/settings.json` con `"scope": "none"` y el `AGENTS.md` de la raíz, sin repositorio ni stack instalado; es el único que modifica ambos después ([`harness.md`](harness.md)). |
| `requirement-refine` | Los tres tipos (`RQ`, `PRD`, `SRS`) están disponibles. Al cerrar ofrece solo `work-define` y `test-define`. La sección de repositorios de un SRS se documenta como dato; **no se verifica su harness ni se ofrece `arch-init`**. |
| `work-define` | Crea o sincroniza `US-XXX` con sus `AC-XXX`. **No crea ni sugiere `TK-XXX`** (las tareas técnicas solo existen con `scope: code`) ni ofrece `work-plan`: al quedar `Ready`, el handoff es `test-define` (según `testCases.createMode`) y `design-define` si la historia toca UI. `repositories` no se pregunta: se toma del requerimiento de origen o, si no lo declara, se pobla con el nombre del propio proyecto. |
| `test-define` | Diseña los `TC-XXX` con los **seis** tipos de prueba disponibles (declaran la intención de diseño para quien implemente). Al cerrar no sugiere `work-implement` ni `coverage-verify`. |
| `design-define` | Diseña con normalidad (wireframes, modelos, APIs, flujos): es parte de la especificación. No ofrece ni invoca `work-plan`. |
| `work-research` | Investiga con normalidad; el entregable es el documento de investigación o el dossier. Ningún flujo termina en `work-plan` ni en `work-implement`: los handoffs son `work-define`, `requirement-refine` y `arch-manage`. Los flujos que leen código solo aplican si ese código es accesible, y nunca lo modifican. |
| `arch-manage` | Registra las **decisiones de arquitectura del sistema que se especifica** (arquitectura objetivo). No crea fitness functions ni instala dependencias: no hay código que verificar. Es el dueño de los índices: los crea con el primer documento y enlaza cada uno en `AGENTS.md`. |

El resto del catálogo —`arch-init`, `arch-discover`, `arch-audit`, `work-plan`, `work-implement`,
`quality-check`, `code-review`, `coverage-verify`, `work-integrate`, `pr-create`, `git-commit`— **no forma
parte del modo** y puede no estar disponible en la instalación. Reglas comunes:

- **Siguientes pasos.** Un skill del modo solo ofrece, sugiere o invoca **otros skills del modo**. Donde su
  flujo habitual propondría uno de los excluidos, esa opción se omite sin nombrarla; si era la única, el
  skill cierra con su resultado y no pregunta por el siguiente paso.
- **Configuración.** Donde el flujo habitual sugeriría `/arch-init` (falta `settings.json` o `AGENTS.md`), se
  sugiere `/harness-manage`. Ningún skill escribe esos archivos por su cuenta.
- **Otros repositorios.** Los repositorios donde se implementará son un dato de la especificación: no se
  clonan, no se verifica su harness y no se crean artefactos en ellos.
- **Git.** Ningún skill crea ramas, commits ni PR. Si el proyecto es un repositorio git, versionarlo es
  cosa del usuario.
- **Lo que este proyecto no decide.** Si una tarea solo puede completarse implementando o ejecutando algo
  (correr pruebas, medir cobertura, verificar un build), **parar** y decir que ese paso ocurre donde se
  implementa; lo que sí queda aquí es la especificación que ese paso necesita.

> **Sin `settings.json`, el modo no existe.** `scope` vale `code` por defecto: un proyecto de planificación
> debe pasar primero por `/harness-manage init planning`. Como red de seguridad independiente del archivo,
> la regla de [`asking.md`](asking.md#skills-que-se-ofrecen-como-siguiente-paso) impide ofrecer un skill que
> la sesión no expone.

## Detalle por skill

Leer solo el apartado del skill en curso.

### `arch-manage`

**Proyecto solo de planificación (`implementation.scope: none`).** Los ADRs y estándares registran las **decisiones de arquitectura del sistema que se especifica** (arquitectura objetivo); en este proyecto no hay código que las implemente. En consecuencia **no se crean fitness functions ni se instalan dependencias** (pasos 7 y 8 del flujo de creación): cada criterio de cumplimiento queda con `Implementación: Pending`, y se anota. No se delega en `arch-audit` ni en `arch-discover`.

### `design-define`

**Proyecto solo de planificación (`implementation.scope: none`): este skill diseña con normalidad.** Wireframes, modelos, APIs y flujos son parte de la especificación. Lo que cambia es el cierre: no se ofrece ni se invoca `work-plan` ni ningún skill de implementación; el diseño queda como referencia de la US o del requerimiento.

### `work-research`

**Proyecto solo de planificación (`implementation.scope: none`).** Los flujos de investigación funcionan igual, pero ninguno termina en `work-plan` ni en `work-implement`: el entregable es el documento de investigación (o el dossier, en *Analizar issue*), y los únicos handoffs son `work-define`, `requirement-refine` y `arch-manage`. Los flujos que leen código (*Analizar legado*, *Analizar issue*, *Analizar migración*) solo aplican si ese código es accesible desde este proyecto, y nunca crean ramas ni lo modifican.

### `work-define`

**Proyecto solo de planificación (`implementation.scope: none`).** La US se especifica aquí y se implementa fuera de este proyecto. **No se crean ni se sugieren `TK-XXX`** (las tareas técnicas solo existen con `scope: code`) y `work-plan` no aparece como opción: al quedar `Ready`, el handoff es `test-define` (según `testCases.createMode`) y, si la US toca UI, `design-define` como siempre. La clave `repositories` **no se pregunta**: se toma del requerimiento de origen si lo declara y, si no, se pobla con el nombre del propio proyecto; la fila **Repositorios definidos** del DoR queda `Met`. No se verifica el harness de ningún repositorio ni se ofrece `/arch-init`.
