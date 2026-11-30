[The ladder](../README.md) / [Rung 2](rung-2-overview.md) / Checks

# Checks

A check is an automated test of a change. Checks that run before a deploy can stop it, so they act as gates; checks that run afterwards can only tell you something broke. Know which of your checks is which, and make each one fail when it can't do its job.

```mermaid
flowchart TB
    subgraph pre [Before the merge]
        direction LR
        pr[Pull request]:::cGit --> k1[Scratch database<br/>check]:::cBlock --> m[Merge]:::cGit
        pr --> k2[DEFINE check]:::cBlock --> m
    end
    subgraph before [Before PROD]
        direction LR
        qa[QA deploy,<br/>publishes its plan]:::cGit --> k3[Tests in QA]:::cBlock --> g{PROD gate: a reviewer<br/>reads the QA plan}:::cProd --> k4[PROD plan:<br/>fail on drops]:::cBlock --> pd[PROD deploy]:::cProd
    end
    subgraph post [After PROD: report only]
        direction LR
        k5[Smoke test]:::cReport ~~~ k6[dbt tests<br/>at 06:00]:::cReport ~~~ k7[Drift check<br/>every night]:::cReport
    end
    pre --> before --> post
    style pre fill:#8c959f0d,stroke:#8c959f
    style before fill:#8c959f0d,stroke:#8c959f
    style post fill:#8c959f0d,stroke:#8c959f
    classDef cGit fill:#8c959f33,stroke:#8c959f
    classDef cProd fill:#bf2d4e4d,stroke:#bf2d4e,stroke-width:2px
    classDef cBlock fill:#607a254d,stroke:#607a25
    classDef cReport fill:#8c959f0d,stroke:#8c959f,stroke-dasharray:5 4
```

| Check | When it runs | Against | Can it stop the deploy? |
|---|---|---|---|
| Deploy `main`, then the change, into a scratch database and test it | Every pull request | A scratch database holding a sample of `SHOP_QA` | Yes, it blocks the merge when the ruleset requires it |
| Fail if a `DEFINE` on `main` is missing | Every pull request | The files | Yes, it blocks the merge |
| Read the DCM plan | Every pull request, then before each deploy | The scratch database, then the target environment | Yes, if the pipeline fails on drops |
| Tests after the QA deploy | Every QA deploy | `SHOP_QA` | Yes, for PROD |
| A reviewer reads the QA plan | Every PROD deploy | The plan the qa job published | Yes: the prod job waits for the approval |
| Smoke test after the PROD deploy | Every PROD deploy | `SHOP_PROD` | No: it reports, and the fix is a new change |
| dbt tests in the 06:00 run | Every morning | `SHOP_PROD` | No: the task fails and the alert fires |
| Drift check | Every night | `SHOP_PROD`, against the commit it last deployed | No: it reports changes made outside the pipeline |

With agents writing most changes, no reviewer can read every line closely, so decide where the reading goes. Read line by line anything that drops, grants or masks, touches personal data, or changes a workflow file or `AGENTS.md`. Where a change only adds, lean on the checks and the plan, and keep pull requests small, which DORA's research finds matters more once AI writes the code ([working in small batches](https://dora.dev/capabilities/working-in-small-batches/)).

## The pull request check

Test against something that looks like PROD without touching PROD. DEV doesn't look like PROD: people change it by hand all day. QA does, and it holds a masked copy of PROD's data ([data in QA](rung-2-environments-and-data.md#data-in-qa)), so the suggested check builds a small copy of QA that it owns. Each run:

1. Creates a scratch database for the pull request, such as `SHOP_CHECK_PR_42`, and a DCM project in it.
2. Deploys `main`'s files into it, passing the database's name as a runtime variable, so it matches what QA runs today.
3. Fills the raw tables with a sample from `SHOP_QA`, such as the last 30 days of orders.
4. Plans the branch, deploys it, builds the dbt models and runs the tests.
5. Drops the database.

```mermaid
flowchart LR
    subgraph github [GitHub]
        mf[main's files]:::cGit
        bf[The branch's files]:::cGit
        job[Check job, on a runner,<br/>as user SVC_SHOP_PR_CHECK,<br/>role SHOP_PR_CHECKER_ROLE]:::cBlock
    end
    subgraph sf [Snowflake: SQL runs here]
        qa[(SHOP_QA)]:::cSf
        subgraph scratch [SHOP_CHECK_PR_42, one per run]
            proj[DCM project]:::cDcm
            raw[(Raw tables, filled<br/>with a sample: step 3)]:::cDcm
            models[dbt models<br/>and tests]:::cDbt
        end
    end
    mf --> job
    bf --> job
    job -->|step 2: deploy main| proj
    job -->|step 4: plan and deploy<br/>the branch, build and test| proj
    qa -.-> raw
    proj --> raw
    raw -.-> models
    classDef cGit fill:#8c959f33,stroke:#8c959f
    classDef cSf fill:#29b5e84d,stroke:#29b5e8
    classDef cDcm fill:#1f7f5e4d,stroke:#1f7f5e
    classDef cDbt fill:#ff694b4d,stroke:#ff694b
    classDef cBlock fill:#607a254d,stroke:#607a25
    style github fill:#8c959f0d,stroke:#8c959f
    style sf fill:#29b5e80d,stroke:#29b5e8
    style scratch fill:#8c959f0d,stroke:#8c959f,stroke-dasharray:5 4
```

The plan from step 4 is the one the pull request's reviewer reads. The project deployed `main` a moment earlier, so a removed `DEFINE` should show as a `DROP`, and the file check catches it either way ([catching drops](#catching-drops-before-they-happen)). A zero-copy clone of QA would be quicker, but its tables carry QA's grants, and DCM's troubleshooting page lists objects deployed by another project as a cause of failure; a database the check deploys itself avoids both. The sample costs a little warehouse time on each pull request.

Why QA and not PROD: a pull request runs the workflow file from its own branch, so anyone who can push a branch, or any AI agent working for them, can rewrite the check and use its identity before anyone reviews it. Keep that identity away from PROD. Snowflake's own DCM CI/CD page shows a pull request planning against a staging or production environment; this guide keeps pull requests out of PROD for the reason above and plans PROD only behind the gate ([the PROD gate](rung-2-identities-and-gate.md#the-prod-gate)). Add a CODEOWNERS rule on `.github/workflows/` and turn on "Require review from Code Owners" in the ruleset, so a changed check can't merge without a named reviewer.

- `SVC_SHOP_PR_CHECK` reads `SHOP_QA`, creates and drops its scratch databases, and can't reach PROD.
- The check deploys tasks but leaves them suspended, so it tests their definitions, not their schedules.
- No pull request plans PROD, even once Snowflake's PLAN privilege, in preview, is generally available. PLAN would let a weaker role plan PROD, but the plan lists the definition of every PROD object and a pull request's job runs the branch's unreviewed code. After the merge, `main` has been reviewed, which is why PLAN can move the PROD plan in front of the gate ([the PROD gate](rung-2-identities-and-gate.md#the-prod-gate)).

An agent that works on GitHub has no Snowflake login, so this check's result is how it learns whether its change works. A team that wants such an agent to run queries while it works can give it a user of its own, such as `SVC_SHOP_AGENT` with `SHOP_AGENT_ROLE`, created with `TYPE = SERVICE_AGENT` (Snowflake's user type for agents) and scoped like the check: scratch databases filled with a sample of `SHOP_QA`, and nothing it can change in QA or PROD. That is an option, not part of the shop's design.

## A check must fail when it can't do its job

A check that passes on an empty schema is worse than no check, because everyone trusts the green tick. If the scratch database can't be built or filled, the check fails; it never carries on with empty tables. Each test asserts that data exists before it asserts anything about the data: "no order has a negative amount" passes on an empty `ORDERS_CLEAN`, so add "`ORDERS_CLEAN` has rows". A check that can't log in, can't find its files or times out has failed, not been skipped.

An agent can write the tests, but a test written by the agent that wrote the change proves little until someone has watched it fail. What to test is dbt's subject, in its pages on [data tests](https://docs.getdbt.com/docs/build/data-tests) and [unit tests](https://docs.getdbt.com/docs/build/unit-tests).

## Catching drops before they happen

In DCM, removing a `DEFINE` drops the object, data included, on the next deploy; `CREATE OR ALTER TABLE` drops missing columns the same way ([rung 1](rung-1-git-and-review.md#scripts-safe-to-rerun)). Two checks catch drops before they happen:

- On every pull request, fail when a `DEFINE` that exists on `main` is missing from the branch. It reads the files, so it works whatever DCM's plan shows.
- In the prod job, fail when its PROD plan drops a table, schema, database or stage, before anything is deployed.

For a drop you mean, list the object in a file the pull request changes, and let both checks allow what it names. The prod job runs the second check after the approval and before it deploys, so a drop that the QA plan didn't show, or that the reviewer missed, still stops the deploy ([the PROD gate](rung-2-identities-and-gate.md#the-prod-gate)). Keep the first check even so: Snowflake says the list of changes a plan returns isn't guaranteed to be complete yet.

## Drift

Admins and the break-glass role can still change PROD by hand ([who can still change PROD by hand](rung-2-identities-and-gate.md#who-can-still-change-prod-by-hand)), so check every night that PROD still matches what was last deployed. A suggested design: the prod job writes each commit it deploys to a small table, and a Snowflake task owned by `SHOP_PROD_DEPLOYER_ROLE` fetches the Git repository object and plans the PROD DCM project from that commit's files. A plan comes back as a list of changes, empty when PROD matches the files, and the task fails when the list isn't empty, so its error integration reports it ([hearing about failures](rung-2-running-it.md#hearing-about-failures)).

The check runs in Snowflake because only the PROD identity can plan against PROD, and in GitHub that identity waits for a reviewer on every run. It needs the Git repository object and its credential ([rung 1](rung-1-git-and-review.md#how-snowflake-connects-to-github)), even if your deploys don't use them. It covers DCM's objects; dbt rebuilds its own every morning.

Rung 1 leaves out a task that deploys on a schedule, because nobody watches it ([running the merged code in PROD](rung-1-git-and-review.md#running-the-merged-code-in-prod)). The drift task runs unattended as the strongest PROD role too, but it only plans, and a plan changes nothing. DCM defines the task, so changing what it runs takes a reviewed pull request and the PROD gate. Snowflake's PLAN privilege, in preview, lets a role plan a DCM project without owning it; once it's generally available, give the task a role that can plan PROD and not deploy it.
