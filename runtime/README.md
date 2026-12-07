# Runtime environment registry

[`sandbox_environments.json`](sandbox_environments.json) stores the Python interpreters available to agentic trajectory synthesis.
The registry is managed by [`SandboxEnvironmentService`](../src/web/service/sandbox_environment_service.py) and exposed through `/api/sandbox-environments`.

## Registry structure

The top-level `default_id` selects the default entry in `items`.
Each entry records an `id`, a display `name`, an absolute `python_path`, and creation and update timestamps.
These paths refer to interpreters on the machine running the backend.

The built-in `env-default` entry is named `Default Python`.
When the registry is loaded, its interpreter path is synchronized with the Python executable running the backend.
If the registry is missing or cannot provide valid entries, the service creates a default registry.

## Managing environments

Use the interface or the sandbox environment API to register a named Python executable.
The service validates that the executable exists and can be run, and rejects duplicate names or interpreter paths.
A synthesis task can select an entry using `sandbox_environment_id`; an omitted selection uses the registry default.

At least one registered environment must remain.
Deleting the current default selects the first remaining entry as the new default.

The registry contains interpreter locations rather than environment packages.
Install the packages needed by generated code into the selected Python environment before starting a task.
