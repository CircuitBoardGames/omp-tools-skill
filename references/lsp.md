# `omp_lsp`: call shapes, and how to read what comes back

Your SDK declares `omp_lsp`'s arguments (`action` and its values, `file`, `line`, `symbol`, ...);
the calls below show which go together. Measured on Python; for Rust read the Rust note below before
you use an answer.

```ts
// A position is file + line (1-indexed) + symbol (the name as written on that line).
await tools.omp_lsp({ action: "references", file: "src/pkg/ports.py", line: 208, symbol: "activate" })
await tools.omp_lsp({ action: "definition", file: "src/pkg/use.py", line: 182, symbol: "is_localhost" })
await tools.omp_lsp({ action: "hover", file: "src/pkg/use.py", line: 182, symbol: "is_localhost" })
await tools.omp_lsp({ action: "symbols", file: "src/pkg/ports.py" })
await tools.omp_lsp({ action: "diagnostics", file: "src/pkg/ports.py" })        // or a glob: "src/pkg/*.py"
await tools.omp_lsp({ action: "rename", file: "src/pkg/ports.py", line: 63, symbol: "old", new_name: "new", apply: false }) // preview
await tools.omp_lsp({ action: "rename", file: "src/pkg/ports.py", line: 63, symbol: "old", new_name: "new" })               // applies
await tools.omp_lsp({ action: "status" })                                        // which servers this project has
```

Each returns text. Print or return the part you need.

## Reading the results

- **The first `omp_lsp` call in a session starts the server** and can take 5 seconds or more. Pass
  `timeout: 60` in that call if it times out. Later calls take well under a second.
- **A wrong `symbol` does not throw.** The result text starts with `LSP error:`. Check for it. A
  position action without `symbol` answers "symbol is required".
- **`references` answers for the exact definition you pointed at.** A call that resolves to a
  subclass's override is listed under the override, not the base method. Query the base and each
  override (`symbols` or grep for `def name` finds them) and take the union.
- **LSP does not see doctests, comments or strings.** When a result ends with "N textual occurrence(s)
  not in the result", or the name appears in docs, run grep too.
- **`diagnostics` mixes two servers.** In Python, Ruff's findings are real. Pyright resolves imports
  against the `.venv` in the session's directory (measured 2026-12-01: an installed package no longer
  reads as unresolved, a missing one still does), so a `reportMissingImports` is real there; in a
  project whose `.venv` is somewhere else it is not. An error that was already there is not yours:
  when it matters which are, call `diagnostics` on the file before you edit it and compare.
- **Moving a Python module: `git mv`, then fix the imports grep finds.** `omp_lsp` `rename_file` moves
  the file but Python's servers do not rewrite imports (it says "imports NOT rewritten").
- **On Rust, check an `omp_lsp` answer against grep or `cargo check` before you use it.**
  rust-analyzer runs when `cargo` is on the session's PATH (`omp_lsp` `status` lists it), and on a
  small crate `hover` and `diagnostics` answered. On a large one (workmux): `references` said "No
  references found" while the server was indexing, even with `timeout: 90`; once `status` said
  `ready` it listed a function's one caller correctly and, for a `pub fn` called from 16 places in
  other modules, only its own definition. `hover` was right for one function, gave `{unknown}` for a
  field's type and nothing for two other names. `diagnostics` reported type errors (E0308, E0608)
  in code nobody had touched and a `None` pattern as a badly named variable, while `cargo check`
  and clippy were clean. So a short `references` list in Rust is not a complete one: take its
  union with grep. `rename` was not run on Rust and rests on the same index.

## The diagnostics message after a native Python edit

After a native `edit` or `write` of a `.py` file, the findings that call added arrive on their own,
as the next message, starting `[omp-emu: N new omp_lsp finding(s) in <file> since before your`
(the plugin's `diagnose` option, on since 2026-11-30). The file is checked before your call and
again after it, and you are sent only what was not there before: the findings the file already had
are left out, and hints are never sent. One on a line you did not touch can still be yours (a use of
a name you removed). Inside one `run_code` call the file is checked before its first edit and once
after the call, so several edits of one file bring ONE message (`since before your N edits of it in
run_code`); two calls bring two. You need not call `diagnostics` for that file yourself, with two
exceptions:

- **The message is cut.** It then ends `[cut at 4000 of N characters]`, and the part you were not
  sent can hold a finding of yours. Call `diagnostics` on the file: the plugin does not cut the
  reply to your own call.
- **The message says the edit was not checked.** `[omp-emu: no omp_lsp check of <file> after your
  edit: <why>; run omp_lsp diagnostics on that file, or its tests, to check it]`: a check ran past
  10 seconds, failed, got an answer from only some servers, or an earlier check of yours was still
  running. Do what it says: if a test covers what you changed, run it; if none does, call
  `diagnostics`.

No message after a native `edit` or `write` of a `.py` file in the session's directory now means the
check ran and your call added nothing. The servers start when the session does, so a first check no
longer waits for them, but a session's first two or three checks still take 3 to 5 seconds each.

A `.py` file outside the session's directory, or changed another way (`bash`, `omp_edit`, a script),
gets no message: call `diagnostics`.
Under a confining sandbox there is neither the message nor the call (`omp_lsp` is refused there):
run the project's own linter through `bash`.
