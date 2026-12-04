---
title: "HfApi Client Reference"
wiki_page_id: "page-hfapi-client"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [src/huggingface\_hub/hf\_api.py](src/huggingface_hub/hf_api.py)
- [src/huggingface\_hub/utils/\_http.py](src/huggingface_hub/utils/_http.py)
- [src/huggingface\_hub/errors.py](src/huggingface_hub/errors.py)
- [src/huggingface\_hub/\_\_init\_\_.py](src/huggingface_hub/__init__.py)
- [tests/test\_hf\_api.py](tests/test_hf_api.py)
- [src/huggingface\_hub/\_buckets.py](src/huggingface_hub/_buckets.py)

</details>

# HfApi Client Reference

`HfApi` is the primary interface for programmatically interacting with the Hugging Face Hub. It manages repository operations including creation, deletion, file transfers, and metadata retrieval for models, datasets, and Spaces.

The client encapsulates authentication logic and handles communication with Hub API endpoints. It provides methods for user management, community interactions such as discussions and pull requests, and advanced features like storage bucket synchronization and background task execution.

Sources: [src/huggingface\_hub/hf\_api.py](src/huggingface\_hub/hf\_api.py), [src/huggingface\_hub/\_\_init\_\_.py](src/huggingface\_hub/\_\_init\_\_.py)

## Architecture and Core Components

The `HfApi` class serves as a monolithic client providing high-level wrappers over REST API endpoints. It maintains state regarding the Hub endpoint, user authentication tokens, and custom headers used for telemetry.

### Authentication and Session Management
The client retrieves tokens from environment variables or local cache files if not explicitly provided. It uses a persistent HTTP session to manage connections efficiently, implementing automatic retries and backoff logic for transient network failures.

```mermaid
flowchart TD
    A[User Code] --> B[HfApi Instance]
    B --> C{Token Provided?}
    C -- Yes --> D[Use Provided Token]
    C -- No --> E[Load from Environment/Cache]
    D --> F[Build Headers]
    E --> F
    F --> G[Persistent HTTP Session]
    G --> H[Hub API Endpoints]
```

The diagram shows how `HfApi` resolves authentication before dispatching requests through a shared session.
Sources: [src/huggingface\_hub/hf\_api.py:165-240](src/huggingface\_hub/hf\_api.py#L165-L240), [src/huggingface\_hub/utils/\_http.py](src/huggingface\_hub/utils/\_http.py)

### Key Core Methods

| Method | Description |
| :--- | :--- |
| `whoami` | Returns information about the authenticated user or organization. |
| `create_repo` | Creates a new repository on the Hub (Model, Dataset, or Space). |
| `delete_repo` | Permanently removes a repository from the Hub. |
| `list_models` | Searches and filters for models based on tags, authors, or metadata. |
| `repo_info` | Retrieves detailed metadata and file lists for a specific repository. |

Sources: [src/huggingface\_hub/hf\_api.py](src/huggingface\_hub/hf\_api.py), [src/huggingface\_hub/\_\_init\_\_.py](src/huggingface\_hub/\_\_init\_\_.py)

## File and Commit Operations

`HfApi` provides specialized methods for managing repository content. It supports individual file transfers as well as complex multi-operation commits.

### Repository Content Flow
Commits are constructed using operation objects: `CommitOperationAdd`, `CommitOperationDelete`, and `CommitOperationCopy`. The client handles the pre-upload phase for Large File Storage (LFS) and executes the final atomic commit on the server.

```mermaid
sequenceDiagram
    participant User as Client Code
    participant Api as HfApi
    participant LFS as LFS Storage
    participant Hub as Hub API
    User->>Api: create_commit(operations)
    Api->>Api: Validate metadata (README.md)
    Api->>Hub: Pre-upload (Check LFS needs)
    Hub-->>Api: LFS Upload URLs
    Api->>LFS: Upload Large Files
    Api->>Hub: POST /api/.../commit
    Hub-->>Api: CommitInfo (OID, URL)
    Api-->>User: Success
```

The sequence diagram illustrates the multi-step process for committing files, especially those requiring LFS.
Sources: [src/huggingface\_hub/hf\_api.py:3485-3645](src/huggingface\_hub/hf\_api.py#L3485-L3645), [tests/test\_hf\_api.py:300-350](tests/test\_hf\_api.py#L300-L350)

### Upload and Download Logic
- `upload_file`: Uploads a single file to a specific path in a repository.
- `upload_folder`: Recursively uploads a local directory, handling deletions and patterns.
- `hf_hub_download`: Downloads a single file and manages local caching for version awareness.
- `snapshot_download`: Downloads an entire repository snapshot.

Sources: [src/huggingface\_hub/hf\_api.py](src/huggingface\_hub/hf\_api.py), [src/huggingface\_hub/\_\_init\_\_.py](src/huggingface\_hub/\_\_init\_\_.py)

## Storage Buckets and Synchronization

The library includes a dedicated module for interacting with storage buckets, which are optimized for large-scale data storage and synchronization.

### Bucket Synchronization
The `sync_bucket` method coordinates file transfers between local directories and remote buckets. It computes a `SyncPlan` based on file size, modification times, and include/exclude rules.

| Parameter | Type | Default | Description |
| :--- | :--- | :--- | :--- |
| `delete` | `bool` | `False` | Deletes destination files not present in the source. |
| `ignore_times` | `bool` | `False` | Skips files only based on size. |
| `existing` | `bool` | `False` | Skips creating new files; only updates existing ones. |
| `include` | `list[str]` | `None` | Glob patterns for files to include. |

Sources: [src/huggingface\_hub/\_buckets.py:700-850](src/huggingface\_hub/\_buckets.py#L700-L850)

```mermaid
graph TD
    Start[Sync Bucket] --> Compare[Compare Local vs Remote]
    Compare --> Filter[Apply Pattern Filters]
    Filter --> Plan[Generate SyncPlan]
    Plan --> Exec{Execute?}
    Exec -- Yes --> Batch[Batch Files Operations]
    Exec -- No/Dry-run --> Return[Return Plan Summary]
    Batch --> End[Sync Completed]
```

This flowchart describes the logic used by the bucket synchronization engine to determine which files require transfer.
Sources: [src/huggingface\_hub/\_buckets.py:530-680](src/huggingface\_hub/\_buckets.py#L530-L680)

## Community and Discussions

`HfApi` provides tools to manage the social layer of the Hub, including opening discussions, managing pull requests, and reacting to repository events.

### Discussion Management
- `create_discussion`: Opens a new thread in the community tab.
- `create_pull_request`: Creates a pull request for proposed changes.
- `get_repo_discussions`: Lists active or closed threads for a repository.
- `comment_discussion`: Adds a comment to an existing thread.
- `merge_pull_request`: Executes the merge of a pull request into the target branch.

Sources: [src/huggingface\_hub/hf\_api.py](src/huggingface\_hub/hf\_api.py), [tests/test\_hf\_api.py:1000-1050](tests/test\_hf\_api.py#L1000-L1050)

## Background Tasks

The client supports non-blocking operations via the `run_as_future` method. This allows users to queue multiple Hub operations (like sequential uploads) without blocking the main execution thread.

### Future Execution
When `run_as_future=True` is passed to supported methods, the client returns a `concurrent.futures.Future` object. This is useful for long-running transfers or maintaining a high throughput of repository updates.

Sources: [src/huggingface\_hub/hf\_api.py:10200-10250](src/huggingface\_hub/hf\_api.py#L10200-L10250), [tests/test\_hf\_api.py:1250-1280](tests/test\_hf\_api.py#L1250-L1280)

## Summary

The `HfApi` client is a comprehensive toolkit for managing Hugging Face Hub resources. It bridges the gap between local development and remote repository management through robust file transfer logic, deep metadata integration, and community engagement features. By providing both synchronous and background execution modes, it accommodates a wide range of integration patterns for both human users and automated pipelines.
