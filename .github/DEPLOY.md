# How this site is published

There are two branches and each one publishes by itself.

| Branch | Publishes to | When |
|---|---|---|
| `staging` | https://staging.guesthousecompany.com | every push to `staging` |
| `main` | https://approval.guesthousecompany.com (production; temporary address until the root domain is switched over) | every push or merge to `main` |

## Day to day

1. Make changes on the `staging` branch (or merge your work into it).
2. Check https://staging.guesthousecompany.com. Staging is hidden from search engines.
3. When it looks right, open a pull request from `staging` into `main` and merge it. Production updates in a few minutes.

**Anything pushed straight to `main` goes straight to production.**

Each site exposes `/deploy.json` with the version it is serving.

To roll production back: revert the change on `main`.
