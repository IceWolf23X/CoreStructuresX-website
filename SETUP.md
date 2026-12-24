# CoreStructuresX website setup

## Requirements

- An installed Node.js runtime capable of running the repository's `.mjs` tools.
- This website checkout.
- For a local config refresh, a trusted CoreStructuresX plugin checkout at `../plugin` or another explicit path.

No package installation is required for the current toolchain.

## Prepare local content

Run from the website root:

```powershell
node tools/sync-plugin-configs.mjs ../plugin .
node tools/build-config-bundle.mjs .
node tools/build-docs-bundle.mjs .
node tools/build-page-meta.mjs .
node tools/build-privacy-page.mjs .
node tools/build-sitemap.mjs .
```

The first command accepts the plugin checkout path followed by the website path. The build commands compile the local snapshots and articles, render public pages and update crawler files.

## Preview

Serve this directory over HTTP and open `index.html`. Verify at minimum:

- the hero uses `assets/img/corestructuresx-logo.png` without cropping;
- every wiki article opens from the sidebar and search;
- all five Paper configuration pages display a snapshot;
- only CoreStructuresX Paper categories and product copy appear;
- each legacy page preserves its old section bookmark through the redirect map;
- each version points to its own page under `https://modrinth.com/plugin/corestructuresx/version/`.

## Hero image and future gallery

The supplied `assets/img/corestructuresx-logo.png` is the only current hero image. `site-config.js` keeps `objectFit: 'contain'` so the complete logo remains visible without cropping. To add real screenshots later, append public image descriptors to `assets.heroPreview.images`; two or more valid images activate the existing gallery controls. Keep descriptive `alt` text and use project-owned optimized images under `assets/img/`.

## Private repository synchronization

The source repository is `IceWolf23X/CoreStructuresX-plugin` at ref `main`. Browser code never receives a repository token. The manual workflow may use the `COREX_PLUGIN_READ_TOKEN` secret with read-only Contents access; without it, synchronization must skip gracefully and keep the checked-in snapshots.

Never place credentials in:

- `site-config.js`;
- workflow arguments or URLs;
- generated browser bundles;
- synchronized YAML;
- logs, screenshots or documentation examples.

## Content edits

Edit landing copy in `assets/js/data/landing-content.js`. Add or reorder articles in `assets/js/data/docs-content.js`; each article body must live at `assets/content/docs/<article-id>.html`. Article ids allow lowercase letters, digits, hyphens and path separators. Configuration ids may preserve YAML filenames and underscores.

After an article edit, rebuild the documentation bundle. After an allowlisted plugin default changes, rerun the preparation commands.

## Downloads and releases

The public Modrinth API requires no key. The browser reuses a valid catalog for 15 minutes. A failed or empty refresh keeps the last valid data. Without a local cache the page starts from the bundled snapshot.

The daily release workflow updates the snapshot and static release page together. To refresh them manually, run both commands from the website root.

```powershell
node tools/build-releases.mjs .
node tools/build-sitemap.mjs .
```

## Privacy and search indexing

Edit `assets/content/privacy.json` for the controller, providers and storage notice. Update `assets/content/seo.json` for the homepage and reference metadata. The catalog in `assets/js/data/docs-content.js` supplies article names, summaries and stable routes. Use `assets/js/data/landing-content.js` for feature pages.

Run the build commands above after edits. Include regenerated HTML under `docs/`, `features/`, `releases/` and the repository root in a branch-based deployment. Keep the product domain in `CNAME` aligned with `links.official`. Check canonical URLs, the sitemap directive in `robots.txt` and a nested article URL served over HTTP. The standalone `reference.html` entry remains available with `noindex,follow`.

```powershell
node tests/validate-theme.mjs
node --test
node tools/prepare-pages.mjs .
```

The public artifact goes to `_site/`. Review it before publishing.
