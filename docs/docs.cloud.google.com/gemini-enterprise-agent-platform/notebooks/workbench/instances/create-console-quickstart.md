---
name: documents/docs.cloud.google.com/gemini-enterprise-agent-platform/notebooks/workbench/instances/create-console-quickstart
uri: https://docs.cloud.google.com/gemini-enterprise-agent-platform/notebooks/workbench/instances/create-console-quickstart
title: 'Quickstart: Create a Agent Platform Workbench instance by using the Google Cloud console'
description: Learn how to create a Agent Platform Workbench instance by using the {{dynamic_data.site_values.cloud_name_short}} console
data_source: docs.cloud.google.com
---

# Create an instance by using the Google Cloud console

Learn how to create a Gemini Enterprise Agent Platform Workbench instance and open JupyterLab by using the Google Cloud console. This page also describes how to stop, start, reset, or delete an instance.

## Before you begin

> **Note:** The [Notebooks API](https://docs.cloud.google.com/gemini-enterprise-agent-platform/notebooks/workbench/reference/rest) lets you manage Agent Platform Workbench resources. For managing Agent Platform resources, see the [Agent Platform API](https://docs.cloud.google.com/gemini-enterprise-agent-platform/reference/rest) .

### Required roles

To get the permissions that you need to create and manage a Agent Platform Workbench instance, ask your administrator to grant you the [Notebooks Admin](https://docs.cloud.google.com/iam/docs/roles-permissions/notebooks#notebooks.admin) ( `roles/notebooks.admin` ) IAM role on the project. For more information about granting roles, see [Manage access to projects, folders, and organizations](https://docs.cloud.google.com/iam/docs/granting-changing-revoking-access) .

You might also be able to get the required permissions through [custom roles](https://docs.cloud.google.com/iam/docs/creating-custom-roles) or other [predefined roles](https://docs.cloud.google.com/iam/docs/roles-overview#predefined) .

## Create an instance

1.  In the Google Cloud console, go to the **Instances** page.

2.  Click **Create new** .

3.  For **Name** , enter `my-instance` .

4.  Click **Create** .

When you finish the tasks that are described in this document, you can avoid continued billing by deleting the resources that you created. For more information, see [Clean up](https://docs.cloud.google.com/gemini-enterprise-agent-platform/notebooks/workbench/instances/create-console-quickstart#clean-up) .

## Open JupyterLab

After you create your instance, Agent Platform Workbench automatically starts the instance. The **Open JupyterLab** link is initially disabled while the instance is provisioning. Wait for the instance status to become active.

When the instance is ready to use, next to your instance's name, click **Open JupyterLab** .

Your Agent Platform Workbench instance opens JupyterLab.

## Open a new notebook file

1.  In JupyterLab, select **File \> New \> Notebook** .

2.  In the **Select kernel** dialog, select **Python 3** , and then click **Select** .

    Your new notebook file opens.

## Stop your instance

### Console

1.  In the Google Cloud console, go to the **Instances** page.

2.  Select the instance that you want to stop.

3.  Click **Stop** .

### Python

To stop a Agent Platform Workbench instance, use the following code sample:

To learn how to install and use the client library for Agent Platform Workbench, see [Agent Platform Workbench client libraries](https://docs.cloud.google.com/gemini-enterprise-agent-platform/notebooks/workbench/reference/libraries#install) . For more information, see the [Agent Platform Workbench Python API reference documentation](https://docs.cloud.google.com/python/docs/reference/notebooks/latest) .

To authenticate to Agent Platform Workbench, set up Application Default Credentials. For more information, see [Set up authentication for a local development environment](https://docs.cloud.google.com/docs/authentication/set-up-adc-local-dev-environment) .

```python
import sys

from google.api_core import exceptions
from google.cloud import notebooks_v2


def stop_instance(
    project_id: str,
    location_id: str = "us-central1-a",
    instance_id: str = "example-instance",
) -> None:
    """Stops a running Workbench instance.

    Args:
        project_id: The Google Cloud project ID.
        location_id: The Compute Engine zone where the instance resides.
        instance_id: The ID of the Workbench instance to stop.
    """
    client = notebooks_v2.NotebookServiceClient()
    name = f"projects/{project_id}/locations/{location_id}/instances/{instance_id}"
    request = notebooks_v2.StopInstanceRequest(name=name)

    try:
        operation = client.stop_instance(request=request)
        print(f"Waiting for operation to complete: {operation.operation.name}")
        response = operation.result(timeout=300)
        print(f"Resource ID: {response.name}")
        print(f"State: {response.state.name}")
    except exceptions.NotFound as err:
        print(
            f"error: Instance '{instance_id}' not found in location "
            f"'{location_id}' for project '{project_id}': {err.message}",
            file=sys.stderr,
        )
```

## Start your instance

### Console

1.  In the Google Cloud console, go to the **Instances** page.

2.  Select the instance that you want to start.

3.  Click **Start** .

### Python

To start a Agent Platform Workbench instance, use the following code sample:

To learn how to install and use the client library for Agent Platform Workbench, see [Agent Platform Workbench client libraries](https://docs.cloud.google.com/gemini-enterprise-agent-platform/notebooks/workbench/reference/libraries#install) . For more information, see the [Agent Platform Workbench Python API reference documentation](https://docs.cloud.google.com/python/docs/reference/notebooks/latest) .

To authenticate to Agent Platform Workbench, set up Application Default Credentials. For more information, see [Set up authentication for a local development environment](https://docs.cloud.google.com/docs/authentication/set-up-adc-local-dev-environment) .

```python
import sys

from google.api_core import exceptions
from google.cloud import notebooks_v2


def start_instance(
    project_id: str,
    location_id: str = "us-central1-a",
    instance_id: str = "example-instance",
) -> None:
    """Starts a stopped Workbench instance.

    Args:
        project_id: The Google Cloud project ID.
        location_id: The Compute Engine zone where the instance resides.
        instance_id: The ID of the Workbench instance to start.
    """
    client = notebooks_v2.NotebookServiceClient()
    name = f"projects/{project_id}/locations/{location_id}/instances/{instance_id}"
    request = notebooks_v2.StartInstanceRequest(name=name)

    try:
        operation = client.start_instance(request=request)
        print(f"Waiting for operation to complete: {operation.operation.name}")
        # The operation completes before the VM finishes booting, so the
        # state is usually PROVISIONING here.
        response = operation.result(timeout=300)
        print(f"Resource ID: {response.name}")
        print(f"Proxy URI: {response.proxy_uri}")
        print(f"State: {response.state.name}")
        print(
            "The instance is still starting up; call get_instance until the "
            "state is ACTIVE before connecting to JupyterLab."
        )
    except exceptions.NotFound as err:
        print(
            f"error: Instance '{instance_id}' not found in location "
            f"'{location_id}' for project '{project_id}': {err.message}",
            file=sys.stderr,
        )
```

## Reset your instance

Resetting an instance forcibly wipes the memory contents of your instance and resets the instance to its initial state. To learn more about how resetting an instance works, see [Reset operation](https://docs.cloud.google.com/compute/docs/instances/suspend-stop-reset-instances-overview#resetting-instance) .

### Console

1.  In the Google Cloud console, go to the **Instances** page.

2.  Select the instance that you want to reset.

3.  Click **Reset** , and then click **Reset** to confirm.

### Python

To reset a Agent Platform Workbench instance, use the following code sample:

To learn how to install and use the client library for Agent Platform Workbench, see [Agent Platform Workbench client libraries](https://docs.cloud.google.com/gemini-enterprise-agent-platform/notebooks/workbench/reference/libraries#install) . For more information, see the [Agent Platform Workbench Python API reference documentation](https://docs.cloud.google.com/python/docs/reference/notebooks/latest) .

To authenticate to Agent Platform Workbench, set up Application Default Credentials. For more information, see [Set up authentication for a local development environment](https://docs.cloud.google.com/docs/authentication/set-up-adc-local-dev-environment) .

```python
import sys

from google.api_core import exceptions
from google.cloud import notebooks_v2


def reset_instance(
    project_id: str,
    location_id: str = "us-central1-a",
    instance_id: str = "example-instance",
) -> None:
    """Resets a Workbench instance.

    Args:
        project_id: The Google Cloud project ID.
        location_id: The Compute Engine zone where the instance resides.
        instance_id: The ID of the Workbench instance to reset.
    """
    client = notebooks_v2.NotebookServiceClient()
    name = f"projects/{project_id}/locations/{location_id}/instances/{instance_id}"
    request = notebooks_v2.ResetInstanceRequest(name=name)

    try:
        operation = client.reset_instance(request=request)
        print(f"Waiting for operation to complete: {operation.operation.name}")
        response = operation.result(timeout=300)
        print(f"Resource ID: {response.name}")
        print(f"State: {response.state.name}")
    except exceptions.NotFound as err:
        print(
            f"error: Instance '{instance_id}' not found in location "
            f"'{location_id}' for project '{project_id}': {err.message}",
            file=sys.stderr,
        )
```

## View and list instances

To view details for a specific Agent Platform Workbench instance or list all instances in a location, use the Notebooks API.

### Python (Get instance)

To get details about a Agent Platform Workbench instance, use the following code sample:

To learn how to install and use the client library for Agent Platform Workbench, see [Agent Platform Workbench client libraries](https://docs.cloud.google.com/gemini-enterprise-agent-platform/notebooks/workbench/reference/libraries#install) . For more information, see the [Agent Platform Workbench Python API reference documentation](https://docs.cloud.google.com/python/docs/reference/notebooks/latest) .

To authenticate to Agent Platform Workbench, set up Application Default Credentials. For more information, see [Set up authentication for a local development environment](https://docs.cloud.google.com/docs/authentication/set-up-adc-local-dev-environment) .

```python
import sys

from google.api_core import exceptions
from google.cloud import notebooks_v2


def get_instance(
    project_id: str,
    location_id: str = "us-central1-a",
    instance_id: str = "example-instance",
) -> None:
    """Gets details for a Workbench instance.

    Args:
        project_id: The Google Cloud project ID.
        location_id: The Compute Engine zone where the instance resides.
        instance_id: The ID of the Workbench instance to retrieve.
    """
    client = notebooks_v2.NotebookServiceClient()
    name = f"projects/{project_id}/locations/{location_id}/instances/{instance_id}"
    request = notebooks_v2.GetInstanceRequest(name=name)

    try:
        response = client.get_instance(request=request)
        print(f"Resource ID: {response.name}")
        print(f"Creation Date: {response.create_time}")
        print(f"Health State: {response.health_state.name}")
        print(f"Proxy URI: {response.proxy_uri}")
        print(f"State: {response.state.name}")
    except exceptions.NotFound as err:
        print(
            f"error: Instance '{instance_id}' not found in location "
            f"'{location_id}' for project '{project_id}': {err.message}",
            file=sys.stderr,
        )
```

### Python (List instances)

To list Agent Platform Workbench instances in a location, use the following code sample:

To learn how to install and use the client library for Agent Platform Workbench, see [Agent Platform Workbench client libraries](https://docs.cloud.google.com/gemini-enterprise-agent-platform/notebooks/workbench/reference/libraries#install) . For more information, see the [Agent Platform Workbench Python API reference documentation](https://docs.cloud.google.com/python/docs/reference/notebooks/latest) .

To authenticate to Agent Platform Workbench, set up Application Default Credentials. For more information, see [Set up authentication for a local development environment](https://docs.cloud.google.com/docs/authentication/set-up-adc-local-dev-environment) .

```python
import sys

from google.api_core import exceptions
from google.cloud import notebooks_v2


def list_instances(
    project_id: str,
    location_id: str = "us-central1-a",
) -> None:
    """Lists Workbench instances in a zone.

    Args:
        project_id: The Google Cloud project ID.
        location_id: The Compute Engine zone to list instances from.
    """
    client = notebooks_v2.NotebookServiceClient()
    parent = f"projects/{project_id}/locations/{location_id}"
    request = notebooks_v2.ListInstancesRequest(parent=parent)

    try:
        response = client.list_instances(request=request)
        for instance in response:
            print(f"Resource ID: {instance.name}")
            print(f"Creation Date: {instance.create_time}")
            print(f"Instance ID: {instance.id}")
            print(f"Proxy URI: {instance.proxy_uri}")
            print(f"State: {instance.state.name}")
    except exceptions.NotFound as err:
        print(
            f"error: Could not list instances in location '{location_id}' "
            f"for project '{project_id}': {err.message}",
            file=sys.stderr,
        )
```

## Clean up

To avoid incurring charges to your Google Cloud account for the resources used on this page, follow these steps.

If you created a new project to learn about Agent Platform Workbench instances and you no longer need the project, then [delete the project](https://docs.cloud.google.com/resource-manager/docs/creating-managing-projects#shutting_down_projects) .

If you used an existing Google Cloud project, then delete the resources you created to avoid incurring charges to your account:

1.  In the Google Cloud console, go to the **Instances** page.

2.  Select the row containing the instance that you want to delete.

3.  Click **Delete** . (Depending on the size of your window, the **Delete** button might be in the options menu.)

4.  To confirm, click **Confirm** .

## What's next

1.  Read the [Introduction to Agent Platform Workbench instances](https://docs.cloud.google.com/gemini-enterprise-agent-platform/notebooks/workbench/introduction) .
2.  To use a notebook to help you get started using Gemini Enterprise Agent Platform and other Google Cloud services, see [Agent Platform notebook tutorials](https://docs.cloud.google.com/gemini-enterprise-agent-platform/machine-learning/tutorials/jupyter-notebooks) .
