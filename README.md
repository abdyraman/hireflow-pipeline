# HireFlow Pipeline: static site

Plain HTML + CSS, no build step. Upload this whole folder as-is to any static host.

| File | What it is |
|---|---|
| `index.html` | The one-page site (no inline styles) |
| `styles.css` | All styles, with brand colours as CSS variables at the top |
| `logo.svg` | Header logo and main favicon |
| `favicon-32.png`, `apple-touch-icon.png` | Fallback icons (older browsers, iPhone home screen) |
| `founder.jpg` | Founder photo, 600×600 |
| `CNAME` | Tells GitHub Pages to serve the site at www.hireflowpipeline.com |
| `og-image.png` | 1200×630 link-preview image for LinkedIn |

Checked at 375, 768 and 1440 px wide: no sideways scrolling, layout matches the approved design.

## Sign-up form
The Lite sign-up form in the `#start` section is a MailerLite embedded form (group "HireFlow Lite", double opt-in). Its welcome email is set up in MailerLite → Automations.

## Question form
The "Ask your question" form in the FAQ posts to Formspree (`https://formspree.io/f/mdeznrzr`), which emails each question to hello@hireflowpipeline.com.

## Buy buttons
Both "Buy HireFlow Pro" buttons (the `#plans` and `#start` sections) link to the Stripe Payment Link `https://buy.stripe.com/8x29AM5u7cHTfVu2Gvbwk00`, with `?prefilled_promo_code=LAUNCH50` added to apply the launch discount.

After February 28, 2027: remove `?prefilled_promo_code=LAUNCH50` from both buttons, and change the price back to $20 in the Pro card, the intro line and both buttons.

## Deploy
- **Netlify (easiest):** go to app.netlify.com/drop and drag this folder onto the page.
- **Vercel:** `npx vercel` inside this folder.
- **GitHub Pages:** push the folder's files to a repo, then Settings → Pages → deploy from the `main` branch, root folder.

Live at https://www.hireflowpipeline.com. After changes, paste the URL into LinkedIn's Post Inspector (linkedin.com/post-inspector) to check the preview and refresh LinkedIn's cache.
