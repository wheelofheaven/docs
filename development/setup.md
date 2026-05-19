# Local Development Setup

Guide to setting up a local development environment for Wheel of Heaven.

## Prerequisites

- **Git** - Version control
- **mise** - Task runner (recommended) or manual Zola install
- **Python 3.11+** - For scripts and validation
- **Node.js** - Optional, for advanced tooling

## Quick Start

### 1. Clone with Submodules

```bash
git clone --recursive git@github.com:wheelofheaven/www.wheelofheaven.io.git
cd www.wheelofheaven.io
```

Or if already cloned:
```bash
git submodule update --init --recursive
```

### 2. Install mise

```bash
# macOS
brew install mise

# Or via installer
curl https://mise.run | sh
```

Add to shell:
```bash
echo 'eval "$(mise activate zsh)"' >> ~/.zshrc
```

### 3. Install Zola

```bash
# Via mise
mise install

# Or via Homebrew
brew install zola
```

### 4. Start Development Server

```bash
mise run serve
```

Site available at http://127.0.0.1:1199

## Repository Setup

### www.wheelofheaven.io (deployed at www.wheelofheaven.world)

```bash
git clone --recursive git@github.com:wheelofheaven/www.wheelofheaven.io.git
cd www.wheelofheaven.io
mise run serve
```

### api.wheelofheaven.io (deployed at api.wheelofheaven.world)

```bash
git clone --recursive git@github.com:wheelofheaven/api.wheelofheaven.io.git
cd api.wheelofheaven.io
mise run serve
```

### bifrost (theme development)

```bash
git clone git@github.com:wheelofheaven/bifrost.git
cd bifrost
# Theme is tested via www repo
```

### data-content (content editing)

```bash
git clone git@github.com:wheelofheaven/data-content.git
cd data-content
python scripts/validate.py  # Check content
```

## mise Tasks

All repos use mise for consistent task running.

**mise.toml (www):**
```toml
[tools]
zola = "0.22.0"

[tasks.serve]
run = "zola serve --port 1199"

[tasks.build]
run = "zola build"

[tasks.check]
run = "zola check"

[tasks.clean]
run = "rm -rf public || true"
```

### Common Commands

```bash
mise run serve    # Development server
mise run build    # Production build
mise run check    # Validate site
mise run clean    # Remove build output
```

## Submodule Workflow

### Update Submodules

```bash
# Update all submodules to latest
git submodule update --remote

# Update specific submodule
git submodule update --remote content
```

### After Updating

```bash
# Stage and commit the pointer change
git add content
git commit -m "Update content submodule"
git push
```

### Working in Submodule

```bash
cd content  # or themes/bifrost

# Make changes
git add .
git commit -m "Your changes"
git push

# Back to parent
cd ..
git add content
git commit -m "Update content submodule"
```

## Development Workflow

### Content Changes

1. Edit files in `content/` submodule
2. Preview with `mise run serve`
3. Commit to data-content repo
4. Update submodule pointer in www

### Theme Changes

1. Edit files in `themes/bifrost/` submodule
2. Preview with `mise run serve`
3. Commit to bifrost repo
4. Update submodule pointer in www

### Validation

```bash
# Content validation
cd content
python scripts/validate.py

# Translation coverage
python scripts/i18n_dashboard.py
```

## Directory Structure After Setup

```
wheelofheaven/
├── www.wheelofheaven.io/
│   ├── content/          # ← data-content
│   ├── data/library/     # ← data-library
│   └── themes/bifrost/   # ← bifrost
├── api.wheelofheaven.io/
│   ├── data/content/     # ← data-content
│   └── data/library/     # ← data-library
├── bifrost/              # Standalone for dev
├── data-content/         # Standalone for editing
├── data-library/         # Standalone for editing
├── data-images/          # Image pipeline
└── docs/                 # Documentation
```

## Troubleshooting

### "Template not found"

Ensure bifrost submodule is initialized:
```bash
git submodule update --init themes/bifrost
```

### "Content not found"

Ensure content submodule is initialized:
```bash
git submodule update --init content
```

### "Zola not found"

Install via mise:
```bash
mise install
```

Or check PATH includes Zola.

### Build Errors

Check Zola version:
```bash
zola --version  # Should be 0.22.0+
```

Run diagnostics:
```bash
mise run check
```
