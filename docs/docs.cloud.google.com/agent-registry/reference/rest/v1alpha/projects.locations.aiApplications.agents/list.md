---
name: documents/docs.cloud.google.com/agent-registry/reference/rest/v1alpha/projects.locations.aiApplications.agents/list
uri: https://docs.cloud.google.com/agent-registry/reference/rest/v1alpha/projects.locations.aiApplications.agents/list
title: 'Method: projects.locations.aiApplications.agents.list'
description: A centralized catalog for discovering and registering agents and MCP servers.
data_source: docs.cloud.google.com
---

- [HTTP request](https://docs.cloud.google.com/agent-registry/reference/rest/v1alpha/projects.locations.aiApplications.agents/list#body.HTTP_TEMPLATE)
- [Path parameters](https://docs.cloud.google.com/agent-registry/reference/rest/v1alpha/projects.locations.aiApplications.agents/list#body.PATH_PARAMETERS)
- [Query parameters](https://docs.cloud.google.com/agent-registry/reference/rest/v1alpha/projects.locations.aiApplications.agents/list#body.QUERY_PARAMETERS)
- [Request body](https://docs.cloud.google.com/agent-registry/reference/rest/v1alpha/projects.locations.aiApplications.agents/list#body.request_body)
- [Response body](https://docs.cloud.google.com/agent-registry/reference/rest/v1alpha/projects.locations.aiApplications.agents/list#body.response_body)
  - [JSON representation](https://docs.cloud.google.com/agent-registry/reference/rest/v1alpha/projects.locations.aiApplications.agents/list#body.ListAiApplicationAgentsResponse.SCHEMA_REPRESENTATION)
- [Authorization scopes](https://docs.cloud.google.com/agent-registry/reference/rest/v1alpha/projects.locations.aiApplications.agents/list#body.aspect)
- [IAM Permissions](https://docs.cloud.google.com/agent-registry/reference/rest/v1alpha/projects.locations.aiApplications.agents/list#body.aspect_1)
- [Try it!](https://docs.cloud.google.com/agent-registry/reference/rest/v1alpha/projects.locations.aiApplications.agents/list#try-it)

Lists Agents under an AI Application.

### HTTP request

`GET https://agentregistry.googleapis.com/v1alpha/{parent=projects/*/locations/*/aiApplications/*}/agents`

The URL uses [gRPC Transcoding](https://google.aip.dev/127) syntax.

### Path parameters

| Parameters |                                                                                                                                                                       |
|------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `parent`   | `string` Required. Parent value (AI Application) for ListAiApplicationAgentsRequest. Format: `projects/{project}/locations/{location}/aiApplications/{aiApplication}` |

### Query parameters

| Parameters  |                                                                                                                                                 |
|-------------|-------------------------------------------------------------------------------------------------------------------------------------------------|
| `pageSize`  | `integer` Optional. Requested page size. Server may return fewer items than requested. If unspecified, server will pick an appropriate default. |
| `pageToken` | `string` Optional. A token identifying a page of results the server should return.                                                              |

### Request body

The request body must be empty.

### Response body

Message for response to listing Agents under an AI Application.

If successful, the response body contains data with the following structure:

**JSON representation**

```
{
  "agents": [
    {
      object (Agent)
    }
  ],
  "nextPageToken": string
}
```

| Fields          |                                                                                                                                                   |
|-----------------|---------------------------------------------------------------------------------------------------------------------------------------------------|
| `agents[]`      | `object ( `[`Agent`](https://docs.cloud.google.com/agent-registry/reference/rest/v1alpha/projects.locations.agents#Agent)` )` The list of Agents. |
| `nextPageToken` | `string` A token identifying a page of results the server should return.                                                                          |

### Authorization scopes

Requires one of the following OAuth scopes:

- `https://www.googleapis.com/auth/cloud-platform`
- `https://www.googleapis.com/auth/cloud-platform.read-only`
- `https://www.googleapis.com/auth/agentregistry.read-write`
- `https://www.googleapis.com/auth/agentregistry.read-only`

For more information, see the [Authentication Overview](https://docs.cloud.google.com/docs/authentication#authorization-gcp) .

### IAM Permissions

Requires the following [IAM](https://cloud.google.com/iam/docs) permission on the `parent` resource:

- `agentregistry.agents.list`

For more information, see the [IAM documentation](https://cloud.google.com/iam/docs) .
