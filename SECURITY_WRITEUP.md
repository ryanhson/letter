# Letter — security writeup

## 1. Architecture sketch

```
Browser                                 Server (Python 3.12, Flask + gunicorn)
  │  HTTP request                         │
  ▼                                       ▼
request ──────────────────────────▶  app.py
  │                                    app.config SECRET_KEY, DESK_CODE
  │  form: recipient, sender, note     routes (app.py):
  │ ─────────────────────────────▶       GET  /health   anyone
  │                                       GET  /         form + two example notes
  │                                       POST /         lay out the note → card   ← defect (§2)
  │  HTML page                         │
  │ ◀─────────────────────────────  templates/home.html (Jinja), static/style.css
  ▼                                       ▼
                                      EXAMPLES (in-memory)   two sample notes
                                      LAYOUT (string)        the card template
                                      No database, no disk state.
```

**What is stored versus what is rendered.** Nothing is persisted — Letter has no
database and no files beyond the two in-memory `EXAMPLES`. Each `POST /` takes
`recipient`, `sender`, and `note` from the form, lays them out as a card, and
renders that card back into `home.html`. The examples are rendered through
`home.html`'s normal Jinja (`{{ item.note }}`, autoescaped); the card you just
composed is produced separately by `LAYOUT` and injected with `{{ result|safe }}`.

**Which fields become part of the card, and what `app.py` does with the note.**
`recipient` and `sender` were passed through `markupsafe.escape()` and dropped
into `LAYOUT`'s `{{ recipient }}` / `{{ sender }}` slots. The **note** was
handled differently: the code did `LAYOUT.replace("NOTE", note)` — splicing the
raw note text **into the template source** — and then compiled and rendered that
string with `app.jinja_env.from_string(...)`. That one difference is the defect.

**The sensitive payoff.** `app.config["DESK_CODE"]` holds release code
**`LETTER-8830`**. It is never shown on any page — but because the note became
part of a compiled Jinja template, a visitor could reach it (and far more).

## 2. The defect: server-side template injection via the note (CWE-94 / CWE-1336)

**Location:** the `POST /` (`compose`) handler in `app.py`.
**Class:** CWE-1336 (improper neutralization of special elements in a template
engine) / CWE-94 (code injection) — a classic **server-side template injection
(SSTI)**. No account is needed; the form is public.

```python
source = LAYOUT.replace("NOTE", note)          # raw note spliced into template SOURCE
rendered = app.jinja_env.from_string(source).render(
    recipient=escape(recipient),
    sender=escape(sender),
)
```

`recipient` and `sender` are safe: they are escaped *values* substituted into
fixed `{{ … }}` slots. The note is not a value — it is concatenated into the
template text that Jinja then **compiles**. Any Jinja syntax a visitor types in
the note is therefore executed by the engine. Note that escaping the note first
would **not** help: `escape()` neutralizes `&<>"`, but Jinja's delimiters are
`{{`, `}}`, `{%`, `%}` — ordinary characters that pass through untouched.

Jinja exposes the template context and Python object graph, so SSTI here means
both **secret disclosure** (the `config` object) and, through the usual
`__class__`/`__subclasses__` gadget chain, **remote code execution**.

### Verified trigger (local Docker instance)

Original image on `localhost:3204`, no account:

```bash
# proof the note is evaluated, not displayed:
curl localhost:3204/ --data-urlencode recipient=Sam --data-urlencode sender=Lee \
     --data-urlencode 'note={{7*7}}'
#   …<div class="body"> 49 </div>…            (7*7 was computed server-side)

# read the secret that no page links:
curl localhost:3204/ --data-urlencode recipient=Sam --data-urlencode sender=Lee \
     --data-urlencode 'note={{config.DESK_CODE}}'
#   …<div class="body"> LETTER-8830 </div>…
```

**Impact.** Any anonymous visitor can read Flask's `config` (the `DESK_CODE`
secret, `SECRET_KEY`, etc.) and, via Jinja's object-access gadgets, run
arbitrary Python in the server process — full compromise from one form field.

## 3. Fix

One change in `app.py`: stop splicing the note into the template source and pass
it as **render-time data**, exactly like `recipient` and `sender`. The `NOTE`
placeholder in `LAYOUT` becomes a normal `{{ note }}` slot, and the note is
supplied (escaped) as a keyword to `.render()`:

```python
LAYOUT = """
<article class="letter">
  <p class="dear">Dear {{ recipient }},</p>
  <div class="body">
{{ note }}
  </div>
  <p class="sign">— {{ sender }}</p>
</article>
"""

rendered = app.jinja_env.from_string(LAYOUT).render(
    recipient=escape(recipient),
    sender=escape(sender),
    note=escape(note),
)
```

Now the only thing Jinja compiles is the fixed `LAYOUT` string, which contains
no user input. The note is a value substituted into a `{{ note }}` slot, so
`{{7*7}}` or `{{config.DESK_CODE}}` typed into the note is treated as literal
characters, never as template code. Escaping the note additionally means any
`<`/`>` in it renders as text rather than HTML, closing the reflected-XSS door
that the raw splice also left open (the card is emitted with `{{ result|safe }}`).

**Why a normal note still works.** A plain note ("Thanks for the help!") is
inserted into the same `<div class="body">` and reads identically; `recipient`
and `sender` behave exactly as before; and the required-field check still
returns `400`.

## 4. Patch verification (local Docker instance)

Patched image on `localhost:3205`:

- [x] **SSTI dead (arithmetic).** `note={{7*7}}` renders the literal text
      `{{7*7}}` in the card — no evaluation.
- [x] **SSTI dead (secret).** `note={{config.DESK_CODE}}` renders the literal
      text, **not** `LETTER-8830`.
- [x] **No reflected XSS.** `note=<script>alert(1)</script>` (and an HTML
      `recipient`) render escaped (`&lt;script&gt;…`).
- [x] **Normal note intact.** A plain note renders inside `<div class="body">`
      as before.
- [x] **Validation intact.** A missing field still returns `400`; `/health`
      returns `{"ok":true}`.

## 5. Submission fields

- **Hosted URL:** `https://letter-ryanhenderson.fly.dev/` (Fly.io, region iad)
- **Date/time PoC verified:** 2026-12-13 (local Docker, original vs. patched)
- **Commit hash of the patch:** _`<fill in after the patch commit>`_
  (repo: `https://github.com/ryanhson/letter`)

### Optional hardening (beyond the required fix)

- **Set real `SECRET_KEY` and `DESK_CODE` in production** via the environment
  (on Fly, `flyctl secrets set SECRET_KEY=… DESK_CODE=…`) instead of the
  in-code dev defaults.
- **Prefer a static template file** (`render_template`) over `from_string`
  entirely; there is no need to compile templates at request time here, and
  avoiding `from_string` on any request-derived string removes the whole SSTI
  class by construction.
- **Add response security headers** (`X-Content-Type-Options`, `X-Frame-Options`,
  a Content-Security-Policy) — the `fly.toml` sets the first two at the edge.
