# ChargerDoc

**Evidence-based EV after-sales triage for charger, EV distribution board, and isolator incidents.**

ChargerDoc is an ESUM Theme 2 competition prototype that turns uploaded equipment evidence into bounded troubleshooting guidance, customer support tickets, and staff-facing after-sales workflows. Its actual implementation combines a Next.js interface, FastAPI backend, Gemini-based image interpretation, deterministic organizer rules, and PostgreSQL-backed incident history.

## Problem and Product Workflow

A charger owner may not know whether a visible issue belongs to the charger, EV distribution board (EVDB), or isolator—or what evidence an after-sales team needs. ChargerDoc helps an operator:

1. Upload a charger, EVDB, or isolator photo, with an optional EV-app screenshot where relevant.
2. Interpret visible evidence with a vision-language model or an explicitly conservative fallback.
3. Map observations to the competition's deterministic Theme 2 troubleshooting rules.
4. Request missing proof, present bounded guidance, or route the incident to after-sales support.
5. Track support tickets, staff updates, simulated messaging, scheduling, and customer feedback.

**Repository-listed deployment:** [chargerdocs.vercel.app](https://chargerdocs.vercel.app/). Availability could not be independently verified during this repository review. If unavailable, use the [final demo runbook](docs/final_demo_runbook.md) and local setup instructions below.


The current product is Theme 2 only. Round 1 known-case retrieval, pgvector, KB gates, `issue_family`, and `resolver_tier` are archived under `_archive/round1/` and are not part of the live runtime.

## System Architecture

```text
Browser
  -> Vercel Next.js frontend
  -> Next.js API proxy routes
  -> FastAPI backend on Cloud Run or local Uvicorn
  -> Gemini VLM for image/app-screenshot perception
  -> deterministic Theme 2 rule mapper
  -> Neon/local Postgres for incidents, triage_audits, tickets, events, and feedback
  -> Google Cloud Storage or local disk for uploaded evidence
```

Live triage path:

```text
upload/demo input
-> Theme 2 perception
-> optional EV app screenshot parsing
-> organizer rule mapping
-> proof/follow-up prompts
-> customer guidance or after-sales routing
-> audit/history
```

Ticketing path:

```text
/login role selection
-> /customer/new-ticket customer and charger context
-> existing Theme 2 upload/triage
-> support ticket RXT-YYYYMMDD-XXXX
-> /customer/tickets/[ticketId] tracker
-> /staff/dashboard queue
-> status updates, assisted scheduling, WhatsApp-style simulation, feedback
```

## Current Features

- Charger, EVDB, and isolator evidence classification.
- Optional EV app screenshot upload for charger red/blinking-red cases.
- VLM extraction of visible charger serial number, brand/model, EVDB specs, isolator state, app status text, and object bounding boxes.
- Conservative fallback behavior when Gemini is unavailable.
- Organizer outputs: `input_component`, `observation_result`, `fault_type_v2`, `recipient_type`, optional `assigned_team_id`, action message, confidence, proof prompts, and evidence notes.
- Component-specific result display: charger identity, EVDB MCB/RCCB evidence, or isolator switch state.
- Role-based demo portal at `/login`.
- Customer ticket submission, tracker, appointment display, WhatsApp-style simulated updates, and feedback after resolution.
- Staff ticket queue, filtering, ticket detail, status controls, internal activity timeline, scheduling, and WhatsApp preview.
- Support ticket persistence with `tickets`, `ticket_events`, and `ticket_feedback` tables.
- Bounding boxes are rendered against the actual object-contained image rectangle for better alignment across aspect ratios.
- Dataset manifest, evaluation, pseudo-label, quarantine, video-frame, and unseen-image utility scripts.

## Repository Layout

- `backend/` - FastAPI app, Theme 2 perception, rule mapping, storage, persistence, and tests.
- `frontend/` - Next.js landing page and dashboard flow.
- `data/round2/` - Theme 2 rules, manifest/evaluation metadata, quarantine metadata, and summaries. Raw images stay ignored.
- `data/demo/` - text/demo scenarios.
- `scripts/` - dataset, evaluation, pseudo-label, smoke-test, and validation utilities.
- `docs/` - current architecture, contract, deployment, evaluation, demo, and report docs.
- `_archive/round1/` - archived Round 1 code/data/docs for reference only.

## Local Setup

Create `backend/.env`:

```env
DATABASE_URL=postgresql://omnitriage:omnitriage@localhost:5432/omnitriage
GEMINI_API_KEY=your_key_here
GEMINI_MODEL=gemini-3-flash-preview
STORAGE_BACKEND=local
UPLOAD_ROOT=uploads
```

Create `frontend/.env.local`:

```env
NEXT_PUBLIC_API_BASE_URL=http://127.0.0.1:8001
API_BASE_URL=http://127.0.0.1:8001
NEXT_PUBLIC_GOOGLE_MAPS_BROWSER_KEY=your_browser_restricted_key
GOOGLE_MAPS_SERVER_KEY=your_server_restricted_key
```

Google address assistance requires these Google Cloud APIs:

- Maps JavaScript API
- Places API
- Geocoding API

Use `NEXT_PUBLIC_GOOGLE_MAPS_BROWSER_KEY` only for browser Places Autocomplete, and keep `GOOGLE_MAPS_SERVER_KEY` server-only for reverse geocoding.

Start local Postgres if needed:

```powershell
docker run --name rex-postgres `
  -e POSTGRES_USER=omnitriage `
  -e POSTGRES_PASSWORD=omnitriage `
  -e POSTGRES_DB=omnitriage `
  -p 5432:5432 `
  -d postgres:16
```

If it already exists:

```powershell
docker start rex-postgres
```

Install and run the backend:

```powershell
py -3 -m venv backend\.venv
cd backend
.\.venv\Scripts\python.exe -m pip install -e .[dev]
.\run-backend.ps1
```

Health check:

```powershell
Invoke-RestMethod http://127.0.0.1:8001/api/v1/health
```

Install and run the frontend:

```powershell
cd frontend
npm.cmd install
.\run-frontend.ps1
```

Open:

- `http://localhost:3000/`
- `http://localhost:3000/login`
- `http://localhost:3000/upload`
- `http://localhost:3000/history`

## Web Interface Test Flow

Ticket flow:

1. Open `/login`.
2. Continue as Customer.
3. Create a ticket from `/customer/new-ticket`.
4. Confirm `/customer/tickets/[ticketId]` shows status, next action, evidence, timeline, and WhatsApp-style update.
5. Open `/staff/dashboard`, filter the queue, and open the ticket.
6. Update status or schedule a visit and confirm the customer tracker reflects it.

Classic triage flow:

1. Open `/upload`.
2. Upload a charger, EVDB, or isolator image.
3. Confirm `/result` shows `Organizer Required Output`.
4. For charger red-light evidence, optionally upload an EV app screenshot from the result page.
5. Confirm bounding boxes highlight the detected evidence object when available.
6. Continue to `/guidance` for customer cases or `/escalation` for after-sales cases.

If the result shows `Vision model unavailable; using fallback interpretation`, confirm `GEMINI_API_KEY` is configured and restart the backend.

## Validation Commands

```powershell
cd backend
py -m pytest -q
py -m pyright -p pyrightconfig.json
```

```powershell
cd frontend
npm.cmd run build
```

Dataset/evaluation utilities:

```powershell
py scripts\build_round2_manifest.py --write-summary
py scripts\check_round2_eval_coverage.py
py scripts\evaluate_round2_cases.py --mode weak-label-sanity --show-failures
py scripts\evaluate_round2_cases.py --mode blind-image-eval --show-failures
py scripts\run_unseen_external_smoke.py
.\scripts\run_final_validation.ps1
```

Use `weak-label-sanity` only for pipeline regression checks. Use Gemini-enabled `blind-image-eval` for image-evaluation-like language. Raw images and generated reports stay local.

## Deployment

Frontend deploys on Vercel from `frontend/`.

Backend deploys on Cloud Run from the repo root.

Current infrastructure intentionally keeps the original Cloud Run service and bucket names for safety. Product/UI/docs copy should say `ChargerDoc`, but deployment commands should continue using:

- Cloud Run service: `rexharge-backend`
- Project: `rexharge-experiment`
- Upload bucket: `rexharge-uploads-rexharge-experiment`

```cmd
gcloud run deploy rexharge-backend ^
  --source . ^
  --region us-central1 ^
  --allow-unauthenticated ^
  --memory 512Mi ^
  --cpu 1 ^
  --min-instances 0 ^
  --max-instances 2 ^
  --timeout 120
```

Cloud Run should use:

```env
DATABASE_URL=postgresql://...
GEMINI_API_KEY=...
GEMINI_MODEL=gemini-3-flash-preview
STORAGE_BACKEND=gcs
GCS_BUCKET=rexharge-uploads-rexharge-experiment
GCS_UPLOAD_PREFIX=incidents
```

Get the Cloud Run URL:

```cmd
gcloud run services describe rexharge-backend --region us-central1 --format="value(status.url)"
```

Set that URL in Vercel:

```env
NEXT_PUBLIC_API_BASE_URL=https://YOUR-CLOUD-RUN-URL
API_BASE_URL=https://YOUR-CLOUD-RUN-URL
```

## Dataset Policy

Do not commit raw Dataset 2 images/videos, generated pseudo-label JSONL, eval reports, uploaded evidence, or extracted video frames.

Tracked dataset artifacts are limited to:

- `data/round2/theme2_rules.json`
- `data/round2/manifest.csv`
- `data/round2/manifest_summary.json`
- `data/round2/evaluation_cases.json`
- `data/round2/manual_review_cases.json`
- `data/round2/pseudo_label_summary.json`

Quarantined cases remain in `manual_review_cases.json` until human-reviewed fields are filled and promoted.

## Evaluation Boundaries and Known Limitations

- The committed evaluation baseline contains 21 cases, as documented in the [evaluation methodology](docs/round2_evaluation_methodology.md).
- Weak-label sanity checks are pipeline regression checks; they are not valid visual-accuracy measurements.
- Blind-image evaluation requires a configured Gemini provider. Fallback-only behavior does not establish visual accuracy.
- EVDB coverage is incomplete, clean isolator-image cases are missing, and charger serial/brand OCR ground truth has not been fully human-verified.
- Ticket scheduling and WhatsApp-style updates are explicitly simulated product flows, not evidence of a deployed commercial support operation.
- Raw competition images, uploaded user evidence, pseudo-label outputs, and generated evaluation reports are intentionally excluded from Git.
- Infrastructure names retained for deployment continuity are not a final repository-renaming or branding decision.

## Attribution and Project Context

ChargerDoc was developed for a team competition. Repository history identifies `prowestjonny88` as the primary implementation contributor while preserving collaborator contributions and the original project context. This README describes the implemented system and bounded evaluation evidence; it does not claim sole team ownership or commercial outcomes.

## Important Docs

- [Runtime contract](docs/theme2_runtime_contract.md)
- [Deployment guide](docs/deployment_cloudrun_vercel.md)
- [Evaluation methodology](docs/round2_evaluation_methodology.md)
- [Final demo runbook](docs/final_demo_runbook.md)
- [Final report metrics template](docs/final_report_metrics_template.md)
