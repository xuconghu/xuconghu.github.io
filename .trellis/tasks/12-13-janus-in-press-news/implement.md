# Implementation Plan

1. Copy and minimally crop the supplied avatar, then update `_config.yml`.
2. Generate three text-free thematic cover previews with the built-in image-generation tool.
3. Pause for explicit user approval of the static covers.
4. Extract and inspect candidate scientific figures for each paper; select only figures legible at 1000×560.
5. Build three smooth looping GIFs using consistent dimensions, timing, canvas treatment, and transition behavior.
6. Update `_pages/about.md` and `_pages/publications.md` to reference the new GIF assets.
7. Verify dimensions/frame counts, referenced asset existence, cross-page consistency, stale paths, and `git diff --check`.
8. Present the complete diff and commit plan for confirmation before committing or pushing.

## Validation

- Inspect generated static covers and final GIFs visually.
- Use Pillow to verify avatar crop, GIF dimensions, frame counts, durations, and looping metadata.
- Search both public pages for matching asset paths.
- Run `git diff --check`.
- Attempt the project build if Bundler becomes available; otherwise retain the documented environment limitation.
