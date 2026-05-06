# Skills and MCP Plan

This file defines the recommended Codex toolchain for Care-PD. It is a project
plan, not a secret store.

## Goals

- Optimize deep learning code safely and reproducibly.
- Read, summarize, and compare academic papers.
- Track experiments without overloading Codex context.
- Keep skills and MCP behavior consistent across clients.

## Recommended Skills

### 1. Deep Learning Code Optimization Skill

Purpose:

- Inspect training loops, dataloaders, model modules, losses, and evaluation
  scripts.
- Find performance bottlenecks in GPU utilization, memory use, data loading, and
  unnecessary synchronization.
- Suggest and implement changes using existing project style.

Expected workflows:

- Profile train/eval runtime.
- Check tensor shapes and dtype flow.
- Review mixed precision, gradient accumulation, gradient clipping, scheduler,
  checkpointing, and distributed training.
- Compare config changes against previous experiments.
- Update `codex/EXPERIMENTS.md` and `codex/HANDOFF.md`.

Suggested name:

```text
deep-learning-optimizer
```

### 2. Academic Paper Reading Skill

Purpose:

- Read papers related to Parkinson's disease, medical time series, signal
  modeling, representation learning, optimization, and evaluation methods.
- Extract method assumptions, architecture details, loss functions, datasets,
  metrics, and reproducibility risks.
- Convert paper insights into concrete experiment proposals.

Expected workflows:

- Summarize contribution, method, datasets, metrics, limitations, and relevance.
- Produce implementation notes.
- Compare paper claims with current Care-PD baseline.
- Add durable conclusions to `codex/DECISIONS.md`.

Suggested name:

```text
paper-deepread
```

### 3. Experiment Steward Skill

Purpose:

- Keep experiment logs clean and searchable.
- Decide when to summarize, when to archive, and when to keep raw details out of
  the active handoff.

Expected workflows:

- Create experiment IDs.
- Validate that config, commit, command, checkpoint, dataset version, and metrics
  are recorded.
- Compress old phases into `codex/archive/phase-xxx.md`.

Suggested name:

```text
experiment-steward
```

### 4. Remote Training Ops Skill

Purpose:

- Manage cloud-server training workflows without mixing local-client state with
  project state.
- Keep commands, environment assumptions, and recovery steps accurate.

Expected workflows:

- Check process state.
- Resume interrupted training.
- Inspect logs.
- Update `codex/RUNBOOK.md` and `codex/ENVIRONMENT.md`.

Suggested name:

```text
remote-training-ops
```

## Recommended MCP Servers

### Required

```text
filesystem
```

Use:

- Read and edit project files on the cloud server.
- Keep `codex/` documents as the shared source of truth.

```text
git
```

Use:

- Inspect status, diff, branches, commits, and history.
- Make WIP commits before switching clients.

```text
github
```

Use:

- Sync project state through GitHub.
- Open issues for experiment ideas, bugs, and paper implementation tasks.
- Use PRs for larger model or data pipeline changes.

### Strongly Recommended

```text
shell / terminal
```

Use:

- Run training, evaluation, tests, profiling, and environment checks.
- Inspect GPU state with `nvidia-smi`.

```text
python / notebook
```

Use:

- Analyze metrics, curves, confusion matrices, and ablation tables.
- Create small reproducibility checks.

```text
pdf / document reader
```

Use:

- Read local academic PDFs.
- Extract method details and tables for paper notes.

```text
web search
```

Use:

- Find papers, official library documentation, dataset references, and recent
  method updates.
- Prefer primary sources: papers, official docs, dataset pages, and repository
  documentation.

### Optional

```text
arxiv
```

Use:

- Search and fetch paper metadata.

```text
semantic-scholar
```

Use:

- Find related work, citations, and influential follow-up papers.

```text
zotero
```

Use:

- Manage a reading library and citation metadata.

```text
wandb or mlflow
```

Use:

- Track metrics, configs, artifacts, and comparisons.
- Store detailed run history outside Codex context.

```text
docker
```

Use:

- Reproduce CUDA/PyTorch environments across machines.

## Cross-Client Sync Rule

All clients should bootstrap skills and MCP from a separate private environment
repository, for example:

```text
codex-env/
  skills/
  mcp/
  configs/
  scripts/
```

Do not commit API keys or tokens. Commit only templates and setup scripts.

## Minimum Client Startup Prompt

```text
按 codex/START.md 接手项目。只读取 HANDOFF、DECISIONS、SKILLS_AND_MCP 和 git 状态，不要全文读取 EXPERIMENTS。
```

