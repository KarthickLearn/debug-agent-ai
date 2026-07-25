# Spring AI Debug Agent

> An Agentic AI platform for enterprise Spring Boot applications.

Spring AI Debug Agent is an intelligent debugging platform built using LangGraph and LangChain that understands an entire Java application like a senior software architect.

Instead of acting as a traditional chatbot, the system behaves like an AI Debug Engineer capable of planning, reasoning, using tools, reconstructing request execution, querying databases, analyzing logs, and explaining failures step-by-step while streaming its reasoning to an interactive frontend.

---

# Vision

Modern enterprise applications are difficult to debug because information is spread across:

- Java source code
- Spring configuration
- Runtime logs
- Database
- REST APIs
- Kafka
- YAML
- Architecture
- Microservices

Spring AI Debug Agent unifies all these knowledge sources into a single intelligent debugging agent.

The long-term goal is to build an AI teammate capable of understanding a production system like an experienced software architect.

---

# Core Features

## AI Agent

Unlike traditional RAG systems, this project uses an Agent architecture.

The agent can

- Understand the developer's question
- Decide what information is required
- Call appropriate tools
- Analyze retrieved information
- Build execution flow
- Explain the root cause
- Suggest fixes
- Stream reasoning to the UI

---

## Intelligent Code Understanding

Supports

- Java
- Spring Boot
- REST APIs
- Services
- Repositories
- DTOs
- Entities
- Configuration
- XML
- SQL
- OpenAPI

---

## Graph Understanding

Graphiti-generated graphs are used to reconstruct execution flow between components.

Controller
↓

Service
↓

Repository
↓

Database

↓

External Services

---

## Interactive Debugging

The frontend receives real-time events from the AI agent.

Instead of waiting for a final answer, users see the debugging process unfold live.

Example

✔ Loading project

✔ Searching BookingController

✔ Reading BookingService

✔ Found InventoryService

✔ Loading configuration

✔ Connecting database

✔ Checking transaction

✔ Root cause identified

This provides a transparent and interactive debugging experience.

---

## Tool Calling

The AI agent is designed to use tools.

Examples

- Database Query Tool
- Log Search Tool
- Graph Search Tool
- Java Search Tool
- Configuration Reader
- Git History
- API Documentation
- Kubernetes
- Redis
- Kafka

New tools can be added without changing the agent logic.

---

## Streaming Reasoning

The frontend subscribes to the agent stream.

Agent

↓

Planning

↓

Searching Code

↓

Searching Graph

↓

Reading Logs

↓

Calling Database

↓

Building Context

↓

Reasoning

↓

Answer

Every step is streamed to the UI.

---

## Multi-Model Support

Current

- Ollama
- Llama
- Qwen
- DeepSeek

Future

- Azure OpenAI
- GPT-4.1
- GPT-5
- Claude
- Gemini

The architecture is provider-independent.

---

## Vector Search

Supports

- FAISS (Current)

Future

- Azure AI Search
- PostgreSQL pgvector
- Pinecone
- Weaviate
- Qdrant

---

## Agent Framework

Current

- LangGraph
- LangChain

Future

- MCP
- Multi-Agent Collaboration

---

## Example Question

Payment succeeded but booking failed.

Why?

---

## Example Agent Execution

Planning...

↓

Searching BookingController

↓

Searching BookingService

↓

Searching Graph

↓

Searching Logs

↓

Calling Database Tool

↓

Checking Transactions

↓

Building Execution Flow

↓

Reasoning

↓

Returning Root Cause

---

## Roadmap

Phase 1

- Java Parser
- Graph Parser
- FAISS
- LangChain
- Ollama

Phase 2

- LangGraph Agent
- Tool Calling
- Streaming Events

Phase 3

- Database Tool
- Log Tool
- Graph Traversal
- Interactive UI

Phase 4

- Azure OpenAI
- Azure AI Search
- Authentication
- Multi-user Support

Phase 5

- Multi-Agent Architecture
- VS Code Extension
- IntelliJ Plugin

---

## Architecture Principles

- Modular
- Provider Independent
- Streaming First
- Tool Driven
- Agent Based
- Enterprise Ready
