---
name: omp-tools
description: >
  Load at the START of any task that edits code in an existing repo (fixing a bug or ticket,
  hardening, refactoring, renaming) or reads a PDF, XLSX, SQLite file, archive or notebook. A short
  card: which task shapes are worth a tools.omp_* binding (omp_lsp, omp_ast_edit, omp_eval,
  omp_debug, omp_read, omp_edit, omp_web_search), which reference file holds each one's call shape,
  and how to read the diagnostics dsh sends after a Python edit.
---

# omp-tools: which task shapes are worth a `tools.omp_*` binding

`tools.omp_*` are omp's own tools, bridged into this session by dsh's omp-emu plugin and called inside
`run_code` like any other binding. Each returns text: print or return the part you need. This
session has ten: `omp_lsp`, `omp_ast_edit` (with `omp_resolve` and `omp_reject`), `omp_eval`,
`omp_debug`, `omp_read`, `omp_edit`, `omp_write`, `omp_web_search`. `omp_ast_grep` does not exist,
and `omp_generate_image`, `omp_tts` and `omp_wait` are switched off: calling one of the four should
throw `TypeError: tools.omp_ast_grep is not a function` (seen for `omp_ast_grep`), which reads like
a typo of yours and is not.

**A small fix needs none of them.** When the change touches one uniquely named function, grep, read,
edit and bash reach the same fix in the same number of steps, and in paired runs a session told to
use a binding rarely wrote a better fix (`references/evidence.md` has the runs). Reach for a binding
because the task has one of the shapes in the table.

**Read the binding's file before your first call of it**, with `tools.read`; the paths are relative
to this skill's base directory, named above these instructions. Each file holds the call shapes,
how to read the result, and the shapes that fail. Your SDK now declares the arguments of `omp_lsp`
and `omp_ast_edit`, so their file is for reading the answer, not for the call shape. `omp_edit` fails
when its lines were not read first: 25 of 75 calls on record failed, 17 of them for want of that read. The `omp_lsp` and `omp_debug` rows were
measured on Python: in Rust, read the Rust note in the file before you use an answer.

| The task has this shape | Call | What it buys | Read first |
|---|---|---|---|
| Find every use of a method or function whose name is shared (`activate`, `reset`, `get`, `run`) or re-exported | `omp_lsp` `references` | the exact call sites, where grep returns every class's (47 sites against 419 grep lines on one repo) | `references/lsp.md` |
| Rename a symbol across files | `omp_lsp` `rename` | every reference and import line changed; `apply: false` previews it | `references/lsp.md` |
| You met an unfamiliar symbol at a call site | `omp_lsp` `definition`, `hover`, `symbols` | where it is defined, its signature and docstring, without opening files | `references/lsp.md` |
| You want a `.py` file's findings and no message brought them (next section), or you want them before you touch it | `omp_lsp` `diagnostics` | unused imports, undefined names and wrong keyword arguments, including ones no test reaches: about a second once the server runs | `references/lsp.md` |
| Make the same code change at 3 or more sites of one syntactic shape, across files | `omp_ast_edit`, then `omp_resolve` | 2 calls and one proposal to review, instead of an edit per site. Not inside Rust macro arguments, and not when every site is in one file | `references/ast.md` |
| Search by code structure: a signature that spans lines, every function with a given parameter, an assignment but not its look-alike in a comment | `ast-grep` through `bash` (there is no `omp_ast_grep`), with the count checked against grep. Not for calls inside a Rust macro's arguments | grep missed 2 of 19 multi-line `def`s; for a distinctive name grep finds the same sites three times faster | `references/ast.md` |
| A ticket says "confirm it is real before fixing", or you need to know what code returns | `omp_eval` | the bug reproduced in one call, and the same cases rerun after the fix | `references/eval-debug.md` |
| A value is wrong several calls deep, or a line the ticket names changes state you cannot see from the code | `omp_debug` | stop on the line, read the real locals, step once and read them again (one fix found a second attribute overwritten a step later, which the ticket had missed). Not when one print or one `omp_eval` call answers it: a session is 5 seconds and six calls before the first value, and the host has ONE debug session: while another dsh session's program is live, your call is refused and says so | `references/eval-debug.md` |
| You need to look at a PDF, DOCX, XLSX, SQLite file, archive or notebook | `omp_read` | its text or tables in one call, with no parser to write; native `read` is text only. To total or filter many rows, script it instead | `references/files.md` |
| Many separate line-addressed changes to ONE file, wanted all or none | `omp_read` exactly those lines, then one `omp_edit` | 40 scattered one-line changes in one call instead of 40 edits; refused, with nothing written, when a target line changed since the read | `references/files.md` |
| You need a URL you do not have: a docs page, a release page, hits for a pasted error message | `omp_web_search` | up to 10 titled URLs with page excerpts in about a second. dsh has no native search, only `web_fetch` for a URL you already hold | `references/web-search.md` |

## After a native `edit` or `write` of a `.py` file, the findings come to you

dsh sends the `omp_lsp` findings your call added as the next message, starting `[omp-emu: N new
omp_lsp finding(s) in <file> since before your`. The findings the file already had are left out, so
what arrives is yours to fix or to judge. Pyright resolves imports against the `.venv` in the
session's directory, so a `reportMissingImports` there is real. Inside one `run_code` call a file's
findings come once, after the call, for all its edits of that file. Two messages need an `omp_lsp`
`diagnostics` call of your own: one that ends `[cut at 4000 of N characters]`, and `[omp-emu: no
omp_lsp check of <file> after your edit: <why>; ...]`, which means the edit was NOT checked. No
message after a native edit of a `.py` file in the session's directory means it was checked and
added nothing. A `.py` file outside that directory, or changed another way (`bash`, `omp_edit`),
gets none, and under a confining sandbox there is neither the message nor the call: run the
project's own linter through `bash`.
Read `references/lsp.md` when the first message arrives; it has the rest.

## Native tools for everything else

| Task | Use |
|---|---|
| Reading source text | `read`: a bare `omp_read` of a code file returns an outline, not the text |
| Finding a string, a config key, a uniquely named function | `grep`: the same lines as LSP, with no server to start |
| One edit where you can name unique text; a new file; overwriting a file | `edit`, `write`: `omp_edit` needs a read first and a line number, and no task was found where `omp_write` wins |
| The same text change at every site in one file, however many | `edit` with `replace_all: true`, one call per file (`references/ast.md` has the shape and the check) |
| Running tests, git, builds | `bash`: omp's bash is not bridged |
| Waiting on a job | `job_output({ job_id, wait: true, timeout_ms: 60000 })`, with the `jobId` that `bash` with `run_in_background: true` returned. `omp_wait` is gone, and it never waited: it answered "Nothing to wait for" for a native job and for a live debug session alike |
| Moving a Python module | `git mv`, then fix the imports grep finds: `omp_lsp` `rename_file` moves the file but does not rewrite imports |
