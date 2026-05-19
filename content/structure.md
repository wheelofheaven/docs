# Content Structure

Organization and conventions for Wheel of Heaven content.

## Directory Layout

```
data-content/
├── wiki/                    # Encyclopedia entries
│   ├── _index.md            # Section index
│   ├── elohim.md
│   ├── raelism.md
│   └── ...
├── timeline/                # Precessional ages
│   ├── _index.md
│   ├── age-of-aquarius.md
│   └── ...
├── library/                 # Sacred and primary texts
│   ├── _index.md
│   └── ...
├── articles/                # Long-form essays (idea-driven, evergreen)
│   ├── _index.md
│   └── ...
├── news/                    # Newsroom dispatches (event-driven, decays)
│   ├── _index.md
│   └── ...
├── sources/                 # Bibliography section index (page driven by data/sources.json)
│   └── _index.md
├── de/                      # German translations
│   ├── wiki/
│   ├── timeline/
│   └── ...
├── es/                      # Spanish
├── fr/                      # French
├── ja/                      # Japanese
├── ko/                      # Korean
├── ru/                      # Russian
├── zh/                      # Simplified Chinese
├── zh-Hant/                 # Traditional Chinese
├── he/                      # Hebrew (RTL)
└── i18n/
    └── glossary.json        # Term translations
```

## Content Types

### Wiki Entries

Encyclopedia-style definitions of terms, concepts, and entities.

**Location:** `wiki/*.md`

**Frontmatter:**
```toml
+++
title = "Elohim"
description = "Biblical Hebrew term for the creators of life on Earth"
template = "wiki-page.html"

[extra]
category = "Core Concepts"
see_also = [
    { title = "Yahweh", path = "/wiki/yahweh/" }
]
+++
```

### Timeline Ages

Precessional ages in the cosmic chronology.

**Location:** `timeline/*.md`

**Frontmatter:**
```toml
+++
title = "Age of Aquarius"
description = "The current age of revelation (1945-4105 CE)"
template = "timeline-section.html"
weight = 12

[extra]
start_year = "1945"
end_year = "4105"
zodiac_sign = "aquarius"
symbol = "♒"
+++
```

### Articles

Long-form essays and explainers — idea-driven, evergreen.

**Location:** `articles/*.md`

**Frontmatter:**
```toml
+++
title = "Article title"
description = "What this piece argues, in 150–160 chars"
template = "articles-page.html"
date = 2026-05-01

[extra]
summary = "TLDR for AI extraction"
claim_type = "inferred"   # direct | inferred | speculative
+++
```

### Newsroom Dispatches

Current events read through the canon — event-driven, decays. 300–800 words.

**Location:** `news/*.md`

**Required frontmatter:** `event_date`, `event_type`, `claim_type`, `canon_links`,
`sources`. See [Newsroom Dispatch](https://github.com/wheelofheaven/www.wheelofheaven.io/blob/main/.claude/rules/content.md)
in the parent repo for the full spec.

### Sources

The `/sources/` page is JSON-driven — its content comes from `data/sources.json`
built by `scripts/build_sources.py` in the www repo. `content/sources/` contains
only the section `_index.md`; individual bibliography entries are not authored as
Markdown.

## Translations

### File Naming

Translations mirror English structure:

```
wiki/elohim.md           # English source
de/wiki/elohim.md        # German translation
fr/wiki/elohim.md        # French translation
```

### Translation Coverage

Run the dashboard:
```bash
python scripts/i18n_dashboard.py
```

Coverage varies by language; run the dashboard for current numbers.
Hebrew (`he`) is the most recent addition and ships RTL across the
theme; coverage is currently section-indexes only.

### Glossary

Key terms with translations in `i18n/glossary.json`:

```json
{
  "terms": [
    {
      "id": "elohim",
      "translations": {
        "en": "Elohim",
        "de": "Elohim",
        "ja": "エロヒム"
      }
    }
  ]
}
```

## File Naming Conventions

- Use lowercase
- Use hyphens for spaces: `age-of-aquarius.md`
- Match URL slugs
- Keep names short but descriptive

## Section Index Files

Each section needs `_index.md`:

```toml
+++
title = "Wiki"
description = "Encyclopedia of terms and concepts"
template = "wiki-section.html"
sort_by = "title"
+++

Optional section introduction text.
```

## Content Guidelines

### Titles
- Clear and concise
- Under 60 characters for SEO

### Descriptions
- 150-160 characters
- Include primary keyword
- Describe content value

### Body Content
- Use markdown headings (## for h2)
- Link to related wiki entries
- Include references for claims
- Use shortcodes for special content

See [Frontmatter Guide](frontmatter.md) for details.
