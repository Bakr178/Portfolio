[README .md](https://github.com/user-attachments/files/31154343/README.md)
# Abu Bakr Aswat — Virtual CV

A single-page portfolio site built as the Virtual CV component of my Profile Development deliverable — a live, interactive counterpart to my written CV.

**Live site:** https://bakr178.github.io/Portfolio1/
**Written CV (PDF):** [`cv/Abu_Bakr_Aswat_CV.pdf`](./cv/Abu_Bakr_Aswat_CV.pdf) — also linked directly from the site

---

## About

This is a self-contained, static portfolio site for Abu Bakr Aswat, an IT & Software Development student at North-West University. It presents my background, technical skills, projects, and experience in a format that reflects what I actually work with — databases and structured systems — rather than a generic template.

The design treats content like data: the hero section presents my profile as a database "entity record," and the skills section is laid out as a set of connected schema nodes, both nodding to coursework in ER modelling and Crow's Foot notation.

## Features

- **Responsive layout** — works down to mobile, with a collapsible nav menu
- **Scroll-based reveal animations** using `IntersectionObserver`
- **Active-section nav indicator** that tracks scroll position
- **Ambient, cursor-reactive background glow** and a subtle circuit-grid pattern
- **Typewriter-style status line** and a mock terminal window in the About section
- **Accessible by default** — visible keyboard focus states, `prefers-reduced-motion` support, and content that stays visible even if JavaScript fails to load
- **No build step** — plain HTML, CSS, and vanilla JavaScript in a single file, ready for static hosting

## Tech Stack

| Layer | Technology |
|---|---|
| Structure | HTML5 |
| Styling | CSS3 (custom properties, Grid, Flexbox, animations) |
| Behaviour | Vanilla JavaScript (`IntersectionObserver`, `pointermove` events) |
| Fonts | [IBM Plex Mono](https://fonts.google.com/specimen/IBM+Plex+Mono) & [IBM Plex Sans](https://fonts.google.com/specimen/IBM+Plex+Sans) via Google Fonts |
| Hosting | GitHub Pages |

No frameworks, package managers, or build tools — clone it and open `index.html`, or deploy it as-is.

## Project Structure

```
Portfolio1/
├── index.html                      # Entire site: markup, styles, and script in one file
├── cv/
│   └── Abu_Bakr_Aswat_CV.pdf       # Downloadable / viewable written CV
└── README.md                       # This file
```

## Running Locally

No installation required.

```bash
git clone https://github.com/Bakr178/Portfolio1.git
cd Portfolio1
open index.html      # macOS
# or just double-click index.html in your file explorer
```

For live-reload while editing, any static server works, e.g.:

```bash
npx serve .
```

## Deployment (GitHub Pages)

1. Push `index.html` to the `main` branch of this repository
2. Go to **Settings → Pages**
3. Under **Build and deployment**, set **Source** to `Deploy from a branch`
4. Select branch `main`, folder `/ (root)`, then **Save**
5. The site publishes at `https://bakr178.github.io/Portfolio1/`

## Sections

| Section | Content |
|---|---|
| Hero | Name, role, and status, presented as a database entity record |
| About | Summary and current NWU modules |
| Skills | Technical skills grouped by domain (databases, programming, networking, decision support/OR, tools) |
| Projects | QuickBite database system, AsCron Livestock branding, Ashraful Aid Ulwazi documentation |
| Experience | Timeline of roles at Ashraful Aid and PeCo Power |
| Contact | Email, phone, LinkedIn, and GitHub links |

## Contact

- **Email:** abubakraswat@gmail.com
- **Phone:** +27 61 508 7481
- **LinkedIn:** [linkedin.com/in/abu-bakr-aswat-28669419b](https://www.linkedin.com/in/abu-bakr-aswat-28669419b/)
- **GitHub:** [github.com/Bakr178](https://github.com/Bakr178)

---

Built as part of the Profile Development coursework deliverable — North-West University.
