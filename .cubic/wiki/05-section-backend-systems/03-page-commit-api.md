---
title: "Commit API & Background Scheduler"
wiki_page_id: "page-commit-api"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [src/huggingface\_hub/\_commit\_api.py](src/huggingface_hub/_commit_api.py)
- [src/huggingface\_hub/\_commit\_scheduler.py](src/huggingface_hub/_commit_scheduler.py)
- [src/huggingface\_hub/hf\_api.py](src/huggingface_hub/hf_api.py)
- [tests/test\_hf\_api.py](tests/test_hf_api.py)
- [tests/test\_upload\_pipeline.py](tests/test_upload_pipeline.py)
- [src/huggingface\_hub/\_\_init\_\_.py](src/huggingface_hub/__init__.py)
</details>

# Commit API & Background Scheduler

The Commit API provides a low-level programmatic interface to modify repositories on the Hugging Face Hub through atomic operations. It supports adding, deleting, and copying files across model, dataset, and Space repositories. The Background Scheduler extends this functionality by managing periodic uploads of local data to the Hub in a non-blocking background thread, typically used for logging or model checkpointing.

Sources: [src/huggingface\_hub/\_commit\_api.py](src/huggingface\_hub/\_commit\_api.py), [src/huggingface\_hub/\_commit\_scheduler.py](src/huggingface\_hub/\_commit\_scheduler.py), [src/huggingface\_hub/hf\_api.py](src/huggingface\_hub/hf\_api.py)

## Commit Operations

The Commit API centers around the `CommitOperation` base class and its specialized subclasses. These classes define specific changes to be applied to a repository in a single commit.

### Supported Operation Types

| Operation | Description | Key Parameters |
| :--- | :--- | :--- |
| `CommitOperationAdd` | Uploads a new file or updates an existing file. | `path_in_repo`, `path_or_fileobj` |
| `CommitOperationDelete` | Removes a file or folder from the repository. | `path_in_repo`, `is_folder` |
| `CommitOperationCopy` | Copies a file from one path to another within the Hub. | `src_path_in_repo`, `path_in_repo` |

Sources: [src/huggingface\_hub/\_commit\_api.py:32-150](src/huggingface\_hub/\_commit\_api.py#L32-L150), [src/huggingface\_hub/hf\_api.py:170-200](src/huggingface\_hub/hf\_api.py#L170-L200)

### The Commit Workflow

When you use `HfApi.create_commit`, the library executes a multi-step process to ensure efficient transfers, especially for Large File Storage (LFS) objects.

```mermaid
flowchart TD
    Start[User calls create_commit] --> Validate[Validate Operations & Metadata]
    Validate --> Preflight[Fetch Upload Modes - Regular vs LFS]
    Preflight --> LFSCheck{Has LFS files?}
    LFSCheck -- Yes --> LFSPreupload[Pre-upload LFS files to S3]
    LFSPreupload --> GitCommit[POST to /create-commit endpoint]
    LFSCheck -- No --> GitCommit
    GitCommit --> Return[Return CommitInfo]
```

The process determines whether files are "regular" (small text/code) or "LFS" (large binaries). LFS files are uploaded directly to a storage backend (S3) before the git commit reference is updated on the Hub.

Sources: [src/huggingface\_hub/\_commit\_api.py:200-350](src/huggingface\_hub/\_commit\_api.py#L200-L350), [tests/test\_upload\_pipeline.py:150-180](tests/test\_upload\_pipeline.py#L150-L180)

## Background Commit Scheduler

The `CommitScheduler` class automates the process of pushing local changes to the Hub at regular intervals. It uses a local directory as a buffer where you save files, and a background thread periodically wakes up to sync that directory.

### Initialization and Parameters

You initialize a scheduler by specifying a local folder and a destination repository.

| Parameter | Type | Description |
| :--- | :--- | :--- |
| `repo_id` | `str` | Destination Hub repository ID. |
| `folder_path` | `str | Path` | Local directory to monitor for changes. |
| `every` | `int | float` | Interval between commits in minutes. |
| `path_in_repo` | `str` | Subfolder within the Hub repository to upload to. |

Sources: [src/huggingface\_hub/\_commit\_scheduler.py:45-90](src/huggingface\_hub/\_commit\_scheduler.py#L45-L90)

### Execution Logic

1. **Local Writes**: You write files (e.g., CSV logs, model weights) to the `folder_path`.
2. **Timer**: Every `every` minutes, the scheduler triggers an upload.
3. **Thread Management**: The scheduler runs a `threading.Thread` in daemon mode.
4. **Atomic Uploads**: It uses `HfApi.upload_folder` to sync only changed files.

```mermaid
sequenceDiagram
    participant App as Main Application
    participant Local as Local Folder
    participant Scheduler as CommitScheduler Thread
    participant Hub as Hugging Face Hub

    App->>Local: Write logs/checkpoints
    Note over Scheduler: Timer expires
    Scheduler->>Local: Scan for new/modified files
    Scheduler->>Hub: upload_folder(folder_path)
    Hub-->>Scheduler: Commit success
    Note over Scheduler: Sleep for 'every' minutes
```

Sources: [src/huggingface\_hub/\_commit\_scheduler.py:120-160](src/huggingface\_hub/\_commit\_scheduler.py#L120-L160), [tests/test\_hf\_api.py:1250-1280](tests/test\_hf\_api.py#L1250-L1280)

## Large File Storage (LFS) Handling

The Commit API handles LFS files using a pre-upload strategy. This avoids timing out during the final git commit operation.

### Pre-upload Process
1. **Hash Computation**: The client calculates the SHA256 hash of the file.
2. **Metadata Check**: The client queries the Hub to see if the object already exists in the CAS (Content Addressable Storage).
3. **Direct Upload**: If missing, the client uploads the file directly to the CAS URL provided by the Hub.

Sources: [src/huggingface\_hub/\_commit\_api.py:400-450](src/huggingface\_hub/\_commit\_api.py#L400-L450), [tests/test\_hf\_api.py:500-550](tests/test\_hf\_api.py#L500-L550)

## Programmatic Example: create_commit

The `create_commit` function accepts a list of operations, allowing for complex repository restructuring in one network call.

```python
from huggingface_hub import HfApi, CommitOperationAdd, CommitOperationDelete

api = HfApi()
operations = [
    CommitOperationAdd(path_in_repo="config.json", path_or_fileobj=b'{"version": "1.0"}'),
    CommitOperationDelete(path_in_repo="old_model.bin"),
    CommitOperationCopy(src_path_in_repo="template.md", path_in_repo="README.md")
]

api.create_commit(
    repo_id="username/my-model",
    operations=operations,
    commit_message="Update config and cleanup"
)
```

Sources: [src/huggingface\_hub/hf\_api.py:2500-2550](src/huggingface\_hub/hf\_api.py#L2500-L2550), [tests/test\_hf\_api.py:440-480](tests/test\_hf\_api.py#L440-L480)

## Summary

The Commit API and Background Scheduler provide the foundation for robust data management on the Hugging Face Hub. By using `CommitOperation` objects, you perform atomic changes that scale from simple file additions to complex repository migrations. The `CommitScheduler` simplifies the integration of Hub storage into long-running tasks, ensuring that data is persisted without interrupting the primary workload.

Sources: [src/huggingface\_hub/\_commit\_api.py](src/huggingface\_hub/\_commit\_api.py), [src/huggingface\_hub/\_commit\_scheduler.py](src/huggingface\_hub/\_commit\_scheduler.py)
