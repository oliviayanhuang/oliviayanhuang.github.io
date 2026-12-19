# Olivia's website deployment

The editable Next.js project is [PRISM](https://github.com/oliviayanhuang/PRISM). This repository hosts the website at <https://oliviayanhuang.github.io/> and the separate static project under `soundtrack/`.

## Manual deployment

1. Commit and merge the desired academic-site updates to PRISM `main`.
2. In this repository, enable **Settings → Pages → Source → GitHub Actions** once.
3. Open **Actions → Deploy personal website → Run workflow**, choose `main`, leave `source_ref` as `main`, and check `publish` to publish. Uncheck `publish` for a build-only run with a downloadable artifact.
4. Check the run summary for the actual PRISM commit and the successful Pages deployment. Check the live academic website and `/soundtrack/`.

The workflow generates a fresh Pages artifact from PRISM and includes the complete tracked `soundtrack/` directory. It does not need a personal access token or write access to the PRISM repository. The static academic files already committed here are the historical deployment snapshot. Subsequent Pages deployments come from the generated workflow artifact, while editable content stays in PRISM.

To roll back to a previous PRISM source commit, dispatch the workflow with its commit SHA as `source_ref`. All deployments use the `soundtrack/` snapshot from the deployment repository's selected branch.
