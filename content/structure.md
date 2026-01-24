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
├── timeline/                # Historical ages
│   ├── _index.md
│   ├── age-of-aquarius.md
│   └── ...
├── resources/               # External resources
│   ├── _index.md
│   └── ...
├── essentials/              # Quick guides
│   ├── _index.md
│   └── at-a-glance/
├── explainers/              # In-depth articles
│   ├── _index.md
│   └── ...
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

### Resources

External books, videos, websites related to topics.

**Location:** `resources/*.md`

**Frontmatter:**
```toml
+++
title = "Chariots of the Gods"
description = "Classic ancient astronaut book by Erich von Däniken"
template = "resources-page.html"

[extra]
medium = "nonfiction-book"
author = "Erich von Däniken"
publication_year = "1968"
topics = ["ancient-astronauts", "archaeology"]
+++
```

### Essentials

Quick reference guides for newcomers.

**Location:** `essentials/*.md` or `essentials/at-a-glance/*.md`

### Explainers

In-depth articles exploring specific topics.

**Location:** `explainers/*.md`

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

Current coverage:
| Language | Coverage |
|----------|----------|
| de, fr | ~83% |
| es, ja, ru, zh | ~83% |
| ko, zh-Hant | ~3% |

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
