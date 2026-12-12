---
name: documents/docs.cloud.google.com/agent-registry/reference/rest/v1alpha/projects.locations.services
uri: https://docs.cloud.google.com/agent-registry/reference/rest/v1alpha/projects.locations.services
title: 'REST Resource: projects.locations.services'
description: A centralized catalog for discovering and registering agents and MCP servers.
data_source: docs.cloud.google.com
---

- [Resource: Service](https://docs.cloud.google.com/agent-registry/reference/rest/v1alpha/projects.locations.services#Service)
  - [JSON representation](https://docs.cloud.google.com/agent-registry/reference/rest/v1alpha/projects.locations.services#Service.SCHEMA_REPRESENTATION)
- [AgentSpec](https://docs.cloud.google.com/agent-registry/reference/rest/v1alpha/projects.locations.services#AgentSpec)
  - [JSON representation](https://docs.cloud.google.com/agent-registry/reference/rest/v1alpha/projects.locations.services#AgentSpec.SCHEMA_REPRESENTATION)
- [Type](https://docs.cloud.google.com/agent-registry/reference/rest/v1alpha/projects.locations.services#Type)
- [McpServerSpec](https://docs.cloud.google.com/agent-registry/reference/rest/v1alpha/projects.locations.services#McpServerSpec)
  - [JSON representation](https://docs.cloud.google.com/agent-registry/reference/rest/v1alpha/projects.locations.services#McpServerSpec.SCHEMA_REPRESENTATION)
- [Type](https://docs.cloud.google.com/agent-registry/reference/rest/v1alpha/projects.locations.services#Type_1)
- [EndpointSpec](https://docs.cloud.google.com/agent-registry/reference/rest/v1alpha/projects.locations.services#EndpointSpec)
  - [JSON representation](https://docs.cloud.google.com/agent-registry/reference/rest/v1alpha/projects.locations.services#EndpointSpec.SCHEMA_REPRESENTATION)
- [Type](https://docs.cloud.google.com/agent-registry/reference/rest/v1alpha/projects.locations.services#Type_2)
- [Methods](https://docs.cloud.google.com/agent-registry/reference/rest/v1alpha/projects.locations.services#METHODS_SUMMARY)

## Resource: Service

Represents a user-defined Service.

**JSON representation**

```
{
  "name": string,
  "displayName": string,
  "description": string,
  "interfaces": [
    {
      object (Interface)
    }
  ],
  "registryResource": string,
  "createTime": string,
  "updateTime": string,

  // The following is a list of mutually exclusive fields. At most one of the
  // fields will be set in a response:
  "agentSpec": {
    object (AgentSpec)
  },
  "mcpServerSpec": {
    object (McpServerSpec)
  },
  "endpointSpec": {
    object (EndpointSpec)
  }
  // End of mutually exclusive fields.
}
```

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
<p>Identifier. The resource name of the Service. Format: <code>projects/{project}/locations/{location}/services/{service}</code> .</p></td>
</tr>
<tr class="even">
<td><code>displayName</code></td>
<td><p><code>string</code></p>
<p>Optional. User-defined display name for the Service. Can have a maximum length of <code>63</code> characters.</p></td>
</tr>
<tr class="odd">
<td><code>description</code></td>
<td><p><code>string</code></p>
<p>Optional. User-defined description of an Service. Can have a maximum length of <code>2048</code> characters.</p></td>
</tr>
<tr class="even">
<td><code>interfaces[]</code></td>
<td><p><code>object ( </code><a href="https://docs.cloud.google.com/agent-registry/reference/rest/v1alpha/Interface"><code>Interface</code></a><code> )</code></p>
<p>Optional. The connection details for the Service.</p></td>
</tr>
<tr class="odd">
<td><code>registryResource</code></td>
<td><p><code>string</code></p>
<p>Output only. The resource name of the resulting Agent, MCP Server, or Endpoint. Format:</p>
<ul>
<li><code>projects/{project}/locations/{location}/mcpServers/{mcpServer}</code></li>
<li><code>projects/{project}/locations/{location}/agents/{agent}</code></li>
<li><code>projects/{project}/locations/{location}/endpoints/{endpoint}</code></li>
</ul></td>
</tr>
<tr class="even">
<td><code>createTime</code></td>
<td><p><code>string ( </code><a href="https://protobuf.dev/reference/protobuf/google.protobuf/#timestamp"><code>Timestamp</code></a><code> format)</code></p>
<p>Output only. Create time.</p>
<p>Uses RFC 3339, where generated output will always be Z-normalized and use 0, 3, 6 or 9 fractional digits. Offsets other than "Z" are also accepted. Examples: <code>"2014-10-02T15:01:23Z"</code> , <code>"2014-10-02T15:01:23.045123456Z"</code> or <code>"2014-10-02T15:01:23+05:30"</code> .</p></td>
</tr>
<tr class="odd">
<td><code>updateTime</code></td>
<td><p><code>string ( </code><a href="https://protobuf.dev/reference/protobuf/google.protobuf/#timestamp"><code>Timestamp</code></a><code> format)</code></p>
<p>Output only. Update time.</p>
<p>Uses RFC 3339, where generated output will always be Z-normalized and use 0, 3, 6 or 9 fractional digits. Offsets other than "Z" are also accepted. Examples: <code>"2014-10-02T15:01:23Z"</code> , <code>"2014-10-02T15:01:23.045123456Z"</code> or <code>"2014-10-02T15:01:23+05:30"</code> .</p></td>
</tr>
<tr class="even">
<td>The spec of the service. At least one of the specs must be set. The following is a list of mutually exclusive fields. At most one of the fields will be set in a response:</td>
<td></td>
</tr>
<tr class="odd">
<td><code>agentSpec</code></td>
<td><p><code>object ( </code><a href="https://docs.cloud.google.com/agent-registry/reference/rest/v1alpha/projects.locations.services#AgentSpec"><code>AgentSpec</code></a><code> )</code></p>
<p>Optional. The spec of the Agent. When <code>agentSpec</code> is set, the type of the service is Agent.</p></td>
</tr>
<tr class="even">
<td><code>mcpServerSpec</code></td>
<td><p><code>object ( </code><a href="https://docs.cloud.google.com/agent-registry/reference/rest/v1alpha/projects.locations.services#McpServerSpec"><code>McpServerSpec</code></a><code> )</code></p>
<p>Optional. The spec of the MCP Server. When <code>mcpServerSpec</code> is set, the type of the service is MCP Server.</p></td>
</tr>
<tr class="odd">
<td><code>endpointSpec</code></td>
<td><p><code>object ( </code><a href="https://docs.cloud.google.com/agent-registry/reference/rest/v1alpha/projects.locations.services#EndpointSpec"><code>EndpointSpec</code></a><code> )</code></p>
<p>Optional. The spec of the Endpoint. When <code>endpointSpec</code> is set, the type of the service is Endpoint.</p></td>
</tr>
<tr class="even">
<td>End of mutually exclusive fields.</td>
<td></td>
</tr>
</tbody>
</table>

## AgentSpec

The spec of the agent.

**JSON representation**

```
{
  "type": enum (Type),
  "content": {
    object
  }
}
```

| Fields    |                                                                                                                                                                                                                                                                           |
|-----------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `type`    | `enum ( `[`Type`](https://docs.cloud.google.com/agent-registry/reference/rest/v1alpha/projects.locations.services#Type)` )` Required. Immutable. The type of the agent spec content.                                                                                      |
| `content` | `object ( `[`Struct`](https://protobuf.dev/reference/protobuf/google.protobuf/#struct)` format)` Optional. The content of the Agent spec in the JSON format. This payload is validated against the schema for the specified type. The content size is limited to `10KB` . |

## Type

The type of the agent spec.

| Enums              |                                                                                                         |
|--------------------|---------------------------------------------------------------------------------------------------------|
| `TYPE_UNSPECIFIED` | Unspecified type.                                                                                       |
| `NO_SPEC`          | There is no spec for the Agent. The `content` field must be empty.                                      |
| `A2A_AGENT_CARD`   | The content is an A2A Agent Card following the A2A specification. The `interfaces` field must be empty. |

## McpServerSpec

The spec of the MCP Server.

**JSON representation**

```
{
  "type": enum (Type),
  "content": {
    object
  }
}
```

| Fields    |                                                                                                                                                                                                                                                             |
|-----------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `type`    | `enum ( `[`Type`](https://docs.cloud.google.com/agent-registry/reference/rest/v1alpha/projects.locations.services#Type_1)` )` Required. Immutable. The type of the MCP Server spec content.                                                                 |
| `content` | `object ( `[`Struct`](https://protobuf.dev/reference/protobuf/google.protobuf/#struct)` format)` Optional. The content of the MCP Server spec. This payload is validated against the schema for the specified type. The content size is limited to `10KB` . |

## Type

The type of the MCP Server spec. Additional values may be added in the future.

| Enums              |                                                                                                                           |
|--------------------|---------------------------------------------------------------------------------------------------------------------------|
| `TYPE_UNSPECIFIED` | Unspecified type.                                                                                                         |
| `NO_SPEC`          | There is no spec for the MCP Server. The `content` field must be empty.                                                   |
| `TOOL_SPEC`        | The content is a MCP Tool Spec following the One MCP specification. The payload is the same as the `tools/list` response. |

## EndpointSpec

The spec of the endpoint.

**JSON representation**

```
{
  "type": enum (Type),
  "content": {
    object
  }
}
```

| Fields    |                                                                                                                                                                                           |
|-----------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `type`    | `enum ( `[`Type`](https://docs.cloud.google.com/agent-registry/reference/rest/v1alpha/projects.locations.services#Type_2)` )` Required. Immutable. The type of the endpoint spec content. |
| `content` | `object ( `[`Struct`](https://protobuf.dev/reference/protobuf/google.protobuf/#struct)` format)` Optional. The content of the endpoint spec. Reserved for future use.                     |

## Type

The type of the endpoint spec. Additional values may be added in the future.

| Enums              |                                                                       |
|--------------------|-----------------------------------------------------------------------|
| `TYPE_UNSPECIFIED` | Unspecified type.                                                     |
| `NO_SPEC`          | There is no spec for the Endpoint. The `content` field must be empty. |

| Methods                                                                                                            |                                                        |
|--------------------------------------------------------------------------------------------------------------------|--------------------------------------------------------|
| [`create`](https://docs.cloud.google.com/agent-registry/reference/rest/v1alpha/projects.locations.services/create) | Creates a new Service in a given project and location. |
| [`delete`](https://docs.cloud.google.com/agent-registry/reference/rest/v1alpha/projects.locations.services/delete) | Deletes a single Service.                              |
| [`get`](https://docs.cloud.google.com/agent-registry/reference/rest/v1alpha/projects.locations.services/get)       | Gets details of a single Service.                      |
| [`list`](https://docs.cloud.google.com/agent-registry/reference/rest/v1alpha/projects.locations.services/list)     | Lists Services in a given project and location.        |
| [`patch`](https://docs.cloud.google.com/agent-registry/reference/rest/v1alpha/projects.locations.services/patch)   | Updates the parameters of a single Service.            |
