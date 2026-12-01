# `omp_web_search`: call shapes, and how to read what comes back

```ts
// Returns one string: numbered blocks of title, URL and a page excerpt.
await tools.omp_web_search({ query: "python shutil.copytree documentation site:docs.python.org" })
await tools.omp_web_search({ query: "node.js release", recency: "week", limit: 3 })   // recency: day|week|month|year; limit caps at 10
```

It takes `query` (`q` is refused) and `recency` of `day`, `week`, `month` or `year` (`hour` is refused).

- **Excerpts are leads, not facts.** Two results for one release disagreed on the version: open the
  page before you rely on a number or a date. `recency` and `after:` shift the ranking and do not
  filter. An empty query does not throw: about 20 seconds later it returns a string starting
  `Error: All web search providers failed`. Check for that prefix.
- **Search for a program's history; test its behaviour yourself.** On two tickets about tmux and
  `kill`, three of the six searches gave something the session used. Two led to which tmux release
  added a format modifier (the tmux wiki's Formats page and the CHANGES file; the man page gave no
  versions). One led to the POSIX `kill` utility page: a negative first argument is read as a
  signal number unless `--` comes first (the local man page was not compared). No search answered
  how the installed tmux behaves (which bytes a format modifier changes, whether control bytes
  print raw): a throwaway server did. Neither session judged the searching a net saving. The
  wiki page came back cut off through `web_fetch`; the session read the raw `Formats.md` instead.
