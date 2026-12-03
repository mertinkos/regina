# regina plan

Last updated: 2026-12-04. Working notes; will change after step 0.

## Goal

A usable, tested open source tool plus a reproducible benchmark for stale agent memory. Not a new research approach: the approach is PACMI (arXiv:2610.05732), credited in the README.

## Step 0: go/no-go (about 1 week)

Question: can dependency edges be extracted from an agent's writes without extra developer work?

1. Collect 20 to 30 short conversations. Use PACMI's `cases_100.jsonl` cases converted to plain text, plus my own.
2. Prompt a small LLM to name which earlier memory each new memory depends on.
3. Score precision and recall against the hand-written edges.
4. Record the result in `docs/step0-results.md`, including failures.

Decision: continue at about 80% or higher, narrow at 50% to 80%, stop below 50%. Thresholds are mine and can be revised before running.

Caveat: PACMI's cases are synthetic and short. A pass here does not prove it works on real conversations.

## v0

- Storage: SQLite, append-only events, state rebuilt by replay.
- Model: memories as nodes, typed dependency edges, validity states (active, needs-verification, historical-only, superseded).
- Cascade: when a memory is superseded, propagate state to dependents.
- Benchmark: reproducible run on PACMI-style cases, node-level, context-level and answer-level metrics, one command, Docker.
- Tests: property-based tests for the cascade, CI.

## v1

- Retract: undo an update; earlier facts return. Check getzep/graphiti#2165 first, someone has a branch there.
- Contradiction detection: rules first, optional LLM or NLI.
- Adapters for Mem0 and Graphiti.

## v2

- MCP and FastAPI server.
- Comparison write-up. Contact PACMI authors once v0 results exist.

## Kill criteria

- Step 0 below 50%.
- v0 not working by end of April 2027.
- Benchmark shows no difference from a simple baseline.
- Mem0 or Graphiti ship native cascade with provenance, and the benchmark adds nothing new.

## Risks

- Edge extraction may not be reliable (decided by step 0).
- PACMI authors may release a packaged library.
- Small audience: agent developers.
- PyPI name `regina` is taken (a different project). Package name will differ, e.g. `regina-memory`, to be checked.
