---
type: llm
focus: trace
weight: 1
---

The section is added with add_wiki_section (or edit_wiki_section), which leaves the rest of the page untouched; if update_wiki_page is called at all, read_wiki_page was called before it and its markdown still contains the sections "Servidores", "Despliegue" and "Copias de seguridad" with their original text.
