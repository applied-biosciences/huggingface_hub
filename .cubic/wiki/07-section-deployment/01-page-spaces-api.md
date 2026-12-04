---
title: "Spaces API & Hardware Management"
wiki_page_id: "page-spaces-api"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [src/huggingface\_hub/\_space\_api.py](src/huggingface_hub/_space_api.py)
- [src/huggingface\_hub/cli/spaces.py](src/huggingface_hub/cli/spaces.py)
- [src/huggingface\_hub/hf\_api.py](src/huggingface_hub/hf_api.py)
- [utils/check\_hardware\_flavors.py](utils/check_hardware_flavors.py)
- [tests/test\_hf\_api.py](tests/test_hf_api.py)
</details>

# Spaces API & Hardware Management

The Spaces API manages the lifecycle, configuration, and infrastructure of Hugging Face Spaces. It provides programmatic and command-line interfaces to control application runtimes, provision compute hardware, and manage persistent storage and environment variables.

The system interfaces with the Hugging Face Hub backend to request specific hardware "flavors," monitor deployment stages, and configure operational settings like "sleep time" for resource optimization. It supports advanced features such as Dev Mode for interactive debugging and ZeroGPU for shared compute access.

## Space Runtime & Lifecycle

The runtime management system tracks the operational state of a Space and controls its execution. A Space transitions through several stages during its deployment lifecycle, which the API monitors via the `SpaceRuntime` data structure.

### Runtime Stages
The `SpaceStage` enumeration defines the possible states of a Space runtime.

| Stage | Description |
| :--- | :--- |
| `BUILDING` | The container image is being created from the repository source. |
| `RUNNING` | The application is active and accessible via its domain. |
| `PAUSED` | The application is stopped by the user to save resources. |
| `STOPPED` | The application is inactive due to idle timeout. |
| `BUILD_ERROR` | The container creation failed. |
| `RUNTIME_ERROR` | The application crashed after starting. |

Sources: [src/huggingface\_hub/\_space\_api.py:31-48](src/huggingface\_hub/\_space\_api.py#L31-L48), [src/huggingface\_hub/cli/spaces.py:273-288](src/huggingface\_hub/cli/spaces.py#L273-L288)

### Lifecycle Control Flow
You can trigger state transitions using the `pause_space`, `restart_space`, and `wait_for_space` methods. The `factory_reboot` option in `restart_space` clears the build cache to resolve persistent build errors.

```mermaid
flowchart TD
    A[New Commit] --> B[BUILDING]
    B --> C{Success?}
    C -- No --> D[BUILD_ERROR]
    C -- Yes --> E[APP_STARTING]
    E --> F[RUNNING]
    F -- Idle Timeout --> G[STOPPED]
    F -- User Action --> H[PAUSED]
    G --> E
    H --> E
    D -- Factory Reboot --> B
```

The diagram above shows the typical state transitions of a Space managed by the Hub API.
Sources: [src/huggingface\_hub/cli/spaces.py:442-475](src/huggingface\_hub/cli/spaces.py#L442-L475), [tests/test\_hf\_api.py:1260-1284](tests/test\_hf\_api.py#L1260-L1284)

## Hardware Management

Hardware management allows users to request specific compute resources for their applications. The API uses a "flavor" system to identify hardware configurations, ranging from basic CPU instances to multi-GPU clusters.

### Hardware Flavors
The `SpaceHardware` class provides constants for valid hardware identifiers.

| Flavor ID | Description |
| :--- | :--- |
| `CPU_BASIC` | Default free tier CPU instance. |
| `CPU_UPGRADE` | High-performance CPU instance. |
| `T4_MEDIUM` | NVIDIA T4 GPU instance. |
| `L4X4` | Multi-GPU cluster with 4x NVIDIA L4 GPUs. |
| `ZERO_GPU` | Shared GPU environment with dynamic allocation. |

Sources: [src/huggingface\_hub/\_space\_api.py:112-140](src/huggingface\_hub/\_space\_api.py#L112-L140), [utils/check\_hardware\_flavors.py:112-120](utils/check\_hardware\_flavors.py#L112-L120)

### Provisioning Logic
When you request a hardware upgrade via `request_space_hardware`, the Hub backend validates your subscription permissions and triggers a redeployment. The `sleep_time` parameter configures the duration of inactivity required before the Space enters a `STOPPED` state to prevent unnecessary billing.

```python
# Programmatic hardware request
api.request_space_hardware(
    repo_id="username/my-space", 
    hardware="t4-medium", 
    sleep_time=3600
)
```

Sources: [src/huggingface\_hub/cli/spaces.py:539-568](src/huggingface\_hub/cli/spaces.py#L539-L568), [tests/test\_hf\_api.py:1519-1536](tests/test\_hf\_api.py#L1519-L1536)

## Environment & Secrets Configuration

The API manages sensitive data and operational parameters through Secrets and Variables. These are distinct from the repository files and are injected into the container environment at runtime.

### Secrets vs. Variables
*  **Secrets**: Write-only values. The API never returns the original value after it is set. You use these for API keys (e.g., `HF_TOKEN`).
*  **Variables**: Publicly readable operational parameters (e.g., `MODEL_ID`, `DEBUG_LEVEL`).

### Configuration Table
| CLI Command | API Method | Target |
| :--- | :--- | :--- |
| `hf spaces secrets add` | `add_space_secret` | Write-only credentials |
| `hf spaces variables add` | `add_space_variable` | Runtime environment keys |
| `hf spaces variables ls` | `get_space_variables` | Map of active variables |

Sources: [src/huggingface\_hub/cli/spaces.py:734-803](src/huggingface\_hub/cli/spaces.py#L734-L803), [tests/test\_hf\_api.py:1208-1256](tests/test\_hf\_api.py#L1208-L1256)

## Dev Mode & Hot Reload

Dev Mode enables real-time application updates without full container rebuilds. This system utilizes SSH tunnels and AST-based diffing to patch running processes.

### Architecture of Hot Reloading
The `spaces_hot_reload` command implements a specialized flow that creates partial commits and signals the running container to update its memory-resident objects.

1.  **Identity Verification**: The client validates that the user has write access and that the Space uses a compatible SDK (Gradio 6.1+).
2.  **File Synchronization**: The client downloads the target file and opens a local editor.
3.  **AST Patching**: Upon saving, the client uploads the changes with a `_hot_reload=True` flag.
4.  **Signal Propagation**: The Hub signals the `jurigged` library inside the container to apply functional diffs.

```mermaid
sequenceDiagram
    participant User as "Developer CLI"
    participant Hub as "Hub API"
    participant Container as "Space Runtime"
    User->>Hub: GET Space Info (Check SDK)
    Hub-->>User: SDK Version 6.1.0 (OK)
    User->>User: Open Editor (app.py)
    User->>Hub: POST commit (app.py, hot_reload=True)
    Hub->>Container: Emit Reload Event
    Container->>Container: Patch memory via jurigged
    Container-->>User: Stream Reload Status
```

The sequence diagram illustrates the experimental hot-reload flow for rapid iteration.
Sources: [src/huggingface\_hub/cli/spaces.py:623-685](src/huggingface\_hub/cli/spaces.py#L623-L685), [src/huggingface\_hub/cli/spaces.py:349-408](src/huggingface\_hub/cli/spaces.py#L349-L408)

## Persistent Storage (Volumes)

Spaces use ephemeral filesystems by default. To persist data across restarts or shared compute instances, you must mount Volumes.

### Volume Mounting
A volume mount maps a Hub repository (Model, Dataset, or Bucket) to a path inside the Space container.

| Parameter | Type | Example |
| :--- | :--- | :--- |
| `source` | Repo URI | `hf://datasets/user/my-data` |
| `dest` | Container Path | `/data/persistent` |
| `read_only` | Boolean | `True` |

Sources: [src/huggingface\_hub/cli/spaces.py:688-732](src/huggingface\_hub/cli/spaces.py#L688-L732), [src/huggingface\_hub/\_space\_api.py:165-185](src/huggingface\_hub/\_space\_api.py#L165-L185)

## Summary

The Spaces API & Hardware Management module provides the essential infrastructure for deploying and scaling machine learning applications. It abstracts complex container orchestration tasks into simple commands for hardware provisioning, environment configuration, and persistent storage. Through features like Hot Reload and ZeroGPU, it balances the needs for developer velocity and efficient resource utilization within the Hugging Face ecosystem.
