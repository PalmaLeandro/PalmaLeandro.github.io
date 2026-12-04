# Leandro Palma — personal site

Static site for GitHub Pages. No build step.

```
index.html              homepage: photo, bio, links, publications, projects
projects/index.html     Projects tab: one card per project
projects/gasp/index.html         GASP project page (ACCV 2026)
projects/gasp/GASP_ACCV2026.pdf  accepted manuscript
projects/gasp/img/               figures exported from the paper (+ gasp_qr.svg/png)
assets/style.css        shared styles (Roboto, indigo accent)
assets/img/profile.jpg  photo (640px, resized from doc/palmalea.jpg)
assets/Leandro_Palma_CV.pdf  CV (copy of doc/Leandro_Palma_CV.pdf)
assets/favicon.svg
.nojekyll               serve files as-is (skip Jekyll)
```

## Publish

1. Create a public repo named exactly `PalmaLeandro.github.io` (your GitHub username + `.github.io`).
2. Push these files to the `main` branch:
   ```
   git init && git add . && git commit -m "Personal site"
   git branch -M main
   git remote add origin git@github.com:PalmaLeandro/PalmaLeandro.github.io.git
   git push -u origin main
   ```
3. In the repo: Settings → Pages → Source: "Deploy from a branch", branch `main`, folder `/ (root)`.
4. The site goes live at https://palmaleandro.github.io within a minute or two; the project page at https://palmaleandro.github.io/projects/gasp/.

## Adding a project

Add a `<li class="project-card">` to `projects/index.html` (and to the Projects section of `index.html`), pointing at the project's own folder, e.g. `projects/newproject/index.html`.

## Updating the CV or photo

`doc/` holds the originals and is not committed. Copy a new CV over `assets/Leandro_Palma_CV.pdf`; for a new photo, resize to ~640px square into `assets/img/profile.jpg`.

## Things to fill in

Search for `EDIT:` in the HTML:
- `index.html`: personalize the bio; add a Google Scholar link.
- `index.html` and `projects/gasp/index.html`: add the arXiv link once the ID is assigned, and a Code button if you release code.
- After the proceedings come out, add the DOI to the BibTeX entries.
