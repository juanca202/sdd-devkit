# Topología del proyecto: repo único vs. multi-repo

Leer esta referencia en el **Paso 1.0** de `SKILL.md`, antes de decidir si hace falta crear un repositorio
de especificaciones. Define también cómo cambian los Pasos 1.2, 1.3, 2, 3, 4 y 5.2 cuando la solución
abarca más de un repositorio.

## 1. Determinar la topología

Preguntar es la regla, no la excepción: a diferencia de la clasificación de situación (§ 2 de
`stack-detection.md`), aquí no hay señales de código que inferir con confianza — la topología depende de
cómo el usuario organiza sus repositorios, no de lo que hay en el directorio actual. Antes de preguntar,
sí vale la pena revisar el contexto ya disponible (la descripción de la necesidad si el usuario ya la dio,
o varios directorios hermanos con su propio `.git` junto al punto de invocación) para **prellenar** la
pregunta, no para saltarla en silencio.

**Si `/arch-init` recibió URLs como argumento, no preguntar**: una URL → Monorepo, dos o más → Multirepo
(ver *Argumentos de entrada* en `SKILL.md`). En cualquier otro caso, preguntar con la herramienta de
preguntas estructuradas: *"¿Qué topología de repositorios tiene esta solución?"* — opciones, **con estas etiquetas exactas**: `Monorepo (Repositorio único)` /
`Multirepo (Múltiples repositorios + repositorio de especificaciones)`.

- **Monorepo** → sin cambios de comportamiento. Continuar en el Paso 1.1 tal cual, sobre el directorio
  desde el que se invocó el skill. El resto de esta referencia no aplica.
- **Multirepo** → seguir con § 2. El resto del flujo (Pasos 1.1 en adelante) pasa a operar sobre el
  **repositorio de especificaciones**, no sobre el directorio de invocación.

## 2. Crear el repositorio de especificaciones

El repositorio de especificaciones es el **proyecto principal** en una solución multi-repo: es la raíz que
recibe el artefacto que es **único** en toda la solución (`.sdd-devkit/settings.json`)
y actúa como **padre** del resto de repositorios, agregados como submódulos en su raíz. `AGENTS.md` y
`README.md` **no** son únicos — cada submódulo recibe su propia copia; ver § 4.

Este repositorio es, por definición, **"Solo specs"** (`stack-detection.md § 2`): no tiene ni va a tener
código de aplicación propio — es harness y documentación. Esa clasificación no se le pregunta ni se evalúa,
es automática, y trae dos consecuencias que se aplican en todo lo que sigue: nunca pasa por el Paso 2
(conseguir stack) ni por el Paso 4 (candidatos de arquitectura / compuerta de calidad) para sí mismo, y
**nunca recibe sus propios** `docs/adr/README.md` ni `docs/standards/README.md` — ver § 6. Un submódulo, en
cambio, sí puede resultar "Solo specs" en su propio Paso 1.2 (p. ej. un submódulo que solo contiene
documentación) — ahí no es automático, se clasifica igual que cualquier repo único.

### 2.1 Nombre y ubicación

Proponer un nombre y una ubicación por defecto, y confirmarlos con el usuario (no inventar en silencio, no
abrir una pregunta de texto libre si una propuesta concreta basta):

- **Nombre por defecto:** `<nombre-de-la-solución>-specs` — el nombre de la solución sale de lo que el
  usuario ya haya descrito; si no hay nada, preguntarlo como parte de la misma tanda.
- **Ubicación por defecto:** carpeta hermana al directorio desde el que se invocó el skill (mismo nivel),
  salvo que ese directorio ya esté vacío y pensado para contener todo — en ese caso, usarlo directamente
  como raíz del repo de especificaciones en vez de crear una carpeta hermana.

Preguntar: *"¿Uso `<nombre-propuesto>` en `<ubicación-propuesta>` para el repo de especificaciones?"* —
opciones `Sí, usar esa propuesta` / `Prefiero otro nombre o ubicación` (texto libre si elige esta opción).

### 2.2 Inicializar

- Si la ruta propuesta (o la que dio el usuario) **no existe todavía**: crear el directorio y `git init`
  ahí, igual que el Paso 1.1 haría sobre un repo único.
- Si el usuario indica que el repo de especificaciones **ya existe** (lo creó de antemano, con o sin
  contenido): usarlo tal cual, sin reinicializar ni tocar su configuración existente — mismo criterio que
  el Paso 1.1 aplica a un repo único ya existente.

A partir de aquí, este repositorio es "la raíz principal" para el resto del flujo: el Paso 1.1 (si hizo
falta `git init`) ya quedó resuelto por este mismo paso: no se repite.

### 2.3 Identificar cada repositorio adicional

**Repositorios que vinieron como argumento de `/arch-init`** (`base <url>` / `existing <url>`, ver
*Argumentos de entrada* en `SKILL.md`): cada uno ya es un submódulo con opción y URL decididas —
`existing` ≡ *Ya existe*, `base` ≡ *Parte de un proyecto base* — así que **no** pasan por la pregunta de
abajo. Para ellos se pide, en una sola tanda: el **nombre** de cada submódulo (proponer el del remoto), su
**rol** en la solución y, una única vez, si hay **más repositorios** que crear desde cero. Una URL que
llegó sin indicador sí pasa por la pregunta, con la URL ya conocida.

Por cada repositorio restante que la solución vaya a usar (además del de especificaciones), preguntar —
agrupando todos en la misma tanda si son varios — si **ya existe o hay que crearlo**, mismo patrón que usa
el resto del catálogo para esta distinción (p. ej. `/requirement-refine` con "nuevo o existente"):

*"¿El repositorio `<nombre>` ya existe (local o remoto), parte de un proyecto base, o hay que crearlo
desde cero?"* — opciones `Ya existe` / `Parte de un proyecto base` / `Hay que crearlo`.

- **Ya existe** → la referencia dada **es el repo del proyecto**: pedir una URL remota, o una ruta local
  si ya está clonado en otro lugar del disco (texto libre), y usarlo tal cual. Aprovechar la misma
  respuesta para capturar, en una frase, el **rol de ese repositorio** dentro de la solución (p. ej.
  "el backend de pedidos") — se reutiliza en el Paso 2 (si aplica) y en la descripción de su `README.md`
  (§ 4.3), para no repreguntarlo.
- **Parte de un proyecto base** → pedir la URL o ruta del **proyecto base** (plantilla, starter, semilla
  corporativa). Ese repositorio **no es** el repo del proyecto, solo su punto de partida: el repo del
  proyecto se crea a partir de él y el base queda como remote **`upstream`**, para poder traer sus
  actualizaciones futuras (`git fetch upstream`) sin confundir ambos repos. Capturar igual el rol del
  repositorio, por la misma razón.
- **Hay que crearlo** → no pedir nada más aquí; se crea vacío en el paso siguiente. Capturar igual el rol
  que va a cumplir, por la misma razón.

### 2.4 Agregar los submódulos

Para cada repositorio, desde la raíz del repo de especificaciones:

| Caso | Comandos |
| ---- | -------- |
| Ya existe, con URL remota | `git submodule add <url> <nombre>` |
| Ya existe, solo local (sin remoto todavía) | `git submodule add <ruta-local-o-relativa> <nombre>` — advertir que otros clones del repo de especificaciones no podrán descargar este submódulo hasta que se le agregue un remoto y se actualice con `git submodule set-url <nombre> <url>` |
| Parte de un proyecto base | `git clone <url-base> <nombre> && git -C <nombre> remote rename origin upstream` — el base queda como remote `upstream`, no como `origin`: el repo del proyecto es nuevo y su `origin` se agrega cuando exista su remoto propio (`git remote add origin <url>`). Luego `git submodule add <ruta-relativa> <nombre>` desde la raíz del repo de especificaciones — misma advertencia sobre remoto pendiente que el caso anterior |
| Hay que crearlo | `mkdir <nombre> && cd <nombre> && git init` para crear el repo vacío, luego `git submodule add <ruta-relativa> <nombre>` desde la raíz del repo de especificaciones — misma advertencia sobre remoto pendiente que el caso anterior |

Al terminar con todos, ejecutar `git submodule status` y confirmar al usuario la lista de submódulos
registrados antes de seguir. No hacer commit de `.gitmodules` ni de los submódulos — igual que el resto
del harness, el primer commit queda para `git-commit` a pedido del usuario.

## 3. Cómo cambian los pasos siguientes

El repositorio de especificaciones **no tiene código de aplicación propio** — así que nunca pasa por
clasificación de situación ni por detección/consecución de stack. Esos pasos aplican a cada **submódulo**,
uno por uno:

| Paso | Repo único | Multi-repo |
| ---- | ---------- | ---------- |
| 1.1 Repositorio git | Sobre el directorio de invocación | Ya resuelto en el § 2.2 de esta referencia; no se repite |
| 1.2 Clasificar la situación | Una vez | **Una vez por cada submódulo** — cada uno puede quedar en una situación distinta (uno "con implementación", otro "sin código", otro "Solo specs"), nunca en el repo de especificaciones (siempre "Solo specs", automático) |
| 1.3 Detectar el stack | Una vez | **Una vez por cada submódulo**, sobre su propia raíz (salvo que ese submódulo sea "Solo specs") |
| 2 (conseguir el stack) | Si 1.2 dio "sin código" | **Por cada submódulo** que 1.2 haya clasificado "sin código" (nunca si dio "Solo specs") — si son varios a la vez, agrupar sus preguntas del 2.1 en una sola tanda (una sub-pregunta por submódulo), no una tanda por submódulo. Si al identificar el repositorio en el § 2.3 el usuario ya describió su rol (p. ej. "este va a ser el backend de pedidos"), usar esa descripción para no repreguntar el 2.1 desde cero — solo completar lo que falte |
| 3 (placeholders del harness) | Sobre el directorio de invocación | `AGENTS.md` y `README.md` se crean **en el repo de especificaciones y en cada submódulo** (§ 4); `.sdd-devkit/settings.json` y `.gitignore` solo en el repo de especificaciones; `docs/adr/README.md` + `docs/standards/README.md` siguen su propia lógica por raíz de arquitectura, **nunca** en el repo de especificaciones ni en un submódulo "Solo specs" (§ 6) |
| 4.1 / 4.2 (candidatos y compuerta de calidad) | Una vez, sobre la raíz principal | **Una vez por cada submódulo que no sea "Solo specs"**, cada uno como su propia raíz de arquitectura — ver § 5. Nunca sobre el repo de especificaciones ni sobre un submódulo "Solo specs" |
| 5.1 (documentar decisiones) | Una corrida de `arch-manage` | **Una corrida por submódulo** — cada uno con su propia serie `ADR-XXX`, igual que cualquier otra raíz de arquitectura (`../../references/artifacts.md#raíz-de-arquitectura-adr-estándares-y-fitness-functions`) |
| 5.2 (stack en `AGENTS.md`) | Un stack, en el único `AGENTS.md` | Cada submódulo escribe su propio stack en su propio `AGENTS.md`; el `AGENTS.md` del repo de especificaciones resume con una tabla que enlaza a cada uno — ver § 7 |

No preguntar la situación ni el stack "para el proyecto" en general cuando es multi-repo: siempre es "para
`<nombre-del-submódulo>`".

## 4. `AGENTS.md` y `README.md`: uno por repositorio

A diferencia de `.sdd-devkit/settings.json` (único, solo en el repo de
especificaciones — § 8), estos dos archivos **no son artefactos únicos de la solución**: cada repositorio
—el de especificaciones y cada submódulo— tiene su propio código, su propio estilo y potencialmente su
propio stack, y un agente que trabaje directamente dentro de un submódulo (sin pasar por el repo de
especificaciones) necesita encontrar ahí sus propias instrucciones. Por eso el Paso 3 los crea **en la raíz
principal y en cada submódulo**, no solo en la raíz principal.

Antes de escribir el `AGENTS.md` de un submódulo, resolver primero para ese submódulo los puntos 2-3 del
Paso 3 (si recibe o no sus propios índices de arquitectura, § 6) — la plantilla de abajo depende de esa
respuesta.

### 4.1 `AGENTS.md` de la raíz principal (repo de especificaciones)

Copiar `${PLUGIN_ROOT}/assets/agents-template.md` tal cual: la plantilla no trae líneas de índices de
arquitectura, y este repositorio —siempre "Solo specs" (§ 1)— nunca las recibirá (§ 6); la fuente
`README.md` queda local. La sección
`# Stack tecnológico` también difiere de un repo único — ver § 7.

### 4.2 `AGENTS.md` de cada submódulo

Copiar `assets/agents-submodule-template.md` (no el de la raíz principal — la sección **Fuentes de
contexto** difiere porque este repositorio hereda las reglas generales y la descripción de la solución
del repo de especificaciones y, salvo que haya recibido índices propios, no tiene su propio `docs/adr/`):

Esas rutas `../` **no son válidas en los dos modos de apertura**. Al copiar la plantilla se escriben para
el caso anidado (submódulo un nivel bajo el repo de especificaciones, que es lo que produce `git submodule
add`). El comentario de cabecera de la plantilla indica al agente cómo resolver si el workspace es otro.
No existe un único `@`-include que apunte al padre y también funcione en un clone directo: el `AGENTS.md` y el
`README.md` de la solución viven solo en el repo de especificaciones.

| Cómo está abierto el repo | Qué hacer con las rutas |
| ------------------------- | ----------------------- |
| **Anidado** — este directorio es submódulo y existe `../.sdd-devkit/settings.json` | Las rutas `../` aplican. `@../AGENTS.md` y `@../README.md` apuntan al padre. |
| **Clone directo** — esta raíz es el worktree git (`git rev-parse --show-toplevel` = este directorio) y **no** existe `../.sdd-devkit/settings.json` | Omitir `@../AGENTS.md` y `@../README.md`; no fallar ni copiar localmente las reglas del padre. Siguen `@README.md` y, si este repo recibió raíz de arquitectura, `@docs/adr/README.md` / `@docs/standards/README.md` locales. Si **no** recibió raíz propia, omitir también esas dos líneas: los índices están en el padre, ausente de este workspace. |
| **Anidado a más de un nivel** (p. ej. `specs/apps/backend/`) | `../` se queda corto. Subir hasta encontrar `.sdd-devkit/settings.json` y escribir esa profundidad (`../../AGENTS.md`, etc.). |

Al **escribir** el archivo en el Paso 3, dejar las rutas `../` del caso anidado a un nivel — es el layout
que crea `git submodule add <url> <nombre>` en la raíz del repo de especificaciones. No generar una
segunda copia de `AGENTS.md` para clone directo: el mismo archivo se commitea y el agente adapta en
lectura según la tabla.

- `@../AGENTS.md` — reglas generales de la solución, en el repo de especificaciones; aplica **solo si está
  anidado**. Las reglas propias de este repositorio van en su `# Reglas generales`, sin copiar las del padre.
- `docs/adr/README.md` / `docs/standards/README.md` — ruta **local** (`docs/adr/README.md`) si este
  submódulo recibió sus propios índices en el Paso 3, puntos 2-3; ruta al **padre**
  (`../docs/adr/README.md` / `../docs/standards/README.md`) si no los recibió (y está anidado).
- `@README.md` — siempre local (§ 4.3); aplica en anidado y en clone directo. En **repo único** es la
  única línea de README (`${PLUGIN_ROOT}/assets/agents-template.md`); no hay padre.
- `@../README.md` — **solo multi-repo**, y solo en el `AGENTS.md` de un submódulo: descripción de la
  solución completa en el repo de especificaciones. No se escribe en el `AGENTS.md` de un repo único ni
  en el del repo de especificaciones (ahí el `@README.md` local ya es esa descripción). En clone directo,
  omitirla igual que `@../AGENTS.md`.

La sección `# Stack tecnológico` de un `AGENTS.md` de submódulo es la **única fuente del stack de ese
repositorio** — mismo formato de un repo único (no la tabla-resumen que usa la raíz principal), y se
completa en el Paso 5.2 de ese mismo submódulo.

### 4.3 `README.md` de cada repositorio

Misma regla que el Paso 3.4 (1-2 párrafos, cerca del inicio, sin plantilla de secciones fija), aplicada por
repositorio:

- **Repo de especificaciones:** describe la solución completa.
- **Cada submódulo:** describe **ese repositorio específico** — su rol dentro de la solución. Si el usuario
  ya lo describió al identificar el repositorio (§ 2.3) o al capturar la necesidad en el Paso 2.1, usar esa
  descripción en vez de volver a preguntar; solo abrir la pregunta abierta del 3.4 si no alcanza para
  redactarla con confianza.

### 4.4 Idempotencia por repositorio

Los criterios de [Idempotencia / reejecución](../SKILL.md#idempotencia--reejecución) y
[3.1 Archivos fuera de formato](../SKILL.md#31-archivos-fuera-de-formato) del `SKILL.md` se aplican **por
repositorio**: un submódulo puede ya tener su propio `AGENTS.md`/`README.md` (escrito a mano o
por otra herramienta) sin que eso diga nada sobre el estado del repo de especificaciones, y viceversa —
comparar cada copia contra la plantilla que le corresponde (`${PLUGIN_ROOT}/assets/agents-template.md` en la raíz,
`agents-submodule-template.md` en cada submódulo). Los hallazgos fuera de formato de todas las copias se
agrupan en la misma mención y se delegan juntos en `/plugin-migrate`.

**`CLAUDE.md` no se crea en ningún repositorio** — ni en la raíz principal ni en un submódulo. Versiones
anteriores de este plugin dejaban ahí un puntero `@AGENTS.md`; ya no. Uno que exista se deja como esté (su
eliminación, cuando es solo el puntero, la ofrece `/plugin-migrate`), y su ausencia nunca hace que el
harness de ese repositorio se considere incompleto.

## 5. Candidatos de arquitectura y compuerta de calidad por submódulo

Repetir `references/adr-candidates.md` y `references/quality-gate.md` completos por cada submódulo, usando
ese submódulo como la `<raíz-arq>` que ambas referencias resuelven. No consolidar los candidatos de
distintos submódulos en una sola lista ni en una sola invocación de `arch-manage`: cada raíz de arquitectura
se documenta y se delega por separado (la nota del Paso 4.1 sobre "pasar la raíz de arquitectura" aplica
una vez por submódulo). El resumen del cierre (Paso 5.3) sí agrega los resultados de
todos los submódulos en un solo reporte para el usuario.

## 6. Índices de arquitectura: todos por defecto, salvo "Solo specs"

**El repositorio de especificaciones nunca recibe `docs/adr/README.md` ni `docs/standards/README.md`
propios** — es "Solo specs" por definición (§ 1), no hay código ahí que una decisión de arquitectura pueda
describir. Esto no se pregunta ni admite opt-in: es automático, sin excepción.

Para los **submódulos**, el Paso 3 de `SKILL.md` pregunta para cuáles (de los que no sean "Solo specs")
crear además sus propios `docs/adr/README.md` + `docs/standards/README.md`. En modo multi-repo esa pregunta
cambia de sentido según el origen del submódulo:

- **Submódulos creados en este mismo Paso 1.0** (la solución multi-repo se está armando ahora) que **no**
  resultaron "Solo specs" en su propio Paso 1.2: crear los índices de arquitectura para **todos** por
  defecto — el Paso 4 les va a generar candidatos de todas formas, así que excluir uno de antemano no tiene
  sentido. Preguntar solo si el usuario quiere **excluir** alguno explícitamente, no para que los
  seleccione uno por uno.
- **Submódulos que ya existían antes de esta corrida** (p. ej. una reejecución de `arch-init` sobre un repo
  de especificaciones que ya tenía submódulos de antes) que no sean "Solo specs": mantener la pregunta
  original de opt-in — para cuáles crear además sus propios índices, sin asumir que todos los quieren.
- **Cualquier submódulo clasificado "Solo specs"** (en cualquiera de los dos casos anteriores): nunca recibe
  índices propios, ni se le pregunta — mismo criterio automático que el repositorio de especificaciones.

Esta decisión se resuelve **antes** de escribir el `AGENTS.md` de cada submódulo (§ 4.2), porque su
sección Fuentes de contexto depende de ella. La **creación** de los índices de las raíces elegidas no la
hace `arch-init`: se delega en `arch-manage` (pista `init-indexes`), dueño de los índices, también antes de
escribir esos `AGENTS.md`.

## 7. Formato del stack en `AGENTS.md` (multi-repo)

Cada repositorio es dueño de su propio stack (§ 4.2), así que el `AGENTS.md` del repo de especificaciones
no repite el detalle — resume con una tabla que enlaza al `AGENTS.md` de cada submódulo:

```markdown
# Stack tecnológico

Repositorio de especificaciones — sin stack de aplicación propio (harness y documentación). Stack de cada
repositorio de la solución:

| Repositorio | Stack | Detalle |
| ------------ | ----- | ------- |
| `<submódulo-1>` | Resumen de una línea (lenguaje/framework principal) | [`<submódulo-1>/AGENTS.md`](<submódulo-1>/AGENTS.md#stack-tecnológico) |
| `<submódulo-2>` | … | [`<submódulo-2>/AGENTS.md`](<submódulo-2>/AGENTS.md#stack-tecnológico) |
```

El `AGENTS.md` de cada submódulo, en cambio, escribe su `# Stack tecnológico` con el mismo detalle que un
repo único (lenguaje, framework, versión, build, testing) — es la fuente real, no un resumen. Un submódulo
clasificado "Solo specs" es la excepción: no tiene stack que escribir, así que su `# Stack tecnológico`
queda en `No aplica — repositorio de solo especificaciones`, igual que un repo único "Solo specs" — la tabla
del repositorio de especificaciones puede seguir enlazándolo, mostrando ese mismo texto como resumen.

## 8. Qué sigue siendo único

- **`.sdd-devkit/settings.json`** vive **solo** en el repo de especificaciones —
  nunca se crea, ni se duplica, dentro de un submódulo. La configuración del plugin es de la
  solución completa, no de un repositorio individual.
- El repositorio de especificaciones es siempre **"Solo specs"** (§ 1): nunca pasa por el Paso 2 ni por el
  Paso 4, y nunca recibe sus propios `docs/adr/README.md` ni `docs/standards/README.md` (§ 6) — esto no
  cambia según cómo se haya armado la solución multi-repo, es inherente a lo que es ese repositorio.
- `.sdd-devkit/settings.json` no gana ninguna clave nueva para describir la topología: `.gitmodules`, que
  git ya mantiene, es la fuente de verdad de qué submódulos existen y dónde. No duplicar esa lista en
  `settings.json` ni en ningún otro archivo del harness.
- El resto de reglas del Paso 3 (idempotencia, delegación de archivos fuera de formato) aplican igual sobre cada repositorio
  que sobre un repo único — ver § 4.4.
