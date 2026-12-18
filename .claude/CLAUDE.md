# vectronic website

Hugo site (content in `src/content`, theme in `src/themes/vectronic`), deployed on Netlify with Hugo 0.146.4.
PR deploy previews: `deploy-preview-N--vectronic.netlify.app` (check the exact host on the PR).

## Local builds
- Netlify uses Hugo 0.146.4; layouts must also work on newer Hugo (0.154 ignores `layouts/tag/list.html`, so tag and
  taxonomy pages are handled in `_default/list.html`). Check builds on both versions.

## SEO / indexing
- `head.html` builds title (`<Title> | vectronic`), description (front-matter `description` > post summary > per-kind fallback),
  canonical (front-matter `canonical` overrides the permalink), optional `robots` front-matter meta, Open Graph and
  BlogPosting JSON-LD (ISO 8601 dates, logo as fallback image).
- Posts also published on hoot.works set `canonical:` to the hoot.works URL (timecodes-in-excel, ffmpeg-icc-profiles).
- `/thanks/` and `/posts/sample-content/` are noindex and out of the sitemap.
- Tag sub-nav active/filter match uses the term page's RelPermalink. Proper-case tag titles live in
  `src/content/tags/<tag>/_index.md` (only where `humanize` gets it wrong).
- Internal links (templates and post markdown) use trailing slashes; no-slash URLs 301 on Netlify.
