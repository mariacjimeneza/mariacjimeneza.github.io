# mariacjimeneza.github.io

Personal academic website of María Camila Jiménez Amaya, served by GitHub Pages at
<https://mariacjimeneza.github.io>.

Plain HTML and CSS — no Jekyll, no build step. Edit a file, commit, and the site updates in a minute or two.

## Files

| File | What it holds |
|---|---|
| `index.html` | About page: bio, job-market note, research interests, education, visiting positions, contact |
| `research.html` | Job market paper, working papers, publications, reports, conference presentations |
| `teaching.html` | Teaching experience grouped by institution |
| `bio.html` | Short personal biography |
| `assets/css/style.css` | All styling. Colours and fonts are variables at the top (`:root`) |
| `assets/img/` | Profile photo and favicon |
| `files/` | CV and paper PDFs |
| `.nojekyll` | Tells GitHub Pages to serve the files as they are |

The header, sidebar and footer are repeated in the four HTML pages. If you change a link there
(e.g. add Google Scholar), change it in all four.

## Pending items

Search the code for `TODO` — every placeholder is marked, and shows on the page with a yellow highlight
until it is replaced.

1. **Job market paper** – title, abstract, keywords, and the PDF (e.g. `files/Jimenez_JMP.pdf`; point the
   "Latest version" button to it).

To update the CV, replace `files/CV_Jimenez_Amaya.pdf` (keep the file name so the links keep working).

To change the photo, replace `assets/img/profile.jpg` (portrait, 4:5, e.g. 640 × 800 px).

## Adding a publication

Copy one `<li>` block inside `<ul class="pubs">` in `research.html` and edit title, authors, journal and links.
The abstract opens and closes with the `<details>` element; no JavaScript is involved.

## Search engines

`sitemap.xml` and `robots.txt` tell search engines which pages exist. When you add a page, add it to
`sitemap.xml` too. The About page carries schema.org `Person` data (in the `<head>`) linking the site to the
ORCID, Scholar, GitHub, LinkedIn and GSSI profiles.

## Publishing

In the repository settings → *Pages*, set **Source: Deploy from a branch**, branch `main`, folder `/ (root)`.
