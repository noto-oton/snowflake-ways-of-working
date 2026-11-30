[The ladder](../README.md) / [Rung 2](rung-2-overview.md) / Identities and the PROD gate

# Identities and the PROD gate

At rung 1 a person deployed PROD with their own login. At rung 2 each environment gets its own identity: a **service user** (`TYPE = SERVICE`, a Snowflake user for a program rather than a person) that only that environment's deploy job can log in as, holding a role that can change only that environment. A mistake in a DEV job then can't reach PROD, and the audit log shows where each change came from. PROD also gets a gate, which holds every deploy until someone approves it.

## One identity per environment

```mermaid
flowchart LR
    subgraph github [GitHub: jobs on runners]
        ed[dev job, in the<br/>dev environment]:::cGit
        eq[qa job, in the<br/>qa environment]:::cGit
        ep[prod job, in the prod<br/>environment, gated]:::cProd
    end
    subgraph sf [Snowflake: SQL runs here]
        subgraph users [Service users: logins]
            ud[SVC_SHOP_DEV_DEPLOY]:::cSf
            uq[SVC_SHOP_QA_DEPLOY]:::cSf
            up[SVC_SHOP_PROD_DEPLOY]:::cProd
        end
        subgraph roles [Deployer roles: privileges]
            rd[SHOP_DEV_DEPLOYER_ROLE]:::cSf
            rq[SHOP_QA_DEPLOYER_ROLE]:::cSf
            rp[SHOP_PROD_DEPLOYER_ROLE]:::cProd
        end
        subgraph dbs [Databases]
            dd[(SHOP_DEV)]:::cSf
            dq[(SHOP_QA)]:::cSf
            dp[(SHOP_PROD)]:::cProd
        end
    end
    ed -->|logs in as| ud
    ud -->|uses| rd
    rd -->|owns and deploys| dd
    eq --> uq --> rq --> dq
    ep --> up --> rp --> dp
    devs([Developers, as their own<br/>users, such as SAM]):::cPerson -->|SHOP_DEVELOPER_ROLE<br/>includes it| rd
    classDef cPerson fill:#946a104d,stroke:#946a10
    classDef cGit fill:#8c959f33,stroke:#8c959f
    classDef cSf fill:#29b5e84d,stroke:#29b5e8
    classDef cProd fill:#bf2d4e4d,stroke:#bf2d4e,stroke-width:2px
    style github fill:#8c959f0d,stroke:#8c959f
    style sf fill:#29b5e80d,stroke:#29b5e8
    style users fill:#29b5e80d,stroke:#29b5e8
    style roles fill:#29b5e80d,stroke:#29b5e8
    style dbs fill:#29b5e80d,stroke:#29b5e8
```

Read each row left to right: a job in one GitHub environment can log in only as that environment's service user, which holds only that environment's deployer role, which owns only that environment's database.

Never give a lower environment's identity a role that can change or publish to a higher one. Letting a DEV job overwrite an image tag that PROD runs, or publish a Native App version ([Snowflake Native Apps](native-apps-and-containers.md#snowflake-native-apps)), skips the PROD gate. The pull request check's identity can't reach PROD at all ([checks](rung-2-checks.md#the-pull-request-check)).

## Logging in without a stored secret

The identities log in with **workload identity federation**. A GitHub Actions job asks GitHub for a short-lived signed token that names its repository and environment, and Snowflake logs it in as the service user that trusts exactly that statement. Nothing secret is stored: GitHub keeps only the account identifier. Because the token names the environment, a job outside `prod` can't log in as the PROD user, whatever its code says.

```mermaid
sequenceDiagram
    participant J as prod job, on a GitHub runner
    participant G as GitHub
    participant S as Snowflake account
    J->>G: Ask for a token (the job has id-token: write)
    G-->>J: Short-lived signed token that names<br/>the repository and the environment prod
    J->>S: Log in with the token
    S->>S: Check GitHub's signature, then find the<br/>service user that trusts exactly this subject
    S-->>J: Session for user SVC_SHOP_PROD_DEPLOY,<br/>role SHOP_PROD_DEPLOYER_ROLE
    J->>S: Deploy statements
    Note over S: They run here, in that session,<br/>as that user and role
    Note over J,S: No password, key or long-lived token is stored anywhere
```

`SVC_SHOP_PROD_DEPLOY` is a `TYPE = SERVICE` user whose workload identity names GitHub's issuer, `https://token.actions.githubusercontent.com`, and one subject, such as `repo:example-org@1234567/shop-snowflake@891011121:environment:prod`. It holds one role, `SHOP_PROD_DEPLOYER_ROLE`. When a job sets `environment:`, GitHub puts the environment form in the token's subject whatever triggered the run; other forms name a branch or a pull request. The job needs the `id-token: write` permission.

The subject's format depends on when the repository was created. Repositories created after 15 July 2026 get an immutable form that adds the numeric IDs of the owner and the repository, as above, so a renamed or recreated repository can't inherit the trust. Older repositories keep `repo:example-org/shop-snowflake:environment:prod` until an admin opts in, for the organisation or the repository, and renaming or transferring a repository after that date switches it to the new form too. Opt in, then copy the subject from GitHub's preview into Snowflake: a subject that doesn't match fails every login, so change the subject in Snowflake in the same step as any rename or transfer.

Keep the subject exact. Today a `*` in it is a literal character, but a pending Snowflake behaviour change makes a trailing `*` match every subject that starts the same way, so `repo:example-org/shop-snowflake:*` would let any branch or pull request log in as PROD.

Passwords aren't a fallback: a `TYPE = SERVICE` user can't have one, and Snowflake's password deprecation moves the remaining `LEGACY_SERVICE` users to `SERVICE`. A client without workload identity federation uses a key pair or a programmatic access token, stored in a GitHub environment secret for the one environment that needs it, never in the repository.

## Roles for people

Snowflake's access-control guidance separates two kinds of role. **Access roles** hold privileges on objects, such as read access to `SHOP_PROD.SALES`; database roles suit this well. **Functional roles** match a job, such as `SHOP_ANALYST_ROLE`, are made of access roles and are granted to people. The top functional roles are granted to `SYSADMIN`; the PROD deployer role is the exception ([below](#who-can-still-change-prod-by-hand)). `SHOP_PROD_DEPLOYER_ROLE` owns PROD's objects, as at rung 1, with two exceptions from stage 3: the tables and views dbt builds and the 06:00 task belong to `SHOP_PROD_TRANSFORM_ROLE`, the role the daily run uses ([dbt Projects on Snowflake](rung-2-tools.md#dbt-projects-on-snowflake)), and the dashboard belongs to `SHOP_DASHBOARD_ROLE` ([Streamlit](rung-2-tools.md#streamlit)).

Developers get `SHOP_DEVELOPER_ROLE`, which includes `SHOP_DEV_DEPLOYER_ROLE`, so they can change DEV freely and nothing else. An AI agent working for a developer runs as that developer, with the same role ([working with AI agents](working-with-ai.md#whose-user-and-role)). Keep the session policy from rung 1 that turns off secondary roles ([who changes PROD](rung-1-git-and-review.md#who-changes-prod)) on everyone who might be granted `SHOP_BREAK_GLASS_ROLE`, so the role works only in a session that switched to it. Which user gets each role is listed on [who runs what](who-runs-what.md#every-role).

### Where people's users come from

In a company, setup SQL doesn't create people's users. The identity provider, such as Okta or Microsoft Entra ID, creates and removes them through **SCIM**, and maps its groups to Snowflake roles: joining the shop's developers group is what grants `SHOP_DEVELOPER_ROLE`. People sign in through the same provider with single sign-on, so removing someone there removes their way into Snowflake.

Snowflake requires the SCIM integration's own role to own the users and roles it manages; if another role owns them, changes in the identity provider stop reaching Snowflake. So decide once which side creates each role. Functional roles that follow a group come from SCIM. Service users, deployer roles and everything else stay in setup SQL, which then grants the access roles to the functional ones.

New objects need grants too. Future grants give a role privileges on objects of a type as they're created in a schema or database; managed access schemas move grant decisions from object owners to the schema owner. **Inherited grants**, generally available but switched off until an admin enables them, cover current and future objects in one statement. DCM supports them and discourages future grants, which it plans to deprecate; the role that deploys an inherited grant needs `MANAGE GRANTS` on the schema or database.

## Who can still change PROD by hand

*Hecha la ley, hecha la trampa*: every rule comes with its loophole. Following Snowflake's advice to grant custom roles to `SYSADMIN` means `SYSADMIN`, and `ACCOUNTADMIN` above it, inherit `SHOP_PROD_DEPLOYER_ROLE`. Anyone with those roles can change PROD by hand. On GitHub, repository administrators can bypass environment protection rules unless "Allow administrators to bypass configured protection rules" is switched off.

So "only the pipeline changes PROD" holds only if nobody uses those roles for it. Two options:

- Leave `SHOP_PROD_DEPLOYER_ROLE` out of the `SYSADMIN` hierarchy, against Snowflake's default advice. Day-to-day admin work then can't touch PROD. Recommended, and what the shop does.
- Keep it there, and use `SYSADMIN` for nothing day to day.

`SECURITYADMIN` can always reach PROD: its `MANAGE GRANTS` privilege lets it grant itself any role, and `ACCOUNTADMIN` includes it. No setting stops that, so keep both roles rare and watch for the result rather than the role:

- Two or three named people hold them, all with MFA, and neither is anyone's default role.
- A Snowflake alert fires on any change to `SHOP_PROD` that `ACCESS_HISTORY` records, unless it came from `SVC_SHOP_PROD_DEPLOY` or from a task running as `SHOP_PROD_DEPLOYER_ROLE` or `SHOP_PROD_TRANSFORM_ROLE` (task runs show as user `SYSTEM`, so join `QUERY_HISTORY` for the role). A second rule fires on any grant of `SHOP_PROD_DEPLOYER_ROLE`, `SHOP_PROD_TRANSFORM_ROLE` or `SHOP_BREAK_GLASS_ROLE`. Someone other than the person who made the change reviews each alert.
- `ACCESS_HISTORY` records writes, and DDL on databases, schemas, tables, views and columns. For tasks and the dashboard the alert reads `QUERY_HISTORY` for statements run in `SHOP_PROD`.
- `ACCESS_HISTORY` needs Enterprise edition and can lag by up to three hours, so this finds a change afterwards; it doesn't stop it.

Either way, create a named **break-glass role**, `SHOP_BREAK_GLASS_ROLE`, that inherits the PROD deployer role. Grant it to a named person for the incident only, with a grant that expires on its own (`GRANT ROLE ... FOR INTERVAL`, in preview) or a revoke afterwards, and review every statement it ran. Whoever holds it types the fix by hand, in a session with no AI agent in it.

To check what any one person can reach, PROD included, `SHOW GRANTS TO USER ... INCLUDE HIERARCHY` lists the privileges of every role they hold, directly or through other roles.

In the diagram, a solid arrow points from a role to a role it inherits; the dashed one is what `SECURITYADMIN` can do at any time.

```mermaid
flowchart LR
    aa[ACCOUNTADMIN]:::cSetup --> sa[SECURITYADMIN<br/>holds MANAGE GRANTS]:::cSetup
    aa --> sy[SYSADMIN]:::cSetup
    sy --> dev[SHOP_DEVELOPER_ROLE]:::cSf
    dev --> ddev[SHOP_DEV_DEPLOYER_ROLE]:::cSf
    sy --> dqa[SHOP_QA_DEPLOYER_ROLE]:::cSf
    dqa --> tqa[SHOP_QA_TRANSFORM_ROLE]:::cSf
    sy --> rf[SHOP_QA_REFRESH_ROLE<br/>owns the refresh task]:::cSf
    sy --> ck[SHOP_PR_CHECKER_ROLE]:::cSf
    sy --> an[SHOP_ANALYST_ROLE]:::cSf
    subgraph outside [Outside the SYSADMIN hierarchy]
        bg[SHOP_BREAK_GLASS_ROLE<br/>granted in an incident]:::cProd --> dp[SHOP_PROD_DEPLOYER_ROLE<br/>deploys PROD,<br/>owns RAW_ORDERS]:::cProd
        dp --> tr[SHOP_PROD_TRANSFORM_ROLE<br/>runs dbt, owns what it<br/>builds and the 06:00 task]:::cProd
        dp --> dash[SHOP_DASHBOARD_ROLE<br/>owns the dashboard,<br/>reads DAILY_SALES]:::cSf
    end
    sa -.->|can grant itself<br/>any role| dp
    alert[Alert on grants of<br/>these roles and on<br/>PROD changes made<br/>outside the pipeline]:::cReport -.-> outside
    classDef cSf fill:#29b5e84d,stroke:#29b5e8
    classDef cProd fill:#bf2d4e4d,stroke:#bf2d4e,stroke-width:2px
    classDef cSetup fill:#7d5cb84d,stroke:#7d5cb8
    classDef cReport fill:#8c959f0d,stroke:#8c959f,stroke-dasharray:5 4
    style outside fill:#bf2d4e0d,stroke:#bf2d4e
```

## The PROD gate

Restrict the `qa` and `prod` GitHub environments to `main`. Without that, a workflow on any branch can use them and log in as their service users. In each environment's settings, set "Deployment branches and tags" to `main` alone.

```mermaid
flowchart TD
    m[Merge to main]:::cGit --> d[dev job<br/>deploys DEV]:::cGit --> q[qa job<br/>plans and deploys QA,<br/>publishes the plan,<br/>runs the tests]:::cGit --> w{Reviewer reads<br/>the QA plan<br/>and approves}:::cProd --> p[prod job<br/>plans PROD, fails on<br/>drops, deploys the<br/>same commit]:::cProd --> sp[(SHOP_PROD)]:::cProd
    q -.->|QA plan| w
    classDef cGit fill:#8c959f33,stroke:#8c959f
    classDef cProd fill:#bf2d4e4d,stroke:#bf2d4e,stroke-width:2px
```

The `prod` environment lists required reviewers, people or teams and never an agent, and a job that names the environment can't start, or read its secrets, until one of them approves. Tick "Prevent self-review" so the person who merged can't approve their own deploy. Required reviewers in a private repository need GitHub Enterprise.

The suggested set-up is one prod job and one approval:

1. The qa job plans QA before it deploys, and publishes the plan in the run. The reviewer reads that plan and the merged pull request, then approves.
2. The **prod job** logs in as `SVC_SHOP_PROD_DEPLOY`, plans PROD, fails if the plan drops anything the pull request didn't list ([catching drops](rung-2-checks.md#catching-drops-before-they-happen)), and otherwise deploys the same commit.

The approver reads QA's plan because PROD's can't exist yet. Planning PROD has needed ownership of the DCM project, the same privilege as deploying, so only a job behind the gate can do it. QA's plan is a close stand-in: if QA and PROD were on the same commit before the run, PROD gets the same changes. If earlier merges haven't reached PROD, PROD also gets theirs, which were in their own QA plans. A change made by hand in PROD shows in neither, which is what the prod job's drop check and the nightly [drift check](rung-2-checks.md#drift) are for.

A stricter option, for when an auditor wants the PROD plan itself approved, puts two jobs in `prod`: a plan job that plans PROD, fails on drops and publishes the plan, then a deploy job. GitHub describes the approval per job, so each waits for its own, and the reviewer reads the real PROD plan before giving the second. The cost is two approvals per deploy, the first given before there's anything to read, and approvals given by habit stop protecting anything.

Snowflake's PLAN privilege, in preview since November 2026, separates planning from deploying. Once it's generally available, a service user that can only plan could plan PROD before the gate, and the one approval would follow the real PROD plan. Its plan shows the definition, not the data, of every object the project's owner can read, so grant it with the same care as the deploy role.

Deploy works the changes out again when it runs ([DCM Projects](rung-2-tools.md#dcm-projects)), so the prod job plans just before it deploys, and its drop check sees what the deploy will do. Let it refuse if `main` has moved on ([two runs at once](rung-2-deploying.md#two-runs-at-once)).

Before the shop adopts DCM there is no plan to read, and the approver reads the merged pull request ([three stages](rung-2-overview.md#three-stages)).

### Other options: the gate on each GitHub plan

| GitHub plan | The gate | How it works |
|---|---|---|
| Enterprise (the shop) | Required reviewers on the `prod` environment | A merge to `main` deploys DEV and QA. The prod job then waits for a reviewer, who reads the QA plan |
| Team | A protected `release` branch | The `prod` environment accepts only `release`. A ruleset on `release` requires an approved pull request, and merging it deploys PROD |
| Free | A team agreement | A private repository on Free has no rulesets and no environment rules, so GitHub enforces nothing |

On GitHub Team the approval moves from the deploy to a pull request:

```mermaid
flowchart LR
    m[Merge to main]:::cGit --> d[(DEV)]:::cSf --> q[(QA)]:::cSf
    q --> pr[Pull request<br/>from main to release]:::cGit --> a{A second person<br/>approves}:::cProd --> r[Merge to release]:::cGit --> p[(PROD)]:::cProd
    classDef cGit fill:#8c959f33,stroke:#8c959f
    classDef cSf fill:#29b5e84d,stroke:#29b5e8
    classDef cProd fill:#bf2d4e4d,stroke:#bf2d4e,stroke-width:2px
```

GitHub doesn't let the author of a pull request approve it, so the approval comes from someone else. Only ever merge `main` into `release`, and never commit to `release` directly, so PROD gets the files QA tested.

No job holds the PROD identity before the merge to `release`, so on Team, as on Enterprise, the approver reads the qa job's plans for the commits the pull request brings in ([the PROD gate](#the-prod-gate)). One prod job then plans, fails on drops and deploys. Everything else on this page applies unchanged: the PROD identity trusts the `prod` environment, and deploys share a concurrency group.
