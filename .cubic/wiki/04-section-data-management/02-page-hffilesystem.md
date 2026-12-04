---
title: "HfFileSystem (fsspec integration)"
wiki_page_id: "page-hffilesystem"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [src/huggingface\_hub/hf\_file\_system.py](src/huggingface_hub/hf_file_system.py)
- [src/huggingface\_hub/\_\_init\_\_.py](src/huggingface_hub/__init__.py)
- [src/huggingface\_hub/hf\_api.py](src/huggingface_hub/hf_api.py)
- [tests/test\_hf\_file\_system.py](tests/test_hf_file_system.py)
- [CLAUDE.md](CLAUDE.md)
- [AGENTS.md](AGENTS.md)
</details>

# HfFileSystem (fsspec integration)

`HfFileSystem` provides a POSIX-like interface for interacting with Hugging Face Hub repositories and storage buckets. It integrates with the `fsspec` library to allow users to navigate the Hub as if it were a local filesystem. This integration enables standard Python file operations such as listing directories, reading files, and writing data directly to the Hub without managing low-level API calls manually.

The system supports operations across different repository types (models, datasets, spaces) and incorporates caching and streaming capabilities for efficient data access. Developers use `HfFileSystem` to integrate Hugging Face storage into tools that expect `fsspec`-compatible filesystems, such as Pandas or Dask.

Sources: [src/huggingface\_hub/hf\_file\_system.py](src/huggingface\_hub/hf\_file\_system.py), [CLAUDE.md:19](CLAUDE.md#L19), [AGENTS.md:19](AGENTS.md#L19)

## Architecture and Core Components

`HfFileSystem` inherits from `fsspec.spec.AbstractFileSystem`. It translates filesystem paths into Hugging Face Hub API requests. The implementation uses `HfApi` for core repository and bucket operations.

### Key Classes

| Class | Description |
| :--- | :--- |
| `HfFileSystem` | The primary entry point for the filesystem, handling path resolution and operation dispatching. |
| `HfFileSystemFile` | A file-like object for buffered reading and writing to the Hub. |
| `HfFileSystemStreamFile` | A specialized file object for unbuffered streaming of file contents. |
| `HfFileSystemResolvedPath` | An abstract base class for parsed Hub paths. |
| `HfFileSystemResolvedRepositoryPath` | Represents a path pointing to a specific file or folder in a Hub repository. |
| `HfFileSystemResolvedBucketPath` | Represents a path pointing to a storage bucket. |

Sources: [src/huggingface\_hub/hf\_file\_system.py](src/huggingface\_hub/hf\_file\_system.py), [tests/test\_hf\_file\_system.py:44-50](tests/test\_hf\_file\_system.py#L44-L50)

### Path Resolution Logic
The filesystem resolves paths using the `hf://` protocol or standard strings. Paths are parsed into repository IDs, revisions (branches/tags/PRs), and internal file paths.

```mermaid
flowchart TD
    Start[Input Path] --> ParseProtocol{Has hf:// ?}
    ParseProtocol -- Yes --> Strip[Strip Protocol]
    ParseProtocol -- No --> CheckType{Is Bucket Path?}
    Strip --> CheckType
    CheckType -- Yes --> Bucket[Resolve as HfFileSystemResolvedBucketPath]
    CheckType -- No --> Repo[Resolve as HfFileSystemResolvedRepositoryPath]
    Repo --> ExtractRev[Extract @revision if present]
    ExtractRev --> Final[Return Resolved Object]
```

The diagram shows the logical flow for converting a string path into a structured resolution object used by the filesystem.
Sources: [src/huggingface\_hub/hf\_file\_system.py](src/huggingface\_hub/hf\_file\_system.py), [tests/test\_hf\_file\_system.py:441-477](tests/test\_hf\_file\_system.py#L441-L477)

## Filesystem Operations

`HfFileSystem` implements standard filesystem methods adapted for the Hub's architecture.

### Directory Listing (`ls` and `find`)
The `ls` method retrieves information about files and folders at a specific path. For large repositories, `HfFileSystem` performs parallel directory listing using multiple workers to speed up the `find` operation.

*  **Caching:** It maintains a `dircache` to avoid redundant API calls.
*  **Parallelism:** The `max_workers` parameter (defaulting to 8) controls concurrency for tree traversal.
*  **Revisions:** Revisions can be specified using the `@` syntax (e.g., `user/repo@branch/path/to/file`).

Sources: [src/huggingface\_hub/hf\_file\_system.py](src/huggingface\_hub/hf\_file\_system.py), [tests/test\_hf\_file\_system.py:175-235](tests/test\_hf\_file\_system.py#L175-L235), [tests/test\_hf\_file\_system.py:643-653](tests/test\_hf\_file\_system.py#L643-L653)

### File Access and Streaming
Files can be opened in read (`r`), write (`w`), or binary (`b`) modes. 

1.  **Buffered Access:** `HfFileSystemFile` uses buffers for standard read/write operations.
2.  **Streaming:** Setting `block_size=0` in `open()` triggers `HfFileSystemStreamFile`, which streams data directly from the Hub response without local buffering.
3.  **Xet Support:** The system integrates with Xet for chunk-deduplicated transfers when `hf_xet` is installed.

Sources: [src/huggingface\_hub/hf\_file\_system.py](src/huggingface\_hub/hf\_file\_system.py), [tests/test\_hf\_file\_system.py:101-118](tests/test\_hf\_file\_system.py#L101-L118), [tests/test\_hf\_file\_system.py:382-390](tests/test\_hf\_file\_system.py#L382-L390)

### Data Flow for File Operations

```mermaid
sequenceDiagram
    participant User
    participant HfFS as HfFileSystem
    participant HfApi
    participant Hub as Hugging Face Hub

    User->>HfFS: open("repo@rev/file", "rb")
    HfFS->>HfFS: resolve_path()
    HfFS->>HfApi: get_hf_file_metadata()
    HfApi-->>HfFS: Metadata (size, LFS info)
    HfFS->>User: HfFileSystemFile Instance
    User->>HfFS: read(size)
    HfFS->>Hub: GET /resolve/rev/file (Range Request)
    Hub-->>HfFS: Data Chunks
    HfFS-->>User: Bytes
```

This sequence illustrates the interaction between the user, the filesystem wrapper, and the backend Hub services during a read operation.
Sources: [src/huggingface\_hub/hf\_file\_system.py](src/huggingface\_hub/hf\_file\_system.py), [tests/test\_hf\_file\_system.py:101-105](tests/test\_hf\_file\_system.py#L101-L105)

## Repository and Bucket Integration

The filesystem supports both traditional Git-based repositories and modern storage buckets.

### Repository Operations
Users interact with models, datasets, and spaces. The filesystem handles the prefixing requirements (e.g., adding `datasets/` to the repo ID if specified).

| Operation | HfFileSystem Method | HfApi Backend |
| :--- | :--- | :--- |
| Create Repo | `mkdir` | `create_repo` |
| Delete File | `rm_file` | `delete_file` |
| Copy File | `cp_file` | `copy_files` |
| Move Repo | `rename` | `move_repo` |

Sources: [src/huggingface\_hub/hf\_file\_system.py](src/huggingface\_hub/hf\_file\_system.py), [tests/test\_hf\_file\_system.py:284-315](tests/test\_hf\_file\_system.py#L284-L315), [src/huggingface\_hub/hf\_api.py:157-238](src/huggingface\_hub/hf\_api.py#L157-L238)

### Bucket Operations
Bucket paths are identified by the `buckets/` prefix (e.g., `hf://buckets/my-bucket/file.txt`). Operations on buckets often utilize batch processing, such as `batch_bucket_files` for synchronized uploads.

Sources: [src/huggingface\_hub/hf\_file\_system.py](src/huggingface\_hub/hf\_file\_system.py), [tests/test\_hf\_file\_system.py:479-487](tests/test\_hf\_file\_system.py#L479-L487), [tests/test\_hf\_file\_system.py:560-571](tests/test\_hf\_file\_system.py#L560-L571)

## Implementation Details

### Configuration and Environment
`HfFileSystem` uses environment-driven constants for defaults.

*  **Token Management:** It retrieves authentication tokens via `get_token()`.
*  **Endpoint:** Defaults to `https://huggingface.co` unless overridden by `HF_ENDPOINT` or the `endpoint` parameter.
*  **Offline Mode:** Respects the `HF_HUB_OFFLINE` environment variable.

Sources: [src/huggingface\_hub/hf\_file\_system.py](src/huggingface\_hub/hf\_file\_system.py), [src/huggingface\_hub/constants.py](src/huggingface\_hub/constants.py), [CLAUDE.md:59](CLAUDE.md#L59)

### Error Handling
The filesystem maps Hub-specific errors to standard Python exceptions:
*  `RepositoryNotFoundError` maps to `FileNotFoundError`.
*  `RevisionNotFoundError` maps to `FileNotFoundError`.
*  Unauthorized access attempts raise `HfHubHTTPError`.

Sources: [src/huggingface\_hub/hf\_file\_system.py](src/huggingface\_hub/hf\_file\_system.py), [tests/test\_hf\_file\_system.py:539-543](tests/test\_hf\_file\_system.py#L539-L543)

`HfFileSystem` serves as the high-level bridge between standard Python data tools and the Hugging Face Hub's specialized storage infrastructure. By implementing the `fsspec` protocol, it ensures compatibility with a wide range of libraries while handling the complexities of Hub authentication, revision control, and optimized data transfer.
