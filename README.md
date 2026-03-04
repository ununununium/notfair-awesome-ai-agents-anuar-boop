# Awesome AI Agents [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> A curated list of AI agent frameworks, tools, and resources. Updated weekly.

AI agents are autonomous systems that use LLMs to reason, plan, and execute tasks. This list covers the best frameworks, tools, and learning resources for building them.

## Contents

- [Frameworks](#frameworks)
- [Coding Agents](#coding-agents)
- [Agent Infrastructure](#agent-infrastructure)
- [Memory & RAG](#memory--rag)
- [Orchestration](#orchestration)
- [Evaluation & Testing](#evaluation--testing)
- [Deployment](#deployment)
- [MCP Servers](#mcp-servers)
- [Learning Resources](#learning-resources)
- [Research Papers](#research-papers)

## Frameworks

| Name | Stars | Language | Description |
|------|-------|----------|-------------|
| [LangChain](https://github.com/langchain-ai/langchain) | 100K+ | Python | The standard LLM application framework |
| [LangGraph](https://github.com/langchain-ai/langgraph) | 10K+ | Python | Stateful multi-actor agent orchestration |
| [CrewAI](https://github.com/crewAIInc/crewAI) | 25K+ | Python | Multi-agent role-playing framework |
| [AutoGen](https://github.com/microsoft/autogen) | 40K+ | Python | Microsoft's multi-agent conversation framework |
| [Pydantic AI](https://github.com/pydantic/pydantic-ai) | 14K+ | Python | Pythonic agent framework with type safety |
| [Google ADK](https://github.com/google/adk-python) | 16K+ | Python | Google's Agent Development Kit |
| [Smolagents](https://github.com/huggingface/smolagents) | 15K+ | Python | Hugging Face's lightweight agent library |
| [Agno](https://github.com/agno-agi/agno) | 20K+ | Python | Build multi-modal agents with memory and knowledge |
| [Claude Agent SDK](https://github.com/anthropics/anthropic-sdk-python) | 5K+ | Python | Anthropic's official agent SDK |
| [OpenAI Agents SDK](https://github.com/openai/openai-agents-python) | 5K+ | Python | OpenAI's official agent framework |

## Coding Agents

| Name | Stars | Description |
|------|-------|-------------|
| [Claude Code](https://claude.ai/code) | — | Anthropic's agentic terminal coding tool |
| [Cursor](https://cursor.com) | — | AI-native VS Code fork |
| [GitHub Copilot](https://github.com/features/copilot) | — | GitHub's AI pair programmer |
| [Aider](https://github.com/paul-gauthier/aider) | 25K+ | AI pair programming in your terminal |
| [OpenHands](https://github.com/All-Hands-AI/OpenHands) | 50K+ | Platform for autonomous AI agents |
| [SWE-agent](https://github.com/SWE-agent/SWE-agent) | 15K+ | Autonomous software engineering agent |
| [Cline](https://github.com/cline/cline) | 25K+ | Autonomous coding agent in VS Code |
| [Codebuff](https://github.com/CodebuffAI/codebuff) | 5K+ | Generate code from the terminal |
| [Kilo Code](https://marketplace.visualstudio.com/items?itemName=KiloCode.kilocode) | 500K+ | Open-source AI coding agent (VSCode + JetBrains) |

## Agent Infrastructure

| Name | Stars | Description |
|------|-------|-------------|
| [MCP](https://github.com/modelcontextprotocol/servers) | 79K+ | Model Context Protocol — connect AI to tools |
| [OpenSandbox](https://github.com/alibaba/OpenSandbox) | 5K+ | Sandbox platform for AI code execution |
| [E2B](https://github.com/e2b-dev/e2b) | 5K+ | Cloud sandboxes for AI agents |
| [Composio](https://github.com/ComposioHQ/composio) | 15K+ | Tool integration for AI agents |
| [ToolJet](https://github.com/ToolJet/ToolJet) | 35K+ | Low-code platform with AI capabilities |
| [Dify](https://github.com/langgenius/dify) | 130K+ | LLM app development platform |
| [Flowise](https://github.com/FlowiseAI/Flowise) | 35K+ | Visual LLM flow builder |

## Memory & RAG

| Name | Stars | Description |
|------|-------|-------------|
| [Mem0](https://github.com/mem0ai/mem0) | 25K+ | Memory layer for AI agents |
| [LlamaIndex](https://github.com/run-llama/llama_index) | 40K+ | Data framework for LLM applications |
| [Chroma](https://github.com/chroma-core/chroma) | 18K+ | AI-native embedding database |
| [Qdrant](https://github.com/qdrant/qdrant) | 22K+ | Vector search engine in Rust |
| [Weaviate](https://github.com/weaviate/weaviate) | 12K+ | AI-native vector database |
| [Pinecone](https://www.pinecone.io) | — | Managed vector database |
| [pgvector](https://github.com/pgvector/pgvector) | 13K+ | Vector similarity search for Postgres |
| [LMCache](https://github.com/LMCache/LMCache) | 5K+ | Fastest KV cache layer for LLMs |

## Orchestration

| Name | Stars | Description |
|------|-------|-------------|
| [Temporal](https://github.com/temporalio/temporal) | 12K+ | Durable execution for agent workflows |
| [Prefect](https://github.com/PrefectHQ/prefect) | 18K+ | Workflow orchestration |
| [Airflow](https://github.com/apache/airflow) | 38K+ | Platform for workflow scheduling |
| [n8n](https://github.com/n8n-io/n8n) | 60K+ | Fair-code workflow automation |
| [Inngest](https://github.com/inngest/inngest) | 5K+ | Event-driven durable functions |

## Evaluation & Testing

| Name | Stars | Description |
|------|-------|-------------|
| [promptfoo](https://github.com/promptfoo/promptfoo) | 5K+ | Test and evaluate LLM outputs |
| [Ragas](https://github.com/explodinggradients/ragas) | 8K+ | RAG evaluation framework |
| [DeepEval](https://github.com/confident-ai/deepeval) | 5K+ | LLM evaluation with metrics |
| [Braintrust](https://github.com/braintrustdata/braintrust-sdk) | 2K+ | AI product evaluation |
| [Inspect AI](https://github.com/UKGovernmentBEIS/inspect_ai) | 3K+ | Framework for LLM evaluation |

## Deployment

| Name | Stars | Description |
|------|-------|-------------|
| [Ollama](https://github.com/ollama/ollama) | 162K+ | Run LLMs locally |
| [vLLM](https://github.com/vllm-project/vllm) | 45K+ | Fast LLM serving engine |
| [LocalAI](https://github.com/mudler/LocalAI) | 30K+ | Local OpenAI-compatible API |
| [LiteLLM](https://github.com/BerriAI/litellm) | 18K+ | Call 100+ LLMs in OpenAI format |
| [Vercel AI SDK](https://github.com/vercel/ai) | 15K+ | Build AI apps with React |

## MCP Servers

| Name | Stars | Description |
|------|-------|-------------|
| [Official MCP Servers](https://github.com/modelcontextprotocol/servers) | 79K+ | Reference implementations |
| [Awesome MCP Servers](https://github.com/wong2/awesome-mcp-servers) | 40K+ | Curated server list |
| [Playwright MCP](https://github.com/microsoft/playwright-mcp) | 6K+ | Browser automation for AI |
| [GitHub MCP](https://github.com/github/github-mcp-server) | 3K+ | GitHub integration |
| [Kubernetes MCP](https://github.com/strowk/mcp-k8s-go) | 1K+ | K8s cluster operations |

## Learning Resources

### Articles & Guides

- [Building Effective Agents](https://www.anthropic.com/research/building-effective-agents) — Anthropic's definitive guide
- [Context Engineering](https://simonwillison.net/2025/Jun/27/context-engineering/) — Simon Willison on the #1 AI skill
- [Agent Patterns](https://www.anthropic.com/engineering/claude-code-best-practices) — Claude Code best practices
- [Multi-Agent Systems](https://langchain-ai.github.io/langgraph/concepts/multi_agent/) — LangGraph patterns

### Courses

- [DeepLearning.AI — AI Agents](https://www.deeplearning.ai/short-courses/) — Andrew Ng's agent courses
- [Hugging Face Agents Course](https://huggingface.co/learn/agents-course) — Free agent development course

### Books

- *Building LLM Powered Applications* — Valentina Alto
- *LLM Engineer's Handbook* — Paul Iusztin

## Research Papers

- [ReAct: Reasoning + Acting](https://arxiv.org/abs/2210.03629) — Foundation for tool-using agents
- [Toolformer](https://arxiv.org/abs/2302.04761) — Teaching LLMs to use tools
- [Reflexion](https://arxiv.org/abs/2303.11366) — Agent self-reflection
- [Voyager](https://arxiv.org/abs/2305.16291) — Lifelong learning agent in Minecraft
- [LATS](https://arxiv.org/abs/2310.04406) — Language Agent Tree Search

## Contributing

Contributions welcome! Read the [contribution guidelines](CONTRIBUTING.md) first.

## License

[![CC0](https://licensebuttons.net/p/zero/1.0/88x31.png)](https://creativecommons.org/publicdomain/zero/1.0/)
