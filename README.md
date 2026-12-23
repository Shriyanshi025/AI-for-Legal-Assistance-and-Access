# AI for Legal Assistance & Access

[![Ask DeepWiki](https://img.shields.io/badge/Ask-DeepWiki-3776AB?style=for-the-badge&logo=bookstack&logoColor=white)](https://deepwiki.com/Shriyanshi025/AI-for-Legal-Assistance-and-Access)

> A privacy-focused, grounded Retrieval-Augmented Generation (RAG) platform for analyzing legal PDFs and answering questions with traceable page and chunk citations.

## Project at a Glance

| | |
| :--- | :--- |
| **Purpose** | Analyze legal documents and retrieve evidence-backed answers |
| **Backend** | Java 21, Spring Boot 3.4.1, PostgreSQL + `pgvector` |
| **Frontend** | React 18, TypeScript, Vite |
| **AI** | Google Gemini embeddings and grounded answer generation |
| **Source traceability** | Page number, chunk index, and source excerpt |

## Navigate

- [Why This Project](#why-this-project)
- [What It Can Do](#what-it-can-do)
- [How It Works](#how-it-works)
- [Architecture](#architecture)
- [Technology Stack](#technology-stack)
- [API Overview](#api-overview)
- [Run Locally](#run-locally)
- [Project Structure](#project-structure)
- [Limits and Future Work](#limits-and-future-work)
- [Disclaimer](#disclaimer)

## Why This Project

Legal contracts and regulatory documents are often long and difficult to navigate. Finding a notice period, termination clause, or compliance requirement can take substantial time, while generic AI answers may be plausible but unsupported.

**AI for Legal Assistance & Access** is designed to keep answers grounded: the system searches the uploaded document, retrieves relevant chunks, and validates the generated answer against the source text before presenting it.

## What It Can Do

- Upload and track legal PDF documents.
- Preserve extracted text with page boundaries.
- Split documents into deterministic, overlapping chunks.
- Generate 768-dimensional Gemini embeddings.
- Search the current document with PostgreSQL `pgvector` cosine similarity.
- Decline weak or unrelated matches instead of generating unsupported answers.
- Display answers with page, chunk, and excerpt citations.
- Offer a responsive React interface with drag-and-drop upload and pipeline status tracking.

<details>
<summary><strong>Legal-specific safeguards</strong></summary>

1. **Assistance, not representation:** The application is intended to help users navigate their own documents.
2. **Strict grounding:** The model is instructed to answer only from retrieved document context.
3. **Verifiable provenance:** Citations expose the exact page number, chunk index, and source excerpt.
4. **Insufficient-context protection:** A relevance gate rejects weak matches and avoids calling the LLM.
5. **Server-side secrets:** Gemini credentials remain on the backend and are not exposed to the browser.

</details>

## How It Works

```mermaid
flowchart LR
    A[Upload legal PDF] --> B[Extract page text]
    B --> C[Create document chunks]
    C --> D[Generate Gemini embeddings]
    D --> E[(PostgreSQL + pgvector)]
    F[Ask a question] --> G[Embed question]
    G --> H[Cosine similarity search]
    H --> I{Meets 0.35 relevance gate?}
    I -- No --> J[Insufficient-context response]
    I -- Yes --> K[Build grounded context]
    K --> L[Gemini answer generation]
    L --> M[Validate citations]
    M --> N[Answer + source citations]
```

## Architecture

```text
Legal PDF
    |
    v
POST /api/documents                       Upload and store metadata
    |
    v
POST /api/documents/{id}/extract          Apache PDFBox page extraction
    |
    v
POST /api/documents/{id}/chunks           Page-aware deterministic chunking
    |
    v
POST /api/documents/{id}/embeddings       Gemini 768-d vector generation
    |
    v
PostgreSQL + pgvector                    Document-scoped vector storage
    |
    v
POST /api/documents/{id}/ask             Grounded question answering
    |
    v
Similarity retrieval -> relevance gate -> Gemini -> citation validation
```

## Technology Stack

### Backend

- Java 21
- Spring Boot 3.4.1
- Apache Maven
- PostgreSQL with `pgvector`
- Supabase Storage
- Apache PDFBox 3.0.3
- Google Gemini REST API
- RESTful JSON APIs

### Frontend

- React 18
- TypeScript
- Vite
- Native `fetch` API
- Custom responsive CSS design system

## API Overview

| Endpoint | Method | Request | Response | Purpose |
| :--- | :--- | :--- | :--- | :--- |
| `/api/documents` | `POST` | `multipart/form-data`: `file`, `userId` | `DocumentResponse` | Upload a PDF |
| `/api/documents` | `GET` | `userId` query parameter | `List<DocumentSummaryResponse>` | List documents |
| `/api/documents/{id}` | `GET` | - | `DocumentResponse` | Get document metadata |
| `/api/documents/{id}/extract` | `POST` | - | `DocumentResponse` | Extract text and pages |
| `/api/documents/{id}/pages` | `GET` | - | `List<DocumentPageResponse>` | Read extracted pages |
| `/api/documents/{id}/chunks` | `POST` | - | `List<DocumentChunkResponse>` | Create text chunks |
| `/api/documents/{id}/chunks` | `GET` | - | `List<DocumentChunkResponse>` | Read text chunks |
| `/api/documents/{id}/embeddings` | `POST` | - | `List<DocumentChunkResponse>` | Generate embeddings |
| `/api/documents/{id}/search` | `POST` | `{"query":"...","topK":5}` | `List<SimilaritySearchResultResponse>` | Search document content |
| `/api/documents/{id}/ask` | `POST` | `{"question":"..."}` | `LegalAnswerResponse` | Generate a grounded answer |

<details>
<summary><strong>Embedding and citation behavior</strong></summary>

- Chunk embeddings use `gemini-embedding-001` with `RETRIEVAL_DOCUMENT` task type.
- Query embeddings use `RETRIEVAL_QUERY` task type.
- Vectors are 768-dimensional and L2-normalized.
- PostgreSQL `pgvector` cosine similarity retrieves the top-K chunks.
- Candidates below the default `app.rag.min-similarity` value of `0.35` are filtered out.
- The answer service uses `gemini-3.5-flash` and requires exact `[SRC-N]` citation tags.
- `CitationValidator` cross-references citations with retrieved context before marking an answer grounded.

</details>

## Run Locally

### Prerequisites

- Java 21 JDK
- Node.js 18+ and npm
- PostgreSQL with the `pgvector` extension, or Supabase
- A Google Gemini API key

### 1. Configure and start the backend

<details open>
<summary><strong>Windows (PowerShell)</strong></summary>

```powershell
cd legal-assistance-backend

# Create an untracked .env file using the required template
Copy-Item .env.example .env

# Add your Gemini key to .env
notepad .env

.\mvnw.cmd spring-boot:run
```

</details>

<details>
<summary><strong>macOS / Linux</strong></summary>

```bash
cd legal-assistance-backend

cp .env.example .env

# Add GEMINI_API_KEY to .env
./mvnw spring-boot:run
```

</details>

The backend starts at `http://localhost:8080`.

### 2. Start the frontend

```bash
cd legal-assistance-frontend
npm install
npm run dev
```

The frontend starts at `http://localhost:5173`.

> Use the environment variables documented in `legal-assistance-backend/.env.example`; never commit real API keys.

## Project Structure

```text
AI-for-Legal-Assistance-and-Access/
├── README.md
├── .env.example
├── Dockerfile
├── .gitignore
├── legal-assistance-backend/
│   ├── pom.xml
│   ├── .env.example
│   └── src/
│       ├── main/java/       # Controllers, services, entities, and DTOs
│       └── main/resources/  # Configuration and environment templates
└── legal-assistance-frontend/
    ├── package.json
    ├── vite.config.ts
    └── src/                 # React views, components, API client, and styles
```

## Security and Privacy

- Gemini API keys are loaded only on the backend.
- The frontend makes no direct calls to Google Gemini APIs.
- `.env`, build output, and dependency directories are excluded by Git ignore rules.
- User questions are delimited from document context to reduce prompt-injection risk.
- Uploaded document content is stored and processed through the configured database and storage services.

## Limits and Future Work

<details>
<summary><strong>Current limitations</strong></summary>

- The temporary `userId` parameter is not yet replaced by full authenticated identity management.
- PDF extraction depends on text streams and does not provide OCR for image-only or heavily scanned PDFs.
- Search is scoped to one uploaded document at a time.

</details>

<details>
<summary><strong>Planned enhancements</strong></summary>

- OCR support for scanned documents.
- Spring Security JWT authentication.
- Multi-document and comparative corpus search.

</details>

## Disclaimer

> This application is an AI-powered informational tool for navigating and retrieving information from uploaded legal documents. It does not provide formal legal advice, legal representation, or binding legal interpretation. Consult a qualified legal professional for decisions about contracts and legal obligations.
