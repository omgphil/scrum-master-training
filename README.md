# CSM Training

A Markdown-based CSM study and training website, powered by Material for MkDocs and GitHub Pages.

- [Training home](docs/index.md)
- [Exam cheat sheet](docs/CSM-Cheat-Sheet.md)
- [Official references](docs/References.md)

## Publish on GitHub (no local Python required)

1. Extract the archive into your repository working directory (where `.git` is located). If upgrading the earlier layout, move the old root training folders and files into `docs/` or remove the old copies after confirming your edits are preserved. Do not remove `.git`.
2. Ensure the default branch is `main` (or update both branch references in `.github/workflows/deploy.yml`). Commit and push the files, including the hidden `.github` folder.
3. In the GitHub repository, open **Settings → Pages → Build and deployment → Source → GitHub Actions**. Select GitHub Actions, not Deploy from a branch. If Pages is unavailable, check repository visibility, plan, and administrator permissions.
4. Open **Actions → Build and deploy CSM training site → Run workflow** on `main`. The first push may have failed before Pages was enabled; rerun after configuration.
5. After the green deployment, open **Settings → Pages** and copy the published URL. Normally it is `https://USERNAME.github.io/REPOSITORY/`.

GitHub installs Python and MkDocs, builds the site and publishes it on every subsequent push to `main`. No local installation, personal access token or `gh-pages` branch is needed. GitHub Pages is generally public; do not commit confidential company materials, credentials or exam dumps.

## Update the training content

Edit Markdown under `docs/`, then commit and push. If adding a page, add it to `nav` in `mkdocs.yml` to expose it in the sidebar. Answer keys are separate pages, not interactive grading; search can include answers.

```bash
git add .
git commit -m "docs: publish CSM training website"
git push
```

## Optional local preview

Only for those who want to preview before pushing; requires Python 3.11 or newer.

```bash
python -m pip install -r requirements.txt
python -m mkdocs serve
```

Open `http://127.0.0.1:8000/`. The generated `site/` folder is ignored by Git.

## Multiple projects

Use a separate repository and Pages configuration for each unrelated project. Each has its own URL and workflow. The deployed site URL is obtained from GitHub Pages automatically.

## References

- [GitHub Pages publishing source](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site)
- [Material for MkDocs](https://squidfunk.github.io/mkdocs-material/)
- [Training references](docs/References.md)

The mock exams are original educational practice questions, not official or previously administered CSM exam questions. Material for MkDocs is scheduled to reach end of life on May 5, 2027, according to its maintainers; consider migrating to its successor Zensical for long-term maintenance.
