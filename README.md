# eliesgilfuster.eu

Personal website: plain HTML and CSS, no build step, no dependencies.
GitHub Pages serves the files in this repository as they are. The one exception: anything whose
name starts with `_` (for example `_drafts/`) is NOT published. (`_config.yml` and the absence of
`.nojekyll` are what make that work. Do not re-add `.nojekyll`.)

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

## Misc entries (write-ups, game pages)

Each entry is its own top-level folder, `<slug>/index.html`, so images and files can sit next to it
(`<slug>/img/`). The address will be `eliesgilfuster.eu/<slug>/`, with no `/misc/` in it, the same
as the games. The Misc page only lists entries, so they keep their address if sections change.
Pick a slug that does not clash with an existing page or game (`cv`, `talks`, a game's repo name, ...).

- New entry: follow the steps at the top of `_drafts/post-template.html`.
- Work in progress: keep it in `_drafts/` (unpublished) until it is ready, then move it to
  `<slug>/index.html`.
- Games stay in their own repositories. With Pages enabled there, a game at
  `github.com/emgilfuster/<repo>` is served at `eliesgilfuster.eu/<repo>/`; link to it from an
  entry. The repository name becomes the public path, so do not rename the repository later.

## Releasing the Misc section (not done yet)

The Misc landing page is prepared in `_drafts/misc-index.html` and is not linked anywhere.
To release it:

1. Add the entries you want to its list (one `<li>` per entry, newest first).
2. `mkdir -p misc && git mv _drafts/misc-index.html misc/index.html` (then delete the comment at its top).
3. Add the nav link to the other pages (the page's own `aria-current` stays on Misc only):

       perl -0pi -e 's#(<a href="/service"[^>]*>Service</a>)#$1\n      <a href="/misc/">Misc</a>#' index.html cv.html publications.html talks.html service.html 404.html

4. Preview locally, then commit and push.
5. Check that `https://eliesgilfuster.eu/_drafts/post-template.html` gives a 404, so unpublished things stay unpublished.
