# Cloudflare Pages

All Wheel of Heaven sites are hosted on Cloudflare Pages for edge deployment and CDN capabilities.

## Sites Configuration

| Site | Project Name | Custom Domain | Build Command |
|------|--------------|---------------|---------------|
| www | wheelofheaven | www.wheelofheaven.world | See below |
| api | api-wheelofheaven | api.wheelofheaven.world | See below |
| assets | assets-wheelofheaven | assets.wheelofheaven.world | N/A (static) |

## Build Configuration

### www.wheelofheaven.world

Since Cloudflare doesn't have Zola pre-installed, we download it at build time:

**Build command:**
```bash
curl -sL https://github.com/getzola/zola/releases/download/v0.22.0/zola-v0.22.0-x86_64-unknown-linux-gnu.tar.gz -o zola.tar.gz && tar xzf zola.tar.gz && ./zola build
```

**Build output directory:** `public`

**Environment variables:**
- None required (Zola reads config.toml)

### api.wheelofheaven.world

**Build command:**
```bash
curl -sL https://github.com/getzola/zola/releases/download/v0.22.0/zola-v0.22.0-x86_64-unknown-linux-gnu.tar.gz -o zola.tar.gz && tar xzf zola.tar.gz && python3 scripts/prebuild.py && ./zola build
```

**Build output directory:** `public`

### assets.wheelofheaven.world

**Build command:** None (static files only)

**Build output directory:** `/` (root)

## Deployment Workflow

```
┌─────────────┐     ┌─────────────┐     ┌─────────────┐     ┌─────────────┐
│   Git Push  │────▶│  Cloudflare │────▶│    Build    │────▶│   Deploy    │
│   (main)    │     │   Webhook   │     │   (Zola)    │     │   (Edge)    │
└─────────────┘     └─────────────┘     └─────────────┘     └─────────────┘
```

1. Push to `main` branch triggers webhook
2. Cloudflare clones repository (with submodules)
3. Build command executes
4. Output deployed to edge network globally

## Submodule Support

Cloudflare Pages automatically initializes Git submodules. Ensure `.gitmodules` uses HTTPS URLs for public repos:

```ini
[submodule "themes/bifrost"]
	path = themes/bifrost
	url = https://github.com/wheelofheaven/bifrost.git
```

For private repos, use deploy keys or HTTPS with token.

## Custom Domains

### DNS Configuration

For apex domain (`wheelofheaven.world`):
```
Type: CNAME
Name: @
Target: wheelofheaven.pages.dev
Proxied: Yes
```

For subdomain (`www.wheelofheaven.world`):
```
Type: CNAME
Name: www
Target: wheelofheaven.pages.dev
Proxied: Yes
```

### SSL/TLS

- Automatic SSL certificate provisioning
- Full (strict) SSL mode
- HTTPS enforced

## Headers Configuration

Custom headers via `_headers` file in output:

**static/_headers (API):**
```
/*
  Access-Control-Allow-Origin: *
  Access-Control-Allow-Methods: GET, HEAD, OPTIONS
  Content-Type: application/json; charset=utf-8

/v1/*
  Cache-Control: public, max-age=3600
```

## Redirects

Custom redirects via `_redirects` file:

```
/old-path  /new-path  301
/legacy/*  /wiki/:splat  301
```

## Build Caching

Cloudflare caches:
- Node modules (if package.json present)
- Build dependencies

For faster builds, the Zola binary download is quick (~5 seconds).

## Monitoring

### Build Logs

Access via Cloudflare Dashboard:
1. Pages > Project > Deployments
2. Click deployment for logs

### Analytics

- Web Analytics enabled per project
- Core Web Vitals tracking
- No client-side JavaScript required

## Troubleshooting

### Build Failures

**"Command not found: zola"**
- Use the curl download method in build command

**"Submodule not found"**
- Ensure submodule URLs are HTTPS
- Check `.gitmodules` is committed

**"Out of memory"**
- Zola builds are lightweight, rarely an issue
- Contact Cloudflare support if persistent

### Cache Issues

**Stale content after deploy:**
- Cloudflare purges cache on deploy
- Browser cache may persist (use hard refresh)
- Check `Cache-Control` headers

## Comparison: GitHub Pages vs Cloudflare Pages

| Feature | GitHub Pages | Cloudflare Pages |
|---------|--------------|------------------|
| Custom build | Jekyll only | Any static generator |
| Edge network | Limited | Global |
| Custom headers | No | Yes |
| Redirects | Limited | Yes |
| Analytics | No | Yes |
| Preview deploys | No | Yes |
| Submodules | Yes | Yes |
