# System Design Architecture

# Spring AI Debug Agent

**Version:** 1.0

**Status:** Draft

---

# Overview

Spring AI Debug Agent is an **Agentic AI Platform** designed to help developers debug enterprise Spring Boot applications.

Unlike traditional Retrieval-Augmented Generation (RAG) systems that simply retrieve documents, Spring AI Debug Agent performs intelligent reasoning by combining:

- Code Understanding
- Graph Analysis
- Runtime Log Analysis
- Tool Calling
- Database Inspection
- Agent Planning
- Execution Flow Reconstruction
- Real-time Streaming

The AI behaves like a senior software architect capable of investigating production issues.

---

# High Level Architecture

```text
                               Developer
                                    │
                                    │
                         "Booking Failed"
                                    │
                                    ▼
                      Spring AI Debug Agent API
                                    │
                                    ▼
                          LangGraph Agent Engine
                                    │
          ┌─────────────────────────┼────────────────────────┐
          │                         │                        │
      Planning Node           Agent Memory            Event Stream
          │                         │                        │
          └─────────────────────────┼────────────────────────┘
                                    │
                          Tool Orchestrator
                                    │
     ┌────────────┬────────────┬─────────────┬────────────┬────────────┐
     │            │            │             │            │
 Java Tool   Graph Tool   Log Tool   Config Tool   Database Tool
     │            │            │             │            │
     └────────────┴────────────┴─────────────┴────────────┘
                                    │
                           Context Aggregator
                                    │
                                    ▼
                            Prompt Builder
                                    │
                                    ▼
                           Local / Cloud LLM
                                    │
                                    ▼
                          Root Cause Analysis
                                    │
                                    ▼
                      Streaming Response (SSE)
                                    │
                                    ▼
                             React Frontend
```

---

# System Components

## 1. Frontend

Responsibilities

- Chat Interface
- Debug Timeline
- Live Agent Execution
- Execution Graph
- Source Code Viewer
- Log Viewer
- Database Results
- Confidence Score

Technology

- React
- TypeScript
- Tailwind CSS
- React Flow
- Server Sent Events (SSE)

---

## 2. API Layer

Responsibilities

- Receive developer questions
- Start debugging workflow
- Maintain sessions
- Stream responses

Technology

- FastAPI

Endpoints

```
POST /chat

POST /ingest

POST /reindex

GET /stream/{sessionId}

GET /health
```

---

# 3. LangGraph Agent

The LangGraph Agent is the brain of the application.

Responsibilities

- Understand developer questions
- Build execution plan
- Invoke tools
- Track state
- Build context
- Generate answers

Future

- Multi-Agent Support

---

# Agent Workflow

```text
Developer Question

↓

Planner

↓

Need Java?

↓

Need Logs?

↓

Need Database?

↓

Need Graph?

↓

Invoke Tools

↓

Collect Context

↓

Reason

↓

Generate Answer

↓

Stream Result
```

---

# Agent State

The agent maintains state during execution.

Example

```text
Question

Retrieved Documents

Visited Classes

Visited Methods

Tool Results

Reasoning

Execution Graph

Final Answer
```

---

# Tool Orchestrator

The agent never accesses data directly.

Instead, it invokes tools.

Every tool follows the same interface.

```python
Tool

↓

Input

↓

Execution

↓

Output
```

Current Tools

- Java Search
- Graph Search
- Log Search
- Configuration Reader

Future Tools

- Database
- Git
- Kubernetes
- Kafka
- Redis
- REST APIs
- Swagger
- Prometheus
- Grafana

---

# Knowledge Sources

The AI understands multiple data sources.

## Java

- Controller
- Service
- Repository
- Entity
- DTO
- Utility

---

## Graph

Generated using Graphiti.

Contains

- Class relationships
- Method calls
- Dependencies
- Execution paths

---

## Logs

Supports

- Application Logs
- Stack Traces
- Exception Logs

---

## Configuration

Supports

- application.yml
- application.properties
- XML
- Environment Variables

---

## Database

Future

The Database Tool will execute read-only SQL queries.

Example

```
Find Booking

↓

Check Inventory

↓

Verify Payment

↓

Return Result
```

---

# Document Processing

Every source is converted into Documents.

```text
Java

↓

Parser

↓

Chunking

↓

Metadata

↓

Embedding

↓

Vector Store
```

---

# Metadata

Every document contains metadata.

Example

```json
{
  "class":"BookingService",
  "method":"createBooking",
  "layer":"Service",
  "package":"booking.service",
  "file":"BookingService.java"
}
```

---

# Embedding Layer

Current

- BAAI bge-small
- nomic-embed-text

Future

- Azure Embeddings

---

# Vector Store

Current

- FAISS

Future

- Azure AI Search
- PostgreSQL pgvector
- Pinecone
- Weaviate
- Qdrant

---

# Retrieval Layer

Hybrid Retrieval

```text
Question

↓

Semantic Search

+

Keyword Search

+

Metadata Filter

+

Graph Search

↓

Merged Context
```

Future

- Context Compression
- Parent Child Retrieval
- Graph Traversal

---

# LLM Layer

Provider Independent

Current

- Ollama
- Llama
- Qwen
- DeepSeek

Future

- Azure OpenAI
- GPT
- Claude
- Gemini

---

# Streaming Engine

The frontend receives updates continuously.

Example

```
Planning...

Searching BookingController...

Reading BookingService...

Searching Graph...

Loading Logs...

Connecting Database...

Analyzing Transactions...

Building Execution Flow...

Generating Root Cause...

Completed.
```

---

# Execution Flow Reconstruction

One of the primary objectives.

Example

```
POST /booking

↓

BookingController

↓

BookingService

↓

InventoryService

↓

BookingRepository

↓

Database

↓

Kafka

↓

Notification
```

The AI reconstructs the flow before answering.

---

# Future Multi-Agent Architecture

```text
                    Master Agent
                         │
     ┌───────────────────┼──────────────────┐
     │                   │                  │
 Code Agent        Log Agent         Database Agent
     │                   │                  │
     └───────────────────┼──────────────────┘
                         │
                  Graph Agent
                         │
                    Final Reasoner
```

---

# Deployment Architecture

Current

```text
Developer

↓

React

↓

FastAPI

↓

LangGraph

↓

Ollama

↓

FAISS
```

Future

```text
Internet

↓

Azure Front Door

↓

React

↓

FastAPI

↓

LangGraph

↓

Azure OpenAI

↓

Azure AI Search

↓

Azure PostgreSQL

↓

Azure Redis

↓

Application Insights
```

---

# Design Principles

- Agent First
- Tool Driven
- Provider Independent
- Streaming First
- Modular Architecture
- Cloud Ready
- Enterprise Scalable
- Local Development Friendly
- Observable
- Extensible

---

# Future Roadmap

## Phase 1

- Java Parsing
- Graph Parsing
- FAISS
- LangChain
- Ollama

---

## Phase 2

- LangGraph Agent
- Tool Calling
- Streaming
- React UI

---

## Phase 3

- Database Tool
- Log Tool
- Graph Traversal
- Root Cause Engine

---

## Phase 4

- Azure OpenAI
- Azure AI Search
- Authentication
- Multi-user Sessions

---

## Phase 5

- Multi-Agent Collaboration
- VS Code Extension
- IntelliJ Plugin
- Production Deployment