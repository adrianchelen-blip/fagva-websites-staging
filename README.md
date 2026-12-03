# fagva-websites-staging

Staging mirrors for Cursor `publish-app` (Option A). **No production DNS/MX/cutover.**

| Site | Path (publish root) | Baseline |
|---|---|---|
| fagva.com | `sites/fagva.com/dist/` | Sites v8 · `92ce934…` |
| fagvatelecom.com | `sites/fagvatelecom.com/dist/` | Sites v16 · `b2c4c0a…` |

Staging noindex: `robots.txt` Disallow all + `<meta name="robots" content="noindex, nofollow">` on HTML. Sitemap emptied.

**Note:** This GitHub repository is currently **public**. Prefer Cursor app visibility **private/team** when confirming publish.
