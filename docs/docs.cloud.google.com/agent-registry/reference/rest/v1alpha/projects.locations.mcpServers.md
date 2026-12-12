---
name: documents/docs.cloud.google.com/agent-registry/reference/rest/v1alpha/projects.locations.mcpServers
uri: https://docs.cloud.google.com/agent-registry/reference/rest/v1alpha/projects.locations.mcpServers
title: 'REST Resource: projects.locations.mcpServers'
description: A centralized catalog for discovering and registering agents and MCP servers.
data_source: docs.cloud.google.com
---

- [Resource: McpServer](https://docs.cloud.google.com/agent-registry/reference/rest/v1alpha/projects.locations.mcpServers#McpServer)
  - [JSON representation](https://docs.cloud.google.com/agent-registry/reference/rest/v1alpha/projects.locations.mcpServers#McpServer.SCHEMA_REPRESENTATION)
- [Methods](https://docs.cloud.google.com/agent-registry/reference/rest/v1alpha/projects.locations.mcpServers#METHODS_SUMMARY)

## Resource: McpServer

Represents an MCP (Model Context Protocol) Server.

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
<p>Identifier. The resource name of the MCP Server. Format: <code>projects/{project}/locations/{location}/mcpServers/{mcpServer}</code> .</p></td>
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
<td><p><code>object ( </code><a href="https://docs.cloud.google.com/agent-registry/reference/rest/v1alpha/Interface"><code>Interface</code></a><code> )</code></p>
<p>Output only. The connection details for the MCP Server.</p></td>
</tr>
<tr class="even">
<td><code>tools[]</code></td>
<td><p><code>object ( </code><a href="https://docs.cloud.google.com/agent-registry/reference/rest/v1alpha/projects.locations.aiApplications.mcpServers#McpServer.Tool"><code>Tool</code></a><code> )</code></p>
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

| Methods                                                                                                              |                                                      |
|----------------------------------------------------------------------------------------------------------------------|------------------------------------------------------|
| [`get`](https://docs.cloud.google.com/agent-registry/reference/rest/v1alpha/projects.locations.mcpServers/get)       | Gets details of a single McpServer.                  |
| [`list`](https://docs.cloud.google.com/agent-registry/reference/rest/v1alpha/projects.locations.mcpServers/list)     | Lists McpServers in a given project and location.    |
| [`search`](https://docs.cloud.google.com/agent-registry/reference/rest/v1alpha/projects.locations.mcpServers/search) | Searches McpServers in a given project and location. |
