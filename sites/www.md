# www.wheelofheaven.io

The main public-facing knowledge base website.

## Overview

- **URL:** https://www.wheelofheaven.io
- **Generator:** Zola v0.22.0
- **Hosting:** Cloudflare Pages
- **Theme:** Bifrost
- **Languages:** 9

## Content Sections

| Section | Path | Template | Count |
|---------|------|----------|-------|
| Wiki | `/wiki/` | `wiki-page.html` | 102 |
| Timeline | `/timeline/` | `timeline-section.html` | 15 |
| Library | `/library/` | `library-book.html` | 6 books |
| Resources | `/resources/` | `resources-page.html` | 68 |
| Essentials | `/essentials/` | `essentials-page.html` | 7 |
| Explainers | `/explainers/` | `explainer-page.html` | 2 |

## Configuration

**config.toml:**
```toml
base_url = "https://www.wheelofheaven.io"
default_language = "en"
theme = "bifrost"
compile_sass = true
build_search_index = true
generate_feeds = true

[search]
index_format = "fuse_json"

[extra]
cdn_url = "https://assets.wheelofheaven.io"
```

## Build Commands

```bash
# Development server (port 1199)
mise run serve

# Production build
mise run build

# Check for issues
mise run check

# Clean build artifacts
mise run clean
```

## Features

### Search
- Client-side search using Fuse.js
- Index includes all content sections
- Keyboard shortcut: `/`

### Dark/Light Mode
- System-aware default
- Manual toggle in navbar
- Persisted in localStorage

### Library Reader
- Paragraph-level navigation
- Keyboard shortcuts (j/k/n/p)
- Bookmarks and highlights
- Reading progress tracking
- Font size preferences

### PWA Support
- Offline page
- Installable
- Service worker caching

### SEO/AEO
- JSON-LD schemas per content type
- AI extraction meta tags
- Speakable content markup
- Comprehensive meta tags

## Directory Structure

```
www.wheelofheaven.io/
├── config.toml
├── mise.toml
├── content/                 # → data-content submodule
├── data/
│   └── library/             # → data-library submodule
├── themes/
│   └── bifrost/             # → bifrost submodule
├── static/
│   ├── brand/
│   │   ├── logo.png
│   │   └── favicon.ico
│   ├── fonts/
│   └── map/
└── public/                  # Build output (gitignored)
```

## Submodule Management

```bash
# Update all submodules
git submodule update --remote

# Update specific submodule
git submodule update --remote content

# After updating, commit the pointer change
git add content && git commit -m "Update content submodule"
```

## Deployment

Automatic deployment on push to `main`:

1. GitHub push triggers Cloudflare Pages
2. Build command: `curl -sL [zola-url] | tar xz && ./zola build`
3. Output directory: `public/`
4. Deployed to edge network

See [Cloudflare Pages](../hosting/cloudflare-pages.md) for details.
