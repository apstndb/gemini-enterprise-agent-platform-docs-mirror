---
name: documents/docs.cloud.google.com/agent-registry/reference/rest/v1alpha/projects.locations.skills/search
uri: https://docs.cloud.google.com/agent-registry/reference/rest/v1alpha/projects.locations.skills/search
title: 'Method: projects.locations.skills.search'
description: A centralized catalog for discovering and registering agents and MCP servers.
data_source: docs.cloud.google.com
---

- [HTTP request](https://docs.cloud.google.com/agent-registry/reference/rest/v1alpha/projects.locations.skills/search#body.HTTP_TEMPLATE)
- [Path parameters](https://docs.cloud.google.com/agent-registry/reference/rest/v1alpha/projects.locations.skills/search#body.PATH_PARAMETERS)
- [Request body](https://docs.cloud.google.com/agent-registry/reference/rest/v1alpha/projects.locations.skills/search#body.request_body)
  - [JSON representation](https://docs.cloud.google.com/agent-registry/reference/rest/v1alpha/projects.locations.skills/search#body.request_body.SCHEMA_REPRESENTATION)
- [Response body](https://docs.cloud.google.com/agent-registry/reference/rest/v1alpha/projects.locations.skills/search#body.response_body)
  - [JSON representation](https://docs.cloud.google.com/agent-registry/reference/rest/v1alpha/projects.locations.skills/search#body.SearchSkillsResponse.SCHEMA_REPRESENTATION)
- [Authorization scopes](https://docs.cloud.google.com/agent-registry/reference/rest/v1alpha/projects.locations.skills/search#body.aspect)
- [IAM Permissions](https://docs.cloud.google.com/agent-registry/reference/rest/v1alpha/projects.locations.skills/search#body.aspect_1)
- [SearchType](https://docs.cloud.google.com/agent-registry/reference/rest/v1alpha/projects.locations.skills/search#SearchType)
- [Try it!](https://docs.cloud.google.com/agent-registry/reference/rest/v1alpha/projects.locations.skills/search#try-it)

Custom deep-search method to filter by frontmatter or query SKILL.md text blobs.

### HTTP request

`POST https://agentregistry.googleapis.com/v1alpha/{parent=projects/*/locations/*}/skills:search`

The URL uses [gRPC Transcoding](https://google.aip.dev/127) syntax.

### Path parameters

| Parameters |                                                                                                              |
|------------|--------------------------------------------------------------------------------------------------------------|
| `parent`   | `string` Required. Parent value for SearchSkillsRequest. Format: `projects/{project}/locations/{location}` . |

### Request body

The request body contains data with the following structure:

**JSON representation**

```
{
  "searchType": enum (SearchType),
  "searchString": string,
  "filter": string,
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
<td><code>searchType</code></td>
<td><p><code>enum ( </code><a href="https://docs.cloud.google.com/agent-registry/reference/rest/v1alpha/projects.locations.skills/search#SearchType"><code>SearchType</code></a><code> )</code></p>
<p>Optional. The type of search.</p></td>
</tr>
<tr class="even">
<td><code>searchString</code></td>
<td><p><code>string</code></p>
<p>Optional. Search criteria used to select the Skills to return. If no search criteria is specified then all accessible Skills will be returned.</p>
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
<td>skillId</td>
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
<tr class="even">
<td>description</td>
<td>No</td>
<td>Yes</td>
<td>No</td>
<td>Included</td>
</tr>
<tr class="odd">
<td>frontmatter.name</td>
<td>No</td>
<td>Yes</td>
<td>No</td>
<td>Included</td>
</tr>
<tr class="even">
<td>frontmatter.description</td>
<td>No</td>
<td>Yes</td>
<td>No</td>
<td>Included</td>
</tr>
<tr class="odd">
<td>frontmatter.compatibility</td>
<td>No</td>
<td>Yes</td>
<td>No</td>
<td>Included</td>
</tr>
<tr class="even">
<td>frontmatter.license</td>
<td>No</td>
<td>Yes</td>
<td>No</td>
<td>Included</td>
</tr>
</tbody>
</table>
<p>Examples:</p>
<ul>
<li><code>skillId="urn:skill:projects-1234:locations:global:private-important-skill"</code> to find the skill with the specified skill ID.</li>
<li><code>name:important</code> to find skills whose name contains <code>important</code> as a word.</li>
<li><code>displayName:works*</code> to find skills whose display name contains words that start with <code>works</code> .</li>
</ul></td>
</tr>
<tr class="odd">
<td><code>filter</code></td>
<td><p><code>string</code></p>
<p>Optional. Use this field to specify additional filter criteria on search results. Filter expressions can be used to restrict results based upon filterable fields, where equality operators can be used. See <a href="https://docs.cloud.google.com/agent-registry/search-agents-and-tools">instructions</a> for more details.</p>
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

Response listing searched Skills.

If successful, the response body contains data with the following structure:

**JSON representation**

```
{
  "skills": [
    {
      object (Skill)
    }
  ],
  "nextPageToken": string
}
```

| Fields          |                                                                                                                                                    |
|-----------------|----------------------------------------------------------------------------------------------------------------------------------------------------|
| `skills[]`      | `object ( `[`Skill`](https://docs.cloud.google.com/agent-registry/reference/rest/v1alpha/projects.locations.skills#Skill)` )` Matched Skills list. |
| `nextPageToken` | `string` Query page offset continuation token.                                                                                                     |

### Authorization scopes

Requires one of the following OAuth scopes:

- `https://www.googleapis.com/auth/cloud-platform`
- `https://www.googleapis.com/auth/cloud-platform.read-only`
- `https://www.googleapis.com/auth/agentregistry.read-write`
- `https://www.googleapis.com/auth/agentregistry.read-only`

For more information, see the [Authentication Overview](https://docs.cloud.google.com/docs/authentication#authorization-gcp) .

### IAM Permissions

Requires the following [IAM](https://cloud.google.com/iam/docs) permission on the `parent` resource:

- `agentregistry.skills.search`

For more information, see the [IAM documentation](https://cloud.google.com/iam/docs) .

## SearchType

The type of search to perform. Additional search types may be supported in the future.

| Enums                     |                                                                     |
|---------------------------|---------------------------------------------------------------------|
| `SEARCH_TYPE_UNSPECIFIED` | Invalid search type.                                                |
| `KEYWORD`                 | Search for a keyword across all searchable fields.                  |
| `SEMANTIC`                | Search based on the meaning and intent of a natural language query. |
