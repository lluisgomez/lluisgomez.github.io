# lluisgomez.github.io

Source of my personal website, <https://lluisgomez.github.io/>, built by GitHub Pages
(Jekyll, based on the [Academic Pages](https://github.com/academicpages/academicpages.github.io) template).
Pushing to `master` publishes the site automatically.

## Where things are

| Page | File |
|---|---|
| About + News | `_pages/about.md` |
| Publications | `_pages/publications.md` (generated, see below) |
| Projects | `_pages/projects.md` |
| Team | `_pages/team.md` |
| Teaching | `_pages/teaching.md` |
| CV | `_pages/cv.md` (summary) and `files/LluisGomezBigorda_CV.pdf` (full CV) |
| Menu | `_data/navigation.yml` |
| Name, bio, profile links | `_config.yml` |

## Adding a publication

Publications live in `_data/publications.bib`; the Publications page is generated from it.

1. Add the BibTeX entry to `_data/publications.bib`. Entries are grouped by the `year` field, and
   within a year they keep the order of the bib file. Optional fields: `url` (shown as **Link**),
   `pdf`, `code`, `project`. For accepted papers, put "Accepted (to appear)" in the `booktitle`.
2. Regenerate the page (needs `bibtexparser` version 1.x):

   ```bash
   pip install "bibtexparser<2"
   python scripts/bib_to_markdown.py
   ```

3. Commit both `_data/publications.bib` and `_pages/publications.md`.

## Updating the CV

The full CV is written in LaTeX in `cv/LluisGomezBigorda_CV.tex`.

```bash
cd cv
latexmk -pdf LluisGomezBigorda_CV.tex
cp LluisGomezBigorda_CV.pdf ../files/LluisGomezBigorda_CV.pdf
```

It needs a TeX Live installation with the `ebgaramond` font package (on Debian/Ubuntu:
`texlive-latex-extra` and `texlive-fonts-extra`). LaTeX build files in `cv/` are ignored by git.

When the CV changes, check whether `_pages/cv.md` (the web summary) and the other pages need the
same update: publications and metrics, projects (`_pages/projects.md`) and supervision (`_pages/team.md`).
