# ClinicOS AI

**Clinical AI Infrastructure and Intelligent Workflow Platform**

![Python](https://img.shields.io/badge/Python-3.11%2B-3776AB?logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white)
![SQLAlchemy](https://img.shields.io/badge/SQLAlchemy-D71F00?logo=sqlalchemy&logoColor=white)
![Pydantic](https://img.shields.io/badge/Pydantic-E92063?logo=pydantic&logoColor=white)
![FHIR](https://img.shields.io/badge/HL7-FHIR-E2231A)
![DICOM](https://img.shields.io/badge/DICOM-imaging-1F6FEB)
![React](https://img.shields.io/badge/React-18-61DAFB?logo=react&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white)
![Status](https://img.shields.io/badge/status-in%20development-yellow)

A modular clinical AI platform that integrates healthcare data ingestion, clinical NLP, retrieval-augmented
generation, and AI-assisted clinical workflows behind a single, auditable interface.

> **Project status: in development.**
> ClinicOS AI is a clinical AI infrastructure prototype designed to **support, not replace, professional
> clinical judgement**. It is not a medical device and is not validated for diagnostic or treatment use.

---

## Contents

- [Overview](#overview)
- [Design principles](#design-principles)
- [Core capabilities](#core-capabilities)
- [Architecture](#architecture)
- [Planned repository structure](#planned-repository-structure)
- [Technology stack](#technology-stack)
- [Getting started](#getting-started)
- [Testing and quality](#testing-and-quality)
- [Roadmap](#roadmap)
- [Clinical safety statement](#clinical-safety-statement)
- [Contributing](#contributing)
- [License](#license)

---

## Overview

ClinicOS AI is a clinical AI infrastructure prototype designed to make healthcare data more accessible,
structured and useful for AI-assisted clinical workflows.

Unlike a simple medical chatbot, the platform focuses on the infrastructure behind reliable clinical AI:
healthcare data interoperability, clinical text processing, medical document retrieval, imaging workflows,
evidence-grounded generation, and deterministic safety validation.

Clinical systems generate rich, heterogeneous data — structured FHIR resources, unstructured clinical notes,
and imaging studies — that is rarely usable by AI components without significant engineering effort. ClinicOS AI
addresses that gap with a layered platform that:

1. **Ingests** healthcare data through interoperability standards and normalises it into internal clinical models.
2. **Protects** patient privacy by detecting and de-identifying protected health information (PHI) before any
   downstream processing.
3. **Retrieves** relevant evidence from clinical corpora using semantic and hybrid search, then reranks results
   and grounds generated responses in cited source material.
4. **Validates** every AI-generated output deterministically, verifying evidence provenance and explicitly
   surfacing unsupported or incomplete information rather than silently guessing.
5. **Surfaces** results to clinicians through a workflow-oriented interface with full audit trails.

The emphasis throughout is on **infrastructure and trust**: the platform is built so that model behaviour is
observable, versioned, reproducible, and bounded by deterministic safety checks.

---

## Design principles

| Principle | What it means in practice |
| --- | --- |
| **Evidence over assertion** | Every generated answer is tied to retrievable source spans; responses without sufficient evidence are refused or flagged. |
| **Deterministic safety layer** | Non-LLM validation gates check grounding, provenance, completeness, and schema conformance before anything reaches a clinician. |
| **Privacy by default** | PHI identification and de-identification run ahead of persistence and model calls; raw identifiers never enter prompt or vector stores. |
| **Auditability** | Ingestion, retrieval, generation, and validation steps are recorded so a decision can be reconstructed after the fact. |
| **Modularity** | Ingestion, NLP, RAG, imaging, and validation are independently testable services behind stable interfaces. |
| **Reproducibility** | Models, prompts, indexes, and configurations are versioned so results can be re-derived. |

---

## Core capabilities

### 1. Healthcare data ingestion and interoperability

- HL7 FHIR resource ingestion with schema-aware parsing and validation.
- Normalisation of FHIR resources into internal clinical data models.
- Extensible source adapters so additional interfaces can be added without touching downstream services.

### 2. Clinical NLP and PHI protection

- Protected health information (PHI) identification across free-text clinical documents.
- De-identification pipeline producing safe text for retrieval, storage, and model use.
- Biomedical named entity recognition for clinical concepts, medications, and findings.

### 3. Retrieval-augmented generation

- Document ingestion with chunking and metadata preservation.
- Semantic search plus hybrid (lexical + dense) retrieval with configurable fusion.
- Cross-encoder reranking to improve precision before generation.
- Source-grounded responses that cite the retrieved evidence behind each claim.

### 4. Medical imaging workflows

- DICOM study ingestion and metadata extraction.
- Image preprocessing pipelines (normalisation, resampling, windowing).
- Exploratory integration of imaging models alongside the text-based pipeline.

### 5. Validation, safety, and provenance

- Deterministic checks that assess AI-generated output against retrieved evidence.
- Provenance verification for every cited passage.
- Explicit handling of unsupported, contradictory, or incomplete information instead of hallucinated completion.
- Structured confidence and abstention signals for downstream consumers.

### 6. Platform, APIs, and clinician experience

- Typed FastAPI backend with Pydantic request/response contracts.
- Workflow orchestration spanning ingestion → retrieval → generation → validation.
- Audit trails capturing actor, input, evidence, output, and validation outcome.
- React + TypeScript clinician-facing interface for review and sign-off.

### 7. Engineering and operations

- Unit, integration, and end-to-end test coverage across services.
- Monitoring and observability for pipelines and model calls.
- Model and prompt versioning with reproducible evaluation runs.
- Containerised deployment with Docker.

---

## Architecture

```mermaid
flowchart TB
    subgraph Clients["Clients"]
        UI["Clinician UI<br/>React + TypeScript"]
    end

    subgraph API["API Layer"]
        GW["FastAPI gateway<br/>auth · routing · contracts"]
    end

    subgraph Core["Clinical AI Core"]
        ING["Ingestion<br/>FHIR · normalisation"]
        NLP["Clinical NLP<br/>PHI · de-identification · NER"]
        IDX["Indexing<br/>chunking · embeddings"]
        RET["Retrieval<br/>semantic · hybrid · rerank"]
        GEN["Generation<br/>grounded RAG"]
        IMG["Imaging<br/>DICOM · preprocessing"]
        VAL["Validation & Safety<br/>provenance · completeness"]
    end

    subgraph Data["Data Layer"]
        DB[("Clinical models<br/>SQLAlchemy")]
        VDB[("Vector index")]
        OBJ[("Object store<br/>documents · studies")]
        AUD[("Audit log")]
    end

    UI --> GW
    GW --> ING
    GW --> RET
    GW --> IMG
    ING --> NLP
    NLP --> IDX
    IDX --> VDB
    RET --> VDB
    RET --> GEN
    GEN --> VAL
    IMG --> VAL
    VAL --> GW
    ING --> DB
    ING --> OBJ
    VAL --> AUD
    GW --> AUD
```

**Data flow (text):** source system → FHIR ingestion → normalisation → PHI detection and de-identification →
indexing → retrieval and reranking → grounded generation → deterministic validation → clinician review,
with every stage recorded to the audit log.

---

## Planned repository structure

```text
ClinicOS/
├── backend/
│   ├── app/
│   │   ├── api/            # FastAPI routers and request/response schemas
│   │   ├── core/           # settings, security, logging, audit
│   │   ├── models/         # SQLAlchemy models and Pydantic contracts
│   │   ├── ingestion/      # FHIR adapters and normalisation
│   │   ├── nlp/            # PHI detection, de-identification, NER
│   │   ├── rag/            # chunking, embeddings, retrieval, reranking
│   │   ├── imaging/        # DICOM ingestion and preprocessing
│   │   ├── validation/     # deterministic safety and provenance checks
│   │   └── orchestration/  # workflow composition
│   └── tests/
├── frontend/               # React + TypeScript clinician interface
├── infra/                  # Docker, compose, deployment configuration
├── docs/                   # architecture notes and design decisions
└── README.md
```

> The layout above reflects the intended structure. Directories are added as each component is scaffolded.

---

## Technology stack

| Layer | Technologies |
| --- | --- |
| **Backend** | Python, FastAPI, Pydantic, SQLAlchemy |
| **Interoperability** | HL7 FHIR |
| **Clinical NLP** | PHI detection, de-identification, biomedical NER |
| **Retrieval** | Semantic search, hybrid retrieval, cross-encoder reranking |
| **Generation** | Retrieval-augmented generation with source grounding |
| **Imaging** | DICOM ingestion and preprocessing |
| **Frontend** | React, TypeScript |
| **Operations** | Docker, containerised deployment, monitoring, model versioning |

---

## Getting started

This repository is currently being scaffolded. The workflow below describes the intended developer
experience and will become runnable as components land.

**Prerequisites**

- Python 3.11+
- Node.js 20+ (for the clinician interface)
- Docker Desktop (for containerised services and dependencies)

**Intended local workflow**

```bash
# Backend
python -m venv .venv
.venv\Scripts\activate            # Windows
pip install -r backend/requirements.txt
uvicorn app.main:app --reload     # from backend/

# Frontend
cd frontend
npm install
npm run dev

# Full stack
docker compose up --build
```

Configuration is provided through environment variables; a template will be published as `.env.example`
alongside the first backend scaffold. No secrets are committed to this repository.

---

## Testing and quality

The platform is developed test-first around the safety-critical paths, with emphasis on:

- **Unit tests** for parsers, normalisers, de-identification rules, and validation logic.
- **Integration tests** covering ingestion → retrieval → generation → validation.
- **Evaluation harnesses** for retrieval quality and grounded-answer accuracy, run against versioned fixtures.

Planned tooling: `pytest` for backend tests, `ruff` and `mypy` for static analysis, and ESLint/Prettier for
the frontend.

---

## Roadmap

- [ ] Project scaffolding, CI, and containerised local environment
- [ ] FHIR ingestion and normalisation into internal clinical models
- [ ] PHI identification and de-identification pipeline
- [ ] Biomedical named entity recognition
- [ ] Document ingestion, chunking, and embedding index
- [ ] Semantic and hybrid retrieval with reranking
- [ ] Source-grounded generation with citations
- [ ] Deterministic validation and provenance verification
- [ ] DICOM ingestion and imaging preprocessing
- [ ] Backend APIs, orchestration, and audit trails
- [ ] Clinician-facing interface
- [ ] Evaluation harness, monitoring, and model versioning
- [ ] Hardened deployment configuration

---

## Clinical safety statement

ClinicOS AI is an **in-development research prototype**. It is intended to support clinical workflows and
professional judgement; it is not a substitute for trained clinical decision-making and must not be used as
the sole basis for diagnosis, treatment, or patient management.

Outputs are handled conservatively by design: responses without adequate supporting evidence are flagged or
withheld, and the validation layer never treats model confidence as evidence. Any deployment in a real
clinical setting would require independent validation, regulatory review, and clinical governance outside
the scope of this repository.

---

## Contributing

The project is under active early development. Contribution guidelines, issue templates, and a code of
conduct will be published as the codebase takes shape. Until then, please open an issue to discuss
substantial changes before starting work.

---

## License

A license has not yet been chosen. Until one is added, all rights are reserved.
