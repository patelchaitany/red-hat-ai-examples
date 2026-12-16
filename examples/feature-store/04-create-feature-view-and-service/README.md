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
| Feature view | `driver_conversion` | The feature `conv_rate`, read from the same data source. It is for training and real-time inference (`online=True`). |
| Feature service | `driver_trips_v1` | The features of `driver_trips`, for training data only. |
| Feature service | `driver_conversion_v1` | The features of `driver_conversion`, for training data and real-time inference. |

A feature service is the set of features that one model uses. Applications ask
for it by name.

```mermaid
flowchart LR
    entity["Entity<br/>driver"] --> trips["Feature view<br/>driver_trips<br/>(training only)"]
    source["Data source<br/>driver_trips_source"] --> trips
    entity --> conversion["Feature view<br/>driver_conversion<br/>(online)"]
    source --> conversion
    trips --> tripsService["Feature service<br/>driver_trips_v1"]
    conversion --> conversionService["Feature service<br/>driver_conversion_v1"]
    conversion -. materialization .-> online[("Online store")]
```

The notebook registers the definitions and builds training data through
`driver_trips_v1`. It then loads the latest values of `driver_conversion` into
the online store and reads them through `driver_conversion_v1`. You then find
the new objects in the RHOAI dashboard.

### Training data that does not go to production

Each feature view has an `online` setting. It decides where its features can
be used:

| Setting | Training data (offline store) | Real-time inference (online store) |
| --- | --- | --- |
| `online=True` (default) | Yes | Yes, after materialization loads the latest values. |
| `online=False` | Yes | No. Materialization skips the feature view. |

Set `online=False` when you need features to train or evaluate a model, but do
not want a model in production to use them. For example, features that you are
still trying out, or data that is only for analysis. The notebook defines
`driver_trips` this way, and `driver_conversion` with `online=True`.

### Materialization

When you register a feature view with `online=True`, the feature store creates
a table for it in the online store. The table starts empty. *Materialization*
fills it: it reads the offline store and writes the latest value of each
feature for each entity, here each driver, into the online store. A model
server then reads those values in milliseconds.

Section 10 of the notebook runs it for `driver_conversion`:

```python
store.materialize_incremental(
    end_date=datetime.now(UTC),
    feature_views=["driver_conversion"],
)
```

The workbench only sends the request. The feature store reads the offline store
and writes the online store.

- The first run loads the values from `end_date` minus the `ttl` of the feature
  view (two days) up to `end_date`.
- Each later run starts where the previous one stopped. Run it again to load
  new data.
- The dashboard shows the loaded time ranges on the **Materialization** tab of
  the feature view.

In production, you do not run materialization by hand. The feature store has a
materialization job, the CronJob from
[Step 2](../02-set-up-feature-store/README.md). Set `schedule` and
`suspend: false` in `spec.cronJob` of the `FeatureStore` resource, so that it
loads new values on a schedule.

> **Note:** Applying definitions from a notebook is a quick way to learn and to
> try out ideas. In production, keep your definitions in a Git repository and
> set it as the feature repository of the feature store
> (`spec.feastProjectDir.git` in the `FeatureStore` resource). The feature store
> applies that repository every time it starts, and the materialization job
> applies it before it loads values. Both keep only the definitions that are in
> the repository, so the objects from this notebook are removed when the
> feature store pod restarts or the materialization job runs. Git is then the
> single source of truth, and you review changes to features like any other
> code. To serve a new feature view in production, add it with `online=True` to
> that repository. The materialization job then loads its values.

## Prerequisites

- [Step 3](../03-use-feature-store-api/README.md) is complete, and the
  `feast-workbench` workbench is running.

## Procedure

1. Open the `feast-workbench` workbench. Upload
   [Create_Feature_View_And_Service.ipynb](Create_Feature_View_And_Service.ipynb)
   and double-click it to open it.

2. Click **Run → Run All Cells**. The notebook takes about two minutes:
   section 8 waits one minute for the feature store servers to load the new
   definitions, and section 10 loads two days of values into the online store.

## Verification

### In the notebook

Section 7 lists the new feature views `driver_conversion` and `driver_trips`,
and the new feature services `driver_conversion_v1` and `driver_trips_v1`, next
to the ones from Step 2:

![Notebook output of section 7 with the lists of feature views and feature services highlighted](images/notebook-apply-output.png)

Section 9 builds training data through `driver_trips_v1`. For each driver and
event time, it returns the values of `avg_daily_trips` and `acc_rate` that were
valid at that time:

![Notebook output of section 9 with the training data table highlighted](images/notebook-training-output.png)

Section 10 loads the latest values of `driver_conversion` into the online
store. It prints the time range that it loaded: the two days up to now.

![Notebook output of section 10 with the loaded time range highlighted](images/notebook-materialize-output.png)

Section 11 reads online features through `driver_conversion_v1`, the way a
model server does. It returns one row for each driver, with the latest value
of `conv_rate`:

![Notebook output of section 11 with the online features table highlighted](images/notebook-online-output.png)

### In the dashboard

Open **Develop & train → Feature store** and select the **demo** feature
store. The red outlines show what to look at.

1. Click **Feature views**. The list shows the two new feature views with
   their descriptions, the tag `team=tutorial`, and their features:
   - `driver_conversion` has the **Store type** **Online**, because it is
     loaded into the online store.
   - `driver_trips` has no **Store type**, because it is for training data
     only (`online=False`).

   ![Feature views page with the driver_conversion and driver_trips rows highlighted](images/dashboard-feature-views.png)

2. Click `driver_conversion`, then the **Materialization** tab. It shows the
   time range that section 10 loaded. The range is shown in the local time of
   your browser.

   ![driver_conversion Materialization tab with the loaded time range highlighted](images/dashboard-materialization.png)

3. Go back to **Feature views** and click `driver_trips`. Click the **Lineage**
   tab. The entity `driver` and the data source `driver_trips_source` feed the
   feature view `driver_trips`, and the feature view feeds the feature service
   `driver_trips_v1`.

   ![driver_trips lineage with the entity, data source, feature view, and feature service, Lineage tab highlighted](images/dashboard-lineage.png)

4. Click **Feature services**. The list shows `driver_conversion_v1` and
   `driver_trips_v1`, each with **1 feature view**.

   ![Feature services page with the driver_conversion_v1 and driver_trips_v1 rows highlighted](images/dashboard-feature-services.png)

## Troubleshooting

| Problem | Fix |
| --- | --- |
| `FeatureViewNotFoundException` or `FeatureServiceNotFoundException` in section 9, 10, or 11 | The servers have not loaded the new definitions yet. Wait one minute and run the cell again. |
| Section 11 returns `None` for `conv_rate` | Section 10 loaded no values. Check that section 10 printed a time range, then run sections 10 and 11 again. The sample data ends shortly before the feature store pod started. If the pod started more than two days (the `ttl`) ago, the data is too old to load. Restart the pod with `oc rollout restart deployment/feast-demo -n feature-store-demo` to create new sample data, then run the whole notebook again. |
| The feature views and feature services from this step are gone | The feature store pod restarted, or the materialization job ran. Both apply the feature repository and keep only the definitions in it. Run the notebook again. |

## Clean up

The next steps do not use the objects from this step. You can keep them. They
are removed the next time the feature store pod restarts or the
materialization job runs.

## Next steps

Continue with [Step 5: Monitor the feature store](../05-monitor-feature-store/README.md).
