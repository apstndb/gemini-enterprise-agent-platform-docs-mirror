---
name: documents/docs.cloud.google.com/gemini-enterprise-agent-platform/notebooks/workbench/instances/change-machine-type
uri: https://docs.cloud.google.com/gemini-enterprise-agent-platform/notebooks/workbench/instances/change-machine-type
title: Change machine type and configure GPUs of an Agent Platform Workbench instance
description: Change the machine type and configure GPUs of a Gemini Enterprise Agent Platform Workbench instance
data_source: docs.cloud.google.com
---

This page shows you how to change the machine type and GPU configuration of a Gemini Enterprise Agent Platform Workbench instance.

## Overview

The machine type determines some specifications of your Agent Platform Workbench instance, such as the amount of memory, virtual cores, and persistent disk limits. Changing the machine type can improve performance or help avoid errors caused by high memory utilization.

GPUs provide hardware acceleration that can improve the performance of your notebook code. You may want to add or increase the number of GPUs for greater performance, or, to reduce the cost of running your Agent Platform Workbench instance, you may want to remove GPUs.

## Before you change a machine type or GPU configuration

Consider the following before you make any changes to your Agent Platform Workbench instance's machine types or GPU configuration.

### Billing implications

Each machine type and GPU configuration is billed at a different rate. Make sure you understand the [pricing](https://cloud.google.com/gemini-enterprise-agent-platform/generative-ai/pricing#notebooks) implications of making a change. For example, an `e2-highmem-2` machine type costs more than an `e2-standard-2` machine type.

### Changing between G2 and non-G2 machine types not supported

Changing between a [G2 machine type](https://docs.cloud.google.com/compute/docs/accelerator-optimized-machines#g2-vms) and a non-G2 machine type isn't supported. If your instance has a G2 machine type, you can only change the machine type to a different G2 machine type. If your instance has a non-G2 machine type, you can change the machine type to a different non-G2 machine type that supports the same disk type, such as an E2 or N2 machine type.

### Changing to Hyperdisk-only machine types (such as N4) not supported from Persistent Disk instances

Agent Platform Workbench instances support the following machine series:

- **General-purpose (CPU):** E2, N1, N2, N2D, and N4. Other series such as C3, C3D, C4, C4D, and N4D aren't supported.
- **Accelerator-optimized (GPU):** A2, A3, A4, A4X, G2, and G4.

The N4, G4, A4, A4X, and A3 Ultra ( `a3-ultragpu` ) machine types don't support [Persistent Disk](https://docs.cloud.google.com/compute/docs/disks/persistent-disks) types ( `pd-standard` , `pd-balanced` , or `pd-ssd` ). On Agent Platform Workbench instances, these machine types require [Hyperdisk Balanced](https://docs.cloud.google.com/compute/docs/disks/hyperdisks) boot and data disks.

You can't change the machine type of an existing Persistent Disk-backed instance (such as an E2, N1, N2, or N2D instance) to N4 or another Hyperdisk-only machine type in place. To move to a Hyperdisk-only machine type, create a new Agent Platform Workbench instance with Hyperdisk Balanced disks and migrate your data—for example, by copying files from `/home/jupyter` through Cloud Storage or by [backing up and restoring from a snapshot](https://docs.cloud.google.com/gemini-enterprise-agent-platform/notebooks/workbench/instances/restore-snapshot) .

If both the current and target machine types are supported and compatible with Persistent Disk (for example, changing from N2D to N2 in the same zone), you can change the machine type in place after shutting down the instance.

### Moving to a smaller machine type

If you move from a machine type with more resources to a machine type with fewer resources, such as moving from an `e2-standard-8` machine type to an `e2-standard-2` , you might run into hardware resource issues or performance limitations because smaller machine types are less powerful than larger machine types.

### Make a backup

It's good practice to make regular backups of your instance's persistent disk data using snapshots. Consider [taking a snapshot](https://docs.cloud.google.com/compute/docs/disks/create-snapshots#creating_snapshots) of your persistent disk data before you change the machine type. If you want to make sure the new machine type is able to support the data on the existing instance, you can take a persistent disk snapshot and use it to start a second instance with the new machine type to confirm that the instance starts up successfully.

## Change the machine type and configure GPUs

> **Note:** To change the machine type or GPUs for an Agent Platform Workbench instance, you must [shut down the Agent Platform Workbench instance](https://docs.cloud.google.com/gemini-enterprise-agent-platform/notebooks/workbench/instances/shut-down) .

To change the machine type or configure the GPUs on an Agent Platform Workbench instance, complete the following steps.

### Console

1.  In the Google Cloud console, go to the **Instances** page.

2.  In the **Notebook name** column, click the name of the instance that you want to modify.

    The **Notebook details** page opens.

3.  Click the **Hardware** tab.

4.  In the **Modify hardware configuration** section, select the **Machine type** that you want to use.

5.  If there are GPUs available for your instance's combination of zone, environment, and machine type, you can configure the GPUs. In the **GPUs** section, select the **GPU type** and **Number of GPUs** that you want to use. [Learn more about GPU regions and zone availability](https://docs.cloud.google.com/compute/docs/gpus/gpu-regions-zones) .

6.  If you haven't already installed the required GPU drivers on your instance, select **Install NVIDIA GPU driver automatically for me** to install the drivers automatically on next startup.

7.  After Agent Platform Workbench has finished updating the machine type and GPU configuration, you can start your Agent Platform Workbench instance.

### Python

To change the machine type of a Agent Platform Workbench instance, use the following code sample:

To learn how to install and use the client library for Agent Platform Workbench, see [Agent Platform Workbench client libraries](https://docs.cloud.google.com/gemini-enterprise-agent-platform/notebooks/workbench/reference/libraries#install) . For more information, see the [Agent Platform Workbench Python API reference documentation](https://docs.cloud.google.com/python/docs/reference/notebooks/latest) .

To authenticate to Agent Platform Workbench, set up Application Default Credentials. For more information, see [Set up authentication for a local development environment](https://docs.cloud.google.com/docs/authentication/set-up-adc-local-dev-environment) .

```python
import sys

from google.api_core import exceptions
from google.cloud import notebooks_v2
from google.protobuf import field_mask_pb2


def update_instance_machine_type(
    project_id: str,
    location_id: str = "us-central1-a",
    instance_id: str = "example-instance",
    machine_type: str = "n1-standard-8",
) -> None:
    """Updates the machine type of a stopped Workbench instance.

    Args:
        project_id: The Google Cloud project ID.
        location_id: The Compute Engine zone where the instance resides.
        instance_id: The ID of the stopped Workbench instance to update.
        machine_type: The target Compute Engine machine type.
    """
    client = notebooks_v2.NotebookServiceClient()
    name = f"projects/{project_id}/locations/{location_id}/instances/{instance_id}"
    gce_setup = notebooks_v2.GceSetup(machine_type=machine_type)
    instance = notebooks_v2.Instance(name=name, gce_setup=gce_setup)
    update_mask = field_mask_pb2.FieldMask(paths=["gce_setup.machine_type"])
    request = notebooks_v2.UpdateInstanceRequest(
        instance=instance,
        update_mask=update_mask,
    )

    try:
        operation = client.update_instance(request=request)
        print(f"Waiting for operation to complete: {operation.operation.name}")
        response = operation.result(timeout=300)
        print(f"Resource ID: {response.name}")
        print(f"Machine Type: {response.gce_setup.machine_type}")
        print(f"State: {response.state.name}")
    except exceptions.NotFound as err:
        print(
            f"error: Instance '{instance_id}' not found in location "
            f"'{location_id}' for project '{project_id}': {err.message}",
            file=sys.stderr,
        )
```

## Update Shielded VM configuration

> **Note:** To update the Shielded VM configuration for a Agent Platform Workbench instance, you must [shut down the Agent Platform Workbench instance](https://docs.cloud.google.com/gemini-enterprise-agent-platform/notebooks/workbench/instances/shut-down) .

To update the Shielded VM configuration of a Agent Platform Workbench instance, use the Notebooks API.

To learn how to install and use the client library for Agent Platform Workbench, see [Agent Platform Workbench client libraries](https://docs.cloud.google.com/gemini-enterprise-agent-platform/notebooks/workbench/reference/libraries#install) . For more information, see the [Agent Platform Workbench Python API reference documentation](https://docs.cloud.google.com/python/docs/reference/notebooks/latest) .

To authenticate to Agent Platform Workbench, set up Application Default Credentials. For more information, see [Set up authentication for a local development environment](https://docs.cloud.google.com/docs/authentication/set-up-adc-local-dev-environment) .

```python
import sys

from google.api_core import exceptions
from google.cloud import notebooks_v2
from google.protobuf import field_mask_pb2


def update_instance_shielded_config(
    project_id: str,
    location_id: str = "us-central1-a",
    instance_id: str = "example-instance",
) -> None:
    """Updates the Shielded VM configuration on a stopped Workbench instance.

    Args:
        project_id: The Google Cloud project ID.
        location_id: The Compute Engine zone where the instance resides.
        instance_id: The ID of the stopped Workbench instance to update.
    """
    client = notebooks_v2.NotebookServiceClient()
    name = f"projects/{project_id}/locations/{location_id}/instances/{instance_id}"
    shielded_config = notebooks_v2.ShieldedInstanceConfig(
        enable_secure_boot=True,
        enable_vtpm=True,
        enable_integrity_monitoring=True,
    )
    gce_setup = notebooks_v2.GceSetup(shielded_instance_config=shielded_config)
    instance = notebooks_v2.Instance(name=name, gce_setup=gce_setup)
    update_mask = field_mask_pb2.FieldMask(
        paths=[
            "gce_setup.shielded_instance_config.enable_secure_boot",
            "gce_setup.shielded_instance_config.enable_vtpm",
            "gce_setup.shielded_instance_config.enable_integrity_monitoring",
        ]
    )
    request = notebooks_v2.UpdateInstanceRequest(
        instance=instance,
        update_mask=update_mask,
    )

    try:
        operation = client.update_instance(request=request)
        print(f"Waiting for operation to complete: {operation.operation.name}")
        response = operation.result(timeout=300)
        secure_boot = response.gce_setup.shielded_instance_config.enable_secure_boot
        print(f"Resource ID: {response.name}")
        print(f"Secure Boot Enabled: {secure_boot}")
        print(f"State: {response.state.name}")
    except exceptions.NotFound as err:
        print(
            f"error: Instance '{instance_id}' not found in location "
            f"'{location_id}' for project '{project_id}': {err.message}",
            file=sys.stderr,
        )
```

## What's next

- Learn more about the available [GPU platforms](https://docs.cloud.google.com/compute/docs/gpus) .
