---
name: jotasuite-gastos
description: Gastos en JotaSuite con el MCP jotasuite: registrar un gasto con su ticket (foto o PDF), consultar tus gastos y su estado y, si eres responsable, revisar, aprobar o rechazar los del equipo. Úsala siempre que alguien diga «apúntame este ticket», «registra la comida de hoy», «he pagado el taxi», «¿me han pagado los gastos?», «¿qué gastos tengo pendientes de aprobar?», o adjunte un ticket o factura para que lo registres, aunque no diga «JotaSuite».
---

# Gastos en JotaSuite

Todo queda a nombre de la persona dueña de la clave. Registrar actúa **solo sobre sus propios gastos**. Aprobar y rechazar son decisiones de **responsable**: la API solo las permite a quien tiene permiso (un responsable, solo sobre su equipo) y nunca sobre un gasto propio.

## Herramientas

| Herramienta | Qué hace |
|---|---|
| `expense_categories` | categorías válidas (clave, nombre, IVA por defecto) |
| `register_expense` | crea un gasto tuyo, sube el ticket y lo envía a aprobación (`SUBMITTED`) |
| `my_expenses` (`status`, `from`, `to` opcionales) | tus gastos y su estado |
| `expenses_to_review` | **responsable**: gastos del equipo esperando decisión |
| `approve_expense` (`expense`) | **responsable**: aprueba |
| `reject_expense` (`expense`, `reason`) | **responsable**: rechaza con un motivo que verá su dueño |

Estados: `DRAFT` (sin enviar), `SUBMITTED` (pendiente de aprobación), `APPROVED`, `REJECTED`, `REIMBURSED` (ya pagado).

## Registrar un gasto

Hace falta, y **no se inventa nada**:
- **Importe total pagado**, IVA incluido (`amount`), y moneda si no es EUR.
- **Fecha** del ticket (`YYYY-MM-DD`; «hoy», «ayer» desde la fecha actual).
- **Comercio** (`merchant`): a quién se pagó.
- **Categoría**: elige con `expense_categories` la que encaje (comida → dietas, taxi/tren → transporte, hotel → alojamiento…). Si dudas entre dos, pregunta.
- **Ticket**: el fichero (`receiptPath`) o su contenido en base64 (`receiptBase64` + `receiptFilename`). Si te pasan una imagen o PDF, úsalo tal cual.
- Si el ticket indica el IVA (21, 10, 4 o 0 %), pásalo en `vatRate`; si no, se usa el de la categoría.

Si falta el importe, la fecha o el comercio, pregúntalo antes de registrar. Si lees los datos de una foto del ticket, confírmalos en una línea al registrarlo.

Sin ticket o sin categoría, el gasto se guarda como **borrador** (`DRAFT`): la API no deja enviarlo sin ellos. Dilo y explica qué falta; no digas que está enviado.

Tras registrarlo, confirma: código, comercio, importe, categoría y estado en palabras («enviado, pendiente de aprobación» o «guardado como borrador porque falta el ticket»). Si la respuesta trae `error`, el gasto existe como borrador: dilo y no lo vuelvas a crear (quedaría duplicado).

## Consultar

«¿Me han pagado?», «¿qué tengo pendiente?»: `my_expenses` con el filtro que encaje. `REIMBURSED` = pagado; `APPROVED` = aprobado, falta el pago.

## Revisar los del equipo (responsable)

- «¿Qué tengo pendiente de aprobar?»: `expenses_to_review` y lista persona, comercio, importe y fecha. **No apruebes ni rechaces nada que no te pidan expresamente.**
- Aprobar o rechazar solo cuando lo piden para un gasto concreto; si hay varios que encajan, pregunta cuál.
- Para rechazar hace falta un **motivo**: si no lo dan, pregúntalo. No te lo inventes.
- Un gasto propio no se puede revisar (`EXPENSE_SELF_APPROVAL`). Sin permiso (`PERMISSION_DENIED`), dilo: tampoco puede desde la web.

## Cómo responder

En español y corto. Importes con dos decimales y moneda (`42,35 €`). No muestres `id` internos; el código del gasto (`GAS-2026-0012`) sí.
