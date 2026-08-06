# quantum-empathy — CoPhelia³ Quantum-Empathy Dashboard

CoPhelia³ is a research-grade empathy-sensing dashboard that fuses quantum-inspired signal processing with affective computing to visualize and interpret human emotional states in real time.

## Project status

**Scaffold only.** This repository holds the initial file structure and design specification. No dashboard features, sensors, PWA, WebXR, or deployment configuration have been added yet.

## Repository structure

```
artifacts/quantum-empathy/
├── app/
│   ├── layout.tsx           # Root layout (Next.js App Router)
│   └── page.tsx             # Top page — displays "Quantum-Empathy Dashboard"
├── docs/
│   └── cophelia3_master.yaml  # CoPhelia³ Master Plan — full design specification
├── next.config.ts           # Next.js configuration (scaffold, no advanced settings)
├── tsconfig.json            # TypeScript configuration
└── README.md                # This file
```

## Design specification

The authoritative design specification lives in [`docs/cophelia3_master.yaml`](./docs/cophelia3_master.yaml).  
All architecture decisions, module definitions, data flows, and roadmap items are recorded there.

## Tech stack

- **Framework**: Next.js 15 (App Router, TypeScript)
- **Runtime**: Node.js 24
- **Package manager**: pnpm (workspace monorepo)

## Getting started

```bash
# Install dependencies (workspace root)
pnpm install

# Start the dev server (port 3000)
pnpm --filter @workspace/quantum-empathy run dev
```

## Commit conventions

Initial commit message: `Initial commit: CoPhelia³ project scaffold`
