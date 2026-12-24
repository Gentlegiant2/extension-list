# extension-list

A Firefox loader reads `extensions.json` from `main` to decide which extensions to install.

To add an extension:

1. Put it in its own repo under this account, with `manifest.json` at the root and a fixed `browser_specific_settings.gecko.id`.
2. Add `{ "repo": "<repo name>", "id": "<that ID>" }` to `extensions.json` and push to `main`. No loader reinstall is needed.

- Repo names may use only letters, digits, `-` and `_`. One invalid entry makes the loader reject the whole file.
- This file is public. A private repo can be listed with `"private": true`, which reveals its name, and the loader's GitHub token must be given access to it.
- One private extension is built into the loader itself and is deliberately not listed here.
- The loader is not stored in this repo. It is `extension-loader.cfg` in the Firefox install folder on the owner's PC.
