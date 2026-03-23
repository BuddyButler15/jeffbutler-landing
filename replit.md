# jeffbutler-landing

Jeffery Butler's personal professional landing page — a static HTML/CSS site targeting fintech recruiters and hiring managers. Built for BAIS 3300 (Digital Product Management) at the University of Iowa.

## Project Structure

```
/
├── index.html              — Main page (Hero, About, Skills, Projects, Contact sections)
├── css/
│   └── stylesheet.css      — All styles; no inline CSS anywhere
├── images/
│   └── headshot.png        — Professional headshot (circular crop in hero)
├── README.md
└── .github/workflows/      — GitHub Actions config (Azure Static Web Apps)
```

## Design

- **Color palette:** Navy (#1A2332) / Teal (#0D6E6E) / White/Light-gray (#F8F9FA)
- **Font:** Inter (Google Fonts CDN)
- **Framework:** Vanilla CSS only — no Bootstrap, no Tailwind
- **Responsive:** Single column on mobile (<540px), two-column project grid on desktop
- **Accessibility:** WCAG 2.2 Level AA — descriptive alt text, 4.5:1+ contrast, logical heading hierarchy

## Content Sections

1. **Hero** — Name, tagline, headshot, LinkedIn CTA button
2. **About** — Academic status (Junior, Tippie College, BBA BAIS, May 2027, 3.73 GPA, Honors, Dean's List x4), fintech career focus
3. **Skills** — Grouped: Data & Analytics (Power BI, Python, SQL, Excel, Access), Productivity (PowerPoint), Certifications (Azure Fundamentals)
4. **Projects** — NFP Power BI Financial Dashboard (intern, Summer 2025), FMA Member Growth Initiative (Sept 2023–Present)
5. **Contact** — LinkedIn (primary CTA), GitHub, email badges; all external links open in new tab with `rel="noopener noreferrer"`

## Running the Project

Served with `npx serve` as a static file server on port 5000.

**Workflow:** "Start application"
**Command:** `npx --yes serve -s . -l 5000`

## Deployment

Configured as a static site deployment with the root directory (`.`) as the public directory.
