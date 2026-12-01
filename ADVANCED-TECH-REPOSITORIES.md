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
