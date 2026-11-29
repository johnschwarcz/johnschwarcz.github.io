# johnschwarcz.github.io

Source of this GitHub Pages site, built with [Quarto](https://quarto.org).

## Publishing

GitHub Pages must publish the site from the `docs/` folder on `main`.
In Settings > Pages > Build and deployment, the source must be "Deploy from a branch", with branch `main` and folder `/docs`.
With any other branch or folder, the site does not show what is committed in `docs/` on `main`.

To update the site:

1. Edit the `.qmd` pages at the repository root (site settings are in `_quarto.yml`).
2. Run `quarto render`. It writes the whole site to `docs/` (`output-dir: docs`), so don't edit the files in `docs/` by hand.
3. Commit the changed sources together with `docs/` on `main`, and push.

Don't use `quarto publish gh-pages`: it pushes the site to a separate `gh-pages` branch, not to `docs/` on `main`.
