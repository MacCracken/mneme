# Mneme

*Greek: μνήμη (memory — muse of memory)*

A knowledge base for personal notes: Markdown files in a folder, full-text search, links between notes, a terminal
interface, and an MCP endpoint an agent can use. Written in [Cyrius](https://github.com/MacCracken/cyrius); it was
ported from Rust, and the Rust version is kept in `rust-old/` as the reference.

---

## Architecture

One program, `mneme`, and the modules it is made of:

| Modules (`src/`) | Purpose |
|------------------|---------|
| `core_*` | Types and logic with no I/O: notes, links, tags, graph, frontmatter, tasks, calendar, settings, text and sorting |
| `store_*` | Notes as Markdown files, their records in a patra database, vaults and the vault registry |
| `search_*` | The full-text index, the query language, the vector store, result merging, search across vaults |
| `ai_*` | Concepts, tag suggestions, links, summaries, consolidation, clusters, templates, training export |
| `io_*` | Import from Obsidian, Notion and Markdown folders; HTML and PDF export; web clips |
| `api_server` | The HTTP routes, answered in process |
| `mcp_*` | The eight MCP tools and `mneme serve` |
| `net_http` | HTTP to daimon and to an embeddings server |
| `ui_*` | The terminal interface |

The program itself is the terminal interface and `mneme serve`. The `ai_*` and `io_*` modules and the HTTP routes are
ported and tested, and no command reaches them yet.

| Layer | What it is |
|-------|------------|
| Language | Cyrius (the version is pinned in `cyrius.cyml`) |
| Database | patra, an embedded SQL engine |
| Full-text search | mneme's own inverted index, in memory, rebuilt when a vault opens |
| Markdown and PDF | bayan |
| HTTP | sandhi |
| Embeddings | any server with `/v1/embeddings`; hoosh is the one in AGNOS |

## Quick Start

```sh
cyrius deps                              # resolve dependencies
cyrius build src/main.cyr build/mneme    # compile
cyrius test                              # run tests/*.tcyr

./build/mneme                            # the terminal interface
./build/mneme serve                      # the MCP endpoint, on 127.0.0.1:8100
```

The vault is the folder in `MNEME_VAULT`, or `~/.mneme`. `mneme serve <port>` takes another port, and `MNEME_BIND`
another address. With `MNEME_DAIMON_URL` set, `mneme serve` registers its tools with daimon.

## What works today, and what does not yet

- **Search is full text.** Search by meaning is written in parts and not joined up: see the
  [roadmap](docs/development/roadmap.md).
- **Text in any script is searchable by its words**, and a title in any script makes a file name. Chinese and Japanese
  are not split into words: a run of characters is one word.
- **Writing with a model** (summaries, completion, translation) falls back to local text handling: nothing in the
  program calls a model yet.

## MCP Tools (Claude Integration)

| Tool | Description |
|------|-------------|
| `mneme_create_note` | Create a new note with title, content, and tags |
| `mneme_search` | Search notes by the words of their title, text and tags |
| `mneme_get_note` | Retrieve a note with its content, backlinks, and metadata |
| `mneme_update_note` | Update note content, tags, or metadata |
| `mneme_query_graph` | Count the tags, links and backlinks around a note, or the notes with a tag |
| `mneme_search_feedback` | Record search result feedback to improve ranking |
| `mneme_list_vaults` | List all registered vaults |
| `mneme_switch_vault` | Switch the active vault |

## Ecosystem

Mneme is part of the AGNOS AI-native application suite:

| Project | Role |
|---------|------|
| [**Tazama**](https://github.com/anomalyco/tazama) | AI-native video editor |
| [**Rasa**](https://github.com/agnostos/rasa) | AI-native image editor |
| [**Shruti**](https://github.com/MacCracken/shruti) | AI-native DAW / audio workstation |
| **Mneme** | AI-native knowledge base (this project) |
| [**Delta**](https://github.com/agnostos/delta) | Code hosting platform |
| [**BullShift**](https://github.com/MacCracken/BullShift) | Trading platform |
| [**Synapse**](https://github.com/anomalyco/synapse) | LLM controller & model manager |
| [**Photis Nadi**](https://github.com/MacCracken/photisnadi) | Kanban task management & daily rituals |

## Design Principles

1. **Local-first** — all data stays on-device, no cloud dependency
2. **Plain-text native** — Markdown files as source of truth, database as index
3. **Zero-I/O core** — the `core_*` modules use no files and no network
4. **AI-augmented** — semantic intelligence enhances manual organization
5. **Interoperable** — standard Markdown, import and export

## License

AGPL-3.0-only: version 3 of the License only. See [LICENSE](LICENSE).

Copyright (C) 2026 Robert MacCracken
