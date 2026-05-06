# Care-PD

Care-PD is organized as a deep learning research and optimization project.

This repository uses a Codex handoff protocol so work can move between clients
without losing project state, experiment context, or tool configuration.

## Codex / Agent Workflow

For cross-client handoff, experiment logging, skill planning, and MCP planning,
see:

- `codex/START.md`
- `codex/PROTOCOL.md`
- `codex/SKILLS_AND_MCP.md`

When taking over this project in a new Codex client, start with:

```text
按 codex/START.md 接手项目。
```

## Repository Layout

```text
codex/               Codex collaboration protocol and handoff state
configs/             Training, evaluation, and model configuration files
data/                Dataset notes and lightweight metadata only
docs/                Research notes and paper reading outputs
experiments/         Experiment summaries, tables, and exported metrics
notebooks/           Exploratory notebooks
scripts/             Training, evaluation, export, and maintenance scripts
src/                 Project source code
tests/               Unit and integration tests
```

Large datasets, checkpoints, logs, and generated artifacts should not be
committed unless they are intentionally small metadata files.
