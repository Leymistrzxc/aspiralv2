# Astral Insights
Static zodiac site (signs, daily horoscopes, compatibility). No build step.

## Deploy on GitHub Pages
1. Create a repo, e.g. `astral-insights`, and upload `index.html`, `.nojekyll`, `README.md`.
2. Repo **Settings → Pages → Build and deployment**: Source = *Deploy from a branch*, Branch = `main` / `(root)`.
3. Your site goes live at `https://<username>.github.io/astral-insights/` in about a minute.

Or from a terminal:
```
git init && git add . && git commit -m "Astral Insights"
git branch -M main
git remote add origin https://github.com/<username>/astral-insights.git
git push -u origin main
```
Horoscope text is sample content for design purposes.
