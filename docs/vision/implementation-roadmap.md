# Implementation roadmap — from catalog to decision support

**2026-12-27.** Proposed sequence for maintainers after the current shipping criteria are satisfied. No runtime code or dataset is changed by this documentation. The north star is [here](README.md). This plan uses the present repository's design and its existing shipping gate, not a new app architecture mandate.

## Baseline observed in the repository
Root README describes:
- Offline-capable React/Vite PWA with shareable problem links, weighted Wizard, Tree and Compare, tag/scope/impact lenses.
- Problem → Pattern → Solution hierarchy, firstMove, bestFor, avoidWhen, tradeoffs, maturity, scale, setup cost, replacement context and failure modes.
- Zoom Mode business-to-implementation tracks and Evaluation Mode role-fit guidance.
- Documented dataset snapshot of 39 problems, 93 patterns and 297 solutions (README count, not independently re-counted here).
- Source classification badges, AI audit trail, normalized JSON dataset, validators and separate Merit concurrency material.

Current implementation touchpoints:
| Existing file/location | Responsibility | Recommended extension (when scheduled) |
|---|---|---|
| `public/complete-tree-data.json` | Reference catalog | Preserve v1 compatibility; augment with optional stable IDs, typed relationships and dated evidence records |
| `src/components/Wizard.tsx`, `src/lib/wizardScoring.mjs` | Explicit weighted recommendations | Hard incompatibilities, missing-information states, fit explanations and preference sensitivity |
| `src/components/TreeCanvas.tsx`, `src/components/CompareTable.tsx` | Browse/compare | Cross-domain capability and provenance views; comparison by scenario |
| `src/components/ZoomMode.tsx` | Business-to-implementation tracks | Architecture alternatives, constraints, typed dependencies, scale profiles |
| `src/components/EvaluationMode.tsx` | Role assessment | Linked skill prerequisites, competency levels, role evidence and assessment exercises |
| `src/components/CatalogSummary.tsx` | Catalog coverage | Evidence completeness, coverage of real decision tasks, unresolved claims |
| `src/App.tsx` | Application composition | Shared navigation for the six modes without duplicating source data |
| `scripts/validate-data.mjs`, `scripts/validate-wizard.mjs` | Data and scenario validation | Referential integrity, scenario invariants, evidence and ranking tests |
| `docs/ai-source-audit.md` | AI source audit | Extend evidence protocol to non-AI claims |
| `docs/merit/`, Merit concurrency catalog | Separate concurrency workload material | Link as examples only after checking current guarantees |

Keep the current PWA, GitHub Pages deployment and link compatibility. Do not add dependencies or a server simply to represent relationships. Use a versioned, static JSON graph/index if adequate. Existing user flows continue to work during migration.

## Phased roadmap

```mermaid
flowchart TD
    P0["0 · Ship existing MVP / preserve validation"] --> P1["1 · Evidence and stable identity"]
    P1 --> P2["2 · Problem-first comparison"]
    P2 --> P3["3 · Architecture / scale exploration"]
    P2 --> P4["4 · Knowledge and career exploration"]
    P2 --> P5["5 · Value and benchmark models"]
    P3 --> P6["6 · Integrated decision report"]
    P4 --> P6
    P5 --> P6
    P6 --> E["Evaluate against representative decisions"]
```

### Phase 0: avoid scope drift
- Preserve existing shipping requirements (data validation, Wizard scenarios, production build, desktop/mobile smoke test, install/offline/update behaviors, count consistency).
- Add this design baseline to the repo and authorize subsequent work in small increments.
- Prioritize actual use feedback and useful decision scenarios over new topic count. Documentation does not require new code, runtime dependencies or a migration.

Exit criterion: existing app remains functional; implementation tasks explicitly scoped against the north star.

### Phase 1: evidence and stable identity
- Define IDs that survive renamed tools, patterns or labels; aliases and versioned relationships for forks, predecessors and successors.
- Normalize originator vs steward vs current vendor, licenses per version/component, maturity/status, supported platforms.
- Add evidence records with URI, source type, date, claim scope, confidence, review deadline; separate measured, attributed, hypothetical and subjective information.
- Introduce optional metadata in a backward-compatible fashion; verify existing dataset/import behavior before committing to schema migration.
- Add validator checks for required fields, stable uniqueness, edge targets, duplicate aliases and valid links.

Exit criterion: seed records in one vertical slice (orchestration, BI, data storage) have evidence-backed origin, alternatives, and use-case fit; no duplicate records for Facebook/Meta naming or Trino lineage.

### Phase 2: problem-first decision and comparison
- Extend Wizard to handle hard constraints before weighted preferences; evaluate incompatible candidates separately.
- Show what matched, what was ruled out, missing information, alternatives, and advice to validate on actual workload.
- Show category boundaries: scheduling vs computing vs serving, GraphQL vs gRPC, LLM training vs serving, database vs workflow, etc.
- Support scenario-specific criteria (e.g. performance, operational burden, correctness, cost, portability, privacy, license, skills).
- Preserve firstMove and explain how to perform a small proof of fit.

Exit criteria:
- A small local data analysis case may prefer SQLite/DuckDB over distributed infrastructure.
- If recurring ETL is requested, recommend orchestration patterns but distinguish Airflow from Spark as an execution engine.
- A cloud-neutral requirement prevents AWS-only CDK as sole recommendation or flags its constraint incompatibility.
- A deployment with no service-cluster need does not automatically rank Kubernetes first.
- If constraints are missing, show the missing facts instead of an unqualified winner.

### Phase 3: architecture and scale
- Extend Zoom Mode with candidate architecture diagrams, component responsibilities, typed dependencies, arrows and failure points.
- Support multiple size/operating scenarios; don't use invented universal scale thresholds.
- Compare what changes when workload, concurrency, throughput, precision, isolation or budget changes.
- Use the simplest adequate architecture. Explicitly explain when adding a distributed service, GPU runtime or orchestration layer is justified.

Exit criterion: a user can explore a single-service and multi-service architecture for the same need, understand why each component is present, and see where the first one fails under a specified workload.

### Phase 4: knowledge and career
- Attach roles to competencies, technology and knowledge with directional relationships; model use, integrate, operate, extend, build and research separately.
- Include the specialist subset from [premium engineering](premium-engineering.md) plus common application roles.
- Add practical, scoped exercises and evidence rubrics: e.g. a compiler pass with parity tests, a query benchmark with workload context, a simulated robotics task with acceptance criteria.
- Prioritize concrete technical capability over job-title prestige; no salary estimates based solely on inferred aptitude.
- Store dated compensation observations separately from technology quality and engineering merit.

Exit criterion: an explorer of MLIR, Airflow, RocksDB or Triton can navigate to relevant knowledge, engineering responsibilities, exercises and provenance-aware evidence without a universal prestige score.

### Phase 5: economic value and benchmarks
- Add source-aware benchmark cards: workload, hardware, versions, baseline, metrics, uncertainty, results, validation instructions.
- Add editable cost models for license-vs-hosted TCO and capacity/optimization economics; keep assumptions and cost limitations visible.
- Mechanically validate units, daily/annual conversions, rate and percentage semantics, break-even and edge cases.
- Preserve actual vs theoretical cost distinction; do not treat a performance speedup as automatic financial savings.
- Allow users to export inputs and scenario results without requiring a remote account.

Exit criterion: changing workload assumptions updates comparison outcomes and caveats; benchmark results do not appear comparable when hardware or versions differ.

### Phase 6: integrated exploration and editorial workflow
- Connect all six modes via stable links, reuse shared data, enable search/tag filters, graph views and exportable reports.
- A report records problem, constraints, options, recommendation, evidence, alternatives, economics, knowledge and next validation step.
- Keep offline operation and link handling; new data versions are compatible or migrated explicitly.
- Review stale claims regularly; permit contribution by small PRs with validation; avoid reintroducing a flat popularity directory.

Exit criterion: the atlas has become navigable decision support, not simply a denser catalog.

## Acceptance scenarios (initial regression fixtures)

| Scenario | Inputs | Expected behavior | What to guard against |
|---|---|---|---|
| Personal/local analysis | One machine, small data, minimal ops | Local SQL/embedded alternatives | Automatically favoring clusters |
| Enterprise BI | Dashboard users, SQL warehouse, support/privacy constraints | Compare Superset, managed/proprietary BI, TCO | Treating OSS as zero-cost |
| Recurring ETL | Daily DAG, dependencies, failure recovery | Airflow vs Dagster/Prefect; validate downstream compute | Calling workflow engine a database |
| Live event stream | Throughput, state, latency, delivery semantics | Kafka + suitable compute or alternatives | Equating message transport and computation |
| Microservice architecture | Complexity, number of independently deployed services, portability | Compare simple APIs, GraphQL, gRPC, orchestration as needed | Adding all components without justification |
| Local AI | Hardware and memory, model requirements, latency/accuracy | Portable inference or local runtime options | Claiming universal framework performance |
| GPU optimization | Fixed workload, GPU hours, quality, budget | Compare baseline/optimized measurements and capacity assumptions | Confusing throughput increase with cost savings |
| Compiler DSL | Type semantics, target, validation, codegen constraints | LLVM/MLIR vs direct codegen or interpreter; prerequisite map | Treating a compiler backend as a complete language |
| Premium role | Technology selected and role depth | Explain user/integrator/maintainer/developer differences | Prestige or salary guarantees |
| Unknown constraints | Vague goal, no workload/platform info | Ask focused questions, show conditional alternatives | Unqualified recommendation |

Validate examples with `npm run validate:data`, `npm run validate:wizard`, `npm run validate` and `npm run build` when code/data changes. Add a document/link/diagram check to the editorial workflow as appropriate. Current docs-only change does not claim those checks ran.

## Evidence and scoring contract

| Claim type | Example | Display rule |
|---|---|---|
| Primary measured evidence | Reproducible benchmark in a specified workload | Units, date, versions, baseline and method mandatory |
| Attributed report | Airbnb reported a reduction in incident-minutes | Attribution and caveats visible; no independent verification implied |
| Historical fact | Presto originated at Facebook | Origin and steward distinguished |
| Judgment | A compiler role has high technical depth | Label qualitative and explain rubric |
| Hypothetical | 1,000 GPUs at $2.50/GPU-hour | Inputs editable and assumptions disclosed |
| Unknown | No recent comparable benchmark | Display unknown, request evidence |

Keep user preferences separate from technical eligibility. Don't promote a hard disqualification due to weights. If tradeoffs are incomparable, show Pareto candidates and conditions for selecting them. Record source scope, context, and review date.

## Proposed definition of done for any added technology

Before accepting a catalog expansion, ask:
- Which concrete problems and constraints does it help solve?
- Can the user compare it to actual alternatives, including simpler architectures?
- What changed from predecessor technologies or what business need motivated it?
- What roles and knowledge are necessary to use it vs build/extend it?
- What measurable value and failure modes matter?
- Is license/provenance/status accurate and source-backed?
- Does it improve an existing user decision or just increase the row count?

If most answers are missing, keep the record in a research backlog rather than allowing unsupported recommendations.

