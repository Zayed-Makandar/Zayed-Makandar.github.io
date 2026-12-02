# zayed-portfolio

A single-page portfolio in plain HTML, CSS and JavaScript. GSAP + ScrollTrigger and Lenis load from a CDN; there is no build step.

## Preview

Open the folder in VS Code, right-click `index.html` → **Open with Live Server**. Double-clicking `index.html` won't work, because browsers block `fetch()` of `content.json` from `file://`.

## Where things live

| To change… | Edit |
| --- | --- |
| Any text on the page | `content.json` (`*word*` = accent colour, `\n` = line break) |
| Browser tab title, link previews | `<title>` and `<meta>` tags at the top of `index.html` |
| Colours | the three variables at the top of `css/style.css` |
| Project images | files in `assets/projects/` (or point `image` in `content.json` at new ones) |
| Resumes | the PDFs in `resumes/` (`content.json` → `resume` picks the main page's; keep `resume.pdf` as a copy so old links work) |
| Role pages | `aiml/`, `genai/`, `vision/` (see below) |
| Photo captions and order | `photos.json` |

## Role pages

`zayedmakandar.com/aiml`, `/genai` and `/vision` are the same page tuned for one role each. Each folder's `variant.json` holds only what differs: the tagline, about lines, skills, role list, project order and resume. Everything else (work, projects, contact, gallery) comes from the main `content.json`, so edit those once.

After changing `index.html`, or a variant's `meta` or tagline, run `python tools/build_variants.py` to regenerate the role pages' `index.html` files. Don't edit those by hand.

The role pages are marked `noindex`, so search engines keep showing the main page for your name, and they stay out of `sitemap.xml`.

## Adding photos

1. Drop images (JPG, PNG, WebP, HEIC…) into `photos/`.
2. Run `python tools/optimize_photos.py` (needs `pip install Pillow`; add `pip install pillow-heif` for iPhone HEIC files).
3. Write captions in `photos.json` (they become each photo's alt text). Reorder the entries to reorder the gallery.

The script writes compressed WebP files to `assets/gallery/thumb/` (800px tall). It strips EXIF data, including GPS location. Run it again any time you add or delete photos: it keeps your captions, skips photos it has already converted, and cleans up files for photos you removed. `--force` re-converts everything.

The originals in `photos/` are git-ignored, so only the WebP versions are published.

## Files

```
index.html          page structure
content.json        all the words
photos.json         gallery captions (generated, then hand-edited)
css/style.css       styles; palette at the top
js/main.js          rendering, animation, gallery
tools/optimize_photos.py
tools/build_variants.py
aiml/ genai/ vision/   role pages: variant.json + generated index.html
resumes/            role resumes (PDF)
assets/             images (zayed.jpg, projects/, gallery/) and fonts/ (self-hosted, SIL OFL)
resume.pdf
```

## Search engines & link previews

- **Title, description, preview image, structured data** live in the `<head>` of `index.html`, not in `content.json` (search engines and LinkedIn/WhatsApp previews read them directly). If you change your name, job, location or profile links, update them there too, including the `application/ld+json` block.
- **Preview image and icons**: `python tools/make_social_images.py` regenerates `assets/og-image.jpg`, `favicon.ico` and `assets/icons/` from your photo, name and job. Run it after replacing `assets/zayed.jpg`.
- **`sitemap.xml`**: update `<lastmod>` when the site changes meaningfully.
- **`robots.txt`** allows everything and points to the sitemap. **`404.html`** is the "page not found" page GitHub Pages shows.
- **`c74a4f181222a5d21da2a090f758788d.txt`** is the IndexNow key: it lets Bing (and other IndexNow search engines) accept "this page changed" notifications from this site. Leave it in place.
