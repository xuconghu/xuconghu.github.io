# Implementation Plan

1. Generate a 16:9 cover preview for the Aerospace article and pause for user approval.
2. Copy the approved cover into a dedicated website asset directory.
3. Replace `files/XucongHu_CV.pdf` with the supplied latest CV and verify SHA-256 identity.
4. Update IELTS, awards table, award/news links, and the latest news item.
5. Add the Aerospace article to `_pages/about.md` and `_pages/publications.md`.
6. Keep double-blind manuscript entries generic and verify no target journal names are introduced.
7. Update `_pages/cv.md` where the compact CV page exposes stale language/publication data.
8. Run `git diff --check`, search for stale values, validate local asset paths, and attempt available Jekyll/static build checks.
9. Present the task-scoped commit plan for confirmation per Trellis Phase 3.4, then commit and push only after approval.

## Validation Commands

- `git diff --check`
- `rg -n "IELTS 7\\.0|IELTS 8\\.0|National Scholarship|Outstanding Research Achievement|Perspective Taking of a Person in Space" _pages`
- SHA-256 comparison of supplied and hosted CV files
- Local existence checks for each newly referenced asset
- `bundle exec jekyll build` when Bundler is available

## Risk Points

- Do not overwrite the user's corrected HKU dates.
- Do not expose target journals or detailed review status for double-blind manuscripts.
- Do not link the Aerospace article to an unrelated CV hyperlink; the supplied CV has no embedded link for that entry.
- Do not integrate an unapproved cover.
