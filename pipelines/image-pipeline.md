# Image Pipeline

Processing workflow for optimizing and deploying images.

## Pipeline Overview

```
┌─────────────┐     ┌─────────────┐     ┌─────────────┐     ┌─────────────┐
│   Source    │────▶│   Process   │────▶│   Deploy    │────▶│     CDN     │
│   Images    │     │   (Python)  │     │   (Upload)  │     │   (Edge)    │
└─────────────┘     └─────────────┘     └─────────────┘     └─────────────┘
     raw/           AVIF/WebP/JPG       assets.wheel...     Global cache
```

## Repository Structure

```
data-images/
├── sources/              # High-res originals (archive)
├── raw/                  # Images to process
├── processed/            # Optimized output
│   ├── wiki/
│   ├── timeline/
│   └── resources/
├── scripts/
│   ├── process_images.py    # Optimization
│   └── deploy_to_cdn.py     # Upload
└── manifest.yaml            # Processing config
```

## Processing Script

### Usage

```bash
python scripts/process_images.py --input raw/ --output processed/
```

### Features

- **Format conversion:** AVIF, WebP, JPG
- **Thumbnails:** Multiple sizes
- **Optimization:** Quality/size balance
- **Grain filter:** Optional film grain effect

### Configuration

**manifest.yaml:**
```yaml
processing:
  quality:
    avif: 75
    webp: 80
    jpg: 85
  sizes:
    full: 1920
    large: 1280
    medium: 800
    thumb: 400
  grain:
    enabled: false
    intensity: 0.05
```

## Output Formats

| Format | Use Case | Compression |
|--------|----------|-------------|
| AVIF | Modern browsers | Best (~50% smaller) |
| WebP | Wide support | Good (~30% smaller) |
| JPG | Fallback | Baseline |

## Deployment Script

### Usage

```bash
python scripts/deploy_to_cdn.py --source processed/
```

### Process

1. Scans processed directory
2. Uploads to assets.wheelofheaven.world
3. Organizes by category (wiki/, timeline/, etc.)
4. Sets cache headers

## Using Images in Content

### Figure Shortcode

```markdown
{{ figure(src="wiki/elohim-creation", caption="The Elohim creating life") }}
```

The shortcode:
1. Prepends CDN URL from config
2. Generates `<picture>` with sources
3. Handles lazy loading

### Generated HTML

```html
<figure class="figure">
  <picture>
    <source srcset="https://assets.wheelofheaven.world/images/wiki/elohim-creation.avif" type="image/avif">
    <source srcset="https://assets.wheelofheaven.world/images/wiki/elohim-creation.webp" type="image/webp">
    <img src="https://assets.wheelofheaven.world/images/wiki/elohim-creation.jpg"
         alt="The Elohim creating life"
         loading="lazy"
         decoding="async">
  </picture>
  <figcaption>The Elohim creating life</figcaption>
</figure>
```

## Workflow

### Adding New Images

1. **Source image:** Add to `raw/` directory
2. **Process:** Run processing script
3. **Verify:** Check output in `processed/`
4. **Deploy:** Run deployment script
5. **Use:** Reference in content with figure shortcode

### Naming Convention

```
{category}-{descriptive-name}.{ext}

Examples:
wiki-elohim-symbol.jpg
timeline-age-of-aquarius-constellation.jpg
resources-book-cover-chariots.jpg
```

## Image Guidelines

### Resolution

- Minimum: 800px wide
- Recommended: 1920px wide
- Maximum: 4000px (will be resized)

### File Size

- Raw input: Any size
- Processed output: Optimized automatically
- Target: Under 200KB for full-size AVIF

### Content

- Clear, high-quality images
- Relevant to content
- Properly licensed or created

## Troubleshooting

### "Image not found" on site

1. Check CDN URL in config.toml
2. Verify image was deployed
3. Check filename spelling (case-sensitive)

### Poor image quality

1. Start with higher resolution source
2. Adjust quality settings in manifest
3. Re-process and deploy

### Large file sizes

1. Use AVIF format (best compression)
2. Reduce dimensions if not needed
3. Increase compression (lower quality number)
