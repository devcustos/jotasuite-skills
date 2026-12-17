---
name: jotasuite-fichaje
description: Fichar en JotaSuite (registro horario) con el MCP jotasuite: entrada, pausa, vuelta de la pausa, salida, y responder cuántas horas llevas hoy, a qué hora sales o cómo va tu semana o tu mes. Úsala siempre que alguien pida fichar, desfichar, parar o reanudar el reloj, «me voy a comer», «ya he vuelto», «me voy», o pregunte por sus horas, su jornada, su saldo o sus incidencias de fichaje, aunque no diga «JotaSuite».
---

# Fichar en JotaSuite

El registro horario es un registro laboral: cada fichaje se estampa **a la hora del servidor en el momento de la llamada**, a nombre de la persona dueña de la clave. No se puede fichar con otra hora ni por otra persona. Un fichaje equivocado solo lo corrige un administrador desde la conciliación de fichajes, así que equivocarse cuesta molestias reales: lee el estado antes de tocar nada.

## Herramientas

| Herramienta | Válida cuando | Qué hace |
|---|---|---|
| `time_today` | siempre | estado (`OUT` / `WORKING` / `PAUSED`), trabajado, pausas, teórico, lo que falta y la hora de salida prevista, eventos de hoy (Madrid) |
| `time_week` (`date` opcional, `YYYY-MM-DD`) | siempre | semana lunes→domingo: entrada, salida, trabajado vs teórico, saldo y estado por día |
| `time_month` (`month` opcional, `YYYY-MM`) | siempre | el mes: lo mismo por día, totales de los días ya vividos y la lista de incidencias |
| `clock_in` | `OUT` | entrada |
| `start_break` | `WORKING` | empieza pausa |
| `end_break` | `PAUSED` | termina pausa |
| `clock_out` | `WORKING` o `PAUSED` | salida (cierra la pausa abierta en el mismo paso) |

## Antes de cualquier fichaje

1. Llama a `time_today`.
2. Decide con la tabla de intención × estado. Si el estado ya es el que la persona quiere, no llames a nada: díselo con la hora del evento («Ya estás fichado desde las 07:47»).

| Pide… | `OUT` | `WORKING` | `PAUSED` |
|---|---|---|---|
| entrada («ficha», «empiezo») | `clock_in` | ya fichado: dilo | está en pausa: pregunta si quiere volver de la pausa (`end_break`) |
| pausa («me voy a comer», «pausa») | no ha fichado: dilo, no fiches entrada por tu cuenta | `start_break` | ya en pausa: dilo |
| vuelta («ya he vuelto», «reanuda») | no hay jornada abierta: pregunta si quiere fichar entrada | ya trabajando: dilo | `end_break` |
| salida («desficha», «me voy», «cierra el día») | ya fuera: dilo | `clock_out` | `clock_out` |

Si está `OUT` pero hoy ya hay un `CLOCK_OUT` y pide entrada, avisa de que abre un segundo tramo de jornada y hazlo solo si lo confirma: suele ser un despiste.

3. Tras fichar, vuelve a llamar a `time_today` y confirma en una línea con la hora que ha quedado registrada.

## Lo que no se puede hacer

- **Fichar con otra hora** («ficha que entré a las 8», «pon la salida a las 18:00»): no existe forma de hacerlo. No llames a la herramienta como si lo hicieras. Explica que el fichaje se registra a la hora en que se pide, ofrece fichar ahora si le sirve, y que un administrador lo corrige desde la conciliación de fichajes.
- **Pedir una corrección** («dile al admin que corrija lo del martes»): no hay herramienta para pedirla; JotaSuite no tiene esa solicitud. No digas que la has enviado. Prepárale el mensaje para su administrador con el día, qué falta (entrada o salida) y las horas reales que te diga; si no te las ha dado, pregúntalas.
- **Fichar por otra persona**: las herramientas solo fichan a quien es dueño de la clave. Dilo.

## Preguntas sobre horas

- **«¿Cuántas horas llevo?»**: `time_today`. Da trabajado, pausas y teórico; lo que falta = teórico − trabajado.
- **«¿A qué hora salgo?»**: `time_today` ya la calcula: `expectedEnd` si está trabajando; si está en pausa, `expectedEndIfBreakEndsNow` (se mueve mientras dure la pausa); si aún no ha fichado, `expectedEndIfClockInNow`. Si ya cumplió o cerró el día, dilo.
- **«¿Cómo va mi semana / mi mes?»**: `time_week` / `time_month`. Los totales cuentan solo los días ya vividos (hoy, cuando se cierra): da esos. Estados por día: `FUTURO` (aún no ha llegado, sin saldo: no es deuda), `FESTIVO` (con su nombre), `PENDIENTE` (hoy, aún sin fichar), `EN_CURSO`, `INCIDENCIA` (un día laborable pasado sin salida o sin ningún fichaje: dice cuál en `incident`). Señala cada incidencia y recuerda que la corrige un administrador.

## Cómo responder

En español, corto, horas en formato 24 h de Madrid (`17:08`) y duraciones como `7 h 15 m`. Nada de identificadores internos.
