---
name: documents/docs.cloud.google.com/agent-registry/reference/mcp/tools_list/list_skill_revisions
uri: https://docs.cloud.google.com/agent-registry/reference/mcp/tools_list/list_skill_revisions
title: 'MCP Tools Reference: agentregistry.googleapis.com'
description: A centralized catalog for discovering and registering agents and MCP servers.
data_source: docs.cloud.google.com
---

## Tool: `list_skill_revisions`

Return a paginated list of revisions for a specific skill.

The following code sample shows how to use `curl` to call the `list_skill_revisions` MCP tool.

**Curl Request**

```bash
curl --location 'https://agentregistry.googleapis.com/mcp' \
--header 'content-type: application/json' \
--header 'accept: application/json, text/event-stream' \
--data '{
  "method": "tools/call",
  "params": {
    "name": "list_skill_revisions",
    "arguments": {
      // Provide these details according to the MCP tool specification.
    }
  },
  "jsonrpc": "2.0",
  "id": 1
}'
```

## Input Schema

Requesting a list of Revisions under a Skill.

### ListSkillRevisionsRequest

**JSON representation**

```
{
  "parent": string,
  "pageSize": integer,
  "pageToken": string
}
```

| Fields      |                                                            |
|-------------|------------------------------------------------------------|
| `parent`    | `string` Required. Parent logical container name to query. |
| `pageSize`  | `integer` Optional. Page limit size.                       |
| `pageToken` | `string` Optional. Page offset token.                      |

## Output Schema

Response listing Revisions.

### ListSkillRevisionsResponse

**JSON representation**

```
{
  "skillRevisions": [
    {
      object (SkillRevision)
    }
  ],
  "nextPageToken": string
}
```

| Fields             |                                                                                                                                                                                 |
|--------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `skillRevisions[]` | `object ( `[`SkillRevision`](https://docs.cloud.google.com/agent-registry/reference/mcp/tools_list/list_skills#Output.Schema.SkillRevision)` )` Returned version snapshot list. |
| `nextPageToken`    | `string` Page offset continuation token.                                                                                                                                        |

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

### Tool Annotations

[Tool annotations](https://modelcontextprotocol.io/specification/latest/schema#toolannotations) are sent to MCP clients to describe the basic risk of a given tool. Most clients treat these hints as untrusted, but they can be used to decide when a confirmation prompt might be sent to a user.

Along with the title string, the following boolean hints are defined as follows:

- `readOnlyHint` : If true, the tool doesn't modify its environment. Default: false.
- `destructiveHint` : If true, then the tool can perform destructive actions. If false, then the tool can only perform additive actions. Default: true.
- `idempotentHint` : If true, then calling the tool repeatedly with the same arguments will have no additional effect on its environment. Default: false.
- `openWorldHint` : If true, then the tool can interact with an 'open world' of external entities. If false, then the tool can only interact with internal entities. For example, a web search tool would be open world, while a memory tool would not be open world.

Destructive Hint: ❌ \| Idempotent Hint: ✅ \| Read Only Hint: ✅ \| Open World Hint: ❌
