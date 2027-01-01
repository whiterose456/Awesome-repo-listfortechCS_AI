# Advanced Tech & Research Repository Additions

A complementary collection for exploring implementation details, research-grade systems, and less surface-level engineering topics.

## AI Infrastructure, Model Internals & Inference Engineering

| Resource | Focus | Why It Matters |
|---|---|---|
| [vLLM](https://github.com/vllm-project/vllm) | High-throughput LLM serving | Study continuous batching, KV-cache management, and production inference. |
| [SGLang](https://github.com/sgl-project/sglang) | Structured LLM execution | Explore efficient execution of complex LLM programs and serving workloads. |
| [llama.cpp](https://github.com/ggml-org/llama.cpp) | Local inference and quantization | Learn how models run efficiently on local hardware. |
| [TensorRT-LLM](https://github.com/NVIDIA/TensorRT-LLM) | GPU inference optimization | Explore performance engineering for GPU inference. |
| [DeepSpeed](https://github.com/microsoft/DeepSpeed) | Distributed training | Learn memory-efficient training and scaling techniques. |
| [Megatron-LM](https://github.com/NVIDIA/Megatron-LM) | Large-scale model training | Understand tensor, pipeline, and distributed parallelism. |
| [MLC LLM](https://github.com/mlc-ai/mlc-llm) | Model deployment | Study cross-platform compilation and model deployment. |
| [TransformerLens](https://github.com/TransformerLensOrg/TransformerLens) | Mechanistic interpretability | Inspect transformer computations and investigate circuits. |
| [nanoGPT](https://github.com/karpathy/nanoGPT) | Minimal GPT implementation | Build intuition by training and inspecting a compact GPT. |
| [llm.c](https://github.com/karpathy/llm.c) | LLM training in C | Explore low-level GPT training implementations. |

## Autonomous Agents & Agent Architectures

| Resource | Focus | Why It Matters |
|---|---|---|
| [OpenHands](https://github.com/All-Hands-AI/OpenHands) | Software development agents | Study agents interacting with real development environments. |
| [SWE-agent](https://github.com/SWE-agent/SWE-agent) | Autonomous software engineering | Explore agents navigating codebases and resolving issues. |
| [AutoGen](https://github.com/microsoft/autogen) | Multi-agent systems | Examine communication and coordination patterns. |
| [CrewAI](https://github.com/crewAIInc/crewAI) | Agent orchestration | Explore role-based agent workflows. |
| [Browser Use](https://github.com/browser-use/browser-use) | Browser automation agents | Connect reasoning models to browser environments. |
| [AgentScope](https://github.com/agentscope-ai/agentscope) | Agent development and simulation | Study scalable agent environments and interactions. |
| [CAMEL](https://github.com/camel-ai/camel) | Agent research framework | Investigate task decomposition and multi-agent experimentation. |
| [Voyager](https://github.com/MineDojo/Voyager) | Lifelong embodied agents | Explore skill discovery, memory, and iterative exploration. |
| [Mem0](https://github.com/mem0ai/mem0) | AI memory | Study persistent memory and personalization systems. |
| [AI Town](https://github.com/a16z-infra/ai-town) | Agent simulation | Experiment with interaction and emergent behavior. |

## Security Research, Reverse Engineering & Exploit Development

| Resource | Focus | Why It Matters |
|---|---|---|
| [ProjectDiscovery](https://github.com/projectdiscovery) | Security automation | Explore reconnaissance and security testing tools. |
| [PayloadsAllTheThings](https://github.com/swisskyrepo/PayloadsAllTheThings) | Security testing knowledge | Reference testing techniques and attack surfaces. |
| [pwn.college](https://pwn.college/) | Hands-on security education | Practice systems security and exploitation concepts in labs. |
| [Ghidra](https://github.com/NationalSecurityAgency/ghidra) | Reverse engineering | Analyze binaries and compiled program behavior. |
| [Frida](https://github.com/frida/frida) | Dynamic instrumentation | Inspect program behavior at runtime. |
| [Cutter](https://github.com/rizinorg/cutter) | Reverse engineering | Explore binaries in a visual reverse-engineering environment. |
| [MITRE ATT&CK](https://attack.mitre.org/) | Adversary behavior | Map real-world tactics and techniques. |
| [OWASP Juice Shop](https://github.com/juice-shop/juice-shop) | Web security practice | Test against an intentionally vulnerable application. |
| [OSS-Fuzz](https://github.com/google/oss-fuzz) | Fuzz testing | Learn continuous fuzzing and vulnerability discovery. |
| [AFL++](https://github.com/AFLplusplus/AFLplusplus) | Coverage-guided fuzzing | Explore modern fuzzing techniques. |

## Distributed Systems, Databases & Backend Internals

| Resource | Focus | Why It Matters |
|---|---|---|
| [CMU Database Group](https://github.com/cmu-db) | Database research | Explore database implementations and research projects. |
| [MIT 6.5840](https://pdos.csail.mit.edu/6.5840/) | Distributed systems | Learn replication, consensus, and fault tolerance. |
| [etcd](https://github.com/etcd-io/etcd) | Distributed key-value store | Study consensus-backed storage and coordination. |
| [CockroachDB](https://github.com/cockroachdb/cockroach) | Distributed SQL | Explore distributed transactions and resilience. |
| [DuckDB](https://github.com/duckdb/duckdb) | Analytical database | Understand columnar execution and analytical query processing. |
| [Redis](https://github.com/redis/redis) | In-memory data structures | Study caching and server internals. |
| [TiDB](https://github.com/pingcap/tidb) | Distributed database | Explore horizontal scaling and distributed SQL. |
| [Materialize](https://github.com/MaterializeInc/materialize) | Streaming database | Understand incremental computation and streaming. |
| [Temporal](https://github.com/temporalio/temporal) | Durable workflows | Build workflows that survive failures and interruptions. |
| [OpenTelemetry](https://github.com/open-telemetry) | Observability | Trace and measure distributed systems. |

## Robotics, Simulation & Embodied AI

| Resource | Focus | Why It Matters |
|---|---|---|
| [ROS 2](https://github.com/ros2) | Robotics middleware | Learn the communication and software architecture of robotics systems. |
| [MuJoCo](https://github.com/google-deepmind/mujoco) | Physics simulation | Experiment with control, dynamics, and simulated robots. |
| [Isaac Lab](https://github.com/isaac-sim/IsaacLab) | Robot learning simulation | Explore GPU-accelerated simulation and reinforcement learning workflows. |
| [LeRobot](https://github.com/huggingface/lerobot) | Open-source robot learning | Investigate datasets, policies, and practical robot learning. |
| [OpenVLA](https://github.com/openvla/openvla) | Vision-language-action models | Explore models that connect visual observations and language to robot actions. |
| [PyBullet](https://github.com/bulletphysics/bullet3) | Physics and robotics simulation | Prototype robot dynamics and interactions. |

## Scientific Computing & AI for Science

| Resource | Focus | Why It Matters |
|---|---|---|
| [JAX](https://github.com/jax-ml/jax) | Differentiable and accelerated computing | Explore composable transformations, compilation, and accelerator computation. |
| [Julia](https://github.com/JuliaLang/julia) | Scientific programming language | Study high-performance numerical computing with a high-level workflow. |
| [Project Jupyter](https://github.com/jupyter) | Interactive scientific computing | Build reproducible computational experiments. |
| [DeepChem](https://github.com/deepchem/deepchem) | ML for chemistry and biology | Explore molecular machine learning and scientific datasets. |
| [OpenMM](https://github.com/openmm/openmm) | Molecular simulation | Study molecular dynamics and scientific simulation. |
| [PennyLane](https://github.com/PennyLaneAI/pennylane) | Quantum machine learning | Experiment with differentiable quantum computing. |
| [Brian2](https://github.com/brian-team/brian2) | Computational neuroscience | Simulate neural dynamics and models. |
| [SciPy](https://github.com/scipy/scipy) | Scientific algorithms | Explore numerical methods, optimization, and scientific tools. |

## Quantitative Finance & Computational Markets

| Resource | Focus | Why It Matters |
|---|---|---|
| [Qlib](https://github.com/microsoft/qlib) | Quantitative investment research | Explore ML-based research pipelines and financial data workflows. |
| [Lean](https://github.com/QuantConnect/Lean) | Algorithmic trading engine | Study backtesting and live-trading architecture. |
| [vectorbt](https://github.com/polakowo/vectorbt) | Quantitative research | Prototype and analyze strategy ideas at scale. |
| [Backtrader](https://github.com/mementum/backtrader) | Backtesting | Learn event-driven strategy research. |
| [FinRL](https://github.com/AI4Finance-Foundation/FinRL) | Reinforcement learning in finance | Explore RL-based financial environments and experiments. |
| [QuantLib](https://github.com/lballabio/QuantLib) | Quantitative finance library | Study pricing, risk, and numerical finance implementations. |

## How to Explore These Repositories

- **Read the architecture before the code:** start with the README, docs, and project diagrams.
- **Trace one concrete execution path:** follow an input through the system to its output.
- **Run a small experiment:** reproduce one feature or benchmark before attempting a large deployment.
- **Read tests:** tests often reveal intended behavior, edge cases, and assumptions.
- **Compare implementations:** use two projects addressing the same problem to understand design trade-offs.
- **Check activity and license:** verify maintenance, releases, issues, and license before adopting a project.

These are discovery starting points—not endorsements or a guarantee that every project is actively maintained. Check each project's current activity, documentation, license, and suitability before using it.


## LLM Evaluation, Observability & Data Quality

| Resource | Focus | Why It Matters |
|---|---|---|
| [EleutherAI LM Evaluation Harness](https://github.com/EleutherAI/lm-evaluation-harness) | Language-model benchmarking | Run reproducible evaluations across models and benchmark tasks. |
| [Inspect AI](https://github.com/UKGovernmentBEIS/inspect_ai) | Agent and LLM evaluations | Define tasks, solvers, and scorers for systematic evaluations, including tool-use scenarios. |
| [Arize Phoenix](https://github.com/Arize-ai/phoenix) | LLM tracing and evaluation | Trace retrieval and generation, inspect failures, and evaluate experiments. |
| [Langfuse](https://github.com/langfuse/langfuse) | LLM observability | Track traces, prompts, costs, latency, and evaluation signals in LLM applications. |
| [DeepEval](https://github.com/confident-ai/deepeval) | LLM testing | Create repeatable tests for faithfulness, relevance, and task-specific behavior. |
| [Giskard](https://github.com/Giskard-AI/giskard) | AI model testing | Probe model quality, robustness, and potential vulnerabilities. |
| [Great Expectations](https://github.com/great-expectations/great_expectations) | Data validation | Define and test assumptions about datasets before they enter a pipeline. |

## AI Security, Red Teaming & Guardrails

| Resource | Focus | Why It Matters |
|---|---|---|
| [garak](https://github.com/NVIDIA/garak) | LLM vulnerability scanning | Probe language models for common failure and security patterns. |
| [PyRIT](https://github.com/Azure/PyRIT) | Generative AI red teaming | Structure multi-step adversarial testing of generative AI systems. |
| [LLM Guard](https://github.com/protectai/llm-guard) | Input/output security | Inspect and sanitize prompts and model outputs with configurable scanners. |
| [ModelScan](https://github.com/protectai/modelscan) | ML model artifact security | Scan serialized model files for potentially unsafe code execution risks. |
| [Rebuff](https://github.com/protectai/rebuff) | Prompt-injection defense research | Explore layered prompt-injection detection approaches; treat it as a research reference and verify maintenance before adoption. |

## ML Platforms, Data Pipelines & Deployment

| Resource | Focus | Why It Matters |
|---|---|---|
| [Ray](https://github.com/ray-project/ray) | Distributed Python and ML workloads | Scale data processing, model training, and serving across machines. |
| [MLflow](https://github.com/mlflow/mlflow) | ML lifecycle management | Track experiments, package models, and manage deployment workflows. |
| [BentoML](https://github.com/bentoml/BentoML) | Model serving | Package models and build production inference services. |
| [Feast](https://github.com/feast-dev/feast) | Feature stores | Understand how training and serving features can be managed consistently. |
| [Dagster](https://github.com/dagster-io/dagster) | Data orchestration | Build observable, testable data and ML pipelines. |
| [DVC](https://github.com/iterative/dvc) | Data and experiment versioning | Version datasets and reproduce ML experiments alongside Git. |
| [Airflow](https://github.com/apache/airflow) | Workflow orchestration | Schedule, monitor, and maintain batch data workflows. |

## Compilers, GPU Kernels & Model Optimization

| Resource | Focus | Why It Matters |
|---|---|---|
| [Triton](https://github.com/triton-lang/triton) | GPU programming | Write and optimize custom GPU kernels without starting with CUDA C++. |
| [Apache TVM](https://github.com/apache/tvm) | ML compiler stack | Study compilation and optimization of models across hardware targets. |
| [MLIR](https://github.com/llvm/llvm-project/tree/main/mlir) | Compiler infrastructure | Understand reusable compiler representations and optimization passes. |
| [tinygrad](https://github.com/tinygrad/tinygrad) | Minimal deep-learning framework | Explore a compact implementation of tensor operations and accelerator backends. |
| [Apache Arrow](https://github.com/apache/arrow) | Columnar data interchange | Learn efficient in-memory data representation across languages and systems. |

## How to Choose What to Study

| If you want to understand... | Start with | Then compare |
|---|---|---|
| Why an LLM answer is wrong | Inspect AI or DeepEval | Phoenix or Langfuse |
| How to secure an agent | garak or PyRIT | LLM Guard and ModelScan |
| How ML reaches production | MLflow | BentoML, Ray, and Feast |
| How inference gets faster | Triton | TVM and vLLM |
| How reliable data pipelines work | Dagster | Airflow and Great Expectations |

**Practical exercise:** choose one category, select two projects, and implement the same small task with both. Compare setup complexity, architecture, observability, failure handling, performance, and maintenance activity. This produces more useful engineering knowledge than collecting stars or following tutorials alone.


## AI Coding Agents, Harness Engineering & Developer Workflows

| Resource | Focus | Why It Matters |
|---|---|---|
| [Aider](https://github.com/Aider-AI/aider) | AI pair programming in real codebases | Study repository-aware editing, change management, and automated test integration. |
| [Cline](https://github.com/cline/cline) | Tool-using coding agent | Explore how an agent interacts with files, terminals, browsers, and user approvals. |
| [Continue](https://github.com/continuedev/continue) | Open-source AI coding assistant | Examine customizable coding workflows and model integrations. |
| [SWE-bench](https://github.com/SWE-bench/SWE-bench) | Real-world software engineering benchmark | Evaluate whether agents can resolve actual GitHub issues rather than toy coding tasks. |
| [OpenAI Codex](https://github.com/openai/codex) | Coding agent and execution environment | Inspect an open-source coding-agent implementation and its interaction with development tools. |
| [Model Context Protocol](https://github.com/modelcontextprotocol) | Tool and context integration standard | Understand how AI applications connect to external tools and data sources. |

## Data Engineering, Streaming & Feature Infrastructure

| Resource | Focus | Why It Matters |
|---|---|---|
| [dbt Core](https://github.com/dbt-labs/dbt-core) | Analytics engineering | Learn how SQL transformations are tested, documented, and organized into dependable data models. |
| [dlt](https://github.com/dlt-hub/dlt) | Python data loading pipelines | Build repeatable ingestion pipelines from APIs, files, and databases. |
| [Apache Kafka](https://github.com/apache/kafka) | Distributed event streaming | Study event-driven architectures, partitions, replication, and stream processing. |
| [Redpanda](https://github.com/redpanda-data/redpanda) | Kafka-compatible streaming platform | Compare a modern streaming architecture and its operational trade-offs. |
| [Bytewax](https://github.com/bytewax/bytewax) | Stateful stream processing in Python | Experiment with real-time dataflow pipelines using Python. |
| [Polars](https://github.com/pola-rs/polars) | Fast DataFrame engine | Explore query optimization and efficient columnar data processing. |

## Formal Methods, Program Analysis & Reliability

| Resource | Focus | Why It Matters |
|---|---|---|
| [TLA+](https://github.com/tlaplus/tlaplus) | Specification and model checking | Reason about concurrency, distributed protocols, and system behavior before implementation. |
| [Lean 4](https://github.com/leanprover/lean4) | Theorem proving and programming language | Explore proof assistants and machine-checked mathematical reasoning. |
| [Dafny](https://github.com/dafny-lang/dafny) | Program verification | Specify program behavior and verify correctness properties. |
| [Hypothesis](https://github.com/HypothesisWorks/hypothesis) | Property-based testing | Generate edge cases automatically instead of relying only on hand-written examples. |
| [Semgrep](https://github.com/semgrep/semgrep) | Static analysis | Write rules to detect insecure or incorrect code patterns across large codebases. |
| [CodeQL](https://github.com/github/codeql) | Semantic code analysis | Query code as data to discover vulnerability patterns and complex data flows. |

## How to Get More Value from This Collection

A repository is most useful when it becomes a small investigation, not just a bookmark. For each project, try to answer:

1. **Problem:** What limitation or engineering problem motivated the project?
2. **Architecture:** What are its main components, and how do they communicate?
3. **Critical path:** Can you trace one request, event, or data item through the code?
4. **Trade-offs:** What does the design optimize, and what does it make harder?
5. **Experiment:** Can you reproduce one benchmark, test, or small feature locally?

Prefer primary documentation and source code over summaries. Check each project's maintenance status, license, security posture, and compatibility before adopting it.


## Production AI Features & Application Integration

These projects help turn an AI capability into a service that an existing product can call, operate, monitor, and evolve. This layer sits between model/agent experimentation and a dependable production feature.

| Resource | Focus | Why It Matters |
|---|---|---|
| [FastAPI](https://github.com/fastapi/fastapi) | Python API services | Build typed HTTP endpoints that expose AI capabilities to web and mobile applications. |
| [Pydantic](https://github.com/pydantic/pydantic) | Data validation and schemas | Define strict request/response contracts and validate structured model outputs at service boundaries. |
| [SQLAlchemy](https://github.com/sqlalchemy/sqlalchemy) | Database access and ORM | Build maintainable persistence layers for users, conversations, jobs, and application data. |
| [Alembic](https://github.com/sqlalchemy/alembic) | Database migrations | Evolve production database schemas safely as a feature changes. |
| [LiteLLM](https://github.com/BerriAI/litellm) | LLM gateway and provider routing | Put a consistent interface in front of multiple model providers; explore routing, budgets, retries, and fallbacks. |
| [Instructor](https://github.com/567-labs/instructor) | Structured LLM outputs | Turn model responses into validated typed objects, with retries when outputs do not match the schema. |
| [Celery](https://github.com/celery/celery) | Background task processing | Move slow or long-running AI jobs out of synchronous web requests and process them through workers. |
| [Testcontainers](https://github.com/testcontainers/testcontainers-python) | Integration testing | Run real dependencies such as PostgreSQL and Redis in disposable containers during tests. |
| [Schemathesis](https://github.com/schemathesis/schemathesis) | API contract testing | Generate tests from an OpenAPI schema to find edge cases and contract violations. |
| [Pact](https://github.com/pact-foundation/pact-python) | Consumer-driven contract testing | Check that frontend/backend or service-to-service API expectations remain compatible. |
| [Unleash](https://github.com/Unleash/unleash) | Feature flags | Release an AI feature gradually, target cohorts, and disable it quickly without redeploying. |
| [Prometheus](https://github.com/prometheus/prometheus) | Metrics and alerting | Measure request rates, errors, latency, queue health, and service-level behavior. |
| [Grafana](https://github.com/grafana/grafana) | Dashboards and observability | Turn service and model metrics into dashboards that help engineers investigate production issues. |

**Typical integration pattern:** frontend → versioned API endpoint → application/service layer → AI orchestration and model gateway → internal tools and databases → validated response. Keep the API contract stable even if the underlying model, prompt, retrieval strategy, or agent framework changes.

**Production checklist:** authentication and authorization; request validation; timeouts and bounded retries; rate limits and token budgets; idempotency for retried jobs; background workers for long tasks; structured logs and traces; evaluation/regression tests; gradual rollout and rollback; and a non-AI fallback where the product needs one.

**Practical build:** expose one existing RAG or agent workflow behind a FastAPI endpoint. Define request/response models with Pydantic, persist sessions in PostgreSQL, add a background job for long tasks, test the API and database together with Testcontainers, instrument traces/metrics, then deploy it behind a feature flag. The goal is for another application to integrate your service without knowing its internal agent implementation.


## Retrieval Infrastructure, Document Processing & Search

| Resource | Focus | Why It Matters |
|---|---|---|
| [Qdrant](https://github.com/qdrant/qdrant) | Vector search engine | Study filtered vector search, payload indexing, and production retrieval infrastructure. |
| [Milvus](https://github.com/milvus-io/milvus) | Vector database | Explore distributed vector storage and similarity search at scale. |
| [LanceDB](https://github.com/lancedb/lancedb) | Embedded and serverless vector search | Investigate retrieval over multimodal and columnar data without assuming a separate database service. |
| [Chroma](https://github.com/chroma-core/chroma) | AI application database | Prototype embedding-backed retrieval and inspect a developer-focused vector database. |
| [Docling](https://github.com/docling-project/docling) | Document understanding and conversion | Convert PDFs and office documents into structured representations for downstream RAG pipelines. |
| [Unstructured](https://github.com/Unstructured-IO/unstructured) | Document ingestion | Explore partitioning and extracting structured elements from varied file formats. |
| [Haystack](https://github.com/deepset-ai/haystack) | Search and RAG pipelines | Compose retrievers, rankers, generators, and evaluation components into explicit pipelines. |
| [DSPy](https://github.com/stanfordnlp/dspy) | Programming and optimizing LM pipelines | Treat prompts and LM calls as modules that can be evaluated and optimized against examples. |

**Practical exercise:** build the same document-QA workflow with two retrieval backends. Compare ingestion quality, metadata filtering, recall@k, reranking, latency, and operational complexity—not just answer quality.

## Agent Benchmarks, Tool Use & Environment Evaluation

| Resource | Focus | Why It Matters |
|---|---|---|
| [BrowserGym](https://github.com/ServiceNow/BrowserGym) | Browser-agent environments | Evaluate agents on reproducible web tasks rather than one-off browser demos. |
| [WorkArena](https://github.com/ServiceNow/WorkArena) | Enterprise browser tasks | Study realistic multi-step workflows in enterprise-style interfaces. |
| [OSWorld](https://github.com/xlang-ai/OSWorld) | Computer-use benchmark | Test agents that operate real desktop environments through visual interaction. |
| [τ-bench](https://github.com/sierra-research/tau-bench) | Tool-agent benchmark | Evaluate agents that must use tools while following domain policies and multi-turn constraints. |
| [Terminal-Bench](https://github.com/laude-institute/terminal-bench) | Terminal-based agent tasks | Measure whether agents can complete realistic command-line engineering tasks. |
| [AgentBench](https://github.com/THUDM/AgentBench) | General agent evaluation | Compare agent capabilities across interactive environments and task types. |
| [OpenAI Evals](https://github.com/openai/evals) | Evaluation framework | Build and run structured evaluations for model and application behavior. |

**Evaluation principle:** separate task success from process quality. Track completion rate, policy violations, tool-call correctness, recovery from errors, cost, and latency. Keep a held-out test set so prompt or model changes do not merely overfit the examples used during development.

## Service Reliability, API Gateways & Runtime Operations

| Resource | Focus | Why It Matters |
|---|---|---|
| [Envoy](https://github.com/envoyproxy/envoy) | Service proxy and API gateway | Learn traffic management, retries, timeouts, routing, and observability at the service boundary. |
| [Caddy](https://github.com/caddyserver/caddy) | Web server and reverse proxy | Explore straightforward TLS automation and reverse-proxy deployment patterns. |
| [OpenTelemetry Collector](https://github.com/open-telemetry/opentelemetry-collector) | Telemetry pipelines | Receive, process, and export traces, metrics, and logs independently of application code. |
| [Flagger](https://github.com/fluxcd/flagger) | Progressive delivery | Automate canary releases and metric-driven promotion or rollback. |
| [Argo Rollouts](https://github.com/argoproj/argo-rollouts) | Kubernetes progressive delivery | Implement blue-green and canary deployment strategies. |
| [KEDA](https://github.com/kedacore/keda) | Event-driven autoscaling | Scale background workers using queue depth and external event sources. |
| [Kubernetes Gateway API](https://github.com/kubernetes-sigs/gateway-api) | Kubernetes traffic routing | Understand portable, role-oriented ingress and service traffic configuration. |

**AI-service reliability exercise:** simulate provider timeouts, rate limits, malformed model output, and worker crashes. Add bounded retries, timeouts, queue backpressure, circuit breaking, idempotency, and a fallback path; then verify behavior with traces and failure-injection tests.

## Model Context Protocol & Tool Integration

| Resource | Focus | Why It Matters |
|---|---|---|
| [MCP specification](https://github.com/modelcontextprotocol/modelcontextprotocol) | Protocol specification | Read the source of truth for client/server capabilities, transports, and protocol behavior. |
| [MCP Python SDK](https://github.com/modelcontextprotocol/python-sdk) | Python MCP servers and clients | Implement typed tool and resource integrations in Python. |
| [MCP TypeScript SDK](https://github.com/modelcontextprotocol/typescript-sdk) | TypeScript MCP servers and clients | Build integrations for JavaScript and TypeScript applications. |
| [MCP Servers](https://github.com/modelcontextprotocol/servers) | Reference server implementations | Inspect practical examples of connecting models to external systems and data. |

Treat every tool integration as a security boundary: authenticate callers, authorize each operation, validate inputs, scope credentials, and require human approval for consequential actions. A protocol standard does not make an individual server trustworthy.

## Suggested Engineering Study Tracks

| Track | Suggested sequence | Deliverable |
|---|---|---|
| Production RAG | Docling or Unstructured → Qdrant or LanceDB → Haystack → Phoenix or Langfuse | A document-QA API with retrieval metrics and traceable evidence. |
| Reliable agents | LangGraph → MCP SDK → τ-bench or BrowserGym → OpenTelemetry | A tool-using agent with policy tests, retries, and an evaluation report. |
| AI platform engineering | LiteLLM → FastAPI → Celery or Temporal → Kubernetes → Argo Rollouts | A deployable AI service with budgets, queues, observability, and safe rollout. |
| AI security engineering | OWASP LLM Top 10 → PyRIT or garak → Semgrep or CodeQL → threat-model review | A threat model plus repeatable adversarial test suite. |

These tracks are starting points, not mandatory stacks. Choose components based on workload, team expertise, deployment constraints, data sensitivity, and measured requirements.


## LLM Training, Fine-Tuning & Post-Training

| Resource | Focus | Why It Matters |
|---|---|---|
| [torchtune](https://github.com/pytorch/torchtune) | PyTorch-native LLM fine-tuning | Study readable recipes for supervised fine-tuning, preference optimization, and model adaptation. |
| [Axolotl](https://github.com/axolotl-ai-cloud/axolotl) | LLM fine-tuning workflows | Compare configuration-driven training pipelines across supported model architectures. |
| [Unsloth](https://github.com/unslothai/unsloth) | Memory-efficient fine-tuning | Explore techniques for reducing training memory and speeding up supported fine-tuning workloads. |
| [LLaMA-Factory](https://github.com/hiyouga/LLaMA-Factory) | Fine-tuning toolkit | Inspect a broad toolkit for supervised fine-tuning, preference learning, and quantized training. |
| [verl](https://github.com/volcengine/verl) | Reinforcement learning for LLMs | Study scalable reinforcement-learning workflows for language-model post-training. |
| [OpenRLHF](https://github.com/OpenRLHF/OpenRLHF) | RLHF infrastructure | Explore distributed preference optimization and reinforcement-learning training systems. |
| [FlashAttention](https://github.com/Dao-AILab/flash-attention) | Efficient attention kernels | Understand IO-aware attention and the systems work behind faster transformer training and inference. |
| [xFormers](https://github.com/facebookresearch/xformers) | Transformer building blocks | Explore optimized and memory-efficient components for transformer models. |

**Study exercise:** fine-tune a small open model on a carefully documented dataset. Record the base model, data filtering, training configuration, evaluation split, baseline, and limitations. Compare quality and cost rather than reporting training loss alone.

## Multimodal AI, Computer Vision & Speech

| Resource | Focus | Why It Matters |
|---|---|---|
| [OpenMMLab](https://github.com/open-mmlab) | Computer vision ecosystem | Explore modular implementations for detection, segmentation, recognition, and vision research. |
| [MMDetection](https://github.com/open-mmlab/mmdetection) | Object detection | Compare detection architectures, training recipes, and evaluation pipelines. |
| [Ultralytics](https://github.com/ultralytics/ultralytics) | Vision models and deployment | Build practical detection, segmentation, and tracking applications. |
| [Segment Anything 2](https://github.com/facebookresearch/sam2) | Promptable image and video segmentation | Study general-purpose segmentation across images and video. |
| [OpenCLIP](https://github.com/mlfoundations/open_clip) | Vision-language models | Explore contrastive image-text representation learning and model evaluation. |
| [Whisper](https://github.com/openai/whisper) | Speech recognition | Inspect a multilingual speech-to-text model and its inference workflow. |
| [whisper.cpp](https://github.com/ggml-org/whisper.cpp) | Efficient local speech recognition | Study portable inference and deployment on CPUs and edge devices. |
| [pyannote.audio](https://github.com/pyannote/pyannote-audio) | Audio analysis and speaker diarization | Explore pipelines for detecting who spoke and when. |
| [Transformers](https://github.com/huggingface/transformers) | Multimodal model implementations | Inspect text, vision, audio, and multimodal model interfaces in one ecosystem. |

**Practical exercise:** build a small image-and-text search demo. Compare embedding models, measure retrieval quality on a hand-labeled set, and inspect failure cases such as visually similar but semantically different images.

## Dataset Curation, Labeling & Data-Centric AI

| Resource | Focus | Why It Matters |
|---|---|---|
| [Label Studio](https://github.com/HumanSignal/label-studio) | Data labeling platform | Understand annotation workflows, review processes, and human-in-the-loop dataset creation. |
| [Argilla](https://github.com/argilla-io/argilla) | AI data curation and feedback | Organize human feedback and inspect datasets for language-model applications. |
| [FiftyOne](https://github.com/voxel51/fiftyone) | Dataset and model error analysis | Explore visual dataset inspection, embedding analysis, and model failure investigation. |
| [Cleanlab](https://github.com/cleanlab/cleanlab) | Data quality and label issue detection | Identify potentially incorrect labels and problematic examples systematically. |
| [Datasheets for Datasets](https://github.com/ML-KULeuven/datasheets-for-datasets) | Dataset documentation | Use structured documentation to communicate dataset composition, collection, and limitations. |
| [DVC](https://github.com/iterative/dvc) | Dataset and experiment versioning | Track data and reproducible pipelines alongside source code. |

**Data quality checklist:** document provenance and licensing, remove leakage between splits, inspect class imbalance, measure annotation agreement where applicable, and retain a record of filtering decisions.

## Edge AI, Local Models & Hardware-Aware Deployment

| Resource | Focus | Why It Matters |
|---|---|---|
| [MLX](https://github.com/ml-explore/mlx) | Machine learning on Apple silicon | Explore array operations and model execution optimized for Apple hardware. |
| [ExecuTorch](https://github.com/pytorch/executorch) | On-device PyTorch deployment | Study deployment of trained models to mobile and edge environments. |
| [ONNX Runtime](https://github.com/microsoft/onnxruntime) | Cross-platform model inference | Compare execution providers and deployment across CPU, GPU, and edge hardware. |
| [OpenVINO](https://github.com/openvinotoolkit/openvino) | Model optimization and inference | Explore deployment and performance optimization on supported Intel hardware. |

**Practical exercise:** deploy the same small model through two runtimes. Compare cold-start time, steady-state latency, memory use, throughput, and output consistency on the hardware you actually have.

## AI Product Engineering: Reference Applications

| Resource | Focus | Why It Matters |
|---|---|---|
| [Open WebUI](https://github.com/open-webui/open-webui) | Self-hosted LLM interface | Inspect how a user-facing AI application manages models, conversations, and integrations. |
| [AnythingLLM](https://github.com/Mintplex-Labs/anything-llm) | Document-connected AI workspace | Explore an end-to-end application combining document ingestion, retrieval, and chat. |
| [Dify](https://github.com/langgenius/dify) | LLM application platform | Study visual workflow orchestration, model integration, and application deployment. |
| [Flowise](https://github.com/FlowiseAI/Flowise) | Visual LLM workflow builder | Inspect how users compose and run model and tool workflows. |
| [LibreChat](https://github.com/danny-avila/LibreChat) | Multi-provider AI chat application | Explore a full-stack application with provider integrations and conversation management. |

Use reference applications to understand product architecture, not as a substitute for learning the underlying retrieval, orchestration, security, and evaluation concepts.

## Choosing a Hands-On Project

| Goal | Suggested starting point | What to measure |
|---|---|---|
| Fine-tune an open LLM | torchtune or Unsloth | Quality, training time, memory, and reproducibility |
| Build a vision system | MMDetection or Ultralytics | Precision, recall, latency, and robustness |
| Create speech transcription | Whisper or whisper.cpp | Word error rate, latency, and hardware use |
| Improve a dataset | FiftyOne or Cleanlab | Label quality, coverage, and downstream performance |
| Deploy on edge hardware | ExecuTorch or ONNX Runtime | Memory, startup time, throughput, and power constraints |
| Study an AI product end to end | Open WebUI or Dify | API boundaries, persistence, security, and failure handling |

## World Models, JEPA & Predictive Intelligence

World models aim to learn useful internal representations of how environments evolve. This connects self-supervised representation learning with prediction, planning, robotics, and embodied intelligence.

| Resource | Focus | Why It Matters |
|---|---|---|
| [V-JEPA](https://github.com/facebookresearch/jepa) | Self-supervised video representation learning | Study predictive learning in latent space rather than reconstructing every pixel. |
| [V-JEPA 2](https://github.com/facebookresearch/vjepa2) | Video models, prediction, and planning | Explore how video representations can support physical-world understanding and robot planning. |
| [RoboJEPA](https://github.com/facebookresearch/robo_jepa) | Action-conditioned robotic world models | Inspect latent world models trained across multiple robot embodiments. |
| [EB-JEPA](https://github.com/facebookresearch/eb_jepa) | Energy-based joint-embedding predictive architectures | Work through compact examples for image/video representation learning and planning. |
| [JEPA-WMs](https://github.com/facebookresearch/jepa-wms) | Predictive world models for physical planning | Compare world-model design choices and their relationship to planning performance. |
| [Dreamer](https://github.com/danijar/dreamerv3) | Learning and planning from imagined experience | Study model-based reinforcement learning with learned latent dynamics. |

**Questions to investigate:** What information must a model preserve to predict future states? How does latent prediction differ from pixel reconstruction? How do prediction errors accumulate over long horizons? Can a learned representation support planning under distribution shift?

## AI for Mathematics, Formal Proof & Theorem Proving

This area connects language models with proof assistants and machine-checkable reasoning. The important distinction is between producing a plausible explanation and constructing a proof that a formal system verifies.

| Resource | Focus | Why It Matters |
|---|---|---|
| [Lean 4](https://github.com/leanprover/lean4) | Proof assistant and functional programming language | Learn a modern environment where mathematical statements and proofs can be checked by a kernel. |
| [Mathlib](https://github.com/leanprover-community/mathlib4) | Formalized mathematics library | Explore a large community-maintained body of definitions, theorems, and reusable proofs. |
| [LeanDojo](https://github.com/lean-dojo/LeanDojo) | Data and tooling for learning-based theorem proving | Study how formal proof environments can be connected to machine-learning research. |
| [miniF2F](https://github.com/google-deepmind/miniF2F) | Formal mathematics benchmark | Evaluate automated theorem provers on competition and school-level mathematics problems. |
| [DeepSeek-Prover-V2](https://github.com/deepseek-ai/DeepSeek-Prover-V2) | LLM-based formal theorem proving | Examine a model-driven approach to generating and verifying Lean proofs. |
| [AlphaGeometry](https://github.com/google-deepmind/alphageometry) | Automated geometry reasoning | Study a neuro-symbolic approach combining language-model guidance with symbolic deduction. |

**Practical exercise:** formalize a small theorem you already understand. Ask a model for a proof sketch, translate it into Lean, and use compiler feedback to identify missing assumptions or invalid steps. Keep the informal explanation separate from the kernel-checked proof.

## Mechanistic Interpretability & Model Behavior

Interpretability research tries to understand what computations neural networks perform internally, rather than evaluating models only through their final outputs.

| Resource | Focus | Why It Matters |
|---|---|---|
| [TransformerLens](https://github.com/TransformerLensOrg/TransformerLens) | Transformer activation analysis | Inspect internal activations and investigate circuits in language models. |
| [SAELens](https://github.com/decoderesearch/SAELens) | Sparse autoencoders and feature analysis | Explore methods for decomposing model activations into interpretable features. |
| [Transformer Circuits](https://github.com/TransformerLensOrg/TransformerLens) | Mechanistic interpretability research | Use practical tooling alongside circuit-based explanations of model computation. |
| [Neuronpedia](https://github.com/hijohnnylin/neuronpedia) | Feature visualization and exploration | Browse and investigate learned features in sparse autoencoder models. |
| [ARENA](https://github.com/callummcdougall/ARENA_3.0) | Hands-on AI research curriculum | Work through practical exercises in interpretability, RL, and related research topics. |

**Research caution:** a feature visualization or a plausible circuit hypothesis is not, by itself, proof that the model uses that feature in every relevant context. Look for causal interventions, replication, and clearly stated limitations.

## Reasoning Models, Post-Training & Inference-Time Compute

Modern reasoning research studies how model behavior changes through supervised fine-tuning, reinforcement learning, search, verification, and allocating more computation at inference time.

| Resource | Focus | Why It Matters |
|---|---|---|
| [DeepSeek-R1](https://github.com/deepseek-ai/DeepSeek-R1) | Reasoning-model training and distillation | Read a public reference implementation and model release associated with reasoning-focused post-training. |
| [Open-R1](https://github.com/huggingface/open-r1) | Open reasoning-model reproduction | Explore data, training, and evaluation workflows for open reasoning research. |
| [TRL](https://github.com/huggingface/trl) | Post-training algorithms | Experiment with supervised fine-tuning, preference optimization, and reinforcement learning methods. |
| [verl](https://github.com/volcengine/verl) | Distributed RL for language models | Study scalable training infrastructure for reinforcement-learning-based post-training. |
| [OpenRLHF](https://github.com/OpenRLHF/OpenRLHF) | RLHF and preference optimization | Compare practical implementations of distributed alignment and post-training pipelines. |
| [lm-evaluation-harness](https://github.com/EleutherAI/lm-evaluation-harness) | Language-model evaluation | Build repeatable benchmark runs and compare model behavior across tasks. |

**Evaluation principle:** separate benchmark performance from reliable reasoning. Track exact-match or task-specific success, verifier accuracy, calibration, inference cost, latency, and sensitivity to prompt or sampling changes. A longer chain of thought is not automatically a more correct answer.

## Suggested Frontier Research Projects

| Project | Starting resources | Deliverable |
|---|---|---|
| Latent world-model sandbox | EB-JEPA or V-JEPA + a small simulation | Visualize latent predictions and measure prediction error over time. |
| Formal proof assistant | Lean 4 + Mathlib + miniF2F | A small verified theorem collection with proof notes and reproducible checks. |
| Interpretability notebook | TransformerLens + SAELens | Replicate one activation or feature experiment and document its limits. |
| Reasoning evaluation lab | Open-R1 or TRL + lm-evaluation-harness | Compare a base model and a post-trained model on a held-out task set. |

Treat these projects as research starting points, not turnkey recipes. Check compute requirements, dataset terms, licenses, model cards, and current maintenance before attempting a reproduction.

