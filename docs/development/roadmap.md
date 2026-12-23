# mneme — Roadmap

> Open work only, in order. Live state is in [`state.md`](state.md); shipped history is in
> [`CHANGELOG.md`](../../CHANGELOG.md).

The Rust → Cyrius port is **complete** (v1.0.0, 2026-07-10). Every test-bearing module of the 21,014-LOC workspace
mirrors `rust-old/`; on top of that sit the TUI, the daimon and remote-embedding bridges over `sandhi`, and the
served MCP endpoint (`mneme serve`, 1.1.0). Items marked "2026-11-12 audit" come from
[`../audit/2026-11-12-audit.md`](../audit/2026-11-12-audit.md).

**Building and testing.** `cyrius build src/main.cyr build/mneme`, `cyrius test`, `cyrius bench
benches/mneme_bench.bcyr`. [CLAUDE.md](../../CLAUDE.md) has the rules; the one that shapes this file is that a module
is checked against `rust-old/` and leaves its behaviour only with an ADR. Moving the cyrius pin has its own steps in
`state.md`, "Toolchain".

## Start here

### 1. Make semantic search work, end to end

mneme has the parts of search by meaning, and none of it runs. A search answers from full text only, always.

What is there and what is not:
- `src/net_http.cyr` can ask an OpenAI-compatible server for an embedding, and `mneme_net_wire_embeddings` installs
  that at startup. Nothing calls it afterwards.
- `mneme_search_build_remote` (`src/search_embedding_backend.cyr`) probes the server and reads the vector's length.
  Nothing calls it either: the four places that build the engine (`api_server.cyr`, `mcp_server.cyr`, `ui_app.cyr`,
  `ui_events.cyr`) all build `mneme_search_semantic_engine_disabled()`.
- In `src/search_semantic_engine.cyr` the functions to index a note, embed a text or a batch, search, and search with
  context return nothing behind a `TODO`.
- `mneme_search_hybrid_merge` and `mneme_search_weighted_hybrid_merge` (`src/search_semantic.cyr`) already combine two
  result lists by rank (reciprocal rank fusion, k = 60). Only tests call them.
- The MCP search tool calls the semantic engine and prints only the full-text results. The HTTP handler `_h_search`
  and the TUI's `mneme_ui_app_run_search` do not call it at all. (`api_server.cyr` is a router the tests drive in
  process; no binary serves it yet.)

What to build, in this order:
1. **Index and search one note.** Fill in `mneme_search_semantic_engine_index_note` and
   `mneme_search_semantic_engine_search` on `mneme_search_remote_embed` and the vector store. Test them with the hook
   replaced by a fixed function, so that no server and no settings are needed. This is the first step.
2. **A way to say which server.** `mneme_core_config_from_toml` reads only `[embedding] backend` and drops the URL,
   model, key and dimensions, and nothing in `src/` calls it; the programs read environment variables. Either finish
   "Config round-trip" below first, or add variables beside `MNEME_DAIMON_URL`. Require a model name: an unset one is
   sent as `default`, which hoosh answers with 404.
3. **Take the vector length from the backend** (`mneme_search_remote_backend_dimension`). The engine hard-codes 384 in
   two places. Keep the model's name and length beside the stored vectors, refuse to mix two models, and re-index when
   they change.
4. **Merge and show.** Call the weighted merge from all three searches. The retrieval optimizer already picks an arm
   that carries the weights, so they have a source.
5. **Keep the index current.** Embed a note when it is saved, and add an explicit command that re-indexes the vault.
   The HTTP update handler refreshes only the full-text index today. mneme has no threads and `mneme serve` is one
   loop, so indexing in the background is a design of its own; do not start with it.
6. **Passages.** The store keeps one vector per note and inserting a second replaces the first. A long note is longer
   than a small model's window, so key the store by note and passage, and report a note by its best passage.

A server that is down, slow or answers an error must leave full-text search exactly as it is today.

Done when:
- with a stub server, a note that shares no word with the question is found through the MCP tool and the HTTP router;
- with the server stopped, both answers equal today's byte for byte;
- on at least 50 questions with known answers over a sample vault, recall at 10 is written down for full text, for
  vectors and for the merge, and the merge is not worse than full text.

It needs any server with `/v1/embeddings`; hoosh in front of Ollama works today. Merging by rank is the standard first
choice: Elastic measured +18 % over BM25 alone across the BEIR sets, and says weights need about 40 labelled questions
to tune ([source](https://www.elastic.co/search-labs/blog/improving-information-retrieval-elastic-stack-hybrid)).

### 2. HTML export through bayan (1.3.1)

bayan ships `bayan_markdown_parse` (to an AST) and `bayan_markdown_to_html` since 1.11.1. Use them in place of the
hand-rolled subset in `mneme_io_markdown_to_html` (`io_export_html`). Nothing holds this up. First step: run both over
the export tests' notes and list what differs. Done when the hand-rolled converter is gone, every difference is
either Rust's behaviour or recorded in an ADR, and the escaping checks in `tests/io_export_html.tcyr` still pass: a
script stays text and a `javascript:` link is dropped. bayan's converter does both.

## After that

### Rank full text by BM25

`src/search_engine.cyr` scores a note by how many different query words it holds. A note that says the word once in
passing ties with the note about it. BM25 weighs a word by how rare it is and how often the note uses it, for its
length. It finds about as much as a small sentence model does, and needs no server: over the BEIR sets BM25 averages
41.14 nDCG@10, and the model named in our code 41.95 ([table](https://huggingface.co/MongoDB/mdbr-leaf-ir)).

- Use whole numbers: k1 = 1.2, b = 0.75, a fixed-point log2. daimon's `_s_term_score` (`src/files_search.cyr`) does
  this; write it again from the formula. Weigh a word in the title more.
- What must change: a posting holds a note and needs a count beside it; `_fte_unique_terms` drops repeats, so count
  before it; a note needs its length. `mneme_search_engine_search` sorts by dropping notes into one bucket per match
  count, which cannot order real scores, so keep the best k by insertion.
- With it: skipping ahead in long posting lists, and vectors sized before they are filled.
- First step: five short notes scored by hand, as a test. Done when they come out in that order with those scores,
  recall at 10 on the labelled questions is not lower, and the 200-note search stays within 1.5 times its 103 µs
  (1.2.3, down from about 310).

### Search vectors exactly, in bytes, instead of an approximate index

`mneme_search_vstore_search` scores every note and then bubble-sorts all of the scores: about 50 million comparisons
at 10,000 notes. Vectors are lists of f64 on the heap, saved as decimal text. The plan was an HNSW-style index. Exact
search over bytes is simpler and fast enough:

| vectors of 384 numbers | bytes with `iv_dp8`, best 10 kept | f64 cosine |
|---|---|---|
| 10,000 | 0.5 ms | 27–34 ms |
| 100,000 | 5 ms | |
| 250,000 | 12–14 ms | |
| 1,000,000 | 47–54 ms | |

Measured twice on 2026-12-22, Ryzen 7 5800H, one thread, on a busy machine.

- First step, no format change: keep the best k while scanning, and delete the bubble sort.
- Then one flat block of bytes. `iv_dp8` multiplies unsigned bytes by signed ones, so store value + 128, keep the
  question signed, and subtract 128 times the question's sum. Save it as a binary file whose header names the model
  and the vector length.
- **Choose the scale with care.** Normalising and multiplying by 127 loses results: recall at 10 against f64 was
  0.92 to 0.97. A fixed range of ±0.3 gave 0.97 to 0.99, and a scale kept per vector 0.99. Those were made-up vectors;
  check on real ones.
- `iv_dp8(a, b, n)` is a compiler builtin, with no module to add. It needs cyrius 6.7.19 or later (mneme is on
  6.7.18): before that it could give a wrong sum on x86. It also needs SSE4.1 there, and the library has no public test
  for it: read CPUID once at start (leaf 1, ECX bit 19), as `lib/cpuid.cyr` does for its own bits, and keep a plain
  loop for a processor without it.
- Deleting the bubble sort can be done today. The rest needs semantic search first, to have real vectors to check on.
- Done when a bench row of 100,000 × 384 is under 10 ms and recall at 10 against f64 is at least 0.98 on real
  embeddings.
- Why not HNSW: a published comparison finds no compelling advantage below a million vectors, and at most 0.009
  nDCG@10 lost to bytes ([paper](https://arxiv.org/html/2409.06464v1)).

### Use the three daimon functions, or delete them

`mneme_ai_daimon_health` asks for `/health` and daimon serves `/v1/health`, so it always says no. Nothing calls it,
nor `mneme_ai_daimon_rag_query` and `mneme_ai_daimon_rag_ingest`; and daimon's `/v1/rag` is itself up for a decision
(its roadmap). One decision for all three. Done when each is either called and tested against daimon's real path, or
gone.

### MCP tools that say what they take

`ToolSchema` in `src/mcp_protocol.cyr` carries a type and the names of the required arguments. A model calling
`mneme_create_note` is not told that `tags` exists, or that anything is a string or a list. Add a type per argument,
and the optional ones. Done when `tools/list` shows `tags` as an optional list of strings, and a test compares every
tool's schema with the arguments its handler reads.

### 1.4.x — remaining parity polish and robustness

- **RFC 3339 datetime parsing.** Formatting is real since 1.2.3: clips use chrono's `epoch_to_date`. Parsing still
  only takes a date prefix (`store_db`'s parse_datetime). chrono has no parser, so this either lands in chrono first
  or is hand-rolled here. Timestamps stay stored as INT nanoseconds.
- **`GraphLayout::from_subgraph`** — the f64 force-directed spring layout (`core_graph`; no Rust test).
- **Non-ASCII text** (2026-11-12 audit).
  - Slugs (`store_files`, `io_wikilink`, `io_notion`, `io_export_pdf`) map every byte ≥ 0x80 to `-`. An all-CJK
    title becomes `.md`, and "Café" and "Cafè" collide.
  - The full-text tokenizer splits on those bytes, so CJK notes are unsearchable.
  - Obsidian tag trimming drops them.

  Rust uses `char::is_alphanumeric`. `lib/unicode/categories` has been vendored via bayan since 1.2.1.
- **Titles over 255 bytes.** patra STR columns hold 255 bytes, and since 1.2.3 a longer title fails the create
  instead of silently losing the row. Supporting them needs TEXT columns, which patra cannot compare in WHERE or
  ORDER BY, so lookups move off those columns.
- **`mneme serve` robustness.**
  - Memory grows with every request: the bump allocator never frees, and bayan's JSON tree is the largest share.
    This needs a per-request arena plus deep copies of whatever a tool stores.
  - A shared-secret header is needed for a server bound beyond loopback (`MNEME_BIND`); daimon has to send it.
- **Config round-trip.** `core_config`'s `from_toml` drops `[context_retrieval]` and the remote-embedding keys that
  Rust's serde keeps, and `_cfg_f64_str` mishandles negative and very large values. Nothing in `src/` calls these
  yet. Semantic search needs the embedding keys, so it may pull this item forward.
- **TUI input.** There is no raw mode (termios), and a read returning several bytes decodes only the first key.
- **Identity by value.** `store_versioning` keys history by the uuid handle's address, and `search_context_buffer`
  compares handles. Neither is wired yet; the context-buffer test uses integer stand-in ids.
- **Frontmatter injection.** A title holding `\n---` injects keys. Rust behaves the same, so this would be a
  divergence and needs an ADR.
- **Temporal API.** It returns only `total_notes`, where Rust serializes the whole `TemporalReport`.

### 1.5.x — performance

These come from the ranked targets in [`../benchmarks-rust-vs-cyrius.md`](../benchmarks-rust-vs-cyrius.md). The port
is correct, not yet fast, by design. The vector scan and BM25, its first and third, are written out above.

- **Tokenizer** — reuse a scratch arena instead of a `str_builder` and allocation per token.
- **Value packing** — small structs off the heap, and f32 lanes where precision allows.
- **Quadratic AI passes** (2026-11-12 audit):
  - `ai_consolidation` is O(n²·U²) over linear-scan sets, about 4.5·10¹⁰ comparisons for 1k notes × 300 tokens;
  - `ai_concepts`' frequency dedup scans linearly;
  - about ten copy-pasted bubble sorts remain.

  Fix with sorted merges, `map_str` sets and one stable merge sort.

## Waiting

- **bayan's PDF gaps** (bayan issue `2026-11-05-pdf-writer-gaps-for-a-qa-report`; mneme takes each up when bayan
  closes it):
  - adopt a wrap that breaks a word wider than the column (gap 2: a long URL still runs off the page);
  - adopt embedded TrueType fonts (gap 3), so text outside WinAnsi stops being exported as `?`;
  - drop mneme's own refused-run check once bayan's write refuses an errored document itself (gap 1).
- **Clusters.** `mneme_ai_cluster_notes` (`src/ai_clustering.cyr`) has no caller outside its test, and the TUI prints
  "0 cluster(s) found". It waits for stored embeddings, that is, for semantic search. Using amuzesh's k-means in place
  of ours waits for amuzesh to offer a fit from given starting centers, and for a decision that replaces ADR 012,
  which rejects both an outside clustering library and a random generator.

## 2.0.0 backlog

- **Search by meaning with no other server: which model, and who runs it?** The old plan was to run an ONNX file
  inside mneme. `mneme_search_build_local` always answers that it cannot, and names all-MiniLM-L6-v2 at 384 numbers. A
  model of the ecosystem's own has to run through akshara (words to tokens), rupantara (the forward pass) and
  anukulana (loading the weights), and hoosh is where models are served. So the proposal is that mneme keeps asking
  for `/v1/embeddings`, a local model becomes one of hoosh's providers, and nothing in mneme changes when it lands.
  For the maintainer to decide; the choices for the model:
  - *mdbr-leaf-ir* (Apache-2.0, 23 million parameters): the best of the small ones, 53.55 nDCG@10 on BEIR against
    41.95 for MiniLM. It is MiniLM's encoder with one more layer at the end, and gives 768 numbers per vector, not
    384, so the times in the table above double. Its card says a vector can be cut to its first 256 numbers. It wants a
    fixed sentence in front of a question and nothing in front of a note, so mneme would need a question prefix in its
    settings. akshara needs WordPiece, rupantara an encoder that attends both ways.
  - *all-MiniLM-L6-v2* (Apache-2.0): same work, weaker results.
  - *Qwen3-Embedding-0.6B* (Apache-2.0, 32 to 1,024 numbers per vector): reads left to right as rupantara does now,
    but 28 layers in f64 are too slow to index a vault.

  Done when this item names one model and its licence, and says who runs it. Remote embeddings cover the path until
  then.
- **Native GUI on `dhancha`.** The TUI stays the shipping UI until then.

## Looked at and not worth it

- **An HNSW index now.** 100,000 vectors take about 5 ms exactly. Look again above a million.
- **An ONNX reader.** The weights are published as safetensors, which anukulana reads.
- **A shared vector-index library** for daimon and mneme. The scan is about 20 lines in each.
- **A table of word vectors as mneme's only model of meaning.** It scores below BM25 on the same kind of question.

## Small corrections to make

- `README.md` says mneme is built in Rust on Tantivy, SQLite and iced and lists daimon's `/v1/knowledge/*`. It is
  Cyrius, with its own index, patra and a TUI, and daimon serves no such route.
- ADRs 001, 003, 011 and 012 name `/v1/vectors/*`, `/v1/knowledge/merge` and `/v1/knowledge/cluster-label`. Add a
  status note: daimon does not serve them; embeddings come from `/v1/embeddings`, which hoosh serves. ADRs 007 and 013
  describe the local ONNX embedder as working; it never has in the Cyrius version.
- `docs/benchmarks.md` and `docs/benchmarks-rust-vs-cyrius.md` give 279 µs for the 200-note search and 522 ns for a
  UUID (cyrius 6.4.42). 1.2.3 measured about 103 µs and 133 ns. The row is called BM25 and is not, until that item
  ships.
- `CLAUDE.md` still has "0 lines preserved" and a `TODO` for its goal, and says GPL-3.0-only where `LICENSE`,
  `README.md` and `cyrius.cyml` say AGPL-3.0. The licence is the maintainer's to state.
- `docs/development/issues/2026-07-13-mcp-tools-advertise-empty-inputschema.md` is resolved. Archive it; what it left
  open is "MCP tools that say what they take" above.
