---
description: Fetches a CodePen and consolidates its HTML/CSS/JS into src/components/Hero.astro, downloading assets and rewriting URLs.
agent: build
---

## Objective

Fetch any CodePen by URL and consolidate its HTML, CSS, and JS into `src/components/Hero.astro`. Any external assets (images, fonts, etc.) go into `public/assets/` with their relative URLs rewritten.

## Steps

### 1. Get the URL

The user provided the CodePen URL as an argument to this command. Parse the pen ID from it:
- Full URL: `https://codepen.io/{user}/pen/{penId}`
- Or just `https://codepen.io/pen/{penId}`

Extract `{penId}` — this is what you need for the API.

### 2. Fetch the pen data

Use the CodePen API to get the pen's source:

```
https://cpv2api.com/pens/show?id={penId}&html=1&css=1&js=1
```

Or fallback to fetching the raw source using the embed URL:
```
https://cdpn.io/{penId}
```

Alternatively, use the public raw file URLs:
```
https://codepen.io/{user}/pen/{penId}/raw/index.html
https://codepen.io/{user}/pen/{penId}/raw/style.css
https://codepen.io/{user}/pen/{penId}/raw/script.js
```

Try to fetch all three (HTML, CSS, JS). If the API fails, fall back to scraping the `<script>` tag with `__NEXT_DATA__` from the pen page HTML or inform the user.

### 3. Consolidate code into Hero.astro

Combine everything into `src/components/Hero.astro`:

- **Template section**: the pen's HTML markup. Remove `<html>`, `<head>`, `<body>`, and `<!doctype>` tags — this is an Astro component, not a layout.
- **`<style>` tag**: all CSS (merge and deduplicate)
- **`<script>` tag**: all JS. Use `<script>` without any attributes.

Remove all comments from the `<script>` section.

### 4. Handle external assets / dependencies

Find all external asset references in the code:
- External CSS/JS libraries (e.g. CDN links like `cdnjs.cloudflare.com`, `unpkg.com`, `cdn.jsdelivr.net`)
- Images: `.png` `.jpg` `.jpeg` `.gif` `.svg` `.webp` `.avif`
- Fonts: `.woff` `.woff2` `.ttf` `.otf`

For CDN links:
- **Keep them as-is** in `<script>` and `<style>` tags (they are external URLs)
- Prepend them as external `<link>` and `<script src="...">` tags in the template

For images/fonts served from relative URLs:
- Try to resolve and download them (if they exist on the pen's origin)
- Copy to `public/assets/`
- Rewrite URLs to `/assets/<filename>`

### 5. Verify

- Re-read `src/components/Hero.astro` and confirm no broken asset paths reHero
- Confirm no comments exist in `<script>`
- Confirm no `<html>`, `<head>`, `<body>`, or `<!doctype>` tags exist
- Test that external CDN links are correctly preserved

### 6. Signal

Send: 🟢🟢🟢🟢🟢🟢🟢🟢🟢🟢🟢🟢🟢🟢🟢End
