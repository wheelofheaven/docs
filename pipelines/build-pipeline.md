# Build Pipeline

CI/CD pipeline for building and deploying Wheel of Heaven sites.

## Pipeline Architecture

```
┌─────────────────────────────────────────────────────────────────────┐
│                         BUILD PIPELINE                               │
├─────────────────────────────────────────────────────────────────────┤
│                                                                      │
│  ┌──────────┐    ┌──────────┐    ┌──────────┐    ┌──────────┐      │
│  │  Push    │───▶│  Clone   │───▶│  Build   │───▶│  Deploy  │      │
│  │  (Git)   │    │  (Subs)  │    │  (Zola)  │    │  (Edge)  │      │
│  └──────────┘    └──────────┘    └──────────┘    └──────────┘      │
│       │               │               │               │             │
│       ▼               ▼               ▼               ▼             │
│   GitHub         Submodules       Static          Cloudflare        │
│   Webhook        Initialized      HTML/CSS        Pages CDN         │
│                                                                      │
└─────────────────────────────────────────────────────────────────────┘
```

## Trigger

All builds triggered by push to `main` branch:

1. Developer pushes to GitHub
2. GitHub webhook notifies Cloudflare
3. Cloudflare Pages starts build
4. Build output deployed globally

## Build Steps

### 1. Clone Repository

Cloudflare clones the repository including submodules:
```bash
git clone --recursive <repo-url>
```

### 2. Download Zola

Since Zola isn't pre-installed:
```bash
curl -sL https://github.com/getzola/zola/releases/download/v0.22.0/zola-v0.22.0-x86_64-unknown-linux-gnu.tar.gz -o zola.tar.gz
tar xzf zola.tar.gz
```

### 3. Build Site

For www:
```bash
./zola build
```

For API (with prebuild):
```bash
python3 scripts/prebuild.py
./zola build
```

### 4. Deploy

Output directory (`public/`) deployed to Cloudflare edge network.

## Build Commands

### www.wheelofheaven.io (deployed at www.wheelofheaven.world)

```
curl -sL https://github.com/getzola/zola/releases/download/v0.22.0/zola-v0.22.0-x86_64-unknown-linux-gnu.tar.gz -o zola.tar.gz && tar xzf zola.tar.gz && ./zola build
```

### api.wheelofheaven.io (deployed at api.wheelofheaven.world)

```
curl -sL https://github.com/getzola/zola/releases/download/v0.22.0/zola-v0.22.0-x86_64-unknown-linux-gnu.tar.gz -o zola.tar.gz && tar xzf zola.tar.gz && python3 scripts/prebuild.py && ./zola build
```

## Build Output

### www

- 1,251 HTML pages
- 86 sections
- Compiled CSS
- JavaScript bundles
- Search index (JSON)
- Sitemap

### API

- JSON endpoints
- Search index
- CORS headers

## Environment Variables

No environment variables required - all configuration in `config.toml`.

## Build Duration

| Site | Typical Build Time |
|------|-------------------|
| www | ~30 seconds |
| api | ~15 seconds |

## Validation Pipeline

### data-content

Separate CI workflow for content validation:

**.github/workflows/validate.yml:**
```yaml
name: Validate Content

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

jobs:
  validate:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v5
        with:
          python-version: "3.11"
      - run: python scripts/validate.py
```

## Deployment Flow

```
data-content (push)
       │
       ├─────────────────────────────┐
       │                             │
       ▼                             ▼
www.wheelofheaven.io          api.wheelofheaven.io
(submodule update)            (submodule update)
       │                             │
       ▼                             ▼
Cloudflare Pages              Cloudflare Pages
       │                             │
       ▼                             ▼
  www deployed                 api deployed
```

## Rollback

### Via Cloudflare Dashboard

1. Go to Pages project
2. Find previous deployment
3. Click "Rollback to this deploy"

### Via Git

```bash
git revert HEAD
git push
```

New deployment with reverted changes.

## Monitoring

### Build Logs

Available in Cloudflare Dashboard:
- Pages > Project > Deployments
- Click deployment for full logs

### Build Notifications

Configure in Cloudflare:
- Email on build failure
- Webhook integration
- Slack notifications

## Troubleshooting

### Build Fails: "zola not found"

Ensure build command downloads Zola binary.

### Build Fails: "Submodule not found"

- Check `.gitmodules` uses HTTPS URLs
- Verify submodule is pushed to remote

### Build Fails: "Template error"

- Check Tera syntax in templates
- Verify shortcode exists
- Run `zola check` locally

### Slow Builds

- Zola is fast; slowness usually from:
  - Large image processing
  - Many external fetches
- Consider pre-processing heavy assets
