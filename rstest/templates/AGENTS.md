# Rstest release artwork

## Shared design

Keep both SVGs self-contained so they render independently. Preserve editable text, the inline vector logo and unique IDs across both files.

- `banner.svg` is the source of truth for the top-level `<defs>`, the background shapes and texture, and the shared typeface and text color. Edit these in the banner first and sync them to `og-image.svg` in the same change. Preserve the OG background transform. Compare the definitions and background children after normalizing the `rstest-banner-` and `rstest-og-` prefixes.
- `../rstest-logo.svg` owns the logo artwork. Refresh both embedded copies together, keeping their nested viewport sizes, placement and local ID prefixes (`rstb-` and `rsto-`). Update every matching reference.
- Each template owns its layout and type sizes. Use Geist Medium (500) for Rstest, and Geist Regular (400) for supporting text. The banner version is Regular. The OG version matches the title in Medium.

## Export a release

1. Work from copies of the templates. Replace the version and date text in both with the same release values. Keep the checked-in templates at `1.0` and `December 2026` unless updating the design.
2. Adjust spacing for the actual version string. On the banner, balance the visible outer margins and keep the logo beside the final t. On the OG image, center the title and version as a pair under the logo. Use proportional digits throughout.
3. Render with Geist Regular and Medium installed or explicitly loaded. Check for font fallback, overlap and clipping at full size and thumbnail size. Export the banner at 2048 × 576 and the OG image at 1200 × 628.
4. Follow the root naming and TinyPNG rules. Save both versioned PNGs in `rstest/`, using the same version suffix, for example `rstest-banner-v1-0.png` and `rstest-og-image-v1-0.png`. Preserve existing release URLs.
