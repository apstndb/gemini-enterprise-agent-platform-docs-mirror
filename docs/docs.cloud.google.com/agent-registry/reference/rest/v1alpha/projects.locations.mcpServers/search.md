---
name: documents/docs.cloud.google.com/agent-registry/reference/rest/v1alpha/projects.locations.mcpServers/search
uri: https://docs.cloud.google.com/agent-registry/reference/rest/v1alpha/projects.locations.mcpServers/search
title: 'Method: projects.locations.mcpServers.search'
description: A centralized catalog for discovering and registering agents and MCP servers.
data_source: docs.cloud.google.com
---

- [HTTP request](https://docs.cloud.google.com/agent-registry/reference/rest/v1alpha/projects.locations.mcpServers/search#body.HTTP_TEMPLATE)
- [Path parameters](https://docs.cloud.google.com/agent-registry/reference/rest/v1alpha/projects.locations.mcpServers/search#body.PATH_PARAMETERS)
- [Request body](https://docs.cloud.google.com/agent-registry/reference/rest/v1alpha/projects.locations.mcpServers/search#body.request_body)
  - [JSON representation](https://docs.cloud.google.com/agent-registry/reference/rest/v1alpha/projects.locations.mcpServers/search#body.request_body.SCHEMA_REPRESENTATION)
- [Response body](https://docs.cloud.google.com/agent-registry/reference/rest/v1alpha/projects.locations.mcpServers/search#body.response_body)
  - [JSON representation](https://docs.cloud.google.com/agent-registry/reference/rest/v1alpha/projects.locations.mcpServers/search#body.SearchMcpServersResponse.SCHEMA_REPRESENTATION)
- [Authorization scopes](https://docs.cloud.google.com/agent-registry/reference/rest/v1alpha/projects.locations.mcpServers/search#body.aspect)
- [IAM Permissions](https://docs.cloud.google.com/agent-registry/reference/rest/v1alpha/projects.locations.mcpServers/search#body.aspect_1)
- [Try it!](https://docs.cloud.google.com/agent-registry/reference/rest/v1alpha/projects.locations.mcpServers/search#try-it)

Searches McpServers in a given project and location.

### HTTP request

`POST https://agentregistry.googleapis.com/v1alpha/{parent=projects/*/locations/*}/mcpServers:search`

The URL uses [gRPC Transcoding](https://google.aip.dev/127) syntax.

### Path parameters

| Parameters |                                                                                                                  |
|------------|------------------------------------------------------------------------------------------------------------------|
| `parent`   | `string` Required. Parent value for SearchMcpServersRequest. Format: `projects/{project}/locations/{location}` . |

### Request body

The request body contains data with the following structure:

**JSON representation**

```
{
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
<tr class="even">
<td><code>pageSize</code></td>
<td><p><code>integer</code></p>
<p>Optional. The maximum number of search results to return per page. The page size is capped at <code>100</code> , even if a larger value is specified. A negative value will result in an <code>INVALID_ARGUMENT</code> error. If unspecified or set to <code>0</code> , a default value of <code>20</code> will be used. The server may return fewer results than requested.</p></td>
</tr>
<tr class="odd">
<td><code>pageToken</code></td>
<td><p><code>string</code></p>
<p>Optional. If present, retrieve the next batch of results from the preceding call to this method. <code>pageToken</code> must be the value of <code>nextPageToken</code> from the previous response. The values of all other method parameters, must be identical to those in the previous call.</p></td>
</tr>
</tbody>
</table>

### Response body

Message for response to searching MCP Servers

If successful, the response body contains data with the following structure:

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

| Fields          |                                                                                                                                                                                                                        |
|-----------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `mcpServers[]`  | `object ( `[`McpServer`](https://docs.cloud.google.com/agent-registry/reference/rest/v1alpha/projects.locations.aiApplications.mcpServers#McpServer)` )` A list of McpServers that match the `searchString` .          |
| `nextPageToken` | `string` If there are more results than those appearing in this response, then `nextPageToken` is included. To get the next set of results, call this method again using the value of `nextPageToken` as `pageToken` . |

### Authorization scopes

Requires one of the following OAuth scopes:

- `https://www.googleapis.com/auth/cloud-platform`
- `https://www.googleapis.com/auth/cloud-platform.read-only`
- `https://www.googleapis.com/auth/agentregistry.read-write`
- `https://www.googleapis.com/auth/agentregistry.read-only`

For more information, see the [Authentication Overview](https://docs.cloud.google.com/docs/authentication#authorization-gcp) .

### IAM Permissions

Requires the following [IAM](https://cloud.google.com/iam/docs) permission on the `parent` resource:

- `agentregistry.mcpServers.search`

For more information, see the [IAM documentation](https://cloud.google.com/iam/docs) .
