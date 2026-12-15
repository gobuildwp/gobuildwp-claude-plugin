---
name: connect-first-site
description: Set up GoBuildWP — sign in to GoBuildWP Cloud, connect the first WordPress site and try a first safe action. Use right after the connector is added, or when the user has no connected sites.
---

# Connect your first WordPress site

Goal: the user ends with at least one site connected and sees one real result from it.

1. Call `sites_list`.
   - If it returns sites, skip to step 4.
2. Explain in two sentences what GoBuildWP Cloud does: one connection reaches every WordPress site they connect, and each site keeps its own safety rules, confirmations and undo records.
3. Walk them through connecting a site, one step at a time, waiting for them after each:
   - The site needs a current release of the GoBuildWP plugin. Install its release ZIP through WordPress admin → Plugins → Add New → Upload Plugin, or update the existing installation. Activate only one Free edition.
   - In WordPress admin: **GoBuildWP → Connect → GoBuildWP Cloud → Connect to GoBuildWP Cloud**.
   - They sign in or create a free account at GoBuildWP Cloud, pick **Read only** (recommended to start) or **Production safe**, approve, then click **Confirm** back in WordPress.
   Then call `sites_list` again to confirm the site appears. If Claude's connection was set up before the site was added, it may also need the site allowed on the connection in GoBuildWP Cloud.
4. Offer a safe first action on the new site, for example: "Want a quick health check?" If yes, read `operation_help` for `wp_system_status`, then call `run_read_operation` with `operation: "wp_system_status"`, `site` and `input: {}` and summarise the findings in plain language (no raw JSON).
5. Mention the `dashboard` tool, which opens the **GoBuildWP sites** panel with all sites and recent changes.

Never ask the user to paste passwords, application passwords or access tokens into the chat. Connection always happens through wp-admin and GoBuildWP Cloud.

For other tasks, use `operations_list` to find the operation, then `operation_help` for its input schema and prerequisites. Run read-only operations with `run_read_operation` and others with `run_write_operation`, passing the exact name as `operation`, plus `site` and an `input` object with its declared fields. If an integration is unavailable or its contract has changed, report that and ask the site administrator to resolve it; do not work around the refusal with another operation. Besides the reviewed operations, `operations_list` lists GoBuildWP Cloud tools (names `wp_cloud_*`) and, with the query `site:<site id>`, the site's own other abilities (names `wp_ext_*`); read `operation_help` for one of those before running it, the same way.
