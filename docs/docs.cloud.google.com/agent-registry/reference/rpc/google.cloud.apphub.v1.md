---
name: documents/docs.cloud.google.com/agent-registry/reference/rpc/google.cloud.apphub.v1
uri: https://docs.cloud.google.com/agent-registry/reference/rpc/google.cloud.apphub.v1
title: Package google.cloud.apphub.v1
description: A centralized catalog for discovering and registering agents and MCP servers.
data_source: docs.cloud.google.com
---

## Index

- [`ApplicationProperties`](https://docs.cloud.google.com/agent-registry/reference/rpc/google.cloud.apphub.v1#google.cloud.apphub.v1.ApplicationProperties) (message)
- [`Attributes`](https://docs.cloud.google.com/agent-registry/reference/rpc/google.cloud.apphub.v1#google.cloud.apphub.v1.Attributes) (message)
- [`ContactInfo`](https://docs.cloud.google.com/agent-registry/reference/rpc/google.cloud.apphub.v1#google.cloud.apphub.v1.ContactInfo) (message)
- [`Criticality`](https://docs.cloud.google.com/agent-registry/reference/rpc/google.cloud.apphub.v1#google.cloud.apphub.v1.Criticality) (message)
- [`Criticality.Type`](https://docs.cloud.google.com/agent-registry/reference/rpc/google.cloud.apphub.v1#google.cloud.apphub.v1.Criticality.Type) (enum)
- [`Environment`](https://docs.cloud.google.com/agent-registry/reference/rpc/google.cloud.apphub.v1#google.cloud.apphub.v1.Environment) (message)
- [`Environment.Type`](https://docs.cloud.google.com/agent-registry/reference/rpc/google.cloud.apphub.v1#google.cloud.apphub.v1.Environment.Type) (enum)
- [`ExtendedMetadata`](https://docs.cloud.google.com/agent-registry/reference/rpc/google.cloud.apphub.v1#google.cloud.apphub.v1.ExtendedMetadata) (message)

## ApplicationProperties

Additional system properties of an Application.

| Fields              |                                                                                                                                                                                                                                                                                                                                                                                                                   |
|---------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `extended_metadata` | `map<string, `[`ExtendedMetadata`](https://docs.cloud.google.com/agent-registry/reference/rpc/google.cloud.apphub.v1#google.cloud.apphub.v1.ExtendedMetadata)` >` Output only. Additional metadata specific to the App Hub application. The key is a string that identifies the type of metadata and the value is the metadata contents specific to that type. Key format: `apphub.googleapis.com/{metadataType}` |

## Attributes

Consumer provided attributes.

| Fields               |                                                                                                                                                                                                                      |
|----------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `criticality`        | [`Criticality`](https://docs.cloud.google.com/agent-registry/reference/rpc/google.cloud.apphub.v1#google.cloud.apphub.v1.Criticality) Optional. User-defined criticality information.                                |
| `environment`        | [`Environment`](https://docs.cloud.google.com/agent-registry/reference/rpc/google.cloud.apphub.v1#google.cloud.apphub.v1.Environment) Optional. User-defined environment information.                                |
| `developer_owners[]` | [`ContactInfo`](https://docs.cloud.google.com/agent-registry/reference/rpc/google.cloud.apphub.v1#google.cloud.apphub.v1.ContactInfo) Optional. Developer team that owns development and coding.                     |
| `operator_owners[]`  | [`ContactInfo`](https://docs.cloud.google.com/agent-registry/reference/rpc/google.cloud.apphub.v1#google.cloud.apphub.v1.ContactInfo) Optional. Operator team that ensures runtime and operations.                   |
| `business_owners[]`  | [`ContactInfo`](https://docs.cloud.google.com/agent-registry/reference/rpc/google.cloud.apphub.v1#google.cloud.apphub.v1.ContactInfo) Optional. Business team that ensures user needs are met and value is delivered |

## ContactInfo

Contact information of stakeholders.

| Fields         |                                                                                |
|----------------|--------------------------------------------------------------------------------|
| `display_name` | `string` Optional. Contact's name. Can have a maximum length of 63 characters. |
| `email`        | `string` Required. Email address of the contacts.                              |

## Criticality

Criticality of the Application, Service, or Workload

| Fields |                                                                                                                                                                 |
|--------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `type` | [`Type`](https://docs.cloud.google.com/agent-registry/reference/rpc/google.cloud.apphub.v1#google.cloud.apphub.v1.Criticality.Type) Required. Criticality Type. |

## Type

Criticality Type.

| Enums              |                                                    |
|--------------------|----------------------------------------------------|
| `TYPE_UNSPECIFIED` | Unspecified type.                                  |
| `MISSION_CRITICAL` | Mission critical service, application or workload. |
| `HIGH`             | High impact.                                       |
| `MEDIUM`           | Medium impact.                                     |
| `LOW`              | Low impact.                                        |

## Environment

Environment of the Application, Service, or Workload

| Fields |                                                                                                                                                                 |
|--------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `type` | [`Type`](https://docs.cloud.google.com/agent-registry/reference/rpc/google.cloud.apphub.v1#google.cloud.apphub.v1.Environment.Type) Required. Environment Type. |

## Type

Environment Type.

| Enums              |                          |
|--------------------|--------------------------|
| `TYPE_UNSPECIFIED` | Unspecified type.        |
| `PRODUCTION`       | Production environment.  |
| `STAGING`          | Staging environment.     |
| `TEST`             | Test environment.        |
| `DEVELOPMENT`      | Development environment. |

## ExtendedMetadata

Additional metadata for a Service or Workload.

| Fields            |                                                                                                                 |
|-------------------|-----------------------------------------------------------------------------------------------------------------|
| `metadata_struct` | [`Struct`](https://protobuf.dev/reference/protobuf/google.protobuf/#struct) Output only. The metadata contents. |
