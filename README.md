# RootIQ – AI-Powered Root Cause Analysis Copilot

**An evidence-grounded, human-approved GenAI copilot for SRE and DevOps incident investigation.**

> **The system advises. The engineer decides.**
> 

RootIQ is a GenAI-powered Root Cause Analysis (RCA) application designed to help engineering teams investigate application latency incidents through structured AI analysis, evidence-backed reasoning, validation, and mandatory human review.

---

## 1. Project Overview

### Problem Statement

Identifying the root cause of application performance and latency incidents is often time-consuming and complex. Engineers must correlate telemetry, examine logs and metrics, evaluate competing explanations, and validate findings before taking corrective action.

Traditional troubleshooting requires significant manual effort and can lead to delayed resolution or conclusions that are not sufficiently supported by evidence.

### Our Solution

RootIQ Copilot simplifies the RCA investigation process by combining AI-powered analysis, evidence correlation, automated validation, and human oversight.

The application:

- Uses pre-ingested incident and telemetry data.
- Generates exactly three competing, ranked root-cause hypotheses.
- Connects hypotheses to supporting and contradicting Evidence IDs.
- Provides confidence scores and discloses uncertainty.
- Validates AI-generated findings to identify unsupported claims and invalid evidence references.
- Requires human review before accepting an RCA decision.
- Provides read-only remediation recommendations without executing changes.

### Project Objectives

1. Reduce manual effort involved in root-cause investigation.
2. Improve traceability through evidence-backed AI reasoning.
3. Reduce unsupported AI conclusions through multiple validation layers.
4. Improve investigation transparency and reliability.
5. Keep engineers in control through mandatory human review.

### Key Features

| Feature | Description |
| --- | --- |
| Incident Selection | Retrieve and select pre-ingested incidents from Supabase. |
| AI-Powered Investigation | Generate structured RCA analysis using Gemini. |
| Three Ranked Hypotheses | Present exactly three competing root-cause hypotheses. |
| Evidence Correlation | Display supporting and contradicting Evidence IDs. |
| Confidence & Uncertainty | Present confidence scores and investigation limitations. |
| Evidence Inspection | Inspect canonical evidence and associated raw telemetry. |
| Multi-Layer Validation | Perform schema, Evidence ID and AI-based evidence-grounding checks. |
| Human Review | Accept, reject, or request more evidence based on validation findings. |
| RCA Report | View investigation summary, evidence, timeline and actions. |
| Export | Export RCA reports in JSON, Markdown and Print/PDF formats. |

### Key Differentiators

- **Evidence-grounded AI:** Material investigation claims are traceable to evidence.
- **Triple-layer anti-hallucination checks:** Deterministic validation, AI auditing and UI-level invalid Evidence ID warnings.
- **Competing hypotheses:** Three ranked explanations rather than a single unverified conclusion.
- **Transparent uncertainty:** Missing evidence is disclosed rather than treated as contradictory evidence.
- **Human-in-the-loop:** Engineers retain control over RCA decisions.
- **Safety-first design:** Remediation recommendations are read-only. No autonomous remediation is executed.
- **Auditability:** Rejected investigation outputs and validation errors are retained.

### Target Users

| User | Benefit |
| --- | --- |
| SRE Engineers | Investigate incidents more efficiently. |
| DevOps Engineers | Analyze infrastructure and deployment-related issues. |
| Backend Developers | Troubleshoot API and application latency. |
| Engineering Teams | Make informed, evidence-backed decisions. |

---

## 2. Live Application

| Component | Link | Technology / Hosting |
| --- | --- | --- |
| **RootIQ Frontend** | Open Application | React, Tailwind CSS – Vercel |
| **Backend API** | Backend Endpoint | Node.js, Express – Render |
| **Google AI Studio** | Open Published Application | Google AI Studio |

---

## 3. Getting Started

### Technology Stack

| Category | Technology | Purpose |
| --- | --- | --- |
| Frontend | React 19 | User interface |
| Build Tool | Vite | Frontend development and build |
| Styling | Tailwind CSS | UI styling |
| Backend | Node.js, Express.js | API and server-side proxy |
| Database | Supabase PostgreSQL | Incident, evidence, investigation and review data |
| AI Engine | Google Gemini | RCA analysis and hypothesis generation |
| Workflow Orchestration | n8n | Investigation workflow orchestration |
| UI Prototyping | Google Stitch | UI design and prototyping |
| AI Application Building | Google AI Studio | Application development |
| Frontend Deployment | Vercel | Frontend hosting |
| Backend Deployment | Render | Backend hosting |
| Version Control | GitHub | Source code and collaboration |

### Architecture Overview

RootIQ follows a modular architecture where each component has a clearly defined responsibility.

**High-Level Architecture**

```
flowchart TD
    A[Engineer] --> B[React Frontend]
    B --> C[Express Backend]
    C --> D[n8n Workflow]
    D --> E[Supabase]
    E --> D
    D --> F[Gemini AI]
    F --> G[Validation and AI Audit]
    G --> H{Validation Result}
    H -->|Valid| I[Save Investigation Output]
    H -->|Invalid| J[Save Rejection and Errors]
    I --> E
    J --> E
    E --> B
    B --> K[Evidence and RCA Results]
    K --> L[Human Review]
    L --> M[Review Decision]
    M --> E
    E --> N[RCA Report]
```

### End-to-End Application Flow

1. **Incident Selection:** React retrieves available incidents from Supabase.
2. **Evidence Retrieval:** The application loads correlated evidence and incident metadata.
3. **Investigation Trigger:** The engineer initiates an investigation through the React interface.
4. **Workflow Orchestration:** Express forwards the investigation request to n8n.
5. **AI Investigation:** n8n coordinates Gemini to generate three ranked hypotheses with evidence-based reasoning.
6. **Validation & Auditing:** Investigation output is checked for structural correctness, evidence validity and unsupported claims.
7. **Result Persistence:** Investigation outputs and validation findings are stored in Supabase.
8. **RCA Presentation:** React retrieves and displays the findings, evidence and validation results.
9. **Human Review:** The engineer reviews the findings and records an Accept, Reject or Request More Evidence decision.
10. **RCA Reporting:** The final investigation and review outcome are available in the RCA report.

### Core Technology Responsibilities

| Component | Responsibility |
| --- | --- |
| React | User interface and application workflow |
| Express | API proxy and investigation request handling |
| Supabase | Single source of truth for application data |
| n8n | Workflow orchestration |
| Gemini | AI investigation and reasoning |
| Human Reviewer | Final RCA decision and approval |

---

## 4. Repository Structure

The following represents the key application files and documentation structure.

```
RootIQ/
│
├── src/
│   ├── components/
│   │   ├── ErrorBoundary.jsx
│   │   └── IncidentDetailsModal.jsx
│   │
│   ├── pages/
│   │   ├── IncidentSelection.jsx
│   │   ├── EmptyState.jsx
│   │   ├── InvestigationProgress.jsx
│   │   ├── InvestigationResults.jsx
│   │   ├── EvidenceDetails.jsx
│   │   ├── HumanReview.jsx
│   │   ├── RCAReport.jsx
│   │   └── ErrorState.jsx
│   │
│   ├── services/
│   │   ├── incidentService.js
│   │   ├── evidenceService.js
│   │   ├── investigationService.js
│   │   ├── hypothesisUtils.js
│   │   ├── reviewService.js
│   │   └── validationDisplayUtils.js
│   │
│   └── App.tsx
│
├── docs/
│   └── UI-Documentation.md
│
├── server.ts
├── package.json
├── package-lock.json
├── vite.config.ts
├── tsconfig.json
├── .gitignore
└── README.md
```

*Note: This is a documentation-oriented representation of the key files described in the application implementation. Refer to the actual repository for the complete file and configuration structure.*

---

## 5. Prerequisites

Before running RootIQ locally, ensure the following are available:

- Node.js and npm.
- Git.
- A Supabase project with the required database tables and data.
- An n8n instance with the configured investigation workflow.
- A configured Gemini integration through the n8n workflow.
- Required environment variables.

---

## 6. Installation and Quick Start

### Step 1: Clone the Repository

```
git clone https://github.com/AyswaryaSivakumar/rootiq-rca-copilot.git
cd RootIQ
```

### Step 2: Install Dependencies

```
npm install
```

### Step 3: Configure Environment Variables

Create a `.env` file in the project root and configure the required values.

```
VITE_SUPABASE_URL=your_supabase_project_url
VITE_SUPABASE_ANON_KEY=your_supabase_anon_key
N8N_WEBHOOK_URL=your_n8n_webhook_url
```

### Step 4: Start the Development Server

```
npm run dev
```

The application starts with the Express and Vite development setup on port `3000`.

### Step 5: Verify the Application

- Open the local application.
- Verify Supabase connectivity.
- Confirm that incidents are loading.
- Select an incident.
- Run an investigation.
- Verify RCA results, evidence and validation.
- Test the human review workflow.

### Available Scripts

| Command | Description |
| --- | --- |
| `npm run dev` | Start the development server |
| `npm run lint` | Run TypeScript checks |
| `npm run build` | Generate production build in `dist/` |
| `npm start` | Start the Express server |

---

## 7. Environment Variables

RootIQ uses environment variables to configure database connectivity and workflow integration.

| Variable | Required | Purpose |
| --- | --- | --- |
| `VITE_SUPABASE_URL` | Yes | Supabase project URL |
| `VITE_SUPABASE_ANON_KEY` | Yes | Supabase anonymous/public key |
| `N8N_WEBHOOK_URL` | Yes | n8n investigation webhook endpoint |
| `SUPABASE_URL` | Optional | Server-side Supabase URL override for polling fallback |
| `SUPABASE_SERVICE_ROLE_KEY` | Optional | Server-side privileged key for polling fallback |
| `SUPABASE_ANON_KEY` | Optional | Alternative server-side anonymous key for polling fallback |

**Important Security Guidelines**

- Never commit `.env` files or secret values to GitHub.
- Never expose `SUPABASE_SERVICE_ROLE_KEY` in frontend code.
- Keep `N8N_WEBHOOK_URL` server-side.
- Configure environment variables separately in Vercel and Render.
- Use Supabase RLS policies to enforce database-level access restrictions.

---

## 8. Deployment

RootIQ uses separate hosting platforms for the frontend and backend.

| Component | Hosting Platform | Deployed URL |
| --- | --- | --- |
| React Frontend | Vercel | rootiq-rca-copilot.vercel.app |
| Express Backend | Render | rootiq-rca-copilot-backend.onrender.com |

### Deployment Responsibilities

**Frontend – Vercel**

- Deploy the React application.
- Configure the required frontend environment variables.
- Verify frontend-to-backend connectivity.

**Backend – Render**

- Deploy the Node.js and Express server.
- Configure the n8n webhook and server-side Supabase environment variables.
- Verify API availability and workflow connectivity.

*Refer to the deployment platform configurations and project documentation for the exact build, start, routing and environment settings.*

---

## 9. Documentation

Detailed implementation and application behaviour are documented separately to keep the main README concise.

| Documentation | Description |
| --- | --- |
| UI & Application Documentation | Screen descriptions, application workflows, UI behaviour, investigation lifecycle and error handling |
| Human Review & RLS | Human review decisions, validation gating and RLS security considerations |
| Validation & Safeguards | Output validation, evidence checks and anti-hallucination controls |
| Environment Configuration | Environment variable details and security guidance |
| Quality Checklist | Application and release acceptance checklist |

---

## 10. AI Concepts Applied

RootIQ demonstrates the practical application of the following GenAI concepts:

- Large Language Models (LLMs).
- Prompt Engineering.
- Evidence-Grounded Reasoning.
- Structured JSON Output Generation.
- Multiple Competing Hypotheses.
- AI-Based Auditing.
- Deterministic Validation.
- Human-in-the-Loop (HITL).
- Responsible AI and AI Safety.

---

## 11. Team & Responsibilities

| Team Member | Role / Focus Area | Key Responsibilities |
| --- | --- | --- |
| **Ayswarya** | Team Lead, Frontend & Integration | Project planning, solution architecture, team coordination, React UI development, Supabase and n8n integration, human review implementation, GitHub code organization and maintenance, frontend deployment on Vercel, backend deployment on Render, end-to-end integration, demo and presentation. |
| **Soniya** | Evidence Pipeline & Dataset | Synthetic telemetry generation, incident timeline creation, evidence normalization, unique Evidence ID generation and ground-truth preparation. |
| **Khyathisri** | AI RCA Engine & Reliability | Gemini prompt engineering, generation of three competing hypotheses, evidence-based reasoning, hypothesis ranking, confidence scoring, diagnostic and remediation recommendations, uncertainty handling. |
| **Pallavi** | Validation & Evaluation | Schema validation, Evidence ID checks, AI auditing, unsupported-claim and contradiction detection, missing-information checks, audit trail integration, regression testing, edge-case testing and evaluation. |

---

## 12. Tools & Productivity Platforms

| Tool | Purpose |
| --- | --- |
| Google Stitch | UI design and prototyping |
| Google AI Studio | AI application development |
| Gemini | RCA investigation and evidence analysis |
| n8n | Workflow orchestration |
| Supabase | PostgreSQL database and data management |
| React | Frontend development |
| Node.js & Express | Backend development |
| Vercel | Frontend deployment |
| Render | Backend deployment |
| GitHub | Source control, collaboration and code maintenance |
| ChatGPT | Brainstorming, project planning, technical guidance and execution support |
| Claude | Prompt development and output reviews |
| NotebookLM | RCA research, knowledge organization and presentation preparation |
| Loom | Demo video recording, editing and sharing |
| Canva | Presentation and visual content editing |
| Notion | Documentation, task allocation and project tracking |

---

## 13. Future Scope

The following are potential enhancements and are not claims about currently implemented functionality.

- **Production Integration:** Connect real-time production logs, metrics and distributed traces.
- **Authentication Enhancements:** Introduce advanced authentication and role-based access control.
- **Multi-Tenancy:** Support multiple organizations with isolated incident data.
- **Reviewer Management:** Introduce organization-level reviewer roles and approval permissions.
- **Investigation Enhancements:** Improve correlation, diagnostic recommendations and investigation context.
- **Evaluation Improvements:** Expand ground-truth datasets and measure RCA quality and reliability.
- **Controlled Remediation:** Explore approval-gated remediation capabilities with strict safety controls, rather than autonomous execution.

---

## 14. Product Guardrails

RootIQ follows these core principles:

1. Always generate exactly three competing hypotheses.
2. Never invent telemetry or Evidence IDs.
3. Ensure material factual claims are traceable to valid evidence.
4. Display supporting and contradicting evidence.
5. Disclose uncertainty and missing information.
6. Do not present confidence scores as calibrated probabilities unless validated.
7. Require human review for RCA decisions.
8. Never execute remediation autonomously.

---

## 15. Contributing

Contributions and improvements are welcome.

1. Fork the repository.
2. Create a feature branch.
3. Implement and test your changes.
4. Ensure existing functionality and product guardrails are preserved.
5. Submit a pull request with a clear description of the changes.

Please follow the existing code organization and update relevant documentation whenever application behaviour changes.

---

## 16. Project Philosophy

RootIQ is built around one fundamental principle:

> **The system advises. The engineer decides. The software enforces the boundary.**
> 

Our goal is not simply to generate AI-based root-cause suggestions, but to make incident investigation more transparent, evidence-driven, reliable and accountable.

**RootIQ – Making Root Cause Analysis Smarter, Safer and More Trustworthy.**

---
