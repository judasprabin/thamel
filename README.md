# thamel — Saathi's personal-data backend

**A headless backend service.** thamel is where F1 (Visa Tracker), F2 (Points
Calculator), F3 (Document Checklist), and F4a (Form Explainer, RAG-grounded)
live — plus the BFF that forwards F4b (Scan & Fill) calls to manaslu. No UI.
Named for Kathmandu's trekking-gear district: the practical toolkit a
traveller stocks up on before the journey, which is exactly this service's
job — tracker, calculator, checklist, explainer.

**Product boundary:** informational and deterministic where it can be (F2's
points engine, F3's checklist logic — no LLM), grounded and cited where it
must generate text (F4a's explanations). Never assesses eligibility,
recommends a pathway, or gives migration advice — same regulatory posture as
every other service in this project.

## Consumers

```
lukla (frontend, separate repo) ──JWT forwarded──► thamel /v1 ──► personal data
                                                       │
                                                       └──BFF──► manaslu /v1 (F4b only)
```

Unlike koshi, thamel **is** a resource server — it verifies the end-user's
GCP Identity Platform JWT on every request, the same model manaslu already
uses, because this data (a person's tracked visas, saved checklists,
calculator results) is personal.

## Architecture

| Layer | Choice |
|-------|--------|
| F1/F2/F3 | Deterministic CRUD + rules engines — no LLM |
| F4a | RAG: pgvector + Voyage embeddings, Claude for grounded, cited explanations |
| F4b | Thin BFF — forwards session/messages/confirmations to manaslu, forwards the end-user JWT, never re-implements scan/fill logic |
| Backend | FastAPI, Python 3.11+ |
| Data | Cloud SQL Postgres + pgvector (shares an instance with saathi/manaslu/koshi, separate database) |
| Auth | Resource server — verifies forwarded Identity Platform JWT, same model as manaslu |
| Deploy | Cloud Run · GitHub Actions (WIF) · Terraform in `karki-labs-infra` |

See [docs/superpowers/specs/](docs/superpowers/specs/) for the full design.

## Related repos

- `lukla` — the only consumer of this API.
- `koshi` — sibling headless service, different domain (public landscape data, no end-user identity).
- `manaslu` — reached only via this service's F4b BFF, never called directly by lukla.
- `saathi` — docs/specs/research only; PRD, `BUILD-SCHEDULE.md`, and `ui-ux-flows.md` are the content/behavior reference for F1–F4a.
- `karki-labs-infra` — Terraform, GCP projects.
