---
title: "Repository Management"
wiki_page_id: "page-repo-management"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [src/huggingface_hub/hf_api.py](src/huggingface_hub/hf_api.py)
- [src/huggingface_hub/cli/repos.py](src/huggingface_hub/cli/repos.py)
- [src/huggingface_hub/constants.py](src/huggingface_hub/constants.py)
- [src/huggingface_hub/__init__.py](src/huggingface_hub/__init__.py)
- [src/huggingface_hub/hf_file_system.py](src/huggingface_hub/hf_file_system.py)
</details>

# Repository Management

Repository Management enables creators to organize, version, and control access to machine learning artifacts on the Hugging Face Hub. It encompasses the lifecycle of models, datasets, and Spaces, including creation, configuration, and structural organization through Git references.

The system provides two primary interfaces: the `HfApi` Python class for programmatic control and the `hf` CLI for terminal-based operations. Both interfaces interact with the Hub's REST API to manage repository metadata and state.

Sources: [src/huggingface_hub/hf_api.py](src/huggingface_hub/hf_api.py), [src/huggingface_hub/README.md](src/huggingface_hub/README.md)

## Core Repository Operations

The `HfApi` class serves as the central manager for repository lifecycles. It executes CRUD (Create, Read, Update, Delete) operations by dispatching HTTP requests to the Hub's backend.

### Creation and Deletion
You create repositories using `create_repo`. By default, the system creates a model repository unless you specify a different `repo_type`. Deletion is performed via `delete_repo`, which requires specific confirmation to prevent accidental loss of data.

```mermaid
flowchart TD
    Start[User Request] --> Auth{Authenticated?}
    Auth -- No --> Error[AuthenticationError]
    Auth -- Yes --> Action{Operation Type}
    Action -- Create --> C[create_repo]
    Action -- Delete --> D[delete_repo]
    Action -- Move --> M[move_repo]
    C --> Hub[Hub Backend]
    D --> Confirm{Confirmation?}
    Confirm -- Yes --> Hub
    Confirm -- No --> Cancel[Operation Cancelled]
    M --> Hub
    Hub --> Result[Success/Fail Response]
```

The flowchart above illustrates the standard validation and execution path for repository lifecycle operations.

Sources: [src/huggingface_hub/hf_api.py:1-500](src/huggingface_hub/hf_api.py#L1-L500), [src/huggingface_hub/cli/repos.py](src/huggingface_hub/cli/repos.py)

### Repository Identification
Repositories are identified by a unique `repo_id`, which typically follows the format `namespace/repo_name` (e.g., `google/bert-base-uncased`). If no namespace is provided, the system defaults to the authenticated user's namespace.

Sources: [src/huggingface_hub/hf_api.py:530-550](src/huggingface_hub/hf_api.py#L530-L550)

## Repository Types and Constants

The Hub categorizes repositories into three distinct types. Each type supports specific metadata and runtime environments (specifically for Spaces).

| Repository Type | Constant | Description |
| :--- | :--- | :--- |
| **Model** | `REPO_TYPE_MODEL` | Stores model weights, configuration, and documentation. |
| **Dataset** | `REPO_TYPE_DATASET` | Stores structured or unstructured data files. |
| **Space** | `REPO_TYPE_SPACE` | Hosts interactive machine learning applications (Gradio, Streamlit, etc.). |

Sources: [src/huggingface_hub/constants.py](src/huggingface_hub/constants.py), [src/huggingface_hub/hf_api.py:120-150](src/huggingface_hub/hf_api.py#L120-L150)

## Visibility and Access Control

Repository visibility determines who can view and download files. Management of these settings is handled via `update_repo_settings`.

### Visibility Levels
*  **Public**: Accessible to all users.
*  **Private**: Restricted to the owner and authorized collaborators or organizations.
*  **Gated**: Requires users to agree to terms or request access before downloading content.

### Gating Operations
For gated repositories, owners manage access requests through several specialized functions:
*  `list_pending_access_requests`: Retrieves requests awaiting approval.
*  `accept_access_request`: Grants access to a specific user.
*  `reject_access_request`: Denies access, optionally providing a reason.

Sources: [src/huggingface_hub/hf_api.py:9200-9400](src/huggingface_hub/hf_api.py#L9200-L9400)

## Git Reference Management

Repository Management includes the administration of Git branches and tags, allowing for versioning and release tracking without full local Git clones.

```mermaid
sequenceDiagram
    participant User as "User/Script"
    participant API as "HfApi Client"
    participant Hub as "Hub API"
    
    User->>API: create_branch(repo_id, "v2-stable")
    API->>Hub: POST /api/repos/{type}/{id}/branches
    Hub-->>API: 201 Created
    API-->>User: Success
    
    User->>API: create_tag(repo_id, "v1.0")
    API->>Hub: POST /api/repos/{type}/{id}/tags
    Hub-->>API: 201 Created
    API-->>User: Success
```

The sequence diagram shows how the client library facilitates remote reference creation.

### Key Reference Functions
*  `list_repo_refs`: Returns all branches and tags for a repository.
*  `create_branch` / `delete_branch`: Manages isolated development lines.
*  `create_tag` / `delete_tag`: Manages immutable snapshots (releases).

Sources: [src/huggingface_hub/hf_api.py:4500-4800](src/huggingface_hub/hf_api.py#L4500-L4800)

## Programmatic Management with HfApi

Developers manage repositories through the `HfApi` class. This class maintains session state and authentication tokens.

### Configuration Parameters
When initializing or calling management methods, the following parameters are frequently used:

| Parameter | Type | Default | Description |
| :--- | :--- | :--- | :--- |
| `repo_id` | `str` | Required | The unique name of the repository. |
| `repo_type` | `str` | `"model"` | One of `model`, `dataset`, or `space`. |
| `private` | `bool` | `False` | Sets visibility to private if True. |
| `token` | `str` | `None` | Authentication token (overrides environment). |
| `exist_ok` | `bool` | `False` | If True, do not raise error if repo exists. |

Sources: [src/huggingface_hub/hf_api.py:100-300](src/huggingface_hub/hf_api.py#L100-L300)

## File System Interface

The `HfFileSystem` class provides a POSIX-like interface for repository management. This allows users to treat Hub repositories as if they were local directories, using standard file operations to manage structure.

*  `ls`: Lists files and directories within a repo.
*  `makedirs`: Creates directory structures within the repository's virtual tree.
*  `rm`: Removes files or folders from the remote repository.

Sources: [src/huggingface_hub/hf_file_system.py](src/huggingface_hub/hf_file_system.py)

Repository Management in `huggingface_hub` provides the essential infrastructure for collaborative machine learning development. By combining high-level API abstractions with granular access and version control, it ensures that artifacts remain secure, discoverable, and properly versioned throughout their lifecycle.
