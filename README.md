# Claudia Fava — personal website

Plain HTML + CSS, no build step. Works directly on GitHub Pages.

## Files
- `index.html` — the whole site on one page: About Me, Research, Media and Contact sections (the top menu scrolls to each)
- `assets/css/style.css` — all styling (colours and fonts at the top)
- `images/` — placeholder photos; replace each with your own image **using the same file name**
- `.nojekyll` — tells GitHub to serve the files as they are (leave it in)

## Publish on GitHub
1. Create a new repository named exactly `YOURUSERNAME.github.io` (public).
2. Click **Add file → Upload files**, drag in everything from this folder (including the `assets` and `images` folders), and commit.
3. Go to **Settings → Pages**, set Source to **Deploy from a branch**, branch `main`, folder `/ (root)`, and save.
4. After a minute or two the site is live at `https://YOURUSERNAME.github.io`.

## Things to fill in (search the files for `YOUR`)
- Email address, LinkedIn, ORCID (footer on every page + contact page)
- Formspree form ID in `contact.html` (sign up free at formspree.io so the contact form emails you)
- Publication titles and links in `research.html`
- The quote on the home page: make it yours

## Editing tips
- The navigation and footer are repeated on each page: if you change one, change all four.
- To add a news item, copy one `<li>...</li>` block in the "Recently" timeline on `index.html`.
- To change the accent colour, edit `--accent` and `--accent-dark` at the top of `style.css`.
- Compress photos before uploading (under ~500 KB each) so the site loads quickly.
