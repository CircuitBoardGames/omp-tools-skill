# The measurements behind the omp-tools card

For whoever edits this skill, or doubts a row of its table. A session doing a task does not need it.

## Told to use a binding, a session rarely wrote a better fix

Paired runs on real tickets: the same brief to two or three sessions, one of them told to use a
binding, each fix graded blind out of 25. Two runs of one brief differ by about two points.

Mapping the call sites with `references`
before a small fix buys nothing: where each name has one definition it returns what grep returns
(two tickets, and both fixes graded below the ones made without it). Across seven tickets, a session
told to use `omp_lsp`, `omp_debug` or `omp_ast_edit` wrote a better fix than one left alone once and a
worse one three times; three came out level, within the two points (of 25) that two runs of one
brief differ by (lsp worse 2 of 2, debug level 3 of 3, ast edit better 1, worse 1). Told to make its
edits with `omp_edit` on three more tickets (print sites in 1 to 4 source files each), it came out
level on all three, a point or two lower each time, in 13, 26 and 26 steps against 20, 17 and 21. So
`omp_edit` did not make a fix better or a run shorter: use it for the shape in the table, edits
that must land together, not as a replacement for `edit`. Told to find its print sites with
`ast-grep` on a sweep ticket, a session came out level too (21 against 19), and so did two told to
navigate with `omp_lsp` on Rust tickets, a point lower each time (23 against 24, 21 against 22).
Two told to watch a Rust bug under `omp_debug` first came out level as well (23 against 23, 23
against 22), in 11 and 17 steps against 8 and 12. Two told to look up tmux's and `kill`'s documentation
with `omp_web_search` before a fix came out level too (21 against 22, 20 against 20), in 50 and 37
steps against 57 and 27.
Changing the guidance did not produce a call either. On two more Rust tickets (which worktree an
agent belongs to, across several commands; several tmux format strings with one flaw) three
sessions each wrote the fix: one with this skill, one with a five-line card of when to call which
binding in its brief and told not to load the skill, one with omp's own "MUST use" tool rules as
workspace instructions beside this skill. None of the six made an `omp_*` call; the two given the
MUST rules read and edited with the native tools too. Grades: this skill 22 and 21, the card 18
and 23, omp's rules 19 and 22, so no arm led on both, and the grader put the first ticket's spread
down to the shape of the fix (one shared function against two copies), not to a tool. The sessions
given omp's rules packed more calls into a step, one run each: 14 and 21 steps against 23 to 33,
with 71 calls against 49 and 59 on the first ticket and 56 against 59 and 56 on the second. Their
fix on the first ticket was not rustfmt-clean. Neither ticket was a rename or one change at many
sites of one shape, so this says nothing about those rows.
Putting those MUST rules in the system prompt itself produced no call either. On a Python ticket
(new destination checks in a network blocker's socket wrappers, with its messages, tests and docs)
one session ran as usual and one had omp's rules appended to its system prompt, with a line that
they win where this skill says optional. Both loaded this skill and neither made an `omp_*` call:
the second edited and found its callers with the native tools, under rules saying MUST use
`omp_edit` and `omp_lsp`. One pair: 43 and 27 steps, 96 and 73 calls without the skill load, fixes
graded 22 and 20, inside the two points. The session given the rules was the shorter one again.

## `omp_read`, `omp_edit`, `omp_write` against the native three (2026-11-30)

Six small tasks, one session told to use no `omp_*` binding (n) and one told to read, edit and
write with these three (o). One run per arm, so no spread is known. Every arm got the right result
(s1 to s4 and s6 against expected output, s5 by its own tests).

| Task | Arm | Minutes | Model turns | Tool calls | Failed | Tokens |
|---|---|---|---|---|---|---|
| s1 answers from an xlsx, a SQLite file, a zip and a notebook | n | 1.4 | 7 | 9 | 0 | 0.25M |
| | o | 1.3 | 8 | 24 | 1 | 0.42M |
| s2 replace one block of some 450 lines and delete two more, in a 3,000-line file | n | 0.9 | 6 | 8 | 0 | 0.21M |
| | o | 1.1 | 7 | 9 | 1 | 0.32M |
| s3 forty scattered one-line changes in a 1,200-line file | n | 2.3 | 6 | 47 | 0 | 0.21M |
| | o | 1.5 | 8 | 20 | 0 | 0.37M |
| s4 five of sixty identical stanzas | n | 0.7 | 4 | 3 | 0 | 0.13M |
| | o | 0.8 | 5 | 8 | 0 | 0.22M |
| s5 a small package from a spec | n | 1.0 | 3 | 7 | 0 | 0.10M |
| | o | 1.1 | 3 | 9 | 0 | 0.13M |
| s6 four invoices in a four-page PDF with compressed text | n | 0.6 | 5 | 5 | 0 | 0.17M |
| | o | 0.5 | 5 | 6 | 0 | 0.22M |

Tokens are totals, mostly cache reads; the o arms also loaded this skill, then 31,000 characters.

- **s3 is the one task where a binding was faster.** One `omp_edit` call with 40 operations took 2.6
  seconds; the 40 native edits spent 80.6 seconds in their calls, most of it the diagnostics check
  each Python edit then waited for. The fewer calls are the binding's; the time is the check's, and
  goes when the plugin checks once per `run_code` call (the plugin's later fix: one check per file per `run_code` call).
- **s2:** `omp_edit` refused to cut lines it had not displayed, so the arm read 50,000 characters of
  the blocks to be allowed to delete them. The native arm changed the file from inside `run_code`
  with `node:fs`, with no tool call at all.
- **s1:** `omp_read` read all four formats, and pulled the rows into context to answer (21 `omp_read`
  calls). The native arm parsed each file with a short Python script.
- **s6:** `omp_read` returned the PDF's text in one call. The box has no `pdftotext` or `pypdf`; the
  native arm unpacked the page streams with `zlib` in one script.

Mined from 199 archived dsh session logs (tool calls only: a file read or written from inside
`run_code`'s own code is not counted):

| Tool | Calls | Failed |
|---|---|---|
| native `read` / `edit` / `write` | 809 / 1,307 / 184 | 2 / 10 / 5 |
| `omp_read` / `omp_edit` / `omp_write` | 117 / 75 / 14 | 4 / 25 / 6 |

Of `omp_edit`'s 25 failures, 9 needed a prior `omp_read` for the file's tag and 8 touched lines not
shown under that tag. Of 534 native edit groups (one file in one model turn), 259 held two or more
edits. Files were read through the shell (`cat`, `sed -n`, `head`) 1,066 times against 809 native
reads.
