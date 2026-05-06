# Decisions

Record only durable conclusions and direction changes here. Keep raw experiment
details in `codex/EXPERIMENTS.md`.

## Template

```md
## DEC-YYYYMMDD-001 - Short Title

Decision:
Reason:
Evidence:
Impact:
Revisit when:
```

## DEC-20260506-001 - Use Layered Codex Memory

Decision: Use `codex/HANDOFF.md` for short active state,
`codex/EXPERIMENTS.md` for detailed experiment logs, and
`codex/DECISIONS.md` for durable conclusions.

Reason: Cross-client Codex sessions need enough context to continue work without
loading a large experiment history into every conversation.

Evidence: Project requirement is multi-client work on remote deep learning
optimization where local clients do not share chat memory, skills, or MCP setup.

Impact: New sessions should start from `codex/START.md` instead of a long manual
prompt.

Revisit when: The experiment log becomes too large for easy search or a tracking
system such as W&B, MLflow, or a database becomes the primary source of truth.

