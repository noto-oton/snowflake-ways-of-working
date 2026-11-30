[The ladder](../README.md) / Rung 3

# Rung 3: platform

Several product teams now share one Snowflake account. Each team still works at rung 2, with its own repository and pipeline. A platform team looks after what they share: the account-level objects, one deploy workflow for everyone, and the rules on every repository. What moves you here is the number of teams, not what they ship.

```mermaid
flowchart TB
    subgraph gh [GitHub organisation]
        prepo[(Platform repository:<br/>Terraform, and the deploy<br/>workflow every team calls)]:::cSetup
        rules[Organisation rulesets:<br/>review and the required check<br/>on every team's main]:::cGit
        ta[(shop-snowflake)]:::cGit
        tb[(stock-snowflake)]:::cGit
    end
    subgraph sf [One Snowflake account]
        acct[Account level: service users, roles,<br/>warehouses, integrations, policies]:::cSetup
        da[(SHOP_DEV, SHOP_QA,<br/>SHOP_PROD)]:::cSf
        db[(STOCK_DEV, STOCK_QA,<br/>STOCK_PROD)]:::cSf
    end
    prepo -.->|workflow called at<br/>a protected tag| ta
    prepo -.-> tb
    rules -.-> ta
    rules -.-> tb
    prepo -->|plan, then apply, each after<br/>an approval, as user<br/>SVC_PLATFORM_TERRAFORM, role<br/>PLATFORM_TERRAFORM_ROLE| acct
    ta -->|rung 2 pipeline, as the<br/>shop's service users| da
    tb -->|rung 2 pipeline, as the<br/>stock team's service users| db
    db -.->|reads DAILY_SALES through<br/>the shop's read role| da
    classDef cGit fill:#8c959f33,stroke:#8c959f
    classDef cSf fill:#29b5e84d,stroke:#29b5e8
    classDef cSetup fill:#7d5cb84d,stroke:#7d5cb8
    style gh fill:#8c959f0d,stroke:#8c959f
    style sf fill:#29b5e80d,stroke:#29b5e8
```

In the examples the shop is joined by the stock team, which plans what to order and wants to read the shop's `DAILY_SALES`.

## What changes from rung 2

| | Rung 2, one team | Rung 3, several teams |
|---|---|---|
| Account-level objects | Setup SQL in the team's repository | Terraform in the platform team's repository |
| The deploy workflow and PROD gate | The team's own copy | One workflow, kept by the platform team ([the same gate for every team](#the-same-gate-for-every-team)) |
| Which tool owns each object | Decided by the team | Written down for every team ([Terraform or DCM](#terraform-or-dcm)) |
| Cost | One account bill | Counted and capped per team ([separating teams](#separating-teams-in-one-account)) |
| Another team's data | Doesn't come up | Read through a role the owning team controls ([reading another team's data](#one-team-reading-anothers-data)) |
| AI agents | The team's choice | Approved once for every team, with one shared `AGENTS.md` ([working with AI agents](working-with-ai.md#telling-the-agent-how-the-team-works)) |

## Who owns what

| Who | Owns | Changes it through |
|---|---|---|
| Platform team | Service users, each team's databases and roles, warehouses, integrations, policies and budgets. The shared workflow and the organisation's rulesets | A pull request to the platform repository |
| Each product team | Everything inside its databases, and its repository. It also decides who holds its read roles | Its rung 2 pipeline. Who holds a read role: a file in the platform repository the team is code owner of ([reading another team's data](#one-team-reading-anothers-data)) |
| The identity provider's admins | People's users and which roles they hold ([where people's users come from](rung-2-identities-and-gate.md#where-peoples-users-come-from)) | Group membership, synced to Snowflake |

## Separating teams in one account

Inside one account, names and roles are the only walls between teams.

- Names: everything a team owns starts with its name, such as `SHOP_PROD`, `SVC_SHOP_PROD_DEPLOY` and `SHOP_PROD_WH`. The stock team's start with `STOCK` ([names](who-runs-what.md#names)).
- Roles: each team keeps its rung 2 roles, and no team's role is granted to another team, except the read roles below. A team's deployer roles can't create databases, warehouses or roles; Terraform does that.
- Warehouses and cost: give each team its own warehouses and tag them with the team's name. Snowflake then reports credits per team, and a budget that follows the tag gives each team a monthly limit. If teams share a warehouse, agree who pays for its idle time.

## One team reading another's data

The team that owns the data decides who reads it. The shop offers `DAILY_SALES` through a read role of its own, `SHOP_PROD_READER_ROLE`, which its dbt project grants `SELECT` ([dbt Projects on Snowflake](rung-2-tools.md#dbt-projects-on-snowflake)). Terraform grants that role to the stock team in a file the shop is code owner of, so every new reader is a pull request the shop approves.

Readers read like for like: the stock team's QA reads the shop's QA through `SHOP_QA_READER_ROLE`, never PROD. A reader never gets a deployer role.

Between accounts in the same organisation, the same offer is an **organisational listing** on the organisation's Internal Marketplace.

## The same gate for every team

If every team copies the rung 2 workflow and rules, every team can edit its own gate and the copies drift apart. A template repository doesn't help, because GitHub copies the files once and keeps no link. Move the gate to the platform team instead:

- One **reusable workflow** in the platform repository. Each team's repository calls it in a few lines, pinned to a commit or a protected tag.
- **Organisation rulesets** set the rules on every team's `main` in one place: a pull request, an approval, code owners and the required check. Only organisation owners can change them.
- You might also have the PROD service user trust only the platform's workflow. GitHub can add the workflow's path to the login token ([logging in without a stored secret](rung-2-identities-and-gate.md#logging-in-without-a-stored-secret)), so a workflow a team wrote itself can't log in to PROD. Call the workflow at a protected tag, because the tag is part of what the user trusts.

GitHub environments stay per repository, and only repository admins can change them. Keep admin with the platform team and give the teams write access.

## Terraform

**Terraform** builds infrastructure from text files: you describe the end state, it shows a plan of the differences and applies it. It keeps a **state file**, its record of what it manages. The state holds secret values in plain text, so it needs a permanent, encrypted home with few readers, such as HCP Terraform, and never Git.

Snowflake's provider is supported for its stable resources and logs in with workload identity federation ([versions](research-fact-sheet.md#3-deploy-clients-and-workload-identity-federation)).

### Terraform or DCM

Both can create databases, warehouses and roles, so set one rule: what a team changes every day stays with the team, and anything that crosses a team's boundary, or that DCM can't manage, goes through Terraform.

| Objects | Managed by |
|---|---|
| Inside a team's databases: schemas, tables, views, tasks and their grants | The team's DCM project and dbt |
| Shared or account-level: databases, warehouses, roles and the grants between them, policies, budgets, service users, integrations | Terraform |
| People's users | The identity provider, through SCIM |

### Other options for account-level objects

| Option | When it fits | What to know |
|---|---|---|
| Terraform (this guide's choice) | Several teams, or a company that already uses Terraform | A state file to protect, and a second tool next to DCM |
| A platform DCM project | You'd rather stay inside Snowflake | No state file, but users, integrations and policy assignments stay in setup SQL |
| OpenTofu, an open-source fork of Terraform | Your company standardised on it | Snowflake's provider supports Terraform only |
| Setup SQL, as at rung 2 | Two or three teams, few changes | An admin runs every change, and nothing reports drift |

### Its identity and its state

Terraform can't create the user it logs in with, so `SVC_PLATFORM_TERRAFORM` and `PLATFORM_TERRAFORM_ROLE` come from a short setup SQL script that an admin runs once. That role creates and grants roles, so it can reach every team's PROD. Treat it like `SECURITYADMIN`: few people approve its changes, and nothing else uses it. If that's too much in one place, split the configuration in two, one for users, roles and grants and one for warehouses and databases, each with its own user and state.

### No Snowflake login on pull requests

Planning Terraform means reading every user, role and grant it manages, and a pull request job runs whatever its branch says. So:

- On the pull request, run `terraform fmt` and `terraform validate`, which don't log in.
- On merge, a plan job saves the plan and an apply job applies exactly that plan. A saved plan won't apply if Terraform's state changed in between.
- Both jobs run in a GitHub environment with required reviewers, so each waits for its own approval: the first lets the plan job log in, the second, given after reading the plan, lets the apply job run. Terraform's role can reach every team's PROD, and no job holds a PROD identity before an approval ([the PROD gate](rung-2-identities-and-gate.md#the-prod-gate)). Rung 2 needs only one approval because QA's plan stands in for PROD's. Account-level objects have no QA, so Terraform takes rung 2's stricter option.
- The pipeline fails if the plan destroys anything the pull request didn't list as an intended drop ([catching drops](rung-2-checks.md#catching-drops-before-they-happen)).

The trade-off: the pull request's reviewer reads the files, and the plan is read by whoever approves the apply.

## One account or several

| Layout | When it fits | What to know |
|---|---|---|
| One account, a database per team and environment (this guide) | Most companies | Account admins can cross every team's boundary |
| PROD in its own account | Regulated data, or auditors who want separate admins for PROD | Copying PROD's data down needs replication or sharing, and Terraform runs once per account |
| An account per team or business unit | Separate budgets or legal entities | Teams share data through organisational listings, and cost views cover one account at a time |

## Teams still on rung 1

Platform work doesn't have to wait for every team to automate. Names, the table of who owns what, a warehouse and cost tag per team, and users from the identity provider need no pipeline, so start there. Each team then moves to rung 2 at its own pace, on the shared workflow.

## Getting here from rung 2

1. Write down which team owns each object, and which tool manages it.
2. Create the platform repository, and Terraform's user and role with setup SQL.
3. Import the existing account-level objects into Terraform, then retire the setup SQL that created them.
4. Turn one team's deploy workflow into the shared one, and have that team call it.
5. Set the organisation rulesets on every repository connected to Snowflake.
6. Tag each team's warehouses and give each team a budget.
7. Start every new team from the same few files: the lines that call the workflow, `CODEOWNERS` and `AGENTS.md`.

## What it costs

| Tool | Licence | What you pay for |
|---|---|---|
| Terraform CLI | Business Source License 1.1 | Nothing for your own use, production included |
| HCP Terraform | Commercial service, optional | Free up to a limit of managed resources |
| OpenTofu | MPL 2.0 | Nothing |

Prices, and the date they were checked, are in the [fact sheet](research-fact-sheet.md#9-licences-and-prices).
