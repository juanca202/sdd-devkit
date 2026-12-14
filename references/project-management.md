# Resolución de la integración con el gestor de proyectos

> **Ejecutar este bloque con Bash — no leerlo como prosa ni reimplementar su lógica a mano.** Es un
> script, no una explicación: correrlo y usar literalmente lo que imprime como la política ya resuelta.
> Razonar a mano sobre `.sdd-devkit/settings.json` en su lugar —aunque se llegue a la misma
> conclusión— reintroduce el margen de error de interpretación que el script existe para eliminar.

```!
node -e "
const fs = require('fs');
const path = require('path');

// settings.json es UNICO por solucion: vive solo en la raiz principal (repo unico, o repo de
// especificaciones en multi-repo), nunca dentro de un submodulo. Se localiza subiendo desde el cwd;
// si aparece mas de uno, gana el mas alto y se advierte del sobrante.
const settingsPath = (() => {
  const found = [];
  let dir = process.cwd();
  for (;;) {
    const candidate = path.join(dir, '.sdd-devkit', 'settings.json');
    if (fs.existsSync(candidate)) found.push(candidate);
    const parent = path.dirname(dir);
    if (parent === dir) break;
    dir = parent;
  }
  if (found.length > 1) {
    console.log('ADVERTENCIA: hay mas de un .sdd-devkit/settings.json (' + found.join(' , ') + '). Solo es valido el de la raiz principal: ' + found[found.length - 1] + '. Los que estan dentro de submodulos deben eliminarse y no referenciarse.');
  }
  return found.length ? found[found.length - 1] : path.join(process.cwd(), '.sdd-devkit', 'settings.json');
})();

let pm = null;
if (fs.existsSync(settingsPath)) {
  try {
    const settings = JSON.parse(fs.readFileSync(settingsPath, 'utf8'));
    if (settings && settings.projectManagement) pm = settings.projectManagement;
  } catch (e) {}
}

if (!pm || pm.enabled !== true) {
  console.log('Integracion con gestor de proyectos: **DESACTIVADA**.');
  console.log('- Crear y numerar los artefactos con **ID secuencial local** (ver ../artifacts.md).');
  console.log('- No invocar ningun MCP de tracker, no ofrecer sincronizar y no preguntar por ello.');
  console.log('- No escribir el campo de vinculo al work item en el encabezado de los documentos.');
} else {
  const provider = pm.provider;
  const providerRef = { 'azure-devops': 'project-managers/azure-devops.md', 'jira': 'project-managers/jira.md' }[provider];

  console.log('Integracion con gestor de proyectos: **ACTIVADA**.');
  console.log('- provider = ' + provider);
  console.log('- host = ' + pm.host);
  console.log('- workspace = ' + pm.workspace + '  (organizacion o subdominio)');
  console.log('- project = ' + pm.project + '  (clave del proyecto en Jira; nombre del proyecto en Azure DevOps)');
  if (provider === 'jira') {
    console.log('- testManagement = ' + (pm.testManagement || 'zephyr') + '  (herramienta de casos de prueba; ' + (pm.testManagement ? 'declarada' : 'por defecto, la clave no esta declarada') + '). test-define lee su modulo en skills/test-define/references/test-managers/.');
  }

  if (pm.connection === 'api') {
    let documented = false;
    try { documented = /<!--\s*sdd-devkit:pm-api\s*-->/.test(fs.readFileSync(path.join(path.dirname(path.dirname(settingsPath)), 'AGENTS.md'), 'utf8')); } catch (e) {}
    if (documented) {
      console.log('- connection = api -> la conexion es por **API**, no por MCP, con la implementacion propia del proyecto. AGENTS.md la documenta (marcador sdd-devkit:pm-api): **ahora DEBES leer project-managers/api.md** (relativa a references/) y ejecutar las operaciones exactamente como AGENTS.md las describe, empezando por Verificar. NO usar herramientas MCP del gestor ni escribir llamadas HTTP o scripts propios. Una operacion que AGENTS.md no documente no esta disponible: esa parte se degrada y se avisa.');
    } else {
      console.log('- connection = api -> **SIN CONEXION**: la conexion declarada es por API, pero AGENTS.md no documenta como usarla (falta la regla con el marcador sdd-devkit:pm-api; ver project-managers/api.md). El plugin no trae implementacion de la API: la aporta y la documenta el proyecto. Avisar al usuario y degradar como con una conexion no disponible (ID secuencial local al crear; pedir el contenido pegado al leer). NO usar el MCP en su lugar ni escribir llamadas HTTP o scripts para suplirla.');
    }
  } else {
    console.log('- connection = mcp' + (pm.connection ? '' : ' (por defecto: la clave no esta declarada)') + ' -> la conexion es por el MCP del proveedor. No usar el script de API.');
  }

  if (providerRef) {
    console.log('');
    console.log('**Ahora DEBES leer la referencia del proveedor: ' + providerRef + '** (relativa a references/), y seguir unicamente sus pasos.');
    console.log('Estos valores son la unica fuente de conexion: no preguntarlos al usuario ni inferirlos del MCP.');
  } else {
    console.log('');
    console.log('**No hay referencia para ese provider en references/project-managers/.** Informar al usuario y continuar con ID secuencial local; no improvisar la integracion.');
  }
}
"
```

> **De dónde sale la configuración.** El bloque `projectManagement` de `.sdd-devkit/settings.json` nace
> desactivado (`"enabled": false`). Activarlo es una decisión del equipo y lo hace **`harness-manage`**
> (`/harness-manage connect <URL>`, ver [`harness.md`](harness.md)); `arch-init` puede hacerlo además en su
> cierre para un proyecto de pruebas. **Ningún otro skill lo escribe**, y ninguno pregunta por `host`,
> `workspace` o `project` si el archivo no existe — con la integración desactivada, la numeración local es
> el comportamiento correcto, no una degradación.
>
> **Si el usuario pide usar un proyecto de Azure DevOps o Jira** (da su URL, o pide traer o crear work
> items) **y la integración está desactivada**, el skill no sigue como si estuviera activa ni escribe el
> bloque: hace *handoff* a `harness-manage connect <URL>`, que comprueba el MCP y el acceso al proyecto
> **antes** de activar la integración, y continúa cuando vuelve configurada. Si el MCP no está, la
> integración no se activa y el skill sigue con numeración local, diciéndolo.

> **La conexión es explícita.** `connection` vale `mcp` (por defecto, también sin la clave) o `api`
> ([`project-managers/api.md`](project-managers/api.md)). Se usa la declarada; si no funciona, se avisa y se
> degrada, sin pasar a la otra por cuenta propia.

> **`enabled: true` no garantiza que el MCP esté conectado.** Es una declaración de intención del
> repositorio; la disponibilidad de la herramienta MCP se verifica aparte, en la referencia del
> proveedor, que también define cómo degradar cuando falta.

> **Modo delegado.** Cuando el skill se ejecuta invocado por otro skill (subagente), la configuración
> ya resuelta se le pasa en la delegación: en ese modo no se vuelve a resolver.

> **Esta resolución es interna: no se narra.** Leer y aplicar este bloque es fontanería del skill, no
> trabajo que el usuario haya pedido. **No anunciarlo** («voy a resolver el idioma y la política», «ya leí
> la configuración», «ahora identifico el artefacto»), ni describir los pasos del flujo mientras se
> ejecutan. Lo que se le dice al usuario es el **resultado** —lo que se produjo, lo que debe decidir y lo
> que queda pendiente—, más las preguntas que el propio flujo exija. Si un valor resuelto cambia lo que el
> usuario va a ver, se menciona **al reportar**, no al resolverlo.
