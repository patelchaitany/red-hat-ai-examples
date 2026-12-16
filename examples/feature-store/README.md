# Getting started with the Feature Store in RHOAI

## Overview

The Feature Store in Red Hat OpenShift AI (RHOAI) is based on
[Feast](https://feast.dev), an open source feature store. It gives your team
one place to define machine learning features and serves the same feature
values to model training and to online inference. This avoids
training/serving skew, gives models low-latency access to the latest values,
and builds point-in-time correct training data.

In addition to this feature serving, Feast also supports generative AI
applications. It can store embeddings and run vector search for
retrieval-augmented generation (RAG), and it can give AI agents access to
features through a Model Context Protocol (MCP) server. This guide covers
feature serving only.

This walkthrough enables the Feature Store, deploys a feature store in a
project with the Feast demo data (hourly driver statistics), reads features
from a workbench with the Python SDK and the REST API, defines a new feature
view and feature service with the SDK, queries the feature server metrics
through the OpenShift Thanos Querier, and records which features a model was
trained on with MLflow.

The feature store keeps its definitions and the latest feature values in a
small PostgreSQL database that you deploy in the same project. Step 1 explains
how to choose production storage.

You can run the guide as a cluster admin or use separate accounts: an **RHOAI
admin** for Step 1 and to create the feature store in the dashboard in Step 2,
a **cluster admin** to enable monitoring in Step 5 and to create the MLflow
server in Step 6, and an **RHOAI user** with project `admin` for the rest.

## Prerequisites

- Red Hat OpenShift AI 3.6 (GA).
- An `oc` client matching your OpenShift version, logged in to the cluster.
- An RHOAI admin account for Step 1 and to create the feature store in the
  dashboard in Step 2. Without one, create it
  [with `oc`](02-set-up-feature-store/create-with-oc.md).
- For Steps 5 and 6 only: a cluster admin account to enable monitoring for user
  projects and to create the MLflow server. Both change the whole cluster. Read
  the warning in [Step 6](06-track-features-with-mlflow/README.md#1-create-the-mlflow-server-cluster-admin)
  first.
- Basic Python knowledge for Steps 3, 4, and 6.

## Setup

Clone this repository and run commands from the folder of each step:

```bash
git clone https://github.com/red-hat-data-services/red-hat-ai-examples.git
cd red-hat-ai-examples/examples/feature-store
```

## Usage

Follow the six steps in order. Steps 4, 5, and 6 are optional:

| Step | Guide | Outcome | User |
| --- | --- | --- | --- |
| 1 | [Configure the Feature Store](01-configure-feature-store/README.md) | Component enabled; storage choices understood | RHOAI admin |
| 2 | [Set up a feature store](02-set-up-feature-store/README.md) | PostgreSQL deployed; feature store created in the dashboard; features visible in the dashboard | RHOAI user (project `admin`) and RHOAI admin for the dashboard, or a project `admin` [with `oc`](02-set-up-feature-store/create-with-oc.md) |
| 3 | [Create a workbench and use the Feature Store API](03-use-feature-store-api/README.md) | Online, historical, and REST feature reads from a workbench | RHOAI user (project `admin`) |
| 4 | [Create a feature view and a feature service](04-create-feature-view-and-service/README.md) | Two feature views and two feature services that you define: one is for training only, the other is loaded into the online store and serves online features | RHOAI user (project `admin`) |
| 5 | [Monitor the feature store](05-monitor-feature-store/README.md) | Monitoring enabled; Feast metrics queried through Thanos Querier | Cluster admin |
| 6 | [Track features with MLflow](06-track-features-with-mlflow/README.md) | Training run, model, and features linked in MLflow | Cluster admin, then RHOAI user (project `admin`) |

## Expected outcomes

- The **Develop & train → Feature store** pages list the `demo` project with its
  entity, feature views, and data source.
- A workbench reads the same feature values through the Python SDK and through
  the online feature server REST API.
- Feature views and feature services that you define with the SDK build
  training data, load the latest values into the online store, serve online
  features, and appear in the dashboard, with their lineage and
  materialization.
- OpenShift monitoring collects the feature server metrics, and a query to the
  Thanos Querier endpoint returns them.
- The **Develop & train → Experiments** pages show a training run with the
  features it used, and the model that was registered from it.

## Hardware requirements

No GPU is needed.

| Item | Minimum |
| --- | --- |
| Feature store pod (registry, online, and offline servers) | About 1.5 GiB memory; CPU use is low when idle |
| Workbench | The `default-profile` hardware profile (2 CPUs, 4 GiB memory) |
| PostgreSQL pod | 256 MiB memory requested, up to 1 GiB |
| Storage | 5 GiB for PostgreSQL, 20 GiB for the workbench, and 10 GiB for the MLflow server |

## Clean up

```bash
oc delete project feature-store-demo
```

Deleting the project also removes the PostgreSQL database with its volume,
the ServiceMonitor, and the NetworkPolicies. The cluster-wide setting from
Step 5, `enableUserWorkload: true`, stays on until a cluster admin changes it.
The MLflow server from Step 6 also stays. See
[its clean up](06-track-features-with-mlflow/README.md#clean-up) before you
delete it, because other projects can use it.

## References

- [Feast documentation](https://docs.feast.dev)
- [RHOAI documentation: Working with machine learning features](https://docs.redhat.com/en/documentation/red_hat_openshift_ai_self-managed/)
- [Feast operator](https://github.com/feast-dev/feast/tree/master/infra/feast-operator)
