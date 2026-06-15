---
marp: true
theme: acuity
paginate: true
header: "Acuity · Day 2 · Automate It — Validation & a Typed Client"
footer: "Acuity Training · Day 2 of 4"
---

<!-- _class: title -->

# Module 5
## REST API Client — automate & validate
**3 sections · ~40 min** — each builds on the last; we code each one live
1 HTTP with requests · 2 Decorators · 3 The APIClient
---
# Drive the server from Python

M4 gave us **validated Pydantic models** and a **typed server**. Now we write the Python program that calls it — an `APIClient` — and **validate every response** back into those models.

```python
client = AccountClient(base_url="http://localhost:8000")
accounts = client.list_accounts()   # list[BankAccount] — parsed & validated
```

Along the way we write the `@retry` decorator (the module split out of M3) for resilient calls.
---
<!-- _class: section -->

# Section 1 · HTTP with requests
## verbs → status codes → Session + timeout → auth
---
# 1.1 · Verbs — which are safe to retry

A retry **re-sends the identical request** — so the only question is: *does sending it twice do harm?* **Idempotent** = same end state no matter how many sends.

```text
DELETE /accounts/5   ×2  → still just "deleted"     (idempotent → safe to retry)
POST   /accounts {…} ×2  → TWO accounts created     (not idempotent → retry double-creates)
```

`GET`/`PUT`/`DELETE` are idempotent; `POST` isn't — which is why §3 retries only safe calls.
---
# 1.2 · Status codes — why retry hinges on them

A **4xx** means the server *understood you and refused* — your request is wrong, so sending it again gets the **same** refusal. A **5xx** (or dropped connection) is the server *stumbling* — the same request might work a moment later.

```text
POST {bad json} → 422 → retry → 422 → 422 …   (never recovers — don't retry)
GET  /accounts  → 503 → retry → 200           (server recovered — retry won)
```

So: **retry 5xx + network errors, never 4xx.**
---
# 1.3 · A Session, with a timeout

Each bare `requests.get(...)` opens a **new** TCP connection and forgets your headers. A `Session` keeps one connection alive and carries them across every call. And **`timeout` is not optional** — omit it and a server that never replies blocks your thread *forever*.

```python
s = requests.Session()       # one connection, reused; headers remembered
s.get(url)                   # ⚠️ no timeout → hangs forever if the server stalls
s.get(url, timeout=5)        # ✓ raises after 5s instead of hanging
```

<div class="code-along">▶ Code-along now → notebook Section 1 — a Session with timeout + auth; read a status code</div>
---
# 1.4 · Auth — a token in a header, from the environment

Auth is just a header you set **once** on the session; every later call carries it. The trap is *where* the secret lives — a token in the URL lands in server logs and browser history (leaked forever); a token in source lands in git.

```python
# ❌ token in the URL → logged everywhere it travels
s.get(f"{url}?api_key={TOKEN}")
# ✓ token in a header, value from an env var → never logged, never committed
s.headers["Authorization"] = f"Bearer {os.environ['TOKEN']}"
```
---
<!-- _class: section -->

# Section 2 · Decorators — write your own
## what it is → @log_calls → @retry(times=3)
---
# 2.1 · What a decorator is

A decorator is a function that **takes a function and returns a new one** wrapping it. The `@` is pure sugar — these two are identical:

```python
@log_calls
def withdraw(acct, amt): ...
# …is exactly:
def withdraw(acct, amt): ...
withdraw = log_calls(withdraw)      # the line the @ writes for you
```

That's the whole trick: add behavior (logging, retry) **around** a function without touching its body.
---
# 2.2 · Write `@log_calls`

The wrapper takes `*args, **kwargs` so it forwards **any** call unchanged, logs around it, and returns the real result. `functools.wraps` copies the original's name over — without it, every decorated function would report as `wrapper`.

```python
def log_calls(func):
    @functools.wraps(func)                  # keep func's real __name__
    def wrapper(*args, **kwargs):
        logger.info("call %s", func.__name__)
        return func(*args, **kwargs)
    return wrapper

add = log_calls(add);  add.__name__         # "add", not "wrapper"
```
---
# 2.3 · `@retry(times=3)` — a decorator that takes config

It needs settings, so there's one extra layer: `retry(times=3)` **returns** the decorator. The wrapper loops, but catches **only the exceptions you list** — that tuple *is* the policy.

```python
@retry(times=3, exceptions=(ConnectionError, Timeout))
def fetch(): ...
# ConnectionError on try 1, 2 → retried;  success on try 3 → returned
# a 400 raises HTTPError (not in the tuple) → not retried, raised at once
```

<div class="code-along">▶ Code-along now → notebook Section 2 — write @log_calls; @retry a flaky call</div>
---
<!-- _class: section -->

# Section 3 · The APIClient
## _request funnel → @retry → typed/validated returns
---
# 3.1 · One `_request` funnel

Five CRUD methods each repeating url-join + timeout + error-check = five places to get wrong (and one route quietly missing a timeout). Funnel it: write that **once**, and every public method becomes a one-liner that *can't* forget the timeout.

```python
def _request(self, method, path, **kw):
    resp = self._session.request(method, self.base_url + path, timeout=5, **kw)
    if not resp.ok:
        raise APIError(resp.status_code, resp.text)   # non-2xx → a clean error
    return resp

def delete_account(self, id):  self._request("DELETE", f"/accounts/{id}")   # one line
```
---
# 3.2 · `@retry` on the funnel — resilience for free

Decorate `_request` once and **every** method inherits the retry. Scope it to transient errors only — and notice it's automatically safe: a 4xx raises `APIError`, never `ConnectionError`, so the policy *can't* retry a bad request (§1.2).

```python
@retry(times=3, exceptions=(ConnectionError, Timeout))
def _request(self, ...): ...
# list_accounts(), create_account() … all retry dropped connections;
# none ever retry a 422 — the exception tuple enforces it
```
---
# 3.3 · Typed returns — validate at the boundary

Return the raw dict and a server that drops `balance` blows up *three functions later*, mysteriously. Parse into the **M4 model** right here instead — a bad response fails **now**, with a field-level error, and callers get real `BankAccount` objects (types, autocomplete).

```python
def list_accounts(self) -> list[BankAccount]:
    data = self._request("GET", "/accounts").json()       # list of dicts off the wire
    return [BankAccount.model_validate(r) for r in data]  # validated → fails here if malformed
```

This is what **"validating API responses"** means in practice.

<div class="code-along">▶ Code-along now → notebook Section 3 — build AccountClient: _request, @retry, Pydantic returns</div>
---
<!-- _class: lab -->

# 🧪 Lab 5 — Build the `APIClient`

**80 min** · open `labs/lab-05-api-client/README.md`

You'll build (on `Product`, not `BankAccount`):
- `catalog/decorators.py` — `@retry` and `@log_calls`
- `catalog/client.py` — `APIClient` + `APIError`, one `_request` funnel
- full typed CRUD: `list` / `get` / `create` / `delete` → `list[Product]` / `Product` (validated)

End state: `APIClient().list_products()` returns `list[Product]`.
---
> **Where the *testing* comes:** Day 3 / M8 wraps this client in a pytest suite — mocking `requests` so tests don't need a live server, and parametrizing across status codes. M5 builds & validates; Day 3 tests systematically.
