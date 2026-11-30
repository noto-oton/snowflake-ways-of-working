[The ladder](../README.md) / Rung 2

# Rung 2: automated checks and deploys

Machines check every pull request and deploy every merge, through DEV and QA to PROD, and PROD waits until a reviewer approves. Nobody runs SQL by hand in QA or PROD, except in [variant C](rung-2-deploying.md#variant-c-a-person-deploys-by-hand), for companies where no runner may reach Snowflake. This is what people usually mean by **CI/CD** (continuous integration and continuous delivery), and it's where most teams running production work should aim.

Rung 2 adds a lot, so it has six pages, and you can reach it in [three stages](#three-stages):

| Page | What it covers |
|---|---|
| [Deploying](rung-2-deploying.md) | GitHub Actions, the client that talks to Snowflake, three designs for different security rules, and what to do when a deploy goes wrong |
| [Identities and the PROD gate](rung-2-identities-and-gate.md) | A login per environment with no stored secret, roles for people, and the approval before PROD |
| [Checks](rung-2-checks.md) | Which checks stop a change and which only report |
| [What deploys each object](rung-2-tools.md) | DCM Projects, dbt and Streamlit, changes that move data, and the other options for each |
| [Environments and data](rung-2-environments-and-data.md) | Several developers in one DEV, data in QA, one account or several |
| [Running it](rung-2-running-it.md) | Schedules, alerts on failure and cost limits |

## The shop at rung 2

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/rung-2-architecture-dark.svg">
  <img alt="The shop at rung 2: people, GitHub and the Snowflake account, with the deploy chain from pull request to PROD" src="images/rung-2-architecture.svg">
</picture>

The colours mark the same things on every rung 2 page: pine for DCM, orange for dbt, plum for Streamlit, purple for setup SQL and red for PROD and its gate. Green checks can stop a change; checks with a dashed outline only report.

A change now goes like this:

1. In a Git workspace, a developer, or the AI agent working for them ([working with AI agents](working-with-ai.md)), creates a branch, adds a discount column to `ORDERS_CLEAN` and builds it in the developer's own schema in `SHOP_DEV`.
2. They push and open a pull request. An automated check builds the change in a scratch database filled with a sample of QA's data and tests it, and a colleague reviews it.
3. Merge. GitHub Actions deploys `main` to `SHOP_DEV`, then to `SHOP_QA`, and runs the tests there.
4. A reviewer reads the plan the qa job published and approves the prod job, which plans PROD, stops if it would drop anything the pull request didn't list, and deploys the same commit to `SHOP_PROD`.
5. At 06:00 the next morning, the task rebuilds `DAILY_SALES` without GitHub.

## Three stages

Rung 1 to the picture above is too much for one move. As we say in Bogotá, *despacio que voy de afán*: go slowly, because you're in a hurry. Take it in stages, each when its trigger happens, and keep what the stage before gave you.

| Stage | Start it when | You put in place | Pages |
|---|---|---|---|
| 1. Deploys on merge, behind a gate | You need an approval before every PROD deploy, or a deploy by hand has gone wrong | A service user and a deployer role for DEV and for PROD, logging in with workload identity federation. The `dev` and `prod` GitHub environments, with `prod` restricted to `main` and gated by reviewers. A workflow that runs the scripts you wrote at rung 1. People lose the PROD role, and a break-glass role replaces it. Task failures reach a named person, and each warehouse has a resource monitor | [Deploying](rung-2-deploying.md), [identities and the PROD gate](rung-2-identities-and-gate.md), [running it](rung-2-running-it.md) |
| 2. QA and the pull request check | A reviewed change has broken PROD, or you need realistic data to test on | `SHOP_QA` with its own identity, filled each night with a masked copy of PROD's data. The pull request check, required by the ruleset on `main`. Tests after every QA deploy | [Environments and data](rung-2-environments-and-data.md), [checks](rung-2-checks.md) |
| 3. Declarative tools, and watching PROD | You want to see what a deploy will change before it runs, removed objects linger in PROD, or the transformations have outgrown scripts | DCM, one schema at a time. dbt, with a role of its own for the daily run. The QA plan read at the PROD gate, and the drop checks. The drift task, and the alert on changes made outside the pipeline | [What deploys each object](rung-2-tools.md), [checks](rung-2-checks.md) |

Stage 1 changes who deploys and leaves the code alone: the scripts stay `CREATE OR ALTER` files, and with no plan to read, the approver reads the merged pull request. Change the automation and the tool in the same move and every failure has two possible causes.

Before stage 1, pick the design your security rules allow ([picking a variant](rung-2-deploying.md#picking-a-variant)).

## Where to stop

Stage 1 is a complete design, and many teams never need more. Every PROD deploy is approved and runs from `main` as a service user that no person can log in as, and nobody holds a PROD role day to day. A team with no personal data, whose PROD can wait for a fix, can stay there. Each later stage adds parts that only its trigger justifies, so wait for the trigger.

The shop went further because its triggers happened:

- Stage 1: Dana ran a file from an old branch in PROD, and the dashboard showed wrong sales for a day.
- Stage 2: a reviewed change to `ORDERS_CLEAN` worked on DEV's handful of test orders and broke the dashboard on PROD's real ones. QA got a nightly copy of PROD's orders, masked, because orders from loyalty members carry their names and emails ([the shop](rung-0-snowsight-no-git.md#the-shop)).
- Stage 3: views whose scripts had been deleted lingered in PROD, and the daily transformation had outgrown one script.

The six pages describe the shop after stage 3. The first column of [who does what](#who-does-what) says which stage adds each identity.

## Who does what

Each row is one Snowflake user, or no user at all, with the role its statements run as and where those statements are sent from. Service users start with `SVC_`; roles end in `_ROLE` ([names](who-runs-what.md#names)). The first column says which of the [three stages](#three-stages) adds the row.

| Stage | User | Role | Can change | Statements sent from |
|---|---|---|---|---|
| 1 | Each developer's own, such as `SAM` | `SHOP_DEVELOPER_ROLE`, which includes `SHOP_DEV_DEPLOYER_ROLE` | `SHOP_DEV` | Workspaces in Snowsight, or VS Code on a laptop; typed by the developer or sent by their AI agent |
| 1 | `SVC_SHOP_DEV_DEPLOY` | `SHOP_DEV_DEPLOYER_ROLE` | `SHOP_DEV` | The dev job, on a GitHub runner |
| 1 | `SVC_SHOP_PROD_DEPLOY` | `SHOP_PROD_DEPLOYER_ROLE` | `SHOP_PROD` | The prod job, on a GitHub runner, after the gate |
| 1 | A named person's own, only in an incident | `SHOP_BREAK_GLASS_ROLE` | `SHOP_PROD` | Snowsight; fixes that can't wait, reviewed afterwards |
| 1 | Each business user's own | `SHOP_ANALYST_ROLE` | Nothing | Snowsight, to open the dashboard and read `DAILY_SALES` |
| 2 | `SVC_SHOP_PR_CHECK` | `SHOP_PR_CHECKER_ROLE` | Its scratch databases; reads `SHOP_QA` | The pull request check, on a GitHub runner |
| 2 | `SVC_SHOP_QA_DEPLOY` | `SHOP_QA_DEPLOYER_ROLE` | `SHOP_QA` | The qa job, on a GitHub runner |
| 2 | None: a task runs as its owner role | `SHOP_QA_REFRESH_ROLE` | QA's and DEV's raw tables; reads PROD's raw tables, masked | The nightly refresh task, inside Snowflake |
| 3 | None: a task | `SHOP_PROD_TRANSFORM_ROLE` | What dbt builds in `SHOP_PROD`; reads `RAW_ORDERS` | The 06:00 task, inside Snowflake |
| 3 | None: a task | `SHOP_PROD_DEPLOYER_ROLE` | `SHOP_PROD` | The drift task, inside Snowflake, which only plans ([drift](rung-2-checks.md#drift)) |
| 3 | None: the app runs as its owner role | `SHOP_DASHBOARD_ROLE` | Nothing; reads `DAILY_SALES` | The dashboard, inside Snowflake |

Until stage 3, the 06:00 task and the dashboard belong to `SHOP_PROD_DEPLOYER_ROLE`, as everything in `SHOP_PROD` did at rung 1. Dana, who deployed by hand at rung 1, no longer holds `SHOP_PROD_DEPLOYER_ROLE`. [Identities and the PROD gate](rung-2-identities-and-gate.md) explains each identity and who can still reach PROD, and [who runs what](who-runs-what.md) puts every way of deploying side by side.

## Who manages what

Each object belongs to exactly one tool, because two tools managing the same table undo each other's changes. What the pipeline itself needs comes from **setup SQL**: kept in the repository, changed by reviewed pull request like everything else, and run by an admin, because no pipeline can create the identity it logs in with.

| Objects | Managed by |
|---|---|
| People's users, and which functional roles each person holds | The company's identity provider, through SCIM ([where people's users come from](rung-2-identities-and-gate.md#where-peoples-users-come-from)) |
| Databases; service users and their login settings; deployer, transform and access roles; warehouses; network, authentication, session and masking policies; integrations; `SHOP_ADMIN`, with Snowflake's Git copy and its secret; account grants such as `EXECUTE TASK`; the refresh task and its column lists; the PROD alerts | Setup SQL, run by an admin |
| Schemas, raw tables and the grants on them, and the 06:00 task, in `SHOP_DEV`, `SHOP_QA` and `SHOP_PROD`; the drift task in `SHOP_PROD` | DCM, through the pipeline |
| `ORDERS_CLEAN` and `DAILY_SALES`, and the grants on them | dbt, through the pipeline |
| The dashboard | Streamlit, through the pipeline |

Setup SQL is enough for one team on one account. When several teams share the account, it moves to Terraform ([rung 3](rung-3-platform.md)).

## What's in the repository

The shop keeps all of it in one private repository, `shop-snowflake`, with a folder per tool, so each tool reads one folder and code owners can be set per folder.

| Path | What's in it | Used by |
|---|---|---|
| `.github/workflows/` | The deploy workflow, with the dev, qa and prod jobs, and the pull request check | GitHub Actions |
| `.github/CODEOWNERS` | Who must review changes to which paths, starting with the workflows and `AGENTS.md` | GitHub, on every pull request |
| `setup/` | Setup SQL: service users, roles, warehouses, policies, integrations, the refresh task and its column lists, the PROD alerts | An admin, by hand, once the pull request merges |
| `dcm/` | The DCM project: `manifest.yml` at its root and the `DEFINE` files under `sources/definitions/` | The pull request check and the deploy jobs; the drift task plans it each night |
| `scripts/` | One-off scripts that move data, each safe to rerun ([changes that move data](rung-2-tools.md#changes-that-move-data)) | The deploy jobs, after the DCM deploy |
| `dbt/` | The dbt project: `dbt_project.yml` at its root, the models and tests, and the profile with a target per environment | The deploy jobs deploy it; the 06:00 task runs it |
| `dashboard/` | The Streamlit app | The deploy jobs |
| `AGENTS.md` | The team's rules for AI agents ([telling the agent how the team works](working-with-ai.md#telling-the-agent-how-the-team-works)) | Every agent, at the start of each task |

Besides GitHub's `.github/`, only DCM and dbt fix any names: DCM wants `manifest.yml` and `sources/definitions/` inside the project's folder, and dbt wants `dbt_project.yml` at the root of the folder it deploys from. Both accept a folder inside a larger repository, so each job points its tool at its own folder. At stage 1 the rung 1 scripts stay where they were, next to `.github/` and `setup/`.

## What it costs

| Item | What you pay for |
|---|---|
| GitHub Enterprise Cloud | A seat per user. The only plan with required reviewers on environments in a private repository, which is how the PROD gate works. [Team has another gate](rung-2-identities-and-gate.md#other-options-the-gate-on-each-github-plan) |
| GitHub Actions | Minutes on GitHub's runners beyond the plan's monthly allowance |
| DCM Projects | No extra licence; cloud services compute for plan and deploy |
| dbt Projects on Snowflake | No extra licence; the warehouse that runs dbt. dbt Core inside it is Apache 2.0, and the dbt platform isn't needed |
| Tasks | Warehouse time, or for serverless tasks the compute used times a multiplier |
| Streamlit, Snowpark Container Services, notebooks | Compute pool credits, per hour while the pool runs |
| AI agents | CoCo bills the tokens it uses; other agents bill through their own vendors ([working with AI agents](working-with-ai.md#what-it-costs)) |
| Docker Desktop | Not needed on GitHub's Linux runners. Larger companies need a paid subscription to use it on laptops |

For the shop's three developers, Sam, Alex and Dana, that's three GitHub seats, plus a seat for any PROD approver who isn't one of them, and Snowflake compute you'd spend anyway. Prices, and the date they were checked, are in the [fact sheet](research-fact-sheet.md#9-licences-and-prices).

## When to move up

When several teams share the account.

Next: [rung 3, platform](rung-3-platform.md).
