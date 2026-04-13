# Legal AI Assistant — Backend

> Node.js + Express API powering an AI-driven contract analysis engine. Built at the intersection of legal expertise and software engineering.

---

## What This Is

This is the backend service for the **Legal AI Assistant** — an application that allows users to upload legal contracts and receive instant AI-powered analysis. It extracts contract text, identifies key clauses, scores risk, and enables conversational Q&A grounded in the specific document uploaded.

This project was built by a licensed legal practitioner and software engineer. The domain knowledge behind the prompt design, risk logic, and clause categorisation comes from real legal training — not guesswork.

---

## Core Features

### 1. PDF Ingestion & Text Extraction
- Accepts PDF and DOC contract uploads via multipart form data
- Extracts raw text using `pdf-parse`
- Sanitises and chunks text for downstream AI processing
- Stores contract metadata and extracted text in Supabase

### 2. AI Contract Summarisation
- Sends extracted contract text to the OpenAI API
- Returns a plain-English summary in structured bullet points
- Designed for non-lawyers who need to understand what they are signing
- Prompt engineered by someone with actual legal training to surface what matters

### 3. Clause Extraction & Categorisation
- Identifies all major clauses within the uploaded contract
- Returns each clause with:
  - Clause name (e.g. Termination, Indemnity, Governing Law)
  - One-sentence plain-English summary
  - Risk flag: `HIGH`, `MEDIUM`, or `LOW`
- Covers standard clause types across employment contracts, NDAs, service agreements, and commercial contracts

### 4. Risk Scoring Engine
- Aggregates individual clause risk flags into an overall contract risk score
- Returns a structured risk object:
  ```json
  {
    "overall": "HIGH",
    "summary": "This contract contains 3 high-risk clauses that require attention before signing.",
    "flagged_clauses": ["Indemnity", "Limitation of Liability", "Automatic Renewal"]
  }
  ```
- Risk logic is informed by legal training, not generic heuristics

### 5. Conversational Document Q&A (RAG)
- Implements Retrieval-Augmented Generation using LangChain.js
- Users can ask natural language questions about the uploaded contract
- Examples of supported queries:
  - *"What are my termination rights?"*
  - *"Is there a penalty clause? What does it say?"*
  - *"What happens if I miss a payment?"*
  - *"Who owns the intellectual property created during this engagement?"*
- Answers are grounded exclusively in the uploaded document — no hallucination from general knowledge
- Full conversation history is stored per contract session in Supabase

### 6. Session & Storage Management
- Each uploaded contract creates a unique session ID
- Contract text, analysis results, and chat history are persisted in Supabase
- Sessions are retrievable — users can return to a previous analysis
- Storage layer is designed to be swapped (Supabase → PostgreSQL → Redis) without touching business logic

---

## Tech Stack

| Layer | Technology | Purpose |
|---|---|---|
| Runtime | Node.js | Server runtime |
| Framework | Express.js | HTTP routing and middleware |
| AI / LLM | OpenAI API (GPT-4o) | Summarisation, clause extraction, risk scoring |
| RAG Framework | LangChain.js | Conversational Q&A over documents |
| PDF Parsing | pdf-parse | Text extraction from uploaded contracts |
| Database | Supabase (PostgreSQL) | Contract storage, chat history, session management |
| File Uploads | Multer | Multipart form data handling |
| Environment | dotenv | Secrets and config management |
| Deployment | Render | Production hosting (free tier → paid as needed) |

---

## Architecture Overview

```
Client (React Frontend)
        │
        ▼
  Express Router
        │
   ┌────┴─────────────────────────┐
   │                              │
   ▼                              ▼
/upload                      /chat/:sessionId
   │                              │
pdf-parse                    LangChain RAG
   │                              │
OpenAI API                   OpenAI API
(summarise,                  (answer grounded
 extract clauses,             in contract text)
 risk score)                      │
   │                              ▼
   └──────────┬───────────────────┘
              │
           Supabase
    (contracts, analysis, chats)
```

---

## API Endpoints

### `POST /api/upload`
Upload a contract PDF and receive full analysis.

**Request:** `multipart/form-data` with field `contract` (PDF file)

**Response:**
```json
{
  "sessionId": "uuid",
  "summary": ["Bullet point 1", "Bullet point 2"],
  "clauses": [
    {
      "name": "Termination",
      "summary": "Either party may terminate with 30 days written notice.",
      "risk": "LOW"
    }
  ],
  "riskScore": {
    "overall": "MEDIUM",
    "summary": "Two clauses require review before signing.",
    "flagged_clauses": ["Indemnity", "Auto-Renewal"]
  }
}
```

### `POST /api/chat/:sessionId`
Ask a question about a previously uploaded contract.

**Request body:**
```json
{
  "message": "What are my termination rights?"
}
```

**Response:**
```json
{
  "answer": "Under Clause 12, either party may terminate the agreement by providing 30 days written notice. Immediate termination is permitted in cases of material breach that remains uncured after 14 days written notice.",
  "sessionId": "uuid"
}
```

### `GET /api/session/:sessionId`
Retrieve a previous contract session including analysis and chat history.

---

## Environment Variables

Create a `.env` file in the root of `/backend`. Never commit this file.

```env
OPENAI_API_KEY=your_openai_key_here
SUPABASE_URL=your_supabase_project_url
SUPABASE_ANON_KEY=your_supabase_anon_key
PORT=3001
NODE_ENV=development
```

---

## Local Setup

```bash
# Clone the repo
git clone https://github.com/YOUR_USERNAME/legal-ai-assistant.git
cd legal-ai-assistant/backend

# Install dependencies
npm install

# Add your environment variables
cp .env.example .env
# Then fill in your keys

# Start the development server
npm run dev
```

Server runs on `http://localhost:3001` by default.

---

## Database Schema (Supabase)

### `contracts`
| Column | Type | Description |
|---|---|---|
| id | uuid | Primary key, auto-generated |
| filename | text | Original uploaded filename |
| raw_text | text | Extracted contract text |
| summary | jsonb | AI-generated summary bullets |
| clauses | jsonb | Extracted clause array with risk flags |
| risk_score | jsonb | Overall risk object |
| created_at | timestamp | Upload timestamp |

### `chats`
| Column | Type | Description |
|---|---|---|
| id | uuid | Primary key |
| contract_id | uuid | Foreign key → contracts.id |
| messages | jsonb | Full conversation history array |
| updated_at | timestamp | Last message timestamp |

---

## Deployment

This backend is deployed on **Render** (free tier).

- Set all environment variables in Render's dashboard under Environment
- Render auto-deploys from the `main` branch on every push
- Production URL: `https://your-render-url.onrender.com`

---

## Why This Project Exists

Most contract analysis tools are built by engineers who have never read a contract in a professional context. This one is different.

The person who built this backend holds a First Class law degree, is a licensed legal practitioner in Nigeria, and has built production software for an AI consulting platform and an insurance company ERP. The prompt engineering, clause taxonomy, and risk logic in this codebase reflects actual legal training — which is why the outputs are structured the way they are.

This project sits at the intersection of LegalTech and AI engineering. It is a portfolio piece and a working product.

---

## Roadmap

- [ ] Support for DOCX file uploads (Week 3)
- [ ] Multi-contract comparison (compare two versions of the same agreement)
- [ ] Jurisdiction-aware risk scoring (Nigerian law vs English law vs US law)
- [ ] Export analysis as a formatted PDF report
- [ ] Authentication and user accounts
- [ ] Rate limiting and API key management for production

---

## License

MIT