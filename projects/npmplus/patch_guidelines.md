# How we would like patches made

- Fix the issue fully, but no unnecessary refactoring and no moving code into new helper functions that are not needed.
- No comments.
- Formatted as Biome formats it with the `biome.json` in `backend/` or `frontend/`; `pnpm biome ci` must pass there.
- Shell scripts must pass `shellcheck` with its default settings.
- Dockerfiles must pass `hadolint` with `--ignore DL3018 --ignore DL3003 --ignore DL3013`.
