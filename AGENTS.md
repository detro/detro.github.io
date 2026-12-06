# AGENTS.md

This document provides guidelines, commands, and patterns to help AI agents work effectively in this repository.

## Project Overview
This repository contains a static personal blog/website generated using [Hugo](https://gohugo.io/). 

- **Configuration:** The main configuration file is `hugo.yaml`.
- **Theme:** Uses the `PaperMod` theme (included as a git submodule in `themes/PaperMod`).
- **Content:** Markdown posts are stored in `content/posts/`. Other pages are in `content/` directly (e.g., `about.md`, `projects.md`).
- **Static Assets:** Images and other static files belong in `static/` and `static/images/`.
- **Custom CSS:** Located in `assets/css/extended/custom.css`.
- **Task Runner:** Uses [Task](https://taskfile.dev/) (`Taskfile.yml`) to manage common operations.

## Essential Commands (via Taskfile)
Instead of running raw `hugo` or `git submodule` commands, this project uses `task` for operations:
- **Run local dev server:** `task serve` (or plain `task`, the default task; runs `hugo server --buildDrafts --buildFuture --disableFastRender` in `development` environment on `http://localhost:1313/`)
- **Build site for production:** `task build` (builds with `--gc --minify --environment production --destination public`)
- **Update theme submodule:** `task submodule.refresh` (runs `git submodule update --remote` to pull the latest `themes/PaperMod`)
- **Create new post:** `task new -- posts/title-of-post.md` (prompts for confirmation, then runs `hugo new content`)
- **Clean build artifacts:** `task clean` (removes `public/` and `resources/_gen`)

## Code Organization and Conventions
- **Filename Convention:** Blog posts in `content/posts/` generally use a hyphen-separated title slug (e.g., `title-of-post.md`). There is no strict date-prefix requirement for the filename itself.
- **Frontmatter format:** YAML frontmatter is commonly used, though TOML may appear in archetypes (`date = '...'`).
- **Frontmatter Dates:** Every post must have a `date` field in its frontmatter to be ordered properly. 
- **Multiple URLs per Post:** If a post needs to be accessible from multiple paths (e.g., for legacy reasons), use the `aliases` array in the frontmatter.
  ```yaml
  aliases:
    - /legacy-path
    - /YYYY/MM/DD/legacy-path
  ```
- **Drafts:** Set `draft = true` (TOML) or `draft: true` (YAML) in the frontmatter to prevent a post from being published.
- **Tool Versions:** The project pins `hugo`, `task`, and `python` in `.tool-versions` (managed via `asdf` or `mise`; run `asdf install` after bumping versions). Keep `HUGO_VERSION` in `.github/workflows/hugo.yaml` in sync with `.tool-versions` (CI runs `hugo build` directly and does not use `task`).
- **Scripting:** When running or creating scripts to automate tasks in the repository, use either standard bash/shell commands or the `python` version explicitly made available in `.tool-versions`.

## Testing Approach
- Run `task serve` (in the background when inspecting via browser) and open `http://localhost:1313/` to verify layout, styling, dark/light/auto mode, and links.
- Run `task build` to verify a clean production build with zero template or syntax errors. Note that `task serve` serves from `public/` on disk, so running `task build` while `task serve` is running overwrites `public/` with production URLs; run `task clean` before starting `task serve` after a production build, and restart `task serve` if changes to cached partials (`extend_head.html`, `extend_footer.html`) do not refresh live.

## Gotchas and Important Patterns
- **Features enabled:** The site supports Math rendering (via Goldmark passthrough), has a search feature powered by fuse.js (requires JSON output format), and generates an `llms.txt` file for LLM scraping.
- **PaperMod Customization:** Prefer Hugo's overlay mechanism over editing `themes/PaperMod/` directly:
  - Extension hooks (safe across theme updates): `assets/css/extended/custom.css`, `layouts/partials/extend_head.html`, and `layouts/partials/extend_footer.html`.
  - Full template overrides (shadow upstream files): `layouts/partials/header.html` (check its top comment for the synced PaperMod commit and divergence details) and `layouts/_default/terms.html`. Whenever you update the submodule with `task submodule.refresh`, diff these against `themes/PaperMod/` and merge any upstream fixes directly in those files.
  - Theme mode (`light` / `dark` / `auto`, default `auto`) is persisted in `localStorage` under `pref-theme` (`html[data-theme-mode]` and `html[data-theme]`).
  - Color palettes (PaperMod Default + 10 complementary 3-color palettes + 3 color-blindness palettes `PRO`/`DEU`/`TRI`, each with Light and Dark variants) are defined in `assets/css/extended/custom.css` and persisted in `localStorage` under `pref-palette` (`html[data-palette]`), cycled via `#palette-toggle` in the header.
- **Submodules:** The theme is tracked via Git submodules (`.gitmodules`). Use `task submodule.refresh` to update it, and don't commit directly inside `themes/PaperMod/`.
