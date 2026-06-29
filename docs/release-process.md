# Updating & Releasing

This project ships **two artifacts**, triggered independently:

| Artifact | Where | Triggered by | Workflow |
|---|---|---|---|
| Multi-arch Docker image | `ghcr.io/rodenj1/weatherlink-bridge` | push to `main` (→ `:latest`) and `v*` tags (→ `:X.Y.Z`, `:X.Y`) | `.github/workflows/ci.yaml` |
| Python wheel + sdist | PyPI (`weatherlink-bridge`) | a **published GitHub Release** | `.github/workflows/release.yml` |

So a routine merge to `main` refreshes the `:latest` image automatically; a
tagged GitHub Release additionally publishes to PyPI and produces versioned
image tags.

---

## 1. Routine changes (day-to-day updates)

1. **Branch** from `main`:
   ```bash
   git switch -c feat/my-change   # or fix/…, docs/…, etc.
   ```
2. **Install + work** (one-time hook install per clone):
   ```bash
   uv sync
   uv run pre-commit install --install-hooks \
       --hook-type pre-commit --hook-type commit-msg --hook-type pre-push
   ```
3. **Run the gates locally** (the pre-push hook runs these too):
   ```bash
   uv run ruff check src tests && uv run ruff format --check src tests
   uv run pyright src && uv run mypy src
   uv run pytest                      # 100% coverage gate (>=95%)
   ```
4. **Commit** using [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/)
   — the `commit-msg` hook (commitizen) enforces the format. Allowed types:
   `feat, fix, docs, style, refactor, perf, test, build, ci, chore, revert,
   release, security`.
5. **Push and open a PR.** CI runs lint, type-check, and the test matrix
   (Python 3.12 / 3.13). The Docker build job is skipped on PRs.
6. **Merge to `main`.** CI rebuilds and pushes
   `ghcr.io/rodenj1/weatherlink-bridge:latest` (plus a `sha-<short>` tag).
   No version bump is needed for the rolling `:latest` image.

---

## 2. Versioning

Semantic Versioning. The version lives in **two** files that must always agree
(commitizen keeps them in sync):

- `pyproject.toml` → `[project] version`
- `src/weatherlink_bridge/__init__.py` → `__version__`

Bump policy (commitizen, from commit history):

| Commit type | Version bump |
|---|---|
| `feat:` | minor |
| `fix:` / `perf:` / `refactor:` | patch |
| `BREAKING CHANGE` / `type!:` | major |

You can bump by hand, or let commitizen do it (updates both files + `CHANGELOG.md`):

```bash
uv run cz bump            # choose/derive the next version from commits
```

---

## 3. Cutting a release (PyPI + versioned image)

> One-time setup must be done first — see section 4.

1. Bump the version (section 2) so `pyproject.toml` and `__init__.py` match the
   release you intend (e.g. `0.2.0`).
2. Refresh the lock and commit:
   ```bash
   uv lock
   git add pyproject.toml src/weatherlink_bridge/__init__.py uv.lock CHANGELOG.md
   git commit -m "release: v0.2.0"
   git push origin main
   ```
3. Create the GitHub Release with a tag that matches the version:
   ```bash
   gh release create v0.2.0 --title v0.2.0 --generate-notes
   ```
   This triggers, in parallel:
   - **`release.yml`** → verify-version → lint → test → build → **publish to
     PyPI** (OIDC) → sigstore-sign and attach the sdist/wheel to the Release.
   - **`ci.yaml`** (from the tag push) → **push the versioned image**
     `ghcr.io/rodenj1/weatherlink-bridge:0.2.0` and `:0.2`.

---

## 4. One-time setup (before the first release)

1. **PyPI pending publisher** — pypi.org → *Publishing* → add a pending trusted
   publisher:
   - PyPI project: `weatherlink-bridge`
   - Owner: `rodenj1` · Repository: `weatherlink-bridge`
   - Workflow filename: `release.yml` · Environment: `pypi`
2. **GitHub Environment** — repo *Settings → Environments* → create `pypi`
   (optionally add required reviewers as a release gate).
3. No secrets needed — authentication is OIDC. (For ghcr.io, the default
   `GITHUB_TOKEN` with `packages: write` is used; no setup required.)

---

## 5. What the pipelines enforce

- **`verify-version`** fails the release if the tag (minus `v`) ≠ the
  `pyproject.toml` version, and refuses drafts and pre-releases.
- Lint + type-check + test matrix must pass before any publish.
- `twine check --strict` and an artifact-filename version check gate the upload.
- All GitHub Actions are pinned to commit SHAs.

---

## 6. Verifying & rolling back

**Verify a release:**
```bash
uvx weatherlink-bridge==0.2.0 --version        # from PyPI
docker pull ghcr.io/rodenj1/weatherlink-bridge:0.2.0
```
Check the GitHub Release for the attached `.whl`, `.tar.gz`, and `.sigstore.json`.

**Roll back:** PyPI versions are immutable and cannot be overwritten. If a
release is broken, *yank* it on PyPI and publish a fixed **patch** version — do
not attempt to re-upload the same version. For deployments, pin to a known-good
image tag (`:0.1.0`) rather than `:latest` while investigating.

**Re-run a failed release:** if a run failed *after* `verify-version` but before
the PyPI upload, re-trigger via *Actions → Release → Run workflow* with the
existing tag. If PyPI already received the upload, bump to a new version instead.
