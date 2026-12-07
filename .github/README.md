# GitHub Actions

[`workflows/package-electron.yml`](workflows/package-electron.yml) builds the macOS Electron desktop application.
It runs on pushes to `main` or `master` and can also be started manually with `workflow_dispatch`.

## Build flow

The workflow checks out this backend repository and prepares Node.js 20 and Python 3.11 on a macOS runner.
After installing the backend dependencies from `requirements.txt`, it calls [`scripts/package_desktop_app.sh`](../scripts/package_desktop_app.sh) to obtain the frontend and package the application.

For CI builds, the frontend repository is resolved as `https://github.com/<repository_owner>/DataFactory-Frontend.git`.
That repository must be accessible to the runner.
The script uses a sibling `DataFactory-Frontend` directory and leaves automatic checkout updates disabled for this build.

The generated files are copied from the frontend's `dist_electron/` directory and uploaded as the `datafactory-desktop-mac` workflow artifact.
The workflow uploads a build artifact; it does not create a GitHub release.

## Local equivalent

Run the same packaging entry point from the backend root:

```bash
bash scripts/package_desktop_app.sh
```

The [scripts guide](../scripts/README.md) describes the environment variables used to choose or update the frontend checkout.
