---
title: "Inference Client & Tasks"
wiki_page_id: "page-inference-client"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [src/huggingface_hub/inference/_client.py](src/huggingface_hub/inference/_client.py)
- [src/huggingface_hub/inference/_generated/types/__init__.py](src/huggingface_hub/inference/_generated/types/__init__.py)
- [utils/generate_inference_types.py](utils/generate_inference_types.py)
- [utils/check_task_parameters.py](utils/check_task_parameters.py)
- [tests/test_inference_client.py](tests/test_inference_client.py)
- [src/huggingface_hub/inference/_providers/new_provider.md](src/huggingface_hub/inference/_providers/new_provider.md)
</details>

# Inference Client & Tasks

The Inference Client provides a unified interface to interact with Hugging Face Inference Endpoints, the Serverless Inference API, and various external providers. It supports over 40 machine learning tasks, including text generation, image classification, and audio processing, by mapping standardized Python methods to HTTP API calls.

Sources: [src/huggingface_hub/inference/_client.py](src/huggingface_hub/inference/_client.py), [CLAUDE.md:46-51](CLAUDE.md#L46-L51)

## Client Architecture

The system uses a centralized `InferenceClient` (synchronous) and an auto-generated `AsyncInferenceClient` (asynchronous). These clients manage authentication, session persistence, and request routing to different backend providers.

### Request Flow
When you call a task method, the client resolves the appropriate model URL, validates parameters against generated types, and dispatches the request through a provider adapter.

```mermaid
flowchart TD
    User([User Application]) --> Method[Task Method: e.g. chat_completion]
    Method --> Provider[Provider Adapter: hf_inference, openai, etc.]
    Provider --> URL[URL Resolution]
    URL --> POST[HTTP POST Request]
    POST --> Response{Response Type}
    Response -- JSON --> Output[Structured Output Object]
    Response -- Stream --> Gen[Python Generator]
    Response -- Binary --> Bytes[Bytes/Image Object]
    Output --> User
    Gen --> User
    Bytes --> User
```

The client supports different URL structures depending on whether the target is the Serverless API or a dedicated Inference Endpoint. 
Sources: [src/huggingface_hub/inference/_client.py](src/huggingface_hub/inference/_client.py), [tests/test_inference_client.py:650-686](tests/test_inference_client.py#L650-L686), [CLAUDE.md:46-51](CLAUDE.md#L46-L51)

### Core Components

| Component | Description |
| :--- | :--- |
| `InferenceClient` | The primary entry point for synchronous inference operations. |
| `TaskProviderHelper` | Base class for provider-specific logic like payload preparation and header formatting. |
| `MimeBytes` | A `bytes` subclass that carries a `mime_type` for handling media inputs and outputs. |
| `InferenceTypes` | Auto-generated dataclasses located in `_generated/types` that enforce schema validation. |

Sources: [src/huggingface_hub/inference/_providers/new_provider.md:14-65](src/huggingface_hub/inference/_providers/new_provider.md#L14-L65), [tests/test_inference_client.py:448-470](tests/test_inference_client.py#L448-L470), [utils/generate_inference_types.py:38-40](utils/generate_inference_types.py#L38-L40)

## Inference Tasks and Types

Tasks are defined using JSON schemas from `@huggingface.js/tasks`. The `utils/generate_inference_types.py` script converts these schemas into Python dataclasses to ensure type safety.

### Type Generation Pipeline
The generator processes JSON schemas to create unique Python classes for every task. It handles shared classes by appending task-specific prefixes to avoid naming collisions.

```mermaid
flowchart TD
    Schema[JSON Schema] --> Script[generate_inference_types.py]
    Script --> Transformer[CST Transformer]
    Transformer --> Clean[Remove Deprecated Fields]
    Clean --> Naming[Fix Shared Class Naming]
    Naming --> Types[src/huggingface_hub/inference/_generated/types/]
```

Sources: [utils/generate_inference_types.py:65-80](utils/generate_inference_types.py#L65-L80), [utils/generate_inference_types.py:126-140](utils/generate_inference_types.py#L126-L140)

### Key Data Structures
Standardized structures ensure consistency across different models.
*  **Audio Tasks**: `AudioClassificationInput`, `AutomaticSpeechRecognitionOutput`.
*  **Image Tasks**: `ImageClassificationOutputElement`, `ObjectDetectionBoundingBox`.
*  **Text Tasks**: `ChatCompletionInput`, `SummarizationOutput`.

Sources: [src/huggingface_hub/inference/_generated/types/__init__.py:22-190](src/huggingface_hub/inference/_generated/types/__init__.py#L22-L190)

## Provider Integration

The library uses provider helpers to translate the unified Inference API into specific vendor formats (e.g., OpenAI, Anthropic, Together AI).

### Adding a New Provider
1.  **Implement Helper**: Create a subclass of `TaskProviderHelper` in `_providers/`.
2.  **Override Methods**: Implement `_prepare_payload_as_dict` or `_prepare_payload_as_bytes` to handle provider-specific formats.
3.  **Register**: Add the provider to the `PROVIDERS` list in `_providers/__init__.py`.
4.  **Test**: Add VCR tests in `tests/test_inference_client.py` using recommended test models.

Sources: [src/huggingface_hub/inference/_providers/new_provider.md:7-90](src/huggingface_hub/inference/_providers/new_provider.md#L7-L90)

## Validation and Maintenance

The project maintains technical accuracy through automated scripts that check for parity between the client methods and the generated types.

### Parity Checking
The `utils/check_task_parameters.py` utility detects mismatches between:
*  Method signatures in `_client.py`.
*  Dataclass definitions in `_generated/types/`.
*  Docstring documentation.

If the script detects a missing parameter in the client, it uses `libcst` to automatically update the function signature and docstrings.
Sources: [utils/check_task_parameters.py:44-55](utils/check_task_parameters.py#L44-L55), [utils/check_task_parameters.py:390-410](utils/check_task_parameters.py#L390-L410)

## Conclusion

The Inference Client serves as a robust, type-safe gateway to machine learning inference. By utilizing automated type generation and a modular provider system, the library maintains support for a vast array of tasks while ensuring developer productivity through a consistent API.
