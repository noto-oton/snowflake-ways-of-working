[The ladder](../README.md) / Rung 1

# Rung 1: Git and review

The team's code lives in a GitHub repository, and every change arrives through a pull request that a colleague approves. After the merge, a named person runs the merged files in PROD. Nothing is automated yet. That suits one team making occasional changes, with a PROD that can wait a day for a fix.

## How a change works

A **repository** holds the team's files and their whole history. Each saved change is a **commit**. `main` is the version everyone agrees on: to change it, you create a **branch**, a separate line of work, commit to it, and open a **pull request**, GitHub's page for proposing a change. A colleague reads the difference, comments and approves, and the branch is merged into `main`.

Each person works on their own copy of the repository and shares changes only through GitHub. That copy can live in Snowflake or on a laptop:

```mermaid
flowchart TB
    sam([Sam, in a browser]):::cPerson
    alex([Alex, on a laptop]):::cPerson
    subgraph gh [GitHub: runs no SQL]
        repo[(shop-snowflake: main and<br/>every branch. Pull requests<br/>are reviewed and merged<br/>on github.com)]:::cGit
    end
    subgraph laptop [Alex's laptop]
        lf[Local folder<br/>in VS Code]:::cPerson
    end
    subgraph sf [Snowflake: SQL runs here]
        ws[Sam's Git workspace<br/>in Snowsight]:::cSf
        dev[(SHOP_DEV)]:::cSf
    end
    sam -->|opens| ws
    alex -->|opens| lf
    repo <-->|push a branch,<br/>pull main| ws
    repo <-->|push a branch,<br/>pull main| lf
    ws -->|runs as user SAM, role<br/>SHOP_DEVELOPER_ROLE| dev
    lf -->|VS Code extension logs<br/>in as user ALEX, role<br/>SHOP_DEVELOPER_ROLE| dev
    classDef cPerson fill:#946a104d,stroke:#946a10
    classDef cGit fill:#8c959f33,stroke:#8c959f
    classDef cSf fill:#29b5e84d,stroke:#29b5e8
    style gh fill:#8c959f0d,stroke:#8c959f
    style laptop fill:#946a100d,stroke:#946a10
    style sf fill:#29b5e80d,stroke:#29b5e8
```

- In Snowflake: a Git workspace in Snowsight, linked to the repository. Nothing to install: Sam logs in to Snowsight as their own user, `SAM`, and whatever Sam runs from the workspace runs in the account with the role Sam picked. Workspaces can create and switch branches, commit, push, pull and resolve conflicts.
- On a laptop: a local copy of the repository, opened in VS Code. Git on the laptop pushes and pulls. Snowflake's VS Code extension logs in to Snowflake as Alex's own user, `ALEX`, and sends the SQL there; nothing runs on the laptop but the editor.

Either way the SQL runs inside Snowflake, never in GitHub.

Neither copy sees the other's work until it's pushed and pulled: Sam's workspace shows Alex's change only after Alex pushes it and Sam pulls. Whichever copy you use, pull requests are opened, reviewed and merged on github.com, because Workspaces can't do that. An AI coding agent can do the writing in either place, and draft the pull request's description too: CoCo, Snowflake's own, in the workspace or on the laptop, or any other agent on the laptop. It runs as the person who started it, and what it writes goes through the same pull request as everyone else's ([working with AI agents](working-with-ai.md)). Notebooks commit to Git like any other file.

A change made in a workspace:

1. In a Git workspace, create a branch and add a discount column to `ORDERS_CLEAN`.
2. Run it in `SHOP_DEV` to check the result.
3. Commit and push from Workspaces.
4. Open a pull request on github.com. A colleague reviews it.
5. Merge. Dana, who deploys, runs the merged file in `SHOP_PROD` ([running the merged code](#running-the-merged-code-in-prod)).

## Setting it up

1. Create one private repository for the team, and agree a folder layout before anyone commits, for example `sales/orders_clean.sql`.
2. Connect Workspaces to it ([how Snowflake connects to GitHub](#how-snowflake-connects-to-github)). Anyone on a laptop copies it to a local folder instead.
3. Protect `main` ([below](#protecting-main)).
4. Rewrite each script so it can run twice safely ([below](#scripts-safe-to-rerun)).
5. Name who deploys to PROD, and give the PROD objects to a role rather than a person ([below](#who-changes-prod)).
6. To deploy from Snowflake's Git copy, have an admin create it ([how Snowflake connects to GitHub](#how-snowflake-connects-to-github)).

## Protecting main

A **ruleset** on `main` that requires a pull request with one approval makes review the only way in. Rulesets on a private repository need a paid GitHub plan. On GitHub Free the rule is a team agreement that GitHub doesn't enforce.

The approval comes from a person other than whoever asked for the change, whether they typed it or an agent wrote it. An AI review is a useful first read and never counts as the approval, so leave GitHub's setting that lets Copilot's approvals count switched off ([how GitHub counts AI reviews](research-fact-sheet.md#10-ai-coding-agents)).

## Scripts safe to rerun

A person runs the files by hand, sometimes twice, so each one must give the same result however often it runs. Write them with `CREATE OR ALTER`, which creates the object or changes it to match the file. The rewrite is a good job for an agent: hand it the old scripts and review what comes back.

`CREATE OR ALTER TABLE` has a trap. It compares the new definition with the table and drops every column missing from it, with its data; a renamed column counts as one dropped and one added. Reverting a commit that added a column to `RAW_ORDERS` therefore drops that column and everything loaded into it. In review, read every table change for the columns it drops.

Reverting code brings back no data. Time Travel does that within its retention period, one day unless you raise it: `UNDROP`, or a clone `AT` an earlier time.

## Who changes PROD

The shop now has two databases: `SHOP_DEV`, where people try changes, and `SHOP_PROD`, which the dashboard reads. Each copy of the objects is an **environment**.

Every statement in Snowflake runs in a session that belongs to one **user**, the login, and uses one **role**, the set of privileges the user switched to. People log in as themselves; roles decide what they can touch. The guide names them so they can't be confused: a person's user is their name, such as `SAM`, and a role always ends in `_ROLE` ([names](who-runs-what.md#names)).

| Who | Snowflake user | Role | Works in | Can change |
|---|---|---|---|---|
| Developers | Their own, such as `SAM` and `ALEX` | `SHOP_DEVELOPER_ROLE` | Workspaces, or VS Code on a laptop | `SHOP_DEV` |
| One or two named people who deploy | Their own, such as `DANA` | `SHOP_PROD_DEPLOYER_ROLE`, switched to only to deploy | Workspaces | `SHOP_PROD` |
| Business users | Their own | `SHOP_ANALYST_ROLE` | The dashboard | Nothing; they read it |

`SHOP_PROD_DEPLOYER_ROLE` owns every object in `SHOP_PROD`. Ownership sits with a role, never with a person, so nothing breaks when someone leaves; for the same reason developers create DEV objects with `SHOP_DEVELOPER_ROLE`, not a personal role. The role is granted to Dana's user and to one other named person, and nobody has it as their default role.

Switching roles is a weaker boundary than it looks. A new object belongs to the session's primary role, the one Dana switched to, so Dana must switch to `SHOP_PROD_DEPLOYER_ROLE` before deploying or the PROD objects end up owned by the wrong role. But every other statement can use any of the user's **secondary roles**, and new users get all their roles as secondary roles by default (`DEFAULT_SECONDARY_ROLES` is `ALL`). Because a secondary role that owns an object can run any DDL on it, Dana could drop a PROD table from a session where the primary role is `SHOP_DEVELOPER_ROLE`. A **session policy** on Dana's user with `ALLOWED_SECONDARY_ROLES` empty turns secondary roles off, so Dana's sessions can change only what the chosen role allows.

An AI agent runs in its person's session and can switch roles like any client. So Dana deploys by hand, in a session with no agent in it, and the session policy keeps an agent Dana started as `SHOP_DEVELOPER_ROLE` away from what the PROD role owns.

## Running the merged code in PROD

Connecting Snowflake to GitHub runs nothing; it only moves files. At rung 1 Dana runs the merged code by hand, from a workspace in Snowsight, in one of two ways:

| Way | What Dana does | What to know |
|---|---|---|
| From Dana's workspace | Pulls `main` into the workspace, opens each changed file and runs it | Nothing else to set up. Dana picks the files, so one can be missed or run from the wrong branch |
| From Snowflake's Git copy | Refreshes the Git repository object with `FETCH`, then runs each changed file from the merged commit with `EXECUTE IMMEDIATE FROM` | Runs exactly what was merged. Needs the Git repository object and a credential that outlives any one person ([below](#how-snowflake-connects-to-github)) |

Both ways run as the same user and role, and both run inside Snowflake. GitHub only answers when Snowflake asks for the files.

```mermaid
flowchart TD
    dana([Dana, who deploys,<br/>in a browser]):::cPerson
    subgraph gh [GitHub: runs no SQL]
        main[(main in<br/>shop-snowflake)]:::cGit
    end
    subgraph sf [Snowflake: SQL runs here]
        ws[Dana's workspace<br/>in Snowsight]:::cSf
        obj[(Git repository object<br/>SHOP_ADMIN.GIT.<br/>SHOP_SNOWFLAKE_REPO)]:::cSf
        prod[(SHOP_PROD)]:::cProd
    end
    dana -->|logs in as user DANA,<br/>switches to role<br/>SHOP_PROD_DEPLOYER_ROLE| ws
    main -->|way 1: Dana<br/>pulls main| ws
    ws -->|way 1: Dana runs<br/>each changed file| prod
    main -->|way 2: FETCH copies main,<br/>with the GitHub bot's<br/>read-only token| obj
    ws -->|way 2: Dana runs FETCH,<br/>then EXECUTE IMMEDIATE<br/>FROM per changed file| obj
    obj -->|Snowflake runs the<br/>file's statements| prod
    classDef cPerson fill:#946a104d,stroke:#946a10
    classDef cGit fill:#8c959f33,stroke:#8c959f
    classDef cSf fill:#29b5e84d,stroke:#29b5e8
    classDef cProd fill:#bf2d4e4d,stroke:#bf2d4e,stroke-width:2px
    style gh fill:#8c959f0d,stroke:#8c959f
    style sf fill:#29b5e80d,stroke:#29b5e8
```

Step by step, the second way:

1. Dana logs in to Snowsight as `DANA`, opens a workspace and switches to the role `SHOP_PROD_DEPLOYER_ROLE`.
2. Dana runs `ALTER GIT REPOSITORY SHOP_ADMIN.GIT.SHOP_SNOWFLAKE_REPO FETCH`. Snowflake asks GitHub for the latest commits, using the GitHub bot account's read-only token, and updates its copy.
3. For each changed file, Dana runs `EXECUTE IMMEDIATE FROM` with the file's path in the copy: `commits/`, the merge commit's hash, then the file, such as `sales/orders_clean.sql`.
4. Snowflake reads the file from its copy and runs each statement in Dana's session: user `DANA`, role `SHOP_PROD_DEPLOYER_ROLE`, on Dana's current warehouse. What it creates belongs to `SHOP_PROD_DEPLOYER_ROLE`, and query history shows both names against every statement.

Nothing runs on its own. Deploying automatically after each merge, from GitHub Actions, is [rung 2](rung-2-deploying.md). A Snowflake task that fetched and ran the files on a schedule would deploy with nobody watching, so this guide leaves it out.

## How Snowflake connects to GitHub

Snowflake reaches GitHub in two ways: a Git workspace, where a person writes code, and a Git repository object, a copy Snowflake runs code from. Each has its own credential and its own owner.

A **Git workspace** belongs to the Snowflake user who created it, not to a role, and reaches GitHub with that person's credentials: OAuth through the Snowflake GitHub App, or a personal access token stored as a Snowflake secret. The GitHub App covers github.com only; GitHub Enterprise Server and GitHub with data residency need your own OAuth app. A Git server on a private network needs outbound private connectivity (Business Critical edition) and a token, not OAuth. Repositories over 2 GB and submodules aren't supported.

A **Git repository object** is Snowflake's own read-only copy of the repository. `ALTER GIT REPOSITORY ... FETCH` refreshes it, and Snowflake can read files from any branch, tag or commit in it. `EXECUTE IMMEDIATE FROM` runs a file from it ([above](#running-the-merged-code-in-prod)). At rung 2 the same copy can carry whole deploys.

It's a schema object, so it needs a home. The shop keeps it in a small database of its own, `SHOP_ADMIN`, as `SHOP_ADMIN.GIT.SHOP_SNOWFLAKE_REPO`, because it serves every environment and belongs to none of them. Next to it sits a secret holding the GitHub token, and an account-level API integration allows Snowflake to call github.com. An admin creates all three once. Creating the copy needs `CREATE GIT REPOSITORY` on the schema and `USAGE` on the integration and the secret. `FETCH` needs `WRITE` on the copy (or ownership) and reading its files needs `READ`, so the admin grants both to `SHOP_PROD_DEPLOYER_ROLE`.

That copy needs a credential that outlives any one person. A personal access token belongs to the user who created it and stops working when they lose access, and organisations can cap token lifetimes (366 days by default for fine-grained tokens). Use a token from a dedicated GitHub machine account (a bot user on GitHub, not a Snowflake user), with read-only access to this one repository, and give its expiry date to someone whose job is to renew it. If `FETCH` fails, the deploy must fail too, or it will quietly run yesterday's files.

## Schedules stay in Snowflake

The file that defines the 06:00 task goes through the same pull request as everything else and reaches PROD the same way. Snowflake then runs the task on its own. Git changes how the task's definition gets to PROD, not how it runs: if GitHub is down at 06:00, the dashboard still updates.

A task has no user of its own. It runs with the privileges of the role that owns it, here `SHOP_PROD_DEPLOYER_ROLE` because Dana created it with that role, and query history shows its runs under the user `SYSTEM`.

## What it costs

| Item | What you pay for |
|---|---|
| GitHub Free | Nothing. A private repository works, but GitHub can't enforce review |
| GitHub Team or Enterprise | A seat per user. Enforces the ruleset on `main` |
| Workspaces and Git integration | No extra Snowflake licence; you pay for the warehouse that runs the code |

Prices, and the date they were checked, are in the [fact sheet](research-fact-sheet.md#9-licences-and-prices).

## When to move up

When you need any of these: a QA environment to check changes on realistic data, a check that runs on every pull request, or an approval before every PROD deploy.

Next: [rung 2, automated checks and deploys](rung-2-overview.md).
