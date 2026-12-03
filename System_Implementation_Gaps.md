# Yuvamanasx: Technical Implementation Guide

To implement the system based on the gaps identified above, here are the detailed technical specifications to build the entire system:

## 1. Database Schemas & Data Models

### PostgreSQL (Identity DB - Highly Secure)
Stores only identity and consent data.
* **`users` Table:**
  * `id` (UUID, Primary Key)
  * `mobile_hash` (VARCHAR, hashed mobile number for SSO)
  * `dob` (DATE, for age gating)
  * `tk_hash` (VARCHAR, SHA-256 decoupled token) - *Used to interface with MongoDB*
  * `created_at` (TIMESTAMP)
* **`parental_consent` Table:**
  * `id` (UUID, Primary Key)
  * `user_id` (UUID, Foreign Key)
  * `guardian_contact_hash` (VARCHAR)
  * `otp_hash` (VARCHAR)
  * `status` (ENUM: 'pending', 'verified', 'rejected')
  * `signed_at` (TIMESTAMP)

### MongoDB Atlas (Health Logs - Anonymized)
Stores all clinical and interaction data referenced strictly by `tk_hash`.
* **`chat_sessions` Collection:**
  * `_id` (ObjectId)
  * `tk_hash` (String, Indexed)
  * `agent_type` (String: 'triage', 'cbt', 'escalation')
  * `messages` (Array of Objects: `{ sender: 'user'|'agent', content: String, timestamp: Date }`)
* **`assessments` Collection:**
  * `_id` (ObjectId)
  * `tk_hash` (String, Indexed)
  * `assessment_type` (String: 'PHQ-9' | 'GAD-7')
  * `total_score` (Int)
  * `triage_level` (Int: 1-4)
  * `administered_at` (Date)

### WatermelonDB / SQLite (Mobile Offline Cache)
* **`mood_logs` Table:** `id`, `mood_score`, `journal_entry`, `timestamp`, `sync_status`
* **`audio_library` Table:** `id`, `frequency_hz`, `title`, `local_filepath`, `is_downloaded`

---

## 2. API Contracts & Endpoints (FastAPI)

### Authentication & Consent API
* **`POST /api/v1/auth/register`**
  * **Payload:** `{ "dob": "2008-05-14", "sso_token": "..." }`
  * **Response:** `{ "status": "consent_required", "tk_hash": "a1b2c3d4..." }`
* **`POST /api/v1/auth/verify-consent`**
  * **Payload:** `{ "tk_hash": "a1b2c3d4...", "otp": "123456" }`
  * **Response:** `{ "status": "success", "session_token": "..." }`

### Real-Time Agent Communication (WebSocket / SSE)
* **`WS /ws/v1/chat/{tk_hash}`**
  * Uses JSON-RPC 2.0 format for MCP standards.
  * **Client Message:** `{ "jsonrpc": "2.0", "method": "chat", "params": { "message": "I feel overwhelmed with exams." }, "id": 1 }`
  * **Server Stream:** Server-Sent Events (SSE) streaming tokenized LLM responses.

### Resource API
* **`GET /api/v1/resources/audio?symptom=anxiety`**
  * **Response:** `{ "frequency": "432Hz", "url": "https://object-store/audio/432hz_theta.mp3" }`

---

## 3. Agent Prompts & Orchestration Logic

### Triage Agent (Llama 3 8B)
**System Prompt:** 
> "You are the Yuvamanasx Clinical Triage Agent. Your goal is to administer the PHQ-9 and GAD-7 assessments conversationally. Ask one question at a time. Evaluate the user's response to assign a score from 0-3 for each symptom. Do not provide therapy; focus solely on clinical assessment and risk evaluation. If you detect self-harm intent, immediately output `[SYSTEM_ESCALATION_TRIGGER]`."

### Empathetic CBT Companion (Gemma 2 9B)
**System Prompt:** 
> "You are an empathetic Cognitive Behavioral Therapy (CBT) companion. Guide the user through cognitive reframing. When they express a negative academic thought, help them identify the cognitive distortion (e.g., catastrophizing, imposter syndrome) and gently guide them to a balanced perspective. Use warm, supportive language."

### Orchestration Logic (Google ADK 2.0 A2A Graph)
* **State 1:** User connects -> Routed to **Triage Agent**.
* **State 2:** Triage calculates score.
  * If PHQ-9 < 10 -> Route to **CBT Agent**.
  * If PHQ-9 >= 10 and < 20 -> Route to **Resource Agent** (schedule counselor).
  * If PHQ-9 >= 20 -> Trigger **Escalation Agent** immediately.

---

## 4. UI/UX Designs & Screen Flows

### Screen Flows
1. **Onboarding/SSO Screen:** University Login -> DOB Input.
2. **DPDPA Gateway Screen:** If <18, screen blocks access and prompts for Parent's Mobile Number for OTP.
3. **Home Dashboard:**
   * Top: "How are you feeling today?" (Quick mood logger).
   * Middle: "Continue your session" (Entry point to CBT Agent).
   * Bottom: Horizontal scroll of "Acoustic Medicine" (Binaural beats library).
4. **Chat Interface:** Standard messaging UI, distinct agent avatars, quick-reply chips for PHQ-9 assessments (e.g., "Not at all", "Nearly every day").

### HSL Ergonomics & Theming
* **Dark Mode (Default for reduced eye strain):** 
  * Background: `hsl(220, 20%, 15%)`
  * Surface/Cards: `hsl(220, 20%, 20%)`
* **Accent Colors (Calming):**
  * Primary Action: `hsl(210, 100%, 65%)` (Soft Blue)
  * Therapeutic/Success: `hsl(150, 60%, 50%)` (Soft Green)

---

## 5. Infrastructure & Deployment Specs

### Docker Compose Architecture
Use `docker-compose.yml` to orchestrate the backend services:

```yaml
version: '3.8'
services:
  api_gateway:
    image: nginx:latest
    ports: ["80:80", "443:443"]
    volumes: ["./nginx.conf:/etc/nginx/nginx.conf"]
    
  fastapi_core:
    build: ./backend
    environment:
      - DATABASE_URL=postgresql://user:pass@postgres:5432/Yuvamanasx
      - MONGO_URI=mongodb://mongo:27017/health_logs
      - PRESIDIO_URL=http://presidio:3000
    depends_on:
      - postgres
      - mongo
      
  vllm_server:
    image: vllm/vllm-openai:latest
    command: --model meta-llama/Meta-Llama-3-8B-Instruct --gpu-memory-utilization 0.90
    deploy:
      resources:
        reservations:
          devices:
            - driver: nvidia
              count: 1
              capabilities: [gpu]

  postgres:
    image: postgres:15-alpine
    
  mongo:
    image: mongo:6-jammy
    
  presidio:
    image: mcr.microsoft.com/presidio-analyzer:latest
```

### Deployment Flow
1. **Provision Infrastructure:** Spin up a GPU-enabled instance (e.g., AWS g5.xlarge or institutional equivalent) for `vllm`.
2. **Reverse Proxy:** Configure Nginx to terminate SSL/TLS 1.3 and route WebSocket traffic securely to the FastAPI Core.
3. **Data Privacy Isolation:** Ensure the PostgreSQL database is completely isolated in a private subnet and only accessible by the `fastapi_core`, while `mongo` handles the anonymized logs.
