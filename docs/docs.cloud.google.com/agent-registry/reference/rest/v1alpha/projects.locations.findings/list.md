---
name: documents/docs.cloud.google.com/agent-registry/reference/rest/v1alpha/projects.locations.findings/list
uri: https://docs.cloud.google.com/agent-registry/reference/rest/v1alpha/projects.locations.findings/list
title: 'Method: projects.locations.findings.list'
description: A centralized catalog for discovering and registering agents and MCP servers.
data_source: docs.cloud.google.com
---

- [HTTP request](https://docs.cloud.google.com/agent-registry/reference/rest/v1alpha/projects.locations.findings/list#body.HTTP_TEMPLATE)
- [Path parameters](https://docs.cloud.google.com/agent-registry/reference/rest/v1alpha/projects.locations.findings/list#body.PATH_PARAMETERS)
- [Query parameters](https://docs.cloud.google.com/agent-registry/reference/rest/v1alpha/projects.locations.findings/list#body.QUERY_PARAMETERS)
- [Request body](https://docs.cloud.google.com/agent-registry/reference/rest/v1alpha/projects.locations.findings/list#body.request_body)
- [Response body](https://docs.cloud.google.com/agent-registry/reference/rest/v1alpha/projects.locations.findings/list#body.response_body)
  - [JSON representation](https://docs.cloud.google.com/agent-registry/reference/rest/v1alpha/projects.locations.findings/list#body.ListFindingsResponse.SCHEMA_REPRESENTATION)
- [Authorization scopes](https://docs.cloud.google.com/agent-registry/reference/rest/v1alpha/projects.locations.findings/list#body.aspect)
- [Try it!](https://docs.cloud.google.com/agent-registry/reference/rest/v1alpha/projects.locations.findings/list#try-it)

Lists Findings in a given project and location.

### HTTP request

`GET https://agentregistry.googleapis.com/v1alpha/{parent=projects/*/locations/*}/findings`

The URL uses [gRPC Transcoding](https://google.aip.dev/127) syntax.

### Path parameters

| Parameters |                                                                                                              |
|------------|--------------------------------------------------------------------------------------------------------------|
| `parent`   | `string` Required. Parent value for ListFindingsRequest. Format: `projects/{project}/locations/{location}` . |

### Query parameters

| Parameters  |                                                                                                                                                 |
|-------------|-------------------------------------------------------------------------------------------------------------------------------------------------|
| `pageSize`  | `integer` Optional. Requested page size. Server may return fewer items than requested. If unspecified, server will pick an appropriate default. |
| `pageToken` | `string` Optional. A token identifying a page of results the server should return.                                                              |
| `filter`    | `string` Optional. Filtering results                                                                                                            |
| `orderBy`   | `string` Optional. Hint for how to order the results                                                                                            |

### Request body

The request body must be empty.

### Response body

Message for response to listing Findings.

If successful, the response body contains data with the following structure:

**JSON representation**

```
{
  "findings": [
    {
      object (Finding)
    }
  ],
  "nextPageToken": string
}
```

| Fields          |                                                                                                                                                           |
|-----------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------|
| `findings[]`    | `object ( `[`Finding`](https://docs.cloud.google.com/agent-registry/reference/rest/v1alpha/projects.locations.findings#Finding)` )` The list of Findings. |
| `nextPageToken` | `string` A token identifying a page of results the server should return.                                                                                  |

### Authorization scopes

Requires one of the following OAuth scopes:

- `https://www.googleapis.com/auth/cloud-platform`
- `https://www.googleapis.com/auth/cloud-platform.read-only`
- `https://www.googleapis.com/auth/agentregistry.read-write`
- `https://www.googleapis.com/auth/agentregistry.read-only`

For more information, see the [Authentication Overview](https://docs.cloud.google.com/docs/authentication#authorization-gcp) .
