---
marp: true
theme: acuity
paginate: true
header: "Acuity · Day 4 · Add AI to the Catalog, then Test the AI"
footer: "Acuity Training · Day 4 of 4"
---

<!-- _class: title -->

# Module 11
## Tools as Python Functions + the Agent Loop
**~40 min · then 80 min lab** — a "tool" is a function the LLM may call; plan → act → observe
---
# 11.1 · The big idea

> In GenAI, a **"tool"** is just a Python function the LLM is allowed to call.

No magic. No framework required. You hand the LLM:
- A list of function **signatures** (as JSON schemas)
- The user's question

The LLM returns: *"Call `search_products` with `{"term": "keyboard"}`."*
Your code: looks it up, calls it, sends the result back, lets the LLM decide what's next.
---
# 11.2 · A tool is the M5 decorator, reimagined

```python
@registry.tool(
    name="search_products",
    description="Find products whose name contains the given substring.",
    parameters={"type": "object",
                "properties": {"term": {"type": "string"}},
                "required": ["term"]})
def search_products(term: str) -> list[dict]:
    return [p.model_dump() for p in self.api.list_products()
            if term.lower() in p.name.lower()]
```

The decorator stamps metadata on the function and registers it — **the Day-1 / Day-2 M5 decorators return**, now describing tools to an LLM.
---
# 11.3 · Tool schema — what the LLM sees

```json
{ "type": "function",
  "function": {
    "name": "search_products",
    "description": "Find products whose name contains the given substring.",
    "parameters": {
      "type": "object",
      "properties": {"term": {"type": "string"}},
      "required": ["term"] } } }
```

The few words of `description=` are the **most important text in your codebase** for an agent — the LLM picks tools by reading them. Write them like API docs.
---
# 11.4 · The agent loop

```text
┌────────────────────────────────────┐
│   user prompt                       │
│   ┌──────────────────────────┐      │
│   │  LLM(messages, tools)    │      │
│   └────────────┬─────────────┘      │
│        tool_calls?                  │
│       /         \                   │
│   yes /           \ no              │
│      ▼             ▼                │
│  run tools     return answer        │
│      │                              │
│  append obs ─── loop (max_steps) ┐  │
└──────────────────────────────────┘  │
```

Plan (LLM) → act (your code runs the tool) → observe (feed the result back) → repeat.
---
# 11.5 · Chaining the tool result back (`tool_call_id`)

**The #1 lab-breakage point.** When the LLM asks for a tool, you append **two kinds** of message before the next call:

```python
messages.append(msg)                       # 1. the assistant msg carrying .tool_calls
for call in msg.tool_calls:                 # 2. one tool msg PER call
    messages.append({"role": "tool",
                     "tool_call_id": call.id,        # must match the call's id
                     "content": json.dumps(result)})
```

Each `tool` message **must** carry the matching `tool_call_id`. Miss it, or skip the assistant message, and the next API call 400s.
---
# 11.6 · The agent loop, in code

```python
def ask(self, user_prompt: str) -> AgentResult:
    messages = [{"role": "system", "content": SYSTEM_PROMPT},
                {"role": "user",   "content": user_prompt}]
    for step in range(1, self.max_steps + 1):
        resp = self.llm.chat.completions.create(
            model=self.model, messages=messages,
            tools=self.registry.openai_schemas())
        msg = resp.choices[0].message
        if not msg.tool_calls:
            return AgentResult(answer=msg.content, steps=step)
        messages.append(msg)
        for call in msg.tool_calls:
            result = self._invoke_tool(call.function.name, call.function.arguments)
            messages.append({"role": "tool", "tool_call_id": call.id,
                             "content": json.dumps(result)})
    raise AgentError("did not converge")
```

About 30 lines. That's the whole "agent".
---
# 11.7 · Always cap `max_steps`

```python
def ask(self, prompt):
    for step in range(1, self.max_steps + 1):   # default 5
        ...
    raise AgentError(f"did not converge in {self.max_steps} steps")
```

Without a cap, a confused model loops forever, burning tokens. With a cap, you **fail loudly**. M12's tests will *assert* this raises — that's how you prove the safety net holds.

<div class="code-along">▶ Code-along now → notebook: module-11 cell 8 — register a tool, run ask() through one plan→act→observe step, watch the tool messages chain</div>
---
# 11.8 · Memory & context, briefly

- It's **more Python around the LLM** — a session-keyed DB, a RAG retriever — **not more LLM magic.**

We're not building memory today; the pattern is identical to everything else: your code holds the state, the LLM just reads and writes strings.
---
<!-- _class: lab -->

# 🧪 Lab 11 — Build the `CatalogAgent`

**80 min** · open `labs/lab-11-catalog-agent.md`

You'll build:
- `ToolSpec` + `ToolRegistry` + `@registry.tool(...)` decorator
- `CatalogAgent.ask()` running plan → act → observe, with `tool_call_id` chaining
- Four tools wrapping the Day-2 `APIClient`; `max_steps` cap + `AgentError`
- A demo: *"what's our most expensive product?"* → tool call → answer
