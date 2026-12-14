# Desempates entre flujos

Referencia de `work-research`. Leer en el Paso 1 **solo** cuando las señales de la entrada encajan en más de un flujo.


Cuando una entrada dispara dos reglas, manda el **objeto de la duda**, no el orden de la lista:

| Ambigüedad                               | Criterio                                                                                                                                                                                                                                         |
| ---------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **Test case vs. issue**                  | Si lo dudoso es **la prueba** —si está bien planteada, si cubre lo que dice, si pasa cuando no debería— es *test case*. Si lo dudoso es **el comportamiento del sistema** y la prueba solo es la evidencia, es *issue*.                          |
| **Legado vs. issue**                     | *Legado* parte de código **sin requerimientos** y documenta lo que hace; *issue* parte de un **defecto conocido**. Si al documentar aparece un bug, se ofrece *issue* como segunda ejecución, no se mezcla.                                          |
| **Legado vs. migración**                 | Manda el objetivo: **mover** el código a otro proyecto es *migración* aunque el origen sea legado (su discovery ya cubre la verificación de comportamiento); *legado* solo si el objetivo es **documentarlo y cubrirlo con pruebas** donde está. |
| **Libre vs. legado**                     | Leer código para **responder una pregunta** es *investigación libre*. Solo es *legado* si el objetivo es **producir** `FT-XXX` y sus pruebas.                                                                                                    |
| **Cualquiera vs. decisiones pendientes** | Un artefacto en contexto no gana por sí solo: si la entrada describe un defecto, una prueba dudosa o una migración, ese artefacto es **contexto**, no el objeto de la investigación.                                                             |

En cualquier flujo, antes de investigar:

- **Clarificar lagunas de alcance.** Si la entrada tiene vacíos que impedirían una
investigación de calidad (alcance impreciso, contexto faltante, restricciones no mencionadas), resolverlos con la herramienta de preguntas estructuradas.
- **Formular la pregunta de investigación** en una oración concisa y confirmarla:
opciones [Confirmar] / [Cancelar] — el ajuste llega por respuesta libre, no como opción; si el usuario pide uno, aplicarlo y volver a formular la pregunta. No investigar hasta recibir confirmación. Qué forma toma la pregunta según el flujo:

  | Flujo                          | La pregunta es…                                                                                                               |
  | ------------------------------ | ----------------------------------------------------------------------------------------------------------------------------- |
  | Investigación libre            | El tema, acotado a un dominio                                                                                                 |
  | Analizar decisiones pendientes | «¿Qué falta decidir o aclarar en para poder planificarlo/implementarlo?»                                                      |
  | Analizar issue                 | «¿Por qué ocurre y qué prueba lo demuestra?» — requiere antes el reporte normalizado mínimo (observado, esperado, disparador) |
  | Analizar test case             | «¿ verifica realmente , y la implementación lo satisface?»                                                                    |
  | Analizar legado                | «¿Qué hace hoy *<código en alcance>* y qué features y reglas implementa?»                                                     |
  | Analizar migración             | El objetivo de la migración: qué se migra y de qué origen a qué destino                                                       |
