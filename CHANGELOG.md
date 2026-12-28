# 0.5.5

- Changes for the moonrepo -> Titon rebrand.

# 0.5.4

- Fixed invalid annotation values triggering an error.

# 0.5.3

- Rework oras annotations (again).

# 0.5.2

- Rework oras annotations.

# 0.5.1

- Fixed the `oras` library not being always available.

# 0.5.0

- Added the ability to publish to ghcr.io after being built.
- Added new inputs: `publish`, `namespace`.
- Updated action to support Node v24.
- Updated binaryen to v129.
- Updated wabt to v1.0.41.
- Switched to ESM.

# 0.4.2

- Added support for `wasm32-wasip1` target.
- Updated binaryen to v121.

# 0.4.1

- Added `prerelease` output.
- Fixed handling of prerelease identifiers/suffixes.

# 0.4.0

- Updated tag parsing to support prerelease metadata.
- Updated binaryen to v118.
- Updated wabt to v1.0.36.

# 0.3.3

- Updated binaryen to v117.
- Updated wabt to v1.0.35.

# 0.3.2

- Support changelogs within each crate, instead of just the root.

# 0.3.1

- Fixed broken tag parsing.

# 0.3.0

- Updated to support monorepo based tags.
- Added `tagged-project` output.

# 0.2.3

- Removed "Changelog" title from release body.

# 0.2.2

- Strip `v` from tags when checking changelogs and setting output.

# 0.2.1

- Renamed to `build-wasm-plugin`.

# 0.2.0

- Added `built`, `changelog-entry`, and `tagged-version` outputs.
- Will attempt to extract a changelog.
  - Refer to our readme for an updated GitHub workflow example.

# 0.1.0

- Initial release.
