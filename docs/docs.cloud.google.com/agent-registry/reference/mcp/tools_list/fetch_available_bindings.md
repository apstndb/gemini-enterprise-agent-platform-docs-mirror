---
name: documents/docs.cloud.google.com/agent-registry/reference/mcp/tools_list/fetch_available_bindings
uri: https://docs.cloud.google.com/agent-registry/reference/mcp/tools_list/fetch_available_bindings
title: 'MCP Tools Reference: agentregistry.googleapis.com'
description: A centralized catalog for discovering and registering agents and MCP servers.
data_source: docs.cloud.google.com
---

## Tool: `fetch_available_bindings`

Fetch available bindings for a given source resource.

The following code sample shows how to use `curl` to call the `fetch_available_bindings` MCP tool.

**Curl Request**

```bash
curl --location 'https://agentregistry.googleapis.com/mcp' \
--header 'content-type: application/json' \
--header 'accept: application/json, text/event-stream' \
--data '{
  "method": "tools/call",
  "params": {
    "name": "fetch_available_bindings",
    "arguments": {
      // Provide these details according to the MCP tool specification.
    }
  },
  "jsonrpc": "2.0",
  "id": 1
}'
```

## Input Schema

Message for fetching available Bindings.

### FetchAvailableBindingsRequest

**JSON representation**

```
{
  "parent": string,
  "pageSize": integer,
  "pageToken": string,

  // Union field source can be only one of the following:
  "sourceIdentifier": string
  // End of list of possible types for union field source.

  // Union field target can be only one of the following:
  "targetIdentifier": string
  // End of list of possible types for union field target.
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
<td><code>parent</code></td>
<td><p><code>string</code></p>
<p>Required. The parent, in the format <code>projects/{project}/locations/{location}</code> .</p></td>
</tr>
<tr class="even">
<td><code>pageSize</code></td>
<td><p><code>integer</code></p>
<p>Optional. Requested page size. Server may return fewer items than requested. Page size is 500 if unspecified and is capped at <code>500</code> even if a larger value is given.</p></td>
</tr>
<tr class="odd">
<td><code>pageToken</code></td>
<td><p><code>string</code></p>
<p>Optional. A token identifying a page of results the server should return.</p></td>
</tr>
<tr class="even">
<td>Union field <code>source</code> . Required. The reference of the source Agent Registry resource. <code>source</code> can be only one of the following:</td>
<td></td>
</tr>
<tr class="odd">
<td><code>sourceIdentifier</code></td>
<td><p><code>string</code></p>
<p>The identifier of the source Agent. Format:</p>
<ul>
<li><code>urn:agent:{publisher}:{namespace}:{name}</code></li>
</ul></td>
</tr>
<tr class="even">
<td></td>
<td></td>
</tr>
<tr class="odd">
<td>Union field <code>target</code> . The reference of the target Agent Registry resource. <code>target</code> can be only one of the following:</td>
<td></td>
</tr>
<tr class="even">
<td><code>targetIdentifier</code></td>
<td><p><code>string</code></p>
<p>Optional. The identifier of the target Agent, MCP Server, or Endpoint. Format:</p>
<ul>
<li><code>urn:agent:{publisher}:{namespace}:{name}</code></li>
<li><code>urn:mcp:{publisher}:{namespace}:{name}</code></li>
<li><code>urn:endpoint:{publisher}:{namespace}:{name}</code></li>
</ul></td>
</tr>
<tr class="odd">
<td></td>
<td></td>
</tr>
</tbody>
</table>

## Output Schema

Message for response to fetching available Bindings.

### FetchAvailableBindingsResponse

**JSON representation**

```
{
  "bindings": [
    {
      object (Binding)
    }
  ],
  "nextPageToken": string
}
```

| Fields          |                                                                                                                                                             |
|-----------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `bindings[]`    | `object ( `[`Binding`](https://docs.cloud.google.com/agent-registry/reference/mcp/tools_list/list_bindings#Output.Schema.Binding)` )` The list of Bindings. |
| `nextPageToken` | `string` A token identifying a page of results the server should return.                                                                                    |

### Binding

**JSON representation**

```
{
  "name": string,
  "displayName": string,
  "description": string,
  "source": {
    object (Source)
  },
  "target": {
    object (Target)
  },
  "createTime": string,
  "updateTime": string,

  // Union field binding can be only one of the following:
  "authProviderBinding": {
    object (AuthProviderBinding)
  }
  // End of list of possible types for union field binding.
}
```

| Fields                                                                                                 |                                                                                                                                                                                                                                                                                                                                                                                                                                  |
|--------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `name`                                                                                                 | `string` Required. Identifier. The resource name of the Binding. Format: `projects/{project}/locations/{location}/bindings/{binding}` .                                                                                                                                                                                                                                                                                          |
| `displayName`                                                                                          | `string` Optional. User-defined display name for the Binding. Can have a maximum length of `63` characters.                                                                                                                                                                                                                                                                                                                      |
| `description`                                                                                          | `string` Optional. User-defined description of a Binding. Can have a maximum length of `2048` characters.                                                                                                                                                                                                                                                                                                                        |
| `source`                                                                                               | `object ( `[`Source`](https://docs.cloud.google.com/agent-registry/reference/mcp/tools_list/list_bindings#Output.Schema.Source)` )` Optional. The source Agent of the Binding.                                                                                                                                                                                                                                                   |
| `target`                                                                                               | `object ( `[`Target`](https://docs.cloud.google.com/agent-registry/reference/mcp/tools_list/list_bindings#Output.Schema.Target)` )` Required. The target Agent Registry Resource of the Binding.                                                                                                                                                                                                                                 |
| `createTime`                                                                                           | `string ( `[`Timestamp`](https://protobuf.dev/reference/protobuf/google.protobuf/#timestamp)` format)` Output only. Timestamp when this binding was created. Uses RFC 3339, where generated output will always be Z-normalized and use 0, 3, 6 or 9 fractional digits. Offsets other than "Z" are also accepted. Examples: `"2014-10-02T15:01:23Z"` , `"2014-10-02T15:01:23.045123456Z"` or `"2014-10-02T15:01:23+05:30"` .      |
| `updateTime`                                                                                           | `string ( `[`Timestamp`](https://protobuf.dev/reference/protobuf/google.protobuf/#timestamp)` format)` Output only. Timestamp when this binding was last updated. Uses RFC 3339, where generated output will always be Z-normalized and use 0, 3, 6 or 9 fractional digits. Offsets other than "Z" are also accepted. Examples: `"2014-10-02T15:01:23Z"` , `"2014-10-02T15:01:23.045123456Z"` or `"2014-10-02T15:01:23+05:30"` . |
| Union field `binding` . The configuration for the Binding. `binding` can be only one of the following: |                                                                                                                                                                                                                                                                                                                                                                                                                                  |
| `authProviderBinding`                                                                                  | `object ( `[`AuthProviderBinding`](https://docs.cloud.google.com/agent-registry/reference/mcp/tools_list/list_bindings#Output.Schema.AuthProviderBinding)` )` The binding for AuthProvider.                                                                                                                                                                                                                                      |
|                                                                                                        |                                                                                                                                                                                                                                                                                                                                                                                                                                  |

### AuthProviderBinding

**JSON representation**

```
{
  "authProvider": string,
  "scopes": [
    string
  ],
  "continueUri": string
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
<td><code>authProvider</code></td>
<td><p><code>string</code></p>
<p>Required. The resource name of the target AuthProvider. Format:</p>
<ul>
<li><code>projects/{project}/locations/{location}/authProviders/{auth_provider}</code></li>
</ul></td>
</tr>
<tr class="even">
<td><code>scopes[]</code></td>
<td><p><code>string</code></p>
<p>Optional. The list of OAuth2 scopes of the AuthProvider.</p></td>
</tr>
<tr class="odd">
<td><code>continueUri</code></td>
<td><p><code>string</code></p>
<p>Optional. The continue URI of the AuthProvider. The URI is used to reauthenticate the user and finalize the managed OAuth flow.</p></td>
</tr>
</tbody>
</table>

### Source

**JSON representation**

```
{

  // Union field source_type can be only one of the following:
  "identifier": string
  // End of list of possible types for union field source_type.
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
<td>Union field <code>source_type</code> . The type of the source, currently only supports Agents. Potential future fields include 'tag', etc. <code>source_type</code> can be only one of the following:</td>
<td></td>
</tr>
<tr class="even">
<td><code>identifier</code></td>
<td><p><code>string</code></p>
<p>The identifier of the source Agent. Format:</p>
<ul>
<li><code>urn:agent:{publisher}:{namespace}:{name}</code></li>
</ul></td>
</tr>
<tr class="odd">
<td></td>
<td></td>
</tr>
</tbody>
</table>

### Target

**JSON representation**

```
{

  // Union field target_type can be only one of the following:
  "identifier": string
  // End of list of possible types for union field target_type.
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
<td>Union field <code>target_type</code> . The type of the target, currently only supports an AgentRegistry Resource. Potential future fields include 'tag', etc. <code>target_type</code> can be only one of the following:</td>
<td></td>
</tr>
<tr class="even">
<td><code>identifier</code></td>
<td><p><code>string</code></p>
<p>The identifier of the target Agent, MCP Server, or Endpoint. Format:</p>
<ul>
<li><code>urn:agent:{publisher}:{namespace}:{name}</code></li>
<li><code>urn:mcp:{publisher}:{namespace}:{name}</code></li>
<li><code>urn:endpoint:{publisher}:{namespace}:{name}</code></li>
</ul></td>
</tr>
<tr class="odd">
<td></td>
<td></td>
</tr>
</tbody>
</table>

### Timestamp

**JSON representation**

```
{
  "seconds": string,
  "nanos": integer
}
```

| Fields    |                                                                                                                                                                                                                                                                                                                      |
|-----------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `seconds` | `string ( `[`int64`](https://developers.google.com/discovery/v1/type-format)` format)` Represents seconds of UTC time since Unix epoch 1970-01-01T00:00:00Z. Must be between -62135596800 and 253402300799 inclusive (which corresponds to 0001-01-01T00:00:00Z to 9999-12-31T23:59:59Z).                            |
| `nanos`   | `integer` Non-negative fractions of a second at nanosecond resolution. This field is the nanosecond portion of the duration, not an alternative to seconds. Negative second values with fractions must still have non-negative nanos values that count forward in time. Must be between 0 and 999,999,999 inclusive. |

### Tool Annotations

[Tool annotations](https://modelcontextprotocol.io/specification/latest/schema#toolannotations) are sent to MCP clients to describe the basic risk of a given tool. Most clients treat these hints as untrusted, but they can be used to decide when a confirmation prompt might be sent to a user.

Along with the title string, the following boolean hints are defined as follows:

- `readOnlyHint` : If true, the tool doesn't modify its environment. Default: false.
- `destructiveHint` : If true, then the tool can perform destructive actions. If false, then the tool can only perform additive actions. Default: true.
- `idempotentHint` : If true, then calling the tool repeatedly with the same arguments will have no additional effect on its environment. Default: false.
- `openWorldHint` : If true, then the tool can interact with an 'open world' of external entities. If false, then the tool can only interact with internal entities. For example, a web search tool would be open world, while a memory tool would not be open world.

Destructive Hint: ❌ \| Idempotent Hint: ✅ \| Read Only Hint: ✅ \| Open World Hint: ❌
