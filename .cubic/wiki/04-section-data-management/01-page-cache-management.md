---
title: "Local Cache Management"
wiki_page_id: "page-cache-management"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [src/huggingface\_hub/utils/\_cache\_manager.py](src/huggingface_hub/utils/_cache_manager.py)
- [src/huggingface\_hub/cli/cache.py](src/huggingface_hub/cli/cache.py)
- [tests/test\_utils\_cache.py](tests/test_utils_cache.py)
- [tests/test\_cache\_layout.py](tests/test_cache_layout.py)
- [tests/test\_cache\_no\_symlinks.py](tests/test_cache_no_symlinks.py)
- [src/huggingface\_hub/README.md](src/huggingface_hub/README.md)
</details>

# Local Cache Management

Local Cache Management refers to the system within the `huggingface_hub` library that handles the efficient storage, scanning, and deletion of repositories downloaded from the Hugging Face Hub. It uses a version-aware layout to prevent redundant downloads and manage disk space by sharing identical files across different revisions and repositories.

The system provides both a programmatic API through the `scan_cache_dir` function and a command-line interface (CLI) via the `hf cache` command group. This allows you to inspect the local cache, filter specific revisions or repositories based on size or age, and safely remove unneeded data without corrupting the cache structure.
Sources: [src/huggingface\_hub/utils/\_cache\_manager.py:461-480](src/huggingface\_hub/utils/\_cache\_manager.py#L461-L480), [src/huggingface\_hub/cli/cache.py:27-30](src/huggingface\_hub/cli/cache.py#L27-L30), [src/huggingface\_hub/README.md:5-10](src/huggingface\_hub/README.md#L5-L10)

## Cache Architecture and Layout

The cache organizes data into a specific directory structure designed for versioning and file sharing. Each repository type (model, dataset, space) has a top-level directory following the pattern `{repo_type}s--{org}--{repo_name}`. Inside these directories, the system separates metadata, actual file content (blobs), and specific versions (snapshots).

### Directory Structure
*  **blobs/**: Stores the actual data files named by their SHA-256 hashes. This allows multiple versions of a model to point to the same physical file if the content has not changed.
*  **refs/**: Contains files named after branches (e.g., `main`) or tags, where the content of each file is the commit hash it currently points to.
*  **snapshots/**: Contains subdirectories named after commit hashes. These subdirectories contain the directory tree of the repository, but the files inside are typically symlinks pointing back to the files in the `blobs/` directory.
Sources: [src/huggingface\_hub/utils/\_cache\_manager.py:840-865](src/huggingface\_hub/utils/\_cache\_manager.py#L840-L865), [tests/test\_cache\_layout.py:32-60](tests/test\_cache\_layout.py#L32-L60)

```mermaid
graph TD
    CacheRoot[Cache Directory] --> RepoDir[models--org--name]
    RepoDir --> Blobs[blobs/]
    RepoDir --> Refs[refs/]
    RepoDir --> Snapshots[snapshots/]
    Blobs --> FileA[SHA_Hash_A]
    Blobs --> FileB[SHA_Hash_B]
    Refs --> Main[main -> Commit_1]
    Snapshots --> Commit1[Commit_1/]
    Commit1 --> SymlinkA[config.json -> ../../blobs/SHA_Hash_A]
```

The diagram above shows the relationship between snapshots, references, and the actual data blobs.
Sources: [src/huggingface\_hub/utils/\_cache\_manager.py:84-110](src/huggingface\_hub/utils/\_cache\_manager.py#L84-L110), [tests/test\_cache\_layout.py:50-70](tests/test\_cache\_layout.py#L50-L70)

### Symlink Support
On systems where symlinks are supported (Linux, macOS), the cache maximizes disk efficiency by linking snapshot entries to blobs. If symlinks are unsupported or disabled (e.g., on Windows without admin privileges), the system falls back to duplicating files, which increases disk usage but maintains functionality.
Sources: [tests/test\_cache\_no\_symlinks.py:20-50](tests/test\_cache\_no\_symlinks.py#L20-L50), [tests/test\_utils\_cache.py:115-135](tests/test\_utils\_cache.py#L115-L135)

## Scanning the Cache

The `scan_cache_dir` function serves as the entry point for inspecting local storage. It recursively traverses the cache directory, validates the structure, and aggregates statistics about stored repositories.

### Key Data Structures
The scanner returns an `HFCacheInfo` object containing several nested data structures:

| Class | Description |
| :--- | :--- |
| `HFCacheInfo` | The root object containing all repos, total size, and warnings. |
| `CachedRepoInfo` | Information about a specific repository (ID, type, size, revisions). |
| `CachedRevisionInfo` | Information about a specific commit (hash, refs, size, snapshot path). |
| `CachedFileInfo` | Metadata for a single file (name, size, blob path, access times). |
| `CachedIncompleteFileInfo` | Details for partial downloads (`*.incomplete` files). |
Sources: [src/huggingface\_hub/utils/\_cache\_manager.py:38-190](src/huggingface\_hub/utils/\_cache\_manager.py#L38-L190), [src/huggingface\_hub/utils/\_cache\_manager.py:380-450](src/huggingface\_hub/utils/\_cache\_manager.py#L380-L450)

### Scanning Logic
1.  Identify valid repo directories by checking for the `--` delimiter and valid repo types.
2.  Parse the `refs/` directory to map commit hashes to branch/tag names.
3.  Traverse the `snapshots/` directory to identify cached revisions.
4.  Resolve symlinks to calculate the actual physical size on disk, ensuring shared blobs are only counted once in the total size.
Sources: [src/huggingface\_hub/utils/\_cache\_manager.py:640-750](src/huggingface\_hub/utils/\_cache\_manager.py#L640-L750)

## Cache Deletion and Pruning

The library provides safe strategies for removing data. Instead of immediate deletion, the system generates a `DeleteCacheStrategy` that calculates exactly which files, refs, and snapshots will be removed and how much space will be freed.

### Deletion Strategies
*  **Revision Deletion**: Removes a specific commit. If that commit was the only one using certain blobs, those blobs are also scheduled for deletion.
*  **Repository Deletion**: Removes the entire repository directory and all associated blobs.
*  **File Deletion**: Removes specific files from snapshots. Blobs are only deleted if no other snapshots reference them.
*  **Pruning**: Specifically targets "detached" revisions (those not pointed to by any branch or tag) and incomplete download remnants.
Sources: [src/huggingface\_hub/utils/\_cache\_manager.py:195-245](src/huggingface\_hub/utils/\_cache\_manager.py#L195-L245), [src/huggingface\_hub/cli/cache.py:630-660](src/huggingface\_hub/cli/cache.py#L630-L660)

```mermaid
sequenceDiagram
    participant U as User / CLI
    participant CM as CacheManager
    participant DS as DeleteCacheStrategy
    participant FS as File System
    U->>CM: delete_revisions(hashes)
    CM->>CM: Identify shared blobs
    CM->>CM: Identify unreferenced blobs
    CM-->>DS: Return Strategy (Dry Run)
    U->>DS: execute()
    DS->>FS: Unlink snapshot files
    DS->>FS: Remove snapshot dirs
    DS->>FS: Remove ref files
    DS->>FS: Remove blob files
    FS-->>U: Freed X.X GB
```

This sequence demonstrates the safety-first approach where a strategy is calculated before any destructive action occurs.
Sources: [src/huggingface\_hub/utils/\_cache\_manager.py:255-300](src/huggingface\_hub/utils/\_cache\_manager.py#L255-L300), [src/huggingface\_hub/cli/cache.py:590-620](src/huggingface\_hub/cli/cache.py#L590-L620)

## Command Line Interface (CLI)

The `hf cache` command provides a user-friendly way to manage the cache from the terminal.

### Available Commands
| Command | Action |
| :--- | :--- |
| `ls` | Lists cached repositories. Use `--revisions` for detailed commit info. |
| `rm` | Deletes repositories, revisions, or specific files. Supports dry runs. |
| `prune` | Cleans up detached revisions and incomplete downloads. |
| `verify` | Checks the integrity of cached files against remote checksums. |
Sources: [src/huggingface\_hub/cli/cache.py:461-465](src/huggingface\_hub/cli/cache.py#L461-L465), [src/huggingface\_hub/cli/cache.py:560-565](src/huggingface\_hub/cli/cache.py#L560-L565), [src/huggingface\_hub/cli/cache.py:630-635](src/huggingface\_hub/cli/cache.py#L630-L635), [src/huggingface\_hub/cli/cache.py:700-705](src/huggingface\_hub/cli/cache.py#L700-L705)

### Filtering and Sorting
The `ls` command supports complex filtering and sorting logic to help identify large or old repositories:
*  **Filters**: Key-operator-value pairs like `size>1GB`, `accessed>7d`, or `type=dataset`.
*  **Sorting**: Orders results by `size`, `accessed`, `modified`, or `name`.
Sources: [src/huggingface\_hub/cli/cache.py:46-60](src/huggingface\_hub/cli/cache.py#L46-L60), [src/huggingface\_hub/cli/cache.py:300-340](src/huggingface\_hub/cli/cache.py#L300-L340)

## Summary

Local Cache Management ensures that users can work with large machine learning models and datasets efficiently. By utilizing a hash-based blob store and symlinked snapshots, the system minimizes storage overhead. The provided tools for scanning, verifying, and pruning data allow for granular control over local disk usage, maintaining cache integrity even when revisions are removed or downloads are interrupted.
Sources: [src/huggingface\_hub/utils/\_cache\_manager.py:461-475](src/huggingface\_hub/utils/\_cache\_manager.py#L461-L475), [src/huggingface\_hub/README.md:5-15](src/huggingface\_hub/README.md#L5-L15)
