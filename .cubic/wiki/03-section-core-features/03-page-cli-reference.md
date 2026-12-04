---
title: "Command Line Interface (CLI) Reference"
wiki_page_id: "page-cli-reference"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [src/huggingface\_hub/cli/hf.py](src/huggingface_hub/cli/hf.py)
- [src/huggingface\_hub/cli/_cli_utils.py](src/huggingface_hub/cli/_cli_utils.py)
- [src/huggingface\_hub/cli/skills.py](src/huggingface_hub/cli/skills.py)
- [CLAUDE.md](CLAUDE.md)
- [README.md](README.md)
- [utils/generate\_cli\_reference.py](utils/generate_cli_reference.py)
</details>

# Command Line Interface (CLI) Reference

The `hf` Command Line Interface (CLI) provides a terminal-based entry point for interacting with the Hugging Face Hub. It enables users and AI agents to manage repositories, perform file operations, handle authentication, and execute cloud-based jobs without writing Python scripts.

Sources: [README.md:120-135](README.md#L120-L135), [src/huggingface_hub/cli/hf.py](src/huggingface_hub/cli/hf.py)

## CLI Architecture

The CLI is built using a modular Typer-based architecture. The entry point is `hf.py`, which registers various subcommands as Typer groups. To maintain performance, the system uses lazy loading for commands and groups, only importing the necessary implementation when a specific command is invoked.

Sources: [src/huggingface_hub/cli/hf.py:87-123](src/huggingface_hub/cli/hf.py#L87-L123), [CLAUDE.md:121-125](CLAUDE.md#L121-L125)

### Command Loading and Resolution

The CLI resolves commands through a specialized group class, `HFCliTyperGroup`. This class handles alias expansion, global formatting flag consumption, and repo type prefix rewriting.

```mermaid
flowchart TD
    Start[User Input] --> Resolve[HFCliTyperGroup.resolve_command]
    Resolve --> CheckLazy{Is Lazy Command?}
    CheckLazy -- Yes --> Materialize[Import Module & Attribute]
    CheckLazy -- No --> Direct[Use Loaded Command]
    Materialize --> Rewrite[Rewrite Repo Type Prefixes]
    Direct --> Rewrite
    Rewrite --> Consume[Consume Global Format Flags]
    Consume --> Execute[Invoke Command]
```

The diagram shows how the CLI processes user input, materializes lazy-loaded commands, and applies transformations before execution.
Sources: [src/huggingface_hub/cli/_cli_utils.py:114-165](src/huggingface_hub/cli/_cli_utils.py#L114-L165), [src/huggingface\_hub/cli/hf.py:125-148](src/huggingface\_hub/cli/hf.py#L125-L148)

## Core Command Groups

The CLI organizes functionality into logical groups. Each group corresponds to a specific resource type or utility.

| Command Group | Description | Source File |
| :--- | :--- | :--- |
| `auth` | Manages login, logout, and token switching. | `auth.py` |
| `repos` | Handles repository CRUD, tagging, and branching. | `repos.py` |
| `models` | Browses and searches model repositories. | `models.py` |
| `datasets` | Browses and queries datasets. | `datasets.py` |
| `spaces` | Manages Space runtimes and logs. | `spaces.py` |
| `jobs` | Runs and schedules jobs on HF infrastructure. | `jobs.py` |
| `buckets` | Manages Hugging Face Buckets storage. | `buckets.py` |
| `skills` | Manages tool definitions for AI assistants. | `skills.py` |

Sources: [src/huggingface_hub/cli/hf.py:104-123](src/huggingface_hub/cli/hf.py#L104-L123), [CLAUDE.md:121-125](CLAUDE.md#L121-L125)

## Global Configuration and Formatting

The CLI provides global options that apply to most leaf commands. These options control output style and verbosity.

### Output Formats
Leaf commands typically support multiple output formats through the `--format` option.

- **auto**: Automatically selects between `human` and `agent` based on the terminal environment.
- **human**: Renders data in formatted tables optimized for human readability.
- **json**: Returns data in machine-readable JSON format.
- **quiet**: Outputs only identifiers (e.g., repository IDs), one per line.
- **agent**: Optimized for AI agents like Claude Code.

Sources: [src/huggingface_hub/cli/_cli_utils.py:270-280](src/huggingface_hub/cli/_cli_utils.py#L270-L280), [CLAUDE.md:144-148](CLAUDE.md#L144-L148)

### Formatting Logic Flow

```mermaid
sequenceDiagram
    participant User
    participant CLI as HFCliTyperGroup
    participant Out as out (Singleton)
    
    User->>CLI: hf <command> --json
    CLI->>CLI: _consume_format_flags_for_leaf
    Note right of CLI: Detects --json flag
    CLI->>Out: set_mode(OutputFormat.json)
    CLI->>Out: set_no_truncate(True/False)
    CLI->>User: Renders JSON Response
```

The sequence diagram illustrates how global flags like `--json` are intercepted by the Typer group and applied to the global output manager before command execution.
Sources: [src/huggingface_hub/cli/_cli_utils.py:328-360](src/huggingface_hub/cli/_cli_utils.py#L328-L360)

## Repository Identification

The CLI supports a shorthand syntax for repository identification. It can automatically infer the repository type from a prefix.

- `models/user/repo` → Implicit `--type model`
- `datasets/user/repo` → Implicit `--type dataset`
- `spaces/user/repo` → Implicit `--type space`

Sources: [src/huggingface_hub/cli/_cli_utils.py:167-200](src/huggingface_hub/cli/_cli_utils.py#L167-L200)

## Skills for AI Agents

The `skills` command group allows the CLI to expose its own command reference as a tool for AI assistants. This is particularly used by tools like Claude Code and Cursor.

- `hf skills add`: Generates and installs a `SKILL.md` file locally or globally.
- `hf skills preview`: Outputs the generated skill documentation to standard output.
- `hf skills list`: Lists available marketplace skills.

Sources: [src/huggingface_hub/cli/skills.py:284-406](src/huggingface_hub/cli/skills.py#L284-L406), [README.md:146-155](README.md#L146-L155)

### Skill Generation Process

```mermaid
flowchart TD
    Invoke[hf skills add] --> Collect[Recursively walk Click groups]
    Collect --> Extract[Extract help text & parameters]
    Extract --> Format[Render Markdown list entries]
    Format --> Annotate[Add YAML prefix & tips]
    Annotate --> Save[Write to .agents/skills/hf-cli/SKILL.md]
```

This flowchart describes the automated generation of CLI documentation for AI consumption.
Sources: [src/huggingface_hub/cli/skills.py:168-245](src/huggingface_hub/cli/skills.py#L168-L245)

## System Maintenance

Utilities for updating and inspecting the CLI environment are located in the `system` module (aliased as `env`, `update`, `version`).

- **Update Check**: The CLI checks for updates on PyPI or Homebrew every 24 hours.
- **Self-Update**: The `hf update` command executes the platform-specific installer or `pip install -U` to refresh the library.

Sources: [src/huggingface_hub/cli/_cli_utils.py:618-645](src/huggingface_hub/cli/_cli_utils.py#L618-L645), [src/huggingface_hub/cli/hf.py:136-140](src/huggingface_hub/cli/hf.py#L136-L140)

## Summary

The `hf` CLI provides a robust, developer-friendly interface for managing Hub resources. Its architecture emphasizes performance through lazy loading and flexibility through global formatting options. By integrating specialized "skills," the CLI bridges the gap between human manual control and automated AI agent workflows.

Sources: [src/huggingface_hub/cli/hf.py](src/huggingface_hub/cli/hf.py), [src/huggingface_hub/cli/skills.py](src/huggingface_hub/cli/skills.py)
