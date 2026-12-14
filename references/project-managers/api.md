# Conexión por API con el gestor de proyectos (compartida)

Referencia transversal del plugin. Describe la **segunda forma de conexión** con Azure DevOps o Jira: por
API, en lugar del MCP del proveedor. Aplica **únicamente** cuando
[`../project-management.md`](../project-management.md) resolvió `connection = api`
(`projectManagement.connection: "api"` en `.sdd-devkit/settings.json`). Con `mcp` —el valor por defecto,
también cuando la clave no existe— esta referencia no se lee.

> **El plugin no trae ninguna implementación de la API.** Quien usa el plugin y quiere conectarse por API
> **implementa** el acceso en su proyecto (un script, una CLI, lo que prefiera) y **documenta su uso en el
> `AGENTS.md` del proyecto**. Los skills se limitan a ejecutar lo que esa documentación indica. **Si el uso
> no está documentado en `AGENTS.md`, no hay conexión.**

La conexión es **explícita**: se usa la declarada y nunca se cambia a la otra por cuenta propia. Con `api`
no se usan herramientas MCP del gestor aunque estén disponibles.

## Dónde y cómo se documenta

En el `AGENTS.md` de la raíz principal, dentro de `# Reglas generales`, como una regla precedida por el
marcador `<!-- sdd-devkit:pm-api -->`. El marcador es lo que el script de `project-management.md` busca para
decidir si la conexión está documentada; el texto de la regla es del proyecto. Debe decir, para cada
operación que el proyecto soporte, **el comando exacto** y **qué devuelve**:

| Operación | Qué hace | Qué necesitan los skills de su salida | ¿Obligatoria? |
|-----------|----------|----------------------------------------|---------------|
| **Verificar** | Comprueba credenciales y acceso al proyecto configurado, sin modificar nada | Éxito o el motivo del fallo | Sí |
| **Leer** un work item | Devuelve sus campos y relaciones | Tipo, título, estado, descripción, criterios, padre | Sí |
| **Crear** un work item | Lo crea con tipo, título, descripción y campos; opcionalmente bajo un padre | El **identificador** y la **URL** del creado | Sí |
| **Actualizar** | Modifica los campos indicados | Confirmación | No |
| **Enlazar** al padre | Relaciona un work item existente con su padre | Confirmación | No |
| **Listar hijos** | Devuelve los hijos directos de un work item | Identificador, tipo, título y estado de cada uno | No |
| **Casos de prueba** | Lo que la herramienta exija (en Azure DevOps: resolver o crear el Test Plan y la Test Suite, crear el Test Case y añadirlo a la suite) | Identificador y URL del caso | No |

La regla indica además **de dónde salen las credenciales** (por ejemplo, variables en `.sdd-devkit/.env`),
sin escribir ningún valor. Ejemplo de la forma que puede tener —los comandos son del proyecto, no del
plugin—:

```markdown
<!-- sdd-devkit:pm-api -->
- **Gestor de proyectos por API.** La conexión con Azure DevOps es por API (`projectManagement.connection: "api"`), con el script `tools/ado.mjs` de este repositorio. Credenciales: `ADO_PAT` en `.sdd-devkit/.env` (no leer ni mostrar ese archivo).
  - Verificar: `node tools/ado.mjs check` — termina con código 0 si hay acceso.
  - Leer: `node tools/ado.mjs get <id>` — imprime el work item en JSON.
  - Crear: `node tools/ado.mjs create --type "<tipo>" --title "<título>" --body-file <archivo> [--parent <id>]` — imprime `{ "id", "url" }`.
  - Actualizar: `node tools/ado.mjs update <id> --body-file <archivo>`.
```

`harness-manage` puede añadir esa regla **al dictado del usuario** (`/harness-manage rule …`), con el
marcador; nunca redacta los comandos por su cuenta ni implementa el script.

## Qué hace un skill con `connection = api`

1. **Comprobar que está documentada.** Si `AGENTS.md` no tiene la regla con el marcador, **no hay conexión**:
   avisar —«La conexión es por API, pero `AGENTS.md` no documenta cómo usarla»— y degradar como indica la
   referencia del proveedor para una conexión no disponible (numeración local al crear, contenido pegado al
   leer). No escribir llamadas HTTP, `curl` ni scripts propios para suplirla, y no usar el MCP.
2. **Verificar** con el comando documentado antes de la primera operación de la sesión. Si falla, misma
   degradación, citando el motivo.
3. **Ejecutar la operación documentada**, tal cual. Las referencias del proveedor y los deltas de cada skill
   se escribieron para el MCP; con `api` se leen igual, sustituyendo el transporte:

   | Donde la referencia dice… | Con `api` |
   |---------------------------|-----------|
   | «Verificar disponibilidad del MCP» | La operación **Verificar** documentada |
   | «leer / obtener el work item vía MCP» | **Leer** (y **Listar hijos**) |
   | «crear el work item vía MCP» | **Crear**, antes de escribir el archivo local; el identificador devuelto es el número del artefacto |
   | «vincular al padre» | El padre al **Crear**, o **Enlazar** |
   | «escribir lo confirmado» (`push`) | **Actualizar** |

   El mapeo de campos, los identificadores y los límites de formato siguen siendo los de la referencia del
   proveedor y del delta del skill.
4. **Operación no documentada → no disponible.** Si el skill necesita una operación que la regla no
   describe (p. ej. casos de prueba, o actualizar), esa parte se degrada y se avisa; el resto continúa.

## Lo que nunca se hace

- Implementar, completar o corregir el script del proyecto desde un skill de este plugin sin que el usuario
  lo pida como tarea propia.
- Leer, mostrar, copiar o pedir por chat las credenciales.
- Inferir los comandos a partir del código del script en vez de usar lo que `AGENTS.md` documenta.
- Pasar al MCP porque la API falló, o a la API porque falta el MCP.
