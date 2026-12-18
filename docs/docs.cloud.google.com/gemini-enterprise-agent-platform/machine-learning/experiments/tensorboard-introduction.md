---
name: documents/docs.cloud.google.com/gemini-enterprise-agent-platform/machine-learning/experiments/tensorboard-introduction
uri: https://docs.cloud.google.com/gemini-enterprise-agent-platform/machine-learning/experiments/tensorboard-introduction
title: Introduction to TensorBoard in Gemini
description: TensorBoard in Gemini lets you track, visualize, and compare ML experiments and share them with your team
data_source: docs.cloud.google.com
---

TensorBoard in Gemini is an enterprise-ready managed version of [Open Source TensorBoard](https://www.tensorflow.org/tensorboard/get_started) (TB), which is a Google Open Source project for machine learning experiment visualization.

With TensorBoard in Gemini, you can track, visualize, and compare ML experiments and share them with your team.

![TensorBoard view appears](https://docs.cloud.google.com/static/gemini-enterprise-agent-platform/machine-learning/experiments/images/tb-view-appears.png)

TensorBoard in Gemini provides various detailed visualizations, that includes:

- tracking and visualizing metrics such as loss and accuracy over time,
- visualizing model computational graphs (ops and layers),
- viewing histograms of weights, biases, or other tensors as they change over time,
- projecting embeddings to a lower dimensional space,
- and displaying image, text, and audio samples.

In addition to the powerful visualizations from TensorBoard, TensorBoard in Gemini provides:

- a persistent, shareable link to your experiment's, TensorBoard in Gemini experiment,
- tight integrations with Gemini platform services for model training,
- enterprise-grade security, privacy, and compliance.

Integration with Gemini platform Experiments lets you:

- use a searchable and compare list of all experiments in a project,
- view time series metrics in the Google Cloud console,
- compare scalars across experiments and experiment runs,
- have direct access to TensorBoard in Gemini.

## TensorBoard in Gemini and the Google Cloud console

The Google Cloud console is used to:

- create or delete TensorBoard in Gemini instances,
- create [Gemini platform Experiments](https://docs.cloud.google.com/gemini-enterprise-agent-platform/machine-learning/experiments/create-experiment#google-cloud-console) ,
- view TensorBoard in Gemini instance storage size → associated costs,
- view associated [Gemini platform Experiments, Custom Jobs, and Pipeline Runs](https://docs.cloud.google.com/gemini-enterprise-agent-platform/machine-learning/experiments/compare-analyze-runs) ,
- visualize some [time series metrics](https://docs.cloud.google.com/gemini-enterprise-agent-platform/machine-learning/experiments/tensorboard-view#visualize_metrics_console) .

## What's next

- [Set up TensorBoard in Gemini](https://docs.cloud.google.com/gemini-enterprise-agent-platform/machine-learning/experiments/tensorboard-setup)
- Check out the [TensorBoard API documentation](https://www.tensorflow.org/tensorboard/get_started) .
