# Yuvamanasx Enterprise System Architecture Blueprint
**Institutional R&D Reference Implementation for Public Healthcare & Education**

This document specifies the **MNC-grade enterprise system architecture** for the Yuvamanasx platform. Designed to the standards of global technology leaders and enterprise healthcare institutions, this blueprint decomposes the system into **8 decoupled architectural layers**, ensuring strict separation of concerns, zero-trust PII isolation under DPDPA 2023, high-throughput open-source LLM serving, and standardized Model Context Protocol (MCP) integrations.

---

## 1. MNC-Grade Layered Architecture Diagram (Mermaid)

The diagram below illustrates the comprehensive multi-tier architecture of Yuvamanasx, mapping data flows from client discovery touchpoints through edge security gateways, agentic orchestration cores, local open-source LLM inference engines, and decoupled storage persistence.

```mermaid
graph TB
    subgraph L1 ["📱 Layer 1: Client & Discovery Touchpoints"]
        MClient["📱 Mobile Client (React Native / Flutter)"]
        WPortal["🌐 Web Portal (University SSO Integration)"]
        BotBridge["💬 Bot Bridges (WhatsApp / Telegram Webhooks)"]
        QRNodes["🏷️ Campus QR Touchpoints (ID Cards / Library)"]
    end

    subgraph L2 ["🛡️ Layer 2: Edge Security & DPDPA 2023 Gateway"]
        ZRate["📶 Zero-Rated Telecom Proxy"]
        APIGW["🛡️ API Gateway & Reverse Proxy (FastAPI / Nginx)"]
        VPC["🔐 Python OTP Parental Consent Gateway"]
        Presidio["🧽 Microsoft Presidio PII Scrubbing Engine"]
        TkHash["🔑 SHA-256 Tokenization Engine (Tk Hashing)"]
    end

    subgraph L3 ["🧠 Layer 3: Google ADK 2.0 Host & Orchestration Core"]
        FastAPI["⚡ Python / FastAPI Host Core"]
        ADK["🧠 Google ADK 2.0 Multi-Agent Orchestrator"]
        A2A["🔄 Agent2Agent (A2A) Graph Pipeline"]
    end

    subgraph L4 ["🤖 Layer 4: Collaborative Multi-Agent Network"]
        Triage["🩺 Clinical Triage Agent (PHQ-9 / GAD-7)"]
        CBT["🧘 Empathetic CBT Companion Agent"]
        Resource["📚 Resource Matching Agent (22 Languages)"]
        Escalation["🚨 Escalation & Scheduling Agent"]
    end

    subgraph L5 ["🖥️ Layer 5: 100% Free Open-Source LLM Serving"]
        vLLM["🖥️ vLLM / Ollama Local Inference Server"]
        Llama3["🦙 Llama 3 8B (Reasoning & Triage Engine)"]
        Gemma2["💎 Gemma 2 9B (Empathy & CBT Engine)"]
        Rasa["🤖 Rasa NLU (Intent & Entity Extraction)"]
    end

    subgraph L6 ["🔌 Layer 6: Model Context Protocol (MCP) Layer"]
        McpRouter["🔗 Native McpToolset Client / Router"]
        SSE["📡 Transport: JSON-RPC 2.0 over SSE & stdio"]
        CalMCP["📅 Calendar MCP Server (Google Workspace)"]
        DbMCP["💾 Database MCP Server (Profile & Logs)"]
        AudioMCP["🎧 Multilingual Content & Audio MCP Server"]
    end

    subgraph L7 ["🗄️ Layer 7: Decoupled & Encrypted Storage"]
        Postgres["🗄️ Relational Identity DB (PostgreSQL)"]
        Mongo["📊 Anonymized Transaction Logs (MongoDB Atlas)"]
        Watermelon["📦 Offline Client Cache (WatermelonDB / SQLite)"]
        CloudObj["☁️ Open Cloud Object Store (Binaural Beats)"]
    end

    subgraph L8 ["📈 Layer 8: Institutional Analytics & Governance"]
        Dashboard["📈 De-Identified Institutional Admin Dashboard"]
        Bench["⏱️ Latency & Throughput Benchmarking Engine"]
    end

    %% Edge & Security Routing
    MClient & WPortal & BotBridge & QRNodes --> ZRate
    ZRate --> APIGW
    APIGW --> VPC
    VPC --> Presidio
    Presidio --> TkHash
    TkHash --> FastAPI

    %% Core Orchestration & Agent Routing
    FastAPI --> ADK
    ADK --> A2A
    A2A --> Triage & CBT & Resource & Escalation
    
    %% LLM Inference Routing
    Triage & CBT & Resource & Escalation <-->|A2A Protocol| vLLM
    vLLM --> Llama3 & Gemma2 & Rasa
    
    %% MCP Router & Transport Routing
    Triage & CBT & Resource & Escalation --> McpRouter
    McpRouter --> SSE
    SSE --> CalMCP & DbMCP & AudioMCP
    
    %% Storage & Persistence Routing
    CalMCP --> Postgres
    DbMCP --> Mongo
    AudioMCP --> CloudObj
    
    %% Offline Sync & Analytics Routing
    MClient <-->|Periodic Offline Sync| Watermelon
    Mongo --> Dashboard
    FastAPI --> Bench
```

---

## 2. Enterprise ASCII Architecture Blueprint

For integration into plaintext documentation, institutional specifications, and terminal reports, Yuvamanasx utilizes the following high-precision ASCII engineering diagram:

```
+===================================================================================================================+
|                                  Yuvamanasx ENTERPRISE SYSTEM ARCHITECTURE BLUEPRINT                                  |
+===================================================================================================================+
|  [LAYER 1: CLIENT & TOUCHPOINTS]                                                                                  |
|   +-----------------------+     +-----------------------+     +-----------------------+     +-----------------+   |
|   |   📱 Mobile Client    |     |    🌐 Web Portal      |     |    💬 Bot Bridges     |     | 🏷️ QR Access    |   |
|   | (React Native/Flutter)|     |  (University SSO)     |     |  (WhatsApp/Telegram)  |     | (Campus Nodes)  |   |
|   +-----------+-----------+     +-----------+-----------+     +-----------+-----------+     +--------+--------+   |
|               |                             |                             |                          |            |
|               +-----------------------------+--------------+--------------+--------------------------+            |
|                                                            |                                                      |
+------------------------------------------------------------+------------------------------------------------------+
|  [LAYER 2: EDGE SECURITY & DPDPA 2023 GATEWAY]             ▼ (Encrypted WebSockets / HTTPS / Zero-Rated Proxy)    |
|   +-----------------------------------------------------------------------------------------------------------+   |
|   |                                     🛡️ API Gateway & Reverse Proxy                                        |   |
|   +--------------------------------------------------------+--------------------------------------------------+   |
|                                                            |                                                      |
|   +---------------------------+    +-----------------------+-------+    +-------------------------------------+   |
|   | 🔐 Python OTP Consent GW  |--->| 🧽 Microsoft Presidio Engine  |--->| 🔑 SHA-256 Tokenization Engine (Tk) |   |
|   |  (DPDPA Section 9 Check)  |    |  (Automated PII Scrubbing)    |    |  (Identity Decoupling Boundary)     |   |
|   +---------------------------+    +-------------------------------+    +------------------+------------------+   |
|                                                                                            |                      |
+--------------------------------------------------------------------------------------------+----------------------+
|  [LAYER 3: CORE ORCHESTRATION]                                                             ▼ (Anonymized Payload) |
|   +-----------------------------------------------------------------------------------------------------------+   |
|   | ⚡ Python / FastAPI Host Core  <--->  🧠 Google ADK 2.0 Multi-Agent Orchestrator  <--->  🔄 A2A Graph      |   |
|   +--------------------------------------------------------+--------------------------------------------------+   |
|                                                            |                                                      |
+------------------------------------------------------------+------------------------------------------------------+
|  [LAYER 4: COLLABORATIVE MULTI-AGENT NETWORK]              ▼                                                      |
|   +-----------------------+     +-----------------------+     +-----------------------+     +-----------------+   |
|   |  🩺 Triage Agent      |     |  🧘 CBT Companion     |     |  📚 Resource Agent    |     | 🚨 Escalation   |   |
|   |  (PHQ-9 / GAD-7)      |     |  (Behavioral Act.)    |     |  (22-Language Hub)    |     |  (Crisis Inter.)|   |
|   +-----------+-----------+     +-----------+-----------+     +-----------+-----------+     +--------+--------+   |
|               |                             |                             |                          |            |
|               +-----------------------------+--------------+--------------+--------------------------+            |
|                                                            |                                                      |
+------------------------------------------------------------+------------------------------------------------------+
|  [LAYER 5: INFERENCE & LLM SERVING]                        ▼ (Agent2Agent Protocol / Local Inference)             |
|   +-----------------------------------------------------------------------------------------------------------+   |
|   | 🖥️ vLLM / Ollama Server  <--->  🦙 Llama 3 8B (Triage)  |  💎 Gemma 2 9B (CBT)  |  🤖 Rasa NLU (Intents)   |   |
|   +-----------------------------------------------------------------------------------------------------------+   |
|                                                            ^                                                      |
|                                                            | (McpToolset Router)                                  |
+------------------------------------------------------------+------------------------------------------------------+
|  [LAYER 6: MODEL CONTEXT PROTOCOL (MCP)]                   ▼                                                      |
|   +-----------------------------------------------------------------------------------------------------------+   |
|   | 🔗 Native McpToolset Client / Router  <--->  📡 Transport Pipes: JSON-RPC 2.0 over SSE & stdio IPC        |   |
|   +--------------------------------------------------------+--------------------------------------------------+   |
|               |                                            |                                         |            |
|               ▼                                            ▼                                         ▼            |
|   +---------------------------+                +---------------------------+             +--------------------+   |
|   |  📅 Calendar MCP Server   |                |   💾 Database MCP Server  |             | 🎧 Multilingual &  |   |
|   |  (Google Workspace Slots) |                |   (Profile & Log Ops)     |             |    Audio MCP Server|   |
|   +-----------+---------------+                +-----------+---------------+             +---------+----------+   |
|               |                                            |                                       |              |
+---------------+--------------------------------------------+---------------------------------------+--------------+
|  [LAYER 7: DECOUPLED STORAGE]                              |                                       |              |
|               ▼                                            ▼                                       ▼              |
|   +---------------------------+                +---------------------------+             +--------------------+   |
|   | 🗄️ Relational Identity DB |                | 📊 Anonymized Trans. Logs |             | ☁️ Open Cloud Store|   |
|   |  (PostgreSQL / Encrypted) |                |  (MongoDB Atlas under Tk) |             |  (Binaural Beats)  |   |
|   +---------------------------+                +-----------+---------------+             +--------------------+   |
|                                                            |                                                      |
|   +---------------------------+                            |                             +--------------------+   |
|   | 📦 Offline Client Cache   |<===========================+============================>| 📈 Admin Dashboard |   |
|   |  (WatermelonDB / SQLite)  |       Periodic Offline Sync Engine                       |  (De-Identified)   |   |
|   +---------------------------+                                                          +--------------------+   |
+===================================================================================================================+
```

---

## 3. Layer-by-Layer Technical Specification

### Layer 1: Client & Discovery Touchpoints
* **Mobile Client**: Developed in React Native / Flutter, engineered specifically for low-end Android smartphones prevalent in Tier-2/3 institutions. Incorporates responsive HSL ergonomics and offline-first capabilities.
* **Web Portal SSO Integration**: Seamlessly embeds into existing University Student Portals (e.g., ERP systems, Moodle) via OAuth 2.0 / SAML Single Sign-On, eliminating registration friction.
* **Anonymous Bot Bridges**: Connects directly to WhatsApp and Telegram via webhook endpoints. Allows students to complete Level I and Level II triage through chat apps without downloading a standalone app or leaving a visible app icon on their personal screen.
* **Campus QR Touchpoints**: Physical "Offline Access Nodes" embedded on Student ID cards, hostel notice boards, and library desks, routing users directly into the secure portal.

### Layer 2: Edge Security & DPDPA 2023 Gateway
* **Zero-Rated Telecom Proxy**: Routes mobile traffic through partnered regional telecom networks, stripping cellular data charges so rural students with zero balance can access healthcare counseling and audio therapy.
* **Python OTP Parental Consent Gateway**: Enforces age-gating under **DPDPA 2023 Section 9**. If a student is under 18, the system intercepts the registration and triggers a Python-orchestrated OTP verification workflow to a parent/guardian's mobile number, establishing an auditable consent timestamp without relying on government biometric APIs.
* **Microsoft Presidio PII Scrubbing Engine**: Operates as a mandatory security proxy before any text reaches the LLM layer. Presidio automatically detects and scrubs Personal Identifiable Information (student names, phone numbers, email addresses, institutional roll numbers, and location names), replacing them with generic entity tags (e.g., `<PERSON>`, `<ID_NUM>`).
* **SHA-256 Tokenization Engine ($T_k$)**: Generates an irreversible cryptographic hash of the student's identity. The system assigns a unique session token $T_k$. All subsequent agent processing, counseling logs, and triage scoring occur strictly under $T_k$.

### Layer 3: Google ADK 2.0 Host & Orchestration Core
* **Python / FastAPI Host Core**: High-concurrency asynchronous backend serving as the runtime environment for agent execution and WebSocket streaming.
* **Google ADK 2.0 Multi-Agent Orchestrator**: Manages state transitions, session context, and tool execution using Google's Agent Development Kit.
* **Agent2Agent (A2A) Graph Pipeline**: Implements directed acyclic graphs (DAGs) for inter-agent communication, ensuring clean handoffs between triage, therapy, resource matching, and escalation without context loss.

### Layer 4: Collaborative Multi-Agent Network
* **Clinical Triage Agent**: Administers validated psychometric assessments (**PHQ-9** for depression and **GAD-7** for anxiety). Calculates clinical scores, evaluates longitudinal mood trends, and assigns students to Stepped-Care Levels I through IV.
* **Empathetic CBT Companion Agent**: Conducts structured Cognitive Behavioral Therapy (CBT) dialogue, guiding students through cognitive reframing, behavioral activation, and gratitude logging inside a sandboxed environment.
* **Inclusive Resource Matching Agent**: Evaluates student cultural and linguistic preferences to dynamically recommend psychoeducational literature, video guides, and acoustic therapy tracks across **22 scheduled Indian languages**.
* **Escalation & Scheduling Agent**: Monitors dialogue for crisis markers (e.g., PHQ-9 $\ge$ 20 or self-harm keywords). When triggered, it executes immediate prompt-intercepts, halts automated chat, alerts campus crisis teams, and books emergency doctor appointments.

### Layer 5: 100% Free Open-Source LLM Serving
* **vLLM / Ollama Local Inference Server**: Self-hosted inference server utilizing PagedAttention and tensor parallelism to deliver sub-100ms token generation latency on local or institutional GPU clusters without external API costs or vendor lock-in.
* **Llama 3 8B**: Finetuned open-source large language model dedicated to complex clinical reasoning, diagnostic scoring, and multi-step triage evaluation.
* **Gemma 2 9B**: Compact, high-efficiency open-source model optimized for empathetic conversational nuance, psychoeducation delivery, and regional language translation.
* **Rasa NLU**: Lightweight open-source natural language understanding engine used for rapid intent classification and entity extraction during high-volume campus check-ins.

### Layer 6: Model Context Protocol (MCP) Layer
* **Native McpToolset Client / Router**: Embedded directly within the Google ADK host, standardizing all external tool calls and database queries through open Model Context Protocol (MCP) specifications.
* **Transport Pipes**: Enforces **JSON-RPC 2.0** message formatting over **Server-Sent Events (SSE)** for remote servers and standard input/output (**stdio**) for co-located local processes.
* **Calendar MCP Server**: Interacts with Google Workspace API to query counselor availability and book anonymous appointment slots (booking under token $T_k$) without revealing student names to public calendars.
* **Database MCP Server**: Provides secure, schema-validated CRUD operations for reading and writing anonymized clinical health logs, preventing SQL injection and unauthorized database scans.
* **Multilingual Content & Audio MCP Server**: Dynamically fetches localized text strings, audio voiceovers, and Binaural Beats therapeutic frequency tracks from cloud object stores.

### Layer 7: Decoupled & Encrypted Storage
* **Relational Identity DB (PostgreSQL)**: Stored in an isolated private subnet with AES-256 encryption at rest. Holds only basic registration details and parental consent timestamps, completely separated from health records.
* **Anonymized Transaction Logs (MongoDB Atlas)**: Stored in a separate physical database tier. Records chat transcripts, PHQ-9/GAD-7 scores, and CBT progress strictly under the anonymized token $T_k$. A breach of this database reveals zero identifiable student data.
* **Offline Client Cache (WatermelonDB / SQLite)**: Embedded inside the student mobile client. Caches daily mood logs, CBT exercises, and therapeutic binaural audio tracks locally. Features an exponential backoff background sync engine that synchronizes with MongoDB Atlas when network connectivity is restored.
* **Open Cloud Object Store**: Distributed storage hosting compressed audio loops for the **Acoustic Medicine Library** (432 Hz, 528 Hz, 40 Hz Gamma, 174 Hz, and Delta Waves).

### Layer 8: Institutional Analytics & Governance
* **De-Identified Institutional Admin Dashboard**: Web application providing university deans and campus counselors with real-time aggregated analytics. Visualizes campus-wide stress heatmaps, exam-period anxiety spikes, and triage level distributions without violating student privacy.
* **Latency & Throughput Benchmarking Engine**: Continuously tracks system performance, ensuring API response times remain under 200ms and LLM token streaming exceeds 45 tokens/sec during peak campus usage.

---

## 4. Security & Compliance Boundary Matrix

```
+---------------------------------------------------------------------------------------------------+
|                              DPDPA 2023 SECURITY & DATA FLOW MATRIX                               |
+-----------------------------------+---------------------------------------------------------------+
| Architectural Boundary            | Security Control & Privacy Enforcement                        |
+-----------------------------------+---------------------------------------------------------------+
| Client -> Edge Gateway            | TLS 1.3 encryption; Zero-rated proxy header validation;       |
|                                   | Webhook signature verification for WhatsApp/Telegram bots.    |
+-----------------------------------+---------------------------------------------------------------+
| Edge Gateway -> Presidio Engine   | Mandatory PII entity recognition and scrubbing before LLM     |
|                                   | ingestion; stripping names, phone numbers, and roll numbers.  |
+-----------------------------------+---------------------------------------------------------------+
| Presidio Engine -> ADK Host Core  | Irreversible SHA-256 hashing ($T_k$); replacement of real       |
|                                   | student identity with anonymous cryptographic session token.  |
+-----------------------------------+---------------------------------------------------------------+
| ADK Host Core -> Open-Source LLMs | Local vLLM / Ollama inference; zero data transmission to      |
|                                   | third-party or proprietary commercial cloud AI providers.     |
+-----------------------------------+---------------------------------------------------------------+
| ADK Host Core -> MCP Servers      | Restricted JSON-RPC 2.0 tool execution; MCP servers operate   |
|                                   | with least-privilege database and calendar access scopes.     |
+-----------------------------------+---------------------------------------------------------------+
| Relational DB <-> Health Log DB   | Physical database separation; zero foreign key relationships  |
|                                   | between PostgreSQL identity tables and MongoDB health logs.   |
+-----------------------------------+---------------------------------------------------------------+
```
