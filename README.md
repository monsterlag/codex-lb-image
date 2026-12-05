# codex-lb-image

This repo builds container images of [Soju06/codex-lb](https://github.com/Soju06/codex-lb) `main`, which has not published an image since `1.25.0-beta.9` (2026-09-14) while fixes keep landing.

It holds only `.github/workflows/image.yml` and no codex-lb code. Every Monday, or on demand, it builds the newest upstream `main` commit whose upstream CI passed and pushes:

- `ghcr.io/monsterlag/codex-lb:main` (moves with each build)
- `ghcr.io/monsterlag/codex-lb:main-<commit>` (pinned)

No code changes; all credit to the upstream project. Build a specific commit: Actions → "Build image from upstream main" → Run workflow → `sha`.

The separate fork `monsterlag/codex-lb` is for upstream contributions and is not touched by this repo.
