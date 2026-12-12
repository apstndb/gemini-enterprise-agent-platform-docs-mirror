---
name: documents/docs.cloud.google.com/agent-registry/reference/agentregistryendpoint/rest/v1/projects.locations.aiApplications.agents
uri: https://docs.cloud.google.com/agent-registry/reference/agentregistryendpoint/rest/v1/projects.locations.aiApplications.agents
title: 'REST Resource: projects.locations.aiApplications.agents'
description: A centralized catalog for discovering and registering agents and MCP servers.
data_source: docs.cloud.google.com
---

- [Resource: Agent](https://docs.cloud.google.com/agent-registry/reference/agentregistryendpoint/rest/v1/projects.locations.aiApplications.agents#Agent)
  - [JSON representation](https://docs.cloud.google.com/agent-registry/reference/agentregistryendpoint/rest/v1/projects.locations.aiApplications.agents#Agent.SCHEMA_REPRESENTATION)
- [Protocol](https://docs.cloud.google.com/agent-registry/reference/agentregistryendpoint/rest/v1/projects.locations.aiApplications.agents#Protocol)
  - [JSON representation](https://docs.cloud.google.com/agent-registry/reference/agentregistryendpoint/rest/v1/projects.locations.aiApplications.agents#Protocol.SCHEMA_REPRESENTATION)
- [Type](https://docs.cloud.google.com/agent-registry/reference/agentregistryendpoint/rest/v1/projects.locations.aiApplications.agents#Type)
- [Skill](https://docs.cloud.google.com/agent-registry/reference/agentregistryendpoint/rest/v1/projects.locations.aiApplications.agents#Skill)
  - [JSON representation](https://docs.cloud.google.com/agent-registry/reference/agentregistryendpoint/rest/v1/projects.locations.aiApplications.agents#Skill.SCHEMA_REPRESENTATION)
- [Card](https://docs.cloud.google.com/agent-registry/reference/agentregistryendpoint/rest/v1/projects.locations.aiApplications.agents#Card)
  - [JSON representation](https://docs.cloud.google.com/agent-registry/reference/agentregistryendpoint/rest/v1/projects.locations.aiApplications.agents#Card.SCHEMA_REPRESENTATION)
- [Type](https://docs.cloud.google.com/agent-registry/reference/agentregistryendpoint/rest/v1/projects.locations.aiApplications.agents#Type_1)
- [Methods](https://docs.cloud.google.com/agent-registry/reference/agentregistryendpoint/rest/v1/projects.locations.aiApplications.agents#METHODS_SUMMARY)

## Resource: Agent

Represents an Agent. "A2A" below refers to the Agent-to-Agent protocol.

**JSON representation**

```
{
  "name": string,
  "agentId": string,
  "location": string,
  "displayName": string,
  "description": string,
  "version": string,
  "protocols": [
    {
      object (Protocol)
    }
  ],
  "skills": [
    {
      object (Skill)
    }
  ],
  "uid": string,
  "createTime": string,
  "updateTime": string,
  "attributes": {
    string: {
      object
    },
    ...
  },
  "card": {
    object (Card)
  }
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
<td><code>name</code></td>
<td><p><code>string</code></p>
<p>Identifier. The resource name of an Agent. Format: <code>projects/{project}/locations/{location}/agents/{agent}</code> .</p></td>
</tr>
<tr class="even">
<td><code>agentId</code></td>
<td><p><code>string</code></p>
<p>Output only. A stable, globally unique identifier for agents.</p></td>
</tr>
<tr class="odd">
<td><code>location</code></td>
<td><p><code>string</code></p>
<p>Output only. The location where agent is hosted. The value is defined by the hosting environment (i.e. cloud provider).</p></td>
</tr>
<tr class="even">
<td><code>displayName</code></td>
<td><p><code>string</code></p>
<p>Output only. The display name of the agent, often obtained from the A2A Agent Card.</p></td>
</tr>
<tr class="odd">
<td><code>description</code></td>
<td><p><code>string</code></p>
<p>Output only. The description of the Agent, often obtained from the A2A Agent Card. Empty if Agent Card has no description.</p></td>
</tr>
<tr class="even">
<td><code>version</code></td>
<td><p><code>string</code></p>
<p>Output only. The version of the Agent, often obtained from the A2A Agent Card. Empty if Agent Card has no version or agent is not an A2A Agent.</p></td>
</tr>
<tr class="odd">
<td><code>protocols[]</code></td>
<td><p><code>object ( </code><a href="https://docs.cloud.google.com/agent-registry/reference/agentregistryendpoint/rest/v1/projects.locations.aiApplications.agents#Protocol"><code>Protocol</code></a><code> )</code></p>
<p>Output only. The connection details for the Agent.</p></td>
</tr>
<tr class="even">
<td><code>skills[]</code></td>
<td><p><code>object ( </code><a href="https://docs.cloud.google.com/agent-registry/reference/agentregistryendpoint/rest/v1/projects.locations.aiApplications.agents#Skill"><code>Skill</code></a><code> )</code></p>
<p>Output only. Skills the agent possesses, often obtained from the A2A Agent Card.</p></td>
</tr>
<tr class="odd">
<td><code>uid</code></td>
<td><p><code>string</code></p>
<p>Output only. A universally unique identifier for the Agent.</p></td>
</tr>
<tr class="even">
<td><code>createTime</code></td>
<td><p><code>string ( </code><a href="https://protobuf.dev/reference/protobuf/google.protobuf/#timestamp"><code>Timestamp</code></a><code> format)</code></p>
<p>Output only. Create time.</p>
<p>Uses RFC 3339, where generated output will always be Z-normalized and use 0, 3, 6 or 9 fractional digits. Offsets other than "Z" are also accepted. Examples: <code>"2014-10-02T15:01:23Z"</code> , <code>"2014-10-02T15:01:23.045123456Z"</code> or <code>"2014-10-02T15:01:23+05:30"</code> .</p></td>
</tr>
<tr class="odd">
<td><code>updateTime</code></td>
<td><p><code>string ( </code><a href="https://protobuf.dev/reference/protobuf/google.protobuf/#timestamp"><code>Timestamp</code></a><code> format)</code></p>
<p>Output only. Update time.</p>
<p>Uses RFC 3339, where generated output will always be Z-normalized and use 0, 3, 6 or 9 fractional digits. Offsets other than "Z" are also accepted. Examples: <code>"2014-10-02T15:01:23Z"</code> , <code>"2014-10-02T15:01:23.045123456Z"</code> or <code>"2014-10-02T15:01:23+05:30"</code> .</p></td>
</tr>
<tr class="even">
<td><code>attributes</code></td>
<td><p><code>map (key: string, value: object ( </code><a href="https://protobuf.dev/reference/protobuf/google.protobuf/#struct"><code>Struct</code></a><code> format))</code></p>
<p>Output only. Attributes of the Agent. Valid values:</p>
<ul>
<li><code>agentregistry.googleapis.com/system/Framework</code> : {"framework": "google-adk"} - the agent framework used to develop the Agent. Example values: "google-adk", "langchain", "custom".</li>
<li><code>agentregistry.googleapis.com/system/RuntimeIdentity</code> : {"principal": "principal://..."} - the runtime identity associated with the Agent.</li>
<li><code>agentregistry.googleapis.com/system/RuntimeReference</code> : {"uri": "//..."}</li>
<li>the URI of the underlying resource hosting the Agent, for example, the Reasoning Engine URI.</li>
</ul>
<p>An object containing a list of <code>"key": value</code> pairs. Example: <code>{ "name": "wrench", "mass": "1.3kg", "count": "3" }</code> .</p></td>
</tr>
<tr class="odd">
<td><code>card</code></td>
<td><p><code>object ( </code><a href="https://docs.cloud.google.com/agent-registry/reference/agentregistryendpoint/rest/v1/projects.locations.aiApplications.agents#Card"><code>Card</code></a><code> )</code></p>
<p>Output only. Full Agent Card payload, when available.</p></td>
</tr>
</tbody>
</table>

## Protocol

Represents the protocol of an Agent.

**JSON representation**

```
{
  "type": enum (Type),
  "protocolVersion": string,
  "interfaces": [
    {
      object (Interface)
    }
  ]
}
```

| Fields            |                                                                                                                                                                                                  |
|-------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `type`            | `enum ( `[`Type`](https://docs.cloud.google.com/agent-registry/reference/agentregistryendpoint/rest/v1/projects.locations.aiApplications.agents#Type)` )` Output only. The type of the protocol. |
| `protocolVersion` | `string` Output only. The version of the protocol, for example, the A2A Agent Card version.                                                                                                      |
| `interfaces[]`    | `object ( `[`Interface`](https://docs.cloud.google.com/agent-registry/reference/agentregistryendpoint/rest/v1/Interface)` )` Output only. The connection details for the Agent.                  |

## Type

The type of the protocol.

| Enums              |                                                                       |
|--------------------|-----------------------------------------------------------------------|
| `TYPE_UNSPECIFIED` | Unspecified type.                                                     |
| `A2A_AGENT`        | The interfaces point to an A2A Agent following the A2A specification. |
| `CUSTOM`           | Agent does not follow any standard protocol.                          |

## Skill

Represents the skills of an Agent.

**JSON representation**

```
{
  "id": string,
  "name": string,
  "description": string,
  "tags": [
    string
  ],
  "examples": [
    string
  ]
}
```

| Fields        |                                                                           |
|---------------|---------------------------------------------------------------------------|
| `id`          | `string` Output only. A unique identifier for the agent's skill.          |
| `name`        | `string` Output only. A human-readable name for the agent's skill.        |
| `description` | `string` Output only. A more detailed description of the skill.           |
| `tags[]`      | `string` Output only. Keywords describing the skill.                      |
| `examples[]`  | `string` Output only. Example prompts or scenarios this skill can handle. |

## Card

Full Agent Card payload, often obtained from the A2A Agent Card.

**JSON representation**

```
{
  "type": enum (Type),
  "content": {
    object
  }
}
```

| Fields    |                                                                                                                                                                                                  |
|-----------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `type`    | `enum ( `[`Type`](https://docs.cloud.google.com/agent-registry/reference/agentregistryendpoint/rest/v1/projects.locations.aiApplications.agents#Type_1)` )` Output only. The type of agent card. |
| `content` | `object ( `[`Struct`](https://protobuf.dev/reference/protobuf/google.protobuf/#struct)` format)` Output only. The content of the agent card.                                                     |

## Type

Represents the type of the agent card.

| Enums              |                                               |
|--------------------|-----------------------------------------------|
| `TYPE_UNSPECIFIED` | Unspecified type.                             |
| `A2A_AGENT_CARD`   | Indicates that the card is an A2A Agent Card. |

| Methods                                                                                                                                      |                                                                           |
|----------------------------------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------|
| [`list`](https://docs.cloud.google.com/agent-registry/reference/agentregistryendpoint/rest/v1/projects.locations.aiApplications.agents/list) | Lists agents active within the localized dataplane of the AI Application. |
