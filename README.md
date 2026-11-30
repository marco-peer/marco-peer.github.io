# Marco Peer’s academic website

A Hugo site using the [Barks theme](https://github.com/timothygebhard/barks), with Source Serif 4 body text and Source Sans 3 navigation and headings.

## Local development

Install Hugo **extended** (0.152.2 or newer), then run:

```sh
hugo server --disableFastRender
```

Production build: `hugo --gc --minify --cleanDestinationDir`.

The GitHub Pages workflow builds and deploys pushes to `main`. No Node packages or remote Hugo modules are required. Fonts are loaded from Google Fonts, with local serif/sans-serif fallbacks.

## Editing

- `content/_index.md`: homepage biography and highlights.
- `content/experience.md`, `content/projects.md`, `content/teaching.md`: CV information.
- `data/publications.json`: full publication list, newest first (22 entries from the CV dated 27 November 2026).
- `content/publication/`: preserved publication detail pages and BibTeX citations.
- `static/uploads/resume.pdf`: downloadable CV.
- `static/papers/`: supplied publication PDFs, linked through `data/publications.json`.
- `static/images/publications/`: extracted publication figures; source details are recorded in `docs/publication-figures.md`.
- `assets/custom.css`: typography, responsive layout, and theme overrides.
- `layouts/`: site-specific Barks template overrides.

The original demo content remains in the repository but is excluded from rendering. Build with `--cleanDestinationDir` to remove obsolete output. Generated `public/` files are not the source of truth.

Barks is vendored in `themes/barks` under its original MIT license. See `themes/barks/UPSTREAM.md` for the pinned revision. Changes belong in root-level overrides so the upstream theme stays intact.
