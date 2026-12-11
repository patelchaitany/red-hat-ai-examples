# Step 2: Set up a feature store

[← Step 1: Configure the Feature Store](../01-configure-feature-store/README.md) ·
[Step 3: Create a workbench and use the Feature Store API →](../03-use-feature-store-api/README.md) ·
[Guide index](../README.md)

This step uses an **RHOAI user** with project `admin` permissions for the
project, the database, and the materialization job. Creating the feature store
in the dashboard also needs an **RHOAI admin** account; see
[Create the feature store](#4-create-the-feature-store).

## Overview

You create one feature store in an RHOAI project. The Feast operator then:

1. creates a starter feature repository from the Feast `local` template, with
   demo data about drivers (`driver_hourly_stats`);
2. registers the feature definitions (`feast apply`);
3. starts the registry, online, and offline servers in one pod;
4. writes a client configuration that workbenches use in Step 3.

The feature store keeps its definitions (registry) and the latest feature
values (online store) in a PostgreSQL database, so they stay when the pod
restarts. You deploy a small PostgreSQL in the same project for this. The
offline store reads a sample Parquet file that the template creates. It stands
in for the data that you already have; see
[Step 1](../01-configure-feature-store/README.md#choosing-where-the-data-is-stored).

## Prerequisites

- [Step 1](../01-configure-feature-store/README.md) is complete.
- You are logged in with `oc` as an RHOAI user who can create projects, or who
  has `admin` on an existing project.

## Procedure

Run the commands from `examples/feature-store/02-set-up-feature-store/`.

### 1. Create the project

Create a data science project named `feature-store-demo` in the RHOAI
dashboard. The red outlines in the screenshots show where to click.

1. Click **Projects**, then **Create project**.

   ![Projects page with the Projects menu item and the Create project button highlighted](images/create-project.png)

2. Enter the name `Feature Store Demo`. The form shows that the resource name
   will be `feature-store-demo`. Click **Create**.

   ![Create project form with the Name field and the Create button highlighted](images/create-project-form.png)

A cluster admin can create the project with `oc` instead. Projects created
with `oc` do not show in the dashboard until they have the dashboard label, and
a project `admin` cannot add labels to a namespace:

```bash
oc new-project feature-store-demo --display-name="Feature Store Demo"
oc label namespace feature-store-demo opendatahub.io/dashboard=true
```

### 2. Deploy PostgreSQL

[postgresql.yaml](postgresql.yaml) deploys one PostgreSQL pod with a 5 GiB
volume and a service named `postgresql`. It is for learning only: it has no
backups, no high availability, and no TLS.

Create the database credentials with a random password, then deploy the
database:

```bash
oc create secret generic postgresql-credentials -n feature-store-demo \
  --from-literal=POSTGRESQL_USER=feast \
  --from-literal=POSTGRESQL_PASSWORD="$(openssl rand -hex 16)" \
  --from-literal=POSTGRESQL_DATABASE=feast
oc apply -n feature-store-demo -f postgresql.yaml
oc rollout status deployment/postgresql -n feature-store-demo --timeout=5m
```

### 3. Create the data store secret

The feature store reads its database settings from a Secret. Each key is the
store type, and its value is the store settings exactly as they would appear in
`feature_store.yaml`:

| Key | Used by | Settings |
| --- | --- | --- |
| `sql` | Registry | A SQLAlchemy connection string. `cache_ttl_seconds: 60` makes the servers read the registry again every 60 seconds. |
| `postgres` | Online store | Host, port, database, schema, user, and password. |

Create the Secret with the password from step 2:

```bash
PW="$(oc get secret postgresql-credentials -n feature-store-demo \
  -o jsonpath='{.data.POSTGRESQL_PASSWORD}' | openssl base64 -d -A)"
oc create -n feature-store-demo -f - <<EOF
apiVersion: v1
kind: Secret
metadata:
  name: feast-data-stores
type: Opaque
stringData:
  sql: |
    path: postgresql+psycopg://feast:${PW}@postgresql.feature-store-demo.svc.cluster.local:5432/feast
    cache_ttl_seconds: 60
    sqlalchemy_config_kwargs:
      echo: false
      pool_pre_ping: true
  postgres: |
    host: postgresql.feature-store-demo.svc.cluster.local
    port: 5432
    database: feast
    db_schema: public
    user: feast
    password: ${PW}
    sslmode: disable
EOF
unset PW
```

If you use a different project name, change `feature-store-demo` in the host
names too.

### 4. Create the feature store

Create the feature store in the dashboard, as shown below. This needs an RHOAI
admin who also has `admin` on the project: the dashboard page checks for
permission to create `FeatureStore` resources in the RHOAI namespace
(`redhat-ods-applications`). RHOAI admins, such as members of `rhods-admins`,
have it. Cluster admin is not needed.

A project `admin` without RHOAI admin rights can create the same feature store
with `oc`. See [Create the feature store with `oc`](create-with-oc.md), then
continue with [step 5](#5-wait-for-the-feature-store).

1. Open **Settings → Environment setup → Feature stores** and click **Create
   feature store**. If the menu item is missing, turn on the
   [dashboard page](../01-configure-feature-store/README.md#show-the-page-that-creates-feature-stores)
   from Step 1.

   ![Feature stores page with the Feature stores menu item and the Create feature store button highlighted](images/wizard-feature-stores.png)

2. **Details**: enter the name `demo`, select the project **Feature Store Demo**,
   set **Source** to **Feast init**, and set **Template** to **local**. Click
   **Next**.

   ![Details step of the wizard with the Name, Project, Source, and Template fields highlighted](images/wizard-details.png)

   The wizard uses this one name for the `FeatureStore` resource and for the
   Feast project. The *Existing feature store detected* message appears when the
   cluster already has another feature store.

3. **Registry**: keep **Local registry**, **REST API**, and **gRPC**.

   ![Registry step with Local registry, REST API, and gRPC highlighted](images/wizard-registry.png)

   If **Remote registry** is selected and locked, the cluster already has a
   feature store with the `feature-store-ui` label. The wizard then shares that
   store's registry. This guide needs its own registry, so
   [use `oc`](create-with-oc.md).

4. Scroll down to **Registry persistence**. Select **Database**, set
   **Database type** to **sql**, and set **Secret name** to
   **feast-data-stores**. Leave **Secret key name** empty: it defaults to the
   database type, `sql`. Click **Next**.

   ![Registry persistence with Database, the sql database type, and the feast-data-stores secret highlighted](images/wizard-registry-database.png)

5. **Online & offline stores**: under **Online store**, select **Database**, set
   **Database type** to **postgres**, and set **Database secret** to
   **feast-data-stores**. Leave **Secret key name** empty.

   ![Online store with Database, the postgres database type, and the feast-data-stores secret highlighted](images/wizard-online-store.png)

6. Open **Online store server configuration** and turn on **Prometheus
   metrics**, which Step 5 needs. Then turn on **Enable offline store**, which
   Step 3 needs, and keep its default file settings.

   ![Online store server configuration with Prometheus metrics, and Enable offline store highlighted](images/wizard-online-server.png)

7. Scroll down, open **Offline store server configuration**, and set **Log
   level** to **info**. Click **Next**. Do not skip this: the wizard adds an
   offline server only when one of its server settings is set.

   ![Offline store with Offline store server configuration and Log level highlighted](images/wizard-offline-store.png)

8. **Advanced options**: keep **Kubernetes RBAC** and click **Next**.

   ![Advanced options step with Kubernetes RBAC highlighted](images/wizard-advanced.png)

9. **Review**: check that the registry shows **Local (database: sql)** and the
   online store shows **Database (postgres)**. The **YAML preview** shows the
   resource that the wizard creates. Click **Create feature store**.

   ![Review step with the registry configuration, the online store, and the YAML preview highlighted](images/wizard-review.png)

10. Wait until the status is **Ready**. You can then skip
    [step 5](#5-wait-for-the-feature-store).

    ![Deployment page of the demo feature store with the Ready status and the completed conditions highlighted](images/wizard-ready.png)

### 5. Wait for the feature store

```bash
oc wait featurestore/demo -n feature-store-demo \
  --for=jsonpath='{.status.phase}'=Ready --timeout=10m
```

### 6. Load the latest values into the online store

`feast apply` registers the definitions but does not copy data to the online
store. That copy is called *materialization*. The operator creates a CronJob
for it, suspended by default. Run it once:

```bash
oc create job --from=cronjob/feast-demo feast-demo-materialize -n feature-store-demo
oc wait job/feast-demo-materialize -n feature-store-demo --for=condition=complete --timeout=5m
oc logs job/feast-demo-materialize -n feature-store-demo
```

The log ends with lines such as
`driver_hourly_stats from <time> to <time>`.

The values are kept in PostgreSQL. To load newer values later, run the job
again with a new name, such as `feast-demo-materialize-2`. A job name can be
used only once.

## Verification

Check what the operator created:

```bash
oc get featurestore/demo -n feature-store-demo
oc get pods,services,configmaps -n feature-store-demo
```

You see:

- one pod `feast-demo-…` with 3/3 containers running (`registry`, `online`, `offline`);
- the services `feast-demo-registry`, `feast-demo-registry-rest`,
  `feast-demo-online`, and `feast-demo-offline`;
- the ConfigMap `feast-demo-client`, which holds the client
  `feature_store.yaml`.

List the registered feature views from inside the pod:

```bash
oc exec -n feature-store-demo deploy/feast-demo -c registry -- \
  bash -c 'cd /feast-data/demo/feature_repo && feast feature-views list'
```

List the tables in PostgreSQL. The registry tables, such as `feature_views`,
hold the definitions. The tables that start with `demo_`, such as
`demo_driver_hourly_stats`, hold the online values:

```bash
oc exec -n feature-store-demo deploy/postgresql -- psql -d feast -c '\dt'
```

If the feature store does not become ready, look at its status and events:

```bash
oc describe featurestore/demo -n feature-store-demo
oc get events -n feature-store-demo --sort-by='.lastTimestamp'
```

## Explore the feature store in the dashboard

Open **Develop & train → Feature store** in the RHOAI dashboard. Every page has
a **Feature store** selector at the top; choose **demo**. The red outlines in the
screenshots show where to click.

Each part below starts with a short explanation of the term. The example is a
taxi company that keeps facts about its drivers, so that a model can make
predictions about them. The parts build on each other: entities and data
sources come first, then the features and feature views made from them, then
the feature services that group them, and last the lineage that connects
everything.

### Overview page

The **Metrics** tab counts the objects in the feature store: entities, data
sources, datasets, features, feature views, and feature services. A *dataset*
is a saved copy of training data that you can use again. The demo has none.

![Feature store overview with the Overview menu item, the demo selector, and the Metrics tab highlighted](images/overview-metrics.png)

### Entities

An **entity** is the person or thing that you collect information about, such
as a driver, a customer, or a product. Each one has an ID, the *join key*, so
that the facts about driver 1001 are never mixed with those about driver 1002.

The demo has the entity `driver`, identified by `driver_id`. (`__dummy` is
an internal entity that Feast adds for feature views without an entity.)
To learn more, see
[Organizing features by using entities][rh-entities] in the RHOAI
documentation.

![Entities page with the demo selector, the Entities menu item, and the driver row highlighted](images/entities.png)

### Data sources

A **data source** is the place where the raw information is kept, such as a
file or a database table. At the taxi company, it is the log where every trip is
written down.

The demo has file sources (Parquet files), push sources (for streaming writes),
and a request source (values sent with each request).
`driver_hourly_stats_source` is the file with the hourly driver statistics.
To learn more, see
[Specifying the data source for features][rh-sources] in the RHOAI
documentation.

![Data sources page with the Data sources menu item and the driver_hourly_stats_source row highlighted](images/data-sources.png)

### Features

A **feature** is one fact about an entity that helps a model make a
prediction. For a driver, that can be the number of trips per day or how often
the driver accepts a trip. If you picture a spreadsheet with one row per
driver, each column is a feature.

To learn more, see [About feature definitions][rh-features] in the RHOAI
documentation.

The page lists every feature with its type and the feature view it belongs to,
for example `avg_daily_trips`:

![Features page with the Features menu item and the avg_daily_trips row highlighted](images/features.png)

### Feature views

A **feature view** is a group of related features that belong together, like
one labeled sheet in a spreadsheet file. It says which facts are on the sheet,
whom they describe (the entity), and where they come from (the data source).
To learn more, see [Creating feature views][rh-views] in the RHOAI
documentation.

The list shows four feature views. **Batch** feature views read a data source.
**On demand** feature views compute new values from other features and from
values in the request. Click **driver_hourly_stats** to open it.

![Feature views page with the Feature views menu item and the driver_hourly_stats link highlighted](images/feature-views.png)

The **Details** tab shows its data source and entity:

![driver_hourly_stats details with its data source and entity, Details tab highlighted](images/feature-view-details.png)

**Materialization** means copying the latest values from the full history to a
small, fast storage called the [*online store*][rh-online]. It is like saving a phone number
in your phone: the number is the same, but you get it at once. The saved copy
does not refresh itself, so you repeat the copy to keep it up to date.

The **Materialization** tab shows the time range that the job in
[step 6](#6-load-the-latest-values-into-the-online-store) loaded into the
online store:

![driver_hourly_stats materialization interval, Materialization tab highlighted](images/feature-view-materialization.png)

### Feature services

A **feature service** is the list of features that one model needs, saved under
a name. It is like a recipe: it lists what is needed, so everyone who uses it
gets the same features, both when the model learns and when it makes real
predictions.

The demo has three versions of a driver activity service:

![Feature services page listing driver_activity_v1, v2, and v3, with the Feature services menu item highlighted](images/feature-services.png)

### Lineage

**Lineage** is the family tree of your data. It shows where a piece of
information came from and who uses it. If a number looks wrong, you follow the
lines back to its source. Before you change something, you follow them forward
to see what it affects.

On the **Overview** page, the **Lineage** tab draws the map of the whole
feature store: data sources and entities feed feature views, and feature views
feed feature services.

![Lineage graph of the demo feature store with the Lineage tab highlighted](images/overview-lineage.png)

Each feature view also has a **Lineage** tab with the family tree of that one
feature view. For `driver_hourly_stats`, it shows the data source and entity
that feed it, and the feature services that use it:

![driver_hourly_stats lineage with the entity, data source, and feature services, Lineage tab highlighted](images/feature-view-lineage.png)

## Going further

This step is a small, self-contained setup. Before you use a feature store in
production, plan these parts:

| Topic | What to do |
| --- | --- |
| Feature definitions | Keep them in a Git repository and set it in `spec.feastProjectDir.git`, so that the server applies them every time it starts and you review changes like any other code. Applying definitions from a notebook, as in [Step 4](../04-create-feature-view-and-service/README.md), is for learning and trying out ideas. |
| Offline store | Point it at the data that you already have, for example Parquet files on S3-compatible storage or a data warehouse, with `spec.services.offlineStore.persistence`. |
| Database | Use a PostgreSQL database that you operate, with backups and TLS (`sslmode: require` or stronger), instead of the demo pod. For the lowest latency, consider Redis for the online store. |
| Materialization | Set `schedule` and `suspend: false` in `spec.cronJob`, so the CronJob keeps the online store up to date. |
| Access | Give each team only the access it needs. With Kubernetes RBAC, Feast checks the caller's OpenShift identity on every request. |

See the RHOAI documentation for the full set of options.

## Next steps

Continue with
[Step 3: Create a workbench and use the Feature Store API](../03-use-feature-store-api/README.md).

[rh-entities]: https://docs.redhat.com/en/documentation/red_hat_openshift_ai_self-managed/latest/html/working_with_machine_learning_features/defining-ml-features_featurestore#about-organizing-features-by-using-entities_featurestore
[rh-sources]: https://docs.redhat.com/en/documentation/red_hat_openshift_ai_self-managed/latest/html/working_with_machine_learning_features/defining-ml-features_featurestore#specifying-the-data-source-for-features_featurestore
[rh-features]: https://docs.redhat.com/en/documentation/red_hat_openshift_ai_self-managed/latest/html/working_with_machine_learning_features/defining-ml-features_featurestore#about-feature-definitions_featurestore
[rh-views]: https://docs.redhat.com/en/documentation/red_hat_openshift_ai_self-managed/latest/html/working_with_machine_learning_features/defining-ml-features_featurestore#creating-feature-views_featurestore
[rh-online]: https://docs.redhat.com/en/documentation/red_hat_openshift_ai_self-managed/latest/html/working_with_machine_learning_features/configuring_feature_store#configuring-an-online-store_customizing-your-feature-store-configuration
