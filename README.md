# Saiyeesh Rathish — SE Portfolio Site

A single-page, **zero-build** portfolio site for the engineer → Solutions Engineer transition. It frames the narrative, the DocuSign impact ($5M, 100+ accounts migrated), and links all 13 SE-toolkit projects.

Pure static HTML/CSS/JS — open `index.html`, or deploy the folder anywhere.

![SE Portfolio Site — the hero section with the open-to-roles badge, name, positioning statement, and the "Why Solutions Engineering" and DocuSign impact sections](docs/screenshot.png)

---

## Preview locally

```bash
git clone https://github.com/srathish/se-portfolio
cd se-portfolio
open index.html        # just open the file
# or: python3 -m http.server 8080
```

## Deploy (pick one)

- **GitHub Pages** — repo Settings → Pages → deploy from `main` / root. Live at `https://srathish.github.io/se-portfolio/`.
- **Vercel** — `vercel` in this folder (framework preset: "Other"). Zero config.
- **Netlify** — drag-and-drop the folder.

## Customize

Everything is in [`index.html`](index.html):
- Text lives directly in the markup.
- The project grid is the `PROJECTS` array near the bottom — add/edit cards there.

## License

MIT
