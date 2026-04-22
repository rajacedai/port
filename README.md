# Rajesh Sharma — Portfolio

Personal portfolio for **Rajesh Sharma**, SEO & Digital Marketing Specialist based in Nepal.

Live domain (planned): <https://srajesh.com.np>

---

## Preview locally

No build step — it's static HTML/CSS/JS.

```bash
cd /Users/rajesh/myport
python3 -m http.server 8765
# open http://localhost:8765
```

---

## Structure

```
myport/
├── index.html              # Single-page portfolio
├── style.css               # All styles (~1700 lines, dark theme)
├── script.js               # Reveal animations, carousel, cursor, form, etc.
├── robots.txt              # Points to sitemap
├── sitemap.xml             # Add case-study URLs as you publish them
├── site.webmanifest        # PWA manifest
├── assets/
│   └── favicon.svg         # Swap with your own logo when ready
└── case-studies/
    └── _template.html      # Copy this per real case study
```

---

## Before going live — replace TODO markers

Search the codebase for `TODO: REAL_DATA` — every one is a spot that needs real content or a real asset.

```bash
grep -rn "TODO: REAL_DATA" .
```

The main slots are:

1. **`/assets/og-image.jpg`** (1200×630) — social share image. Referenced in `<head>`; browsers will 404 until you drop the file in.
2. **`/assets/icon-192.png`** and **`/assets/icon-512.png`** — PWA icons referenced in `site.webmanifest`.
3. **`/assets/favicon.svg`** — placeholder RS mark. Replace with your real brand mark.
4. **Hero stats** — confirm "50+ projects / 3M+ organic traffic / 200% ROI" are honest numbers (see `index.html`, the `.hero-stats` block).
5. **Client logos** (`.clients-track` in `index.html`) — replace placeholder `<span>` labels with real `<img src="/assets/clients/...">`.
6. **Case studies** (3 `<article class="case">` blocks) — rewrite with real, non-overlapping-with-RaiseRank projects. For full write-ups, copy `case-studies/_template.html` to `case-studies/<slug>.html` and add a link inside each `<article>`.
7. **Testimonials** — 3 placeholder quotes (Anish K., Priya M., Suman K.) need real client names/roles.
8. **Calendly URL** — commented block in the Contact section; uncomment and swap the URL once you have a booking page.
9. **Google Analytics 4 ID** — commented block at the bottom of `<head>`.
10. **Google Search Console verification token** — commented meta tag in `<head>`.

---

## Structured data

Four schema.org blocks are embedded in `<head>`:

- `Person` (you)
- `WebSite` (sitelinks search box eligibility)
- `ProfessionalService` (services, area served)
- `FAQPage` (mirrors the on-page FAQ)

Validate with <https://search.google.com/test/rich-results> before launch.

---

## Deploy

Any static host works. Recommended picks:

- **Vercel** — `vercel --prod` (or connect GitHub repo → auto-deploy)
- **Netlify** — drag-and-drop the folder or connect the repo
- **Cloudflare Pages** — connect repo; free tier is generous
- **GitHub Pages** — push to `gh-pages` branch or enable in repo settings

DNS: point `srajesh.com.np` (A / CNAME) to your chosen host. Add HTTPS (free via Let's Encrypt on any of the above).

---

## What's next (ideas, not committed)

- `/blog/` section for publishing SEO / marketing articles — great for a marketer's personal brand and for feeding Google with fresh content.
- Case-study MDX / CMS (e.g., Notion API) if editing raw HTML gets tedious.
- Newsletter signup (ConvertKit / Buttondown embed).
- Dark / light theme toggle (current site is dark-only).

---

## Credits

- Fonts: [Syne](https://fonts.google.com/specimen/Syne), [Space Grotesk](https://fonts.google.com/specimen/Space+Grotesk), [Inter](https://fonts.google.com/specimen/Inter)
- Design reference: [raiserank.com.np](https://raiserank.com.np) (Rajesh's agency)
