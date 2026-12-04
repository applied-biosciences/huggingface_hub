---
title: "Serialization (DDUF, Safetensors, Torch)"
wiki_page_id: "page-serialization"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [src/huggingface\_hub/serialization/\_\_init\_\_.py](src/huggingface_hub/serialization/__init__.py)
- [src/huggingface\_hub/serialization/\_dduf.py](src/huggingface_hub/serialization/_dduf.py)
- [src/huggingface\_hub/serialization/\_torch.py](src/huggingface_hub/serialization/_torch.py)
- [src/huggingface\_hub/utils/\_safetensors.py](src/huggingface_hub/utils/_safetensors.py)
- [src/huggingface\_hub/hf\_api.py](src/huggingface_hub/hf_api.py)
- [src/huggingface\_hub/\_\_init\_\_.py](src/huggingface_hub/__init__.py)
</details>

# Serialization (DDUF, Safetensors, Torch)

The serialization module provides tools to handle different formats for saving and loading machine learning model weights. It supports legacy formats like PyTorch `.bin` files and modern, secure formats such as Safetensors. Additionally, it implements the Distributable Data Unity Format (DDUF) for aggregating multiple files into a single archive.

This system handles weight sharding to manage large models, cross-loading between formats, and metadata extraction. Users typically interact with these features through high-level methods for model conversion and repository management.

## Serialization Formats

The project supports three primary serialization methods, each served by specific logic within the `serialization` package.

| Format | Purpose | Key Module |
| :--- | :--- | :--- |
| **Safetensors** | Secure, fast, and cross-framework tensor serialization. | `utils/_safetensors.py` |
| **PyTorch (Torch)** | Legacy pickle-based format for PyTorch models. | `serialization/_torch.py` |
| **DDUF** | Aggregation format for bundling multiple entries into one file. | `serialization/_dduf.py` |

Sources: [src/huggingface_hub/serialization/__init__.py](src/huggingface_hub/serialization/__init__.py), [src/huggingface_hub/utils/_safetensors.py](src/huggingface_hub/utils/_safetensors.py)

## Safetensors Serialization

Safetensors is the preferred format for weight serialization due to its security (no pickle execution) and speed. The library provides utilities to inspect Safetensors files both locally and remotely on the Hugging Face Hub.

### Metadata Extraction
The `HfApi` class and associated utilities allow you to retrieve tensor metadata without downloading the full weight files. This includes tensor names, shapes, and data types.

```mermaid
flowchart TD
    A[User Request] --> B{Local or Remote?}
    B -- Local --> C[parse_local_safetensors_file_metadata]
    B -- Remote --> D[get_safetensors_metadata]
    C --> E[Extract Header JSON]
    D --> F[HTTP Range Request]
    F --> E
    E --> G[Return Tensor Info]
```

The diagram shows the logic flow for extracting metadata from Safetensors files, highlighting the use of Range Requests for remote files to avoid full downloads.

Key functions:
- `get_safetensors_metadata`: Fetches metadata for a specific remote file.
- `get_sharded_safetensors_metadata`: Aggregates metadata across multiple shards by reading the `.index.json` file.
- `parse_safetensors_file_metadata`: Lower-level parser that processes the file header.

Sources: [src/huggingface_hub/hf_api.py:1830-1950](src/huggingface_hub/hf_api.py#L1830-L1950), [src/huggingface_hub/utils/_safetensors.py](src/huggingface_hub/utils/_safetensors.py)

## PyTorch (Torch) Serialization

Torch serialization supports traditional `.bin` or `.pt` files. While Safetensors is preferred, Torch support remains necessary for backward compatibility and specific PyTorch features.

### Sharding Logic
To handle models larger than available RAM or file system limits, the library implements state dict sharding. `split_torch_state_dict_into_shards` divides a model's state dictionary into multiple files based on a maximum shard size.

```mermaid
graph TD
    A[Original State Dict] --> B[Calculate Weight Sizes]
    B --> C[Group Weights into Shards]
    C --> D[Generate Shard Files]
    C --> E[Create Index JSON]
    D --> F[Save to Disk]
    E --> F
```

This flow illustrates the sharding process where a single state dictionary is split into smaller parts with a coordinating index file.

Key components:
- `save_torch_model`: Saves a PyTorch model, automatically handling sharding if required.
- `load_torch_model`: Loads a model from a folder, resolving shards via the index file.
- `StateDictSplit`: A dataclass representing the mapping between shards and their respective weights.

Sources: [src/huggingface_hub/serialization/_torch.py:15-120](src/huggingface_hub/serialization/_torch.py#L15-L120), [src/huggingface_hub/serialization/__init__.py](src/huggingface_hub/serialization/__init__.py)

## DDUF (Distributable Data Unity Format)

DDUF is used to bundle folders or specific entries into a single file structure. This is useful for distributing models as a single unit while maintaining internal file access.

### DDUF Structure
A DDUF file consists of multiple entries, each defined by the `DDUFEntry` dataclass.

| Field | Type | Description |
| :--- | :--- | :--- |
| `path` | `str` | The internal path of the entry. |
| `offset` | `int` | Byte offset where the data begins. |
| `size` | `int` | Size of the data in bytes. |

### Operations
The module provides functions to create and read these archives:
1. `export_folder_as_dduf`: Packages an entire local directory into a DDUF archive.
2. `export_entries_as_dduf`: Packages a specific list of byte buffers or files.
3. `read_dduf_file`: Parses the archive to provide a mapping of internal paths to data.

Sources: [src/huggingface_hub/serialization/_dduf.py:10-85](src/huggingface_hub/serialization/_dduf.py#L10-L85)

## Cross-Format Serialization Flow

The library facilitates the lifecycle of model weights from creation to Hub deployment.

```mermaid
sequenceDiagram
    participant Dev as Developer
    participant Lib as huggingface_hub
    participant Hub as HF Hub
    Dev->>Lib: save_torch_model(model, folder)
    Note right of Lib: Handles Sharding & Indexing
    Lib-->>Dev: Folder with .bin/safetensors
    Dev->>Lib: upload_folder(folder, repo_id)
    Lib->>Hub: Upload shards
    Hub-->>Lib: Success
    Lib->>Hub: get_safetensors_metadata(repo_id)
    Hub-->>Lib: Metadata (shapes/dtypes)
```

The sequence diagram demonstrates the end-to-end flow of saving a model locally (with sharding) and verifying it on the Hub using metadata extraction.

Sources: [src/huggingface_hub/hf_api.py](src/huggingface_hub/hf_api.py), [src/huggingface_hub/serialization/_torch.py](src/huggingface_hub/serialization/_torch.py)

## Summary

Serialization in `huggingface_hub` provides a robust layer for managing large-scale model weights. By prioritizing the Safetensors format, it ensures security and high performance for modern ML workflows. The inclusion of sharding utilities and DDUF support allows the library to handle massive models and complex file aggregations seamlessly across local and remote environments.

Sources: [src/huggingface_hub/serialization/__init__.py](src/huggingface_hub/serialization/__init__.py), [src/huggingface_hub/__init__.py](src/huggingface_hub/__init__.py)
