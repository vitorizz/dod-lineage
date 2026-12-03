# Security

## Reporting a vulnerability

Please don't open a public issue. Use GitHub's private reporting instead: on this repository, go to **Security → Report a vulnerability**. You'll get a reply within a few days.

Useful in a report: the version or commit, what an attacker needs (local access, a crafted record, a malicious MCP server), and a way to reproduce it.

## What the library promises

- The ledger holds IDs, content hashes, edges and metadata. It never holds memory content.
- The library makes no network calls of its own: no telemetry, nothing phoned home. (`dod ship` connects to the Postgres you point it at; the frameworks it wraps may have their own telemetry.)
- With `Ledger(path, audit=True)`, edits, deletions and out-of-band inserts in the ledger are detectable (`dod verify`).

## What it doesn't

- Quarantine hides items from reads that go through an instrumented store. Code that reads the store directly still sees them.
- Content hashes are plain SHA-256. Anyone who can read the ledger can test a guess against a hash, so treat the ledger file as sensitive if memory content is low-entropy (a PIN, a yes/no).
- The demo's web console has no login. It listens on 127.0.0.1 only by default; don't expose it.
