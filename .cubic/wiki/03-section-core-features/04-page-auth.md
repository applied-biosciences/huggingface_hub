---
title: "Authentication & Token Management"
wiki_page_id: "page-auth"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [src/huggingface\_hub/\_login.py](src/huggingface_hub/_login.py)
- [src/huggingface\_hub/utils/\_auth.py](src/huggingface_hub/utils/_auth.py)
- [src/huggingface\_hub/cli/auth.py](src/huggingface_hub/cli/auth.py)
- [src/huggingface\_hub/hf\_api.py](src/huggingface_hub/hf_api.py)
- [src/huggingface\_hub/\_\_init\_\_.py](src/huggingface_hub/__init__.py)
- [README.md](README.md)
</details>

# Authentication & Token Management

Authentication and Token Management governs how the `huggingface_hub` library identifies users and authorizes requests to the Hugging Face Hub. It provides a secure mechanism to store, retrieve, and validate User Access Tokens across different environments, including local terminals, Jupyter notebooks, and non-interactive CI/CD pipelines.

The system centers on the use of tokens to authenticate applications, ensuring that operations like uploading files, managing repositories, or running inference are performed by authorized entities. Users interact with this system primarily through the `hf auth` CLI group or Python functions like `login()` and `logout()`.
Sources: [README.md:92-92](README.md#L92), [src/huggingface\_hub/cli/auth.py](src/huggingface\_hub/cli/auth.py), [src/huggingface\_hub/\_login.py](src/huggingface\_hub/\_login.py)

## Core Authentication Logic

The library manages authentication by resolving a valid token from several potential sources in a specific order of priority. This process ensures that developers can provide credentials via environment variables for automation or local configuration files for interactive use.

### Token Resolution Hierarchy

The internal utility `get_token()` retrieves the active token by checking sources in this sequence:
1.  **Environment Variables:** The library checks for the `HF_TOKEN` or `HUGGINGFACE_TOKEN` environment variables.
2.  **Local Configuration:** It reads from the token file stored in the Hugging Face cache directory (typically `~/.cache/huggingface/token`).
3.  **Credential Helpers:** It may interface with system-level credential managers if configured.

Sources: [src/huggingface\_hub/utils/\_auth.py](src/huggingface\_hub/utils/\_auth.py), [src/huggingface\_hub/cli/skills.py:461-461](src/huggingface\_hub/cli/skills.py#L461)

### Authentication Data Flow

The following diagram illustrates how the `hf auth login` command processes a token and persists it to the local environment.

```mermaid
flowchart TD
    User([User]) --> CLI[hf auth login]
    CLI --> Input{Token Provided?}
    Input -- Yes --> Validate[Verify with HfApi.whoami]
    Input -- No --> Prompt[Interactive Prompt]
    Prompt --> Validate
    Validate -- Valid --> Persist[Write to ~/.cache/huggingface/token]
    Validate -- Invalid --> Error[Display Authentication Error]
    Persist --> Success[Login Successful]
```

The diagram shows the logic flow for user login, including verification against the Hub's `whoami` endpoint before local persistence.
Sources: [src/huggingface\_hub/\_login.py](src/huggingface\_hub/\_login.py), [src/huggingface\_hub/cli/auth.py](src/huggingface\_hub/cli/auth.py)

## User Interfaces for Authentication

### CLI Interface (`hf auth`)

The `hf` CLI provides a dedicated group of commands for managing authentication states directly from the terminal.

| Command | Action | Description |
| :--- | :--- | :--- |
| `login` | Authenticates user | Prompts for a token or accepts one via `--token` to log in. |
| `logout` | Deletes local token | Removes the stored token from the local cache. |
| `whoami` | Displays user info | Returns the username and organization details of the current token. |
| `list` | Lists identities | Shows authenticated identities available locally. |
| `switch` | Changes identity | Switches between different authenticated accounts. |

Sources: [src/huggingface\_hub/cli/auth.py](src/huggingface\_hub/cli/auth.py), [src/huggingface\_hub/\_\_init\_\_.py:133-140](src/huggingface\_hub/\_\_init\_\_.py#L133-L140)

### Python API

Developers can manage authentication programmatically using the following functions exported at the package root:

*  **`login(token, add_to_git_credential)`**: Authenticates the session using a specific token. It optionally configures the token as a Git credential helper.
*  **`logout()`**: Clears the authenticated state.
*  **`notebook_login()`**: Provides a specialized interactive widget for logging in within Jupyter/Colab environments.
*  **`auth_check()`**: Validates if the current environment has a valid token.

Sources: [src/huggingface\_hub/\_login.py](src/huggingface\_hub/\_login.py), [src/huggingface\_hub/hf\_api.py:349-349](src/huggingface\_hub/hf\_api.py#L349)

## Integration with HfApi

The `HfApi` class is the primary actor that uses tokens to authorize requests. Most `HfApi` methods accept an optional `token` parameter. If not provided, the class internally calls `get_token()` to authorize the request.

```mermaid
sequenceDiagram
    participant App as "Python Script"
    participant Api as "HfApi Instance"
    participant Auth as "Auth Utility"
    participant Hub as "HF Hub API"

    App->>Api: create_repo("my-model")
    Note right of Api: No token provided in call
    Api->>Auth: get_token()
    Auth-->>Api: Return HF_TOKEN from env
    Api->>Hub: POST /api/repos/create (Headers: Auth Token)
    Hub-->>Api: 200 OK (Repo Created)
    Api-->>App: RepoUrl object
```

This sequence shows the automatic resolution of authentication tokens when using the `HfApi` client.
Sources: [src/huggingface\_hub/hf\_api.py](src/huggingface\_hub/hf\_api.py), [src/huggingface\_hub/utils/\_auth.py](src/huggingface\_hub/utils/\_auth.py)

## Security and Persistence

Authentication tokens are stored in the local filesystem to enable persistent sessions.
*  **Path:** Tokens are saved to the path defined by `constants.HF_TOKEN_PATH`.
*  **Git Integration:** During login, users can choose to register the token with Git. This allows standard `git` commands (e.g., `git push`) to work with private Hub repositories without re-prompting for credentials.
*  **Non-interactive Environments:** For CI/CD or headless servers, providing the token via the `HF_TOKEN` environment variable is the recommended practice to avoid interactive prompts.

Sources: [src/huggingface\_hub/\_login.py](src/huggingface\_hub/\_login.py), [src/huggingface\_hub/cli/auth.py](src/huggingface\_hub/cli/auth.py), [src/huggingface\_hub/cli/skills.py:461-461](src/huggingface\_hub/cli/skills.py#L461)

## Summary

Authentication & Token Management provides a unified interface for credential handling in `huggingface_hub`. By supporting environment variables, local cache files, and interactive notebook widgets, it facilitates secure access to the Hugging Face Hub across various development workflows. The seamless integration with the `HfApi` class ensures that authentication is handled automatically for the majority of Hub operations.
