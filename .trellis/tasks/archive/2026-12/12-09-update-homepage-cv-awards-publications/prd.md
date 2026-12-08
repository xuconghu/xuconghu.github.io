# Update homepage from latest CV

## Goal

Reconcile the academic homepage with `C:\Users\ROG\Downloads\XucongHu_CV (16).pdf`, so visitors see the user's latest awards, language score, downloadable CV, and newly published/in-press work without exposing double-blind submission details.

## Background and Confirmed Facts

- The website repository is `C:\Users\ROG\Desktop\hompage_new\academicpages.github.io-master`.
- The current compact CV page lists IELTS 7.0, while the supplied CV lists IELTS 8.0.
- The honors table currently lists only the 2024-2025 National Scholarship.
- The supplied CV lists National Scholarship for both 2024-2025 and 2025-2026, plus First Prize in the Outstanding Research Achievement Award in Humanities and Social Sciences for 2025-2026 (University, Top 3%).
- The user supplied the National Scholarship report URL: `https://mp.weixin.qq.com/s/VoyNL18DALkqtaX2r-rl8Q`.
- `Perspective Taking of a Person in Space` by Xu, J., Hu, X., Shen, M., & Zhou, J. (2026) is in press at *Aerospace Medicine and Human Performance* and is absent from the website.
- The user explicitly requires target journals and detailed review/revision status to remain undisclosed for double-blind review.
- The user explicitly resolved the PDF/privacy trade-off: publish the supplied `(16)` PDF byte-for-byte even though the PDF itself contains target-journal details; the no-disclosure constraint applies to webpage manuscript cards.
- The user previously explicitly corrected HKU dates on the website; this task must not overwrite those dates from the CV.

## Requirements

1. Replace the downloadable website CV with the supplied `(16)` PDF while preserving the public `/files/XucongHu_CV.pdf` URL.
2. Update IELTS from 7.0 to 8.0 wherever the website exposes the score.
3. Add the 2025-2026 National Scholarship to Honors & Awards, retain the 2024-2025 award, and link the new award/report to the supplied WeChat article.
4. Add the 2025-2026 First Prize, Outstanding Research Achievement Award in Humanities and Social Sciences, labeled University (Top 3%).
5. Add a 2026 news item summarizing the latest National Scholarship and humanities/social-sciences first prize, with the National Scholarship report link.
6. Add the in-press Aerospace Medicine and Human Performance article to both homepage and Publications page, with accurate author order, year, status, and a new cover consistent with existing 250×140 publication cards.
7. Generate the new article cover as a tasteful research-themed visual; show the preview to the user before final integration/push.
8. Keep all double-blind manuscript entries generic: do not add target journals and do not distinguish under review from under revision.
9. Keep homepage and dedicated Publications/CV pages consistent where the same data appears.
10. Preserve all unrelated content and the user-corrected HKU dates.

## Acceptance Criteria

- [x] `/files/XucongHu_CV.pdf` is byte-identical to the supplied `(16)` PDF.
- [x] The website source contains IELTS 8.0 and no stale IELTS 7.0.
- [x] Honors visibly include National Scholarship for 2024-2025 and 2025-2026, plus the 2025-2026 humanities/social-sciences first prize.
- [x] The supplied WeChat URL is reachable from the relevant award/news content.
- [x] The Aerospace article appears once in each publication listing with a valid local cover path and `In press` status.
- [x] No target journal is exposed in webpage manuscript entries; the user-approved CV PDF is published unchanged.
- [x] The generated cover is approved before being integrated and pushed.
- [x] Static validation reports no broken local asset references or whitespace errors.
- [x] Git diff contains only task-related website content/assets plus Trellis records.

## Out of Scope

- Changing HKU education or experience dates.
- Exposing target journals or detailed review/revision status in webpage manuscript entries.
- Inventing a DOI or paper link for the Aerospace article when none is supplied or verifiable.
- Redesigning the overall website layout.
- Updating GitHub Profile README or other repositories.
