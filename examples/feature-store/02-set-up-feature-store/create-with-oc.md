# Create the feature store with `oc`

[← Step 2: Set up a feature store](README.md) ·
[Guide index](../README.md)

This page replaces
[Create the feature store](README.md#4-create-the-feature-store) in Step 2. Use
it when you do not have an RHOAI admin account, or when the dashboard wizard
locks **Remote registry** because the cluster already has a feature store with
the `feature-store-ui` label. A project `admin` can do everything on this page.

## Prerequisites

You completed these parts of [Step 2](README.md):

1. [Create the project](README.md#1-create-the-project).
2. [Deploy PostgreSQL](README.md#2-deploy-postgresql).
3. [Create the data store secret](README.md#3-create-the-data-store-secret).

## Procedure

Run the commands from `examples/feature-store/02-set-up-feature-store/`.

Review [feature-store.yaml](feature-store.yaml), then apply it:

```bash
oc apply -f feature-store.yaml
```

The file creates the same feature store as the dashboard wizard. If you use a
different project name, change `metadata.namespace` in the file.

Then go back to Step 2 and continue with
[Wait for the feature store](README.md#5-wait-for-the-feature-store).

## The fields used in this example

| Field | Purpose |
| --- | --- |
| `metadata.name` | Name of the feature store. Pods and services are named `feast-<name>`, for example `feast-demo-online`. |
| `metadata.labels[feature-store-ui]` | `enabled` makes the feature store appear in the dashboard and in the workbench form. |
| `spec.feastProject` | Name of the Feast project inside the store (`demo`). Workbenches refer to the store by this name. |
| `spec.feastProjectDir.init.template` | Creates a starter feature repository with demo data. `local` uses Parquet files for the offline data. |
| `spec.authz.kubernetes` | Callers authenticate with their OpenShift token. |
| `spec.services.runFeastApplyOnInit` | Runs `feast apply` when the pod starts, so the definitions are registered. This is the default, so the wizard does not write it. |
| `spec.services.registry.local.persistence.store` | Keeps the registry in a database. `type: sql` reads the key `sql` of the Secret `feast-data-stores`. |
| `spec.services.registry.local.server` | Starts the registry server. `grpc` is used by the Python SDK; `restAPI` is used by the dashboard. |
| `spec.services.onlineStore.persistence.store` | Keeps the online values in a database. `type: postgres` reads the key `postgres` of the same Secret. |
| `spec.services.onlineStore.server` | Starts the online feature server. `metrics: true` turns on the Prometheus metrics used in Step 5. |
| `spec.services.offlineStore.server` | Starts the offline server, which builds training datasets for remote clients. |

## The `feature-store-ui` label

The label `feature-store-ui: enabled` controls only whether RHOAI *shows* the
feature store in its UI:

- the **Develop & train → Feature store** pages, and
- the **Connected feature stores** list in the workbench form (Step 3).

It does not change how the feature store runs. Without the label, the servers
work the same and you can still reach them from code, but the dashboard and the
workbench form do not list the feature store. The dashboard reads the feature
definitions through the registry REST API, so keep `restAPI: true` as well.

To add the label to a feature store that already exists:

```bash
oc label featurestore/demo -n feature-store-demo feature-store-ui=enabled
```
