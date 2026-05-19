# Caching Strategy

Overview of CDN and browser caching configuration.

## Cache Layers

```
┌─────────────┐     ┌─────────────┐     ┌─────────────┐     ┌─────────────┐
│   Browser   │────▶│  Cloudflare │────▶│   Origin    │────▶│   Source    │
│   Cache     │     │   Edge      │     │   (Pages)   │     │   (Git)     │
└─────────────┘     └─────────────┘     └─────────────┘     └─────────────┘
     Local           Global CDN         Build Output        Repository
```

## Cache Configuration by Site

### www.wheelofheaven.world

| Asset Type | Browser TTL | Edge TTL | Strategy |
|------------|-------------|----------|----------|
| HTML pages | 0 | Deploy purge | Always fresh |
| CSS/JS | 1 year | 1 year | Hashed filenames |
| Fonts | 1 year | 1 year | Immutable |
| Images | 1 month | 1 year | Long-lived |

### api.wheelofheaven.world

| Endpoint | Browser TTL | Edge TTL | Header |
|----------|-------------|----------|--------|
| `/v1/*` | 1 hour | 1 hour | `max-age=3600` |

**static/_headers:**
```
/v1/*
  Cache-Control: public, max-age=3600
```

### assets.wheelofheaven.world

| Asset Type | Browser TTL | Edge TTL | Header |
|------------|-------------|----------|--------|
| All images | 1 year | 1 year | `max-age=31536000, immutable` |

Images are immutable - updates get new filenames.

## Cloudflare Cache Settings

### Page Rules (if needed)

```
URL: assets.wheelofheaven.world/*
Setting: Cache Level = Cache Everything
Edge TTL: 1 month
Browser TTL: 1 year
```

### Cache Purge

On Cloudflare Pages deployment:
- Automatic cache purge for changed files
- Edge cache invalidated globally

Manual purge via API:
```bash
curl -X POST "https://api.cloudflare.com/client/v4/zones/{zone_id}/purge_cache" \
  -H "Authorization: Bearer {token}" \
  -H "Content-Type: application/json" \
  --data '{"purge_everything":true}'
```

## Browser Caching

### HTML Documents

No caching to ensure fresh content:
```
Cache-Control: no-cache
```

Cloudflare serves from edge but validates on each request.

### Static Assets

Long cache with hashed filenames:
```
Cache-Control: public, max-age=31536000, immutable
```

Zola generates hashed asset URLs, so new versions get new URLs.

### Service Worker (PWA)

The service worker manages its own cache:
- Cache-first for static assets
- Network-first for HTML
- Fallback to offline page

## Cache Debugging

### Check Cache Status

```bash
curl -I https://www.wheelofheaven.world/ | grep -i cf-cache
```

Response headers:
- `cf-cache-status: HIT` - Served from edge
- `cf-cache-status: MISS` - Fetched from origin
- `cf-cache-status: DYNAMIC` - Not cached

### Force Bypass

Add query string to bypass cache:
```
https://www.wheelofheaven.world/?nocache=1
```

Or use browser dev tools: Disable cache checkbox.

## Cache Optimization Tips

### 1. Use CDN for Images

All images served from `assets.wheelofheaven.world` with aggressive caching.

### 2. Minimize HTML Size

- Keep pages focused
- Use lazy loading for images
- Defer non-critical JavaScript

### 3. Leverage Browser Cache

- Consistent URLs for unchanged assets
- Fingerprinted filenames for CSS/JS
- Long TTLs for fonts

### 4. Edge-First Architecture

- Static generation (Zola)
- No server-side rendering
- Everything cacheable at edge
