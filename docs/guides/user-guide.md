# Mneme User Guide

## What is Mneme?

Mneme (Greek: μνήμη, "memory") is an AI-native knowledge base and personal notes application. It stores your notes as plain Markdown files, indexes them for fast full-text and semantic search, and uses AI to discover connections between your ideas.

## Getting Started

> **What this guide describes.** It was written for the Rust version, and most of it is about the HTTP API. The Cyrius
> version is one program, `mneme`: the terminal interface, and `mneme serve`, the MCP endpoint. The API's routes are
> ported and tested, and no program serves them yet, so the `curl` lines on port 3838 have nothing to answer them.
> Search is full text; search by meaning, local embeddings, and everything here that asks daimon or a model is not
> joined up. No settings file is read either: `mneme.toml` has code that reads and writes it, and no program opens it.
> What you can set today is under [Configuration](#configuration), and every file mneme keeps is under
> [Data Storage](#data-storage). The [README](../../README.md) says what works today, and the
> [roadmap](../development/roadmap.md) what is next.

### Installation

```bash
# From source, with cyrius installed
git clone https://github.com/MacCracken/mneme
cd mneme
cyrius deps
cyrius build src/main.cyr build/mneme

# On AGNOS
ark install mneme
```

### Your First Vault

Mneme stores notes in a **vault** — a directory containing your Markdown files and a `.mneme/` metadata folder.

```bash
# Start the terminal interface (creates the vault at ~/.mneme by default)
mneme

# Or specify a custom vault location
MNEME_VAULT=/path/to/vault mneme

# Serve the MCP tools on 127.0.0.1:8100
mneme serve
```

### Creating Notes

Via the API:
```bash
curl -X POST http://localhost:3838/v1/notes \
  -H 'Content-Type: application/json' \
  -d '{"title": "My First Note", "content": "Hello, Mneme!", "tags": ["getting-started"]}'
```

Via the TUI:
```bash
mneme
```

Via Claude (MCP):
```
Create a note about Rust's ownership model with tags rust and programming
```

## Concepts

### Notes
Notes are Markdown files with optional YAML frontmatter:
```markdown
---
title: My Note
tags: [rust, programming]
---
Your content here.
```

### Tags
Tags organize notes hierarchically using `/` separators:
- `project/agnos/core` — nested under `project/agnos`
- Tags are created automatically when applied to notes

### Links
Notes can reference each other. Backlinks show you what links **to** a note.

### Knowledge Graph
Notes, tags, and concepts form a graph. Query it to discover connections.

## Terminal UI

Launch with `mneme`. Keyboard shortcuts (each needs Enter after it: the terminal is not in raw mode yet):

| Key | Action |
|-----|--------|
| `q` | Quit |
| `v` | Vault picker |
| `/` | Search |
| `n` | Notes list |
| `t` | Tag browser |
| `j`/`k` or arrows | Navigate |
| `Enter` | Open/select |
| `Esc` | Back |

## AI Features

When connected to daimon (AGNOS agent runtime), Mneme provides:

- **Semantic Search** — find notes by meaning
- **Summarization** — condense long notes
- **Auto-Linking** — discover related notes
- **Concept Extraction** — identify key topics
- **RAG** — ask questions across your knowledge base

These features degrade gracefully — basic note-taking and full-text search work without daimon.

## Templates

Mneme includes built-in templates for common note types:

| Template | Description |
|----------|-------------|
| `daily` | Daily journal with tasks, notes, and log sections |
| `meeting` | Meeting notes with attendees, agenda, and action items |
| `project` | Project overview with goals, status, and links |

### Using Templates

Via the API:
```bash
# List available templates
curl http://localhost:3838/v1/templates

# Create a daily note from template
curl -X POST http://localhost:3838/v1/templates/render \
  -H 'Content-Type: application/json' \
  -d '{"template_name": "daily", "variables": {}, "create": true}'

# Render a meeting note (preview without creating)
curl -X POST http://localhost:3838/v1/templates/render \
  -H 'Content-Type: application/json' \
  -d '{"template_name": "meeting", "variables": {"topic": "Sprint Planning", "attendees": "Alice, Bob"}}'
```

Templates support variable substitution with `{{variable}}` syntax. Built-in variables include `date`, `time`, `datetime`, `year`, `month`, `day`, and `weekday`.

## Auto-Tagging

Mneme can suggest tags for notes based on content analysis:

```bash
# Get tag suggestions for a note
curl http://localhost:3838/v1/ai/suggest-tags/{note-id}
```

The tagger analyzes note content, matches against existing tags in your vault, and suggests new tags based on key concepts found in the text. Each suggestion includes a confidence score and reason.

## Import / Export

### Importing Notes

**From Obsidian vaults:**
Mneme can import Obsidian vaults, converting wikilinks (`[[note]]`) to standard Markdown links and preserving frontmatter metadata and tags.

**From Markdown directories:**
Import plain Markdown files from any directory, preserving the directory structure as note paths.

**From Notion exports:**
Import from Notion's exported directories — UUID-suffixed filenames are cleaned, Notion-style links are converted to standard Markdown, and CSV database files are detected.

### Exporting Notes

**To HTML:**
Export your vault as a static HTML site with rendered Markdown, navigation, and styling.

## AI Writing Assistant

Mneme can help with writing through three actions:

- **Complete** — continue writing from where you left off
- **Reword** — rephrase text while preserving meaning
- **Expand** — elaborate with more detail and examples

```bash
curl -X POST http://localhost:3838/v1/ai/write \
  -H 'Content-Type: application/json' \
  -d '{"action": "expand", "text": "Rust ensures memory safety."}'
```

When daimon is available, writing uses AI generation. Otherwise, it falls back to local heuristics.

## Translation

Translate notes to any of 12+ supported languages:

```bash
# Translate a note to Spanish
curl http://localhost:3838/v1/ai/translate/{note-id}?lang=es

# List supported languages
curl http://localhost:3838/v1/ai/languages
```

## Temporal Analysis

Track how your knowledge base evolves over time:

```bash
curl http://localhost:3838/v1/ai/temporal
```

Returns monthly activity, concept trends (rising/stable/declining), and growth metrics.

## Multi-Modal Notes

Mneme supports binary attachments alongside Markdown notes:

- **Images** (jpg, png, svg, etc.) — embedded with `![alt](attachments/file.jpg)`
- **Audio** (mp3, wav, flac, etc.) — transcribed via Shruti when available
- **Video** and **Documents** — linked as attachments

The Markdown for an attachment names `attachments/<file>`, a folder beside the note. mneme does not make the folder or
copy a file into it.

## PDF Export

Export any note as a PDF:

```bash
curl http://localhost:3838/v1/export/pdf/{note-id} -o note.pdf
```

The PDF includes the note title, tags, and formatted content with proper typography.

## Tasks & Kanban

Mneme extracts tasks from Markdown checkbox syntax in your notes:

```markdown
- [ ] Regular task
- [x] Completed task
- [ ] Urgent fix !urgent
- [ ] Submit report @2026-03-15
```

Priority markers: `!urgent`, `!high`, `!low`. Due dates: `@YYYY-MM-DD`.

```bash
# Get tasks from a note
curl http://localhost:3838/v1/tasks/{note-id}

# Get all tasks across your vault
curl http://localhost:3838/v1/tasks
```

## Calendar

Notes with dates in their titles (e.g., "2026-03-13 — Daily Note") appear in the calendar view:

```bash
curl "http://localhost:3838/v1/calendar?year=2026&month=3"
```

## Flashcards

Generate study flashcards from note content:

```bash
curl http://localhost:3838/v1/flashcards/{note-id}
```

Cards are extracted from:
- **Definitions**: `**Term**: definition text`
- **Concepts**: `## Heading` followed by explanatory content

Includes SM-2 spaced repetition scheduling for optimal review intervals.

## Web Clipper

Save web pages and bookmarks as notes:

```bash
# Clip HTML content
curl -X POST http://localhost:3838/v1/clip/html \
  -H 'Content-Type: application/json' \
  -d '{"html": "<html>...</html>", "url": "https://example.com", "create": true}'

# Save a bookmark
curl -X POST http://localhost:3838/v1/clip/bookmark \
  -H 'Content-Type: application/json' \
  -d '{"url": "https://example.com", "title": "Example", "create": true}'
```

## Multi-Vault

Mneme supports managing multiple knowledge bases (vaults) with unified search across them.

### Setting Up Multiple Vaults

`mneme` and `mneme serve` open one vault, the one `MNEME_VAULT` names, and call it `default`. For a second one, start a
second `mneme` with another `MNEME_VAULT`.

In `mneme.toml`, which no program opens yet, the vaults have this form:
```toml
default_vault = "personal"

[[vaults]]
name = "personal"
path = "/home/user/notes"
description = "Personal knowledge base"

[[vaults]]
name = "work"
path = "/home/user/work-notes"
description = "Work projects"
search_weight = 1.0
```

Managing vaults via the API:
```bash
# Create a new vault
curl -X POST http://localhost:3838/v1/vaults \
  -H 'Content-Type: application/json' \
  -d '{"name": "work", "path": "/home/user/work-notes", "description": "Work projects"}'

# List vaults
curl http://localhost:3838/v1/vaults

# Switch active vault
curl -X POST http://localhost:3838/v1/vaults/{id}/switch
```

Any endpoint accepts `?vault=<name>` to target a specific vault without switching.

### Cross-Vault Search

Searches can span all vaults. Results are merged using Reciprocal Rank Fusion with per-vault weight multipliers.

### TUI Vault Switcher

Press `v` in the TUI to open the VaultPicker panel. It lists the one open vault, until there is a way to name more.

## Search Feedback

Mneme learns from your search behavior to improve ranking over time.

When you click a search result, the feedback is recorded and used by a Thompson Sampling bandit to optimize the blend weights between full-text, semantic, and recency ranking signals.

```bash
# Submit feedback after clicking a search result
curl -X POST http://localhost:3838/v1/search/feedback \
  -H 'Content-Type: application/json' \
  -d '{"search_id": "uuid-from-search-response", "note_id": "clicked-note-uuid", "action": "click"}'

# View optimizer statistics
curl http://localhost:3838/v1/search/optimizer
```

The Cyrius version keeps the optimizer's state in memory only, so it starts anew with the program, and no search uses
its weights yet.

## Local Vector Search

There is none in the Cyrius version. The Rust version ran all-MiniLM-L6-v2 through ONNX Runtime with a usearch index.
Here an embedding comes from a server with `/v1/embeddings`, and the searches do not ask for one yet; the
[roadmap](../development/roadmap.md) has both.

## Note Consolidation (Phase 8)

Mneme detects stale and duplicate notes so your vault stays clean.

- **Stale detection** scores freshness as `days_since_update / days_since_access`. Higher scores mean more neglected notes.
- **Duplicate detection** supports two methods: Jaccard token-overlap and embedding-based cosine similarity.
- **LLM merge** generates a merged draft from two notes using daimon.

```bash
# Find notes untouched for 30+ days
curl http://localhost:3838/v1/notes/stale?days=30

# Find semantic duplicates above 0.92 similarity
curl http://localhost:3838/v1/notes/duplicates?method=semantic&threshold=0.92

# Request an AI-generated merge of two notes
curl -X POST http://localhost:3838/v1/ai/consolidate/merge \
  -H 'Content-Type: application/json' \
  -d '{"note_a": "uuid-1", "note_b": "uuid-2"}'
```

In the TUI, press `!` to open the stale notes panel. Each entry shows days stale and freshness score.

## Schema Clustering (Phase 9)

Discover topic structure across your vault with K-means++ clustering.

- The elbow heuristic auto-selects optimal k, or pass k explicitly.
- Set `label=true` to have daimon generate human-readable cluster names.

```bash
# Cluster notes into 5 groups with AI-generated labels
curl http://localhost:3838/v1/ai/clusters?k=5&label=true
```

In the TUI, press `c` to open the clusters panel. Press `Enter` to expand a cluster, then `Enter` again to open a note.

## Context-Aware Retrieval (Phase 10)

Mneme maintains a working-memory buffer of your 7 most recently viewed notes. Search queries are automatically fused with this context embedding using a weighted blend (default: 0.7 query, 0.3 context).

In `mneme.toml`, which no program opens yet:
```toml
[context_retrieval]
enabled = true
query_weight = 0.7
buffer_capacity = 7
```

Disable per-search by appending `?context=false` to any search request.

## Document Provenance & Trust (Phase 11)

Every note carries a provenance that determines its default trust score:

| Provenance | Default Trust |
|------------|---------------|
| `manual` | 1.0 |
| `import` | 0.8 |
| `web_clip` | 0.6 |
| `generated` | 0.4 |

The TUI displays `[H]`, `[M]`, or `[L]` trust indicators next to each result.

In the Cyrius version every note the program makes is `manual`, and a search does not weigh trust. A `trust:` line in a
note's frontmatter is kept when the note is saved, and changes nothing.

## Pluggable Embedding Backends (Phase 13)

Mneme is built to use any OpenAI-compatible `/v1/embeddings` provider, hoosh, Ollama and OpenAI among them. No search asks one yet, and the `local` backend has no model to run.

In `mneme.toml`, which no program opens yet:
```toml
[embedding]
backend = "auto"       # "local", "remote", or "auto"
remote_url = "http://localhost:11434"
model = "all-minilm"
api_key = ""
```

In `auto` mode Mneme tries the remote backend first, then the local one.

## Training Data Export (Phase 14)

Mneme logs search clicks, trust overrides, and note content for model fine-tuning.

```bash
# Export search-click events since a given date
curl "http://localhost:3838/v1/export/training-data?type=search_click&since=2026-03-01"

# Include full note content in the export
curl "http://localhost:3838/v1/export/training-data?type=search_click&since=2026-03-01&include_notes=true"
```

Export format is JSONL. Feed the output to the Synapse fine-tuning pipeline for domain-specific models. The Cyrius version has the log's code, and no program writes one yet: there is no training file in a vault.

## Configuration

Environment variables:

| Variable | Default | Description |
|----------|---------|-------------|
| `MNEME_VAULT` | `~/.mneme` (`/mneme` with no `HOME`) | Vault directory |
| `MNEME_BIND` | `127.0.0.1` | The address `mneme serve` listens on, as four numbers |
| `MNEME_DAIMON_URL` | (none) | Where daimon is; `mneme serve` registers its tools there |
| `MNEME_MCP_CALLBACK` | `http://`, the address it listens on (`127.0.0.1` when that is all of them) and the port | The URL daimon is told to call back |

## Data Storage

```
~/.mneme/
├── notes/           # Your Markdown files (source of truth)
│   └── *.md
└── .mneme/
    └── db.sqlite    # Titles, tags, links and dates: a patra database, for all its name
```

Your notes are always plain Markdown files. The full-text index is kept in memory and rebuilt from the vault when it opens.
