# Mneme API Reference

> The routes are ported (`src/api_server.cyr`) and answered in process; no program serves them on a socket yet. What a
> route here says about a local embedding model, or about daimon, is the Rust version's: the Cyrius version has no
> local model and asks daimon nothing. `mneme serve` is the MCP endpoint, a different interface.

Base URL: `http://127.0.0.1:3838`

## Health

### GET /health
Returns server status and note count.

**Response:**
```json
{"status": "ok", "version": "2026.3.13", "notes_count": 42, "embedding_backend": "local", "embedding_dimension": 384}
```

> **Note:** The `embedding_backend` (string) and `embedding_dimension` (number) fields are also returned.

## Notes

### POST /v1/notes
Create a new note.

**Request:**
```json
{
  "title": "Note Title",
  "content": "Markdown content",
  "tags": ["tag1", "tag2"],
  "path": "optional/custom-path.md"
}
```

**Response:** `201 Created` with the full note object.

### GET /v1/notes?limit=50&offset=0
List notes, ordered by most recently updated.

### GET /v1/notes/{id}
Get a note with full content, tags, and backlinks.

### PUT /v1/notes/{id}
Update a note. All fields optional.

**Request:**
```json
{
  "title": "New Title",
  "content": "New content",
  "tags": ["new-tags"]
}
```

### DELETE /v1/notes/{id}
Delete a note. Returns `204 No Content`.

## Vaults

### GET /v1/vaults
List all registered vaults.

**Response:**
```json
[
  {
    "id": "uuid",
    "name": "Personal",
    "path": "/home/user/notes",
    "description": "Personal knowledge base",
    "is_default": true,
    "last_opened": "2026-03-15T10:00:00Z"
  }
]
```

### POST /v1/vaults
Register a new vault.

**Request:**
```json
{
  "name": "Work",
  "path": "/home/user/work-notes",
  "description": "Work knowledge base"
}
```

**Response:** `201 Created` with the vault object.

### GET /v1/vaults/{id}
Get vault details.

### PUT /v1/vaults/{id}
Update vault metadata (name, description).

### DELETE /v1/vaults/{id}
Unregister a vault. Returns `204 No Content`. Does not delete files.

### POST /v1/vaults/{id}/switch
Switch the active vault. Subsequent requests without `?vault=` use this vault.

**Response:**
```json
{"status": "switched", "vault_id": "uuid", "vault_name": "Work"}
```

> **Note:** All existing endpoints accept an optional `?vault=<name-or-id>` query parameter to target a specific vault without switching.

## Search

### GET /v1/search?q=query&limit=20
Full-text search across note titles, bodies, and tags. Supports `?vault=` parameter for vault-scoped search.

**Response:**
```json
{
  "search_id": "uuid",
  "results": [
    {
      "note_id": "uuid",
      "title": "Note Title",
      "path": "note.md",
      "snippet": "...matching text...",
      "score": 1.23,
      "trust": 0.87,
      "vault": "Personal"
    }
  ]
}
```

The `search_id` can be used with the feedback endpoint to improve future ranking. Each result includes a `trust` field (float 0.0–1.0). Use `?context=false` to disable context-aware retrieval.

### POST /v1/search/feedback
Record search result feedback (click-through signal) to improve ranking over time.

**Request:**
```json
{
  "search_id": "uuid",
  "note_id": "uuid",
  "action": "click",
  "query": "optional original query",
  "position": 2
}
```

The `query` and `position` fields are optional and used for richer click-through signals.

**Response:** `200 OK`

### GET /v1/search/optimizer
View retrieval optimizer arm statistics (Thompson Sampling bandit state).

**Response:**
```json
{
  "arms": [
    {"name": "balanced", "alpha": 10.5, "beta": 3.2, "selections": 42},
    {"name": "fulltext_heavy", "alpha": 5.1, "beta": 4.8, "selections": 20},
    {"name": "semantic_heavy", "alpha": 7.3, "beta": 2.1, "selections": 31},
    {"name": "recency_boost", "alpha": 3.0, "beta": 5.5, "selections": 12}
  ]
}
```

## Tags

### GET /v1/tags
List all tags.

### DELETE /v1/tags/{id}
Delete a tag.

## AI Endpoints

### GET /v1/ai/rag/query?q=question&top_k=5
Ask a question across all ingested notes (requires daimon).

**Response:**
```json
{
  "answer": "The answer text...",
  "sources": ["note-id-1", "note-id-2"],
  "eval": {
    "faithfulness": 0.82,
    "answer_relevance": 0.75,
    "chunk_utilization": 0.61,
    "overall": 0.76
  }
}
```

The `eval` field contains local-only token-overlap scores (0.0–1.0). The `overall` score is a weighted average: 50% faithfulness, 30% relevance, 20% utilization.

### GET /v1/ai/rag/stats
RAG pipeline statistics, daimon availability, and evaluation aggregates.

**Response includes:**
```json
{
  "eval_aggregates": {
    "avg_faithfulness": 0.78,
    "avg_relevance": 0.71,
    "avg_utilization": 0.55,
    "avg_overall": 0.71,
    "query_count": 42
  }
}
```

### POST /v1/ai/rag/ingest/{id}
Ingest a specific note into the RAG pipeline.

### GET /v1/ai/summarize/{id}
Summarize a note's content.

### GET /v1/ai/suggest-links/{id}?top_k=5
Get auto-link suggestions for a note.

### GET /v1/ai/concepts/{id}
Extract concepts (topics, entities, key terms) from a note.

### GET /v1/ai/suggest-tags/{id}
Suggest tags for a note based on content analysis.

**Response:**
```json
[
  {
    "tag": "rust",
    "confidence": 0.85,
    "reason": "matches existing vocabulary",
    "source": "vocabulary"
  }
]
```

## Templates

### GET /v1/templates
List all available templates.

**Response:**
```json
{
  "templates": [
    {
      "name": "daily",
      "description": "Daily journal / log note",
      "title_pattern": "{{date}} — Daily Note",
      "default_tags": ["daily"],
      "variables": []
    }
  ]
}
```

### POST /v1/templates/render
Render a template with variable substitution, optionally creating the note.

**Request:**
```json
{
  "template_name": "meeting",
  "variables": {"topic": "Sprint Planning", "attendees": "Alice, Bob"},
  "create": false
}
```

**Response:**
```json
{
  "title": "Meeting: Sprint Planning — 2026-03-13",
  "content": "# Meeting: Sprint Planning\n...",
  "tags": ["meeting"],
  "path": null,
  "created": false
}
```

## AI Writing

### POST /v1/ai/write
AI-assisted writing: complete, reword, or expand text.

**Request:**
```json
{
  "action": "complete",
  "text": "Rust is a systems programming language.",
  "context": "optional surrounding context"
}
```

Actions: `complete`, `reword`, `expand`

**Response:**
```json
{
  "original": "Rust is a systems programming language.",
  "result": "Rust is a systems programming language. Furthermore...",
  "action": "complete",
  "source": "daimon"
}
```

## Translation

### GET /v1/ai/translate/{id}?lang=es&source_lang=en
Translate a note's content to the target language.

**Response:**
```json
{
  "original": "Hello world.",
  "translated": "Hola mundo.",
  "source_language": "en",
  "target_language": "es",
  "word_count": 2,
  "source": "daimon"
}
```

### GET /v1/ai/languages
List supported translation languages.

## Temporal Analysis

### GET /v1/ai/temporal
Analyze knowledge evolution across all notes.

**Response:**
```json
{
  "total_notes": 42,
  "date_range": ["2026-01-01", "2026-03-13"],
  "activity_by_month": [{"period": "2026-03", "notes_created": 5, "notes_updated": 3, "total_words": 2500}],
  "concept_trends": [{"term": "rust", "trend": "rising", "total_occurrences": 15}],
  "most_active_month": "2026-03",
  "avg_words_per_note": 150
}
```

## Export

### GET /v1/export/pdf/{id}
Export a note as a PDF file.

Returns binary PDF with `Content-Type: application/pdf` and `Content-Disposition` header.

## Tasks / Kanban

### GET /v1/tasks
Get all tasks extracted from all notes.

**Response:**
```json
{
  "tasks": [{"id": "uuid", "note_id": "uuid", "text": "Do something", "completed": false, "priority": "high", "line_number": 3}],
  "total": 5,
  "completed": 2,
  "pending": 3
}
```

### GET /v1/tasks/{id}
Get tasks from a specific note.

## Calendar

### GET /v1/calendar?year=2026&month=3
Get a calendar month view showing notes with dates in their titles.

**Response:**
```json
{
  "year": 2026,
  "month": 3,
  "entries": [{"date": "2026-03-13", "note_id": "uuid", "title": "2026-03-13 — Daily Note", "entry_type": "daily_note"}],
  "days_with_notes": 5
}
```

## Flashcards

### GET /v1/flashcards/{id}
Extract flashcards from a note's content (definitions, concepts).

**Response:**
```json
[
  {"id": "uuid", "note_id": "uuid", "front": "What is Rust?", "back": "A systems programming language.", "card_type": "definition"}
]
```

## Web Clipper

### POST /v1/clip/html
Clip HTML content to a Markdown note.

**Request:**
```json
{"html": "<html>...</html>", "url": "https://example.com", "create": true}
```

### POST /v1/clip/bookmark
Save a bookmark as a note.

**Request:**
```json
{"url": "https://example.com", "title": "Example", "description": "A test site", "create": true}
```

## Plugins

### GET /v1/plugins
List installed plugins.

## Consolidation

### GET /v1/notes/stale?days=90&limit=50
List notes that have not been updated or accessed recently.

**Response:**
```json
[
  {
    "note_id": "uuid",
    "title": "Old Note",
    "path": "old-note.md",
    "updated_at": "2025-12-01T10:00:00Z",
    "days_since_update": 104,
    "last_accessed": "2025-12-15T08:00:00Z",
    "days_since_access": 90,
    "freshness_score": 0.12
  }
]
```

### GET /v1/notes/duplicates?method=both&threshold=0.7&limit=20
Detect duplicate or near-duplicate notes.

`method`: `jaccard`, `semantic`, or `both`.

**Response:**
```json
[
  {
    "note_a_id": "uuid",
    "note_b_id": "uuid",
    "similarity": 0.85,
    "suggestion": "merge",
    "detection_method": "both"
  }
]
```

### POST /v1/ai/consolidate/merge
Suggest a merged version of two duplicate notes.

**Request:**
```json
{
  "note_a_id": "uuid",
  "note_b_id": "uuid"
}
```

**Response:**
```json
{
  "keep_id": "uuid",
  "merged_title": "Combined Note Title",
  "merged_content": "# Combined Note Title\n...",
  "rationale": "Note A is more recent and comprehensive; note B adds two unique paragraphs.",
  "confidence": 0.91
}
```

## Clustering

### GET /v1/ai/clusters?k=5&max_k=8&label=true
Cluster notes by semantic similarity.

**Response:**
```json
{
  "k": 5,
  "total_notes": 42,
  "total_inertia": 12.34,
  "clusters": [
    {
      "id": 0,
      "label": "Rust Systems Programming",
      "summary": "Notes about Rust language features and systems design.",
      "note_ids": ["uuid-1", "uuid-2"],
      "note_titles": ["Rust Ownership", "Borrow Checker Deep Dive"],
      "inertia": 2.45
    }
  ]
}
```

## Export (Training Data)

### GET /v1/export/training-data?type=search_click&since=2026-03-01T00:00:00Z&include_notes=true
Export training data records for downstream model fine-tuning.

Record types: `search_click`, `edit_after_search`, `trust_override`, `note_content`.

**Response:**
```json
{
  "record_count": 150,
  "records": [
    {
      "type": "search_click",
      "timestamp": "2026-03-10T14:22:00Z",
      "data": {}
    }
  ]
}
```
