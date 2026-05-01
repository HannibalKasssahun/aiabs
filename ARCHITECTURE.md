# AiABS - AI-Powered Antibiotic Stewardship Platform

## Product Architecture

```
┌─────────────────────────────────────────────────────────────────────┐
│                        CLIENT LAYER                                 │
│  ┌─────────────────┐  ┌─────────────────┐  ┌─────────────────────┐ │
│  │  Mobile Web App │  │   Dashboard     │  │   Offline PWA       │ │
│  │  (React)        │  │   (React)       │  │   (Service Worker)  │ │
│  └────────┬────────┘  └────────┬────────┘  └──────────┬──────────┘ │
│           │                    │                      │            │
│  ┌────────▼────────────────────▼──────────────────────▼──────────┐ │
│  │              INTERFACE LAYER (REST API / GraphQL)              │ │
│  │           OpenAPI Spec │ Input Validation │ Auth/JWT          │ │
│  └─────────────────────────┬─────────────────────────────────────┘ │
│                            │                                        │
│  ┌─────────────────────────▼─────────────────────────────────────┐ │
│  │                     SERVICE LAYER                              │ │
│  │  ┌──────────────┐ ┌──────────────┐ ┌────────────────────────┐  │ │
│  │  │ Prescription │ │   Clinical   │ │   Analytics &          │  │ │
│  │  │   Service    │ │   AI Engine  │ │   Reporting Service    │  │ │
│  │  └──────────────┘ └──────────────┘ └────────────────────────┘  │ │
│  └─────────────────────────┬─────────────────────────────────────┘ │
│                            │                                        │
│  ┌─────────────────────────▼─────────────────────────────────────┐ │
│  │                      DATA LAYER                                 │ │
│  │  ┌──────────────────┐  ┌─────────────────────────────────────┐  │ │
│  │  │ SQLite (Local)   │  │   Cloud DB (Turso/PostgreSQL)       │  │ │
│  │  │ + IndexedDB      │  │   Anonymized Patient Data           │  │ │
│  │  └──────────────────┘  └─────────────────────────────────────┘  │ │
│  └────────────────────────────────────────────────────────────────┘ │
└─────────────────────────────────────────────────────────────────────┘

                    AI CLINICAL REASONING ENGINE
    ┌───────────────────────────────────────────────────────┐
    │                    LLM Gateway                         │
    │  ┌─────────────────┐      ┌─────────────────────────┐ │
    │  │  Rule-Based     │ ───► │  LLM Clinical Reasoning  │ │
    │  │  Engine (FAST)  │      │  (Accurate, Flexible)    │ │
    │  │  - WHO Guidelines│      │  - GPT-4o / Claude      │ │
    │  │  - Ethiopian    │      │  - Few-shot learning    │ │
    │  │    Local Guide  │      │  - Explanation gen      │ │
    │  └─────────────────┘      └─────────────────────────┘ │
    │           │                          │                 │
    │           └──────────┬───────────────┘                 │
    │                      ▼                                 │
    │            ┌─────────────────────┐                     │
    │            │  Confidence Score   │                     │
    │            │  + Recommendation   │                     │
    │            │  + Alternative(s)   │                     │
    │            └─────────────────────┘                     │
    └───────────────────────────────────────────────────────┘
```

## Core Features

### 1. Prescription Input
- **Manual Entry**: Mobile-first form with drug name, dosage, route, indication, patient demographics
- **EMR Integration**: HL7 FHIR API for hospitals with existing EMR systems
- **Offline Support**: Service Worker caches all assets; IndexedDB stores prescriptions locally

### 2. AI Evaluation Engine
- **Rule-Based First Pass**: Fast screening against WHO AWaRe classification + Ethiopian Essential Medicines List
- **LLM Second Pass**: Contextual reasoning for complex cases, drug interactions, allergy checking
- **Confidence Scoring**: 0-100% with clear explanation of recommendation
- **Feedback Loop**: Clinician accept/reject captured for model improvement

### 3. Real-Time Feedback
- **Inline Alerts**: Flag inappropriate prescriptions with justification
- **Alternative Suggestions**: Offer suitable alternatives when appropriate
- **Severity Levels**: Red (contraindicated), Yellow (caution), Green (appropriate)

### 4. Analytics Dashboard
- **Hospital-Level Trends**: Antibiotic consumption by class, department, prescriber
- **Compliance Metrics**: AWaRe classification adherence rates
- **Benchmarking**: Compare performance across departments/time periods

## Data Privacy
- **Anonymization by Default**: No PII stored; anonymous IDs generated per session
- **Local Processing First**: Rule-based checks work offline without data leaving device
- **Consent Framework**: Clinician consent required for LLM cloud processing

## Technical Stack

| Component | Technology |
|-----------|------------|
| Frontend | React 18, TypeScript, TailwindCSS |
| PWA | Workbox, IndexedDB (Dexie.js) |
| Backend API | Node.js, Express, TypeScript |
| Database | SQLite (local), Turso (cloud sync) |
| AI Engine | LangChain.js, OpenAI GPT-4o |
| Deployment | Docker, Railway/Render |
| Monitoring | Prometheus, Grafana |

## Low-Bandwidth Optimizations
- Service Worker for full offline capability
- Delta sync (only changed records transmitted)
- GZIP/Brotli compression
- Lazy loading of dashboard components
- Minimal JS bundle (<100KB initial load)