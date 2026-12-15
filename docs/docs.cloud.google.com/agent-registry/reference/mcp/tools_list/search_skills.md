---
name: documents/docs.cloud.google.com/agent-registry/reference/mcp/tools_list/search_skills
uri: https://docs.cloud.google.com/agent-registry/reference/mcp/tools_list/search_skills
title: 'MCP Tools Reference: agentregistry.googleapis.com'
description: A centralized catalog for discovering and registering agents and MCP servers.
data_source: docs.cloud.google.com
---

## Tool: `search_skills`

Search for skills within a specified Google Cloud project and location using a keyword search string or filter criteria.

The following code sample shows how to use `curl` to call the `search_skills` MCP tool.

**Curl Request**

```bash
curl --location 'https://agentregistry.googleapis.com/mcp' \
--header 'content-type: application/json' \
--header 'accept: application/json, text/event-stream' \
--data '{
  "method": "tools/call",
  "params": {
    "name": "search_skills",
    "arguments": {
      // Provide these details according to the MCP tool specification.
    }
  },
  "jsonrpc": "2.0",
  "id": 1
}'
```

## Input Schema

Requesting a deep search of Skills.

### SearchSkillsRequest

**JSON representation**

```
{
  "parent": string,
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
<td><code>parent</code></td>
<td><p><code>string</code></p>
<p>Required. Parent value for SearchSkillsRequest. Format: <code>projects/{project}/locations/{location}</code> .</p></td>
</tr>
<tr class="even">
<td><code>searchType</code></td>
<td><p><code>enum ( </code><a href="https://docs.cloud.google.com/agent-registry/reference/mcp/tools_list/search_skills#Input.Schema.SearchType"><code>SearchType</code></a><code> )</code></p>
<p>Optional. The type of search.</p></td>
</tr>
<tr class="odd">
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
<tr class="even">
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
<tr class="odd">
<td><code>pageSize</code></td>
<td><p><code>integer</code></p>
<p>Optional. The maximum number of search results to return per page. The page size is capped at <code>100</code> , even if a larger value is specified. A negative value will result in an <code>INVALID_ARGUMENT</code> error. If unspecified or set to <code>0</code> , a default value of <code>20</code> will be used. The server may return fewer results than requested.</p></td>
</tr>
<tr class="even">
<td><code>pageToken</code></td>
<td><p><code>string</code></p>
<p>Optional. If present, retrieve the next batch of results from the preceding call to this method. <code>page_token</code> must be the value of <code>next_page_token</code> from the previous response. The values of all other method parameters, must be identical to those in the previous call.</p></td>
</tr>
</tbody>
</table>

### SearchType

The type of search to perform. Additional search types may be supported in the future.

| Enums                     |                                                                     |
|---------------------------|---------------------------------------------------------------------|
| `SEARCH_TYPE_UNSPECIFIED` | Invalid search type.                                                |
| `KEYWORD`                 | Search for a keyword across all searchable fields.                  |
| `SEMANTIC`                | Search based on the meaning and intent of a natural language query. |

## Output Schema

Response listing searched Skills.

### SearchSkillsResponse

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

| Fields          |                                                                                                                                                      |
|-----------------|------------------------------------------------------------------------------------------------------------------------------------------------------|
| `skills[]`      | `object ( `[`Skill`](https://docs.cloud.google.com/agent-registry/reference/mcp/tools_list/list_skills#Output.Schema.Skill)` )` Matched Skills list. |
| `nextPageToken` | `string` Query page offset continuation token.                                                                                                       |

### Skill

**JSON representation**

```
{
  "name": string,
  "uid": string,
  "displayName": string,
  "description": string,
  "type": enum (Type),
  "state": enum (State),
  "targetState": enum (TargetState),
  "defaultRevision": string,
  "frontmatter": {
    object (Frontmatter)
  },
  "skillId": string,
  "createTime": string,
  "updateTime": string,
  "publisher": string,
  "initialRevision": {
    object (SkillRevision)
  },
  "scanningConfig": {
    object (ScanningConfig)
  }
}
```

| Fields            |                                                                                                                                                                                                                                                                                                                                                                                                                                  |
|-------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `name`            | `string` Identifier. Resource name of the Skill. Format: `projects/{project}/locations/{location}/skills/{skill}` The `{skill}` segment acts as the resource ID. If the skill is associated with a Publisher, this segment typically uses a hyphenated namespace prefix corresponding to the publisher (e.g., `google-workspace-create-docs` ).                                                                                  |
| `uid`             | `string` Output only. Universally unique identifier (UUID4) for the logical container.                                                                                                                                                                                                                                                                                                                                           |
| `displayName`     | `string` Optional. Human-readable display name of the skill. Maximum length is 128 characters.                                                                                                                                                                                                                                                                                                                                   |
| `description`     | `string` Optional. Brief summary describing the capabilities of the skill. Maximum length is 2048 characters.                                                                                                                                                                                                                                                                                                                    |
| `type`            | `enum ( `[`Type`](https://docs.cloud.google.com/agent-registry/reference/mcp/tools_list/list_skills#Output.Schema.Type)` )` Required. Structural deployment type (SIMPLE leaf vs COMPOSITE bundle).                                                                                                                                                                                                                              |
| `state`           | `enum ( `[`State`](https://docs.cloud.google.com/agent-registry/reference/mcp/tools_list/list_skills#Output.Schema.State)` )` Output only. The system-managed state of the skill.                                                                                                                                                                                                                                                |
| `targetState`     | `enum ( `[`TargetState`](https://docs.cloud.google.com/agent-registry/reference/mcp/tools_list/list_skills#Output.Schema.TargetState)` )` Required. User-managed target state of the skill.                                                                                                                                                                                                                                      |
| `defaultRevision` | `string` Optional. The full resource name of the revision currently served by default (floating track). Format: `projects/{project}/locations/{location}/skills/{skill}/revisions/{revision}`                                                                                                                                                                                                                                    |
| `frontmatter`     | `object ( `[`Frontmatter`](https://docs.cloud.google.com/agent-registry/reference/mcp/tools_list/list_skills#Output.Schema.Frontmatter)` )` Output only. Lightweight frontmatter metadata attributes copied from the default revision.                                                                                                                                                                                           |
| `skillId`         | `string` Output only. A stable, globally unique logical identifier for the skill. It is securely constructed by the backend by combining the associated `publisher` 's verified namespace and the skill's resource ID to enforce strict ownership. For example, the prefix `google-` is reserved exclusively for first-party Google publishers to prevent namespace squatting. Example: `urn:skill:google-workspace:create-docs` |
| `createTime`      | `string ( `[`Timestamp`](https://protobuf.dev/reference/protobuf/google.protobuf/#timestamp)` format)` Output only. Create time. Uses RFC 3339, where generated output will always be Z-normalized and use 0, 3, 6 or 9 fractional digits. Offsets other than "Z" are also accepted. Examples: `"2014-10-02T15:01:23Z"` , `"2014-10-02T15:01:23.045123456Z"` or `"2014-10-02T15:01:23+05:30"` .                                  |
| `updateTime`      | `string ( `[`Timestamp`](https://protobuf.dev/reference/protobuf/google.protobuf/#timestamp)` format)` Output only. Update time. Uses RFC 3339, where generated output will always be Z-normalized and use 0, 3, 6 or 9 fractional digits. Offsets other than "Z" are also accepted. Examples: `"2014-10-02T15:01:23Z"` , `"2014-10-02T15:01:23.045123456Z"` or `"2014-10-02T15:01:23+05:30"` .                                  |
| `publisher`       | `string` Optional. The publisher resource associated with this skill. Format: `projects/{project}/locations/{location}/publishers/{publisher}` The publisher dictates the allowed namespace prefixes for the skill's name and logical `skill_id` (e.g., Publisher `google` authorizes the `google-*` prefix).                                                                                                                    |
| `initialRevision` | `object ( `[`SkillRevision`](https://docs.cloud.google.com/agent-registry/reference/mcp/tools_list/list_skills#Output.Schema.SkillRevision)` )` Optional. Input only. Optional nested initial revision payload to support standard one-shot creation. The server processes this field on input during creation but must never return it in responses.                                                                            |
| `scanningConfig`  | `object ( `[`ScanningConfig`](https://docs.cloud.google.com/agent-registry/reference/mcp/tools_list/list_skills#Output.Schema.ScanningConfig)` )` Optional. Optional. Scanning configuration for the skill.                                                                                                                                                                                                                      |

### Frontmatter

**JSON representation**

```
{
  "name": string,
  "description": string,
  "license": string,
  "compatibility": string,
  "metadata": {
    string: string,
    ...
  }
}
```

| Fields          |                                                                                                                                                                                                                                                   |
|-----------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `name`          | `string` Required. The name of the skill.                                                                                                                                                                                                         |
| `description`   | `string` Required. Functional description.                                                                                                                                                                                                        |
| `license`       | `string` Optional. License.                                                                                                                                                                                                                       |
| `compatibility` | `string` Optional. Environmental dependencies or companion services.                                                                                                                                                                              |
| `metadata`      | `map (key: string, value: string)` Optional. Extensible flattened map mapping custom tags, authors, and version parameters. An object containing a list of `"key": value` pairs. Example: `{ "name": "wrench", "mass": "1.3kg", "count": "3" }` . |

### MetadataEntry

**JSON representation**

```
{
  "key": string,
  "value": string
}
```

| Fields  |          |
|---------|----------|
| `key`   | `string` |
| `value` | `string` |

### Timestamp

**JSON representation**

```
{
  "seconds": string,
  "nanos": integer
}
```

| Fields    |                                                                                                                                                                                                                                                                                                                      |
|-----------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `seconds` | `string ( `[`int64`](https://developers.google.com/discovery/v1/type-format)` format)` Represents seconds of UTC time since Unix epoch 1970-01-01T00:00:00Z. Must be between -62135596800 and 253402300799 inclusive (which corresponds to 0001-01-01T00:00:00Z to 9999-12-31T23:59:59Z).                            |
| `nanos`   | `integer` Non-negative fractions of a second at nanosecond resolution. This field is the nanosecond portion of the duration, not an alternative to seconds. Negative second values with fractions must still have non-negative nanos values that count forward in time. Must be between 0 and 999,999,999 inclusive. |

### SkillRevision

**JSON representation**

```
{
  "name": string,
  "state": enum (State),
  "sha256Hash": string,
  "frontmatter": {
    object (Frontmatter)
  },
  "createTime": string,
  "sizeBytes": string,
  "uid": string,
  "scanResult": {
    object (ScanResult)
  },

  // Union field source can be only one of the following:
  "gcsSource": {
    object (GcsSource)
  },
  "archiveUploadSource": {
    object (ArchiveUploadSource)
  }
  // End of list of possible types for union field source.
}
```

| Fields                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                |                                                                                                                                                                                                                                                                                                                                                                                                                 |
|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `name`                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                | `string` Identifier. Resource name of the SkillRevision. Format: `projects/{project}/locations/{location}/skills/{skill}/revisions/{revision}`                                                                                                                                                                                                                                                                  |
| `state`                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               | `enum ( `[`State`](https://docs.cloud.google.com/agent-registry/reference/mcp/tools_list/list_skills#Output.Schema.State_1)` )` Output only. The system-managed lifecycle state of this revision.                                                                                                                                                                                                               |
| `sha256Hash`                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          | `string` Output only. Cryptographic SHA-256 integrity and deduplication digest of the payload zip.                                                                                                                                                                                                                                                                                                              |
| `frontmatter`                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         | `object ( `[`Frontmatter`](https://docs.cloud.google.com/agent-registry/reference/mcp/tools_list/list_skills#Output.Schema.Frontmatter)` )` Output only. Extracted YAML frontmatter configuration snapshot.                                                                                                                                                                                                     |
| `createTime`                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          | `string ( `[`Timestamp`](https://protobuf.dev/reference/protobuf/google.protobuf/#timestamp)` format)` Output only. Revision creation timestamp. Uses RFC 3339, where generated output will always be Z-normalized and use 0, 3, 6 or 9 fractional digits. Offsets other than "Z" are also accepted. Examples: `"2014-10-02T15:01:23Z"` , `"2014-10-02T15:01:23.045123456Z"` or `"2014-10-02T15:01:23+05:30"` . |
| `sizeBytes`                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                           | `string ( `[`int64`](https://developers.google.com/discovery/v1/type-format)` format)` Output only. Size of the compiled zip payload in bytes (assists client download progress).                                                                                                                                                                                                                               |
| `uid`                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 | `string` Output only. Universally unique identifier (UUID4) for the skill revision.                                                                                                                                                                                                                                                                                                                             |
| `scanResult`                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          | `object ( `[`ScanResult`](https://docs.cloud.google.com/agent-registry/reference/mcp/tools_list/list_skills#Output.Schema.ScanResult)` )` Output only. Scan result of the skill revision.                                                                                                                                                                                                                       |
| Union field `source` . Output only. The storage location pointer. In standard listing, the raw zip bytes are completely excluded. They are streamed separately via a dedicated GetSkillRevision request with `?alt=media` . The physical source pointing to the executable payload. Exactly one source must be provided during creation; otherwise, the server will return an `INVALID_ARGUMENT` error. Size constraints: - Maximum compressed ZIP size: 500 KB - Maximum total uncompressed size: 10 MB - Maximum individual uncompressed file size: 1 MB `source` can be only one of the following: |                                                                                                                                                                                                                                                                                                                                                                                                                 |
| `gcsSource`                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                           | `object ( `[`GcsSource`](https://docs.cloud.google.com/agent-registry/reference/mcp/tools_list/list_skills#Output.Schema.GcsSource)` )` Optional. Immutable. Cloud Storage object generation URI.                                                                                                                                                                                                               |
| `archiveUploadSource`                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 | `object ( `[`ArchiveUploadSource`](https://docs.cloud.google.com/agent-registry/reference/mcp/tools_list/list_skills#Output.Schema.ArchiveUploadSource)` )` Optional. Immutable. Direct write-only raw archive upload source.                                                                                                                                                                                   |
|                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       |                                                                                                                                                                                                                                                                                                                                                                                                                 |

### GcsSource

**JSON representation**

```
{
  "uri": string,
  "generation": string
}
```

| Fields       |                                                                                                                                                                                       |
|--------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `uri`        | `string` Required. Cloud Storage object URI. Format: `gs://{bucket_name}/{object_name}`                                                                                               |
| `generation` | `string ( `[`int64`](https://developers.google.com/discovery/v1/type-format)` format)` Optional. Cloud Storage object generation ID. If not specified, the latest generation is used. |

### ArchiveUploadSource

**JSON representation**

```
{
  "archiveContent": string
}
```

| Fields           |                                                                                                                                                                                                                  |
|------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `archiveContent` | `string ( `[`bytes`](https://developers.google.com/discovery/v1/type-format)` format)` Required. Input only. Write-only raw ZIP/TAR archive payload bytes containing the skill package. A base64-encoded string. |

### ScanResult

**JSON representation**

```
{
  "scanState": enum (ScanState),
  "scanTime": string,
  "errorMessage": string,
  "findings": [
    string
  ]
}
```

| Fields         |                                                                                                                                                                                                                                                                                                                                                                                                                          |
|----------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `scanState`    | `enum ( `[`ScanState`](https://docs.cloud.google.com/agent-registry/reference/mcp/tools_list/list_skills#Output.Schema.ScanState)` )` Output only. The state of the vulnerability check.                                                                                                                                                                                                                                 |
| `scanTime`     | `string ( `[`Timestamp`](https://protobuf.dev/reference/protobuf/google.protobuf/#timestamp)` format)` Output only. The time when the scan was completed. Uses RFC 3339, where generated output will always be Z-normalized and use 0, 3, 6 or 9 fractional digits. Offsets other than "Z" are also accepted. Examples: `"2014-10-02T15:01:23Z"` , `"2014-10-02T15:01:23.045123456Z"` or `"2014-10-02T15:01:23+05:30"` . |
| `errorMessage` | `string` Output only. The error message if the scan failed.                                                                                                                                                                                                                                                                                                                                                              |
| `findings[]`   | `string` Output only. The finding resource names for the skill revision.                                                                                                                                                                                                                                                                                                                                                 |

### ScanningConfig

**JSON representation**

```
{
  "policy": enum (Policy)
}
```

| Fields   |                                                                                                                                                                         |
|----------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `policy` | `enum ( `[`Policy`](https://docs.cloud.google.com/agent-registry/reference/mcp/tools_list/list_skills#Output.Schema.Policy)` )` Optional. The security scanning policy. |

### Type

The structural type of the Skill.

| Enums              |                                                                         |
|--------------------|-------------------------------------------------------------------------|
| `TYPE_UNSPECIFIED` | Default value. This value is unused.                                    |
| `SIMPLE`           | A standard, leaf executable skill containing natural language and code. |

### State

System-managed state.

| Enums                  |                                                                    |
|------------------------|--------------------------------------------------------------------|
| `STATE_UNSPECIFIED`    | Default value. This value is unused.                               |
| `STATE_CREATING`       | The skill is being created. It is not served.                      |
| `STATE_DRAFT`          | The skill is in draft, or lacks a valid payload. It is not served. |
| `STATE_ACTIVE`         | The skill is active and is served.                                 |
| `STATE_DISABLED`       | The skill is disabled and is not served.                           |
| `STATE_DEPRECATED`     | The skill is deprecated. It is served, but emits warnings.         |
| `STATE_DECOMMISSIONED` | The skill is decommissioned and is not served.                     |
| `STATE_DELETING`       | The skill is being deleted. It is not served.                      |

### TargetState

User-configurable target state.

| Enums                         |                                                                      |
|-------------------------------|----------------------------------------------------------------------|
| `TARGET_STATE_UNSPECIFIED`    | Default value. This value is unused.                                 |
| `TARGET_STATE_DRAFT`          | The skill is in draft and cannot be served.                          |
| `TARGET_STATE_ACTIVE`         | The skill is active and can be served.                               |
| `TARGET_STATE_DISABLED`       | The skill is disabled and cannot be served.                          |
| `TARGET_STATE_DEPRECATED`     | The skill is deprecated. It can still be served, but emits warnings. |
| `TARGET_STATE_DECOMMISSIONED` | The skill is decommissioned and cannot be served.                    |

### State

System-managed computed state.

| Enums               |                                           |
|---------------------|-------------------------------------------|
| `STATE_UNSPECIFIED` | Default value. This value is unused.      |
| `CREATING`          | The revision is being created.            |
| `ACTIVE`            | The revision is active.                   |
| `FAILED`            | The revision failed to compile or ingest. |
| `DELETING`          | The revision is being deleted.            |

### ScanState

Represents the lifecycle state of the vulnerability scan.

| Enums                    |                                                                     |
|--------------------------|---------------------------------------------------------------------|
| `SCAN_STATE_UNSPECIFIED` | Should not be used.                                                 |
| `FAILED`                 | The underlying scanning system failed to execute the scan.          |
| `UNSUPPORTED_FORMAT`     | The uploaded artifact format is unsupported by the scanning system. |
| `SUCCEEDED`              | The scan has completed successfully.                                |
| `DISABLED`               | The scan was disabled.                                              |
| `RUNNING`                | The scan is running.                                                |

### Policy

Defines the policy for security scanning.

This enum is not frozen; new values may be added in the future.

| Enums                 |                                                                                     |
|-----------------------|-------------------------------------------------------------------------------------|
| `POLICY_UNSPECIFIED`  | Default value. Inherits system default (ENABLED_BLOCKING).                          |
| `DISABLED`            | Bypasses scanning.                                                                  |
| `ENABLED_BLOCKING`    | Scans the skill package and blocks download if security or safety issues are found. |
| `ENABLED_NONBLOCKING` | Scans the skill package in audit mode without blocking downloads.                   |

### Tool Annotations

[Tool annotations](https://modelcontextprotocol.io/specification/latest/schema#toolannotations) are sent to MCP clients to describe the basic risk of a given tool. Most clients treat these hints as untrusted, but they can be used to decide when a confirmation prompt might be sent to a user.

Along with the title string, the following boolean hints are defined as follows:

- `readOnlyHint` : If true, the tool doesn't modify its environment. Default: false.
- `destructiveHint` : If true, then the tool can perform destructive actions. If false, then the tool can only perform additive actions. Default: true.
- `idempotentHint` : If true, then calling the tool repeatedly with the same arguments will have no additional effect on its environment. Default: false.
- `openWorldHint` : If true, then the tool can interact with an 'open world' of external entities. If false, then the tool can only interact with internal entities. For example, a web search tool would be open world, while a memory tool would not be open world.

Destructive Hint: ❌ \| Idempotent Hint: ✅ \| Read Only Hint: ✅ \| Open World Hint: ❌
