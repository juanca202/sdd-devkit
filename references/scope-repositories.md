# Modo por repositorio (`implementation.repositories`) — solución multi-repo mixta

Referencia transversal del plugin. Se lee **solo** cuando [`implementation.md`](implementation.md) listó
excepciones por repositorio.

`.sdd-devkit/settings.json` es único por solución, así que `implementation.scope` es el modo **de la
solución**. Cuando un repositorio concreto necesita otro modo, se declara como excepción, por su **nombre
git** (el mismo que usan `repositories` en una historia y `repository` en una tarea):

```json
"implementation": {
  "scope": "code",
  "repositories": { "pagos-e2e": { "scope": "tests" } }
}
```

- **Solo en multi-repo**, y solo con los valores `code` y `tests`. Un repositorio que no figura usa el
  `scope` de la solución. **Sin ninguna excepción declarada nada cambia**: en un repo único, un monorepo o un
  multi-repo sin repositorio de pruebas, `test-define` propone los seis tipos de prueba y todos se
  automatizan en el repositorio de código de la historia, como siempre. El caso para el que existe: una solución `code` con un submódulo que es su
  **repositorio de pruebas**.
- **Regla de resolución.** El modo efectivo de una unidad es el **del repositorio que esa unidad modifica**:
  el campo `repository` del `TK-XXX`/`WI-XXX`; para `TC-XXX`/`FT-XXX`, el repositorio donde se escribe la
  prueba. Lo que no modifica ningún repositorio de código (requerimientos, historias, casos de prueba,
  diseño) se rige por el `scope` de la solución.

| Skills | Modo que aplican |
|---|---|
| `requirement-refine` · `work-define` · `test-define` · `design-define` | El de la **solución**. |
| `work-plan` · `work-research` | El de la solución, y el del repositorio cuando el trabajo apunta a uno concreto. |
| `work-implement` · `quality-check` · `code-review` · `work-integrate` · `pr-create` | El del **repositorio afectado** por la unidad. |
| `arch-manage` · `arch-discover` · `arch-audit` | El de la **raíz de arquitectura** resuelta. |

## Repositorio de pruebas dentro de una solución `code`

Al trabajar **en** ese repositorio rige el [modo pruebas](scope-tests.md)
tal cual: solo pruebas y lo que las sostiene, `quality-check` y `code-review` auditan su código propio, y una
prueba en rojo fiel a su `TC-XXX` se queda en rojo. Lo que cambia respecto de un proyecto de pruebas aislado
es que **el código del sistema sí está en la solución**, en los repositorios hermanos:

- **Planificación normal.** `work-define` crea las historias y `work-plan` sus `TK-XXX` para los
  repositorios de código. El repositorio de pruebas puede figurar en `repositories` de la historia, pero
  **ninguna `TK`/`WI` lleva `repository` igual al repositorio de pruebas**: allí el único trabajo es
  automatizar `TC-XXX`/`FT-XXX`.
- **Tipos de prueba.** `test-define` ofrece los seis. Al automatizar, `Unit` e `Integration` se escriben en
  el repositorio de código de la historia; `API Test`, `Content Test`, `Style Test` y `E2E`, en el
  repositorio de pruebas.
- **Cadena completa de un hallazgo.** Prueba en rojo en el repositorio de pruebas → `work-plan` registra el
  incidente `BUG-XXX` → `work-research` (*Analizar issue*, flujo completo: el código es accesible) →
  `work-plan` crea el `WI` de tipo `bug-fix` en el **repositorio de código**, con `origin` → `BUG-XXX` →
  `work-implement` lo corrige allí → la prueba del repositorio de pruebas, sin tocarla, pasa a verde.
  **Nunca** se corrige código de producción desde la unidad del repositorio de pruebas, ni se relaja, salta o
  marca `skip`/`fixme` la prueba para cerrar.
- **Cobertura.** `coverage-verify` valida una historia de la solución con normalidad; la evidencia de los
  tipos que viven en el repositorio de pruebas se busca allí (`test-cases-automation.md`). No es puerta de
  cierre del PR del propio repositorio de pruebas.
- **Arquitectura.** El repositorio de pruebas es su propia raíz de arquitectura (runner, page objects,
  datos de prueba); la del sistema vive en los repositorios de código.
