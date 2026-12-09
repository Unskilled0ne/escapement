> **Moved.** This guard is now `escapement` in [appsec-gates](https://github.com/Unskilled0ne/appsec-gates), alongside the other application-security guards and an AST scanner. This repository is archived.

# escapement

**XSS output encoding, proven both ways in CI: a payload is live without autoescaping and inert with it.**

Cross-site scripting is an output-encoding bug: user input written into a page
without context-correct encoding becomes live markup. `escapement` renders the
same payload with and without Jinja2 autoescaping and proves the difference on
every push.

```
render_unsafe("<div>{{c}}</div>", c="<script>…")  ─► <div><script>…</script></div>  → LIVE XSS (the risk)
render_unsafe('<input value="{{v}}">', v='" on…')  ─► breaks out of the attribute      → LIVE XSS (the risk)
render_safe(  same payloads)                        ─► &lt;script&gt; / &#34;           → INERT TEXT
render_safe("… {{ c | safe }} …", untrusted)        ─► live again                        → FOOTGUN (documented)
render_safe("<p>Hello, {{name}}!</p>", "Alice")     ─► <p>Hello, Alice!</p>              → OK
```

## How it works

[`escapement.py`](escapement.py):

- **`render_safe`** — a Jinja2 environment with autoescaping on, so `< > & " '`
  are HTML-encoded. `<script>` becomes `&lt;script&gt;` (text, not a tag) and a
  `"` in an attribute becomes `&#34;` (can't break out).
- **`render_unsafe`** — autoescaping off, included only to demonstrate the XSS
  in the tests.

The tests also prove a real footgun: applying `| safe` to untrusted input
re-enables the vulnerability even in an autoescaping environment — `| safe` is a
promise *you* have already made the value safe.

## Run it

Requires Docker.

```bash
bash tests/run_xss.sh
```

Expected tail:

```
 escapement xss encoding: 8 passed, 0 failed
```

## Layout

```
escapement.py            render_safe (autoescape) + render_unsafe (the demo)
tests/test_escapement.py the two-way proof (XSS demonstrated, then neutralised; |safe footgun; benign OK)
tests/run_xss.sh         runs it in a pinned Python image
.github/workflows/       CI: the XSS proof + shellcheck
```

## Limits (what this does and does not prove)

- **Autoescaping is for the HTML body/attribute context.** It is not the right
  encoding for user data placed inside a `<script>` block, a URL, inline CSS or
  an event handler — those need context-specific encoding (or, better, don't put
  untrusted data there). Keep untrusted values out of dangerous sinks.
- **`| safe` / `Markup()` disable the protection by design.** Only mark a value
  safe when *you* produced it safely; never on raw user input. The tests prove
  this re-opens the hole so the trap is visible.
- **Defence in depth still applies.** Output encoding is the primary fix;
  pair it with a strong Content-Security-Policy (see the companion `lintel`
  repo) so a missed sink is less catastrophic.
- **DOM-based XSS lives in the browser.** Server-side templating encoding does
  not cover `innerHTML`/`eval` sinks in client JavaScript; those need the same
  discipline in the front-end framework.

## License

MIT — see [LICENSE](LICENSE).
