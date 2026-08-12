# AELM public registry

`index-v1.json` is the machine-readable catalog for official AELM packages.
Each entry is pinned to a full Git commit and a SHA-256 content digest. Do not
edit a published entry in place: add a new version, and mark a withdrawn
version with `"yanked": true`.

The package source tree is under `registry/packages/`. Consumers resolve the
catalog explicitly with `aelm lib fetch <project.aproj> --catalog registry/index-v1.json`.
