---
name: jotasuite-vacaciones
description: Vacaciones y ausencias en JotaSuite con el MCP jotasuite: consultar el saldo de días y el estado de las solicitudes, pedir vacaciones, asuntos propios, teletrabajo u otra ausencia, cancelarlas, ver quién está fuera y, si eres responsable, revisar, aprobar o rechazar las del equipo. Úsala siempre que alguien pida días libres, «me cojo el viernes», «¿cuántos días me quedan?», «¿quién está de vacaciones la semana que viene?», «¿qué tengo pendiente de aprobar?», «aprueba/rechaza la de…», aunque no diga «JotaSuite».
---

# Vacaciones y ausencias en JotaSuite

Todo queda a nombre de la persona dueña de la clave. Pedir y cancelar actúan **solo sobre sus propias solicitudes**. Aprobar y rechazar son decisiones de **responsable**: la API solo las deja hacer a quien tiene permiso (y a un responsable, solo sobre su equipo), nunca sobre una solicitud propia.

## Herramientas

| Herramienta | Qué hace |
|---|---|
| `my_vacations` (`year` opcional) | saldo por tipo (derecho, disfrutados, pendientes, **restantes**), tus solicitudes con su estado y los tipos que puedes pedir |
| `request_absence` | pide una ausencia para ti y la envía a aprobación: queda `PENDING` |
| `cancel_absence` (`request`) | cancela una tuya: `DRAFT`/`PENDING` al momento; una `APPROVED` pasa a `CANCELLATION_REQUESTED` y espera al responsable |
| `who_is_out` (`from`, `to`) | ausencias aprobadas del equipo en ese rango (necesita permiso de lectura del equipo) |
| `absences_to_review` (`status` opcional) | **responsable**: solicitudes de tu equipo que esperan tu decisión |
| `approve_absence` (`request`) | **responsable**: aprueba (o confirma una cancelación pedida) |
| `reject_absence` (`request`, `reason`) | **responsable**: rechaza con un motivo que verá quien la pidió |

Todas aceptan `company` (clave o nombre) si la persona trabaja en varias empresas; sin él, la principal.

## Pedir una ausencia

1. Resuelve las fechas a `YYYY-MM-DD` desde la fecha de hoy («el viernes», «la semana del 22»). Si el rango es ambiguo, pregunta antes de pedir nada.
2. El tipo por defecto es `vacaciones`. Si dice «asuntos propios», «teletrabajo», «permiso»…, usa ese tipo (`my_vacations` lista los válidos). Medio día: `halfStart` = solo la tarde del primer día, `halfEnd` = solo la mañana del último.
3. Llama a `request_absence` **una vez**. Los días laborables los cuenta el servidor (sin fines de semana ni festivos).
4. Confirma: tipo, fechas, días laborables y que queda **pendiente de aprobación**. Nunca digas que está aprobada.

Si falla:
- `VACATION_BALANCE_EXCEEDED`: no tiene días suficientes. Di cuántos le quedan (`my_vacations`) y pregunta qué quiere hacer. No pruebes otras fechas o tipos por tu cuenta.
- `VACATION_OVERLAP`: se solapa con otra suya; enséñasela.
- `VACATION_ZERO_DAYS`: el rango no tiene días laborables.

No queda nada a medias: si el envío falla, la herramienta cancela el borrador.

## Cancelar

Busca la solicitud en `my_vacations` (por fechas) y usa su `id`. Si hay más de una candidata, pregunta. Si estaba aprobada, explica que queda pendiente de que el responsable confirme la cancelación.

## Quién está fuera

`who_is_out` con el rango que pidan («la semana que viene» = de lunes a viernes de la semana siguiente). Una ausencia sensible sale como «Ausencia»: no especules sobre qué es. Si da error de permisos, dilo: esa persona no puede ver las ausencias del equipo.

## Revisar las del equipo (responsable)

- «¿Qué tengo pendiente?»: `absences_to_review` y lista persona, tipo, fechas y días. **No apruebes ni rechaces nada que no te pidan expresamente.**
- Aprobar o rechazar solo cuando la persona lo pide para una solicitud concreta. Si hay varias que encajan («la de Marcos» y Marcos tiene dos), pregunta cuál.
- Para rechazar hace falta un **motivo**: si no lo dan, pregúntalo. No te lo inventes.
- Aprobar no lleva comentario en la API: si quieren añadir uno, dilo.
- Una solicitud propia no se puede revisar (`SELF_REVIEW_FORBIDDEN`): la revisa otro responsable.
- Sin permiso (`PERMISSION_DENIED`), dilo tal cual: no lo puede hacer tampoco desde la web.

## Cómo responder

En español y corto: tipo, fechas (`lun 21 dic – mié 23 dic`), días laborables y estado en palabras («pendiente de aprobación», «aprobada», «rechazada»). No muestres los `id` salvo que haga falta elegir entre varias.
