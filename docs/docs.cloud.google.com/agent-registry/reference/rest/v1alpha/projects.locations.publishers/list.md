---
name: documents/docs.cloud.google.com/agent-registry/reference/rest/v1alpha/projects.locations.publishers/list
uri: https://docs.cloud.google.com/agent-registry/reference/rest/v1alpha/projects.locations.publishers/list
title: 'Method: projects.locations.publishers.list'
description: A centralized catalog for discovering and registering agents and MCP servers.
data_source: docs.cloud.google.com
---

- [HTTP request](https://docs.cloud.google.com/agent-registry/reference/rest/v1alpha/projects.locations.publishers/list#body.HTTP_TEMPLATE)
- [Path parameters](https://docs.cloud.google.com/agent-registry/reference/rest/v1alpha/projects.locations.publishers/list#body.PATH_PARAMETERS)
- [Query parameters](https://docs.cloud.google.com/agent-registry/reference/rest/v1alpha/projects.locations.publishers/list#body.QUERY_PARAMETERS)
- [Request body](https://docs.cloud.google.com/agent-registry/reference/rest/v1alpha/projects.locations.publishers/list#body.request_body)
- [Response body](https://docs.cloud.google.com/agent-registry/reference/rest/v1alpha/projects.locations.publishers/list#body.response_body)
  - [JSON representation](https://docs.cloud.google.com/agent-registry/reference/rest/v1alpha/projects.locations.publishers/list#body.ListPublishersResponse.SCHEMA_REPRESENTATION)
- [Authorization scopes](https://docs.cloud.google.com/agent-registry/reference/rest/v1alpha/projects.locations.publishers/list#body.aspect)
- [IAM Permissions](https://docs.cloud.google.com/agent-registry/reference/rest/v1alpha/projects.locations.publishers/list#body.aspect_1)
- [Try it!](https://docs.cloud.google.com/agent-registry/reference/rest/v1alpha/projects.locations.publishers/list#try-it)

Lists all Publishers in a location.

### HTTP request

`GET https://agentregistry.googleapis.com/v1alpha/{parent=projects/*/locations/*}/publishers`

The URL uses [gRPC Transcoding](https://google.aip.dev/127) syntax.

### Path parameters

| Parameters |                                                                                                |
|------------|------------------------------------------------------------------------------------------------|
| `parent`   | `string` Required. Parent location to query. Format: `projects/{project}/locations/{location}` |

### Query parameters

| Parameters  |                                       |
|-------------|---------------------------------------|
| `pageSize`  | `integer` Optional. Page limit size.  |
| `pageToken` | `string` Optional. Page offset token. |

### Request body

The request body must be empty.

### Response body

Response listing Publishers.

If successful, the response body contains data with the following structure:

**JSON representation**

```
{
  "publishers": [
    {
      object (Publisher)
    }
  ],
  "nextPageToken": string
}
```

| Fields          |                                                                                                                                                                            |
|-----------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `publishers[]`  | `object ( `[`Publisher`](https://docs.cloud.google.com/agent-registry/reference/rest/v1alpha/projects.locations.publishers#Publisher)` )` The returned list of Publishers. |
| `nextPageToken` | `string` Page offset continuation token.                                                                                                                                   |

### Authorization scopes

Requires one of the following OAuth scopes:

- `https://www.googleapis.com/auth/cloud-platform`
- `https://www.googleapis.com/auth/cloud-platform.read-only`
- `https://www.googleapis.com/auth/agentregistry.read-write`
- `https://www.googleapis.com/auth/agentregistry.read-only`

For more information, see the [Authentication Overview](https://docs.cloud.google.com/docs/authentication#authorization-gcp) .

### IAM Permissions

Requires the following [IAM](https://cloud.google.com/iam/docs) permission on the `parent` resource:

- `agentregistry.publishers.list`

For more information, see the [IAM documentation](https://cloud.google.com/iam/docs) .
