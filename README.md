# Jinrong Fu · Academic homepage

Next.js static site for GitHub Pages. Use Node 22 or newer.

## Preview

Run `npm ci` and `npm run dev`, then open http://localhost:3000.
For a production preview, run `npm run build` and serve the generated
`out/` directory with `python3 -m http.server 8000 --directory out`.

## Edit the site

- Profile, contacts and navigation: content/config.toml
- Homepage section order: content/about.toml
- Introduction and current work: content/bio.md and content/research-overview.md
- Research page: content/research.md
- Paper list and homepage selections: content/publications.bib
- Dated updates: content/news.toml
- Committee roles and CV: content/leadership.toml and content/cv.md
- Legacy Experience content: content/experience.toml
- Profile photograph: public/portrait.webp

Keep committee roles, dates and responsibilities consistent across the profile,
biography, CV, leadership, experience and news files.

## Publish

Copy the repository contents (including .github/) into the GitHub Pages
repository. In Settings → Pages, choose GitHub Actions. Run the deployment
workflow manually from Actions. The supplied workflow does not deploy on push.
