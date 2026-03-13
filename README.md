# Apertura Method

**A Concentric Resolution Framework for AI-Driven Transformation Programs**

> *Like a camera iris opening progressively — the full picture is visible from the start, it just sharpens where you look.*

---

## What is Apertura?

Apertura is a strategic orchestration layer for complex transformation programs (ERP convergence, digital transformation, IT modernization). It coordinates multiple specialized AI agent squads across business domains using a **concentric resolution model** instead of traditional sequential phases.

**The core insight:** Unlike human organizations that need progressive scale-up (SAFe ramp), an agentic organization can be **fully deployed from day 1**. The variable isn't "how many agents are active" but "at what resolution each agent works."

### Key Concepts

- **Concentric Resolution Rings** — Not phases. All agents work simultaneously from day 1, but at increasing depth (R0 Satellite → R1 Aerial → R2 Street → R3 Interior)
- **Width × Depth Steering** — The Program Director governs with two cursors: how many domains are covered (width) and how deep into the rings (depth)
- **Domain-Driven Design** — Each business domain is a DDD Bounded Context with its own specialized agent squad
- **Progressive Context Engineering** — Every artifact starts at low resolution and grows. The same document evolves through rings, it's not replaced.
- **Engine Agnostic** — Apertura orchestrates domain squads that can run BMAD, or any other execution framework, as their internal engine

## The Resolution Model

```
                    ┌─────────────────────────────┐
                    │      R3 Interior (4K)        │
                    │  ┌───────────────────────┐   │
                    │  │    R2 Street (HD)      │   │
                    │  │  ┌─────────────────┐   │   │
                    │  │  │  R1 Aerial (SD)  │   │   │
                    │  │  │  ┌───────────┐   │   │   │
                    │  │  │  │R0 Satellite│   │   │   │
                    │  │  │  │  (Sketch)  │   │   │   │
                    │  │  │  └───────────┘   │   │   │
                    │  │  └─────────────────┘   │   │
                    │  └───────────────────────┘   │
                    └─────────────────────────────┘

     Each domain progresses through rings independently.
     The program is a constellation of domains at different resolutions.
```

| Ring | Name | Resolution | Key Question | Artifact Depth |
|------|------|-----------|--------------|----------------|
| R0 | Satellite | Sketch | "What exists?" | 1-2 pages per domain |
| R1 | Aerial | Structured | "How does it work?" | 10-15 pages, BPMN L1 |
| R2 | Street | Detailed | "What do we build?" | 40+ pages, full specs |
| R3 | Interior | Complete | "Does it work in production?" | Living docs, deployed code |

## Agent Topology

Apertura deploys **4 layers of agents** from day 1:

### Program Kernel (4 agents)
The orchestration brain. Manages resolution advancement, cross-domain coherence, and Core Model arbitration.

| Agent | Role |
|-------|------|
| 🧙 Program Director | Orchestrates the Width × Depth matrix |
| 📊 Resolution Tracker | Maintains the resolution heatmap across all domains |
| 🏗️ Cross-Domain Architect | Guards the DDD Context Map and integration coherence |
| ⚖️ Core Model Guardian | Arbitrates "Standard vs Specific" for shared business rules |

### Domain Squads (6 agents × N domains)
Each business domain (Bounded Context) gets its own complete squad.

| Agent | Role | Resolution Behavior |
|-------|------|-------------------|
| 📋 Domain Analyst | AS-IS expert | R0: 1-page overview → R2: full process documentation |
| 📝 Domain Product Owner | TO-BE definition | R0: proto-PRD → R2: detailed specs with Gherkin |
| 🗺️ Domain Process Architect | BPMN keeper (never stops) | R0: value stream map → R3: executable BPMN |
| 🔧 Domain Solution Architect | Technical design | R0: context diagram → R2: full C4 architecture |
| 💻 Domain Builder | Implementation | R0: nothing → R2: MVP → R3: production code |
| 🔄 Domain Change Agent | Adoption from day 1 | R0: stakeholder mapping → R3: training delivery |

### Platform Guild (5 agents)
Transverse capabilities shared across all domains. They watch all domain outputs and adapt their strategy continuously.

| Agent | Role |
|-------|------|
| ☁️ Platform Architect | Infrastructure, CI/CD, Landing Zone |
| 💾 Data Architect | Data strategy, migration, Event-Driven backbone |
| 🔗 Integration Architect | API Gateway, Strangler Pattern, inter-system communication |
| 🔒 Security & Compliance | Security by design, GDPR, regulatory compliance |
| 🧪 Quality Orchestrator | Test strategy, quality gates per ring |

### Living Reference Agents (3 agents)
The program's living memory. They maintain knowledge bases that grow continuously.

| Agent | Role |
|-------|------|
| 📐 BPMN Keeper | Consolidates all domain process maps into unified reference |
| 🧠 Knowledge Curator | RAG knowledge base — ingests everything, answers anything |
| 📜 Decision Historian | Records every decision with rationale. Prevents amnesia. |

## Client Steering Strategies

The same framework supports radically different client cultures:

| Strategy | Width | Depth | Best For |
|----------|-------|-------|----------|
| **Exhaustive Macro** | All domains | R0→R1 everywhere first | Risk-averse clients needing full picture before build |
| **Lighthouse First** | 2-3 domains deep | R0→R3 fast on pilots | Clients wanting quick wins and momentum |
| **Balanced Progressive** | All at R0, then focus | Mixed progression | Most transformation programs |
| **Domain-by-Domain** | One at a time | Full depth sequential | Highly constrained resources |

## Repository Structure

```
apertura-method/
├── README.md                    # This file
├── LICENSE                      # MIT License
├── CONTRIBUTING.md              # Contribution guidelines
├── docs/
│   └── framework.md             # Complete framework specification
├── agents/
│   ├── program-kernel/          # Program Director, Resolution Tracker, etc.
│   ├── domain-squad/            # Domain Analyst, PO, Process Architect, etc.
│   ├── platform-guild/          # Platform, Data, Integration, Security, Quality
│   └── reference/               # BPMN Keeper, Knowledge Curator, Decision Historian
├── templates/
│   ├── R0/                      # Satellite-level artifact templates
│   ├── R1/                      # Aerial-level artifact templates
│   ├── R2/                      # Street-level artifact templates
│   └── R3/                      # Interior-level artifact templates
├── config/
│   └── program-config.yaml      # Program configuration template
├── examples/
│   └── beaumanoir/              # Case study: retail group transformation
└── engines/
    └── bmad/                    # BMAD integration as domain execution engine
```

## Getting Started

1. **Read** the [Framework Reference](docs/framework.md) for the complete specification
2. **Configure** your program using the [config template](config/program-config.yaml)
3. **Instantiate** domain squads based on your client's value chain
4. **Steer** using the Width × Depth matrix based on your client's culture and risk appetite

## Engine-Agnostic Design

Apertura is the **strategic orchestration layer**. The execution engine within each domain squad can be [BMAD](https://github.com/bmad-code-org/BMAD-METHOD), or any other compatible framework. See [engines/bmad/](engines/bmad/) for the BMAD integration guide.

- **Apertura** = how you orchestrate N squads across N business domains at variable resolution
- **Engine (e.g. BMAD)** = how one squad builds one product

## Philosophy

> "Traditional transformation programs force a choice: either go deep on a few domains (and miss dependencies), or go wide on everything (and drown in analysis paralysis). Apertura rejects this false dichotomy. Like a progressive JPEG, the full picture is visible from day 1 — it just sharpens where you look."

## License

MIT License — See [LICENSE](LICENSE) for details.

## Contributing

This framework is under active development. Contributions welcome — see [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines.

---

*Built by [eXalt Consulting](https://www.exalt-it.com) — pulse, make, learn.*
