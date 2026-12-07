# Desktop packaging scripts

[`package_desktop_app.sh`](package_desktop_app.sh) packages the companion frontend as a macOS Electron application.
It resolves the backend root from its own location, so it can also be called from another working directory.

## Run

With Git, Node.js, and npm available, run:

```bash
bash scripts/package_desktop_app.sh
```

The GitHub Actions build uses Node.js 20 and Python 3.11 and installs the backend dependencies before invoking this script.
For local builds, prepare the backend environment as described in the [project README](../README.md).

The script reuses an existing frontend Git checkout or clones one when needed.
It then runs `npm ci` and `npm run desktop:package` inside that checkout.
The frontend currently packages a macOS application directory with publishing disabled.
Build output is written to the frontend's `dist_electron/` directory.

## Checkout options

| Variable | Default | Purpose |
| --- | --- | --- |
| `DATAFACTORY_FRONTEND_DIR` | Sibling `DataFactory-Frontend` directory | Location of the frontend checkout |
| `DATAFACTORY_FRONTEND_REPO` | `https://github.com/SongY123/DataFactory-Frontend.git` | Repository to clone when no checkout exists |
| `DATAFACTORY_FRONTEND_UPDATE` | `0` | Set to `1` to update an existing checkout with `git pull --ff-only` |

For example, use a frontend checkout in a different location:

```bash
DATAFACTORY_FRONTEND_DIR=/path/to/DataFactory-Frontend \
  bash scripts/package_desktop_app.sh
```

An existing checkout is used without pulling by default.
When updates are enabled, the script refuses to pull if the frontend has staged or unstaged changes to tracked files.
The repository URL is used for cloning; it does not change the remote of an existing checkout.
