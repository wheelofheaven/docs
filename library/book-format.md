# Book Format

Split book format for paragraph-level content and deep linking.

## Directory Structure

```
data-library/
├── catalog.json
└── the-book-which-tells-the-truth/
    ├── _meta.json           # Book metadata
    ├── chapter-1.json       # Chapter content
    ├── chapter-2.json
    ├── chapter-3.json
    ├── chapter-4.json
    ├── chapter-5.json
    ├── chapter-6.json
    └── chapter-7.json
```

## Book Metadata (_meta.json)

```json
{
  "slug": "the-book-which-tells-the-truth",
  "code": "TBWTT",
  "refId": "TBWTT",
  "titles": {
    "fr": "Le Livre Qui Dit la Vérité",
    "en": "The Book Which Tells the Truth",
    "de": "Das Buch, das die Wahrheit verkündet"
  },
  "publicationYear": 1973,
  "primaryLang": "fr",
  "schema": ["book", "chapters", "paragraphs"],
  "revision": 1,
  "updated": "2026-01-24T08:57:31Z",
  "chapterCount": 7,
  "paragraphCount": 1029,
  "chapterFiles": [
    {
      "n": 1,
      "file": "chapter-1.json",
      "title": "La Rencontre",
      "paragraphs": 62
    },
    {
      "n": 2,
      "file": "chapter-2.json",
      "title": "La Vérité",
      "paragraphs": 113
    }
  ]
}
```

## Chapter Format (chapter-N.json)

```json
{
  "n": 1,
  "bookSlug": "the-book-which-tells-the-truth",
  "bookCode": "TBWTT",
  "refId": "TBWTT-1",
  "title": "La Rencontre",
  "i18n": {
    "en": "The Encounter",
    "de": "Die Begegnung"
  },
  "paragraphs": [
    {
      "n": 1,
      "speaker": "Narrator",
      "text": "Depuis l'âge de neuf ans...",
      "i18n": {
        "en": "Since the age of nine...",
        "de": ""
      },
      "refId": "TBWTT-1:1"
    },
    {
      "n": 2,
      "speaker": "Narrator",
      "text": "Si j'allais, ce matin...",
      "i18n": {
        "en": "On the morning of...",
        "de": ""
      },
      "refId": "TBWTT-1:2"
    }
  ]
}
```

## Reference ID Format

```
{BOOK_CODE}-{chapter}:{paragraph}
```

Examples:
- `TBWTT-1:5` - Book 1, Chapter 1, Paragraph 5
- `TBWTT-3:100` - Book 1, Chapter 3, Paragraph 100

## Paragraph Schema

| Field | Type | Description |
|-------|------|-------------|
| `n` | number | Paragraph number (1-indexed) |
| `speaker` | string | Who is speaking (Narrator, Yahweh, etc.) |
| `text` | string | Original language text |
| `i18n` | object | Translations keyed by language code |
| `refId` | string | Canonical reference ID |

## Speaker Types

- `Narrator` - Narrative text
- `Yahweh` - Yahweh speaking
- `Elohim` - Elohim (collective)
- `Claude` - Claude Vorilhon
- `Dialogue` - Conversation marker

## URL Deep Linking

The reader supports deep links to paragraphs:

```
/library/the-book-which-tells-the-truth/#TBWTT-1:5
/library/the-book-which-tells-the-truth/#c1p5
```

Both formats are supported:
- `#TBWTT-1:5` - Reference ID format
- `#c1p5` - Short format (chapter 1, paragraph 5)

## Translation Status

Empty string `""` indicates translation not yet complete:

```json
"i18n": {
  "en": "Translated text here",
  "de": "",  // Not translated
  "es": ""   // Not translated
}
```

## Adding New Content

### 1. Create Metadata

Create `_meta.json` with book info and chapter index.

### 2. Create Chapters

Create `chapter-N.json` for each chapter with paragraph array.

### 3. Update Catalog

Add book entry to `catalog.json`.

### 4. Validate

```bash
# Check JSON syntax
python -m json.tool book-name/_meta.json
python -m json.tool book-name/chapter-1.json
```

### 5. Deploy

Update submodule pointers and push.
