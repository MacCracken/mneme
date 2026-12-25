# mneme — Benchmarks

> Rust-vs-Cyrius comparison: [`benchmarks-rust-vs-cyrius.md`](benchmarks-rust-vs-cyrius.md).

Micro-benchmarks over the hot paths of the ported subsystems. The mneme port
targets **behavioral parity** with the Rust original first; these numbers establish
a baseline for the pure-Cyrius implementations (a full-text index of its own,
brute-force cosine, its own tokenizers) so regressions are visible.

## Running

```sh
cyrius bench benches/mneme_bench.bcyr
```

Uses `lib/bench.cyr` (batch loop → `bench_report`). Sub-microsecond ops use large
batch sizes (≥1M iters) to amortize the ~240 ns clock overhead per start/stop pair.

## Results

x86_64 Linux, host build (the deploy target is AgnosticOS), one machine throughout.

| Benchmark | Op | 1.0.0, cyrius 6.4.42 | 1.2.3, cyrius 6.7.18 |
|---|---|---:|---:|
| `core_uuid_v4` | random UUID v4 (entropy drawn 4 KB at a time since 1.2.3) | 522 ns | **133 ns** |
| `ai_tokenize` | concept tokenizer: lowercase + split + stopword filter over a ~16-word string | 4.77 µs | **4.39 µs** |
| `squared_distance_3d` | f64 squared distance over 3-d vectors (k-means / cosine inner loop) | 35 ns | **40 ns** |
| `bm25_search_200docs` | full-text OR-match + rank by matched words over 200 notes in memory. The name is older than the ranking: it is not BM25 yet | 279 µs | **103 µs** |

### 1.3.0 against 1.4.0

The machine was too busy on 2026-12-24 for times worth keeping, so these are user-mode instructions per operation,
counted by the processor for the same program built from each release (1.3.0 on cyrius 6.7.18, 1.4.0 on 6.7.24), the
lowest of three runs. Both the compiler and mneme changed in between.

| Operation | 1.3.0 | 1.4.0 |
|---|---:|---:|
| random UUID v4 | 1,310 | 390 |
| concept tokenizer, ~16 words | 61,000 | 30,000 |
| squared distance, 3-d | 580 | 360 |
| search over 200 notes | 1,410,000 | 670,000 |
| replace a 4.3 KB note in the index | 5,930,000 | 3,570,000 |
| concepts of a 4.3 KB note | 28,100,000 | 14,900,000 |
| slug of a 35-character title | 22,900 | 9,300 |
| HTML of a 4.3 KB note, plain paragraphs | 2,310,000 | 800,000 |
| HTML of the first 4.3 KB of the README | 2,680,000 | 2,200,000 |

How much the HTML saves depends on the note: plain paragraphs save about two thirds, and the README, with its headings,
tables and lists, about a fifth.

### Reading the numbers

- **`squared_distance_3d`** — the vector inner loop is tight; k-means++ and
  brute-force cosine scale linearly in it. A 384-d embedding distance is ~128× this
  (~5 µs), so a brute-force search over N vectors is ~N·5 µs. Scoring over bytes instead
  is on the roadmap ("Search vectors exactly, in bytes").
- **`bm25_search_200docs`** — the from-scratch inverted index (no Tantivy
  analog) does an OR-match over posting lists + rank-by-match-count; sub-millisecond
  at 200 docs. Index build is amortized (done once per note on create/update).
- **`ai_tokenize`** — string-heavy (an allocation per token); dominates the
  concept/tagger/rag-eval paths. Acceptable for interactive note volumes.
- **`core_uuid_v4`** — real entropy via `getrandom`; every note/tag/card gets one.

## Scope

These cover the CPU-bound cores. Not benchmarked here (I/O-bound, dominated by the
syscall/network/disk they wrap, not mneme logic): patra SQL, the file store, and the
`sandhi` HTTP bridges. Add cases to `benches/mneme_bench.bcyr` as hot paths emerge.
