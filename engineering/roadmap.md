# AcmeCloud Studio — Engineering Roadmap (H1 2027)

_Synthetic demo data. Owner: Platform Engineering. Last reviewed: December 2026._

## Overview

AcmeCloud Studio is a browser-based video editing platform with a desktop companion app. The H1 2027 roadmap focuses on faster exports, accessibility, API reliability and desktop stability ahead of the v5.0 release.

## Priority legend

| Priority | Meaning |
|----------|---------|
| **P0** | Release blocker — must ship in the milestone |
| **P1** | High priority — planned for the milestone |
| **P2** | Nice to have — ships if capacity allows |

## Themes

### 1. GPU rendering improvements — P0

- Migrate the export pipeline to a unified GPU compute path (Vulkan on Linux render nodes, Metal on macOS desktop).
- Target **40% faster** 4K H.265 exports compared with v4.6.
- Add hardware-accelerated AV1 encoding on supported render nodes.
- Introduce a render queue with per-workspace concurrency limits to prevent noisy-neighbour slowdowns.
- Reduce GPU memory fragmentation on projects with more than 200 clips.

### 2. Automatic caption synchronization — P0

- Word-level timestamp alignment for auto-generated captions (target drift < 80 ms).
- Re-sync captions automatically when clips are trimmed, split or retimed.
- Support 12 additional languages for speech-to-text.
- Caption style presets that persist across projects.
- Export to SRT, VTT and burned-in formats from a single panel.

### 3. API performance improvements — P1

- Reduce p95 latency of `GET /v2/projects/{id}` from 420 ms to under 150 ms.
- Introduce cursor-based pagination for asset listing endpoints.
- Add response caching for render status polling.
- Publish rate-limit headers on all public endpoints.
- Webhooks for render completion to reduce polling traffic by an estimated 60%.

### 4. Desktop application stability — P1

- Reduce crash rate from 1.8% to under 0.5% of sessions.
- Fix memory leak in the timeline thumbnail cache.
- Safer auto-save with crash recovery for unsaved projects.
- Background updater that no longer interrupts active exports.

### 5. Collaboration and workspace management — P2

- Comment threads pinned to timeline ranges.
- Role-based project permissions for enterprise workspaces.
- Audit log export for enterprise admins.

## Release milestones

| Milestone | Target date | Scope | Status |
|-----------|-------------|-------|--------|
| **v4.7** | 2027-01-29 | Desktop crash fixes, timeline thumbnail leak fix | In progress |
| **v4.8** | 2027-03-04 | Caption re-sync on edit, API pagination, rate-limit headers | Planned |
| **v4.9 (beta)** | 2027-04-15 | GPU render pipeline beta, AV1 encoding, render webhooks | Planned |
| **v5.0** | 2027-06-10 | GPU pipeline GA, 12 new caption languages, collaboration comments | Planned |

## Dependencies and risks

- GPU pipeline GA depends on render node fleet upgrade (Infrastructure team, due 2027-03).
- Caption language expansion depends on the speech model evaluation completing in January.
- Desktop stability work shares engineers with the GPU pipeline; slippage on v4.7 pushes v4.9.
