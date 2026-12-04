---
title: "Contributing Guide & Code Conventions"
wiki_page_id: "page-contributing"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [CONTRIBUTING.md](CONTRIBUTING.md)
- [CODE\_OF\_CONDUCT.md](CODE_OF_CONDUCT.md)
- [AGENTS.md](AGENTS.md)
- [CLAUDE.md](CLAUDE.md)
- [SECURITY.md](SECURITY.md)
- [README.md](README.md)
</details>

# Contributing Guide & Code Conventions

The `huggingface_hub` project welcomes community contributions to improve its Python client library and CLI. This guide defines the standards for reporting bugs, suggesting features, submitting code, and adhering to the project's technical and social expectations.

Contributors must follow the [Code of Conduct](#community-standards) to ensure a respectful environment. Technical excellence is maintained through strict automated checks, specific commit conventions, and a philosophy that prioritizes simplicity and readability.

Sources: [CONTRIBUTING.md:16-24](CONTRIBUTING.md#L16-L24), [README.md:183-188](README.md#L183-L188)

## Issue Reporting and Feature Requests

The project requires opening an issue before submitting most pull requests. Maintainers prefer implementing code changes themselves to ensure consistency and rapid iteration.

### Bug Reports
To report a bug, you must:
1. Search existing issues to avoid duplicates.
2. Provide a short, self-contained code snippet that reproduces the bug in under 30 seconds.
3. Include the full traceback of any exceptions.
4. Provide local environment details by running `hf env`.

Sources: [CONTRIBUTING.md:26-34](CONTRIBUTING.md#L26-L34), [CONTRIBUTING.md:50-60](CONTRIBUTING.md#L50-L60)

### Feature Requests
A valid feature request includes:
* **Motivation**: Explain the problem or project need.
* **Description**: Provide a full paragraph detailing the feature.
* **Usage**: Provide a code snippet demonstrating the intended use.
* **Supporting Material**: Attach links to relevant papers or screenshots if applicable.

Sources: [CONTRIBUTING.md:62-76](CONTRIBUTING.md#L62-L76)

## Development Workflow

The development environment utilizes `uv` for dependency management and a standard Git fork-and-branch workflow.

### Environment Setup
1. Fork the repository on GitHub.
2. Clone your fork and add the `upstream` remote.
3. Synchronize your `main` branch with `upstream/main`.
4. Create a descriptive feature branch.
5. Initialize the environment:

```bash
   uv venv .venv
   source .venv/bin/activate
   uv pip install -e ".[dev]"
   ```

Sources: [CONTRIBUTING.md:83-116](CONTRIBUTING.md#L83-L116), [CLAUDE.md:7-10](CLAUDE.md#L7-L10)

### Code Quality Tools
You must run automated quality checks before committing. The project uses `make` commands to wrap linting and formatting tools.

| Command | Tooling Included | Purpose |
| :--- | :--- | :--- |
| `make style` | `ruff` | Auto-formats code and regenerates static files (imports, CLI docs). |
| `make quality` | `ruff`, `ty` | Checks formatting, linting, and type errors (read-only). |

Sources: [CONTRIBUTING.md:120-131](CONTRIBUTING.md#L120-L131), [AGENTS.md:14-22](AGENTS.md#L14-L22)

### Testing Standards
The project uses `pytest` for its extensive test suite. High-coverage tests are mandatory for all new features.

```mermaid
flowchart TD
    A[Start Test] --> B{Marker?}
    B -- No Marker --> C[api suite]
    B -- @pytest.mark.transfer --> D[transfer suite]
    B -- @pytest.mark.inference --> E[inference suite]
    D --> F{Xet Mode?}
    F -- @pytest.mark.xet --> G[Requires hf_xet]
    F -- @pytest.mark.no_xet --> H[Must run without hf_xet]
```

The diagram shows how tests are categorized into specific suites for CI execution.
Sources: [CONTRIBUTING.md:154-180](CONTRIBUTING.md#L154-L180)

## Code Conventions

Simplicity is the primary priority in the `huggingface_hub` codebase. Developers should avoid premature abstractions and redundant error handling.

### Implementation Idioms
* Use **Python 3.10+** features such as `match/case` for value dispatching.
* Prefer `str | None` over `Optional[str]`.
* Use f-strings instead of `.format()`.
* Use the walrus operator (`:=`) to improve readability.
* Avoid redundant `try/except` blocks if errors are handled higher in the stack.

Sources: [CLAUDE.md:139-158](CLAUDE.md#L139-L158), [AGENTS.md:139-158](AGENTS.md#L139-L158)

### Commit and PR Formatting
* **Commit Prefix**: Use square brackets for scope, e.g., `[CLI]`, `[Inference]`, `[API]`.
* **PR Description**: Include a summary with bullet points and copy-pasted terminal output from manual testing.
* **Large Files**: Do not add images or non-text files to the repository. Reference them by URL from a hosted dataset like `huggingface/documentation-images`.

Sources: [CONTRIBUTING.md:144-152](CONTRIBUTING.md#L144-L152), [CLAUDE.md:129-137](CLAUDE.md#L129-L137)

## Security and Vulnerability Reporting

Security vulnerabilities must be reported privately via GitHub's private reporting feature or emailed to `security@huggingface.co`. Public issues or pull requests for vulnerabilities are prohibited.

### Trust Boundaries
The library defines specific boundaries for what constitutes a vulnerability:
* **Untrusted Artifacts**: Loading models or datasets you did not create is a trust decision. Malicious artifacts executing code is a documented risk, not a library vulnerability.
* **Sandboxes**: The local code executor is not a security boundary. Only escapes from documented sandboxed backends (e.g., Docker, E2B) are in scope.
* **Safetensors**: Bypassing a `safetensors`-only loading restriction is considered a valid vulnerability.

Sources: [SECURITY.md:13-17](SECURITY.md#L13-L17), [SECURITY.md:69-95](SECURITY.md#L69-L95)

## Community Standards

The project adheres to the Contributor Covenant. Leaders enforce standards to maintain a harassment-free experience.

### Enforcement Ladder
1. **Correction**: Private warning and clarification for unprofessional behavior.
2. **Warning**: Warning with defined consequences and interaction restrictions.
3. **Temporary Ban**: Suspension from community interaction for a specified period.
4. **Permanent Ban**: Permanent removal for patterns of violation or serious harassment.

Sources: [CODE_OF_CONDUCT.md:1-5](CODE_OF_CONDUCT.md#L1-L5), [CODE_OF_CONDUCT.md:57-100](CODE_OF_CONDUCT.md#L57-L100)

## Summary

Contributing to `huggingface_hub` requires a disciplined approach to code quality, testing, and community interaction. By prioritizing simplicity in implementation and transparency in reporting, contributors help maintain a robust client library for the Hugging Face ecosystem. All changes must pass the `make quality` checks and include comprehensive tests before they are considered for merging by maintainers.
