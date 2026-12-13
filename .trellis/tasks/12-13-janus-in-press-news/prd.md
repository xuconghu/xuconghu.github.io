# Publish Janus acceptance and refresh publication visuals

## Goal

Publish the user-confirmed acceptance of “Seeing through Janus' Eyes: How Humans Spontaneously Adopt Multiple Perspectives of Robot Avatars” consistently across the public website, refresh the public profile photo, and improve the animated covers for three featured journal articles.

## Background

- The paper currently appears under `Under Review` in `_pages/about.md` and `_pages/publications.md`.
- Its existing cover, author list, and 2025 citation year are already present in the repository.
- The user confirmed that the paper has been accepted by the *International Journal of Social Robotics* and should now be shown as in press.
- The homepage profile image is controlled by `_config.yml` and currently points to `images/about_me.jpg`.
- The newly supplied portrait is 229×305 pixels and has an approximately two-pixel blue edge that should not appear on the site.
- The existing LLM Personality cover establishes the desired 1000×560 animated-GIF pattern.
- Source PDFs are available for the 2026 Cognition and IJHCI papers, and five source figures are available for the Janus paper.

## Requirements

- Remove the Janus paper from the `Under Review` section on the homepage and Publications page.
- Add the Janus paper to `Journal Articles` on both pages using its existing cover, title, full author list, and 2025 year badge.
- Display the venue/status as `International Journal of Social Robotics. In press.`
- Add a `2026.12` News item announcing the acceptance and in-press status above the existing December 2026 award item.
- Add the in-press paper to the selected-publications list on the compact CV page so public website surfaces agree.
- Do not add a DOI or paper link because none was supplied.
- Copy the supplied portrait into the repository, remove only the thin blue edge, and use it as the website profile avatar without changing facial appearance or background.
- Create one polished, text-free thematic cover for each of the Cognition, IJHCI, and Janus papers using the built-in image-generation workflow.
- Present the three static thematic covers for user review before final animation integration.
- After cover approval, create a seamless 1000×560 looping GIF for each paper that cycles between its thematic cover and one or more representative paper figures with smooth crossfades and readable hold times.
- Update the homepage and Publications cards to use the new GIFs while retaining the original source assets for rollback.

## Acceptance Criteria

- [x] The Janus paper appears exactly once in `Journal Articles` and zero times in `Under Review` on both `_pages/about.md` and `_pages/publications.md`.
- [x] Both publication cards show the complete author list and `International Journal of Social Robotics. In press.`
- [x] `_pages/about.md` contains one new `2026.12` acceptance announcement in the News panel.
- [x] `_pages/cv.md` includes the same paper and in-press venue/status in Selected Publications.
- [x] The existing local cover path resolves and no new missing asset is introduced.
- [x] `git diff --check` passes and searches find no stale `Under review` status attached to the Janus title.
- [ ] The new avatar displays from a repository-local image with the blue edge removed and no other portrait alteration.
- [ ] Three static thematic cover previews are approved by the user before GIF integration.
- [ ] Each of the three final GIFs is 1000×560, loops continuously, uses a smooth non-jarring transition, and keeps paper figures legible in the publication-card frame.
- [ ] Homepage and Publications cards reference the same new GIF for each paper.
- [ ] Original cover assets remain available for rollback.

## Out of Scope

- Editing or replacing the downloadable CV PDF.
- Editing the scientific content of paper figures.
- Changing publication text beyond the already approved Janus acceptance update.
- Adding bibliographic metadata that the user did not provide.

## Key Decisions

- Keep the existing 2025 citation year while recording the acceptance as December 2026 in News.
- Reuse the existing Janus cover asset even though its folder is named `Under_Review`; moving it would change a working public URL without user value.
- This is a lightweight content update, so `prd.md` is the only planning artifact required.
- The added visual-production scope makes this a complex task; `design.md` and `implement.md` are required before implementation continues.
- Preserve the current static assets and add versioned GIF files so rollback is straightforward.

## Verification Notes

- `git diff --check` passed.
- Repository searches confirmed one publication-card occurrence per public publication page, one News occurrence, and no stale Janus `Under review` card.
- The existing cover file was verified at `info/Under_Review/Seeing through Janus' Eyes.jpg`.
- A local Jekyll build could not be run because Bundler is not installed in the current environment.
- No spec update is needed because this change follows the existing publication-consistency and user-confirmed-fact guidelines without introducing a new convention.
- The earlier content-update verification remains valid; visual requirements are pending approval and implementation.
