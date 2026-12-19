# Awesome AI Infrastructure

A curated, architecture-first map of repositories for building, deploying, operating, and evaluating production AI systems — from agent control planes to GPU clusters.

Designed for AI infrastructure engineers, platform teams, and software architects who need to understand **which layer a tool belongs to, what it does, and how it fits with the rest of the stack**.

[Contribute](CONTRIBUTING.md) · [License](LICENSE) · [Maintainer](https://github.com/mtsakharov)

## Architecture map

The catalog separates the application and control plane from the execution and data plane. The boundaries are logical, not deployment requirements: one product can implement several layers.

```mermaid
flowchart TB
    U["Applications and users"] --> A["Agent frameworks and harnesses"]
    A --> W["Durable execution and workflow engines"]
    A --> T["Tool protocols and integration"]
    W --> S["Sandboxes and execution isolation"]
    A --> G["Model gateways and inference routing"]
    G --> P["Model serving platforms"]
    P --> I["Inference runtimes"]
    I --> C["Compute, accelerators and scheduling"]
    T --> R["Data ingestion and retrieval"]
    R --> D["Storage, search and memory"]
    A --> D
    M["Training, fine-tuning and MLOps"] --> P
    M --> C
    O["Observability and evaluation"] -.-> A
    O -.-> P
    Q["Security, policy and governance"] -.-> T
    Q -.-> S
    Q -.-> G
```

Solid arrows represent illustrative dependencies; dashed arrows show selected cross-cutting concerns. Real systems may bypass or combine layers. Observability and security apply throughout.

## Contents

- [Agent frameworks and harnesses](#agent-frameworks-and-harnesses)
- [Durable execution and workflow engines](#durable-execution-and-workflow-engines)
- [Tool protocols and integration](#tool-protocols-and-integration)
- [Sandboxes and execution isolation](#sandboxes-and-execution-isolation)
- [Model gateways and inference routing](#model-gateways-and-inference-routing)
- [Inference runtimes](#inference-runtimes)
- [Model serving platforms](#model-serving-platforms)
- [Compute, accelerators and scheduling](#compute-accelerators-and-scheduling)
- [Data ingestion and retrieval](#data-ingestion-and-retrieval)
- [Storage, search and memory](#storage-search-and-memory)
- [Training, fine-tuning and MLOps](#training-fine-tuning-and-mlops)
- [Observability and evaluation](#observability-and-evaluation)
- [Security, policy and governance](#security-policy-and-governance)
- [Choosing components](#choosing-components)
- [Reference architectures](#reference-architectures)
- [Contributing](#contributing)
- [License](#license)

## Agent frameworks and harnesses

Application-level agent loops, tool calls, state transitions and user interaction.

- [Google ADK (Go)](https://github.com/google/adk-go) - Go toolkit for composing and running tool-using agents.
- [LangGraph](https://github.com/langchain-ai/langgraph) - Graph-based agent orchestration with persistence and human review.
- [OpenAI Agents SDK](https://github.com/openai/openai-agents-python) - Python SDK for agents, tool calls, handoffs and tracing.
- [OpenHands](https://github.com/OpenHands/OpenHands) - Developer control center and coding-agent harness for software automation.
- [Pydantic AI](https://github.com/pydantic/pydantic-ai) - Typed Python agent framework with structured outputs and dependencies.

## Durable execution and workflow engines

Infrastructure for replay, recovery, timers and long-running jobs; not interchangeable with agent frameworks.

- [DBOS](https://github.com/dbos-inc/dbos-transact-py) - PostgreSQL-backed durable execution for Python applications.
- [Hatchet](https://github.com/hatchet-dev/hatchet) - Distributed task queue and workflow orchestration with workers.
- [Inngest](https://github.com/inngest/inngest) - Event-driven functions and step-level durable execution.
- [Restate](https://github.com/restatedev/restate) - Durable execution runtime for services and workflows, with persistent state.
- [Temporal](https://github.com/temporalio/temporal) - Workflow service for durable orchestration with replay and retries.

## Tool protocols and integration

Interoperability between agents, tools and external systems.

- [Agent2Agent (A2A)](https://github.com/a2aproject/A2A) - Protocol for interoperable agent communication and task interaction.
- [FastMCP](https://github.com/PrefectHQ/fastmcp) - Python toolkit for MCP servers and clients.
- [MCP Go](https://github.com/mark3labs/mcp-go) - Go implementation of MCP for building clients and servers.
- [Model Context Protocol (MCP)](https://github.com/modelcontextprotocol/modelcontextprotocol) - Specification and reference documentation for connecting AI applications to tools and context.

## Sandboxes and execution isolation

Execution boundaries for untrusted code, environment lifecycle and process isolation.

- [Agent Sandbox](https://github.com/kubernetes-sigs/agent-sandbox) - Kubernetes APIs and controllers for agent sandbox lifecycle.
- [E2B](https://github.com/e2b-dev/E2B) - SDKs and infrastructure for on-demand code execution sandboxes.
- [Firecracker](https://github.com/firecracker-microvm/firecracker) - MicroVM virtual machine monitor for isolated workloads.
- [gVisor](https://github.com/gvisor/gvisor) - Userspace application kernel for strengthening container isolation.
- [OpenSandbox](https://github.com/opensandbox-group/OpenSandbox) - Sandbox runtime and unified API for isolated code and browser execution.

## Model gateways and inference routing

Model-provider access, API compatibility, rate limiting and inference-aware traffic distribution.

- [Agent Router (formerly Envoy AI Gateway)](https://github.com/theagentrouter/agent-router) - Envoy-based gateway for unified model and tool access.
- [ai-panel](https://github.com/ai-dashboad/ai-panel) - MIT-licensed, self-hosted AI API gateway written in Go (Kratos) with a React console, offering OpenAI and Anthropic compatibility, multi-upstream key pools with automatic failover, rate limits, and prepaid usage billing.
- [Gateway API Inference Extension](https://github.com/kubernetes-sigs/gateway-api-inference-extension) - Kubernetes Gateway API extensions and integration for inference traffic.
- [LiteLLM](https://github.com/BerriAI/litellm) - Model-provider abstraction and proxy gateway for LLM requests.
- [llm-d](https://github.com/llm-d/llm-d) - Kubernetes-native distributed LLM inference stack.

## Inference runtimes

Model execution, batching, KV-cache management and optimized kernels.

- [llama.cpp](https://github.com/ggml-org/llama.cpp) - Portable native inference for local and edge deployments.
- [ONNX Runtime](https://github.com/microsoft/onnxruntime) - Cross-platform execution of ONNX models with hardware providers.
- [SGLang](https://github.com/sgl-project/sglang) - Inference runtime for language and multimodal models.
- [TensorRT-LLM](https://github.com/NVIDIA/TensorRT-LLM) - NVIDIA-focused optimization and runtime for LLM inference.
- [vLLM](https://github.com/vllm-project/vllm) - High-throughput LLM inference and serving engine.

## Model serving platforms

Deployment, scaling and lifecycle of model APIs; distinguish from the execution engine.

- [BentoML](https://github.com/bentoml/BentoML) - Packaging and deployment framework for AI inference services.
- [KServe](https://github.com/kserve/kserve) - Kubernetes-native model serving and inference deployment APIs.
- [Ray Serve](https://github.com/ray-project/ray) - Distributed Python serving framework within Ray.
- [Triton Inference Server](https://github.com/triton-inference-server/server) - Multi-backend model server for production inference.

## Compute, accelerators and scheduling

GPU allocation, workload placement and distributed compute.

- [KAI Scheduler](https://github.com/kai-scheduler/KAI-Scheduler) - GPU-aware Kubernetes scheduling for AI workloads.
- [Kubernetes](https://github.com/kubernetes/kubernetes) - Container orchestration substrate for AI services and workers.
- [Kueue](https://github.com/kubernetes-sigs/kueue) - Kubernetes workload queueing and admission for batch jobs.
- [NVIDIA GPU Operator](https://github.com/NVIDIA/gpu-operator) - Automates GPU software and device integration on Kubernetes.
- [SkyPilot](https://github.com/skypilot-org/skypilot) - Workload orchestration across cloud and cluster compute environments.
- [Volcano](https://github.com/volcano-sh/volcano) - Kubernetes batch scheduler for distributed workloads.

## Data ingestion and retrieval

Ingestion, document parsing, embedding generation and retrieval substrates.

- [Docling](https://github.com/docling-project/docling) - Document conversion into structured representations for AI applications.
- [Haystack](https://github.com/deepset-ai/haystack) - Composable retrieval and model pipelines.
- [LlamaIndex](https://github.com/run-llama/llama_index) - Data integration and retrieval framework for LLM applications.
- [Text Embeddings Inference](https://github.com/huggingface/text-embeddings-inference) - Serving runtime for embedding and reranking models.
- [Unstructured](https://github.com/Unstructured-IO/unstructured) - Document extraction and preprocessing for downstream retrieval.

## Storage, search and memory

Vector storage, search and higher-level persistent agent memory.

- [LanceDB](https://github.com/lancedb/lancedb) - Vector and multimodal data storage with local and distributed deployment options.
- [Letta](https://github.com/letta-ai/letta) - Stateful agent platform with persistent memory abstractions.
- [Mem0](https://github.com/mem0ai/mem0) - Memory layer for maintaining and retrieving agent context.
- [Milvus](https://github.com/milvus-io/milvus) - Distributed vector database for approximate nearest-neighbor search.
- [pgvector](https://github.com/pgvector/pgvector) - PostgreSQL extension for vector similarity search.
- [Qdrant](https://github.com/qdrant/qdrant) - Vector database with filtering and similarity retrieval.

## Training, fine-tuning and MLOps

Model development, training execution, tracking and artifact lifecycle.

- [DeepSpeed](https://github.com/deepspeedai/DeepSpeed) - Distributed training and inference optimization library.
- [Kubeflow](https://github.com/kubeflow/kubeflow) - Kubernetes-oriented machine learning platform and ecosystem.
- [MLflow](https://github.com/mlflow/mlflow) - Experiment tracking, model packaging and lifecycle management.
- [PEFT](https://github.com/huggingface/peft) - Parameter-efficient fine-tuning methods for pretrained models.
- [PyTorch](https://github.com/pytorch/pytorch) - Tensor computation and training framework.

## Observability and evaluation

Traces, experiments, quality tests and performance measurements.

- [DeepEval](https://github.com/confident-ai/deepeval) - Python framework for constructing and running LLM evaluations.
- [Langfuse](https://github.com/langfuse/langfuse) - LLM application tracing, evaluation and prompt management.
- [OpenInference](https://github.com/Arize-ai/openinference) - Semantic conventions and instrumentation for AI traces.
- [OpenTelemetry](https://github.com/open-telemetry/opentelemetry-specification) - Vendor-neutral telemetry specifications for instrumentation.
- [Phoenix](https://github.com/Arize-ai/phoenix) - AI observability and evaluation tooling.
- [Promptfoo](https://github.com/promptfoo/promptfoo) - Test and evaluation framework for model and agent behavior.

## Security, policy and governance

Secrets, policy enforcement, identity and AI-specific guardrails.

- [Guardrails AI](https://github.com/guardrails-ai/guardrails) - Validation framework for model outputs and structured responses.
- [NeMo Guardrails](https://github.com/NVIDIA-NeMo/Guardrails) - Programmable safety and policy controls for LLM interactions.
- [Open Policy Agent](https://github.com/open-policy-agent/opa) - General-purpose policy decision engine for authorization and governance.
- [OpenBao](https://github.com/openbao/openbao) - Secrets management and encryption services.
- [SPIRE](https://github.com/spiffe/spire) - Workload identity implementation using SPIFFE.

## Choosing components

Start with workload requirements rather than repository popularity. Projects in a category are related, not necessarily drop-in substitutes.

| Decision | What to verify before choosing |
| --- | --- |
| Agent control | Tool contracts, structured outputs, session semantics, human approval |
| Durable execution | Replay model, retries, idempotency, cancellation, timers, disaster recovery |
| Sandbox | Isolation boundary, credential handling, egress, resource quotas, image lifecycle |
| Model access | Provider compatibility, streaming, fallback semantics, budgets, authentication |
| Inference | Hardware support, model compatibility, concurrency, latency, throughput, cost |
| Retrieval and memory | Data model, tenant isolation, filtering, retention, recall and deletion |
| Compute | GPU topology, quotas, queue admission, autoscaling and workload preemption |
| Evaluation | Reproducible datasets, task success, failure modes, tracing and regression tests |
| Governance | Workload identity, least privilege, auditability, policy enforcement |

For performance comparisons, report the model, hardware, precision, batch or concurrency settings, prompt/output lengths, and the measurement method. Do not infer production suitability from a single benchmark or from GitHub stars.

## Reference architectures

These examples illustrate how layers can be composed. They are not certified integrations or tested deployment recipes. Validate the API contracts, versions, licenses, security boundaries, and operational cost for your own environment.

| Workload | Illustrative components |
| --- | --- |
| Self-hosted agent application | ADK or LangGraph → Temporal or Restate for durable jobs → MCP integration → LiteLLM for model access → vLLM or SGLang |
| Isolated coding agent | OpenHands or a custom harness → Agent Sandbox or OpenSandbox → hardened isolation runtime → controlled tool and network access |
| Enterprise retrieval application | Docling or Unstructured → embedding service → pgvector or Qdrant → Haystack or LlamaIndex → application model access |
| GPU-backed model platform | Kubernetes + GPU Operator → Kueue for queued workloads → KServe or Ray Serve → suitable inference runtime |
| Model development and evaluation | PyTorch + PEFT → MLflow tracking → model serving platform → Promptfoo or DeepEval for regression testing |

## Contributing

Contributions are welcome. Before adding a project, read [CONTRIBUTING.md](CONTRIBUTING.md).

- Entries are based on public upstream projects and documentation.
- Projects are grouped by their primary architectural responsibility, not by popularity.
- Upstream repository availability and archive status were checked for this initial catalog on 2026-12-19. No project is certified as secure, production-ready, or continuously maintained by this list.
- Public source does not automatically mean an OSI-approved open-source license. Review each project's own terms, including commercial or hosted components.

Maintained by [Movsar Tsakharov](https://github.com/mtsakharov).

## License

The original catalog text is dedicated to the public domain under [CC0 1.0 Universal](LICENSE). Linked projects, trademarks, models, and datasets remain subject to their respective licenses and rights.
