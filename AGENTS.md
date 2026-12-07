# AGENTS.md

Repository guidance for AI coding agents working on **Émilie du Châtelet · Selected Works**, a Hugo static site hosting bilingual French–English critical editions.

## 1. Build, Run, and Verification Commands

Requires **Hugo Extended v0.100.0+** (local & CI use `v0.153.5`). No Node.js, npm, or bundler step exists; CSS and JS are hand-authored vanilla files.

```bash
# Development server with live reload and drafts
hugo server -D

# Standard production build (outputs to public/)
hugo

# CI production build (matches .github/workflows/deploy.yml)
hugo --gc --minify

# Verbose build for debugging templates/paths
hugo --verbose

# Scaffold a new Hugo content page
hugo new docs/<section>/_index.md
```

**Verification & Deployment:**
- There is no automated test suite. Verify changes by running `hugo --gc --minify` cleanly and inspecting rendered pages with `hugo server -D`.
- Pushing to `master` triggers `.github/workflows/deploy.yml`, which builds with `hugo --gc --minify --baseURL "${{ steps.pages.outputs.base_url }}/"` and deploys `public/` to `https://jimandreas.github.io/EmilieDuChatelet/`.

## 2. Directory Layout & Architecture

```text
config/_default/        # Split Hugo config: hugo.toml, params.toml, menus.toml
content/                # Hugo Markdown pages (_index.md, docs/fire/_index.md)
themes/minimal/         # Minimal Hugo theme (layouts/, partials/, static/css/style.css)
static/                 # Copied verbatim into public/ by Hugo
  css/chatelet.css      # Bespoke "Cirey Codex" stylesheet for parallel readers
  js/chatelet.js        # Vanilla IIFE for parallel reader interactivity
  fire/                 # Hand-crafted static HTML: index.html, chatelet.html, voltaire.html
  img/                  # Portrait image + standalone viewer (emilie-portrait.html)
archetypes/default.md   # Front-matter template for `hugo new`
notes/                  # Planning notes (Plan-EmilieSelectedWorks.md)
REVISION.md             # Tracks verbatim-text revision of parallel readers & Gallica folio rules
.github/workflows/      # GitHub Pages deploy pipeline (deploy.yml)
public/                 # Generated Hugo output (gitignored)
```

### Hybrid Content Model
- **Hugo Markdown (`content/` + `themes/minimal/`)** renders structural and overview pages. Goldmark `unsafe = true` is enabled in `config/_default/hugo.toml` for inline HTML (e.g., `<figure>`). `themes/minimal/layouts/_default/_markup/render-link.html` outputs link destinations directly in the same tab.
- **Pre-built Static HTML (`static/fire/*.html`, `static/img/emilie-portrait.html`)** bypasses Hugo templating completely and is copied unchanged to `public/`. This separation is intentional so scholarly parallel editions can use rich custom markup.

### Two-Tier Styling & Vanilla JS
- **`themes/minimal/static/css/style.css`**: Lightweight Hugo chrome (`--max-width: 800px`, system fonts, OS `prefers-color-scheme`).
- **`static/css/chatelet.css`**: Bespoke parchment/vellum design ("Cirey Codex") using CSS custom properties and an Arial / system sans-serif stack (no external font requests). Light mode uses `#f9f5eb`; dark mode uses `#1e1810` via `:root.dark` or `@media (prefers-color-scheme: dark)` (`:root:not(.light)`). Parallel columns stack to single-column on narrow viewports.
- **`static/js/chatelet.js`**: Single dependency-free IIFE loaded **only** by `static/fire/*.html`:
  - **Dark mode**: Toggles `.dark`/`.light` on `<html>`, persists in `localStorage` (`chatelet-color-scheme`), and injects `.dark-toggle` into `.site-header-inner` if absent.
  - **View mode**: Toggles `.mode-en`/`.mode-fr` on `.reader-content` via `.view-toggle button[data-mode]`, persisted in `localStorage` (`chatelet-view-mode`).
  - **ToC tracking**: Uses `IntersectionObserver` to highlight `.toc-list a[href^="#"]` matching `.text-section[id]`.
  - **External source links**: Adds `target="_blank" rel="noopener noreferrer"` to `.source-ref` and `.page-marker`.

### Parallel Reader HTML Structure (`static/fire/chatelet.html`, `voltaire.html`)
- Header (`.site-header-inner`) + `.breadcrumb` + `.reader-page` layout.
- Sidebar `.reader-toc` with `#section-id` links; `.reader-header` with `.view-toggle`.
- `<main class="reader-content">` containing `<article class="text-section" id="...">` blocks, each with `.section-meta`, `.source-refs`, and `.parallel-columns.row-aligned` / `.parallel-row` containing `.col.col-en` (English, left) and `.col.col-fr` (French, right), plus `.section-subhead`, `.page-marker`, `.marginal-note`, `.annotation`, and `<sup>` footnotes.

## 3. Conventions & Strict "Do Not" Rules

### Conventions
- **Formatting (`.editorconfig`)**: UTF-8, LF line endings, 2-space indentation, final newline, trim trailing whitespace.
- **Subpath URLs**: Because the site deploys under `/EmilieDuChatelet/`:
  - Inside `static/**/*.html`, prefix all internal links and assets with `/EmilieDuChatelet/` (e.g., `/EmilieDuChatelet/css/chatelet.css`, `/EmilieDuChatelet/js/chatelet.js`).
  - Inside `themes/minimal/` templates, use Hugo's `relURL` pipe; `config/_default/menus.toml` uses root-relative URLs passed through `relURL`.
  - Inside `content/**/*.md`, use relative links (`fire/chatelet.html`, `../../fire/chatelet.html`) because `render-link.html` does not apply `relURL`.
- **Scholarly Text Integrity**: French text in parallel readers must come verbatim from historical sources (1744 Prault via Project Gutenberg #73279 for du Châtelet; Garnier 1879 / Wikisource for Voltaire). Both `chatelet.html` and `voltaire.html` have been audited and rebuilt with verbatim French and 1-to-1 row-aligned English translations.
- **Accessibility**: All text/background color tokens in `static/css/chatelet.css` must maintain WCAG AA contrast (≥4.5:1) in both light and dark modes.
- **Git Commit Attribution**: Always include `Co-authored-by: Antigravity <noreply@google.com>` in every commit message without asking.

### Strict "Do Not" Rules
- **DO NOT** use bare root-relative paths (`/css/...`, `/js/...`, `/fire/...`) in `static/**/*.html` — they 404 on GitHub Pages.
- **DO NOT** commit generated output (`public/`, `resources/_gen/`, `.hugo_build.lock`) or local source dumps (`gutenberg_source.txt` is an untracked working file; leave it untracked).
- **DO NOT** add npm packages, Node build pipelines, or third-party JS dependencies — keep CSS and JS hand-authored and dependency-free.
- **DO NOT** migrate `static/fire/*.html` into Hugo Markdown or wrap them in Hugo templates.
- **DO NOT** paraphrase or fabricate primary-source French text in `.col-fr`; always verify against the primary edition.
- **DO NOT** change `baseURL` in `config/_default/hugo.toml` away from `https://jimandreas.github.io/EmilieDuChatelet/`.
- **DO NOT** break the DOM hooks expected by `static/js/chatelet.js` (`.site-header-inner`, `.view-toggle`, `.reader-content`, `.toc-list`, `.text-section[id]`, `.source-ref`, `.page-marker`).
