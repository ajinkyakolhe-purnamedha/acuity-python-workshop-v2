---
marp: true
theme: acuity
paginate: true
header: "Acuity · Day 2 · Automate It — Validation & a Typed Client"
footer: "Acuity Training · Day 2 of 4"
---

<!-- _class: title -->

# Day 2
## JSON & API Automation
## **against your Day-1 API**

6 hours · 3 modules · 3 labs · same repo as yesterday
---
# Where we left off

Day 1 ended with a **FastAPI server** serving an `@dataclass` catalog. But a dataclass trusts you — `price=-50` sails through silently.

Today:
- **M4** — validate every payload with **Pydantic** (clean 422s)
- **M5** — drive the server from Python with an **APIClient**
- **M6** — bulk-import a CSV → API, with a report

Same project, typed end to end.
---
<!-- _class: title -->

# Module 4
## JSON & Pydantic
**4 sections · ~40 min** — each builds on the last; we code each one live
1 dataclass → Pydantic · 2 Validation rules · 3 validate / dump · 4 Pydantic in FastAPI
---
<!-- _class: section -->

# Section 1 · From @dataclass to Pydantic
## the problem → BaseModel → validated on construction
---
# 1.1 · The problem — a dataclass trusts you

Yesterday's `@dataclass` stores whatever you pass — including nonsense. Nothing checks it.

```python
BankAccount(id=1, owner="", balance=-50)   # accepted silently: empty owner, negative balance
```
---
# 1.2 · Pydantic — same fields, one base class

Subclass `BaseModel` and list the **same typed fields**. That's the only structural change.

```python
from pydantic import BaseModel
class BankAccount(BaseModel):
    id: int
    owner: str
    balance: float
```
---
# 1.3 · Validated on construction

A `BaseModel` checks types **when you build it** — good data becomes an object; bad data raises `ValidationError` immediately, at the boundary.

```python
BankAccount(id=1, owner="Ada", balance=1500.0)    # ok
BankAccount(id="x", owner="Ada", balance=1500.0)  # ValidationError: id is not an int
```

<div class="code-along">▶ Code-along now → notebook Section 1 — dataclass vs BaseModel; watch bad data raise</div>
---
<!-- _class: section -->

# Section 2 · Validation rules
## Field constraints → reading a ValidationError
---
# 2.1 · `Field` — rules beyond the type

A type says "a float"; `Field` says "a float **≥ 0**". Constraints live on the field and run on construction.

```python
from pydantic import Field
class BankAccount(BaseModel):
    owner: str = Field(min_length=1)
    balance: float = Field(ge=0)        # ge = "greater than or equal to"
```
---
# 2.2 · Reading a ValidationError

The error is **structured** — for every bad field it tells you *where*, *what*, and *why*.

```python
try:
    BankAccount(id=1, owner="", balance=-5)
except ValidationError as e:
    e.errors()   # [{'loc': ('owner',), 'msg': '...', 'type': 'string_too_short'}, ...]
```

<div class="code-along">▶ Code-along now → notebook Section 2 — add Field constraints; read e.errors()</div>
---
<!-- _class: section -->

# Section 3 · model_validate / model_dump
## dict → model → dict, with coercion
---
# 3.1 · `model_validate` — a dict becomes a model

An HTTP body or a file row arrives as a plain `dict`. `model_validate` turns it into a validated object (or raises).

```python
BankAccount.model_validate({"id": 2, "owner": "Lin", "balance": 800.0})   # dict → model
```
---
# 3.2 · `model_dump` — a model becomes a dict

The other direction — back to a plain dict, ready for JSON / the wire.

```python
acct.model_dump()   # {'id': 2, 'owner': 'Lin', 'balance': 800.0}
```

These two are on **every line** of Modules 5–6.
---
# 3.3 · Coercion — strings just work

Pydantic is lax by default: `"800.0"` → `float`, `"true"` → `bool`, `"2"` → `int`. This is **why a CSV of strings can feed the API with no manual parsing** — the Module 6 through-line.

```python
BankAccount.model_validate({"id": "2", "owner": "Lin", "balance": "800.0"})  # strings coerced ✓
```

<div class="code-along">▶ Code-along now → notebook Section 3 — validate a dict, dump it back, coerce a string row</div>
---
<!-- _class: section -->

# Section 4 · Pydantic in FastAPI
## typed body → 422 → response_model → docs
---
# 4.1 · A typed body validates itself

Type the route parameter as your model. FastAPI validates the incoming JSON — bad data returns an automatic **422** with field errors, *before* your code runs.

```python
@app.post("/accounts")
def create(account: BankAccount):   # FastAPI validates the body into a BankAccount
    ...
```
---
# 4.2 · `response_model` — typed output

Declare what a route returns; FastAPI serialises the model to JSON and documents the shape.

```python
@app.get("/accounts/{id}", response_model=BankAccount)
def get_account(id: int):
    ...
```
---
# 4.3 · /docs, from the schema

The model **is** the schema. FastAPI's `/docs` now shows every field, type, and constraint — and lets you try the API in the browser. No extra work.

<div class="code-along">▶ Code-along now → notebook Section 4 — a Pydantic-typed route; a bad body returns 422</div>
---
<!-- _class: lab -->

# 🧪 Lab 4 — Pydantic Models for the Catalog

**80 min** · open `labs/lab-04-pydantic-models/README.md`

You'll do (on `Product`, not `BankAccount`):
- migrate `Product` from `@dataclass` → Pydantic `BaseModel` (with `Field` constraints)
- wire `response_model=Product` into the Day-1 server routes
- a bad POST → **422** with structured field errors
