# Groww Mutual Fund FAQ Assistant

Facts-only FAQ assistant for **HDFC Mutual Fund** schemes. Answers expense ratio,
exit load, minimum SIP, ELSS lock-in, riskometer, benchmark and statement-download
questions using **only 5 approved Groww pages**. Every answer carries exactly one
source link.

> **Facts-only. No investment advice.**

## Sources (the only pages this project may read)

| # | Page | URL |
|---|------|-----|
| 1 | AMC overview | https://groww.in/mutual-funds/amc/hdfc-mutual-funds |
| 2 | Large Cap | https://groww.in/mutual-funds/hdfc-large-cap-fund-direct-growth |
| 3 | Flexi Cap | https://groww.in/mutual-funds/hdfc-equity-fund-direct-growth |
| 4 | ELSS | https://groww.in/mutual-funds/hdfc-elss-tax-saver-fund-direct-plan-growth |
| 5 | Mid Cap | https://groww.in/mutual-funds/hdfc-mid-cap-fund-direct-growth |

Defined once, in `config/corpus.yaml`. Internal links are never followed.

## Quickstart

This machine has no Xcode CLT, so `make` itself doesn't run — use `./groww`
(same targets, plain `sh`). The `Makefile` stays for CI/other machines.

```bash
./groww install              # .venv (Python 3.12 via uv) + deps
# add GROQ_API_KEY to .env, then:
./groww check-model          # Phase 0 gate: verify GROQ_MODEL is live
./groww ingest               # Stage 1 + 2 + 3: snapshot, chunk, embed + upsert
./groww ingest --stage embed # re-embed only (cache skips unchanged chunks)
./groww ask "Exit load of HDFC Mid Cap Fund Direct Growth?"  # Stage 4 probe
./groww dev                  # http://localhost:8000/api/health
./groww test
./groww lint
```

## Layout

```
config/     corpus allowlist, settings, prompts
src/
  stages/   STAGE 1 loading · 2 chunking · 3 embedding · 4 retrieval · 5 generation
  guardrails/  PII, intent, output validators
  store/    ChromaDB helpers
  api/      FastAPI app
storage/    generated artifacts only (raw/, chunks/, chroma/, manifest.json,
              embeddings.cache.json, embedding.log, current_collection)
Data/       project docs (PRD, architecture, implementation plan)
tests/      unit per stage + golden answers
ui/         chat front-end (Phase 6)
scripts/    check_groq_model.py (Phase 0 gate)
```

## Status

| Phase | Stage | State |
|-------|-------|-------|
| 0 | Scaffold | **done** — all gates green, `GROQ_MODEL=qwen/qwen3.8-27b` verified live |
| 1 | Loading | **done** — 5/5 pages, facts extracted from `__NEXT_DATA__` |
| 2 | Chunking | **done** — 59 fact-first chunks; performance/holdings/directory excluded |
| 3 | Embedding | **done** — `all-MiniLM-L6-v2` (rev pinned), cosine Chroma, cached embeddings |
| 4 | Retrieval | **done** — deterministic intent/scheme filters, fallback ladder, golden set 21/21 |
| 5 | Generation | planned |
| 6 | UI | planned |
| 7 | Hardening | planned |

### Environment (this machine)

- No Xcode CLT ⇒ `make`, `git`, system `python3` are unavailable shims.
- Runtime provisioned with **uv**: `~/.local/bin/uv`, managed CPython 3.12.16, `.venv`.
- Use `./groww <cmd>` for every task.
- Phase 1 deps (httpx, trafilatura, bs4, lxml) installed. `sentence-transformers`
  and `chromadb` (+ torch) are installed at Phase 3 via `./groww install`.

Plan: `Data/Implementation.md` · Architecture: `Data/architecture.md` · PRD: `Data/PRD.md`

## Constraints

- Public sources only — the 5 URLs above, no blogs, no app back-ends.
- No PII accepted or stored (PAN, Aadhaar, account numbers, OTPs, emails, phones).
- No performance claims or returns comparisons — link to the scheme page instead.
- Answers ≤ 3 sentences, with `Last updated from sources: <date>`.
