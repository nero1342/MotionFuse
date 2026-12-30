# MotionFuse project page

Static project page for *MotionFuse: Multi-Stream Motion Fusion for Motion Generation*.
No build step: everything is plain HTML and CSS.

```
index.html              the page
viewer.html             interactive 3D comparison viewer (self-contained, ~32 MB)
static/css/style.css    styles
static/images/          figures cropped from the paper
static/pdf/             paper PDF
.nojekyll               tells GitHub Pages to serve the files as they are
```

## Preview locally

```bash
python3 -m http.server 8000
```

Then open http://localhost:8000.

## Publish on GitHub Pages

1. Create a repository on GitHub and push this folder to its `main` branch.
2. In the repository, open **Settings → Pages**, set **Source** to "Deploy from a branch",
   pick `main` and `/ (root)`, and save.
3. The page appears at `https://<user>.github.io/<repo>/` after a minute or so.

## Things to fill in

- `index.html`: the arXiv and Code buttons are commented out in the links row; add the URLs when they exist.
- `index.html`: the BibTeX entry has no venue or arXiv id yet.
