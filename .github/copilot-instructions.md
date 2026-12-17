
# Repository Overview

説明は日本語で表示する。

This is a static GitHub Pages repository. It currently contains only the README and a GitHub Actions deployment workflow; it has no application framework, package manifest, build step, or test suite.

# Build, Test, and Lint

- There is no build command.
- There is no local test suite or lint configuration.
- Do not add a framework or package tooling unless the repository is intentionally being converted from its current static-site setup.
- Deployments run through `.github/workflows/static.yml`; pushing to `main` or manually selecting the workflow creates a GitHub Pages deployment.
- For a local visual check of a static root, use a simple HTTP server from the repository root, for example `python3 -m http.server 8000`, then open `http://localhost:8000/`. This is for preview only and is not a repository build.

# Architecture

- GitHub Pages serves the repository root. The Pages artifact is the entire repository, with no generated build directory.
- `.github/workflows/static.yml` is the only deployment pipeline:
  - `main` pushes and manual `workflow_dispatch` runs trigger deployment.
  - It checks out the repository, configures Pages, uploads `.`, and deploys the upload with the GitHub Pages actions.
- `README.md` currently provides only the project title and does not define an additional site structure or conventions.

# Repository Conventions

- Keep changes compatible with serving directly from the repository root; avoid introducing files that require a build step unless the workflow is updated accordingly.
- GitHub Pages deployment permissions and concurrency are defined in the workflow. Preserve least-privilege `contents: read`, `pages: write`, and `id-token: write` permissions unless deployment requirements change.
- The workflow intentionally does not cancel in-progress deployments. Keep `cancel-in-progress: false` unless concurrent deployment behavior is deliberately changed.
- Static paths should remain GitHub Pages-safe. Account for the site being served from a repository subpath when adding links or asset references.
