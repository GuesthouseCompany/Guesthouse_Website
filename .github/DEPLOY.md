# How this site is published

1. **Staging (automatic).** Every change to the `main` branch is published to
   https://staging.guesthousecompany.com within a few minutes. Staging is hidden from search engines.
2. **Production (manual).** When staging looks right, open **Actions → Promote staging to production →
   Run workflow**, type `production` and run it. It publishes exactly the version that is on staging
   to https://approval.guesthousecompany.com (the temporary production address until the root domain
   is switched over).

Each site exposes `/deploy.json` with the version it is serving.

To roll production back: revert the change on `main`, wait for staging to update, then promote again.
