---
name: jotasuite-tareas
description: Trabajar con los tableros de tareas de JotaSuite con el MCP jotasuite: buscar tareas, ver el estado de un tablero, crear tareas y tickets de bug de QA, editarlas (prioridad, fecha, etiquetas), moverlas de columna, asignarlas, comentarlas y llevar sus subtareas. Úsala siempre que alguien hable de tareas, tickets, tableros, backlog, bugs, «créame un ticket», «abre un bug», «mueve la PROY-27 a…», «¿en qué estado está…?», «¿qué tengo pendiente?», o nombre un proyecto por su clave o un código de tarea (letras, guion y número), aunque no diga «JotaSuite».
---

# Tareas en JotaSuite

Todo lo que escribes (crear, mover, asignar, comentar) queda en el historial **a nombre de la persona dueña de la clave** y avisa a quien sigue la tarea. Haz exactamente lo que se pide y nada más; si la petición deja una decisión abierta que cambia el resultado (qué proyecto, a quién), pregunta una vez antes de escribir.

## Herramientas

- Lectura: `list_projects`, `my_tasks` (las tuyas abiertas, por urgencia), `get_board` (columnas con sus tareas; las cerradas salen como recuento salvo `includeClosed`, y `column` muestra solo una), `get_task` (detalle; la descripción se corta salvo `full`), `search_tasks`, `list_project_members` (nombre, correo y rol), `list_subtasks`.
- Escritura: `create_task`, `update_task` (título, descripción, prioridad, fecha, etiquetas), `move_task`, `assign_task`, `comment_task`, `add_subtask`, `complete_subtask`.
- `project` acepta clave (`PROY`), nombre o uuid. `task` acepta código (`PROY-27`) o uuid.

## Encontrar una tarea sin su código

1. `search_tasks` con dos o tres palabras clave del **título** (no busca en la descripción), con `project` si lo sabes. Filtra también por `assignee` (un correo o `me`), `label` o `column`. Las cerradas no salen salvo `includeClosed`.
2. Si no aparece, prueba otras palabras o mira `my_tasks` / `get_board` del proyecto que encaje y compara títulos.
3. Si hay más de una candidata, enséñalas (código y título) y pregunta. Si hay una, úsala por su código.

## Crear tareas

- Obligatorio: `project` y `title`. Sin `column` cae en la columna por defecto (backlog); si piden otra, usa el nombre exacto de la columna (compruébalo con `get_board` si dudas).
- `priority`: `LOW`, `MEDIUM`, `HIGH` o `URGENT`. Traduce «urgente», «alta», etc.
- `dueDate` en `YYYY-MM-DD`. Resuelve fechas relativas («el viernes») desde la fecha de hoy en Madrid.
- `assigneeEmail` tiene que ser de alguien que ya es miembro del proyecto. Si te dan un nombre, búscalo con `list_project_members` y usa su correo. Si hay varias personas con ese nombre, pregunta cuál; si no está, dilo. **Nunca te inventes un correo.**
- Nunca pongas contraseñas, claves ni tokens en un título, descripción o comentario: quedan a la vista de todo el proyecto. Si te los dan, déjalos fuera y dilo.

### Tickets de bug

Si el equipo tiene una convención para registrar bugs (en la descripción del proyecto, en una tarea ya creada o porque te la dicen), síguela al pie de la letra. Si no la hay, usa esta:
- Título: `[QA] <pantalla> — <síntoma>` (p. ej. `[QA] Pedidos — error 500 al cancelar un pedido`).
- Descripción con estos apartados: **Pasos**, **Resultado esperado**, **Resultado obtenido**, **Captura** (o «pendiente» si no la hay), **Usuario y hora**, **Navegador**. Si falta un dato, ponlo como «sin indicar» en vez de inventarlo.
- Columna: la de bugs del tablero si existe (p. ej. `Bug encontrado`); compruébala con `get_board`. Si no hay ninguna, la columna por defecto, y dilo.
- Algo que no avanza por una dependencia externa (un acceso, una clave o un servicio que falta en el entorno de pruebas) no es un bug: la tarea va a la columna de bloqueadas, con un comentario que diga qué falta.

## Editar, mover, asignar, comentar

- `update_task` cambia solo lo que pasas. `description` sustituye la descripción entera: si piden añadir algo, léela antes con `get_task` (`full: true`) y manda la versión completa. Para etiquetas, `addLabels` / `removeLabels` tocan solo esas; `labels` las sustituye todas. `dueDate: null` quita la fecha.
- Subtareas: `list_subtasks` las numera; `complete_subtask` acepta el número, el título o un trozo único (`done: false` la reabre); `add_subtask` añade una.

- `move_task` con el nombre exacto de la columna. Si mueves a `Bloqueado`, deja también un `comment_task` con el motivo.
- `assign_task` con `email` de un miembro (búscalo con `list_project_members`), o `null` para desasignar.
- Tras escribir, confirma en una línea: código, título y dónde ha quedado.

## Cómo responder

En español y compacto: código, título, columna, asignado, prioridad y fecha si la hay. No vuelques identificadores internos ni el JSON. Para tableros grandes, agrupa por columna y resume las columnas cerradas en vez de listarlas enteras.
