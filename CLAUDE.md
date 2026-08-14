# CLAUDE.md

This file provides guidance to Claude Code when working with code in this repository.

## Repo state

Design-only as of 2026-08-14 — no application code yet. The source of truth is
`docs/superpowers/specs/2026-08-14-thamel-design.md`; read it before making
architectural decisions or writing code. An implementation plan
(`docs/superpowers/plans/`) follows once the spec is reviewed and approved —
check whether one exists before improvising.

## What thamel is

The personal-data backend for Saathi: F1 Visa Tracker, F2 Points Calculator,
F3 Document Checklist, F4a Form Explainer (RAG), and the BFF that forwards
F4b (Scan & Fill) requests to `manaslu`. Split out of saathi's own originally-
planned `api/` (see `saathi/docs/BUILD-SCHEDULE.md` phases 1–3 and 4a, and
`saathi/ARCHITECTURE.md` — both still the content/behavior reference even
though saathi itself no longer holds any code) once saathi's frontend and
backend were both split into their own repos (`lukla` and this one,
alongside the earlier `koshi` split).

## The auth model — this is the one that needs identity, unlike koshi

thamel **is** a resource server: it verifies the end-user's GCP Identity
Platform JWT (forwarded by `lukla`) on every request, same model as
`manaslu`. This is deliberately different from `koshi` (no end-user identity
at all) — the two services exist because their data has genuinely different
privacy shapes: koshi's is public and identical for everyone, thamel's is
per-user (a person's own tracked visas, saved checklist, calculator
results). Don't blur this — if a new endpoint doesn't need to know whose
data it is, it probably belongs in koshi, not here.

## F4b — thin BFF, not a reimplementation

thamel forwards Scan & Fill requests to `manaslu` — it does not
re-implement any part of manaslu's scan/extract/vault/fill pipeline. See
`manaslu/docs/architecture/06-service-api.md` for the API contract it's
forwarding to, and `manaslu/docs/architecture/07-auth-identity.md` for the
two-token pattern (Cloud Run IAM proving thamel's own identity + the
forwarded end-user JWT) this BFF must implement correctly.

## Non-negotiable regulatory posture (inherited from Saathi)

F2's points engine and F3's checklist logic are deterministic — no LLM,
same reasoning as manaslu's fill-only design (correctness over flexibility
for anything that must be right every time). F4a's explanations are
RAG-grounded and cited — every generated explanation traces to a source
document, never a bare LLM answer. Nothing here ever assesses eligibility,
recommends a pathway, or gives advice — describes and calculates only.

## Related repos

- `lukla` — the only consumer of this API (separate repo, separate deploy).
- `koshi` — sibling headless service, public landscape data, no end-user identity (contrast above).
- `manaslu` — reached only through this service's F4b BFF.
- `saathi` — docs/specs/research only; `BUILD-SCHEDULE.md` and `ui-ux-flows.md` are the content reference for F1–F4a.
- `karki-labs-infra` — Terraform, GCP projects, shared CI/CD pattern (GitHub Actions + WIF, Cloud Run — not GKE, not Cloud Build).
