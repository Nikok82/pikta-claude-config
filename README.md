# pikta-claude-config

Fonte unica (repository Git) di **subagenti, skill, comandi e server MCP** condivisi di Pikta / Niko.
Strutturata come **plugin marketplace di Claude Code**, così la stessa configurazione si usa su più macchine, nei progetti e — per la parte compatibile — anche nella chat claude.ai.

## Cosa arriva dove

| Elemento | Claude Code (ogni PC/progetto) | Chat claude.ai + Progetti |
|---|---|---|
| Subagenti (`agents/`) | ✅ | ❌ (non esistono in chat) |
| Slash command (`commands/`) | ✅ | ❌ |
| Skills (`skills/`) | ✅ | ✅ (da caricare sull'account) |
| Tools / MCP (`.mcp.json`) | ✅ | ✅ (connettori a livello account) |

## Struttura

```
pikta-claude-config/
├── .claude-plugin/
│   └── marketplace.json          # catalogo marketplace (name, owner, plugins)
└── plugins/
    └── pikta-core/
        ├── .claude-plugin/
        │   └── plugin.json       # manifest del plugin
        ├── agents/               # subagenti (.md con frontmatter)
        ├── commands/             # slash command (.md)
        ├── skills/               # skill (una cartella con SKILL.md ciascuna)
        └── .mcp.json             # definizioni server MCP
```

Regola d'oro: **solo `plugin.json` sta dentro `.claude-plugin/`**. Tutto il resto
(`agents/`, `commands/`, `skills/`, `.mcp.json`) sta nella root del plugin.

## Uso in Claude Code (ogni macchina)

```
/plugin marketplace add <url-del-repo-git>
/plugin install pikta-core@pikta
```

Poi verifica con `/agents`, `/help` (per i comandi) e la lista skill.
Per aggiornare dopo un push: `/plugin marketplace update pikta`.

## Uso nella chat claude.ai e nei Progetti

- **Skills**: carica le cartelle di `skills/` sull'account (Impostazioni > Skills).
- **MCP / Tools**: collega gli stessi server come connettori a livello account.

## Aggiungere roba nuova

- Nuovo subagente → copia `agents/TEMPLATE.md`, rinominalo, compila il frontmatter.
- Nuova skill → crea `skills/<nome>/SKILL.md`.
- Nuovo comando → crea `commands/<nome>.md`.
- Nuovo MCP → aggiungi una voce in `.mcp.json` (usa variabili d'ambiente per i token).

## Segreti

I token MCP vanno passati come variabili d'ambiente (`${NOME_VAR}`), mai scritti
in chiaro nei file committati: questo repo può essere condiviso con altri utenti.
