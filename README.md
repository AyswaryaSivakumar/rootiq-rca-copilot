# RootIQ Copilot

An SRE/DevOps Root Cause Analysis (RCA) copilot for investigating incidents, validating evidence-backed hypotheses, and recording human-reviewed RCA decisions with zero autonomous remediation.

## Repository Structure

```text
.
├── frontend/             # React + Tailwind UI + Express proxy (Vite + Express)
│   ├── src/
│   ├── public/
│   └── package.json
│
├── n8n/                  # n8n workflow exports and webhook contract
│   ├── workflows/        # Place rca-workflow.json & validation-workflow.json exports here
│   └── README.md
│
├── docs/                 # Architecture and documentation
│   └── architecture.md
│
├── .gitignore
└── README.md
```

## Quick Start (`frontend/`)

1. Configure environment variables (`VITE_SUPABASE_URL`, `VITE_SUPABASE_ANON_KEY`, `N8N_WEBHOOK_URL`; see `frontend/.env.example`).
2. From `frontend/`:
   ```bash
   npm install
   npm run dev
   ```
3. See [`docs/architecture.md`](./docs/architecture.md) for the full end-to-end flow, validation rules, error handling, and Supabase schema details.
