# DAFactory: Data Agent Factory

DAFactory is an interactive playground for preparing training data for data agents.
It connects dataset preparation with reasoning data synthesis, agentic trajectory synthesis, and interactive testing.
The Factory Copilot assists with dataset discovery and prompt design throughout the preparation workflow.

This repository contains the Python backend.
The Vue interface and Electron desktop shell are maintained in the companion [DataFactory-Frontend](https://github.com/SongY123/DataFactory-Frontend) repository.

## Workflow

1. Register local datasets or import datasets from Hugging Face, then inspect their metadata and file previews.
2. Configure a model endpoint and a synthesis prompt to generate reasoning data or action trajectories.
3. Inspect task progress and generated results; reasoning synthesis also supports optional model-based evaluation.
4. Test an agent through natural language interaction with files in its workspace, then refine the preparation settings.

The Factory Copilot provides contextual assistance within the dataset and synthesis pages.
Model training takes place outside this application; a trained model can be exposed through a supported endpoint for interactive testing.

## Run the backend

Use Python 3.11, matching the desktop packaging workflow.
Run the following commands from this repository's root directory:

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
PYTHONPATH=src python -m web.app
```

The default service address is `http://127.0.0.1:8888`.

| Endpoint | Purpose |
| --- | --- |
| `/health` | Check that the backend is running |
| `/docs` | Browse and try the FastAPI endpoints |
| `/redoc` | Read the generated API documentation |

At startup, the backend initializes the configured database and applies pending SQL migrations.
The initial local demo account is `admin` with password `admin`.

## Configuration

Backend settings are loaded from [`src/web/resources/config.yaml`](src/web/resources/config.yaml).
This file controls the service address, database location, file storage, and default model provider.
The shared model factory supports Ollama, DashScope, and OpenAI-compatible services.
Synthesis tasks accept their own model name, API base URL, and API key through the interface.

Python interpreters available to trajectory synthesis are registered in [`runtime/sandbox_environments.json`](runtime/sandbox_environments.json).
See the [runtime directory guide](runtime/README.md) for how the registry is maintained.

## Run the interface

Place the frontend checkout beside this repository:

```text
workspace/
├── DataFactory/
└── DataFactory-Frontend/
```

With the backend running, open a separate terminal:

```bash
cd ../DataFactory-Frontend
npm ci
npm run dev
```

The development interface runs at `http://localhost:8001` and proxies `/api` requests to the backend on port `8888`.
The frontend also provides `npm run desktop:dev` for Electron development, which launches the local backend automatically.

## Desktop packaging

From the backend root, run:

```bash
bash scripts/package_desktop_app.sh
```

The script reuses a sibling frontend checkout when available, installs its dependencies, and builds the macOS Electron application into the frontend's `dist_electron/` directory.
See the [packaging guide](scripts/README.md) for checkout options and the [workflow guide](.github/README.md) for the GitHub Actions build.

## Repository guide

| Directory | Contents |
| --- | --- |
| [`.github/`](.github/README.md) | GitHub Actions workflow for packaging the desktop app |
| [`runtime/`](runtime/README.md) | Registry of Python environments used for trajectory execution |
| [`scripts/`](scripts/README.md) | Desktop packaging entry point |
| [`src/`](src/README.md) | Backend APIs, synthesis services, agents, and data tools |

Local databases, uploads, generated outputs, logs, and workspaces are created during use and are excluded by `.gitignore`.
