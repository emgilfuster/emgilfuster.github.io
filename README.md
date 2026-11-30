# eliesgilfuster.eu

Personal website: plain HTML and CSS, no build step, no dependencies.
GitHub Pages serves the files in this repository as they are.

## Updating

- News: add a `<li>` under the matching month in `index.html`, newest first.
- Publications: edit `publications.html`.
- Talks: edit `talks.html`.
- CV: replace `files/Gil-Fuster-CV.pdf`.
- Commit and push; the site updates within a minute or two.

## Preview locally

    python3 -m http.server 8000

then open http://localhost:8000.

## Fonts

- Montserrat Light/Medium are included in `fonts/` (SIL Open Font License).
- Headings use Ubuntu. Download "Ubuntu" from Google Fonts and copy `Ubuntu-Medium.ttf`
  into `fonts/`. Until that file exists, headings fall back to a system sans-serif.
