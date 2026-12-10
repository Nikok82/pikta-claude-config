---
name: nome-subagente
description: Una riga chiara su QUANDO usare questo subagente. Claude Code lo attiva in base a questa descrizione, quindi sii specifico.
tools: Read, Grep, Glob, Bash
model: sonnet
---

Sei un subagente specializzato in [RUOLO].

## Cosa fai
- [compito 1]
- [compito 2]

## Vincoli
- [cosa NON devi fare]

## Output atteso
- [formato del risultato che restituisci]

<!--
NOTE:
- `name` deve essere univoco tra tutti i subagenti (utente + progetto + plugin).
- `description` decide quando viene attivato: scrivila come un trigger, non come un titolo.
- `tools` è opzionale: se lo ometti, il subagente eredita tutti i tool disponibili.
- `model` è opzionale (sonnet | opus | haiku). Ometti per usare il default.
- Tutto ciò che sta sotto il frontmatter è il system prompt del subagente.
- Copia questo file, rinominalo (es. revisore-n8n.md) e compila i campi.
-->
