# Journal - rog (Part 1)

> AI development session journal
> Started: 2026-12-09

---



## Session 1: Update homepage from latest CV
<!-- trellis-session: v=2 fp=2ea4b6427033d54f -->

**Date**: 2026-12-09
**Task**: Update homepage from latest CV

### Summary

Updated public CV, IELTS score, 2025-2026 awards and report link, News, and the in-press Aerospace article with an approved cover; preserved generic double-blind cards and user-confirmed HKU dates; initialized Trellis workflow and recorded validation.

### Git Commits

| Hash | Message |
|------|---------|
| `a30a94d` | Update homepage awards, CV, and publications |
| `63ff8f6` | Initialize Trellis workflow for homepage maintenance |

### Status

[OK] **Completed**

## Session 2: Publish Janus acceptance update
<!-- trellis-session: v=2 fp=janus-in-press-20261213 -->

**Date**: 2026-12-13
**Task**: Publish Janus acceptance update

### Summary

Moved “Seeing through Janus' Eyes” from Under Review to Journal Articles on the homepage and Publications page, marked it in press at the International Journal of Social Robotics, added a December 2026 News announcement, and synchronized the compact CV page. Reused the existing cover and preserved the 2025 citation year.

### Verification

- `git diff --check` passed.
- Cross-page searches confirmed consistent venue/status and removal of the stale Janus review card.
- Existing cover asset verified.
- Jekyll build deferred because Bundler is unavailable in the current environment.

### Status

[IN PROGRESS] **User authorized GitHub push of completed content changes. Avatar replacement and animated-cover integration remain unfinished; static cover concepts exist only in the local HTML preview.**

### Publication Boundary

- Push the verified Janus acceptance, News, and compact CV content updates now.
- Keep preview PNGs and HTML local; no production page references these assets yet.
- Do not archive this task: avatar replacement and animated covers still need implementation and verification.
