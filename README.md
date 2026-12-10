## Hi, I'm Shambhavi 👋

I build and ship AI agents in production: multi-agent systems, RAG, and the observability that keeps them reliable.

### Open source

**[Monocle](https://github.com/monocle2ai/monocle)** (Linux Foundation AI & Data): open-source tracing for AI agents and LLM apps.
**88 merged PRs**, including:
- AWS Bedrock AgentCore support
- session-level traces
- redaction of sensitive data in traces

→ [See all my merged PRs](https://github.com/monocle2ai/monocle/pulls?q=is%3Apr+author%3Ashambhavigoel-13+is%3Amerged)
(made from my work account, [@shambhavigoel-13](https://github.com/shambhavigoel-13))

### Projects

- **[followthrough](https://github.com/shambhavi-goel-1303/followthrough)**: turns a meeting transcript into approved follow-up work. Built with LangGraph: 8 agents, durable human-in-the-loop approval, hybrid RAG with citations, and an MCP task server. Includes a free demo mode, so you can run it without an API key.

### Agent demos at Okahu
*(private repos)*

- **A2A multi-agent demo:** a LangGraph travel agent and a currency agent that talk to each other over the [A2A protocol](https://a2a-protocol.org/). Its tests are built on Monocle traces and check what the agents *did*, not just what they replied: the A2A calls, which tools ran with what inputs and outputs, token use and latency.
- **Testing a remote agent:** a LangGraph supervisor agent (flight and hotel sub-agents) served over HTTP with FastAPI. The test only knows the agent's URL, yet it can check which sub-agent and tools ran, because the agent returns its own trace data with each response.

### Stack

Python · TypeScript · LangGraph · Claude / Anthropic API · AWS (Bedrock AgentCore) · MCP · OpenTelemetry
