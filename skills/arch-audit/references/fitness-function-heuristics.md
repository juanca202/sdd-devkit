# Rastreo heurístico de fitness functions existentes

Leer en la Fase 2B, paso 1, **solo cuando** la fila del criterio (`CR-XXX`) no existe o está incompleta
(estándares aún no normalizados — sugerir `/plugin-migrate` — o un ADR sin criterio) — si el criterio ya tiene un enlace en `Implementación`, o el
runner del paso 0 ya lo cubrió, no hace falta este rastreo.

## Preferir el runner de validaciones

### Antes que nada: la caché de corrida

Leer en la Fase 2B, paso 0, **antes de ejecutar el runner**. `quality-check` corre el runner de
validaciones de arquitectura como un check más de su batería y persiste el resultado en
`.sdd-devkit/quality-check-run.json`, como una entrada `suites[]` de `type: "architecture"`. Esa corrida es
reutilizable aquí si es **fresca**, con las **mismas reglas que las demás entradas** de esa caché
(definición canónica en
[`${PLUGIN_ROOT}/references/quality-check-run.md`](../../../references/quality-check-run.md)):

| Comprobación | Qué exige |
|--------------|-----------|
| `schema` | `quality-check-run/v1`. Otro valor ⇒ caché inservible. |
| `generatedBy` | `"quality-check"`. Otro valor ⇒ descartar: es el único productor autorizado. |
| Entrada | Existe una de `type: "architecture"`. Si no está, el repo no tenía runner en esa corrida ⇒ no hay caché que usar. |
| `git.fingerprint` | Coincide con el `FINGERPRINT` recalculado ahora, con la receta canónica de [`${PLUGIN_ROOT}/references/fingerprint.md`](../../../references/fingerprint.md). Difiere ⇒ obsoleta. |

- **Fresca** ⇒ reutilizar su `result` y su `summary` sin volver a ejecutar el runner, y anotar la
  procedencia en el informe («runner tomado de la corrida de `quality-check` del {{fecha}}»). Las
  validaciones de arquitectura son **deterministas**: con el mismo árbol dan el mismo resultado.
- **Obsoleta, ausente o inservible** ⇒ ejecutar el runner aquí, como siempre. **Este skill no escribe
  `quality-check-run.json`**: la caché se repuebla en la siguiente corrida de `quality-check`.
- **La caché aporta la corrida, no el juicio.** El reparto por `CR-XXX`, la clasificación de
  incumplimientos y el veredicto se hacen igual, aquí, sobre esa salida. Si la salida cacheada no
  permite resolver un `CR-XXX` concreto (resumen agregado, sin la línea del criterio), ejecutar el
  runner acotado a ese estándar (`node scripts/arch/verify.mjs <slug>` o el equivalente del stack) en vez de inferirlo.

### El runner

Si no hay caché fresca: comprobar si el proyecto tiene un
**runner** que corre todas las validaciones de arquitectura de una vez (lo crea `arch-manage`, escrito
en el lenguaje del stack del repo — Node, Python, PHP…, o shell como último recurso):

```bash
ls scripts/arch/verify.* scripts/arch/checks/* 2>/dev/null
```

- **Si existe**, es la vía preferida: una sola corrida acotada valida todos los criterios con fitness
  function. Ejecutar el runner con el runtime del stack (`node scripts/arch/verify.mjs`,
  `python scripts/arch/verify.py`, etc., o su tarea `test:arch` — `npm run test:arch`,
  `make test-arch`, etc. —; **nunca `test:all`**, que corre además las suites de pruebas) aplicando las mismas cautelas del paso 2 (no correr build/suite completa; si
  requiere instalar dependencias pesadas, preguntar antes). Cada archivo de `checks/` agrupa las
  fitness functions de **un estándar** (`checks/<slug-estándar>.<ext>`, p. ej. `checks/testing.mjs`) e
  imprime una línea de protocolo por criterio — `PASS|FAIL|WARN <estándar>/CR-XXX — detalle`:
  **mapear cada línea a su criterio por esa referencia** y alimentar ese resultado al estado del
  criterio en la Fase 2. Para auditar un solo estándar, el runner acepta su slug como argumento
  (`node scripts/arch/verify.mjs testing`, `python scripts/arch/verify.py testing`…). El resumen final (criterios PASS / WARN / FAIL) y el
  código de salida agregado resumen la salud arquitectónica ejecutable: el runner sale con código ≠ 0
  **solo** si falla algún criterio `bloqueante`; un criterio `warning` que falla se reporta como `WARN`
  pero **no** cambia el código de salida ni el veredicto ejecutable.
- Un criterio de `Mecanismo` `Script propio` con enlace en `Implementación` cuyo archivo de checks **no**
  existe, o cuya referencia `CR-XXX` no aparece en la salida de la corrida, se ejecuta individualmente
  (pasos 1-2) y además se anota como observación: la fitness function no está registrada en el archivo
  de checks de su estándar (sugerir corregirlo vía `arch-manage`).
- **Si no existe** el runner, continuar con la detección y ejecución individuales (pasos 1-2) y,
  si hay dos o más fitness functions sueltas, **sugerir crear el runner** (`scripts/arch/verify.<ext>`
  en el lenguaje del stack) vía `arch-manage`, para que en adelante todas se ejecuten con un solo
  comando.

## Señales típicas por ecosistema

| Ecosistema | Herramientas / señales típicas |
|---|---|
| JVM (Java/Kotlin) | ArchUnit (`import com.tngtech.archunit`), tests `*ArchTest`, `*ArchitectureTest` |
| JS/TS | `dependency-cruiser` (`.dependency-cruiser.js`), `ts-arch`, reglas ESLint de `import/no-restricted-paths`, `eslint-plugin-boundaries` |
| .NET | `NetArchTest`, `ArchUnitNET` |
| Python | `import-linter` (`.importlinter`), `pytest-arch` |
| PHP | `deptrac` (`deptrac.yaml`), PHPArkitect (`phparkitect.php`), tests de arquitectura de Pest |
| Go | `go-arch-lint` (`.go-arch-lint.yml`), `arch-go`, reglas `depguard` de `golangci-lint` |
| Ruby | `packwerk` (`packwerk.yml`, `package.yml`) |
| Dart / Flutter | reglas de `import_lint` / `custom_lint` en `analysis_options.yaml` |
| Cualquiera | runner `scripts/arch/verify.<ext>` + `scripts/arch/checks/<slug-estándar>.<ext>` en el lenguaje del stack (ver Fase 2B paso 0); otros scripts en `scripts/`, `tools/`, `arch/` con nombres como `check-architecture`, `fitness`, `compliance`; jobs de CI (`.github/workflows/*`, `.gitlab-ci.yml`, `azure-pipelines.yml`) con pasos de arquitectura |

Esta misma tabla es la que respalda la "Herramienta sugerida" del paso 3 de la Fase 2B (criterios aptos
sin fitness function).

## Comandos de rastreo genérico

```bash
grep -rniE "archunit|dependency-cruiser|import-linter|netarchtest|ts-arch|deptrac|phparkitect|go-arch-lint|arch-go|packwerk|fitness|arch.?test|boundaries" \
  . --include="*.*" -l 2>/dev/null | grep -viE "/(node_modules|vendor|\.venv|venv|target|obj|\.gradle|\.dart_tool|\.git)/" | head -40
find . -type f \( -iname "*archtest*" -o -iname "*fitness*" -o -iname ".dependency-cruiser*" -o -iname ".importlinter" \
  -o -iname "deptrac.y*ml" -o -iname "phparkitect.php" -o -iname ".go-arch-lint.y*ml" -o -iname "packwerk.yml" \) \
  -not -path "*/node_modules/*" -not -path "*/vendor/*" -not -path "*/.venv/*" -not -path "*/target/*" 2>/dev/null
```

Mapear cada fitness function encontrada al criterio que valida: en un archivo de checks
(`checks/<slug-estándar>.<ext>`), por la referencia `CR-XXX` de cada chequeo (en sus comentarios de
trazabilidad y en su línea de salida `PASS|FAIL|WARN <estándar>/CR-XXX — …`); en scripts sueltos,
por comentarios o por la regla que comprueba. Un criterio puede no tener ninguna, tener una, o varias.
