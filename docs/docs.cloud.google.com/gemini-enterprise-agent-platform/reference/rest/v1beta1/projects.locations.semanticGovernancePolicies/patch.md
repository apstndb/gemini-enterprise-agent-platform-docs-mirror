---
name: documents/docs.cloud.google.com/gemini-enterprise-agent-platform/reference/rest/v1beta1/projects.locations.semanticGovernancePolicies/patch
uri: https://docs.cloud.google.com/gemini-enterprise-agent-platform/reference/rest/v1beta1/projects.locations.semanticGovernancePolicies/patch
title: 'Method: semanticGovernancePolicies.patch'
description: Gemini platform is a central console designed for platform and security administrators to build, scale, monitor, optimize, and govern the entire lifecycle of AI agents.
data_source: docs.cloud.google.com
---

**Full name** : projects.locations.semanticGovernancePolicies.patch

Updates a SemanticGovernancePolicy.

### Endpoint

patch `https: / /{service-endpoint} /v1beta1 /{semanticGovernancePolicy.name}`  

`PATCH https://{service-endpoint}/v1beta1/{semanticGovernancePolicy.name}`

Where `{service-endpoint}` is one of the [supported service endpoints](https://docs.cloud.google.com/gemini-enterprise-agent-platform/reference/rest#rest_endpoints) .

### Path parameters

`semanticGovernancePolicy.name` `string`

Identifier. Resource name of the SemanticGovernancePolicy.

### Query parameters

`updateMask` `string ( `[`FieldMask`](https://protobuf.dev/reference/protobuf/google.protobuf/#field-mask)` format)`

Optional. `updateMask` is used to specify the fields to be overwritten in the SemanticGovernancePolicy resource by the update. The fields specified in the `updateMask` are relative to the resource, not the full request. A field will be overwritten if it is in the mask. If the mask is not present, then all fields that are populated in the request message will be overwritten. Set the `updateMask` to `*` to override all fields.

This is a comma-separated list of fully qualified names of fields. Example: `"user.displayName,photo"` .

`validateOnly` `boolean`

Optional. If true, validate the request as the update would, and fail as the update would fail, but don't update the policy. The conflict check doesn't run, so a request that passes validation can still fail with SEMANTIC_GOVERNANCE_POLICY_CONFLICTS_FOUND. On success, returns a done operation whose response is the policy as it would be after the update, with the policy's current etag. The operation is not stored, so getting it by name returns `NOT_FOUND` .

`ignoreConflicts` `boolean`

Optional. Optional. If true, the policy is updated without running the conflict check, even if the result conflicts with other policies on its agent. `policyAnalysis.state` is then SKIPPED, because the check didn't run. If false, the check runs when it's enabled for the project and the update changes `naturalLanguageConstraint` , `mcpTools` or `agent` , and a conflict fails the operation. The check compares only policies that set `naturalLanguageConstraint` . Set it after an operation failed with SEMANTIC_GOVERNANCE_POLICY_CONFLICTS_FOUND.

### Request body

The request body contains an instance of [`SemanticGovernancePolicy`](https://docs.cloud.google.com/gemini-enterprise-agent-platform/reference/rest/v1beta1/projects.locations.semanticGovernancePolicies#SemanticGovernancePolicy) .

### Response body

If successful, the response body contains an instance of [`Operation`](https://docs.cloud.google.com/gemini-enterprise-agent-platform/reference/rest/Shared.Types/ListOperationsResponse#Operation) .

### IAM Permissions

Requires the following [IAM](https://cloud.google.com/iam/docs) permission on the `name` resource:

- `aiplatform.semanticGovernancePolicies.update`

For more information, see the [IAM documentation](https://cloud.google.com/iam/docs) .
