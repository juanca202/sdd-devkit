# Técnicas de diseño de casos de prueba

Referencia de `test-define` para el [Paso 3](../SKILL.md#paso-3--generar-casos-de-prueba). Resume las técnicas
de caja negra y basadas en la experiencia de **ISTQB** (Foundation Level v4.0, cap. 4; Advanced Level Test
Analyst v4.0, cap. 3) e **ISO/IEC/IEEE 29119-4**, adaptadas a este skill.

El objetivo de una técnica **no es producir más casos, sino elegir pocos que representen a muchos**. Cada TC
debe poder responder «¿qué defecto distinto encontraría este caso que no encuentre otro?». Si no hay respuesta,
el TC sobra.

## 1. Riesgo del criterio y profundidad

Antes de derivar casos, asignar a cada criterio un **nivel de riesgo** = probabilidad de fallo × impacto del
fallo. Se infiere del artefacto y de lo resuelto en el Paso 2; **no se pregunta criterio a criterio**.

| Señales de **impacto** alto | Señales de **probabilidad** alta |
|-----------------------------|----------------------------------|
| Dinero, saldos, cálculos que el usuario no puede verificar | Reglas con varias condiciones combinadas |
| Seguridad, autenticación, autorización, datos personales | Estados y transiciones, concurrencia |
| Cumplimiento normativo o contractual | Integración con sistemas externos |
| Flujo bloqueante (si falla, el usuario no puede continuar) | Zona con defectos históricos o señalada como frágil en el Paso 2 |
| Pérdida o corrupción de datos | Requisito ambiguo o cambiado recientemente |

| Riesgo | Cuándo | Profundidad |
|--------|--------|-------------|
| **Alto** | Impacto alto, o impacto medio con probabilidad alta | Cobertura **completa** de la técnica principal (columna «Cobertura completa» de la sección 2) + repaso de [`checklists.md`](checklists.md) |
| **Medio** | El resto de criterios funcionales | Caso exitoso + **cada error con comportamiento observable distinto** + los límites que el criterio enuncia |
| **Bajo** | Cosmético, informativo, sin reglas ni datos de entrada | **Un TC** que verifique el criterio; un segundo solo si el criterio enuncia explícitamente un error |

El nivel de riesgo **no se guarda en el frontmatter**: se refleja en la `priority` de los TC del criterio y se
informa en el resumen del Paso 4 (criterio · riesgo · técnica · n.º de TC), que es donde queda la constancia de
por qué un criterio tiene uno o seis casos.

## 2. Selección de la técnica por la forma del criterio

**Una técnica principal por criterio**, elegida por lo que el criterio enuncia. El valor de la columna
«`technique`» es el que se escribe en el frontmatter del TC (canónico, en inglés).

| El criterio enuncia… | `technique` | Casos que deriva | Cobertura completa (riesgo Alto) |
|----------------------|-------------|------------------|----------------------------------|
| Una sola condición verificable, sin rangos, reglas ni estados | `Direct` | La verificación directa del enunciado | 1 TC (más el error que el criterio nombre) |
| Clases de entrada con trato distinto (formatos, tipos, roles, categorías) | `Equivalence Partitioning` | Un representante por partición | Todas las particiones válidas e inválidas con comportamiento distinto |
| Rangos, mínimos/máximos, longitudes, fechas tope, cantidades | `Boundary Value Analysis` | Los valores en el borde de cada partición ordenada | Cada límite y su vecino más próximo al otro lado (2 valores por límite) |
| Reglas de negocio: «si A y B, entonces X; salvo que C» | `Decision Table` | Un caso por regla (combinación de condiciones → acción) | Todas las reglas factibles de la tabla **colapsada** |
| Una entidad que pasa por estados (pedido, solicitud, sesión, cuenta) | `State Transition` | Transiciones entre estados | Todas las transiciones válidas + las **inválidas** que el sistema debe rechazar |
| Alta, consulta, modificación y baja de un dato | `CRUD` | El ciclo de vida del dato | Cada operación sobre la entidad, verificando el efecto con una lectura posterior |
| Un recorrido del usuario de varios pasos | `Scenario` | Flujo principal, alternos y de excepción | El flujo principal + cada alterno o excepción con resultado distinto |
| Varios parámetros independientes que interactúan (rol × canal × dispositivo) | `Combinatorial` | Combinaciones de valores | Todos los pares de valores (*pairwise*) |
| — (complementaria, nunca principal) | `Error Guessing` | Casos que la especificación no sugiere | Los ítems aplicables de [`checklists.md`](checklists.md) con comportamiento definido |

Si un criterio mezcla dos formas (p. ej. una regla de negocio cuyo monto tiene un tope), la principal es la que
gobierna el resultado y la otra aporta **solo** sus casos propios: cada TC declara en `technique` la técnica de
la que salió.

## 3. Cómo aplicar cada técnica

**`Equivalence Partitioning`.** Dividir cada entrada en particiones cuyos valores el sistema trata igual.
Un valor por partición basta: cinco correos mal formados que producen el mismo mensaje son **un** TC. Las
particiones inválidas se prueban **de una en una** (un TC con dos datos inválidos a la vez no dice cuál se
rechazó).

**`Boundary Value Analysis`.** Solo sobre particiones **ordenadas**. Por cada límite, dos valores: el límite y
su vecino al otro lado (p. ej. máximo 255 → 255 se acepta, 256 se rechaza). El límite sale **del criterio**; si
el criterio dice «un nombre largo» sin cifra, no se inventa: es un hueco de especificación (sección 5).

**`Decision Table`.** Listar condiciones y acciones; una columna por combinación. **Colapsar** las columnas
donde una condición no cambia el resultado y descartar las imposibles. Un TC por columna resultante: cuatro
condiciones no son dieciséis casos sino las reglas con resultado distinto.

**`State Transition`.** Enumerar estados y eventos. Un TC por transición válida relevante y uno por cada
transición **inválida** cuyo rechazo importe (cancelar un pedido ya entregado, aprobar dos veces). Las
condiciones de guarda con rango se cubren con valores límite dentro del mismo TC o como variante.

**`CRUD`.** Por entidad: crear, leer, actualizar y eliminar, comprobando cada efecto con una lectura
posterior. Añadir los casos de integridad que el criterio nombre (duplicado, eliminar lo referenciado).

**`Scenario`.** Un TC por flujo: el principal, y cada alterno o de excepción que termine en un resultado
distinto. Un escenario suele **atravesar** otros criterios del mismo artefacto (iniciar sesión para poder
transferir): su `criterion` es el criterio que valida el **resultado esperado final**, y los que solo recorre
como camino van en `related_criteria` — **sin contar como cobertura de ellos** (ver
[`SKILL.md` → Trazabilidad](../SKILL.md#trazabilidad)). Tipo de prueba habitual: `E2E`.

**`Combinatorial`.** Solo cuando el criterio nombra **tres o más** parámetros que interactúan. Por defecto,
*base choice*: una combinación base con los valores más habituales y, a partir de ella, variar un parámetro
cada vez. *Pairwise* solo con riesgo Alto. Las combinaciones van como **filas de «Datos de prueba»** de un
mismo TC cuando los pasos y el resultado esperado no cambian.

**`Error Guessing`.** Se aplica **después** de la técnica principal, en criterios de riesgo Alto (y Medio si
el Paso 2 señaló defectos históricos). Repasar las áreas de [`checklists.md`](checklists.md) que toque el
criterio y añadir un TC **solo** cuando el ítem aplique al criterio, no esté ya cubierto y el comportamiento
esperado esté definido.

## 4. Frenos: cuándo un TC sobra

1. **Una técnica principal por criterio.** No se aplican todas «por si acaso».
2. **La profundidad la fija el riesgo** (sección 1). Cobertura completa solo en riesgo Alto.
3. **Un representante por partición.** Si dos TC fallarían por el mismo defecto, son uno.
4. **Tablas de decisión colapsadas.** Nunca el producto cartesiano de las condiciones.
5. **Combinatoria solo si el criterio la pide** (tres o más parámetros nombrados).
6. **Las variantes bajan de nivel.** Variantes de datos y de reglas se declaran `Unit` o `API Test`
   (con `implementation.scope: tests`, `API Test` cuando exista endpoint observable); `E2E` se reserva para un
   recorrido por flujo. No reduce el número de TC, pero sí el costo de ejecutarlos.
7. **Variantes de datos en un mismo TC.** Si solo cambia el dato y los pasos y el resultado esperado son los
   mismos, es una fila más de «Datos de prueba», no otro archivo.
8. **Lo exploratorio no genera TC.** Los charters (sección 6) son una salida aparte.

Un TC nuevo se justifica cuando cambia **el resultado esperado**, **los pasos** o **la precondición**. Si solo
cambia un dato dentro de la misma partición, no.

## 5. Huecos de especificación

Aplicar una técnica suele revelar casos cuyo **resultado esperado el artefacto no define**: qué pasa en una
transición inválida, cuál es el máximo de un campo, qué regla gana cuando dos chocan. **No se inventa el
resultado esperado** para poder escribir el TC:

- Con `createDetailsMode: ask`, preguntarlo (una sola tanda con el resto de dudas).
- Con `createDetailsMode: never`, o si el usuario no lo sabe, **no generar ese TC**: registrar el hueco en la
  sección «Huecos de especificación» del índice y en el resumen del Paso 4, con el criterio y la pregunta
  concreta. Resolverlo es de quien redacta los criterios (`work-define` para una US; el autor del artefacto en los demás casos).

Un hueco reportado vale tanto como un TC: es un defecto encontrado antes de implementar.

## 6. Perspectiva y técnica

La `perspective` (`Happy Path` / `Error` / `Boundary`) dice **qué lado** del criterio mira el TC; la
`technique`, **de dónde salió**. Son independientes:

| Caso derivado | `perspective` |
|---------------|---------------|
| Partición válida, regla que concede, transición válida, flujo principal, operación CRUD correcta | `Happy Path` |
| Partición inválida, regla que deniega, transición inválida, flujo de excepción | `Error` |
| Valor en un límite (dentro o fuera), longitud exacta, primera/última vez, vacío | `Boundary` |

## 7. Charters exploratorios (opcional)

Para lo que ningún criterio enuncia. Se generan **solo** si el usuario los pide o los aceptó en el Paso 2.
Viven en `test-cases/exploratory-charters.md`, **no son TC**: no llevan `TC-XXX`, no entran en la tabla del
índice ni en la línea `Casos de prueba:`, y **no cuentan como cobertura**.

Un charter por zona de riesgo Alto, como máximo tres a cinco por artefacto:

```markdown
## CH-01 — {{título corto}}

**Explorar** {{objetivo: pantalla, flujo, regla}}
**Con** {{recursos: rol, datos, dispositivo, herramienta}}
**Para descubrir** {{información buscada: qué riesgo se quiere confirmar o descartar}}

- **Criterios relacionados:** {{AC-003, AC-004}}
- **Duración sugerida:** {{60 min}}
- **Fuera de alcance / lo que el sistema nunca debe hacer:** {{…}}
```

## Anti-patterns

- **Aplicar todas las técnicas a cada criterio**, dar cobertura completa a uno de riesgo Medio o Bajo, o **generar TCs redundantes** (varios valores de una misma partición, una tabla de decisión sin colapsar, un archivo por dato cuando pasos y resultado no cambian).
- **Inventar el resultado esperado** de un caso que la técnica sugiere pero el artefacto no define: se pregunta o se registra como hueco de especificación.
- Convertir cada ítem de `checklists.md` en un TC, tratar un charter exploratorio como TC (numerarlo, indexarlo, trazarlo), o dejar `technique` vacío en un TC generado aquí (o inventarlo en uno sincronizado que no lo declara).
