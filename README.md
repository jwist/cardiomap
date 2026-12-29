# CardioMap website (draft)

Static site built with [Hugo](https://gohugo.io), no theme. Published at https://jwist.github.io/cardiomap/ by the GitHub Actions workflow on every push to `main`.

- All the text of the home page is in `content/_index.md` (one block per section).
- Layout: `layouts/_default/baseof.html` (header, footer) and `layouts/index.html` (sections).
- Style: `static/css/site.css` (Helvetica, white, grey and black, one red accent).
- Pictures: `static/img/`.

Preview locally:

    hugo server

then open http://localhost:1313/cardiomap/.

The site carries a `noindex` tag and a draft banner while `noindex` and `draft_banner` are set in `hugo.toml`.
