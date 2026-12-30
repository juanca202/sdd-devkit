---
id: TP-XXX
type: test-plan
status: Ready                         # Draft | Ready | Obsolete — únicos valores
name: "Release 2.4"                   # nombre del plan, tal como lo escribe el usuario o existe en el gestor de proyectos
created: YYYY-MM-DD
updated: YYYY-MM-DD
created_by: "Nombre Apellido"
work_item:                            # solo si el plan existe en el gestor vinculado (Test Plan de ADO); omitir el objeto entero si no
  system: ADO
  id: 12345
  url: https://…
---
<!--
Frontmatter (bloque YAML de arriba, SIEMPRE en la línea 1): claves y valores enumerados en inglés; contrato en
../../references/frontmatter.md. Dentro del bloque no van {{…}}: sustituir los valores de ejemplo y, si se quiere,
borrar los comentarios `# …`. Las claves marcadas «omitir» se quitan enteras cuando no aplican.

# Plantilla de plan de pruebas — un archivo por plan

Convención de placeholders: sustituir manualmente cada {{texto}}.
Eliminar este bloque al publicar el documento final.

Ubicación: <changesPath>/test-plans/TP-XXX-{slug}.md
  XXX  → secuencial global de tres dígitos sobre <changesPath>/test-plans/ (001, 002, …): leer los archivos
         presentes, tomar el número más alto y continuar. Nunca se reutiliza. Con gestor de proyectos, el número
         sigue siendo local: el id del Test Plan va en `work_item`.
  slug → nombre del plan en kebab-case, máximo ~5 palabras (ej: release-2-4)

Reglas (detalle en references/plans-and-suites.md):
  - Un plan = un archivo TP. Si ya existe un TP con el mismo `name`, se actualiza; no se crea otro.
  - Las suites cuelgan directamente del plan (sin anidar). Un caso puede estar en varias suites del plan y
    nunca en ninguna. Las suites las confirma el usuario; la de cada caso se infiere (la «Descripción» de la
    suite es la regla que guía esa inferencia) y el usuario puede cambiarla después.
  - Los casos se listan en la tabla «Casos de prueba», una fila por caso. Los TC no repiten plan ni suites
    en su frontmatter: este archivo es la única fuente local de la pertenencia.
  - Enlaces relativos a la carpeta test-plans/ (p. ej. ../user-stories/US-003-…/test-cases/TC-001-….md).
-->
# TP-{{XXX}}: {{nombre del plan}}

## Alcance

{{Qué cubre el plan: entrega, iteración, requerimiento o funcionalidad. Una o dos frases.}}

## Suites

| Suite | Descripción | Casos |
|-------|-------------|-------|
| {{US-XXX: título del artefacto padre}} | {{Casos de US-XXX}} | {{n}} |
| {{Smoke}} | {{regla que dio el usuario («solo los críticos del flujo principal»); sin regla: Happy Path de prioridad High}} | {{n}} |

## Casos de prueba

| TC | Título | Artefacto padre | Criterio | Prioridad | Suites |
|----|--------|-----------------|----------|-----------|--------|
| [TC-{{XXX}}](../user-stories/{{US-XXX-nombre}}/test-cases/{{TC-XXX-slug}}.md) | {{título GWT del TC}} | [{{US-XXX}}](../user-stories/{{US-XXX-nombre}}/README.md) | {{AC-XXX}} | {{High}} | {{Smoke · Regresión}} |
