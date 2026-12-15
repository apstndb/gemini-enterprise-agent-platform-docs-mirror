---
name: documents/docs.cloud.google.com/agent-registry/json-schemas
uri: https://docs.cloud.google.com/agent-registry/json-schemas
title: JSON schemas
description: Review the JSON schema structures required for Agent Cards and MCP tool specifications in Agent Registry.
data_source: docs.cloud.google.com
---

When you register Agent2Agent (A2A) agents through [automatic registration](https://docs.cloud.google.com/agent-registry/automatic-registration) or [manual registration](https://docs.cloud.google.com/agent-registry/manual-registration) , or manually register Model Context Protocol (MCP) servers in Agent Registry, you provide JSON configuration files that declare their capabilities. Agent Registry validates these files against open source specifications before indexing them so that developers or other agents can discover your agent's [A2A skills](https://docs.cloud.google.com/agent-registry/skills-architecture#standalone-vs-a2a) and MCP tools. Use the following JSON structures and field definitions to format your Agent Cards and MCP tool specifications.

## Agent Card schema

When registering an A2A-compliant agent, your `agent-card.json` payload must adhere to the official [Agent2Agent (A2A) specification](https://a2a-protocol.org/latest/specification/) . The maximum file size for the specification file is 150 KB. The `skills` array fields support the keyword search index.

All fields in the following field definitions are required unless labeled optional. Agent Registry rejects Agent Cards that omit required fields or violate field constraints.

Agent Registry supports versions `1.0` and `0.3` of the A2A [Agent Card](https://agent2agent.info/docs/concepts/agentcard/) and detects the schema version from your payload. Cards with `supportedInterfaces` arrays are validated as version `1.0` , or as dual-version cards if they also include any fields that are only valid for version `0.3` . Cards without `supportedInterfaces` arrays are validated as version `0.3` .

Select a version to view its JSON schema and field definitions:

### Version 1.0 (recommended)

For version `1.0` of A2A Agent Cards, the payload must adhere to the official A2A [v1.0 specification](https://github.com/a2aproject/A2A/blob/v1.0.1/specification/json/README.md) . In this specification, you declare transport endpoints within a `supportedInterfaces` array.

Omit all fields that are only valid for version `0.3` unless you're creating a dual-version card. For example, fields you must omit for version `1.0` cards include the top-level `protocolVersion` , `url` , `preferredTransport` , `additionalInterfaces` , `supportsAuthenticatedExtendedCard` , and `security` , as well as `capabilities.stateTransitionHistory` , even when set to `false` . Leaving any field that is only valid for version `0.3` on a version `1.0` card triggers dual-version validation, which requires the payload to satisfy both schemas with identical interface sets and with the version `0.3` `url` and `preferredTransport` matching the first entry in `supportedInterfaces` .

The following example shows the version `1.0` Agent Card schema:

```json
{
  "name": "string",
  "description": "string",
  "version": "string",
  "supportedInterfaces": [
    {
      "url": "string",
      "protocolBinding": "string",
      "protocolVersion": "string",
      "tenant": "string"
    }
  ],
  "capabilities": {
    "streaming": false,
    "pushNotifications": false,
    "extendedAgentCard": false
  },
  "defaultInputModes": [
    "text/plain"
  ],
  "defaultOutputModes": [
    "text/plain"
  ],
  "skills": [
    {
      "id": "string",
      "name": "string",
      "description": "string",
      "tags": [
        "string"
      ],
      "examples": [
        "string"
      ]
    }
  ]
}
```

**Field definitions**

- `name` : the human-readable name of the agent.
- `description` : a high-level summary of the agent's purpose.
- `version` : the version of the agent, for example, `1.0.0` .
- `supportedInterfaces` : a non-empty array of supported transport and URL combinations. Duplicate combinations of `url` , `protocolBinding` , and `protocolVersion` aren't allowed. Each interface contains the following:
  - `url` : the endpoint URL for this interface. It must include a URL scheme such as `https://` , and can't end with `/message:send` .
  - `protocolBinding` : the protocol binding supported at this URL, for example, `HTTP+JSON` , `JSONRPC` , or `GRPC` . It must be uppercase with no whitespace.
  - `protocolVersion` : the A2A protocol version this interface exposes, for example, `1.0.0` .
  - `tenant` (optional): the identifier of the agent owner.
- `capabilities` : an object specifying supported operational capabilities. Provide an empty object ( `{}` ) if none of the following optional fields apply:
  - `extensions` (optional): an array of protocol extensions.
  - `streaming` (optional): a boolean indicating whether the agent supports streaming responses.
  - `pushNotifications` (optional): a boolean indicating whether the agent supports push notifications for task updates.
  - `extendedAgentCard` (optional): a boolean indicating whether the agent provides an extended Agent Card when authenticated.
- `defaultInputModes` : a non-empty array of MIME types accepted as input, for example, `["text/plain"]` .
- `defaultOutputModes` : a non-empty array of MIME types produced as output, for example, `["text/plain"]` .
- `skills` : a non-empty array of descriptive A2A skills the agent possesses:
  - `id` : a unique programmatic identifier for the A2A skill within the Agent Card.
  - `name` : a human-readable name for the A2A skill.
  - `description` : a detailed explanation of what the A2A skill does.
  - `tags` : a non-empty array of keyword strings used to categorize the A2A skill.
  - `examples` (optional): an array of example prompts or scenarios this A2A skill handles.

### Version 0.3

For version `0.3` of A2A Agent Cards, the payload must adhere to the [v0.3.0 specification](https://github.com/a2aproject/A2A/blob/v0.3.0/specification/json/a2a.json) . In this specification, the primary inference URL and protocol version are declared as top-level fields:

```json
{
  "name": "string",
  "description": "string",
  "version": "string",
  "protocolVersion": "string",
  "url": "string",
  "capabilities": {
    "streaming": false,
    "pushNotifications": false,
    "stateTransitionHistory": false
  },
  "defaultInputModes": [
    "text/plain"
  ],
  "defaultOutputModes": [
    "text/plain"
  ],
  "skills": [
    {
      "id": "string",
      "name": "string",
      "description": "string",
      "tags": [
        "string"
      ],
      "examples": [
        "string"
      ]
    }
  ]
}
```

**Field definitions**

- `name` : the human-readable name of the agent.
- `description` : a high-level summary of the agent's purpose.
- `version` : the version of the agent, for example, `1.0.0` .
- `protocolVersion` : the version of the A2A protocol the agent implements. Because version `1.0` deprecates this top-level field, the value must be `0.3` or a `0.3` patch version, such as `0.3.0` or `0.3.1` , for this schema.
- `url` : the endpoint URL for the agent. It can't end with `/v1` , `/v1/message:send` , or `/message:send` .
- `capabilities` : an object specifying supported operational capabilities. Provide an empty object ( `{}` ) if none of the following optional fields apply:
  - `extensions` (optional): an array of protocol extensions.
  - `streaming` (optional): a boolean indicating whether the agent supports streaming responses.
  - `pushNotifications` (optional): a boolean indicating whether the agent supports push notifications for task updates.
  - `stateTransitionHistory` (optional): a boolean indicating whether the agent provides a history of state transitions for a task.
- `defaultInputModes` : an array of strings defining the default MIME types the agent accepts as input, for example, `["text/plain"]` .
- `defaultOutputModes` : an array of strings defining the default MIME types the agent produces as output, for example, `["text/plain"]` .
- `skills` : an array of descriptive A2A skills the agent possesses:
  - `id` : a unique programmatic identifier for the A2A skill within the Agent Card.
  - `name` : a human-readable name for the A2A skill.
  - `description` : a detailed explanation of what the A2A skill does.
  - `tags` : an array of keyword strings used to categorize the A2A skill.
  - `examples` (optional): an array of example prompts or scenarios this A2A skill handles.

## MCP tool schema

When registering an MCP server, your `toolspec.json` payload must include a list of tools that adhere to the [MCP `Tool` object schema](https://modelcontextprotocol.io/specification/2025-06-18/schema#tool) .

The expected payload is a JSON object with a single `tools` field, exactly as it is returned by [the standard MCP tools or list request](https://modelcontextprotocol.io/specification/2025-06-18/schema#listtoolsresult) . The maximum file size for this specification file is 150 KB.

```json
{
  "tools": [
    {
      "name": "string",
      "description": "string",
      "inputSchema": {
        "type": "object",
        "properties": {}
      },
      "annotations": {
        "title": "string",
        "readOnlyHint": false,
        "destructiveHint": true,
        "idempotentHint": false,
        "openWorldHint": true
      },
      "_meta": {
        "com.googleapis.iap/PolicyHints": {
          "authorization": {
            "toolDisabled": false,
            "hitlMode": "HITL_MODE_ALWAYS"
          }
        }
      }
    }
  ]
}
```

### Field definitions

- `tools` : an array of tools provided by the server:

  - `name` : the programmatic identifier for the tool.

  - `description` : a human-readable explanation of the tool's purpose.

  - `inputSchema` : a JSON Schema object defining the expected parameters for the tool.

  - `annotations` : behavioral hints that guide how orchestrator agents interact with the tool:

    - `title` : a human-readable title for the tool.
    - `readOnlyHint` : if `true` , the tool only retrieves data and doesn't modify its environment. Default is `false` .
    - `destructiveHint` : if `true` , the tool performs operations that might cause permanent changes. Default is `true` .
    - `idempotentHint` : if `true` , calling the tool repeatedly has no additional effect. Default is `false` .
    - `openWorldHint` : if `true` , the tool interacts with external systems. Default is `true` .

  - `_meta` (optional): protocol-level metadata adhering to the Model Context Protocol (MCP) specification for attaching structured metadata to tools. Because standard `annotations` is a closed object limited to predefined hints, `_meta` provides an extensible container for additional metadata while maintaining compatibility with standard MCP clients.

    To prevent naming collisions across providers, top-level keys within `_meta` use reverse-domain notation. Agent Registry validates `_meta` against the `apphub.googleapis.com/McpServer` [extended metadata schema](https://docs.cloud.google.com/app-hub/docs/metadata-schemas#mcp-server) and supports the following namespace:

    - `com.googleapis.iap/PolicyHints` (optional): policy hints evaluated by Identity-Aware Proxy (IAP) and Agent Gateway to enforce tool authorization and human-in-the-loop (HITL) controls:

      - `authorization` (optional): authorization configuration for the tool:
        - `toolDisabled` (optional): a boolean indicating whether the tool is disabled for invocation. Set to `true` to disable the tool. Default is `false` , which means that the tool is enabled when you omit this field.
        - `hitlMode` (optional): a string specifying the human-in-the-loop (HITL) execution mode for the tool:
          - `HITL_MODE_UNSPECIFIED` : the HITL mode isn't specified.
          - `HITL_MODE_DISABLED` : the tool runs without requiring interactive human approval.
          - `HITL_MODE_ALWAYS` : the tool always requires interactive human approval before execution.
          - `HITL_MODE_IF_UNSAFE` : the tool requires interactive human approval only when the operation is evaluated as unsafe.
