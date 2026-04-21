<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Amadeus-AI Wiki</h1>
<blockquote>
<p><strong>v3.1.0 — Semantic Router Edition</strong>
A production-grade, multi-modal AI assistant backend built on Clean Architecture — text, voice, and tool execution unified under one API.</p>
</blockquote>
<hr>
<h2>Table of Contents</h2>
<ol>
<li><a href="https://claude.ai/chat/3c29d324-aa69-4e44-950d-f41be20ff8b3#1-project-overview">Project Overview</a></li>
<li><a href="https://claude.ai/chat/3c29d324-aa69-4e44-950d-f41be20ff8b3#2-architecture">Architecture</a>
<ul>
<li><a href="https://claude.ai/chat/3c29d324-aa69-4e44-950d-f41be20ff8b3#21-layer-overview">Layer Overview</a></li>
<li><a href="https://claude.ai/chat/3c29d324-aa69-4e44-950d-f41be20ff8b3#22-request-lifecycle">Request Lifecycle</a></li>
<li><a href="https://claude.ai/chat/3c29d324-aa69-4e44-950d-f41be20ff8b3#23-llm-routing-pipeline">LLM Routing Pipeline</a></li>
<li><a href="https://claude.ai/chat/3c29d324-aa69-4e44-950d-f41be20ff8b3#24-voice-pipeline">Voice Pipeline</a></li>
<li><a href="https://claude.ai/chat/3c29d324-aa69-4e44-950d-f41be20ff8b3#25-memory-architecture">Memory Architecture</a></li>
</ul>
</li>
<li><a href="https://claude.ai/chat/3c29d324-aa69-4e44-950d-f41be20ff8b3#3-quick-start">Quick Start</a>
<ul>
<li><a href="https://claude.ai/chat/3c29d324-aa69-4e44-950d-f41be20ff8b3#31-prerequisites">Prerequisites</a></li>
<li><a href="https://claude.ai/chat/3c29d324-aa69-4e44-950d-f41be20ff8b3#32-local-installation">Local Installation</a></li>
<li><a href="https://claude.ai/chat/3c29d324-aa69-4e44-950d-f41be20ff8b3#33-docker-development">Docker (Development)</a></li>
<li><a href="https://claude.ai/chat/3c29d324-aa69-4e44-950d-f41be20ff8b3#34-docker-production">Docker (Production)</a></li>
</ul>
</li>
<li><a href="https://claude.ai/chat/3c29d324-aa69-4e44-950d-f41be20ff8b3#4-configuration-reference">Configuration Reference</a>
<ul>
<li><a href="https://claude.ai/chat/3c29d324-aa69-4e44-950d-f41be20ff8b3#41-required-variables">Required Variables</a></li>
<li><a href="https://claude.ai/chat/3c29d324-aa69-4e44-950d-f41be20ff8b3#42-llm-providers">LLM Providers</a></li>
<li><a href="https://claude.ai/chat/3c29d324-aa69-4e44-950d-f41be20ff8b3#43-optional-integrations">Optional Integrations</a></li>
</ul>
</li>
<li><a href="https://claude.ai/chat/3c29d324-aa69-4e44-950d-f41be20ff8b3#5-core-systems">Core Systems</a>
<ul>
<li><a href="https://claude.ai/chat/3c29d324-aa69-4e44-950d-f41be20ff8b3#51-semantic-tool-router">Semantic Tool Router</a></li>
<li><a href="https://claude.ai/chat/3c29d324-aa69-4e44-950d-f41be20ff8b3#52-omni-workspace-rag">Omni-Workspace RAG</a></li>
<li><a href="https://claude.ai/chat/3c29d324-aa69-4e44-950d-f41be20ff8b3#53-flash-memory-cache">Flash Memory Cache</a></li>
<li><a href="https://claude.ai/chat/3c29d324-aa69-4e44-950d-f41be20ff8b3#54-agent-orchestrator">Agent Orchestrator</a></li>
<li><a href="https://claude.ai/chat/3c29d324-aa69-4e44-950d-f41be20ff8b3#55-human-in-the-loop-hitl">Human-in-the-Loop (HITL)</a></li>
</ul>
</li>
<li><a href="https://claude.ai/chat/3c29d324-aa69-4e44-950d-f41be20ff8b3#6-tool-registry">Tool Registry</a>
<ul>
<li><a href="https://claude.ai/chat/3c29d324-aa69-4e44-950d-f41be20ff8b3#61-information-tools">Information Tools</a></li>
<li><a href="https://claude.ai/chat/3c29d324-aa69-4e44-950d-f41be20ff8b3#62-system--monitor-tools">System &amp; Monitor Tools</a></li>
<li><a href="https://claude.ai/chat/3c29d324-aa69-4e44-950d-f41be20ff8b3#63-productivity-tools">Productivity Tools</a></li>
<li><a href="https://claude.ai/chat/3c29d324-aa69-4e44-950d-f41be20ff8b3#64-communication-tools">Communication Tools</a></li>
<li><a href="https://claude.ai/chat/3c29d324-aa69-4e44-950d-f41be20ff8b3#65-filesystem-tools">Filesystem Tools</a></li>
<li><a href="https://claude.ai/chat/3c29d324-aa69-4e44-950d-f41be20ff8b3#66-developer-tools">Developer Tools</a></li>
<li><a href="https://claude.ai/chat/3c29d324-aa69-4e44-950d-f41be20ff8b3#67-workspace-search">Workspace Search</a></li>
</ul>
</li>
<li><a href="https://claude.ai/chat/3c29d324-aa69-4e44-950d-f41be20ff8b3#7-api-reference">API Reference</a>
<ul>
<li><a href="https://claude.ai/chat/3c29d324-aa69-4e44-950d-f41be20ff8b3#71-authentication">Authentication</a></li>
<li><a href="https://claude.ai/chat/3c29d324-aa69-4e44-950d-f41be20ff8b3#72-chat-endpoints">Chat Endpoints</a></li>
<li><a href="https://claude.ai/chat/3c29d324-aa69-4e44-950d-f41be20ff8b3#73-voice-websocket">Voice WebSocket</a></li>
<li><a href="https://claude.ai/chat/3c29d324-aa69-4e44-950d-f41be20ff8b3#74-messaging">Messaging</a></li>
<li><a href="https://claude.ai/chat/3c29d324-aa69-4e44-950d-f41be20ff8b3#75-tasks">Tasks</a></li>
<li><a href="https://claude.ai/chat/3c29d324-aa69-4e44-950d-f41be20ff8b3#76-health--observability">Health &amp; Observability</a></li>
</ul>
</li>
<li><a href="https://claude.ai/chat/3c29d324-aa69-4e44-950d-f41be20ff8b3#8-redis-quota-tracking">Redis Quota Tracking</a></li>
<li><a href="https://claude.ai/chat/3c29d324-aa69-4e44-950d-f41be20ff8b3#9-messaging-integrations">Messaging Integrations</a>
<ul>
<li><a href="https://claude.ai/chat/3c29d324-aa69-4e44-950d-f41be20ff8b3#91-telegram">Telegram</a></li>
<li><a href="https://claude.ai/chat/3c29d324-aa69-4e44-950d-f41be20ff8b3#92-whatsapp">WhatsApp</a></li>
<li><a href="https://claude.ai/chat/3c29d324-aa69-4e44-950d-f41be20ff8b3#93-email">Email</a></li>
</ul>
</li>
<li><a href="https://claude.ai/chat/3c29d324-aa69-4e44-950d-f41be20ff8b3#10-security-model">Security Model</a></li>
<li><a href="https://claude.ai/chat/3c29d324-aa69-4e44-950d-f41be20ff8b3#11-deployment">Deployment</a>
<ul>
<li><a href="https://claude.ai/chat/3c29d324-aa69-4e44-950d-f41be20ff8b3#111-railway">Railway</a></li>
<li><a href="https://claude.ai/chat/3c29d324-aa69-4e44-950d-f41be20ff8b3#112-docker-compose-self-hosted">Docker Compose (Self-Hosted)</a></li>
<li><a href="https://claude.ai/chat/3c29d324-aa69-4e44-950d-f41be20ff8b3#113-windows-daemon">Windows Daemon</a></li>
</ul>
</li>
<li><a href="https://claude.ai/chat/3c29d324-aa69-4e44-950d-f41be20ff8b3#12-development-guide">Development Guide</a>
<ul>
<li><a href="https://claude.ai/chat/3c29d324-aa69-4e44-950d-f41be20ff8b3#121-adding-an-llm-provider">Adding an LLM Provider</a></li>
<li><a href="https://claude.ai/chat/3c29d324-aa69-4e44-950d-f41be20ff8b3#122-adding-a-tool">Adding a Tool</a></li>
<li><a href="https://claude.ai/chat/3c29d324-aa69-4e44-950d-f41be20ff8b3#123-testing">Testing</a></li>
<li><a href="https://claude.ai/chat/3c29d324-aa69-4e44-950d-f41be20ff8b3#124-coding-standards">Coding Standards</a></li>
</ul>
</li>
<li><a href="https://claude.ai/chat/3c29d324-aa69-4e44-950d-f41be20ff8b3#13-observability">Observability</a></li>
<li><a href="https://claude.ai/chat/3c29d324-aa69-4e44-950d-f41be20ff8b3#14-known-limitations--roadmap">Known Limitations &amp; Roadmap</a></li>
<li><a href="https://claude.ai/chat/3c29d324-aa69-4e44-950d-f41be20ff8b3#15-changelog-highlights">Changelog Highlights</a></li>
</ol>
<hr>
<h2>1. Project Overview</h2>
<p>Amadeus is a <strong>FastAPI-based AI assistant backend</strong> that solves three concrete problems with existing open-source assistants:</p>

Problem | Amadeus Solution
-- | --
Single LLM provider — fails when rate-limited | Multi-provider fallback router with Redis-backed daily quota tracking
No authentication boundary | JWT Bearer auth on all protected routes with RBAC
No local tool execution | 60+ tools spanning system, productivity, communication, and code sandboxing


<h3>Planned Improvements</h3>
<ul>
<li><code>/auth/register</code>, <code>/auth/login</code>, <code>/auth/refresh</code> endpoints with per-user session isolation</li>
<li>WebSocket JWT enforcement on upgrade handshake</li>
<li>Streaming TTS over WebSocket (chunk-by-chunk as audio arrives)</li>
<li>Mobile / browser SDK for SSE streaming and voice endpoints</li>
<li>Grafana dashboard for Prometheus cost gauges</li>
<li>Dynamic skill loading — mount new tools as sandboxed Docker containers at runtime</li>
</ul>
<hr>
<h2>15. Changelog Highlights</h2>
<h3>v3.1.0 (2026-04-22)</h3>
<ul>
<li><strong>Zero-Training Semantic Tool Router</strong> — replaces sklearn SVM, hot-pluggable, cosine similarity threshold 0.50</li>
<li><strong>Hybrid Workspace Indexer</strong> — BM25 + dense vectors + RRF fusion, incremental builds, context-augmented chunking</li>
<li><strong>Flash Memory Cache</strong> — Tier-1 NumPy ring buffer (100 entries, 307 KB, threshold 0.85)</li>
<li><strong>Security hardening</strong> — Docker network isolation, Postgres/Redis ports no longer host-exposed, <code>SECRET_KEY</code> auto-generation, <code>.dockerignore</code> tightened</li>
</ul>
<h3>v3.0.0 (2026-04-19)</h3>
<ul>
<li><code>LLMAdapter</code> abstract base class — all providers conform to a typed interface</li>
<li><code>LlamaCppAdapter</code> multi-turn memory via <code>ConversationContext</code></li>
<li>Critical fixes: Qdrant UUIDv5 upsert, sklearn version mismatch, LlamaCpp exception type correctness</li>
<li>Coverage gate raised to 80%</li>
</ul>
<h3>v2.0.0 (2026-04-17)</h3>
<ul>
<li>Full Clean Architecture rewrite (core / app / infra / api)</li>
<li>Multi-LLM router with Redis quota tracking</li>
<li>FastAPI REST + WebSocket API with JWT auth</li>
<li>Telegram, WhatsApp, Email integrations</li>
<li>Docker + Railway deployment</li>
</ul>
<hr>
<p><em>For bugs and security vulnerabilities, see <a href="https://claude.ai/chat/SECURITY.md">SECURITY.md</a>. For contributions, see <a href="https://claude.ai/chat/CONTRIBUTING.md">CONTRIBUTING.md</a>.</em></p></body></html><!--EndFragment-->
</body>
</html># Amadeus-AI Wiki

> **v3.1.0 — Semantic Router Edition**
> A production-grade, multi-modal AI assistant backend built on Clean Architecture — text, voice, and tool execution unified under one API.

---

## Table of Contents

1. [[Project Overview](https://claude.ai/chat/3c29d324-aa69-4e44-950d-f41be20ff8b3#1-project-overview)](#1-project-overview)
2. [[Architecture](https://claude.ai/chat/3c29d324-aa69-4e44-950d-f41be20ff8b3#2-architecture)](#2-architecture)
   - [[Layer Overview](https://claude.ai/chat/3c29d324-aa69-4e44-950d-f41be20ff8b3#21-layer-overview)](#21-layer-overview)
   - [[Request Lifecycle](https://claude.ai/chat/3c29d324-aa69-4e44-950d-f41be20ff8b3#22-request-lifecycle)](#22-request-lifecycle)
   - [[LLM Routing Pipeline](https://claude.ai/chat/3c29d324-aa69-4e44-950d-f41be20ff8b3#23-llm-routing-pipeline)](#23-llm-routing-pipeline)
   - [[Voice Pipeline](https://claude.ai/chat/3c29d324-aa69-4e44-950d-f41be20ff8b3#24-voice-pipeline)](#24-voice-pipeline)
   - [[Memory Architecture](https://claude.ai/chat/3c29d324-aa69-4e44-950d-f41be20ff8b3#25-memory-architecture)](#25-memory-architecture)
3. [[Quick Start](https://claude.ai/chat/3c29d324-aa69-4e44-950d-f41be20ff8b3#3-quick-start)](#3-quick-start)
   - [[Prerequisites](https://claude.ai/chat/3c29d324-aa69-4e44-950d-f41be20ff8b3#31-prerequisites)](#31-prerequisites)
   - [[Local Installation](https://claude.ai/chat/3c29d324-aa69-4e44-950d-f41be20ff8b3#32-local-installation)](#32-local-installation)
   - [[Docker (Development)](https://claude.ai/chat/3c29d324-aa69-4e44-950d-f41be20ff8b3#33-docker-development)](#33-docker-development)
   - [[Docker (Production)](https://claude.ai/chat/3c29d324-aa69-4e44-950d-f41be20ff8b3#34-docker-production)](#34-docker-production)
4. [[Configuration Reference](https://claude.ai/chat/3c29d324-aa69-4e44-950d-f41be20ff8b3#4-configuration-reference)](#4-configuration-reference)
   - [[Required Variables](https://claude.ai/chat/3c29d324-aa69-4e44-950d-f41be20ff8b3#41-required-variables)](#41-required-variables)
   - [[LLM Providers](https://claude.ai/chat/3c29d324-aa69-4e44-950d-f41be20ff8b3#42-llm-providers)](#42-llm-providers)
   - [[Optional Integrations](https://claude.ai/chat/3c29d324-aa69-4e44-950d-f41be20ff8b3#43-optional-integrations)](#43-optional-integrations)
5. [[Core Systems](https://claude.ai/chat/3c29d324-aa69-4e44-950d-f41be20ff8b3#5-core-systems)](#5-core-systems)
   - [[Semantic Tool Router](https://claude.ai/chat/3c29d324-aa69-4e44-950d-f41be20ff8b3#51-semantic-tool-router)](#51-semantic-tool-router)
   - [[Omni-Workspace RAG](https://claude.ai/chat/3c29d324-aa69-4e44-950d-f41be20ff8b3#52-omni-workspace-rag)](#52-omni-workspace-rag)
   - [[Flash Memory Cache](https://claude.ai/chat/3c29d324-aa69-4e44-950d-f41be20ff8b3#53-flash-memory-cache)](#53-flash-memory-cache)
   - [[Agent Orchestrator](https://claude.ai/chat/3c29d324-aa69-4e44-950d-f41be20ff8b3#54-agent-orchestrator)](#54-agent-orchestrator)
   - [[Human-in-the-Loop (HITL)](https://claude.ai/chat/3c29d324-aa69-4e44-950d-f41be20ff8b3#55-human-in-the-loop-hitl)](#55-human-in-the-loop-hitl)
6. [[Tool Registry](https://claude.ai/chat/3c29d324-aa69-4e44-950d-f41be20ff8b3#6-tool-registry)](#6-tool-registry)
   - [[Information Tools](https://claude.ai/chat/3c29d324-aa69-4e44-950d-f41be20ff8b3#61-information-tools)](#61-information-tools)
   - [[System & Monitor Tools](https://claude.ai/chat/3c29d324-aa69-4e44-950d-f41be20ff8b3#62-system--monitor-tools)](#62-system--monitor-tools)
   - [[Productivity Tools](https://claude.ai/chat/3c29d324-aa69-4e44-950d-f41be20ff8b3#63-productivity-tools)](#63-productivity-tools)
   - [[Communication Tools](https://claude.ai/chat/3c29d324-aa69-4e44-950d-f41be20ff8b3#64-communication-tools)](#64-communication-tools)
   - [[Filesystem Tools](https://claude.ai/chat/3c29d324-aa69-4e44-950d-f41be20ff8b3#65-filesystem-tools)](#65-filesystem-tools)
   - [[Developer Tools](https://claude.ai/chat/3c29d324-aa69-4e44-950d-f41be20ff8b3#66-developer-tools)](#66-developer-tools)
   - [[Workspace Search](https://claude.ai/chat/3c29d324-aa69-4e44-950d-f41be20ff8b3#67-workspace-search)](#67-workspace-search)
7. [[API Reference](https://claude.ai/chat/3c29d324-aa69-4e44-950d-f41be20ff8b3#7-api-reference)](#7-api-reference)
   - [[Authentication](https://claude.ai/chat/3c29d324-aa69-4e44-950d-f41be20ff8b3#71-authentication)](#71-authentication)
   - [[Chat Endpoints](https://claude.ai/chat/3c29d324-aa69-4e44-950d-f41be20ff8b3#72-chat-endpoints)](#72-chat-endpoints)
   - [[Voice WebSocket](https://claude.ai/chat/3c29d324-aa69-4e44-950d-f41be20ff8b3#73-voice-websocket)](#73-voice-websocket)
   - [[Messaging](https://claude.ai/chat/3c29d324-aa69-4e44-950d-f41be20ff8b3#74-messaging)](#74-messaging)
   - [[Tasks](https://claude.ai/chat/3c29d324-aa69-4e44-950d-f41be20ff8b3#75-tasks)](#75-tasks)
   - [[Health & Observability](https://claude.ai/chat/3c29d324-aa69-4e44-950d-f41be20ff8b3#76-health--observability)](#76-health--observability)
8. [[Redis Quota Tracking](https://claude.ai/chat/3c29d324-aa69-4e44-950d-f41be20ff8b3#8-redis-quota-tracking)](#8-redis-quota-tracking)
9. [[Messaging Integrations](https://claude.ai/chat/3c29d324-aa69-4e44-950d-f41be20ff8b3#9-messaging-integrations)](#9-messaging-integrations)
   - [[Telegram](https://claude.ai/chat/3c29d324-aa69-4e44-950d-f41be20ff8b3#91-telegram)](#91-telegram)
   - [[WhatsApp](https://claude.ai/chat/3c29d324-aa69-4e44-950d-f41be20ff8b3#92-whatsapp)](#92-whatsapp)
   - [[Email](https://claude.ai/chat/3c29d324-aa69-4e44-950d-f41be20ff8b3#93-email)](#93-email)
10. [[Security Model](https://claude.ai/chat/3c29d324-aa69-4e44-950d-f41be20ff8b3#10-security-model)](#10-security-model)
11. [[Deployment](https://claude.ai/chat/3c29d324-aa69-4e44-950d-f41be20ff8b3#11-deployment)](#11-deployment)
    - [[Railway](https://claude.ai/chat/3c29d324-aa69-4e44-950d-f41be20ff8b3#111-railway)](#111-railway)
    - [[Docker Compose (Self-Hosted)](https://claude.ai/chat/3c29d324-aa69-4e44-950d-f41be20ff8b3#112-docker-compose-self-hosted)](#112-docker-compose-self-hosted)
    - [[Windows Daemon](https://claude.ai/chat/3c29d324-aa69-4e44-950d-f41be20ff8b3#113-windows-daemon)](#113-windows-daemon)
12. [[Development Guide](https://claude.ai/chat/3c29d324-aa69-4e44-950d-f41be20ff8b3#12-development-guide)](#12-development-guide)
    - [[Adding an LLM Provider](https://claude.ai/chat/3c29d324-aa69-4e44-950d-f41be20ff8b3#121-adding-an-llm-provider)](#121-adding-an-llm-provider)
    - [[Adding a Tool](https://claude.ai/chat/3c29d324-aa69-4e44-950d-f41be20ff8b3#122-adding-a-tool)](#122-adding-a-tool)
    - [[Testing](https://claude.ai/chat/3c29d324-aa69-4e44-950d-f41be20ff8b3#123-testing)](#123-testing)
    - [[Coding Standards](https://claude.ai/chat/3c29d324-aa69-4e44-950d-f41be20ff8b3#124-coding-standards)](#124-coding-standards)
13. [[Observability](https://claude.ai/chat/3c29d324-aa69-4e44-950d-f41be20ff8b3#13-observability)](#13-observability)
14. [[Known Limitations & Roadmap](https://claude.ai/chat/3c29d324-aa69-4e44-950d-f41be20ff8b3#14-known-limitations--roadmap)](#14-known-limitations--roadmap)
15. [[Changelog Highlights](https://claude.ai/chat/3c29d324-aa69-4e44-950d-f41be20ff8b3#15-changelog-highlights)](#15-changelog-highlights)

---

## 1. Project Overview

Amadeus is a **FastAPI-based AI assistant backend** that solves three concrete problems with existing open-source assistants:

| Problem | Amadeus Solution |
|---|---|
| Single LLM provider — fails when rate-limited | Multi-provider fallback router with Redis-backed daily quota tracking |
| No authentication boundary | JWT Bearer auth on all protected routes with RBAC |
| No local tool execution | 60+ tools spanning system, productivity, communication, and code sandboxing |

**What makes v3.1.0 different from v3.0.0:**

- The legacy sklearn SVM classifier has been **fully replaced** by a zero-training `SemanticToolRouter` backed by `sentence-transformers/all-mpnet-base-v2`. New tools are hot-plugged automatically — no retraining ever required.
- The workspace search engine now uses **hybrid BM25 + dense retrieval** fused via Reciprocal Rank Fusion. Exact identifiers like `AUTH_UUID_7392` or port numbers are found alongside conceptual queries.
- A **Tier-1 Flash Memory Cache** (NumPy ring buffer) intercepts Qdrant lookups for recently-accessed memories — sub-microsecond vs ~5 ms.

---

## 2. Architecture

### 2.1 Layer Overview

Amadeus follows Clean Architecture with four strict layers. Dependencies only flow inward — the Core layer has zero external dependencies.

```
┌──────────────────────────────────────────────┐
│              CLIENT LAYER                    │
│    HTTP / REST · WebSocket · Telegram        │
│         WhatsApp · Email                     │
└────────────────────┬─────────────────────────┘
                     │
┌────────────────────▼─────────────────────────┐
│           API LAYER  (src/api/)              │
│  JWT Auth · Rate Limiter · Audit Logger      │
│  /chat  /tasks  /voice  /llm  /webhooks      │
└────────────────────┬─────────────────────────┘
                     │  Depends()
┌────────────────────▼─────────────────────────┐
│       APPLICATION LAYER  (src/app/)          │
│  AmadeusService · SemanticToolRouter         │
│  AgentOrchestrator · VoiceService            │
└────────────────────┬─────────────────────────┘
                     │
        ┌────────────┴────────────┐
        │                        │
┌───────▼──────┐     ┌───────────▼──────────────┐
│  CORE        │     │  INFRASTRUCTURE           │
│  (src/core/) │     │  (src/infra/)             │
│              │     │                           │
│  Domain      │     │  LLM Adapters             │
│  Interfaces  │     │  Qdrant + Flash Cache     │
│  Exceptions  │     │  Redis · PostgreSQL        │
│  Config      │     │  Whisper STT · Edge TTS   │
│              │     │  Tools (60+)              │
│  (no external│     │  WorkspaceIndexer         │
│   imports)   │     │  Messaging adapters       │
└──────────────┘     └───────────────────────────┘
```

**Dependency Injection** is handled by `dependency-injector` in `src/container.py`. The `Container` class wires all singletons — LLM router, cache, tool registry, conversation repo, and the main `AmadeusService` — at startup.

### 2.2 Request Lifecycle

A `POST /api/v1/chat` request passes through six stages:

```
Client
  │
  ▼  1. JWT verification (HS256, requires exp claim in production)
  │
  ▼  2. Rate limiting (SlowAPI — keyed by JWT sub, falls back to IP)
  │
  ▼  3. AmadeusService.handle_command()
  │     ├─ Check Redis LLM response cache (1h TTL)
  │     ├─ Store user message in PostgreSQL + Qdrant
  │     └─ Multi-step? → AgentOrchestrator
  │         Single-step? → _process_command_internal()
  │
  ▼  4. SemanticToolRouter.route()          ← Stage 1: cosine sim (<10ms)
  │     └─ Confidence < 0.50? → LLM triage  ← Stage 2: LlamaCpp/Groq
  │
  ▼  5. Tool execution (ToolExecutor, with HITL gate for destructive ops)
  │     └─ LLMRouter.generate() composes a natural response
  │
  ▼  6. Store response in PostgreSQL + Qdrant → return ChatResponse
```

### 2.3 LLM Routing Pipeline

Every generation request flows through `LLMRouter`, which checks Redis daily-quota counters before dispatching:

```
Incoming Request
       │
       ▼
  LlamaCpp  ──(SLM_MODEL_PATH set? offline GGUF)──▶  ✅ Response
  (local, unlimited)
       │ not configured
       ▼
  Ollama    ──(running locally?)──▶  ✅ Response
  (local, unlimited)
       │ not running
       ▼
  Groq      ──(quota < 14,400/day?)──▶  ✅ Response
  (free tier, Llama 3.3 70B)
       │ exhausted
       ▼
  Gemini    ──(quota < 1,500/day?)──▶  ✅ Response
  (free tier, Gemini 2.5 Flash)
       │ exhausted
       ▼
  OpenAI    ──(key configured?)──▶  ✅ Response
  (paid, GPT-4o-mini, emergency only)
       │ no key
       ▼
  🚫 LLMRateLimitError → HTTP 503
```

**Complexity routing** — the router accepts a `complexity` hint:

| Value | Behaviour |
|---|---|
| `"auto"` | Score the prompt and choose the best tier |
| `"simple"` | Local-only (LlamaCpp / Ollama) |
| `"normal"` | Local first, cloud fallback |
| `"high"` | Cloud-first (Groq → Gemini → OpenAI), local as last resort |

### 2.4 Voice Pipeline

```
Audio Bytes (WebSocket /api/v1/ws/voice)
       │
       ▼  faster-whisper  (CPU / CUDA, int8, non-blocking via executor)
Transcribed Text
       │
       ▼  LLMRouter (local-first)
LLM Response Text
       │
       ▼  Edge TTS  (en-US-JennyNeural, async streaming, Redis-cached)
Audio Bytes  ──▶  Client
```

The voice WebSocket protocol sends three frames per turn:
1. `{"type": "transcription", "text": "..."}` — what was heard
2. `{"type": "response_text", "text": "..."}` — the AI reply
3. Binary frame — TTS audio bytes (MP3)

### 2.5 Memory Architecture

Amadeus uses a three-tier memory system:

| Tier | Technology | Purpose | Latency |
|---|---|---|---|
| L1 Flash Cache | NumPy float32 ring buffer (100 entries, ~307 KB RAM) | Intercepts Qdrant for recently-accessed memories | ~1 µs |
| L2 Qdrant (Semantic) | `all-mpnet-base-v2` 768-dim vectors + cosine similarity | Long-term cross-session recall with recency/importance weighting | ~5 ms |
| L3 Knowledge Graph | SQLite via SQLAlchemy (EntityORM + RelationshipORM SPO triples) | Structured episodic memory — "Aditya created Amadeus", relationships between entities | ~2 ms |

The L1 cache is invalidated on `clear_conversation()`. Identity memories (subtype `"identity"`, importance 1.0) never decay in the L2 ranking formula.

---

## 3. Quick Start

### 3.1 Prerequisites

- Python 3.11+
- `uv` package manager (recommended) or `pip`
- Docker Desktop (for containerised setup or sandboxed code execution)
- PostgreSQL 15+ (production) or SQLite (development, default)
- Redis 5+ (caching and rate limiting)
- At least one LLM API key **or** a local GGUF model file

### 3.2 Local Installation

```bash
# 1. Clone
git clone https://github.com/adityatawde9699/Amadeus-AI.git
cd Amadeus-AI

# 2. Install dependencies
uv sync --all-extras --dev
# or: pip install -e ".[all]"

# 3. Configure
cp .env.example .env
# Edit .env — at minimum set GROQ_API_KEY and SECRET_KEY

# 4. Run database migrations
uv run alembic upgrade head

# 5. Start the server
uv run uvicorn src.api.server:app --reload --host 0.0.0.0 --port 8000
```

**Offline / local-first mode:**

```bash
# Download a GGUF model (e.g. Phi-3 mini) and place in Model/
pip install llama-cpp-python

# In .env:
SLM_MODEL_PATH=./Model/phi-3-mini-4k-instruct-q4.gguf
LOCAL_ONLY_MODE=true
```

**Build the workspace search index** (optional, enables `search_workspace` tool):

```bash
python scripts/index_workspace.py --root "C:\Users\ASUS\Downloads" --max-chunks 15000
# Subsequent runs are incremental — only changed files are re-embedded
```

### 3.3 Docker (Development)

```bash
docker-compose up --build
# API available at http://localhost:8000
# Interactive docs at http://localhost:8000/docs
```

### 3.4 Docker (Production)

```bash
# Set POSTGRES_PASSWORD and SECRET_KEY in .env first
docker-compose --profile prod up --build -d

# View logs
docker-compose logs -f api-prod
```

The production profile runs Gunicorn with 4 Uvicorn workers (2 CPU / 1 GB RAM limit). Redis and PostgreSQL ports are **not exposed to the host** — they remain internal to the Docker bridge network.

> **Windows shortcut:** Run `Setup_Amadeus.bat` for guided first-time setup with auto-generated `SECRET_KEY`.

---

## 4. Configuration Reference

All settings are loaded from `.env` via Pydantic-settings. See `.env.example` for the full annotated list.

### 4.1 Required Variables

| Variable | Description | Example |
|---|---|---|
| `SECRET_KEY` | JWT signing secret (HS256) | `openssl rand -hex 32` |
| `DATABASE_URL` | SQLAlchemy connection string | `sqlite:///./data/amadeus.db` |
| `REDIS_URL` | Redis connection URL | `redis://localhost:6379/0` |

### 4.2 LLM Providers

Configure at least one. Priority: LlamaCpp → Ollama → Groq → Gemini → OpenAI.

| Variable | Provider | Free? |
|---|---|---|
| `SLM_MODEL_PATH` | LlamaCpp (local GGUF) | ✅ Unlimited |
| `OLLAMA_MODEL` | Ollama (local server) | ✅ Unlimited |
| `GROQ_API_KEY` | Groq — Llama 3.3 70B | ✅ 14,400 req/day |
| `GEMINI_API_KEY` | Gemini 2.5 Flash | ✅ 1,500 req/day |
| `OPENAI_API_KEY` | GPT-4o-mini | ❌ Paid |

**Local-only mode** — disable all cloud providers:

```env
LOCAL_ONLY_MODE=true
```

### 4.3 Optional Integrations

| Variable | Purpose |
|---|---|
| `TELEGRAM_BOT_TOKEN` | Enable Telegram long-polling |
| `WHATSAPP_ACCESS_TOKEN` / `WHATSAPP_PHONE_NUMBER_ID` / `WHATSAPP_VERIFY_TOKEN` | Enable WhatsApp Cloud API |
| `EMAIL_ADDRESS` / `EMAIL_APP_PASSWORD` | IMAP read + SMTP send |
| `WEATHER_API_KEY` | OpenWeatherMap — `get_weather` tool |
| `NEWS_API_KEY` | NewsAPI — `get_news` tool |
| `TAVILY_API_KEY` | Deep web search fallback |
| `SENTRY_DSN` | Error monitoring |
| `QDRANT_URL` | External Qdrant server (default: local file-based) |
| `CHROMA_ENABLED` | Enable/disable long-term semantic memory |

---

## 5. Core Systems

### 5.1 Semantic Tool Router

**File:** `src/app/services/semantic_router.py`

Replaces the legacy sklearn SVM with a purely mathematical router — no retraining ever needed.

**How it works:**

1. At startup, every tool's `name + description + category` string is embedded using `sentence-transformers/all-mpnet-base-v2` into a 768-dimensional L2-normalised float32 vector.
2. The embedding matrix is cached to `Model/semantic_tool_embeddings.npz`. A fingerprint (MD5 of sorted tool names) detects registry changes and triggers automatic cache invalidation.
3. At query time: the user message is embedded and a **single NumPy matrix multiply** computes cosine similarity against all tool vectors — under 10 ms on an Intel i3.
4. If `best_score >= 0.50`: the matched tool name is returned. Otherwise, `None` is returned and the LLM triage fallback takes over.

**Hot-plugging tools:** Register a new `Tool` in the registry and restart. The router rebuilds its index automatically. No labels, no training data, no retraining.

```python
# Check router readiness
health = await amadeus.get("/api/v1/health/detailed")
# {"classifier_enabled": true, ...}
```

### 5.2 Omni-Workspace RAG

**File:** `src/infra/workspace_indexer.py`
**CLI:** `scripts/index_workspace.py`

The `WorkspaceIndexer` builds a persistent hybrid retrieval index over a local file tree.

**Supported file types:** `.py`, `.md`, `.txt`, `.toml`, `.yaml`, `.yml`, `.env`, `.json`, `.cfg`, `.ini`, `.rst`, `.pdf`

**Dual-retrieval fusion:**

```
Query
  ├─▶  Dense search  (all-mpnet-base-v2 · cosine sim) ──▶  Top-N semantic matches
  └─▶  BM25 search   (BM25Okapi · code-aware tokeniser)──▶  Top-N lexical matches

RRF score = 1/(k + rank_semantic) + 1/(k + rank_bm25)   [k = 60]

Final results: sorted by RRF score, max 2 hits per file
```

The BM25 tokeniser preserves underscores, so `AUTH_UUID_7392` stays a single token. This fixes the core failure mode of pure semantic search on code.

**Context-augmented chunking** — each chunk is enriched with a file-level metadata header before being passed to the embedding model:

```
[File: amadeus_service.py | Type: Python | Imports: asyncio, logging, genai | Globals: TOOL_TIMEOUTS]
class AmadeusService:
    ...
```

The display snippet and BM25 corpus always use the raw chunk text. Only the encoder input is enriched.

**Incremental builds** — only files with changed `mtime` or MD5 content hash are re-embedded. A 10,000-file workspace re-indexes in seconds after a single file change.

**RAM budget:** Default `max_chunks=15,000` → ~46 MB embedding matrix + ~20 MB BM25 corpus. Safe on 4 GB machines.

```bash
# Full rebuild
python scripts/index_workspace.py --root "~/Projects" --force

# Custom root and output dir
python scripts/index_workspace.py --root "~/Projects" --index-dir "data/my_index"
```

### 5.3 Flash Memory Cache

**File:** `src/infra/memory_service.py` — class `FlashMemoryCache`

A Tier-1 L1 cache that intercepts `QdrantMemoryService.retrieve()` calls using in-process NumPy.

| Property | Value |
|---|---|
| Capacity | 100 entries (ring buffer — oldest overwritten) |
| Memory | 100 × 768 × 4 bytes ≈ **307 KB** |
| Threshold | `cosine_similarity >= 0.85` → cache hit |
| Latency | ~1 µs (single BLAS `@` multiply) vs ~5 ms Qdrant round-trip |
| Invalidation | `clear_conversation()` → `FlashMemoryCache.invalidate()` |

When a new memory is stored via `QdrantMemoryService.store()`, its embedding is simultaneously pushed to the ring buffer. The next retrieval call checks the L1 cache first and only falls through to Qdrant on a miss.

### 5.4 Agent Orchestrator

**File:** `src/app/services/agent_loop.py`

Amadeus runs a **ReAct (Reason + Act)** agent implemented as an async state machine over `asyncio.Queue`.

**State machine:**

```
START → THINK → ACT → OBSERVE → THINK → ... → SYNTHESIZE → END
```

The `AgentOrchestrator` runs a **background worker loop** that pulls tasks off a bounded queue (`maxsize=50`). Requests that exceed the queue size receive `QueueFullError`, surfaced as HTTP 429.

**Sub-agents:**

| Agent | Max Iterations | Domain |
|---|---|---|
| `SystemAgent` | 3 | OS, volume, screenshots, process control |
| `ResearchAgent` | 5 | Web search, news, weather, documents |
| `ReActAgent` (general) | 4 | Everything else + multi-step |

Routing between sub-agents uses the legacy SVM classifier if `Model/router_classifier.joblib` exists, falling back to keyword heuristics.

**Learning step:** After each agent run, entity/relationship triples are extracted from the interaction and stored in the Knowledge Graph.

### 5.5 Human-in-the-Loop (HITL)

Tools decorated with `requires_confirmation=True` are paused before execution. The `ToolExecutor` calls `ConfirmationCallback.request_approval()` and blocks until approved, denied, or timed out (60 s → auto-deny).

**Implementations:**

| Class | Transport | Used In |
|---|---|---|
| `TerminalConfirmationCallback` | stdin y/n | CLI / tests |
| `APIConfirmationCallback` | HTTP — `POST /api/v1/confirm/{request_id}` | FastAPI server |
| `TelegramConfirmationCallback` | Inline keyboard buttons | Telegram long-polling |

**Destructive tools that require confirmation:** `terminate_program`, `delete_file`, `execute_python_script`, `fs_write_file`, `send_outlook_email`.

**READ_ONLY permission profile** — hard-denies all `requires_confirmation=True` tools regardless of the callback, preventing guest-tier users from executing destructive operations.

---

## 6. Tool Registry

Amadeus ships with 60+ tools across six categories. New tools can be added in `src/infra/tools/` following the `@tool` decorator pattern.

### 6.1 Information Tools

| Tool | Trigger examples | Key args |
|---|---|---|
| `get_weather` | "weather in Mumbai", "will it rain?" | `location` |
| `get_news` | "tech news today", "latest headlines" | `category`, `country`, `count` |
| `get_datetime_info` | "what time is it", "what day is today" | `query` |
| `wikipedia_search` | "who is Alan Turing", "explain quantum computing" | `query`, `sentences` |
| `web_search` | "search for Python tutorials", "look up X" | `query`, `depth` |
| `fetch_webpage_content` | "read this URL", "summarize this page" | `url` |
| `calculate` | "what is 15 * 6", "sqrt(144)" | `expression` |
| `convert_temperature` | "convert 100F to Celsius" | `value`, `from_unit`, `to_unit` |
| `convert_length` | "10 miles to km" | `value`, `from_unit`, `to_unit` |
| `set_timer` | "set timer for 5 minutes" | `duration_seconds` |
| `tell_joke` | "tell me a joke" | — |
| `open_website` | "open github.com", "google Python" | `query` |

### 6.2 System & Monitor Tools

**Monitoring (read-only):**

| Tool | Description |
|---|---|
| `system_status` | CPU + RAM + disk + battery summary |
| `get_cpu_usage` | CPU % |
| `get_memory_usage` | RAM used / total |
| `get_disk_usage` | Disk % with free space |
| `get_battery_info` | Battery %, charging status, time remaining |
| `get_network_info` | Bytes sent / received |
| `get_system_uptime` | Time since last boot |
| `get_running_processes` | Top N processes by memory |
| `get_gpu_stats` | GPU load, VRAM, temperature |
| `get_temperature_sensors` | CPU/hardware thermal readings |
| `check_system_alerts` | Threshold-based warnings |
| `get_full_system_report` | All metrics in one report |

**Application control:**

| Tool | Requires Confirmation | Description |
|---|---|---|
| `open_program` | ❌ | Launch an app (fuzzy match via AppRegistry) |
| `scan_system_applications` | ❌ | Rebuild the app registry cache |
| `terminate_program` | ✅ | Kill a process by name |
| `take_screenshot` | ❌ | Capture and save screen to Downloads |
| `set_volume` | ❌ | Set system volume 0–100 |
| `get_volume` | ❌ | Query current volume |
| `set_brightness` | ❌ | Set screen brightness 0–100 |
| `list_open_apps` | ❌ | List visible running applications |

**File operations:**

| Tool | Requires Confirmation | Description |
|---|---|---|
| `search_file` | ❌ | Glob search in `SEARCH_ALLOWED_DIRS` |
| `copy_file` | ❌ | Copy file to destination |
| `move_file` | ❌ | Move file to destination |
| `delete_file` | ✅ | Delete (backup to temp first) |
| `create_folder` | ❌ | Create directory |

### 6.3 Productivity Tools

| Tool | Description |
|---|---|
| `add_task` | Create a task |
| `list_tasks` | List all tasks (filterable by status) |
| `complete_task` | Mark a task done by ID or content match |
| `get_task_summary` | Task count stats |
| `add_reminder` | Natural-language time parsing via `dateparser` |
| `list_reminders` | Active reminders |
| `create_note` | Titled note with content |
| `list_notes` | All notes |
| `get_note` | Read note by ID or title match |
| `start_pomodoro` | 25-min focus timer (persisted in DB) |
| `stop_pomodoro` | Cancel active session |
| `pomodoro_status` | Elapsed time, cycles completed today |
| `schedule_future_task` | APScheduler-backed delayed agent execution |

### 6.4 Communication Tools

| Tool | Provider | Requires Confirmation |
|---|---|---|
| `send_email` | SMTP (aiosmtplib) | ✅ |
| `read_unread_emails` | IMAP (imap_tools) | ❌ |
| `send_outlook_email` | pywin32 (Windows only) | ✅ |
| `read_outlook_emails` | pywin32 (Windows only) | ❌ |
| `send_slack_message` | Slack SDK | ✅ |
| `list_slack_channels` | Slack SDK | ❌ |
| `read_slack_messages` | Slack SDK | ❌ |

### 6.5 Filesystem Tools

All sandboxed to `DATA_DIR/agent_workspace/`. Path traversal attempts are blocked at the `_safe_resolve()` level.

| Tool | Requires Confirmation | Description |
|---|---|---|
| `fs_list_directory` | ❌ | List workspace contents |
| `fs_read_file` | ❌ | Read a text file (5,000 char limit) |
| `fs_write_file` | ✅ | Create or overwrite a file |
| `fs_search_files` | ❌ | Glob search within workspace |

### 6.6 Developer Tools

| Tool | Requires Confirmation | Description |
|---|---|---|
| `execute_python_script` | ✅ | Docker sandbox — `--network=none`, `--memory=128m`, `--cpus=0.5`, non-root, auto-removed |

The sandbox runs `python:3.10-slim` containers. The script is mounted read-only, stdout/stderr is captured, and the container is removed on completion. Max execution time: 15 s (configurable per tool via `TOOL_TIMEOUTS`).

### 6.7 Workspace Search

| Tool | Description |
|---|---|
| `search_workspace` | Hybrid BM25 + semantic search over all indexed local files. Returns snippets with file path, line number, and RRF score. |

The indexer singleton is lazy-loaded on first call. If the index doesn't exist, the tool returns a helpful message directing the user to run `scripts/index_workspace.py`.

---

## 7. API Reference

Base path: `/api/v1`. Interactive Swagger UI at `/docs` (only in `DEBUG=true`).

### 7.1 Authentication

All protected routes require a **JWT Bearer token** in `Authorization: Bearer <token>`.

Tokens are HS256-signed with `SECRET_KEY`. In production (`ENV=production`), the `exp` claim is required.

**Generate a token for testing:**

```python
import jwt, datetime
payload = {
    "sub": "admin",
    "iat": datetime.datetime.utcnow(),
    "exp": datetime.datetime.utcnow() + datetime.timedelta(hours=24),
}
token = jwt.encode(payload, "your-secret-key", algorithm="HS256")
```

**RBAC roles** (set in the `UserORM.role` DB field):

| Role | Access |
|---|---|
| `admin` | All endpoints including system admin |
| `user` | Chat, voice, tasks, messaging |
| `guest` | READ_ONLY profile — destructive tools blocked |

### 7.2 Chat Endpoints

#### `POST /api/v1/chat`

Send a message and receive a synchronous response.

**Request:**
```json
{
  "message": "What is the weather in Delhi?",
  "source": "api",
  "session_id": "optional-session-uuid",
  "request_id": "optional-idempotency-key"
}
```

**Response:**
```json
{
  "response": "The weather in Delhi: Haze. Temperature is 31.5°C (feels like 36.2°C). Humidity is 72%.",
  "source": "api",
  "session_id": "550e8400-e29b-41d4-a716-446655440000",
  "tools_used": []
}
```

#### `GET /api/v1/chat/stream`

Server-Sent Events streaming (native Gemini `stream=True` or word-by-word fallback).

```bash
curl -N \
  -H "Authorization: Bearer $TOKEN" \
  "http://localhost:8000/api/v1/chat/stream?message=Tell+me+a+joke"

# Streams:
# data: {"delta": "Why"}
# data: {"delta": " do"}
# data: {"delta": " programmers ..."}
# data: [DONE]
```

Query params: `message` (required), `session_id` (optional), `source` (default `"api"`).

#### `GET /api/v1/chat/history`

```bash
curl -H "Authorization: Bearer $TOKEN" \
  "http://localhost:8000/api/v1/chat/history?session_id=<SESSION_ID>"
```

#### `POST /api/v1/chat/clear`

Clears conversation history from both Redis cache and PostgreSQL for the current session.

#### `GET /api/v1/chat/tools`

Returns all registered tools grouped by category.

### 7.3 Voice WebSocket

```
WS /api/v1/ws/voice
```

Pass the JWT token as a query parameter or in the upgrade headers.

**Protocol (per turn):**

1. **Client → Server:** Raw audio bytes (PCM / WAV chunk)
2. **Server → Client:** `{"type": "transcription", "text": "..."}`
3. **Server → Client:** `{"type": "response_text", "text": "..."}`
4. **Server → Client:** Binary audio bytes (MP3, Edge TTS)

**Python client example:**

```python
import asyncio, websockets

async def voice_session():
    uri = "ws://localhost:8000/api/v1/ws/voice"
    headers = {"Authorization": "Bearer YOUR_TOKEN"}
    async with websockets.connect(uri, additional_headers=headers) as ws:
        with open("audio.wav", "rb") as f:
            await ws.send(f.read())
        transcript = await ws.recv()   # JSON
        response   = await ws.recv()   # JSON
        audio      = await ws.recv()   # bytes

asyncio.run(voice_session())
```

### 7.4 Messaging

#### `POST /api/v1/messaging/send`

Unified outbound dispatch (Telegram, WhatsApp, Email):

```json
{
  "channel": "telegram",
  "to": "123456789",
  "message": "Hello from Amadeus!",
  "subject": null
}
```

#### `GET /api/v1/messaging/status`

```json
{"telegram": true, "whatsapp": false, "email": true}
```

#### Webhook endpoints

| Method | Path | Purpose |
|---|---|---|
| `POST` | `/api/v1/webhooks/telegram` | Inbound Telegram updates (secret token validated) |
| `GET` | `/api/v1/webhooks/whatsapp` | Meta hub challenge verification |
| `POST` | `/api/v1/webhooks/whatsapp` | Inbound WhatsApp messages |

### 7.5 Tasks

| Method | Path | Description |
|---|---|---|
| `POST` | `/api/v1/tasks` | Create task — body: `{"content": "..."}` |
| `GET` | `/api/v1/tasks` | List tasks — query: `?status_filter=pending&limit=100` |
| `GET` | `/api/v1/tasks/{id}` | Get task by ID |
| `PATCH` | `/api/v1/tasks/{id}/complete` | Mark complete |
| `DELETE` | `/api/v1/tasks/{id}` | Delete task |
| `GET` | `/api/v1/tasks/summary` | `{"total": N, "pending": N, "completed": N}` |

### 7.6 Health & Observability

| Method | Path | Auth | Description |
|---|---|---|---|
| `GET` | `/health` | ❌ | Liveness probe (load balancer) |
| `GET` | `/api/v1/health/detailed` | ❌ | DB, Redis, classifier status |
| `GET` | `/api/v1/llm/usage` | ❌ | Daily quota report per provider |
| `GET` | `/api/v1/metrics` | ❌ | Prometheus metrics |

---

## 8. Redis Quota Tracking

Daily usage counters are stored in Redis using atomic `INCR` + `EXPIREAT` so all workers share a consistent count:

| Provider | Redis Key | Daily Limit | TTL |
|---|---|---|---|
| LlamaCpp | — (local, unlimited) | ∞ | — |
| Ollama | — (local, unlimited) | ∞ | — |
| Groq | `llm_usage:groq:{date}` | 14,400 | 86,400 s |
| Gemini | `llm_usage:gemini:{date}` | 1,500 | 86,400 s |
| OpenAI | `llm_usage:openai:{date}` | 100 | 86,400 s |

When Redis is unavailable the router falls back to in-process counters that reset on restart. A cost alert is logged when the estimated daily spend exceeds $0.25.

---

## 9. Messaging Integrations

### 9.1 Telegram

Amadeus uses python-telegram-bot v20+ in **long-polling mode** (no webhooks, no public URL required).

**Setup:**
1. Create a bot via `@BotFather` and copy the token.
2. Set `TELEGRAM_BOT_TOKEN=...` in `.env`.
3. The polling loop starts automatically in the FastAPI lifespan.

Each Telegram message spawns an isolated `AmadeusService` session keyed by `chat_id`. A `TelegramConfirmationCallback` presents inline keyboard buttons for HITL approvals.

**Proactive messaging** — set `MASTER_TELEGRAM_CHAT_ID` to receive scheduled briefings from the APScheduler background job (`PROACTIVE_CHECK_INTERVAL_MINUTES=30`).

### 9.2 WhatsApp

Uses the **Meta WhatsApp Cloud API**.

**Setup:**
1. Create a Meta Business App and add the WhatsApp product.
2. Set `WHATSAPP_ACCESS_TOKEN`, `WHATSAPP_PHONE_NUMBER_ID`, `WHATSAPP_VERIFY_TOKEN`.
3. Register the webhook URL: `https://your-domain.com/api/v1/webhooks/whatsapp`.
4. Meta calls the `GET` endpoint with a hub challenge to verify — the adapter handles this automatically.

**Supported message types:** Text send/receive, interactive buttons, pre-approved message templates.

### 9.3 Email

Uses `imap_tools` (sync, threaded) for reading and `aiosmtplib` (async) for sending.

**Setup:**
```env
EMAIL_IMAP_SERVER=imap.gmail.com
EMAIL_SMTP_SERVER=smtp.gmail.com
EMAIL_SMTP_PORT=587
EMAIL_ADDRESS=your@gmail.com
EMAIL_APP_PASSWORD=your-app-password
```

For Gmail, generate an App Password in Google Account → Security → 2-Step Verification → App passwords.

---

## 10. Security Model

### Authentication
- JWT HS256 via `python-jose`
- `exp` claim required in production; missing `exp` is accepted in development
- Rate limiting keyed by `sub` claim (user ID) with IP fallback for unauthenticated requests

### Network Isolation (Docker)
- Redis (`6379`) and PostgreSQL (`5432`) ports are **not exposed** to the host — both are internal to `amadeus-network`
- Only the API port (`8000`) is exposed

### Secret Management
- API keys loaded from environment variables — never hardcoded
- `.env.prod`, `.env.staging`, `.env.local` are gitignored
- GitGuardian pre-commit hook scans for leaked secrets before every commit
- `SECRET_KEY` auto-generated by `Setup_Amadeus.bat`

### Tool Execution Safety
- Destructive tools require HITL confirmation with a 60-second timeout
- `READ_ONLY` permission profile hard-blocks all destructive tools
- Filesystem tools (`search_file`) restricted to `SEARCH_ALLOWED_DIRS`
- Sandboxed code execution: `--network=none`, `--memory=128m`, `--cpus=0.5`, non-root user, auto-removed container

### Observability
- OWASP-hardened logs — no API keys, raw user prompts, or auth tokens logged
- `bandit` security scan: 0 HIGH findings enforced in CI
- `pip-audit`: 0 actionable HIGH CVEs
- Prometheus metrics exposed at `/api/v1/metrics`

---

## 11. Deployment

### 11.1 Railway

**Automated (staging):** Merge a PR into `develop` to trigger a Railway staging deploy via GitHub Actions. Requires `RAILWAY_TOKEN` in GitHub secrets.

**Manual:**
```bash
npm install -g @railway/cli
railway login && railway link
railway up
```

Set in Railway dashboard: `SECRET_KEY`, `GROQ_API_KEY`, `GEMINI_API_KEY`, `DATABASE_URL` (Railway PostgreSQL plugin), `REDIS_URL` (Railway Redis plugin), `ENV=production`, `DEBUG=false`.

The Dockerfile is a **3-stage multi-stage build:**

| Stage | Purpose |
|---|---|
| `builder` | Installs Python dependencies |
| `model_cache` | Pre-bakes `faster-whisper` `small` model (~460 MB) — eliminates cold-start |
| `runtime` | Minimal production image, non-root user `amadeus` |

The entrypoint runs Alembic migrations then starts Uvicorn:
```bash
alembic upgrade head && uvicorn src.api.server:app --host 0.0.0.0 --port $PORT
```

### 11.2 Docker Compose (Self-Hosted)

```bash
# Production: 4 Gunicorn workers, resource limits
docker-compose --profile prod up -d

# Logs
docker-compose logs -f api-prod
```

### 11.3 Windows Daemon

1. **Build the binary:**
   ```bash
   python scripts/build_backend_binary.py
   # or
   python scripts/build_windows.py
   ```

2. **Install as a Windows Service** (run PowerShell as Administrator):
   ```powershell
   powershell -ExecutionPolicy Bypass -File scripts\install_windows_service.ps1
   ```
   Uses NSSM (auto-downloaded). Service auto-starts on boot, logs to `data\logs\`.

3. **Or run directly:**
   ```bat
   Start_Amadeus.bat
   ```

---

## 12. Development Guide

### 12.1 Adding an LLM Provider

1. Create `src/infra/llm/<name>_adapter.py` and inherit from `src.core.interfaces.llm.LLMAdapter`:
   ```python
   class MyAdapter(LLMAdapter):
       async def is_available(self) -> bool: ...
       async def generate_response(self, prompt, context, temperature, max_tokens) -> str: ...
   ```

2. Register in `src/container.py` → `_build_llm_router()`:
   ```python
   my_adapter = MyAdapter(api_key=settings.MY_API_KEY)
   return LLMRouter(..., my_adapter=my_adapter)
   ```

3. Add to `LLMRouter.DAILY_LIMITS` and `COST_PER_REQUEST`.

4. Write unit tests in `tests/unit/test_<name>_adapter.py`.

### 12.2 Adding a Tool

Tools live in `src/infra/tools/`. Use the `@tool` decorator:

```python
from src.infra.tools.base import tool, ToolCategory

@tool(
    name="my_tool",
    description="Does something useful. Trigger: 'do X', 'run Y'",
    category=ToolCategory.INFORMATION,
    parameters={
        "query": {"type": "string", "description": "The thing to process"},
    },
    requires_confirmation=False,  # Set True for destructive operations
)
async def my_tool(query: str) -> str:
    return f"Processed: {query}"
```

Register it in `AmadeusService._register_all_tools()`:
```python
from src.infra.tools.my_tools import get_my_tools
for tool in get_my_tools():
    self.tool_registry.register(tool)
```

The `SemanticToolRouter` picks it up automatically on the next startup. No retraining needed.

### 12.3 Testing

```bash
# Fast unit tests (no I/O, no Docker)
uv run pytest tests/unit/ -v

# Full test suite with coverage
uv run pytest tests/ --cov=src --cov-report=term-missing

# Integration tests (spins up a real PostgreSQL via testcontainers)
uv run pytest tests/ -m integration

# Skip slow tests
uv run pytest tests/ -m "not slow"
```

**Coverage gate: 80%** — enforced in CI and via `pyproject.toml` `fail_under = 80`.

**Load testing:**
```bash
locust -f locustfile.py --host http://localhost:8000
```

### 12.4 Coding Standards

| Tool | Purpose | Command |
|---|---|---|
| `ruff` | Lint + format (100 char lines) | `uv run ruff check src/ tests/` |
| `mypy` | Strict type checking | `uv run mypy src/` |
| `bandit` | Security scan (0 HIGH gate) | `uv run bandit -r src/ -ll` |
| `pip-audit` | CVE dependency audit | `uv run pip-audit` |

**Key conventions:**
- Type hints everywhere — `disallow_untyped_defs = true`
- Use domain exceptions from `src.core.exceptions` — never raise `LLMRateLimitError` for non-rate-limit errors
- No bare `except Exception: pass` — always log at minimum `logger.warning(...)`
- Docstrings on all public classes and methods
- Follow [[Conventional Commits](https://www.conventionalcommits.org/)](https://www.conventionalcommits.org/): `feat(llm):`, `fix(tools):`, `docs:`, etc.

---

## 13. Observability

### Prometheus Metrics (`/api/v1/metrics`)

| Metric | Type | Labels | Description |
|---|---|---|---|
| `amadeus_llm_calls_total` | Counter | `provider` | LLM calls per provider |
| `amadeus_tool_calls_total` | Counter | `tool_name` | Tool invocations |
| `amadeus_cache_hit_rate` | Gauge | — | Cache hit % (updated on every hit) |
| `amadeus_llm_cost_usd` | Gauge | — | Estimated cumulative LLM spend |
| HTTP latency histograms | Histogram | `path`, `method`, `status` | P50/P95/P99 per route (via `prometheus-fastapi-instrumentator`) |

### Structured Logging

All logs are JSON-formatted via `structlog`. The audit middleware attaches a `request_id` UUID to every request. Headers `X-Request-ID` and `X-Process-Time` are returned on all responses.

**Log files:** `data/logs/amadeus.log` (rotating, 10 MB, 5 backups)

### Sentry

Set `SENTRY_DSN` in `.env` to enable automatic error capture. The integration includes FastAPI request context and configurable `traces_sample_rate`.

---

## 14. Known Limitations & Roadmap

### Current Limitations

| Limitation | Notes |
|---|---|
| No user registration endpoint | Tokens must be generated externally with `SECRET_KEY` |
| Voice WebSocket JWT enforcement | Token checked downstream, not on upgrade handshake |
| Proactive loop session discovery | `session_ids` list in `AutonomousObservationLoop` is static — not loaded from DB |
| Windows-only Office tools | `create_excel_spreadsheet`, `create_word_document`, `send_outlook_email` require `pywin32` |

### Planned Improvements

- `/auth/register`, `/auth/login`, `/auth/refresh` endpoints with per-user session isolation
- WebSocket JWT enforcement on upgrade handshake
- Streaming TTS over WebSocket (chunk-by-chunk as audio arrives)
- Mobile / browser SDK for SSE streaming and voice endpoints
- Grafana dashboard for Prometheus cost gauges
- Dynamic skill loading — mount new tools as sandboxed Docker containers at runtime

---

## 15. Changelog Highlights

### v3.1.0 (2026-04-22)
- **Zero-Training Semantic Tool Router** — replaces sklearn SVM, hot-pluggable, cosine similarity threshold 0.50
- **Hybrid Workspace Indexer** — BM25 + dense vectors + RRF fusion, incremental builds, context-augmented chunking
- **Flash Memory Cache** — Tier-1 NumPy ring buffer (100 entries, 307 KB, threshold 0.85)
- **Security hardening** — Docker network isolation, Postgres/Redis ports no longer host-exposed, `SECRET_KEY` auto-generation, `.dockerignore` tightened

### v3.0.0 (2026-04-19)
- `LLMAdapter` abstract base class — all providers conform to a typed interface
- `LlamaCppAdapter` multi-turn memory via `ConversationContext`
- Critical fixes: Qdrant UUIDv5 upsert, sklearn version mismatch, LlamaCpp exception type correctness
- Coverage gate raised to 80%

### v2.0.0 (2026-04-17)
- Full Clean Architecture rewrite (core / app / infra / api)
- Multi-LLM router with Redis quota tracking
- FastAPI REST + WebSocket API with JWT auth
- Telegram, WhatsApp, Email integrations
- Docker + Railway deployment

---

*For bugs and security vulnerabilities, see [[SECURITY.md](https://claude.ai/chat/SECURITY.md)](SECURITY.md). For contributions, see [[CONTRIBUTING.md](https://claude.ai/chat/CONTRIBUTING.md)](CONTRIBUTING.md).*