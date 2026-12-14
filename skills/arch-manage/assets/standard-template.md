<!--
Convención: sustituir manualmente cada {{texto}}. No es un motor de plantillas.

Un ESTÁNDAR es un documento normativo de DOMINIO. "Dominio" aquí = un **dominio técnico o funcional**
del proyecto: un área o aspecto transversal (testing, API, persistencia, seguridad, frontend,
observabilidad, CI, modularidad…). NO es un dominio de negocio/DDD (bounded context) ni un dominio de
internet. Ej.: "Testing Standards", "API Standards". Es más AMPLIO que un ADR y AGREGA varios requerimientos.
No se crea un estándar por decisión; cada decisión (ADR) añade o actualiza UN REQUERIMIENTO dentro del
estándar de dominio que corresponda.
Ej.: "usar PHPUnit para unit tests" NO es un estándar — es el requerimiento «Unit testing» del estándar
"Testing Standards"; si luego se decide Playwright para e2e, se AÑADE el requerimiento «E2E testing» al
MISMO estándar, no se crea uno nuevo.

El estándar se identifica por su NOMBRE. Cada requerimiento describe qué es / cómo se usa /
cómo se implementa, incluyendo el enunciado normativo con palabra clave RFC 2119 / RFC 8174
en MAYÚSCULAS en el idioma de preferencia (MUST/DEBE, SHOULD/DEBERÍA, MAY/PUEDE…). La unidad
verificable es el **criterio de cumplimiento** (`CR-XXX`): pertenece a un requerimiento, pero **no vive
dentro de su bloque** — todos los criterios de cumplimiento del estándar, de todos sus requerimientos, se
listan juntos en la sección `## Criterios de cumplimiento`, al final del documento, antes de
`## Referencias`. Es lo que audita `arch-audit`. El estándar
es vivo (se actualiza); el ADR es historia inmutable.

Ubicación (dos formas):
  - Simple:        docs/standards/<slug>.md              (este archivo)
  - Con extras:    docs/standards/<slug>/README.md       (este archivo, dentro de la carpeta del
                   estándar) + los documentos adicionales junto a él en docs/standards/<slug>/
  El <slug> es el nombre del estándar en kebab-case (p. ej. testing, api, frontend) y es el nombre
  del archivo o de la carpeta.

`domain`: slug del dominio técnico o funcional (testing, api, persistence…) = nombre del archivo
<slug>.md o de la carpeta <slug>/.
`source_adrs`: contiene todos los ADR que originan al menos un criterio de cumplimiento
de este estándar (recíproco de `emits`).
`status`: `Superseded` cuando otro estándar lo reemplaza por completo; en ese caso añadir
`superseded_by: <slug>`. Un estándar entero rara vez muere: lo habitual es que muera un
requerimiento suelto, y para eso está el `**Estado:**` de cada bloque `## <Requerimiento>` — un
requerimiento `Deprecated` o `Superseded` deja de contar en la auditoría, pero se conserva en el
documento para no perder el rastro de por qué existió.
-->
---
name: {{Título del estandar}}
domain: {{slug}}
status: {{Draft | Active | Deprecated | Superseded}}
last_update: {{YYYY-MM-DD}}
source_adrs: [{{ADR-XXX}}]
superseded_by: {{slug del estándar que lo reemplaza — omitir la clave salvo status: Superseded}}
tags: [{{testing}}]
---

# {{Título del estandar}}

{{qué dominio cubre este estándar y a qué partes del proyecto aplica; un párrafo corto}}

<!--
Un bloque `## <Requerimiento>` por cada requerimiento del dominio. Al documentar una decisión nueva del MISMO
dominio, se AÑADE otro bloque de requerimiento aquí (o se actualiza uno existente) — no se crea un
estándar nuevo. Cada requerimiento tiene un slug estable (`ID`) único dentro de este estándar; agrupa
uno o varios **criterios de cumplimiento** y sirve de referencia legible (`<slug-del-estándar>/<slug-del-requerimiento>`,
p. ej. testing/unit-testing). El bloque del requerimiento solo trae la descripción normativa y `### Excepciones` — sus
criterios de cumplimiento se redactan más abajo, en la tabla única `## Criterios de cumplimiento`.

La unidad verificable y trazable NO es el requerimiento, sino cada **criterio de cumplimiento** (`CR-XXX`).
La sección `## Criterios de cumplimiento`, al final del documento (antes de `## Referencias`), reúne en
una sola tabla los criterios medibles de TODOS los requerimientos de arriba (p. ej. cobertura ≥ 80%), cada
uno con ID `CR-XXX` (único en el estándar, correlativo a través de todos los requerimientos), la Etapa en que
se valida (Local, CI/CD, Ambos o PR/Review), su Mecanismo (herramienta, o Manual si no es automatizable) y su
Implementación (enlace al archivo donde vive, o Pending si aún no existe). Un CR es lo que un ADR
referencia en `emits` mediante su referencia global `<slug-del-estándar>/CR-XXX` (p. ej.
testing/CR-001). Si su mecanismo es una suite o herramienta dedicada (p. ej. clases ArchUnit), la
verificación vive donde esa herramienta la espera y NO en scripts/arch/. Si es un script propio (no hay
suite específica), su fitness function vive en el archivo de checks del ESTÁNDAR —
scripts/arch/checks/<slug-del-estándar>.<ext> (p. ej. checks/testing.<ext>), un archivo
por estándar escrito en el lenguaje del stack del repo — donde el chequeo del CR se localiza por su
referencia CR-XXX en comentarios y líneas de salida. El runner scripts/arch/verify.<ext> los ejecuta
todos, o solo el de un estándar pasando su slug como argumento.

Si un requerimiento necesita documentos de apoyo (guías, ejemplos, matrices), usar la forma de carpeta
(docs/standards/<slug>/) y enlazarlos con rutas relativas desde el requerimiento.
-->

## {{Título del requerimiento}}
**ID:** {{slug}}
**Estado:** {{Active | Deprecated | Superseded}}

{{Describe el requerimiento, su propósito, cuándo y dónde aplica, y cómo debe implementarse en el proyecto. Incluye las herramientas, convenciones, estructura o ubicación habitual cuando corresponda. La descripción PUEDE contener un enunciado normativo utilizando palabras clave RFC 2119 (MUST, SHOULD, MAY o sus equivalentes en el idioma del documento) para indicar las obligaciones, recomendaciones u opciones aplicables.}}

### Excepciones
{{Casos en los que el requerimiento no aplica o puede incumplirse justificadamente, o "Ninguna".}}

## {{E2E testing}}
**ID:** {{slug}}

{{…}}

### Excepciones
{{…}}

## Estrategia de Línea Base (Legacy)
<!--
SECCIÓN OPCIONAL. Incluirla solo si el estándar se adopta en un repo con código existente que no lo cumple
(si no hay código legacy, omitirla y poner `Todo` en la columna Alcance de todos los CR). Define el
principio "Clean as You Code": el código nuevo o modificado cumple los criterios completos; el código
legacy se congela (sin exigirle la barra completa) pero no puede empeorar. El mecanismo técnico concreto
(archivo de exclusión, quality gate sobre código nuevo, baseline por módulo, métrica diferencial) se
decide por herramienta y se enlaza en la columna Implementación de cada CR.
-->

Para el código existente antes de la vigencia de este estándar se aplica **Clean as You Code**:

- **Código nuevo o modificado:** DEBE cumplir el 100% de los criterios de forma bloqueante.
- **Código legacy:** su deuda actual se congela mediante archivos de exclusión o métricas diferenciales
  ({{herramienta y archivo de baseline, p. ej. umbral por módulo, lista de exclusiones}}). NO se permite
  degradar la línea base actual.
- **Salida de la línea base:** {{criterio para retirar una exclusión o subir el umbral, p. ej. al tocar el módulo}}.

## Criterios de cumplimiento
<!--
Tabla ÚNICA para todo el estándar: reúne los criterios de cumplimiento de TODOS los requerimientos de
arriba — no se repite esta sección por requerimiento. Los criterios de cumplimiento son la UNIDAD
verificable y trazable, no el requerimiento. Ej.: el requerimiento «Unit testing» puede tener el criterio
«cobertura ≥ 80%» (CR-001).
Columnas:
  - ID: `CR-XXX` (prefijo + 3 dígitos), único en el estándar, correlativo a través de todos los
    requerimientos. Su referencia global es `<estándar>/CR-XXX` (p. ej. testing/CR-001); es lo que el ADR
    de origen lista en `emits`.
  - Requerimiento: `ID` (slug) del requerimiento al que pertenece el criterio.
  - Descripción: qué se mide (umbral, check, evidencia); si el criterio es normativo, usar palabra clave
    RFC 2119 en MAYÚSCULAS en el idioma de preferencia.
  - Etapa: dónde y cuándo se valida el criterio. Valores fijos (enum), los mismos en todo el repo:
      · `Local` = en local/build, antes de subir cambios (lo corre el desarrollador o el agente,
        p. ej. con el runner scripts/arch/verify.<ext>, linters, ArchUnit).
      · `CI/CD` = en el pipeline, por ser más pesado o requerir entorno integrado (SonarQube, reporte
        agregado de cobertura, pruebas de contrato, escaneo de contenedores).
      · `Ambos` = corre en local para feedback rápido y se revalida en el pipeline como compuerta.
      · `PR/Review` = regla semántica sin runner automatizado; la valida una persona o un LLM en la
        revisión del pull request.
  - Alcance: a qué código aplica el criterio. Enum fijo:
      · `Todo` = a todo el repositorio. Si hay línea base, se tolera la deuda existente solo según lo
        definido en `## Estrategia de Línea Base`; indicar el archivo de baseline en Implementación.
      · `Código nuevo` = solo al código nuevo o modificado (p. ej. quality gate sobre New Code).
      · `Legacy` = al código existente: criterio de no degradación (la métrica actual no puede empeorar).
    Sin sección de línea base, todos los CR llevan `Todo`.
  - Enfoque: `bloqueante` = su incumplimiento hace fallar el gate (exit ≠ 0 del runner); `warning` =
    se reporta pero NO tumba el gate. Por defecto `bloqueante`. Se implementa DENTRO del chequeo del CR
    en el archivo de checks de su estándar, no en el nombre del archivo.
  - Mecanismo: el "con qué" se verifica: nombre de la herramienta (ArchUnit, JaCoCo, SonarQube, plugin de
    Maven…), `Script propio` o `Manual`. Sustituye a la antigua columna Automatizable: `Manual` implica
    que el criterio no es automatizable (su Etapa será `PR/Review`).
  - Implementación: el "dónde está": si ya existe, ENLACE markdown al archivo donde vive: el archivo de
    checks de su estándar — scripts/arch/checks/<slug-del-estándar>.<ext>, p. ej.
    [checks/testing.<ext>](../../scripts/arch/checks/testing.<ext>) desde docs/standards/<slug>.md (un ../
    adicional en la forma de carpeta docs/standards/<slug>/README.md) —, donde el chequeo se identifica
    por su referencia CR-XXX; o el archivo/URL de la evidencia externa (checklist de PR, prompt de
    validación, job CI, etc.). Si es un check de CI/CD, puede enlazar la configuración de la herramienta
    (p. ej. pom.xml). `Pending` = aún no existe; opcionalmente con la regla prevista entre paréntesis,
    p. ej. `Pending (regla: methods().that().areAnnotatedWith(Test.class)…)`.
-->

| ID | Requerimiento | Descripción | Etapa | Alcance | Enfoque | Mecanismo | Implementación |
|----|---------------|-------------|-------|---------|---------|-----------|----------------|
| CR-{{001}} | {{unit-testing}} | Cobertura de pruebas unitarias **DEBE** ser ≥ {{80%}} | {{Local \| CI/CD \| Ambos \| PR/Review}} | {{Todo \| Código nuevo \| Legacy}} | {{bloqueante \| warning}} | {{herramienta \| Script propio \| Manual}} | {{[checks/<slug-estándar>.<ext>](../../scripts/arch/checks/<slug-estándar>.<ext>) \| Pending}} |
| CR-{{002}} | {{unit-testing}} | {{…otro criterio, si aplica}} | {{Local \| CI/CD \| Ambos \| PR/Review}} | {{Todo \| Código nuevo \| Legacy}} | {{bloqueante \| warning}} | {{herramienta \| Script propio \| Manual}} | {{[checks/<slug-estándar>.<ext>](../../scripts/arch/checks/<slug-estándar>.<ext>) \| Pending}} |
| CR-{{003}} | {{e2e-testing}} | Los flujos críticos definidos por producto **DEBEN** tener cobertura e2e con Playwright | {{Local \| CI/CD \| Ambos \| PR/Review}} | {{Todo \| Código nuevo \| Legacy}} | {{bloqueante \| warning}} | {{herramienta \| Script propio \| Manual}} | {{[checks/<slug-estándar>.<ext>](../../scripts/arch/checks/<slug-estándar>.<ext>) \| Pending}} |

## Referencias

- ADR de origen de cada criterio de cumplimiento (ver `source_adrs`) y otros estándares relacionados
- {{documentos de apoyo del estándar, si usa la forma de carpeta — rutas relativas dentro de docs/standards/<slug>/}}
