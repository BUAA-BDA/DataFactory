# Backend source guide

The backend runs as a FastAPI application with AgentScope-based agents and supporting data tools.
Start it from the repository root with `PYTHONPATH=src python -m web.app`.

## Code organization

| Path | Responsibility |
| --- | --- |
| [`web/app.py`](web/app.py) | Application startup, route registration, database initialization, and generated-file serving |
| [`web/api/`](web/api/) | HTTP endpoints and streaming responses |
| [`web/service/`](web/service/) | Dataset preparation, synthesis tasks, agent interaction, and workflow assistance |
| [`web/dao/`](web/dao/) | Database access for datasets, tasks, results, users, and preferences |
| [`web/entity/`](web/entity/) | SQLAlchemy models and Pydantic request schemas |
| [`web/resources/`](web/resources/) | Backend configuration and versioned SQL migrations |
| [`agents/`](agents/) | Agent orchestration, worker roles, prompts, and Python execution support |
| [`tools/`](tools/) | Data inspection and table discovery tools |
| [`utils/`](utils/) | Configuration loading, model construction, authentication helpers, and logging |

## Preparation workflow

Dataset endpoints under `/api/datasets` register uploads and Hugging Face imports and expose file previews and SQL queries.
Reasoning synthesis endpoints under `/api/reasoning-distillation` start tasks and expose their generated results, including optional evaluation.
Trajectory synthesis endpoints under `/api/agentic-synthesis` use selected datasets and a registered Python environment to produce action traces.

The Factory Copilot uses `/api/workflow-assistant` for contextual chat and streaming assistance on preparation pages.
Interactive agent testing uses the chat endpoints together with workspace files and generated artifacts.
The complete endpoint list is available in `/docs` after the backend starts.

## Configuration and persistence

The application loads [`web/resources/config.yaml`](web/resources/config.yaml) at startup.
The default database is a local SQLite file, and pending migrations are applied by [`web/db_migration_runner.py`](web/db_migration_runner.py).
Applied migration names and checksums are verified against the database history, so existing migration files must remain consistent with that history.

Uploaded files, agent workspaces, and generated outputs are stored separately from source code according to the configured paths.
Python interpreter registrations are maintained in the top-level [runtime directory](../runtime/README.md).
