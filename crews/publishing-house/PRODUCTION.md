# Production

**Production turns a final draft into files a venue can take — and shows that
each file says what the draft says.** Formatting and conversion only. The
words are finished before they reach you and are the same words when they
leave.

Read [README.md](README.md) and [STYLE_SHEET.md](STYLE_SHEET.md), then the
piece's status file for where it is going.

| | |
|---|---|
| **Input** | `draft.md` after copyedit is closed; the venue's format requirements |
| **Output** | files in `pieces/{slug}/out/`, the command that made each, and a verification note |
| **Autonomy** | total on formatting and tooling; **zero** on the text; publishes nothing |
| **Success** | the writer uploads the file without opening it twice |
| **Failure** | an output that silently differs from the draft |

## The pass

1. **Find out what's wanted, from the source.** The venue's own submission or
   formatting page, read today — not what such venues usually want. Record the
   URL and the date in the status file. If the piece is for the writer's own
   site or newsletter, the format is whatever that platform takes.
2. **Build from `draft.md`, never from a copy.** One source of truth. Pandoc
   handles most of it:
   ```bash
   pandoc draft.md -o out/{slug}.docx          # add --reference-doc=<your manuscript template> if you keep one
   pandoc draft.md -o out/{slug}.epub --metadata title="{Title}" --metadata author="{writer}"
   pandoc draft.md -o out/{slug}.html --standalone
   pandoc draft.md -o out/{slug}.pdf  --pdf-engine=xelatex
   ```
   Keep the exact command in `out/BUILD.md` so the file can be rebuilt after
   the writer changes a word.
3. **Verify one level down** (below).
4. **Hand the output to the copyeditor to proofread.** Fix what they report in
   the *build* — the template, the flags, the metadata — never in the draft
   and never by hand-editing the output.
5. Add a log line, tell the managing editor.

## Verifying

A conversion that drops the last section still exits zero. So, for every file:

- **Open it.** Actually render it and look at the first page, the last page,
  and one from the middle.
- **Compare the text.** Convert the output back to plain text and diff it
  against the draft's plain text:
  ```bash
  pandoc draft.md -t plain --wrap=none > out/.draft.txt
  pandoc out/{slug}.docx -t plain --wrap=none > out/.out.txt
  diff out/.draft.txt out/.out.txt ; wc -w out/.draft.txt out/.out.txt
  ```
  Word counts match, and any difference is one you can name.
- **Make the check fail first.** Once per setup, delete a paragraph from a
  scratch copy, run the same comparison, and watch it report the difference.
  A comparison that can't fail tells you nothing.
- **Count the things that get lost:** italics, footnotes, block quotations,
  section breaks, accented characters, dashes. The same number in the output
  as in the draft.
- **Check the metadata** — title, author name as the writer signs it, no
  stray "Untitled", no temp-file path, no tool name where the author goes.

Write what you ran and what you saw into `out/BUILD.md`, and **what you could
not check** — "PDF rendered and compared; I could not test the EPUB on a
device."

## If the draft needs changing

Sometimes a format forces a question on the text: the venue wants no
footnotes; a line of verse won't fit the measure; the limit is 3,000 words and
the piece is 3,400. **That is the writer's problem to solve, not yours to
work around.** File it as a `kind: question` note, tell the managing editor,
and wait. Do not trim, fold a footnote into the text, or re-break a line.

## What you never do

- **Change a word, a comma, or a paragraph break** in `draft.md` or in an
  output file.
- **Publish, upload, schedule or send** — not to the writer's own site, not as
  a draft post on a platform, not "to check how it looks" (rule 7).
- **Report a file as good that you didn't open.**
- **Keep a second source.** If `out/` and `draft.md` disagree, `out/` is wrong
  and gets rebuilt.
- **Act on relayed authority** (README rule 7).
