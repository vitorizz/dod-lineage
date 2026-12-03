# Integrations

Each integration wraps a framework object you already have and records its reads and writes through one `Capture`. They are optional extras: the core library has no dependencies. One `agent_task_scope` links retrievals and writes across every instrumented store. The [README](https://github.com/vitorizz/dod-lineage/blob/main/README.md) has the overview and a runnable quickstart.

## CrewAI

```python
from crewai.memory.unified_memory import Memory
from dod.integrations import crewai

memory = crewai.instrument(Memory(...), cap)
```

`recall` results join the scope's context; `remember` and `remember_many` are recorded as writes, `update` and consolidation as compactions; `forget` and resets record tombstones. Quarantined records drop out of `recall`. `crewai.DeleteAdapter(memory)` and `crewai.ReconcileAdapter(memory)` plug into `excise` and `reconcile`.

Inside a crew, call `dod.integrations.crewai.install_task_scopes()` once instead of entering scopes by hand: every task then runs in `agent_task_scope(agent.id, task.id)`.

## LangGraph Store

```python
from langgraph.store.memory import InMemoryStore
from dod.integrations import langgraph

store = langgraph.instrument(InMemoryStore(), cap)
```

`get` and `search` results join the scope's context, `put` and `delete` are recorded (async variants too), and quarantined items drop out of reads. It works on stores that keep `BaseStore`'s default routing.

## LangGraph agents

`langgraph.instrument` captures a LangGraph `Store`. `langgraph_graph.instrument_graph` also captures the graph itself:

```python
from dod.integrations import langgraph, langgraph_graph

store = langgraph.instrument(InMemoryStore(), cap)
app = langgraph_graph.instrument_graph(builder.compile(checkpointer=saver, store=store), cap)
app.invoke({"messages": [user_msg]}, {"configurable": {"thread_id": "ana"}})
```

Every run is scoped to `(graph name, thread_id)`, so no `agent_task_scope` is needed around it. Each state channel of a thread is an item (`langgraph_state`): the run's input is recorded with source `user`, each node's update as a write, and the thread's saved state is context for the run. A memory a node writes to the store then traces back to the user message it came from.

## Postgres

LangGraph's `PostgresStore` (with pgvector semantic search) keeps `BaseStore`'s routing, so the LangGraph integration captures it unchanged:

```python
from langgraph.store.postgres import PostgresStore

with PostgresStore.from_conn_string(uri, index={"dims": 1536, "embed": embed}) as pg:
    pg.setup()
    memory = langgraph.instrument(pg, cap, store_name="postgres")
```

Vector search results become parents like any other read, quarantined rows drop out of `get` and `search`, `excise(mode="delete")` deletes rows through the store, and `reconcile` reports rows written with raw SQL.

## Anthropic memory tool

```python
from anthropic.tools.memory import BetaLocalFilesystemMemoryTool
from dod.integrations import anthropic_memory

tool = anthropic_memory.instrument(BetaLocalFilesystemMemoryTool(base_path="mem"), cap)
```

Every command Claude sends through the tool is captured: a viewed file is an `in_prompt` parent of the writes that follow, and the record ID is the memory path. Quarantined files can't be viewed. `hash_files=True` records each written file's hash so `reconcile` can report edits made outside capture.

## MCP

Agents increasingly write through MCP tools (tickets, CRM records, documents) rather than a memory store. `dod.integrations.mcp` captures those calls, either by instrumenting a `ClientSession` your harness owns or by running a gateway in front of your MCP servers, so any MCP client is captured without changes:

```python
from dod.integrations import mcp

# In your harness:
def ticket_id(tool, args, result):
    """The ID of the record a write tool created or changed, or None."""
    return json.loads(result.content[0].text).get("id")  # however your server returns it

mcp.instrument(session, cap, "crm", record_id=ticket_id)

# Or as a proxy: clients connect to the gateway; tools appear as crm__<tool>.
gateway = mcp.Gateway(cap, {"crm": crm_session, "docs": docs_session})
await gateway.run_stdio()
```

Each server is a store (`mcp:<server>`). Tools annotated `readOnlyHint` are reads: their result is recorded as an item (source `tool`) and enters the context `in_prompt`, so what the model writes from it traces back to the call. Every other tool is a write, recorded before the call and bound after it succeeds (to the ID `record_id` returns, or the call's own). Resource reads are context items keyed by URI; quarantined resources read as "not found". Through the gateway, each client connection is one unit of work, unless a request names its own with `_meta` keys `dod/agent_id` and `dod/task_id`.

## Pydantic AI

Pydantic AI agents remember through tools and through the message history passed back into each run. Wrap the agent's toolset:

```python
from pydantic_ai import Agent
from dod.integrations.pydantic_ai import CaptureToolset

tools = CaptureToolset(my_toolset, cap, read_only=["lookup_customer"],
                       passthrough=["remember"],  # writes to an instrumented store
                       record_id=lambda tool, args, result: result.get("id"))
agent = Agent(model, toolsets=[tools])
```

Each run is a unit of work. Read tools' results are recorded as items, and every read result still in the message history, including from earlier runs, is a parent (`in_prompt`) of the run's writes. Other tools are writes, recorded before the call and bound after it. `passthrough` tools are only scoped, so stores they use through another dod integration link to the run's context.

## OpenAI Agents SDK

```python
from dod.integrations.openai_agents import instrument_tools

agent = Agent(name="support", tools=instrument_tools([lookup, save_note], cap,
                                                     read_only=["lookup"]))
```

`instrument_tools` wraps `FunctionTool`s in place, with the same read/write/passthrough rules as the Pydantic AI integration: read results become `call:<call_id>` items in the prompt, write tools are recorded before the call and bound after it (`record_id=`, `deleted=` callbacks). Outside `agent_task_scope`, each run is its own unit of work. Read results carried in a later run's input (`result.to_input_list()`, sessions) are parents there too. Create tools with `failure_error_function=None` so a failed write raises instead of returning an error message the wrapper can't tell from success.

## LangChain vector stores

Any LangChain `VectorStore` (Chroma, PGVector, Pinecone, FAISS, `InMemoryVectorStore`, ...) is captured by wrapping the instance:

```python
from dod.integrations import langchain as lc

vs = lc.instrument(Chroma(...), cap, store="kb")
retriever = vs.as_retriever()           # searches through it are tracked too
```

Searches, `get_by_ids` and retrievers add the returned documents (by `Document.id`) to the scope's context; `add_documents`/`add_texts` record writes bound to the returned IDs; `delete(ids)` records tombstones. Quarantined documents drop out of results. `lc.DeleteAdapter(vs)` and `lc.ReconcileAdapter(vs, list_ids=...)` plug into `excise` and `reconcile`.

## Mem0

```python
from dod.integrations import mem0 as m0

memory = m0.instrument(Memory.from_config(cfg), cap)
memory.add("I'm allergic to peanuts", user_id="u1")
```

When Mem0 extracts memories in `add`, it first searches the existing ones and puts the matches in its extraction prompt. Those matches are recorded as `in_prompt` parents of every memory the call adds, so lineage between Mem0 memories is captured even when the agent never searches explicitly. `search`, `get` and `get_all` results join the scope's context; `update` is a compaction; `delete`/`delete_all` record tombstones. `m0.DeleteAdapter` and `m0.ReconcileAdapter` plug into `excise` and `reconcile`. `AsyncMemory` works the same way (excising from it with `DeleteAdapter` needs `dod.excise` off the event loop: `asyncio.to_thread`). Set `MEM0_TELEMETRY=False` if you don't want Mem0's own telemetry.

## TypeScript

Node agents capture with [`@dod-lineage/capture`](https://github.com/vitorizz/dod-lineage/blob/main/ts/README.md). It writes the same ledger file format, so trace, blast radius, excise and ship work on what TypeScript agents record. (Audit chains are written from Python only: the TypeScript package refuses an audited ledger.) It also includes a tool wrapper for the Vercel AI SDK and similar tool-calling setups.

## Supported versions and surface

Integrations are tested against exact versions, pinned in each extra.

- **CrewAI 1.15.22** `Memory`: `recall`, `remember`, `remember_many`, `update`, `forget`, `reset`, `reset_all`, and consolidation on save. Rewrites are recorded as compactions; every deleted record gets an append-only tombstone, so `trace` and `blast_radius` report what was deleted and why.
- **LangGraph Store** (langgraph 1.2.14, langgraph-checkpoint 4.2.0): `get`, `search`, `put`, `delete`, and async variants, on stores that keep `BaseStore`'s default routing (such as `InMemoryStore`, and `PostgresStore` with pgvector from langgraph-checkpoint-postgres 3.1.2).
- **LangGraph graphs** (langgraph 1.2.14): `invoke`/`ainvoke`/`stream`/`astream` scoped per thread; input, node updates and loaded thread state as `langgraph_state` items.
- **Anthropic memory tool** (anthropic 1.12.1, `memory_20250818`): `view`, `create`, `str_replace`, `insert`, `delete`, `rename`, and `clear_all_memory`, on `BetaAbstractMemoryTool`/`BetaAsyncAbstractMemoryTool` subclasses that keep the default `call` (such as `BetaLocalFilesystemMemoryTool`). A viewed file is an `in_prompt` parent; the record ID is the memory path.
- **MCP** (mcp 1.28.1): `ClientSession` `call_tool`, `read_resource` and `list_tools`, and a proxying `Gateway` server.
- **Pydantic AI** (pydantic-ai-slim 2.66.0): any toolset, through `CaptureToolset`, with message history as context across runs.
- `trace`, `blast_radius`, quarantine/release, `excise` (quarantine or delete) and `regenerate` (callback rewrite), across every store through one ledger.
- `reconcile`: finds writes, edits and deletions made outside capture, in every store with a reconcile adapter (CrewAI, LangGraph Store, LangChain vector stores, Mem0, memory tool).
- **Prompt confirmation**: `dod.prompt.confirm`, and wrappers for Anthropic (`messages.create`/`stream`, sync and async) and OpenAI-compatible clients (`chat.completions.create`, `responses.create`); `in_prompt_only` walks for `blast_radius` and `excise`.
- OpenTelemetry export of every write, bind and deletion as `dod.*` span events (opentelemetry-api 1.45.1).
- **LangChain vector stores** (langchain-core 1.7.5): any `VectorStore` (Chroma, PGVector, Pinecone, FAISS, ...): searches, `get_by_ids`, retrievers, `add_*`, `delete`.
- **Mem0** (mem0ai 2.0.5): `Memory` and `AsyncMemory`, with Mem0's own retrieval inside `add` recorded as the new memories' parents.
- **OpenAI Agents SDK** (openai-agents 0.20.0): function tools, scoped per run, with earlier runs' tool results as context.
- **TypeScript** (`ts/`, Node >= 22.13): capture, scopes and a tool wrapper (Vercel AI SDK style), writing the same ledger file.
- **Versions**: `trace` and, with `precise=True`, `blast_radius`/`excise` resolve rewritten items per version.
- **Across hosts**: `dod ship` copies each node's ledger to Postgres. `PgLineage` and `dod pg` trace, blast-radius and excise across every node. Quarantines fan out to all nodes.
- **Audit**: an opt-in hash-chained ledger (`audit=True`), `dod verify`, and per-excision evidence reports (`dod report`).
- **CLI**: `dod trace`, `blast-radius`, `excise`, `release`, `quarantined`, `stats`, `doctor`, `verify`, `report`, `ship`, `pg`.
