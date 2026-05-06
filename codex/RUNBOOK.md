# Runbook

This file records executable workflows. Replace placeholders with real project
commands as soon as the codebase is available.

## Setup

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

## Train

```bash
python scripts/train.py --config configs/train.yaml
```

## Evaluate

```bash
python scripts/evaluate.py --config configs/eval.yaml --checkpoint checkpoints/best.pt
```

## Resume Training

```bash
python scripts/train.py --config configs/train.yaml --resume checkpoints/latest.pt
```

## Export

```bash
python scripts/export.py --checkpoint checkpoints/best.pt --format onnx
```

## Before Ending a Codex Session

1. Check `git status`.
2. Update `codex/HANDOFF.md`.
3. Append experiment details to `codex/EXPERIMENTS.md` if needed.
4. Append decisions to `codex/DECISIONS.md` if needed.
5. Commit or explicitly leave a WIP note in `codex/HANDOFF.md`.

