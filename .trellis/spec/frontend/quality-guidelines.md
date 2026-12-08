# Quality Guidelines

> Code quality standards for frontend development.

---

## Overview

<!--
Document your project's quality standards here.

Questions to answer:
- What patterns are forbidden?
- What linting rules do you enforce?
- What are your testing requirements?
- What code review standards apply?
-->

(To be filled by the team)

---

## Forbidden Patterns

<!-- Patterns that should never be used and why -->

(To be filled by the team)

---

## Required Patterns

### Public publication metadata and double-blind review

**Contract**: Manuscript cards in `_pages/about.md` and `_pages/publications.md` must use the generic public label `Under review`. Do not copy target journal names or distinguish `under revision` from `under review` unless the user explicitly authorizes that public disclosure for the website.

**Why**: The private/downloadable CV may contain more detailed submission metadata than the public publication cards. Treat these as separate disclosure surfaces rather than blindly mirroring every CV field.

```html
<!-- Correct: public double-blind card -->
<div class="publish">Under review</div>

<!-- Wrong without explicit approval -->
<div class="publish">Under revision at Journal Name</div>
```

### User-confirmed facts override imported documents

When a user explicitly corrects a fact already displayed on the site (for example, an education or employment date), preserve that correction during later CV reconciliation unless the user explicitly asks to replace it. Record the authority exception in the active task research notes.

---

## Testing Requirements

- Run `git diff --check`.
- Search all public page sources for stale values and private target-journal strings.
- Verify every newly referenced local asset exists.
- For replaced downloadable files, compare SHA-256 hashes against the user-supplied source when byte identity is required.

(To be filled by the team)

---

## Code Review Checklist

- [ ] Homepage and dedicated Publications/CV pages agree where the same public fact appears.
- [ ] Double-blind manuscript cards expose no target journal unless explicitly authorized.
- [ ] User-confirmed date/value exceptions were not overwritten by imported CV data.
- [ ] New card artwork remains legible in the existing 250×140 cover frame.
