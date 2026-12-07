# AcmeCloud Studio — Known Issues

_Synthetic demo data. Tracked by: QA and Platform Engineering. Last updated: December 2026._

## Summary

| ID | Title | Component | Severity | Status |
|----|-------|-----------|----------|--------|
| ACME-1042 | 4K exports stall at 99% on long timelines | Render pipeline | Critical | In progress |
| ACME-1057 | Auto-captions drift after clip retime | Captions | High | Open |
| ACME-1063 | Desktop app memory leak in thumbnail cache | Desktop app | High | Fix in review |
| ACME-1071 | API returns 500 on asset list with >1,000 items | Public API | Medium | Open |
| ACME-1078 | Undo history lost after workspace switch | Editor | Low | Backlog |

---

## ACME-1042 — 4K exports stall at 99% on long timelines

- **Severity:** Critical
- **Status:** In progress
- **Affected versions:** v4.5 – v4.6.2
- **Description:** Exports of 4K projects longer than 45 minutes occasionally stall at 99% and never complete. The render worker finishes encoding, but the final mux step times out when the audio track contains more than 30 segments.
- **Workaround:** Split the export into two halves, or flatten audio before exporting.
- **Next step:** Increase mux timeout and stream audio segments instead of buffering them.

## ACME-1057 — Auto-captions drift after clip retime

- **Severity:** High
- **Status:** Open
- **Affected versions:** v4.6+
- **Description:** When a clip containing auto-generated captions is sped up or slowed down, caption timestamps are not rescaled. Captions drift by up to 2 seconds on a 2× speed change.
- **Workaround:** Regenerate captions after changing clip speed.
- **Next step:** Planned fix in v4.8 as part of caption re-sync work.

## ACME-1063 — Desktop app memory leak in thumbnail cache

- **Severity:** High
- **Status:** Fix in review
- **Affected versions:** Desktop v3.2 – v3.4 (macOS and Windows)
- **Description:** Scrolling the timeline repeatedly causes thumbnail bitmaps to be retained indefinitely. Memory use grows to more than 8 GB after about 90 minutes of editing, leading to crashes on 16 GB machines.
- **Workaround:** Restart the desktop app every hour during long sessions.
- **Next step:** LRU eviction for thumbnails, targeted for v4.7.

## ACME-1071 — API returns 500 on asset list with more than 1,000 items

- **Severity:** Medium
- **Status:** Open
- **Affected versions:** API v2
- **Description:** `GET /v2/projects/{id}/assets` returns HTTP 500 when a project contains more than 1,000 assets because the query exceeds the database statement timeout.
- **Workaround:** Filter by asset type to reduce result size.
- **Next step:** Cursor-based pagination (v4.8 roadmap item).

## ACME-1078 — Undo history lost after workspace switch

- **Severity:** Low
- **Status:** Backlog
- **Affected versions:** v4.4+
- **Description:** Switching to another workspace and back clears the undo stack for the open project.
- **Workaround:** Save a project version before switching workspaces.
- **Next step:** Persist undo history per project in session storage.
