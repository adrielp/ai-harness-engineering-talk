# AGENTS.md — AI Harness Engineering (Ignite Talk)

## Repository Overview

This repository contains materials for an **Ignite Talk** on **AI Harness Engineering** — the practice of structuring repositories and workflows to maximize the effectiveness of AI coding assistants.

**Talk Format**: Ignite (5 minutes, 20 slides, 15 seconds each — auto-advancing)

## Repository Purpose

The goal is to teach engineers how to set up the "AI Engineering Harness" — a lightweight context engineering system that helps AI agents:
- Understand the codebase quickly via `AGENTS.md`
- Work from well-defined tickets in `thoughts/shared/tickets/`
- Follow structured plans in `thoughts/shared/plans/`
- Produce consistent, reviewable output

## Key Concepts

### The Harness Workflow
```
Ticket → /create_plan → /implement_plan → /validate_plan → /commit → PR
```

### Directory Structure
```
AGENTS.md                           # Codebase context for AI agents (this file)
thoughts/
├── shared/
│   ├── tickets/                    # Feature requests, bugs, task definitions
│   │   └── ticket-template.md      # Template for new tickets
│   ├── plans/                      # Implementation plans
│   └── research/                   # Research documents
└── global/                         # Cross-repository documentation
```

## Working in This Repository

- **Adding slides**: Create or edit files in the talk content area
- **Creating tickets**: Copy `thoughts/shared/tickets/ticket-template.md`
- **Planning work**: Use `/create_plan` with a ticket file
- **Implementing**: Use `/implement_plan` with a plan file

## Technology Stack

- Repository initialized for AI-assisted development
- Uses the AI Engineering Harness for context engineering
- Designed for Ignite Talk presentation format

## Conventions

- Tickets follow the pattern: `PROJ-XXX-short-description.md`
- Plans live in `thoughts/shared/plans/`
- Research notes go in `thoughts/shared/research/`
- This `AGENTS.md` should be updated as the talk content evolves
