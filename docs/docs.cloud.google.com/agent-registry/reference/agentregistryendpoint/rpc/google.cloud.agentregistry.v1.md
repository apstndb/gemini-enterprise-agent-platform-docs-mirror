---
name: documents/docs.cloud.google.com/agent-registry/reference/agentregistryendpoint/rpc/google.cloud.agentregistry.v1
uri: https://docs.cloud.google.com/agent-registry/reference/agentregistryendpoint/rpc/google.cloud.agentregistry.v1
title: Package google.cloud.agentregistry.v1
description: A centralized catalog for discovering and registering agents and MCP servers.
data_source: docs.cloud.google.com
---

## Index

- [`Agent`](https://docs.cloud.google.com/agent-registry/reference/agentregistryendpoint/rpc/google.cloud.agentregistry.v1#google.cloud.agentregistry.v1.Agent) (message)
- [`Agent.Card`](https://docs.cloud.google.com/agent-registry/reference/agentregistryendpoint/rpc/google.cloud.agentregistry.v1#google.cloud.agentregistry.v1.Agent.Card) (message)
- [`Agent.Card.Type`](https://docs.cloud.google.com/agent-registry/reference/agentregistryendpoint/rpc/google.cloud.agentregistry.v1#google.cloud.agentregistry.v1.Agent.Card.Type) (enum)
- [`Agent.Protocol`](https://docs.cloud.google.com/agent-registry/reference/agentregistryendpoint/rpc/google.cloud.agentregistry.v1#google.cloud.agentregistry.v1.Agent.Protocol) (message)
- [`Agent.Protocol.Type`](https://docs.cloud.google.com/agent-registry/reference/agentregistryendpoint/rpc/google.cloud.agentregistry.v1#google.cloud.agentregistry.v1.Agent.Protocol.Type) (enum)
- [`Agent.Skill`](https://docs.cloud.google.com/agent-registry/reference/agentregistryendpoint/rpc/google.cloud.agentregistry.v1#google.cloud.agentregistry.v1.Agent.Skill) (message)
- [`Endpoint`](https://docs.cloud.google.com/agent-registry/reference/agentregistryendpoint/rpc/google.cloud.agentregistry.v1#google.cloud.agentregistry.v1.Endpoint) (message)
- [`Interface`](https://docs.cloud.google.com/agent-registry/reference/agentregistryendpoint/rpc/google.cloud.agentregistry.v1#google.cloud.agentregistry.v1.Interface) (message)
- [`Interface.ProtocolBinding`](https://docs.cloud.google.com/agent-registry/reference/agentregistryendpoint/rpc/google.cloud.agentregistry.v1#google.cloud.agentregistry.v1.Interface.ProtocolBinding) (enum)
- [`McpServer`](https://docs.cloud.google.com/agent-registry/reference/agentregistryendpoint/rpc/google.cloud.agentregistry.v1#google.cloud.agentregistry.v1.McpServer) (message)
- [`McpServer.Tool`](https://docs.cloud.google.com/agent-registry/reference/agentregistryendpoint/rpc/google.cloud.agentregistry.v1#google.cloud.agentregistry.v1.McpServer.Tool) (message)
- [`McpServer.Tool.Annotations`](https://docs.cloud.google.com/agent-registry/reference/agentregistryendpoint/rpc/google.cloud.agentregistry.v1#google.cloud.agentregistry.v1.McpServer.Tool.Annotations) (message)

## Agent

Represents an Agent. "A2A" below refers to the Agent-to-Agent protocol.

<table>
<colgroup>
<col style="width: 50%" />
<col style="width: 50%" />
</colgroup>
<thead>
<tr class="header">
<th>Fields</th>
<th></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><code>name</code></td>
<td><p><code>string</code></p>
<p>Identifier. The resource name of an Agent. Format: <code>projects/{project}/locations/{location}/agents/{agent}</code> .</p></td>
</tr>
<tr class="even">
<td><code>agent_id</code></td>
<td><p><code>string</code></p>
<p>Output only. A stable, globally unique identifier for agents.</p></td>
</tr>
<tr class="odd">
<td><code>location</code></td>
<td><p><code>string</code></p>
<p>Output only. The location where agent is hosted. The value is defined by the hosting environment (i.e. cloud provider).</p></td>
</tr>
<tr class="even">
<td><code>display_name</code></td>
<td><p><code>string</code></p>
<p>Output only. The display name of the agent, often obtained from the A2A Agent Card.</p></td>
</tr>
<tr class="odd">
<td><code>description</code></td>
<td><p><code>string</code></p>
<p>Output only. The description of the Agent, often obtained from the A2A Agent Card. Empty if Agent Card has no description.</p></td>
</tr>
<tr class="even">
<td><code>version</code></td>
<td><p><code>string</code></p>
<p>Output only. The version of the Agent, often obtained from the A2A Agent Card. Empty if Agent Card has no version or agent is not an A2A Agent.</p></td>
</tr>
<tr class="odd">
<td><code>protocols[]</code></td>
<td><p><a href="https://docs.cloud.google.com/agent-registry/reference/agentregistryendpoint/rpc/google.cloud.agentregistry.v1#google.cloud.agentregistry.v1.Agent.Protocol"><code>Protocol</code></a></p>
<p>Output only. The connection details for the Agent.</p></td>
</tr>
<tr class="even">
<td><code>skills[]</code></td>
<td><p><a href="https://docs.cloud.google.com/agent-registry/reference/agentregistryendpoint/rpc/google.cloud.agentregistry.v1#google.cloud.agentregistry.v1.Agent.Skill"><code>Skill</code></a></p>
<p>Output only. Skills the agent possesses, often obtained from the A2A Agent Card.</p></td>
</tr>
<tr class="odd">
<td><code>uid</code></td>
<td><p><code>string</code></p>
<p>Output only. A universally unique identifier for the Agent.</p></td>
</tr>
<tr class="even">
<td><code>create_time</code></td>
<td><p><a href="https://protobuf.dev/reference/protobuf/google.protobuf/#timestamp"><code>Timestamp</code></a></p>
<p>Output only. Create time.</p></td>
</tr>
<tr class="odd">
<td><code>update_time</code></td>
<td><p><a href="https://protobuf.dev/reference/protobuf/google.protobuf/#timestamp"><code>Timestamp</code></a></p>
<p>Output only. Update time.</p></td>
</tr>
<tr class="even">
<td><code>attributes</code></td>
<td><p><code>map&lt;string, </code><a href="https://protobuf.dev/reference/protobuf/google.protobuf/#struct"><code>Struct</code></a><code> &gt;</code></p>
<p>Output only. Attributes of the Agent. Valid values:</p>
<ul>
<li><code>agentregistry.googleapis.com/system/Framework</code> : {"framework": "google-adk"} - the agent framework used to develop the Agent. Example values: "google-adk", "langchain", "custom".</li>
<li><code>agentregistry.googleapis.com/system/RuntimeIdentity</code> : {"principal": "principal://..."} - the runtime identity associated with the Agent.</li>
<li><code>agentregistry.googleapis.com/system/RuntimeReference</code> : {"uri": "//..."}</li>
<li>the URI of the underlying resource hosting the Agent, for example, the Reasoning Engine URI.</li>
</ul></td>
</tr>
<tr class="odd">
<td><code>card</code></td>
<td><p><a href="https://docs.cloud.google.com/agent-registry/reference/agentregistryendpoint/rpc/google.cloud.agentregistry.v1#google.cloud.agentregistry.v1.Agent.Card"><code>Card</code></a></p>
<p>Output only. Full Agent Card payload, when available.</p></td>
</tr>
</tbody>
</table>

## Card

Full Agent Card payload, often obtained from the A2A Agent Card.

| Fields    |                                                                                                                                                                                                             |
|-----------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `type`    | [`Type`](https://docs.cloud.google.com/agent-registry/reference/agentregistryendpoint/rpc/google.cloud.agentregistry.v1#google.cloud.agentregistry.v1.Agent.Card.Type) Output only. The type of agent card. |
| `content` | [`Struct`](https://protobuf.dev/reference/protobuf/google.protobuf/#struct) Output only. The content of the agent card.                                                                                     |

## Type

Represents the type of the agent card.

| Enums              |                                               |
|--------------------|-----------------------------------------------|
| `TYPE_UNSPECIFIED` | Unspecified type.                             |
| `A2A_AGENT_CARD`   | Indicates that the card is an A2A Agent Card. |

## Protocol

Represents the protocol of an Agent.

| Fields             |                                                                                                                                                                                                                          |
|--------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `type`             | [`Type`](https://docs.cloud.google.com/agent-registry/reference/agentregistryendpoint/rpc/google.cloud.agentregistry.v1#google.cloud.agentregistry.v1.Agent.Protocol.Type) Output only. The type of the protocol.        |
| `protocol_version` | `string` Output only. The version of the protocol, for example, the A2A Agent Card version.                                                                                                                              |
| `interfaces[]`     | [`Interface`](https://docs.cloud.google.com/agent-registry/reference/agentregistryendpoint/rpc/google.cloud.agentregistry.v1#google.cloud.agentregistry.v1.Interface) Output only. The connection details for the Agent. |

## Type

The type of the protocol.

| Enums              |                                                                       |
|--------------------|-----------------------------------------------------------------------|
| `TYPE_UNSPECIFIED` | Unspecified type.                                                     |
| `A2A_AGENT`        | The interfaces point to an A2A Agent following the A2A specification. |
| `CUSTOM`           | Agent does not follow any standard protocol.                          |

## Skill

Represents the skills of an Agent.

| Fields        |                                                                           |
|---------------|---------------------------------------------------------------------------|
| `id`          | `string` Output only. A unique identifier for the agent's skill.          |
| `name`        | `string` Output only. A human-readable name for the agent's skill.        |
| `description` | `string` Output only. A more detailed description of the skill.           |
| `tags[]`      | `string` Output only. Keywords describing the skill.                      |
| `examples[]`  | `string` Output only. Example prompts or scenarios this skill can handle. |

## Endpoint

Represents an Endpoint.

<table>
<colgroup>
<col style="width: 50%" />
<col style="width: 50%" />
</colgroup>
<thead>
<tr class="header">
<th>Fields</th>
<th></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><code>name</code></td>
<td><p><code>string</code></p>
<p>Identifier. The resource name of the Endpoint. Format: <code>projects/{project}/locations/{location}/endpoints/{endpoint}</code> .</p></td>
</tr>
<tr class="even">
<td><code>endpoint_id</code></td>
<td><p><code>string</code></p>
<p>Output only. A stable, globally unique identifier for Endpoint.</p></td>
</tr>
<tr class="odd">
<td><code>display_name</code></td>
<td><p><code>string</code></p>
<p>Output only. Display name for the Endpoint.</p></td>
</tr>
<tr class="even">
<td><code>description</code></td>
<td><p><code>string</code></p>
<p>Output only. Description of an Endpoint.</p></td>
</tr>
<tr class="odd">
<td><code>interfaces[]</code></td>
<td><p><a href="https://docs.cloud.google.com/agent-registry/reference/agentregistryendpoint/rpc/google.cloud.agentregistry.v1#google.cloud.agentregistry.v1.Interface"><code>Interface</code></a></p>
<p>Required. The connection details for the Endpoint.</p></td>
</tr>
<tr class="even">
<td><code>create_time</code></td>
<td><p><a href="https://protobuf.dev/reference/protobuf/google.protobuf/#timestamp"><code>Timestamp</code></a></p>
<p>Output only. Create time.</p></td>
</tr>
<tr class="odd">
<td><code>update_time</code></td>
<td><p><a href="https://protobuf.dev/reference/protobuf/google.protobuf/#timestamp"><code>Timestamp</code></a></p>
<p>Output only. Update time.</p></td>
</tr>
<tr class="even">
<td><code>attributes</code></td>
<td><p><code>map&lt;string, </code><a href="https://protobuf.dev/reference/protobuf/google.protobuf/#struct"><code>Struct</code></a><code> &gt;</code></p>
<p>Output only. Attributes of the Endpoint.</p>
<p>Valid values:</p>
<ul>
<li><code>agentregistry.googleapis.com/system/RuntimeReference</code> : {"uri": "//..."} - the URI of the underlying resource hosting the Endpoint, for example, the GKE Deployment.</li>
</ul></td>
</tr>
</tbody>
</table>

## Interface

Represents the connection details for an Agent or MCP Server.

| Fields             |                                                                                                                                                                                                                                              |
|--------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `url`              | `string` Required. The destination URL.                                                                                                                                                                                                      |
| `protocol_binding` | [`ProtocolBinding`](https://docs.cloud.google.com/agent-registry/reference/agentregistryendpoint/rpc/google.cloud.agentregistry.v1#google.cloud.agentregistry.v1.Interface.ProtocolBinding) Required. The protocol binding of the interface. |

## ProtocolBinding

The protocol binding of the interface.

| Enums                          |                                 |
|--------------------------------|---------------------------------|
| `PROTOCOL_BINDING_UNSPECIFIED` | Unspecified transport protocol. |
| `JSONRPC`                      | JSON-RPC specification.         |
| `GRPC`                         | gRPC specification.             |
| `HTTP_JSON`                    | HTTP+JSON specification.        |

## McpServer

Represents an MCP (Model Context Protocol) Server.

<table>
<colgroup>
<col style="width: 50%" />
<col style="width: 50%" />
</colgroup>
<thead>
<tr class="header">
<th>Fields</th>
<th></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><code>name</code></td>
<td><p><code>string</code></p>
<p>Identifier. The resource name of the MCP Server. Format: <code>projects/{project}/locations/{location}/mcpServers/{mcp_server}</code> .</p></td>
</tr>
<tr class="even">
<td><code>mcp_server_id</code></td>
<td><p><code>string</code></p>
<p>Output only. A stable, globally unique identifier for MCP Servers.</p></td>
</tr>
<tr class="odd">
<td><code>display_name</code></td>
<td><p><code>string</code></p>
<p>Output only. The display name of the MCP Server.</p></td>
</tr>
<tr class="even">
<td><code>description</code></td>
<td><p><code>string</code></p>
<p>Output only. The description of the MCP Server.</p></td>
</tr>
<tr class="odd">
<td><code>interfaces[]</code></td>
<td><p><a href="https://docs.cloud.google.com/agent-registry/reference/agentregistryendpoint/rpc/google.cloud.agentregistry.v1#google.cloud.agentregistry.v1.Interface"><code>Interface</code></a></p>
<p>Output only. The connection details for the MCP Server.</p></td>
</tr>
<tr class="even">
<td><code>tools[]</code></td>
<td><p><a href="https://docs.cloud.google.com/agent-registry/reference/agentregistryendpoint/rpc/google.cloud.agentregistry.v1#google.cloud.agentregistry.v1.McpServer.Tool"><code>Tool</code></a></p>
<p>Output only. Tools provided by the MCP Server.</p></td>
</tr>
<tr class="odd">
<td><code>create_time</code></td>
<td><p><a href="https://protobuf.dev/reference/protobuf/google.protobuf/#timestamp"><code>Timestamp</code></a></p>
<p>Output only. Create time.</p></td>
</tr>
<tr class="even">
<td><code>update_time</code></td>
<td><p><a href="https://protobuf.dev/reference/protobuf/google.protobuf/#timestamp"><code>Timestamp</code></a></p>
<p>Output only. Update time.</p></td>
</tr>
<tr class="odd">
<td><code>attributes</code></td>
<td><p><code>map&lt;string, </code><a href="https://protobuf.dev/reference/protobuf/google.protobuf/#struct"><code>Struct</code></a><code> &gt;</code></p>
<p>Output only. Attributes of the MCP Server. Valid values:</p>
<ul>
<li><code>agentregistry.googleapis.com/system/RuntimeIdentity</code> : {"principal": "principal://..."} - the runtime identity associated with the MCP Server.</li>
<li><code>agentregistry.googleapis.com/system/RuntimeReference</code> : {"uri": "//..."}</li>
<li>the URI of the underlying resource hosting the MCP Server, for example, the GKE Deployment.</li>
</ul></td>
</tr>
</tbody>
</table>

## Tool

Represents a single tool provided by an MCP Server.

| Fields        |                                                                                                                                                                                                                                             |
|---------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `name`        | `string` Output only. Human-readable name of the tool.                                                                                                                                                                                      |
| `description` | `string` Output only. Description of what the tool does.                                                                                                                                                                                    |
| `annotations` | [`Annotations`](https://docs.cloud.google.com/agent-registry/reference/agentregistryendpoint/rpc/google.cloud.agentregistry.v1#google.cloud.agentregistry.v1.McpServer.Tool.Annotations) Output only. Annotations associated with the tool. |
| `meta`        | [`Struct`](https://protobuf.dev/reference/protobuf/google.protobuf/#struct) Output only. Protocol-level tool metadata conforming to MCP \_meta specification. Output only.                                                                  |

## Annotations

Annotations describing the characteristics and behavior of a tool or operation.

| Fields             |                                                                                                                                                                                                                                                               |
|--------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `title`            | `string` Output only. A human-readable title for the tool.                                                                                                                                                                                                    |
| `destructive_hint` | `bool` Output only. If true, the tool may perform destructive updates to its environment. If false, the tool performs only additive updates. NOTE: This property is meaningful only when `read_only_hint == false` Default: true                              |
| `idempotent_hint`  | `bool` Output only. If true, calling the tool repeatedly with the same arguments will have no additional effect on its environment. NOTE: This property is meaningful only when `read_only_hint == false` Default: false                                      |
| `open_world_hint`  | `bool` Output only. If true, this tool may interact with an "open world" of external entities. If false, the tool's domain of interaction is closed. For example, the world of a web search tool is open, whereas that of a memory tool is not. Default: true |
| `read_only_hint`   | `bool` Output only. If true, the tool does not modify its environment. Default: false                                                                                                                                                                         |
