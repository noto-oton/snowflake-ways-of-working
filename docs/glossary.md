[The ladder](../README.md) / Glossary

# Glossary

Each rung's page explains its terms where they first matter. This table collects them in one place.

| Term | Meaning |
|---|---|
| Access role | A role that holds privileges on a set of objects, granted to functional roles rather than to people |
| AGENTS.md | A file at the root of a repository that tells AI coding agents the team's rules. Claude Code reads it when there is no `CLAUDE.md`, and CoCo, Codex, Copilot, Cursor and many others read it whenever it's there |
| AI coding agent | A program that writes and runs code from a request in plain words, such as Claude Code, CoCo, Codex, Copilot or Cursor. It has no Snowflake user: its SQL runs in the session of the person who started it |
| Automation | The part of a deploy that decides when it happens and in what order, such as GitHub Actions |
| Branch | A separate line of work in a repository. `main` is the approved version |
| Break-glass role | A role that can change PROD by hand, granted to named people during an incident and reviewed afterwards |
| Budget | A Snowflake monthly credit limit for the account or a group of objects, including serverless features |
| CI/CD | Continuous integration and continuous delivery: checking and deploying every change by machine |
| Claude Code | Anthropic's AI coding agent. It runs in a terminal, in editors, in a desktop app, on the web and in GitHub Actions |
| Client | A program that logs in to Snowflake and sends SQL, such as the Snowflake CLI or the Python connector |
| Clone | A zero-copy copy of a database, schema or table, made in seconds; you pay only for data that changes afterwards |
| CoCo | Snowflake's AI coding agent, formerly Cortex Code. It runs in Snowsight, in a terminal, in a desktop app and in editors |
| Code owners | People GitHub requires to review changes to the files they own, listed in a CODEOWNERS file |
| Codex | OpenAI's AI coding agent. It runs in a terminal, in editors, in the ChatGPT desktop app and in the cloud |
| Commit | One saved change in Git, with its author and a message |
| Compute pool | Machines in Snowflake that run Snowpark Container Services, Streamlit apps and notebooks, billed per hour while running |
| Concurrency group | A GitHub Actions setting that lets only one run with the same group name proceed at a time |
| Container | A program packaged with everything it needs, built from a Dockerfile |
| Copilot | GitHub's AI coding agent. It runs in editors, and as a cloud agent on GitHub that opens pull requests |
| dbt | An open-source tool that builds tables from `SELECT` statements and tests them |
| dbt platform | dbt Labs' hosted service for writing, scheduling and checking dbt projects |
| DCM Projects | Snowflake's declarative tool: you define what should exist, Snowflake plans and applies the difference |
| Deploy | Apply a change to an environment |
| Docker | A tool that builds container images |
| Drift | A difference between what an environment runs and what was last deployed to it, usually from a change made by hand |
| Dynamic table | A table defined by a query that Snowflake keeps within a set time of its sources |
| Environment | One copy of the objects: DEV, QA or PROD. In GitHub, also a named deployment target with its own rules and secrets |
| Expand and contract | Making a change that moves data in steps: add the new column, fill it, switch the readers, then remove the old one |
| Fail-safe | Seven days after Time Travel ends in which only Snowflake can recover a permanent table's data, billed as storage |
| Functional role | A role that matches a job, built from access roles and granted to people |
| Git | A tool that records every change to a set of files |
| Git repository object | Snowflake's read-only copy of a Git repository |
| Git workspace | A workspace in Snowsight linked to a Git repository. It belongs to the user who created it |
| GitHub Actions | GitHub's automation, which runs workflows on runners |
| Inherited grant | One grant on a schema or database that covers its current and future objects of a type |
| Job | One part of a GitHub Actions workflow, such as the shop's dev, qa or prod job, run on its own runner |
| Key pair | A private key the program keeps and a public key Snowflake keeps; the fallback login for clients without workload identity federation |
| Masking policy | A Snowflake rule that shows some roles a hidden value in a column instead of the real one, decided each time the column is read |
| MCP | The Model Context Protocol, the common way AI agents call outside tools. A Snowflake-managed MCP server is an object in the account that offers chosen tools, such as running SQL, to an agent that signs in as a user |
| Migration tool | A tool that runs numbered or versioned change scripts once each and records which ran, such as schemachange, Flyway or Liquibase |
| Native App | A Snowflake Native App: a package of code, built with the Snowflake Native App Framework, that other Snowflake accounts install from a listing |
| Network policy | A Snowflake object that limits which network addresses a user or account accepts logins from |
| Organisation ruleset | A GitHub ruleset set once for many repositories in an organisation, which only organisation owners can edit |
| Organisational listing | Data one Snowflake account offers to the other accounts of its organisation through the Internal Marketplace |
| Plan | The list of `CREATE`, `ALTER` and `DROP` statements, or Terraform changes, a declarative tool works out before it applies them |
| Platform team | The team that owns what several product teams share: account-level objects, the deploy workflow and the rules on every repository |
| Programmatic access token | A long random string that works like a password for one Snowflake user, with an expiry date |
| Pull request | GitHub's page for proposing, reviewing and approving a change before it's merged |
| Query history | Snowflake's record of every statement that ran, with its user and role, kept for a year |
| Release branch | A branch that only receives merges from `main` and deploys to PROD; the PROD gate on GitHub Team |
| Repository | One project's files with their full history |
| Resource monitor | A Snowflake object that tracks a warehouse's credits and can suspend it at a limit |
| Reusable workflow | A GitHub Actions workflow kept in one repository and called from others, so every team runs the same steps |
| Role | A named set of privileges in Snowflake. Users get roles; roles get access. Every session has one primary role, the one the user switched to. In this guide role names end in `_ROLE` |
| Ruleset | A GitHub rule on branches, such as "needs one approval before merging" |
| Runner | The temporary machine a GitHub Actions workflow runs on |
| SCIM | The standard an identity provider, such as Okta or Microsoft Entra ID, uses to create and remove Snowflake users and to map its groups to roles |
| Secondary roles | The other roles a user holds, which Snowflake lets a session use alongside its primary role unless a session policy turns them off. On by default for new users |
| Self-hosted runner | A runner your company operates on its own machines and registers with GitHub |
| Service user | A Snowflake user for a program (`TYPE = SERVICE`), which can't log in with a password. In this guide their names start with `SVC_` |
| Session policy | A Snowflake object, set on a user or the account, that controls sessions, such as their idle timeout and whether secondary roles are allowed |
| Setup SQL | The statements an admin runs to create what the pipeline needs, such as service users, roles and policies, kept in the repo |
| Snowflake CLI | Snowflake's command-line tool, `snow`; one client among several |
| Snowpark Container Services | SPCS: Snowflake's service for running your own container images on a compute pool |
| Snowsight | Snowflake's website |
| SQL API | Snowflake's HTTPS endpoint for running SQL |
| SQLMesh | An open-source transformation tool that plans changes against an environment before applying them |
| State file | Terraform's record of the objects it manages, kept somewhere permanent outside Snowflake |
| Streamlit | A Python library for small web apps, which Snowflake can host |
| Task | SQL that Snowflake runs on a schedule or after another task |
| Terraform | A tool that creates and changes infrastructure from text files, through a plan you review first |
| Time Travel | Snowflake's ability to query or restore data as it was earlier, within a retention period |
| Transform role | The role dbt builds with, such as `SHOP_PROD_TRANSFORM_ROLE`. It owns what dbt builds and the task that runs it, and can't change what the deployer role owns |
| Transient table | A table with at most one day of Time Travel and no Fail-safe, cheaper for data you can reload |
| Trunk-based development | Keeping one long-lived branch, `main`, and merging small changes into it often |
| User | A Snowflake login: one per person, under their own name, or a service user for a program. Every statement runs in a session that belongs to one user |
| View | A saved query you read like a table |
| Warehouse | The compute that runs SQL, billed per second with a 60-second minimum each time it starts |
| Workflow | A GitHub Actions automation, written as a YAML file in the repository |
| Workload identity federation | A login where GitHub vouches for a job with a short-lived signed token, so Snowflake logins need no stored credential |
| Workspaces | The file-based editor in Snowsight, optionally connected to a Git repository |
