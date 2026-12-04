---
title: "Training Jobs API"
wiki_page_id: "page-jobs-api"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [src/huggingface\_hub/\_jobs\_api.py](src/huggingface_hub/_jobs_api.py)
- [src/huggingface\_hub/cli/jobs.py](src/huggingface_hub/cli/jobs.py)
- [src/huggingface\_hub/hf\_api.py](src/huggingface_hub/hf_api.py)
- [tests/test\_cli.py](tests/test_cli.py)
- [utils/check\_hardware\_flavors.py](utils/check_hardware_flavors.py)
</details>

# Training Jobs API

The Training Jobs API provides a programmatic and command-line interface for running containerized workloads on Hugging Face infrastructure. This system allows you to execute scripts, manage remote hardware resources, and schedule recurring tasks such as model training, data processing, or evaluation.

The API supports both ad-hoc execution via Docker images and specialized Python script execution using the `uv` package manager. It handles resource provisioning, volume mounting from the Hub (datasets, models, or buckets), and provides real-time log streaming and status monitoring.
Sources: [src/huggingface\_hub/\_jobs\_api.py:126-224](src/huggingface\_hub/\_jobs\_api.py#L126-L224), [src/huggingface\_hub/cli/jobs.py:270-345](src/huggingface\_hub/cli/jobs.py#L270-L345)

## Job Lifecycle and Architecture

The Jobs API manages the transition of a workload through several stages. A Job begins in a scheduling phase before moving to active execution or a terminal state.

### Job Stages
The execution state of a job is tracked via the `JobStage` enumeration. Terminal states indicate that the job has finished and will no longer consume compute resources.

| Stage | Description | Terminal |
| :--- | :--- | :--- |
| `SCHEDULING` | The server is provisioning hardware and preparing the container. | No |
| `RUNNING` | The container is active and executing the defined command. | No |
| `COMPLETED` | The job finished successfully with a zero exit code. | Yes |
| `CANCELED` | The user or system stopped the job before completion. | Yes |
| `ERROR` | The job failed during execution or failed to start. | Yes |
| `DELETED` | The job record and associated resources were removed. | Yes |

Sources: [src/huggingface\_hub/\_jobs\_api.py:58-75](src/huggingface\_hub/\_jobs\_api.py#L58-L75)

### Workflow Diagram
The following diagram illustrates the typical lifecycle of a Training Job from submission to completion.

```mermaid
flowchart TD
    Start([User Submit]) --> Request[Create Job Request]
    Request --> Scheduling{Scheduling}
    Scheduling -->|Hardware Provisioned| Running[Running]
    Scheduling -->|Failure/Timeout| Error([ERROR])
    Running -->|User Signal| Cancel([CANCELED])
    Running -->|Process Success| Completed([COMPLETED])
    Running -->|Process Fail| Error
    Completed --> Delete[Delete Job]
    Error --> Delete
    Delete --> Deleted([DELETED])
```

Explanation: This flowchart shows the state transitions a Job undergoes on the Hugging Face infrastructure.
Sources: [src/huggingface\_hub/\_jobs\_api.py:58-81](src/huggingface\_hub/\_jobs\_api.py#L58-L81)

## Data Models

The API uses structured dataclasses to manage job specifications and return information.

### JobInfo
`JobInfo` contains the full state and configuration of an existing job.

| Field | Type | Description |
| :--- | :--- | :--- |
| `id` | `str` | Unique identifier for the job. |
| `status` | `JobStatus` | Contains the current `JobStage` and server messages. |
| `durations` | `JobDurations` | Timing breakdown (scheduling, running, and total seconds). |
| `docker_image` | `str \| None` | The Docker Hub image used for execution. |
| `space_id` | `str \| None` | The Hugging Face Space used as an execution environment. |
| `volumes` | `list[Volume]` | List of mounted buckets, models, or datasets. |
| `url` | `str` | Public web URL for viewing the job on the Hub. |

Sources: [src/huggingface\_hub/\_jobs\_api.py:126-224](src/huggingface\_hub/\_jobs\_api.py#L126-L224)

### Hardware Configuration
The `JobHardware` enum defines available compute flavors. These flavors are kept in sync with the Hub API via the `check_hardware_flavors.py` utility.

*  **CPU Flavors:** `cpu-basic`, `cpu-upgrade`, `cpu-performance`, `cpu-xl`.
*  **GPU Flavors:** `t4-small`, `t4-medium`, `l4x1`, `l4x4`, `a10g-large`, `a100-large`, `h200`, `rtx-pro-6000`, and multi-GPU variants (e.g., `h200x8`).
Sources: [src/huggingface\_hub/\_jobs\_api.py:27-56](src/huggingface\_hub/\_jobs\_api.py#L27-L56), [utils/check\_hardware\_flavors.py:25-35](utils/check\_hardware\_flavors.py#L25-L35)

## UV Script Execution

The API provides a specialized pathway for running Python scripts via `run_uv_job`. This method automates environment setup by using the `uv` package manager within a pre-configured image.

### Initialization Flow
When you run a script, the client performs the following actions:
1.  **Header Parsing:** It parses the script's PEP 723 header (if present) to find `[tool.hf-jobs]` configurations.
2.  **Volume Syncing:** It derives stable folder names for local directories and mounts them as volumes.
3.  **Command Construction:** It builds a `uv run` command including specified dependencies and environment variables.

```mermaid
sequenceDiagram
    participant CLI as hf CLI
    participant API as HfApi
    participant Hub as Hugging Face Hub
    
    CLI->>API: run_uv_job(script.py)
    API->>API: Parse PEP 723 Header
    API->>API: Resolve Local Volumes
    API->>Hub: POST /api/jobs (JobSpec)
    Hub-->>API: JobInfo (ID)
    API->>Hub: GET /api/jobs/{id}/logs (Stream)
    Hub-->>CLI: Log Output
```

Explanation: This sequence diagram shows how the CLI coordinates script parsing and log streaming during a UV job run.
Sources: [src/huggingface\_hub/cli/jobs.py:270-345](src/huggingface\_hub/cli/jobs.py#L270-L345), [src/huggingface\_hub/hf\_api.py:1-100](src/huggingface\_hub/hf\_api.py#L1-L100)

### Local Volume Derivation
For local directories synced as Job volumes, the API derives a stable remote folder name using a hash of the machine's hostname and the absolute local path. This allows re-syncing to reuse existing remote data.
Sources: [src/huggingface\_hub/\_jobs\_api.py:461-473](src/huggingface\_hub/\_jobs\_api.py#L461-L473)

## CLI Usage

The `hf jobs` command group provides the primary interface for managing jobs.

### Primary Commands

| Command | Action |
| :--- | :--- |
| `hf jobs run` | Starts a job using a Docker image. |
| `hf jobs uv run` | Runs a Python script with automated dependency management. |
| `hf jobs ls` | Lists jobs for the current user or organization. |
| `hf jobs logs` | Streams or fetches logs for a specific job. |
| `hf jobs stop` | Cancels a running or scheduling job. |
| `hf jobs stats` | Displays real-time resource utilization (CPU, RAM, GPU, Network). |

Sources: [src/huggingface\_hub/cli/jobs.py:28-100](src/huggingface\_hub/cli/jobs.py#L28-L100), [tests/test\_cli.py:1120-1200](tests/test\_cli.py#L1120-L1200)

### Example: Running a Script

```bash
# Run a local script on a T4 GPU with specific dependencies
hf jobs uv run --flavor t4-medium --with torch --with transformers train.py
```

Sources: [src/huggingface\_hub/cli/jobs.py:270-285](src/huggingface\_hub/cli/jobs.py#L270-L285)

## Scheduling Recurring Jobs

The API supports `ScheduledJobInfo` for recurring tasks. Schedules can use standard Cron expressions or predefined intervals such as `@daily`, `@hourly`, or `@weekly`.

### Scheduled Job Specification
Users define scheduled jobs using `JobSpec`, which includes the execution environment and command. Unlike ad-hoc jobs, scheduled jobs can be suspended (paused) and resumed without deleting the configuration.
Sources: [src/huggingface\_hub/\_jobs\_api.py:317-380](src/huggingface\_hub/\_jobs\_api.py#L317-L380)

## Conclusion

The Training Jobs API integrates compute resources directly into the Hugging Face ecosystem. By leveraging Docker and `uv`, it provides a flexible environment for machine learning workloads. The system ensures consistency between local development and remote execution through automated volume management and environment provisioning.
