# `omp_ast_edit` and `ast-grep`: call shapes, and how to read what comes back

A pattern is code structure, not text. `$A` is one node, `$$$ARGS` is any number of them, names are
upper case.

## `omp_ast_edit`, with `omp_resolve` and `omp_reject`

It takes `ops: [{ pat, out }]` and `paths: [...]`, as your SDK declares; a bare `{ pat, out }` is
refused, and so is an empty `ops` or `paths` (the declaration does not say "at least one").

```ts
// omp_ast_edit stages a proposal and changes nothing. Read it, then apply or discard.
await tools.omp_ast_edit({ ops: [{ pat: "oldApi($$$ARGS)", out: "newApi($$$ARGS)" }], paths: ["src/**/*.py", "tests/**/*.py"] })
await tools.omp_resolve({ reason: "every match is a call to the old API" })      // apply
await tools.omp_reject({ reason: "two matches are unrelated" })                  // discard
```

- **A proposal stays pending until you resolve or reject it, and proposals stack.** Resolve or reject
  each one before staging the next: `omp_resolve` and `omp_reject` act on the most recent, and an
  older one left behind can be applied later by mistake. Check the proposal's site count against
  what you expect before `omp_resolve`. An `omp_write` to `xd://resolve` is refused: use the two calls.
- **A pattern cannot be limited to one function in a file**, and a proposal can match a site you did
  not mean (one would have wrapped the program's own colour codes). Read every site in the proposal;
  `omp_reject` and narrow the pattern when one is wrong.
- **`omp_ast_edit` does not see inside Rust macro arguments.** `vec![...]`, `println!(...)`,
  `format!(...)`: the parser keeps a macro's arguments as raw tokens, so a pattern matches 0 sites
  there (15 of 15 sites in one fix, after four probe calls). A CLI's print sites and `vec!` rows are
  macros: use `edit` with `replace_all` for them.
- **The same text change at every site in ONE file, however many: native `edit` with `replace_all`**,
  one call per file. Six sites through `omp_ast_edit` took three stage-and-resolve rounds plus hand
  fixes and came out even. Every match in the file changes and there is no preview: grep the old
  string first and count the matches, and read `git diff` after.

  ```ts
  await tools.edit({ file_path: "src/command/list.rs", old_string: "Cow::Borrowed(&self.", new_string: "util::terminal_safe(&self.", replace_all: true })
  ```

## `ast-grep`, through `bash`

There is no `omp_ast_grep` binding: `tools.omp_ast_grep(...)` throws a `TypeError`. `ast-grep` is a
command, and `sg` on this box is a different program: write `ast-grep`.

```ts
await tools.bash({ command: "ast-grep run -l python -p 'getattr($$$A)' src tests --json=compact" })
```

- **A pattern matches one node shape and is silent about the others.** `except Exception:` does not
  match `except Exception as e:` (1 of 7 found), `$O.x = $V` does not match `+=`, and a parameter can
  be bare, typed, defaulted or both. Count the same thing with grep: where the two counts differ,
  read the difference before trusting either. "Every function with parameter X" needs a rule, not a
  pattern: `ast-grep scan --inline-rules` with `kind: function_definition` and one alternative per
  parameter kind (`identifier`, `typed_parameter`, `default_parameter`, `typed_default_parameter`).
- **A pattern matches the call as it is written.** `print_error($A)` matched 0 calls where
  `ui::print_error($A)` matched all 15; the bare form matches only bare calls, such as the ones
  inside the module that defines the function.
- **`ast-grep` does not see into a Rust macro's arguments.** A pattern for the macro itself matches
  (`println!($$$A)`: 357 of 357). A call written inside `vec![...]` is raw tokens to the parser: in
  one file it found 5 of 9 `ListItem::new(...)`, 2 of 13 `Span::styled(...)` and 5 of 36
  `Line::from(...)`, and it missed a `Span::raw(...)` that printed server text, which only grep
  found. A macro nested in another macro's arguments is missed the same way (589 of 618 found).
  For calls in Rust, count with grep first.
- **A rule that made a worklist on a sweep:** every print or format macro with no `sanitize` call
  anywhere inside it. `ast-grep scan -r rule.yml src --json=compact` listed 516 across the crate, and
  rerun after the fix it listed what was left to read. `stopBy: end` is what makes `has` look all
  the way down; without it the rule matches every macro. A macro nested in another macro is not
  listed: read it inside its parent.

  ```yaml
  id: print-unsanitized
  language: rust
  rule:
    kind: macro_invocation
    all:
      - has:
          field: macro
          regex: '^(println|print|eprintln|eprint|format|write|writeln)$'
      - not:
          has:
            stopBy: end
            kind: identifier
            regex: '^sanitize(_line)?$'
  ```
