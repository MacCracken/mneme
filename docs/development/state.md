# mneme — Current State

> Refreshed every release. CLAUDE.md is preferences/process/procedures
> (durable); this file is **state** (volatile).

## Version

**1.4.0** — text in any script, HTML export on bayan, and a `mneme serve` that gives its memory back (2026-12-24).
Toolchain `6.7.18` → **`6.7.24`**. The full list is in [`CHANGELOG.md`](../../CHANGELOG.md).
- **Text** is split, lowercased and slugged by Unicode's classes, as in Rust, in one place (`src/core_text.cyr`). It was
  ASCII in every copy, so `日本語` could not be found and made the file name `.md`. A slug of more than 224 bytes is
  shortened to a name that can be written ([ADR 019](../adr/019-shorten-long-file-names.md)).
- **HTML export** goes through `bayan_markdown_*` ([ADR 018](../adr/018-html-export-on-bayan.md)), compared with comrak
  0.36.0 over 43 texts.
- **PDF export** uses what bayan added since: a long word is broken, a TrueType font can be given, and bayan refuses to
  write an errored document itself.
- **`mneme serve`** handles each request in an allocation scope and resets it. 2,000 searches and 2,000 reads took the
  1.3.0 process from 5.1 to 52.8 MB; it stays at about 3. Anything a tool keeps must be allocated outside the scope:
  `mneme_search_engine_index_note` and `mneme_store_manager_open_vault` show how, and `tests/mcp_serve.tcyr` checks it.
- **`MNEME_BIND`** can be any loopback address: the callback URL daimon gets follows it, and the `Host` check knows
  `127.0.0.0/8`.
- **MCP schemas** carry every argument with its type and description. daimon marks them as changed against its pins.
- **Settings, dates and floats:** the functions for `mneme.toml` read and write the whole of it (no program calls them
  yet), stored dates are read in UTC, and floats in JSON are written as serde_json writes them.
- **Twelve hand-written sorts** became the library's stable one (`src/core_sort.cyr`).
- **`--agnos` builds** (1.3.0 did not), and the aarch64 binary served requests under `qemu-aarch64`.
- 63 files / 1,358 assertions became 66 / 1,813, no suite with fewer; `pdfcheck --strict` covers 17 fixtures, from 12.
  About 140 one-line mutants of the new code were run. Those that no test caught were given one, but for three
  that change nothing a caller can see: the id field of an index record, which nothing reads; how many bytes of
  malformed UTF-8 are skipped at once; the size of the entropy pool.

**1.3.0** — PDF export on `bayan_pdf_*` (2026-11-12). Toolchain unchanged at `6.7.18`. ADR
[017](../adr/017-pdf-export-on-bayan.md).
- **Kept:** mneme's markdown layer (`mneme_io_parse_markdown_blocks`, ADR 015) and its layout.
- **bayan's:** objects, measured xref, fonts, content streams and WinAnsi transcoding.
- **Retired defects:** no `/Encoding` (mojibake), wrapping by character count (lines off the page), CR/LF deleted
  (welded words), and a predicted xref offset.
- **Fonts** are rust-old's: Helvetica-Bold for title and headings, Courier for code.
- **Characters outside WinAnsi** become `?` and are reported.
- **A refused run** fails the export.
- **The unclosed-fence and substitution warnings** are surfaced: `mneme_io_pdf_warning`,
  `mneme_io_pdf_batch_warnings`, and `/export/pdf`'s response `warning`.
- **Tests:** `io_export_pdf` 49 → 76 and `api_server` 79 → 82, reading the PDFs back through bayan's reader.
  `pdfcheck --strict` covers 12 fixtures.

**1.2.3** — the P(-1) sweep: audit, refactor, hardening, optimization, security (2026-11-12). Toolchain unchanged at
`6.7.18`. The full findings table is [`../audit/2026-11-12-audit.md`](../audit/2026-11-12-audit.md): 39 defects
repaired (4 critical, 15 high, 13 medium, 7 low) and 11 deferred to named releases. The headlines:
- **Data loss stopped.**
  - An update of an unreadable note no longer rewrites it with an empty body.
  - Notes over 256 KB are no longer truncated on read, and so no longer destroyed on save.
  - The training log is appended to instead of rewritten through a 1 MB buffer.
  - Note and vector-store writes are atomic.
  - create and update check every step and roll back.
  - A vault with a database patra refuses no longer "opens".
- **`mneme serve` hardened.**
  - Two one-request crashes are gone: the `search_feedback` overflow, and a simple-form uuid in `query_graph`.
  - It binds loopback by default; set `MNEME_BIND` to widen.
  - It requires `Content-Type: application/json`, and a loopback Host while loopback-bound.
  - It has a send timeout and 10 s request and idle budgets.
  - Explicit note paths can no longer leave the vault.
  - The divergences are recorded in ADR [016](../adr/016-confine-note-paths-and-bind-loopback.md).
- **Search works.**
  - The index is keyed by uuid value, so update and delete reach it.
  - It is rebuilt from the vault when a vault opens.
  - Scores are real f64s.
- **Wall-clock timestamps**, valid JSON everywhere (one RFC 8259 escaper), and escaped HTML export.
- **Refactor.**
  - One uuid codec replaces nine.
  - One `SearchResult` replaces two.
  - The importers share their helpers.
  - The `_cfg_toml_str` passthrough is gone.
  - There are no compiler warnings left in `src/`.
- **Binary and speed.**
  - `[build] dce = true` takes `build/mneme` from 2,904,416 to 1,564,240 B.
  - `assert` and `bench` moved to `[test] stdlib`.
  - uuid v4 went from about 550 to 133 ns (pooled entropy).
  - The 200-doc full-text search went from about 310 to 103 µs.
- 62 files / 1,170 assertions became 63 / 1,328, all green (new: `tests/core_uuid.tcyr`). The key regression tests
  are mutation-proven.

**1.2.2** — quick batch (2026-11-12). Toolchain unchanged at `6.7.18`.
- **The roadmap is reorganized** (`roadmap.md`): completed milestones and done items are out. The remaining work
  is sequenced as 1.2.3 (P(-1) sweep), 1.3.x (document pipeline on bayan), 1.4.x (parity polish), 1.5.x
  (performance) and a 2.0.0 backlog (local ONNX inference, dhancha GUI).
- **The Notion directory import is ported** (`mneme_io_import_notion_export`, `src/io_notion.cyr`). This was the
  last un-ported `mneme-io` path: its 4 `#[tokio::test]`s are now in `tests/io_notion.tcyr`, so all 45 `mneme-io`
  Rust tests are mirrored. The release also adds the empty toggle-block removal the port had deferred in
  `clean_notion_content`.
- `tests/io_notion.tcyr` grew from 6 to 43 assertions. Its mneme-only checks were mutation-proven: a byte-order
  sort, no hidden-entry filter, no toggle removal and a 256 KB read cap each fail the suite.

**1.2.1** — toolchain + vendored stdlib refresh (2026-11-12). Pin `6.7.9` → **`6.7.18`**. `lib/` was re-resolved
with `cyrius deps` after copying the two kept modules from the `6.7.18` stdlib. **Every file in `lib/` matches the
`6.7.18` stdlib byte-for-byte**: 86 locked files, 56 changed, 23 unchanged, and 7 new under `lib/unicode/`
(casefold, categories, normalize and their data tables), which bayan 1.11.1 includes itself. Folded libs: bayan
`1.5.13` → `1.11.1`, patra `1.16.0` → `1.16.6`, sandhi `1.10.9` → `1.13.7`, sakshi `2.5.8` → `2.5.10`, sigil
`3.13.11` → `3.13.15`. The suite is unchanged at 62 files / 1,133 assertions with **identical per-suite counts**.
- **Source change:** bayan 1.11.0 deprecated the bare TOML lookups. `src/core_config.cyr`'s three `bayan_toml_get`
  and two `bayan_toml_get_sections` calls now use their `_by_cstr` forms, which the old names forwarded to, so this
  is a pure rename. Every key is a C-string literal, including the ones passed through `_cfg_toml_str`.
- **Runtime change, no source change:** bayan 1.11.1's JSON tree parser now refuses a duplicate object key, a
  leading-zero number (`01`), a number with no digits and an out-of-range integer. mneme's only bayan JSON parse is
  the `mneme serve` request body (`src/mcp_server.cyr:104`), so such a body now gets the existing `-32700 Parse
  error` reply instead of being dispatched. No test sends one.
- **Warnings:** sigil's shared-static-buffer warning and the "large static data" warning no longer appear in the
  build or the tests.
- **Binary size:** `build/mneme` grew from 2,595,568 to 2,899,832 B (+304,264). The folded libs' source grew (bayan
  +259 KB plus 353 KB of unicode tables, patra +78 KB, sandhi +67 KB, sigil +45 KB), and mneme builds without
  dead-code elimination, so all of it is in the binary.

**1.2.0** — toolchain onto the cyrius **6.7.x language minor** + vendored stdlib refresh (2026-11-12). Pin
`6.6.20` → **`6.7.9`**; `lib/` re-resolved with `cyrius deps`, the two kept modules (`hashmap_fast`, `ws_server`)
copied from the `6.7.9` stdlib, and `cyrius.lock` re-locked. **Every file in `lib/` matches the `6.7.9` stdlib
byte-for-byte** (79 modules: 54 changed, 25 unchanged, none added). Folded libs: bayan `1.5.12` → `1.5.13`,
patra `1.15.2` → `1.16.0`, sandhi `1.10.8` → `1.10.9`, sakshi `2.5.7` → `2.5.8`, sigil `3.13.10` → `3.13.11`.
**No source change.** The suite is unchanged at 62 files / 1,133 assertions with **identical per-suite counts** at
both pins, and the build and test warnings are the same set. Every 6.7.0–6.7.9 change in `ecosystem-migration.md`
that can silently change a computed value was checked against mneme, and none applies:
- `!` was silently dropped before 6.7.3; mneme has no `!` operator anywhere.
- mneme has no `impl`, no untyped `self` and no `*T` typed pointer, so the 6.7.0 `self`, 6.7.8 narrow-`*p` and
  6.7.9 pointer-step changes can't reach it.
- mneme defines none of the new reserved words (`trait`, `const`, `true`, `false`, `do`, `dyn`) and none of the new
  stdlib names (`f64_parse_n`, `sock_set_nodelay`, `sys_ppoll`).
- patra 1.16.0 now refuses `ORDER BY` on a TEXT/BYTES chain column. mneme orders only by `notes.updated_at` (INT)
  and `tags.name` (STR, an inline comparable type), so neither query is affected.

**1.1.5** — toolchain + vendored stdlib refresh (2026-11-12). Pin `6.6.2` → **`6.6.20`**; `lib/` re-resolved
with `cyrius deps`, and **every file in `lib/` now matches the `6.6.20` stdlib byte-for-byte** (79 modules: 70
changed, 5 unchanged, 4 newly pulled in transitively — `alloc_cx` and `poison` via `alloc`, `sys` via `sigil`,
`tls_hostid` via `tls`). Folded libs: bayan `1.5.5` → `1.5.12`, patra `1.14.1` → `1.15.2`, sandhi `1.9.16` →
`1.10.8`, sakshi `2.5.1` → `2.5.7`, sigil `3.12.16` → `3.13.10`. New **`cyrius.lock`** (79 hashes): `cyrius deps`
now locks a stdlib-only project, and `cyrius deps --verify` checks it. The suite is unchanged at 62 files / 1,133
assertions with **identical per-suite counts** at both pins, so the 6.6.13 correctly-rounded `f64_parse` moved no
asserted value. One source change: bayan 1.5.10 deprecated `bayan_json_v_obj_get`, so the 8 call sites
(`src/mcp_server.cyr` ×5, `tests/mcp_server.tcyr` ×3) now call `bayan_json_v_obj_get_by_cstr`, which the old name
forwarded to. That is a pure rename with no behavior change: every key is a C-string literal.

**1.1.4** — toolchain `6.5.35` → `6.6.2` (2026-09-11). No source change.

**1.1.3** — toolchain + vendored stdlib refresh (2026-08-22). Pin `6.5.33` → **`6.5.35`**; `lib/` re-resolved
with `cyrius deps`. **Exactly two of the 73 vendored modules changed** — `bayan.cyr` and `patra.cyr` — the other 71
are byte-identical across the two toolchains, and every file in `lib/` now matches the `6.5.35` stdlib byte-for-byte.
**bayan `1.4.2` → `1.5.2`** (215,533 → 641,083 B) carries eight fixed upstream security/correctness defects (two heap overflows in `csv`, plus `base64`, `yaml`,
`cyml`, `json`, `bigint`, `bayan_u64_mulmod`); the one that
touches mneme is the **remote memory-exhaustion DoS in `json`**, because `_mcp_srv_handle` (`src/mcp_server.cyr:104`)
runs `bayan_json_v_parse_buf` directly on the socket body under `mneme serve`. **patra `1.13.9` → `1.13.10`** is a
single hunk: `patra_init` no longer calls the process-global `sakshi_set_level(SK_WARN)`. **No mneme source change
was required** — all 19 `bayan_*` and 10 `patra_*` symbols mneme calls are present and signature-unchanged — and the
suite is unchanged at 62 files / 1,122 assertions with *identical per-suite counts* before and after. `pdfcheck.sh
--strict` still passes 7/7 under bayan 1.5.2's validator. ⚠ Refresh `lib/` with **`cyrius deps`** (manifest-driven),
never `cyrius update` — the latter copies the toolchain's whole `lib/`, adding 29 modules mneme never declared.

**1.1.2** — PDF export silent-data-loss repair + toolchain `6.5.33` (2026-08-21). Two verified bugs in
`src/io_export_pdf.cyr`, both silent: (a) `mneme_io_parse_markdown_blocks` never flushed an unterminated ``` fence,
so **every line after a stray fence was dropped from the exported PDF** with no diagnostic and a valid-looking
file — now flushed as an `MD_CODE` block plus a new `mneme_io_md_unterminated_fence()` diagnostic; a **deliberate
divergence** from `rust-old/`, which carries the identical bug (ADR
[`015`](../adr/015-unterminated-code-fence.md)). (b) `mneme_io_export_note_to_pdf` discarded `file_write_all`'s
result and `mneme_io_export_notes_to_pdf` discarded `sys_mkdir`'s, so disk-full / bad-path / EACCES all reported
success with nothing written — both now propagate, and the one-level `sys_mkdir` became the stdlib's `xmkdir_p`
(= `create_dir_all`), so nested output dirs work and re-export is not an error. PDF tests strengthened 21 → 49
assertions (they previously asserted only exists / >100 bytes / `%PDF`, and caught neither bug; the new suite
fails 7 against the pre-fix code) and gated by `scripts/pdfcheck.sh` over bayan's strict validator — all 7
fixtures pass, including 5-page/13-object. Also: `tests/mcp_server.tcyr` ended `return 0`, so its failures could
never fail the build; `scripts/bump-version.sh` still sed-ed a `Cargo.toml` that has not existed since the port.
Toolchain pin `6.4.58` → **`6.5.33`** with `lib/` re-resolved (51 modules) and bayan's
`bayan_json_v_parse_str` → `bayan_json_v_parse_buf` rename applied.

**1.1.1** — MCP self-registration sends the tool `inputSchema` (2026-07-13). The 1.1.0 `_mcp_reg_body`
(`src/mcp_server.cyr`) POSTed only `name`/`description`/`callback_url` to daimon, **omitting the schema**, so daimon
advertised every `mneme_*` tool with an empty `{}` — which is not a valid Anthropic `input_schema` (`{"type":"object",…}`
required), so an Anthropic-backed consumer (thoth→hoosh) had its whole tools request rejected (empty completion /
502) whenever mneme was in the registry. Registration now serializes the schema (new `_mcp_schema_json`:
`{"type":"object"}` + typed-string `properties` + `required` for a tool's required fields) and orders `callback_url`
**before** the nested `inputSchema` (daimon's flat parser 400s otherwise). Unit-tested (`tests/mcp_server.tcyr`) +
live-verified (daimon advertises typed `mneme_*` schemas; a thoth full-registry agentic turn completes). Consumer
thoth also hardened (0.34.2) to tolerate any empty/typeless schema. Toolchain pin `6.4.58`.

**1.1.0** — served MCP endpoint (2026-07-12): **`mneme serve [port]`** (default 8100) runs an MCP endpoint over
the existing in-process dispatch (`src/mcp_server.cyr`; socket + HTTP wire via sandhi, tool logic via
`mneme_mcp_handle_tool_call`) so daimon can HOST mneme (external registration) and thoth's memory seam consumes it
— mneme as a served domain like hoosh. Adds a JSON-RPC envelope parse + a JSON→args-vec converter + daimon
self-registration (POST the 8 tool defs on start when `MNEME_DAIMON_URL` is set). Live-verified end-to-end: thoth
`/remember` → daimon → mneme round-trips a real note. Hardened against a remote DoS (non-string method/name null
-deref, caught in adversarial review). Toolchain pin `6.4.57` → `6.4.58`.

**1.0.1** — launch repair (2026-07-12): the TUI vault root is now resolved to a
WRITABLE location (`MNEME_VAULT` → `$HOME/.mneme` → `/mneme`) instead of the
hardcoded `/mneme`, so a bare launch off-AGNOS no longer dies at patra open
("cannot open or create file"). Toolchain pin refreshed; `cyrius.cyml` version now
reads `${file:VERSION}` (single source of truth).

**1.0.0** — ported from Rust (2026-07-09) via `cyrius port`. **21,014 lines** of
Rust preserved at `rust-old/` (the full original workspace) for parity reference.

## Toolchain

- **Cyrius pin**: `6.7.24` (in `cyrius.cyml [package].cyrius`)
- **Vendored stdlib**: bayan `1.11.7`, patra `1.17.3`, sandhi `1.14.10`, sakshi `2.7.1`, sigil `3.14.9`. Refresh
  with `cyrius deps` (never `cyrius update`), then `cyrius deps --verify` against `cyrius.lock`.
  ⚠ `lib/hashmap_fast.cyr` and `lib/ws_server.cyr` are **not declared** in `[deps].stdlib` and nothing includes
  them, so `cyrius deps` never refreshes them. They are **kept on purpose** (decided at 1.1.5), so every pin bump
  refreshes them by hand. **Copy them FIRST, then resolve:**
  `cp ~/.cyrius/versions/<pin>/lib/{hashmap_fast,ws_server}.cyr lib/`, then `cyrius deps`, then
  `cyrius deps --verify`. Since 6.7.18, `cyrius deps` refuses to re-lock across a pin move while an undeclared
  `lib/` file differs from the new snapshot. It suggests `rm` or `cyrius lib sync --full`; don't use either. Once
  the copies match, it locks them and notes them as "outside the declared footprint".
- **Build**:
  - `[build] dce = true` (1.2.3) drops unreachable fns from `build/mneme`, about 1.3 MB. Address-taken fns
    (`&_mcp_srv_handle`, `&_mneme_embed_http`) are kept.
  - `assert` and `bench` are `[test] stdlib` leaves (1.2.3): compiled into tests, benches and fuzz harnesses, never
    into the binary. Some editor diagnostics do not apply the test scope and flag `assert_*` as undefined in a
    `.tcyr`; `cyrius test` resolves them.

## Source

- Rust reference: 21,014 lines at `rust-old/` (frozen, do not edit — parity oracle).
- Cyrius port in progress:
  - **M1 `mneme-core` — COMPLETE.** All 9 modules ported into `src/core_*.cyr`
    (tag, frontmatter, note, link, graph, plugin, calendar, task, config) + a
    `core_uuid` helper (v4 random / v5 sha1).
  - **M2 `mneme-io` / `mneme-store` — COMPLETE.** `io_*` (wikilink, notion,
    web_clipper, obsidian, markdown, export_html) + `store_*` (versioning,
    sharing, registry, db [patra], files [real SHA-256], vault, manager).
    `io_notion`'s directory import (`mneme_io_import_notion_export`) landed in
    1.2.2, so every `mneme-io` Rust test is now mirrored.
  - **M3 `mneme-search` — COMPLETE.** All 10 modules: query_dsl,
    retrieval_optimizer, context_buffer, cross_vault, engine (an inverted index
    of its own, ranked by matched words — no Tantivy analog), vector_store (brute-force
    cosine — no usearch analog), embedder, embedding_backend, semantic
    (RRF hybrid merge), semantic_engine. Live ONNX/HTTP `embed()` DEFERRED to
    the daimon/sandhi bridge (backlog); all config/dispatch/ranking is ported.
  - **M4 `mneme-ai` — COMPLETE.** All 19 test-bearing modules (~5,405 LOC):
    pure tier (concepts, tagger, temporal, templates, training_export, clustering
    [deterministic K-means++], rag_eval, consolidation) + bridge tier (client,
    summarizer, linker, event_bus, rag, writer, flashcards, translator, qa_bridge,
    multimodal, creative). Every LLM `generate()`/embedding/HTTP call is DEFERRED
    to the daimon/sandhi bridge; the local fallbacks, extraction, serde, and
    scheduling logic the Rust tests exercise are all ported.
  - **M6 `mneme-mcp` — COMPLETE.** protocol (JSON-RPC 2.0 helpers + 8 tool
    schemas) + tools (full tool-dispatch: create/search/get/update note,
    query_graph, search_feedback, list/switch vault). The tool integration
    tests run against a real on-disk vault, composing VaultManager + SearchEngine
    + SemanticEngine(disabled) + RetrievalOptimizer. JSON `serde_json::Value`
    args are modelled as a tagged key→value object; daimon/HTTP paths deferred.
  - **M7 `mneme-ui` (TUI) — COMPLETE.** `ui_app` (state), `ui_render` (all 9
    panel views + status bar → in-memory `vec<Str>` lines, since there's no
    ratatui analog), `ui_events` (per-panel `handle_key` dispatch). views.rs and
    main.rs had 0 Rust tests, so `ui_render`/`ui_events` add characterization
    tests. Only the raw terminal adapter (crossterm/ratatui frame → ANSI over
    `darshana`) is deferred — the TUI equivalent of the HTTP/embedding bridges.
  - **M5 `mneme-api` — COMPLETE.** `api_server` ports the full HTTP surface as an
    in-process router: `handle_request(state, method, path, body) → (status,
    content_type, body)`. Since `tower::oneshot` drives the axum router without a
    socket, no live HTTP server is needed — all 30 `tests/api_integration.rs`
    cases pass. Covers notes CRUD, search, tags, AI endpoints (concepts,
    suggest-tags, summarize, write, languages, translate, temporal, rag-stats),
    templates, tasks, calendar, flashcards, clip (html/bookmark), plugins, and
    PDF export. serde_json request bodies are hand-parsed (string/bool/array,
    with `\n`/`\t` unescaping); the daimon client / event bus stay deferred
    (daimon always reported unavailable → local-fallback paths).
  - **`mneme-io/export_pdf` — COMPLETE.** `io_export_pdf` lays a note out
    (markdown → text blocks with word-wrap + pagination; strip-inline /
    block-parse / wrap-text helpers). Backs the API `/export/pdf`. As of 1.1.2 the writer is gated by
    bayan's strict validator (`scripts/pdfcheck.sh`) rather than by "starts with
    %PDF" — every xref offset, `/Length` and `/Size` is checked against the real
    bytes, which lenient viewers hide by rebuilding the table from a scan.
    Since 1.3.0 the PDF primitives are bayan's (`bayan_pdf_*`): **mneme keeps its
    markdown layer**, so the unterminated-fence fix (ADR 015) stays mneme's.
  - **Network + terminal bridges — WIRED (no longer deferred).**
    - `net_http` — live HTTP over **`sandhi`** (works on AGNOS via sock_connect/
      send/recv). Remote embeddings (`search_embedding_backend`'s embed hook →
      OpenAI-compatible `POST {base}/v1/embeddings`, installed by an fnptr hook so
      the 7 config-test consumers stay HTTP-free) + the daimon REST client
      (`/v1/health`, `/v1/rag/query|ingest`; nothing in the program calls it yet). Request-build + response-parse are
      unit-tested; the socket round-trip runs against a live daimon.
    - `ui_terminal` — real console render (ANSI clear+home over `sys_write` fd 1) +
      stdin key decoder (`sys_read` fd 0, arrow/ctrl escape sequences) + the event
      loop. `src/main.cyr` is now the real TUI entry (`cyrius build` → a working
      binary) that installs the embedding hook and runs the loop.
  - **Port complete.** The only bridged-out path is **local ONNX inference**
    (`build_local` → sovereign ML stack akshara/rosnet/rupantara), now a **P2
    backlog** item that lands with the ML-AI stack as a whole. A server with
    `/v1/embeddings` can give the embeddings meanwhile, but no search asks for one yet
    (`roadmap.md`, "Make semantic search work"). The AI modules keep their local fallbacks.

Note: `search_semantic_engine`'s functions were renamed to the
`mneme_search_semantic_engine_*` namespace (they previously shared
`mneme_search_engine_*` with the full-text engine) so both compose in the MCP layer.

## Tests

**66 `.tcyr` files, 1,813 assertions — all green.** The entire 21,014-LOC workspace is ported (core,
io incl. PDF, store, search, ai, mcp, full api HTTP surface, ui app), plus the
mneme-ui `views`/`main` glue (`ui_render`, `ui_events`) and the **live network +
terminal bridges** (`net_http` = sandhi HTTP to daimon + remote embeddings;
`ui_terminal` = real console I/O; `src/main.cyr` builds to a working TUI binary).
Modules that need a live server keep a graceful-degrade path (verified fast/green);
their pure request/response + hook wiring is unit-tested. Only local ONNX inference
(the sovereign ML stack) remains bridged-out.

## Dependencies

Direct (declared in `cyrius.cyml [deps].stdlib`): string, fmt, alloc, vec, str,
hashmap, math, chrono, random, sha1, ct, keccak, thread, thread_local, slice,
sigil, tagged, fnptr, bayan, bayan-pdf, unicode, float_text, sort, patra, fs, syscalls, io, args, net, http,
tls, ws, async, atomic, sandhi, fdlopen, dynlib, mmap, freelist, process, sakshi. Tests add assert and bench
(`[test] stdlib`).

- Carves (explicit `include "lib/X.cyr"` in tests): `patra`, `bayan`, `sigil`
  (+ `ct`/`keccak`). `sandhi`/`net`/`tls`/`fnptr` auto-resolve from stdlib.
- `sandhi` (HTTP) backs `net_http` (daimon + remote embeddings). `patra` (embedded
  SQL) backs `mneme-store`. `sigil` = real SHA-256.

## Consumers

`src/main.cyr` — the TUI binary (builds via `cyrius build src/main.cyr build/mneme`).

## Next

The port is complete and the document exports are on bayan. What remains is in [`roadmap.md`](roadmap.md), in order:
- **Semantic search, end to end**, is first: mneme has the parts, and none of it runs.
- **After it:** ranking by BM25, exact vector search over bytes, and the parity polish that is left (graph layout,
  Chinese and Japanese words, titles over 255 bytes, a shared secret for `mneme serve`, TUI raw mode).
- **2.0.0** is the backlog: a local embedding model and the dhancha GUI.

**PDF export is on bayan since 1.3.0** ([ADR 017](../adr/017-pdf-export-on-bayan.md)). Retired:
- the font dict with no `/Encoding`, which turned `Résumé` into `RÃ©sumÃ©`;
- wrapping by character count, under which 80 `W`s ran 308 pt off the page;
- `_pdf_esc` deleting CR and LF;
- the predicted `offset = 9` and the closed-form object numbers.

Since 1.4.0 a word wider than the column is broken, and text outside WinAnsi is drawn when the caller gives a TrueType
font for it (`mneme_io_pdf_options_with_font`); without one it is exported as `?`.

The unclosed-fence diagnostic is surfaced since 1.3.0, through `mneme_io_pdf_warning()`,
`mneme_io_pdf_batch_warnings()` and `/export/pdf`'s response warning.

- **`mneme_io_export_pdf`** (the `/export/pdf` wrapper) renders in-memory and has
  no write path, so it needed no error propagation. If it ever grows one, it
  should return the same negative-errno contract as `mneme_io_export_note_to_pdf`.
