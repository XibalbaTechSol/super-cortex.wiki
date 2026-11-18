---
title: Session Extraction (Bring Your Own Model)
acronyms: [MCP, CLI]
created: 2026-11-18
updated: 2026-11-18
type: concept
tags: [mcp, provenance, infrastructure]
confidence: high
source_files:
  - src/super_cortex/engine/session_extraction.py
  - src/super_cortex/engine/store.py
  - src/super_cortex/engine/dreaming.py
  - src/super_cortex/engine/app.py
  - src/super_cortex/server.py
  - src/super_cortex/extract_cli.py
  - tests/test_session_extraction.py
---

# Session Extraction (Bring Your Own Model)

An agent session already runs on a capable model. Session extraction lets that model turn
pending documents into learned memories, instead of the engine paying for or rate-limiting a
hosted extractor. It costs the user nothing beyond the session they already have.

## Table of contents

- [How it works](#how-it-works)
- [Why the engine can trust any model](#why-the-engine-can-trust-any-model)
- [Using it from an MCP agent](#using-it-from-an-mcp-agent)
- [Using it from the command line](#using-it-from-the-command-line)
- [HTTP endpoints](#http-endpoints)
- [Leases and the background worker](#leases-and-the-background-worker)
- [Privacy boundary](#privacy-boundary)

## How it works

1. **Claim.** The engine leases up to 10 pending documents of one namespace (15 minutes by
   default) and returns the extractor `instructions`, a `prompt` with documents `D1..Dn` and
   related existing memories `M1..Mn`, and the `responseSchema`.
2. **Extract.** The session's own model writes memories. Each one has a `quote` copied from its
   document, a `kind`, a `certainty` (`certain`, `likely` or `uncertain`), an `inference` flag,
   and optionally `updates: "M<n>"` to replace a memory.
3. **Submit.** The engine applies the answer and marks the documents done.

## Why the engine can trust any model

It does not trust the model, only the quotes it can check. Submissions go through
`apply_proposals`, the same function the Gemini worker uses:

- a memory whose quote is not in its document is rejected (`ungrounded`);
- anything that looks like a credential is rejected;
- near-duplicates attach as extra evidence, and `updates` supersedes rather than overwrites;
- certainty labels map to 0.95 / 0.75 / 0.4, and scores below the floors are stored as
  `candidate`.

Each memory records `generator: session:<model>`, so memories from different models can be told
apart and audited. See [Hybrid Extraction and Retrieval](hybrid-extraction-and-retrieval.md) for
how memories are then searched, and [Lifecycle and Forgetting](lifecycle-and-forgetting.md) for
supersession.

## Using it from an MCP agent

```text
memory_extraction_claim(namespace=None, limit=5)
memory_extraction_submit(claim_id, documents=None, proposals=None, model=None)
memory_extraction_release(claim_id)
```

`namespace` defaults to the agent's own namespace, and `"shared"` maps to the shared one.
`model` defaults to `SUPER_CORTEX_SESSION_MODEL`, then the agent id. See
[MCP Tool Surface](mcp-tool-surface.md).

## Using it from the command line

```bash
super-cortex extract run --with "claude -p"           # claim -> agent stdin -> submit, until empty
super-cortex extract run --with "codex exec" -n shared --max-claims 5 --limit 3
super-cortex extract claim --prompt > prompt.txt      # by hand; claimId on stderr
super-cortex extract submit <claimId> answer.json --model my-model
super-cortex extract release <claimId>
```

`run` sends the instructions, prompt and schema to the agent command on stdin and parses JSON
from its stdout, tolerating a code fence or chatter around the JSON. An unparseable reply or a
failing command releases the claim and stops the run, because the same agent would fail the same
documents again.

## HTTP endpoints

| Endpoint | Body | Returns |
|---|---|---|
| `POST /ns/{ns}/extraction/claim` | `{"limit", "leaseSeconds"}` (60 to 3600) | claim, or `claimId: null` |
| `POST /extraction/claims/{id}/submit` | `{"model", "documents"}` or `{"model", "proposals"}` | stats plus `extractor`, `skipped` |
| `POST /extraction/claims/{id}/release` | none | `{"released": n}` |

An expired or already-submitted claim returns 409. Plain Supermemory Local returns 404, and the
client reports that session extraction needs the SuperCortex engine.

## Leases and the background worker

Claims and the Gemini worker share one lease (`documents.dream_claim`, `dream_claim_until`), so
they never extract the same document. A document edited after it was claimed loses its lease and
is reported as `skipped`. `D` and `M` labels are renumbered on submit, so a label can never point
at a different document or memory. A release does not use one of a document's three extraction
attempts.

## Privacy boundary

A namespace whose **current** policy is `dreaming: off` is never handed to any extractor, session
or worker, including documents queued before the policy changed. Set it before any client writes
a namespace that must stay private to the machine.
