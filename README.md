# cascademem

> Working name. Early stage: design and benchmark first, no released code yet.

A correctness layer for AI agent memory. When one fact changes, everything derived from it should be flagged, and you should be able to measure how stale your memory really is.

## The problem

Agent memories (Mem0, Graphiti, Cognee, Letta) store and retrieve facts. They handle "the user moved" only partly:

- Contradicting facts can both survive (see mem0ai/mem0 #5867, #4956).
- Facts derived from the old one (summaries, inferences) keep being served, because derivation is not tracked (see mem0ai/mem0 #7927).
- Undoing a wrong update is not covered (see getzep/graphiti #2165).
- Nobody reports how stale a memory is in a comparable way.

## Plan

| Step | Goal | Status |
| --- | --- | --- |
| v0 | Staleness benchmark + deterministic SQLite core + cascading invalidation | planned |
| v1 | Retract (undo), contradiction detection, Mem0/Graphiti adapters | planned |
| v2 | MCP/FastAPI server, comparison write-up | planned |

## Principles

- Complements existing memory systems; it is not a replacement.
- Nothing is deleted: facts are superseded, with source and time kept.
- The core is deterministic. An LLM is optional and only used for conflict detection.
- Every claim comes with a measured number from the benchmark.

## Status

Just started. Claims above are hypotheses until the v0 benchmark produces numbers.

## License

MIT
