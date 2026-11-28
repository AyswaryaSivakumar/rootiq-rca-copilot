# RootIQ Copilot

An SRE/DevOps Root Cause Analysis (RCA) web application that reads pre-ingested incidents and telemetry from Supabase, runs structured AI investigations via an n8n workflow proxy, validates findings, and supports human-reviewed RCA decisions with zero autonomous remediation.

## Tech Stack

- **Frontend:** React 19, Vite, Tailwind CSS (`src/App.tsx`, `src/pages/*`, `src/components/*`)
- **Server Proxy:** Express (`server.ts`, port `3000`, mounts Vite middleware in dev and serves `dist/` in production)
- **Database:** Supabase PostgreSQL (`@supabase/supabase-js`)
- **Workflow Orchestration:** n8n webhook triggered server-side via `POST /api/investigate`

## Environment Variables

Configure via `.env` or environment secrets (names only):

| Variable | Side | Purpose |
| :--- | :--- | :--- |
| `VITE_SUPABASE_URL` | Client (& server polling fallback) | Supabase project URL |
| `VITE_SUPABASE_ANON_KEY` | Client (& server polling fallback) | Supabase anonymous key |
| `N8N_WEBHOOK_URL` | Server (`server.ts`) | n8n webhook endpoint for triggering investigations |
| `SUPABASE_URL` | Server (optional override) | Supabase URL used for empty-body polling fallback |
| `SUPABASE_SERVICE_ROLE_KEY` / `SUPABASE_ANON_KEY` | Server (optional override) | Supabase key used for empty-body polling fallback |

If `VITE_SUPABASE_URL`, `VITE_SUPABASE_ANON_KEY`, or `N8N_WEBHOOK_URL` is missing, `src/App.tsx` blocks the main canvas with a **Missing Environment Configuration** notice.

## Application Flow

1. **Incident Selection (`src/pages/IncidentSelection.jsx`, `src/pages/EmptyState.jsx`)**
   - Loads incidents ordered by `start_time` descending from Supabase (`incidents` table via `src/services/incidentService.js:fetchIncidents()`). There is no local incident JSON upload.
   - Selecting an incident loads correlated telemetry counts and evidence rows from `canonical_evidence` (`src/services/evidenceService.js`) and allows inspecting incident metadata + `raw_telemetry` in `IncidentDetailsModal.jsx`.
2. **Run Investigation (`src/App.tsx:runInvestigation()`, `src/pages/InvestigationProgress.jsx`)**
   - Clicking **Run Investigation** guards against duplicate triggers (`isRunningRef`), opens `InvestigationProgress` (showing elapsed timer and **Cancel Run** abort button), and sends `POST /api/investigate` with `{ incident_id }`.
3. **n8n Proxy & Polling Fallback (`server.ts`)**
   - `/api/investigate` forwards `{ incident_id }` to `N8N_WEBHOOK_URL` with an `180000 ms` (`180s`) `AbortController` timeout.
   - If n8n returns HTTP `200` with an empty body, `server.ts` polls Supabase `investigation_outputs` for that `incident_id` (`created_at >= requestStartedAt`) every `5000 ms` up to `6` attempts (`30s`). If a row appears, it returns `{ investigation_id, validation_status }`; otherwise it returns HTTP `202 { status: 'running' }`.
   - On upstream timeout, `server.ts` returns HTTP `504 { error: 'n8n timed out' }`; on network error, HTTP `502`.
4. **Output Retrieval & Validation (`src/App.tsx`, `src/services/investigationService.js`, `src/services/hypothesisUtils.js`)**
   - Parses the JSON response (unwrapping arrays and `json`/`data`/`output`/`body`), extracts `investigation_id`, and rejects early if `investigation_status === 'rejected'` or `investigation_id` is missing.
   - Fetches the saved row from `investigation_outputs` via `fetchInvestigationOutputById()` and concurrently fetches `latestReview` (`rca_reviews`) and `validationErrors` (`validation_errors`).
   - Verifies `outputRow.incident_id` is non-empty and matches the selected `incident_id`; missing, null, empty, or mismatched values navigate to `ErrorState`.
   - `parseHypotheses()` sorts hypotheses ascending by `rank`; `validateOutput()` checks `incident_id` presence/match (hard error), array structure/ranks, cited Evidence ID existence in `canonical_evidence`, `human_review_required`, and `automated_remediation_allowed`.
5. **Results, Evidence & Validation (`src/pages/InvestigationResults.jsx`, `src/pages/EvidenceDetails.jsx`)**
   - Auto-advances from `InvestigationProgress` after `800ms` and saves `{ incident_id, investigation_id }` to `sessionStorage` for reload restoration.
   - **RCA Analysis tab:** Displays `Data checks`, counts (`Hypotheses`, `Evidence Items`, `Investigation Time`), ranked hypothesis cards with confidence bars, supporting/contradictory clickable `EvidenceChip` badges, uncertainty/limitations count & details, and Rank #1 `remediation_plan` (`proposed_fix`, `post_fix_verification`, `rollback_considerations`). Note: `diagnostic_next_steps` is not used in code.
   - **Evidence Overview tab & `EvidenceDetails` screen:** Lists `canonical_evidence` artifacts, bidirectional links (`supports` / `contradicts` / `cited`), raw telemetry modal (`raw_telemetry`), and JSON export.
   - **Validation Results tab:** Displays `validation_errors` summary metrics and expandable checks (`Completeness Check`, `Evidence Validation`, `Unsupported Claims`, `Contradictions`, `Missing Information`) plus `detectInvalidEvidenceIds()` highlights.
6. **Human Review & RCA Report (`src/pages/HumanReview.jsx`, `src/pages/RCAReport.jsx`, `src/services/reviewService.js`, `src/services/validationDisplayUtils.js`)**
   - **Validation gating:** `overall_validation_status` of `PASS`, `PASSED`, or `REVIEW` enables **Accept**; `PASS_WITH_WARNINGS` enables **Accept** after ticking *"I reviewed the validation findings"*; `FAIL`, `FAILED`, missing, or unknown values disable **Accept**.
   - **Rejection / More Evidence:** `reject` and `request_more` require non-empty comments.
   - Decisions (`accept` | `reject` | `request_more`) are inserted into `rca_reviews` (`reviewer_name` currently set to `'Ayswarya'`) and displayed in **RCAReport**, which supports Summary/Evidence/Timeline/Actions tabs and JSON, Markdown, and Print/PDF exports.
   - **Human-review-only safeguard:** No code triggers autonomous remediation; remediation plans are strictly read-only suggestions for human review.

## Error Handling

- **Rejected / Missing ID (`src/App.tsx`):** Returns to `IncidentSelection` with a top alert banner (`Investigation rejected: validation failed`) showing normalized `errors`. Displays the Evidence ID conflict hint (`"An Evidence ID cannot be both supporting and contradicting. Fix the investigation output and re-run."`) only when the normalized errors mention both `"evidence"` and one of `"supporting"`, `"contradict"`, `"contradictory"`, or `"both"`. Empty error lists show `"The investigation output failed validation. Please review and re-run."`.
- **Service Busy / HTTP Errors / Timeouts (`src/App.tsx:friendlyError()`):** Logs raw errors to `console.error('Investigation error:', raw)` without exposing raw upstream payloads in the UI:
  - HTTP `429`/`500`/`502`/`503`/`504` or connection-drop/busy messages -> `"The AI investigation couldn't be completed"` / `"The service may be busy or temporarily unavailable. Please try again shortly."`
  - `202` (30s no-output) or `504` (180s timeout) -> `ErrorState` with `"The investigation is taking longer than expected"` / `"The AI service may be busy. Please try again shortly."`
- **Database / Mismatch Errors (`src/pages/ErrorState.jsx`):** Missing `investigation_outputs` rows, RLS/network errors, or missing/mismatched `incident_id` values render `ErrorState` (`Investigation Failed`) with **Retry** and **View Details**.
- **UI Crash Protection (`src/components/ErrorBoundary.jsx`):** Wraps the root app and each screen, logging render exceptions and displaying a **Reset view** recovery card.

## Scripts

```bash
npm run dev     # Start Express + Vite dev server on port 3000
npm run lint    # TypeScript check (tsc --noEmit)
npm run build   # Production Vite build into dist/
npm start       # Run server.ts
```
