[The ladder](../README.md) / Who runs what

# Who runs what, and where

Every change to Snowflake is SQL, and all of it runs inside Snowflake. GitHub never runs it: GitHub holds the files, and from rung 2 its runners send the statements. Three questions settle who changed something: where the statements were sent from, which Snowflake user's session they ran in, and which role that session used. This page answers them for every way the guide deploys, AI agents included, and lists every role with who gets it. Each rung's page explains the details; this page collects them in one place.

## Names

The guide names things so that a user, a role and a database never look alike.

| Kind | Rule | In the shop |
|---|---|---|
| A person's user | Their name | `SAM`, `ALEX`, `DANA` |
| A service user, for a program | Starts with `SVC_` | `SVC_SHOP_PROD_DEPLOY`, `SVC_SHOP_PR_CHECK` |
| A role | Ends with `_ROLE` | `SHOP_DEVELOPER_ROLE`, `SHOP_PROD_DEPLOYER_ROLE` |
| A database, one per environment | The team, then the environment | `SHOP_DEV`, `SHOP_QA`, `SHOP_PROD` |
| A warehouse | Ends with `_WH` | `SHOP_PROD_WH` |
| Objects that serve every environment | Live in `SHOP_ADMIN` | `SHOP_ADMIN.GIT.SHOP_SNOWFLAKE_REPO`, Snowflake's copy of the repository |

Snowflake's own roles, such as `SYSADMIN` and `ACCOUNTADMIN`, keep their names. If your company already has a convention, keep it, as long as nobody can mistake a user for a role.

## Reading the diagrams

- Boxes sit inside the place they belong to: GitHub, a GitHub runner, the Snowflake account, or someone's laptop.
- People are rounded boxes outside those places.
- An arrow that sends SQL into Snowflake names the user and the role it runs as.
- A solid arrow is an action, such as a deploy, a login or a run; a dashed arrow is data being copied or read.

## Every way a change reaches Snowflake

| Way | Who starts it | Statements sent from | User | Role | Files come from |
|---|---|---|---|---|---|
| [Rung 1, from a workspace](rung-1-git-and-review.md#running-the-merged-code-in-prod) | Dana, after a merge | Dana's workspace in Snowsight | `DANA` | `SHOP_PROD_DEPLOYER_ROLE` | `main`, pulled into the workspace |
| [Rung 1, from Snowflake's Git copy](rung-1-git-and-review.md#running-the-merged-code-in-prod) | Dana, after a merge | Dana's workspace in Snowsight: `FETCH`, then `EXECUTE IMMEDIATE FROM` | `DANA` | `SHOP_PROD_DEPLOYER_ROLE` | The Git repository object, at the merge commit |
| [A developer's AI agent](working-with-ai.md#whose-user-and-role), in DEV | The developer | The agent: CoCo in Snowsight, or another agent on the developer's laptop | The developer's own, such as `SAM` | `SHOP_DEVELOPER_ROLE` | The developer's branch |
| [Rung 2, variant A](rung-2-deploying.md#variant-a-github-actions-with-any-client) | A merge to `main`; the prod job waits for a reviewer | The job's client, on a GitHub runner | `SVC_SHOP_DEV_DEPLOY`, `SVC_SHOP_QA_DEPLOY` or `SVC_SHOP_PROD_DEPLOY` | The matching `SHOP_DEV_DEPLOYER_ROLE`, `SHOP_QA_DEPLOYER_ROLE` or `SHOP_PROD_DEPLOYER_ROLE` | The repository, checked out on the runner |
| [Rung 2, variant B](rung-2-deploying.md#variant-b-snowflake-deploys-from-its-git-copy) | A merge to `main`; PROD waits for a reviewer | The job, on a GitHub runner: `FETCH`, then a statement per tool that runs its files from the copy | As variant A | As variant A | The Git repository object, at the commit being promoted |
| [Rung 2, variant C](rung-2-deploying.md#variant-c-a-person-deploys-by-hand) | A named person for QA, then Dana for PROD | Their workspace in Snowsight: `FETCH`, then the variant B statements | Their own, such as `DANA` | `SHOP_QA_DEPLOYER_ROLE`, then `SHOP_PROD_DEPLOYER_ROLE` | The Git repository object |
| [The pull request check](rung-2-checks.md#the-pull-request-check) | Every pull request | The check job, on a GitHub runner | `SVC_SHOP_PR_CHECK` | `SHOP_PR_CHECKER_ROLE` | The repository, checked out on the runner |
| [Break glass](rung-2-identities-and-gate.md#who-can-still-change-prod-by-hand) | A named person, in an incident | Snowsight | Their own | `SHOP_BREAK_GLASS_ROLE` | Typed by hand, reviewed afterwards |
| [Tasks](rung-2-running-it.md#schedules) | Snowflake's schedule | Inside Snowflake | None; query history shows `SYSTEM` | The task's owner: `SHOP_PROD_TRANSFORM_ROLE` for the 06:00 task (`SHOP_QA_TRANSFORM_ROLE` for QA's), `SHOP_PROD_DEPLOYER_ROLE` for the drift task, `SHOP_QA_REFRESH_ROLE` for the refresh | The task's definition, deployed earlier |
| [Rung 3, Terraform](rung-3-platform.md#terraform) | A merge to the platform repository; each job waits for a reviewer | The plan job, then the apply job, on GitHub runners | `SVC_PLATFORM_TERRAFORM` | `PLATFORM_TERRAFORM_ROLE` | The platform repository, then the saved plan |

## Every role

"Granted to" lists the users and roles that hold each role. A role granted to another role is inherited by it.

| Role | Granted to | Used from | Can change |
|---|---|---|---|
| `SHOP_DEVELOPER_ROLE` | Each developer's user, and `SYSADMIN`. From rung 2 it includes `SHOP_DEV_DEPLOYER_ROLE` | Workspaces, or VS Code on a laptop | `SHOP_DEV` |
| `SHOP_PROD_DEPLOYER_ROLE` | At rung 1 and in variant C: one or two named people, such as `DANA`. Otherwise from rung 2: only `SVC_SHOP_PROD_DEPLOY` and `SHOP_BREAK_GLASS_ROLE`. Never `SYSADMIN` | Rung 1: Snowsight. From rung 2: the prod job and the drift task | `SHOP_PROD`. It owns every object there until stage 3; from then on, what dbt builds and the 06:00 task belong to `SHOP_PROD_TRANSFORM_ROLE`, and the dashboard to `SHOP_DASHBOARD_ROLE` |
| `SHOP_PROD_TRANSFORM_ROLE` | `SHOP_PROD_DEPLOYER_ROLE`, so DCM can pass it the 06:00 task. No user | The 06:00 task; dbt's production target | What dbt builds in `SHOP_PROD`; reads `RAW_ORDERS` |
| `SHOP_DEV_DEPLOYER_ROLE` | `SVC_SHOP_DEV_DEPLOY` and `SHOP_DEVELOPER_ROLE` | The dev job; developers in Workspaces | `SHOP_DEV` |
| `SHOP_QA_DEPLOYER_ROLE` | `SVC_SHOP_QA_DEPLOY` and `SYSADMIN`; in variant C, a named person | The qa job | `SHOP_QA` |
| `SHOP_QA_TRANSFORM_ROLE` | `SHOP_QA_DEPLOYER_ROLE`. No user | QA's 06:00 task, and dbt's QA target when the qa job runs the project | What dbt builds in `SHOP_QA` |
| `SHOP_PR_CHECKER_ROLE` | `SVC_SHOP_PR_CHECK`, and `SYSADMIN` so an admin can remove a scratch database a failed run left behind | The pull request check | Its scratch databases; reads `SHOP_QA` |
| `SHOP_BREAK_GLASS_ROLE` | Named people, only during an incident. It includes `SHOP_PROD_DEPLOYER_ROLE` | Snowsight | `SHOP_PROD` |
| `SHOP_QA_REFRESH_ROLE` | `SYSADMIN`, so the admin who runs the setup SQL can create the refresh task with it. No user | The nightly refresh task | QA's and DEV's raw tables; reads PROD's raw tables, masked |
| `SHOP_DASHBOARD_ROLE` | `SHOP_PROD_DEPLOYER_ROLE`, so the prod job can update the app. No user | The dashboard, which runs as its owner | Nothing; reads `DAILY_SALES` |
| `SHOP_ANALYST_ROLE` | Business users, and `SYSADMIN` | Snowsight, to open the dashboard and read `DAILY_SALES` | Nothing |
| `SHOP_PROD_READER_ROLE`, and `SHOP_QA_READER_ROLE` for QA | From rung 3: another team's functional role, by a pull request the shop approves | That team's queries | Nothing; reads `DAILY_SALES` |
| `PLATFORM_TERRAFORM_ROLE` | `SVC_PLATFORM_TERRAFORM`, from rung 3 | The Terraform plan and apply jobs, each after an approval | Account-level objects |

In a company, people get their users and functional roles from the identity provider ([where people's users come from](rung-2-identities-and-gate.md#where-peoples-users-come-from)). An AI agent gets neither: it runs in the session of the person who started it ([working with AI agents](working-with-ai.md#whose-user-and-role)).

A person who holds several roles can use all of them in one session unless secondary roles are turned off, which is why the people who hold `SHOP_PROD_DEPLOYER_ROLE` or `SHOP_BREAK_GLASS_ROLE` get a session policy that turns them off ([who changes PROD](rung-1-git-and-review.md#who-changes-prod)). The role hierarchy, and the admin roles that can still reach PROD, are drawn on [identities and the PROD gate](rung-2-identities-and-gate.md#who-can-still-change-prod-by-hand).
