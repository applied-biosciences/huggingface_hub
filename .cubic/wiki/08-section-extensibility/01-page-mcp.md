---
title: "Model Context Protocol (MCP) Integration"
wiki_page_id: "page-mcp"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [src/huggingface\_hub/inference/\_mcp/mcp\_client.py](src/huggingface_hub/inference/_mcp/mcp_client.py)
- [src/huggingface\_hub/inference/\_mcp/agent.py](src/huggingface_hub/inference/_mcp/agent.py)
- [src/huggingface\_hub/inference/\_mcp/cli.py](src/huggingface_hub/inference/_mcp/cli.py)
- [src/huggingface\_hub/inference/\_mcp/utils.py](src/huggingface_hub/inference/_mcp/utils.py)
- [src/huggingface\_hub/inference/\_mcp/types.py](src/huggingface_hub/inference/_mcp/types.py)
- [src/huggingface\_hub/inference/\_mcp/constants.py](src/huggingface_hub/inference/_mcp/constants.py)
</details>

# Model Context Protocol (MCP) Integration

The Model Context Protocol (MCP) integration in `huggingface_hub` enables AI agents to interact with external tools and data sources through a standardized interface. This system provides the infrastructure to connect Hugging Face inference models with MCP servers, allowing models to perform actions like web searching, code execution, or database querying.

The integration consists of three primary components: a specialized MCP client for managing server connections, an autonomous agent that handles tool-calling logic, and a command-line interface (CLI) for interactive use. It supports both local MCP server configurations and remote agent definitions hosted on the Hugging Face Hub.

Sources: [src/huggingface\_hub/inference/\_mcp/mcp\_client.py](src/huggingface\_hub/inference/\_mcp/mcp\_client.py), [src/huggingface\_hub/inference/\_mcp/agent.py](src/huggingface\_hub/inference/\_mcp/agent.py), [src/huggingface\_hub/inference/\_mcp/cli.py](src/huggingface\_hub/inference/\_mcp/cli.py)

## Architecture Overview

The MCP integration follows a client-server architecture where the `MCPClient` acts as the orchestrator between the LLM and various MCP servers.

```mermaid
flowchart TD
    User([User/CLI]) --> Agent[Agent]
    Agent --> Client[MCPClient]
    subgraph MCP_Infrastructure
        Client --> Stdout[stdio Transport]
        Stdout --> ServerA[MCP Server A]
        Stdout --> ServerB[MCP Server B]
    end
    Agent --> Inference[InferenceClient/LLM]
    Inference -- Tool Calls --> Agent
    Agent -- Tool Results --> Inference
```

The diagram shows how the `Agent` uses the `MCPClient` to communicate with servers via stdio transport while coordinating with an LLM for reasoning.

Sources: [src/huggingface\_hub/inference/\_mcp/mcp\_client.py:27-45](src/huggingface\_hub/inference/\_mcp/mcp\_client.py#L27-L45), [src/huggingface\_hub/inference/\_mcp/agent.py:28-50](src/huggingface\_hub/inference/\_mcp/agent.py#L28-L50)

## Core Components

### MCPClient
The `MCPClient` class manages the lifecycle of connections to MCP servers. It uses `stdio` transport to communicate with server executables defined in a configuration object.

- **Initialization**: It accepts an `AgentConfig` which specifies the command, arguments, and environment variables for each server.
- **Connection Management**: The `connect()` method establishes a `ClientSession` for each configured server.
- **Tool Discovery**: It aggregates tool definitions from all connected servers into a format compatible with the Hugging Face `InferenceClient`.

Sources: [src/huggingface\_hub/inference/\_mcp/mcp\_client.py:27-110](src/huggingface\_hub/inference/\_mcp/mcp\_client.py#L27-L110)

### Agent
The `Agent` class implements the autonomous loop for tool-augmented inference. It orchestrates the interaction between a user query, an LLM, and the available MCP tools.

| Method | Action |
| :--- | :--- |
| `run(prompt)` | Starts an autonomous loop to solve the user's request. |
| `chat(prompt)` | Sends a single message and returns the response with tool call handling. |
| `list_tools()` | Returns a list of tools available from all connected MCP servers. |

Sources: [src/huggingface\_hub/inference/\_mcp/agent.py:28-115](src/huggingface\_hub/inference/\_mcp/agent.py#L28-L115)

## Data Flow: Tool Execution Loop

When an `Agent` receives a prompt, it enters a loop where the LLM decides whether to use a tool or provide a final answer.

```mermaid
sequenceDiagram
    participant U as User
    participant A as Agent
    participant L as LLM (InferenceClient)
    participant C as MCPClient
    participant S as MCP Server

    U->>A: prompt
    A->>C: list_tools()
    C-->>A: tool definitions
    loop until final answer
        A->>L: prompt + tools
        L-->>A: tool_call(name, args)
        A->>C: call_tool(name, args)
        C->>S: stdio request
        S-->>C: JSON-RPC response
        C-->>A: tool_result
        A->>L: tool_result
    end
    A-->>U: final text response
```

The sequence diagram illustrates the recursive loop where the agent processes LLM tool calls by executing them via the `MCPClient`.

Sources: [src/huggingface\_hub/inference/\_mcp/agent.py:126-170](src/huggingface\_hub/inference/\_mcp/agent.py#L126-L170), [src/huggingface\_hub/inference/\_mcp/mcp\_client.py:112-140](src/huggingface\_hub/inference/\_mcp/mcp\_client.py#L112-L140)

## Configuration and Types

The system relies on specific data structures to define server environments and tool outputs.

### AgentConfig
The `AgentConfig` (aliased from `mcp.types.Root`) contains a dictionary of `mcp_servers`. Each server entry includes:
- `command`: The executable to run (e.g., `python`, `npx`).
- `args`: List of command-line arguments.
- `env`: Optional dictionary of environment variables.

Sources: [src/huggingface\_hub/inference/\_mcp/types.py](src/huggingface\_hub/inference/\_mcp/types.py), [src/huggingface\_hub/inference/\_mcp/utils.py:90-105](src/huggingface\_hub/inference/\_mcp/utils.py#L90-L105)

### Formatting Utilities
The `utils.py` module provides functions to transform raw MCP outputs into human-readable strings.

- `format_result(result)`: Parses `CallToolResult` objects. It handles different content types including `text`, `image`, `audio`, and `resource`.
- `_get_base64_size(base64_str)`: Calculates the byte size of encoded binary data for reporting in the chat interface.

Sources: [src/huggingface\_hub/inference/\_mcp/utils.py:23-78](src/huggingface\_hub/inference/\_mcp/utils.py#L23-L78)

## CLI Interface

The integration includes a CLI for running agents interactively. Users can launch an agent by pointing to a local directory, a JSON configuration file, or an agent ID on the Hugging Face Hub.

1. **Local Configuration**: Reads a `config.json` and optional `system_prompt.txt`.
2. **Hub Configuration**: Downloads agent definitions from the `tiny-agents/tiny-agents` dataset repository if a simple name is provided.
3. **Interactive Mode**: Provides a REPL (Read-Eval-Print Loop) using `rich` for formatted console output.

Sources: [src/huggingface\_hub/inference/\_mcp/cli.py:25-75](src/huggingface\_hub/inference/\_mcp/cli.py#L25-L75), [src/huggingface\_hub/inference/\_mcp/utils.py:114-135](src/huggingface\_hub/inference/\_mcp/utils.py#L114-L135)

## Conclusion

The MCP Integration provides a robust bridge between Hugging Face models and the broader ecosystem of MCP-compliant tools. By abstracting transport layers and tool-calling logic into the `MCPClient` and `Agent` classes, the system allows developers to build complex, tool-using AI applications with minimal boilerplate. The inclusion of both Hub-based and local configuration options ensures flexibility for different deployment scenarios.
