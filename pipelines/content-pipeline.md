# Content Pipeline

Workflow for creating, editing, and publishing content.

## Pipeline Overview

```
┌─────────────┐     ┌─────────────┐     ┌─────────────┐     ┌─────────────┐
│   Author    │────▶│   Review    │────▶│  Validate   │────▶│   Publish   │
│   (Write)   │     │   (PR)      │     │   (CI)      │     │   (Deploy)  │
└─────────────┘     └─────────────┘     └─────────────┘     └─────────────┘
```

## Content Authoring

### 1. Clone Repository

```bash
git clone git@github.com:wheelofheaven/data-content.git
cd data-content
```

### 2. Create/Edit Content

Wiki entry example:
```bash
cat > wiki/new-term.md << 'EOF'
+++
title = "New Term"
description = "Brief description of the term"
template = "wiki-page.html"

[extra]
category = "Category Name"
+++

Main content goes here.

## Section Heading

More content with [internal links](/wiki/related-term/).
EOF
```

### 3. Validate Locally

```bash
python scripts/validate.py
```

Checks:
- Frontmatter fields
- Internal links
- Description length
- Title length

### 4. Commit and Push

```bash
git add wiki/new-term.md
git commit -m "Add wiki entry for New Term"
git push
```

## Review Process

### Pull Request Workflow

1. Create feature branch
2. Make changes
3. Open PR against `main`
4. CI validation runs
5. Review and merge

### CI Validation

`.github/workflows/validate.yml` runs:
- Frontmatter validation
- Link checking
- Translation coverage report

## Translation Workflow

### 1. Identify Missing Translations

```bash
python scripts/i18n_dashboard.py
```

### 2. Create Translation

Mirror the English file structure:
```bash
mkdir -p de/wiki
cp wiki/elohim.md de/wiki/elohim.md
# Edit with German translation
```

### 3. Translation Requirements

Translations need:
- `title` (translated)
- `description` (translated)
- Body content (translated)

Template is inherited from English source.

### 4. Use Glossary

Check `i18n/glossary.json` for consistent term translations.

## Publishing

### Automatic Deployment

1. Push to `main` in data-content
2. Update submodule in www:
   ```bash
   cd www.wheelofheaven.io
   git submodule update --remote content
   git add content
   git commit -m "Update content"
   git push
   ```
3. Cloudflare Pages deploys automatically

### Manual Deployment

If needed, trigger rebuild in Cloudflare dashboard:
1. Go to Pages project
2. Click "Retry deployment"

## Content Types Checklist

### New Wiki Entry

- [ ] Create `wiki/term-name.md`
- [ ] Add required frontmatter (title, description, template)
- [ ] Add `[extra]` fields (category, see_also)
- [ ] Write content with internal links
- [ ] Run validation
- [ ] Commit and push
- [ ] Update www submodule

### New Timeline Entry

- [ ] Create `timeline/age-name.md`
- [ ] Add frontmatter with dates, zodiac
- [ ] Include figure shortcodes for images
- [ ] Run validation
- [ ] Commit and push

### New Translation

- [ ] Create matching file in `{lang}/{section}/`
- [ ] Translate title and description
- [ ] Translate body content
- [ ] Use glossary terms
- [ ] Run validation

## Quality Checklist

- [ ] Title under 60 characters
- [ ] Description 150-160 characters
- [ ] Internal links working
- [ ] Images have alt text
- [ ] Content is accurate
- [ ] Spelling/grammar checked
