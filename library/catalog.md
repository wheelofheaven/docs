# Library Catalog System

The library system provides a book reader with study tools.

## Overview

- **Repository:** data-library
- **Format:** JSON
- **Books:** 6 in catalog (1 complete)
- **Features:** Bookmarks, highlights, progress tracking

## Catalog Structure

**catalog.json:**
```json
{
  "version": "1.0",
  "updated": "2026-01-24",
  "traditions": [...],
  "collections": [...],
  "books": [...]
}
```

### Traditions

Religious/philosophical groupings:

```json
{
  "id": "raelian",
  "name": "Raëlian",
  "description": "Scriptures of the Raëlian Movement",
  "color": "#f9c74f"
}
```

Available: `raelian`, `biblical`, `apocrypha`, `ancient-astronaut`

### Collections

Book series or groupings:

```json
{
  "id": "raelian-canon",
  "name": "Raëlian Canon",
  "tradition": "raelian",
  "books": ["the-book-which-tells-the-truth", "extraterrestrials-took-me-to-their-planet"]
}
```

### Books

Individual book entries:

```json
{
  "slug": "the-book-which-tells-the-truth",
  "code": "TBWTT",
  "title": "The Book Which Tells the Truth",
  "author": "Claude Vorilhon (Raël)",
  "tradition": "raelian",
  "collection": "raelian-canon",
  "publicationYear": 1973,
  "originalTitle": "Le Livre Qui Dit la Vérité",
  "primaryLang": "fr",
  "availableLangs": ["fr", "en", "de", "es", "ru", "ja", "zh"],
  "completeLangs": ["fr", "en"],
  "chapters": 7,
  "paragraphs": 1029,
  "status": "complete",
  "format": "split"
}
```

## Book Status

| Status | Meaning |
|--------|---------|
| `complete` | Fully digitized |
| `in-progress` | Being digitized |
| `planned` | Not yet started |

## Reference IDs

Each book has a code for references:

| Book | Code | Example Reference |
|------|------|-------------------|
| The Book Which Tells the Truth | TBWTT | TBWTT-1:5 |
| Extraterrestrials Took Me... | ETMTP | ETMTP-2:10 |

Format: `{CODE}-{chapter}:{paragraph}`

## API Access

Get catalog:
```
GET https://api.wheelofheaven.world/v1/traditions/
```

## Template Usage

In Zola templates:
```tera
{% set catalog = load_data(path="data/library/catalog.json") %}

{% for book in catalog.books %}
  <div class="book">{{ book.title }}</div>
{% endfor %}
```

## Adding a New Book

1. Add entry to `catalog.json`
2. Create book directory with `_meta.json` and chapter files
3. Update submodule pointers in www/api
4. Rebuild and deploy

See [Book Format](book-format.md) for chapter file structure.
