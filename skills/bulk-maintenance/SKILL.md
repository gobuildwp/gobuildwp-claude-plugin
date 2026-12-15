---
name: bulk-maintenance
description: Run one reviewed WordPress operation across authorized sites, with a dry run before changes. Use when the user asks for a task on several connected sites.
---

# Bulk maintenance across sites

1. `sites_list` to see which sites are available and their status. Skip sites that need reconnecting and say so.
2. Choose the reviewed operation for the task. Find its exact name with `operations_list`, for example `wp_system_status`, and read `operation_help` for it. Run it with `run_read_operation` if it is read-only, otherwise `run_write_operation`, passing its exact name as `operation`. The same runner handles one site or bulk; there are no separate bulk tools. Follow the declared input schema exactly and never invent an operation name.
3. If bulk access is unavailable on this connection, say so. Offer single-site calls only for sites and actions the user authorizes.
4. Call the runner with `operation`, `sites` set to the requested site IDs, its declared `input` object, and `dry_run: true`. Omit `site`. This lists the intended calls without running them; it does not prove each site's integration supports the operation. Show the user which sites will be touched.
5. After the user confirms, call the same runner and operation with the identical sites and input and `dry_run: false`. Use `bulk_status` for progress, waiting longer between checks while nothing changes. Summarise successes, approval requests and failures accurately. A site that needs approval keeps its own approval flow; never add confirmation fields the user has not approved.
6. For write actions, review each site's change records and offer undo only where the site marks the change reversible (see the review-and-undo skill). Explain any irreversible operation or missing record.

Prefer read-only operations (audits, status) for bulk runs unless the user clearly asked for changes.
