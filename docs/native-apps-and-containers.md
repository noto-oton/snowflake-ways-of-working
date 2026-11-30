[The ladder](../README.md) / Snowflake Native Apps and Snowpark Container Services

# Snowflake Native Apps and Snowpark Container Services

The shop ships neither, and most teams never will. Both assume [rung 2](rung-2-overview.md): one identity per environment, one artefact built once and promoted. Each has traps of its own.

## Snowflake Native Apps

A Snowflake Native App, built with the Snowflake Native App Framework, is a package that another Snowflake account installs from a listing and runs next to its own data. It can hold procedures, functions, a Streamlit screen and even containers. Streamlit in Snowflake, which the shop uses for its dashboard, is different: that app runs in your own account for your own users. You publish frozen versions and patches (patches can't be dropped) through release channels called QA, ALPHA and DEFAULT, each holding at most two versions; anything outside your organisation passes Snowflake's security scan. A Native App's artefact is a version and patch.

The application package is account-wide, so the role that publishes it can reach every consumer. Only the PROD deploy identity may hold it: a DEV job that can publish a version ships to consumers without passing the PROD gate. To test before consumers get a version, pick one:

- A second application package for DEV and QA, installed only in your own accounts. Simpler.
- The PROD package's QA release channel, which reaches only accounts in your organisation. Only the PROD identity can publish to it, so you need two gated steps: publish to QA, then promote to DEFAULT.

## Snowpark Container Services

Snowpark Container Services (SPCS) runs your own containers inside Snowflake. A **container** is a program packaged with everything it needs, built from a recipe file (a Dockerfile) with a tool such as Docker; the packaged result is an **image**. SPCS runs images as services on a compute pool. Streamlit in Snowflake runs on a compute pool too, but Snowflake supplies that container; with SPCS you build the image yourself. Snowflake App Runtime builds Node.js web apps without Docker; its Python apps are still in preview.

Images are built outside Snowflake, on a runner, and pushed to the account's image registry, and they must be `linux/amd64`. Docker logs in to the registry with a programmatic access token, kept in a GitHub environment secret. A service user's token needs a network policy by default, so what [deploying](rung-2-deploying.md#picking-a-variant) says about runner addresses applies here too.

A service specification names its image by tag, so tag each image with its commit and never reuse a tag. Snowflake records each image's digest (`SHOW IMAGES IN IMAGE REPOSITORY`) and the digest each container runs (`SHOW SERVICE CONTAINERS IN SERVICE`): compare them to prove PROD runs what QA tested. Pinning a digest in the specification itself isn't documented.

```mermaid
flowchart LR
    c[Commit on main]:::cGit --> b[Runner builds<br/>the image once,<br/>tagged with the commit]:::cGit
    b -->|push, with a token from a<br/>GitHub environment secret| reg[(Image repository<br/>in Snowflake)]:::cSf
    reg --> sd[DEV service]:::cSf
    reg --> sq[QA service]:::cSf
    reg --> sp[PROD service]:::cProd
    sp -.->|compare the digest it runs<br/>with the image's digest| reg
    classDef cGit fill:#8c959f33,stroke:#8c959f
    classDef cSf fill:#29b5e84d,stroke:#29b5e8
    classDef cProd fill:#bf2d4e4d,stroke:#bf2d4e,stroke-width:2px
```

A company that allows no Docker or similar tool on any machine can't ship containers, whichever [deploy variant](rung-2-deploying.md#variants-a-b-and-c) it uses.
