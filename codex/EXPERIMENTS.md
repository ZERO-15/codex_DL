# Experiments

This file is the detailed experiment log. Do not read it in full during normal
handoff. Search or open only the relevant experiment section.

## Template

```md
## EXP-YYYYMMDD-001 - Short Name

Status: planned | running | completed | failed | abandoned
Commit:
Config:
Command:
Seed:
GPU:
Dataset version:
Checkpoint:

### Purpose

What this experiment is testing.

### Change

What changed compared with the baseline or previous experiment.

### Key Hyperparameters

- model:
- optimizer:
- learning rate:
- scheduler:
- batch size:
- epochs / steps:
- loss:
- augmentation:
- precision:

### Result

| split | metric | value |
| --- | --- | --- |
| val | main metric | TBD |
| test | main metric | TBD |

### Observations

- TBD

### Decision

Keep | retry | abandon | needs more evidence
```

