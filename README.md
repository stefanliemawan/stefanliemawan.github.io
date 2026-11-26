# stefanliemawan.github.io

Personal website, hosted free on GitHub Pages.

## Files
- `index.html` — the page
- `style.css` — styles (light/dark follows system setting)
- `cv.pdf` — downloadable CV
- `.nojekyll` — tells Pages to serve files as-is

## Preview locally
```bash
uv run python -m http.server 8000   # or just open index.html
```
Then visit http://localhost:8000.

## Deploy
1. Create a **public** GitHub repo named `stefanliemawan.github.io`.
2. Push this folder:
   ```bash
   git add . && git commit -m "Initial site"
   git remote add origin git@github.com:stefanliemawan/stefanliemawan.github.io.git
   git push -u origin main
   ```
3. Repo **Settings → Pages** → Source: *Deploy from a branch*, `main`, `/ (root)`.
4. Live at https://stefanliemawan.github.io within a minute or two.

To update the site, edit and push. Pages redeploys automatically.
