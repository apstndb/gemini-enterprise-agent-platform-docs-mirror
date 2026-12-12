---
name: documents/docs.cloud.google.com/agent-registry/reference/rest/v1alpha/projects.locations.skills.revisions/delete
uri: https://docs.cloud.google.com/agent-registry/reference/rest/v1alpha/projects.locations.skills.revisions/delete
title: 'Method: projects.locations.skills.revisions.delete'
description: A centralized catalog for discovering and registering agents and MCP servers.
data_source: docs.cloud.google.com
---

- [HTTP request](https://docs.cloud.google.com/agent-registry/reference/rest/v1alpha/projects.locations.skills.revisions/delete#body.HTTP_TEMPLATE)
- [Path parameters](https://docs.cloud.google.com/agent-registry/reference/rest/v1alpha/projects.locations.skills.revisions/delete#body.PATH_PARAMETERS)
- [Query parameters](https://docs.cloud.google.com/agent-registry/reference/rest/v1alpha/projects.locations.skills.revisions/delete#body.QUERY_PARAMETERS)
- [Request body](https://docs.cloud.google.com/agent-registry/reference/rest/v1alpha/projects.locations.skills.revisions/delete#body.request_body)
- [Response body](https://docs.cloud.google.com/agent-registry/reference/rest/v1alpha/projects.locations.skills.revisions/delete#body.response_body)
- [Authorization scopes](https://docs.cloud.google.com/agent-registry/reference/rest/v1alpha/projects.locations.skills.revisions/delete#body.aspect)
- [IAM Permissions](https://docs.cloud.google.com/agent-registry/reference/rest/v1alpha/projects.locations.skills.revisions/delete#body.aspect_1)
- [Try it!](https://docs.cloud.google.com/agent-registry/reference/rest/v1alpha/projects.locations.skills.revisions/delete#try-it)

Deletes a specific revision (restricted to admins to purge accidentally committed secrets).

### HTTP request

`DELETE https://agentregistry.googleapis.com/v1alpha/{name=projects/*/locations/*/skills/*/revisions/*}`

The URL uses [gRPC Transcoding](https://google.aip.dev/127) syntax.

### Path parameters

| Parameters |                                                    |
|------------|----------------------------------------------------|
| `name`     | `string` Required. Target revision name to remove. |

### Query parameters

| Parameters  |                                                           |
|-------------|-----------------------------------------------------------|
| `requestId` | `string` Optional. Signed UUID request idempotency token. |

### Request body

The request body must be empty.

### Response body

If successful, the response body contains an instance of [`Operation`](https://docs.cloud.google.com/agent-registry/reference/rest/Shared.Types/ListOperationsResponse#Operation) .

### Authorization scopes

Requires one of the following OAuth scopes:

- `https://www.googleapis.com/auth/cloud-platform`
- `https://www.googleapis.com/auth/cloud-platform.read-only`
- `https://www.googleapis.com/auth/agentregistry.read-write`
- `https://www.googleapis.com/auth/agentregistry.read-only`

For more information, see the [Authentication Overview](https://docs.cloud.google.com/docs/authentication#authorization-gcp) .

### IAM Permissions

Requires the following [IAM](https://cloud.google.com/iam/docs) permission on the `name` resource:

- `agentregistry.skillRevisions.delete`

For more information, see the [IAM documentation](https://cloud.google.com/iam/docs) .
