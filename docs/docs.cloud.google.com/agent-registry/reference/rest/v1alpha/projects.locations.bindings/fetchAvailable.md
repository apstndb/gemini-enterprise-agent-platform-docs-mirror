---
name: documents/docs.cloud.google.com/agent-registry/reference/rest/v1alpha/projects.locations.bindings/fetchAvailable
uri: https://docs.cloud.google.com/agent-registry/reference/rest/v1alpha/projects.locations.bindings/fetchAvailable
title: 'Method: projects.locations.bindings.fetchAvailable'
description: A centralized catalog for discovering and registering agents and MCP servers.
data_source: docs.cloud.google.com
---

- [HTTP request](https://docs.cloud.google.com/agent-registry/reference/rest/v1alpha/projects.locations.bindings/fetchAvailable#body.HTTP_TEMPLATE)
- [Path parameters](https://docs.cloud.google.com/agent-registry/reference/rest/v1alpha/projects.locations.bindings/fetchAvailable#body.PATH_PARAMETERS)
- [Query parameters](https://docs.cloud.google.com/agent-registry/reference/rest/v1alpha/projects.locations.bindings/fetchAvailable#body.QUERY_PARAMETERS)
- [Request body](https://docs.cloud.google.com/agent-registry/reference/rest/v1alpha/projects.locations.bindings/fetchAvailable#body.request_body)
- [Response body](https://docs.cloud.google.com/agent-registry/reference/rest/v1alpha/projects.locations.bindings/fetchAvailable#body.response_body)
  - [JSON representation](https://docs.cloud.google.com/agent-registry/reference/rest/v1alpha/projects.locations.bindings/fetchAvailable#body.FetchAvailableBindingsResponse.SCHEMA_REPRESENTATION)
- [Authorization scopes](https://docs.cloud.google.com/agent-registry/reference/rest/v1alpha/projects.locations.bindings/fetchAvailable#body.aspect)
- [IAM Permissions](https://docs.cloud.google.com/agent-registry/reference/rest/v1alpha/projects.locations.bindings/fetchAvailable#body.aspect_1)
- [Try it!](https://docs.cloud.google.com/agent-registry/reference/rest/v1alpha/projects.locations.bindings/fetchAvailable#try-it)

Fetches available Bindings.

### HTTP request

`GET https://agentregistry.googleapis.com/v1alpha/{parent=projects/*/locations/*}/bindings:fetchAvailable`

The URL uses [gRPC Transcoding](https://google.aip.dev/127) syntax.

### Path parameters

| Parameters |                                                                                          |
|------------|------------------------------------------------------------------------------------------|
| `parent`   | `string` Required. The parent, in the format `projects/{project}/locations/{location}` . |

### Query parameters

<table>
<colgroup>
<col style="width: 50%" />
<col style="width: 50%" />
</colgroup>
<thead>
<tr class="header">
<th>Parameters</th>
<th></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><code>pageSize</code></td>
<td><p><code>integer</code></p>
<p>Optional. Requested page size. Server may return fewer items than requested. Page size is 500 if unspecified and is capped at <code>500</code> even if a larger value is given.</p></td>
</tr>
<tr class="even">
<td><code>pageToken</code></td>
<td><p><code>string</code></p>
<p>Optional. A token identifying a page of results the server should return.</p></td>
</tr>
<tr class="odd">
<td>Required. The reference of the source Agent Registry resource. The following is a list of mutually exclusive fields. At most one of the fields will be set in a response:</td>
<td></td>
</tr>
<tr class="even">
<td><code>sourceIdentifier</code></td>
<td><p><code>string</code></p>
<p>The identifier of the source Agent. Format:</p>
<ul>
<li><code>urn:agent:{publisher}:{namespace}:{name}</code></li>
</ul></td>
</tr>
<tr class="odd">
<td>End of mutually exclusive fields.</td>
<td></td>
</tr>
<tr class="even">
<td>The reference of the target Agent Registry resource. The following is a list of mutually exclusive fields. At most one of the fields will be set in a response:</td>
<td></td>
</tr>
<tr class="odd">
<td><code>targetIdentifier</code></td>
<td><p><code>string</code></p>
<p>Optional. The identifier of the target Agent, MCP Server, or Endpoint. Format:</p>
<ul>
<li><code>urn:agent:{publisher}:{namespace}:{name}</code></li>
<li><code>urn:mcp:{publisher}:{namespace}:{name}</code></li>
<li><code>urn:endpoint:{publisher}:{namespace}:{name}</code></li>
</ul></td>
</tr>
<tr class="even">
<td>End of mutually exclusive fields.</td>
<td></td>
</tr>
</tbody>
</table>

### Request body

The request body must be empty.

### Response body

Message for response to fetching available Bindings.

If successful, the response body contains data with the following structure:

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

| Fields          |                                                                                                                                                           |
|-----------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------|
| `bindings[]`    | `object ( `[`Binding`](https://docs.cloud.google.com/agent-registry/reference/rest/v1alpha/projects.locations.bindings#Binding)` )` The list of Bindings. |
| `nextPageToken` | `string` A token identifying a page of results the server should return.                                                                                  |

### Authorization scopes

Requires one of the following OAuth scopes:

- `https://www.googleapis.com/auth/cloud-platform`
- `https://www.googleapis.com/auth/cloud-platform.read-only`
- `https://www.googleapis.com/auth/agentregistry.read-write`
- `https://www.googleapis.com/auth/agentregistry.read-only`

For more information, see the [Authentication Overview](https://docs.cloud.google.com/docs/authentication#authorization-gcp) .

### IAM Permissions

Requires the following [IAM](https://cloud.google.com/iam/docs) permission on the `parent` resource:

- `agentregistry.bindings.fetchAvailable`

For more information, see the [IAM documentation](https://cloud.google.com/iam/docs) .
