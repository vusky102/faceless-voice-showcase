![Faceless Voice engineering case study](assets/faceless-banner.svg)

# Faceless Voice | Local-first video production

**Durable workflows · AI-assisted media · Apple Silicon**

[Engineering portfolio](https://vusky102.github.io/) · [LinkedIn](https://www.linkedin.com/in/lucasvu102/)

## Overview

Faceless Voice is a local-first production workspace designed to turn a content brief into a reviewable video draft. It supports English and Vietnamese and organizes expensive media operations into inspectable, resumable stages.

The engineering problem is not just generating media. It is coordinating long-running tasks, preserving approved work, controlling memory pressure, and giving the operator meaningful review points.

## Production workflow

```mermaid
flowchart TD
    A[Brief and narration] --> B[Voice generation]
    B --> C[Transcript and timing]
    C --> D[Storyboard and media]
    D --> E[Render]
    E --> F[Reviewable video draft]
```

The workflow is designed around explicit review and approval. Changes to upstream artifacts can create a new revision or make downstream work stale, rather than silently replacing previously approved history.

## System architecture

This conceptual diagram summarizes the documented architecture, not an exact runtime trace or internal API contract.

```mermaid
flowchart TD
    UI[React and TypeScript browser UI] <--> API[Local FastAPI engine]
    API <--> DB[(SQLite WAL)]
    API --> J[Durable scheduler]
    J <--> DB
    J --> L[Heavy-media resource lease]
    L --> M[Model subprocesses]
    L --> F[FFmpeg subprocesses]
    M --> S[Managed artifact storage]
    F --> S
```

| Layer | Technology |
| --- | --- |
| Browser interface | React, TypeScript, Vite, TanStack Query |
| Domain engine | Python 3.12, FastAPI, Pydantic |
| Persistent state | SQLite WAL, SQLAlchemy, Alembic |
| Background work | SQLite-backed durable scheduler |
| Media execution | Isolated model and FFmpeg subprocesses |
| Hardware acceleration | MPS, MLX and VideoToolbox where supported |

## Engineering decisions

- **Local-first architecture:** a browser application served by a local engine, without requiring a separate production Node server or distributed database stack.
- **Durable jobs:** the documented engineering contract calls for persisted job and event state, verified checkpoints, bounded recovery and explicit cancellation.
- **Resource-aware execution:** serialize expensive media operations through a shared resource lease on the Apple Silicon baseline.
- **Artifact revisions:** preserve approved work and track downstream invalidation when upstream inputs change.
- **Media correctness:** align clip trimming to frame boundaries and validate audio/video clocks before marking an output ready.
- **Rights and provenance:** require affirmative voice-reference rights consent, reviewed model manifests, actual inference readiness checks and preservation of supported watermarks.

## Engineering case: frame-aligned rendering

A documented September 2026 regression involved frame-aligned source clips whose rounded millisecond durations could cause a renderer to trim an extra frame. The fix retained the complete source window when the source and target frame counts agreed and normalized incoming timestamps.

The project records frame-hash regression coverage, scene-boundary checks and audio/video clock validation. This illustrates why a successful subprocess exit alone is not sufficient evidence that a media artifact is correct.

This is a summary of the project's documented historical work, not an independently rerun benchmark.

## Verification approach

The project uses Python and frontend linting, pytest, Vitest, Playwright, build checks and schema checks. No current test pass rate, throughput, latency or crash-recovery guarantee is asserted here; the private application suite was not executed for this showcase.

## Scope and privacy

This is a public documentation-only engineering showcase. The original application repository remains private. No production code, voice samples, user media, prompts, secrets, private screenshots, model weights or operational configuration are included. The diagrams are intentionally simplified.

## Author

**Son Vu (Lucas)** · Senior Software Engineer · Claude Certified Architect – Professional

[Portfolio](https://vusky102.github.io/) · [LinkedIn](https://www.linkedin.com/in/lucasvu102/)
