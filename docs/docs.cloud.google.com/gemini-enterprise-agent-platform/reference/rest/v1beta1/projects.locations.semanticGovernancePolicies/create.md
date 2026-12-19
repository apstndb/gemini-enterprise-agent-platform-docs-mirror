---
name: documents/docs.cloud.google.com/gemini-enterprise-agent-platform/reference/rest/v1beta1/projects.locations.semanticGovernancePolicies/create
uri: https://docs.cloud.google.com/gemini-enterprise-agent-platform/reference/rest/v1beta1/projects.locations.semanticGovernancePolicies/create
title: 'Method: semanticGovernancePolicies.create'
description: Gemini platform is a central console designed for platform and security administrators to build, scale, monitor, optimize, and govern the entire lifecycle of AI agents.
data_source: docs.cloud.google.com
---

**Full name** : projects.locations.semanticGovernancePolicies.create

Creates a SemanticGovernancePolicy.

### Endpoint

post `https: / /{service-endpoint} /v1beta1 /{parent} /semanticGovernancePolicies`  

Where `{service-endpoint}` is one of the [supported service endpoints](https://docs.cloud.google.com/gemini-enterprise-agent-platform/reference/rest#rest_endpoints) .

### Path parameters

`parent` `string`

Required. The resource name of the Location into which to create the SemanticGovernancePolicy. Format: `projects/{project}/locations/{location}`

### Query parameters

`semanticGovernancePolicyId` `string`

Required. The id to use for the SemanticGovernancePolicy, which will become the final component of the SemanticGovernancePolicy's resource name.

This value may be up to 63 characters, and valid characters are `[a-z0-9-]` . The first character cannot be a number or hyphen. The last character must be a letter or a number.

`validateOnly` `boolean`

Optional. If true, validate the request as creating the policy would, and fail as creating it would fail, but don't create it. The project's policy quota isn't checked, so a create that passes validation can still fail with `RESOURCE_EXHAUSTED` . The conflict check doesn't run, so a request that passes validation can still fail with SEMANTIC_GOVERNANCE_POLICY_CONFLICTS_FOUND. On success, returns a done operation whose response is the policy that would have been created. The operation is not stored, so getting it by name returns `NOT_FOUND` .

`ignoreConflicts` `boolean`

Optional. Optional. If true, the policy is saved without running the conflict check, even if it conflicts with other policies on its agent. `policyAnalysis.state` is then SKIPPED, because the check didn't run. If false, the check runs when it's enabled for the project, and a conflict fails the operation. The check compares only policies that set `naturalLanguageConstraint` . Set it after an operation failed with SEMANTIC_GOVERNANCE_POLICY_CONFLICTS_FOUND.

### Request body

The request body contains an instance of [`SemanticGovernancePolicy`](https://docs.cloud.google.com/gemini-enterprise-agent-platform/reference/rest/v1beta1/projects.locations.semanticGovernancePolicies#SemanticGovernancePolicy) .

### Response body

If successful, the response body contains a newly created instance of [`Operation`](https://docs.cloud.google.com/gemini-enterprise-agent-platform/reference/rest/Shared.Types/ListOperationsResponse#Operation) .

### IAM Permissions

Requires the following [IAM](https://cloud.google.com/iam/docs) permission on the `parent` resource:

- `aiplatform.semanticGovernancePolicies.create`

For more information, see the [IAM documentation](https://cloud.google.com/iam/docs) .
