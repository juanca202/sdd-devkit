# Archivos del harness: `settings.json` y `AGENTS.md`

Referencia transversal del plugin. Es el **contrato único** de los dos archivos de configuración del harness
—`.sdd-devkit/settings.json` y el `AGENTS.md` de la raíz principal—: quién los escribe, cómo se crean, cómo
se completan y qué los hace conformes. El resto del catálogo los **lee** (cada política con su propia
referencia: `language.md`, `planning.md`, `implementation.md`…); aquí solo está cómo se **escriben**.

## Quién escribe

| Skill | Qué escribe |
|-------|-------------|
| `harness-manage` | **Dueño** de los dos archivos: los crea si faltan, muestra y cambia cualquier opción, conecta el gestor de proyectos, fija el modo (`implementation.scope`) y mantiene `# Fuentes de contexto` y `# Reglas generales` de `AGENTS.md`. |
| `arch-init` | Los **crea durante el bootstrap** de un proyecto de código o de pruebas (junto con el repositorio y el stack), aplicando este contrato. Escribe además `# Stack tecnológico` de `AGENTS.md` y los `AGENTS.md` de los submódulos en multi-repo. No los modifica después. |
| `arch-manage` | Una sola edición de `AGENTS.md`: al **crear un índice de arquitectura por primera vez**, añade su línea a `# Fuentes de contexto` del `AGENTS.md` de esa raíz. Los índices (`docs/adr/README.md`, `docs/standards/README.md`) son suyos, no de este contrato. |
| `plugin-migrate` | Normaliza al formato vigente los que quedaron con la estructura de una versión anterior. |
| `work-implement` | Única excepción puntual: puede persistir `"scope": "tests"` tras la detección de respaldo de `implementation.md`. |

**Ningún otro skill los escribe.** El que necesite un cambio (activar la integración, añadir una fuente de
contexto, registrar una regla) hace *handoff* a `harness-manage` pasándole lo que hay que cambiar: como
subagente que invoca el skill si el cliente lo permite; si no, indicando al usuario el comando
(`/harness-manage …`). Una referencia de política que diga «no ofrecer escribirlo» sigue valiendo para el
skill que la lee: el cambio se pide a `harness-manage`, no se hace en el sitio.

## `settings.json`

- **Ubicación.** `.sdd-devkit/settings.json`, **único por solución**, en la raíz principal (repo único, o
  repositorio de especificaciones en multi-repo). Nunca dentro de un submódulo.
- **Crear.** Copiar [`${PLUGIN_ROOT}/assets/settings-template.json`](../assets/settings-template.json) y
  sustituir: `language` por el idioma resuelto (ISO 639-1) e `implementation.scope` por el modo del
  proyecto. El resto de claves se escribe con los valores de la plantilla.
- **Completar, no reescribir.** Si el archivo ya existe **nunca** se sobrescribe: se conservan los valores
  del usuario y solo se agregan las claves obligatorias que falten, con el valor de la plantilla. Un cambio
  toca **únicamente** la clave pedida.
- **Conformidad.** Es JSON validado por [`schemas/settings.schema.json`](../schemas/settings.schema.json),
  que es la lista viva de claves y valores:
  - Las claves de primer nivel que el schema marca `required` son obligatorias **en cualquier modo**,
    aunque el proyecto no implemente (`implementation`, `verification` y `git` se escriben con los valores
    de la plantilla y simplemente no se usan).
  - No se admiten propiedades adicionales (`$schema` es la única opcional) ni valores fuera de cada `enum`.
  - Con `projectManagement.enabled: false` el resto de sus claves **se omite**. Con `true` van `provider`,
    `host`, `workspace` y `project`, más las que el schema exija para ese proveedor.
- **Validar antes de guardar.** Todo valor nuevo se comprueba contra el schema (tipo, `enum`, clave
  existente); si no es admitido, **no se escribe** y se informa qué valores acepta esa clave. Tras guardar,
  confirmar que el archivo sigue siendo JSON válido.
- **Claves que el schema rechaza** (de una versión anterior del plugin): no se corrigen en el sitio; se
  sugiere `/plugin-migrate` si está disponible y, si no, se muestran al usuario para que decida.
- **Conectar el gestor de proyectos.** Se hace cuando el usuario pide usar un proyecto de Azure DevOps o de
  Jira, en este orden y **sin escribir nada hasta el último paso**:
  1. **Derivar** `provider`, `host`, `workspace` y `project` de la **URL** del proyecto en el gestor (o de un
     work item). Si la URL no corresponde a un proveedor que el schema acepte, o falta algún valor, parar.
  2. **Elegir la conexión y comprobarla.** `connection` es explícita y vale `mcp` por defecto; `api` solo si
     el usuario la pide o si, sin MCP disponible, la elige cuando se le ofrece.
     - **`mcp`:** comprobar que el MCP de ese proveedor está disponible en la sesión (paso «Verificar
       disponibilidad del MCP» de `project-managers/<proveedor>.md`).
     - **`api`:** el plugin no trae implementación: comprobar que el `AGENTS.md` del proyecto **documenta el
       uso de la API** (regla con el marcador `<!-- sdd-devkit:pm-api -->`, con al menos Verificar, Leer y
       Crear — [`project-managers/api.md`](project-managers/api.md)) y ejecutar la operación **Verificar**
       que describe. Si no está documentada, **no se conecta**: decir qué debe documentarse y ofrecer
       reintentar cuando esté.

     **Sin una conexión que funcione, la integración no sirve**: no se escribe el bloque. Informar qué falta
     y cómo habilitarlo, y ofrecer reintentar o la otra conexión.
  3. **Comprobar el acceso al proyecto** (con `mcp`: una lectura que no modifique nada; con `api` lo cubre
     la operación Verificar). Si el proyecto no existe o la cuenta no lo ve, no escribir e informar el motivo.
  4. **Mostrar** los valores, confirmar y **escribir** el bloque `projectManagement` con `enabled: true` y,
     si la conexión es `api`, `"connection": "api"` (con `mcp` la clave se omite).

  Única salvedad al paso 2: si el usuario pide **expresamente** guardar la configuración aunque la conexión
  no esté disponible (p. ej. es la del equipo y esta máquina lo conectará después), se escribe y se avisa de que la
  integración no funcionará en esta sesión. Nunca por iniciativa del skill. Una vez activada, que el MCP
  falte en **otra** sesión se resuelve como dice la referencia del proveedor (avisar y degradar), sin tocar
  la configuración.
- **Modo del proyecto (`implementation.scope`).** `code` — implementa código de aplicación (por defecto);
  `tests` — solo pruebas contra un sistema desplegado; `none` — solo especificación, sin implementar
  nada. Cambia el comportamiento de todo el catálogo: ver
  [`${PLUGIN_ROOT}/references/implementation.md`](implementation.md), [`scope-none.md`](scope-none.md) y
  [`scope-repositories.md`](scope-repositories.md). En multi-repo, un repositorio con otro
  modo se declara como excepción en `implementation.repositories.<nombre-git>.scope` (`code` · `tests`); el
  nombre debe ser el de un repositorio de la solución.
- **Secretos.** Credenciales y tokens nunca van en este archivo: su lugar es `.sdd-devkit/.env`, que debe
  estar en `.gitignore` cuando el proyecto es un repositorio git.

## `AGENTS.md`

- **Plantilla.** [`${PLUGIN_ROOT}/assets/agents-template.md`](../assets/agents-template.md). Tiene tres
  secciones que el catálogo lee **por su título**, en este orden: `# Fuentes de contexto`,
  `# Reglas generales`, `# Stack tecnológico`. Un archivo con otra estructura es «formato divergente»: lo
  normaliza `/plugin-migrate`, no se reescribe en el sitio.
- **Alcance.** Este contrato cubre el `AGENTS.md` de la **raíz principal**. Los de los submódulos (multi-repo)
  tienen su propia plantilla y los crea `arch-init`.

### `# Fuentes de contexto`

Lista de archivos que el agente carga como contexto. La regla es una: **una línea por cada fuente que
existe, y ninguna que apunte a un archivo que no existe.**

| Línea | Está presente cuando… |
|-------|-----------------------|
| `- @docs/adr/README.md — Índice de decisiones arquitectónicas` | existe `docs/adr/README.md` en esta raíz |
| `- @docs/standards/README.md — Índice de estándares de arquitectura` | existe `docs/standards/README.md` en esta raíz |
| `- @README.md — Acerca del proyecto` | siempre |

- **Al crear** `AGENTS.md`: incluir las líneas de los índices que ya existan; omitir las demás. Un
  proyecto recién inicializado arranca sin ellas, porque los índices todavía no existen.
- **Al crearse un índice** (`arch-manage` es su dueño: lo crea con el primer ADR o estándar de la raíz, o
  por delegación de `arch-init` en multi-repo): **`arch-manage` añade la línea** correspondiente, en el
  orden de la tabla, en el `AGENTS.md` de esa raíz. Sin esa línea el agente no carga las decisiones que se
  acaban de registrar.
- **Sincronizar (`harness-manage sync`)**: reconciliación para todo lo demás — índices creados a mano,
  líneas huérfanas. Compara las líneas con los archivos que existen, añade las que falten y propone quitar
  las que apunten a un archivo inexistente. Las líneas que el usuario haya añadido por su cuenta se
  conservan.

### `# Reglas generales`

Reglas y memoria persistente del proyecto. La regla fija **«Especificaciones archivadas: solo lectura»** de
la plantilla va siempre, la primera, y no se elimina ni se reformula. Las reglas del proyecto se añaden o
editan debajo, **solo a petición del usuario** y con su redacción.

**Regla «Gestor de proyectos por API».** Con `projectManagement.connection: "api"`, el proyecto debe tener
aquí una regla, precedida por el marcador `<!-- sdd-devkit:pm-api -->`, que documente cómo se usa su propia
implementación de la API: los comandos de cada operación, qué devuelven y de dónde salen las credenciales
(sin valores). **Es del proyecto**: la redacta quien implementa el script; `harness-manage` solo la añade o
la edita al dictado del usuario, con el marcador. Sin esa regla no hay conexión. Qué debe contener, en
[`project-managers/api.md`](project-managers/api.md).

### `# Stack tecnológico`

Única fuente del stack del proyecto. En un proyecto de código o de pruebas la escribe `arch-init`. En un
proyecto **solo de planificación** la escribe `harness-manage`: el stack **objetivo** del sistema que se
especifica, tal como lo declare el usuario (marcado como objetivo, no instalado), o «No aplica — proyecto solo
de planificación» si aún no está decidido. Nunca se infiere ni se propone un stack desde aquí.
