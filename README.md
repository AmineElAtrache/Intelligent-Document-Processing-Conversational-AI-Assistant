<p align="center">
  <img src="docs/assets/folio-banner.svg" alt="Folio: from documents to answers you can trace. Ingest, structure, retrieve, answer." width="1200" />
</p>

# Folio

### Intelligent Document Processing & Conversational AI

Turn PDFs, scans, images, and office documents into a searchable collection. Extract useful fields, ask questions in natural language, and inspect the document, page, and text chunk behind each retrieved source.

[![Python 3.12](https://img.shields.io/badge/Python-3.12-3776AB?logo=python&logoColor=white)](api/Dockerfile)
[![FastAPI](https://img.shields.io/badge/API-FastAPI-009688?logo=fastapi&logoColor=white)](api/app/main.py)
[![Svelte](https://img.shields.io/badge/UI-Svelte%205-FF3E00?logo=svelte&logoColor=white)](ui/package.json)
[![MIT License](https://img.shields.io/badge/License-MIT-64748B)](LICENSE)
[![Unit tests](https://github.com/AmineElAtrache/Intelligent-Document-Processing-Conversational-AI-Assistant/actions/workflows/unit-tests.yml/badge.svg?branch=main)](https://github.com/AmineElAtrache/Intelligent-Document-Processing-Conversational-AI-Assistant/actions/workflows/unit-tests.yml)

**[Workflow](#how-it-works)** · **[Quick start](#quick-start)** · **[Try a real example](#try-a-real-example)** · **[Architecture](#architecture)** · **[Documentation](#documentation)**

## Why Folio

An invoice total inside a PDF, a date on a scanned receipt, a name in a letter: the information exists, but finding and checking it still takes work. Folio brings ingestion, field extraction, retrieval, and conversation into one document workspace.

The interface has three connected panels: **Documents**, **Extracted fields**, and **Chat**. Select a file to inspect its fields, ask a question across the indexed collection, and open a citation to select its source document.

| Capability | What you can do |
| --- | --- |
| **Read mixed formats** | Upload PDF, PNG, JPEG, TIFF, BMP, WEBP, DOCX, and TXT files. Text PDFs are read directly; images and PDF pages with little text pass through PaddleOCR. |
| **Structure the contents** | Identify invoice, receipt, contract, letter, or résumé types using keyword rules; extract dates, amounts, and labeled names. Unmatched types remain `unknown`. |
| **Search a persistent collection** | Split extracted pages into overlapping chunks and index local hash vectors in FAISS. Uploads, extracted pages, and the index survive application restarts. |
| **Inspect the sources** | Receive retrieved references with a filename, page, chunk, distance, and excerpt alongside the answer. |
| **Choose how to answer** | Use the local extractive reader, an existing Ollama server, or OpenAI. Follow-up questions reuse a short session history. |
| **Start on CPU** | Run the default demo without a GPU, an LLM server, or an API key. Docker downloads dependencies and OCR models during the first build. |

> **Current scope:** a document-processing prototype with working OCR and retrieval paths. The default reader is extractive, embeddings use feature hashing, and field extraction uses rules. Neural retrieval and regulatory-rule extraction are proposed extensions below.

## How it works

Folio separates **preparing the evidence** from **answering a question**.

```mermaid
flowchart TD
    A["Upload a document"] --> B{"Read path"}
    B -->|"Text PDF, DOCX, TXT"| C["Direct text extraction"]
    B -->|"Image or scanned PDF page"| D["PaddleOCR on CPU"]
    C --> E["Page text and provenance"]
    D --> E
    E --> F["Keyword classification and field extraction"]
    E --> G["Page-aware chunks: 700 chars, 80 overlap"]
    F --> H["Catalog and extracted fields"]
    G --> I["384-dimensional local hash vectors"]
    I --> J[("Persisted FAISS index")]
    K["Question and recent session history"] --> M["Retrieve top 4 matching chunks"]
    J --> M
    M --> N{"Answer provider"}
    N --> O["Local extractive reader"]
    N --> P["Ollama or OpenAI"]
    O --> Q["Answer and retrieved-source citations"]
    P --> Q
    classDef accent fill:#d9f8ee,stroke:#15866e,color:#113b32
    classDef storage fill:#e7efff,stroke:#4876d4,color:#183160
    class E,Q accent
    class H,J storage
```

### The engineering choices behind the workflow

- **OCR only where needed.** Each PDF page is checked for extractable text. Pages with fewer than 25 characters are rasterized with Poppler and read by PaddleOCR; other pages keep their original text.
- **Provenance stays attached.** Chunks carry `doc_id`, filename, page number, chunk number, and whether OCR was used. TXT and DOCX inputs are represented as one logical page.
- **A reproducible retrieval baseline.** `LocalHashEmbeddings` maps words and adjacent word pairs to normalized 384-dimensional vectors. Documents and questions use the same function; no embedding-model download is needed.
- **Provider-independent retrieval.** The same FAISS results supply the extractive, Ollama, and OpenAI paths. Generative providers receive a prompt to answer from the retrieved excerpts.
- **Inspectability over hidden context.** The API returns retrieved excerpts separately from the answer. These are retrieval references, not a guarantee that every generated claim is supported.

See the implementation in [`extract.py`](api/app/extract.py), [`library.py`](api/app/library.py), [`embeddings.py`](api/app/embeddings.py), and [`rag.py`](api/app/rag.py).

## Quick start

**Prerequisite:** Docker with Compose v2 running. On Windows, use Docker Desktop with Linux containers.

```bash
git clone https://github.com/AmineElAtrache/Intelligent-Document-Processing-Conversational-AI-Assistant.git
cd Intelligent-Document-Processing-Conversational-AI-Assistant
docker compose up --build
```

The first build needs internet access to install packages and fetch English OCR models. After the images are built, the default `mock` provider reads and retrieves locally. No OpenAI key or Ollama installation is required for that path.

| Open | Address |
| --- | --- |
| **Document workspace** | [http://127.0.0.1:8080](http://127.0.0.1:8080) |
| **Interactive API reference** | [http://127.0.0.1:8000/docs](http://127.0.0.1:8000/docs) |
| **Health and index counts** | [http://127.0.0.1:8000/api/health](http://127.0.0.1:8000/api/health) |

When the catalog is empty, startup indexes two text fixtures: `northwind-invoice.txt` and `reading-room-letter.txt`. The named `idp-data` volume retains the document collection between runs.

## Try a real example

Start with the included [Northwind Studio invoice](api/samples/northwind-invoice.txt). Its source text contains:

| Field | Sample value |
| --- | --- |
| Invoice number | `INV-2026-1142` |
| Bill to | Amal Benyoussef |
| Total due | **4,280.50 MAD** |
| Due date | **11 April 2026** |

1. Open the workspace and select the Northwind invoice in **Documents**.
2. Inspect its detected type, extracted fields, text preview, and OCR indicator.
3. Ask **“What is the total due on the Northwind Studio invoice?”** using the default reader.
4. Inspect the returned citations for the source filename, page, chunk, and excerpt.
5. Follow up with **“When is it due?”** in the same chat session.

The [offline retrieval tests](api/tests/test_offline.py) check that the total answer contains `4,280.50`, cites the invoice on page 1, and that the follow-up finds `11 April 2026`.

To exercise OCR, upload [`cafe-atlas-receipt.png`](api/samples/cafe-atlas-receipt.png). PDF and DOCX versions of the invoice are also included in [`api/samples/`](api/samples/).

<details>
<summary><strong>Use the HTTP API directly</strong></summary>

Run these commands from the repository root in Bash. In PowerShell, use `curl.exe` on one line or the interactive API reference.

```bash
# Inspect the collection and service status.
curl http://127.0.0.1:8000/api/health
curl http://127.0.0.1:8000/api/documents

# Upload a sample image for OCR.
curl -X POST http://127.0.0.1:8000/api/documents \
  -F "file=@api/samples/cafe-atlas-receipt.png"

# Ask a question with the local extractive reader.
curl -X POST http://127.0.0.1:8000/api/chat \
  -H "Content-Type: application/json" \
  -d '{"message":"What is the total due on the Northwind Studio invoice?","provider":"mock","session_id":"folio-demo"}'
```

The chat response contains `answer`, `provider`, `retrieval_query`, and `citations`. Each citation carries `document`, `doc_id`, `page`, `chunk`, `distance`, and `excerpt`.

</details>

## Architecture

```mermaid
flowchart TD
    User["Browser"] --> UI["Svelte 5 workspace"]
    UI -->|"/api"| Proxy["nginx"]
    Proxy -->|"127.0.0.1:8000"| API["FastAPI"]
    API --> Ingest["Extraction, OCR, fields, chunking"]
    API --> RAG["Retrieval and answer providers"]
    Ingest --> Data[("idp-data: files, pages, catalog, FAISS")]
    Data --> RAG
    RAG --> Local["Local extractive reader"]
    RAG -.-> Ollama["Optional Ollama server"]
    RAG -.-> OpenAI["Optional OpenAI API"]
```

Compose runs two services: the Python API and the Svelte/nginx UI. The UI shares the API container's network namespace, so nginx proxies API traffic over loopback. The browser never receives a provider API key.

| Layer | Technology | Responsibility |
| --- | --- | --- |
| Application API | Python, FastAPI, Pydantic | Upload validation, document catalog, provider status, chat |
| Document readers | pypdf, python-docx, Pillow, pdf2image/Poppler | Native text extraction and scan rasterization |
| OCR | PaddleOCR 2.9.1, PaddlePaddle 2.6.2 | CPU text recognition using bundled English models |
| Retrieval | LangChain splitter, local hash embeddings, FAISS | Chunking, vector indexing, similarity search |
| Answer generation | Extractive reader, ChatOllama, ChatOpenAI | Local quotations or optional LLM-composed answers |
| Interface | Svelte 5, Vite, nginx | Document browsing, field inspection, chat and citation navigation |
| Persistence | Named Docker volume, JSON, FAISS files | Uploaded files, extracted pages, catalog and vector index |

### Repository map

```text
api/
  app/
    main.py          HTTP endpoints and request validation
    extract.py       PDF, image, DOCX, and text readers
    ocr.py           Lazy CPU PaddleOCR engine
    classify.py      Document-type rules and field extraction
    embeddings.py    Local signed feature hashing
    library.py       Catalog, chunks, FAISS, persistence
    rag.py           Retrieval, providers, citations, session history
  samples/           Text, PDF, DOCX, and image fixtures
  tests/             Utility, retrieval, validation, and HTTP checks
ui/src/              Svelte workspace and API client
docs/                Architecture, operations, privacy, and development guides
scripts/             Sample builders and smoke checks
.github/workflows/   Unit tests, frontend/syntax checks, Compose validation
docker-compose.yml   CPU API and UI services
```

## Answer providers

| Mode | Requirements | Behavior |
| --- | --- | --- |
| **`mock` · default** | No key or LLM server | Returns locally selected sentences from retrieved chunks. This is an extractive baseline, not a generative model. |
| **`ollama` · optional** | A reachable Ollama server with the configured model installed | Composes an answer from retrieved excerpts using LangChain ChatOllama. Ollama is not bundled or started by Compose. |
| **`openai` · optional** | `OPENAI_API_KEY` in the API environment | Composes an answer from retrieved excerpts using LangChain ChatOpenAI. Retrieved context is sent to OpenAI. |

To configure an optional provider, copy [`.env.example`](.env.example) to `.env`, edit the provider settings locally, and recreate the services:

```bash
docker compose up --build --force-recreate
```

Choose the provider in the UI or pass `provider` explicitly to `/api/chat`. API requests must not contain API keys; unknown request fields are rejected.

<details>
<summary><strong>Environment reference</strong></summary>

| Variable | Default in Compose | Purpose |
| --- | --- | --- |
| `LLM_PROVIDER` | `mock` | Initial UI provider selection; clients may choose a provider per request |
| `OPENAI_API_KEY` | Empty | Server-side key, required only for OpenAI |
| `OPENAI_MODEL` | `gpt-4o-mini` | OpenAI chat model |
| `OLLAMA_BASE_URL` | `http://host.docker.internal:11434` | Address of an existing Ollama server |
| `OLLAMA_MODEL` | `llama3.2` | Model available on that Ollama server |
| `DATA_DIR` | `/data` | Uploads, extracted pages, catalog, and FAISS files |

For a native API run, `DATA_DIR` defaults to `api/data` and the Ollama address defaults to `http://127.0.0.1:11434`.

</details>

## Development and verification

Docker is the most complete setup because it includes OCR's native dependencies. For a native setup, use Python 3.12 and Node.js 22; follow the [Windows guide](docs/development-windows.md) where applicable.

<details>
<summary><strong>Run the API and UI without Compose</strong></summary>

API, in a Bash terminal:

```bash
cd api
python3.12 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python -m uvicorn app.main:app --port 8000
```

Frontend, in a second terminal:

```bash
cd ui
npm ci
npm run dev
```

Open [http://127.0.0.1:5173](http://127.0.0.1:5173). Vite proxies `/api` to the local API. Native OCR additionally needs Poppler and the appropriate Paddle runtime libraries. A native process does not automatically load the root `.env`; export provider settings in its environment.

</details>

| Check | Command | What it covers |
| --- | --- | --- |
| Dependency-free utility tests | In `api/`: `python -m unittest tests.test_config tests.test_textutil tests.test_classify tests.test_smoke_check` | Configuration, tokenization, field rules, smoke-check helpers |
| Offline retrieval tests | In `api/`, with API dependencies: `python -m unittest tests.test_offline` | Seeded documents, field extraction, cited retrieval, follow-ups, missing-key rejection |
| HTTP tests | In `api/`, with API dependencies and `httpx`: `python -m unittest tests.test_http` | API validation, retrieval and binary uploads |
| Frontend build | In `ui/`: `npm ci` then `npm run build` | Dependency installation and production compilation |
| Compose validation | From the root: `docker compose config --quiet` | Service configuration |
| Running-stack smoke check | From the root: `python scripts/smoke_check.py http://127.0.0.1:8080` | Health, UI, providers, seeded answers and citations |

**Full clean-stack smoke test:** with Docker running, execute `./scripts/test-offline.sh` in Bash, Git Bash, or WSL. It forces the local reader, rebuilds the images, and runs the smoke check.

> This script **deletes the `idp-data` volume**, including uploaded documents. Use it only with disposable demo data. Use `docker compose up --build` to keep an existing collection.

CI definitions: [utility tests](.github/workflows/unit-tests.yml), [frontend and syntax checks](.github/workflows/quality.yml), and [Compose configuration](.github/workflows/compose.yml). These checks have different scopes; a utility-test pass does not validate the complete OCR/LLM stack.

## Current boundaries

| Area | Current behavior |
| --- | --- |
| Retrieval | Feature hashing emphasizes shared words and phrases. Neural semantic embeddings and reranking are not implemented. |
| Extraction | Types, names, dates, and amounts use keywords and patterns. LayoutLM and transformer document classification are not installed. |
| Language | The image bundles English OCR models. French, Arabic, and low-quality scans need separate evaluation and model configuration. |
| Citations | References identify retrieved chunks. Claim-by-claim support checking and regulatory-rule validation are not implemented. |
| Upload limits | 20 MiB per file; up to 30 PDF pages or image frames. |
| Session memory | Recent conversation turns live in the API process and disappear on restart. |
| Access and privacy | There is no built-in user authentication or per-user document isolation. Use a trusted local environment; provider choice determines where retrieved text is sent. |

Details: [limitations](docs/limitations.md), [document privacy](docs/privacy.md), and [data management](docs/data-management.md).

## Roadmap: regulatory document intelligence

Folio provides a starting pipeline for document ingestion, OCR, retrieval, and source inspection. Extending it to Moroccan alternative-fund documentation (**OPCI, OPCC, FPCT**) would require additional domain work. The items below are **planned extensions**, not current features or validated results.

- [ ] Configure and evaluate French/Arabic OCR on representative regulatory scans.
- [ ] Add multilingual neural embeddings, reranking, and article-aware chunking.
- [ ] Define structured rule records: fund type, legal reference, obligation, condition, threshold, deadline, and source page.
- [ ] Track document versions, amendments, and effective dates.
- [ ] Evaluate OCR quality, field extraction, retrieval relevance, and citation support on a labeled corpus.
- [ ] Add access controls and a human review workflow for extracted rules.

## Documentation

| Understand | Build and operate |
| --- | --- |
| [Architecture](docs/architecture.md) | [Windows development](docs/development-windows.md) |
| [HTTP API](docs/api.md) | [Testing](docs/testing.md) |
| [Provider behavior](docs/providers.md) | [Operations](docs/operations.md) |
| [Sample documents](docs/sample-data.md) | [Troubleshooting](docs/troubleshooting.md) |
| [Privacy](docs/privacy.md) | [Data and backups](docs/data-management.md) |

### Architecture references and acknowledgments

Folio builds on these tools and architecture references:

| Reference | License | Role or design reference |
| --- | --- | --- |
| [PaddleOCR](https://github.com/PaddlePaddle/PaddleOCR) | Apache-2.0 | CPU OCR engine |
| [LangChain](https://github.com/langchain-ai/langchain) | MIT | Splitter, vector-store interfaces, provider integrations |
| [FAISS](https://github.com/facebookresearch/faiss) | MIT | Local vector index |
| [Ollama](https://github.com/ollama/ollama) | MIT | Optional local model server |
| [rag-document-intelligence](https://github.com/GouravJr/rag-document-intelligence) | MIT | Document ingestion, retrieval, and field-extraction architecture reference |
| [DocMind / DocuChat](https://github.com/SwastikPandey1024/DocMind) | MIT | OCR-to-FAISS, API/UI, and provider-switching architecture reference |

Maintained by [Mohammed Amine El Atrach](https://github.com/AmineElAtrache). Contributions follow [CONTRIBUTING.md](CONTRIBUTING.md); report vulnerabilities through [SECURITY.md](SECURITY.md).

Released under the [MIT License](LICENSE).
