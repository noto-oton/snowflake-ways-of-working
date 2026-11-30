[The ladder](../README.md) / [Rung 2](rung-2-overview.md) / Environments and data

# Environments and data

At rung 2 the shop has three environments, as databases in one account: `SHOP_DEV` for trying changes, `SHOP_QA` for checking them on realistic data, and `SHOP_PROD` for the business. Code and data move in opposite directions: one commit moves up from DEV to PROD, while copies of data move down.

```mermaid
flowchart LR
    subgraph code [Code moves up: one commit]
        direction BT
        c[Commit on main]:::cGit --> cd[(SHOP_DEV)]:::cSf --> cq[(SHOP_QA)]:::cSf --> g{Gate}:::cProd --> cp[(SHOP_PROD)]:::cProd
    end
    subgraph data [Data moves down: copies]
        direction TB
        p[(PROD raw tables)]:::cProd -.->|nightly task, role<br/>SHOP_QA_REFRESH_ROLE,<br/>masked, named columns| q[(QA raw tables)]:::cSf
        p -.->|last 30 days, masked| d[(DEV raw tables)]:::cSf
        q -.->|a sample per<br/>pull request| s[(Scratch database)]:::cSf
    end
    code ~~~ data
    classDef cGit fill:#8c959f33,stroke:#8c959f
    classDef cSf fill:#29b5e84d,stroke:#29b5e8
    classDef cProd fill:#bf2d4e4d,stroke:#bf2d4e,stroke-width:2px
    style code fill:#8c959f0d,stroke:#8c959f
    style data fill:#8c959f0d,stroke:#8c959f
```

## Several developers, one DEV

The dev job deploys `main` into `SHOP_DEV` on every merge. That keeps `SHOP_DEV.SALES` in step with `main`, so everyone builds on the same raw tables, and the refresh task fills them with a small sample of PROD's data. It also means a change someone is still trying there gets overwritten, and two people editing `ORDERS_CLEAN` overwrite each other. Give each person a space of their own and leave `SHOP_DEV.SALES` to the pipeline. An AI agent works in its developer's space, with the same role and on the same masked sample, and that space is where it may change things without asking ([working with AI agents](working-with-ai.md#whose-user-and-role)):

- dbt, where most changes happen: one dev target per person, each with its own schema, such as `SHOP_DEV.DBT_SAM`. dbt creates the schema on the first run.
- DCM: plan your branch against `SHOP_DEV` from Workspaces to see what it would change, and leave deploying to the pipeline. Planning from Workspaces still needs ownership of the DEV project, which also allows deploying, so this is a team rule that Snowflake doesn't enforce. Snowflake's PLAN privilege, in preview, separates the two, but Workspaces doesn't support it yet.
- Plain SQL: run it in a personal zero-copy clone, such as `SHOP_DEV.SALES_SAM`, and drop the clone after the merge.

```mermaid
flowchart LR
    main[main branch]:::cGit -->|dev job on every merge,<br/>user SVC_SHOP_DEV_DEPLOY| sales
    subgraph shopdev [SHOP_DEV, in Snowflake]
        sales[(SALES<br/>owned by the pipeline)]:::cDcm
        dsam[(DBT_SAM<br/>Sam's dbt models)]:::cDbt
        dalex[(DBT_ALEX<br/>Alex's dbt models)]:::cDbt
        csam[(SALES_SAM<br/>Sam's clone for plain SQL)]:::cSf
    end
    sam([Sam in Workspaces,<br/>user SAM, role<br/>SHOP_DEVELOPER_ROLE]):::cPerson --> dsam
    sam --> csam
    sam -->|plans DCM,<br/>never deploys| sales
    alex([Alex in Workspaces,<br/>user ALEX, role<br/>SHOP_DEVELOPER_ROLE]):::cPerson --> dalex
    sales -.->|read| dsam
    sales -.->|read| dalex
    sales -.->|zero-copy clone| csam
    classDef cPerson fill:#946a104d,stroke:#946a10
    classDef cGit fill:#8c959f33,stroke:#8c959f
    classDef cSf fill:#29b5e84d,stroke:#29b5e8
    classDef cDcm fill:#1f7f5e4d,stroke:#1f7f5e
    classDef cDbt fill:#ff694b4d,stroke:#ff694b
    style shopdev fill:#29b5e80d,stroke:#29b5e8
```

## Data in QA

QA only proves something if its data looks like PROD's. Refresh it from PROD:

- Copy data, not objects: refill QA's raw tables with `INSERT OVERWRITE ... SELECT` from PROD, so DCM still owns every table.
- Name every column in the copy, never `SELECT *`. A column added to PROD later stays empty in QA until someone adds it to the list, which is when to decide whether it holds personal data. The copy lives in the setup SQL, so that decision is a reviewed change.
- Run the copy as a Snowflake task owned by its own role, `SHOP_QA_REFRESH_ROLE`, which reads PROD's raw tables and writes QA's and DEV's. No GitHub job then reads PROD except the prod job.
- Run it nightly, or before each release if QA must match PROD on the day. DEV gets a small sample, such as the last 30 days of orders.
- If PROD holds personal data, as the shop's loyalty orders do, add a **masking policy** that shows `SHOP_QA_REFRESH_ROLE` masked values. Masking applies whenever a query reads the column, so QA only ever stores masked values. Masking policies need Enterprise edition. With tag-based masking, the policy follows a tag, so a new column is masked as soon as someone tags it.
- Mask so the same value always gives the same result. A policy that returns a fixed string, such as `***`, turns every customer into one, so joins and counts on that column in QA match everything or nothing. A hash of the value, such as `SHA2` for text, keeps them working, though Snowflake warns that hashes can collide. Leave amounts and dates unmasked unless they identify someone, so QA's totals and spread look like PROD's. A consistent hash is still personal data under the GDPR, because anyone who can hash a known value can find its rows.

Anyone who can push a branch can read whatever QA holds, through the pull request check ([checks](rung-2-checks.md#the-pull-request-check)). Whether personal data may be copied to a test environment at all, masked or not, is a data-protection decision for whoever is responsible for that data. Make it before the first refresh.

### Other options for test data

| Option | When it fits | What to know |
|---|---|---|
| A masked copy of named columns (the shop's choice) | PROD holds personal data, or you want each new column decided | Costs a nightly copy, and a new column arrives empty until someone adds it |
| A zero-copy clone of PROD's raw schema | QA may hold PROD's real values | Fast, and you pay storage only for what changes afterwards. The clone holds real values, because masking only hides them when read, and it carries PROD's grants on its tables. QA's tables then no longer come from QA's DCM project |
| Generated data | PROD's data may not leave PROD at all | Tests miss what only real data shows, and someone has to maintain the generator |

## One account or several

The shop keeps its environments as databases in one account. Separate accounts per environment, in one Snowflake organisation, give a hard boundary with different logins and admins, which regulated data sometimes requires. The cost is that copying PROD's data into a test environment needs replication or data sharing, and every account-level object exists once per account, so the setup SQL runs once in each. Each GitHub environment then points at its own account. Rung 3 compares the layouts ([one account or several](rung-3-platform.md#one-account-or-several)).
