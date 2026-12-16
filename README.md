# Rstack Design Resources

Design resources for Rstack, including Rspack, Rsbuild, Rspress, Rsdoctor, Rslib and Rstest.

## Rstack

- [Rstack logo variants](./rstack/logos)
- see [rstack folder](./rstack) for more.

## Rspack

- [rspack-logo.svg](./rspack/rspack-logo.svg)
- see [rspack folder](./rspack) for more.

## Rsbuild

- [rsbuild-logo.svg](./rsbuild/rsbuild-logo.svg)
- see [rsbuild folder](./rsbuild) for more.

## Rspress

- [rspress-logo-960x960.png](./rspress/rspress-logo-960x960.png)
- see [rspress folder](./rspress) for more.

## Rsdoctor

- [rsdoctor-logo.png](./rsdoctor/rsdoctor-logo.png)
- see [rsdoctor folder](./rsdoctor) for more.

## Rslib

- [rslib-logo.svg](./rslib/rslib-logo.svg)
- see [rslib folder](./rslib) for more.

## Rstest

- [rstest-logo.svg](./rstest/rstest-logo.svg)
- see [rstest folder](./rstest) for more.

## Rslint

- [rslint-logo.svg](./rslint/rslint-logo.svg)
- see [rslint folder](./rslint) for more.

## Others

- [project-banners.sketch](./others/project-banners.sketch)
- [project-og-images.sketch](./others/project-og-images.sketch)

## Deploy

The resources are deploy via [Cloudflare](https://www.cloudflare.com/).

Domain: <https://assets.rspack.rs>

For example, the `./rspack/rspack-logo.png` can be accessed via <https://assets.rspack.rs/rspack/rspack-logo.png>.

## Contribution

Compress new or updated images before merging. Use [TinyPNG](https://tinypng.com/) or, for PNGs, run [sharp-cli](https://www.npmjs.com/package/sharp-cli) and [OxiPNG](https://github.com/oxipng/oxipng) locally.

Use Node.js 20.10 or later and install OxiPNG with `brew install oxipng` or download the [official CLI](https://github.com/oxipng/oxipng/releases). Start with the original PNGs in `exports/` and empty output directories.

```sh
mkdir -p quantized compressed
npx --yes sharp-cli@6.1.1 -i 'exports/*.png' -o quantized --palette
oxipng --zopfli --dir compressed quantized/*.png
```

Sharp reduces the color palette. OxiPNG then compresses the result without changing its pixels. Compare the files in `compressed/` with the originals. Check gradients, edges and transparency. Keep the original if the output is larger or visibly degraded.

## License

Rstack design resources are licensed under the [Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International License](https://creativecommons.org/licenses/by-nc-sa/4.0/deed.en).
