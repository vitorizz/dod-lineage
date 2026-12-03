# Contributing

Thanks for looking. Bug reports, fixes and new integrations are welcome.

## Setup

Python 3.10 or newer for development (the core library runs on 3.9+; the frameworks it integrates with need 3.10+).

```bash
git clone https://github.com/vitorizz/dod-lineage && cd dod-lineage
pip install -e ".[dev]"     # core only: no framework needed
pytest -q
```

Tests for an integration skip unless its package is installed. To run them, add its extra:

```bash
pip install -e ".[dev,langgraph,anthropic,mcp]"   # any of: crewai, langgraph, langchain, anthropic,
pytest -q                                          # otel, mcp, pydantic_ai, mem0, openai_agents, postgres
```

No test calls a model API or the network. The Postgres tests need a server with pgvector and `DOD_TEST_POSTGRES_URI` set; without it they skip. The TypeScript package has its own suite: `cd ts && npm ci && npm test`.

The suite includes benchmarks that hold capture to p99 < 1 ms per write. Their bars are set for the CI machine; on a slower one, run with `DOD_PERF_SCALE=2` (or higher) to scale them.

## What a pull request needs

- Tests for new or changed behavior. A fix comes with a test that fails without it.
- For anything on the capture path (what runs on every memory read or write), a benchmark asserting p99 < 1 ms.
- For a new integration: a case in `tests/test_no_content.py`, and its framework as an optional extra, never a core dependency.
- A line in `CHANGELOG.md` for user-visible changes, and one in `docs/decisions.md` for a design decision, saying why.

Open an issue first for anything that changes the ledger schema, capture semantics (what counts as a parent) or a public API.

## Two rules that don't bend

- **The ledger never stores memory content.** IDs, content hashes, edges and metadata only.
- **The library makes no telemetry or network calls home.**

## Where things are

- `src/dod/`: the library. `ledger.py` (the append-only store), `capture.py` and `scope.py` (recording), `query.py` (trace, blast radius), `excise.py`, `regenerate.py`, `admin.py`, `integrations/`.
- `ts/`: the TypeScript capture package.
- `demo/`, `examples/`, `experiments/`: not part of the installed package.
- [CLAUDE.md](CLAUDE.md) describes the architecture in detail; [docs/decisions.md](docs/decisions.md) is the decision log. [docs/integrations.md](docs/integrations.md) and [docs/guide.md](docs/guide.md) are the user docs the README links to; keep the README short and put detail there.

## Security

Please report vulnerabilities privately: see [SECURITY.md](SECURITY.md).
