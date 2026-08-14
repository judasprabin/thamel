# thamel — Design Spec

**Status:** Design approved — ready for implementation planning
**Date:** 2026-08-14
**Author:** Prabin Karki, via brainstorming session with Claude

---

## 1. Why this exists

When saathi's product architecture split into separate frontend (`lukla`) and landscape-data (`koshi`) repos, saathi's own originally-planned backend — F1 Tracker, F2 Calculator, F3 Checklist, F4a Explainer, and the BFF to manaslu for F4b — needed a new home too, since saathi itself became pure documentation with no code at all. It couldn't fold into koshi (deliberately no end-user identity, and this data is personal) or manaslu (scope protected as scan+fill only throughout this project) or lukla (would mix Node/TypeScript backend logic into the one repo that's supposed to be pure frontend, breaking the Python-for-backends consistency manaslu/koshi/bato all hold). So: its own repo, its own service, same headless shape as koshi and manaslu.

## 2. What thamel is not

- Not public data (contrast koshi — this is the resource server, koshi is deliberately not).
- Not a UI.
- Not a reimplementation of manaslu's scan/extract/vault/fill pipeline — F4b is a thin BFF that forwards to manaslu, nothing more.
- Not an advice or eligibility service — same non-negotiable regulatory posture as every other service in this project.

## 3. Scope: F1, F2, F3, F4a, F4b-BFF

### F1 — Visa Tracker
CRUD for a user's tracked visas (subclass, dates, conditions), reminder scheduling. Deterministic — a countdown is arithmetic, not a model call. Content/behavior reference: `saathi/docs/BUILD-SCHEDULE.md` Phase 3, `saathi/docs/architecture/ui-ux-flows.md` §4.

### F2 — Points Calculator
Deterministic rules engine over the ~12 GSM points criteria (age, English, employment, education, etc.), save/load of past calculations. No LLM — correctness over flexibility, same reasoning as manaslu's fill-only design for anything that must be right every time. Reference: `BUILD-SCHEDULE.md` Phase 2.

### F3 — Document Checklist
Branching decision-tree logic over cited checklist content, per visa type. Deterministic, no LLM. Reference: `BUILD-SCHEDULE.md` Phase 1.

### F4a — Form Explainer (RAG)
pgvector + Voyage AI embeddings over an ingested knowledge base (Home Affairs pages, via the same AU Visa Source Registry crawler koshi also consumes, but chunked/embedded for retrieval here rather than parsed into structured numeric facts as koshi does — same source, different extraction purpose). Claude generates the explanation, grounded in retrieved chunks, every answer cited. Reference: saathi's original `docs/architecture/f4-manaslu-integration.md` §"F4a — knowledge-service / RAG."

### F4b — Scan & Fill (BFF only)
Forwards session creation, messages, and confirmations to manaslu's `/v1` API. Holds the Cloud Run IAM service identity proving thamel's own identity to manaslu, and forwards the end-user's JWT unmodified — the two-token pattern manaslu's own auth doc already specifies (`manaslu/docs/architecture/07-auth-identity.md`). thamel never touches document content or extraction logic.

## 4. Data model

Cloud SQL Postgres + pgvector, sharing an instance with saathi/manaslu/koshi (separate database — same cost lever as koshi):

- **`visas`** — user's tracked visas: `uid`, subclass, grant/expiry dates, conditions.
- **`checklist_sessions`** — user's generated checklists: `uid`, visa type, branching answers, item-completion state.
- **`points_results`** — saved calculator runs: `uid`, answers, computed score, timestamp.
- **`knowledge_chunks`** — F4a's RAG corpus: chunked text, embedding vector, source_url, retrieved_at, last_verified.
- **`audit_log`** — append-only, every write action: who/what/when.

Every user-scoped table carries `uid` and is queried with `owner_uid` scoping on every request — no cross-user access, ever, same discipline manaslu's own data layer holds.

## 5. Auth

Resource server, same model as manaslu: verifies the forwarded GCP Identity Platform JWT on every request, extracts `uid`, scopes every query to it. No sign-in flow lives here — that's Identity Platform + lukla's NextAuth.js integration. Two-token pattern for the F4b BFF specifically: a Cloud Run IAM ID token proving thamel's own service identity to manaslu, plus the forwarded end-user JWT.

## 6. API

OpenAPI-first, generated TypeScript client for lukla — same discipline as koshi and manaslu.

```
GET/POST/PATCH/DELETE /v1/tracker/visas
POST                   /v1/calculator/compute
GET/POST               /v1/calculator/results
POST                   /v1/checklist/sessions
GET                    /v1/checklist/sessions/{id}
POST                   /v1/explain/field                 # F4a RAG
POST                   /v1/forms/sessions                # F4b BFF → manaslu
POST                   /v1/forms/sessions/{id}/messages   # F4b BFF → manaslu, SSE passthrough
POST                   /v1/forms/sessions/{id}/confirmations  # F4b BFF → manaslu
GET                    /v1/openapi.json
GET                    /v1/healthz
```

## 7. Tech stack

Python 3.11+, FastAPI, SQLAlchemy 2.0 + Alembic, Cloud SQL Postgres + pgvector, Voyage AI (embeddings), Anthropic SDK (Claude, F4a generation), pytest. Deploy: Cloud Run, GitHub Actions + WIF, Terraform in `karki-labs-infra` — same pattern as every other service in this project (not GKE, not Cloud Build).

## 8. Regulatory posture (inherited, non-negotiable)

F2 and F3 are deterministic — zero LLM involvement in anything that computes a score or generates a checklist. F4a's explanations are always grounded and cited — never a bare model answer with no source. Nothing in this service assesses eligibility, recommends a pathway, or gives migration advice; any circumstance-dependent question gets the standard MARN-agent handoff line, server-appended, not left to the model to remember.

## 9. Relationship to existing saathi plans

`saathi/docs/BUILD-SCHEDULE.md` phases 1 (F3), 2 (F2), 3 (F1), and 4a (F4a knowledge service) are the direct content/task reference for this repo's first implementation plan — the work described there didn't change, only which repo it's built in. `saathi/docs/architecture/f4-manaslu-integration.md` is the direct reference for the F4b BFF's contract.

## 10. Open questions

- Whether F1/F2/F3 launch as one implementation plan or three smaller ones (leaning toward three, matching the "one vertical slice at a time" discipline the koshi/lukla occupation-slice plan already established).
- Exact Cloud SQL instance-sharing/Terraform work — not yet written, same open item as koshi's spec §11 flags.
- Knowledge-base ingestion scheduling for F4a (daily, matching the crawler's cadence, or triggered off the same change-detection signal koshi's extraction pipeline uses) — not yet decided; likely the same trigger, worth confirming during implementation rather than assuming.

## 11. Success criteria

Faithful to this spec if: F2 and F3 never make an LLM call; every F4a explanation carries a source citation; the F4b BFF never stores or processes document content itself, only forwards; every table query is scoped to `owner_uid`; and the two-token pattern to manaslu (service identity + forwarded user JWT) matches manaslu's own auth doc exactly, not an approximation of it.
