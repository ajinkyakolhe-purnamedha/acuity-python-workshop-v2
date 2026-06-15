---
marp: true
theme: acuity
paginate: true
header: "Acuity · Day 4 · Add AI to the Catalog, then Test the AI"
footer: "Acuity Training · Day 4 of 4"
---

<!-- _class: title -->

# Day 4
## Add AI to the Catalog,
## **then test the AI**

6 hours · 3 modules · 3 labs · the day Day 3 was secretly setting up
---
# Three days of Python. Today, one new idea: the LLM.

You have a tested, CI-green catalog with a typed client. Today you bolt an **LLM agent** onto it — and lock it under the **same** testing discipline.

- **M10** — the LLM as a *task engine*; structured output + the improvement ladder
- **M11** — tools = functions; the plan→act→observe loop
- **M12** ⭐ — test the AI: shape & behaviour, not prose

The agent's tools **are** the `APIClient` you built Day 2. The LLM is injected like the `Session` was Day 3.

Catch-up: `cp -r ../project/checkpoints/day-4-start/. .`
---
# Today's arc

| Module | ~40 min teach | 80 min lab |
|---|---|---|
| M10 | LLM as task engine + structured output | Lab 10: NL query → `CatalogQuery` |
| M11 | Tools as functions + agent loop | Lab 11: build `CatalogAgent` |
| M12 ⭐ | **Testing AI tools & outputs** | Lab 12: test the agent |

End-of-day: an agentic, **tested** Python system on your laptop — no new framework.
---
<!-- _class: title -->

# Module 10
## The LLM as a Task Engine
**~40 min · then 80 min lab** — aim a text-in/text-out engine at a task, then improve it up a ladder
---
# 10.1 · AI → ML → GenAI → Agentic

```text
AI           any system that "appears intelligent"
ML           systems that learn patterns from data
GenAI        ML that produces novel text / images / code
Agentic AI   GenAI + tools + a loop + a goal
```

The **agent is the loop around the LLM**, not the LLM itself. The LLM is a stateless string-to-string machine; the state — **tools, memory, goals — lives in *your* code.** That's why Day 1–3 Python matters: you write the loop.
---
# 10.2 · The LLM is a task engine

Text in → text out, **aimed at a task.** Every useful call is one of a handful of tasks:

| Task | "Given text, produce…" |
|---|---|
| **classify** | a label (priority = high/low) |
| **extract** | structured fields (a `CatalogQuery`) |
| **summarize** | a shorter text |
| **generate** | new text (a reply draft) |
| **transform** | reshaped text (NL → JSON) |
| **reason** | a decision + which tool to call next |

Each is **spec'able**: define the input, the output shape, the constraints. M11's tools are just "reason → pick a task."
---
# 10.3 · Tokens · context · cost · latency

| | what it is | rule of thumb |
|---|---|---|
| Token | piece of a word | ≈ ¾ of an English word |
| Context | tokens visible at once | 128k for `gpt-4o-mini` |
| Input cost | ₹/$ per M input tokens | ~$0.15 / M in |
| Output cost | ₹/$ per M output tokens | ~$0.60 / M out |
| Latency | time to first token | ~500 ms TTFT + ~50 tok/s |

One agent step ≈ **500–2000 in + 100–300 out** tokens. A multi-step agent multiplies that — budget per call, cap the steps.
---
# 10.4 · Specifying a task = the prompt

The prompt is the spec. Three parts carry 80% of the result:

1. **Role** — who the model is ("assistant for a product catalog")
2. **Constraints** — what it must / must not do ("prefer one accurate tool call")
3. **Output shape** — JSON? prose? a single label?

```python
SYSTEM_PROMPT = (
    "You answer questions about a product catalog using the given tools. "
    "Prefer a single accurate tool call over several speculative ones."
)
```

Skip the "you are a world-class expert" theatre — it buys nothing.
---
# 10.5 · Structured output = the extraction task, rigorously

The "extract" task, done so the answer is **machine-readable, not English you re-parse.** Declare the shape as Pydantic (Day 2 returns), ask for JSON mode:

```python
class CatalogQuery(BaseModel):
    category: str | None = Field(None, description="Restrict to this category.")
    max_price: float | None = Field(None, ge=0)
    in_stock_only: bool = False
```

```python
resp = client.chat.completions.create(model="gpt-4o-mini", messages=[...],
    response_format={"type": "json_object"})   # JSON mode
```

`Field(description=...)` is the spec the model reads. **Make the LLM speak your schema.**
---
# 10.6 · Always validate the output

The LLM *promised* JSON in your shape — don't take its word. Parse through Pydantic, exactly like a request body Day 2:

```python
raw = resp.choices[0].message.content
query = CatalogQuery.model_validate_json(raw)   # raises on bad shape
```

Same **boundary discipline** as Day 2: the LLM is just another **untrusted source**. Validate at the edge; the rest of your code gets a clean, typed object.

<div class="code-along">▶ Code-along now → notebook: module-10 cells 2→6 — start at cell 2 (classify ticket priority), then extract a TicketQuery in JSON mode + validate it</div>
---
# 10.7 · The improvement ladder

Output not good enough? Climb — **only as far as the task needs:**

| Rung | Fix it by… | Reach for it when… |
|---|---|---|
| **Prompt** | clearer role / constraints / examples-in-prompt | first thing, always |
| **Few-shot** | 2–5 examples in the prompt | format keeps drifting |
| **RAG** | retrieve facts, inject as context | model lacks *your* knowledge |
| **Fine-tune** | retrain weights on labeled data | one narrow task, high volume |

Most tasks never leave rung 1. Don't fine-tune what a better prompt fixes.
---
# 10.8 · Fine-tuning — what & when

Adjust the model's **weights** on labeled examples → **better / cheaper / more consistent** at **one narrow task**.

| Worth it | Not worth it |
|---|---|
| high-volume, repetitive task | low volume (prompt is fine) |
| fixed, narrow output format | task still changing |
| cut latency / cost at scale | injecting **knowledge** → use **RAG** |

It teaches a **skill / format**, not facts. A task that's still moving is a moving target — don't tune it yet.
---
# 10.9 · Fine-tuning workflow (shown, not run)

```python
# 1. data: JSONL of examples — NL query → CatalogQuery, the same pairs Lab 10 produces
# {"messages": [{"role":"user","content":"electronics under 5000"},
#               {"role":"assistant","content":"{\"category\":\"Electronics\",...}"}]}

job = client.fine_tuning.jobs.create(
    training_file=file_id, model="gpt-4o-mini")   # 2. train
```

3. **Eval the tuned model vs the base model on a held-out set** — keep it only if it wins.
4. Deploy by **swapping the model id string** — one line.

Data lives **outside** the code (Day 2 / M6 CSV). And that held-out eval **is exactly the golden-eval you build in M12.**
---
# 10.10 · Responsible AI — the minimum

- **PII** — don't send personal data to a third-party LLM without consent + a DPA
- **Hallucination** — the model can invent numbers; **verify with a tool before acting**
- **Cost / runaway** — cap `max_steps` on every agent (M11), so a confused loop fails loudly

Not a course on responsible AI — but your boss *will* ask these three.
---
<!-- _class: lab -->

# 🧪 Lab 10 — NL Query → Catalog Filter

**80 min** · open `labs/lab-10-nl-query-filter/README.md`

You'll build (on your `Product` catalog):
- `CatalogQuery` — Pydantic schema with `Field(description=...)`
- `parse_nl_query(prompt)` — one LLM call, JSON mode, Pydantic validation
- `apply_query(query, api)` — pure-Python filter over the `APIClient`

End state: typing **"electronics under 5000 in stock"** returns the right rows.
**Stretch:** generate a fine-tuning JSONL from the catalog + a held-out eval harness.
