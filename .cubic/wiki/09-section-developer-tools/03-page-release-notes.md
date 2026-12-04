---
title: "Release Notes Generation & Agent Skills"
wiki_page_id: "page-release-notes"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [utils/release_notes/generate_release_notes.py](utils/release_notes/generate_release_notes.py)
- [utils/release_notes/fetch_prs.py](utils/release_notes/fetch_prs.py)
- [utils/release_notes/validate_notes.py](utils/release_notes/validate_notes.py)
- [utils/release_notes/generate_slack_message.py](utils/release_notes/generate_slack_message.py)
- [src/huggingface_hub/cli/skills.py](src/huggingface_hub/cli/skills.py)
- [README.md](README.md)
</details>

# Release Notes Generation & Agent Skills

The `huggingface_hub` project implements an automated pipeline for generating technical release notes and a skill-based system for AI agents. The release notes system automates the collection of merged Pull Requests (PRs), uses OpenCode agents to draft summaries, and validates the output for accuracy. Simultaneously, the project provides an "Agent Skill" mechanism that allows coding assistants like Claude Code or Cursor to interface with the `hf` CLI.

## Release Notes Pipeline

The release notes generation is an orchestrated process that synchronizes GitHub metadata with AI-driven content generation. It identifies changes between Git tags, fetches PR details, and iterates until the documentation matches the actual repository state.

### Data Flow and Orchestration

The orchestration script, `generate_release_notes.py`, manages the execution flow. It triggers metadata fetching, initial drafting, and a validation loop.

```mermaid
flowchart TD
    Start[Start Pipeline] --> Fetch[Fetch PRs since Tag]
    Fetch --> Cache[Cache PR Metadata as JSON]
    Cache --> Draft[Run OpenCode: hf-release-notes]
    Draft --> Validate{Validate Completeness}
    Validate -- Missing/Extra PRs --> Fix[Run OpenCode: hf-release-notes:validate]
    Fix --> Validate
    Validate -- Match Found --> Slack[Generate Slack Message]
    Validate -- Max Iterations --> Summary[Output Final Summary]
    Slack --> End[Pipeline Complete]
```

*The diagram shows the iterative flow from PR fetching to final Slack message generation.*
Sources: [utils/release_notes/generate_release_notes.py:12-25](utils/release_notes/generate_release_notes.py#L12-L25)

### PR Metadata Fetching

The `fetch_prs.py` utility uses `PyGithub` to extract data from the repository. It identifies squash-merge commits on the `main` branch since a specific tag and extracts PR numbers from commit titles using the pattern `\(#(\d+)\)$`.
Sources: [utils/release_notes/fetch_prs.py:20-25](utils/release_notes/fetch_prs.py#L20-L25), [utils/release_notes/fetch_prs.py:100-115](utils/release_notes/fetch_prs.py#L100-L115)

For each PR, the system fetches:
*  Title, Author, and Body.
*  Labels and Merge Date.
*  Documentation diffs (specifically `.md` files under `docs/`).
Sources: [utils/release_notes/fetch_prs.py:75-88](utils/release_notes/fetch_prs.py#L75-L88)

### Validation and Correction Loop

The validation logic ensures that the generated Markdown file contains references to every PR listed in the `manifest.json`. If discrepancies exist, the system re-invokes the OpenCode agent with a specific "validate" prompt to fix missing or extra PR entries.
Sources: [utils/release_notes/validate_notes.py:65-88](utils/release_notes/validate_notes.py#L65-L88), [utils/release_notes/generate_release_notes.py:61-75](utils/release_notes/generate_release_notes.py#L61-L75)

| Component | Function | File Reference |
| :--- | :--- | :--- |
| `fetch_prs_since_tag` | Retrieves all PRs merged since a given Git tag. | `fetch_prs.py` |
| `validate_release_notes` | Compares Markdown references against the JSON manifest. | `validate_notes.py` |
| `run_opencode_skill` | Executes non-interactive CLI commands for AI agents. | `generate_release_notes.py` |
| `generate_slack_message` | Summarizes notes into a format suitable for Slack. | `generate_slack_message.py` |

## AI Agent Skills

The `huggingface_hub` project includes a "Skill" system designed for AI coding agents. A skill is a Markdown-formatted command reference (`SKILL.md`) that describes the CLI's capabilities to an agent.

### The `hf-cli` Skill

The primary skill, `hf-cli`, is generated dynamically from the installed version of the `huggingface_hub` library. It documents all `hf` commands, their required arguments, optional flags, and common options like `--token` and `--format`.
Sources: [src/huggingface_hub/cli/skills.py:205-240](src/huggingface_hub/cli/skills.py#L205-L240), [README.md:95-105](README.md#L95-L105)

```mermaid
sequenceDiagram
    participant Agent as Coding Agent
    participant CLI as hf CLI
    participant FS as Local Filesystem
    
    Agent->>FS: Reads .agents/skills/hf-cli/SKILL.md
    CLI->>FS: hf skills add (Generates/Symlinks Skill)
    Note over Agent, CLI: Agent now understands CLI syntax
    Agent->>CLI: Executes 'hf models ls --json'
    CLI-->>Agent: Returns JSON Data
```

*This sequence illustrates how the Agent uses the generated skill to interact with the CLI.*

### Skill Management Commands

The `hf skills` command group provides tools to install and update these references.

*  **`hf skills add`**: Installs the `hf-cli` skill to `.agents/skills/` or a custom destination. It also creates symlinks for Claude Code in `.claude/skills/`.
*  **`hf skills list`**: Displays available skills from the Hugging Face marketplace.
*  **`hf skills update`**: Synchronizes installed skills with the latest CLI version or marketplace updates.
Sources: [src/huggingface_hub/cli/skills.py:345-420](src/huggingface_hub/cli/skills.py#L345-L420)

### Skill Metadata and Structure

Each skill contains a YAML frontmatter followed by Markdown documentation. The documentation includes:
1.  **Commands**: A list of all available subcommands and their help strings.
2.  **Common Options**: Explanations for global flags like `--format [auto|json|human|quiet|agent]`.
3.  **Tips**: Guidance on advanced features like mounting repositories via `hf-mount`.
Sources: [src/huggingface_hub/cli/skills.py:45-90](src/huggingface_hub/cli/skills.py#L45-L90), [src/huggingface_hub/cli/skills.py:242-265](src/huggingface_hub/cli/skills.py#L242-L265)

## Slack Announcement Generation

Following successful release notes generation, the `generate_slack_message.py` script summarizes the content for social communication. It uses an OpenCode skill to distill the technical notes into a user-friendly announcement.

### Ping Section
The script appends a deterministic "Ping" section to the Slack message. This section contains links to compare the release candidate (RC) branch against the `main` branch of downstream projects:
*  `transformers`
*  `datasets`
*  `diffusers`
*  `sentence-transformers`
Sources: [utils/release_notes/generate_slack_message.py:38-55](utils/release_notes/generate_slack_message.py#L38-L55)

## Summary

The Release Notes and Agent Skills systems represent a shift toward AI-native developer tooling. By automating the fetching, drafting, and validation of release documentation, the project maintains high-accuracy change logs. Simultaneously, the dynamic generation of CLI skills ensures that AI agents can reliably perform repository management, model downloads, and infrastructure jobs within the Hugging Face ecosystem.
