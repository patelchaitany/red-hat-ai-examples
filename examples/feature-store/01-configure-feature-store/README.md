# Step 1: Configure the Feature Store

[Step 2: Set up a feature store →](../02-set-up-feature-store/README.md) ·
[Guide index](../README.md)

This step uses an **RHOAI admin** account with permission to configure RHOAI
components. After it, an RHOAI user with project `admin` permissions can follow
Steps 2 and 3 without cluster-wide access.

## Overview

### What a feature store does

The Feature Store in RHOAI is based on Feast, an open source feature store.
For the full description, see
[Overview of Feature Store][rh-overview] in the RHOAI documentation.

A *feature* is an input value for a model, for example "a driver's acceptance
rate over the last hour". Without a feature store, each team computes features
in its own training code and again in its own serving code. The two versions
drift apart, and the model sees different values in production than in
training.

A feature store fixes this:

- **One definition.** You define each feature once, in Python, and register it.
- **Two ways to read it.** Training jobs read *historical* values that are
  correct for each point in time. Online inference reads the *latest* values in
  milliseconds.
- **Discovery.** Everyone can see which features exist, who owns them, and
  where the data comes from.

You need one when several models or teams reuse the same features, when online
inference needs low-latency feature lookups, or when training/serving skew is
hurting model quality.

In addition to feature serving, Feast also supports generative AI
applications:

- **Retrieval-augmented generation (RAG).** Feast can store document
  embeddings next to your features and run vector search, for example with
  PostgreSQL and pgvector, or with Milvus. An LLM application uses it to find
  the right context for a question. See
  [Feast for Generative AI](https://docs.feast.dev/getting-started/genai).
- **Model Context Protocol (MCP).** The feature server and the registry
  server can expose Feast as MCP tools. AI agents can then find features and
  read their values. See
  [MCP Feature Server](https://docs.feast.dev/reference/feature-servers/mcp-feature-server).

This guide uses only feature serving.

### How the Feature Store runs in RHOAI

```mermaid
flowchart TB
    admin["RHOAI admin"] -- "enables the component (Step 1)" --> operator["Feast operator<br/>in redhat-ods-applications"]
    user["RHOAI user with project admin"] -- "creates a FeatureStore (Step 2)" --> cr["FeatureStore resource<br/>in the user's project"]
    operator -- reconciles --> cr
    cr --> pod

    subgraph pod["Feature store pod"]
        registry["Registry server<br/>definitions"]
        online["Online server<br/>latest values"]
        offline["Offline server<br/>training data"]
    end

    registry --> registrydb[("Registry database<br/>PostgreSQL")]
    online --> onlinedb[("Online store<br/>PostgreSQL or Redis")]
    offline --> data[("Your existing data<br/>files, S3, or a data warehouse")]

    pod -- "client configuration" --> workbench["Workbench (Steps 3 and 4)"]
    pod -- "label feature-store-ui" --> dashboard["Dashboard Feature store pages"]
```

| Part | What it does |
| --- | --- |
| Feast operator | Watches `FeatureStore` resources and creates the pods, services, client configuration, and network policies for each one. |
| Registry server | Stores the feature definitions: entities, data sources, feature views, and feature services. |
| Online server | Returns the latest feature values for given entity keys over HTTPS. |
| Offline server | Builds training datasets with point-in-time correct joins over Apache Arrow Flight. It reads the data where it already is. |
| Client configuration | A `feature_store.yaml` that points the Python SDK at the three servers. RHOAI mounts it into workbenches. |

### Choosing where the data is stored

The registry and the online store each need a database. The table shows what
this guide uses and what to consider for production. Check the
[RHOAI documentation][rh-online-choice] for the stores that are supported in
your release.

| Store | What it keeps | This guide (Step 2) | Typical production choice |
| --- | --- | --- | --- |
| [Registry][rh-registry] | The feature definitions | `sql` registry on PostgreSQL | A PostgreSQL database that you back up |
| [Online store][rh-online] | The latest value of each feature | PostgreSQL | PostgreSQL or Redis |
| [Offline store][rh-offline] | The history of the feature data | A sample Parquet file that the feature store creates | The data that you already have |

The **offline store is not new infrastructure**. It is the data that your
teams already collect, such as Parquet files on S3-compatible storage or tables
in a data warehouse. Feast reads that data where it is, to build training data
and to load the latest values into the online store. You do not copy your data
into the feature store. You tell Feast where the data is and which store type
reads it, for example `file`, `duckdb`, `spark`, `trino`, `snowflake.offline`,
or `bigquery`.

In this guide, the PostgreSQL database for the registry and the online store
runs in the project, next to the feature store. It is for learning only. In
production, use a database that you operate and back up.

How to choose the **online store**:

| Online store | Choose it when |
| --- | --- |
| SQLite (default) | You only try things out. The data lives in the pod's storage. Not for production. |
| PostgreSQL | You already run PostgreSQL and need moderate request rates. Simple to operate and back up. |
| Redis | You need the lowest latency or very high request rates. Data is kept in memory. |

The operator also accepts other online store types, such as `dynamodb`,
`bigtable`, `cassandra`, `mysql`, `milvus`, and `mongodb`. To list every type
your cluster accepts:

```bash
oc explain featurestore.spec.services.onlineStore.persistence.store.type
```

## Prerequisites

You need:

- Red Hat OpenShift AI 3.6 (GA) installed on OpenShift;
- an `oc` client matching your OpenShift version, logged in to the cluster;
- an RHOAI admin account with permission to manage the `DataScienceCluster`
  and the dashboard configuration.

## Procedure

### Enable the Feature Store component

Find the `DataScienceCluster` resource used by your RHOAI installation:

```bash
oc get datasciencecluster
```

Check the current state of the Feature Store (`default-dsc` below):

```bash
oc get datasciencecluster default-dsc \
  -o jsonpath='{.spec.components.data.featureStore.managementState}{"\n"}'
```

If it does not print `Managed`, enable it:

```bash
oc patch datasciencecluster default-dsc --type=merge \
  -p '{"spec":{"components":{"data":{"featureStore":{"managementState":"Managed"}}}}}'
```

The Feature Store and the Data Registry share the `data` section but have
separate management states. Changing one does not change the other.

The **Develop & train → Feature store** pages are shown in the dashboard by
default.

### Show the page that creates feature stores

In Step 2 you create the feature store in the dashboard. The dashboard page
for this is off by default. Turn it on:

```bash
oc patch odhdashboardconfig odh-dashboard-config -n redhat-ods-applications \
  --type=merge -p '{"spec":{"dashboardConfig":{"featureStoreAdmin":true}}}'
```

Reload the dashboard. **Settings → Environment setup → Feature stores** is now in
the menu. Skip this if you create the feature store
[with `oc`](../02-set-up-feature-store/create-with-oc.md) instead.

## Verification

Wait until the data components report ready, then check the operator:

```bash
oc wait --for=condition=DataReady datasciencecluster/default-dsc --timeout=10m

oc get deployment feast-operator-controller-manager -n redhat-ods-applications
```

The deployment shows `1/1` ready.

In the RHOAI dashboard, open **Develop & train → Feature store**. The
**Overview** page loads and shows **No feature stores**, because you create the
first one in Step 2.

![Feature store overview page showing No feature stores, with the Develop & train and Feature store menu items highlighted](images/feature-store-overview.png)

If the menu entry is missing, check the operator and its events from a
**cluster-admin terminal**:

```bash
oc describe deployment feast-operator-controller-manager -n redhat-ods-applications
oc get events -n redhat-ods-applications --sort-by='.lastTimestamp' | grep -i feast
```

## Next steps

Continue with [Step 2: Set up a feature store](../02-set-up-feature-store/README.md).

[rh-overview]: https://docs.redhat.com/en/documentation/red_hat_openshift_ai_self-managed/latest/html/working_with_machine_learning_features/overview-of-ml-features-and-feature-store.adoc_featurestore#overview-of-feature-store_featurestore
[rh-registry]: https://docs.redhat.com/en/documentation/red_hat_openshift_ai_self-managed/latest/html/working_with_machine_learning_features/configuring_feature_store#configuring-the-feature-registry_customizing-your-feature-store-configuration
[rh-online]: https://docs.redhat.com/en/documentation/red_hat_openshift_ai_self-managed/latest/html/working_with_machine_learning_features/configuring_feature_store#configuring-an-online-store_customizing-your-feature-store-configuration
[rh-offline]: https://docs.redhat.com/en/documentation/red_hat_openshift_ai_self-managed/latest/html/working_with_machine_learning_features/configuring_feature_store#configuring-an-offline-store_customizing-your-feature-store-configuration
[rh-online-choice]: https://docs.redhat.com/en/documentation/red_hat_openshift_ai_self-managed/latest/html/working_with_machine_learning_features/configuring_feature_store#online-store-selection-and-tuning-for-feature-store_customizing-your-feature-store-configuration
