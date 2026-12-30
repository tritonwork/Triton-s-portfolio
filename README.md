# AI Engineering, Machine Learning & Analytics Portfolio

Welcome to my project portfolio spanning **Agentic AI Systems**, **Machine Learning**, **Operations Research / Optimization**, and **Business Intelligence**.

## Featured Project

### [Out-of-Stock (OOS) Order Substitution AI Agent](https://github.com/tritonwork/oos-substitution-agent)
An omni-channel retail AI agent that proactively handles out-of-stock order cancellations by recommending in-stock semantic alternatives, supporting multi-turn search refinements (price, specs, brand), applying a $10 goodwill price-match policy, and executing substitutions or refunds only after explicit customer confirmation.

- **Stack:** Microsoft Foundry (`agent-framework-foundry`), FastMCP (4 scoped read/write tools), ChromaDB RAG (`stock_qty > 0` metadata filtering), SQLite, Pydantic, OpenTelemetry, Streamlit
- **Engineering & Responsible AI:** Zero hallucinated inventory checks, human-in-the-loop confirmation gates, idempotent write operations, 6-case `pytest` evaluation suite, and GitHub Actions CI

## Projects in This Repository

| Area | Project | Focus |
|---|---|---|
| **Machine Learning** | Machine Learning Models for a Beer Dataset (`.ipynb`) | Supervised modeling, feature engineering, and model evaluation |
| **Reinforcement Learning & Search** | Dijkstra's Algorithm, Value & Policy Iteration | Shortest-path graph search and Markov Decision Process (MDP) dynamic programming |
| **Operations Research** | Linear Programming & Integer Programming | Constrained optimization modeling and decision analysis |
| **Business Intelligence** | [Tableau Sales Dashboards](./Tableau%20Sales%20Dashboards.pdf) | Interactive KPI reporting and executive sales visualization |

## Core Skills & Tooling
- **AI & Agents:** Microsoft Foundry, Microsoft Agent Framework, MCP (FastMCP), RAG / Vector Search (ChromaDB), Prompt & Tool Guardrails, Agent Evaluation
- **Languages & Data:** Python, SQL, Pydantic, Pandas, Scikit-learn, Pytest
- **Observability & DevOps:** OpenTelemetry, Azure CLI & RBAC, Git, GitHub Actions CI/CD
- **Analytics & Optimization:** Tableau, Linear & Integer Programming, Dynamic Programming
