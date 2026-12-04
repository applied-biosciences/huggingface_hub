---
title: "Inference Endpoints API"
wiki_page_id: "page-endpoints-api"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [src/huggingface\_hub/\_inference\_endpoints.py](src/huggingface_hub/_inference_endpoints.py)
- [src/huggingface\_hub/cli/inference\_endpoints.py](src/huggingface_hub/cli/inference_endpoints.py)
- [README.md](README.md)
- [CLAUDE.md](CLAUDE.md)
- [src/huggingface\_hub/inference/\_providers/new\_provider.md](src/huggingface_hub/inference/_providers/new_provider.md)
- [CONTRIBUTING.md](CONTRIBUTING.md)
</details>

# Inference Endpoints API

The Inference Endpoints API provides programmatic and command-line interfaces to manage dedicated infrastructure for machine learning model inference. It allows you to deploy models from the Hugging Face Hub to managed endpoints, scale their underlying hardware, and control their lifecycle through CRUD (Create, Read, Update, Delete) operations. Sources: [README.md](README.md), [CLAUDE.md:46](CLAUDE.md#L46)

This API is a core component of the `huggingface_hub` library, complementing the shared [Inference API](#inference-client) by providing private, customizable, and scalable production environments. Sources: [README.md](README.md), [src/huggingface\_hub/\_inference\_endpoints.py](src/huggingface\_hub/\_inference\_endpoints.py)

## Architecture and Components

The system consists of a Python client implementation and a corresponding CLI interface that interact with the Hugging Face backend.

```mermaid
flowchart TD
    subgraph Client_Layer
        CLI[hf CLI inference-endpoints]
        SDK[InferenceEndpoint API]
    end
    
    subgraph Library_Core
        API_Client[HfApi / InferenceClient]
        Endpoint_Manager[_inference_endpoints.py]
    end
    
    subgraph Remote_Infrastructure
        HF_Backend[Hugging Face Hub API]
        Compute[Dedicated GPU/CPU Nodes]
    end

    CLI --> Endpoint_Manager
    SDK --> Endpoint_Manager
    Endpoint_Manager --> HF_Backend
    HF_Backend --> Compute
```

This diagram shows the relationship between user interfaces (CLI/SDK), the internal library logic, and the remote infrastructure. Sources: [src/huggingface\_hub/cli/inference\_endpoints.py](src/huggingface\_hub/cli/inference\_endpoints.py), [src/huggingface\_hub/\_inference\_endpoints.py](src/huggingface\_hub/\_inference\_endpoints.py)

### Key Classes and Functions

| Component | Responsibility | Source |
| :--- | :--- | :--- |
| `InferenceEndpoint` | Represents a deployed endpoint and manages its state. | `_inference_endpoints.py` |
| `create_inference_endpoint` | Deploys a new model to a dedicated endpoint. | `_inference_endpoints.py` |
| `list_inference_endpoints` | Retrieves all endpoints for a given user or organization. | `_inference_endpoints.py` |
| `get_inference_endpoint` | Fetches details for a specific endpoint by name. | `_inference_endpoints.py` |
| `InferenceClient` | Runs inference requests against the endpoint URL. | `inference/_client.py` |

Sources: [src/huggingface\_hub/\_inference\_endpoints.py:1-50](src/huggingface\_hub/\_inference\_endpoints.py#L1-L50), [CLAUDE.md:46-50](CLAUDE.md#L46-L50)

## Lifecycle Management

The API manages the transition of endpoints through various states including creation, running, pausing, and deletion.

```mermaid
stateDiagram-v2
    [*] --> Creating
    Creating --> Running
    Running --> Paused: pause()
    Paused --> Running: resume()
    Running --> Scaling: update()
    Scaling --> Running
    Running --> [*]: delete()
    Paused --> [*]: delete()
```

The state machine represents the operational flow of an Inference Endpoint. Sources: [src/huggingface\_hub/\_inference\_endpoints.py](src/huggingface\_hub/\_inference\_endpoints.py), [src/huggingface\_hub/cli/inference\_endpoints.py](src/huggingface\_hub/cli/inference\_endpoints.py)

### Deployment Configuration
When creating or updating an endpoint, the API handles several parameters:
*  **Model ID**: The repository ID from the Hub to deploy.
*  **Hardware**: Specification of GPU or CPU types and counts.
*  **Scaling**: Minimum and maximum replica counts for auto-scaling.
*  **Security**: Access levels (e.g., protected, private, or public).

Sources: [src/huggingface\_hub/\_inference\_endpoints.py](src/huggingface\_hub/\_inference\_endpoints.py), [src/huggingface\_hub/cli/inference\_endpoints.py](src/huggingface\_hub/cli/inference\_endpoints.py)

## CLI Usage

The `hf` CLI provides a sub-command group `inference-endpoints` for terminal-based management. Common operations include listing, creating, and deleting endpoints. Sources: [src/huggingface\_hub/cli/inference\_endpoints.py](src/huggingface\_hub/cli/inference\_endpoints.py), [README.md](README.md)

```bash
# List all active inference endpoints
hf inference-endpoints list

# Create a new endpoint
hf inference-endpoints create --model-id bigcode/starcoder --hardware gpu-a10g

# Update scaling properties
hf inference-endpoints update my-endpoint --min-replicas 1 --max-replicas 5
```

Sources: [src/huggingface\_hub/cli/inference\_endpoints.py](src/huggingface\_hub/cli/inference\_endpoints.py), [utils/generate_cli_reference.py](utils/generate_cli_reference.py)

## Provider Integration

The Inference Endpoints system is extensible through providers. A provider maps the unified `InferenceClient` API to specific HTTP requirements of the backend infrastructure. Sources: [src/huggingface\_hub/inference/\_providers/new\_provider.md:1-10](src/huggingface\_hub/inference/\_providers/new\_provider.md#L1-L10)

```mermaid
classDiagram
    class TaskProviderHelper {
        +get_response()
        +_prepare_headers()
        +_prepare_payload_as_dict()
    }
    class BaseTextGenerationTask {
        +prepare_payload()
    }
    class MyNewProviderTaskProviderHelper {
        +_prepare_route()
    }
    TaskProviderHelper <|-- MyNewProviderTaskProviderHelper
    TaskProviderHelper <|-- BaseTextGenerationTask
```

This diagram illustrates the inheritance structure used to add new infrastructure providers to the inference ecosystem. Sources: [src/huggingface\_hub/inference/\_providers/new\_provider.md:15-60](src/huggingface\_hub/inference/\_providers/new\_provider.md#L15-L60)

## Conclusion
The Inference Endpoints API enables developers to transition from model discovery to production deployment within the Hugging Face ecosystem. By abstracting infrastructure management into a Python SDK and CLI, it allows for automated scaling and lifecycle control of dedicated machine learning resources. Sources: [src/huggingface\_hub/\_inference\_endpoints.py](src/huggingface\_hub/\_inference\_endpoints.py), [README.md](README.md)
