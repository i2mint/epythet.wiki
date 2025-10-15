Here’s the checklist to make that job work with i2mint/epythet/actions/publish-github-pages, based on its action definition ([action.yml](https://github.com/i2mint/epythet/blob/bcacac005ae831154e8e8b6f1f37702f5ef8a38d/actions/publish-github-pages/action.yml)):

Repository and docs prerequisites
- Your repo must be installable with pip install -e . (i.e., have a valid pyproject.toml or setup.py/setup.cfg).
- Your code should import cleanly enough for autodoc to run. If some modules require heavy/optional deps or fail at import time, pass an ignore pattern to the action (e.g., with: ignore: "tests,notebooks,package.submodule") to skip them.
- If you need a specific Python version, set with: python-version: "3.11" (default is 3.10).

Workflow permissions
- The job pushes to the gh-pages branch, so the GITHUB_TOKEN needs write access to contents. Add this at the workflow or job level:
  permissions:
    contents: write
- Ensure your repository’s “Actions > General > Workflow permissions” isn’t blocking write. If it’s set to “Read repository contents permission,” either change it to “Read and write” or rely on the per-workflow permissions block above.

GitHub Pages configuration
- In Settings > Pages:
  - Source: Deploy from a branch
  - Branch: gh-pages, folder: / (root)
- If the repo is private, make sure your plan/org policy allows Pages for private repos.
- Branch protections on gh-pages (if any) must allow the actions bot to push (or remove protection).

Job wiring
- The job has needs: publish. Ensure that the publish job exists and completes successfully, or remove that dependency.
- The if condition runs on the default branch only. Confirm your repo’s default branch is set as expected (main vs master).

Action inputs you might want to adjust
- github-token: continue to pass ${{ secrets.GITHUB_TOKEN }} (no extra secret needed).
- docs-branch: defaults to gh-pages; change if you want a different branch.
- docs-dir: defaults to ./docsrc/_build/html/; if you post-process docs elsewhere, update this.

Important note about Jekyll vs Sphinx assets
- The action sets enable_jekyll: true when publishing. Sphinx outputs folders like _static and _sources, which GitHub Pages’ Jekyll will ignore unless a .nojekyll file is present. If after deployment you see missing CSS or assets, this is likely why.
  - Workarounds: fork/wrap the action to set enable_jekyll: false (which adds .nojekyll), or add a .nojekyll file to the published output. If you can’t change the action, consider opening an issue or using a custom step with peaceiris/actions-gh-pages and enable_jekyll: false.

Optional quality-of-life tweaks
- Add caching (pip) to speed up builds.
- Add concurrency to avoid overlapping deployments:
  concurrency:
    group: pages
    cancel-in-progress: true

With these in place, the composite action will:
- Check out your repo
- Set up Python
- pip install epythet and your project
- Run epythet quickstart . [--ignore ...] to build docs to ./docsrc/_build/html/
- Push that folder to gh-pages using the provided token