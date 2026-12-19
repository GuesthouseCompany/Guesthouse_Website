# How this site is published

There are two branches and each one publishes by itself.

| Branch | Publishes to | When |
|---|---|---|
| `staging` | https://staging.guesthousecompany.com | every push to `staging` |
| `main` | https://guesthousecompany.com (production; `www` redirects here) | every push or merge to `main` |

## Day to day

1. Make changes on the `staging` branch (or merge your work into it).
2. Check https://staging.guesthousecompany.com. Staging is hidden from search engines.
3. When it looks right, open a pull request from `staging` into `main` and merge it. Production updates in a few minutes.

**Anything pushed straight to `main` goes straight to production.** When that happens, staging is brought up to date automatically a few minutes later, so the two sites do not drift apart. Changes still waiting on `staging` are kept.

Each site exposes `/deploy.json` with the version it is serving.

To roll production back: revert the change on `main`.
