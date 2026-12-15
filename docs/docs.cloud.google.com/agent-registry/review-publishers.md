---
name: documents/docs.cloud.google.com/agent-registry/review-publishers
uri: https://docs.cloud.google.com/agent-registry/review-publishers
title: Review skill publisher details
description: Learn how to list and discover verified skill publishers in Agent Registry.
data_source: docs.cloud.google.com
---

In Agent Registry, publishers let you verify the authority behind registered standalone skills to help prevent unauthorized use of publisher names. Each [publisher](https://docs.cloud.google.com/agent-registry/skills-architecture#publishers) establishes the verified domain or ID prefix for [skill identifiers](https://docs.cloud.google.com/agent-registry/identity-and-identifiers#skill-identifiers) , such as `cloud.google.com` for Google-managed skills or `private-` for manually registered skills.

## Google-managed and private publishers

Google controls publisher creation, updates, and deletions. Skills that you create are automatically assigned to the default `private` publisher, which uses the `private-` prefix. You can list and inspect publisher details in Agent Registry to verify the ownership of registered skills.

Google-managed and private publishers are associated with `Publisher` resources in Agent Registry. `Publisher` resources apply only to standalone skills. Agents and Model Context Protocol (MCP) servers distinguish between built-in Google agents, Google and Google Cloud remote MCP servers, and project-scoped components using prefixes in their [registry identifiers](https://docs.cloud.google.com/agent-registry/identity-and-identifiers#registry-identifiers) . To search or filter by these prefixes, see [Find components by source prefix](https://docs.cloud.google.com/agent-registry/search-agents-and-tools#component-source) and [Filter registered agents](https://docs.cloud.google.com/agent-registry/manage-agents#filter-agents) .

## Before you begin

1.  [Set up Agent Registry](https://docs.cloud.google.com/agent-registry/setup) .

2.  For a single-project setup, get [the project ID](https://support.google.com/googleapi/answer/7014113) of the [governance project](https://docs.cloud.google.com/agent-registry/overview#governance-project) where Agent Registry is enabled. If you configured a [management boundary](https://docs.cloud.google.com/agent-registry/boundaries-and-topology) for multiple projects, use the ID of your management project for boundary-wide discovery and registration, or specify a member project ID for single-project operations.

3.  [Register a standalone skill](https://docs.cloud.google.com/agent-registry/register-skills) .

4.  To use the Google Cloud CLI commands in this document, [set up your gcloud CLI environment](https://docs.cloud.google.com/agent-registry/setup#set-up-cli) .

### Required roles

To get the permissions that you need to review skill publisher details in Agent Registry, ask your administrator to grant you the [Agent Registry API Viewer](https://docs.cloud.google.com/iam/docs/roles-permissions/agentregistry#agentregistry.viewer) ( `roles/agentregistry.viewer` ) IAM role on the [governance project](https://docs.cloud.google.com/agent-registry/overview#governance-project) where Agent Registry is enabled. For more information about granting roles, see [Manage access to projects, folders, and organizations](https://docs.cloud.google.com/iam/docs/granting-changing-revoking-access) .

You might also be able to get the required permissions through [custom roles](https://docs.cloud.google.com/iam/docs/creating-custom-roles) or other [predefined roles](https://docs.cloud.google.com/iam/docs/roles-overview#predefined) .

Other Agent Registry roles might also include the permissions required to view skill publisher details. For more information, see [Agent Registry roles and permissions](https://docs.cloud.google.com/agent-registry/roles-permissions) .

## Publisher tiers

Publishers are categorized into tiers that reflect their level of verification:

- **Google-managed ( `FIRST_PARTY` )** : verified publishers that Google manages, such as `cloud.google.com` and `discoveryengine.googleapis.com` .
- **Private ( `PRIVATE` )** : the default `private` publisher automatically assigned to the skills you or other users create within the project.

## List publishers

You can list all publishers configured in your location:

### Console

1.  In the Google Cloud console, go to the **Agent Registry** page:
2.  Select the **Skills** tab. The page displays a list of all your [registered skills](https://docs.cloud.google.com/agent-registry/register-skills) .
3.  In the **Publisher** column of all registered skills, you can browse all available verified publishers that you associated with each of your skills.

### gcloud

To list all verified publishers in a location, run the [`gcloud agent-registry publishers list`](https://docs.cloud.google.com/sdk/gcloud/reference/agent-registry/publishers/list) command:

```bash
gcloud agent-registry publishers list \
    --project=PROJECT_ID \
    --location=LOCATION
```

Replace the following:

- `PROJECT_ID` : the project ID.
- `LOCATION` : the registry location.

### REST

```bash
curl -X GET \
    -H "Authorization: Bearer $(gcloud auth print-access-token)" \
    "https://agentregistry.googleapis.com/v1/projects/PROJECT_ID/locations/LOCATION/publishers"
```

Replace the following:

- `PROJECT_ID` : the project ID.
- `LOCATION` : the registry location.

## View publisher details

You can inspect details for a specific publisher:

### Console

1.  In the Google Cloud console, go to the **Agent Registry** page:

2.  Select the **Skills** tab.

3.  Click the name of a skill to open its details page.

4.  In the **Skill details** section, locate the [skill identifier](https://docs.cloud.google.com/agent-registry/identity-and-identifiers#skill-identifiers) of the skill.

    Use this skill identifier field to find a specific publisher's assets. For example, the format for Google-managed skills is `urn:skill: `` PUBLISHER_ID `` : `` NAMESPACE `` : `` SKILL_ID` .

### gcloud

To view details for a specific publisher, run the [`gcloud agent-registry publishers describe`](https://docs.cloud.google.com/sdk/gcloud/reference/agent-registry/publishers/describe) command:

```bash
gcloud agent-registry publishers describe PUBLISHER_ID \
    --project=PROJECT_ID \
    --location=LOCATION
```

Replace the following:

- `PUBLISHER_ID` : the ID of the publisher you want to review.
- `PROJECT_ID` : the project ID.
- `LOCATION` : the registry location.

### REST

```bash
curl -X GET \
    -H "Authorization: Bearer $(gcloud auth print-access-token)" \
    "https://agentregistry.googleapis.com/v1/projects/PROJECT_ID/locations/LOCATION/publishers/PUBLISHER_ID"
```

Replace the following:

- `PROJECT_ID` : the project ID.
- `LOCATION` : the registry location.
- `PUBLISHER_ID` : the ID of the publisher you want to review.

## What's next

- Learn how to [register standalone skills](https://docs.cloud.google.com/agent-registry/register-skills) .
- [Search for standalone skills](https://docs.cloud.google.com/agent-registry/search-agents-and-tools#search-skills) .
