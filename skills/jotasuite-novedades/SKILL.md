---
name: jotasuite-novedades
description: Novedades de JotaSuite con el MCP jotasuite: las notificaciones de la campana (aprobaciones, gastos, tareas asignadas, menciones, páginas nuevas de la wiki…) y marcarlas como leídas. Úsala siempre que alguien pregunte «¿qué hay de nuevo?», «¿tengo algo pendiente?», «¿qué me ha llegado?», «¿me han aprobado…?», «¿alguien me ha mencionado?», o pida un resumen del día al empezar, aunque no diga «JotaSuite» ni «notificaciones».
---

# Novedades en JotaSuite

## Herramientas

| Herramienta | Qué hace |
|---|---|
| `my_notifications` (`unreadOnly`, `company`, `limit` opcionales) | Notificaciones de todas tus empresas, de la más nueva a la más antigua: texto, fecha y hora (Madrid), si está sin leer, y el total sin leer |
| `mark_notifications_read` (`ids` opcional) | Marca como leídas esas notificaciones, o todas si no pasas `ids` |

Leer las notificaciones **no** las marca como leídas. Márcalas solo si la persona lo pide («márcalas como leídas», «ya las he visto»): también se borran de su campana en la web.

## Cómo resumir

- «¿Qué hay de nuevo?»: `my_notifications` con `unreadOnly: true`. Si no hay ninguna sin leer, dilo y ofrece ver las últimas.
- Agrupa por tema (ausencias, gastos, tareas, wiki, menciones) y pon primero lo que **pide una acción** de la persona: algo que aprobar, una mención, una tarea asignada o un gasto devuelto. Lo puramente informativo va después, en una línea.
- Di cuántas hay sin leer en total. Si `limit` cortó la lista, dilo.
- Si te preguntan por algo concreto («¿me han aprobado las vacaciones?»), busca esa notificación y responde con su fecha. Si no aparece, no concluyas que no ha pasado: mira la herramienta del área (`my_vacations`, `my_expenses`…) si la tienes.
- No muestres los `id`. Úsalos solo para `mark_notifications_read`.
- Solo informas: no apruebes, no rechaces ni contestes nada a raíz de una notificación sin que te lo pidan.

## Cómo responder

En español, en lista corta, con fecha y hora en formato `15/12 10:05`.
