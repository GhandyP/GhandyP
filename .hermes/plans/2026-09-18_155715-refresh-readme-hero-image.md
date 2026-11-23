# Refresh README Hero Image Implementation Plan

> **For Hermes:** Execute this plan only after the user approves the visual direction.

**Goal:** Replace the current README hero image with a more polished, professional image while preserving the repository's existing GitHub Pages and validation contracts.

**Architecture:** Keep the existing asset path, `assets/og-image.png`, so `README.md`, the canonical Open Graph URL, the public-artifact builder, and the site validator continue to work without unnecessary reference changes. Replace only the binary image unless the selected design requires a deliberate README markup adjustment.

**Tech Stack:** PNG, GitHub README Markdown/inline HTML, Python validation scripts, GitHub Pages.

---

## Current context

- `README.md:2` displays `assets/og-image.png` at width `760`.
- The current image is a `1200x630` light-background hero graphic with the word “Ghandy” and a network/browser illustration.
- The repository's validator treats `assets/og-image.png` as a required source asset and checks its dimensions.
- `scripts/build-public-artifact.py` copies `assets/og-image.png` into `_site`.
- The current design system uses warm white, dark green/ink, terracotta, and sage accents.

## Recommended visual direction

Create a custom `1200x630` professional hero image that communicates infrastructure, automation, and applied AI without becoming visually noisy:

- Preserve the existing warm-white, dark-ink, terracotta, and sage palette.
- Use a stronger visual hierarchy and more intentional negative space for GitHub's README rendering.
- Keep the main title and a short supporting phrase legible at smaller display sizes.
- Use a restrained infrastructure/automation motif: connected systems, deployment flow, observability, or a clean architecture graph.
- Avoid tiny text, stock-photo aesthetics, excessive gradients, and details that disappear on mobile.
- Export as optimized PNG at exactly `1200x630`.

## Implementation steps

### 1. Define the final image concept

Confirm the preferred concept before editing the repository. The default recommendation is a polished technical editorial illustration aligned with the current portfolio palette and the existing message: infrastructure makes ideas survive.

### 2. Produce the replacement asset

Create the new image as:

- `assets/og-image.png`
- `1200x630` pixels
- RGB/RGBA PNG
- Optimized file size appropriate for GitHub README loading
- No external runtime dependency

Keep the filename unchanged. This avoids changing the existing README reference and canonical URL.

### 3. Replace the asset without changing unrelated documentation

Overwrite only `assets/og-image.png` unless visual inspection proves that the README's `width="760"` or alt text no longer matches the new design. If the image's message changes materially, update `README.md:2` alt text in the same change.

### 4. Validate the source repository

Run from `/root/GhandyP`:

```bash
python3 scripts/validate_site.py
```

Expected result:

```text
Site validation passed (source): /root/GhandyP
```

This verifies the PNG dimensions, local README asset reference, required files, HTML, sitemap, and leakage checks.

### 5. Validate the public artifact

Build and validate the GitHub Pages artifact:

```bash
python3 scripts/build-public-artifact.py
python3 scripts/validate_site.py --root _site --artifact
```

Expected result:

```text
Site validation passed (artifact): /root/GhandyP/_site
```

### 6. Review the rendered result

Inspect the README in GitHub's repository view and, if needed, the portfolio/Open Graph preview. Check that:

- The image renders without a broken link.
- Text remains readable at the displayed width.
- The composition is not cropped or distorted.
- The image matches the portfolio's visual identity.
- The file is included in `_site/assets/og-image.png`.

### 7. Review the change boundary

Run:

```bash
git status --short
git diff --stat
```

Expected change boundary: `assets/og-image.png` only, or that image plus a justified README alt-text adjustment. Do not commit generated `_site` output unless the repository's deployment workflow explicitly requires it.

## Files likely to change

- Modify: `assets/og-image.png`
- Optional modify: `README.md:2` only if the new image's accessible description needs to change
- Generated during validation: `_site/assets/og-image.png` and other `_site` files; remove or leave untracked according to the repository's existing workflow

## Verification checklist

- [ ] Replacement image is exactly `1200x630`.
- [ ] `README.md` still references a valid local image.
- [ ] `python3 scripts/validate_site.py` passes.
- [ ] `python3 scripts/build-public-artifact.py` succeeds.
- [ ] `python3 scripts/validate_site.py --root _site --artifact` passes.
- [ ] README rendering is visually correct.
- [ ] No unrelated source files changed.
- [ ] Image has useful alternative text if its content or purpose changed.

## Risks and trade-offs

- **Changing the filename:** Not recommended. It would require coordinated changes to `README.md`, `scripts/validate_site.py`, `scripts/build-public-artifact.py`, and the canonical image URL.
- **Using a large or detailed image:** It may look good at full size but become unreadable in GitHub's narrower README layout. The design should prioritize silhouette, contrast, and a small number of meaningful shapes.
- **Changing only the image:** Lowest-risk option because all existing references and validation rules remain stable.
- **Changing the README markup too:** Only worthwhile if the new image needs different alt text or display sizing.

## Open decision

Choose the visual direction for the new image. If no special direction is requested, use the recommended technical editorial illustration and preserve the existing palette and asset path.
