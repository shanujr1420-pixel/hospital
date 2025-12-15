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

Automatic deployment via GitHub Actions has been disabled and the workflow file removed. The `gh-pages` branch that previously served the site has been deleted; if you want to re-enable deployment in the future, re-add a workflow and the `docs/` folder will be published automatically.
