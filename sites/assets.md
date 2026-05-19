# assets.wheelofheaven.world

CDN for serving optimized images and static assets.

## Overview

- **URL:** https://assets.wheelofheaven.world
- **Hosting:** Cloudflare Pages
- **Purpose:** Image CDN with format optimization

## Image Formats

All images are served in multiple formats for optimal performance:

| Format | Use Case | Browser Support |
|--------|----------|-----------------|
| AVIF | Best compression | Modern browsers |
| WebP | Good compression | Wide support |
| JPG | Fallback | Universal |

## URL Structure

```
https://assets.wheelofheaven.world/images/{category}/{image-name}.{ext}
```

**Categories:**
- `wiki/` - Wiki article images
- `timeline/` - Timeline illustrations
- `resources/` - Resource thumbnails
- `brand/` - Logos and branding

## Usage in Templates

The Bifrost theme's `figure` shortcode handles format selection:

```html
{{ figure(src="wiki/elohim-creation", caption="The Elohim creating life") }}
```

Generates:
```html
<picture>
  <source srcset="https://assets.wheelofheaven.world/images/wiki/elohim-creation.avif" type="image/avif">
  <source srcset="https://assets.wheelofheaven.world/images/wiki/elohim-creation.webp" type="image/webp">
  <img src="https://assets.wheelofheaven.world/images/wiki/elohim-creation.jpg" loading="lazy">
</picture>
```

## Configuration

**www config.toml:**
```toml
[extra]
cdn_url = "https://assets.wheelofheaven.world"
```

## Image Processing Pipeline

Images are processed via `data-images` repository:

```
data-images/
├── sources/          # Original high-res images
├── raw/              # Unprocessed uploads
├── processed/        # Optimized output
│   ├── wiki/
│   │   ├── image.avif
│   │   ├── image.webp
│   │   └── image.jpg
│   └── timeline/
└── scripts/
    ├── process_images.py    # Optimization
    └── deploy_to_cdn.py     # Upload to CDN
```

### Processing Script

```bash
python scripts/process_images.py --input raw/ --output processed/
```

Features:
- AVIF/WebP/JPG generation
- Thumbnail creation
- Optional grain filter
- Quality optimization

### Deployment Script

```bash
python scripts/deploy_to_cdn.py --source processed/
```

## Caching Strategy

### Cloudflare Settings

| Setting | Value |
|---------|-------|
| Cache TTL | 1 year |
| Browser TTL | 1 month |
| Cache Level | Cache Everything |

### Cache Headers

```
Cache-Control: public, max-age=31536000, immutable
```

Images are considered immutable - new versions get new filenames.

## Performance Benefits

1. **Edge Caching:** Served from nearest Cloudflare POP
2. **Format Negotiation:** Browser gets optimal format
3. **Lazy Loading:** Images load on scroll
4. **Compression:** AVIF ~50% smaller than JPG

## Directory Structure

```
assets.wheelofheaven.io/
├── images/
│   ├── wiki/
│   ├── timeline/
│   ├── resources/
│   └── brand/
└── _headers           # Cache configuration
```
