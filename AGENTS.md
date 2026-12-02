# Rove PhotoFrame

Read and follow the shared rules in [../../dotfiles/AGENTS.md](../../dotfiles/AGENTS.md) first (git, release builds, version bumps, installers, debug builds). This file only has what is specific to this project.

## Versioning

- Version scheme: bump the patch version by `0.0.1`, not the single-integer scheme.
- Besides the usual Tauri version files, keep the version label displayed in `index.html` in sync.

## Release builds

- The exe is `src-tauri/target/release/photoframe.exe`.
- Bundling is turned on in `src-tauri/tauri.conf.json`, so plain `pnpm tauri build` creates installers; use `--no-bundle`.
