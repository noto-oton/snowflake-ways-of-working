[The ladder](../README.md) / [Rung 2](rung-2-overview.md) / Deploying

# Deploying

At rung 2 a machine deploys instead of a person. That takes two separate decisions: the **automation**, which decides when a deploy happens and in what order, and the **client**, the program that logs in to Snowflake and sends the statements. GitHub Actions is the automation here. The Snowflake CLI is one client among several, and in one design Snowflake does nearly all the work itself.

## GitHub Actions

When something happens in the repository, such as a merge into `main`, GitHub Actions starts a temporary machine called a **runner**, runs the steps in a **workflow** file kept in the repository, and throws the machine away. A workflow is made of jobs. The shop has a dev job, a qa job and a prod job. Each is tied to a GitHub **environment**, `dev`, `qa` or `prod`, that holds its rules and secrets. GitHub Actions knows nothing about Snowflake, so a step on the runner needs a client.

```mermaid
flowchart TB
    subgraph people [Developer's browser]
        ws([Workspaces and github.com]):::cPerson
    end
    subgraph github [GitHub]
        repo[(Repository)]:::cGit
        wf[GitHub Actions workflow<br/>the automation]:::cGit
    end
    subgraph runner [GitHub runner, one per job]
        client[The client: the CLI,<br/>Python connector, SQL API,<br/>dbt or Terraform. Logs in<br/>as the job's service user]:::cGit
    end
    subgraph sf [Snowflake: SQL runs here]
        copy[(Git repository object<br/>SHOP_ADMIN.GIT.<br/>SHOP_SNOWFLAKE_REPO)]:::cSf
        envs[(SHOP_DEV, SHOP_QA,<br/>SHOP_PROD)]:::cSf
    end
    ws --> repo --> wf --> client
    client -->|either: sends<br/>every statement| envs
    client -->|or: sends a few<br/>statements that run<br/>the files in the copy| copy
    repo -->|FETCH copies the files| copy
    copy -->|Snowflake runs the files| envs
    classDef cPerson fill:#946a104d,stroke:#946a10
    classDef cGit fill:#8c959f33,stroke:#8c959f
    classDef cSf fill:#29b5e84d,stroke:#29b5e8
    style people fill:#946a100d,stroke:#946a10
    style github fill:#8c959f0d,stroke:#8c959f
    style runner fill:#8c959f0d,stroke:#8c959f
    style sf fill:#29b5e80d,stroke:#29b5e8
```

Nothing here needs software on a laptop. Developers use Workspaces and GitHub in a browser, and the client runs on the runner, which exists only for the length of a run. A company that blocks the Snowflake CLI on laptops can follow every page.

The runner only sends SQL. Whichever arrow the client takes, the statements run inside Snowflake, in a session for the job's service user and its deployer role: `SVC_SHOP_DEV_DEPLOY` with `SHOP_DEV_DEPLOYER_ROLE` for the dev job, and the same pattern for qa and prod ([one identity per environment](rung-2-identities-and-gate.md#one-identity-per-environment)).

An agent can draft the workflow file; how to write one is covered by Snowflake's [CI/CD page](https://docs.snowflake.com/en/developer-guide/cicd/index) and GitHub's [secure use reference](https://docs.github.com/en/actions/reference/security/secure-use). A person reads every change to that file closely, because it decides which job logs in to which environment ([where review attention goes](rung-2-checks.md)).

## One branch, one commit promoted

The shop keeps one long-lived branch, `main`. Every change merges into it, and the pipeline promotes that same commit through DEV, QA and PROD. Build each artefact once and deploy that same artefact everywhere: rebuilding for PROD means PROD runs something QA never tested. For SQL, DCM and dbt the artefact is a commit, and PROD deploys the commit QA tested, by hash or by a tag that a ruleset protects. A commit, unlike a branch or an unprotected tag, can't be moved. Keeping one long-lived branch this way is trunk-based development, and [DORA's page on it](https://dora.dev/capabilities/trunk-based-development/) has the research behind it.

| Layout | How a change reaches PROD | When it fits | What to know |
|---|---|---|---|
| One `main` branch (the shop) | The pipeline promotes the same commit from DEV to QA to PROD | Most teams | PROD needs a gate on its GitHub environment |
| A branch per environment | The change merges from `dev` to `qa` to `prod`, and each branch deploys to its environment | Teams that already work this way | Each merge makes a new commit, so PROD runs the result of a different merge from the one QA tested. The branches drift apart and merges conflict |
| `main` plus a release branch | `main` deploys to DEV and QA; an approved pull request from `main` to `release` deploys PROD | GitHub Team, which has no required reviewers on environments | One more branch to keep in step ([the gate on GitHub Team](rung-2-identities-and-gate.md#other-options-the-gate-on-each-github-plan)) |

## Choosing a client

Every client below can run on a runner. They differ in what they're for and in whether they can log in with workload identity federation, the password-free login on [identities and the PROD gate](rung-2-identities-and-gate.md#logging-in-without-a-stored-secret).

| Client | What it is | Workload identity federation from GitHub Actions |
|---|---|---|
| Snowflake CLI | Snowflake's command-line tool, with commands for DCM, dbt, Streamlit, Native Apps and Snowpark Container Services. Snowflake's GitHub Action installs it and sets up the login | Yes, with `use-oidc: true` on the action |
| Python connector | Snowflake's Python library, used from a short script | Yes. Your script fetches GitHub's token and passes it in |
| SQL API | Snowflake's HTTPS endpoint for running SQL, callable from any HTTP tool | Yes. GitHub's token goes in the `Authorization` header with a `WIF.OIDC.` prefix |
| dbt with the Snowflake adapter | dbt running on the runner instead of inside Snowflake | Yes. dbt Labs' adapter has it from 1.12, and dbt's setup page describes it for dbt v2. Each new connection needs the token to still be valid, so long runs can fail |
| Terraform Snowflake provider | Terraform's plug-in for Snowflake ([rung 3](rung-3-platform.md#terraform)) | Yes, with `authenticator = "WORKLOAD_IDENTITY"` |
| schemachange | A community tool that runs numbered migration scripts | Not listed in its README or changelog, so use a key pair |

The version each client needs is in the [fact sheet](research-fact-sheet.md#3-deploy-clients-and-workload-identity-federation). A client without workload identity federation falls back to a key pair: the public key goes on the service user, and the private key in a GitHub environment secret, never in the repository.

## Variants A, B and C

Your security team's rules pick one of three designs. All three keep the code and the review in GitHub.

### Variant A: GitHub Actions with any client

The default, and what [the overview](rung-2-overview.md#the-shop-at-rung-2) draws. Every job runs the client you chose and logs in with workload identity federation as its environment's service user. The gate is required reviewers on the `prod` environment, where the prod job waits for one ([the PROD gate](rung-2-identities-and-gate.md#the-prod-gate)). PROD deploys the commit QA tested.

### Variant B: Snowflake deploys from its Git copy

Instead of sending every statement, each job sends a few and Snowflake reads the files from its Git repository object ([rung 1](rung-1-git-and-review.md#how-snowflake-connects-to-github)). Plain SQL files run with `EXECUTE IMMEDIATE FROM`. A DCM project deploys with `EXECUTE DCM PROJECT ... FROM`. A dbt project is created with `CREATE DBT PROJECT ... FROM` a path in the copy, updated with `ALTER DBT PROJECT` and run with `EXECUTE DBT PROJECT`. A PROD deploy of the shop refreshes the copy, then runs each part from the path of the commit QA tested: the DCM project with its PROD configuration, any scripts that move data, the dbt project, updated and run once, and the dashboard ([what deploys each object](rung-2-tools.md)).

```mermaid
flowchart TD
    dev([Developer, in<br/>Workspaces]):::cPerson
    subgraph gh [GitHub: jobs on runners]
        pr[Pull request]:::cGit --> check[Check job, a Python script,<br/>user SVC_SHOP_PR_CHECK]:::cBlock
        check -->|must pass| merge[Merge to main]:::cGit
        merge --> jobs[dev, qa and prod jobs,<br/>Python connector<br/>or SQL API]:::cGit
        repo[(shop-snowflake<br/>repository)]:::cGit
    end
    subgraph sf [Snowflake: SQL runs here]
        copy[(Git repository object<br/>SHOP_ADMIN.GIT.<br/>SHOP_SNOWFLAKE_REPO)]:::cSf
        envs[(SHOP_DEV, SHOP_QA,<br/>SHOP_PROD)]:::cProd
    end
    dev -->|push a branch| pr
    jobs -->|each job, as its own<br/>service user and role:<br/>FETCH, then a statement<br/>per tool| copy
    repo -->|FETCH copies the files,<br/>with the GitHub bot's<br/>read-only token| copy
    copy -->|Snowflake runs the files<br/>in that job's session| envs
    style gh fill:#8c959f0d,stroke:#8c959f
    style sf fill:#29b5e80d,stroke:#29b5e8
    classDef cPerson fill:#946a104d,stroke:#946a10
    classDef cGit fill:#8c959f33,stroke:#8c959f
    classDef cSf fill:#29b5e84d,stroke:#29b5e8
    classDef cProd fill:#bf2d4e4d,stroke:#bf2d4e,stroke-width:2px
    classDef cBlock fill:#607a254d,stroke:#607a25
```

Pick this variant when the runner may not use the Snowflake CLI but may use the Python connector or the SQL API, or when you'd rather keep the client small. The workflow keeps its checks, its gate and its concurrency groups. The statements still run with the privileges of whoever sends them, so the prod job still logs in as `SVC_SHOP_PROD_DEPLOY` with `SHOP_PROD_DEPLOYER_ROLE`, and that role also owns the PROD DCM project, because plan and deploy both need ownership of it. Each deployer role needs `READ` and `WRITE` on the Git repository object, to read its files and to run `FETCH` ([how Snowflake connects to GitHub](rung-1-git-and-review.md#how-snowflake-connects-to-github)). Snowflake doesn't watch GitHub: a workflow, a person or a task has to start each deploy.

Compared with variant A you give up convenience. Snowflake's GitHub Action, which sets up the login, and its ready-made DCM actions both use the CLI, so your own script has to fetch GitHub's token and fail the job on any error. You also look after the Git credential. Containers are the exception: an image has to be built by Docker or a similar tool on some machine, so a company that allows no such tools can't ship them.

### Variant C: a person deploys by hand

Pick this only when no runner may reach Snowflake at all. GitHub still holds the code and the review, and runs nothing. After the merge, a named person logs in to Snowsight as their own user, switches to `SHOP_QA_DEPLOYER_ROLE` and runs the variant B statements from a workspace, in a session with no AI agent in it, to deploy QA. Once QA passes, Dana, who holds `SHOP_PROD_DEPLOYER_ROLE`, does the same for PROD as user `DANA`. It's rung 1 with a QA environment and Snowflake's Git copy, so the session policy that turns off secondary roles applies here too ([who changes PROD](rung-1-git-and-review.md#who-changes-prod)).

```mermaid
flowchart TD
    dev([Developer, in<br/>Workspaces]):::cPerson
    subgraph gh [GitHub: runs no SQL]
        pr[Pull request<br/>and review]:::cGit --> main[(main in<br/>shop-snowflake)]:::cGit
    end
    qp([A named person,<br/>for QA, in Snowsight]):::cPerson
    pp([Dana, for PROD once<br/>QA passes, in Snowsight]):::cPerson
    subgraph sf [Snowflake: SQL runs here]
        copy[(Git repository object<br/>SHOP_ADMIN.GIT.<br/>SHOP_SNOWFLAKE_REPO)]:::cSf
        qa[(SHOP_QA)]:::cSf
        prod[(SHOP_PROD)]:::cProd
    end
    dev -->|push a branch| pr
    main -->|FETCH copies main,<br/>with the GitHub bot's<br/>read-only token| copy
    qp -->|own user, role<br/>SHOP_QA_DEPLOYER_ROLE:<br/>FETCH, then the<br/>variant B statements| copy
    pp -->|user DANA, role<br/>SHOP_PROD_DEPLOYER_ROLE:<br/>the same statements| copy
    copy -->|QA's run| qa
    copy -->|PROD's run| prod
    style gh fill:#8c959f0d,stroke:#8c959f
    style sf fill:#29b5e80d,stroke:#29b5e8
    classDef cPerson fill:#946a104d,stroke:#946a10
    classDef cGit fill:#8c959f33,stroke:#8c959f
    classDef cSf fill:#29b5e84d,stroke:#29b5e8
    classDef cProd fill:#bf2d4e4d,stroke:#bf2d4e,stroke-width:2px
```

You lose the check that blocks a merge, because nothing can build the scratch database; GitHub's environment approvals, because the gate becomes "who holds the role"; and deploys that follow a merge automatically. The drift check, the alert on changes made outside the pipeline and everything on [running it](rung-2-running-it.md) still run in Snowflake, with two differences: Dana records each deployed commit for the drift check, as the prod job would, and the alert fires on every PROD deploy, so whoever reviews it matches each one to a merged pull request.

### Picking a variant

Two rules decide it: whether a runner may connect to Snowflake at all, and which client it may run.

```mermaid
flowchart TD
    q1{May a runner<br/>connect to Snowflake?}
    q1 -->|Yes| q2{May the runner use<br/>the Snowflake CLI?}
    q1 -->|No| vc[Variant C:<br/>a person deploys by hand<br/>from Snowflake's Git copy]:::cProd
    q2 -->|Yes| va[Variant A:<br/>GitHub Actions<br/>with any client]:::cGit
    q2 -->|No| q3{May it use the Python<br/>connector or the SQL API?}
    q3 -->|Yes| vb[Variant B:<br/>Snowflake deploys<br/>from its Git copy]:::cSf
    q3 -->|No| vc
    va --> q4{Must logins come<br/>from known addresses?}
    vb --> q4
    q4 -->|No| r1[GitHub-hosted runners<br/>and Snowflake's<br/>managed network rule]:::cGit
    q4 -->|Yes| r2[Larger runners<br/>with static IPs, or<br/>self-hosted runners]:::cGit
    classDef default fill:#8c959f14,stroke:#8c959f
    classDef cGit fill:#8c959f33,stroke:#8c959f
    classDef cSf fill:#29b5e84d,stroke:#29b5e8
    classDef cProd fill:#bf2d4e4d,stroke:#bf2d4e,stroke-width:2px
```

For GitHub's hosted runners, Snowflake publishes a managed network rule, `SNOWFLAKE.NETWORK_SECURITY.GITHUBACTIONS_GLOBAL`, and its dbt CI/CD tutorial adds it to the service user's network policy. Where logins must come from addresses you name, GitHub advises against listing its hosted-runner ranges, because there are many and they change weekly. Use larger runners with static IP ranges, which GitHub Enterprise Cloud offers, or **self-hosted runners**, machines your company runs inside its own network and registers with GitHub.

## Two runs at once

Two merges a minute apart start two deploy runs. Without a **concurrency group** the older one can finish last and overwrite the newer change. Give each deploy job a concurrency group named after its environment, such as `shop-deploy-prod` for the prod job.

By default a concurrency group lets one run proceed while one waits, and a newer waiting run replaces an older waiting one. Leave `cancel-in-progress` off for deploys, because stopping one half-way leaves PROD in between. Group names are shared by every workflow in the repository, and a waiting run from one workflow replaces a waiting run from another with the same name, so keep all PROD deploys in one workflow.

Concurrency doesn't cover re-runs: re-running last week's run deploys last week's commit. Two ways to stop that:

- The prod job refuses unless its commit is still the head of its branch. Simpler, and what the shop does.
- The prod job records each deployed commit in a table in Snowflake and refuses any commit that doesn't come after it.

On a busy repository the first way refuses often: any merge while QA runs or the approver reads the plan leaves the waiting PROD deploy behind `main`. The newer run carries both changes, so approve that one instead. If merges rarely pause that long, use the second way, which lets the older approved run deploy and the newer one follow. The shop's prod job already writes that table for the [drift check](rung-2-checks.md#drift).

Pin every third-party action to a full-length commit SHA instead of a tag, because a tag can be moved to different code. Snowflake's own action counts as third-party. GitHub lets organisations require SHA pinning by policy.

## When a deploy goes wrong

Fix PROD with a new change through the same pipeline. An agent can read the failed run's log and propose it; the fix still reaches PROD through the pull request and the gate, never from the agent's own session. What that change is depends on what went wrong:

- The change was wrong. Revert the pull request. GitHub opens a new pull request that undoes the merge, and it passes the checks and the gate like any other. DCM can also deploy an earlier deployment's definitions again. Both bring back definitions and never data, and reverting a `DEFINE` that added a column drops that column ([scripts safe to rerun](rung-1-git-and-review.md#scripts-safe-to-rerun)).
- The deploy stopped half-way. DCM applies its changes one after another, so a failure can leave some of them applied. Snowflake's advice is to fix the cause and deploy again, which brings PROD to the defined state. Don't finish the job by hand in PROD: that is drift ([drift](rung-2-checks.md#drift)).
- Data was lost or overwritten. Time Travel brings it back within the retention period: `UNDROP`, or a clone of the table as it was before the deploy ([keeping cost in check](rung-2-running-it.md#keeping-cost-in-check)). The pipeline doesn't restore data, so this is work for the break-glass role.

An urgent fix takes the same path as any change, with less waiting: a small pull request, one reviewer, the same gate. Agree beforehand who reviews and who approves out of hours, because waiting for a person takes longer than the pipeline does. Break glass is for when the pipeline itself is down or data has to be restored ([who can still change PROD by hand](rung-2-identities-and-gate.md#who-can-still-change-prod-by-hand)).

## Other Git hosts

The design holds on GitLab or Azure DevOps; the names and the plan limits change. Snowflake's Azure DevOps extension is generally available, and its GitLab CI/CD component is in preview. The Snowflake GitHub App covers github.com only, so Workspaces reaches other hosts with a token stored as a Snowflake secret.

| In this guide (GitHub) | GitLab | Azure DevOps |
|---|---|---|
| Pull request | Merge request | Pull request |
| GitHub Actions workflow | GitLab CI/CD pipeline | Azure Pipelines YAML pipeline |
| Ruleset on `main` | Protected branch and merge request approvals | Branch policies, with required reviewers |
| CODEOWNERS | Code Owners | Automatically included reviewers, by path |
| `prod` environment with required reviewers | Protected environment with deployment approvals, on Premium or Ultimate | Environment with approvals and checks, set by the environment's owner |
| Restricting `prod` to `main` | Not covered by this guide | Branch control check on the environment |
| Workload identity federation | Supported: the issuer is `https://gitlab.com` and the subject names the project and branch | Not covered by this guide |

Check what your plan includes before you choose a gate.
