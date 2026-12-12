---
name: documents/docs.cloud.google.com/agent-registry/reference/rest/v1alpha/Frontmatter
uri: https://docs.cloud.google.com/agent-registry/reference/rest/v1alpha/Frontmatter
title: Frontmatter
description: A centralized catalog for discovering and registering agents and MCP servers.
data_source: docs.cloud.google.com
---

- [JSON representation](https://docs.cloud.google.com/agent-registry/reference/rest/v1alpha/Frontmatter#SCHEMA_REPRESENTATION)

Structured metadata attributes extracted from the package's local SKILL.md frontmatter.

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
