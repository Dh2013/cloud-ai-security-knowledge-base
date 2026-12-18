# 0260 — Detection Engineering

> **Status: Not started — lesson template, not a completed course.**

- Level: Niveau 03 — Cloud Security & DevSecOps
- Module: Module 018 — Cloud SOC & Incident Response
- Last reviewed: Not yet

[Module index](../README.md) · [Full curriculum](../../../../CURRICULUM.md)

## Learning objectives


### Principal extension: PRI-G07 — Detection rule schema contracts and compatibility testing

- [ ] Define a versioned detection event schema contract and test backward compatibility and missing-data behavior.
- **Roadmap reference:** PRI-07.01.01 (principal extension to this existing lesson).

## Definitions and key concepts

## Examples and diagrams

## Practical lab (authorized environment only)


### Principal practice: PRI-G07

- **Exercise:** Build synthetic events and a toy detection rule; include valid schema, missing required field, changed field type, and an explicitly supported older schema.
- **Acceptance criterion:** The rule evaluates only valid supported events, incompatible inputs are identified or routed for review, and silent loss of coverage is reported. Document source-side and detector-side ownership.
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
