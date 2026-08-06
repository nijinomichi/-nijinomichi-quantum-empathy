# CoPhelia³ — Quantum-Empathy Dashboard

CoPhelia³ is a research-grade empathy-sensing dashboard that fuses quantum-inspired signal processing with affective computing to visualize and interpret human emotional states in real time.

## Project status

**Scaffold only.** This repository contains the initial file structure and design specification. No dashboard features, sensors, PWA support, WebXR, or deployment configuration have been added yet.

## Repository structure

```
artifacts/cophelia3/
├── src/
│   └── App.tsx          # Top-level page — displays project title only
├── docs/
│   └── master-plan.yaml # CoPhelia³ Master Plan — full design specification (YAML)
└── README.md            # This file
```

## Design specification

The authoritative design specification lives in [`docs/master-plan.yaml`](./docs/master-plan.yaml).  
All architecture decisions, module definitions, data flows, and roadmap items are recorded there.

## Tech stack (planned)

- **Framework**: React + Vite (TypeScript)
- **Styling**: Tailwind CSS
- **State / data**: TanStack Query
- **Backend**: Express 5 (shared API server)
- **Database**: PostgreSQL + Drizzle ORM

## Getting started

```bash
# Install dependencies (workspace root)
pnpm install

# Start the dev server
pnpm --filter @workspace/cophelia3 run dev
```

## Commit conventions

Initial commit message: `Initial commit: CoPhelia³ project scaffold`
