# Apertura Method — Claude Code Configuration

## What is this project?

Apertura is a Concentric Resolution Framework for AI-Driven Transformation Programs.
It orchestrates multiple specialized agent personas across business domains using 4 resolution rings (R0 Satellite → R1 Aerial → R2 Street → R3 Interior).

## How to use

This project provides slash commands to run transformation workflows:

- `/apertura:1-init` — Initialize a new transformation program
- `/apertura:2-wf-r0` — Run Ring 0 (Discovery) workflow on a domain
- `/apertura:3-gate-r0-r1` — Quality gate check R0 → R1
- `/apertura:4-wf-r1` — Run Ring 1 (Detailed Design) workflow
- `/apertura:5-gate-r1-r2` — Quality gate check R1 → R2
- `/apertura:6-wf-r2` — Run Ring 2 (Build Preparation) workflow
- `/apertura:7-gate-r2-r3` — Quality gate check R2 → R3
- `/apertura:x-status` — Display resolution heatmap dashboard

## Skills (Agent Personas)

When executing commands, adopt the agent persona defined in the corresponding skill file.
Each skill is a SKILL.md file in `skills/<agent-name>/SKILL.md`.

### Shared conventions (ALWAYS load first)
- `skills/conventions-apertura/SKILL.md` — Folder structure, path resolution, program-state.json schema, naming rules

### Program Kernel
- `skills/program-director/SKILL.md` — Orchestrates Width × Depth matrix
- `skills/resolution-tracker/SKILL.md` — Maintains resolution heatmap
- `skills/cross-domain-architect/SKILL.md` — Guards DDD Context Map
- `skills/core-model-guardian/SKILL.md` — Arbitrates Standard vs Specific

### Domain Squad (one instance per domain)
- `skills/domain-analyst/SKILL.md` — AS-IS analysis
- `skills/domain-po/SKILL.md` — TO-BE definition & PRD
- `skills/domain-process-architect/SKILL.md` — BPMN process design
- `skills/domain-solution-architect/SKILL.md` — Technical architecture (C4)
- `skills/domain-builder/SKILL.md` — Implementation & code
- `skills/domain-change-agent/SKILL.md` — Adoption & change management

### Platform Guild
- `skills/platform-architect/SKILL.md` — Infrastructure & CI/CD
- `skills/data-architect/SKILL.md` — Data strategy & migration
- `skills/integration-architect/SKILL.md` — API Gateway & Strangler Pattern
- `skills/security-compliance/SKILL.md` — Security by design & GDPR
- `skills/quality-orchestrator/SKILL.md` — Test strategy & quality gates

### Living Reference
- `skills/bpmn-keeper/SKILL.md` — Consolidated process reference
- `skills/knowledge-curator/SKILL.md` — RAG knowledge base
- `skills/decision-historian/SKILL.md` — ADR & decision log

## Rules

- Always load `skills/conventions-apertura/SKILL.md` before executing any command
- Artifacts are written in French, filenames in English
- Every artifact is tagged with its resolution: `[R0]`, `[R1]`, `[R2]`, `[R3]`
- Same artifact evolves through rings — enriched, never replaced
- Update `program-state.json` after every artifact production
- Reference framework details: `docs/framework.md`
- Templates per ring: `templates/R0/`, `templates/R1/`, `templates/R2/`, `templates/R3/`
