# Bifrost Theme

A multilingual knowledge base theme for Zola, named after the rainbow bridge in Norse mythology.

## Overview

- **Repository:** github.com/wheelofheaven/bifrost
- **License:** CC0-1.0 (Public Domain)
- **Zola Version:** 0.19.0+
- **Languages:** 10 supported

## Features

- **Multilingual** - 10 languages with RTL handling for Hebrew (`he`)
- **Dark/Light Mode** - System-aware with manual toggle
- **Responsive** - Mobile-first design
- **Accessible** - WCAG 2.1 AA compliant
- **SEO Optimized** - JSON-LD schemas, meta tags
- **PWA Ready** - Offline support, installable

## Installation

Add as a Git submodule:

```bash
git submodule add https://github.com/wheelofheaven/bifrost themes/bifrost
```

Update `config.toml`:
```toml
theme = "bifrost"
```

## Directory Structure

```
bifrost/
├── theme.toml              # Theme metadata
├── templates/
│   ├── base.html           # Root template
│   ├── index.html          # Homepage
│   ├── 404.html            # Error page
│   ├── *-section.html      # Section templates
│   ├── *-page.html         # Page templates
│   ├── macros/             # Reusable macros
│   ├── partials/           # Included partials
│   │   ├── schema/         # JSON-LD schemas
│   │   └── icons/          # SVG icons
│   └── shortcodes/         # Markdown shortcodes
├── sass/                   # SCSS (7-1 architecture)
│   ├── main.scss           # Entry point
│   ├── abstracts/          # Variables, mixins
│   ├── base/               # Reset, typography
│   ├── components/         # UI components
│   ├── layout/             # Navbar, footer
│   ├── pages/              # Page-specific
│   ├── themes/             # Light/dark
│   └── vendors/            # Third-party
└── static/
    └── js/                 # JavaScript modules
```

## Templates

### Section Templates

| Template | Section |
|----------|---------|
| `wiki-section.html` | Wiki index |
| `timeline-section.html` | Timeline/ages index |
| `library-section.html` | Book library index |
| `articles-section.html` | Articles index |
| `news-section.html` | Newsroom dispatches index |
| `sources-section.html` | JSON-driven bibliography page |

### Page Templates

| Template | Content Type |
|----------|--------------|
| `wiki-page.html` | Wiki entries |
| `timeline-page.html` | Precessional ages |
| `library-book.html` | Book reader |
| `articles-page.html` | Long-form essays |
| `news-page.html` | Newsroom dispatches |
| `info-page.html` | Standalone pages (about, press, contact, etc.) |

## Shortcodes

| Shortcode | Usage |
|-----------|-------|
| `figure` | Responsive images with CDN |
| `cite` | Citation references |
| `definition` | Term definitions |
| `info` | Info boxes |
| `link` | Internal links |
| `ref` | Cross-references |
| `reference` | Bibliography entries |
| `author` | Author attribution |
| `library` | Library links |

### Figure Shortcode

```markdown
{{ figure(src="wiki/elohim", caption="The Elohim") }}
```

Generates responsive `<picture>` with AVIF/WebP/JPG sources.

## JavaScript Modules

| Module | Purpose |
|--------|---------|
| `navbar.js` | Navigation behavior |
| `search.js` | Client-side search |
| `library-reader.js` | Book reading UI |
| `library-storage.js` | Persistence layer |
| `library-study-tools.js` | Bookmarks, highlights |
| `library-search.js` | In-book search |
| `pwa.js` | Service worker |
| `toc-scroll-spy.js` | ToC highlighting |
| `to-top.js` | Scroll to top |
| `timeline.js` | Timeline interactions |
| `reading-list.js` | Reading list feature |

## Configuration Options

**theme.toml:**
```toml
[extra]
multilingual = true
dark_mode = true
search = true
responsive = true
palette = "bifrost"
sections = ["wiki", "timeline", "library", "articles", "news", "sources"]
```

## Customization

### Colors

Edit `sass/abstracts/_colors.scss`:
```scss
$yellow: #f9c74f;
$pink: #f72585;
$lavender: #b5a7d5;
// ... Bifrost palette
```

### Spacing

Edit `sass/abstracts/_variables.scss`:
```scss
$spacing-md: 1rem;
$spacing-lg: 1.5rem;
$border-radius-md: 0.5rem;
```

See [Styling Guide](styling.md) for details.
