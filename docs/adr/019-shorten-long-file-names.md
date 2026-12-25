# 019 — Shorten the file name of a long title

**Status**: Accepted
**Date**: 2026-12-24

## Context

A note's file is named after its title: the slug, and `.md`. rust-old uses the slug whole, however long it is. A file
name holds 255 bytes on Linux's usual file systems, so a note whose slug is longer cannot be written, and creating it
fails.

Two things have made that more common:

- **The write needs room.** A note is written to a temporary file beside it and renamed (1.2.3). The temporary name is
  the note's with `.cyrtmp.`, the process id, a dot and a count behind it. With a process id of seven digits that
  leaves 235 bytes for the slug, and less once the count has two.
- **A slug keeps the letters of any script since 1.4.0.** A Cyrillic letter takes two bytes and a Chinese character
  three. A Russian sentence of 136 characters is 245 bytes, which the database stores. 1.3.0 dropped such
  letters, so its names were short, and often empty.

## Decision

**A slug of more than 224 bytes is cut after a whole character and ends in `-` and the first eight hex digits of its
SHA-256.** 224 is 255 less 5 for the longest extension (`.html`) and 26 for the temporary name: 8 for `.cyrtmp.`, 7 for
a process id, 1 for the dot and 10 for the count.

It is done in `mneme_core_text_slug`, so that a note's file, a wiki link to it, a PDF's name and a template's path agree.
Where a slug keeps `/` (a link in a Notion export), each part is a name of its own.

rust-old fails such a create, so this is a divergence.

## Consequences

- **Positive**
  - No title the database can store, 255 bytes in any script, is too long for its file name.
  - One long title no longer stops the PDF export of the notes after it.
  - Two long titles that differ only at the end are two files.
- **Negative**
  - The name of a long title ends in digits that mean nothing to a reader.
  - An ASCII title of 225 to 235 bytes used to get its whole name, and a new note with it gets a shortened one. A
    note that exists keeps its file, but a wiki link converted by its title names the new form.
- **Neutral**
  - The digits depend on the slug alone, so the same title always gives the same name. A second note of the same title
    is still refused.
  - A title with no letter or number, such as `!!!`, still has an empty slug, as in Rust. Its file is `.md`, so a second
    one in a vault is refused unless it comes with a path.

## Alternatives considered

- **Cut without the digits.** Two titles that begin alike would share a name, and the second note could not be created.
  In 1.3.0 a Russian title ending in `1` and one ending in `2` were two notes.
- **Report the failure better and keep the limit.** The limit would be about 120 letters in Cyrillic and 78 in Chinese,
  inside what the database takes.
