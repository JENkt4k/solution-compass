# SolutionCompass — Product North Star
**Design baseline:** 2026-12-27 • **Status:** proposed development direction, not an implementation claim

> SolutionCompass is an engineering decision-support system for navigating a solution space. The technology atlas is its knowledge base; the product is the ability to reason over that knowledge.

The project owner reaffirmed the original intent during the [design dialogue](session-notes-2026-12-27.md): solve problems, understand technology, discover the people and skills behind it, and make defensible decisions across scales. Restore that intent without throwing away the existing MVP.

## The six questions every useful exploration should answer

1. What is the best technology for solving a particular problem **under the stated constraints**?
2. What knowledge is necessary to develop that technology rather than merely use it?
3. Which companies, institutions and communities specialize in it?
4. What engineering roles are responsible for building it?
5. How much value can improvements generate, and how could that value be measured?
6. What alternatives become preferable at different scales, and why?

A catalog answers "what exists." A compass answers "where should I go, why, what will it cost, and what would cause the answer to change?"

```mermaid
flowchart TD
    P["Business problem / desired outcome"] --> R["Requirements and constraints"]
    R --> A["Candidate patterns and architectures"]
    A --> T["Tools, algorithms, runtimes and hardware"]
    A --> K["Prerequisite knowledge and engineering roles"]
    T --> E["Evidence: benchmarks, source authority, maturity, license"]
    K --> E
    E --> D["Compare fit, cost, complexity, risk and scale"]
    D --> F["Recommended first move + explanation"]
    D --> X["Rejected alternatives + reasons"]
    F --> V["Validate in the actual workload"]
    V -->|new evidence| R
    classDef main fill:#0f766e,color:#fff,stroke:#115e59
    class P,F main
```

## Principles
- Fitness to purpose over popularity, prestige or vendor affinity. No tool is universally best.
- Separate a hard incompatibility from a soft preference; report unknowns, do not silently treat them as zero.
- The recommendation must explain why, why not, and when it changes. Small teams should not inherit hyperscale architecture by default.
- Distinguish an original invention, an evolutionary implementation, a fork, an acquisition, foundation stewardship, and ordinary use of a dependency.
- Separate measured data, documented claims, expert judgment and illustrative calculations. Record source, publication/access date, scope, applicable version and confidence.
- Prefer the simplest adequate solution. Consider hand-written code, reusable library, managed service, or design change as appropriate.
- Distinguish knowing how to use technology from knowing how to implement, operate or extend it. Technical depth is not a moral hierarchy or a universal proxy for salary.
- Preserve noncommercial goals: correctness, maintainability, accessibility, privacy, portability, reproducibility and human needs are real constraints.
- Never imply a product or feature has been implemented because it is described in a roadmap.

## Six exploration modes and existing foundation

| Mode | Primary question | Existing hook | Extension |
|---|---|---|---|
| Problem Explorer | How do I solve X? | Tree, Wizard, firstMove, fit and avoid metadata | Constraints, alternatives and scenario-specific fit |
| Technology Explorer | What can X do, and where did it come from? | Compare, scope/impact lenses, references | Provenance, lineage, maturity, licensing, capability links |
| Architecture Explorer | How do components fit? | Zoom Mode | Editable architecture alternatives, component roles and tradeoffs |
| Knowledge Explorer | What do I need to know? | Patterns, snippets, implementation notes | Prerequisites, skills, use/build/operate depth, exercises |
| Career Explorer | Who builds this? | Evaluation Mode | Role-to-technology links, evidence of capability, specialization |
| Value Explorer | What is the economic/technical effect? | Existing setup cost and scale metadata | TCO, capacity models, benchmark context, risk |

```mermaid
flowchart LR
    KB[Versioned evidence-backed knowledge base]
    KB --> P[Problem]
    KB --> T[Technology]
    KB --> A[Architecture]
    KB --> K[Knowledge]
    KB --> C[Career]
    KB --> V[Value]
    P --> D[Explainable decision]
    T --> D
    A --> D
    K --> D
    C --> D
    V --> D
```

## Technology selection changes with workload

Example: "process data." These are illustrative starting points, not thresholds or measured winners.

| Workload / requirement | Candidate | Why | Watch for |
|---|---|---|---|
| Small local datasets | SQLite, DuckDB | Low operational overhead; transactional vs analytical distinction | Concurrent write needs |
| Transactional service | PostgreSQL | Relational correctness and mature tooling | Replication, latency and workload shape |
| Periodic transformation | Airflow, Dagster, Prefect | Dependency-aware scheduled workflows | Orchestration is not a compute engine |
| Distributed batch | Spark | Parallel data processing | Cluster and shuffle overhead |
| Stateful streams | Kafka + Flink | Durable event transport + computation | Semantics, latency and operational burden |
| GPU numerical workload | CUDA, RAPIDS, HIP, SYCL | Massive parallelism | Transfers, supported hardware, numerical precision |
| Specialized deterministic computation | FPGA | Fixed-purpose data paths | Development effort, synthesis, verification |

```mermaid
flowchart TD
    P["Process data"] --> Q{"What dominates the workload?"}
    Q -->|"Small/local"| L["SQLite or DuckDB"]
    Q -->|"Transactions"| R["Relational database"]
    Q -->|"Scheduled jobs"| O["Airflow / Dagster / Prefect"]
    Q -->|"Distributed batch"| S["Spark"]
    Q -->|"Continuous stream"| K["Kafka + Flink"]
    Q -->|"Numerical parallelism"| G["GPU or CPU acceleration"]
    Q -->|"Dedicated deterministic datapath"| F["Evaluate FPGA"]
    L --> V["Benchmark and compare operational cost"]
    R --> V
    O --> V
    S --> V
    K --> V
    G --> V
    F --> V
```

## Example architectural layers

```mermaid
flowchart TD
    UI["UI: React / Angular / Flutter"] --> API["API: REST or GraphQL"]
    API --> S["Service implementation: Go / .NET"]
    S --> RPC["Optional internal RPC: gRPC + Protobuf"]
    S --> DS["Storage / data processing selected for workload"]
    RPC --> D["Deployment: VM / containers / Kubernetes as warranted"]
    DS --> D
    D --> H["Physical servers / cloud / accelerators"]
```

These components are complementary, not all rivals. A small single-service deployment may require neither GraphQL, gRPC nor Kubernetes.

## Proposed knowledge model (conceptual, not a migration)

| Entity | Representative fields |
|---|---|
| Problem | stable ID, desired outcome, use cases, constraints, first move |
| Pattern | stable ID, design intent, applicability, failure modes |
| Technology | stable ID, name/aliases, capability, scope, originator, steward, license/version, maturity, platform support |
| Architecture | components, interfaces, dependencies, deployment assumptions, tradeoffs |
| Capability | what a component achieves; units and validation criterion |
| Knowledge | concept, prerequisites, level, exercises and references |
| Engineering role | work output, required knowledge, build/use/operate distinction, evaluation signals |
| Organization | original projects, adopted projects, acquisitions, communities and dates |
| Benchmark | workload, hardware, versions, baseline, result, units, methodology, date and source |
| Evidence | source URI, kind, date, scope/claim, confidence and contradictions |
| Scenario | requirements, constraints, weights, meaningful alternatives, expected explanations |
| Value model | costs, benefits, assumptions, scenario, sensitivity and validation |

```mermaid
erDiagram
    PROBLEM ||--o{ SCENARIO : contextualized_by
    PROBLEM }o--o{ PATTERN : solved_by
    PATTERN }o--o{ TECHNOLOGY : implemented_by
    ARCHITECTURE }o--o{ TECHNOLOGY : combines
    TECHNOLOGY }o--o{ CAPABILITY : provides
    TECHNOLOGY }o--o{ TECHNOLOGY : competes_or_depends_on
    ORGANIZATION }o--o{ TECHNOLOGY : originates_or_stewards
    ROLE }o--o{ TECHNOLOGY : builds_or_operates
    ROLE }o--o{ KNOWLEDGE : requires
    KNOWLEDGE }o--o{ KNOWLEDGE : prerequisite
    TECHNOLOGY ||--o{ BENCHMARK : evaluated_by
    BENCHMARK }o--o{ EVIDENCE : supported_by
    SCENARIO ||--o{ VALUE_MODEL : compared_using
```

Relationships should be directional and typed (e.g. implements, solves, competesWith, dependsOn, successorTo, forkOf, originatedAt, maintainedBy, requires, evaluates). Store provenance and dates for time-dependent edges rather than collapsing ownership and origin.

A normalized graph can initially be implemented as versioned JSON plus indexes and IDs. Do **not** introduce a graph database merely because the conceptual model is a graph. Preserve static, offline-capable GitHub Pages deployment unless a new requirement justifies a change.

## Recommendation contract

A recommendation should contain:
- Input problem, constraints, assumptions and unknowns.
- Candidate pattern, architecture and tool(s); fit, disqualifying constraints, and relative tradeoffs.
- Evidence, version/date, confidence, and competing options.
- First practical action, expected outcome, failure signals and validation method.
- When the recommendation stops being appropriate.

Use hard constraints first, then transparent weighted preference scores. Example conceptual score: for eligible alternatives, sum the scenario weights multiplied by normalized criterion values, and present uncertainty separately; do not equate a missing benchmark with failure or imply that the result is calibrated. Another defensible approach is to present an unranked Pareto set when priorities are unknown.

## Reading order
1. This document — mission and decision model.
2. [Technology atlas](technology-atlas.md) — initial company and cross-domain inventory, with origins and alternatives.
3. [Premium technology and engineering roles](premium-engineering.md) — roles, knowledge depth, economic leverage and validation.
4. [Implementation roadmap](implementation-roadmap.md) — phased work compatible with current MVP.
5. [Session design record](session-notes-2026-12-27.md) — discussion and rationale.

