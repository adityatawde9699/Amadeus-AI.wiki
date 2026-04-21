Welcome to the Amadeus-AI Wiki
Amadeus-AI v3.1.0 is a production-grade, multi-modal AI assistant backend built on Clean Architecture. It unifies text, voice, and tool execution under a single API.

Core Capabilities
Multi-LLM Routing: Implements fallback routing across LlamaCpp, Ollama, Groq (Llama 3.3 70B), Gemini 2.5 Flash, and OpenAI GPT-4o-mini. Quotas are tracked via a Redis-backed daily usage limiter shared across workers.

Omni-Workspace RAG: Utilizes a hybrid search engine combining BM25 lexical search with all-mpnet-base-v2 dense vector retrieval.

Voice Integration: Features real-time bidirectional WebSocket communication using faster-whisper for STT and Edge TTS for speech synthesis.

The Tool Triage Architecture
Amadeus dynamically selects tools using a zero-training mathematical routing system rather than a rigid ML classifier.

```mermaid
block-beta
  columns 1

  block:clients["🌐  CLIENT LAYER"]:1
    columns 3
    A["🖥️ HTTP / REST\nclients"] B["🎙️ WebSocket\nvoice stream"] C["📨 Telegram /\nWhatsApp / Email"]
  end

  space

  block:api["⚡  API LAYER  —  src/api/"]:1
    columns 3
    D["🔐 JWT Auth\n& RBAC"] E["🛡️ Rate Limiter\nSlowAPI"] F["📋 Audit Logger\nRequest IDs"]
    G["/chat  /tasks\n/voice  /llm"] H["/webhooks\n/messaging"] I["WS /ws/voice\nSSE stream"]
  end

  space

  block:app["🧠  APPLICATION LAYER  —  src/app/"]:1
    columns 3
    J["🤖 AmadeusService\nOrchestrator"] K["🔧 ToolRegistry\nML Classifier"] L["🎤 VoiceService\nSTT → LLM → TTS"]
  end

  space

  block:core["💎  CORE  —  src/core/"]:1
    columns 4
    M["📐 Domain\nModels"] N["🔌 LLMAdapter\nABC"] O["⚙️ Settings\nPydantic"] P["❌ Exceptions\nHierarchy"]
  end

  space

  block:infra["🔩  INFRASTRUCTURE  —  src/infra/"]:1
    columns 3
    block:llmblock["🤖 LLM"]:1
      columns 1
      Q["LlamaCpp  (local)"] R["Ollama  (local)"] S["Groq / Gemini / OpenAI"]
    end
    block:datablock["💾 Data"]:1
      columns 1
      T["PostgreSQL / SQLite"] U["Redis Cache"] V["Qdrant Vectors"]
      V2["Flash Memory Cache"]
    end
    block:svcblock["🛠️ Services"]:1
      columns 1
      W["Whisper STT\nEdge TTS"] X["DDG→Tavily\nSearch Router"] Y["Tools: info /\nproductivity / system"]
      Z["Workspace Indexer\nHybrid RAG"]
    end
  end

  clients --> api
  api --> app
  app --> core
  app --> infra
  core --> infra
```

### Request Lifecycle — Chat Endpoint

```mermaid
sequenceDiagram
    autonumber
    participant Client
    participant FastAPI as ⚡ FastAPI
    participant Auth as 🔐 JWT Auth
    participant Amadeus as 🤖 AmadeusService
    participant Classifier as 📊 ML Classifier
    participant Agent as 🔄 Agent Loop
    participant Router as 🔀 LLMRouter
    participant LlamaCpp as 💻 LlamaCpp
    participant Ollama as 🦙 Ollama
    participant Groq as ☁️ Groq
    participant Cache as ⚡ Redis Cache
    participant DB as 🗄️ PostgreSQL

    Client->>FastAPI: POST /api/v1/chat
    FastAPI->>Auth: Verify JWT Bearer
    Auth-->>FastAPI: ✅ User claims
    FastAPI->>Amadeus: process_message()
    Amadeus->>Cache: Cache lookup (1h TTL)
    alt Cache HIT
        Cache-->>Amadeus: Cached response
    else Cache MISS
        Amadeus->>Classifier: route(message)
        Note over Classifier: SemanticToolRouter (cosine sim)
        Classifier-->>Amadeus: tool_name (< 10ms)
        Amadeus->>Agent: run_agent_loop()
        Agent->>Router: generate(prompt, context)
        Router->>LlamaCpp: is_available()?
        alt LlamaCpp available
            LlamaCpp-->>Router: ✅ Response
        else LlamaCpp not configured
            Router->>Ollama: is_available()?
            alt Ollama running
                Ollama-->>Router: ✅ Response
            else Quota / Unavailable
                Router->>Groq: generate()
                Groq-->>Router: ✅ Response
            end
        end
        Router-->>Agent: (response, provider_used)
        Agent-->>Amadeus: final_response
        Amadeus->>Cache: Store response (1h TTL)
        Amadeus->>DB: Persist conversation history
    end
    Amadeus-->>FastAPI: ChatResponse
    FastAPI-->>Client: 200 JSON
```

### Voice Pipeline

```mermaid
flowchart LR
    A(["🎙️ Audio\nBytes"]):::input
    B(["📝 Transcribed\nText"]):::step
    C(["🧠 LLM\nResponse"]):::step
    D(["🔊 TTS\nAudio"]):::output

    A -->|"faster-whisper\nCPU / CUDA"| B
    B -->|"LLMRouter\nlocal-first"| C
    C -->|"Edge TTS\nen-US-JennyNeural"| D

    subgraph ws ["WebSocket  /api/v1/ws/voice"]
        B
        C
    end

    classDef input  fill:#E1F5EE,stroke:#1D9E75,color:#04342C,rx:8
    classDef step   fill:#EEEDFE,stroke:#7F77DD,color:#26215C,rx:8
    classDef output fill:#FAEEDA,stroke:#BA7517,color:#412402,rx:8
```


```mermaid
flowchart TD
    A(["📨 Incoming Request"]):::start

    A --> LC{"💻 LlamaCpp\nSLM_MODEL_PATH set?"}
    LC -- "Yes — offline\nGGUF model" --> LCR["💻 LlamaCpp\nLocal · Offline · Free · PRIMARY"]
    LC -- "Not configured" --> B{"🦙 Ollama\nrunning locally?"}

    B -- "Yes — unlimited" --> C["🦙 Ollama\nLocal · Offline · Free"]
    B -- "No / unavailable" --> D{"☁️ Groq\nquota < 14,400/day?"}

    D -- Yes --> E["🟡 Groq\nLlama 3.3 70B · Free tier"]
    D -- Exhausted --> F{"✨ Gemini\nquota < 1,500/day?"}

    F -- Yes --> G["🟠 Gemini 2.5 Flash\nFree tier"]
    F -- Exhausted --> H{"🔑 OpenAI key\nconfigured?"}

    H -- Yes --> I["🔴 OpenAI GPT-4o-mini\nPaid — emergency fallback"]
    H -- No --> J(["🚫 LLMRateLimitError\nHTTP 503"]):::error

    LCR --> K(["✅ Response"]):::ok
    C   --> K
    E   --> K
    G   --> K
    I   --> K

    classDef start fill:#E1F5EE,stroke:#1D9E75,color:#04342C,font-weight:bold
    classDef ok    fill:#EAF3DE,stroke:#639922,color:#173404,font-weight:bold
    classDef error fill:#FCEBEB,stroke:#A32D2D,color:#501313,font-weight:bold

    style LCR fill:#dbedf9,stroke:#378ADD,color:#0C447C,font-weight:bold
    style C   fill:#EAF3DE,stroke:#639922,color:#173404
    style E   fill:#FAEEDA,stroke:#BA7517,color:#412402
    style G   fill:#FAECE7,stroke:#D85A30,color:#4A1B0C
    style I   fill:#FCEBEB,stroke:#c0392b,color:#501313
```

**Quota tracking keys in Redis:**

| Provider | Redis key | Daily limit | TTL |
|----------|-----------|-------------|-----|
| LlamaCpp | — (local GGUF, unlimited) | ∞ | — |
| Ollama | — (local server, unlimited) | ∞ | — |
| Groq | `llm_usage:groq:{date}` | 14,400 req | 86400 s |
| Gemini | `llm_usage:gemini:{date}` | 1,500 req | 86400 s |
| OpenAI | `llm_usage:openai:{date}` | 100 req | 86400 s |

Counters are incremented atomically with `INCR` and set to expire at midnight via `EXPIREAT`. All workers share the same counter, preventing cross-process over-quota.


Destructive operations (e.g., terminate_program, delete_file, execute_python) are strictly isolated behind a Human-In-The-Loop (HITL) gate. The orchestrator pauses the agent and requires explicit client-side authorization before proceeding.

Architectural Reality Check
Reviewing the proposed upgrades in your Amadeus_Semantic_Integration_Ideas.md, there are too many parallel tracks here. You need to cut scope immediately.

Attempting to build an event-driven watchdog daemon for incremental indexing, a hybrid lexical/semantic RAG engine, a background duplicate logic hunter, and context-augmented AST chunking all at once will trap you in dependency and implementation hell. Model implementation and data pipeline management are highly complex, especially on Windows environments where file-locking and multiprocessing behave differently than Linux.

Cut the following from your immediate scope:

Event-Driven Incremental Indexing: Running a continuous background daemon monitoring C:\Users\ASUS\ will result in massive performance bottlenecks and memory leaks. Stick to the CLI-based batch indexing script (index_workspace.py) until the core retrieval accuracy is perfected.

The "Duplicate Logic" Hunter: This is an expensive background optimization that adds no immediate value to the conversational agent. Drop it.

Focus strictly on these production tracks:

The Zero-Training Semantic Tool Router: You are replacing the old SVM classifier with a NumPy matrix multiply against all-mpnet-base-v2. Ensure this matrix generation pipeline is rock solid, cached properly in .npz files, and handles cold-starts cleanly.

Tier-1 Flash Memory Cache: Validating cosine similarity thresholds (> 0.85) entirely in memory is an excellent system design choice that drastically reduces latency. Build this implementation first before messing with complex AST chunking logic.