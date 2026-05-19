# Architecture Overview

The Wheel of Heaven ecosystem uses a modular architecture with Git submodules to share content and themes across multiple sites.

## High-Level Architecture

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                           WHEEL OF HEAVEN ECOSYSTEM                          │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  ┌─────────────────────────────────────────────────────────────────────┐    │
│  │                        CLOUDFLARE PAGES                              │    │
│  │  ┌─────────────────┐ ┌─────────────────┐ ┌─────────────────┐        │    │
│  │  │      www        │ │       api       │ │     assets      │        │    │
│  │  │  Static Site    │ │    JSON API     │ │      CDN        │        │    │
│  │  │  1,251 pages    │ │   REST endpoints│ │  Images/Media   │        │    │
│  │  └────────┬────────┘ └────────┬────────┘ └────────┬────────┘        │    │
│  └───────────┼───────────────────┼───────────────────┼──────────────────┘    │
│              │                   │                   │                       │
│  ┌───────────┴───────────────────┴───────────────────┴──────────────────┐    │
│  │                         BUILD LAYER (Zola)                            │    │
│  │  ┌─────────────────┐ ┌─────────────────┐ ┌─────────────────┐         │    │
│  │  │ www.wheelof...  │ │ api.wheelof...  │ │ data-images     │         │    │
│  │  │   ├── themes/   │ │   ├── data/     │ │   ├── sources/  │         │    │
│  │  │   │   └── bifrost│ │   │   ├── content│ │   ├── processed/│         │    │
│  │  │   ├── content/  │ │   │   └── library│ │   └── scripts/  │         │    │
│  │  │   └── data/     │ │   └── templates/│ │                  │         │    │
│  │  │       └── library│ │                 │ │                  │         │    │
│  │  └─────────────────┘ └─────────────────┘ └─────────────────┘         │    │
│  └──────────────────────────────────────────────────────────────────────┘    │
│              │                   │                                           │
│  ┌───────────┴───────────────────┴──────────────────────────────────────┐    │
│  │                      SHARED SUBMODULES                                │    │
│  │  ┌─────────────────┐ ┌─────────────────┐ ┌─────────────────┐         │    │
│  │  │   bifrost       │ │  data-content   │ │  data-library   │         │    │
│  │  │   (theme)       │ │  (markdown)     │ │  (books JSON)   │         │    │
│  │  │                 │ │                 │ │                 │         │    │
│  │  │ • templates/    │ │ • wiki/         │ │ • catalog.json  │         │    │
│  │  │ • sass/         │ │ • timeline/     │ │ • books/        │         │    │
│  │  │ • static/js/    │ │ • articles/     │ │   └── chapters/ │         │    │
│  │  │ • shortcodes/   │ │ • news/         │ │                 │         │    │
│  │  │                 │ │ • library/      │ │                 │         │    │
│  │  │                 │ │ • i18n/         │ │                 │         │    │
│  │  └─────────────────┘ └─────────────────┘ └─────────────────┘         │    │
│  └──────────────────────────────────────────────────────────────────────┘    │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘
```

## Data Flow

```
┌──────────────┐     ┌──────────────┐     ┌──────────────┐     ┌──────────────┐
│   Author     │────▶│ data-content │────▶│  Zola Build  │────▶│  Cloudflare  │
│   (Markdown) │     │  (Git repo)  │     │   (Static)   │     │   (CDN)      │
└──────────────┘     └──────────────┘     └──────────────┘     └──────────────┘
                            │
                            ▼
                     ┌──────────────┐
                     │  Validation  │
                     │  (CI/CD)     │
                     └──────────────┘
```

## Submodule Relationships

```
www.wheelofheaven.io
├── content/           → data-content (submodule)
├── data/library/      → data-library (submodule)
└── themes/bifrost/    → bifrost (submodule)

api.wheelofheaven.io
├── data/content/      → data-content (submodule)
└── data/library/      → data-library (submodule)
```

## Key Design Decisions

### 1. Content as Submodules
- Single source of truth for content
- Shared between www and api
- Independent versioning

### 2. Theme Extraction (Bifrost)
- Reusable across projects
- Decoupled from content
- Versioned separately

### 3. Split Book Format
- Paragraph-level granularity
- Deep linking support (TBWTT-1:5)
- Multi-language ready

### 4. Static-First
- No server-side processing
- Edge caching via Cloudflare
- Fast global delivery

## Component Responsibilities

| Component | Responsibility |
|-----------|----------------|
| www | User-facing knowledge base |
| api | Machine-readable JSON endpoints |
| assets | Image CDN with format optimization |
| bifrost | Templates, styles, JavaScript |
| data-content | Markdown content (1,330 files) |
| data-library | Book data (catalog + chapters) |
| data-images | Image processing pipeline |

## Build Process

1. **Content authored** in data-content (Markdown)
2. **Submodules updated** in www/api repos
3. **Zola builds** static HTML/JSON
4. **Cloudflare deploys** on git push
5. **CDN caches** at edge locations

See [Build Pipeline](../pipelines/build-pipeline.md) for details.
