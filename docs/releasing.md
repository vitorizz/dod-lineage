# Releasing

Nothing is published until a maintainer pushes a version tag. `release.yml` builds, checks and publishes `dod-lineage` to PyPI on a `v*` tag, with trusted publishing, so no token is stored in the repository.

## One-time setup (a maintainer, on pypi.org)

1. Sign in to PyPI and open **Your projects → Publishing → Add a new pending publisher**.
2. Fill in:
   - PyPI project name: `dod-lineage`
   - Owner: `vitorizz`
   - Repository: `dod-lineage`
   - Workflow: `release.yml`
   - Environment: `pypi`
3. In GitHub, under **Settings → Environments**, create `pypi` and add yourself as a required reviewer, so every upload waits for an approval.
4. Under **Settings → Rules → Rulesets**, restrict who can create tags matching `v*`, and protect `main` (pull requests required, status checks `test`, `test-core`, `test-ts`).

## Each release

1. Make sure `main` is green.
2. Set the version in `pyproject.toml`, `src/dod/__init__.py` (what `dod --version` prints) and `ts/package.json`, and move the `CHANGELOG.md` entry from "unreleased" to the version and date. For the first release, also replace the README's "Not on PyPI yet ... From a clone" lines with `pip install "dod-lineage[...]"`.
3. Merge that, then tag the merge commit:
   ```bash
   git tag v0.1.0 && git push origin v0.1.0
   ```
4. The workflow checks that the tag is on `main` and matches `pyproject.toml`'s version, builds the sdist and wheel, runs `twine check`, and publishes once the `pypi` environment is approved.

Check locally before tagging:
```bash
pip install build twine && python -m build && twine check dist/*
```
- The wheel holds only `dod`.
- The sdist holds the Python package, its tests, the demo they run, the examples and the scripts.

## TypeScript

`@dod-lineage/capture` (in `ts/`) isn't published by this workflow. To publish it by hand: `cd ts && npm ci && npm test && npm publish --access public`. You need an npm account with access to the `@dod-lineage` scope.
