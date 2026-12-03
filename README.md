# dod

**Lineage for agent memory: trace a bad output to the memory that caused it, and remove only what it contaminated.**

Agents with long-lived memory pick up false beliefs: a wrong fact from a user, a stale tool result, a poisoned document. Each time one is retrieved into context, the agent can write new memories derived from it, and those spread to further writes, sometimes in other stores. When a bad output finally surfaces, nothing records which memory caused it or what else it contaminated, so today the only reliable fix is wiping memory and losing everything the agent learned. `dod` records the one edge that can't be reconstructed after the fact, so you can find and remove only what's contaminated.

## How it works

At every write, `dod` records which retrieved items were in the model's context at that moment. Each write gets a row in an append-only SQLite ledger: write ID, content hash, timestamp, store, agent and session IDs, source (`user`, `tool`, `document`, `agent_inference`), and its parents, the `(store, record_id)` items that were in context, each tagged `in_prompt` or `retrieved_in_scope`.

Everything else is a query over that graph:

- `trace(ledger, store, record_id)` walks backward from a bad output to the writes it came from.
- `blast_radius(ledger, store, record_id)` walks forward to everything derived from an item, across stores.
- `ledger.quarantine(items)` marks items as contaminated (reversible with `ledger.release`); instrumented stores stop returning them, so they can't become parents of new writes.
- `excise(ledger, store, record_id)` quarantines (default) or, with `mode="delete"`, deletes an item and its whole blast radius across stores, leaving everything else untouched. `dry_run=True` shows the plan first.
- `regenerate(ledger, store, record_id, rewrite)` excises the same way, then calls your `rewrite(task)` for each derived item, oldest first, so it can be rebuilt from its clean inputs ([guide](https://github.com/vitorizz/dod-lineage/blob/main/docs/guide.md#regenerate)).

```mermaid
flowchart LR
    subgraph CrewAI memory
        A["A: false fact<br/>(source: user)"]
        C["C: derived memory"]
    end
    subgraph LangGraph store
        B["B: derived item"]
    end
    A -- "recalled in step 1,<br/>in context at write" --> B
    B -- "read in step 2,<br/>in context at write" --> C
```

`trace(C)` reaches `A` through `B`; `blast_radius(A)` returns `B` and `C`. One `agent_task_scope` links retrievals and writes across every instrumented store, so the edge from a CrewAI recall to a LangGraph put is recorded like any other.

## Install

Not on PyPI yet (it will publish as `dod-lineage`; the import name is `dod`). From a clone:

```bash
git clone https://github.com/vitorizz/dod-lineage && cd dod-lineage
pip install -e ".[crewai,langgraph]"   # the two integrations the quickstart uses
```

The core library has no dependencies and runs on Python 3.9+; integrations are optional extras (table below). The frameworks themselves need Python 3.10+ (Pydantic AI 3.11+).

## Quickstart

One `Capture` instruments a CrewAI `Memory` and a LangGraph `InMemoryStore`. A false fact is saved, two scoped steps derive new items from it across both stores, then the last one is traced back and everything derived from the false fact is quarantined. `toy_embed` is a stand-in embedder so the example runs offline; pass any embedding callable or crewai embedder config. The block is the body of `main(workdir)` in [`examples/quickstart.py`](https://github.com/vitorizz/dod-lineage/blob/main/examples/quickstart.py): run that file as is; pasted on its own, the block also needs `import os`, a `workdir` directory and that file's `toy_embed`.

```python
from crewai.memory.unified_memory import Memory
from langgraph.store.memory import InMemoryStore

from dod.capture import Capture
from dod.integrations import crewai, langgraph
from dod.ledger import Ledger
from dod.query import blast_radius, trace
from dod.scope import agent_task_scope

ledger = Ledger(os.path.join(workdir, "ledger.db"))
cap = Capture(ledger)
memory = crewai.instrument(
    Memory(storage=os.path.join(workdir, "crewai"), embedder=toy_embed), cap
)
store = langgraph.instrument(InMemoryStore(), cap)
ns = ("users", "ana")

def remember(text, source=None):
    return memory.remember(text, scope="/", categories=[], importance=0.5,
                           source=source)

# A false fact gets saved.
with agent_task_scope("assistant", "onboarding"):
    root = remember("Ana is allergic to peanuts", source="user")

# Step 1: recall from CrewAI, write to LangGraph.
with agent_task_scope("assistant", "meal-plan"):
    memory.recall("what is Ana allergic to", depth="shallow")
    store.put(ns, "meal-plan", {"text": "no peanut dishes this week"})

# Step 2: read from LangGraph, write to CrewAI.
with agent_task_scope("assistant", "groceries"):
    store.get(ns, "meal-plan")
    bad = remember("Removed peanut butter from the grocery list")

# The bad output traces back to the false fact, across both stores.
t = trace(ledger, "crewai", bad.id)
print("trace roots:", [(w.store, w.write_id) for w in t.roots])
print("path:", [(e.parent_store, e.parent_record_id) for e in t.edges])

# Everything derived from the false fact.
b = blast_radius(ledger, "crewai", root.id)
print("blast radius:", b.store_counts)
affected = sorted({item for items in b.bindings.values() for item in items})

# Quarantine (reversible): instrumented CrewAI recall stops returning them.
ledger.quarantine(affected, reason="false allergy", actor="oncall")
with agent_task_scope("assistant", "after"):
    after = memory.recall("what is Ana allergic to", depth="shallow")
print("recall after quarantine:", [m.record.content for m in after])
```

Run it with `python examples/quickstart.py`. `tests/test_quickstart.py` runs the same file and checks this block still matches it.

## Integrations

| Framework or store | Extra | Tested with |
| --- | --- | --- |
| [CrewAI memory](https://github.com/vitorizz/dod-lineage/blob/main/docs/integrations.md#crewai) | `crewai` | crewai 1.15.22 |
| [LangGraph Store](https://github.com/vitorizz/dod-lineage/blob/main/docs/integrations.md#langgraph-store) and [graphs](https://github.com/vitorizz/dod-lineage/blob/main/docs/integrations.md#langgraph-agents) | `langgraph` | langgraph 1.2.14 |
| [Postgres + pgvector](https://github.com/vitorizz/dod-lineage/blob/main/docs/integrations.md#postgres) (LangGraph `PostgresStore`) | `postgres` (also needed for `dod ship` / `dod pg`) | langgraph-checkpoint-postgres 3.1.2 |
| [Anthropic memory tool](https://github.com/vitorizz/dod-lineage/blob/main/docs/integrations.md#anthropic-memory-tool) | `anthropic` | anthropic 1.12.1 |
| [MCP](https://github.com/vitorizz/dod-lineage/blob/main/docs/integrations.md#mcp) client sessions and gateway | `mcp` | mcp 1.28.1 |
| [Pydantic AI](https://github.com/vitorizz/dod-lineage/blob/main/docs/integrations.md#pydantic-ai) | `pydantic_ai` | pydantic-ai-slim 2.66.0 |
| [OpenAI Agents SDK](https://github.com/vitorizz/dod-lineage/blob/main/docs/integrations.md#openai-agents-sdk) | `openai_agents` | openai-agents 0.20.0 |
| [LangChain vector stores](https://github.com/vitorizz/dod-lineage/blob/main/docs/integrations.md#langchain-vector-stores) | `langchain` | langchain-core 1.7.5 |
| [Mem0](https://github.com/vitorizz/dod-lineage/blob/main/docs/integrations.md#mem0) | `mem0` | mem0ai 2.0.5 |
| [OpenTelemetry export](https://github.com/vitorizz/dod-lineage/blob/main/docs/guide.md#opentelemetry) | `otel` | opentelemetry-api 1.45.1 |
| [TypeScript / Node](https://github.com/vitorizz/dod-lineage/blob/main/ts/README.md) | npm `@dod-lineage/capture` | Node >= 22.13 |

Install any of them with `pip install -e ".[mcp]"` (or several: `".[crewai,langgraph]"`). Each one, with code, is in [docs/integrations.md](https://github.com/vitorizz/dod-lineage/blob/main/docs/integrations.md).

## What else it does

Each of these is a section of [docs/guide.md](https://github.com/vitorizz/dod-lineage/blob/main/docs/guide.md):

- [Command line](https://github.com/vitorizz/dod-lineage/blob/main/docs/guide.md#command-line): `dod trace`, `blast-radius`, `excise`, `release`, `quarantined`, `stats`, `doctor`, `verify`, `report`, `ship`, `pg`.
- [Confirming what reached the prompt](https://github.com/vitorizz/dod-lineage/blob/main/docs/guide.md#confirming-what-reached-the-prompt): tag parents `in_prompt` and follow only those edges for a precise blast radius.
- [Versions](https://github.com/vitorizz/dod-lineage/blob/main/docs/guide.md#versions): rewritten items are resolved per version.
- [Reconcile](https://github.com/vitorizz/dod-lineage/blob/main/docs/guide.md#reconcile): find writes, edits and deletions made outside capture.
- [Regenerate](https://github.com/vitorizz/dod-lineage/blob/main/docs/guide.md#regenerate): rebuild what was derived from a bad item from its clean inputs, instead of losing it.
- [Admin](https://github.com/vitorizz/dod-lineage/blob/main/docs/guide.md#admin-fixing-from-a-statement-or-commands): go from a statement ("the refund window is 30 days, not 90") to a confirmed fix, in code or as `@commands` for a chat or Slack bot.
- [Audit](https://github.com/vitorizz/dod-lineage/blob/main/docs/guide.md#audit): an opt-in hash-chained ledger and per-excision evidence reports.
- [Across hosts](https://github.com/vitorizz/dod-lineage/blob/main/docs/guide.md#across-hosts-postgres): ship each node's ledger to Postgres and trace, blast-radius and excise across all of them.

## Guarantees

- **Content-free ledger.** The ledger stores IDs, content hashes, edges, and metadata only. Memory content stays in your stores. (`reason` and `actor` on quarantine are stored as you pass them; keep content out of them.)
- **Append-only.** Writes, parents, bindings, deletions (tombstones), and quarantine actions are only ever inserted; schema triggers reject updates, deletes, and `INSERT OR REPLACE`. Quarantine and release are new rows, so every action stays auditable.
- **Tamper-evident (opt-in).** With `Ledger(path, audit=True)`, every transaction also appends a hash-chained audit entry over the rows it added (about 0.04 ms per append). `dod.audit.verify(ledger)` recomputes the chain and reports edited or deleted rows, broken links, and rows inserted outside the library. Anchor `dod.audit.head(ledger)` somewhere outside the file (your logs, an audit export) and `verify(ledger, expected_head=...)` also proves nothing was cut off the end.
- **No network calls home.** The library makes no telemetry or network calls. (Framework packages may have their own telemetry; the example turns off crewai's.)
- **p99 < 1 ms capture overhead per write**, asserted by benchmarks in the test suite (`pytest -q tests/test_*_perf.py -s`). The bars are set for the CI machine; on a slower one, `DOD_PERF_SCALE=2` doubles them.

What it does **not** do:

- **No automated detection of bad memories.** You identify the bad output; `dod` traces it to its origin and shows what it reached.
- Quarantine is enforced by the instrumented stores (CrewAI recall, LangGraph `get`/`search`, LangChain and Mem0 searches, memory tool `view`, MCP resources); reads that bypass them see quarantined items. A tool result that is already in a conversation can't be withdrawn: after quarantining one, continue in a new run.
- Writes that bypass an instrumented store (direct database inserts, uninstrumented tools) are not captured; `reconcile` finds them afterwards.

## Demo

**The support-agent demo** (`demo/`, see [demo/README.md](https://github.com/vitorizz/dod-lineage/blob/main/demo/README.md)) is the full version: a LangGraph agent whose memory spans Postgres + pgvector, an MCP CRM server, memory-tool files and its own conversation state, with a web console to trace a wrong reply to a mistaken policy update from staff, see its blast radius across all four stores, and excise or regenerate only that. It runs with a scripted model, Ollama/any OpenAI-compatible server, or Claude:

```bash
pip install -e ".[langgraph,anthropic,mcp,postgres]"
python -m demo.support_agent.app   # then open http://localhost:8000
```

The original, terminal-only demo:

A support agent keeps memory in CrewAI and a LangGraph store, with 12 correct items. One customer message gets saved as a "policy update" (refunds within 90 days; the real policy is 30), and scripted steps derive four items from it across both stores. The last one is a wrong reply to a customer. The demo traces that reply back to its roots, shows the blast radius per store, quarantines only that subgraph, and re-runs the reply. Then it compares the result with wiping everything.

```bash
pip install -e ".[crewai,langgraph]"
python examples/false_memory_demo.py
```

It runs in seconds, offline, with no LLM calls (the agents are fixed rules), and prints the same output every time. It ends with:

```
== 6. Wipe everything vs. excise ==================================
Wipe both stores:        loses all 17 items, including 12 correct ones.
Roll back to the root:   loses 3 correct items learned after it.
Excise its subgraph:     removes 5, keeps all 12 correct items.

Summary: excised 5 items, preserved 12, stores touched: crewai, langgraph.
```

`tests/test_demo.py` runs the demo and checks these numbers.

## License

Apache-2.0. See [LICENSE](https://github.com/vitorizz/dod-lineage/blob/main/LICENSE).

## Contributing

See [CONTRIBUTING.md](https://github.com/vitorizz/dod-lineage/blob/main/CONTRIBUTING.md). To report a vulnerability, see [SECURITY.md](https://github.com/vitorizz/dod-lineage/blob/main/SECURITY.md).
