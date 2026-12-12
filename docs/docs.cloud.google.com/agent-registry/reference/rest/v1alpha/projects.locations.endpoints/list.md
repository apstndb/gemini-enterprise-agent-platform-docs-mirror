---
name: documents/docs.cloud.google.com/agent-registry/reference/rest/v1alpha/projects.locations.endpoints/list
uri: https://docs.cloud.google.com/agent-registry/reference/rest/v1alpha/projects.locations.endpoints/list
title: 'Method: projects.locations.endpoints.list'
description: A centralized catalog for discovering and registering agents and MCP servers.
data_source: docs.cloud.google.com
---

- [HTTP request](https://docs.cloud.google.com/agent-registry/reference/rest/v1alpha/projects.locations.endpoints/list#body.HTTP_TEMPLATE)
- [Path parameters](https://docs.cloud.google.com/agent-registry/reference/rest/v1alpha/projects.locations.endpoints/list#body.PATH_PARAMETERS)
- [Query parameters](https://docs.cloud.google.com/agent-registry/reference/rest/v1alpha/projects.locations.endpoints/list#body.QUERY_PARAMETERS)
- [Request body](https://docs.cloud.google.com/agent-registry/reference/rest/v1alpha/projects.locations.endpoints/list#body.request_body)
- [Response body](https://docs.cloud.google.com/agent-registry/reference/rest/v1alpha/projects.locations.endpoints/list#body.response_body)
  - [JSON representation](https://docs.cloud.google.com/agent-registry/reference/rest/v1alpha/projects.locations.endpoints/list#body.ListEndpointsResponse.SCHEMA_REPRESENTATION)
- [Authorization scopes](https://docs.cloud.google.com/agent-registry/reference/rest/v1alpha/projects.locations.endpoints/list#body.aspect)
- [IAM Permissions](https://docs.cloud.google.com/agent-registry/reference/rest/v1alpha/projects.locations.endpoints/list#body.aspect_1)
- [Try it!](https://docs.cloud.google.com/agent-registry/reference/rest/v1alpha/projects.locations.endpoints/list#try-it)

Lists Endpoints in a given project and location.

### HTTP request

`GET https://agentregistry.googleapis.com/v1alpha/{parent=projects/*/locations/*}/endpoints`

The URL uses [gRPC Transcoding](https://google.aip.dev/127) syntax.

### Path parameters

| Parameters |                                                                                                                                |
|------------|--------------------------------------------------------------------------------------------------------------------------------|
| `parent`   | `string` Required. The project and location to list endpoints in. Expected format: `projects/{project}/locations/{location}` . |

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
<p>Optional. Requested page size. Server may return fewer items than requested. If unspecified, server will pick an appropriate default.</p></td>
</tr>
<tr class="even">
<td><code>pageToken</code></td>
<td><p><code>string</code></p>
<p>Optional. A token identifying a page of results the server should return.</p></td>
</tr>
<tr class="odd">
<td><code>filter</code></td>
<td><p><code>string</code></p>
<p>Optional. A query string used to filter the list of endpoints returned. The filter expression must follow AIP-160 syntax.</p>
<p>Filtering is supported on the <code>name</code> , <code>displayName</code> , <code>description</code> , <code>version</code> , and <code>interfaces</code> fields.</p>
<p>Some examples:</p>
<ul>
<li><code>name = "projects/p1/locations/l1/endpoints/e1"</code></li>
<li><code>displayName = "my-endpoint"</code></li>
<li><code>description = "my-endpoint-description"</code></li>
<li><code>version = "v1"</code></li>
<li><code>interfaces.transport = "HTTP_JSON"</code></li>
</ul></td>
</tr>
</tbody>
</table>

### Request body

The request body must be empty.

### Response body

Message for response to listing Endpoints

If successful, the response body contains data with the following structure:

**JSON representation**

```
{
  "endpoints": [
    {
      object (Endpoint)
    }
  ],
  "nextPageToken": string
}
```

| Fields          |                                                                                                                                                                                                                                                                                                                                                          |
|-----------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `endpoints[]`   | `object ( `[`Endpoint`](https://docs.cloud.google.com/agent-registry/reference/rest/v1alpha/projects.locations.aiApplications.endpoints#Endpoint)` )` The list of Endpoint resources matching the parent and filter criteria in the request. Each Endpoint resource follows the format: `projects/{project}/locations/{location}/endpoints/{endpoint}` . |
| `nextPageToken` | `string` A token identifying a page of results the server should return. Used in `pageToken` .                                                                                                                                                                                                                                                           |

### Authorization scopes

Requires one of the following OAuth scopes:

- `https://www.googleapis.com/auth/cloud-platform`
- `https://www.googleapis.com/auth/cloud-platform.read-only`
- `https://www.googleapis.com/auth/agentregistry.read-write`
- `https://www.googleapis.com/auth/agentregistry.read-only`

For more information, see the [Authentication Overview](https://docs.cloud.google.com/docs/authentication#authorization-gcp) .

### IAM Permissions

Requires the following [IAM](https://cloud.google.com/iam/docs) permission on the `parent` resource:

- `agentregistry.endpoints.list`

For more information, see the [IAM documentation](https://cloud.google.com/iam/docs) .
