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

### Follow-up: publish approved visual assets

- User clarified that covers and avatar must be published too, and requested Janus immediately above the Space article.
- Integrated Cognition v3, timing-focused IJHCI v2, and Janus v2 on both public publication pages; moved Janus immediately above Space.
- Changed the avatar to the supplied repository-local PNG; preserved the original image. Circular website clipping provides the visible portrait crop without modifying source pixels.
- Implemented smooth 10-second CSS crossfades between approved artwork and original paper figures instead of generating GIFs. This preserves figure clarity and supports reduced-motion preferences; original assets remain unchanged.
- Verified matching references and ordering on both pages, local asset existence, and `git diff --check`. Bundler remains unavailable, so no local Jekyll build was claimed.

### Follow-up: cover stacking and portrait framing

- User screenshot showed the new images stacked rather than overlaid, consistent with missing or stale animation styling. The fetched live main CSS already contained the animation rules, so browser-cache skew is suspected, not proven.
- Added a separately versioned publication-visuals.css link with explicit overlay sizing and opacity animation, plus fixed-height clipped containers in both page sources to prevent overflow if styles arrive late.
- Changed portrait object-position from 68% 50% to 50% 0% to preserve the forehead within the circular crop; the circle itself is not moved.
- Local browser rendering remains unavailable; only source checks and live asset retrieval are verified. Do not claim screenshot-based verification.

### Local-only R2-D2 paper concept preview

- User requested a matching cover for the 2025 Cognition gaze-and-reach paper, previewed locally before any publication.
- An initial character-based generation was rejected by the image tool. User agreed to continue with an original blue-and-white research robot, not a movie-character replica.
- Built-in image generation produced a conceptual shared-gaze/reaching scene. Added the PNG, card, and full-size image to the local HTML preview only; no production page references changed and no push performed.
- Prompt: original white/blue wheeled research robot with pivoting camera head and utility arm, human observer, both gaze fields and the reach converging on an amber sphere, ivory/teal academic editorial aesthetic, no text or logos.

### Publish user-supplied R2-D2 cover

- User supplied a preferred R2-D2 image and explicitly approved website publication with the original figure cycle retained.
- Copied that exact PNG to info/publication_covers/r2d2-v1.png; matching source/destination SHA-256 verified.
- Both homepage and Publications now crossfade the chosen cover with a nested, unchanged three-GIF paper-figure cycle. Nested animation avoids replacing the original cycle with the opacity animation.
- Kept fixed-height clipped containers and versioned stylesheet loading from the cover-layout fix. Reduced-motion mode disables both outer and inner animation.
- Validation: source checks, existing GIF and new PNG existence, matching page markup, and git diff whitespace checks; no local Jekyll/browser rendering available.

### Portrait blue edge and horizontal centering

- User reported the source's blue selection border still visible and the face off-center.
- Added a portrait-specific circular clipping wrapper, a modest 1.10 image scale and 3% rightward translation. Top-anchored framing preserves forehead room; photo pixels are unchanged, no AI facial editing performed.
- Updated the dedicated CSS cache version. Other avatar sources retain their existing layout.
- Source/whitespace checks performed; actual browser rendering still requires confirmation after deployment.
