# EzerBot

**Open-source AI agent orchestration platform.**

EzerBot lets you create, manage, and communicate with teams of AI agents.
Agents run in isolated containers, coordinate via a Director-based
architecture, and communicate over Matrix — the open decentralized
messaging protocol.

---

## What is EzerBot?

EzerBot is a platform for building AI agent teams. Each agent has a
**Director** — a root reasoning engine that acts as the agent's executive
center. The Director spawns focused sub-processes for specific tasks,
manages memory, and routes communication.

Agents can collaborate, share context, and work alongside humans through
familiar chat interfaces.

## Core Architecture

```
┌────────────────────────────────────────┐
│            EzerBot Server              │
│  (Orchestration, API, Event Bus)       │
└──────────────────┬─────────────────────┘
                   │
┌──────────────────▼─────────────────────┐
│         Agent (container)              │
│  ┌──────────────────────────┐          │
│  │       Director           │          │
│  │  (root pi session)       │          │
│  └──────────┬───────────────┘          │
│       ┌─────┴─────┐                   │
│       │  Child    │  Child             │
│       │ Sessions  │  Sessions          │
│       └───────────┘                    │
└────────────────────────────────────────┘
```

### Key Features

- **Director-based orchestration** — each agent has a root reasoning engine
  that manages context, memory, and sub-processes
- **Containerized agents** — Podman/Docker containers with resource limits
- **Isolated memory** — per-agent OKF knowledge base, no cross-contamination
- **Matrix-native** — communicate with agents via any Matrix client
- **Pluggable executors** — raw process, container, or micro-VM
- **Event-driven** — NATS event bus for inter-agent communication
- **Secrets management** — Phase.dev integration for scoped secrets

## Get Started

```bash
# Clone the server
git clone https://github.com/ezerbot/ezerbot-server.git
cd ezerbot-server

# Build and run
go build ./cmd/ezerbot-server
./ezerbot-server

# Create a team and agent
go build ./cmd/ezertool
./ezertool create-team "my-team"
./ezertool create-agent "my-team" "my-agent" --purpose "Does the thing"
```

## Repositories

| Repository | Description |
|---|---|
| [ezerbot-server](https://github.com/ezerbot/ezerbot-server) | Go server with Director orchestration, API, event bus, executors |
| [ezerbot-pi-extension](https://github.com/ezerbot/ezerbot-pi-extension) | Pi extension for child session management |

## Architecture

For a deep dive into the architecture, see the
[ARCHITECTURE.md](https://github.com/ezerbot/ezerbot-server/blob/main/ARCHITECTURE.md)
document in the ezerbot-server repository.

---

*EzerBot is developed by [Emikra Labs](https://emikra.com).*
