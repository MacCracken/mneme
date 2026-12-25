# 018 — HTML export on bayan's Markdown

**Status**: Accepted
**Date**: 2026-12-24

## Context

`src/io_export_html.cyr` turned a note into HTML with its own converter: headings to level three, paragraphs, flat
lists of `-` items, and bold, italic, code spans and links, each looked for by its marks alone. Everything else came
out as a paragraph of source: numbered lists, nested lists, code blocks, quotations, tables, images, rules. A code
block with a blank line in it was cut into paragraphs.

rust-old used comrak, with four extensions switched on: tables, strikethrough, task lists and bare links. bayan has a
CommonMark parser and HTML writer with the same four (`bayan_markdown_parse_ext` with `MD_EXT_GFM`, and
`bayan_markdown_to_html`), and mneme already carries bayan.

## Decision

**A note is converted by bayan, with the four extensions rust-old set.** mneme's converter is gone. The page around
the note, the index and the style sheet stay mneme's.

The output was compared with comrak 0.36.0, the version in `rust-old/Cargo.lock`, over 43 short texts covering every
block and inline kind above, unsafe links, entities, escapes and raw HTML. It is the same byte for byte except:

- **Raw HTML is shown as text.** comrak leaves it out and writes `<!-- raw HTML omitted -->`; bayan escapes it, as
  mneme has done since 1.2.3. A reader sees what the note holds, and none of it runs.
- **A task list's check box** is `<input disabled="" type="checkbox">`, where comrak writes
  `<input type="checkbox" disabled="" />`. The meaning is the same.

Two more choices are mneme's:

- **A note bayan refuses is exported as its source**, escaped, in a `<pre>`. bayan refuses a note nested more than
  128 deep; comrak has no such limit.
- **A tag in the side bar is escaped.** rust-old wrote it as it was, so a tag holding `<script>` ran.

## Consequences

- **Positive**
  - Numbered and nested lists, code blocks, quotations, tables, images, rules, task lists and headings of all six
    levels are exported as what they are.
  - Emphasis follows CommonMark: `a * b * c` stays text, and emphasis nests.
  - About 150 lines of parsing code are gone from mneme.
- **Negative**
  - The page source changes for almost every note, because bayan ends a block with a newline.
  - Some text that used to become a link or emphasis no longer does, where CommonMark says it is neither. A link
    target holding a space and a quote is one.
- **Neutral**
  - Wiki links stay as `[[text]]`, as they did in rust-old. bayan can write them as links (`MD_EXT_WIKILINKS`), but
    the target would have to be turned into the exported file's name first.
  - The PDF export keeps its own reading of Markdown (ADR 017).

## Alternatives considered

- **Extend mneme's converter.** That is writing a second CommonMark parser next to the one mneme already links.
- **Leave raw HTML out, as comrak does.** It loses text without saying what was lost.
