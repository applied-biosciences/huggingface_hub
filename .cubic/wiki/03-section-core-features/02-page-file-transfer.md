---
title: "File Upload & Download Pipeline"
wiki_page_id: "page-file-transfer"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [src/huggingface\_hub/\_upload\_pipeline.py](src/huggingface_hub/_upload_pipeline.py)
- [src/huggingface\_hub/file\_download.py](src/huggingface_hub/file_download.py)
- [src/huggingface\_hub/\_snapshot\_download.py](src/huggingface_hub/_snapshot_download.py)
- [src/huggingface\_hub/\_buckets.py](src/huggingface_hub/_buckets.py)
- [src/huggingface\_hub/\_\_init\_\_.py](src/huggingface_hub/__init__.py)
- [tests/test\_upload\_pipeline.py](tests/test_upload_pipeline.py)
- [README.md](README.md)
</details>

# File Upload & Download Pipeline

The File Upload & Download Pipeline manages high-performance data transfers between local environments and the Hugging Face Hub. It handles individual file transfers, entire repository snapshots, and bucket-based synchronization using optimized protocols like Xet for chunk-deduplicated storage.

The system prioritizes resumable transfers and adaptive batching to maintain reliability across unstable network conditions. It exposes both high-level Python APIs and a command-line interface for human and agent interaction.

## Streamed Upload Pipeline

The streamed upload system enables multi-commit transfers of large folders by leveraging the Xet protocol. It utilizes a dual-thread architecture to parallelize file scanning, chunking, and committing.

### Architecture and Threading Model
The pipeline splits responsibilities between a **coordinator** thread and a **committer** thread to minimize idle time.

*  **Coordinator Thread**: Walks the local file list and queries the Hub in batches of 256 files to determine their upload mode (regular git blob, xet file, or ignored). It registers xet files into a session for background chunking and deduplication.
*  **Committer Thread**: Joins the background uploads, filters out unchanged files to prevent empty commits, and creates git commits for accumulated batches.

Sources: [src/huggingface\_hub/\_upload\_pipeline.py:24-40](src/huggingface\_hub/\_upload\_pipeline.py#L24-L40), [src/huggingface\_hub/\_upload\_pipeline.py:442-475](src/huggingface\_hub/\_upload\_pipeline.py#L442-L475)

### Upload Workflow
The following diagram illustrates the interaction between the two threads and the remote Hub.

```mermaid
graph TD
    subgraph Coordinator_Thread
        A[Walk Local Files] --> B[Preupload Batch 256]
        B --> C{Identify Mode}
        C -->|Regular| D[Add to Batch Queue]
        C -->|Xet| E[Background Xet Upload]
        E --> D
    end
    
    subgraph Committer_Thread
        F[Wait for Queue] --> G[Wait for Xet Finish]
        G --> H[Drop Unchanged Files]
        H --> I[Create Git Commit]
        I --> J[Update Progress]
    end
    
    D -.->|Enqueue| F
    B <-->|API| K((Hugging Face Hub))
    I <-->|Commit| K
```

This diagram shows how the coordinator prepares file batches while the committer thread handles the finalization of Git commits.
Sources: [src/huggingface\_hub/\_upload\_pipeline.py:24-40](src/huggingface\_hub/\_upload\_pipeline.py#L24-L40), [src/huggingface\_hub/\_upload\_pipeline.py:442-530](src/huggingface\_hub/\_upload\_pipeline.py#L442-L530)

### Adaptive Batching
The pipeline uses a `_CommitPacer` to dynamically scale the number of files per commit based on performance. It targets a commit duration of approximately 40 seconds.

| Metric | Value / Logic |
| :--- | :--- |
| **Initial Batch Size** | 256 files |
| **Scale Range** | 20 to 1000 files |
| **Success Logic** | Increase size if commit is faster than 40s |
| **Failure Logic** | Decrease size to stay below server timeouts |

Sources: [src/huggingface\_hub/\_upload\_pipeline.py:53-57](src/huggingface\_hub/\_upload\_pipeline.py#L53-L57), [src/huggingface\_hub/\_upload\_pipeline.py:339-354](src/huggingface\_hub/\_upload\_pipeline.py#L339-L354)

## Download Pipeline

The download system provides granular control over file retrieval, ranging from individual files to full repository clones.

### hf\_hub\_download
This function retrieves a specific file and stores it in a version-aware local cache. If the repository changes, the system automatically downloads the new version.
Sources: [src/huggingface\_hub/file\_download.py](src/huggingface\_hub/file\_download.py), [src/huggingface\_hub/README.md:144-150](src/huggingface\_hub/README.md#L144-L150)

### snapshot\_download
You use `snapshot_download` to retrieve an entire repository revision. It internally resolves the repository tree and uses parallel downloads to optimize throughput.
Sources: [src/huggingface\_hub/\_snapshot\_download.py](src/huggingface\_hub/\_snapshot\_download.py), [src/huggingface\_hub/README.md:167-172](src/huggingface\_hub/README.md#L167-L172)

### Cache Resolution Logic
Downloads follow a specific validation path to ensure data integrity and minimize redundant transfers.

```mermaid
flowchart TD
    Start[User Request] --> CheckLocal{Check Cache}
    CheckLocal -->|Exists| VerifyETag[Verify ETag with Hub]
    CheckLocal -->|Missing| ResolveURL[Resolve Hub URL]
    VerifyETag -->|Match| ReturnLocal[Return Local Path]
    VerifyETag -->|Mismatch| ResolveURL
    ResolveURL --> Fetch[HTTP Download/Xet Stream]
    Fetch --> UpdateCache[Atomic Update Cache]
    UpdateCache --> ReturnLocal
```

The diagram outlines the decision process for checking local cache vs. initiating a new network request.
Sources: [src/huggingface\_hub/file\_download.py](src/huggingface\_hub/file\_download.py), [src/huggingface\_hub/\_snapshot\_download.py](src/huggingface\_hub/\_snapshot\_download.py)

## Bucket Synchronization

The `hf sync` and `hf buckets sync` commands facilitate state-based transfers between local directories and the `hf://buckets/` storage backend.

### Sync Plan Computation
Before transferring data, the system computes a `SyncPlan`. It identifies four possible actions for every path: `upload`, `download`, `delete`, or `skip`.

| Option | Effect |
| :--- | :--- |
| `--delete` | Removes destination files not found in the source. |
| `--ignore-times` | Compares files only by size. |
| `--ignore-sizes` | Compares files only by modification times. |
| `--plan` | Saves the operations to a JSONL file without executing them. |
| `--apply` | Executes a previously saved JSONL sync plan. |

Sources: [src/huggingface\_hub/\_buckets.py:321-340](src/huggingface\_hub/\_buckets.py#L321-L340), [src/huggingface\_hub/\_buckets.py:917-945](src/huggingface\_hub/\_buckets.py#L917-L945)

### Filtering Mechanism
You can control which files are included in the pipeline using the `FilterMatcher`. It supports `fnmatch` style patterns and evaluates rules in the following order:
1.  Filter rules from a provided file (lines starting with `+` or `-`).
2.  Explicit `--exclude` patterns.
3.  Explicit `--include` patterns.

Sources: [src/huggingface\_hub/\_buckets.py:355-385](src/huggingface\_hub/\_buckets.py#L355-L385)

## Progress Monitoring

The pipeline utilizes a `_LiveDisplay` class to provide real-time feedback on stderr. It tracks four distinct phases of the transfer process.

### Display Phases
1.  **Preparing**: Scanning local files and checking Hub metadata.
2.  **Uploading**: Physical transfer of data chunks (includes speed and total bytes).
3.  **Validating**: Xet-specific shard finalization and verification.
4.  **Committing**: Finalizing the Git commit entries on the Hub.

Sources: [src/huggingface\_hub/\_upload\_pipeline.py:86-110](src/huggingface\_hub/\_upload\_pipeline.py#L86-L110), [tests/test\_upload\_pipeline.py:164-180](tests/test\_upload\_pipeline.py#L164-L180)

### Procedures for Pipelined Uploads
To perform a high-performance folder upload:
1.  Initialize an `HfApi` instance with a valid token.
2.  Prepare a list of `CommitOperationAdd` objects representing your files.
3.  Call `pipelined_upload` or `upload_folder` with your repository ID.
4.  The system automatically manages thread pools and retry logic for LFS or Xet transfers.

Sources: [src/huggingface\_hub/\_upload\_pipeline.py:533-554](src/huggingface\_hub/\_upload\_pipeline.py#L533-L554), [src/huggingface\_hub/\_\_init\_\_.py](src/huggingface\_hub/\_\_init\_\_.py)

## Summary

The File Upload & Download Pipeline provides a robust infrastructure for handling machine learning artifacts. By separating scanning from committing and utilizing the Xet protocol, it achieves high throughput for massive datasets and models. The integration of adaptive batching and state-based bucket syncing ensures that transfers are efficient, resumable, and easy to monitor.
