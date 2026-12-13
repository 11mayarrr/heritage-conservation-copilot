**English** | **[العربية](README.ar.md)**

# Heritage Conservation Copilot

An AI-assisted workflow for inspecting and documenting damage to historic mud-brick (adobe) walls, built for the At-Turaif district in Diriyah, Saudi Arabia. **The agent proposes; the conservation specialist decides.**

![CI](https://github.com/11mayarrr/heritage-conservation-copilot/actions/workflows/ci.yml/badge.svg)
![Python](https://img.shields.io/badge/Python-3.11%2B-blue)
![FastAPI](https://img.shields.io/badge/FastAPI-backend-009688)
![React](https://img.shields.io/badge/React-TypeScript-61dafb)

> **Status: working prototype (MVP).** The default damage detector uses classical image processing (OpenCV), not a model trained on real At-Turaif walls. Its accuracy has not been measured and its confidence scores are uncalibrated estimates. The knowledge base is a draft that has not been reviewed by a specialist. Do not use it for any field intervention without specialist approval.

| Dashboard | Damage map editor |
|---|---|
| ![Dashboard](docs/screenshots/dashboard.jpg) | ![Damage map editor](docs/screenshots/atlas-editor.jpg) |
| **Temporal comparison** | **Report** |
| ![Temporal comparison](docs/screenshots/temporal-comparison.jpg) | ![Report](docs/screenshots/report.jpg) |

*Screenshots use synthetic images, not real walls.*

## What it does

The system follows a ten-step inspection workflow taken from a heritage-conservation design challenge (slides in `docs/challenge/`).

| Step | Implementation |
|---|---|
| 1. Image quality check | Sharpness (Laplacian), brightness, overexposure, minimum resolution. Rejected images are not stored; the user is asked to retake the photo. |
| 2. Face anonymization | YuNet detector with a Haar fallback, applied **before** any analysis or storage. The original is never kept. Manual masking is available in the editor. |
| 3. Damage detection | Swappable detector: `heuristic` (cracks and dark areas, flagged "unconfirmed"), `mock` (fixed demo regions), `synthetic_model` (trained on generated images only), or `model` (your own trained weights). |
| 4. Confidence | Every region carries a score and its source, plus "low confidence" and "needs field inspection" flags. |
| 5. Treatment suggestions | Retrieved from a **closed library** (`knowledge_base/*.json`) with source, page and a verbatim excerpt. No treatment is suggested for unconfirmed damage. |
| 6. Materials and tools | Linked to each region, editable, and aggregated into a per-location list. |
| 7. Unified damage map | Fixed color key and a per-wall reference grid, exportable as PNG. |
| 8. Specialist review | Edit region boundaries, change type, confidence and priority, delete, add manually, annotate. |
| 9. Approval | Approve a region or a whole inspection. Any later edit automatically revokes approval. |
| 10. Outputs | Printable standalone HTML report and a full audit log (who, when, old and new value, reason). |

**Temporal comparison:** ORB + RANSAC alignment with lighting normalization (CLAHE), then region-level comparison (new / grown / unchanged / not visible). Raw pixel changes are shown only as low-confidence candidates.

**Click-to-segment:** an optional SAM 2 integration (with an OpenCV GrabCut fallback) lets the specialist click inside a damaged area to outline it. The tool draws boundaries only; it never decides the damage type.

## Architecture

```
backend/app/
  api/          FastAPI routes (walls, inspections, regions, comparisons, knowledge, audit)
  agents/       LangGraph workflow and provisional priority rules
  vision/       quality checks, detectors, segmenters, registration, change detection, rendering
  privacy/      face anonymizer (YuNet + Haar)
  rag/          closed-library retrieval with citations
  reports/      HTML report generator
  services/     inspections, comparisons, audit, storage, grids, auth, Excel/GeoJSON export
  database/     SQLAlchemy models and sessions
  evaluation/   Precision / Recall / F1 / IoU
frontend/src/   React + TypeScript + Konva (RTL Arabic UI)
knowledge_base/ sources, treatments, damage glossary (draft)
scripts/        dataset generation, training, evaluation, demo tooling
tests/          pytest suite
```

**Stack:** Python, FastAPI, SQLAlchemy (SQLite or PostgreSQL), LangGraph, OpenCV, React 19, TypeScript, Vite, Konva, Docker Compose, GitHub Actions.

## Getting started

### Local development

```bash
# Backend (Python 3.11+)
pip install -r requirements.txt
cd backend && python -m uvicorn app.main:app --reload --port 8000

# Frontend (Node 20+), in another terminal
cd frontend && npm install && npm run dev
# open http://localhost:5173
```

Copy `.env.example` to `.env` to configure the backend (all variables start with `HCC_`). The first time, create a user: `python scripts/manage_users.py create`. The *assistant* role uploads and edits; only the *specialist* role can approve.

To demo every color in the damage key, run with `HCC_DETECTOR=mock`.

### Docker (PostgreSQL)

```bash
docker compose up -d --build
# UI: http://localhost:8080   API docs: http://localhost:8000/docs
docker compose down      # add -v to also delete the database and images
```

### Sample images

```bash
python scripts/make_synthetic_samples.py   # writes sample_data/synthetic/
```

These are **synthetic** images for exercising the workflow, not real walls.

## Testing

```bash
python -m pytest -q tests                  # backend: vision, privacy, knowledge base, API, metrics, grids
cd frontend && npm test && npm run build  # frontend tests and type-checked build
```

CI (`.github/workflows/ci.yml`) runs the backend suite on SQLite and PostgreSQL 16, the frontend tests and build, and an end-to-end smoke test against the full Docker Compose stack.

The tests include behavior checks that matter for a safety-sensitive tool: blurry and dark photos are rejected, no treatment is invented for unconfirmed damage, sources without a page number or excerpt are refused, editing an approved case revokes its approval, and alignment fails explicitly on unrelated images.

## From prototype to real model

1. Collect real photos, correct the regions and have specialists approve them.
2. Export approved polygons in COCO format with `scripts/export_annotations.py`.
3. Train a segmentation model and enable it with `HCC_DETECTOR=model HCC_MODEL_WEIGHTS=...`.
4. Run `scripts/evaluate.py` to compare agent suggestions with specialist decisions (Precision, Recall, F1, IoU per damage type). No accuracy figures are shown in the product before this evaluation exists.

## Known limitations

- The prototype detector does not classify paint loss, missing sections or edge erosion; these are added manually.
- It can confuse cracks with joints, ornament and shadows. It may also flag people in the frame as "unconfirmed damage" (the reviewer deletes them).
- Face detection was tested on composite images only; manual masking remains necessary.
- The knowledge base draws on a 1978 US National Park Service brief on adobe buildings and a conservation manual for At-Turaif. It is not specific to Najdi architecture, and every entry is marked unapproved.
- Per-wall grids divide the *photo*, not the wall itself, so locations are only comparable if the wall is photographed in full from the same position. Area in m² is an estimate that does not correct for perspective.
- The UI is Arabic-only (RTL) and runs locally; nothing is sent to cloud services.
- Accounts: no admin page, no password recovery, cookies are not `Secure` unless `HCC_COOKIE_SECURE=true` behind HTTPS.

## Sources

- U.S. National Park Service, *Preservation Brief 5: Preservation of Historic Adobe Buildings* (Tiller & Look, 1978), public domain.
- Lord Cultural Resources, *Atturaif Living Museum Conservation Manual* (2008), Annex A of the UNESCO nomination file, document 168965 (<https://whc.unesco.org/document/168965>). Copyrighted; summarized with section references and not reviewed by a specialist.

## Documentation

- [`docs/PROJECT_PLAN.md`](docs/PROJECT_PLAN.md): project plan and handoff log (Arabic)
- [`docs/CAPTURE_PROTOCOL.md`](docs/CAPTURE_PROTOCOL.md): field photography protocol (draft)
- [`docs/DATASETS.md`](docs/DATASETS.md): dataset notes
- [`docs/DEMO_SCRIPT.md`](docs/DEMO_SCRIPT.md): demo walkthrough

## License

No license has been specified yet. Until one is added, all rights are reserved by the authors.
