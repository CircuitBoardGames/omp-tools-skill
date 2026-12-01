# `omp_read`, `omp_edit`, `omp_write`: when each pays, call shapes, and what fails

These three duplicate native `read`, `edit` and `write`. In six paired tasks (one run per arm, both
arms right every time, by the answers or by the tests) and 199 mined session logs, each bought
something in one shape at most: `omp_read` a parser you need not write, `omp_edit` fewer calls,
`omp_write` nothing. None was cheaper in tokens, and the one time gain was not the binding's
(`references/evidence.md`):

| Binding | Pays when | Measured | Stay native when |
|---|---|---|---|
| `omp_read` | you need to LOOK at a PDF, DOCX, XLSX, SQLite file, archive or notebook: its text, its tables, a few values | four invoices in a four-page PDF as text in one call; the session without it wrote a zlib script to unpack the page streams (both right, half a minute each) | you must total or filter many rows: script it (`sqlite3`, `zipfile`, `zlib` are in Python's standard library). Answering four questions from an xlsx, a database, a zip and a notebook took 24 calls and 0.42M tokens pulling rows into context, against 9 calls and 0.25M with scripts. Source text: native `read` |
| `omp_edit` | MANY separate line-addressed changes to ONE file, wanted all or none | 40 one-line changes scattered over 1,200 lines: one `omp_edit` call, 20 calls in all, against 40 native edits and 47 calls | the change is a block you can name by its text, or a large cut. `omp_edit` cuts only lines it has shown you: to replace one block of some 450 lines and delete two more, a session first had to read 50,000 characters of them. Five lines among sixty identical stanzas: 8 calls against native's 3. One edit: native `edit` |
| `omp_write` | no task found | a small package from a spec: 9 calls against 7, tests passing in both | always: native `write` |

`omp_edit` fails far more often than native `edit`: 25 of 75 calls in the mined logs against 10 of
1,307. Nine had no tag from a prior `omp_read` and eight touched lines never shown. Both are avoided
by the read below.

## `omp_read`

```ts
// The selector goes in the path. `offset` and `limit` given as ARGUMENTS are ignored: write "file.py:60-80".
// Every shape here was seen working in a session log of 2026-11-30 or earlier.
await tools.omp_read({ path: "data/report.pdf" })            // text, a "<!-- Page N -->" line before each page. The same for DOCX
await tools.omp_read({ path: "book.xlsx" })                  // every sheet as a table, whole: a large sheet is a large reply
await tools.omp_read({ path: "analysis.ipynb" })             // the cells, in order
await tools.omp_read({ path: "state.db" })                   // lists the tables with their row counts
await tools.omp_read({ path: "state.db:orders" })            // schema and sample rows
await tools.omp_read({ path: "state.db:orders?limit=500&offset=500" }) // rows, paged in the path. limit=2000 returned the same 25,000 characters as limit=500
await tools.omp_read({ path: "logs.zip:logs/" })             // an archive's listing
await tools.omp_read({ path: "logs.zip:logs/day1.log:raw" }) // one member
await tools.omp_read({ path: "src/pkg/plugin.py:598-612" })  // a range; sites far apart: "src/pkg/plugin.py:600,700,800"
await tools.omp_read({ path: "src/pkg/plugin.py:raw" })      // the text with no line numbers and no tag
```

- **A bare `omp_read` of a code file returns an outline, not the text.** For source text use native
  `read`, or a range.
- **Only a read of a file or a range prints a tag** (`[path#TAG]`, the first line). A `:raw` read and a
  directory listing print none, so they do not prepare an `omp_edit`.

## `omp_edit`

```ts
// One string, a hashline patch. Read EVERY line you will touch first: the reply's header [path#TAG] is the tag.
await tools.omp_read({ path: "src/pkg/plugin.py:598-612" })          // header: [src/pkg/plugin.py#233D]
await tools.omp_edit({ input: "[src/pkg/plugin.py#233D]\nPUT 600.=600:\n+    new text of line 600\n" })
// several sites, one call, all or nothing. Every number is the file's as it was at the tag, also after an earlier op in the same call:
await tools.omp_edit({ input: "[src/pkg/plugin.py#233D]\nPUT 600.=600:\n+    first\nPUT 604.=606:\n+    one row replaces three lines\nCUT 610.=611\n" })
// PUT N.=M: replaces lines N to M with the + rows under it, however many rows. CUT N.=M deletes them. PUT <N: and PUT >N: insert before and after line N.
// Every row is new text and starts with +. Never a -old row: the range is what removes the old lines.
```

- **The tag is a hash of the whole file**, four hex digits, printed as `[path#TAG]` at the top of an
  `omp_read` of a file or a range and of every `omp_edit` and `omp_write` reply. No expiry was seen.
  Copy it: a tag this session was never shown is refused. The lines you edit must have been shown to
  you under that tag: an edit to lines you never read is refused once, prints the real lines, and
  the identical call then succeeds. Read that printout; do not retry blind.
- **For many scattered lines, read exactly those lines in one call** (`"settings.py:21,24,26,40"`), then
  send one `omp_edit` with an op per line. That is the shape that paid.
- **`omp_edit` addresses lines by number, so a wrong number silently edits the wrong line**, and a
  range one line too wide deletes that line. The reply prints the lines around each change as they
  now are: read them, and read `git diff` after a range of more than one line. After one edit the
  file has a new tag and new numbering: take the tag from that edit's reply, or read again, before
  the next. If the target line was changed by something else, the edit is refused and nothing is
  written; lines inserted above it are followed, with a warning.
- **A range starts where you say, not where the item does.** A comment, a `#[test]` or a decorator on
  the line above your range stays where it is: two of three sessions left one stranded (a comment
  above a replaced block, a `#[test]` above a function inserted under it) and spent a call removing
  it. Read from the item's first attribute, decorator or doc-comment line. To put a new item above
  an existing one, insert before that line (`PUT <N:`); to replace an item, start the range there
  and repeat the attribute in the `+` rows if the new item keeps it.
- **Sections for several files go in one call**, each under its own header:
  `"[a.rs#TAG1]\nPUT 3.=3:\n+x\n[b.rs#TAG2]\nPUT 9.=9:\n+y\n"` (three files in one call on a real
  fix). The patch is a string in your code: quotes and backslashes in the new lines need escaping
  for JS first, which one session named as a cost.
- **One refused op refuses the whole call, across files.** Three ops with the middle one on a line
  never shown, and two files with a made-up tag on the second: nothing was written in either. Not
  tried: an op refused because its line had changed, beside valid ones.
- **A `.py` file changed with `omp_edit` gets no diagnostics message.** Call `omp_lsp` `diagnostics`
  on it (`references/lsp.md`).

Shapes that fail:

- `omp_edit({ edits: ... })`, or a header without its tag (`[path]`): refused. It takes `input`, and the
  header is `[path#TAG]`.
- An op it does not have (`SWAP`): "payload line has no preceding hunk header". The line ops are
  `PUT N.=M:`, `PUT <N:`, `PUT >N:` and `CUT N.=M`. Two more act on the whole FILE: `REM` deletes it
  and `MV dest` renames it. `PUT N*:` (replace the block that opens on line N) is refused on a
  one-line statement and was not run on a real block.
- Rows written like a diff: a `-old` row is dropped with a warning, and a `- item` row or a row with
  no leading `+` is written into the file as text. Rows are the new text only, each starting `+`; a
  line that itself starts with a dash is `+- item`.

## `omp_write`

```ts
// Native write, plus a tag and (for .py) Ruff findings in the reply. It takes `path`, not `file_path`.
await tools.omp_write({ path: "notes/new.txt", content: "hello\n" })
```

- `omp_write({ file_path, content })` is refused ("`path` must be a string, got nothing"). A `content`
  that is not a string is written as its text (`5` writes "5"). An `omp_write` to `xd://resolve` is
  refused: use `omp_resolve` and `omp_reject`.
- Native `write` returns the previous content; `omp_write` returns a tag for a following `omp_edit`
  instead. Neither checks whether the file already exists, and both follow a path out of the
  working directory.
