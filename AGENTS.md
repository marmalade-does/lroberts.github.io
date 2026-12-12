# Lukas's Personal Website

Hugo static site deployed to GitHub Pages at `https://lukasrobertson.org/` (repo `marmalade-does/lroberts.github.io`; DNS on Cloudflare; apex unproxied so GitHub serves its cert, `www` proxied with a Cloudflare redirect rule to the apex).

## Build & Deploy

- **Build:** `hugo` (local Hugo v0.123.7+extended)
- **Deploy:** Push to `main` triggers GitHub Actions (`.github/workflows/`) which builds with `hugo --minify` and deploys to GitHub Pages
- **Dev server:** `hugo server`

## Obsidian workflow

`content/` is an Obsidian vault (`.obsidian/` is gitignored). Write in Obsidian, push to publish.

- **Posts** go in `content/blog/`. Everything there is a **draft by default** (`cascade` in `blog/_index.md`); set `draft: false` to publish. Empty `Untitled.md` files Obsidian creates therefore never go live.
- **Side notes/stubs** go in `content/blog/notes/`: linkable via wikilinks but not shown in the blog listing.
- **Images** go in `content/utils/media/` (Obsidian's attachment folder), served at `/utils/media/`.
- **Template:** `content/utils/templates/Blog post.md` (title, date, `draft: true`); excluded from the build via `ignoreFiles`.
- Frontmatter: `title`, `date`, `draft`. Undated pages are left out of the blog listing.
- Preview drafts locally with `hugo server -D`.

## Obsidian syntax

`layouts/partials/obsidian.html` renders a page's raw markdown after converting:
- `%%comment%%` → removed (also from meta descriptions, which `baseof.html` builds from this partial rather than `.Summary`)
- `![[img.png]]` / `![[img.png|300]]` → `<img>` from `utils/media/`
- `[[Note]]`, `[[Note|text]]`, `[[Note#heading]]` → link to the page whose filename matches; plain text if that page isn't built (e.g. a draft)

`single.html` uses this partial instead of `.Content`.

## Layout notes

- `baseof.html` holds nav, all CSS, footer and the CV-date script. Body is a flex column so the footer sits at the bottom of short pages.
- Render hooks must not end with whitespace after `</a>`, or every link gets a trailing space (hence the `{{- ... -}}` at the end of `render-link.html`).

## Internal Links

The site now serves from the domain root, but it previously lived at a subpath (`/lroberts.github.io/`). Keep links base-path-safe so a move back still works.

**Hugo's `relURL` behavior:** `relURL` only prepends the base path when the input does NOT start with `/`.

The render hook in `render-link.html` handles this by stripping the leading `/` before calling `relURL`. If you add new internal links in markdown content, just use standard `[text](/path)` syntax and the hook will fix them.

**In templates** (not markdown), always use `relURL` without a leading slash, or use `.RelPermalink` / `.Site.Home.RelPermalink` which handle the base path correctly.

**Shortcodes inside markdown link destinations do not work** — `[text]({{< shortcode >}})` is not processed by Hugo.
