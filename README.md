# 🚀 AgentDock

> **AI-Powered Multi-Agent Workflow Platform for Intelligent Research, Planning, Persistent Memory, and Tool Orchestration**

<p align="center">

![Python](https://img.shields.io/badge/Python-3.12-blue?style=flat-square)
![LangGraph](https://img.shields.io/badge/LangGraph-Multi--Agent-success?style=flat-square)
![LangChain](https://img.shields.io/badge/LangChain-Framework-green?style=flat-square)
![Redis](https://img.shields.io/badge/Redis-State-red?style=flat-square)
![Neo4j](https://img.shields.io/badge/Neo4j-Graph%20DB-blue?style=flat-square)
![Qdrant](https://img.shields.io/badge/Qdrant-Vector%20DB-purple?style=flat-square)
![License](https://img.shields.io/badge/License-MIT-yellow?style=flat-square)

</p>

---

## 📖 Overview

AgentDock is a production-ready multi-agent AI platform that combines **LangGraph**, **LangChain**, **Redis**, **Neo4j**, **Qdrant**, and **Perplexica** to automate complex reasoning and research workflows.

Instead of relying on a single LLM call, AgentDock coordinates multiple specialized AI agents that collaborate to understand a request, retrieve information, execute tasks, maintain contextual memory, and generate structured responses.

The project follows a modular architecture, making it easy to integrate new agents, tools, and memory providers while keeping the workflow scalable and maintainable.

---

## ✨ Features

- 🤖 Multi-agent orchestration using LangGraph
- 🔍 AI-powered web research with Perplexica
- 🧠 Persistent memory with Buddy Memory
- 💾 Redis-based workflow checkpointing
- 📚 Vector search using Qdrant
- 🌐 Graph-based memory using Neo4j
- ⚡ Fully asynchronous execution
- 🔧 Modular and extensible architecture
- 🛡️ Environment-based configuration
- 📈 Production-ready workflow design

---

## 🏗 Architecture

```text
                User Request
                     │
                     ▼
             Planning Agent
                     │
        ┌────────────┼────────────┐
        ▼            ▼            ▼
 Research Agent  Memory Agent  Tool Agent
        │            │            │
        └────────────┼────────────┘
                     ▼
           Response Synthesizer
                     │
                     ▼
              Final Response
```

The orchestrator manages communication between agents, allowing each component to focus on a specific responsibility while maintaining a shared workflow state.

---

## 🛠 Technology Stack

| Category | Technology |
|----------|------------|
| Language | Python 3.12 |
| Agent Framework | LangGraph |
| LLM Framework | LangChain |
| Memory | Buddy Memory |
| Vector Database | Qdrant |
| Graph Database | Neo4j |
| State Management | Redis |
| Search | Perplexica + SearXNG |
| Runtime | asyncio |
| Version Control | Git |
---

# 📂 Project Structure

The repository follows a modular layout where each component has a well-defined responsibility.

```text
AgentDock
│
├── src/
│   ├── agents/
│   │   ├── execution_agent.py
│   │   ├── perplexica_search_agent.py
│   │   └── planning_agent.py
│   │
│   ├── orchestrator.py
│   ├── memory_bridge.py
│   ├── config.py
│   └── logging_config.py
│
├── examples/
│
├── tests/
│
├── demo_research.py
├── start_services.sh
├── SETUP.md
├── requirements.txt
└── README.md
```

### Directory Overview

| Directory | Description |
|-----------|-------------|
| `src/agents` | AI agents responsible for planning, execution and research |
| `src/orchestrator.py` | Coordinates communication between all agents |
| `src/memory_bridge.py` | Connects the workflow with Buddy Memory |
| `src/config.py` | Application configuration and environment settings |
| `examples/` | Sample implementations and usage examples |
| `tests/` | Unit and integration tests |

---

# ⚙️ Installation

## Prerequisites

Before installing AgentDock, ensure you have:

- Python **3.12** or later
- Git
- Redis Server
- Node.js (required for Perplexica)
- Docker *(optional but recommended)*

---

## Clone Repository

```bash
git clone https://github.com/tejasc745/AgentDock.git

cd AgentDock
```

---

## Create Virtual Environment

### Windows

```bash
python -m venv venv

venv\Scripts\activate
```

### macOS / Linux

```bash
python3 -m venv venv

source venv/bin/activate
```

---

## Install Dependencies

```bash
pip install -r requirements.txt
```

---

# 🔑 Configuration

Create a `.env` file in the project root and configure the required environment variables.

Example:

```env
OPENAI_API_KEY=

ANTHROPIC_API_KEY=

GROQ_API_KEY=

REDIS_URL=

QDRANT_URL=

QDRANT_API_KEY=

NEO4J_URI=

NEO4J_USERNAME=

NEO4J_PASSWORD=
```

For detailed configuration instructions, refer to the **SETUP.md** file included in the repository.

---

# 🚀 Running the Project

Start all required services:

```bash
./start_services.sh
```

Run the demo workflow:

```bash
python demo_research.py
```

To integrate AgentDock into your own application, import the orchestrator and initialize the required agents as shown in the examples directory.
---
---

# 🚀 Running AgentDock

Start all required services:

```bash
./start_services.sh
```

Run the research demo:

```bash
python demo_research.py
```

For additional setup instructions and service configuration, refer to **SETUP.md**.

---

# 🔄 Workflow

```text
               User Query
                    │
                    ▼
            Planning Agent
                    │
     ┌──────────────┼──────────────┐
     ▼              ▼              ▼
 Research      Memory Lookup    Tool Calls
     │              │              │
     └──────────────┼──────────────┘
                    ▼
          Response Generation
                    │
                    ▼
              Final Response
```

Each request is decomposed into smaller tasks, executed by specialized agents, enriched with external knowledge and memory, and finally synthesized into a coherent response.

---

# 📸 Screenshots

> Add screenshots after running the project.

### Dashboard / Terminal

```text
assets/dashboard.png
```

### Agent Workflow

```text
assets/workflow.png
```

### Demo

```text
assets/demo.gif
```

---

# 🔮 Future Improvements

- Support additional LLM providers
- Multi-user session management
- Enhanced memory optimization
- More built-in AI agents
- Improved observability and monitoring

---

# 📄 License

This project is licensed under the **MIT License**.

---

# 👨‍💻 Author

**Tejas Chaudhary**

GitHub: https://github.com/tejasc745

If you found this project useful, consider giving it a ⭐ on GitHub.