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
| Feature view | `driver_trips` | The features `avg_daily_trips` and `acc_rate`, read from the data source. It is for training only (`online=False`). |
| Feature service | `driver_trips_v1` | The features of `driver_trips`, for training data only. |
| Feature service | `driver_stats_v1` | The features of `driver_hourly_stats` from Step 2, for training data and real-time inference. |

A feature service is the set of features that one model uses. Applications ask
for it by name.

```mermaid
flowchart LR
    entity["Entity<br/>driver"] --> view["Feature view<br/>driver_trips<br/>(training only)"]
    source["Data source<br/>driver_trips_source"] --> view
    view --> service["Feature service<br/>driver_trips_v1"]
    stats["Feature view<br/>driver_hourly_stats<br/>(from Step 2)"] --> online["Feature service<br/>driver_stats_v1"]
```

The notebook registers the definitions, builds training data through
`driver_trips_v1`, and reads online features through `driver_stats_v1`. You
then find the new objects in the RHOAI dashboard.

### Training data that does not go to production

Each feature view has an `online` setting. It decides where its features can
be used:

| Setting | Training data (offline store) | Real-time inference (online store) |
| --- | --- | --- |
| `online=True` | Yes | Yes. The materialization job loads the latest values. |
| `online=False` | Yes | No. The materialization job skips the feature view. |

Set `online=False` when you need features to train or evaluate a model, but do
not want a model in production to use them. For example, features that you are
still trying out, or data that is only for analysis. The notebook defines
`driver_trips` this way. For real-time inference, it uses `driver_hourly_stats`
from Step 2, whose latest values the materialization job in Step 2 already
loaded into the online store.

> **Note:** Applying definitions from a notebook is a quick way to learn and to
> try out ideas. In production, keep your definitions in a Git repository and
> set it as the feature repository of the feature store
> (`spec.feastProjectDir.git` in the `FeatureStore` resource). The feature store
> applies that repository every time it starts and keeps only the definitions
> that are in it. Git is then the single source of truth, and you review
> changes to features like any other code. To serve a new feature view in
> production, set `online=True` in that repository. When the feature store
> applies the repository, it prepares the online store for the feature view,
> and the materialization job loads its values.

## Prerequisites

- [Step 3](../03-use-feature-store-api/README.md) is complete, and the
  `feast-workbench` workbench is running.

## Procedure

1. Open the `feast-workbench` workbench. Upload
   [Create_Feature_View_And_Service.ipynb](Create_Feature_View_And_Service.ipynb)
   and double-click it to open it.

2. Click **Run → Run All Cells**. The notebook takes about one minute, because
   section 7 waits for the feature store servers to load the new definitions.

## Verification

### In the notebook

Section 6 lists the new feature view `driver_trips` and the new feature
services `driver_trips_v1` and `driver_stats_v1` next to the ones from Step 2:

![Notebook output of section 6 with the lists of feature views and feature services highlighted](images/notebook-apply-output.png)

Section 8 builds training data through `driver_trips_v1`. For each driver and
event time, it returns the values of `avg_daily_trips` and `acc_rate` that were
valid at that time:

![Notebook output of section 8 with the training data table highlighted](images/notebook-training-output.png)

Section 9 reads online features through `driver_stats_v1`, the way a model
server does. It returns one row for each driver, with the latest values of
`conv_rate`, `acc_rate`, and `avg_daily_trips`:

![Notebook output of section 9 with the online features table highlighted](images/notebook-online-output.png)

### In the dashboard

Open **Develop & train → Feature store** and select the **demo** feature
store. The red outlines show what to look at.

1. Click **Feature views**. The list shows `driver_trips` with its description,
   the tag `team=tutorial`, and **2 features**. Its **Store type** is empty,
   because the feature view is for training data only (`online=False`). Click
   `driver_trips`.

   ![Feature views page with the Feature views menu item and the driver_trips row highlighted](images/dashboard-feature-views.png)

2. Click the **Lineage** tab. The entity `driver` and the data source
   `driver_trips_source` feed the feature view `driver_trips`, and the feature
   view feeds the feature service `driver_trips_v1`.

   ![driver_trips lineage with the entity, data source, feature view, and feature service, Lineage tab highlighted](images/dashboard-lineage.png)

3. Click **Feature services**. The list shows `driver_stats_v1` and
   `driver_trips_v1`, each with **1 feature view**.

   ![Feature services page with the Feature services menu item and the driver_stats_v1 and driver_trips_v1 rows highlighted](images/dashboard-feature-services.png)

## Troubleshooting

| Problem | Fix |
| --- | --- |
| `FeatureViewNotFoundException` or `FeatureServiceNotFoundException` in section 8 or 9 | The servers have not loaded the new definitions yet. Wait one minute and run the cell again. |

## Clean up

The next steps do not use the objects from this step. You can keep them.

## Next steps

Continue with [Step 5: Monitor the feature store](../05-monitor-feature-store/README.md).
