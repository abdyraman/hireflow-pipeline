# HireFlow Pipeline: static site

Plain HTML + CSS, no build step. Upload this whole folder as-is to any static host.

| File | What it is |
|---|---|
| `index.html` | The one-page site (no inline styles) |
| `styles.css` | All styles, with brand colours as CSS variables at the top |
| `logo.svg` | Header logo and main favicon |
| `favicon-32.png`, `apple-touch-icon.png` | Fallback icons (older browsers, iPhone home screen) |
| `og-image.png` | 1200×630 link-preview image for LinkedIn |

Checked against the approved design at 375, 768 and 1440 px wide: the screenshots match.

## Before launch
In `index.html`:
1. **`[SIGNUP FORM LINK]`**: paste the Microsoft Form URL into the button in the `#start` section.
2. **`[SETUP TIME]`**: fill in the last FAQ answer.
3. **Founder photo**: add `founder.jpg` (square, at least 600×600) to this folder and swap the `ZA` placeholder `<div>` for the `<img>` shown in the comment above it.
4. **`https://YOUR-DOMAIN`**: after deploying, replace it (4 places in the `<head>`) with the live address. LinkedIn needs these full URLs to show the preview image.

## Deploy
- **Netlify (easiest):** go to app.netlify.com/drop and drag this folder onto the page.
- **Vercel:** `npx vercel` inside this folder.
- **GitHub Pages:** push the folder's files to a repo, then Settings → Pages → deploy from the `main` branch, root folder.

After it's live, paste the URL into LinkedIn's Post Inspector (linkedin.com/post-inspector) to check the preview and refresh LinkedIn's cache.
