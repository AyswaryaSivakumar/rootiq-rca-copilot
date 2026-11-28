# n8n Workflows

Place exported n8n workflow JSON files in `n8n/workflows/` (for example, `rca-workflow.json` and `validation-workflow.json`).

## Webhook Integration Contract

- **Trigger:** `frontend/server.ts` forwards `POST /api/investigate` requests with `{ "incident_id": "<id>" }` to the URL configured in `N8N_WEBHOOK_URL` (180s timeout).
- **Expected Synchronous Response:** JSON (optionally wrapped in `json`/`data`/`output`/`body` or array) containing:
  - `investigation_id`: UUID string saved in Supabase `investigation_outputs`
  - `validation_status` (optional)
  - Or, on validation rejection: `investigation_status: "rejected"` and `errors`
- **Asynchronous / Empty-Body Fallback:** If n8n responds with HTTP `200` and an empty body, `server.ts` polls Supabase `investigation_outputs` for that `incident_id` (`created_at >= requestStartedAt`) every 5s for up to 30s (`6` attempts), returning `202 { "status": "running" }` if no row appears in time.
- **Database Writes:** Workflows are responsible for writing records to `investigation_outputs` and `validation_errors` in Supabase.
