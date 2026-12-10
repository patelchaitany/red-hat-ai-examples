# Step 4: Create a feature view and a feature service

[← Step 3: Create a workbench and use the Feature Store API](../03-use-feature-store-api/README.md) ·
[Step 5: Monitor the feature store →](../05-monitor-feature-store/README.md) ·
[Guide index](../README.md)

This step uses the same **RHOAI user** with project `admin` permissions as
Steps 2 and 3.

## Overview

In Steps 2 and 3 you used the definitions that came with the feature store. In
this step you write your own with the Feast SDK, in the
[Create_Feature_View_And_Service.ipynb](Create_Feature_View_And_Service.ipynb)
notebook:

| Object | Name | What it is |
| --- | --- | --- |
| Entity | `driver` | The thing that features describe. Its join key `driver_id` is used to look up features. |
| Data source | `driver_trips_source` | The existing driver data that the offline server reads: `data/driver_stats.parquet`. |
| Feature view | `driver_trips` | The features `avg_daily_trips` and `acc_rate`, read from the data source. |
| Feature service | `driver_trips_v1` | The features that one model uses. Applications ask for it by name. |

```mermaid
flowchart LR
    entity["Entity<br/>driver"] --> view["Feature view<br/>driver_trips"]
    source["Data source<br/>driver_trips_source"] --> view
    view --> service["Feature service<br/>driver_trips_v1"]
```

The notebook registers the definitions, loads the latest values into the online
store, and reads them through the feature service. You then find the new
objects in the RHOAI dashboard.

> **Important:** Definitions that you apply from a workbench last only until
> the feature store pod restarts. Each time the pod starts, it runs
> `feast apply` with the feature repository on the server, and that removes
> every object that is not in the repository, including the ones from this
> step. This step is for learning. For production, keep your definitions in a
> Git repository and set it as the feature repository of the feature store
> (`spec.feastProjectDir.git` in the `FeatureStore` resource), so that the
> server applies them every time it starts.

## Prerequisites

- [Step 3](../03-use-feature-store-api/README.md) is complete, and the
  `feast-workbench` workbench is running.
- The `oc` CLI is logged in to the cluster as your user, with `admin` on the
  `feature-store-demo` project.

## Procedure

### 1. Run the notebook

1. Open the `feast-workbench` workbench. Upload
   [Create_Feature_View_And_Service.ipynb](Create_Feature_View_And_Service.ipynb)
   and double-click it to open it.

2. Click **Run → Run All Cells**.

   The notebook defines the objects and registers them (sections 1 to 6). It
   then stops at section 7 with a `RuntimeError`. This is expected: the online
   table for the new feature view does not exist yet.

   ![Notebook output of section 7 with the RuntimeError that says the online table for driver_trips is not ready](images/notebook-not-ready.png)

### 2. Create the online table

The online store keeps the latest values of each feature view in its own
PostgreSQL table. `apply` from a workbench goes through the registry server,
which saves the definitions but does not create the table. Only `feast apply`
on the feature store server, which has the database settings, creates it.

Run this command in your terminal. It applies the `driver_trips` feature view
again on the server, which creates its table:

```bash
oc exec -n feature-store-demo deploy/feast-demo -c online -- python -c '
from feast import FeatureStore

store = FeatureStore(".")
store.apply([store.get_feature_view("driver_trips")])
print("Online table ready for driver_trips")
'
```

The command prints `Online table ready for driver_trips`.

> **Warning:** Do not load values into the online store (materialize) before
> the table exists. The write fails and leaves the online server's database
> connection in a failed state. After that, every online read fails until the
> feature store pod restarts. The check in section 7 of the notebook prevents
> this.

### 3. Run the rest of the notebook

1. Wait one minute, so that the online server loads the new definitions from
   the registry.
2. Click the code cell in section 7, then click **Run → Run Selected Cell and
   All Below**.

   ![JupyterLab Run menu with Run Selected Cell and All Below highlighted](images/run-cell-and-below.png)

If section 7 still reports that the table is not ready, wait another minute and
run the cell again.

## Verification

### In the notebook

Section 6 lists the new feature view `driver_trips` and the new feature service
`driver_trips_v1` next to the ones from Step 2:

![Notebook output of section 6 with the lists of feature views and feature services highlighted](images/notebook-apply-output.png)

Section 8 loads the values of the last two days (the `ttl` of the feature view)
into the online store. Section 9 reads `acc_rate` and `avg_daily_trips` for
drivers 1001, 1002, and 1003 through the feature service:

![Notebook output with the materialization log and the online features table highlighted](images/notebook-online-output.png)

### In the dashboard

Open **Develop & train → Feature store** and select the **demo** feature
store. The red outlines show what to look at.

1. Click **Feature views**. The list shows `driver_trips` with its description,
   the tag `team=tutorial`, and **2 features**. Click `driver_trips`.

   ![Feature views page with the Feature views menu item and the driver_trips row highlighted](images/dashboard-feature-views.png)

2. Click the **Materialization** tab. It shows the time range that the notebook
   loaded into the online store. The dashboard shows the range in your
   browser's time zone.

   ![driver_trips Materialization tab with the tab and the materialization interval highlighted](images/dashboard-materialization.png)

3. Click the **Lineage** tab. The entity `driver` and the data source
   `driver_trips_source` feed the feature view `driver_trips`, and the feature
   view feeds the feature service `driver_trips_v1`.

   ![driver_trips lineage with the entity, data source, feature view, and feature service, Lineage tab highlighted](images/dashboard-lineage.png)

4. Click **Feature services**. The list shows `driver_trips_v1` with **1
   feature view**.

   ![Feature services page with the Feature services menu item and the driver_trips_v1 row highlighted](images/dashboard-feature-services.png)

## Troubleshooting

| Problem | Fix |
| --- | --- |
| Section 7 still fails after a few minutes | Run the `oc exec` command again and check that it prints `Online table ready for driver_trips`. |
| `FeatureViewNotFoundException` in the `oc exec` command | The feature store pod restarted after you ran the notebook, so the definitions are gone. Run the notebook again from the top. |
| Every online read fails with `INERROR` or `UndefinedTable` in the online server log | Values were loaded before the table existed. Restart the feature store pod with `oc delete pod -n feature-store-demo -l feast.dev/name=demo,pod-template-hash`, then run the notebook again from the top. |
| `oc exec` fails with `Forbidden` | Your user needs `admin` on the `feature-store-demo` project. |

## Clean up

The next steps do not use the objects from this step. To remove them, restart
the feature store pod:

```bash
oc delete pod -n feature-store-demo -l feast.dev/name=demo,pod-template-hash
```

When the pod starts, `feast apply` removes `driver_trips`, `driver_trips_v1`,
`driver_trips_source`, and the online table of `driver_trips`. The definitions
from Step 2 and their online values stay in PostgreSQL.

## Next steps

Continue with [Step 5: Monitor the feature store](../05-monitor-feature-store/README.md).
