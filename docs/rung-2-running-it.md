[The ladder](../README.md) / [Rung 2](rung-2-overview.md) / Running it

# Running it

Once deployed, the shop runs inside Snowflake. A task rebuilds `DAILY_SALES` at 06:00, the dashboard runs on a compute pool, and every query uses a warehouse. This page covers what runs on a schedule, how you hear when it fails, and how you keep the bill in check. None of it needs GitHub.

```mermaid
flowchart LR
    subgraph night [Overnight]
        r[Refresh task<br/>PROD raw to QA and DEV,<br/>masked. Runs as role<br/>SHOP_QA_REFRESH_ROLE]:::cSetup
        d[Drift task<br/>plans PROD. Runs as role<br/>SHOP_PROD_DEPLOYER_ROLE]:::cDcm
    end
    subgraph morning [06:00]
        t[dbt task on SHOP_PROD_WH.<br/>Runs as role<br/>SHOP_PROD_TRANSFORM_ROLE]:::cDcm --> daily[(DAILY_SALES)]:::cDbt -.-> dash[Dashboard on a compute<br/>pool. Runs as role<br/>SHOP_DASHBOARD_ROLE]:::cApp
    end
    subgraph fail [When something goes wrong]
        ei[Error integration<br/>SNS, Event Grid or Pub/Sub]:::cReport --> person([A named person]):::cPerson
        al[Alert: SHOP_PROD changed<br/>outside the pipeline]:::cReport --> person
    end
    r -->|fails| ei
    d -->|plan not empty| ei
    t -->|fails| ei
    classDef cPerson fill:#946a104d,stroke:#946a10
    classDef cDcm fill:#1f7f5e4d,stroke:#1f7f5e
    classDef cDbt fill:#ff694b4d,stroke:#ff694b
    classDef cApp fill:#a3507f4d,stroke:#a3507f
    classDef cSetup fill:#7d5cb84d,stroke:#7d5cb8
    classDef cReport fill:#8c959f0d,stroke:#8c959f,stroke-dasharray:5 4
    style night fill:#29b5e80d,stroke:#29b5e8
    style morning fill:#29b5e80d,stroke:#29b5e8
    style fail fill:#8c959f0d,stroke:#8c959f
```

## Schedules

Tasks are the default for data work. Run history, retries and task graphs (one task running after another) sit in Snowsight next to the data. A dynamic table, which Snowflake keeps within a set time of its sources, removes the schedule altogether when that describes the job better.

GitHub Actions can run on a timer, but GitHub says scheduled runs can be delayed under load, worst at the top of the hour, and some queued runs dropped; they run in UTC from the default branch. Keep them for jobs nobody waits for that don't need PROD, such as a weekly list of stale branches. A scheduled job can't use the PROD identity unless a reviewer approves each run. Snowflake doesn't host Airflow; if your company already runs it, the open-source Snowflake provider supports workload identity federation.

Deploying tasks has traps. A new task starts suspended, and `CREATE OR ALTER TASK` can't resume or suspend one, so the deploy must resume each task explicitly with `ALTER TASK ... RESUME`, or `SYSTEM$TASK_DEPENDENTS_ENABLE` for a whole graph. Changing a task in a graph means suspending its root task first. The task's owner role needs `EXECUTE TASK` on the account, which only `ACCOUNTADMIN` can grant, plus `EXECUTE MANAGED TASK` for serverless tasks.

A task has no user: it runs as the role that owns it, and query history shows its runs under the user `SYSTEM`. In the shop, `SHOP_PROD_TRANSFORM_ROLE` owns the 06:00 task, so the daily run can rebuild what dbt builds and nothing else: it can't drop a raw table or touch what DCM deployed ([dbt Projects on Snowflake](rung-2-tools.md#dbt-projects-on-snowflake)). The drift task belongs to `SHOP_PROD_DEPLOYER_ROLE`, because planning the DCM project has needed ownership of it. Once Snowflake's PLAN privilege, now in preview, is generally available, a role that can plan but not deploy can own the drift task instead.

## Hearing about failures

A failing task that nobody hears about is a dashboard quietly showing yesterday's numbers. Set `ERROR_INTEGRATION` on the root task to send a message to Amazon SNS, Azure Event Grid or Google Pub/Sub on each failure; child tasks report through their root. Email and webhook integrations aren't supported there. For those, Snowflake's alert template `TASKS_ERROR_RATE` notifies when the error rate crosses a threshold you choose, which needs `LOG_EVENT_LEVEL` set to `INFO` on the tasks. Either way, a named person must receive it.

## Keeping cost in check

Give each environment its own **warehouse**, `SHOP_DEV_WH`, `SHOP_QA_WH` and `SHOP_PROD_WH`, so DEV work can't slow PROD and each environment's spend is visible. X-Small with `AUTO_SUSPEND = 60` suits DEV and the pipelines; a warehouse bills per second with a 60-second minimum each time it starts.

Put a **resource monitor** on each warehouse to warn, and suspend if you choose, at a credit limit. `SHOP_DEV_WH` needs its monitor most, because an AI agent can run many queries for one task and each costs warehouse time like anyone's. Resource monitors cover warehouses only. Serverless features, compute pools and AI services need a **budget** instead: a monthly limit across the account, or a custom budget for a group of objects, up to 100 per account. Compute pools bill per hour while running, so set `AUTO_SUSPEND_SECS` and suspend services and pools after a demo.

Storage needs a decision per environment. A permanent table keeps changed data for its Time Travel period and then for 7 days of Fail-safe, so a nightly `INSERT OVERWRITE` into QA keeps about a week of full copies you pay for. You might make the `SALES` schema `TRANSIENT` in QA and DEV, because transient tables have no Fail-safe. PROD needs the opposite. Time Travel is the only way to get data back after a bad change, and it keeps one day unless the account, database or schema says otherwise, so set `DATA_RETENTION_TIME_IN_DAYS` to at least 7 on PROD's raw tables. Enterprise edition allows up to 90.
