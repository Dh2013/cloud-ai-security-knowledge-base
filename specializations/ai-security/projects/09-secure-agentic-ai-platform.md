# Project 09 — secure-agentic-ai-platform

[Level curriculum](../levels/level-09-llm-rag-and-agent-security/README.md) · [Project index](README.md)

**Status:** Planned

## Deliverable

secure multi-tenant RAG and constrained agent; prove cross-tenant isolation and denied unauthorized actions with tests.

## Acceptance criteria

- [ ] Test a mock assistant with harmless conflicting text and verify its policy remains enforced.
- [ ] Build a mock response validator that rejects invalid schema and synthetic sensitive markers.
- [ ] Implement a two-tenant toy retrieval store and prove unauthorized documents are never returned.
- [ ] Create mock tools with distinct permissions and test deny-by-default behavior.
- [ ] Build a local mock agent with read-only tools and approval gates; test denied actions.
- [ ] Implement a local gateway for a mock LLM and demonstrate repeatable allow/deny tests.

## Portfolio evidence

- README and reproducible setup or design assumptions.
- Diagram, threat model or scope as applicable.
- Tests and results, control evidence, limitations and cleanup.
- Source references, license, no private data or secrets.
- Independent review when available; do not claim production experience from this lab.
