# GitHub Deployment Guide

## Required repository settings

This release is intentionally build-free. Publish the repository root directly:

- Branch: `main`
- Folder: `/(root)`
- Entry file: `index.html`
- Jekyll processing: disabled by `.nojekyll`

## Upload checklist

Before publishing, confirm that the repository root contains:

- `index.html`
- `.nojekyll`
- `README.md`
- `offline/`
- `docs/`

Do not upload only the outer ZIP or an additional parent folder. GitHub Pages must be able to find `index.html` at the selected publishing root.

## Repository creation

1. Create an empty repository without adding a generated README or license.
2. Extract this package locally.
3. Upload or push all extracted files, including hidden files such as `.nojekyll`.
4. Commit to `main`.
5. Enable GitHub Pages from `main` and `/(root)`.

## Updates

For future releases, replace `index.html` and the offline standalone together so the hosted and direct-launch editions remain aligned. Update the release notes and QA report in the same commit.

## Rollback

Use Git history to revert to the prior known-good release commit. Avoid editing the production `index.html` directly in GitHub unless the change has been locally tested first.
