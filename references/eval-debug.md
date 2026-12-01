# `omp_eval` and `omp_debug`: call shapes, and how to read what comes back

A question one print or one `omp_eval` call answers gets that: an `omp_debug` session is 5 seconds
and six calls before the first value.

## `omp_eval`

```ts
// A kernel that keeps its variables. Python runs in the project's .venv when there is one.
await tools.omp_eval({ language: "py", code: "from pkg.mod import f\ncases = ['a', 'b']\nprint({c: f(c) for c in cases})" })
await tools.omp_eval({ language: "py", code: "import importlib, pkg.mod as m\nimportlib.reload(m)\nprint({c: m.f(c) for c in cases})" }) // after the fix: call through the reloaded module, the old `f` is stale
```

`language` is `"py"` or `"js"`; `"python"` is refused. There is no `omp_eval` for Rust.

## `omp_debug`

```ts
// ONE session for the whole dsh host. It belongs to the dsh session that launched it.
await tools.omp_debug({ action: "sessions" })                                    // lists yours only; another session's is not shown
await tools.omp_debug({ action: "launch", program: "script.py", cwd: "/abs/path/to/project" }) // result starts "Session debug-N": that id is yours
await tools.omp_debug({ action: "launch", program: ".venv/bin/python", args: ["-m", "pytest", "tests/test_mod.py", "-k", "name", "-x", "-q"], cwd: "/abs/path/to/project" }) // a test run
// Python: launch returns while the program is still starting: pause before set_breakpoint. (Rust differs: see below.)
await tools.omp_debug({ action: "pause" })
await tools.omp_debug({ action: "set_breakpoint", file: "src/pkg/mod.py", line: 74, condition: "host.startswith('127.')" }) // condition optional
await tools.omp_debug({ action: "continue" })                                    // "Stop reason: breakpoint"
await tools.omp_debug({ action: "stack_trace", levels: 5 })
await tools.omp_debug({ action: "evaluate", expression: "host" })                // any expression, in the stopped frame
await tools.omp_debug({ action: "scopes" })                                      // prints "Locals: ref=12"
await tools.omp_debug({ action: "variables", scope_id: 12 })
await tools.omp_debug({ action: "step_in" })                                     // also step_over, step_out
await tools.omp_debug({ action: "terminate" })                                   // YOUR session (the id your launch returned), before your next launch
```

- **The host has one debug session, and it belongs to the dsh session that launched it** (since
  2026-12-01; before, one session could pause another's program). While another session's program is
  live, your `launch`, `pause` and every other call fail with `omp-emu refused omp_debug <action>: debug
  session debug-N belongs to another dsh session in this host ...; the call did not run`, and your
  `sessions` answers `No debug sessions.`. Nothing of yours is wrong: use `omp_eval` (in Rust, which
  has none: the failing test's message, or a print), or try the launch once more a minute later. It
  frees when that session terminates its program, the program exits, or that session closes.
  Terminate yours when you are done, so the next session can launch.
- **In Python, `launch` takes about 5 seconds and returns `Status: running`.** A breakpoint set before
  `pause` is missed or hangs the session; if calls start timing out, `terminate` your own session and
  launch again.
- **Pass `cwd` as the project root, and launch `.venv/bin/python -m pytest`, not `.venv/bin/pytest`.**
  The program runs under the `.venv` of its `cwd`; where the cwd has none (a script under `/tmp`) it
  runs the system Python. A console script's first line can name another checkout's interpreter, so
  the debugger steps a different copy of the code. At the first stop, `evaluate` `sys.executable` and
  `<module>.__file__`: when either is not under your project, `terminate` your session and launch again
  with `cwd` set.
- **Launched that way, the program runs under the project's own Python**, so its packages import. A test
  plugin that blocks sleep, threads or sockets also blocks the debugger's own threads: switch it off
  for the debug run (pytest-test-categories: `"-o", "test_categories_enforcement=off"`).
- **A failed `evaluate` rejects with the Python traceback.** Wrap it in try/catch and read the last line.
- **"adapter 'debugpy' is not available"**: the plugin's Python Debugger option is unset, or names a
  Python without debugpy. Use `omp_eval`, or prints.
- **`omp_debug` works on a Rust binary, through gdb. The one-session rule holds; the Python
  advice on `launch`, `pause` and `evaluate` does not.** `launch` the built program, or a test binary
  (`resource-lock suite -- cargo test --no-run` prints its path under `target/debug/deps/`) with
  `args: ["<test name>"]` and `cwd`. It returns in under a second, already stopped at `main`: set the
  breakpoint and `continue`, no `pause`. `scopes` lists Arguments, Locals and Registers; `variables`
  with the `scope_id` of the first two shows names, values and types (Registers is some 60 lines).
  `evaluate` with `context: "watch"` reads a plain value (`min` gives `2`, a `&str` its text). For an
  `Option` or a slice it gives the type and a `Variables ref`, not the value; `variables` on that ref
  showed a `None`. Without `context` the text is a gdb command, not an expression:
  `expression: "print live.pid"` gives `$3 = core::option::Option<u32>::Some(42)` (a `String`
  prints as its raw fields), a bare `ts` throws "Ambiguous command" and a bare `end` returns
  nothing. A method call (`ts.len()`) does not evaluate under `watch`; `print ts.len()` was not
  tried. A failed `evaluate` throws here too. After a step the refs from the earlier stop were
  invalid and `print live` answered "No symbol 'live' in current context": read what you need
  at the stop. A panic ends the program with exit code 101. One `step_over` into a panic timed
  out and left the session `running`; that session read the panic message from `output`, then
  `terminate`. On two bug tickets the debugger cost steps and changed nothing, because the failing
  test had already shown the fault: run the test first, and launch the debugger only when its
  message does not say which value is wrong.
