Execution board: https://github.com/dlworrell/evo/issues/38

Project log: https://github.com/dlworrell/evo/discussions/131

# evo: purpose, local work and delivery phases

**Current work gate: Phase 2 of 5 — Engineering foundation.**
Current phase is the first gate still requiring evidence. Implemented capabilities beyond that gate remain recorded in the source; this is not a percentage-of-code estimate or a new AES certification.

## Purpose and authority

Evolves bounded, reproducible C source candidates while preserving declared correctness, security, ABI and replay constraints.

Owner repository: [dlworrell/evo](https://github.com/dlworrell/evo). Catylist inventory class: **governed-product**. Repository code/specifications/ADRs remain authoritative; Wiki and Discussions are coordination views.
Purpose source: [README at the inspected revision](https://github.com/dlworrell/evo/blob/9a2bce1ca7d9da31f84e93f2f7f6c7f30664bdb2/README.md), Git blob `48f1fc15ecfe36ef5f4291182a8fa279295f1beb`.

## Phase graph

```mermaid
flowchart LR
  P1["1. Purpose and scope"]
  P2["2. Engineering foundation"]
  P3["3. Bounded implementation"]
  P4["4. Verification and recovery"]
  P5["5. Release and operation"]
  P1 --> P2 --> P3 --> P4 --> P5
  classDef done fill:#d7f5dd,stroke:#257d3e
  class P1 done
  classDef active fill:#fff1b8,stroke:#9d6b00
  class P2 active
```

## Phase exit evidence

| Phase | Evidence needed to clear the gate | Current disposition |
|---|---|---|
| 1. Purpose and scope | Source-backed purpose, ownership, bounded scope and unresolved mission decisions recorded | Observed in the linked source |
| 2. Engineering foundation | Repository identity/manifest, adopted applicability, verified publication, useful CI and traceable local work | Open: reconcile the repository-specific gaps below |
| 3. Bounded implementation | One supported vertical slice and reproducible build/use contract | Retain existing implementations; reconcile the selected slice's evidence |
| 4. Verification and recovery | Functional/negative/security evidence, provenance and restore/rollback exercise | Open until exact-subject evidence is linked |
| 5. Release and operation | Owning release decision, supported limits and durable operating documentation | Not inferred from a passing build or this planning record |

## Next bounded work

- [ ] **1. Map one supported product profile to the existing release-readiness gate catalogue and exact current evidence.**

Planning slice: **30–60 minutes**. Acceptance: a reviewer can follow the resulting source change or retained evidence from its exact commit, reproduce the stated fixture/report, and see every remaining unknown. Split the slice if its implementation exceeds that allowance.

- [ ] **2. Replay one deterministic candidate fixture and retain the baseline/candidate identities and a deliberate mismatch rejection.**

Planning slice: **30–60 minutes**. Acceptance: a reviewer can follow the resulting source change or retained evidence from its exact commit, reproduce the stated fixture/report, and see every remaining unknown. Split the slice if its implementation exceeds that allowance.

- [ ] **3. Reconcile the separate archive and crypto provenance handoffs with their own acceptance records; preserve completed work.**

Planning slice: **30–60 minutes**. Acceptance: a reviewer can follow the resulting source change or retained evidence from its exact commit, reproduce the stated fixture/report, and see every remaining unknown. Split the slice if its implementation exceeds that allowance.

## Existing repository work

- [#125: Add thermal-aware electricity cost-to-solution optimization](https://github.com/dlworrell/evo/issues/125) — retain this issue and its acceptance criteria.
- [#117: 360° audit: EVO 0.42.0 functional, engineering, and roadmap findings index](https://github.com/dlworrell/evo/issues/117) — retain this issue and its acceptance criteria.
- [#93: EVO v0.44.0: deliver an installed standalone source-optimizer executable](https://github.com/dlworrell/evo/issues/93) — retain this issue and its acceptance criteria.
- [#69: EVO v0.46.0: prove end-to-end source optimization on reference C codebases](https://github.com/dlworrell/evo/issues/69) — retain this issue and its acceptance criteria.
- [#68: EVO v0.45.0: emit optimized source patches and complete evidence bundles](https://github.com/dlworrell/evo/issues/68) — retain this issue and its acceptance criteria.
- [#56: EVO v1.0.0: stabilize the source-to-source optimizer and evolutionary core](https://github.com/dlworrell/evo/issues/56) — retain this issue and its acceptance criteria.
- [#38: Roadmap: evolve EVO 0.16 core into a source-to-source C optimizer 1.0](https://github.com/dlworrell/evo/issues/38) — retain this issue and its acceptance criteria.

The source-optimizer product and Gmail archive/provenance pilot retain separate acceptance records. A merged archive change does not qualify the entire optimizer.

## Coordination and updates

Use Issues for executable tasks and defects; use Discussions for purpose clarification, decisions under review and progress explanations; use the Wiki as the maintained navigation and evidence index. Link existing specifications and ADRs instead of copying competing normative text.
Update this record after a verified source change, not merely after a chat claim. Record the exact PR/merge, test or artifact, current phase and next work gate. Preserve human-owned priorities and historical source links.
Donovan reviews/approves from iOS. Agents produce verified commits and complete authorized merges. No desktop, Working Copy or second signing pass is a dependency for agent-created work.

PM method: the requested Dropbox Senior Project Manager prompt, applied to the repository's actual stack and source. Its website-specific framework examples are not imposed on these projects.
