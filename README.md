# Ask OLake

> **Your source-backed technical guide to OLake.**

Ask OLake is a fast, citation-first AI assistant built to answer technical questions about **OLake** using official documentation and approved open-source repositories. The service attempts to answer from indexed official documents and attaches clickable references when available. Each reference should be checked against the cited claim. Model responses must provide valid inline citation markers for every sentence or line; the server abstains if the JSON, markers or source list is inconsistent. This checks structural citation coverage, not whether the source semantically proves the claim. Without a model, the response shows labeled retrieved excerpts rather than an inferred answer.

---

## Start here

Ask OLake is a developer-facing documentation assistant built around a committed snapshot of OLake's official docs and code repositories. It helps you find documented connector, replication, deployment and Iceberg configurations.

- Ask a specific OLake question in the main chat or embedded widget.
- Inspect the returned numbered citations and follow their links to the referenced documentation.
- If the available evidence or backend is unavailable, do not rely on a guessed command or configuration. The corpus is a snapshot, not a guarantee of current upstream behavior.

```bash
npm install
npm test
npm run build
npm start
```

The web interface is served at `http://localhost:3000`. An optional server-side OpenRouter key enables model responses; without a key the backend can synthesize answers from local retrieved documentation when available. Never place a provider key in frontend code. Model-backed use may incur costs under your provider plan.

[Retrieval](server/retrieval.js) · [citation validation](server/citations.js) · [API](server/app.js) · [tests](tests/) · [corpus manifest](knowledge/manifest.json).

## Key Capabilities

- **Installation & Setup**: Docker Compose quickstarts, configuration profiles, environment variables, and ports.
- **Connectors & CDC**: PostgreSQL (including `pgoutput` vs. deprecated `wal2json`), MySQL, MongoDB (change streams), Oracle, DB2, MSSQL, Apache Kafka, and Amazon S3.
- **Sync Modes**: Full Refresh, Full Refresh + CDC, CDC Only, and Incremental Sync per connector.
- **Destinations & Catalogs**: Apache Iceberg and Parquet writers with REST, AWS Glue, Hive, and JDBC catalog integrations.
- **OLake Fusion & Compaction**: Automated Iceberg table maintenance, file layout self-optimization, and compaction types (**Lite**, **Medium**, and **Full**) with strict precedence (`Full > Medium > Lite`).
- **Deployments**: Official Helm charts for Kubernetes, worker configurations, Temporal orchestration, and Docker Compose environments.
- **Troubleshooting & Abstention**: Clear explanations of known error scenarios, and explicit abstention when features or configurations cannot be verified in official documentation.

---

## Architecture & System Pipeline

```mermaid
flowchart TD
    subgraph Client["Client & Integration Layer"]
        UI["🖥️ React + Vite Web App<br/><code>/</code>"]
        DEMO["📱 Chat Widget Demo<br/><code>/demo</code>"]
        EMBED["📦 Embeddable Iframe<br/><code>/embed</code>"]
    end

    subgraph Edge["Vercel Edge & Serverless Gateway"]
        ROUTER["vercel.json Routing & Rewrites"]
        API_FN["Serverless Function<br/><code>api/index.js</code>"]
    end

    subgraph Server["Express Backend (server/app.js)"]
        SEC["CORS & Security Headers<br/><code>frame-ancestors *;</code>"]
        VAL["Input Validator & Sanitizer<br/>Length ≤ 1500 chars · Injection Filter"]
        VERS["Metadata Endpoints<br/><code>GET /version</code> · <code>GET /models</code> · <code>GET /health</code>"]
    end

    subgraph Engine["BM25 Retrieval Engine (server/retrieval.js)"]
        BM25["Lexical BM25 Search<br/>Warm Singleton Index"]
        CORPUS[("📚 Official Knowledge Corpus<br/>2,454 Chunks · 5 Repositories")]
        ABSTAIN{"Sufficient<br/>Evidence?"}
        REFUSAL["Honest Abstention / Refusal<br/><code>sources: []</code>"]
    end

    subgraph LLM["OpenRouter Generation Pipeline (server/provider.js)"]
        PROMPT["Grounded Prompt Builder<br/>System + Evidence Chunks"]
        M1["1. z-ai/glm-4.7-flash (Primary)"]
        M2["2. google/gemini-2.5-flash-lite (Fallback 1)"]
        M3["3. deepseek/deepseek-v4.1-flash (Fallback 2)"]
    end

    subgraph Output["Citation Verification (server/citations.js)"]
        CITE["Citation Validator & Renumbering<br/><code>[S1]</code> ➔ <code>[1]</code> · Reject Hallucinations"]
        JSON["Strict JSON Contract<br/><code>{ answer: string, sources: string[] }</code>"]
    end

    UI --> ROUTER
    DEMO --> ROUTER
    EMBED --> ROUTER
    ROUTER --> API_FN
    API_FN --> SEC
    SEC --> VAL
    VAL --> BM25
    CORPUS -.-> BM25
    BM25 --> ABSTAIN
    ABSTAIN -- "No (Unsupported / Out-of-Domain)" --> REFUSAL
    ABSTAIN -- "Yes (Grounded Evidence)" --> PROMPT
    PROMPT --> M1
    M1 -- "Failover" --> M2
    M2 -- "Failover" --> M3
    M1 & M2 & M3 --> CITE
    CITE --> JSON
    REFUSAL --> JSON
    JSON --> UI
    JSON --> DEMO
    JSON --> EMBED

    classDef client fill:#3b82f615,stroke:#3b82f6,stroke-width:2px;
    classDef edge fill:#8b5cf615,stroke:#8b5cf6,stroke-width:2px;
    classDef server fill:#10b98115,stroke:#10b981,stroke-width:2px;
    classDef engine fill:#f59e0b15,stroke:#f59e0b,stroke-width:2px;
    classDef llm fill:#ec489915,stroke:#ec4899,stroke-width:2px;
    classDef output fill:#06b6d415,stroke:#06b6d4,stroke-width:2px;

    class UI,DEMO,EMBED client;
    class ROUTER,API_FN edge;
    class SEC,VAL,VERS server;
    class BM25,CORPUS,ABSTAIN,REFUSAL engine;
    class PROMPT,M1,M2,M3 llm;
    class CITE,JSON output;
```

*Visual architecture mapped with [Archify](https://github.com/tt-a1i/archify).*

### Anti-Hallucination & Grounding Policy

1. **Evidence-Bound Answers**: The assistant treats retrieved official OLake files as the sole source of truth. It does not use LLM training memory to invent configuration flags, environment variables, or CLI commands.
2. **Explicit Abstention**: When evidence is missing or insufficient, Ask OLake abstains with a helpful message:
   > *"I couldn't verify that from the currently indexed OLake sources. I don't want to guess at a configuration or command. Try asking about the specific connector, deployment method, error message, or feature."*
3. **Structured Citation Enforcement**: The backend controls the returned `sources` list. The language model only references assigned IDs (`[S1]`, `[S2]`). The validator filters recognized source IDs against retrieved chunks and maps them to URLs. Citation presence alone does not establish semantic correctness.

---

## API Contract

### `POST /ask`

Submits a technical question to the assistant.

#### Request

```http
POST /ask HTTP/1.1
Content-Type: application/json

{
  "question": "Which sync modes are documented for PostgreSQL in OLake?"
}
```

#### Successful Response (`200 OK`)

```json
{
  "answer": "OLake supports Full Refresh, Full Refresh + CDC, CDC Only, and Full Refresh + Incremental for PostgreSQL [1]. The native pgoutput plugin is recommended as wal2json has been deprecated [2].",
  "sources": [
    "https://olake.io/docs/connectors/postgres",
    "https://olake.io/docs/connectors/postgres/wal2json_plugin"
  ]
}
```

#### Abstention Response (`200 OK`)

```json
{
  "answer": "I couldn't verify that from the currently indexed OLake sources. I don't want to guess at a configuration or command. Try asking about the specific connector, deployment method, error message, or feature.",
  "sources": []
}
```

#### Error Response (`400 Bad Request`)

```json
{
  "error": "Field \"question\" must be a string."
}
```

---

### `GET /version`

Returns runtime deployment and Git commit metadata directly from Vercel system environment variables (`VERCEL_GIT_COMMIT_SHA` and `VERCEL_DEPLOYMENT_ID`).

#### Response (`200 OK`)

```json
{
  "commit": "d06007140994ecbd239a52a9c0acf81fab4ed530",
  "deployment": "dpl_8Hq9Kj3MnP"
}
```

*Note: In local development, if environment variables are not set, it returns empty strings `""` rather than inventing metadata.*

---

### `GET /models`

Queries OpenRouter's user models endpoint (`https://openrouter.ai/api/v1/models/user`) at request time using the server-side API key and returns available model IDs without exposing credentials.

#### Response (`200 OK`)

```json
{
  "models": [
    "deepseek/deepseek-v4.1-flash",
    "z-ai/glm-4.7-flash",
    "google/gemini-2.5-flash-lite"
  ]
}
```

---

### `GET /health`

Provides service status, model configuration status, and indexed corpus counts without exposing secrets.

#### Response (`200 OK`)

```json
{
  "status": "ok",
  "modelConfigured": true,
  "corpusChunks": 2454,
  "repositories": [
    "datazip-inc/olake-docs",
    "datazip-inc/olake",
    "datazip-inc/olake-ui",
    "datazip-inc/olake-helm",
    "datazip-inc/olake-fusion"
  ],
  "timestamp": "2026-10-18T05:45:29.155Z"
}
```

---

## Embeddable Chat & Demo Routes

Ask OLake provides dedicated routes for widget embedding and evaluation demonstrations:

- **`/demo`**: Public, fully functional chat-widget demonstration route suitable for hackathon submission reviews.
- **`/embed`**: Dedicated route configured with permissive Content Security Policy (`frame-ancestors *;`) and no restrictive `X-Frame-Options`, allowing seamless iframe embedding into third-party portals:

```html
<iframe
  src="https://YOUR-VERCEL-DOMAIN/embed"
  title="Ask OLake Assistant"
  width="100%"
  height="640"
  style="border:0;border-radius:12px"
  loading="lazy">
</iframe>
```

---

## Indexed Knowledge Corpus

The local knowledge corpus is committed in `knowledge/corpus.json` (3.58 MB) and tracked in `knowledge/manifest.json`. It was generated by `scripts/ingest-docs.mjs` from the following official repositories:

| Repository | Commit SHA | Documents | Chunks | Description |
|---|---|---|---|---|
| **datazip-inc/olake-docs** | `d0600714` | 226 | 1,560 | Official documentation source and guides (`olake.io/docs`) |
| **datazip-inc/olake** | `d20c68ed` | 31 | 203 | Core Go replication engine, connectors, CLI, and drivers |
| **datazip-inc/olake-ui** | `56826cf1` | 14 | 145 | Web UI, API contracts, Docker Compose setups |
| **datazip-inc/olake-helm** | `c63f10c4` | 9 | 147 | Official Kubernetes Helm chart (`values.yaml`, architecture) |
| **datazip-inc/olake-fusion** | `15ca160b` | 39 | 399 | Table management, compaction modes, and Iceberg maintenance |
| **Total** | — | **319** | **2,454** | Committed local knowledge corpus |

---

## Local Development & Setup

### Prerequisites

- **Node.js** v18+ (tested on Node v24.14.1)
- **npm** v9+ (tested on npm 11.11.0)
- **Git**

### 1. Installation

```bash
npm install
```

### 2. Environment Configuration

Copy the example environment file:

```bash
cp .env.example .env
```

Edit `.env` and configure your OpenRouter key:

```env
OPENROUTER_API_KEY=sk-or-v1-your-actual-key-here
PORT=3000
NODE_ENV=development
```

> **Security Note:** `.env` is listed in `.gitignore` and is never committed.

### 3. Running the Automated Tests

The automated test suite runs via Node's native test runner without consuming OpenRouter API credits:

```bash
npm test
```

The repository includes automated tests covering:
- **Organizer Benchmark Suite (20 Cases)**: Verifies all 8 sources, Iceberg/Parquet, 4 sync modes, cursor/deletes, bounded CDC, PG/MySQL/Mongo CDC prerequisites, metadata columns, upsert/append, Iceberg catalogs, UI install/creds, CLI flags, custom cron, and strict abstention/refusal on Cassandra, Delta Lake, 99.999% SLA, prompt injection, and secret disclosure.
- **API Endpoints (`/health`, `/version`, `/models`, `/ask`, `/embed`, `/demo`)**: Status codes, contracts, CORS preflight, timeouts, and error handling.
- **Provider & Model Rules**: Enforces strict prioritization of the 3 approved models (`z-ai/glm-4.7-flash`, `google/gemini-2.5-flash-lite`, `deepseek/deepseek-v4.1-flash`) with automatic fallback.
- **Retrieval Engine**: BM25 scoring, inverted index caching, and technical tokenization.
- **Citation Validator**: Citation mapping, deduplication, and hallucinated source stripping.

### 4. Typecheck & Production Build

```bash
npx tsc --noEmit
npm run build
```

### 5. Running Locally

```bash
npm start
```

Visit:
- Main Chat: [http://localhost:3000/](http://localhost:3000/)
- Demo Route: [http://localhost:3000/demo](http://localhost:3000/demo)
- Embeddable Widget: [http://localhost:3000/embed](http://localhost:3000/embed)
- Version: [http://localhost:3000/version](http://localhost:3000/version)
- Models: [http://localhost:3000/models](http://localhost:3000/models)
- Health: [http://localhost:3000/health](http://localhost:3000/health)

---

## Deployment Guide (GitHub Integration with Vercel)

The original contest deployment workflow uses GitHub integration with Vercel:

1. **Commit & Push to GitHub**:
   ```bash
   git add .
   git commit -m "feat: complete Ask OLake Vercel deployment readiness"
   git branch -M main
   git remote add origin https://github.com/Afnan-0206/ask-olake.git
   git push -u origin main
   ```

2. **Import into Vercel**:
   - Go to [Vercel Dashboard](https://vercel.com/new).
   - Select **Import Git Repository** and select `Afnan-0206/ask-olake`.
   - Vercel automatically detects the Vite framework and settings from `vercel.json`.

3. **Configure Environment Variables**:
   - In **Project Settings** > **Environment Variables**, add:
     - `OPENROUTER_API_KEY`: *(your server-side OpenRouter API key)*
   - In **Project Settings** > **General** > **System Environment Variables**, ensure **Automatically expose System Environment Variables** is enabled (provides `VERCEL_GIT_COMMIT_SHA` and `VERCEL_DEPLOYMENT_ID`).

4. **Deploy & Verify**:
   - Click **Deploy**.
   - Wait for the build to reach the **Ready** state.
   - Verify all endpoints:
     - `curl -s https://<your-vercel-domain>/version`
     - `curl -s https://<your-vercel-domain>/models`
     - `curl -s https://<your-vercel-domain>/health`
     - `curl -X POST https://<your-vercel-domain>/ask -H "Content-Type: application/json" -d '{"question":"What is OLake?"}'`
     - Open `https://<your-vercel-domain>/demo` in an incognito window.

---

## Known Limitations

- **Corpus Freshness**: Knowledge is indexed from the 5 official repositories as of October 2026 (commit SHAs documented above). New commits to upstream repositories can be refreshed anytime using `npm run ingest`.
- **Model Token Bounds**: Max output tokens are bounded to 500 tokens to ensure low latency and concise, high-density documentation answers.
- **Abstention Discipline**: If a connector or feature has no supporting documentation in the official sources, the system explicitly abstains rather than generating speculative configuration values.
