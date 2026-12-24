# Bramwell & Bell

**The future of work. Properly managed.**

A fictional British technology company, founded in 2026. Corporate satire in the style of a completely serious business website.

## V1

- Static, responsive website: a homepage plus one folder per page, each with its own `index.html`
- HTML, CSS and a tiny amount of JavaScript
- No dependencies, API keys, build tools or database
- Fictional CEO Graham P. Scale
- Fictional HQ in Peterborough, Cambridgeshire (no real office or premises claimed)
- Clear fiction/satire disclosure in the footer

## Run

Run `python3 -m http.server` in this folder and open http://localhost:8000. Links point at folders, so opening `index.html` directly shows the page but not the ones it links to.

## Deploy to Vercel

1. Import `Bramwell-Bell/bramwellbell` as a new project.
2. Framework preset: **Other**. No build command.
3. Add the purchased domain `bramwellbell.company` in Project → Settings → Domains.
4. Follow Vercel's DNS instructions.

## Before going live

- Replace the placeholder `enquiries@bramwellbell.company` link with a real working mailbox or contact method.
- Confirm the domain's DNS and SSL certificate.
- When a page is added, link it from the homepage navigation and footer, and from `products/index.html` if it is a product.
- Keep the fiction disclosure; the company and its headquarters are fictional.

## Creative direction

The company is a brand-new AI startup run by people with an old-fashioned British middle-management mindset. The humour comes from the contrast between genuinely modern software and absurdly bureaucratic leadership. Nobody at Bramwell & Bell believes they're in a comedy.
