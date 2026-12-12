---
name: documents/docs.cloud.google.com/agent-registry/reference/rest/v1alpha/projects.locations.skills/list
uri: https://docs.cloud.google.com/agent-registry/reference/rest/v1alpha/projects.locations.skills/list
title: 'Method: projects.locations.skills.list'
description: A centralized catalog for discovering and registering agents and MCP servers.
data_source: docs.cloud.google.com
---

- [HTTP request](https://docs.cloud.google.com/agent-registry/reference/rest/v1alpha/projects.locations.skills/list#body.HTTP_TEMPLATE)
- [Path parameters](https://docs.cloud.google.com/agent-registry/reference/rest/v1alpha/projects.locations.skills/list#body.PATH_PARAMETERS)
- [Query parameters](https://docs.cloud.google.com/agent-registry/reference/rest/v1alpha/projects.locations.skills/list#body.QUERY_PARAMETERS)
- [Request body](https://docs.cloud.google.com/agent-registry/reference/rest/v1alpha/projects.locations.skills/list#body.request_body)
- [Response body](https://docs.cloud.google.com/agent-registry/reference/rest/v1alpha/projects.locations.skills/list#body.response_body)
  - [JSON representation](https://docs.cloud.google.com/agent-registry/reference/rest/v1alpha/projects.locations.skills/list#body.ListSkillsResponse.SCHEMA_REPRESENTATION)
- [Authorization scopes](https://docs.cloud.google.com/agent-registry/reference/rest/v1alpha/projects.locations.skills/list#body.aspect)
- [IAM Permissions](https://docs.cloud.google.com/agent-registry/reference/rest/v1alpha/projects.locations.skills/list#body.aspect_1)
- [Try it!](https://docs.cloud.google.com/agent-registry/reference/rest/v1alpha/projects.locations.skills/list#try-it)

Lists logical Skills available in a project.

### HTTP request

`GET https://agentregistry.googleapis.com/v1alpha/{parent=projects/*/locations/*}/skills`

The URL uses [gRPC Transcoding](https://google.aip.dev/127) syntax.

### Path parameters

| Parameters |                                                       |
|------------|-------------------------------------------------------|
| `parent`   | `string` Required. Parent value for ListSkillsRequest |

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
<p>Optional. Use this field to specify filter criteria on list results. Filter expressions can be used to restrict results based upon filterable fields, where equality operators can be used. See <a href="https://docs.cloud.google.com/agent-registry/search-agents-and-tools">instructions</a> for more details.</p>
<p>Allowed operators: <code>=</code> , <code>&lt;</code> , <code>&gt;</code> , <code>NOT</code> , <code>AND</code> , <code>OR</code> , and <code>()</code> .</p>
<table>
<thead>
<tr class="header">
<th>Field</th>
<th><code>=</code></th>
<th><code>&lt;</code> , <code>&gt;</code></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>state</td>
<td>Yes</td>
<td>No</td>
</tr>
<tr class="even">
<td>targetState</td>
<td>Yes</td>
<td>No</td>
</tr>
<tr class="odd">
<td>createTime</td>
<td>Yes</td>
<td>Yes</td>
</tr>
<tr class="even">
<td>updateTime</td>
<td>Yes</td>
<td>Yes</td>
</tr>
</tbody>
</table>
<p>Examples:</p>
<ul>
<li><code>state=ACTIVE</code> to restrict results to skills in the <code>ACTIVE</code> state.</li>
</ul></td>
</tr>
<tr class="even">
<td><code>orderBy</code></td>
<td><p><code>string</code></p>
<p>Optional. Hint for how to order the results</p></td>
</tr>
</tbody>
</table>

### Request body

The request body must be empty.

### Response body

Response structure listing logical Skills.

If successful, the response body contains data with the following structure:

**JSON representation**

```
{
  "skills": [
    {
      object (Skill)
    }
  ],
  "nextPageToken": string,
  "unreachable": [
    string
  ]
}
```

| Fields          |                                                                                                                                                        |
|-----------------|--------------------------------------------------------------------------------------------------------------------------------------------------------|
| `skills[]`      | `object ( `[`Skill`](https://docs.cloud.google.com/agent-registry/reference/rest/v1alpha/projects.locations.skills#Skill)` )` Returned container list. |
| `nextPageToken` | `string` Page continuation continuation token.                                                                                                         |
| `unreachable[]` | `string` Unreachable locations or failures.                                                                                                            |

### Authorization scopes

Requires one of the following OAuth scopes:

- `https://www.googleapis.com/auth/cloud-platform`
- `https://www.googleapis.com/auth/cloud-platform.read-only`
- `https://www.googleapis.com/auth/agentregistry.read-write`
- `https://www.googleapis.com/auth/agentregistry.read-only`

For more information, see the [Authentication Overview](https://docs.cloud.google.com/docs/authentication#authorization-gcp) .

### IAM Permissions

Requires the following [IAM](https://cloud.google.com/iam/docs) permission on the `parent` resource:

- `agentregistry.skills.list`

For more information, see the [IAM documentation](https://cloud.google.com/iam/docs) .
