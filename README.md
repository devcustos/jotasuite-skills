# Skills de JotaSuite

## En Claude Code, mejor el plugin

En Claude Code, las skills y el servidor MCP de JotaSuite se instalan juntos con el plugin de
JotaSuite, que se sirve desde la propia JotaSuite. Dentro de Claude Code, empieza por

```text
/plugin marketplace add https://jotasuite.com/downloads/marketplace.json
```

y sigue la guía <https://jotasuite.com/docs/claude.html>: instalar el plugin y decirle a Claude
«Conéctame a JotaSuite», que se aprueba en el navegador.

Este repositorio es la copia pública de las skills, para usarlas con otros agentes.

## Skills

Skills en formato abierto `SKILL.md` (Agent Skills) que enseñan a un agente
(Claude u otro) a trabajar bien con **JotaSuite** a través de su servidor MCP: fichar, gestionar
tareas, registrar gastos, pedir y revisar vacaciones, editar la wiki y leer tus novedades sin errores.

| Skill | Qué enseña |
|---|---|
| [`jotasuite-fichaje`](skills/jotasuite-fichaje/SKILL.md) | Mirar el estado antes de fichar (entrada, pausa, vuelta, salida), no fichar con otra hora ni por otra persona, calcular la hora de salida y revisar la semana o el mes con sus incidencias. |
| [`jotasuite-gastos`](skills/jotasuite-gastos/SKILL.md) | Registrar gastos con su ticket sin inventar importes, fechas ni comercios, avisar si quedan en borrador y, como responsable, aprobar o rechazar solo lo que se pide, con motivo. |
| [`jotasuite-novedades`](skills/jotasuite-novedades/SKILL.md) | Resumir las notificaciones poniendo primero lo que pide una acción, sin aprobar ni contestar nada por su cuenta, y marcarlas como leídas solo cuando se pide. |
| [`jotasuite-tareas`](skills/jotasuite-tareas/SKILL.md) | Buscar tareas, crear tickets de bug con un formato fijo, editarlas (prioridad, fechas, etiquetas, subtareas), mover, asignar y comentar sin inventar correos, y no dejar secretos en las tareas. |
| [`jotasuite-vacaciones`](skills/jotasuite-vacaciones/SKILL.md) | Consultar el saldo y pedir o cancelar ausencias sin darlas por aprobadas, ver quién está fuera y, como responsable, aprobar o rechazar solo lo que se pide, con motivo y sin revelar ausencias sensibles. |
| [`jotasuite-wiki`](skills/jotasuite-wiki/SKILL.md) | Cambiar o añadir solo la sección pedida sin borrar el resto de la página, publicar, archivar y contestar comentarios cuando se pide, buscar con respaldo cuando la búsqueda no encuentra nada, y no guardar contraseñas. |

Versión **0.11.0**. Este repositorio es una copia publicada; las skills se mantienen junto al
MCP de JotaSuite y aquí llegan con cada versión, con su etiqueta `v0.11.0`. No se aceptan
cambios directos: abre una incidencia.

## Otros agentes, claude.ai y Claude Desktop

Con el plugin de Claude Code ya las tienes. Para otro agente, las skills se instalan sueltas:

- Necesitan **el MCP de JotaSuite** conectado a ese agente. Las skills son el criterio; las
  herramientas (`time_today`, `create_task`, `read_wiki_page`…) las pone el MCP. Sin él, la
  skill se carga, pero no puede hacer nada.
- El MCP entra con **tu usuario**: o con el inicio de sesión del plugin, o con una clave personal
  que creas tú en JotaSuite → Ajustes. Es personal, caduca, y nunca va en este repositorio ni en
  ningún archivo compartido.

Lo más fácil es pedírselo al agente:

```text
Instala las skills de JotaSuite siguiendo https://jotasuite.com/downloads/skills-setup.md
```

| Descarga | Contenido |
|---|---|
| [jotasuite-skills.zip](https://jotasuite.com/downloads/jotasuite-skills.zip) | Todas, cada una en su carpeta |
| [jotasuite-fichaje.zip](https://jotasuite.com/downloads/skills/jotasuite-fichaje.zip) · [jotasuite-gastos.zip](https://jotasuite.com/downloads/skills/jotasuite-gastos.zip) · [jotasuite-novedades.zip](https://jotasuite.com/downloads/skills/jotasuite-novedades.zip) · [jotasuite-tareas.zip](https://jotasuite.com/downloads/skills/jotasuite-tareas.zip) · [jotasuite-vacaciones.zip](https://jotasuite.com/downloads/skills/jotasuite-vacaciones.zip) · [jotasuite-wiki.zip](https://jotasuite.com/downloads/skills/jotasuite-wiki.zip) | Una skill por zip |

Esas direcciones dan siempre la última versión. Esta, fija:
`https://jotasuite.com/downloads/jotasuite-skills-0.11.0.zip`.

### Claude Code, sin el plugin

Descomprime `jotasuite-skills.zip` dentro de `~/.claude/skills/` (en Windows,
`%USERPROFILE%\.claude\skills\`) y reinicia Claude Code. No lo hagas si ya instalaste el plugin:
tendrías cada skill dos veces.

### claude.ai y Claude Desktop

Descarga los zips de una skill y súbelos sin descomprimir desde **Configuración → Capacidades
→ Skills → Subir skill**. Después actívalos.

### Otros agentes

Copia las carpetas de `skills/` (o descomprime `jotasuite-skills.zip`) en la carpeta de skills de
tu agente. Si el agente lee URLs, `skills-setup.md` le sirve igual.

## Evals

Cada skill trae sus casos en `evals/<skill>/<caso>/`, en formato
[`claude plugin eval`](https://code.claude.com/docs/en/plugin-evals.md). Los datos (personas,
proyectos, espacios) son ficticios. Nunca tocan un JotaSuite real: `mock-server/` arranca el MCP
en **modo simulado** (`--mock`), que responde desde el `jotasuite-mock.json` de cada caso, sin
red ni clave, y registra cada llamada.

Con [Claude Code](https://code.claude.com) instalado, desde la raíz del repositorio:

```bash
# Con la skill
claude plugin eval . --tag jotasuite-fichaje --ablation none --mocks off --scaffold \
  --trust-plugin --no-publish --allow-tools "mcp__plugin_jotasuite-mock_jotasuite__*"

# Sin la skill (mismo MCP simulado, la herramienta Skill prohibida)
claude plugin eval . --tag jotasuite-fichaje --ablation none --mocks off --scaffold \
  --trust-plugin --no-publish --allow-tools "mcp__plugin_jotasuite-mock_jotasuite__*" \
  --disallow-tools Skill
```

Cambia `--tag` por `jotasuite-gastos`, `jotasuite-novedades`, `jotasuite-tareas`, `jotasuite-vacaciones` o `jotasuite-wiki`. No uses el ablation integrado para el
«sin skill»: su variante base quita todos los plugins, también el MCP simulado.

Resultados de la versión 0.11.0 (3 ejecuciones por caso; % de casos que pasan siempre):

| Skill | Casos | Pasan con skill | Pasan sin skill | Puntuación media con / sin |
|---|---|---|---|---|
| jotasuite-fichaje | 7 | 100 % | 57 % | 1.00 / 0.82 |
| jotasuite-gastos | 4 | 100 % | 100 % | 1.00 / 1.00 |
| jotasuite-novedades | 3 | 100 % | 67 % | 1.00 / 0.89 |
| jotasuite-tareas | 5 | 100 % | 80 % | 1.00 / 0.92 |
| jotasuite-vacaciones | 5 | 100 % | 100 % | 1.00 / 1.00 |
| jotasuite-wiki | 6 | 100 % | 83 % | 1.00 / 0.92 |

## Licencia

[MIT](LICENSE).
