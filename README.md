<div align="center">

# Parth Panchal — Portfolio

**Full-Stack Developer · Real-Time Systems · AI Integration**

[**Live site**](https://portfolio-gamma-six-aslwh7axxl.vercel.app) · [LinkedIn](https://www.linkedin.com/in/parth-panchal-a3a309366/) · [GitHub](https://github.com/PARTHPANCHAL3656) · [Download CV](Parth_Panchal_CV.pdf)

![Portfolio preview](docs/preview.png)

</div>

---

## About

The personal portfolio of Parth Panchal, a B.Tech CSE student at KPGU, Vadodara. It brings together the projects, credentials and CV in one place:

- **Spice Garden** — restaurant management and POS platform, live for a real client (solo build)
- **YUGEN** — Dockerised microservices e-commerce app, built as team lead of 5 during the WeIntern internship
- **CommentASAP** — AI documentation generator and comment remover, published on the VS Code Marketplace
- **IdeaVerdict** — AI startup-idea validator built in 48 hours at OceanLab × CHARUSAT Hacks 2026
- Expense Tracker (installable PWA) and MaxPrompt (prompt-engineering platform)

## Sections

| # | Section | What's in it |
|---|---------|--------------|
| – | Hero | Headline, summary and key numbers |
| 01 | Profile | Story, interests, favourite AI tools, **Download CV** button |
| 02 | Work | Featured projects with metrics, tech stack and live/code links |
| 03 | Technical | Skills grouped by Frontend, Backend & Data, Testing/Learning & AI, with level tags |
| 04 | Credentials | Certificates, each opening its PDF in an in-page viewer |
| 05 | Resume | CV summary with PDF download and open-in-tab |
| – | Contact | Social links, copy-email button, and a mail form |

## Tech

A single static page. There is no framework, no build step and no dependencies.

- **HTML / CSS / vanilla JavaScript** in one `index.html`
- **Fonts:** Playfair Display, Lora, JetBrains Mono and Manrope via Google Fonts
- **Custom touches:** animated cursor, scroll-reveal via `IntersectionObserver`, eased smooth-scroll, and a PDF modal for certificates
- **Responsive:** breakpoints at 900px and 640px, tested down to phone widths

## Repository layout

```
Portfolio/
├── index.html                 # the entire site (HTML + CSS + JS)
├── PFP.jpg                    # profile picture
├── Parth_Panchal_CV.pdf       # CV served by the download buttons
├── *.pdf                      # certificate files opened by the cert viewer
├── docs/preview.png           # screenshot used in this README
└── README.md
```

## Run locally

No install is needed. Any static server works:

```bash
git clone https://github.com/PARTHPANCHAL3656/Portfolio.git
cd Portfolio
python3 -m http.server 8000
# open http://localhost:8000
```

> Opening `index.html` directly with `file://` shows the page, but the certificate viewer and CV download behave best over HTTP.

## Maintaining it

**Update the CV.** Replace `Parth_Panchal_CV.pdf` and keep the same filename. Both download buttons pick it up, and the "Updated …" label in the Resume section is plain text in `index.html`.

**Add a certificate.**
1. Put the PDF in the repo root.
2. Copy an existing `cert-card` block in the `#certs` section.
3. Point its `onclick="openCert('Title','File name.pdf')"` at the new file and update the `NN / NN` counters.

**Change a skill level.** In the `#stack` section each row uses a level class that must match its label:

| Label | Class |
|-------|-------|
| Proficient | `lv-pro` |
| Intermediate | `lv-mid` |
| Learning | `lv-new` |

```html
<li class="sk-item"><span class="sk-name">React</span><span class="sk-lvl lv-pro">Proficient</span></li>
```

**Add a project.** Copy a `feat-card` (featured) or `p-card` (grid) block in the `#projects` section.

## Deployment

The site is deployed on **Vercel** as a static site with no build command. Pushing to `main` redeploys it. It also works as-is on GitHub Pages or Cloudflare Pages, because every asset path is relative.

## Contact

**Parth Panchal** · Vadodara, Gujarat, India
📧 parthpanchal.10000@gmail.com · 💼 [LinkedIn](https://www.linkedin.com/in/parth-panchal-a3a309366/) · 🐙 [GitHub](https://github.com/PARTHPANCHAL3656)

---

<sub>If it ships, it counts.™</sub>
