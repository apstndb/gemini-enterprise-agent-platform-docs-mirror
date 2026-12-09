---
name: documents/docs.cloud.google.com/gemini-enterprise-agent-platform/scale/sessions/manage-with-api
uri: https://docs.cloud.google.com/gemini-enterprise-agent-platform/scale/sessions/manage-with-api
title: Manage sessions using Google Cloud console or API calls
description: Manage agent session resources.
data_source: docs.cloud.google.com
---

This section describes how to use Gemini platform Sessions to manage sessions using the Google Cloud console or direct API calls. You can use the Google Cloud console or direct API calls if you don't want to use an ADK agent to manage sessions.

To manage sessions using the ADK agent, see [Manage sessions with Agent Development Kit (ADK)](https://docs.cloud.google.com/gemini-enterprise-agent-platform/scale/sessions/manage-with-adk) .

## Before you begin

To manage sessions by using the Google Cloud console or direct API calls, you need the required Identity and Access Management (IAM) roles.

### Required roles

To get the permissions that you need to create an Agent Runtime instance and manage sessions, ask your administrator to grant you the following IAM roles on your project:

- Create, view, or delete an Agent Runtime instance: [Agent Platform User](https://docs.cloud.google.com/iam/docs/roles-permissions/aiplatform#aiplatform.user) ( `roles/aiplatform.user` )
- Create and manage sessions and session events: [Agent Platform Sessions User Role](https://docs.cloud.google.com/iam/docs/roles-permissions/aiplatform#aiplatform.sessionUser) ( `roles/aiplatform.sessionUser` )

For more information about granting roles, see [Manage access to projects, folders, and organizations](https://docs.cloud.google.com/iam/docs/granting-changing-revoking-access) .

You might also be able to get the required permissions through [custom roles](https://docs.cloud.google.com/iam/docs/creating-custom-roles) or other [predefined roles](https://docs.cloud.google.com/iam/docs/roles-overview#predefined) .

The Agent Platform User role ( `roles/aiplatform.user` ) doesn't include permissions to access sessions or session events. For narrower access, grant the [Agent Platform Sessions Editor Role](https://docs.cloud.google.com/iam/docs/roles-permissions/aiplatform#aiplatform.sessionEditor) ( `roles/aiplatform.sessionEditor` ) or [Agent Platform Sessions Viewer Role](https://docs.cloud.google.com/iam/docs/roles-permissions/aiplatform#aiplatform.sessionViewer) ( `roles/aiplatform.sessionViewer` ) instead. For the permissions included in each role, see [Specialized Session IAM roles](https://docs.cloud.google.com/gemini-enterprise-agent-platform/scale/sessions/iam-conditions#session-roles) .

In the following cases, grant the principal a dedicated Sessions role or a custom role with the required permissions:

- Your agent runs outside Agent Runtime, such as locally, on Cloud Run, or on Google Kubernetes Engine (GKE).
- Your agent runs on Agent Runtime and uses a [custom service account](https://docs.cloud.google.com/gemini-enterprise-agent-platform/build/runtime/setup#custom-service-account) .

Agents deployed on Agent Runtime that use [Agent Identity](https://docs.cloud.google.com/gemini-enterprise-agent-platform/scale/runtime/agent-identity) already have access to sessions under their own Agent Runtime instance. To access sessions on a different Agent Runtime instance, grant the agent identity a dedicated Sessions role or a custom role with the required permissions. Agents that use the default service agent already have project-level access to sessions through the [Vertex AI Reasoning Engine Service Agent role](https://docs.cloud.google.com/iam/docs/roles-permissions/aiplatform#aiplatform.reasoningEngineServiceAgent) ( `roles/aiplatform.reasoningEngineServiceAgent` ).

## Create an Agent Runtime instance

To access Sessions, you first need to use an Agent Runtime instance. You don't need to deploy any code to start using Sessions. If you've used Agent Runtime before, creating an Agent Runtime instance only takes a few seconds without code deployment. If this is the first time you're using Agent Runtime, creating an instance might take longer.

If you don't have an existing Agent Runtime instance, create one using the following code:

```
import agentplatform

client = agentplatform.Client(
  project="PROJECT_ID",
  location="LOCATION"
)
# If you don't have an Agent Runtime instance already, create an instance.
remote_agent = client.runtimes.create()

# Optionally, print out the Agent Runtime resource name. You will need the
# resource name to interact with Sessions later on.
print(remote_agent.api_resource.name)
```

Replace the following:

- ` PROJECT_ID ` : Your project ID.
- ` LOCATION ` : Your region. See the [supported regions](https://docs.cloud.google.com/gemini-enterprise-agent-platform/resources/agent-locations) for Sessions.

### Multi-regional, global, and enterprise security options

Sessions supports regional, multi-regional ( `us` and `eu` ), and global ( `global` ) endpoints. Keep the following security and encryption requirements in mind when choosing a location and creating your instance:

- **Customer-managed encryption keys (CMEK)** : You can't use CMEK if your Sessions instance is configured to use the `global` endpoint ( `location="global"` ), because Cloud Key Management Service (Cloud KMS) requires encryption keys to reside within a geographic data residency boundary. To encrypt session data with a Cloud KMS key, create a standalone parent instance (without deploying agent runtime code) in a supported regional or multi-regional location ( `us` with a `us` key, or `eu` with a `europe` key) and pass `encryption_spec` when creating the parent instance. Instances that also deploy an agent on Agent Runtime support CMEK only in single-region locations. For details, see [CMEK for Sessions](https://docs.cloud.google.com/gemini-enterprise-agent-platform/scale/sessions#cmek) .
- **VPC Service Controls (VPC Service Controls)** : To protect your Sessions resources inside a service perimeter or route session traffic through Agent Gateway, see [VPC Service Controls for Sessions](https://docs.cloud.google.com/gemini-enterprise-agent-platform/scale/sessions#vpc-sc) .

## List sessions

List sessions associated with your Agent Runtime instance.

### Console

For deployed agents, you can use the Google Cloud console to list sessions associated with your agent:

1.  In the Google Cloud console, go to the Gemini platform **Deployments** page.  

    Agent Engine instances that are part of the selected project appear in the list. You can use the **Filter** field to filter the list by your specified column.

2.  Click the name of your Agent Engine instance.

3.  Click the **Sessions** tab. A list of sessions displays by ID.

### Python

```
for session in client.sessions.list(
    name=remote_agent.api_resource.name,  # Required
):
    print(session)

# To list sessions for a specific user:
for session in client.sessions.list(
    name=remote_agent.api_resource.name,  # Required
    config={"filter": "user_id=USER_ID"},
):
    print(session)
```

- ` USER_ID ` : Choose your own user ID with a character limit of 128. For example, `user-123` .

By default, `client.sessions.list` returns sessions sorted by creation time in descending order ( `create_time desc` ). This default order keeps pagination stable when active sessions update concurrently. The Python SDK doesn't expose an `order_by` option. To sort by a different field, use the REST API.

### REST

Before using any of the request data, make the following replacements:

- ` PROJECT_ID ` : Your project ID.
- ` LOCATION ` : The region where you created your Agent Engine instance.
- ` AGENT_ENGINE_ID ` : The resource ID of your Agent Engine instance.

HTTP method and URL:

```
GET https://LOCATION-aiplatform.googleapis.com/v1beta1/projects/PROJECT_ID/locations/LOCATION/reasoningEngines/AGENT_ENGINE_ID/sessions
```

To send your request, choose one of these options:

#### curl

> **Note:** The following command assumes that you have logged in to the `gcloud` CLI with your user account by running [`gcloud init`](https://docs.cloud.google.com/sdk/gcloud/reference/init) or [`gcloud auth login`](https://docs.cloud.google.com/sdk/gcloud/reference/auth/login) , or by using [Cloud Shell](https://docs.cloud.google.com/shell/docs) , which automatically logs you into the `gcloud` CLI . You can check the currently active account by running [`gcloud auth list`](https://docs.cloud.google.com/sdk/gcloud/reference/auth/list) .

Execute the following command:

```
curl -X GET \
     -H "Authorization: Bearer $(gcloud auth print-access-token)" \
     "https://LOCATION-aiplatform.googleapis.com/v1beta1/projects/PROJECT_ID/locations/LOCATION/reasoningEngines/AGENT_ENGINE_ID/sessions"
```

#### PowerShell

> **Note:** The following command assumes that you have logged in to the `gcloud` CLI with your user account by running [`gcloud init`](https://docs.cloud.google.com/sdk/gcloud/reference/init) or [`gcloud auth login`](https://docs.cloud.google.com/sdk/gcloud/reference/auth/login) . You can check the currently active account by running [`gcloud auth list`](https://docs.cloud.google.com/sdk/gcloud/reference/auth/list) .

Execute the following command:

```
$cred = gcloud auth print-access-token
$headers = @{ "Authorization" = "Bearer $cred" }

Invoke-WebRequest `
    -Method GET `
    -Headers $headers `
    -Uri "https://LOCATION-aiplatform.googleapis.com/v1beta1/projects/PROJECT_ID/locations/LOCATION/reasoningEngines/AGENT_ENGINE_ID/sessions" | Select-Object -Expand Content
```

You should see a list of sessions returned.

Optionally, to list sessions for a specific user, you can add the query parameter `?filter=user_id=\" `` USER_ID `` \"` , where ` USER_ID ` is the ID of the user you want to query.

To sort the returned sessions, add the query parameter `?orderBy= `` ORDER_BY` , where ` ORDER_BY ` is `create_time` , `update_time` , or `display_name` . You can append `%20desc` for descending order, such as `?orderBy=create_time%20desc` . If you omit `orderBy` , the API returns sessions sorted by `create_time desc` . Use `create_time desc` when you paginate through sessions during concurrent updates so that updates don't shift sessions across page boundaries.

## Create a session

Create a session associated with a user ID.

### Console

For deployed agents, you can use the Google Cloud console to create sessions:

1.  In the Google Cloud console, go to the Gemini platform **Deployments** page.  

    Agent Engine instances that are part of the selected project appear in the list. You can use the **Filter** field to filter the list by your specified column.

2.  Click the name of your Agent Engine instance.

3.  Click the **Playground** tab.

4.  Click **New session** to create a new session.

### Python

```
session = client.sessions.create(
    name=remote_agent.api_resource.name,  # Required
    user_id=USER_ID, # Required
    session_id=SESSION_ID,
)
```

where ` USER_ID ` is the user ID you defined. For example, `user-123` .

For ` SESSION_ID ` , consider the following restrictions to prevent collisions with system-generated IDs:

- If the first character is a letter, the ID can be up to 63 characters long. Valid characters are lower-case letters, numbers, and hyphens ( `[a-z0-9-]` ). The last character must be a letter or number
- If the first character is a number, the ID can be up to 9 characters long. Valid characters are numbers ( `[0-9]` ) with no leading zeros.

### REST

Before using any of the request data, make the following replacements:

- ` PROJECT_ID ` : Your project ID.

- ` LOCATION ` : The region where you created your Agent Engine instance.

- ` AGENT_ENGINE_ID ` : The resource ID of your Agent Engine instance.

- ` USER_ID ` : the user ID you defined. For example, `sessions-agent` .

- ` SESSION_ID ` : the session ID you defined. For example, `my-custom-session` .

  To prevent collisions with system-generated IDs, follow these restrictions when you specify a custom session ID:

  - If the first character is a letter, the ID can be up to 63 characters long. Valid characters are lower-case letters, numbers, and hyphens (\`\[a-z0-9-\]\`). The last character must be a letter or number.
  - If the first character is a number, the ID can be up to 9 characters long. Valid characters are numbers (\`\[0-9\]\`) with no leading zeros.

  HTTP method and URL:

  ```
  POST https://LOCATION-aiplatform.googleapis.com/v1beta1/projects/PROJECT_ID/locations/LOCATION/reasoningEngines/AGENT_ENGINE_ID/sessions
  ```

  Request JSON body:

  ```
  {
    "userId": USER_ID
  }
  ```

  To send your request, choose one of these options:

  #### curl

  > **Note:** The following command assumes that you have logged in to the `gcloud` CLI with your user account by running [`gcloud init`](https://docs.cloud.google.com/sdk/gcloud/reference/init) or [`gcloud auth login`](https://docs.cloud.google.com/sdk/gcloud/reference/auth/login) , or by using [Cloud Shell](https://docs.cloud.google.com/shell/docs) , which automatically logs you into the `gcloud` CLI . You can check the currently active account by running [`gcloud auth list`](https://docs.cloud.google.com/sdk/gcloud/reference/auth/list) .

  Save the request body in a file named `request.json` , and execute the following command:

  ```
  curl -X POST \
       -H "Authorization: Bearer $(gcloud auth print-access-token)" \
       -H "Content-Type: application/json; charset=utf-8" \
       -d @request.json \
       "https://LOCATION-aiplatform.googleapis.com/v1beta1/projects/PROJECT_ID/locations/LOCATION/reasoningEngines/AGENT_ENGINE_ID/sessions"
  ```

  #### PowerShell

  > **Note:** The following command assumes that you have logged in to the `gcloud` CLI with your user account by running [`gcloud init`](https://docs.cloud.google.com/sdk/gcloud/reference/init) or [`gcloud auth login`](https://docs.cloud.google.com/sdk/gcloud/reference/auth/login) . You can check the currently active account by running [`gcloud auth list`](https://docs.cloud.google.com/sdk/gcloud/reference/auth/list) .

  Save the request body in a file named `request.json` , and execute the following command:

  ```
  $cred = gcloud auth print-access-token
  $headers = @{ "Authorization" = "Bearer $cred" }

  Invoke-WebRequest `
      -Method POST `
      -Headers $headers `
      -ContentType: "application/json; charset=utf-8" `
      -InFile request.json `
      -Uri "https://LOCATION-aiplatform.googleapis.com/v1beta1/projects/PROJECT_ID/locations/LOCATION/reasoningEngines/AGENT_ENGINE_ID/sessions" | Select-Object -Expand Content
  ```

  You should receive a long-running operation that you can query to check the creation status of your session.

### Configure session time to live (TTL)

All sessions must have an expiration time. You can define this expiration time when creating or updating a session. The session and its child events are automatically deleted after the expiration time elapses. You can either set the expiration time ( `expire_time` ) directly or set the time to live ( `ttl` ) in seconds. If neither is specified, the system applies a default TTL of 365 days.

### Time to live

If you set the time to live, the server calculates the expiration time as `create_time + ttl` for newly created sessions or `update_time + ttl` for updated sessions.

```
client.sessions.create(
    name=remote_agent.api_resource.name,  # Required
    user_id=USER_ID, # Required
    config={
        # Session will be deleted 10 days after creation time.
        "ttl": f"{24 * 60 * 60 * 10}s"
    }
)
```

### Expiration time

```
import datetime

client.sessions.create(
    name=remote_agent.api_resource.name,  # Required
    user_id=USER_ID, # Required
    config={
        # Session will be deleted at the provided time (10 days after current time).
        "expire_time": datetime.datetime.now(tz=datetime.timezone.utc) + datetime.timedelta(seconds=24 * 60 * 60 * 10),
    }
)
```

## Get a session

Get a specific session associated with your Gemini platform instance.

### Console

For deployed agents, you can use the Google Cloud console to create sessions:

1.  In the Google Cloud console, go to the Gemini platform **Deployments** page.  

    Agent Engine instances that are part of the selected project appear in the list. You can use the **Filter** field to filter the list by your specified column.

2.  Click the name of your Agent Engine instance.

3.  Click the **Playground** tab.

4.  Click the **Sessions** tab. A list of sessions displays by ID.

5.  Click the session you want to view in more detail.

### Python

```
session = client.sessions.get(
    name='projects/PROJECT_ID/locations/LOCATION/reasoningEngines/AGENT_ENGINE_ID/sessions/SESSION_ID',  # Required
    user_id=USER_ID, # Required
)
# session.name will correspond to
#   'projects/PROJECT_ID/locations/LOCATION/reasoningEngines/AGENT_ENGINE_ID/sessions/SESSION_ID'
```

### REST

Before using any of the request data, make the following replacements:

- ` PROJECT_ID ` : Your project ID.
- ` LOCATION ` : The region where you created your Agent Engine instance.
- ` AGENT_ENGINE_ID ` : The resource ID of your Agent Engine instance.
- ` SESSION_ID ` : The resource ID of the session you want to retrieve. You can get the session ID from the response you received when you created the session.

HTTP method and URL:

```
GET https://LOCATION-aiplatform.googleapis.com/v1beta1/projects/PROJECT_ID/locations/LOCATION/reasoningEngines/AGENT_ENGINE_ID/sessions/SESSION_ID
```

To send your request, choose one of these options:

#### curl

> **Note:** The following command assumes that you have logged in to the `gcloud` CLI with your user account by running [`gcloud init`](https://docs.cloud.google.com/sdk/gcloud/reference/init) or [`gcloud auth login`](https://docs.cloud.google.com/sdk/gcloud/reference/auth/login) , or by using [Cloud Shell](https://docs.cloud.google.com/shell/docs) , which automatically logs you into the `gcloud` CLI . You can check the currently active account by running [`gcloud auth list`](https://docs.cloud.google.com/sdk/gcloud/reference/auth/list) .

Execute the following command:

```
curl -X GET \
     -H "Authorization: Bearer $(gcloud auth print-access-token)" \
     "https://LOCATION-aiplatform.googleapis.com/v1beta1/projects/PROJECT_ID/locations/LOCATION/reasoningEngines/AGENT_ENGINE_ID/sessions/SESSION_ID"
```

#### PowerShell

> **Note:** The following command assumes that you have logged in to the `gcloud` CLI with your user account by running [`gcloud init`](https://docs.cloud.google.com/sdk/gcloud/reference/init) or [`gcloud auth login`](https://docs.cloud.google.com/sdk/gcloud/reference/auth/login) . You can check the currently active account by running [`gcloud auth list`](https://docs.cloud.google.com/sdk/gcloud/reference/auth/list) .

Execute the following command:

```
$cred = gcloud auth print-access-token
$headers = @{ "Authorization" = "Bearer $cred" }

Invoke-WebRequest `
    -Method GET `
    -Headers $headers `
    -Uri "https://LOCATION-aiplatform.googleapis.com/v1beta1/projects/PROJECT_ID/locations/LOCATION/reasoningEngines/AGENT_ENGINE_ID/sessions/SESSION_ID" | Select-Object -Expand Content
```

In the response, you should see information about your session.

## Delete a session

Delete a session associated with your Gemini platform instance.

### Console

For deployed agents, you can use the Google Cloud console to delete sessions associated with your agent:

1.  In the Google Cloud console, go to the Gemini platform **Deployments** page.  

    Agent Engine instances that are part of the selected project appear in the list. You can use the **Filter** field to filter the list by your specified column.

2.  Click the name of your Agent Engine instance.

3.  Click the **Sessions** tab. A list of sessions displays by ID.

4.  Click the **more actions** menu ( ) of the session you want to delete.

5.  Click **Delete** .

6.  Click **Delete session** .

### Python

```
client.sessions.delete(name=session.name)
```

### REST

Before using any of the request data, make the following replacements:

- ` PROJECT_ID ` : Your project ID.
- ` LOCATION ` : The region where you want to create the Example Store instance.
- ` AGENT_ENGINE_ID ` : The resource ID of your Agent Engine instance.
- ` SESSION_ID ` : The resource ID of the session you want to retrieve.

HTTP method and URL:

```
DELETE https://LOCATION-aiplatform.googleapis.com/v1beta1/projects/PROJECT_ID/locations/LOCATION/reasoningEngines/AGENT_ENGINE_ID/sessions/SESSION_ID
```

To send your request, choose one of these options:

#### curl

> **Note:** The following command assumes that you have logged in to the `gcloud` CLI with your user account by running [`gcloud init`](https://docs.cloud.google.com/sdk/gcloud/reference/init) or [`gcloud auth login`](https://docs.cloud.google.com/sdk/gcloud/reference/auth/login) , or by using [Cloud Shell](https://docs.cloud.google.com/shell/docs) , which automatically logs you into the `gcloud` CLI . You can check the currently active account by running [`gcloud auth list`](https://docs.cloud.google.com/sdk/gcloud/reference/auth/list) .

Execute the following command:

```
curl -X DELETE \
     -H "Authorization: Bearer $(gcloud auth print-access-token)" \
     "https://LOCATION-aiplatform.googleapis.com/v1beta1/projects/PROJECT_ID/locations/LOCATION/reasoningEngines/AGENT_ENGINE_ID/sessions/SESSION_ID"
```

#### PowerShell

> **Note:** The following command assumes that you have logged in to the `gcloud` CLI with your user account by running [`gcloud init`](https://docs.cloud.google.com/sdk/gcloud/reference/init) or [`gcloud auth login`](https://docs.cloud.google.com/sdk/gcloud/reference/auth/login) . You can check the currently active account by running [`gcloud auth list`](https://docs.cloud.google.com/sdk/gcloud/reference/auth/list) .

Execute the following command:

```
$cred = gcloud auth print-access-token
$headers = @{ "Authorization" = "Bearer $cred" }

Invoke-WebRequest `
    -Method DELETE `
    -Headers $headers `
    -Uri "https://LOCATION-aiplatform.googleapis.com/v1beta1/projects/PROJECT_ID/locations/LOCATION/reasoningEngines/AGENT_ENGINE_ID/sessions/SESSION_ID" | Select-Object -Expand Content
```

You should receive a successful status code (2xx) and an empty response.

## List events in a session

List events in a session associated with your Gemini platform instance.

### Console

For deployed agents, you can use the Google Cloud console to create sessions:

1.  In the Google Cloud console, go to the Gemini platform **Deployments** page.  

    Agent Engine instances that are part of the selected project appear in the list. You can use the **Filter** field to filter the list by your specified column.

2.  Click the name of your Agent Engine instance.

3.  Click the **Playground** tab.

4.  Click the **Sessions** tab. A list of sessions displays by ID.

5.  Click the session you want to view in more detail.

6.  Click the **Events** tab to view the events associated with the session.

### Python

```
for session_event in client.sessions.events.list(
    name=session.name,
):
    print(session_event)
```

### REST

Before using any of the request data, make the following replacements:

- ` PROJECT_ID ` : Your project ID.
- ` LOCATION ` : The region where you created your Agent Engine instance.
- ` AGENT_ENGINE_ID ` : The resource ID of your Agent Engine instance.
- ` SESSION_ID ` : The resource ID of the session you want to retrieve.

HTTP method and URL:

```
GET https://LOCATION-aiplatform.googleapis.com/v1beta1/projects/PROJECT_ID/locations/LOCATION/reasoningEngines/AGENT_ENGINE_ID/sessions/SESSION_ID/events
```

To send your request, choose one of these options:

#### curl

> **Note:** The following command assumes that you have logged in to the `gcloud` CLI with your user account by running [`gcloud init`](https://docs.cloud.google.com/sdk/gcloud/reference/init) or [`gcloud auth login`](https://docs.cloud.google.com/sdk/gcloud/reference/auth/login) , or by using [Cloud Shell](https://docs.cloud.google.com/shell/docs) , which automatically logs you into the `gcloud` CLI . You can check the currently active account by running [`gcloud auth list`](https://docs.cloud.google.com/sdk/gcloud/reference/auth/list) .

Execute the following command:

```
curl -X GET \
     -H "Authorization: Bearer $(gcloud auth print-access-token)" \
     "https://LOCATION-aiplatform.googleapis.com/v1beta1/projects/PROJECT_ID/locations/LOCATION/reasoningEngines/AGENT_ENGINE_ID/sessions/SESSION_ID/events"
```

#### PowerShell

> **Note:** The following command assumes that you have logged in to the `gcloud` CLI with your user account by running [`gcloud init`](https://docs.cloud.google.com/sdk/gcloud/reference/init) or [`gcloud auth login`](https://docs.cloud.google.com/sdk/gcloud/reference/auth/login) . You can check the currently active account by running [`gcloud auth list`](https://docs.cloud.google.com/sdk/gcloud/reference/auth/list) .

Execute the following command:

```
$cred = gcloud auth print-access-token
$headers = @{ "Authorization" = "Bearer $cred" }

Invoke-WebRequest `
    -Method GET `
    -Headers $headers `
    -Uri "https://LOCATION-aiplatform.googleapis.com/v1beta1/projects/PROJECT_ID/locations/LOCATION/reasoningEngines/AGENT_ENGINE_ID/sessions/SESSION_ID/events" | Select-Object -Expand Content
```

In the response, you should see a list of events associated with your session.

## Append an event to a session

Append an event to a session associated with an Gemini platform instance.

### Console

For deployed agents, you can use the Google Cloud console to create sessions:

1.  In the Google Cloud console, go to the Gemini platform **Deployments** page.  

    Agent Engine instances that are part of the selected project appear in the list. You can use the **Filter** field to filter the list by your specified column.

2.  Click the name of your Agent Engine instance.

3.  Click the **Playground** tab.

4.  Click the **Sessions** tab. A list of sessions displays by ID.

5.  Click the session you want to view in more detail.

6.  Click the **Events** tab to view the events associated with the session.

7.  **Type a message** and press <span class="kbd"> Enter </span> to add a new event to the session.

### Python

```
import datetime

client.sessions.events.append(
    name=session.name,
    author="user",                                              # Required.
    invocation_id="1",                                          # Required.
    timestamp=datetime.datetime.now(tz=datetime.timezone.utc),  # Required.
    config={
        "content": {
            "role": "user",
            "parts": [{"text": "hello"}]
        },
    },
)
```

Alternatively, you can use the `raw_event` field to include arbitrary data in session events. This is useful for interoperability with other agent frameworks or for storing custom event data.

```
client.sessions.events.append(
    name=session.name,
    author="user",                                              # Required.
    invocation_id="1",                                          # Required.
    timestamp=datetime.datetime.now(tz=datetime.timezone.utc),  # Required.
    config={
        "raw_event": {
            "content": "hello",
            "custom_field": "custom_value"
        },
    },
)
```

### REST

Before using any of the request data, make the following replacements:

- ` PROJECT_ID ` : Your project ID.

- ` LOCATION ` : The region where you created your Agent Engine instance.

- ` AGENT_ENGINE_ID ` : The resource ID of your Agent Engine instance.

- ` USER_ID ` : the user ID you defined. For example, `sessions-agent` .

- ` SESSION_ID ` : the session ID you defined. For example, `my-custom-session` .

  To prevent collisions with system-generated IDs, follow these restrictions when you specify a custom session ID:

  - If the first character is a letter, the ID can be up to 63 characters long. Valid characters are lower-case letters, numbers, and hyphens (\`\[a-z0-9-\]\`). The last character must be a letter or number.
  - If the first character is a number, the ID can be up to 9 characters long. Valid characters are numbers (\`\[0-9\]\`) with no leading zeros.

  HTTP method and URL:

  ```
  POST https://LOCATION-aiplatform.googleapis.com/v1beta1/projects/PROJECT_ID/locations/LOCATION/reasoningEngines/AGENT_ENGINE_ID/sessions
  ```

  Request JSON body:

  ```
  {
    "userId": USER_ID
  }
  ```

  To send your request, choose one of these options:

  #### curl

  > **Note:** The following command assumes that you have logged in to the `gcloud` CLI with your user account by running [`gcloud init`](https://docs.cloud.google.com/sdk/gcloud/reference/init) or [`gcloud auth login`](https://docs.cloud.google.com/sdk/gcloud/reference/auth/login) , or by using [Cloud Shell](https://docs.cloud.google.com/shell/docs) , which automatically logs you into the `gcloud` CLI . You can check the currently active account by running [`gcloud auth list`](https://docs.cloud.google.com/sdk/gcloud/reference/auth/list) .

  Save the request body in a file named `request.json` , and execute the following command:

  ```
  curl -X POST \
       -H "Authorization: Bearer $(gcloud auth print-access-token)" \
       -H "Content-Type: application/json; charset=utf-8" \
       -d @request.json \
       "https://LOCATION-aiplatform.googleapis.com/v1beta1/projects/PROJECT_ID/locations/LOCATION/reasoningEngines/AGENT_ENGINE_ID/sessions"
  ```

  #### PowerShell

  > **Note:** The following command assumes that you have logged in to the `gcloud` CLI with your user account by running [`gcloud init`](https://docs.cloud.google.com/sdk/gcloud/reference/init) or [`gcloud auth login`](https://docs.cloud.google.com/sdk/gcloud/reference/auth/login) . You can check the currently active account by running [`gcloud auth list`](https://docs.cloud.google.com/sdk/gcloud/reference/auth/list) .

  Save the request body in a file named `request.json` , and execute the following command:

  ```
  $cred = gcloud auth print-access-token
  $headers = @{ "Authorization" = "Bearer $cred" }

  Invoke-WebRequest `
      -Method POST `
      -Headers $headers `
      -ContentType: "application/json; charset=utf-8" `
      -InFile request.json `
      -Uri "https://LOCATION-aiplatform.googleapis.com/v1beta1/projects/PROJECT_ID/locations/LOCATION/reasoningEngines/AGENT_ENGINE_ID/sessions" | Select-Object -Expand Content
  ```

  You should receive a long-running operation that you can query to check the creation status of your session.

## Clean up

To clean up all resources used in this project, you can delete the Gemini platform instance along with its child resources:

```
remote_agent.delete(force=True)
```
