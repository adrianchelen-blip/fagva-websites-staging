# fagva-websites-staging

Static mirrors for Cursor `publish-app` / static hosting. **No production DNS/MX/cutover from agents.**

| Site | Staging (noindex) | Production tree (indexable) | Baseline |
|---|---|---|---|
| fagva.com | `sites/fagva.com/dist/` → `facility-services` | `sites/fagva.com/prod/` (proposed `fagva-com`) | Sites v8 · `92ce934…` |
| fagvatelecom.com | `sites/fagvatelecom.com/dist/` → `telecom-catalog` | `sites/fagvatelecom.com/prod/` (proposed `fagvatelecom-com`) | Sites v16 · `b2c4c0a…` |

**Staging:** `robots.txt` Disallow all + meta `noindex, nofollow`; emptied sitemap. Live at https://facility-services.apps.grok.bot and https://telecom-catalog.apps.grok.bot.

**Production trees:** Restored Allow robots, sitemap, and original canonicals from Sites exports. Prefer **private** visibility until Adrian confirms B4. Custom domains later with B4 only. Telecom brand-photo QA remains a hard gate before recommending B4.

**Note:** This GitHub repository is currently **public**. Prefer Cursor app visibility **private/team** when confirming publish.
