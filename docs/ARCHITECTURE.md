# Website architecture

## Public routes and offline use

Run `node tools/build-sitemap.mjs .` after rebuilding bundles. The public page generator writes static HTML under `docs/`, `features/` and `releases/` and refreshes the landing and reference markup. Commit these outputs for root-based GitHub Pages. The deployment artifact includes only generated directory indexes, never internal Markdown.

The browser maps known wiki hashes to the corresponding directory and heading on HTTP. Local file previews retain hash routing from `index.html`. The reference combines all articles offline. The interactive Releases page reads public Modrinth versions and uses the latest valid cached or bundled catalog on failure.
