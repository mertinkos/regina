# regina

> Early stage. No released code yet. Everything below is a plan, and the first step is a go/no-go test.

A small, tested toolkit for keeping AI agent memory correct over time: track what each memory was derived from, flag dependent memories when a fact changes, and measure how stale a memory really is.

## Background and credit

The idea of provenance-aware cascading invalidation comes from:

> *PACMI: Provenance-Aware Cascading Memory Invalidation for Long-Term LLM Agents*, arXiv:2610.05732 (Oct 2026). Reference code: [xiaoqi-7/PACMI](https://github.com/xiaoqi-7/PACMI).

regina does not claim the idea. PACMI is a research prototype: a benchmark of 100 hand-written cases, dependency edges given in the case file, and standalone scripts. regina aims at the engineering gap around it:

1. A reusable library with persistent storage, tests, and a license.
2. Dependency edges that come from a live agent's writes, not from a case file.
3. Adapters for existing memory systems (Mem0, Graphiti).
4. A reproducible staleness benchmark that runs on those systems.

The problem is also visible in open issues of existing systems: [mem0ai/mem0#5867](https://github.com/mem0ai/mem0/issues/5867), [#4956](https://github.com/mem0ai/mem0/issues/4956), [#7927](https://github.com/mem0ai/mem0/issues/7927), [getzep/graphiti#2165](https://github.com/getzep/graphiti/issues/2165).

## Step 0: go/no-go test (about 1 week)

The open question that decides if this is useful: **can dependency edges be extracted from a live agent's writes reliably, without extra work from the developer?**

- Take 20 to 30 short conversations (PACMI's cases turned into plain text, plus my own).
- Ask a small LLM which earlier memory each new memory depends on.
- Compare with PACMI's hand-written edges: precision and recall.

Decision:

| Edge precision/recall | Decision |
| --- | --- |
| about 80% or higher | Continue to v0 |
| 50% to 80% | Narrow: the developer supplies edges; smaller tool |
| below 50% | Stop. Archive this repo. |

The numbers are my own thresholds, not from a paper.

## If it continues

| Step | Goal |
| --- | --- |
| v0 | Deterministic SQLite core, cascade of validity states, reproducible staleness benchmark |
| v1 | Retract (undo), contradiction detection, Mem0 and Graphiti adapters |
| v2 | MCP/FastAPI server, comparison write-up |

Details: [docs/PLAN.md](docs/PLAN.md).

## Principles

- Complements existing memory systems; not a replacement.
- Nothing is deleted. Facts are superseded, with source and time kept.
- The core is deterministic. An LLM is optional.
- Every claim comes with a measured number.

## Status

Planning. The claims above are hypotheses until step 0 produces numbers.

## License

MIT
