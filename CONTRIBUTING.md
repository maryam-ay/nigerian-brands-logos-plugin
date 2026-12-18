# Contributing

Thanks for helping build the most complete library of Nigerian brand logos. You don't need to write code to contribute.

## Ways to help

- **Request a logo** that is missing: use the Suggest / Request tab in the plugin, or open an issue with the `logo-request` label.
- **Suggest a better file** for an existing brand (cleaner SVG, higher-res PNG).
- **Fix metadata**: wrong brand name, wrong category. Most logos are still in `Other`.
- **Replace raster with SVG**: the highest-value contribution.
- **Fix bugs or improve the plugin** (`plugin/`) or admin tool (`admin-panel/`).

## Adding or replacing a logo by pull request

1. Fork the repo and create a branch: `git checkout -b add-brand-name`
2. Put the file in `public/assets/logos/` named in lowercase with hyphens, e.g. `access-bank.svg`
3. Run `npm install` once, then `npm run build-manifest` to regenerate `public/logos.json`
4. Commit both the asset and the manifest, then open a PR

### Logo requirements

- SVG preferred; PNG at least 512x512 if no vector exists
- Max 500KB per file
- The official, current logo of a Nigerian brand, with no watermarks, mockups or redrawn lookalikes
- Transparent background where possible
- Only submit logos you are allowed to share for identification and design use (see [NOTICE.md](NOTICE.md))

## Working on the plugin

```bash
npm install
npm run watch
```

Then in Figma Desktop: Plugins, Development, Import plugin from manifest, and choose `plugin/manifest.json`.

## Pull request checklist

- [ ] `npm run build` succeeds
- [ ] `npm run build-manifest` was run if assets changed
- [ ] One brand or one logical change per PR

## Conduct

Be kind and assume good faith. Harassment or discrimination of any kind is not tolerated; maintainers may remove comments or block users who do this.
