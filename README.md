# SwanDefend

> Hybrid local/cloud algorithmic trading platform driven by three AI agents.

## Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                        SwanDefend                               │
├──────────┬──────────┬──────────┬──────────┬─────────────────────┤
│ Frontend │ Backend  │   MCP    │  Kafka   │   Neo4j             │
│ (Next.js)│ (FastAPI │  Server  │ Streams  │   Knowledge         │
│          │ LangGraph│ (FastMCP)│          │   Graph             │
└────┬─────┴────┬─────┴────┬─────┴────┬─────┴────┬────────────────┘
     │          │          │          │           │
     │   REST/WS│    MCP   │  Kafka   │   Bolt   │
     │◄────────►│◄────────►│◄────────►│◄─────────►│
     │          │          │          │           │
```

## AI Agents

| Agent | Role | Backing |
|-------|------|---------|
| **Sentinel** | Risk monitoring & circuit breakers | LangGraph + MCP tools |
| **Strategist** | Signal generation & trade execution | LangGraph + MCP tools |
| **Analyst** | Market research & knowledge graph maintenance | LangGraph + Neo4j |

## Project Structure

```
SwanDefend/
├── .agents/            # Antigravity workspace configuration
│   ├── AGENTS.md       # Agent persona definitions
│   └── workflows/      # Custom slash command workflows
├── frontend/           # Next.js application
├── backend/            # FastAPI + LangGraph orchestrator
├── mcp_server/         # FastMCP tool server
├── kafka_streams/      # Data ingestion scripts
├── neo4j_data/         # Neo4j database volume mount
├── specs/              # Technical specifications (per component)
└── docker-compose.yml  # Full-stack orchestration
```

## Quick Start

```bash
# 1. Start infrastructure
docker-compose up -d

# 2. Install backend
cd backend && pip install -r requirements.txt

# 3. Install frontend
cd frontend && npm install && npm run dev
```

## License

Proprietary — All rights reserved.
