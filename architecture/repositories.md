# Repository Structure

Complete inventory of Wheel of Heaven repositories.

## Core Repositories

### www.wheelofheaven.io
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

**Stats:** 1,251 pages, 86 sections, 9 languages

### api.wheelofheaven.io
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
- `/v1/wiki/` - Wiki entries (101)
- `/v1/timeline/` - Timeline ages (14)
- `/v1/traditions/` - Religious traditions (4)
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
├── wiki/                    # 102 encyclopedia entries
├── timeline/                # 15 age pages
├── resources/               # 68 resource entries
├── essentials/              # 7 quick guides
├── explainers/              # 2 in-depth articles
├── de/                      # German translations
├── es/                      # Spanish translations
├── fr/                      # French translations
├── ja/                      # Japanese translations
├── ko/                      # Korean translations
├── ru/                      # Russian translations
├── zh/                      # Simplified Chinese
├── zh-Hant/                 # Traditional Chinese
├── i18n/
│   └── glossary.json        # Term translations
├── scripts/
│   ├── validate.py          # Content validation
│   └── i18n_dashboard.py    # Translation coverage
└── .github/
    └── workflows/
        └── validate.yml     # CI validation
```

**Stats:** 1,330 markdown files, ~83% translated (6 languages)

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
Image processing pipeline.

```
data-images/
├── sources/                 # Original images
├── raw/                     # Unprocessed uploads
├── processed/               # Optimized output
├── scripts/
│   ├── process_images.py    # AVIF/WebP conversion
│   └── deploy_to_cdn.py     # CDN upload
└── manifest.yaml            # Processing config
```

## Support Repositories

### .claude
AI assistant context and documentation.

```
.claude/
├── README.md
├── architecture/            # System docs
├── plans/                   # Implementation plans
├── todos/                   # Task tracking
└── roadmap/                 # Q1 2026 roadmap
```

### docs
This documentation repository.

### utilities
One-off maintenance scripts.

```
utilities/
├── bulk_add_menu_identifiers.py
├── frontmatter_description_translator.py
├── frontmatter_title_replacer.py
├── wiki_article_translator.py
├── seo-audit/
└── sitemap-tools/
```

### reference
Private visual reference collection (art inspiration).

## Repository URLs

| Repo | URL |
|------|-----|
| www | github.com/wheelofheaven/www.wheelofheaven.io |
| api | github.com/wheelofheaven/api.wheelofheaven.io |
| bifrost | github.com/wheelofheaven/bifrost |
| data-content | github.com/wheelofheaven/data-content |
| data-library | github.com/wheelofheaven/data-library |
| data-images | github.com/wheelofheaven/data-images |
| docs | github.com/wheelofheaven/docs |
| .claude | github.com/wheelofheaven/.claude |
