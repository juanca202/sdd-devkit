# Artefactos de origen: casos particulares

Referencia de `test-define`. Leer cuando el artefacto de origen **no** es una US o un WI en su ruta activa: un `FT-XXX`, un `RQ-XXX`/`PRD-XXX`/`SRS-XXX`, una US derivada de uno de ellos, un requerimiento en bruto, un artefacto archivado o un documento externo al plugin.

## Carpeta y artefactos archivados

> La carpeta `test-cases/` se crea si no existe; el archivo del artefacto permanece donde está.

> **Artefacto archivado.** Si un `US-XXX`/`WI-XXX`/`RQ-XXX`/`PRD-XXX`/`SRS-XXX` no aparece en su ruta activa, buscarlo bajo `<archivedPath>/user-stories/`, `<archivedPath>/work-items/` o `<archivedPath>/requirements/` antes de darlo por inexistente — el usuario puede haberlo archivado con el modificador `archive` de `work-define`, o a mano. Si está archivado, **parar y avisar**: definir casos de prueba nuevos para un trabajo ya cerrado requiere desarchivarlo primero, y eso lo decide el usuario. **Nunca** crear la carpeta en la ruta activa por no haberla encontrado: además de duplicar el identificador, la numeración de TCs del [Paso 3](writing-test-cases.md#numeración-y-nombres-de-archivo) reiniciaría en `001` ignorando los TCs que ya existen en el archivo. Ver [`${PLUGIN_ROOT}/references/archive.md`](../../../references/archive.md#contrato-para-el-resto-del-catálogo).

## Feature (`FT-XXX`) — funcionalidad ya implementada

Un `FT-XXX` es el registro de una funcionalidad **ya implementada**, que vive en
`<currentPath>/`. Puede nacer de un análisis de código legado —feature
inferido de código— o documentar funcionalidad existente en general; en ambos casos
`test-define` lo trata **igual** que una US o un WI: lee los criterios de la sección
**Criterios de aceptación** del `README.md` —con el identificador que usen, normalmente `AC-XXX`—
y verifica el estado si el artefacto lo declara (`status: Ready`), sigue el
flujo normal (entrevista, perspectivas happy/error/límite, índice, trazabilidad del Paso
5) y guarda los TCs bajo `<currentPath>/FT-XXX-{slug}/test-cases/`. Particularidad: los
criterios del feature describen el comportamiento **ya implementado**, así que los TCs son
la **red de seguridad** para cubrirlo; cuando un TC valide un comportamiento que el
discovery marcó como posible bug preservado, anotarlo para trazabilidad.

## Requerimientos formalizados (`RQ-XXX`, `PRD-XXX`, `SRS-XXX`)

Este skill solo los lee: no los crea ni los modifica.

- **`RQ-XXX` (requerimiento externo):** la definición es de un tercero y el RQ solo acuerda qué se certifica. Criterios en su tabla **Criterios de aceptación** (`AC-XXX`, cada uno con la **fuente** del documento del dueño). Flujo normal: estado `Ready`, entrevista, perspectivas, índice y trazabilidad del Paso 5 sobre el `README.md` del RQ; TCs en `RQ-XXX-{slug}/test-cases/` con **Artefacto padre** `RQ-XXX`. Al reportar un TC fallido, citar junto al `AC-XXX` su fuente (p. ej. «AC-007 — DTG-003 §4 HU8»): es lo que el dueño del documento reconoce. Si el RQ recibe una nueva versión del documento fuente y cambian sus AC, los TC correspondientes se revisan con el [flujo de actualización](update.md#flujo-actualizar-tcs-existentes).
- **`PRD-XXX` o `SRS-XXX`:** los criterios son los `AC-XXX` de la **sección 12** (columna `AC`; titulada «Criterios de aceptación y trazabilidad» en el PRD y «Verificación y trazabilidad» en el SRS; un `FR-XXX`/`NFR-XXX` puede tener varios). Los TCs que salen de aquí son **pruebas de aceptación del requerimiento** (lo que el cliente certifica), con **Artefacto padre** `PRD-XXX` o `SRS-XXX` según el documento, en su `test-cases/`. Un `PRD-XXX` `Ready` es válido como origen: el método de verificación `Pendiente` no bloquea; si el método está fijado (SRS), úsalo como pista del tipo de prueba. Cuando un PRD se promueve, la carpeta pasa a `SRS-XXX` (mismo número) y el **Artefacto padre** de estos TC debe actualizarse; los TC no se regeneran. La línea «Casos de prueba:» del Paso 5 se añade bajo la tabla de la sección 12, una por `AC-XXX`.
- **Historia con RQ de origen.** Si la `US-XXX` lleva en `requirement` un `RQ-XXX` (la épica que tenía enlazada al sincronizarla), sus criterios **no** vienen del RQ: cada uno sale de su propio work item. Antes de generar los TC de la US, leer el índice `test-cases/` del RQ: cuando un `AC` de la US verifica **exactamente lo mismo** que un `AC-XXX` del RQ que ya tiene TC, no repetirlo — enlazar ese TC en el índice de la US y cubrir solo lo que la historia añade. Ante la duda de si son equivalentes, generar el TC de la US (o preguntar): nunca dejar un criterio de la historia sin cobertura por una equivalencia supuesta.
- **Dos niveles, sin duplicar.** Si una `US-XXX` deriva de ese PRD/SRS, sus `AC` traen la referencia al `AC-XXX` de origen. Al generar TCs para la US, **no repetir** los TC de aceptación que ya existen en el PRD/SRS para ese `AC-XXX` de origen: cubrir solo lo específico del incremento (nuevos AC de la US, perspectivas que el TC del requerimiento no cubre) y enlazar en el índice de la US los TC del requerimiento que ya lo cubren.

## Requerimiento en bruto

Cuando el usuario entrega el requerimiento **en crudo** —texto escrito o pegado en la conversación, o un documento que adjunta y que **no vive en el proyecto**—, **este skill no crea ningún artefacto** ni redacta criterios sobre él.

1. **Informar en una línea** que el requerimiento no está formalizado en el proyecto y que los casos de prueba se derivan de criterios de aceptación con identificador.
2. **Ofrecer la salida disponible:** si describe una funcionalidad que cabe en una historia, `[Crear la historia con /work-define]`; si es un documento de requerimientos de un tercero, pedir al usuario que lo incorpore al proyecto con sus criterios identificados (`RQ-XXX`/`SRS-XXX`) y vuelva con el ID. `[Cancelar]` siempre disponible.
3. **Continuar** desde la [Selección del artefacto](../SKILL.md#selección-del-artefacto) con el artefacto resultante, aplicando las reglas del Paso 1 tal cual (incluido parar si quedó en `Draft`).

> **Un documento que ya existe dentro del proyecto no es un requerimiento en bruto.** Si el usuario referencia un archivo del repo (por ruta o nombre), se procesa en su sitio como «cualquier otro artefacto» (última fila de la tabla), con las reglas del Paso 1 tal cual — incluido parar si sus criterios no tienen identificador. Tampoco una US/WI/FT.

## `archive` no es de este skill

Este skill **no archiva nada**. Una US se archiva con `/work-define <ID> archive` (los `TC-XXX` viajan con su padre); los demás artefactos los archiva el equipo. Si el usuario pide `/test-define archive …`, indicarlo sin mover nada. Ver [`${PLUGIN_ROOT}/references/archive.md`](../../../references/archive.md).

## Anti-patterns

- **Rechazar un artefacto por no seguir las convenciones de este plugin** (nombre `US-XXX`/`WI-XXX`/`FT-XXX`, ubicación en `.sdlc-forge/specs/`, campo `status`, identificadores en formato `AC-XXX`). El único requerimiento es que los criterios tengan identificador codificado; el formato es indiferente.
- **Crear un `RQ-XXX` (o cualquier documento de requerimiento) desde este skill**, o redactar `AC-XXX` sobre texto crudo «para poder avanzar».
- Archivar con este skill cualquier artefacto.
- Generar sobre una US los mismos TC de aceptación que ya existen en el SRS/PRD de origen para el mismo `AC-XXX`, en vez de cubrir solo lo específico del incremento y enlazar los existentes.
- Pedir al usuario que agregue un campo `status` a un artefacto que no pertenece al plugin.
