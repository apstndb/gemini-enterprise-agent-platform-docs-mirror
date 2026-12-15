---
name: documents/docs.cloud.google.com/agent-registry/reference/mcp/tools_list/search_mcp_servers
uri: https://docs.cloud.google.com/agent-registry/reference/mcp/tools_list/search_mcp_servers
title: 'MCP Tools Reference: agentregistry.googleapis.com'
description: A centralized catalog for discovering and registering agents and MCP servers.
data_source: docs.cloud.google.com
---

## Tool: `search_mcp_servers`

Perform a keyword or prefix search to discover MCP servers. Use this to find servers based on the specific tools they offer, their descriptions, or natural language queries.

The following code sample shows how to use `curl` to call the `search_mcp_servers` MCP tool.

**Curl Request**

```bash
curl --location 'https://agentregistry.googleapis.com/mcp' \
--header 'content-type: application/json' \
--header 'accept: application/json, text/event-stream' \
--data '{
  "method": "tools/call",
  "params": {
    "name": "search_mcp_servers",
    "arguments": {
      // Provide these details according to the MCP tool specification.
    }
  },
  "jsonrpc": "2.0",
  "id": 1
}'
```

## Input Schema

Message for searching MCP Servers

### SearchMcpServersRequest

**JSON representation**

```
{
  "parent": string,
  "searchString": string,
  "pageSize": integer,
  "pageToken": string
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
<p>Required. Parent value for SearchMcpServersRequest. Format: <code>projects/{project}/locations/{location}</code> .</p></td>
</tr>
<tr class="even">
<td><code>searchString</code></td>
<td><p><code>string</code></p>
<p>Optional. Search criteria used to select the MCP Servers to return. If no search criteria is specified then all accessible MCP Servers will be returned.</p>
<p>Search expressions can be used to restrict results based upon searchable fields, where the operators can be used along with the suffix wildcard symbol <code>*</code> . See <a href="https://docs.cloud.google.com/agent-registry/search-agents-and-tools">instructions</a> for more details.</p>
<p>Allowed operators: <code>=</code> , <code>:</code> , <code>NOT</code> , <code>AND</code> , <code>OR</code> , and <code>()</code> .</p>
<p>Searchable fields:</p>
<table>
<thead>
<tr class="header">
<th>Field</th>
<th><code>=</code></th>
<th><code>:</code></th>
<th><code>*</code></th>
<th>Keyword Search</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>mcpServerId</td>
<td>Yes</td>
<td>Yes</td>
<td>Yes</td>
<td>Included</td>
</tr>
<tr class="even">
<td>name</td>
<td>No</td>
<td>Yes</td>
<td>Yes</td>
<td>Included</td>
</tr>
<tr class="odd">
<td>displayName</td>
<td>No</td>
<td>Yes</td>
<td>Yes</td>
<td>Included</td>
</tr>
</tbody>
</table>
<p>Examples:</p>
<ul>
<li><code>mcpServerId="urn:mcp:projects-123:projects:123:locations:us-central1:agentregistry:services:service-id"</code> to find the MCP Server with the specified MCP Server ID.</li>
<li><code>name:important</code> to find MCP Servers whose name contains <code>important</code> as a word.</li>
<li><code>displayName:works*</code> to find MCP Servers whose display name contains words that start with <code>works</code> .</li>
<li><code>planner OR booking</code> to find MCP Servers whose metadata contains the words <code>planner</code> or <code>booking</code> .</li>
<li><code>mcpServerId:service-id AND (displayName:planner OR displayName:booking)</code> to find MCP Servers whose MCP Server ID contains <code>service-id</code> and whose display name contains <code>planner</code> or <code>booking</code> .</li>
</ul></td>
</tr>
<tr class="odd">
<td><code>pageSize</code></td>
<td><p><code>integer</code></p>
<p>Optional. The maximum number of search results to return per page. The page size is capped at <code>100</code> , even if a larger value is specified. A negative value will result in an <code>INVALID_ARGUMENT</code> error. If unspecified or set to <code>0</code> , a default value of <code>20</code> will be used. The server may return fewer results than requested.</p></td>
</tr>
<tr class="even">
<td><code>pageToken</code></td>
<td><p><code>string</code></p>
<p>Optional. If present, retrieve the next batch of results from the preceding call to this method. <code>page_token</code> must be the value of <code>next_page_token</code> from the previous response. The values of all other method parameters, must be identical to those in the previous call.</p></td>
</tr>
</tbody>
</table>

## Output Schema

Message for response to searching MCP Servers

### SearchMcpServersResponse

**JSON representation**

```
{
  "mcpServers": [
    {
      object (McpServer)
    }
  ],
  "nextPageToken": string
}
```

| Fields          |                                                                                                                                                                                                                             |
|-----------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `mcpServers[]`  | `object ( `[`McpServer`](https://docs.cloud.google.com/agent-registry/reference/mcp/tools_list/list_mcp_servers#Output.Schema.McpServer)` )` A list of McpServers that match the `search_string` .                          |
| `nextPageToken` | `string` If there are more results than those appearing in this response, then `next_page_token` is included. To get the next set of results, call this method again using the value of `next_page_token` as `page_token` . |

### McpServer

**JSON representation**

```
{
  "name": string,
  "mcpServerId": string,
  "displayName": string,
  "description": string,
  "interfaces": [
    {
      object (Interface)
    }
  ],
  "tools": [
    {
      object (Tool)
    }
  ],
  "createTime": string,
  "updateTime": string,
  "attributes": {
    string: {
      object
    },
    ...
  }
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
<p>Identifier. The resource name of the MCP Server. Format: <code>projects/{project}/locations/{location}/mcpServers/{mcp_server}</code> .</p></td>
</tr>
<tr class="even">
<td><code>mcpServerId</code></td>
<td><p><code>string</code></p>
<p>Output only. A stable, globally unique identifier for MCP Servers.</p></td>
</tr>
<tr class="odd">
<td><code>displayName</code></td>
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
<td><p><code>object ( </code><a href="https://docs.cloud.google.com/agent-registry/reference/mcp/tools_list/list_agents#Output.Schema.Interface"><code>Interface</code></a><code> )</code></p>
<p>Output only. The connection details for the MCP Server.</p></td>
</tr>
<tr class="even">
<td><code>tools[]</code></td>
<td><p><code>object ( </code><a href="https://docs.cloud.google.com/agent-registry/reference/mcp/tools_list/list_mcp_servers#Output.Schema.Tool"><code>Tool</code></a><code> )</code></p>
<p>Output only. Tools provided by the MCP Server.</p></td>
</tr>
<tr class="odd">
<td><code>createTime</code></td>
<td><p><code>string ( </code><a href="https://protobuf.dev/reference/protobuf/google.protobuf/#timestamp"><code>Timestamp</code></a><code> format)</code></p>
<p>Output only. Create time.</p>
<p>Uses RFC 3339, where generated output will always be Z-normalized and use 0, 3, 6 or 9 fractional digits. Offsets other than "Z" are also accepted. Examples: <code>"2014-10-02T15:01:23Z"</code> , <code>"2014-10-02T15:01:23.045123456Z"</code> or <code>"2014-10-02T15:01:23+05:30"</code> .</p></td>
</tr>
<tr class="even">
<td><code>updateTime</code></td>
<td><p><code>string ( </code><a href="https://protobuf.dev/reference/protobuf/google.protobuf/#timestamp"><code>Timestamp</code></a><code> format)</code></p>
<p>Output only. Update time.</p>
<p>Uses RFC 3339, where generated output will always be Z-normalized and use 0, 3, 6 or 9 fractional digits. Offsets other than "Z" are also accepted. Examples: <code>"2014-10-02T15:01:23Z"</code> , <code>"2014-10-02T15:01:23.045123456Z"</code> or <code>"2014-10-02T15:01:23+05:30"</code> .</p></td>
</tr>
<tr class="odd">
<td><code>attributes</code></td>
<td><p><code>map (key: string, value: object ( </code><a href="https://protobuf.dev/reference/protobuf/google.protobuf/#struct"><code>Struct</code></a><code> format))</code></p>
<p>Output only. Attributes of the MCP Server. Valid values:</p>
<ul>
<li><code>agentregistry.googleapis.com/system/RuntimeIdentity</code> : {"principal": "principal://..."} - the runtime identity associated with the MCP Server.</li>
<li><code>agentregistry.googleapis.com/system/RuntimeReference</code> : {"uri": "//..."}</li>
<li>the URI of the underlying resource hosting the MCP Server, for example, the GKE Deployment.</li>
</ul>
<p>An object containing a list of <code>"key": value</code> pairs. Example: <code>{ "name": "wrench", "mass": "1.3kg", "count": "3" }</code> .</p></td>
</tr>
</tbody>
</table>

### Interface

**JSON representation**

```
{
  "url": string,
  "protocolBinding": enum (ProtocolBinding)
}
```

| Fields            |                                                                                                                                                                                                    |
|-------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `url`             | `string` Required. The destination URL.                                                                                                                                                            |
| `protocolBinding` | `enum ( `[`ProtocolBinding`](https://docs.cloud.google.com/agent-registry/reference/mcp/tools_list/list_agents#Output.Schema.ProtocolBinding)` )` Required. The protocol binding of the interface. |

### Tool

**JSON representation**

```
{
  "name": string,
  "description": string,
  "annotations": {
    object (Annotations)
  },
  "_meta": {
    object
  }
}
```

| Fields        |                                                                                                                                                                                                     |
|---------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `name`        | `string` Output only. Human-readable name of the tool.                                                                                                                                              |
| `description` | `string` Output only. Description of what the tool does.                                                                                                                                            |
| `annotations` | `object ( `[`Annotations`](https://docs.cloud.google.com/agent-registry/reference/mcp/tools_list/list_mcp_servers#Output.Schema.Annotations)` )` Output only. Annotations associated with the tool. |
| `_meta`       | `object ( `[`Struct`](https://protobuf.dev/reference/protobuf/google.protobuf/#struct)` format)` Output only. Protocol-level tool metadata conforming to MCP \_meta specification. Output only.     |

### Annotations

**JSON representation**

```
{
  "title": string,
  "destructiveHint": boolean,
  "idempotentHint": boolean,
  "openWorldHint": boolean,
  "readOnlyHint": boolean
}
```

| Fields            |                                                                                                                                                                                                                                                                  |
|-------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `title`           | `string` Output only. A human-readable title for the tool.                                                                                                                                                                                                       |
| `destructiveHint` | `boolean` Output only. If true, the tool may perform destructive updates to its environment. If false, the tool performs only additive updates. NOTE: This property is meaningful only when `read_only_hint == false` Default: true                              |
| `idempotentHint`  | `boolean` Output only. If true, calling the tool repeatedly with the same arguments will have no additional effect on its environment. NOTE: This property is meaningful only when `read_only_hint == false` Default: false                                      |
| `openWorldHint`   | `boolean` Output only. If true, this tool may interact with an "open world" of external entities. If false, the tool's domain of interaction is closed. For example, the world of a web search tool is open, whereas that of a memory tool is not. Default: true |
| `readOnlyHint`    | `boolean` Output only. If true, the tool does not modify its environment. Default: false                                                                                                                                                                         |

### Struct

**JSON representation**

```
{
  "fields": {
    string: value,
    ...
  }
}
```

| Fields   |                                                                                                                                                                                                                                                                                          |
|----------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `fields` | `map (key: string, value: value ( `[`Value`](https://protobuf.dev/reference/protobuf/google.protobuf/#value)` format))` Unordered map of dynamically typed values. An object containing a list of `"key": value` pairs. Example: `{ "name": "wrench", "mass": "1.3kg", "count": "3" }` . |

### FieldsEntry

**JSON representation**

```
{
  "key": string,
  "value": value
}
```

| Fields  |                                                                                               |
|---------|-----------------------------------------------------------------------------------------------|
| `key`   | `string`                                                                                      |
| `value` | `value ( `[`Value`](https://protobuf.dev/reference/protobuf/google.protobuf/#value)` format)` |

### Value

**JSON representation**

```
{

  // Union field kind can be only one of the following:
  "nullValue": null,
  "numberValue": number,
  "stringValue": string,
  "boolValue": boolean,
  "structValue": {
    object
  },
  "listValue": array
  // End of list of possible types for union field kind.
}
```

| Fields                                                                           |                                                                                                                                                                                                                                                |
|----------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Union field `kind` . The kind of value. `kind` can be only one of the following: |                                                                                                                                                                                                                                                |
| `nullValue`                                                                      | `null` Represents a JSON `null` .                                                                                                                                                                                                              |
| `numberValue`                                                                    | `number` Represents a JSON number. Must not be `NaN` , `Infinity` or `-Infinity` , since those are not supported in JSON. This also cannot represent large Int64 values, since JSON format generally does not support them in its number type. |
| `stringValue`                                                                    | `string` Represents a JSON string.                                                                                                                                                                                                             |
| `boolValue`                                                                      | `boolean` Represents a JSON boolean ( `true` or `false` literal in JSON).                                                                                                                                                                      |
| `structValue`                                                                    | `object ( `[`Struct`](https://protobuf.dev/reference/protobuf/google.protobuf/#struct)` format)` Represents a JSON object.                                                                                                                     |
| `listValue`                                                                      | `array ( `[`ListValue`](https://protobuf.dev/reference/protobuf/google.protobuf/#list-value)` format)` Represents a JSON array.                                                                                                                |
|                                                                                  |                                                                                                                                                                                                                                                |

### ListValue

**JSON representation**

```
{
  "values": [
    value
  ]
}
```

| Fields     |                                                                                                                                           |
|------------|-------------------------------------------------------------------------------------------------------------------------------------------|
| `values[]` | `value ( `[`Value`](https://protobuf.dev/reference/protobuf/google.protobuf/#value)` format)` Repeated field of dynamically typed values. |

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

### AttributesEntry

**JSON representation**

```
{
  "key": string,
  "value": {
    object
  }
}
```

| Fields  |                                                                                                  |
|---------|--------------------------------------------------------------------------------------------------|
| `key`   | `string`                                                                                         |
| `value` | `object ( `[`Struct`](https://protobuf.dev/reference/protobuf/google.protobuf/#struct)` format)` |

### ProtocolBinding

The protocol binding of the interface.

| Enums                          |                                 |
|--------------------------------|---------------------------------|
| `PROTOCOL_BINDING_UNSPECIFIED` | Unspecified transport protocol. |
| `JSONRPC`                      | JSON-RPC specification.         |
| `GRPC`                         | gRPC specification.             |
| `HTTP_JSON`                    | HTTP+JSON specification.        |

### NullValue

Represents a JSON `null` .

`NullValue` is a sentinel, using an enum with only one value to represent the null value for the `Value` type union.

A field of type `NullValue` with any value other than `0` is considered invalid. Most ProtoJSON serializers will emit a `Value` with a `null_value` set as a JSON `null` regardless of the integer value, and so will round trip to a `0` value.

| Enums        |             |
|--------------|-------------|
| `NULL_VALUE` | Null value. |

### Tool Annotations

[Tool annotations](https://modelcontextprotocol.io/specification/latest/schema#toolannotations) are sent to MCP clients to describe the basic risk of a given tool. Most clients treat these hints as untrusted, but they can be used to decide when a confirmation prompt might be sent to a user.

Along with the title string, the following boolean hints are defined as follows:

- `readOnlyHint` : If true, the tool doesn't modify its environment. Default: false.
- `destructiveHint` : If true, then the tool can perform destructive actions. If false, then the tool can only perform additive actions. Default: true.
- `idempotentHint` : If true, then calling the tool repeatedly with the same arguments will have no additional effect on its environment. Default: false.
- `openWorldHint` : If true, then the tool can interact with an 'open world' of external entities. If false, then the tool can only interact with internal entities. For example, a web search tool would be open world, while a memory tool would not be open world.

Destructive Hint: ❌ \| Idempotent Hint: ✅ \| Read Only Hint: ✅ \| Open World Hint: ❌
