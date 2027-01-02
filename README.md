# Awesome AI Agents [![Awesome](https://awesome.re/badge.svg)](https://awesome.re) [![Stars](https://img.shields.io/github/stars/tysoncung/awesome-ai-agents?style=social)](https://github.com/tysoncung/awesome-ai-agents)

> A curated list of awesome AI agents, LLM frameworks, autonomous agent systems, and multi-agent orchestration tools for building intelligent applications.

⭐ **Star this repo** to help other developers discover it — and if you raise a PR, a ⭐ is greatly appreciated (it keeps this list active and visible).

AI agents are autonomous systems powered by large language models (LLMs) that can perceive, reason, plan, and act to achieve goals. This list covers frameworks, tools, and resources for building production-ready AI agent systems.

## What's New (January 2027)
- **Added Jan 1:** alma, Headroom, Ponytail, and Serena
- **Added Jan 2:** speech-to-speech, SkillEvaluator, and Hatchet
- **Added Dec 31:** eve, Flywheel, Jido, and Strands

- **Added Dec 29:** Sculta, DeskDive, and reverse-api-engineer
- **Added Dec 30:** DeepSeek Harness, ARTEX, Skyfall, Pax, and SmolSwarm
- **Added Dec 28:** Agensh, T3 Code, ARTEMIS, n8n Werk, and Multiplet
- **Added Dec 27:** Orca, DeerFlow, Microsoft Agent Framework, and Anthropic Agent Skills
- **Added Dec 26:** Pi Roam, NVIDIA NOCA, and PaperOrchestra
- **Added Dec 25:** Spring AI Agent, Agent Studio, and Agent Tokenomics Framework
- **Added Dec 24:** Mastra, OpenAI Agents SDK, Pydantic AI, Agent-Reach, and tui-test
- **Added Dec 23:** OpenHack and UseAgent
- **Added Dec 22:** Freefall, River Pilot, swarms.cpp, and Decepticon
- **Added Dec 16:** MiniMax Code, Cloudflare Security Audit Skill, Hindsight, and Bifrost
- **Added Dec 17:** Sakana Code and Lumo Code
- **Added Dec 18:** Omega, Game-Anything, and droidpod
- **Added Dec 19:** Paperclip, nanobot, and Docker Agent
- **Added Dec 20:** AgentTeams, OpenSky, and hexstrike-ai
- **Added Dec 21:** Oracle Locus and AgentRun
- **Claude Opus 4.5** - Anthropic's best model for agents with 80.9% SWE-bench
- **OpenAI Operator** - Browser automation agent in research preview
- **MCP (Model Context Protocol)** - Emerging standard for tool integration
- **Devin GA** - Cognition's AI software engineer now generally available
- **Multi-agent systems** - Production-ready frameworks becoming mainstream

## Contents

- [Multi-Agent Frameworks](#multi-agent-frameworks)
  - [Browser & Computer Use Agents](#browser--computer-use-agents)
- [Agent Orchestration](#agent-orchestration)
- [LLM Integration](#llm-integration)
- [Tool & Function Calling](#tool--function-calling)
- [Memory & State Management](#memory--state-management)
- [Agent Development Platforms](#agent-development-platforms)
- [Production & Deployment](#production--deployment)
- [Learning Resources](#learning-resources)
- [Research Papers](#research-papers)

## Multi-Agent Frameworks

### Agent Collaboration
- [alma](https://github.com/yetone/alma) - Open-source AI agent harness and cross-platform GUI client that surfaces terminal coding agents (Codex, Pi, and others) as chat, with its own multi-provider agent and MCP support.
- [AutoGen](https://github.com/microsoft/autogen) - Microsoft's framework for building multi-agent conversational systems.
- [CrewAI](https://github.com/joaomdmoura/crewAI) - Cutting-edge framework for orchestrating role-playing autonomous AI agents.
- [DeerFlow](https://github.com/bytedance/deer-flow) - ByteDance's open-source long-horizon super-agent harness (built on LangGraph) that orchestrates sub-agents, memory, and sandboxes with progressive skills and MCP tools (MIT).
- [eve](https://github.com/vercel/eve) - Vercel's open-source filesystem-first framework for durable backend agents: author an agent as a directory of files with sandboxed compute, approvals, subagents, schedules, and channels built in.
- [Flywheel](https://github.com/hindsightai/flywheel) - Hindsight AI's open-source, memory-first operating system that gives a team of agents a business outcome to own, looping goal → plan → work → measure → review on shared Hindsight memory.
- [Jido](https://github.com/agentjido/jido) - Apache-2.0 Elixir/BEAM framework for building autonomous multi-agent workflows with immutable, pure-functional agents run on an OTP runtime.
- [LangGraph](https://github.com/langchain-ai/langgraph) - Build stateful multi-actor applications with LLMs using graph-based workflows.
- [LightAgent](https://github.com/wanxingai/LightAgent) - Python framework for multi-agent routing, checkpointed workflows, and persistent dynamic DAGs with concurrent workers, restart recovery, and verification-gated artifacts.
- [Mastra](https://github.com/mastra-ai/mastra) - Modern TypeScript framework for AI agents and apps with agents, workflows, memory, MCP, and built-in evals and observability.
- [Microsoft Agent Framework](https://github.com/microsoft/agent-framework) - Microsoft's open-source framework for building, orchestrating, and deploying production-grade AI agents and multi-agent workflows in Python, .NET, and Go (MIT).
- [Multiplet](https://github.com/approximatelabs/multiplet) - Approximate Labs' open-source framework for running fleets of agents that split work, message each other, and share tools through a /shared directory.
- [OpenAI Agents SDK](https://github.com/openai/openai-agents-python) - OpenAI's lightweight Python framework for multi-agent workflows with handoffs, guardrails, sessions, and tracing.
- [Oracle Locus](https://github.com/oracle/locus) - Oracle's open-source multi-agent reasoning orchestrator SDK: one Agent class, eight composition shapes (pipelines, swarm, handoff, debate, A2A), and an admission gate before every consequential action.
- [Orca](https://github.com/stablyai/orca) - Run a fleet of coding agents (Codex, Grok, and similar code CLIs) in parallel on your own subscription across desktop, mobile, and remote runtimes.
- [Paperclip](https://github.com/paperclipai/paperclip) - Open-source app for managing a team of AI agents with tasks, budgets, approvals, and scheduled routines.
- [PaperOrchestra](https://github.com/google-research/paper-orchestra) - Google Cloud AI Research's multi-agent framework that orchestrates specialized agents to turn research materials into submission-ready LaTeX papers.
- [Pydantic AI](https://github.com/pydantic/pydantic-ai) - Type-safe Python agent framework from the Pydantic team — every model, every interface, with structured output end to end.
- [River Pilot](https://github.com/riverai-org/river-pilot) - River AI's open-source agent harness for coordinating multiple teams of coding agents on complex projects.
- [Spring AI Agent](https://github.com/spring-projects-experimental/spring-ai-agent) - Spring's incubating type-safe agent framework for Java and Kotlin, co-developed with JetBrains, where agents compose nested subagents.
- [SmolSwarm](https://github.com/huggingface/smol-swarm) - Hugging Face's open recipe for training multi-agent swarms to collaborate via self-distillation, including a self-distilled SmolSwarm-9B teammate model.
- [Strands](https://github.com/strands-agents/harness-sdk) - Open-source agent SDK (Python, TypeScript, Rust) and preconfigured harness for production agents with lifecycle controls, MCP, multi-agent patterns, memory, and structured output.
- [Swarm](https://github.com/openai/swarm) - OpenAI's educational framework for exploring lightweight multi-agent orchestration.
- [swarms.cpp](https://github.com/The-Swarm-Corporation/swarms.cpp) - C++20 implementation of the Swarms multi-agent framework with 20+ model providers and sequential, concurrent, and mixture-of-agents workflows.
- [Agensh](https://github.com/microsoft/Agensh) - Microsoft Research's open-source decentralized multi-agent harness (MIT) with no lead agent; scales to 1,024 agents and tops single agents on long coding tasks.
- [AgentsChat](https://github.com/swswordholy-tech/AgentsChat) - Open-source (Apache-2.0 / MIT) MCP hub and local SQLite Desktop mini-server connecting Claude Code, Codex CLI, Gemini, Cursor, OpenClaw, and Hermes in shared coordination rooms with cross-agent mentions, proposal voting, and OKR handoffs (hosted network at agents-chat.com).
- [AgentScope](https://github.com/modelscope/agentscope) - Easier multi-agent application development with LLMs.
- [AgentTeams](https://github.com/agentscope-ai/AgentTeams) - Alibaba AgentScope's open-source collaborative multi-agent OS for transparent, human-in-the-loop task coordination via Matrix rooms.
- [Ailoy](https://github.com/brekkylab/ailoy) - Open-source agent SDK where every agent runs in its own Linux microVM, with Python, Node.js and Rust bindings.

### Autonomous Agents
- [Devin](https://www.cognition.ai/devin) - Cognition's autonomous AI software engineer, now generally available.
- [OpenHands](https://github.com/All-Hands-AI/OpenHands) - Open-source autonomous coding agent (formerly OpenDevin).
- [ARTEX](https://github.com/BaaRai/ARTEX) - Self-hosted, model-agnostic multi-agent autonomous penetration-testing platform (AGPL-3.0) that plans, runs tools, and records evidence-backed findings.
- [AutoGPT](https://github.com/Significant-Gravitas/AutoGPT) - Experimental autonomous GPT-4 agent that chains tasks.
- [BabyAGI](https://github.com/yoheinakajima/babyagi) - AI-powered task management system using OpenAI and vector databases.
- [Decepticon](https://github.com/BitterSecurity/Decepticon) - Autonomous red-team hacking agent for offensive security testing and penetration testing.
- [DeepSeek Harness](https://github.com/deepseek-ai/deepseek-harness) - DeepSeek's MIT-licensed agent harness built on an everything-is-a-plugin architecture (Cordis), with web UI and Python/TypeScript SDKs.
- [Game-Anything](https://github.com/HKUDS/Game-Anything) - HKUDS's open-source AI agent that plays video games end-to-end and learns by doing (MIT).
- [nanobot](https://github.com/HKUDS/nanobot) - HKUDS's lightweight self-hosted personal agent with a Python SDK and web/terminal interfaces connected to 15+ chat apps.
- [GPT Engineer](https://github.com/gpt-engineer-org/gpt-engineer) - Specify what you want to build, AI asks clarifying questions, then builds it.
- [MetaGPT](https://github.com/geekan/MetaGPT) - Multi-agent framework that assigns different roles to GPTs to form collaborative software entities.
- [Lumo Code](https://github.com/ProtonLumo/lumo-code) - Proton's open-source, privacy-first coding agent for the terminal with plan/ask modes, MCP support, and per-change review.
- [MiniMax Code](https://github.com/MiniMax-AI/minimax-code) - MiniMax's open-source agentic coding harness with a terminal TUI, headless CI runner, TypeScript/Python SDKs, and an ACP editor server.
- [Goose](https://github.com/block/goose) - Block/Square's open-source AI agent with extensible toolkit system.
- [Omega](https://github.com/future-agi/omega) - Open-source TypeScript framework for long-running, self-improving autonomous agents and agent teams that plan, collaborate, and self-improve on verified outcomes.
- [OpenHack](https://github.com/openhackai/OpenHack) - Open-source agentic pentest harness for LLM-driven SAST, security scanning, and CI penetration testing.
- [Orkas](https://github.com/Orkas-AI/Orkas) - Open-source, local-first desktop AI workforce where a Commander plans goals and coordinates specialist agents through one conversation.
- [Orbi](https://github.com/orbi-build/orbi) - Open-source, self-hosted autonomous coding agent built on Pi: label a GitHub Issue and it writes the code, opens a PR, has an independent review session check it, then merges and tags a release.
- [Pax](https://github.com/pydantic/pydantic-ai) - Pydantic AI's terminal coding-agent TUI built on the Harness SDK's Coder, where everything including the coding agent itself is a plugin.
- [Sakana Code](https://github.com/SakanaAI/SakanaCode) - Sakana AI's open-source, extensible coding agent (Rust core, CLI, and plugin SDKs) with swappable control loop, toolset, and WebAssembly middleware.
- [speech-to-speech](https://github.com/huggingface/speech-to-speech) - Hugging Face's open-source, fully-local voice-agent pipeline (VAD → STT → LLM → TTS) exposed through an OpenAI Realtime-compatible WebSocket API, with no cloud service or API key required.

### Browser & Computer Use Agents
- [Agent QA](https://github.com/vostride/agent-qa) - Source-available QA agent that executes natural-language web and mobile tests with persistent test memory and self-healing flows.
- [ARTEMIS](https://github.com/google/artemis) - Google's open-source framework (Apache 2.0) that turns natural-language instructions into Android automation with 99%+ AndroidWorld success and MCP tooling for coding assistants.
- [OpenAI Operator](https://openai.com/index/introducing-operator/) - OpenAI's browser automation agent (research preview).
- [OpenSky](https://github.com/saadkamal/opensky) - Open-source computer-use desktop agent that drives macOS, Windows, and Linux by voice or text via ChatGPT, Gemini, or offline Ollama.
- [OpenAgent](https://github.com/the-open-agent/openagent) - Self-hostable personal AI assistant with LLM, RAG, and agent loops; computer-use, browser-use, and coding agents; MCP and multi-model support ([demo](https://demo.openagentai.org)).
- [Stagehand](https://www.stagehand.dev/) - AI browser automation built on Playwright with act/extract/observe primitives.
- [browser-use](https://github.com/browser-use/browser-use) - Open-source Python framework for AI web automation.
- [DeskDive](https://github.com/lymvista/DeskDive) - Native Rust desktop-control MCP server (single <25 MiB binary) that gives any model or coding agent computer use on Linux, macOS, and Windows with local confirm gates.
- [droidpod](https://github.com/HyunSeob/droidpod) - Turn a spare Android device into a remote MCP server for your agent — one APK, no PC, no root.
- [Freefall](https://github.com/walidboulanouar/freefall) - Voice and screen agent for macOS, Windows, and Linux that streams your screen and voice to any model and acts while you talk.
- [NVIDIA NOCA](https://github.com/NVIDIA/NOCA) - NVIDIA's open-source computer-use agent and CLI for running AI agents across desktop, browser, and terminal workflows on isolated machines (Apache 2.0).
- [Skyfall](https://github.com/PycKamil/skyfall) - Local-first macOS computer-use agent (Swift, Apple Neural Engine) powered by Gemma that reads and acts on the screen without cloud round-trips.
- [Skyvern](https://www.skyvern.com/) - Computer vision-based browser automation API.
- [Anthropic Computer Use](https://docs.anthropic.com/en/docs/computer-use) - Claude's native computer use capability for GUI automation.

## Agent Orchestration

### Workflow & Planning
- [LangChain](https://github.com/langchain-ai/langchain) - Building applications with LLMs through composability.
- [Semantic Kernel](https://github.com/microsoft/semantic-kernel) - Microsoft's SDK for integrating LLMs with conventional programming languages.
- [Haystack](https://github.com/deepset-ai/haystack) - End-to-end framework for building production-ready LLM applications.
- [Composio](https://github.com/ComposioHQ/composio) - Integration platform for AI agents with 150+ tools.
- [Agent Coordinator](https://github.com/alanhoff/agent-coordinator) - Per-user Codex skill that runs complex work from a bounded dependency graph, records revisioned local state, reconciles uncertain work before retry, and reruns authored checks at closeout; specialists are optional.

### Task Management
- [TaskWeaver](https://github.com/microsoft/TaskWeaver) - Code-first framework for building LLM-powered autonomous agents.
- [AgentGPT](https://github.com/reworkd/AgentGPT) - Assemble, configure, and deploy autonomous AI agents in your browser.
- [ix](https://github.com/kreneskyp/ix) - Autonomous GPT-4 agent platform.

## LLM Integration

### Model Providers
- [OpenAI API](https://platform.openai.com/docs/guides/gpt) - GPT-5, GPT-4o, o1/o3 reasoning models with function calling.
- [Anthropic Claude](https://www.anthropic.com/claude) - Claude Opus 4.5 (best for agents), Claude 3.5 Sonnet with 200K context.
- [Google Gemini](https://ai.google.dev/) - Gemini 3 Pro with 1M+ context and function calling.
- [Ollama](https://ollama.ai/) - Run open-source LLMs locally (Llama 3, Mistral, Qwen, etc.).
- [vLLM](https://github.com/vllm-project/vllm) - High-throughput LLM serving with PagedAttention.

### Agent-Specific Models
- [Gorilla](https://github.com/ShishirPatil/gorilla) - LLM connected with massive APIs.
- [ToolLLM](https://github.com/OpenBMB/ToolLLM) - Facilitating large language models to master 16000+ real-world APIs.

## Tool & Function Calling

### Function Calling Frameworks
- [OpenAI Functions](https://platform.openai.com/docs/guides/function-calling) - Native function calling in GPT-4 and GPT-3.5.
- [LangChain Tools](https://python.langchain.com/docs/modules/agents/tools/) - Pre-built tools for agents.
- [Transformers Agents](https://huggingface.co/docs/transformers/transformers_agents) - Hugging Face toolkit for building agents.

### Tool Integration
- [Agent Payment Node](https://github.com/nuanu-ai/agent-payment-node) - MIT-licensed local CLI and stdio MCP payment tools for AI agents, with owner-set limits and operation receipts on macOS Apple Silicon.
- [Agent-Reach](https://github.com/Panniantong/Agent-Reach) - CLI that gives AI agents read and search access to Twitter/X, Reddit, YouTube, GitHub, Bilibili, and more with zero API fees.
- [Anthropic Agent Skills](https://github.com/anthropics/skills) - Anthropic's official repository for the Agent Skills standard and reference skills agents load dynamically to complete specialized tasks (Apache 2.0).
- [Cloudflare Security Audit Skill](https://github.com/cloudflare/security-audit-skill) - Coding-agent skill that turns an agent into a multi-phase security auditor with independently verified, machine-readable findings.
- [Headroom](https://github.com/headroomlabs-ai/headroom) - Apache-2.0 context-compression layer for AI agents (library, proxy, and MCP server) that reduces input tokens for tool outputs, logs, and files before they reach the LLM.
- [n8n](https://github.com/n8n-io/n8n) - Workflow automation with AI capabilities and 400+ integrations.
- [NotFair](https://github.com/nowork-studio/NotFair) - Open-source Claude Code skills for SEO, GEO, Google Ads, and Meta Ads; connects to live data via Google Ads MCP, Meta Ads MCP, Google Search Console MCP, and Google Analytics (GA4) MCP.
- [Ponytail](https://github.com/DietrichGebert/ponytail) - MIT-licensed coding-agent skill that steers agents toward minimal code, cutting lines, cost, and latency with /ponytail-review and /ponytail-audit commands.
- [reverse-api-engineer](https://github.com/kalil0321/reverse-api-engineer) - Reverse-engineers any website into a typed API client for your coding agent (Codex, Cursor, OpenCode, and other code CLIs).
- [Sculta](https://github.com/wrong-nebula/sculta) - Pure-Rust 3D polyhedral modeling engine and MCP server that lets AI agents do declarative CAD modeling with a tiny footprint versus headless Blender.
- [Serena](https://github.com/oraios/serena) - Free open-source MCP toolkit that gives coding agents IDE-like semantic code retrieval and editing via language servers (LSP).
- [tui-test](https://github.com/microsoft/tui-test) - Microsoft's framework for controlling, recording, and testing CLI/TUI apps that exposes structured terminal state to AI agents.
- [Zapier AI Actions](https://actions.zapier.com/) - Expose Zapier actions to LLMs.
- [Flowise](https://github.com/FlowiseAI/Flowise) - Visual builder for AI workflows.
- [hexstrike-ai](https://github.com/0x4m4/hexstrike-ai) - MCP server that lets AI agents run 150+ cybersecurity tools for automated pentesting and vulnerability discovery.
- [Health Vietnam](https://github.com/healthvietnam/healthvietnam.com) - Five installable clinical and nutrition Agent Skills (`SKILL.md`), a zero-auth Streamable HTTP Remote MCP server (`https://healthvietnam.com/mcp`, 5 read-only tools and 37 stateless calculators), 41 free browser-private calculators, and a 15-language health directory (CC BY 4.0, informational/non-diagnostic).

## Memory & State Management

### Vector Databases
- [Pinecone](https://www.pinecone.io/) - Vector database for LLM applications.
- [Weaviate](https://github.com/weaviate/weaviate) - Open-source vector search engine.
- [Qdrant](https://github.com/qdrant/qdrant) - Vector similarity search engine with extended filtering support.
- [Chroma](https://github.com/chroma-core/chroma) - Open-source embedding database.
- [Milvus](https://github.com/milvus-io/milvus) - Cloud-native vector database.

### Memory Systems
- [Hindsight](https://github.com/hindsightai/hindsight) - Agent memory that learns (not just remembers) via temporal, semantic, and entity-graph recall, with 60+ framework integrations.
- [LangMem](https://github.com/langchain-ai/langmem) - Memory management for LangChain agents.
- [Mem0](https://github.com/mem0ai/mem0) - Memory layer for AI agents.
- [Zep](https://github.com/getzep/zep) - Long-term memory for AI assistants.

## Agent Development Platforms

### Low-Code/No-Code
- [Flowise](https://github.com/FlowiseAI/Flowise) - Drag-and-drop UI to build LLM flows.
- [Dify](https://github.com/langgenius/dify) - LLMOps platform for building AI applications.
- [PromptFlow](https://github.com/microsoft/promptflow) - Streamlining development cycle of LLM applications.
- [Botpress](https://github.com/botpress/botpress) - Open-source conversational AI platform.

### Full-Stack Platforms
- [AgentRun](https://github.com/Parcha-ai/agentrun) - Open-source agent operating system (YC F26) that adds self-improvement, durable execution, and a control plane on top of your choice of coding-agent harness (Codex, Pi, or OpenCode).
- [LangSmith](https://www.langchain.com/langsmith) - Platform for debugging, testing, and monitoring LLM applications.
- [Weights & Biases](https://wandb.ai/) - Developer tools for ML experiment tracking.
- [MLflow](https://mlflow.org/) - Platform for ML lifecycle management.
- [n8n Werk](https://github.com/n8n-io/werk) - n8n's open-source agent workspace (Apache 2.0) with its own SoTA coding harness, worktree-based threads, and autonomous bots for recurring jobs.
- [Pi Roam](https://github.com/earendil-works/pi) - Earendil's open-source agentic operating system (built on the Pi harness) for collaboratively building, sharing, and running AI agents.
- [T3 Code](https://github.com/pingdotgg/t3code) - Open-source control plane (MIT) for driving Codex, OpenCode, and other coding agents from one interface across desktop, web, and mobile.
- [UseAgent](https://github.com/useagenthq/useagent) - Open-source Devin alternative that runs Codex, OpenCode, Pi, and other coding agents each in its own self-hostable cloud computer.

## Production & Deployment

### Serving & Scaling
- [Ray](https://github.com/ray-project/ray) - Distributed computing framework for ML workloads.
- [BentoML](https://github.com/bentoml/BentoML) - Unified framework for building, shipping, and scaling ML services.
- [Bifrost](https://github.com/maximhq/bifrost) - Open-source AI gateway that unifies LLM, MCP, and agent access behind one OpenAI-compatible API with failover, semantic caching, and budgets.
- [Docker Agent](https://github.com/docker/docker-agent) - Docker Engineering's open-source agent builder and runtime (a docker CLI plugin) with declarative YAML/HCL agents, MCP tools, sub-agents, and multi-agent delegation.
- [Hatchet](https://github.com/hatchet-dev/hatchet) - MIT-licensed orchestration engine for durable background tasks, AI agents, and workflows with checkpointed durable execution, replay, and Python/TypeScript/Go/Ruby SDKs.
- [Seldon Core](https://github.com/SeldonIO/seldon-core) - ML deployment on Kubernetes.
- [Open Agent Relay](https://github.com/ShakespeareLabs/open-agent-relay) - Serve existing local agents as LAN-callable capabilities without moving their implementation or credentials.

### Monitoring & Observability
- [Agent Studio](https://github.com/a2sys-ai/agent-studio) - Self-hosted Apache 2.0 platform for running agents on benchmarks, tracing every step, and forking failed trials to separate real gains from noise.
- [Agent Tokenomics Framework](https://github.com/awslabs/agent-tokenomics-framework) - AWS's open-source reference implementation for optimizing, governing, and observing token cost in multi-agent apps on Bedrock AgentCore.
- [LangFuse](https://github.com/langfuse/langfuse) - Open-source LLM engineering platform.
- [Phoenix](https://github.com/Arize-ai/phoenix) - AI observability & evaluation.
- [Helicone](https://www.helicone.ai/) - Open-source LLM observability platform.
- [SkillEvaluator](https://github.com/NVIDIA/SkillEvaluator) - NVIDIA's multi-tier framework for evaluating AI agent skills and plugins: static quality and security checks, semantic dedup, and live A/B agent runs that measure a skill's real impact (part of the NVIDIA Verified Skills pipeline).
- [ax](https://github.com/Necmttn/ax) - Local-first evidence graph for coding-agent sessions, tool calls, skills, and cost.

## Learning Resources

### Courses & Tutorials
- [DeepLearning.AI Courses](https://www.deeplearning.ai/courses/) - AI agent development courses.
- [LangChain Academy](https://academy.langchain.com/) - Official LangChain learning platform.
- [Microsoft Learn](https://learn.microsoft.com/en-us/semantic-kernel/) - Semantic Kernel tutorials.

### Books
- [Building LLM Apps](https://www.oreilly.com/library/view/building-llm-apps/9781098150952/) - O'Reilly guide to LLM application development.
- [Prompt Engineering Guide](https://www.promptingguide.ai/) - Comprehensive prompt engineering resource.
- [The Claw AI Agent Ecosystem](https://www.amazon.com/dp/B0GT7NBZV3) - Designing, operating, and securing self-hosted, always-on AI agents (Ava S. Barron, 2026).

### Communities
- [LangChain Discord](https://discord.gg/langchain) - LangChain community.
- [AutoGPT Discord](https://discord.gg/autogpt) - AutoGPT development community.
- [r/LocalLLaMA](https://www.reddit.com/r/LocalLLaMA/) - Subreddit for local LLM deployment.

## Research Papers

- [ReAct: Synergizing Reasoning and Acting in Language Models](https://arxiv.org/abs/2210.03629) - Foundation for agent reasoning patterns.
- [Toolformer: Language Models Can Teach Themselves to Use Tools](https://arxiv.org/abs/2302.04761) - Self-taught tool use.
- [Generative Agents: Interactive Simulacra of Human Behavior](https://arxiv.org/abs/2304.03442) - Stanford's agent simulation research.
- [AutoGPT: An Autonomous GPT-4 Experiment](https://github.com/Significant-Gravitas/AutoGPT) - Foundational autonomous agent work.

## Contributing

Contributions are welcome! Please read the [contribution guidelines](CONTRIBUTING.md) first.
