# BrowserScript (`bs`)

`bs` runs line-oriented, Tcl-style browser instructions from a `.bs` file in
a running Chromium, over the Chrome DevTools Protocol. In a Kykeon guest
started with a browser (you are), `browser` starts a Chromium VM on demand
and prints its CDP WebSocket URI:

```sh
bs --endpoint "$(browser)" review.bs
```

If Chromium exits, the next `browser` call provisions a fresh one with a new
URI. The browser VM stops when this VM exits. It can reach public HTTP and
HTTPS sites unless the operator turned that off.

## The language

One command per line. `#` starts a comment line. Double-quote selectors
that contain spaces. `[...]` evaluates a query; `$name` reads a variable.

| Instruction | What it does |
| --- | --- |
| `open URL` | Navigate the current tab; wait for the new document to commit. |
| `wait text SELECTOR -timeout 15s` | Wait for nonempty rendered text (default 15 s; s or ms). |
| `[location]` | The current URL, after redirects. |
| `[text SELECTOR]` | Trimmed rendered text of the first match. |
| `[links -same-origin -unique -limit 3]` | Link URLs in document order; each filter optional. |
| `set name VALUE` | Store a string or query result. |
| `foreach name $list {` ... `}` | Run the lines up to a line holding `}` for each item. |
| `print VALUE ...` | Write a tab-separated line to stdout. |

Example:

```tcl
open https://example.com/
wait text body -timeout 15s
print [location] [text body]

set pages [links -same-origin -unique -limit 3]
foreach url $pages {
    open $url
    wait text body -timeout 15s
    print [location] [text body]
}
```

## Uses

- Check a site or preview an agent built: open it, read text, follow links.
- Give threads you create a browser with `agora thread new ... --browser`,
  and tell them about `bs` in their goal.
- Keep scripts that work in `skills/` next to the procedure that uses them.

The source is `browser-script` (`agora source cat browser-script README.md`).
Page queries are defined in Soma; the interpreter is Rust.
