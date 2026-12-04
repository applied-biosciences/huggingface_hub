---
title: "Git LFS & Large File Handling"
wiki_page_id: "page-git-lfs"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [src/huggingface\_hub/lfs.py](src/huggingface_hub/lfs.py)
- [src/huggingface\_hub/utils/\_lfs.py](src/huggingface_hub/utils/_lfs.py)
- [src/huggingface\_hub/utils/\_xet.py](src/huggingface_hub/utils/_xet.py)
- [src/huggingface\_hub/cli/lfs.py](src/huggingface_hub/cli/lfs.py)
- [src/huggingface\_hub/\_commit\_api.py](src/huggingface_hub/_commit_api.py)
</details>

# Git LFS & Large File Handling

The Hugging Face Hub uses Git Large File Storage (LFS) and the Xet storage backend to manage large artifacts like model weights and datasets. This system enables the library to bypass Git's performance limitations with large binary files by storing text pointers in the repository while hosting the actual data in chunk-deduplicated storage.

The library provides tools to automate LFS configuration, perform multipart chunked uploads for files exceeding 5GB, and interface with the Hub's custom transfer protocols.

## Multipart Upload Architecture

For files larger than 5GB, the library implements a custom Git LFS transfer agent for "multipart" uploads. This agent coordinates with the Hugging Face Hub API to upload files in discrete chunks using presigned URLs.

### Custom Transfer Agent Flow
The transfer agent uses a line-delimited JSON protocol over standard input/output to communicate with Git LFS.

```mermaid
sequenceDiagram
    participant LFS as Git LFS
    participant TA as Transfer Agent (hf lfs-multipart-upload)
    participant Hub as Hugging Face Hub API
    participant S3 as Storage Backend (S3/Cloudfront)

    LFS->>TA: init upload
    TA-->>LFS: {} (ack)
    LFS->>TA: upload request (oid, path, action)
    Note over TA: Extracts presigned URLs & chunk size
    TA->>TA: Send "started" progress event
    loop For each chunk
        TA->>S3: PUT chunk data (presigned URL)
        S3-->>TA: 200 OK + ETag
        TA-->>LFS: progress event
    end
    TA->>Hub: POST completion_url (oid, parts list)
    Hub-->>TA: 200 OK
    TA-->>LFS: complete event
    LFS->>TA: terminate
```

Sources: [src/huggingface\_hub/cli/lfs.py:84-162](src/huggingface\_hub/cli/lfs.py#L84-L162)

### Configuration
You enable this efficient handling by configuring the local Git repository to use the Hugging Face custom transfer path.

| Command | Action |
| :--- | :--- |
| `hf lfs-enable-largefiles` | Sets `lfs.customtransfer.multipart.path` to `hf` and configures the `args`. |
| `lfs-multipart-upload` | The internal command invoked by Git LFS to perform chunked transfers. |

Sources: [src/huggingface\_hub/cli/lfs.py:44-67](src/huggingface\_hub/cli/lfs.py#L44-L67)

## LFS Pointer Management

The library includes utilities to generate and validate LFS pointer files. These pointers are small text files that Git tracks instead of the binary data.

### Pointer Structure
An LFS pointer contains the version, the object identifier (OID) using SHA-256, and the file size in bytes.

```python
version https://git-lfs.github.com/spec/v1
oid sha256:4562723...
size 1234567
```

### Key Functions
- `lfs_generate_pointer(sha256_hash, size)`: Generates the pointer string for a given hash and size.
- `get_lfs_pointer_from_path(path)`: Reads a file and returns an LFS pointer if the file is an LFS pointer.
- `is_lfs_pointer(data)`: Validates if a byte sequence matches the LFS pointer specification.

Sources: [src/huggingface\_hub/utils/\_lfs.py:32-45](src/huggingface\_hub/utils/\_lfs.py#L32-L45), [src/huggingface\_hub/utils/\_lfs.py:100-112](src/huggingface\_hub/utils/\_lfs.py#L100-L112)

## File Slicing and Transfer Utilities

Efficient large file handling requires reading specific segments of a file without loading the entire content into memory.

### SliceFileObj
The `SliceFileObj` class provides a file-like wrapper around a subset of a file. It allows the multipart uploader to treat a specific chunk of a large file as a standalone file object for HTTP requests.

```mermaid
flowchart TD
    A[Large Local File] --> B[SliceFileObj: Chunk 0]
    A --> C[SliceFileObj: Chunk 1]
    A --> D[SliceFileObj: Chunk N]
    B --> E[HTTP PUT Part 1]
    C --> F[HTTP PUT Part 2]
    D --> G[HTTP PUT Part N]
```

| Parameter | Type | Description |
| :--- | :--- | :--- |
| `fileobj` | BinaryIO | The underlying file to wrap. |
| `seek_from` | int | The start position of the slice. |
| `read_limit` | int | The maximum number of bytes to read from this slice. |

Sources: [src/huggingface\_hub/utils/\_lfs.py:157-220](src/huggingface\_hub/utils/\_lfs.py#L157-L220)

## Xet Storage Integration

Xet is the Hub's deduplicated storage backend. The library detects the presence of the `hf_xet` extension and utilizes it for optimized transfers when available.

### Behavior Detection
The library uses `is_xet_available()` to determine if the `hf-xet` binary or the `hf_xet` Python package is installed. If available, operations like `upload_folder` may prefer the Xet pipeline for better performance with large datasets.

### Xet Path Resolution
The `hf_xet_url_to_repo_info(url)` function parses Xet-specific URLs to extract the repository ID, revision, and internal path.

Sources: [src/huggingface\_hub/utils/\_xet.py:30-74](src/huggingface\_hub/utils/\_xet.py#L30-L74)

## Committing Large Files

When using the `HfApi.create_commit` or `HfApi.upload_file` methods, the library automatically determines if a file should be handled as LFS based on several factors:
1.  **Size**: Files exceeding a specific threshold.
2.  **.gitattributes**: If the repository has configured patterns (e.g., `*.bin`) to be tracked by LFS.
3.  **Manual override**: Explicitly setting the `upload_mode`.

### Pre-upload Process
Before committing, the library performs a "pre-upload" step. It asks the Hub API which files need to be uploaded and whether they should use LFS or regular mode.

```mermaid
flowchart TD
    Start[Commit Request] --> Preupload[POST /preupload/...]
    Preupload --> ModeCheck{LFS required?}
    ModeCheck -- Yes --> LFSBatch[LFS Batch API]
    LFSBatch --> UploadParts[Upload to S3/Cloudfront]
    UploadParts --> FinalCommit[POST /commit/...]
    ModeCheck -- No --> RegularUpload[Commit with data in JSON/NDJSON]
    RegularUpload --> FinalCommit
```

Sources: [src/huggingface\_hub/\_commit\_api.py:350-420](src/huggingface\_hub/\_commit\_api.py#L350-L420)

## Summary

Large file handling in `huggingface_hub` is a multi-layered system. It combines standard Git LFS pointer management with custom multipart transfer agents to support files of virtually unlimited size. By utilizing file slicing via `SliceFileObj` and integrating with deduplicated backends like Xet, the library ensures that model weights and datasets are transferred reliably and efficiently.
