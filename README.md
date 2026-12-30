# Issue-to-PR Agent

Issue-to-PR Agent is a Python coding agent that turns a GitHub issue into a tested pull request. It uses LangGraph to orchestrate a small TDD loop:

1. Fetch the issue and clone the repository.
2. Explore likely source and test files.
3. Ask an LLM to write a regression test and verify that it fails.
4. Ask the LLM to implement a fix, retrying until the full test suite passes or the configured budget is exhausted.
5. Commit the change, push the branch, and open a pull request (or produce a dry-run preview).

The repository includes a deterministic offline demo, so the workflow can be exercised without GitHub or LLM credentials.

## Architecture

```mermaid
flowchart TD
    User[Developer] --> CLI[issue-to-pr CLI]
    CLI --> Config["AgentConfig<br/>.env + environment"]
    CLI --> Workflow

    subgraph Workflow[LangGraph Issue-to-PR workflow]
        Fetch["Fetch issue and clone repository"]
        Explore["Explore repository<br/>and select relevant files"]
        Repro[Generate regression test]
        ReproTest[Run targeted pytest]
        ReproDecision{"Failing test<br/>confirmed?"}
        Fix[Generate and apply fix]
        FullTest[Run full pytest suite]
        FixDecision{"All tests<br/>pass?"}
        PRDraft["Draft PR from diff<br/>and test summary"]

        Fetch --> Explore --> Repro --> ReproTest --> ReproDecision
        ReproDecision -- No, attempts remain --> Repro
        ReproDecision -- Yes --> Fix
        Fix --> FullTest --> FixDecision
        FixDecision -- No, attempts remain --> Fix
        FixDecision -- Yes --> PRDraft
        ReproDecision -- No attempts left --> Failed[Workflow failed]
        FixDecision -- No attempts left --> Failed
    end

    Config -. configures .-> Workflow

    GitHub["GitHub API<br/>issues, clone URLs, pull requests"]
    LLM["LLM adapter<br/>OpenAI / Anthropic / demo"]
    Sandbox["Sandbox<br/>local or Docker"]
    Workspace["SandboxWorkspace<br/>files, pytest, Git"]

    Fetch <--> GitHub
    Explore <--> LLM
    Repro <--> LLM
    Fix <--> LLM
    PRDraft <--> LLM
    Fetch --> Workspace
    Explore --> Workspace
    Repro --> Workspace
    ReproTest --> Workspace
    Fix --> Workspace
    FullTest --> Workspace
    PRDraft --> Workspace
    Workspace --> Sandbox
    PRDraft -->|commit and push| GitHub
    PRDraft -->|create or preview PR| Result[Pull request result]
```

The `LocalSandbox` is used for development and the offline demo; `DockerSandbox` provides stronger isolation for live runs that execute untrusted repository code. The LLM only proposes structured plans and edits—the workflow applies them inside the sandbox and gates PR creation on the test results.

## Requirements

- Python 3.11 or newer
- Git
- Docker, only when using `SANDBOX_BACKEND=docker`
- A GitHub token and an API key for the selected LLM provider for live runs

## Install

```bash
python -m venv .venv
source .venv/bin/activate
python -m pip install -e ".[dev]"
```

Copy `.env.example` to `.env` and set the credentials for a live run. The default sandbox is `local`; use Docker for stronger isolation when running untrusted repository code:

```bash
cp .env.example .env
```

## Offline demo

The demo creates a temporary bare Git remote from `examples/sample_buggy_repo`, runs the complete workflow with a scripted LLM, and writes the generated PR metadata to `.demo_output/`:

```bash
issue-to-pr --demo
```

No network access, GitHub token, or provider API key is required for the demo. The offline demo uses a host-local bare repository, so it should use the default local backend. The Docker backend is intended for live runs against a reachable GitHub repository.

## Live usage

The agent accepts either a full issue URL or the short `owner/repository#number` form:

```bash
issue-to-pr --issue https://github.com/owner/repository/issues/123
issue-to-pr --issue owner/repository#123
```

Useful overrides are available on the command line:

```bash
issue-to-pr \
  --issue owner/repository#123 \
  --provider anthropic \
  --model claude-sonnet-4-20250514 \
  --sandbox docker \
  --dry-run
```

`--dry-run` still creates and tests the branch inside the temporary sandbox, but does not push it or create a live GitHub pull request.

## Configuration

Configuration is read from `.env` and environment variables. The main settings are:

| Variable | Default | Purpose |
| --- | --- | --- |
| `GITHUB_TOKEN` | empty | Token used to read repositories and open pull requests |
| `LLM_PROVIDER` | `openai` | `openai`, `anthropic`, or `demo` |
| `LLM_MODEL` | provider-specific | Model sent to the selected provider |
| `OPENAI_API_KEY` / `ANTHROPIC_API_KEY` | empty | Provider credentials |
| `SANDBOX_BACKEND` | `local` | `local` or `docker` |
| `DOCKER_IMAGE` | `issue-to-pr-sandbox:latest` | Docker image for the sandbox backend |
| `MAX_REPRO_ATTEMPTS` | `2` | Maximum attempts to produce a failing regression test |
| `MAX_FIX_ATTEMPTS` | `4` | Maximum fix iterations after reproduction |
| `COMMAND_TIMEOUT_SECONDS` | `120` | Timeout for Git and pytest commands |
| `DRY_RUN` | `false` | Disable pushing and live PR creation |

## Development

Run the tests and the offline demo from the repository root:

```bash
pytest
issue-to-pr --demo
```

The Docker image installs `pytest` and `ruff`, but it does not install arbitrary dependencies from a cloned repository. Projects with additional runtime or test dependencies should provide an image that contains them or use the local backend in a prepared environment.

## Security notes

- The LLM can write and execute code from the target repository. Prefer the Docker backend for repositories you do not fully trust.
- The local backend is a temporary working directory, not a security boundary.
- Do not commit `.env` or place long-lived secrets in repository files.
- Docker cloning requires network access. Tests run in the same container and may also access the container's configured network unless the image or Docker runtime is further restricted.

## Project layout

```text
src/issue_to_pr/
  cli.py             Command-line entry point
  graph.py           LangGraph workflow and retry routing
  github_client.py   GitHub REST client and offline local client
  llm.py             OpenAI, Anthropic, and scripted adapters
  sandbox.py         Local and Docker execution backends
  tools.py           Repository, pytest, and Git helpers
  models.py          Pydantic models and workflow state
tests/               Unit and end-to-end tests
examples/            Offline demo repository and issue payload
docker/              Sandbox image definition
```

## License

This project is licensed under the MIT License. See [LICENSE](LICENSE).
