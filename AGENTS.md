# AGENTS.md

Instructions and design principles for maintaining this minimalist social link index (`raw.md` → `index.md` + `./assets/`).

## Workflow

1. **`raw.md` is the input; `index.md` is the published page.** When the user updates `raw.md`, inspect the diff (`git diff raw.md`, or compare `raw.md` against `index.md`) and apply only the corresponding additions, edits, or removals to `index.md` and `./assets/`.
2. **Gather project context before writing copy.** Fetch each new item's GitHub description/README or canonical article metadata to write an accurate tagline and source an authentic thumbnail.
3. **Verify every link.** Check that new or edited URLs resolve cleanly (HTTP 200). If a URL in `raw.md` appears broken or mistyped, verify the intended target, fix it in `index.md`, and explicitly note the correction to the user.

## Design Principles

### Scannability First
- Visitors arrive from social media posts looking for a specific project. Every visual and textual choice should optimize for fast scanning on both desktop and mobile.
- Keep social profile links on the first line at the top (`**Sun Chuánqí** · [LinkedIn](...) · [GitHub](...) · [Website](...)`).
- Keep the feed strictly **reverse-chronological** (newest item first) with ISO dates (`YYYY-MM-DD`).

### Source-of-Truth Precedence
- Each item may have multiple sub-links, ordered by authority: **source of truth first** (e.g., GitHub repo > live demo; canonical essay URL for writing).
- Point the item heading (`##`), the clickable thumbnail, and the **bold** first sub-link to the source-of-truth URL.

### Honest, Simple Taglines (Joseph M. Williams, *Style*)
- Give every item a single clear tagline (~90–140 characters, 1–2 lines on desktop).
- Start from the GitHub repo description/README or article lead when available.
- Balance the hook with honesty: communicate both **"what"** it is and **"why"** it matters in the simplest possible words, with no marketing fluff.
- Embody the lessons of Joseph M. Williams' *Style: Lessons in Clarity and Grace*:
  - **Characters and actions:** Lead with concrete subjects and active verbs; avoid abstract nominalizations and choppy fragments.
  - **Stress position:** End each sentence on its strongest, most meaningful payoff (the "why").
  - **Grace:** Use balanced parallel structure, clean modifiers (such as participial free modifiers), and climactic end-weight (shorter elements before longer ones) so every tagline reads smoothly aloud.
  - **Avoid em dashes (`—`):** Never use em dashes to splice two halves of a tagline together; weave "what" and "why" into one syntactically unified sentence.

### Media Assets (`./assets/`)
- Organize assets in chronologically numbered folders so older folders never need renumbering:
  - `./assets/01-<slug>/thumbnail.webp`
  - `./assets/02-<slug>/thumbnail.webp`
  - Next new item → increment the highest numeric prefix (`05-<slug>/`, etc.), even though `index.md` lists newest first.
- **Thumbnail spec:**
  - Format: static **WebP** (`thumbnail.webp`, quality ~88, target `< 250 KB`).
  - Dimensions: **`1280×720` (16:9)** across all items for uniform visual rhythm.
  - Visuals: prefer crisp, authentic UI captures or canonical cover artwork over text-heavy OG banners. Avoid competing animated GIFs/WebPs that reduce scannability.
  - Always use relative paths (`./assets/0N-<slug>/thumbnail.webp`) and concise descriptive `alt` text.

### Local Readability & GitHub Pages (`jekyll-theme-primer`)
- **`index.md` must stay directly human-readable locally without any build tools** (plain text editor, VS Code Markdown preview, or GitHub repo view):
  - Author all content in plain, standard Markdown—no HTML layout wrappers (`<div>`, `<table>`, `<br>`) inside feed entries.
  - Do **not** use Jekyll Liquid tags (`{{ ... }}`, `{% ... %}`), Kramdown-only attributes (`{: ... }`), YAML front matter bloat, or build-dependent links.
  - Always use relative `./assets/...` image paths so thumbnails render locally without a server.
- **Optimize for the GitHub Pages default Jekyll theme (`jekyll-theme-primer`):**
  - Keep `_config.yml` excluding `AGENTS.md` and `raw.md` so the Jekyll builder does not publish internal source or instruction files to GitHub Pages.
  - Omit a top `# H1` in `index.md` unless `_config.yml` sets a matching `title:`, because Primer automatically renders the repository name (`links`) as `<h1>` above the content.
  - Keep every feed item to this exact **5-block Markdown template** so AnchorJS generates clean slugs (`#continuous-ui`) and the bottom `<style>` selectors align automatically:

```markdown
## [Project Title](https://primary-source-of-truth-url)

[![Descriptive alt text](./assets/0N-slug/thumbnail.webp)](https://primary-source-of-truth-url)

`YYYY-MM-DD`

Clear, honest one-line tagline communicating what it is and why it matters.

[**GitHub**](https://primary-source-of-truth-url) · [Live Demo](https://secondary-url)
```

- Keep the compact `<style>` block at the very bottom of `index.md` so raw Markdown content stays clean on top, and **never leave blank lines inside `<style>...</style>`** (Kramdown breaks raw HTML blocks on blank lines and wraps CSS in `<p>` tags).

## Verification Checklist

Before finishing any update to `index.md`:
- Every referenced `./assets/0N-<slug>/thumbnail.webp` exists, is `1280×720` WebP, and has been visually inspected.
- Every external URL returns HTTP 200 and places source-of-truth links first.
- Items are strictly newest-first and follow the exact 5-block Markdown structure.
- `index.md` reads cleanly as raw Markdown / local preview with zero build tools, and renders cleanly across desktop (`>= 680px` wide side-by-side), mobile (`360px–679px` compact side-by-side), and extra-narrow screens (`< 360px` stacked) without horizontal overflow.
