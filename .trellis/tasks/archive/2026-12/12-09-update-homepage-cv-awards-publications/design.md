# Design

## Boundaries

- Content changes live in `_pages/about.md`, `_pages/publications.md`, and `_pages/cv.md`.
- The public CV asset remains `files/XucongHu_CV.pdf` so existing links stay stable.
- The new publication cover lives in a dedicated published-article asset folder under `info/`.
- Existing publication card classes and 250×140 rendering behavior are reused without CSS redesign.

## Content Authority

- The latest CV is authoritative for awards, IELTS, published/in-press publications, authors, and years.
- The website remains intentionally less specific than the CV for double-blind manuscripts: generic `Under review` only.
- Earlier explicit user corrections in the website are authoritative for HKU dates.
- The supplied WeChat URL is used directly as the National Scholarship report link.

## Cover Direction

Create a clean 16:9 visual about perspective-taking in space: an astronaut/person in a spacecraft or orbital setting, with two viewpoint cues or sight lines that communicate spatial perspective transformation. Avoid fake text, logos, and generic sci-fi spectacle. The image must remain legible at 250×140.

## Rollback

- Website content changes are isolated in a single task-scoped commit after user approval.
- The original CV remains available at the user's supplied path.
- If the cover is rejected, do not integrate it; generate a revised preview without changing publication markup.
