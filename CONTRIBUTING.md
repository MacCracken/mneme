# Contributing to Mneme

## Getting Started

1. Install [Cyrius](https://github.com/MacCracken/cyrius), the version named in `cyrius.cyml`.
2. `cyrius deps`, then `cyrius build src/main.cyr build/mneme`.
3. `cyrius test` runs every suite in `tests/`.

## Architecture Rules

- **The `core_*` modules have no I/O**: no files, no network. Types and logic only.
- **`store_*` owns persistence**: the patra database and the note files.
- **`search_*` owns the indexes, queries and ranking.**
- **`ai_*` owns extraction, summaries and everything that asks a model.** Network calls go through `net_http`.
- The HTTP routes and the MCP tools are thin: the logic is in the modules above.
- **`rust-old/` is the reference.** Behaviour that leaves it needs an ADR in `docs/adr/`. Do not change `rust-old/`.
- **`lib/` is vendored.** Do not edit it; `cyrius deps` writes it.

## Before Submitting

```sh
cyrius build src/main.cyr build/mneme
cyrius test
scripts/pdfcheck.sh        # when the PDF export changed; it needs bayan checked out next to mneme
```

- A change of behaviour comes with a test that fails without it.
- Take at least one expected value from outside mneme: the Rust version, a specification, another program.
- Add an entry to `CHANGELOG.md`.

## Commit Messages

Short and descriptive, with the kind of change first: `fix: backlinks of a renamed note`.

## Git Workflow

- Branch from `main`: `feature/*`, `bugfix/*`, `docs/*`, `refactor/*`.
- Open a pull request into `main`.

## License

Mneme is AGPL-3.0-only: version 3 of the License only. A contribution is made under the same license.
