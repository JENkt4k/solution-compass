# Technology Atlas — Company contributions and comparative solution space

**Seed snapshot: 2026-12-27.** This is a curated starting inventory, not a complete catalog, a benchmark, or a blanket endorsement. "Best use" is a workload-sensitive hypothesis to verify against requirements. Alternatives are often complementary, and predecessors listed are technologies that existed in the category, not necessarily the company's actual previous implementation. The cited sources support key historical claims; individual seed rows need version-pinned verification before becoming production recommendation records.

## 1. Organizations and strengths

| Organization | Distinctive domain | Signature contributions / lineage |
|---|---|---|
| Airbnb | Analytics, workflow and UI productivity | Airflow, Superset, Lottie, Chronon |
| Google | Distributed computing, languages, cloud, AI | Kubernetes, Go, TensorFlow, Chromium, gRPC |
| Facebook / Meta (one lineage) | UI, databases, APIs and AI | React, GraphQL, RocksDB, PyTorch, Presto |
| Amazon / AWS | Cloud, virtualization, automation, ML | Firecracker, Karpenter, CDK, OpenSearch fork |
| Microsoft | Developer tooling, languages, runtimes, AI | .NET, TypeScript, Code-OSS, ONNX Runtime |
| Netflix | Reliability, deployment, orchestration | Chaos Monkey, Eureka, Spinnaker, Metaflow, Maestro |
| Apple | Languages, operating systems, on-device AI | Swift, WebKit (KHTML-derived), MLX; LLVM contributor |
| NVIDIA | Accelerator computing | CUDA ecosystem, TensorRT, NCCL, CUTLASS |
| AMD / Xilinx | GPU and FPGA computing | ROCm, HIP, RCCL, Vitis, Vivado |
| Intel | CPU and heterogeneous computing | oneAPI, oneDNN, oneTBB, OpenVINO |
| OpenAI | AI and GPU compiler tooling | Triton contributions, Whisper, Gym (historical) |
| IBM / Red Hat | Enterprise infrastructure | Eclipse (IBM origin), Podman, OpenShift, Hyperledger Fabric contributions |
| Sun / Oracle | Languages, virtual machines, runtimes | Java, HotSpot, OpenJDK, GraalVM |
| Uber | Geospatial computation, distributed workflow, tracing | H3, Jaeger, Cadence, deck.gl |
| LinkedIn (Microsoft subsidiary) | Streaming and serving data | Kafka, Samza, Venice |
| Databricks | Distributed data and analytics | Delta Lake, MLflow; Spark academic origins |
| Cloudflare | Edge and networking | Pingora, workerd |
| HashiCorp | Infrastructure lifecycle | Terraform, Vault, Consul, Nomad (check licenses) |
| Twitter / X | Networking, web tooling, stream processing | Finagle, Bootstrap, Heron |
| UC Berkeley | Research computing | Spark, Ray, vLLM origins |
| Khronos Group | Interoperability standards | Vulkan, OpenCL, SYCL, SPIR-V |
| Open Robotics and community | Robotics, simulation | ROS, Gazebo |

Origin, current maintainer, corporate ownership, community stewardship and license are distinct properties. Some ecosystems above are mixed-license or proprietary, not all are open source; e.g. CUDA, Vitis/Vivado and modern HashiCorp BSL releases. Source availability is not equivalent to OSI-compliant licensing. Java/OpenJDK vs Oracle JDK distributions and VS Code binaries vs MIT-licensed Code-OSS also require distinction.

### Visual specialization matrix

Qualitative illustrative assessments of public contributions discussed in the session, **not measured rankings**, hiring aptitude, team quality, market share or profitability. 1 = limited evidence in this seed; 2 = moderate; 3 = strong; 4 = exceptional. Reassess with a documented rubric and more evidence before using any score in recommendations.

| Domain | Airbnb | Google | Meta | AWS | Microsoft | Netflix |
|---|---:|---:|---:|---:|---:|---:|
| Languages | 1 | 4 | 3 | 2 | 4 | 1 |
| Compilers | 1 | 4 | 3 | 2 | 4 | 1 |
| Developer tools | 3 | 4 | 4 | 3 | 4 | 2 |
| Web frameworks | 3 | 4 | 4 | 1 | 3 | 1 |
| Mobile frameworks | 3 | 4 | 4 | 1 | 3 | 1 |
| Cloud infrastructure | 2 | 4 | 3 | 4 | 4 | 4 |
| Distributed systems | 3 | 4 | 4 | 4 | 4 | 4 |
| Databases | 2 | 4 | 4 | 4 | 3 | 2 |
| Data engineering | 4 | 4 | 4 | 3 | 3 | 4 |
| AI frameworks | 2 | 4 | 4 | 3 | 4 | 3 |
| BI | 4 | 3 | 2 | 2 | 3 | 2 |
| Reliability | 2 | 4 | 3 | 4 | 3 | 4 |
| Security tooling | 2 | 4 | 3 | 4 | 4 | 2 |

```mermaid
flowchart TD
    A["Airbnb: analytics/productivity"] --> AF["Airflow: workflow"]
    A --> AS["Superset: BI"]
    A --> AL["Lottie: animation"]
    G["Google: distributed computing"] --> GK["Kubernetes"]
    G --> GG["Go / gRPC"]
    G --> GT["TensorFlow"]
    F["Meta: interfaces and data"] --> FR["React / GraphQL"]
    F --> FD["RocksDB / Presto"]
    F --> FP["PyTorch"]
    W["AWS: infrastructure"] --> WF["Firecracker / Karpenter"]
    W --> WS["OpenSearch"]
    M["Microsoft: tools/runtimes"] --> MT["TypeScript / .NET"]
    M --> MO["ONNX Runtime"]
    N["Netflix: reliability"] --> NC["Chaos Monkey"]
    N --> NW["Spinnaker / Maestro"]
```

Organization directories: [Airbnb](https://airbnb.tech/open-source/), [Google](https://opensource.google/projects), [Meta](https://opensource.fb.com/projects/), [AWS](https://aws.amazon.com/security/opensource/), [Microsoft](https://opensource.microsoft.com/projects/), [Apple](https://opensource.apple.com/projects/).

## 2. Airbnb deep dive: need, predecessor and value

The conversation began by asking why Airbnb wrote these tools, what existed beforehand, whether they were replaced, and what value they supply. Most are substantially improved implementations or integrations of existing concepts, developed as operational needs grew.

| Project | Origin/release | Earlier approaches | Business need and technical contribution | Alternatives / trajectory |
|---|---|---|---|---|
| Apache Airflow | 2014–15 | cron, Chronos, Oozie, Luigi | Reliable Python DAGs, dependencies, retries, scheduling, monitoring; warehouse, experiments, growth | Dagster, Prefect, Argo; active Apache project; managed cloud offerings |
| Apache Superset | 2015–16 | Tableau, QlikView, Pentaho; inspiration from Facebook Scuba | Self-service interactive analytics for Druid, Hive, Presto; dashboarding via SQL engines | Metabase, Tableau, Power BI, Grafana (monitoring emphasis); active Apache project |
| Aerosolve | 2015 | Weka, scikit-learn, MLlib | Interpretable sparse-feature ranking/pricing models | XGBoost, LightGBM, CatBoost; less prominent today |
| Enzyme | 2015 | React TestUtils, Selenium | Component inspection and testing | React Testing Library; effectively legacy for modern React |
| Epoxy Android | 2016 | RecyclerView adapters | Reduce view holder, diffing, layout boilerplate | Jetpack Compose for greenfield native Android; valid for existing views |
| Hypernova | 2016 | Server templates and early React SSR | Shared JavaScript rendering between browser and server | Next.js/modern React SSR; archived Oct 2023, Airbnb stopped using it |
| Lottie | 2017 | Manually coded animations, GIFs, PNG sequences, Bodymovin, Keyframes | Native rendering of imported designer-produced JSON animations; eliminate repeated platform implementation | Rive, dotLottie; active ecosystem, standardization effort |
| Mavericks (MvRx) | 2018 | MVP, MVVM, RxJava | Declarative state management and faster Android development | ViewModel, StateFlow, Compose |
| visx (vx) | 2017–20 | D3, Vega, Highcharts | D3 math with React-controlled DOM; modular chart primitives | Recharts, ECharts, D3; active |
| HorizonCalendar | 2020-era | Native date pickers/calendar views | Customized date ranges and booking interactions | Native calendar UI / other calendar libs |
| Chronon | Open sourced 2024 | Custom batch and online feature pipelines | Define features once, consistent point-in-time training and inference, streaming and low-latency serving | Feast, Tecton, managed feature stores; Stripe co-maintainer |
| Viaduct | 2020 internal, 2025 OSS | REST microservices / GraphQL gateways | Shared global schema, hosted logic in independently owned modules; reduce service dependency complexity | GraphQL federation/gateways; emerging |
| JS/Swift style guides | 2010s | JSLint, JSHint, other conventions | Consistency, reduced review friction | ESLint, Biome, Prettier (formatter is not a full substitute) |
| Skipper | Later project | Custom durable workflows | Embeddable durable execution | Temporal, other durable execution tools |
| StreamAlert / SpinalTap / Polyglot | Additional projects | Custom log/CDC/i18n plumbing | Real-time alerting, change capture, localization | Evaluate current status and domain-specific alternatives |

**Credit:** Maxime Beauchemin started both Airflow and Superset. Superset originated from a three-day 2015 hackathon according to his account; Airflow began in October 2014. Do not assign an individual engineer's achievement to a CEO or infer executive practices caused it.

Airflow example:
```mermaid
flowchart TD
    A["Collect reservations / search events"] --> B["Clean and validate"]
    B --> D["Compute demand"]
    B --> R["Compute revenue"]
    D --> F["Update reports and forecasts"]
    R --> F
```

An orchestrator coordinates work, rather than replacing the compute, database or model layer.

Lottie workflow:
```mermaid
flowchart LR
    D1["Designer"] --> A1["Android reimplementation"]
    D1 --> A2["iOS reimplementation"]
    D1 --> A3["Web reimplementation"]
    D2["Designer"] --> J["Bodymovin JSON animation"]
    J --> R1["Android renderer"]
    J --> R2["iOS renderer"]
    J --> R3["Web renderer"]
```

Chronon addresses offline/online feature skew rather than inventing ML. Viaduct's 2025 announcement reported 8x traffic since 2020, 130+ participating teams, over 1.5M lines of hosted application code, halved incident-minutes and constant operational overhead. These are **company-reported** figures, not audited causal or financial estimates.

### Chronology and causation
| Year | Milestone |
|---|---|
| 2007–08 | Marketplace established |
| 2014 | Airflow started |
| 2015 | Superset and Aerosolve |
| 2017 | Lottie |
| 2019 | $38.0B gross booking value and $4.8B revenue (Airbnb 2020 Form 10-K) |
| 2020 | IPO; Viaduct internal evolution |
| 2024–25 | Chronon and rebuilt Viaduct open sourced |

Engineering innovation is genuine and valuable. The timing suggests many infrastructure projects addressed needs created by successful business growth; it does **not** establish that technology, network effects, funding, or a particular leadership method alone caused success.

Permissive licenses (e.g. Apache-2.0 for Airflow, Superset, native Lottie; MIT for Airbnb JS style guide) allow outside collaboration. Potential enterprise value derives from shared maintenance, integration, recruitment, standardization, reduced duplication and reduced licensing costs. These benefits are not guarantees.

### Airbnb primary sources
- [Airflow official history](https://airflow.apache.org/docs/apache-airflow/2.10.4/project.html), [Airbnb launch](https://medium.com/airbnb-engineering/airflow-a-workflow-management-platform-46318b977fd8).
- [Minerva: Airbnb analytics evolution; prior Chronos use](https://medium.com/airbnb-engineering/how-airbnb-achieved-metric-consistency-at-scale-f23cc53dea70).
- [Superset launch](https://medium.com/airbnb-engineering/caravel-airbnb-s-data-exploration-platform-15a72aa610e5), [Beauchemin's origin account](https://preset.io/blog/2019-10-09-series-a-announcement/), [Apache top-level project announcement](https://news.apache.org/foundation/entry/the-apache-software-foundation-announces70).
- [AWS Managed Airflow pricing](https://aws.amazon.com/managed-workflows-for-apache-airflow/pricing/), [Google managed Airflow](https://cloud.google.com/blog/products/data-analytics/managed-apache-airflow-scaling-data-and-ai-workloads).
- [Lottie](https://airbnb.tech/opensource/lottie/), [Lottie introduction](https://medium.com/airbnb-engineering/introducing-lottie-4ff4a0afac0e), [Linux Foundation standardization initiative](https://www.linuxfoundation.org/press/announcing-lottie-animation-community).
- [Chronon launch](https://airbnb.tech/data/chronon-airbnbs-ml-feature-platform-is-now-open-source/), [project documentation](https://docs.chronon.ai/getting_started/Introduction.html).
- [Viaduct history](https://viaduct.airbnb.tech/about/), [2025 report](https://viaduct.airbnb.tech/blog/2025/09/15/viaduct-five-years-on-modernizing-the-data-oriented-service-mesh/).
- [Aerosolve](https://github.com/airbnb/aerosolve), [Epoxy](https://github.com/airbnb/epoxy), [Mavericks](https://github.com/airbnb/mavericks), [visx](https://github.com/airbnb/visx), [HorizonCalendar](https://airbnb.tech/opensource/horizoncalendar/), [JS guide](https://github.com/airbnb/javascript).
- [Archived Hypernova](https://github.com/airbnb/hypernova), [Enzyme React 18 support issue](https://github.com/enzymejs/enzyme/issues/2556), [Sentry migration](https://sentry-blog.sentry.dev/sentrys-frontend-tests-migrating-from-enzyme-to-react-testing-library-engineering/).
- [Airbnb 2020 Form 10-K](https://www.sec.gov/Archives/edgar/data/1559720/000155972021000010/airbnb-10k.htm).

## 3. Comparative matrices

### Languages, compilers and developer tools

| Technology | Origin | Purpose | Earlier/alternative | Candidate best use |
|---|---|---|---|---|
| Go | Google | Compiled concurrency | C++, Java, Rust | Network services, CLI, cloud |
| Dart | Google | General-purpose language | JS, Kotlin | Flutter |
| V8 | Google | JS execution engine | SpiderMonkey, JavaScriptCore | Dynamic language runtime |
| Bazel | Google | Incremental reproducible build | Make, CMake, Gradle | Large multilingual codebases |
| MLIR | Google-originated, LLVM community | Extensible multilevel IR | LLVM/custom IR | DSL, tensor and accelerator compilers |
| TypeScript | Microsoft | Static checking for JavaScript | JS, Flow | Web maintainability |
| C#/.NET | Microsoft | Language/runtime ecosystem | JVM, C++ | Enterprise and cross-platform services |
| Roslyn | Microsoft | Compiler platform | Opaque compilers | Code analysis/tooling |
| Code-OSS / VS Code | Microsoft | Extensible editor ecosystem | Eclipse, Atom, Sublime | Software development (binary vs source licensing) |
| Flow | Facebook | JS static checking | TypeScript | Existing Flow codebases |
| Hack / HHVM | Facebook | Typed PHP-derived language/runtime | PHP, JVM | Existing Hack applications |
| Buck / Buck2 | Meta | Large-scale builds | Bazel, Make, Gradle | Monorepos |

Sources: [Google projects](https://opensource.google/projects), [.NET OSS](https://dotnet.microsoft.com/en-us/platform/open-source), [TypeScript](https://github.com/microsoft/TypeScript), [MLIR](https://mlir.llvm.org/).

### Frontend, mobile and UI

| Technology | Origin | Purpose | Alternative | Candidate best use |
|---|---|---|---|---|
| React | Facebook | Declarative components | Vue, Svelte | Interactive web |
| Angular | Google | Full web framework | React, Vue | Structured enterprise apps |
| Flutter | Google | Cross-platform rendering | React Native, MAUI | Custom multiplatform UI |
| React Native | Facebook | Native UI via JS | Flutter, Kotlin, Swift | React teams' mobile apps |
| Jetpack Compose | Google | Declarative Android UI | XML, Epoxy | Native Android |
| Blazor | Microsoft | C# web UI | React, Angular | .NET ecosystem |
| .NET MAUI | Microsoft | Cross-platform native apps | Flutter, React Native | C# multiplatform |
| Lottie | Airbnb | Vector animation | Rive, SVG, GIF | Designer-authored motion |
| visx | Airbnb | Charting primitives | D3, Recharts | Custom visualization |
| Epoxy | Airbnb | RecyclerView layouts | Compose | Existing views |
| HorizonCalendar | Airbnb | iOS calendar | Native pickers | Booking/scheduling |

### Cloud, distributed systems and interfaces

| Technology | Origin | Purpose | Alternative | Candidate best use |
|---|---|---|---|---|
| Kubernetes | Google | Container orchestration | Nomad, Docker Swarm | Multi-service cluster operations |
| Firecracker | AWS | Lightweight hardware-backed virtualization | QEMU, Cloud Hypervisor | Isolated/serverless execution |
| Karpenter | AWS | Elastic K8s nodes | Cluster Autoscaler | Cloud capacity |
| Bottlerocket | AWS | Container host Linux | Flatcar, Talos | Minimal hosts |
| AWS CDK | AWS | Infrastructure as code | OpenTofu, Pulumi | AWS resources |
| Dapr | Microsoft-originated | Distributed app runtime | Custom messaging/service infra | Event-driven services |
| Orleans | Microsoft | Virtual actor model | Akka, Erlang/OTP | Stateful distributed applications |
| Spinnaker | Netflix | Multicloud deployment | Argo CD, Flux | Complex delivery |
| Titus | Netflix | Container platform | Kubernetes, ECS | Specialized AWS containers |
| Eureka | Netflix | Service discovery | Consul, K8s Services | Spring Cloud estates |
| gRPC | Google | Typed RPC | REST, Thrift | Internal communications |
| Protobuf | Google | Binary serialization | JSON, Avro, FlatBuffers | Typed messages |
| GraphQL | Facebook | Query API/schema | REST, OData | Client-driven data retrieval |
| Viaduct | Airbnb | Composable GraphQL runtime | Apollo Federation | Shared data schema across teams |

Sources: [gRPC launch](https://developers.googleblog.com/en/introducing-grpc-a-new-open-source-http2-rpc-framework/), [GraphQL history](https://graphql.org/community/foundation/), [Karpenter](https://aws.amazon.com/blogs/aws/introducing-karpenter-an-open-source-high-performance-kubernetes-cluster-autoscaler/), [CDK](https://aws.amazon.com/cdk/faqs/), [Dapr and .NET](https://opensource.microsoft.com/projects/), [Titus](https://netflix.github.io/titus/), [Spinnaker](https://spinnaker.io/), [Eureka](https://github.com/Netflix/eureka).

### Databases, data engineering, analytics and search

| Technology | Origin | Purpose | Alternative | Candidate best use |
|---|---|---|---|---|
| Airflow | Airbnb | Data orchestrator | Dagster, Prefect | Scheduled ETL |
| Superset | Airbnb | BI dashboards | Metabase, Power BI | Self-hosted BI |
| Cassandra | Facebook | Distributed NoSQL | ScyllaDB, DynamoDB | Highly available writes |
| Hive | Facebook | SQL on data warehouses | Spark SQL, Trino | Existing Hadoop |
| Presto | Facebook | Distributed SQL | Trino, Spark SQL | Interactive analytics |
| RocksDB | Facebook, LevelDB-derived | Embedded persistent KV | LevelDB, LMDB | High-performance local storage |
| LevelDB | Google | Embedded KV | RocksDB, LMDB | Local persistence |
| Apache Beam | Google-originated | Batch/stream programming model | Spark/Flink APIs | Portable processing pipelines |
| OpenSearch | AWS-initiated fork | Search/log analytics | Elasticsearch, Solr | Text, logs, vector search |
| Chronon | Airbnb | ML feature pipelines | Feast, Tecton | Training/serving consistency |
| Maestro | Netflix | High-volume orchestration | Airflow, Dagster | Large data/ML workflows |
| FAISS | Facebook AI | Similarity search | HNSWlib, Qdrant, Milvus | Vector retrieval |
| Kafka | LinkedIn | Durable event streaming | Pulsar, RabbitMQ (different semantics) | Event backbone |
| Samza / Venice | LinkedIn | Stream processing / derived data serving | Flink / other KV stores | Streaming and serving |
| Spark | UC Berkeley; Databricks founding team | Distributed compute | Flink, DuckDB (local) | Parallel batch/analytics |
| Delta Lake | Databricks | Data lake table management | Iceberg, Hudi | Lakehouse storage |
| Flink | Academic/community | Stateful stream processing | Spark Structured Streaming | Low-latency stateful data |
| PostgreSQL | UC Berkeley-derived | Relational database | MySQL, SQL Server | Transactional SQL |
| DuckDB | CWI-originated | Embedded analytical SQL | SQLite (different workload), Polars | Local analytics |

```mermaid
flowchart LR
    L["LevelDB — Google"] -->|"builds on"| R["RocksDB — Facebook"]
    P["Presto — Facebook"] --> D["PrestoDB"]
    P -->|"community fork"| T["PrestoSQL / Trino"]
    E["Elasticsearch + Kibana 7.10.2"] -->|"AWS-initiated fork"| O["OpenSearch + Dashboards"]
    C["Uber Cadence"] -->|"fork"| TE["Temporal"]
```

Sources: [RocksDB launch](https://engineering.fb.com/2013/11/21/core-infra/under-the-hood-building-and-open-sourcing-rocksdb/), [Presto and RocksDB at Facebook](https://engineering.fb.com/2013/12/20/web/2013-a-year-of-open-source-at-facebook/), [Trino origin](https://trino.io/blog/2020/12/27/announcing-trino.html), [OpenSearch history](https://opensearch.org/About/), [LinkedIn streaming/Kafka](https://engineering.linkedin.com/teams/data/data-infrastructure/streams-streams-processing), [Maestro](https://github.com/Netflix/maestro), [Databricks OSS](https://www.databricks.com/product/open-source).

### AI and ML

| Technology | Origin | Purpose | Alternative | Candidate best use |
|---|---|---|---|---|
| PyTorch | Facebook AI | Deep learning | JAX, TensorFlow | General training |
| TensorFlow | Google | ML framework | PyTorch, JAX | Established ML production |
| JAX | Google | Numerical autodiff | NumPy, PyTorch | Research/accelerated mathematics |
| XLA / OpenXLA | Google-originated | Tensor compiler | TorchInductor, TVM | Accelerator optimization |
| ONNX | Microsoft/Facebook | Model interchange | Native formats | Portability |
| ONNX Runtime | Microsoft | Optimized model runtime | TensorRT, OpenVINO | Cross-platform inference |
| ML.NET | Microsoft | ML for C# | scikit-learn, Weka | .NET ML |
| Semantic Kernel | Microsoft | AI integration | LangChain, custom | Enterprise AI orchestration |
| Metaflow | Netflix | ML workflows | Kubeflow, MLflow | Prototype-to-production |
| MLflow | Databricks | Experiment and lifecycle management | Weights & Biases, Metaflow (different emphasis) | Experiment tracking |
| GluonTS | Amazon | Probabilistic forecasts | Darts, StatsForecast | Demand forecasting |
| Aerosolve | Airbnb | Interpretable ML | XGBoost, LightGBM | Existing ranking/pricing |

Sources: [PyTorch Foundation](https://pytorch.org/blog/join-pytorch/), [TensorFlow](https://opensource.google/projects/tensorflow), [ONNX Runtime](https://onnxruntime.ai/docs/), [ML.NET](https://github.com/dotnet/machinelearning), [Metaflow](https://github.com/Netflix/metaflow), [GluonTS](https://github.com/awslabs/gluonts).

### Testing, reliability, security and durable workflows

| Technology | Origin | Purpose | Modern alternatives / best fit |
|---|---|---|---|
| Playwright | Microsoft | Browser tests/automation | Selenium, Cypress; new cross-browser tests |
| Puppeteer | Google | Browser automation | Playwright; Chromium-centric or supported browser tooling |
| Jest | Facebook | JS unit testing | Vitest; existing test ecosystems |
| Enzyme | Airbnb | React component testing | React Testing Library; legacy |
| Chaos Monkey | Netflix | Failure resilience experiments | Chaos Mesh, LitmusChaos; authorized controlled environments |
| Hystrix | Netflix | Fault isolation | Resilience4j; maintenance mode |
| Conductor | Netflix | Durable service orchestration | Temporal, maintained forks; original repo archived Dec 2023 |
| Cedar | AWS | Access control policy | OPA/Rego; fine-grained policy |
| Kani | AWS | Rust verification | Prusti/Creusot; correctness research |
| OSS-Fuzz | Google | Continuous fuzz testing | AFL++, other fuzz infrastructure; authorized robustness tests |
| Jaeger | Uber | Distributed tracing | OpenTelemetry-based stacks; observability |
| Cadence | Uber | Durable workflows | Temporal (fork); long-running business processes |

Sources: [Playwright](https://github.com/microsoft/playwright), [Chaos Monkey](https://github.com/Netflix/chaosmonkey), [Hystrix status](https://github.com/Netflix/Hystrix), [Conductor archive](https://github.com/Netflix/conductor), [Cadence](https://github.com/cadence-workflow), [Temporal](https://github.com/temporalio/temporal), [Uber projects](https://www.uber.com/us/en/blog/2017-open-source/).

## 4. A starting short list, not a universal stack

| Requirement | Candidate default under stated conditions |
|---|---|
| Interactive web | React + TypeScript |
| Structured enterprise web | Angular + ASP.NET Core |
| Custom multiplatform UI | Flutter |
| Backend | Go or .NET |
| Typed internal service APIs | gRPC + Protobuf |
| Stateful actors | Orleans |
| Cluster orchestration | Kubernetes (only when justified) |
| Data pipelines | Airflow |
| Self-hosted BI | Superset |
| Embedded KV | RocksDB |
| Federated SQL | Trino |
| Search | OpenSearch |
| AI training | PyTorch |
| Portable AI inference | ONNX Runtime |
| Browser tests | Playwright |
| Designer motion | Lottie |
| Specialized optimizing compiler | LLVM / MLIR |
| Large codebase build | Bazel / Buck2 |

## 5. Innovation versus economic value

Use categories such as foundational architecture, engineering optimization, integration, reuse, standardization, and fork/continuation—not a single prestige score. MLIR, GPU kernels, language runtimes and virtual machines represent deep systems work; GraphQL, React, TypeScript, Airflow and Lottie address different application and platform concerns. Superset integrates established BI ideas; OpenSearch evolved from an existing engine. All can create substantial economic value.

See [premium technologies and roles](premium-engineering.md) for the specialist layer; [north star](README.md) for the actual decision objective. Additional organizations warrant deeper source audits before adding individual data to the application.

