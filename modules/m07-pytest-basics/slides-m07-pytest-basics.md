---
marp: true
theme: acuity
paginate: true
header: "Acuity · Day 3 · Test It — pytest, Mocking, Coverage & CI"
footer: "Acuity Training · Day 3 of 4"
---

<!-- _class: title -->

# Day 3
## Automation Testing
## **lock down everything you built**

6 hours · 3 modules · 3 labs · same repo
---
# Two days of code. Zero proof it still works.

You have a server, a client, and a bulk importer. Change one line tomorrow — did you break `withdraw`? `search`? the import report? **You don't know.**

Today: a **test suite** — saved checks that re-run in seconds and tell you.

- **M7** — pytest + fixtures, testing the catalog core
- **M8** — mock the client, parametrize across status codes
- **M9** — coverage + CI (green on every push)
---
<!-- _class: title -->

# Module 7
## pytest Fundamentals & Testing the Catalog
**3 sections · ~40 min** — fundamentals → pytest → test the catalog
1 Testing fundamentals · 2 pytest basics · 3 Testing the catalog
---
<!-- _class: section -->

# Section 1 · Testing fundamentals
## A test is a **saved check that re-runs** — so you change code without fear.
## First the shared map: why, the pyramid, the kinds of test.
---
# 1.1 · Why test — the regression net

You test by hand once; a **test** saves that check so it runs **every time**, in seconds. The payoff isn't catching today's bug — it's **changing code tomorrow and knowing instantly if you broke something.**

```text
manual:  run it, eyeball the output, hope     (once)
test:    assert the result, re-run forever     (every change)
```
---
# 1.2 · The test pyramid — where effort goes

```text
        /\    e2e          few   — slow, the whole system
       /  \   integration        — some, real parts wired together
      /____\  unit         many  — fast, one piece, no I/O
```

**Most of your tests are unit tests** — fast, isolated, no server or network. That's where M7 lives.
---
# 1.3 · Unit vs integration vs API — what each pins

| Kind | Tests… | Needs a server? |
|---|---|---|
| **unit** | one piece in isolation (the catalog) | no |
| **integration** | real parts wired together | yes |
| **API** | the client against the API | mocked (M8) or live |

M7 writes **unit** tests for the catalog core; M8 does the API/mocked tests.
---
<!-- _class: section -->

# Section 2 · pytest basics
## A test is just a function with `assert`. pytest finds it and runs it.
## The one new idea: **fixtures** give every test a clean slate.
---
# 2.1 · A test is a function + a plain `assert`

No special API — name a function `test_…`, call your code, and `assert` what you expect. pytest reads a plain `assert` and shows you **both sides** on failure (no `assertEqual` ceremony).

```python
def test_deposit_increases_balance():
    acct = BankAccount(id=1, owner="Ada", balance=100.0)
    acct.deposit(50)
    assert acct.balance == 150.0
```
---
# 2.2 · Discovery + running

`pytest` auto-discovers files named `test_*.py` and functions named `test_*` — no registration. Run it, read the dots (pass) and `F` (fail); a failure prints the exact line and **both values**.

```bash
pytest                                         # run everything
pytest tests/test_models.py::test_deposit...   # run one test
```
---
# 2.3 · Fixtures — a clean slate every test

Tests that share state **contaminate** each other — one test's leftover data fails the next. A `@pytest.fixture` builds **fresh** state; a test gets it by **naming it as a parameter**, and pytest re-runs the fixture for each test.

```python
@pytest.fixture
def account():
    return BankAccount(id=1, owner="Ada", balance=100.0)

def test_deposit(account):     # asks for it by name → a fresh account
    account.deposit(50)
    assert account.balance == 150.0
```

<div class="code-along">▶ Code-along now — write your first test + a fixture, then run <code>pytest</code></div>
---
<!-- _class: section -->

# Section 3 · Testing the catalog
## Pin the behavior **and** the error paths — both are promises your code makes.
## Every test: Arrange → Act → Assert.
---
# 3.1 · Arrange → Act → Assert

Every test has the same three beats: set up the inputs, run the **one** thing under test, assert on what it did. One behavior per test — when it fails, the *name* tells you what broke.

```python
def test_add_then_get_returns_it(catalog):
    acct = BankAccount(id=9, owner="Sam", balance=40.0)   # Arrange
    catalog.add(acct)                                     # Act
    assert catalog.get(9).owner == "Sam"                  # Assert
```
---
# 3.2 · Happy paths, off a fixture

A `catalog` fixture gives each test a clean, seeded catalog; assert on the **behavior** — the count grows, queries return the right rows.

```python
def test_search_finds_by_name(catalog):
    assert {a.id for a in catalog.search_by_name("ada")} == {1}

def test_len_counts(catalog):
    assert len(catalog) == 3
```
---
# 3.3 · Error paths — assert it raises

A rule your code enforces is a promise — so **test that it fires.** `pytest.raises(...)` passes only if the exception is raised: a duplicate id, a missing id, a negative balance.

```python
def test_duplicate_id_raises(catalog):
    with pytest.raises(CatalogError):
        catalog.add(BankAccount(id=1, owner="dup", balance=0.0))
```

<div class="code-along">▶ Code-along now — test the catalog: a fixture, happy paths, and <code>pytest.raises</code></div>
---
<!-- _class: lab -->

# 🧪 Lab 7 — Unit Tests for the Catalog Core

**80 min** · open `labs/lab-07-unit-tests.md`

You'll write (testing your `Product` catalog):
- `tests/conftest.py` — a `catalog` fixture (fresh, seeded `ProductCatalog`)
- `tests/test_models.py` — `Product` validation (the `Field` constraints)
- `tests/test_catalog.py` — add / get / search / filter + `pytest.raises(CatalogError)`

Run `pytest -v` → your first **green suite**.
