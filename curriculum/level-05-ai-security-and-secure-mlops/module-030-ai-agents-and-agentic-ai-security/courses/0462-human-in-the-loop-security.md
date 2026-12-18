# 0462 — Human-in-the-Loop Security

> **Status: Not started — lesson template, not a completed course.**

- Level: Niveau 05 — AI Security & Secure MLOps
- Module: Module 030 — AI Agents & Agentic AI Security
- Last reviewed: Not yet

[Module index](../README.md) · [Full curriculum](../../../../CURRICULUM.md)

## Learning objectives


### Architecture extension: ARC-G09 — Transaction-bound approval for agent actions

- [ ] Bind a human approval to a specific authorized action and scope so approval cannot silently authorize a changed action.
- **Roadmap reference:** ARC-09.01.01 (architecture extension to this existing lesson).

## Definitions and key concepts

## Examples and diagrams

## Practical lab (authorized environment only)


### Architecture practice: ARC-G09

- **Exercise:** Simulate a harmless agent action specification, approval identity, bounded validity and an approval record bound to the exact action representation; modify the target or payload.
- **Acceptance criterion:** The unchanged approved mock action passes the policy check; modified, expired or unauthorized approvals are denied. Document separate requirements for identity validation and replay handling.
- **Evidence to record:** reproducible test or decision matrix, expected/observed outcomes, assumptions and limitations.
- **Scope:** owned or explicitly authorized lab, synthetic data, no secrets in Git.

## Exercises and solutions

## Security considerations

## Flashcards

## References and versions

## Mastery checklist

- [ ] Explain without notes
- [ ] Complete an exercise
- [ ] Apply in a project
- [ ] Review and verify sources
