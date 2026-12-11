---
name: documents/docs.cloud.google.com/gemini-enterprise-agent-platform/notebooks/workbench/instances/shut-down
uri: https://docs.cloud.google.com/gemini-enterprise-agent-platform/notebooks/workbench/instances/shut-down
title: Shut down a Agent Platform Workbench instance
description: Learn how to shut down a Agent Platform Workbench instance
data_source: docs.cloud.google.com
---

# Shut down a Agent Platform Workbench instance

To stop any processing for a Agent Platform Workbench instance, you can shut down the instance.

You incur costs for running an instance, in addition to other potential costs (see [Pricing](https://cloud.google.com/products/gemini-enterprise-agent-platform/pricing#notebooks) ). To stop incurring costs for running an instance, shut down the instance. You continue to incur other potential costs.

To shut down a Agent Platform Workbench instance, complete the following steps:

### Console

1.  In the Google Cloud console, go to the **Instances** page.

2.  Select the instance that you want to open.

3.  Click **Open JupyterLab** .

    It is important to stop all running processes in case there are operations that need to complete before you shut down your Agent Platform Workbench instance, for example, I/O processes that are writing to disk.

    To stop all running processes:

    1.  To show all of the processes that are running, select the **Running Terminals and Kernels** tab.

    2.  Next to each running process, click **Shutdown all** .

4.  Close the browser tab or window for your Agent Platform Workbench instance.

5.  In the Google Cloud console, return to the **Instances** page.

6.  Select the instance that you want to shut down, and then click **Stop** .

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

## Delete an instance

To delete an instance, use the Google Cloud console or the Notebooks API.

### Console

1.  In the Google Cloud console, go to the **Instances** page.

2.  Select the instance that you want to delete.

3.  Click **Delete** , and then click **Confirm** .

### Python

To delete a Agent Platform Workbench instance, use the following code sample:

To learn how to install and use the client library for Agent Platform Workbench, see [Agent Platform Workbench client libraries](https://docs.cloud.google.com/gemini-enterprise-agent-platform/notebooks/workbench/reference/libraries#install) . For more information, see the [Agent Platform Workbench Python API reference documentation](https://docs.cloud.google.com/python/docs/reference/notebooks/latest) .

To authenticate to Agent Platform Workbench, set up Application Default Credentials. For more information, see [Set up authentication for a local development environment](https://docs.cloud.google.com/docs/authentication/set-up-adc-local-dev-environment) .

```python
import sys

from google.api_core import exceptions
from google.cloud import notebooks_v2


def delete_instance(
    project_id: str,
    location_id: str = "us-central1-a",
    instance_id: str = "example-instance",
) -> None:
    """Deletes a Workbench instance.

    Args:
        project_id: The Google Cloud project ID.
        location_id: The Compute Engine zone where the instance resides.
        instance_id: The ID of the Workbench instance to delete.
    """
    client = notebooks_v2.NotebookServiceClient()
    name = f"projects/{project_id}/locations/{location_id}/instances/{instance_id}"
    request = notebooks_v2.DeleteInstanceRequest(name=name)

    try:
        operation = client.delete_instance(request=request)
        print(f"Waiting for operation to complete: {operation.operation.name}")
        operation.result(timeout=300)
        print(f"Resource ID: {name}")
        print(f"Location: {location_id}")
        print(f"Operation Done: {operation.done()}")
    except exceptions.NotFound as err:
        print(
            f"error: Instance '{instance_id}' not found in location "
            f"'{location_id}' for project '{project_id}': {err.message}",
            file=sys.stderr,
        )
```
