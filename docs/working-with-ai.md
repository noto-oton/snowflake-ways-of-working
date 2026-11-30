[The ladder](../README.md) / Working with AI agents

# Working with AI agents

AI is the guide's third front, next to Snowflake and GitHub. The guide assumes an AI coding agent writes most of the code, either CoCo inside Snowflake or another agent in an editor or a terminal ([the agents](#the-agents)). It writes on a branch, its SQL runs as the person who started it, and its work reaches PROD through the same pull request and gate as anyone's. Each rung's page says what to hand to an agent there ([at each rung](#at-each-rung)); this page covers what cuts across them.

## The agents

| Agent | Where it runs | Rules file it reads |
|---|---|---|
| Claude Code, from Anthropic | A terminal, VS Code, JetBrains, a desktop app, the web, GitHub Actions | `CLAUDE.md`, or `AGENTS.md` when there is no `CLAUDE.md` |
| CoCo, from Snowflake | Snowsight, a terminal, a desktop app, VS Code and other editors | `AGENTS.md` |
| Codex, from OpenAI | A terminal, an editor extension, the ChatGPT desktop app, Codex cloud | `AGENTS.md` |
| Copilot, from GitHub | VS Code and other editors, and a cloud agent on GitHub | `AGENTS.md` and `.github/copilot-instructions.md` |
| Cursor and others | See each one's own documentation | Most read `AGENTS.md` ([agents.md](https://agents.md/)) |

The guide ranks none of them: use the ones your company approved. What each one calls its settings is in the [fact sheet](research-fact-sheet.md#10-ai-coding-agents).

## Where an agent runs

```mermaid
flowchart TB
    sam([Sam, a developer]):::cPerson
    subgraph sf [Snowflake: SQL runs here]
        coco[CoCo in Sam's Git workspace,<br/>on Cortex models]:::cSf
        dev[(SHOP_DEV)]:::cSf
    end
    subgraph laptop [Sam's laptop]
        la[An agent in an editor or a<br/>terminal: Claude Code, CoCo CLI,<br/>Codex, Copilot or Cursor]:::cPerson
    end
    subgraph gh [GitHub: runs no SQL]
        ga[An agent on GitHub, such as<br/>Copilot's cloud agent:<br/>no Snowflake login]:::cGit
        pr[Pull request: the check runs,<br/>then a person reviews]:::cGit
    end
    vendor[The vendor's model service:<br/>Anthropic, OpenAI,<br/>GitHub and others]:::cReport
    sam -->|asks| coco
    sam -->|asks| la
    sam -->|gives a task| ga
    coco -->|user SAM, role<br/>SHOP_DEVELOPER_ROLE| dev
    la -->|through a client or MCP:<br/>user SAM, role<br/>SHOP_DEVELOPER_ROLE| dev
    coco -->|push a branch| pr
    la -->|push a branch| pr
    ga -->|push a branch| pr
    la -.->|any agent but CoCo:<br/>prompts, files<br/>and query results| vendor
    ga -.->|prompts<br/>and files| vendor
    classDef cPerson fill:#946a104d,stroke:#946a10
    classDef cGit fill:#8c959f33,stroke:#8c959f
    classDef cSf fill:#29b5e84d,stroke:#29b5e8
    classDef cReport fill:#8c959f0d,stroke:#8c959f,stroke-dasharray:5 4
    style laptop fill:#946a100d,stroke:#946a10
    style gh fill:#8c959f0d,stroke:#8c959f
    style sf fill:#29b5e80d,stroke:#29b5e8
```

| Where | Which agents | How it reaches Snowflake | User and role | Where the model runs |
|---|---|---|---|---|
| In Snowsight | CoCo, in Workspaces and notebooks | It's already inside the account | The person's own user, with the role active in Snowsight | Snowflake Cortex |
| On a laptop, Snowflake's agent | CoCo CLI, CoCo Desktop, CoCo in the VS Code extension | A connection from the file the Snowflake CLI also uses, or the extension's session | The connection's user and role | Snowflake Cortex |
| On a laptop, any other agent | Claude Code, Codex, Copilot, Cursor and others | A client the developer already has, such as the Snowflake CLI, or a Snowflake-managed MCP server | The developer's own user; over MCP, with their default role | The vendor's service, unless routed elsewhere ([below](#what-leaves-your-account)) |
| On GitHub, or in the vendor's cloud | Claude Code in GitHub Actions or on the web, Codex cloud, Copilot's cloud agent, and other vendors' cloud agents | It doesn't. It pushes a branch and opens a pull request | None | The vendor's service |

CoCo in Snowsight needs nothing installed, which suits a company that blocks software on laptops. An agent on a laptop needs a client there, usually the Snowflake CLI, or a **Snowflake-managed MCP server** where no client may be installed: an object an admin creates in the account that offers chosen tools over HTTPS, among them one that runs SQL and allows only `SELECT` unless the admin sets otherwise. The agent signs in with OAuth as the developer, with that user's default role. Claude Code and Codex both connect to remote MCP servers.

An agent on GitHub or in its vendor's cloud has no Snowflake login unless you give it one; it gets the pull request check's result instead ([the pull request check](rung-2-checks.md#the-pull-request-check)).

## Whose user and role

An agent has no Snowflake user of its own. Its statements run in the session of the person who started it, with that person's role, so it can do whatever its person can. From rung 2, developers hold nothing that changes QA or PROD, so their agents can't change them either, and no agent setting has to be right for that to hold. The few people who hold more, Dana at rung 1, the people who deploy by hand in [variant C](rung-2-deploying.md#variant-c-a-person-deploys-by-hand) and whoever is granted `SHOP_BREAK_GLASS_ROLE`, use those roles by hand, with no agent in the session ([who changes PROD](rung-1-git-and-review.md#who-changes-prod), [break glass](rung-2-identities-and-gate.md#who-can-still-change-prod-by-hand)). An agent that only needs to look at PROD gets a read-only role.

CoCo automations need one more rule. An automation is a saved prompt that runs on a schedule with nobody watching, as the user who created it, with their default roles, and it doesn't ask before any tool call. Revoke `EXECUTE AGENT TASK` from `PUBLIC`, and grant it only to people whose roles reach no further than DEV.

Query history shows `SAM` whether Sam typed a statement or Sam's agent sent it. Its `AGENT_TYPE` column marks a query that came through a CoCo client, or from an agent signed in through an OAuth integration an admin flagged as agentic. For an agent on the person's ordinary connection, such as Claude Code through the Snowflake CLI, you might have `AGENTS.md` tell it to set a `QUERY_TAG`, which query history records.

Never give an agent a deploy job's login: those service users work only from GitHub's environments ([one identity per environment](rung-2-identities-and-gate.md#one-identity-per-environment)).

Every agent has a setting for what it may do without asking, under names that change often ([fact sheet](research-fact-sheet.md#10-ai-coding-agents)). The principle holds for all: reading and planning run unasked, a statement that changes an object asks first unless it's in the developer's own space ([several developers, one DEV](rung-2-environments-and-data.md#several-developers-one-dev)), and a mode that approves everything stays off. Claude Code and CoCo both let an administrator switch that mode off for everyone.

Each vendor keeps its own hardening guide, such as Snowflake's [security best practices for CoCo CLI](https://docs.snowflake.com/en/user-guide/cortex-code/security) and GitHub's [risks and mitigations for its cloud agent](https://docs.github.com/en/copilot/concepts/security-governance-and-network-settings/risks-and-mitigations).

## What leaves your account

The agent sends its model whatever it reads: the prompt, the files, and the rows a query returns.

- **CoCo** uses the Cortex models the person's role may use, Claude and GPT models among them. Snowflake states that it never uses customer data to train models offered to its customers, and that the data isn't available to other customers or to model developers. If a model isn't offered in your region, an `ACCOUNTADMIN` has to turn on cross-region inference, and prompts and answers then pass through another region without being stored there.
- **Claude Code, Codex, Copilot, Cursor and the others** send all of it to their vendor's service, under that vendor's terms, which differ by plan. Some can reach a model another way. Claude Code, for one, can use Amazon Bedrock in your company's cloud account, or your Snowflake account's Cortex AI Gateway through the Snowflake CLI's `snow ai claude` (in preview), where Snowflake says inference stays inside Snowflake. Which agents are approved, and for which data, is your security team's decision. Where query results may not go to a model outside Snowflake, CoCo may read data, and so may an agent routed through that gateway if your security team accepts it.

Either way the agent sees what the role sees. Masking policies apply to its queries as to anyone's, and from rung 2 `SHOP_DEV` holds a masked sample ([data in QA](rung-2-environments-and-data.md#data-in-qa)), so an agent working there never reads real personal data. For sessions Snowflake recognises as an agent's, a masking policy can check `IS_AGENT_ACTIVATED` and hide a column its person may see. Whether personal data may go to a model at all is a decision for whoever is responsible for that data.

## Telling the agent how the team works

An agent starts each task knowing nothing about the shop. Put the team's rules in a file at the root of the repository, `AGENTS.md`, an open format ([agents.md](https://agents.md/)). Claude Code reads it when the repository has no `CLAUDE.md`; where there is one, a line in it saying `@AGENTS.md` pulls the shared file in. CoCo, Codex, Copilot, Cursor and many others read it directly. Useful contents: the naming rules ([names](who-runs-what.md#names)), which tool owns which objects, that scripts must be safe to rerun, where personal schemas live, how to run the tests, that an intended drop must be listed, and that the agent tags its session and never switches role.

The file is input to every agent, so a change to it changes what they all write: add it to CODEOWNERS next to the workflows. An agent's tools deserve the same care: Snowflake recommends verifying any third-party MCP server before using it, because a tool's description can itself mislead the agent.

## At each rung

| Rung | What its page says about agents |
|---|---|
| [0](rung-0-snowsight-no-git.md#what-goes-wrong) | Prototype with one; move up before anyone depends on it |
| [1](rung-1-git-and-review.md) | [Who approves](rung-1-git-and-review.md#protecting-main), [rewriting scripts](rung-1-git-and-review.md#scripts-safe-to-rerun), and [deploying with no agent in the session](rung-1-git-and-review.md#who-changes-prod) |
| [2](rung-2-overview.md) | [Workflow files](rung-2-deploying.md#github-actions) and [failed deploys](rung-2-deploying.md#when-a-deploy-goes-wrong), [where review attention goes](rung-2-checks.md), [trusting a test](rung-2-checks.md#a-check-must-fail-when-it-cant-do-its-job), [what agents write well](rung-2-tools.md#dcm-projects), [personal spaces on masked data](rung-2-environments-and-data.md#several-developers-one-dev), [warehouse cost](rung-2-running-it.md#keeping-cost-in-check) |
| [3](rung-3-platform.md#what-changes-from-rung-2) | The platform team approves agents once for every team and keeps one `AGENTS.md` |

## What it costs

| Item | What you pay for |
|---|---|
| CoCo | Tokens. A daily credit limit per user caps the spend, and a limit of zero turns CoCo off in Snowsight. Everyone may use it until an admin revokes `SNOWFLAKE.CORTEX_USER` and `SNOWFLAKE.CORTEX_AGENT_USER` from `PUBLIC` and grants one of them to chosen roles |
| Claude Code, Codex, Copilot, Cursor and others | Each vendor's subscription or usage |
