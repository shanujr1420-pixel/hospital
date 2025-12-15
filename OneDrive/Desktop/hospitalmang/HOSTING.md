# Hosting on GitHub Pages

This repository is prepared for GitHub Pages. The static site is in the `docs/` folder.

Steps to publish:

1. Create a GitHub repository (on https://github.com/new).

2. Add the remote and push your local repo (replace URL):

```bash
git remote add origin <your-repo-url>
git push -u origin master
```

3. On GitHub: go to **Settings → Pages**, set the source to branch `master` (or `main`) and folder `/docs`, then save.

4. Wait a minute for Pages to build. Your site will be available at `https://<your-username>.github.io/<repo-name>/`.

A GitHub Actions workflow has been added at `.github/workflows/gh-pages.yml` that will automatically deploy the `docs/` folder to the `gh-pages` branch on push to `master` or `main`, and can also be triggered manually from the Actions tab. No additional secrets are required (it uses the built-in `GITHUB_TOKEN`).
