# RootIQ Copilot — UI & Application Documentation

> **Document type:** Product UI and application behaviour
> 
> 
> **Status:** Based on the implementation description supplied for the current MVP
> 
> **Audience:** Frontend and backend developers, reviewers, testers, maintainers, and hackathon evaluators
> 

---

## 1. Purpose

RootIQ Copilot is an SRE/DevOps Root Cause Analysis (RCA) application for investigating application-latency incidents. It presents pre-ingested incident and telemetry data, initiates a structured AI investigation, displays evidence-grounded findings, validates the investigation output, and supports a mandatory human review decision.

The application is **decision support, not autonomous operations software**. It can display proposed remediation plans, but it does not execute remediation.

### Product principles

- Supabase is the source of truth for incidents, evidence, investigation outputs, validation findings, and review records.
- n8n orchestrates the investigation workflow.
- Gemini provides AI analysis through the workflow.
- The React application presents the investigation and supports human review.
- Material RCA claims must be traceable to evidence.
- Human review is mandatory; the engineer remains responsible for the final decision.
- No autonomous remediation is permitted.

---

## 2. Technology Stack

| Layer | Technology | Responsibility |
| --- | --- | --- |
| Frontend | React 19, Vite, Tailwind CSS | Application screens, incident selection, investigation progress, results, review and report UI |
| Backend / server proxy | Node.js, Express | Investigation endpoint, n8n proxying, timeout handling, polling fallback, production static serving |
| Database | Supabase PostgreSQL | Persistent incident, evidence, investigation, validation and review data |
| Workflow orchestration | n8n | Coordinates the investigation workflow |
| AI analysis | Gemini | Generates structured RCA analysis through the workflow |
| Prototype design | Google Stitch | UI prototyping |
| App building | Google AI Studio | Application-building workflow |
| Frontend hosting | Vercel | Frontend deployment target |
| Backend hosting | Render | Express backend deployment target |
| Source control / documentation | GitHub | Code and project documentation |

**Runtime note:** The supplied application description says the Express server mounts Vite middleware in development and serves the `dist/` directory in production. Confirm the final Vercel/Render deployment topology and routing configuration in the deployment guide; this document does not assume that the Express server is deployed as a Vercel function.

---

## 3. Application Architecture

### 3.1 High-level request and data flow

```
flowchart TD
    A[Engineer opens RootIQ] --> B[React loads incidents from Supabase]
    B --> C[Engineer selects an incident]
    C --> D[React loads canonical evidence]
    D --> E[Engineer starts investigation]
    E --> F[React calls Express POST /api/investigate]
    F --> G[Express forwards incident_id to n8n]
    G --> H[n8n retrieves incident data and evidence]
    H --> I[Gemini generates structured RCA analysis]
    I --> J[Workflow validation and audit]
    J --> K[Investigation output is saved in Supabase]
    K --> L[React retrieves investigation output]
    L --> M[UI displays RCA, evidence and validation]
    M --> N[Human reviewer makes a decision]
    N --> O[Review decision is saved in Supabase]
    O --> P[RCA report displays the review outcome]
```
<img width="574" height="3280" alt="mermaid-diagram" src="https://github.com/user-attachments/assets/64c2582e-3e99-4f13-b517-2c40b8473bd3" />

### 3.2 Responsibilities by layer

| Layer | Responsibility |
| --- | --- |
| React UI | Loads incidents and evidence, triggers investigations, displays progress and results, presents validation findings, captures review decisions and exports reports |
| Express server | Proxies investigation requests to n8n, applies request timeout handling, and polls Supabase when the n8n response is HTTP 200 with an empty body |
| n8n workflow | Orchestrates retrieval, AI analysis, validation/auditing and persistence |
| Gemini | Produces the structured RCA analysis |
| Supabase | Persists the canonical application data and acts as the source of truth |

### 3.3 Key product constraints

1. The application reads pre-ingested incidents; there is no local incident JSON upload flow.
2. Exactly three competing, ranked hypotheses are expected by the product specification.
3. Hypotheses must reference valid Evidence IDs.
4. Supporting and contradicting evidence must be distinguishable.
5. Missing evidence and uncertainty must be disclosed, not silently treated as contradiction.
6. A remediation plan is a recommendation only.
7. Human review is mandatory before an RCA decision is accepted.
8. The application must not execute remediation autonomously.

---

## 4. Navigation and Screen Inventory

The following screens and UI modules are identified in the supplied implementation description.

| Screen / module | Purpose | Main user activity |
| --- | --- | --- |
| Main application canvas | Hosts the application after required environment configuration is available | Access the RootIQ workflow |
| Incident Selection | Lists available incidents from Supabase | Select an incident to investigate |
| Empty State | Explains the absence of selectable incident content | Understand what to do when no incident is available |
| Incident Details Modal | Shows selected incident metadata and raw telemetry | Inspect incident context before investigation |
| Investigation Progress | Shows that an investigation is running and displays elapsed time | Monitor or cancel the run |
| Investigation Results — RCA Analysis | Displays the ranked hypotheses, evidence links, uncertainty and proposed plan | Review the RCA findings |
| Investigation Results — Evidence Overview | Lists canonical evidence and relationships to hypotheses | Inspect evidence artifacts |
| Evidence Details | Shows evidence information and raw telemetry | Examine an individual evidence item |
| Investigation Results — Validation Results | Displays validation status, metrics and validation checks | Understand output quality and issues |
| Human Review | Captures the reviewer's decision and required comments | Accept, reject or request more evidence |
| RCA Report | Presents the report and review outcome | Review, export, print or share the RCA record |
| Error State | Explains investigation or retrieval failures and offers recovery actions | Retry or inspect error details |

---

## 5. UI Behaviour and User Journeys

### 5.1 Initial application load

1. The application checks the required environment configuration.
2. If any of `VITE_SUPABASE_URL`, `VITE_SUPABASE_ANON_KEY`, or `N8N_WEBHOOK_URL` is missing, the main canvas is blocked by a **Missing Environment Configuration** notice.
3. When configuration is present, the application loads incidents from Supabase.
4. Incidents are ordered by `start_time` in descending order.

**User outcome:** The user can select an existing incident from the incident list. The documented MVP does not provide local JSON incident upload.

### 5.2 Incident selection and inspection

1. The incident list is populated using `fetchIncidents()` in `src/services/incidentService.js`.
2. When an incident is selected, the UI loads correlated evidence counts and evidence rows from `canonical_evidence`.
3. The incident details modal exposes incident metadata and `raw_telemetry`.
4. The user can inspect the available incident context before starting an investigation.

### 5.3 Starting and monitoring an investigation

1. The user selects an incident and clicks **Run Investigation**.
2. `runInvestigation()` guards against duplicate triggers using `isRunningRef`.
3. The UI opens `InvestigationProgress`, which displays an elapsed timer and a **Cancel Run** control.
4. The frontend sends `POST /api/investigate` with `{ incident_id }`.
5. The Express server forwards the incident ID to the configured n8n webhook.
6. The UI handles the returned investigation state and retrieves the saved output when an investigation ID is available.

**Request contract**

```
POST /api/investigate
Content-Type: application/json
```

```
{
  "incident_id": "<selected incident ID>"
}
```

### 5.4 Backend proxy and polling fallback

The Express server applies an **180,000 ms (180-second)** timeout to the n8n request.

| n8n / server condition | Server behaviour described |
| --- | --- |
| n8n responds with a non-empty successful response | Returns the response to the frontend |
| n8n responds HTTP 200 with an empty body | Polls `investigation_outputs` for a new row for the incident |
| Matching output row appears during polling | Returns `investigation_id` and `validation_status` |
| No output row appears after polling | Returns HTTP 202 with `{ status: 'running' }` |
| Upstream request times out | Returns HTTP 504 with `{ error: 'n8n timed out' }` |
| Network error | Returns HTTP 502 |

**Polling configuration:** Poll every 5 seconds, for up to 6 attempts (approximately 30 seconds). The fallback checks for an output row whose `created_at` is at or after the request start time and whose `incident_id` matches the requested incident.

### 5.5 Investigation output retrieval and integrity checks

After receiving the investigation response, the frontend:

1. Parses the response, including supported wrappers such as arrays and `json`, `data`, `output`, or `body`.
2. Extracts the `investigation_id`.
3. Stops the normal result flow if the investigation was explicitly rejected or the investigation ID is missing.
4. Fetches the saved record from `investigation_outputs` using `fetchInvestigationOutputById()`.
5. Concurrently retrieves the latest review from `rca_reviews` and validation errors from `validation_errors`.
6. Checks that `outputRow.incident_id` is non-empty and matches the currently selected incident.
7. Routes to `ErrorState` when the incident ID is missing, empty or mismatched.

The output integrity check prevents an investigation result from being displayed against the wrong selected incident.

### 5.6 Investigation results

The results experience contains three primary tabs.

#### A. RCA Analysis

The RCA Analysis tab displays:

- Data checks.
- Hypothesis count.
- Evidence item count.
- Investigation time.
- Ranked hypothesis cards.
- Confidence bars.
- Clickable supporting and contradictory Evidence ID chips.
- Uncertainty and limitations count and details.
- The Rank #1 hypothesis remediation plan, including:
    - `proposed_fix`
    - `post_fix_verification`
    - `rollback_considerations`

**Implementation note:** The supplied code description states that `diagnostic_next_steps` is not currently used by the UI. Do not document it as a displayed feature unless the implementation changes.

#### B. Evidence Overview

The Evidence Overview tab:

- Lists evidence artifacts from `canonical_evidence`.
- Shows relationships between evidence and hypotheses, including supports, contradicts and cited relationships.
- Allows the user to open raw telemetry in a modal.
- Provides JSON export.

#### C. Validation Results

The Validation Results tab presents the validation findings, including:

- Validation error summary metrics.
- Completeness Check.
- Evidence Validation.
- Unsupported Claims.
- Contradictions.
- Missing Information.
- Expandable validation details.
- Invalid Evidence ID highlighting through `detectInvalidEvidenceIds()`.

---

## 6. Human Review Module

### 6.1 Purpose and control boundary

The Human Review module is a mandatory decision point in the RCA workflow. It allows a reviewer to evaluate the AI-generated analysis and record a decision. The AI output is advisory; the reviewer owns the decision.

The application supports these review decisions:

| Decision | Meaning | Comment requirement |
| --- | --- | --- |
| `accept` | Reviewer accepts the RCA output | No additional comment requirement is specified |
| `reject` | Reviewer rejects the RCA output | Non-empty comment required |
| `request_more` | Reviewer requests additional evidence or investigation | Non-empty comment required |

The review record is inserted into `rca_reviews`. The supplied implementation description indicates that `reviewer_name` is currently set to the literal value `Ayswarya`; this should be treated as a current implementation detail, not as a general authentication-derived identity mechanism.

### 6.2 Validation-based acceptance gating

The Accept action is controlled by `overall_validation_status`.

| Validation status | Accept behaviour |
| --- | --- |
| `PASS`, `PASSED`, `REVIEW` | Accept is enabled |
| `PASS_WITH_WARNINGS` | Accept is enabled only after the reviewer ticks **I reviewed the validation findings** |
| `FAIL`, `FAILED`, missing or unknown | Accept is disabled |

This gating prevents acceptance when validation has failed or when the validation state is not recognized.

### 6.3 Human review interaction

The documented interaction is:

1. The reviewer opens the Human Review area after examining the investigation and validation findings.
2. The application evaluates whether Accept is permitted.
3. For `PASS_WITH_WARNINGS`, the reviewer must acknowledge the validation findings before Accept becomes available.
4. The reviewer selects Accept, Reject, or Request More Evidence.
5. Reject and Request More Evidence require a non-empty comment.
6. The application inserts the decision into `rca_reviews`.
7. The decision is shown in the RCA Report.

### 6.4 Row-Level Security (RLS)

**Implementation status supplied by the project team:** RLS has been implemented for the Human Review module.

RLS is a database-level access-control safeguard. It should be treated as part of the security boundary for review data, not as a replacement for frontend validation.

The supplied information does not specify the exact `rca_reviews` RLS policies, role conditions, reviewer-to-record ownership rules, or whether read and write policies differ. Therefore, this document does not claim a particular policy definition.

Before release, document and verify the following against the actual Supabase policies:

- Which authenticated roles can read review records.
- Which roles can insert review decisions.
- Whether a reviewer can access only their own records or records within an authorized project/team scope.
- Whether update and delete operations are denied or restricted.
- Whether anonymous access is explicitly denied where required.
- Whether the frontend uses the intended Supabase authentication session and key.
- Whether server-side privileged credentials are kept out of browser bundles.

**Security requirement:** Never expose `SUPABASE_SERVICE_ROLE_KEY` to the React client. Keep privileged credentials server-side and use the least-privileged access path for browser operations.

### 6.5 Human oversight and remediation safeguard

- Review decisions are persisted for traceability.
- The report displays the recorded review outcome.
- Remediation plans are read-only recommendations.
- No application code is described as executing a remediation action.
- Human review does not authorize the application to run commands or modify infrastructure.

---

## 7. RCA Report

The RCA Report is the presentation and export view for the investigation and its review outcome.

### Report sections

The report supports these tabs:

- Summary
- Evidence
- Timeline
- Actions

### Export options

The supplied implementation description identifies:

- JSON export
- Markdown export
- Print/PDF export

The report should preserve the distinction between AI-generated findings, validation findings, proposed actions and the human review decision.

---

## 8. Validation and AI Output Safeguards

RootIQ uses multiple checks to reduce unsupported or incorrectly grounded RCA output.

### 8.1 Frontend validation described

The `validateOutput()` flow checks:

- Presence and match of `incident_id` (hard error).
- Hypothesis array structure and ranks.
- Whether cited Evidence IDs exist in `canonical_evidence`.
- `human_review_required`.
- `automated_remediation_allowed`.

`parseHypotheses()` sorts hypotheses in ascending rank order.

### 8.2 Rejected output behaviour

When an investigation is rejected or fails the required checks:

- The user is returned to Incident Selection.
- A top alert banner displays **Investigation rejected: validation failed**.
- Normalized validation errors are displayed.
- The Evidence ID conflict hint is shown only when the normalized errors mention evidence and one of the relevant supporting/contradictory terms.
- If the error list is empty, the UI displays a general validation failure message.

### 8.3 Product-level anti-hallucination controls

The project context defines these controls:

1. Deterministic schema and Evidence ID validation.
2. A separate AI auditor for evidence-grounding checks.
3. UI-level invalid Evidence ID warnings.
4. Retention of rejected outputs and validation errors for auditability.
5. Disclosure of uncertainty and missing data.
6. No invented telemetry or Evidence IDs.
7. Exactly three ranked hypotheses.
8. Human approval and no autonomous remediation.

**Important:** The project context describes a triple-layer anti-hallucination design. The exact internal workflow nodes and AI-auditor failure handling should be documented from the current n8n workflow implementation, not inferred from this UI description.

---

## 9. Error Handling and Recovery

### 9.1 User-facing error categories

| Scenario | User-facing behaviour |
| --- | --- |
| Required environment variable missing | Main canvas is blocked by Missing Environment Configuration |
| Investigation rejected by validation | Return to Incident Selection and show normalized validation errors |
| Missing investigation ID | Stop result retrieval and show an error state |
| Missing or mismatched incident ID in output | Show ErrorState |
| No output row found after polling | HTTP 202 running response; frontend handles as a longer-running investigation |
| n8n timeout | HTTP 504; show a friendly longer-than-expected/service-busy message |
| Network or upstream service issue | HTTP 502 or mapped friendly service-unavailable message |
| Database, RLS or network retrieval failure | ErrorState with Retry and View Details |
| UI render exception | ErrorBoundary displays a Reset view recovery card |

### 9.2 Friendly error messaging

The frontend logs raw investigation errors to the browser console using `console.error('Investigation error:', raw)` and avoids exposing raw upstream payloads in the UI.

Typical friendly messages described by the implementation include:

- **The AI investigation couldn't be completed.**
- **The service may be busy or temporarily unavailable. Please try again shortly.**
- **The investigation is taking longer than expected.**
- **The AI service may be busy. Please try again shortly.**

### 9.3 Recovery controls

The Error State provides:

- **Retry** — allows the user to retry the investigation flow.
- **View Details** — allows the user to inspect available error details.

The root app and individual screens are wrapped with `ErrorBoundary` protection.

---

## 10. State Restoration

After a successful investigation transition, the application saves the following values to `sessionStorage`:

- `incident_id`
- `investigation_id`

The results screen auto-advances from Investigation Progress after an 800 ms delay. The stored identifiers support restoration after a page reload within the browser session.

Do not treat `sessionStorage` as the system of record; persisted Supabase rows remain authoritative.

---

## 11. Environment Configuration

Configure environment variables through local `.env` files for development and the relevant hosting provider's secret/environment settings for deployed environments.

| Variable | Runtime side | Purpose |
| --- | --- | --- |
| `VITE_SUPABASE_URL` | Client; also used by the described server polling fallback | Supabase project URL |
| `VITE_SUPABASE_ANON_KEY` | Client; also used by the described server polling fallback | Supabase anonymous key |
| `N8N_WEBHOOK_URL` | Server | n8n webhook endpoint used to trigger investigations |
| `SUPABASE_URL` | Server, optional override | Supabase URL used by the empty-body polling fallback |
| `SUPABASE_SERVICE_ROLE_KEY` | Server, optional override | Supabase key used by the empty-body polling fallback |
| `SUPABASE_ANON_KEY` | Server, optional alternative | Supabase key used by the empty-body polling fallback |

### Environment and secret-handling notes

- The `VITE_` prefix makes a variable available to the Vite client build. Do not place service-role secrets in `VITE_` variables.
- Keep `N8N_WEBHOOK_URL` server-side.
- Keep `SUPABASE_SERVICE_ROLE_KEY` server-side only.
- Configure separate values for local development and hosted environments.
- Do not commit `.env` files or secret values to GitHub.
- The application requires `VITE_SUPABASE_URL`, `VITE_SUPABASE_ANON_KEY`, and `N8N_WEBHOOK_URL` to pass the documented initial configuration check.

---

## 12. Source Code Reference

The following file references are based on the supplied Google AI Studio application description.

| File / module | Responsibility described |
| --- | --- |
| `src/App.tsx` | Main app flow, environment check, investigation trigger, output retrieval, error handling |
| `src/pages/IncidentSelection.jsx` | Incident selection |
| `src/pages/EmptyState.jsx` | Empty state |
| `src/pages/InvestigationProgress.jsx` | Investigation progress, elapsed timer and cancel control |
| `src/pages/InvestigationResults.jsx` | RCA Analysis, Evidence Overview and Validation Results |
| `src/pages/EvidenceDetails.jsx` | Evidence detail view |
| `src/pages/HumanReview.jsx` | Human review decision UI |
| `src/pages/RCAReport.jsx` | RCA report and export |
| `src/pages/ErrorState.jsx` | Investigation failure and recovery UI |
| `src/components/IncidentDetailsModal.jsx` | Incident metadata and raw telemetry modal |
| `src/components/ErrorBoundary.jsx` | UI crash protection |
| `src/services/incidentService.js` | Incident retrieval through `fetchIncidents()` |
| `src/services/evidenceService.js` | Canonical evidence retrieval |
| `src/services/investigationService.js` | Investigation output retrieval |
| `src/services/hypothesisUtils.js` | Hypothesis parsing and output validation |
| `src/services/reviewService.js` | Human review data operations |
| `src/services/validationDisplayUtils.js` | Validation finding display utilities |
| `server.ts` | Express server, n8n proxy, timeout and polling fallback |

---

## 13. Local Development and Build Commands

Run these commands from the project root.

```
npm run dev       # Start Express + Vite development server on port 3000
npm run lint      # TypeScript check (tsc --noEmit)
npm run build     # Create production Vite build in dist/
npm start         # Start server.ts
```

### Deployment targets

| Component | Target |
| --- | --- |
| Frontend | Vercel |
| Backend / Express service | Render |

The exact deployment settings, build commands, start commands, health checks, environment-variable mapping, CORS configuration and Vercel-to-Render API URL configuration should be maintained in a separate deployment document after confirming the live setup.

---

## 14. Quality and Acceptance Checklist

Use this checklist when reviewing a release or preparing a demo.

### Incident and investigation flow

- [ ]  
    
    Required environment configuration is present.
    
- [ ]  
    
    Incidents load from Supabase in descending `start_time` order.
    
- [ ]  
    
    Selecting an incident loads its canonical evidence.
    
- [ ]  
    
    Incident metadata and raw telemetry can be inspected.
    
- [ ]  
    
    Duplicate investigation triggers are guarded.
    
- [ ]  
    
    Investigation progress and cancellation controls are available.
    
- [ ]  
    
    Express forwards the correct `incident_id` to n8n.
    
- [ ]  
    
    Timeout, network error and empty-body polling paths are handled.
    
- [ ]  
    
    Retrieved output belongs to the selected incident.
    

### RCA and evidence

- [ ]  
    
    Exactly three ranked hypotheses are returned according to the product requirement.
    
- [ ]  
    
    Supporting and contradicting Evidence IDs are displayed distinctly.
    
- [ ]  
    
    Evidence IDs resolve to existing canonical evidence.
    
- [ ]  
    
    Uncertainty and limitations are visible.
    
- [ ]  
    
    The Rank #1 remediation plan is displayed as a recommendation only.
    
- [ ]  
    
    Evidence details and raw telemetry can be inspected.
    
- [ ]  
    
    Validation results and invalid Evidence ID warnings are visible.
    

### Human review and security

- [ ]  
    
    Accept is enabled only for the documented validation states.
    
- [ ]  
    
    `PASS_WITH_WARNINGS` requires reviewer acknowledgement.
    
- [ ]  
    
    Reject requires a non-empty comment.
    
- [ ]  
    
    Request More Evidence requires a non-empty comment.
    
- [ ]  
    
    Review decisions are persisted to `rca_reviews`.
    
- [ ]  
    
    Review outcome is visible in the RCA Report.
    
- [ ]  
    
    Supabase RLS policies are verified against the intended reviewer access model.
    
- [ ]  
    
    Service-role credentials are not exposed to the frontend.
    
- [ ]  
    
    No autonomous remediation path exists.
    

### Report, recovery and deployment

- [ ]  
    
    Summary, Evidence, Timeline and Actions report tabs work.
    
- [ ]  
    
    JSON, Markdown and Print/PDF exports work.
    
- [ ]  
    
    Error State offers Retry and View Details.
    
- [ ]  
    
    ErrorBoundary recovery is available.
    
- [ ]  
    
    Frontend and backend deployment configurations are verified.
    
- [ ]  
    
    Production environment variables and API connectivity are verified.
    

---

## 15. Known Implementation Notes and Items to Confirm

This document intentionally distinguishes supplied implementation facts from details that were not provided.

| Item | What is known | What still needs confirmation |
| --- | --- | --- |
| Human Review RLS | RLS is implemented for the Human Review module | Exact policy SQL, roles, ownership rules and read/write permissions |
| Reviewer identity | `reviewer_name` is currently set to `Ayswarya` | Whether this will be replaced with the authenticated user's identity |
| Vercel / Render topology | Frontend target is Vercel; backend target is Render | Actual routing, API base URL, CORS and deployment configuration |
| Cancel Run | A Cancel Run control is shown during progress | Whether cancellation aborts the browser request only or also stops the n8n workflow |
| AI auditor | Project context identifies a separate AI auditor | Exact workflow implementation and graceful-degradation behaviour |
| Hypothesis count | Product requirement is exactly three hypotheses | Confirm enforcement in the current workflow and validation layer |
| `diagnostic_next_steps` | The supplied description says the UI does not use this field | Whether the field is intentionally retained for future use |
| Authentication | Supabase client and RLS are used | Authentication provider, session lifecycle and role assignment details |

---

## 16. Product Summary

RootIQ Copilot turns pre-ingested incident and telemetry data into a structured, evidence-linked RCA investigation. It presents competing hypotheses, exposes supporting and contradictory evidence, shows validation findings and uncertainty, and records a human review decision.

**The system advises. The engineer decides. The software enforces the review boundary.**

No remediation is executed autonomously.<img width="574" height="3280" alt="mermaid-diagram" src="https://github.com/user-attachments/assets/f4296317-9e6e-44b7-bb95-8ab808675335" />
