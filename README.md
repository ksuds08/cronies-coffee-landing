# Cronies Coffee Subscriptions — landing page

A single, self-contained static landing page. No build step, no framework,
no JavaScript, no backend. Drop these files on any static host (GitHub
Pages, Netlify, Vercel static, S3+CloudFront, plain web server) and you're
live.

## Files

- `index.html` — the landing page
- `styles.css` — all visual styling

A single-file inlined version is also delivered separately as
`cronies-coffee-landing.html` (HTML + `<style>` block, ready to paste into
a CMS field or commit as one file).

## How to publish

Pick any static host:

- **GitHub Pages.** Create a repo, push these two files to the root of the
  default branch, enable Pages from "Settings → Pages → Deploy from
  branch."
- **Netlify drop.** Visit https://app.netlify.com/drop and drag the
  unzipped folder onto the page. You get a live URL in seconds.
- **Vercel.** `npx vercel deploy --prod` from inside the unzipped folder.
- **Any web server.** Upload to your `public_html` / `htdocs` / S3 bucket.

If you want only one file, use `cronies-coffee-landing.html` and rename it
to `index.html`. That single file has the same look as the two-file
version.

## What's on the page

- One hero section with the brand name and a tagline.
- Three feature blurbs: Fresh-roasted, Your schedule, Cancel anytime.
- A `mailto:hello@cronies.coffee` contact link in the hero and footer.
- `<title>` and `<meta name="description">` populated for SEO.

## Customizing

- Edit copy directly in `index.html`. The whole page is roughly 50 lines.
- Recolor by changing the CSS custom properties at the top of
  `styles.css` (the `:root { ... }` block).
- Swap the font by changing the `font-family` declarations in
  `styles.css` — either system fonts (no extra load) or add a
  `<link>` to Google Fonts in the `<head>` of `index.html`.

## Browser support

Renders in any current browser. No JavaScript means no runtime errors and
no third-party load. The page weighs roughly 4 KB plus the CSS file.

## Revisions

This delivery includes one round of revisions within 5 business days of
delivery — copy edits, color/font swaps, or minor layout tweaks. Reply to
the Outturn delivery thread to request a revision.

— Cronies team
