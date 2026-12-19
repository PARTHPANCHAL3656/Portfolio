<div align="center">

<img src="docs/banner.svg" alt="Parth Panchal — Full-Stack Developer · Real-Time Systems · AI Integration" width="100%"/>

<br/>

**[ Live site ](https://portfolio-gamma-six-aslwh7axxl.vercel.app)** &nbsp;·&nbsp; **[ CV ↓ ](Parth_Panchal_CV.pdf)** &nbsp;·&nbsp; **[ LinkedIn ](https://www.linkedin.com/in/parth-panchal-a3a309366/)** &nbsp;·&nbsp; **[ Email ](mailto:parthpanchal.10000@gmail.com)**

</div>

<br/>

<img src="docs/terminal.svg" alt="Terminal: whoami, ls ~/shipped, cat ~/now.txt" width="100%"/>

<br/>

## Shipped

| | What it is | |
|---|---|---|
| **Spice Garden** | Restaurant management + POS, live for a real client. QR ordering, kitchen flow, GST invoices, real-time sync, 80 mm receipt printing. Solo. | `React 19` `Node` `MongoDB` `Socket.IO` |
| **YUGEN** | Clothing e-commerce on microservices. Team of 5, I led it and owned the database design. | [live](https://clothing-ecommerce-five-pi.vercel.app) · [code](https://github.com/khushi897920-lang/clothing-ecommerce) |
| **CommentASAP** | VS Code extension: AI docs generator + AST-based comment remover. Keys never leave your machine. | [marketplace](https://marketplace.visualstudio.com/items?itemName=PARTHPANCHAL3656.commentasap) · [code](https://github.com/PARTHPANCHAL3656/CommentASAP) |
| **IdeaVerdict** | AI startup-idea validator, built in 48 h at OceanLab × CHARUSAT Hacks 2026. | [live](https://idea-verdict.vercel.app) · [code](https://github.com/PARTHPANCHAL3656/IdeaVerdict) |

<br/>

<img src="docs/loadtest.svg" alt="Spice Garden load test: data transfer -93%, invoice load -78%, DB ops -40%, CPU -56%, HTTP requests -33%" width="100%"/>

<br/>

## This repo

The portfolio itself is one static `index.html`. There is no framework, no build step and no dependencies, and it is hosted on Vercel.

```
index.html              the whole site: HTML + CSS + JS
Parth_Panchal_CV.pdf    served by the Download CV buttons
*.pdf                   certificates, opened in the in-page viewer
docs/*.svg              the animated graphics above (hand-built, no external services)
```

```bash
git clone https://github.com/PARTHPANCHAL3656/Portfolio && cd Portfolio
python3 -m http.server 8000      # → http://localhost:8000
```

<details>
<summary><b>Editing notes</b> (for future me)</summary>

<br/>

**New CV:** overwrite `Parth_Panchal_CV.pdf` (same filename). Update the "Updated …" label in the `#resume` section.

**New certificate:** drop the PDF in the repo root, copy a `cert-card` block in `#certs`, point its `openCert('Title','File.pdf')` at the file, and fix the `NN / NN` counters.

**Skill tags:** the colour class has to match the label, or the tag renders with the wrong colour.

| Label | Class |
|---|---|
| Proficient | `lv-pro` |
| Intermediate | `lv-mid` |
| Learning | `lv-new` |

**New project:** copy a `feat-card` (featured) or `p-card` (grid) block in `#projects`.

**The SVGs** are plain SVG with SMIL animation, so they run inside a GitHub README with no JavaScript. Edit the text directly in `docs/*.svg`.

</details>

<br/>

<div align="center"><sub>Vadodara, India &nbsp;·&nbsp; If it ships, it counts.™</sub></div>
