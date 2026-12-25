# Professional AI Video Generator Agent — V1 Architecture

## Project status

V1 is an orchestration layer built alongside the upstream `fframes` Rust workspace. It does not rewrite or fork the upstream renderer internals. It calls a local `cargo-fframes` project or an explicitly configured renderer command, then validates the resulting MP4.

## Product goal

Turn ordered SVG artwork, optional Adobe Illustrator exports, slide-by-slide animation direction, and optional narration into a complete, editable, validated MP4 production. Preserve inputs and project state so revisions can target individual scenes.

## V1 decisions

- Repository: `rachhanaresh-Ai/fframes`
- Working branch: `feature/video-agent-v1`
- Rendering mode: hybrid orchestration — fframes/Rust for deterministic frame rendering; FFmpeg for media inspection, muxing, and validation; optional browser/Three.js tooling is an extension point, not assumed to be installed.
- API: Python 3.11+, FastAPI, Pydantic settings.
- Job model: local persistent workspace with a SQLite job ledger in V1; storage interface is designed to permit object storage later.
- Uploads: SVG, AI, PDF, PNG/JPEG, and audio are accepted by policy only after validation; native AI conversion is an adapter and must report unsupported conversion rather than silently flattening or pretending to preserve layers.
- Output target: 1920×1080, 16:9, 30 FPS, MP4/H.264; AAC when narration exists.
- Revisions: immutable versioned exports and per-scene configuration snapshots.
- Safety: no execution of arbitrary user-supplied shell commands; renderer invocation uses a configured executable and controlled arguments.

## Architecture

```
Client / UI
   |
   | multipart upload + project instructions
   v
FastAPI orchestration API
   |-- Projects & asset validation
   |-- Job state machine (queued -> validating -> planning -> rendering -> muxing -> QC -> completed/failed)
   |-- Persistent job ledger + versioned workspace
   |-- Renderer adapter
   |      |-- fframes project scaffold / configured command
   |      |-- deterministic render invocation
   |      '-- FFmpeg probe, encode/mux and decode validation
   '-- Download API (MP4 + project manifest + logs)
```

## Proposed repository layout

- `video-agent/backend/`: FastAPI app, configuration, domain models, job store, storage, renderer and FFmpeg adapters.
- `video-agent/frontend/`: V1 UI shell (next implementation slice).
- `video-agent/docs/`: architecture, API contract and operational notes.
- `video-agent/tests/`: unit tests and adapter contract tests.
- `video-agent/examples/`: sample project manifest and SVG inputs.

## Job lifecycle

1. Create a project and upload ordered assets.
2. Validate file size, extension, MIME/signature where feasible, SVG XML safety, and narration metadata.
3. Store a manifest containing source file hashes and ordering.
4. Create an animation plan. The plan distinguishes user-specified timings from inferred recommendations.
5. Generate or update a renderer project through an adapter.
6. Render a full timeline, not merely a preview.
7. Probe and validate output dimensions, frame rate, codec, duration, and decodability.
8. Publish a new immutable version only after validation succeeds.
9. For revisions, patch the requested scene settings and preserve unaffected source assets and prior exports.

## API outline

- `GET /health`: service and dependency readiness.
- `POST /api/v1/projects`: create a project.
- `GET /api/v1/projects/{project_id}`: project and asset metadata.
- `POST /api/v1/projects/{project_id}/assets`: upload one asset.
- `POST /api/v1/projects/{project_id}/jobs`: queue a render job.
- `GET /api/v1/jobs/{job_id}`: state and progress.
- `GET /api/v1/jobs/{job_id}/manifest`: production manifest.
- `GET /api/v1/jobs/{job_id}/output`: validated MP4 download.
- `POST /api/v1/projects/{project_id}/revisions`: create a targeted revision record.

## Quality gates

- Never report a render as complete without a produced file and successful media probe/decode.
- Do not invent word-level narration timings. Use measured transcription alignment when available; otherwise mark timing as approximate.
- Do not claim native `.ai` layer preservation unless the selected converter proves it.
- Keep previous final versions; do not overwrite approved exports.
- Keep source assets, editable renderer project, manifest, and validation report together.

## V1 scope boundary

This first scaffold delivers the backend API contract, persistent job/project models, safe upload handling, and renderer/FFmpeg adapter interfaces. Full rendering execution, worker queue, frontend, cloud storage, and native Illustrator conversion are subsequent milestones and must be tested before being described as production-ready.
