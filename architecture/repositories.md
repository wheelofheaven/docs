# Repository Structure

Complete inventory of Wheel of Heaven repositories.

## Core Repositories

### www.wheelofheaven.io (deployed at www.wheelofheaven.world)
Main public-facing knowledge base.

```
www.wheelofheaven.io/
├── config.toml              # Zola configuration
├── mise.toml                # Task runner config
├── content/                 # → data-content (submodule)
├── data/
│   └── library/             # → data-library (submodule)
├── themes/
│   └── bifrost/             # → bifrost (submodule)
├── static/
│   ├── brand/               # Logos, favicons
│   ├── fonts/               # Web fonts
│   └── map/                 # Interactive map assets
└── .github/
    └── workflows/
        └── deploy.yml       # Cloudflare Pages deploy
```

**Languages:** 10 (en, de, fr, es, ru, ja, zh, zh-Hant, ko, he — Hebrew renders RTL)

### api.wheelofheaven.io (deployed at api.wheelofheaven.world)
JSON API for programmatic access.

```
api.wheelofheaven.io/
├── config.toml
├── mise.toml
├── content/
│   └── v1/                  # API version 1
│       ├── wiki/
│       ├── timeline/
│       ├── traditions/
│       └── search/
├── data/
│   ├── content/             # → data-content (submodule)
│   ├── library/             # → data-library (submodule)
│   └── extracted/           # Pre-built JSON from content
├── scripts/
│   └── prebuild.py          # Extract content to JSON
├── static/
│   └── _headers             # CORS headers
├── templates/
│   └── v1-*.json            # API response templates
└── .github/
    └── workflows/
        └── deploy.yml
```

**Endpoints:**
- `/v1/wiki/` - Wiki entries
- `/v1/timeline/` - Precessional ages
- `/v1/traditions/` - Religious traditions
- `/v1/search/` - Full search index

### bifrost
Zola theme for the Wheel of Heaven sites.

```
bifrost/
├── theme.toml               # Theme metadata
├── README.md
├── templates/
│   ├── base.html            # Root template
│   ├── index.html           # Homepage
│   ├── *-section.html       # Section indexes
│   ├── *-page.html          # Individual pages
│   ├── macros/              # Reusable macros
│   ├── partials/            # Included partials
│   │   ├── schema/          # JSON-LD schemas
│   │   └── icons/           # SVG icons
│   └── shortcodes/          # Markdown shortcodes
├── sass/                    # SCSS (7-1 architecture)
│   ├── abstracts/           # Variables, mixins
│   ├── base/                # Reset, typography
│   ├── components/          # UI components
│   ├── layout/              # Navbar, footer
│   ├── pages/               # Page-specific
│   └── themes/              # Light/dark
└── static/
    └── js/                  # JavaScript modules
```

**Features:** 9 shortcodes, 28 templates, 12 JS modules

## Data Repositories

### data-content
Markdown content shared via submodules.

```
data-content/
├── wiki/                    # Encyclopedia entries
├── timeline/                # Precessional age pages
├── library/                 # Sacred and primary texts
├── articles/                # Long-form essays (idea-driven, evergreen)
├── news/                    # Newsroom dispatches (event-driven, decays)
├── sources/                 # Bibliography section index
├── de/                      # German translations
├── es/                      # Spanish translations
├── fr/                      # French translations
├── ja/                      # Japanese translations
├── ko/                      # Korean translations
├── ru/                      # Russian translations
├── zh/                      # Simplified Chinese
├── zh-Hant/                 # Traditional Chinese
├── he/                      # Hebrew (RTL)
├── i18n/
│   └── glossary.json        # Term translations
├── scripts/
│   ├── validate.py          # Content validation
│   └── i18n_dashboard.py    # Translation coverage
└── .github/
    └── workflows/
        └── validate.yml     # CI validation
```

### data-library
Book data in structured JSON format.

```
data-library/
├── catalog.json             # Book catalog
└── the-book-which-tells-the-truth/
    ├── _meta.json           # Book metadata
    ├── chapter-1.json       # Chapter content
    ├── chapter-2.json
    └── ...
```

**Format:** Split chapters with paragraph-level refs (TBWTT-1:5)

### data-images
Image processing pipeline (responsive AVIF/WebP/JPEG, OG cards across 10 languages).

```
data-images/
├── raw/                     # Original images
├── processed/               # Optimized output (per-format trees)
├── og/                      # Open Graph image renderer (Playwright + Jinja)
│   ├── scripts/
│   ├── templates/           # Per-section .html.j2 + _base.css
│   └── manifest.yaml
└── scripts/                 # Process + sync to assets repo
```

### data-cinematics
Video asset pipeline. Converts source loops to optimized WebM (AV1) for web delivery.

### data-sources (private)
Original PDF/EPUB source material used by the ingest pipeline to produce
structured book JSON for data-library.

### data-bibliography (legacy)
Original bibliography record repository. Seeded `data/sources.json` on first
build of the new JSON-driven `/sources/` pipeline; no longer a submodule of
the site. Kept in the org as a historical record.

### assets.wheelofheaven.io
Cloudflare-served static asset repository (images, OG cards, brand assets).
Populated by the sync scripts in `data-images/` and `data-cinematics/`.

## Support Repositories

### docs
This documentation repository.

### .claude
AI assistant context, plans, and roadmaps.

### utilities
One-off maintenance scripts (frontmatter munging, SEO audit, sitemap tools).

### reference
Private visual reference collection (art inspiration).

### epub.wheelofheaven
EPUB build harness for the Wheel of Heaven timeline — twelve precessional
ages plus prologue/epilogue, generated from the same Markdown that powers
the timeline section on the site.

### ingest
PDF → structured JSON ingestion pipeline. Feeds data-library from
data-sources.

### raw-media
Raw video loops and intermediate files. Source tree for data-cinematics.

### genesis
Standalone planet-builder game prototype (not part of the knowledge-base
site).

## Repository URLs

| Repo | URL |
|------|-----|
| www | github.com/wheelofheaven/www.wheelofheaven.io |
| api | github.com/wheelofheaven/api.wheelofheaven.io |
| assets | github.com/wheelofheaven/assets.wheelofheaven.io |
| bifrost | github.com/wheelofheaven/bifrost |
| data-content | github.com/wheelofheaven/data-content |
| data-library | github.com/wheelofheaven/data-library |
| data-images | github.com/wheelofheaven/data-images |
| data-cinematics | github.com/wheelofheaven/data-cinematics |
| data-sources | github.com/wheelofheaven/data-sources (private) |
| data-bibliography | github.com/wheelofheaven/data-bibliography (legacy) |
| docs | github.com/wheelofheaven/docs |
| .claude | github.com/wheelofheaven/.claude |
| .github | github.com/wheelofheaven/.github (org profile + issue templates) |
| utilities | github.com/wheelofheaven/utilities |
| reference | github.com/wheelofheaven/reference (private) |
| epub.wheelofheaven | github.com/wheelofheaven/epub.wheelofheaven |
| ingest | github.com/wheelofheaven/ingest |
| raw-media | github.com/wheelofheaven/raw-media |
| genesis | github.com/wheelofheaven/genesis |
