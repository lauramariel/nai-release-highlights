# Nutanix Enterprise AI Release Notes

A static website that publishes structured release notes for Nutanix Enterprise AI. When a new version ships, drop the PDF into `source_pdfs/`, run one command to convert it, and push to publish.

## How it works

1. **Convert** — a Python script extracts text from the PDF and sends it to the Claude API, which returns structured markdown with YAML frontmatter saved to `src/content/releases/`.
2. **Build** — Astro reads the content files and generates a static site with a version timeline, per-version detail pages, and full-text search via Pagefind.
3. **Deploy** — the site runs as a Cloudflare Worker (`nai-timeline`) connected to this repo. Pushing to `main` deploys to production; pushing any other branch publishes a preview without touching production (see [Deploying](#deploying)).

## Site development

```bash
npm install
npm run dev        # local dev server at http://localhost:4321
npm run build      # production build + Pagefind index
npm run preview    # build and run the Worker locally with wrangler dev
```

## Deploying

The `nai-timeline` Worker is connected to this GitHub repo through Cloudflare **Workers Builds** (configured in the Cloudflare dashboard under Workers & Pages → `nai-timeline` → Settings → Build, not in this repo). Cloudflare builds every push automatically:

| Push to | Result |
| --- | --- |
| `main` | Builds and deploys to **production** |
| any other branch | Builds and uploads a **preview** version; production is untouched |

Each build shows up as a `Workers Builds: nai-timeline` check on the commit in GitHub, with a link to the build logs.

> **Anything pushed or merged to `main` goes live.** Keep unreleased content on a branch until it's ready to publish.

### Branch previews

Push a branch and Cloudflare publishes it at a stable URL for that branch:

```
https://<branch>-nai-timeline.lauram93.workers.dev
```

Cloudflare turns characters like `.`, `_` and `/` in the branch name into dashes, so the `nai_2.9` branch is at https://nai-2-9-nai-timeline.lauram93.workers.dev. Every push to the branch updates that URL. The GitHub check also lists a per-version URL (`https://<version-id>-nai-timeline.lauram93.workers.dev`) that always points to that exact build.

Preview URLs are publicly reachable unless they're protected with Cloudflare Access.

### Deploying manually with Wrangler

You can also deploy from your machine without pushing. Run `npx wrangler login` once to authenticate.

```bash
npm run deploy:preview   # upload a preview for the current branch (doesn't affect production)
npm run deploy           # deploy to production immediately
```

- `deploy:preview` builds the site and runs `wrangler versions upload --preview-alias <branch>`, which uploads a new version **without promoting it**. The alias is the current branch name, made lowercase, with other characters turned into dashes and cut to 40 characters.
- `deploy` builds the site and runs `wrangler deploy`. It makes your local build live in production even if it isn't committed or pushed, so prefer merging to `main`.

## Adding a new release

1. Create a branch for the release:
   ```bash
   git checkout -b nai_2.9
   ```
2. Drop the PDF into `source_pdfs/` — filename must contain the version slug, e.g. `Release-Notes-Nutanix-Enterprise-AI-v2_9.pdf`
3. Run the conversion script:
   ```bash
   python scripts/convert.py source_pdfs/Release-Notes-Nutanix-Enterprise-AI-v2_9.pdf
   ```
4. Review the generated file in `src/content/releases/v2_9.md` and edit if needed. The site only picks up files in `src/content/releases/`.
5. Check it locally with `npm run dev`, then commit and push the branch:
   ```bash
   git add src/content/releases/v2_9.md
   git commit -m "Add v2.9 release notes"
   git push -u origin nai_2.9
   ```
6. Regenerate the intranet HTML block and commit it (see [Intranet HTML block](#intranet-html-block)):
   ```bash
   npm run notes:html
   git add src/generated/release_notes_all.html
   git commit -m "Regenerate intranet HTML for v2.9"
   git push
   ```
7. Review the [branch preview](#branch-previews) at `https://nai-2-9-nai-timeline.lauram93.workers.dev`, and share `https://nai-2-9-nai-timeline.lauram93.workers.dev/release_notes_all/` for review of the intranet block.
8. When the release is ready to publish, merge the branch into `main`. Cloudflare deploys it to production.

## Intranet HTML block

`scripts/generate_html.py` produces an HTML fragment with inline styles for pasting into the company intranet (Simpplr) as an HTML block. The site also publishes it at `/release_notes_all/` so it can be previewed and shared before it goes on the intranet.

```bash
npm run notes:html   # writes src/generated/release_notes_all.html
```

- Copy and paste from `src/generated/release_notes_all.html` into the intranet.
- The `/release_notes_all/` page wraps the fragment in a plain white page that approximates the intranet. The intranet supplies its own font and page width, but the inline colors and spacing carry over.
- The page shows whatever was last committed, so re-run `npm run notes:html` and commit whenever release content changes.
- The page is marked `noindex` and is left out of site search.

See [`scripts/README.md`](scripts/README.md) for setup instructions, API key configuration, and how to run the tests.

## Project structure

```
src/
  content/releases/   # one .md file per version (generated by convert.py)
  pages/              # index (timeline) and per-version detail pages
  components/         # VersionEntry, Search
  layouts/            # Base layout with dark theme
scripts/
  convert.py          # PDF → structured markdown via Claude API
  test_convert.py     # pytest tests for the conversion pipeline
  requirements.txt    # Python dependencies
source_pdfs/          # drop PDFs here (gitignored)
```
