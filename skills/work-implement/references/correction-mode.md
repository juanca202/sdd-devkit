# Modo correccion (delegado desde quality-check)

Referencia de `work-implement`. Leer **solo** cuando el skill llega invocado por `quality-check` para corregir fallos de sus verificaciones; en una implementacion normal no aplica.


[`quality-check`](../../quality-check/SKILL.md#corrección-de-fallos) corre la bateria completa en el cierre (`work-integrate` / `pr-create`). Cuando un check
falla —tipado, linter, build o **pruebas**— y el usuario **autoriza** la correccion, `quality-check`
**delega en este skill** la escritura del arreglo, porque es el skill que escribe codigo. La delegacion
ocurre si la rama corresponde a un **artefacto de trabajo identificable** — `US-XXX`, `WI-XXX`, una
**automatizacion de pruebas** (`FT-XXX` / `TC-XXX` sobre rama `test/`), **o un artefacto externo al
plugin** (ticket de un tracker, spec suelto, documento de otra herramienta) —; solo cuando no hay
artefacto de ningun tipo, `quality-check` corrige por su cuenta y este skill no interviene.

**Que llega en la delegacion:** el artefacto en curso (`US-XXX` / `WI-XXX` / `FT-XXX` / `TC-XXX`, o la
**ruta o referencia** del artefacto externo), el check que fallo, el comando exacto, la salida de error
relevante y los archivos implicados.

> **Artefacto externo al plugin.** El modo correccion **no exige** que el trabajo este especificado con
> los artefactos de este plugin. Si lo que llega es la ruta de un spec, un ID de tracker o solo la
> descripcion del trabajo, se corrige igual: leer lo que exista como referencia de comportamiento y
> aplicar el mismo alcance minimo. **No inventar la carpeta `docs/specs/` ni un `progress.md`** para poder
> anotar el retrabajo: si no hay `progress.md`, la nota de la correccion **se devuelve en la respuesta** a
> `quality-check`, que la recoge en su informe. Todo lo demas del modo es identico.

> **Correccion sobre una rama `test/`.** La rama `test/` la crea este mismo skill (Paso 1 de
> [`references/test-cases.md`](test-cases.md)) y siempre cuelga de un artefacto padre con su
> `progress.md`: no es una rama suelta. Si lo que falla es una **prueba** que este skill escribio, aplica
> el criterio de los tipos `TC-XXX` / `FT-XXX`: **no se asume que el error esta en la prueba**. Puede ser
> una discrepancia real entre el `TC-XXX` y el codigo — parar, presentar la evidencia al usuario y decidir
> con el si se corrige produccion, si se corrige la prueba, o si vuelve a `test-define`. **Nunca relajar
> una asercion para forzar el verde.** Si la decision es escalar a `test-define`, la correccion no se
> aplica: devolver el control a `quality-check` informando el motivo (ver [Cuando la correccion no se aplica](#cuando-la-correccion-no-se-aplica)).

**Como se ejecuta — es un modo acotado, no una implementacion normal:**

- **El estado `Ready` no aplica.** El artefacto ya se implemento; en el cierre suele estar en `Done`. La
  regla «solo se implementa trabajo en `status: Ready`» rige para **iniciar** la implementacion de un
  artefacto, no para corregir uno ya implementado. No devolver la delegacion a `work-plan` por esto.
- **El working tree puede estar sucio.** El cierre corre sobre la rama consolidada y `quality-check`
  tolera cambios sin commitear. No exigir arbol limpio para arrancar la correccion.
- **Sin ritmo por unidad ni confirmacion intermedia:** la correccion es una sola intervencion acotada. No
  se abren unidades nuevas ni se pausa entre archivos.
- **Alcance minimo:** solo lo necesario para que el check pase. Si el arreglo crece hasta ser un
  desarrollo (funcionalidad nueva, cambio de diseño, refactor amplio), **parar y escalar** a `work-plan`
  como `WI-XXX` en vez de seguir dentro de la correccion.
- **Vale igual para un test en rojo que para un error de compilacion:** en ambos casos hay que escribir o
  ajustar codigo. Si el test falla porque el test esta mal (no el codigo), corregir el test; si falla
  porque el comportamiento no es el esperado, corregir el codigo — y decirlo explicitamente al reportar.
- **Registro en `progress.md`:** anotar la correccion como **nota** de la unidad afectada (o del artefacto,
  si no se puede atribuir a una unidad), indicando el check que fallo y que fue retrabajo de cierre. **No**
  se inventan estados: los validos siguen siendo `Pending`, `In Progress`, `Done`, y una unidad ya en
  `Done` permanece en `Done`. **Si el artefacto es externo y no hay `progress.md`**, no crearlo: devolver
  esa misma nota en la respuesta a `quality-check`. **Si el artefacto esta archivado** (su carpeta vive bajo
  `<archivedPath>/`), tampoco escribir dentro: mismo trato — la nota va en la respuesta a
  `quality-check`, que la recoge en su informe.
- **Sin commit automatico ni handoff:** al terminar, devolver el control a `quality-check`, que verifica el
  arreglo re-ejecutando el check, recalcula el fingerprint y reinicia su corrida. Este skill no re-ejecuta
  la bateria completa ni decide si el cierre continua.

## Cuando la correccion no se aplica

La delegacion puede terminar **sin arreglo**, y eso es un desenlace valido — no un fallo del modo. Ocurre
cuando el arreglo **excede el alcance acotado** (crece hasta ser un desarrollo => escalar a `work-plan`
como `WI-XXX`), cuando el fallo revela una **discrepancia entre el `TC-XXX` y el codigo** que el usuario
decide resolver en la especificacion (=> escalar a `test-define`), cuando el fallo es **preexistente** y
ajeno al trabajo de la rama, o cuando se **agota el limite de intentos** de
[`${PLUGIN_ROOT}/references/escalation.md`](../../../references/escalation.md) sobre ese mismo fallo (=> escalar al usuario).

En esos casos, **no seguir intentando ni improvisar un arreglo parcial**. Devolver el control a
`quality-check` con un resultado explicito de **correccion no aplicada**, indicando: el check que seguia
fallando, **el motivo** (fuera de alcance / discrepancia de especificacion / preexistente / limite de
intentos agotado) y **a que skill se escalo** — en el caso del limite agotado, el **parte de bloqueo**
completo en lugar del skill destino. `quality-check` no debe reintentar la delegacion sobre ese mismo fallo: le corresponde
reportarlo al usuario en su informe y emitir el veredicto que aplique (`REJECTED`), dejando el cierre
bloqueado hasta que el escalado se resuelva. Anotar tambien la decision como **nota** en `progress.md` —
salvo que el artefacto sea externo o este archivado, en cuyo caso la nota viaja en la respuesta a
`quality-check` y no se escribe dentro de `<archivedPath>/`.
