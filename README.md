# 🖥️ waley-portfolio

Personal developer portfolio for Waley Lin — a single-file HTML/CSS/JS site designed to stand out as a developer showcase. Dark editorial aesthetic with custom cursor, scroll animations, and a clean section-by-section layout.

![HTML](https://img.shields.io/badge/HTML5-E34F26?style=flat&logo=html5&logoColor=white)
![CSS](https://img.shields.io/badge/CSS3-1572B6?style=flat&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat&logo=javascript&logoColor=black)

**Live:** [waley-portfolio.vercel.app](https://waley-portfolio.vercel.app)

---

## Sections

- **Hero** — name, title, CTA buttons, stat strip, animated scroll indicator
- **About** — bio, detail table, interest tags
- **Experience** — TEKsystems/PNC, Fairmont Scottsdale Princess, Raising Cane's
- **Skills** — grouped by Languages / Frameworks / Tools
- **Projects** — 8 projects with stack tags and GitHub links
- **Education** — ASU Barrett Honors, GPA, thesis callout
- **Contact** — direct links + mailto form

---

## Design

- **Fonts:** Instrument Serif (headings) + DM Mono (code/labels) + Syne (body)
- **Palette:** Deep charcoal `#0a0c0f` base · Lime green `#b4f542` accent · Teal `#7df9c8` secondary
- **Custom cursor** with a lagging ring effect
- **Noise texture overlay** for depth
- **Scroll reveal animations** via IntersectionObserver
- **Marquee tech strip** between hero and about
- **Grid line background** on hero

---

## Running Locally

No build step. Just open the file:

```bash
git clone https://github.com/WaleyLin/waley-portfolio
cd waley-portfolio
open index.html   # or just drag into Chrome
```

---

## Deploying to Vercel (free)

1. Push this repo to GitHub
2. Go to [vercel.com](https://vercel.com) → New Project → Import your repo
3. Framework: **Other** · Root: `/` · Build command: *(leave blank)*
4. Deploy → done. You get a `yourname.vercel.app` URL instantly.

---

## Using as a Template

Want to use this for your own portfolio? Here's what to change in `index.html`:

| What | Where |
|---|---|
| Name, title, tagline | `#hero` section |
| Bio text | `#about` `.about-text` |
| Detail table (email, GitHub, etc.) | `#about` `.about-details` |
| Stats (GPA, projects, years) | `.hero-stats` |
| Work experience | `#experience` `.exp-list` |
| Projects | `#projects` `.projects-grid` |
| Education | `#education` `.edu-card` |
| Contact links | `#contact` `.contact-links` |
| Email in form submit | `handleFormSubmit()` in the script |
| Marquee items | `.marquee-track` spans |
| Accent color | `--accent` CSS variable |

---

## What I Learned

- Building a full single-page portfolio in pure HTML/CSS/JS with zero dependencies or frameworks
- Custom cursor implementation with a lagging ring using `requestAnimationFrame`
- Scroll-triggered reveal animations using the `IntersectionObserver` API
- CSS custom properties for consistent theming across a large stylesheet
- CSS Grid for complex asymmetric layouts (hero, about, projects, contact)
- Sequenced hero entrance animations with `setTimeout` staggering
- Infinite CSS marquee with `@keyframes` and duplicated content for seamless looping
- Responsive design with a single `@media` breakpoint that gracefully collapses the layout
