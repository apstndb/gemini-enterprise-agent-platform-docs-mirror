---
name: documents/docs.cloud.google.com/agent-registry/reference/rest/v1alpha/projects.locations.skills.revisions
uri: https://docs.cloud.google.com/agent-registry/reference/rest/v1alpha/projects.locations.skills.revisions
title: 'REST Resource: projects.locations.skills.revisions'
description: A centralized catalog for discovering and registering agents and MCP servers.
data_source: docs.cloud.google.com
---

- [Resource: SkillRevision](https://docs.cloud.google.com/agent-registry/reference/rest/v1alpha/projects.locations.skills.revisions#SkillRevision)
  - [JSON representation](https://docs.cloud.google.com/agent-registry/reference/rest/v1alpha/projects.locations.skills.revisions#SkillRevision.SCHEMA_REPRESENTATION)
  - [GcsSource](https://docs.cloud.google.com/agent-registry/reference/rest/v1alpha/projects.locations.skills.revisions#SkillRevision.GcsSource)
    - [JSON representation](https://docs.cloud.google.com/agent-registry/reference/rest/v1alpha/projects.locations.skills.revisions#SkillRevision.GcsSource.SCHEMA_REPRESENTATION)
  - [ArchiveUploadSource](https://docs.cloud.google.com/agent-registry/reference/rest/v1alpha/projects.locations.skills.revisions#SkillRevision.ArchiveUploadSource)
    - [JSON representation](https://docs.cloud.google.com/agent-registry/reference/rest/v1alpha/projects.locations.skills.revisions#SkillRevision.ArchiveUploadSource.SCHEMA_REPRESENTATION)
  - [State](https://docs.cloud.google.com/agent-registry/reference/rest/v1alpha/projects.locations.skills.revisions#SkillRevision.State)
  - [ScanResult](https://docs.cloud.google.com/agent-registry/reference/rest/v1alpha/projects.locations.skills.revisions#SkillRevision.ScanResult)
    - [JSON representation](https://docs.cloud.google.com/agent-registry/reference/rest/v1alpha/projects.locations.skills.revisions#SkillRevision.ScanResult.SCHEMA_REPRESENTATION)
  - [ScanState](https://docs.cloud.google.com/agent-registry/reference/rest/v1alpha/projects.locations.skills.revisions#SkillRevision.ScanState)
- [Methods](https://docs.cloud.google.com/agent-registry/reference/rest/v1alpha/projects.locations.skills.revisions#METHODS_SUMMARY)

## Resource: SkillRevision

Represents an immutable, versioned snapshot of a Skill package.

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

  // The following is a list of mutually exclusive fields. At most one of the
  // fields will be set in a response:
  "gcsSource": {
    object (GcsSource)
  },
  "archiveUploadSource": {
    object (ArchiveUploadSource)
  }
  // End of mutually exclusive fields.
}
```

| Fields                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         |                                                                                                                                                                                                                                                                                                                                                                                                                 |
|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `name`                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         | `string` Identifier. Resource name of the SkillRevision. Format: `projects/{project}/locations/{location}/skills/{skill}/revisions/{revision}`                                                                                                                                                                                                                                                                  |
| `state`                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                        | `enum ( `[`State`](https://docs.cloud.google.com/agent-registry/reference/rest/v1alpha/projects.locations.skills.revisions#SkillRevision.State)` )` Output only. The system-managed lifecycle state of this revision.                                                                                                                                                                                           |
| `sha256Hash`                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                   | `string` Output only. Cryptographic SHA-256 integrity and deduplication digest of the payload zip.                                                                                                                                                                                                                                                                                                              |
| `frontmatter`                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  | `object ( `[`Frontmatter`](https://docs.cloud.google.com/agent-registry/reference/rest/v1alpha/Frontmatter)` )` Output only. Extracted YAML frontmatter configuration snapshot.                                                                                                                                                                                                                                 |
| `createTime`                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                   | `string ( `[`Timestamp`](https://protobuf.dev/reference/protobuf/google.protobuf/#timestamp)` format)` Output only. Revision creation timestamp. Uses RFC 3339, where generated output will always be Z-normalized and use 0, 3, 6 or 9 fractional digits. Offsets other than "Z" are also accepted. Examples: `"2014-10-02T15:01:23Z"` , `"2014-10-02T15:01:23.045123456Z"` or `"2014-10-02T15:01:23+05:30"` . |
| `sizeBytes`                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    | `string ( `[`int64`](https://developers.google.com/discovery/v1/type-format)` format)` Output only. Size of the compiled zip payload in bytes (assists client download progress).                                                                                                                                                                                                                               |
| `uid`                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          | `string` Output only. Universally unique identifier (UUID4) for the skill revision.                                                                                                                                                                                                                                                                                                                             |
| `scanResult`                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                   | `object ( `[`ScanResult`](https://docs.cloud.google.com/agent-registry/reference/rest/v1alpha/projects.locations.skills.revisions#SkillRevision.ScanResult)` )` Output only. Scan result of the skill revision.                                                                                                                                                                                                 |
| Output only. The storage location pointer. In standard listing, the raw zip bytes are completely excluded. They are streamed separately via a dedicated GetSkillRevision request with `?alt=media` . The physical source pointing to the executable payload. Exactly one source must be provided during creation; otherwise, the server will return an `INVALID_ARGUMENT` error. Size constraints: - Maximum compressed ZIP size: 500 KB - Maximum total uncompressed size: 10 MB - Maximum individual uncompressed file size: 1 MB The following is a list of mutually exclusive fields. At most one of the fields will be set in a response: |                                                                                                                                                                                                                                                                                                                                                                                                                 |
| `gcsSource`                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    | `object ( `[`GcsSource`](https://docs.cloud.google.com/agent-registry/reference/rest/v1alpha/projects.locations.skills.revisions#SkillRevision.GcsSource)` )` Optional. Immutable. Cloud Storage object generation URI.                                                                                                                                                                                         |
| `archiveUploadSource`                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          | `object ( `[`ArchiveUploadSource`](https://docs.cloud.google.com/agent-registry/reference/rest/v1alpha/projects.locations.skills.revisions#SkillRevision.ArchiveUploadSource)` )` Optional. Immutable. Direct write-only raw archive upload source.                                                                                                                                                             |
| End of mutually exclusive fields.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                              |                                                                                                                                                                                                                                                                                                                                                                                                                 |

### GcsSource

Specifications for Cloud Storage objects.

**JSON representation**

```
{
  "uri": string,
  "generation": string
}
```

| Fields       |                                                                                                                                                                                       |
|--------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `uri`        | `string` Required. Cloud Storage object URI. Format: `gs://{bucketName}/{objectName}`                                                                                                 |
| `generation` | `string ( `[`int64`](https://developers.google.com/discovery/v1/type-format)` format)` Optional. Cloud Storage object generation ID. If not specified, the latest generation is used. |

### ArchiveUploadSource

Direct write-only raw archive payload upload.

**JSON representation**

```
{
  "archiveContent": string
}
```

| Fields           |                                                                                                                                                                                                                  |
|------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `archiveContent` | `string ( `[`bytes`](https://developers.google.com/discovery/v1/type-format)` format)` Required. Input only. Write-only raw ZIP/TAR archive payload bytes containing the skill package. A base64-encoded string. |

### State

System-managed computed state.

| Enums               |                                           |
|---------------------|-------------------------------------------|
| `STATE_UNSPECIFIED` | Default value. This value is unused.      |
| `CREATING`          | The revision is being created.            |
| `ACTIVE`            | The revision is active.                   |
| `FAILED`            | The revision failed to compile or ingest. |
| `DELETING`          | The revision is being deleted.            |

### ScanResult

Scan result of the skill revision.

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
| `scanState`    | `enum ( `[`ScanState`](https://docs.cloud.google.com/agent-registry/reference/rest/v1alpha/projects.locations.skills.revisions#SkillRevision.ScanState)` )` Output only. The state of the vulnerability check.                                                                                                                                                                                                           |
| `scanTime`     | `string ( `[`Timestamp`](https://protobuf.dev/reference/protobuf/google.protobuf/#timestamp)` format)` Output only. The time when the scan was completed. Uses RFC 3339, where generated output will always be Z-normalized and use 0, 3, 6 or 9 fractional digits. Offsets other than "Z" are also accepted. Examples: `"2014-10-02T15:01:23Z"` , `"2014-10-02T15:01:23.045123456Z"` or `"2014-10-02T15:01:23+05:30"` . |
| `errorMessage` | `string` Output only. The error message if the scan failed.                                                                                                                                                                                                                                                                                                                                                              |
| `findings[]`   | `string` Output only. The finding resource names for the skill revision.                                                                                                                                                                                                                                                                                                                                                 |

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

| Methods                                                                                                                    |                                                                                             |
|----------------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------|
| [`create`](https://docs.cloud.google.com/agent-registry/reference/rest/v1alpha/projects.locations.skills.revisions/create) | Creates a new immutable revision and triggers validation pipelines.                         |
| [`delete`](https://docs.cloud.google.com/agent-registry/reference/rest/v1alpha/projects.locations.skills.revisions/delete) | Deletes a specific revision (restricted to admins to purge accidentally committed secrets). |
| [`get`](https://docs.cloud.google.com/agent-registry/reference/rest/v1alpha/projects.locations.skills.revisions/get)       | Gets details of a single immutable Revision.                                                |
| [`list`](https://docs.cloud.google.com/agent-registry/reference/rest/v1alpha/projects.locations.skills.revisions/list)     | Lists all revisions belonging to a parent Skill.                                            |
