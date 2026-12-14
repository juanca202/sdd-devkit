# Fase 2B — Fitness functions

Referencia de `arch-audit`. Leer en la Fase 2B, **solo** si algún criterio es apto para una fitness function (su `Mecanismo` no es `Manual`).


Para cada criterio **apto** (marcado en la Fase 1), determinar si ya existe una fitness function y, si
existe, ejecutarla para validar el cumplimiento. Las fitness functions son **por criterio** (`CR-XXX`).

## 0. Preferir la caché de corrida, y luego el runner

**Antes de ejecutar nada, mirar la caché.** `quality-check` corre el runner de validaciones de arquitectura como un check más y persiste el resultado en `.sdd-devkit/quality-check-run.json` (entrada `suites[]` de `type: "architecture"`). Si esa corrida es **fresca** —mismo `FINGERPRINT` canónico, con las mismas reglas que las demás entradas de esa caché—, **reutilizarla** en vez de volver a ejecutar el runner: las validaciones de arquitectura son deterministas. Este skill **no escribe** `quality-check-run.json`; si la caché está obsoleta o ausente, ejecuta el runner aquí y no persiste nada. **La caché aporta la corrida, no el juicio:** el reparto por `CR-XXX`, la clasificación de incumplimientos y el veredicto se hacen igual, aquí. Sin caché fresca, comprobar si el proyecto tiene un **runner** que corre todas las validaciones de una vez
(`ls scripts/arch/verify.* scripts/arch/checks/* 2>/dev/null`; lo crea `arch-manage`). **Si existe, es la vía
preferida** — procedimiento completo (comprobaciones exactas de la caché, cómo ejecutar el runner, mapear su
salida a cada criterio por `CR-XXX`, y el caso de un criterio con enlace en `Implementación` que no aparece en la
corrida) en [`references/fitness-function-heuristics.md`](fitness-function-heuristics.md#preferir-el-runner-de-validaciones). **Si no existe**, continuar con la detección y ejecución individuales (pasos 1-2) y, si hay dos o más fitness functions sueltas, sugerir crear el runner vía `arch-manage`.

## 1. Detectar fitness functions existentes

**Primero, leer la fila del criterio (`CR-XXX`) en la tabla `## Criterios de cumplimiento` de su estándar** (lo escribe
`arch-manage`). Es la fuente más fiable: si `Implementación` trae un enlace, resolver el archivo enlazado. **Si enlaza una suite o herramienta dedicada** (una clase de pruebas de arquitectura, la configuración de una herramienta) y no `scripts/arch/`, el runner no la cubre: tomar su resultado de la caché de `quality-check` si esa suite figura ahí o, si no, ejecutar solo esa regla con la tarea de su propia suite, y localizar el `CR-XXX` por su comentario o nombre de prueba. **Si es un script propio**
(por convención vive en `scripts/arch/checks/<slug-estándar>.<ext>`, p. ej. `checks/testing.mjs` o
`checks/testing.py`), ejecutar ese estándar vía el runner con su slug y el runtime del stack
(`node scripts/arch/verify.mjs testing`, `python scripts/arch/verify.py testing`…) y leer la
línea del `CR-XXX` (salvo que la corrida del paso 0 ya lo haya cubierto); si no hay archivo de checks,
la verificación es evidencia externa — buscarla en el requerimiento. Si el `Mecanismo` no es `Manual` pero
`Implementación: Pending`, el criterio es apto pero aún no tiene fitness function → va a las sugerencias
(paso 3). Si `Mecanismo: Manual` (`Etapa: PR/Review`), no automatizarlo: se audita por inspección. Un CR de `Etapa: CI/CD` no se ejecuta aquí: comprobar que la configuración enlazada existe y está cableada, y tomar el resultado del pipeline si hay evidencia; si no, `UNVERIFIABLE` indicando qué job lo valida. El `Alcance` acota el juicio: `Código nuevo` no genera hallazgo por deuda existente; `Legacy` solo exige no degradar la línea base declarada.

Si la fila no existe o está incompleta (estándares antiguos, o ADR sin criterio), leer
[`references/fitness-function-heuristics.md`](fitness-function-heuristics.md) para el
**rastreo heurístico** por señales del stack (tabla de herramientas típicas por ecosistema + comandos
`grep`/`find` genéricos) y mapear lo encontrado al criterio que valida.

## 2. Ejecutar las fitness functions detectadas

Ejecutar **solo** el chequeo de arquitectura, no la suite completa, usando el comando más acotado disponible:

- Preferir el runner (`node scripts/arch/verify.mjs` o el equivalente del stack, con el slug del estándar para acotar; paso 0) cuando exista; si no, el archivo de checks del estándar localizado por convención (`scripts/arch/checks/<slug-estándar>.<ext>`), el `README`, el manifiesto de tareas del stack — `package.json`, `composer.json`, `Makefile`… — (tarea `test:arch`/`test-arch`/`testArch`, o nombres anteriores como `arch`/`fitness`/`depcruise`; nunca `test:all`, que corre además las suites de pruebas).
- Ejemplos: `npx depcruise --config .dependency-cruiser.js src`, `mvn -Dtest=*ArchTest test`, `lint-imports`, `pytest -k arch`, `vendor/bin/deptrac analyse`, `dotnet test --filter Category=Architecture`, `go-arch-lint check`.
- Si el comando exacto es ambiguo o requiere instalar dependencias pesadas, **preguntar al usuario** con la herramienta de preguntas estructuradas antes de ejecutarlo, mostrando el comando propuesto. No ejecutar nada destructivo ni que modifique el repo.
- Capturar: comando corrido, resultado (**PASS / FAIL / WARN**), y las líneas relevantes de la salida (violaciones concretas con sus rutas). Un criterio `warning` que falla se reporta como **WARN** (no cambia el veredicto ejecutable). Si falla por entorno (falta un runtime/dependencia), registrar **No ejecutable** con el motivo, no marcarlo como incumplimiento.

Alimentar el resultado al estado del criterio en la Fase 2 (PASS → refuerza ✅; FAIL/WARN → ❌/⚠️ con las violaciones como `Incumplimientos`, ponderando el `Enfoque` en la prioridad).

## 3. Criterios aptos SIN fitness function

Si un criterio es **apto** pero no tiene fitness function (`Implementación: Pending`), añadirlo a la lista de **sugerencias**. Para cada uno proponer:
- **Qué medir** — la característica arquitectónica a comprobar (la `Descripción` del criterio).
- **Herramienta sugerida** — según el stack (tabla de [`references/fitness-function-heuristics.md`](fitness-function-heuristics.md)).
- **Esbozo** — una frase de cómo sería el chequeo (p. ej. "regla dependency-cruiser: prohibir imports desde `src/api/**` que no sean del esquema GraphQL").

Esto no crea la fitness function (eso es otra tarea); solo la **recomienda** en el informe. Sugerir
además dejar constancia en el criterio: mantener su columna `Implementación: Pending` (vía `arch-manage`), con el esbozo en el informe,
para que la próxima auditoría la descubra sin heurística. Al crearla, `arch-manage` investigará la forma
más común/eficiente de verificarla, instalará lo necesario si hace falta, registrará el chequeo en el
archivo de checks de su estándar (`scripts/arch/checks/<slug-estándar>.<ext>`, con la trazabilidad
`CR-XXX` en comentarios y líneas de salida, y el enfoque `bloqueante`/`warning` implementado dentro del
chequeo) cuando sea un script propio —o en la suite dedicada que corresponda, sin pasar por `scripts/arch/`— y pondrá en `Implementación` el enlace al archivo donde vive; los scripts propios quedan incluidos en la ejecución del runner
(`scripts/arch/verify.<ext>`).
