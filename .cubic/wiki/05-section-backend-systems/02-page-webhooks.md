---
title: "Webhooks Server & Payloads"
wiki_page_id: "page-webhooks"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [src/huggingface\_hub/\_webhooks\_server.py](src/huggingface_hub/_webhooks_server.py)
- [src/huggingface\_hub/\_webhooks\_payload.py](src/huggingface_hub/_webhooks_payload.py)
- [src/huggingface\_hub/cli/webhooks.py](src/huggingface_hub/cli/webhooks.py)
- [tests/test\_webhooks\_server.py](tests/test_webhooks_server.py)
- [src/huggingface\_hub/hf\_api.py](src/huggingface_hub/hf_api.py)
</details>

# Webhooks Server & Payloads

The Webhooks system in `huggingface_hub` provides a framework for receiving and processing real-time notifications from the Hugging Face Hub. It includes a dedicated server implementation for hosting webhook endpoints, data structures for parsing event payloads, and management tools via CLI and API.

Sources: [src/huggingface\_hub/\_webhooks\_server.py](src/huggingface\_hub/\_webhooks\_server.py), [src/huggingface\_hub/\_webhooks\_payload.py](src/huggingface\_hub/\_webhooks\_payload.py)

## Webhook Payload Data Structures

Payloads use Pydantic models to ensure type safety and structured access to event data. The primary structure is the `WebhookPayload`, which encapsulates information about the event type, the associated repository, and optional details like discussions or comments.

### Core Payload Components

The following diagram illustrates the relationship between different payload components:

```mermaid
classDiagram
    class WebhookPayload {
        +WebhookPayloadEvent event
        +WebhookPayloadRepo repo
        +WebhookPayloadWebhook webhook
        +WebhookPayloadDiscussion discussion
        +WebhookPayloadComment comment
    }
    class WebhookPayloadRepo {
        +str name
        +str type
        +bool private
        +WebhookPayloadUrl url
    }
    class WebhookPayloadDiscussion {
        +int num
        +str title
        +str status
        +bool isPullRequest
    }
    class WebhookPayloadComment {
        +ObjectId author
        +str content
        +bool hidden
    }
    WebhookPayload *-- WebhookPayloadRepo
    WebhookPayload *-- WebhookPayloadDiscussion
    WebhookPayload *-- WebhookPayloadComment
```

The diagram shows the hierarchical structure of a standard webhook notification.

Sources: [src/huggingface\_hub/\_webhooks\_payload.py:84-122](src/huggingface\_hub/\_webhooks\_payload.py#L84-L122)

### Payload Field Specifications

| Field | Type | Description |
| :--- | :--- | :--- |
| `event` | `WebhookPayloadEvent` | Contains the action (create, update, etc.) and scope. |
| `repo` | `WebhookPayloadRepo` | Metadata about the repository triggering the event. |
| `discussion` | `WebhookPayloadDiscussion` | Optional details if the event is discussion-related. |
| `comment` | `WebhookPayloadComment` | Optional details if a comment was added/modified. |
| `updatedRefs` | `list[WebhookPayloadUpdatedRef]` | Optional list of Git references modified in the event. |

Sources: [src/huggingface\_hub/\_webhooks\_payload.py:90-122](src/huggingface\_hub/\_webhooks\_payload.py#L90-L122)

## Webhooks Server Implementation

`WebhooksServer` is a specialized subclass of `gradio.Blocks` that integrates a FastAPI application to listen for incoming HTTP POST requests. It allows users to define custom handler functions using decorators.

### Server Architecture and Logic

The server utilizes a registration mechanism to map URL paths to Python functions. When the server launches, it registers all decorated functions as FastAPI routes.

```mermaid
flowchart TD
    Start[launch server] --> Register[Register FastAPI routes]
    Register --> Listen[Listen for POST requests]
    Listen --> Receive[Receive Payload]
    Receive --> Verify{Verify Secret?}
    Verify -- No --> Error[Return 401/403]
    Verify -- Yes --> Parse[Parse WebhookPayload]
    Parse --> Execute[Execute Handler Function]
    Execute --> Response[Return JSON Response]
```

The flow shows the lifecycle of a request handled by the Webhooks Server.

Sources: [src/huggingface\_hub/\_webhooks\_server.py:53-157](src/huggingface\_hub/\_webhooks\_server.py#L53-L157)

### Key Server Features

- **Decorator Registration**: Use `@app.add_webhook` to register new endpoints. If no path is provided, the function name is used as the endpoint path.
- **Security**: Supports an `x-webhook-secret` header for request validation. If `webhook_secret` is configured, the server returns 401 if the header is missing and 403 if it is incorrect.
- **Payload Parsing**: Automatically parses incoming JSON into `WebhookPayload` objects if the handler function type-hints the parameter.

Sources: [src/huggingface\_hub/\_webhooks\_server.py:69-106](src/huggingface\_hub/\_webhooks\_server.py#L69-L106), [tests/test\_webhooks\_server.py:157-172](tests/test\_webhooks\_server.py#L157-L172)

## Management via CLI

The `hf` CLI provides a dedicated group for managing webhooks. This allows for listing, creating, updating, and deleting webhook registrations without writing code.

### CLI Command Summary

| Command | Action | Key Options |
| :--- | :--- | :--- |
| `list` | Lists all webhooks. | `--token` |
| `info` | Shows single webhook details. | `webhook_id` |
| `create` | Registers a new webhook. | `--url`, `--watch`, `--domain`, `--secret` |
| `update` | Modifies an existing webhook. | `webhook_id`, `--watch`, `--domain` |
| `delete` | Removes a webhook. | `webhook_id`, `--yes` |

Sources: [src/huggingface\_hub/cli/webhooks.py:65-242](src/huggingface\_hub/cli/webhooks.py#L65-L242)

### The Watch Parameter

The `--watch` option uses a `type:name` format. Supported types include `model`, `dataset`, `space`, `user`, and `org`.

Sources: [src/huggingface\_hub/cli/webhooks.py:42-60](src/huggingface\_hub/cli/webhooks.py#L42-L60)

## Programmatic Management (HfApi)

The `HfApi` class provides methods to interact with the Hub's webhook endpoints programmatically.

### Webhook API Methods

- `create_webhook(url, watched, ...)`: Registers a new webhook on the Hub.
- `list_webhooks()`: Retrieves all webhooks for the authenticated user.
- `get_webhook(webhook_id)`: Fetches configuration for a specific webhook.
- `update_webhook(webhook_id, ...)`: Updates URL, watched items, or secrets.
- `delete_webhook(webhook_id)`: Removes the registration.
- `enable_webhook(webhook_id)` / `disable_webhook(webhook_id)`: Toggles the active status.

Sources: [src/huggingface\_hub/hf\_api.py:7870-8020](src/huggingface\_hub/hf\_api.py#L7870-L8020)

## Summary

The Webhooks system combines a Pydantic-based payload definition with a Gradio-compatible server to enable interactive and automated workflows. Users can manage these webhooks through the `hf` CLI or `HfApi` methods, while the `WebhooksServer` provides a ready-to-use environment for processing incoming events from the Hugging Face Hub.
