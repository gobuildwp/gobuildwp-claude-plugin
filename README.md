# WordPress MCP by GoBuildWP

GoBuildWP connects Claude to the WordPress sites you authorize in your GoBuildWP Cloud account.

With it, Claude can create and edit posts and pages, work with supported page builders, manage WooCommerce catalog data, form and SEO settings, and check site health. Which operations are available depends on the integrations installed, licensed and enabled on each site.

## Install

In Claude Code:

```
/plugin marketplace add gobuildwp/gobuildwp-claude-plugin
/plugin install gobuildwp@gobuildwp
```

The plugin connects to `https://app.gobuildwp.com/mcp/claude`. In claude.ai or Claude Desktop you can instead add the **GoBuildWP for WordPress** connector from the Claude directory.

## How it works

- Claude finds an operation with `operations_list`, reads its reviewed input schema with `operation_help`, and runs it through `run_read_operation` (marked read-only) or `run_write_operation` (marked destructive, so Claude asks before running it). Each call is checked against that operation's own schema, and the site keeps its own safety rules, confirmations and undo records. Besides the reviewed operations, `operations_list` lists the GoBuildWP Cloud tools your plan includes (names `wp_cloud_*`, such as security, SEO and site health) and, with the query `site:<site id>`, the site's own other abilities (names `wp_ext_*`, such as Rank Math, WooCommerce or FluentCRM tools). They run through the same two tools, and the site applies the same safety rules.
- Each site enforces its own permissions, safety profile and confirmation rules. Changes are recorded on the site, and undo is offered only for changes the site's ledger marks reversible.
- Running one operation across several sites needs bulk permission on the connection, and always starts with a dry run.
- The **GoBuildWP sites** panel shows your connected sites, their status and recent changes.

## Requirements

- A GoBuildWP Cloud account (free to create at https://app.gobuildwp.com).
- A current release of the GoBuildWP plugin on each WordPress site, connected from wp-admin: **GoBuildWP → Connect → GoBuildWP Cloud**.

When you first use the connector, Claude opens GoBuildWP Cloud to sign in. You choose which sites Claude can reach and whether it is read-only, and you can restrict or revoke the connection at any time in GoBuildWP Cloud.

## What it does not do

General command execution, unrestricted filesystem access and payment transactions are not available. It does not read form submissions, customer addresses or orders, and it never asks for passwords or API keys.

## Included skills

- **connect-first-site**: sign in, connect a first site and try a safe first action.
- **review-and-undo**: see what changed on a site and roll back a specific change.
- **bulk-maintenance**: run one reviewed operation across several sites, with a dry run first.

## Support

- Documentation: https://gobuildwp.com/docs
- Support: https://gobuildwp.com/support
- Privacy policy: https://gobuildwp.com/privacy
