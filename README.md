# Awesome AI Agents [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> A curated list of AI agent frameworks, tools, platforms, and resources.

AI agents are autonomous or semi-autonomous systems powered by large language models that can reason, plan, use tools, and take actions to accomplish goals. This list tracks the rapidly evolving ecosystem of frameworks, platforms, and tools for building and deploying AI agents.

## Contents

- [Agent Frameworks](#agent-frameworks)
- [Agent Platforms](#agent-platforms)
- [Agent Infrastructure](#agent-infrastructure)
- [Coding Agents](#coding-agents)
- [Research Agents](#research-agents)
- [Browser Agents](#browser-agents)
- [Multi-Agent Systems](#multi-agent-systems)
- [Evaluation and Testing](#evaluation-and-testing)
- [Resources](#resources)

---

## Agent Frameworks

*Libraries and frameworks for building AI agents from scratch.*

- [LangChain](https://github.com/langchain-ai/langchain) - Framework for developing applications powered by LLMs with chains, agents, and retrieval.
- [LangGraph](https://github.com/langchain-ai/langgraph) - Library for building stateful, multi-actor agent applications as graphs.
- [CrewAI](https://github.com/crewAIInc/crewAI) - Framework for orchestrating role-playing autonomous AI agents working as a crew.
- [AutoGen](https://github.com/microsoft/autogen) - Microsoft's framework for building multi-agent conversational systems.
- [Mastra](https://github.com/mastra-ai/mastra) - TypeScript framework for building AI agents with tools, workflows, and memory.
- [Pydantic AI](https://github.com/pydantic/pydantic-ai) - Agent framework built on Pydantic for type-safe, production-grade AI agents.
- [Smolagents](https://github.com/huggingface/smolagents) - Hugging Face's lightweight library for building powerful agents in few lines of code.
- [Agency Swarm](https://github.com/VRSEN/agency-swarm) - Framework for creating collaborative AI agent swarms with customizable roles.
- [LlamaIndex](https://github.com/run-llama/llama_index) - Data framework for connecting custom data sources to LLMs with agent capabilities.
- [Haystack](https://github.com/deepset-ai/haystack) - End-to-end NLP framework with agent pipelines for retrieval-augmented generation.
- [Semantic Kernel](https://github.com/microsoft/semantic-kernel) - Microsoft's SDK integrating LLMs with conventional programming languages.
- [Phidata](https://github.com/phidatahq/phidata) - Toolkit for building AI assistants with memory, knowledge, and tools.
- [AutoGPT](https://github.com/Significant-Gravitas/AutoGPT) - Autonomous GPT-4 agent that chains together LLM calls to accomplish goals.
- [BabyAGI](https://github.com/yoheinakajima/babyagi) - AI-powered task management system that creates, prioritizes, and executes tasks.
- [SuperAGI](https://github.com/TransformerOptimus/SuperAGI) - Open-source autonomous AI agent framework with tools and vector storage.
- [Letta (MemGPT)](https://github.com/letta-ai/letta) - Framework for building stateful agents with long-term memory management.
- [DSPy](https://github.com/stanfordnlp/dspy) - Framework for algorithmically optimizing LM prompts and weights for agent pipelines.
- [Agno](https://github.com/agno-agi/agno) - Lightweight Python framework for building multi-modal AI agents.
- [Atomic Agents](https://github.com/BrainBlend-AI/atomic-agents) - Modular, composable framework for building AI agents with atomic components.
- [ControlFlow](https://github.com/PrefectHQ/ControlFlow) - Prefect's Python framework for building agentic AI workflows.
- [Swarm](https://github.com/openai/swarm) - OpenAI's experimental framework for multi-agent orchestration (educational).
- [Bee Agent Framework](https://github.com/i-am-bee/bee-agent-framework) - IBM's open-source framework for building, deploying, and serving agents.
- [Camel](https://github.com/camel-ai/camel) - Communicative agents for mind exploration of large-scale language model society.
- [txtai](https://github.com/neuml/txtai) - All-in-one embeddings database with agent and workflow support.
- [Mirascope](https://github.com/Mirascope/mirascope) - Python toolkit for building with LLMs using Pythonic abstractions and type safety.

## Agent Platforms

*Managed platforms and cloud services for deploying AI agents.*

- [Vertex AI Agent Builder](https://cloud.google.com/products/agent-builder) - Google Cloud platform for building conversational AI agents with grounding.
- [Amazon Bedrock Agents](https://aws.amazon.com/bedrock/agents/) - AWS service for creating AI agents that can execute multi-step business tasks.
- [Azure AI Agent Service](https://azure.microsoft.com/en-us/products/ai-services/ai-agent-service) - Microsoft's fully managed service for building, deploying, and scaling AI agents.
- [OpenAI Assistants API](https://platform.openai.com/docs/assistants) - API for building AI assistants with tools, code interpretation, and file search.
- [Anthropic Tool Use](https://docs.anthropic.com/en/docs/agents-and-tools) - Claude's native tool use and agent capabilities via the Anthropic API.
- [Coze](https://www.coze.com/) - AI bot development platform with plugin ecosystem and multi-model support.
- [Dify](https://github.com/langgenius/dify) - Open-source platform for building LLM applications and AI agent workflows.
- [FlowiseAI](https://github.com/FlowiseAI/Flowise) - Drag-and-drop UI for building customized LLM flows and agents.
- [Langflow](https://github.com/langflow-ai/langflow) - Visual framework for building multi-agent and RAG applications.
- [Stack AI](https://www.stack-ai.com/) - No-code platform for building enterprise AI agents and workflows.
- [Relevance AI](https://relevanceai.com/) - Platform for building and deploying AI agents as an AI workforce.
- [Wordware](https://www.wordware.ai/) - IDE for building natural-language AI agents with collaborative tooling.
- [Voiceflow](https://www.voiceflow.com/) - Platform for designing, prototyping, and launching AI agents.
- [Botpress](https://github.com/botpress/botpress) - Open-source platform for building AI-powered chatbots and agents.
- [n8n](https://github.com/n8n-io/n8n) - Workflow automation tool with AI agent nodes and LLM integration.

## Agent Infrastructure

*Tools for memory, tool calling, orchestration, and supporting agent systems.*

### Memory and Knowledge

- [Mem0](https://github.com/mem0ai/mem0) - Memory layer for AI agents with personalized, self-improving memory management.
- [Zep](https://github.com/getzep/zep) - Long-term memory store for AI assistant apps with automatic summarization.
- [Chroma](https://github.com/chroma-core/chroma) - Open-source embedding database for building AI applications with memory.
- [Pinecone](https://www.pinecone.io/) - Vector database for high-performance similarity search in agent memory systems.
- [Weaviate](https://github.com/weaviate/weaviate) - Open-source vector database for semantic search and agent knowledge stores.
- [Qdrant](https://github.com/qdrant/qdrant) - High-performance vector similarity search engine for agent memory.
- [LanceDB](https://github.com/lancedb/lancedb) - Serverless vector database for multi-modal AI with no infrastructure management.
- [Milvus](https://github.com/milvus-io/milvus) - Cloud-native vector database for scalable similarity search.

### Tool Calling and Integration

- [Model Context Protocol (MCP)](https://modelcontextprotocol.io/) - Anthropic's open protocol for connecting AI models to external data and tools.
- [Composio](https://github.com/ComposioHQ/composio) - Integration platform providing 250+ tools for AI agents (GitHub, Slack, etc.).
- [Toolhouse](https://toolhouse.ai/) - Cloud infrastructure for equipping AI agents with tools via universal SDK.
- [Arcade AI](https://www.arcade-ai.com/) - Platform for adding tools and integrations to AI agents.
- [E2B](https://github.com/e2b-dev/e2b) - Open-source cloud runtime for AI agents with secure sandboxed code execution.
- [Modal](https://modal.com/) - Serverless cloud for running AI agent workloads with GPU support.
- [Firecrawl](https://github.com/mendableai/firecrawl) - Turn any website into LLM-ready structured data for agent consumption.
- [Crawl4AI](https://github.com/unclecode/crawl4ai) - Open-source web crawler optimized for LLM and AI agent data extraction.

### Orchestration

- [Prefect](https://github.com/PrefectHQ/prefect) - Workflow orchestration for data pipelines and agentic workflows.
- [Temporal](https://temporal.io/) - Durable execution platform for reliable agent workflow orchestration.
- [Dagster](https://github.com/dagster-io/dagster) - Data orchestration platform with built-in AI/ML pipeline support.
- [Instructor](https://github.com/jxnl/instructor) - Library for structured output extraction from LLMs using Pydantic models.
- [Outlines](https://github.com/outlines-dev/outlines) - Structured generation framework for reliable LLM outputs.
- [Guidance](https://github.com/guidance-ai/guidance) - Microsoft's language for controlling large language models with templates.

## Coding Agents

*AI agents that write, edit, debug, and manage code.*

- [Claude Code](https://docs.anthropic.com/en/docs/claude-code) - Anthropic's agentic coding tool that operates directly in the terminal.
- [NotFair](https://github.com/nowork-studio/NotFair) - Open-source Claude Code skills for SEO, Google Ads, and Meta Ads, connecting to Google Ads MCP, Meta Ads MCP, Google Search Console MCP, and Google Analytics (GA4) MCP.
- [Cursor](https://cursor.sh/) - AI-first code editor built on VS Code with integrated agent capabilities.
- [GitHub Copilot](https://github.com/features/copilot) - AI pair programmer with agent mode for autonomous code generation.
- [Aider](https://github.com/paul-gauthier/aider) - AI pair programming in your terminal — edit code with GPT and Claude.
- [OpenHands (OpenDevin)](https://github.com/All-Hands-AI/OpenHands) - Platform for autonomous software development agents.
- [Bolt.new](https://bolt.new/) - Browser-based AI agent that scaffolds, edits, and deploys full-stack apps.
- [Cline](https://github.com/cline/cline) - Autonomous coding agent in VS Code with ability to create/edit files and run commands.
- [Continue](https://github.com/continuedev/continue) - Open-source AI code assistant IDE extension with agent capabilities.
- [Windsurf](https://codeium.com/windsurf) - Agentic IDE by Codeium with Cascade flows for multi-file editing.
- [Codex CLI](https://github.com/openai/codex) - OpenAI's terminal-based coding agent powered by codex models.
- [Sweep](https://github.com/sweepai/sweep) - AI-powered junior developer that handles GitHub issues and PRs.
- [SWE-agent](https://github.com/princeton-nlp/SWE-agent) - Princeton's agent that autonomously fixes GitHub issues.
- [Devin](https://devin.ai/) - Cognition Labs' autonomous AI software engineer.
- [Tabnine](https://www.tabnine.com/) - AI code assistant with context-aware completions and chat.
- [Sourcegraph Cody](https://sourcegraph.com/cody) - AI coding assistant with codebase-wide context and agent features.
- [Replit Agent](https://replit.com/) - AI agent that builds and deploys apps from natural language descriptions.
- [v0](https://v0.dev/) - Vercel's AI-powered generative UI tool for React components.
- [Lovable](https://lovable.dev/) - AI full-stack engineer that builds production web apps from prompts.

## Research Agents

*AI agents designed for research, analysis, and information gathering.*

- [GPT Researcher](https://github.com/assafelovic/gpt-researcher) - Autonomous agent for comprehensive online research on any given topic.
- [Tavily](https://tavily.com/) - Search API optimized for AI agents and RAG applications.
- [Perplexity](https://www.perplexity.ai/) - AI-powered search engine with research agent capabilities.
- [Elicit](https://elicit.com/) - AI research assistant that automates research workflows and literature review.
- [Consensus](https://consensus.app/) - AI-powered academic search engine that finds and synthesizes research.
- [Storm](https://github.com/stanford-oval/storm) - Stanford's LLM system that writes Wikipedia-like articles from scratch.
- [GAIA Benchmark](https://huggingface.co/gaia-benchmark) - General AI Assistants benchmark for evaluating agent capabilities.
- [Khoj](https://github.com/khoj-ai/khoj) - Personal AI assistant for search and research across your data.
- [OpenScholar](https://github.com/AkariAsai/OpenScholar) - Open-source tool for synthesizing scientific literature with LLMs.
- [Scite](https://scite.ai/) - AI platform for discovering, understanding, and evaluating scientific research.

## Browser Agents

*AI agents that can navigate and interact with web browsers.*

- [Browser Use](https://github.com/browser-use/browser-use) - Library for making AI agents interact with websites via Playwright.
- [Stagehand](https://github.com/browserbase/stagehand) - AI-powered browser automation framework by Browserbase.
- [Playwright MCP](https://github.com/microsoft/playwright-mcp) - Microsoft's MCP server for browser automation via Playwright.
- [Browserbase](https://www.browserbase.com/) - Headless browser infrastructure for AI agents with anti-detection.
- [AgentQL](https://www.agentql.com/) - Query language and SDK for AI agents to interact with web pages.
- [Skyvern](https://github.com/Skyvern-AI/skyvern) - Automate browser-based workflows using LLMs and computer vision.
- [MultiOn](https://www.multion.ai/) - AI agent that can browse the web and complete tasks autonomously.
- [WebVoyager](https://github.com/MinorJerry/WebVoyager) - LMM-powered web agent that completes real-world tasks via browser.
- [Axiom](https://axiom.ai/) - Browser automation tool with no-code bot builder and AI integration.
- [LaVague](https://github.com/lavague-ai/LaVague) - Open-source large action model framework for browser automation.

## Multi-Agent Systems

*Frameworks and patterns for multiple AI agents working together.*

- [CrewAI](https://github.com/crewAIInc/crewAI) - Role-based multi-agent framework where agents collaborate as a crew.
- [AutoGen](https://github.com/microsoft/autogen) - Multi-agent conversation framework with customizable agent interactions.
- [MetaGPT](https://github.com/geekan/MetaGPT) - Multi-agent framework assigning different roles (PM, architect, engineer).
- [ChatDev](https://github.com/OpenBMB/ChatDev) - Virtual software company powered by multi-agent collaboration.
- [AgentScope](https://github.com/modelscope/agentscope) - Alibaba's multi-agent platform for building distributed agent applications.
- [STORM](https://github.com/stanford-oval/storm) - Stanford's multi-agent system for collaborative long-form content writing.
- [Swarm Intelligence](https://github.com/openai/swarm) - OpenAI's patterns for handoff and orchestration between agents.
- [Multi-Agent Debate](https://github.com/composable-models/llm_debate) - Framework for improving LLM outputs through multi-agent debate.
- [LangGraph Multi-Agent](https://langchain-ai.github.io/langgraph/concepts/multi_agent/) - LangGraph's built-in patterns for supervisor and swarm architectures.
- [AutoAgents](https://github.com/Link-AGI/AutoAgents) - Framework for automatic multi-agent generation based on task requirements.

## Evaluation and Testing

*Tools for evaluating, benchmarking, and testing AI agents.*

- [SWE-bench](https://github.com/princeton-nlp/SWE-bench) - Benchmark for evaluating LLMs on real-world software engineering problems.
- [AgentBench](https://github.com/THUDM/AgentBench) - Multi-dimensional benchmark for evaluating LLMs as agents.
- [GAIA](https://huggingface.co/gaia-benchmark) - General AI Assistants benchmark testing fundamental agent abilities.
- [WebArena](https://github.com/web-arena-x/webarena) - Realistic web environment for evaluating autonomous agents.
- [ToolBench](https://github.com/OpenBMB/ToolBench) - Open platform for training, serving, and evaluating tool-learning LLMs.
- [AgentBoard](https://github.com/hkust-nlp/AgentBoard) - Analytical evaluation board for multi-turn LLM agents.
- [Tau-bench](https://github.com/sierra-research/tau-bench) - Benchmark for evaluating language agents on real-world tasks.
- [Inspect AI](https://github.com/UKGovernmentBEIS/inspect_ai) - UK AISI's framework for evaluating LLM capabilities including agents.
- [HumanEval](https://github.com/openai/human-eval) - OpenAI benchmark for evaluating code generation agents.
- [LangSmith](https://smith.langchain.com/) - Platform for debugging, testing, and monitoring LLM agent applications.
- [Braintrust](https://www.braintrust.dev/) - Enterprise platform for evaluating and improving AI agent products.
- [Ragas](https://github.com/explodinggradients/ragas) - Evaluation framework for RAG pipelines and agent retrieval quality.
- [Patronus AI](https://www.patronus.ai/) - Automated testing and evaluation for LLM applications and agents.

## Resources

### Articles and Guides

- [Building Effective Agents](https://www.anthropic.com/engineering/building-effective-agents) - Anthropic's guide to practical agent design patterns.
- [LLM Powered Autonomous Agents](https://lilianweng.github.io/posts/2023-06-23-agent/) - Lilian Weng's comprehensive overview of LLM-based agents.
- [The Landscape of Emerging AI Agent Architectures](https://arxiv.org/abs/2404.11584) - Survey of multi-agent system architectures.
- [AI Agents That Matter](https://arxiv.org/abs/2407.01502) - Research on meaningful evaluation of AI agent systems.
- [Cognitive Architectures for Language Agents](https://arxiv.org/abs/2309.02427) - CoALA framework for understanding agent designs.
- [A Survey on Large Language Model Based Autonomous Agents](https://arxiv.org/abs/2308.11432) - Comprehensive survey of LLM-based agents.
- [ReAct: Synergizing Reasoning and Acting](https://arxiv.org/abs/2210.03629) - The foundational ReAct pattern for agent reasoning.
- [Toolformer](https://arxiv.org/abs/2302.04761) - Teaching language models to use tools autonomously.

### Newsletters and Communities

- [AI Agent Newsletter](https://www.aiagentsnewsletter.com/) - Weekly newsletter covering the AI agent ecosystem.
- [r/AutoGPT](https://www.reddit.com/r/AutoGPT/) - Reddit community for autonomous AI agent discussion.
- [AI Agents Discord](https://discord.gg/aiagents) - Community Discord for AI agent builders and researchers.
- [LangChain Discord](https://discord.gg/langchain) - Active community for LangChain and agent development.

### Courses and Tutorials

- [DeepLearning.AI Agent Courses](https://www.deeplearning.ai/) - Andrew Ng's courses on building AI agents.
- [LangChain Academy](https://academy.langchain.com/) - Free courses on LangGraph and agent development.
- [Hugging Face Agents Course](https://huggingface.co/learn/agents-course) - Free open-source course on building AI agents.
- [Microsoft AI Agents for Beginners](https://github.com/microsoft/ai-agents-for-beginners) - 10-lesson course on building AI agents.

---

## Contributing

Contributions welcome! Please read the [contribution guidelines](CONTRIBUTING.md) first.

If you find a project that should be listed here, please open a pull request. To qualify, projects should be:

- Open source or have a publicly accessible product
- Actively maintained (commits within the last 6 months)
- Related to AI agents (not just LLM wrappers)

## License

[![CC0](https://licensebuttons.net/p/zero/1.0/88x31.png)](https://creativecommons.org/publicdomain/zero/1.0/)

To the extent possible under law, the contributors have waived all copyright and related rights to this work.
