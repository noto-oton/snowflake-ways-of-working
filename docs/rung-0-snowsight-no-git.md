[The ladder](../README.md) / Rung 0

# Rung 0: Snowsight, no Git

Code lives in Workspaces, the editor in Snowsight, with no Git behind it. Whoever wrote it runs it by hand in whichever database they choose. That's the right setup for trying an idea, learning Snowflake or building a prototype you'll throw away, and the wrong one for anything someone depends on.

## The shop

Every page in this guide follows one small example. A shop sells coffee, tea, cake and sandwiches and wants a dashboard of daily sales.

```mermaid
flowchart LR
    raw[(RAW_ORDERS<br/>orders as they arrive)] -.-> clean[ORDERS_CLEAN<br/>view of completed orders]
    clean -.-> daily[(DAILY_SALES<br/>one row per day<br/>and product)]
    daily -.-> dash[Dashboard]
    task[Task at 06:00<br/>every morning] -->|rebuilds| daily
    classDef default fill:#29b5e81a,stroke:#29b5e8
```

- `RAW_ORDERS` holds orders as the checkout system sends them. Orders from members of the shop's loyalty scheme carry the member's name and email, which are personal data.
- `ORDERS_CLEAN` is a view that keeps completed orders and works out each amount as quantity times unit price.
- `DAILY_SALES` holds one row per day and product. A **task**, SQL that Snowflake runs on a schedule, rebuilds it every morning at 06:00.
- The dashboard reads `DAILY_SALES`.

At rung 0 these objects exist wherever someone last ran the scripts that create them, and the scripts exist only in that person's workspace.

## What goes wrong

Snowflake keeps some history, but none of it is built for code, so it's risky to rely on:

- **Time Travel** brings back a dropped table, schema or database, and shows a table's data as it was, for one day unless someone raised the retention (Enterprise edition allows up to 90). It doesn't cover views: there's no `UNDROP VIEW`, so the old text of a dropped or replaced view has to come from query history.
- **Query history** keeps the text of every statement that ran for a year, in `SNOWFLAKE.ACCOUNT_USAGE.QUERY_HISTORY`. If someone changes `ORDERS_CLEAN` on Tuesday and the dashboard is wrong on Wednesday, Monday's `CREATE VIEW` is in there, if you know what to search for.

Neither shows who changed what or why, and both run out. Workspaces doesn't fill the gap: Snowflake documents no file history in Workspaces without Git. The old worksheets kept versions, and they were removed in June 2026.

Nobody else reads a change before it goes live, and two people editing the same view overwrite each other without knowing. Building the prototype with an AI coding agent is fine. It also makes both problems worse: the agent writes and runs changes faster than a person, and at rung 0 nothing records what it did, so move up before anyone depends on what it built ([working with AI agents](working-with-ai.md)).

## When to move up

As soon as anyone depends on the result: a dashboard someone reads each morning, or a table another job uses. Team size doesn't matter. A team of one needs Git as soon as someone relies on its work.

## What rung 1 gives you

**Git** records every change to a set of files: who made it, when and why, with every earlier version kept. **GitHub** stores those files and adds review, so a colleague reads each change before it joins the version everyone uses. Neither changes how Snowflake runs your code; they change how a change gets recorded and agreed.

Next: [rung 1, Git and review](rung-1-git-and-review.md).
