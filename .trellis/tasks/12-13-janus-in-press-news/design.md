# Design

## Visual Direction

Use a cohesive editorial-science illustration style across all three thematic covers: clean light background, restrained blue/teal/coral palette, subtle paper texture, no title text, no journal branding, and no watermark. Each cover should communicate the paper's central mechanism at thumbnail size without pretending to be a scientific result figure.

## Asset Pipeline

1. Generate one 16:9 thematic illustration per paper with the built-in image-generation tool.
2. Show the static covers to the user and revise only the covers that need changes.
3. Extract representative figures from the two repository PDFs and use the existing Janus Figure sources.
4. Normalize thematic covers and selected figures onto a 1000×560 light canvas without distorting scientific content.
5. Produce an animated GIF sequence with long static holds and short crossfades: thematic cover → paper figure(s) → thematic cover.
6. Store versioned GIFs alongside the relevant publication assets and update both public card sources.

## Paper Concepts

- **Cognition**: prior-based visual perspective inference, balancing an observed scene with an internally reconstructed viewpoint.
- **IJHCI**: a human observer understanding a robot through an explicit perception-to-behavior causal link.
- **Janus**: a two-faced or multi-view robot avatar supporting simultaneous perspective representations.

## Avatar

Crop only the approximately two-pixel blue edge from the supplied portrait, preserve the remaining pixels, save a repository-local PNG, and update `_config.yml` to reference it. Keep the existing JPG as a rollback asset.

## Compatibility and Rollback

- Use GIF because the existing publication cards already support it without JavaScript changes.
- Keep every existing cover and figure source unchanged.
- Reverting card paths and the avatar config restores the previous appearance.
