---
title: "Installation & Quick Start"
wiki_page_id: "page-installation"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [README.md](README.md)
- [utils/installers/install.sh](utils/installers/install.sh)
- [utils/installers/install.ps1](utils/installers/install.ps1)
- [CONTRIBUTING.md](CONTRIBUTING.md)
- [setup.py](setup.py)
- [CLAUDE.md](CLAUDE.md)
</details>

# Installation & Quick Start

`huggingface_hub` provides a Python client library and a command-line interface (CLI) to interact with the Hugging Face Hub platform. These tools allow users and AI agents to manage repositories, download models or datasets, and perform inference or training jobs. Sources: [README.md:82-93](README.md#L82-L93), [CLAUDE.md:5-7](CLAUDE.md#L5-L7)

The installation process supports standalone scripts for macOS/Linux and Windows, standard Python package managers like `pip` and `uv`, and development environments for contributors. Sources: [README.md:63-80](README.md#L63-L80), [CONTRIBUTING.md:104-113](CONTRIBUTING.md#L104-L113)

## Standalone CLI Installation

The project provides dedicated installer scripts that create an isolated virtual environment and expose the `hf` command globally. These scripts automate Python version checks, environment creation, and PATH updates. Sources: [utils/installers/install.sh](utils/installers/install.sh), [utils/installers/install.ps1](utils/installers/install.ps1)

### macOS and Linux
You install the CLI using a `curl` command that pipes a shell script to `bash`. The script requires `bash` and Python 3.10+. Sources: [README.md:66](README.md#L66), [utils/installers/install.sh:11-25](utils/installers/install.sh#L11-L25)

```bash
curl -LsSf https://hf.co/cli/install.sh | bash
```

### Windows
Windows users use a PowerShell command to download and execute the installer script. This script identifies compatible Python installations (python, python3, or py) and sets up the environment in `$env:USERPROFILE\.hf-cli`. Sources: [README.md:70](README.md#L70), [utils/installers/install.ps1:106-126](utils/installers/install.ps1#L106-L126)

```powershell
powershell -ExecutionPolicy ByPass -c "irm https://hf.co/cli/install.ps1 | iex"
```

### Installer Logic Flow
The following diagram illustrates the internal logic of the standalone installers:

```mermaid
flowchart TD
    Start[Execute Installer Script] --> CheckPython{Check Python 3.10+}
    CheckPython -- Not Found --> Error[Exit with Error]
    CheckPython -- Found --> CreateDirs[Create CLI & Bin Directories]
    CreateDirs --> CreateVenv[Initialize Virtual Environment]
    CreateVenv --> InstallPkg[Pip Install huggingface_hub]
    InstallPkg --> ExposeCLI[Link/Copy hf Executable to Bin]
    ExposeCLI --> UpdatePath[Update Shell PATH Variable]
    UpdatePath --> InstallSkill[Optional: Install AI Agent Skill]
    InstallSkill --> Finish[Installation Complete]
```

The installer ensures all dependencies remain isolated from the global Python environment while making the `hf` binary accessible. Sources: [utils/installers/install.sh:347-380](utils/installers/install.sh#L347-L380), [utils/installers/install.ps1:416-444](utils/installers/install.ps1#L416-L444)

## Python Package Installation

You can install the library as a standard Python dependency. The package requires Python 3.10 or later. Sources: [setup.py:126-128](setup.py#L126-L128)

### Basic Installation
Use `pip` or `uv` to install the core library. `uv` is recommended for faster performance. Sources: [README.md:103-111](README.md#L103-L111)

```bash
# Using pip
pip install huggingface_hub

# Using uv
uv pip install huggingface_hub
```

### Optional Dependencies (Extras)
The library uses "extras" to provide functionality for specific use cases without bloating the default installation. Sources: [setup.py:44-93](setup.py#L44-L93)

| Extra Name | Description | Key Dependencies |
| :--- | :--- | :--- |
| `inference` | Full inference experience | `pytest-vcr`, `pytest-asyncio` |
| `mcp` | Model Context Protocol integration | `mcp>=1.9.4` |
| `torch` | PyTorch and safetensors support | `torch`, `safetensors[torch]` |
| `hf_xet` | High-performance storage backend | `hf-xet>=1.6.0` |
| `dev` | Full development and testing suite | All quality, testing, and typing tools |

Example command for specific extras:

```bash
pip install "huggingface_hub[inference,mcp]"
```

Sources: [README.md:115-117](README.md#L115-L117), [setup.py:44-93](setup.py#L44-L93)

## Quick Start Guide

Once installed, you interact with the Hub using either the `hf` CLI or the Python API. Authentication is handled via tokens. Sources: [README.md:95-97](README.md#L95-L97)

### CLI Operations
The CLI provides high-level commands for common tasks. Sources: [README.md:74-93](README.md#L74-L93)

| Task | Command |
| :--- | :--- |
| Login | `hf auth login` |
| Download | `hf download Qwen/Qwen3-0.6B` |
| Upload | `hf upload username/repo ./file.safetensors` |
| Sync Buckets | `hf buckets sync ./local hf://buckets/user/bucket` |
| Run Jobs | `hf jobs run python:3.12 python -c "print('hi')"` |

### Python API Usage
The Python library provides functions for programmatic access to the Hub. Sources: [README.md:123-149](README.md#L123-L149)

```python
from huggingface_hub import hf_hub_download, snapshot_download, create_repo, upload_file

# Download a single file
hf_hub_download(repo_id="zai-org/GLM-5.2", filename="config.json")

# Download an entire repository
snapshot_download("sentence-transformers/all-MiniLM-L6-v2")

# Create a new repository
create_repo(repo_id="my-new-model")

# Upload a file
upload_file(
    path_or_fileobj="./README.md",
    path_in_repo="README.md",
    repo_id="username/test-model",
)
```

## Development Environment Setup

For contributors, the project requires a specific setup to maintain code quality and run the test suite. Sources: [CONTRIBUTING.md:104-113](CONTRIBUTING.md#L104-L113), [CLAUDE.md:10-12](CLAUDE.md#L10-L12)

1.  **Fork and Clone:** Fork the repository and clone it locally.
2.  **Environment:** Create a virtual environment and install development extras.

```bash
    uv venv .venv
    source .venv/bin/activate
    uv pip install -e ".[dev]"
    ```

3.  **Code Quality:** Always run quality checks before committing.
  *  `make style`: Auto-formats code and regenerates files.
  *  `make quality`: Checks linting and type errors.
4.  **Testing:** Run tests using `pytest`.

```bash
    pytest tests/test_repository.py
    ```

Sources: [CONTRIBUTING.md:115-132](CONTRIBUTING.md#L115-L132), [CLAUDE.md:14-22](CLAUDE.md#L14-L22)

The installation and quick start procedures facilitate both standard usage of the Hugging Face Hub and active development of the client library itself. Standing installers provide the easiest entry point for general users, while the comprehensive Python API and development tools support complex integrations and community contributions. Sources: [README.md:82-93](README.md#L82-L93), [CONTRIBUTING.md:15-20](CONTRIBUTING.md#L15-L20)
