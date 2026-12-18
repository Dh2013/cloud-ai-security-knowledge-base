# 0305 — Model Evaluation

> **Status: Not started — lesson template, not a completed course.**

- Level: Niveau 04 — AI Engineering & MLOps
- Module: Module 021 — Machine Learning
- Last reviewed: Not yet

[Module index](../README.md) · [Full curriculum](../../../../CURRICULUM.md)

## Learning objectives

### Intermediate extension: G19 — F1 score calculation and precision-recall tradeoffs

- [ ] Compute F1 = 2 × precision × recall / (precision + recall), address undefined cases according to a stated convention, and interpret threshold tradeoffs.
- **Roadmap reference:** I-09.01.03. (intermediate extension to this existing lesson).


### Advanced extension: ADV-G06 — Group-aware dataset splits and leakage checks

- [ ] Explain entity leakage and group-aware train/validation/test partitioning.
- **Roadmap reference:** ADV-06.01.01 (advanced extension to this existing lesson).

## Definitions and key concepts

## Examples and diagrams

## Practical lab (authorized environment only)

### Intermediate practice: G19

- **Exercise:** Calculate F1 from precision and recall for a toy classifier, including a zero-denominator case; compare thresholds using the same dataset.
- **Acceptance criterion:** Calculate the metric from a small confusion matrix and compare two decision thresholds.
- **Evidence to record:** concise explanation, test result, assumptions or limitations.
- **Scope:** owned or explicitly authorized lab, synthetic/non-sensitive data; no secrets in Git.


### Advanced practice: ADV-G06

- **Exercise:** Generate synthetic repeated entities and compare random row splitting against a group-disjoint split; measure both.
- **Acceptance criterion:** No group ID overlaps between partitions; results and a leakage explanation are recorded.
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
