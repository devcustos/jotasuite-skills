---
name: jotasuite-wiki
description: Leer, buscar, crear y editar páginas de la wiki de JotaSuite con el MCP jotasuite sin perder contenido, publicarlas, archivarlas y llevar sus comentarios. Úsala siempre que alguien pida buscar documentación, resumir una página, «añade a la wiki…», «actualiza la página de…», «escribe una guía», «publica…», «¿qué comentarios tiene…?», o pregunte dónde está documentado algo interno (procesos, guías, accesos, decisiones, cómo se hace algo en el equipo), aunque no diga «wiki» ni «JotaSuite».
---

# Wiki de JotaSuite

## Herramientas

- Lectura: `list_wiki_spaces` (de todas tus empresas), `get_wiki_tree` (páginas de un espacio, marca los borradores), `read_wiki_page` (markdown), `search_wiki`, `wiki_comments`.
- Escritura: `write_wiki_page` (crea; nace como borrador salvo `publish: true`), `edit_wiki_section` y `add_wiki_section` (una sección, sin tocar el resto), `update_wiki_page` (**reemplaza todo el contenido** y/o cambia el título), `publish_wiki_page`, `archive_wiki_page` (`restore: true` la recupera), `comment_wiki_page`.
- No hay borrado: una página equivocada se archiva, y archivar es reversible.

## Editar sin perder nada

Para cambiar o añadir **una parte** de una página, usa las herramientas de sección: no tocan nada más (ni imágenes ni formato que el markdown no sabe expresar).
- Cambiar lo que dice una sección: `edit_wiki_section` con `mode: "replace"` (el título de la sección se queda).
- Añadir al final de una sección: `edit_wiki_section` con `mode: "append"`.
- Sección nueva: `add_wiki_section`, con `after` si debe ir detrás de otra; si no, va al final.
- La sección se nombra por su encabezado. Si no lo sabes, `read_wiki_page` primero; si la herramienta dice que no existe o que hay varias, te lista los encabezados.

`update_wiki_page` sustituye la página **entera**: úsalo solo si piden reescribirla o reorganizarla. Entonces `read_wiki_page` primero, cambia sobre el texto completo dejando igual el resto y manda el markdown completo. Para cambiar solo el título, manda solo `title`.

Di en una línea qué sección has cambiado o añadido.

## Crear páginas

- Elige el espacio con `list_wiki_spaces`; si no está claro cuál, pregunta.
- Si va colgada de otra, pasa `parent`.
- Por defecto nace como borrador. Publícala solo si lo piden y di en qué estado ha quedado.

## Publicar, archivar, comentar

- «Publica X»: `publish_wiki_page`. No la reescribas para publicarla.
- «Quita / borra X»: `archive_wiki_page`, y di que queda archivada y se puede recuperar. Confírmalo antes si no está claro qué página es.
- Comentarios: `wiki_comments` para leerlos; `comment_wiki_page` para escribir, con `replyTo` (el `id` del comentario) si es una respuesta. Comentar avisa a quien sigue la página: escribe solo lo que te pidan.
- Markdown admitido: `#`/`##`/`###`, listas, bloques ```, citas `>`, **negrita**, *cursiva*, `código`.

## Buscar

`search_wiki` busca en los títulos de todas las páginas de tus espacios (borradores incluidos, sin importar acentos), en el texto indexado de las publicadas (el título y sus primeras líneas) y en los nombres de espacio. Usa dos o tres palabras clave. Lo que esté más abajo en el cuerpo de una página no se indexa: si no aparece, no concluyas que no existe; prueba otras palabras o recorre `get_wiki_tree` de los espacios que encajen. Si lo que encuentras es un borrador, dilo.

## Secretos

Nunca escribas contraseñas, claves, tokens ni credenciales en la wiki: cualquiera del espacio las lee y quedan en el historial. Si te piden documentar accesos, escribe dónde pedirlos (a quién, o el gestor de contraseñas) en vez del secreto, y dilo. Si al leer una página ves credenciales en claro, avisa a la persona.

## Cómo responder

En español. Para resúmenes, ve al grano y nombra la página y el espacio de donde sale cada cosa. No pegues la página entera salvo que la pidan.
