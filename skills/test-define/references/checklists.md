# Checklists de predicción de errores

Apoyo de la técnica `Error Guessing` ([`techniques.md`](techniques.md), sección 3). Son listas de
**confirmación**: se repasan **después** de derivar los casos con la técnica principal, para detectar lo que
la especificación no sugiere. No son una lista de casos a generar.

## Reglas de uso

- Repasar **solo las áreas que el criterio toca**, y solo en criterios de riesgo Alto (o Medio si el Paso 2
  señaló defectos históricos).
- Un ítem produce un TC **únicamente** si se cumplen las tres: aplica al criterio, no lo cubre ya otro TC y el
  comportamiento esperado está definido (en el artefacto o confirmado por el usuario).
- Si aplica pero el comportamiento esperado **no** está definido, es un **hueco de especificación**
  ([`techniques.md`](techniques.md), sección 5), no un TC.
- Los defectos históricos o zonas frágiles que el usuario indique en el Paso 2 se suman como ítems de esa
  corrida, con prioridad sobre los genéricos.
- El TC resultante lleva `technique: Error Guessing` y se traza al criterio que lo motivó.

## Entradas de texto

- ¿Vacío, solo espacios, espacios al inicio o al final?
- ¿Longitud máxima exacta y un carácter más?
- ¿Tildes, ñ, emojis, comillas, `<`, `&`, saltos de línea?
- ¿Mayúsculas y minúsculas tratadas como iguales donde deben serlo (correo, usuario)?

## Números y dinero

- ¿Cero, negativo, el máximo permitido y uno más?
- ¿Decimales: separador (coma/punto), más decimales de los admitidos, redondeo?
- ¿El total coincide con la suma de las partes tras redondear?
- ¿Moneda y formato según la configuración regional?

## Fechas y hora

- ¿Hoy, ayer, mañana respecto de una fecha tope; el último día del mes; 29 de febrero?
- ¿Zona horaria del usuario distinta de la del servidor; cambio de día a medianoche?
- ¿Rango con fecha final anterior a la inicial?

## Autenticación y sesión

- ¿Sesión expirada a mitad del flujo; token vencido; cierre de sesión en otra pestaña o dispositivo?
- ¿Intentos fallidos consecutivos y bloqueo; desbloqueo?
- ¿Volver atrás en el navegador tras cerrar sesión?

## Autorización

- ¿Un rol sin permiso accede por URL o por la API directamente, sin pasar por el menú?
- ¿Un usuario ve o modifica datos de otro cambiando un identificador?

## Formularios y envíos

- ¿Doble clic o doble envío crea duplicados?
- ¿Recargar o volver atrás tras enviar repite la operación?
- ¿Se conservan los datos válidos cuando un campo falla la validación?
- ¿El mensaje de error identifica el campo y la causa?

## Listas, búsqueda y paginación

- ¿Lista vacía, un solo elemento, exactamente una página, una página más un elemento?
- ¿Búsqueda sin resultados; con caracteres especiales; orden estable entre páginas?

## Archivos

- ¿Tamaño máximo exacto y superior; archivo vacío; extensión no admitida; extensión correcta con contenido distinto?
- ¿Nombre con espacios, tildes o muy largo?

## Integraciones y API

- ¿El servicio externo no responde, responde lento o responde con error?
- ¿Reintento de la misma petición (idempotencia)?
- ¿Campo obligatorio ausente, tipo incorrecto, campo desconocido de más?
- ¿Códigos de estado y cuerpo de error según el contrato?

## Concurrencia y estado

- ¿Dos usuarios editan el mismo registro a la vez?
- ¿El registro cambia o se elimina entre que se muestra y se confirma la acción?
- ¿La operación se interrumpe a la mitad (red, cierre de la app): queda un estado consistente?

## Móvil

- ¿Rotación, segundo plano y regreso, llamada entrante, sin conexión y reconexión?
- ¿Permiso del sistema denegado (cámara, ubicación, notificaciones)?
- ¿Teclado que tapa el campo o el botón de acción?

## Contenido

- ¿Textos largos que se cortan o desbordan; valores vacíos que muestran `null` o `undefined`?
- ¿Mensajes en el idioma configurado; plurales y singulares?
