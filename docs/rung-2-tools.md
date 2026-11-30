[The ladder](../README.md) / [Rung 2](rung-2-overview.md) / What deploys each object

# What deploys each object

At rung 1 every object came from a script someone ran. At rung 2 each kind of object gets the tool that suits it, and the pipeline runs the tool. In the shop, DCM Projects declares the schema, `RAW_ORDERS`, their grants and the 06:00 task; dbt builds `ORDERS_CLEAN` and `DAILY_SALES` and grants access to them; Streamlit hosts the dashboard. Account-level objects stay in setup SQL until [rung 3](rung-3-platform.md). Each object belongs to exactly one tool ([who manages what](rung-2-overview.md#who-manages-what)).

| What you ship | Tool | Status |
|---|---|---|
| Schemas, tables, views, dynamic tables, tasks and grants, plus databases, warehouses and roles | DCM Projects | Generally available |
| A few objects, simply | `CREATE OR ALTER` scripts, as at rung 1 | Generally available |
| Transformations | dbt Projects on Snowflake | Generally available |
| An internal dashboard | Streamlit in Snowflake | Generally available |
| An app for other Snowflake accounts, or your own Docker image | [Snowflake Native Apps and Snowpark Container Services](native-apps-and-containers.md) | Generally available |

Release dates are in the [fact sheet](research-fact-sheet.md#4-deploy-tools-and-snowflake-behaviour).

Moving from rung 1 scripts: bring objects into DCM one schema at a time, transformations into dbt, and scheduled scripts into tasks that DCM defines. This is the third of rung 2's [three stages](rung-2-overview.md#three-stages), after the deploys are automated.

## DCM Projects

You write `DEFINE` statements that describe what should exist, such as `RAW_ORDERS` and its columns. DCM compares them with the environment, shows a **plan** of `CREATE`, `ALTER` and `DROP` statements, and applies it when you deploy. One set of files serves every environment, with the differences, such as the database's name, filled in from the project's configuration. Workspaces can plan and deploy DCM projects from the browser, with the developer's own roles.

`DEFINE` files, like dbt models, are work agents do well (CoCo CLI, for one, ships a skill for each): each is a small declarative file, and the plan or the build shows at once whether it's right. Decide yourself what each role is granted and which columns are masked, because a plan lists a `GRANT` without saying whether it should exist.

```mermaid
flowchart LR
    files[DEFINE files<br/>one set for every environment]:::cDcm --> plan
    conf[Configuration<br/>DEV, QA or PROD values]:::cDcm --> plan
    now[(The environment<br/>as it is now)]:::cSf -.->|read| plan
    plan[Plan: CREATE, ALTER<br/>and DROP statements]:::cDcm --> rev([Someone reads it]):::cPerson --> dep[Deploy works out the<br/>changes again and applies them]:::cDcm --> after[(The environment<br/>afterwards)]:::cSf
    classDef cPerson fill:#946a104d,stroke:#946a10
    classDef cSf fill:#29b5e84d,stroke:#29b5e8
    classDef cDcm fill:#1f7f5e4d,stroke:#1f7f5e
```

Limits:

- Removing a `DEFINE` drops the object, data included ([catching drops](rung-2-checks.md#catching-drops-before-they-happen)). To stop managing an object and keep it, unmanage it first with Snowflake's system function for that (in preview), then remove the `DEFINE`.
- Defining `GRANT OWNERSHIP` on an object that already has other grants makes plan and deploy fail, unless the project defines those grants too.
- Deploy recomputes the changes instead of replaying the plan you read, so a failure half-way can leave a partial state.
- Some table changes aren't supported, such as reordering columns or changing a column to an incompatible type.
- A project holds up to 10,000 objects, grants and attachments, and 50 MB. Application roles aren't supported.
- Task graphs, Streamlit apps, secrets, and attaching tags and policies are in preview.

DCM and Terraform both cover roles and warehouses, so decide which tool owns each one and write it down ([Terraform or DCM](rung-3-platform.md#terraform-or-dcm)).

### Changes that move data

A definition describes an end state, and some changes are a move between two states: renaming a column and keeping its values, splitting a table, filling a new column from an old one. DCM's documentation offers no rename, so a name that disappears from a `DEFINE` is dropped and the new name arrives empty; `CREATE OR ALTER TABLE` does the same ([rung 1](rung-1-git-and-review.md#scripts-safe-to-rerun)). Make such a change in steps, known as **expand and contract**, each one its own pull request:

1. Expand: add the new column next to the old one. Nothing reads it yet.
2. Fill it with a one-off script, and have whatever writes the table write both columns.
3. Switch the readers, such as the dbt models, to the new column.
4. Contract: remove the old column, listed as an intended drop ([catching drops](rung-2-checks.md#catching-drops-before-they-happen)).

Plan these steps yourself: renaming the column in the `DEFINE`, the obvious edit for an agent or a person, drops the old values. Once the order is set, an agent can write each step.

The script in step 2 changes data, not definitions, so it belongs to no declarative tool. Keep such scripts in a folder of their own, each safe to rerun, and let the pipeline run them after the DCM deploy in DEV, QA and PROD like any other change. Snowflake's DCM CI/CD page has the same slot: scripts that run after the deploy.

### When a loader creates the raw tables

The shop's DCM project defines `RAW_ORDERS`. In many accounts the tool that loads the data creates its own tables and adds columns as the source changes, and then DCM mustn't define them: a column the loader adds would show as drift at the next plan. The rule of one tool per object settles it. The loader owns the tables it creates, in a schema of their own and with a role of its own; DCM defines that schema, the grants on it, and everything downstream. To bring such a table under DCM later, define it in the project: DCM can take over an object another role owns, provided the project's owner role holds that role.

### Other options for objects

| Option | How it works | When it fits |
|---|---|---|
| DCM Projects (the shop's choice) | You describe the end state; DCM plans the difference and applies it | You want a plan before each deploy, removed objects dropped, and grants kept in Git |
| `CREATE OR ALTER` scripts | Each file creates or changes its objects. Nothing plans, and deleting a file leaves the object in place | A few objects, kept simple |
| schemachange | Runs numbered migration scripts once each, in order, and records which ran | Teams used to migrations. It has no workload identity federation, so it logs in with a key pair |
| Flyway or Liquibase | Migration tools that run versioned change scripts and record them in a history table. Both support Snowflake | Teams that already use one for other databases. Liquibase's Snowflake pages describe password, key-pair and OAuth logins, not workload identity federation |

Migration tools keep every step, while DCM keeps only the end state. With migrations, removing an object takes a new script that drops it.

## dbt Projects on Snowflake

**dbt** is an open-source tool where each transformation is a `SELECT` in its own file; dbt works out the order, builds the tables and views, and tests them. dbt Projects on Snowflake runs dbt Core inside Snowflake as a `DBT PROJECT` object, so there's no dbt server or licence. DCM and dbt don't compete: DCM creates the schemas, the raw tables and their grants, and dbt builds what reads from them. Workspaces can deploy dbt projects too, with the developer's roles. For simple transformations, a dynamic table (a table defined by a query, which Snowflake keeps up to date) declared in DCM can replace dbt.

The 06:00 task runs `EXECUTE DBT PROJECT`. It needs a warehouse, because serverless tasks can't run dbt projects, and it must sit in the project's schema. Each deploy replaces the object's single live version, so pin what PROD runs by deploying from a commit or protected tag, and pin dbt's own version with `DBT_VERSION`.

Deploying the project and running it are separate jobs with separate roles, as Snowflake's dbt guidance recommends. `SHOP_PROD_DEPLOYER_ROLE` creates and replaces the `DBT PROJECT` object and never transforms data. `SHOP_PROD_TRANSFORM_ROLE` is the role named in the project's production target: dbt builds with that role's privileges, limited further to what the role that called it can do. It may use the project and the warehouse, read `RAW_ORDERS`, and create tables and views in the schema, and it owns what it builds. The suggested set-up has it own the 06:00 task too, because a task calls dbt as its owner role: DCM defines the task and passes its ownership to the transform role, which DCM allows only when the project's owner role holds the receiving role. So `SHOP_PROD_DEPLOYER_ROLE` is granted `SHOP_PROD_TRANSFORM_ROLE`, and no person is.

The split matters because the daily run executes whatever the project and its packages contain. A model that happens to be named like a raw table can't replace `RAW_ORDERS`, because replacing a table drops it first, dropping takes ownership, and the transform role only reads it. QA has the same pair, and QA's own 06:00 task, owned by `SHOP_QA_TRANSFORM_ROLE`, rebuilds QA's tables from the nightly copy, so a missing grant fails there first; in DEV one role does both jobs. Pin every dbt package to a version or a commit, because a package is other people's code running in PROD.

dbt rebuilds a table model with `CREATE OR REPLACE`, which makes a new object without the old one's grants, so a grant made once on `DAILY_SALES` is gone after the next 06:00 run. Let dbt own the grants on what it builds: its `grants` setting on a model, such as `SELECT` on `DAILY_SALES` for `SHOP_DASHBOARD_ROLE` and `SHOP_ANALYST_ROLE`, is applied again after every build. If dbt's output has a schema to itself, an inherited grant on that schema, defined in DCM, does the same job ([roles for people](rung-2-identities-and-gate.md#roles-for-people)); on a schema that also holds raw tables, it would open those too.

A deploy only replaces the project; the models next run at 06:00, so a smoke test straight after a dbt-only deploy tests nothing new. Two options:

- The prod job runs the project once after deploying, then the smoke test. Problems show up on deploy day. Recommended.
- Leave it to the 06:00 run, whose dbt tests become the first real test in PROD.

### Other options for transformations

| Option | How it works | When it fits |
|---|---|---|
| dbt Projects on Snowflake (the shop's choice) | dbt Core runs inside Snowflake as a `DBT PROJECT` object | You want no dbt server or licence to run |
| dbt Core on the runner | dbt runs on the GitHub runner and logs in as a client | Teams that already run dbt this way. It can log in with workload identity federation ([choosing a client](rung-2-deploying.md#choosing-a-client)) |
| dbt platform | dbt Labs' hosted service runs dbt on a schedule and checks pull requests | Teams that want dbt Labs' editor, scheduler and support. Paid per developer seat |
| Dynamic tables | A table defined by a query, kept up to date by Snowflake and declared in DCM | Simple transformations, with no dbt at all |
| SQLMesh | An open-source transformation tool that compares the project with an environment and plans the changes before applying them. Supports Snowflake | Teams that want a plan for transformations as well as for objects |

## Streamlit

Streamlit is a Python library for small web apps. Streamlit in Snowflake hosts the dashboard inside your account: viewers sign in with Snowflake, the app runs on a **compute pool** (machines Snowflake runs for apps and containers, billed per hour), and it queries `DAILY_SALES` with its owner's rights. Developers build it in Workspaces, and the pipeline deploys it:

- With the Snowflake CLI: `snow streamlit deploy`.
- With any other client: `CREATE STREAMLIT ... FROM` a path in the Git repository object, then `ALTER STREAMLIT ... ADD LIVE VERSION FROM LAST` so viewers get the new version.

Because the app runs with its owner's rights, an app owned by `SHOP_PROD_DEPLOYER_ROLE` could drop the tables that role owns. Create it as `SHOP_DASHBOARD_ROLE`, a role that can only read `DAILY_SALES`, and grant that role to `SHOP_PROD_DEPLOYER_ROLE` so the prod job can still update the app.

The other option is a BI tool such as Power BI or Tableau reading `DAILY_SALES` with a role of its own. The dashboard then lives in that tool rather than in Git, and the only part the pipeline plays is dbt's `grants` setting giving that role `SELECT`.
