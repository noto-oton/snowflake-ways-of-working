# Ways of working with Snowflake, GitHub and AI

<img alt="Snowflake, GitHub, dbt and Streamlit" src="docs/images/logo-banner.svg">

By Daniel Jimenez. Facts checked on 30 November 2026.

Snowflake now has Git in Workspaces, DCM Projects, dbt Projects on Snowflake and CoCo, and its documentation explains each of them on its own. I wrote this guide to put them together: how a change gets from someone's editor to PROD, and which user and role every step runs as. Everyone works in their own way (para gustos, colores), so take what fits your team and leave the rest.

It has three fronts:

| Front | Its part |
|---|---|
| Snowflake | Where every statement runs: Workspaces, DCM Projects, dbt Projects on Snowflake, tasks, and the user and role behind each step |
| GitHub | Where the code lives and gets approved: pull requests, checks, deploy workflows and the gate before PROD |
| AI | Who writes most of the code: Claude Code, CoCo, Codex, Copilot, Cursor, or whichever agent your company approved ([working with AI agents](docs/working-with-ai.md)) |

I set it out as a ladder. Find the rung your team is on, read that page, and move up when the trigger for the next rung happens to you. Each page explains the design and the reasons for it, with diagrams.

I assume an AI agent writes most of this code: CoCo in Snowsight, or whichever agent your company approved in your editor. Agents build. They can write anything a developer writes and run it wherever that developer's role reaches in DEV. People decide and approve: a person reviews every pull request and approves every PROD deploy, and no agent sits in a session that can change QA or PROD. Each page says what to hand to an agent and what to keep, and [working with AI agents](docs/working-with-ai.md) covers what cuts across the rungs.

> This is a work in progress and a personal project, with no connection to my employer, Snowflake or GitHub. Snowflake's tools here are new and change every few months, so the pages will change too. Issues, pull requests and comments are switched off, but you're welcome to fork it and copy whatever is useful, under the licence below.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/images/maturity-ladder-dark.svg">
  <img alt="The ladder: rung 0 Snowsight with no Git, rung 1 Git and review, rung 2 automated checks and deploys, rung 3 platform, with what each rung adds and when to move up" src="docs/images/maturity-ladder.svg">
</picture>

| Rung | You're here if | What you put in place | Move up when |
|---|---|---|---|
| [0. Snowsight, no Git](docs/rung-0-snowsight-no-git.md) | Code lives only in Workspaces and people run it by hand | Nothing yet | Anyone depends on the result |
| [1. Git and review](docs/rung-1-git-and-review.md) | Code is in GitHub and a colleague reviews each change, but a person runs it in PROD | [A repository](docs/rung-1-git-and-review.md#setting-it-up), [a protected `main`](docs/rung-1-git-and-review.md#protecting-main), [scripts safe to rerun](docs/rung-1-git-and-review.md#scripts-safe-to-rerun), [a named person who deploys](docs/rung-1-git-and-review.md#who-changes-prod) | You need QA, a check on every change, or an approval before PROD |
| [2. Automated checks and deploys](docs/rung-2-overview.md) | Machines check every pull request and deploy every merge, and PROD waits for a reviewer | In [three stages](docs/rung-2-overview.md#three-stages), and many teams [stop after the first](docs/rung-2-overview.md#where-to-stop): [deploys on merge](docs/rung-2-deploying.md), [a login per environment and the PROD gate](docs/rung-2-identities-and-gate.md), [checks](docs/rung-2-checks.md), [DCM and dbt](docs/rung-2-tools.md), [data in QA](docs/rung-2-environments-and-data.md), [alerts and cost limits](docs/rung-2-running-it.md) | Several teams share the account |
| [3. Platform](docs/rung-3-platform.md) | A platform team runs the account for several product teams | [Terraform for account-level objects](docs/rung-3-platform.md#terraform), [one deploy workflow for every team](docs/rung-3-platform.md#the-same-gate-for-every-team), [cost per team](docs/rung-3-platform.md#separating-teams-in-one-account), [a way for teams to read each other's data](docs/rung-3-platform.md#one-team-reading-anothers-data) | |

Every page follows one small example, a shop whose orders feed a daily sales dashboard, introduced on [rung 0](docs/rung-0-snowsight-no-git.md#the-shop). Each rung explains what's new there and assumes the rungs below it.

A few pages sit outside the ladder:

- [Working with AI agents](docs/working-with-ai.md): where an agent runs and whose user and role its SQL uses, what leaves your account, and the file that tells it your team's rules
- [Who runs what, and where](docs/who-runs-what.md): every way a change can reach Snowflake side by side, with the user and role each one runs as, plus every role, who gets it and how the guide names users and roles
- [Snowflake Native Apps and Snowpark Container Services](docs/native-apps-and-containers.md), for teams that ship apps to other Snowflake accounts or run their own Docker images in Snowflake
- [Glossary](docs/glossary.md)
- [Research fact sheet](docs/research-fact-sheet.md): every fact the guide relies on, with its status and source

The guide assumes Snowflake Enterprise edition, GitHub Enterprise Cloud from rung 2, and private repositories for everything connected to Snowflake. Where there's another good option, the page that makes the decision names it. Loading data into Snowflake is out of scope. Prices, versions and preview features change often, so they live in the [fact sheet](docs/research-fact-sheet.md) with the date I checked them.

The text and diagrams are licensed under [CC BY 4.0](LICENSE). The fonts embedded in the drawn diagrams (IBM Plex Sans, IBM Plex Mono and Caveat) are under the SIL Open Font License 1.1.

<sub>Snowflake, Streamlit, GitHub and dbt names and logos are trademarks of their owners. They appear here for reference only, to show which product a page or diagram is about, and are not covered by this guide's licence. This guide is not affiliated with, sponsored by or endorsed by any of them.</sub>
