# Guide

What you can do with a ledger once capture is on. The [README](https://github.com/vitorizz/dod-lineage/blob/main/README.md) covers the idea and the quickstart; [integrations.md](https://github.com/vitorizz/dod-lineage/blob/main/docs/integrations.md) covers each framework.

## Command line

Installing the package adds a `dod` command (or `python -m dod`) for the ledger:

```bash
export DOD_LEDGER=ledger.db
dod trace mcp:crm R5                    # where did this reply come from?
dod blast-radius langgraph_state '["ben", "", "messages"]' --in-prompt-only
dod excise notes /memories/policies/refunds.md --dry-run
dod excise notes /memories/policies/refunds.md   # quarantine (reversible)
dod release notes /memories/policies/refunds.md  # this item only; release each one `dod quarantined` lists
dod quarantined
dod stats
dod verify                              # audited ledgers only: exit 1 if tampered (or never audited)
dod doctor                              # health: schema, WAL, index lag, unbound writes, audit
dod ship --dsn postgresql://... --node host-a   # copy to Postgres (see "Across hosts")
dod report notes /memories/policies/refunds.md > excision.md
```

Every command takes `--json`. On a ledger with an audit chain, the CLI's own writes extend it. The CLI only quarantines; deleting through stores needs their adapters, so use `dod.excise(mode="delete", stores=...)` in code.

## Confirming what reached the prompt

Integrations see what the agent retrieved, not what it put in the prompt, so retrievals are tagged `retrieved_in_scope`. Confirm the prompt and the items it actually contains become `in_prompt` for the writes that follow:

```python
from dod.integrations.llm import instrument_anthropic, instrument_openai

client = instrument_anthropic(anthropic.Anthropic())   # or instrument_openai(OpenAI(...))
# every messages.create / chat.completions.create now confirms its own prompt

from dod import prompt
prompt.confirm(rendered_prompt)                        # any other client: call it yourself
```

Matching is by text (the start of each retrieved string must appear in the prompt), held in memory only while the scope lives; the ledger stays content-free. Unconfirmed items stay parents. To follow only what went through a prompt, pass `in_prompt_only=True` to `blast_radius` or `excise`: the precise blast radius, against the default that over-includes so nothing is missed.

## Versions

An item can be rewritten: a profile updated, a file edited. `trace` only follows a parent to versions written before the child. `blast_radius(..., precise=True)` (and `excise(..., precise=True)`, `dod blast-radius --precise`) does the same going forward: it leaves out writes that read an item only before its contaminated version was written. The default stays item-level, so it can over-include but never misses a version.

## Reconcile

Capture only sees writes that go through an instrumented call. `reconcile` checks that nothing else changed your stores. It reads each store, compares it with the ledger, and reports every item they disagree on:

```python
from dod.integrations import anthropic_memory, crewai, langgraph
from dod.reconcile import reconcile

report = reconcile(ledger, {
    "crewai": crewai.ReconcileAdapter(memory),
    "langgraph": langgraph.ReconcileAdapter(store),
    "anthropic_memory": anthropic_memory.ReconcileAdapter(tool),
})
for f in report.findings:
    print(f.kind, f.store, f.record_id, "read into", len(f.read_into), "recorded writes")
```

The four kinds of finding:

- `unrecorded`: in the store but never recorded. It was written outside capture.
- `resurrected`: in the store, but recorded as deleted.
- `missing`: recorded as live, but gone from the store. It was deleted outside capture, for example by a TTL sweep.
- `modified`: content differs from the last recorded write. For the memory tool this needs `anthropic_memory.instrument(tool, capture, hash_files=True)` (off by default). That records each written file's hash after the command, at the cost of one extra `view` per file written. Without it, the memory tool is checked for existence only.

For `unrecorded` and `resurrected` items, `read_into` lists the recorded writes that already used the item as a parent. Those are the points where `trace` currently stops.

Reconcile is read-only. It never records the reads it makes and never changes a store. Each finding is re-checked after `grace` seconds (default 1), so writes still in flight aren't reported. One pass over 100k items takes about a second. Run it on a schedule to keep the capture guarantee checked.

## Regenerate

Excising loses what the agent learned downstream of the bad item, including the parts that were right. `regenerate` keeps them: it quarantines the bad item and everything derived from it, then hands each derived item to your function, parents first. The library never stores content or calls a model, so the rewrite is yours. Write the replacement as a new record through an instrumented store and return its `(store, record_id)`, or `None` to drop it:

```python
from dod import regenerate

def rewrite(task):
    # task.parents: each original parent with its status (clean, bad,
    # replaced, dropped); task.clean_parents(): the inputs you may use.
    inputs = [memory._storage.get_record(r) for _, r in task.clean_parents()]
    memory.recall("...", depth="shallow")     # retrievals here become the new parents
    new = memory.remember(my_llm_rewrite(inputs), scope="/", categories=[], importance=0.5)
    return ("crewai", new.id)

result = regenerate(ledger, "crewai", root.id, rewrite)
print(result.replaced, result.dropped, result.failed)
```

Each rewrite runs in its own `agent_task_scope`, so capture records it with whatever it retrieved as parents. Quarantined items can't be retrieved, so a rewrite can't pick the bad item back up. After each one, the replacement's recorded parents are checked: a replacement that wasn't captured, overwrites an old item in place, or was derived from a target is quarantined and reported in `failed`. Old items stay quarantined (or `then="delete"` deletes them through delete adapters); `dry_run=True` returns the ordered plan.

## Admin: fixing from a statement, or @commands

People don't have record IDs: they have a bad answer, or a fact they know is wrong. `dod.admin.Admin` goes from there. Give it a `Reader` per store (`records()` → `(record_id, text)` pairs; read only when you ask, never written to the ledger), a matcher (`keyword_matcher`, or `llm_matcher(complete)` for any model), and your app's side of a fix as `Actions`:

```python
from dod.admin import Actions, Admin, llm_matcher

admin = Admin(ledger, readers={"notes": notes_reader, "crm": crm_reader}, capture=capture,
              matcher=llm_matcher(lambda system, user: my_llm(system, user)),
              classify=lambda item: "notify" if item[0] == "crm" else "fix",
              actions=Actions(correct=write_correction_note, cancel=cancel_ticket,
                              rerun=answer_again, notify=send_correction))

match, records = admin.find("The refund window is 30 days, not 90.")  # what contradicts it
plan = admin.plan("The refund window is 30 days, not 90.", match.contradicts)  # after a person confirms
admin.apply(plan)       # record the correction, then regenerate from where it came from
admin.undo()            # release what it quarantined
```

`plan` traces the confirmed records to their origin and groups everything built on it with `classify`: `fix` (quarantined), `cancel` (quarantined, and `Actions.cancel`), `notify` (sent outputs: answered again through `Actions.rerun`, or sent the correction through `Actions.notify` when they answered the origin itself) and `record` (history, quarantined). With `Actions.group` (say, the customer an output went to) each group gets one correction: its latest output is answered again and covers the earlier ones (`Applied.covered`). `apply` records the correction as a write (store `admin`, source `user`), so everything the fix writes traces back to it. Nothing is deleted, and the matcher only proposes: a person confirms. Pending plans and what `undo` would release live in the `Admin` object, so a restart forgets them; the quarantine rows stay in the ledger, so `dod release` still works.

The same as commands, for a chat, a Slack bot or a script; `handle` returns text, buttons (as `(label, command)`), data and the equivalent library calls:

```python
admin.handle("@trace crm R3")                       # where did this come from?
admin.handle("@impact the refund window is 90 days")  # what did it affect?
r = admin.handle("@excise the refund window is 30 days")  # plan; r.choices: Fix it / Cancel
admin.handle(r.choices[0][1])                       # @confirm <plan id>
admin.handle("@undo"); admin.handle("@ledger"); admin.handle("@help")
```

## Audit

Open the ledger with `Ledger(path, audit=True)` (every time, once enabled) to hash-chain it; the first audited open seals the rows already in the file. `dod.audit.report(ledger, store, record_id)` is the evidence for an excision: the item and everything derived from it, each with its writes, quarantine actions and deletions (time, reason, actor), the audit entry that recorded each, and the chain's verification at report time. Like the ledger, it holds IDs, hashes and timestamps only. `dod.audit.to_markdown(report)` renders it.

```python
from dod import audit

audit.verify(ledger).ok                     # on an audited ledger: True unless the file was tampered with
anchor = audit.head(ledger)                 # store outside the ledger
rep = audit.report(ledger, "crewai", bad_id)
print(audit.to_markdown(rep))
```

## OpenTelemetry

`OTelObserver` adds each captured write to the traces you already collect: a `dod.memory_write` event on the current span (or a short span of that name if none is active), plus `dod.memory_bind` and `dod.memory_delete`.

```python
from opentelemetry import trace

from dod.capture import Capture
from dod.export.otel import OTelObserver

cap = Capture(ledger, observers=[OTelObserver()])
tracer = trace.get_tracer("my-agent")

with tracer.start_as_current_span("agent-step"):
    ...  # instrumented recalls and writes add dod.memory_write events here
```

Attributes are IDs, hashes and tags only (`dod.write.id`, `dod.write.content_hash`, `dod.parents.store`/`record_id`/`tag`, ...; see `dod/export/otel.py`), never memory content, and never `gen_ai.*` names. The observer only calls the OpenTelemetry API: where the data goes is decided by your own SDK and exporter configuration, and without one nothing is sent. Observers run after the ledger commit; one that raises is logged and never breaks capture.

## Across hosts (Postgres)

Needs the `[postgres]` extra (psycopg). Each agent process keeps capturing into its own local ledger. `dod ship` copies its rows to shared Postgres tables, tagged with a node name. `PgLineage` then answers trace and blast-radius across every node: a memory written on one host and read on another links up.

```bash
dod ship --ledger agent.db --dsn postgresql://... --node host-a     # runs until stopped
```

```python
from dod.ship import PgLineage

lin = PgLineage("postgresql://...")
lin.blast_radius("mem0", bad_id)["items"]      # everything derived from it, on any host
lin.trace("mcp:crm", "R5")["roots"]
```

From the command line, `dod pg trace|blast-radius|excise|release|quarantined --dsn ...` runs the same queries. `dod pg excise` (or `PgLineage.excise`) quarantines an item and everything derived from it on every node: the actions go in under the node `dod-console`, and each node's `dod ship` pulls them on its next pass.

A quarantine taken on any node reaches every other node: each `dod ship` pulls the other nodes' quarantine actions into its local ledger. Run `dod ship` as its own process, at low priority (`nice -n 19 dod ship ...`), so it never takes CPU the agent's writes need. Capture then stays as fast as without it (p99 ~0.1–0.3 ms while it ships and pulls). Postgres only receives what the ledger holds: IDs, hashes and edges.
