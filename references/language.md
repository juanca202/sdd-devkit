# Resolución de idioma de artefactos, documentos y mensajes

> **Ejecutar este bloque con Bash — no leerlo como prosa ni reimplementar su lógica a mano.** Es un
> script, no una explicación: correrlo y usar literalmente lo que imprime como el idioma ya resuelto.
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
const langNames = new Intl.DisplayNames(['es'], { type: 'language' });

let langCode = null;
if (fs.existsSync(settingsPath)) {
  try {
    const settings = JSON.parse(fs.readFileSync(settingsPath, 'utf8'));
    if (settings && settings.language) langCode = settings.language;
  } catch (e) {}
}

if (langCode) {
  console.log('El idioma para redactar los artefactos, los documentos y los mensajes al usuario es: ' + langNames.of(langCode) + ' (código ISO 639-1: ' + langCode + ')');
} else {
  console.log('1. La **preferencia de idioma del usuario** que conste en el contexto de la sesión.');
  console.log('2. Si no, usar el **idioma del mensaje del usuario** y **preguntar si desea persistirlo**.');
  console.log('3. Si no se puede inferir, **preguntar al usuario** qué idioma prefiere. **No decidir el idioma por cuenta propia.**');
}
"
```

> **De dónde sale la configuración.** `.sdd-devkit/settings.json` lo crea `arch-init` al inicializar el harness —o `harness-manage`, que además es quien lo modifica después—, con el idioma resuelto en su clave `language`. Si el proyecto todavía no lo tiene, se aplica el procedimiento de arriba sin él.

> **Modo delegado.** Cuando el skill se ejecuta invocado por otro skill (subagente), se le debe indicar el idioma de preferencia del usuario ya resuelto. En este modo, el subagente debe omitir el proceso de inferencia y usar directamente la preferencia indicada.

> **Esta resolución es interna: no se narra.** Leer y aplicar este bloque es fontanería del skill, no
> trabajo que el usuario haya pedido. **No anunciarlo** («voy a resolver el idioma y la política», «ya leí
> la configuración», «ahora identifico el artefacto»), ni describir los pasos del flujo mientras se
> ejecutan. Lo que se le dice al usuario es el **resultado** —lo que se produjo, lo que debe decidir y lo
> que queda pendiente—, más las preguntas que el propio flujo exija. Si un valor resuelto cambia lo que el
> usuario va a ver, se menciona **al reportar**, no al resolverlo.
