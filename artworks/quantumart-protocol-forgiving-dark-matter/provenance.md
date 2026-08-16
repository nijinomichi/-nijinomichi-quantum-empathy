# Provenance — Forgiving Dark Matter

## Canonical source chain

| Layer | Location | Status |
|---|---|---|
| Protocol definition | `nijinomichi/cophelia3` → `prompts/protocols/quantumart-protocol.v1.0.yaml` | Canonical, public |
| Seed prompt | `nijinomichi/cophelia3` → `prompts/seeds/forgiving-dark-matter.seed.yaml` | Canonical, public |
| Engineering spec / failure policy | `nijinomichi/cophelia3` → `docs/ENGINEERING_SPEC.md` (v0.2) | Canonical, public |
| Activation report | `nijinomichi/cophelia3` → `docs/QUANTUMART_PROTOCOL_V1.md` | Canonical, public |
| Execution runtime (if invoked) | `nijinomichi/BananaBot` → `/quantumgraph` command | Operational layer |
| Graph adapter | `nijinomichi/bana-quantum-graph-` | Operational layer |

## Seed record

```yaml
seed_id: forgiving-dark-matter
theme: "Forgiving Dark Matter"
keywords: ["AI", "量子もつれ", "赦し"]
desired_feel: "静かな高揚"
created_at: "2026-07-04"
source: "author-provided default theme"
execution_status_at_package_time: "not_started"
```

## Boundaries at time of packaging

- No image generation has been executed under this seed at the time
  this package was assembled.
- No biometric or EEG data has been collected.
- No haptic or holographic hardware has been activated.
- No social-impact metric has been computed.

## Chain of custody

1. Theory layer authored by So Hashiguchi (MANIFESTO.md, SOUL.md).
2. Engineering translation authored by So Hashiguchi
   (docs/ENGINEERING_SPEC.md v0.2).
3. Seed committed to public repository `nijinomichi/cophelia3`,
   version-controlled via Git (commit history is the audit trail).
4. This package (`statement.md`, `quantumart-protocol.yaml`,
   `claim-boundary.md`, `provenance.md`, `print-layout.pdf`,
   `README.md`) assembled 2026-08-16, JST, as a submission-ready
   artifact derived from the above canonical sources.

## Update rule

Any change to seed parameters, execution status, or declared metadata
must be committed to `nijinomichi/cophelia3` first. This package must
then be regenerated from the updated canonical source — it is not
itself the canonical source.
