# livery-examples / workshop-config

Organisation-level `workshop-config` for every repository in [`livery-examples`](https://github.com/livery-examples).

`config.toml` supplies:

- **`[enforced.forge]`** — GitHub host and `livery-examples` owner.
- **`[enforced.ci]`** — `github-actions` host and portable platform runner mappings (`linux` -> `ubuntu-latest`, `macos` -> `macos-latest`, `windows` -> `windows-latest`).
- **`[defaults.dependencies]`** — 30-day supply-chain cooldown (`exclude-newer = "30d"`) with `livery-*` exempt so canary jobs test new livery releases immediately.
- **`[defaults.registries]`** — publish example releases to GitHub Releases (`store = "releases"`) without polluting PyPI.
