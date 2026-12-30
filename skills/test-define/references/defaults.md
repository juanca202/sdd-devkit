# Valores por defecto de la entrevista

Referencia de `test-define`. Leer en el Paso 2 **solo** cuando `specification.testCases.createDetailsMode` es `never`.

## Valores por defecto (`createDetailsMode: never`)

Con `createDetailsMode: never` **no se pregunta ninguna**: se resuelven en este orden — primero lo
que diga el artefacto, y solo si calla, el valor por defecto. Lo que salga de un valor por defecto (no del
artefacto) se **marca como supuesto** en el TC que lo use, para que quien lo ejecute sepa qué no estaba
especificado.

| Pregunta | Se resuelve así |
|----------|-----------------|
| **Entorno de referencia** | El que declare el artefacto; si no declara ninguno, **desarrollo**. Es el entorno donde se ejecutan las pruebas de una funcionalidad aún no implementada, y el único que se puede asumir sin riesgo: dar por hecho staging o producción llevaría a TCs con URLs y datos que nadie autorizó. |
| **Roles de usuario involucrados** | Los que se **infieran del artefacto** (de los criterios, la narrativa o las precondiciones). Si no se infiere ninguno, redactar el TC sin rol específico en vez de inventar uno. |
| **Datos de prueba** | **Proponerlos dentro del TC**, marcados `[propuesto]` como exige [`writing-test-cases.md`](writing-test-cases.md). Nunca dar por existente un juego de datos que el artefacto no nombra. |
| **Escenarios de error críticos** | Los que el **artefacto detalle**, más los que se deriven de la técnica aplicada en el Paso 3. No inventar prioridades de negocio que nadie escribió. |
| **Zonas frágiles o defectos históricos** | Las que el **artefacto mencione** (p. ej. un posible bug preservado en un `FT-XXX`). Si no menciona ninguna, el riesgo se infiere solo de las señales de [`references/techniques.md`](techniques.md). |
| **Charters exploratorios** | **No se generan**, salvo que el usuario los haya pedido explícitamente al invocar el skill. |
| **Plan de pruebas** | El nombrado al invocar; si no, el inferido del requerimiento; si no se puede inferir, el nombre del proyecto, anotado como supuesto ([`plans-and-suites.md`](plans-and-suites.md#1-el-plan-inferido-del-requerimiento-o-pedido)). |
| **Suites del plan** | Las nombradas al invocar; si no, las que ya tenga el plan; si no tiene ninguna, una con el título del artefacto padre, anotado como supuesto. La asignación de cada caso se infiere igual que con `ask` ([`plans-and-suites.md`](plans-and-suites.md#3-las-suites-de-cada-caso-inferidas-al-crear-el-tc)). |

Si al aplicar un valor por defecto se detecta una **ambigüedad que haría el TC incorrecto** —no meramente
incompleto—, sí se pregunta: `createDetailsMode: never` suprime la entrevista estándar, no la obligación de no
escribir un caso de prueba que se sabe erróneo.
