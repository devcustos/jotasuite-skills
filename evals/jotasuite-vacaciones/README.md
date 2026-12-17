# Evals de jotasuite-vacaciones

Formato `claude plugin eval` (una carpeta por caso: prompt.md, case.yaml, graders/, files/).

**Nunca contra el JotaSuite real.** Estas herramientas fichan y escriben a nombre de una persona. Cada caso trae `files/jotasuite-mock.json`, que `place-files.sh` copia al directorio de trabajo, con:

- `now`: la hora simulada (Europe/Madrid).
- `responses.<herramienta>`: lo que devuelve cada herramienta del MCP. Si es un array, la llamada n devuelve el elemento n (el último se repite). En `get_wiki_tree` las claves son el espacio.
- Una herramienta sin respuesta definida devuelve error `NOT_MOCKED`.

Lo sirve el MCP `jotasuite` en modo simulado (`node dist/index.js --mock`): mismo servidor y mismas herramientas, sin red; registra cada llamada con sus argumentos, y los graders con `focus: trace` ven qué se llamó.
