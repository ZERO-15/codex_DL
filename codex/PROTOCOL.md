# Codex Protocol

This protocol keeps Codex usable across multiple clients while preserving
research context for deep learning optimization work.

## Context Rules

- On project start, read only:
  - `codex/START.md`
  - `codex/PROTOCOL.md`
  - `codex/HANDOFF.md`
  - `codex/DECISIONS.md`
  - `codex/SKILLS_AND_MCP.md`
  - `README.md`
- Do not read `codex/EXPERIMENTS.md` in full unless explicitly needed.
- Keep `codex/HANDOFF.md` under 120 lines.
- Keep the active context focused on the current research phase.
- Prefer file references, config paths, run IDs, and commit hashes over long
  pasted logs.

## Update Rules

At the end of each work session:

- Update `codex/HANDOFF.md`.
- Append detailed experiment records to `codex/EXPERIMENTS.md` if training,
  evaluation, data processing, or model behavior changed.
- Append to `codex/DECISIONS.md` only when a conclusion or direction choice was
  made.
- Update `codex/RUNBOOK.md` when commands, workflows, or recovery steps change.
- Update `codex/ENVIRONMENT.md` when dependencies, CUDA, dataset paths, GPU
  assumptions, or runtime assumptions change.
- Update `codex/SKILLS_AND_MCP.md` when the recommended Codex toolchain changes.

## Small Change

For hyperparameter tuning, scheduler changes, loss weights, augment changes,
batch size changes, seeds, and training duration changes:

- Record details in `codex/EXPERIMENTS.md`.
- Keep only the outcome and current best direction in `codex/HANDOFF.md`.

## Medium Change

For loss replacement, optimizer replacement, stronger augmentation, data cleaning
rules, pretraining source changes, or partial module replacement:

- Record details in `codex/EXPERIMENTS.md`.
- Add a conclusion to `codex/DECISIONS.md` if the result changes project
  direction.
- Summarize the current state in `codex/HANDOFF.md`.

## Major Change

For backbone replacement, model structure redesign, label definition changes,
data split changes, training paradigm changes, or inference contract changes:

- Archive the old `codex/HANDOFF.md` to `codex/archive/phase-xxx.md`.
- Create a fresh `codex/HANDOFF.md`.
- Preserve only:
  - best previous result
  - important failed directions
  - new current objective
  - active model summary
  - active config
  - active training command
  - next step

## Evidence Rules

When making a claim about model quality, include at least one of:

- metric table
- run ID
- config path
- checkpoint path
- commit hash
- evaluation command
- bad case sample reference

Do not treat one lucky run as a final conclusion unless seeds or repeated runs
support it.

