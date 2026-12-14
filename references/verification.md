# Resolución de la política de verificación (puertas de cierre)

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

let verification = null;
if (fs.existsSync(settingsPath)) {
  try {
    const settings = JSON.parse(fs.readFileSync(settingsPath, 'utf8'));
    if (settings && settings.verification) verification = settings.verification;
  } catch (e) {}
}

const GATES = [
  { key: 'qualityCheck', skill: 'quality-check', appliesFix: true },
  { key: 'codeReview', skill: 'code-review', appliesFix: true },
  { key: 'requirementCoverage', skill: 'coverage-verify', appliesFix: false },
];

const describeGate = (key, skill, appliesFix, gate) => {
  gate = gate || {};
  if (gate.enabled === false) {
    console.log('- ' + key + '.enabled = false -> NO ejecutar ' + skill + ' ni ofrecerlo en el cierre de work-integrate. La puerta queda OMITIDA: no bloquea el merge, pero tampoco cuenta como aprobada.');
    return;
  }
  console.log('- ' + key + '.enabled = true -> ejecutar ' + skill + ' antes del merge en work-integrate. Su veredicto manda: solo APPROVED (o APPROVED_WITH_NOTES en coverage-verify) deja continuar.');
  if (!appliesFix) {
    console.log('  ' + key + '.confirmFix no tiene efecto: coverage-verify no corrige por si mismo, solo reporta y delega la ejecucion de pruebas en quality-check.');
    return;
  }
  if (gate.confirmFix === 'never') {
    console.log('  ' + key + '.confirmFix = never -> NO pedir confirmacion en ' + skill + ': aplicar la correccion directamente en cuanto haya un fallo/hallazgo accionable, y seguir el resto del flujo de correccion tal cual esta descrito (delegacion, reinicio de la corrida/revision, etc).');
  } else {
    console.log('  ' + key + '.confirmFix = always -> pedir confirmacion antes de corregir en ' + skill + ' (o preguntar si se corrige o se entrega solo el informe/hallazgos), como comportamiento por defecto. Sin autorizacion explicita, no se corrige nada.');
  }
};

if (verification) {
  console.log('Politica de verificacion resuelta desde .sdd-devkit/settings.json:');
  GATES.forEach(g => describeGate(g.key, g.skill, g.appliesFix, verification[g.key]));
  console.log('');
  if (verification.handoff === 'always') {
    console.log('- handoff = always -> dentro de work-integrate, tras un veredicto de cierre que deja pasar (todas las puertas activas en APPROVED/APPROVED_WITH_NOTES), continuar con el archivado y el merge sin preguntar.');
  } else {
    console.log('- handoff = ask -> dentro de work-integrate, tras un veredicto de cierre que deja pasar, preguntar al usuario si se continua con el archivado y el merge.');
  }
} else {
  console.log('No hay .sdd-devkit/settings.json con bloque \\'verification\\'. Aplicar el valor por defecto del catalogo:');
  console.log('- **enabled = true** y **confirmFix = always** para las tres puertas (quality-check, code-review, coverage-verify).');
  console.log('- **handoff = ask**.');
  console.log('**No decidir estos valores por cuenta propia** ni ofrecer escribirlos: el archivo lo crea y lo modifica harness-manage (arch-init lo crea en el bootstrap).');
}
"
```

> **Qué gobierna cada puerta.** `qualityCheck` es `quality-check`; `codeReview` es `code-review`;
> `requirementCoverage` es `coverage-verify`. Cada una tiene dos ejes independientes: `enabled` decide si
> la puerta **corre** antes del merge en `work-integrate` (no si aprueba — el veredicto sigue mandando
> igual, y `REJECTED`/`INCOMPLETE` bloquean); `confirmFix` decide, cuando la puerta encuentra algo
> corregible, si se **pide confirmación** primero (`always`) o se **corrige directo sin preguntar**
> (`never`). `requirementCoverage.confirmFix` existe en el schema por simetría con las otras dos, pero no
> tiene efecto: `coverage-verify` no aplica correcciones por sí mismo, solo reporta y delega la ejecución
> de pruebas en `quality-check`, ya de forma automática.

> **Esto no relaja las demás condiciones del merge.** Working tree limpio antes del merge (lo pendiente se
> comitea una sola vez tras las puertas), unidades en `Done`, rama base resoluble, delta distinto de cero y
> el resto de la validación previa de `work-integrate` siguen aplicando igual.

> **Omitida ≠ aprobada.** Una puerta con `enabled: false` deja el merge sin esa evidencia. No bloquea,
> pero **debe reportarse explícitamente** como omitida, con el motivo (`policy`), en el resumen del cierre
> y en el mensaje de merge. Nunca se omite en silencio ni se lista como aprobada.

> **Dependencia entre puertas.** `coverage-verify` reutiliza el `quality-check-run.json` que produce
> `quality-check` (y `arch-audit`, fuera de las puertas, reutiliza de ese mismo archivo la entrada
> `architecture`: la corrida del runner de validaciones de arquitectura). Si `qualityCheck.enabled` es `false` y `requirementCoverage.enabled` es `true`, no hay
> caché que reutilizar: `coverage-verify` invocará `quality-check` en modo `tests-only` por su cuenta, que
> es su comportamiento normal cuando no hay corrida fresca. Omitir `quality-check` no evita, por tanto,
> que se ejecuten pruebas si la tercera puerta sigue activa.

> **`handoff` gobierna el tramo final de `work-integrate`, no las puertas en sí.** Lo resuelve
> **`work-integrate`** una vez pasadas sus puertas, para decidir si sigue con el archivado y el merge: con
> `always` continúa directo; con `ask` (por defecto), presenta la opción y espera la confirmación del
> usuario. Las puertas (`quality-check`, `code-review`, `coverage-verify`) **no** leen esta clave.

> **`pr-create` no usa este bloque.** Sus puertas se rigen por su propio flujo: un PR es un artefacto
> público y su contrato de puertas es independiente del de la integración local.

> **Una petición explícita del usuario gana.** Si en el turno el usuario pide algo incompatible con lo
> resuelto ("sáltate el code review", "corre las tres igual", "corrige sin preguntar", "primero
> pregúntame", "solo quiero el informe"), se respeta esa petición para **esa** invocación y no se
> modifica `settings.json`.

> **Esta resolución es interna: no se narra.** Leer y aplicar este bloque es fontanería del skill, no
> trabajo que el usuario haya pedido. **No anunciarlo** («voy a resolver el idioma y la política», «ya leí
> la configuración», «ahora identifico el artefacto»), ni describir los pasos del flujo mientras se
> ejecutan. Lo que se le dice al usuario es el **resultado** —lo que se produjo, lo que debe decidir y lo
> que queda pendiente—, más las preguntas que el propio flujo exija. Si un valor resuelto cambia lo que el
> usuario va a ver, se menciona **al reportar**, no al resolverlo.
