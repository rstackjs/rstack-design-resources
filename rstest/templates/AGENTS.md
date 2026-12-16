# Rstest release artwork

## Shared design

Keep both SVGs self-contained and their text editable.

- `banner.svg` is the source of truth for gradients, background layers, texture, typeface and text color. Sync shared changes to `og-image.svg` in the same change. Preserve each template's layout, background transform and ID prefixes.
- `../rstest-logo.svg` is the source of truth for the logo. Update both embedded copies together and keep all ID references local to each SVG.

## Export a release

1. Work on copies of both templates. Set the same version and date in each copy and leave the checked-in placeholders unchanged.
2. Render with Geist Regular and Medium. Check spacing at full size and thumbnail size, especially when the version width changes.
3. Export the banner at 2048 × 576 and the OG image at 1200 × 628. Save both PNGs in `rstest/` with the same version suffix. Follow the repository's naming and compression rules.
