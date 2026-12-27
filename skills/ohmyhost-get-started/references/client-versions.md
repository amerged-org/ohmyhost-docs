# Client versions and what each introduced

Use the CLI, local MCP server, and Skills of the same current release together (compare `ohmyhost --version` and Skill `metadata.version` with <https://ohmyho.st/client-release.json> `version` / `skill_version` or MCP `serverInfo.version`). An older client lacks what a later release introduced. The [changelog](https://docs.ohmyho.st/changelog) explains each change.

- `0.1.124`: Saving a guest preview keeps all of its data; Scoped database grants are stricter; Site checks work with company login; Grant keys stay out of the command line; Your agent asks before more changes; Company login on Dev keeps the Dev address open.
- `0.1.123`: Your agent sees the updates for your app; All DNS records for your domain at once.
- `0.1.121`: Managed login needs Better Auth 1.7.31.
- `0.1.120`: Find out why an app is slow.
- `0.1.119`: Prove a domain before you deploy; Safer preview claims; SDK clients throw on errors.
- `0.1.118`: Ask visitors for their location; Saving several files at once works again.
- `0.1.117`: Mail problems you can read; Company login; Limited database access.
- `0.1.116`: One stream of what happens in your app.
- `0.1.115`: Up to 50 databases.
- `0.1.114`: API tokens with an end date.
- `0.1.113`: More outgoing requests per visit.
- `0.1.112`: Tell visitors that the database is waking up; Check your setup with one command.
- `0.1.111`: Column types in query results.
- `0.1.107`: Outdated agent instructions are noticed.
- `0.1.106`: Top-ups on Free.
- `0.1.102`: Protect your live address and previews.
- `0.1.101`: Projects name themselves.
- `0.1.100`: Full SQL on Dev and Prod; Migrations can change and remove; Reset one database.
- `0.1.99`: Clear cards in the chat.
- `0.1.97`: Secrets after a transfer.
- `0.1.93`: Errors with their log lines.
- `0.1.92`: Fewer steps to the first app.
- `0.1.91`: Clearer errors before a deployment; Tokens with fewer rights; CommonJS and tsx.
- `0.1.90`: Secret links last 24 hours.
- `0.1.89`: Larger server files; Audio and video play without setup.
- `0.1.87`: Develop on your computer with the hosted services.
- `0.1.86`: Preview before you sign in.
- `0.1.85`: Know the address before you deploy.
- `0.1.84`: Run your own programs on files.
- `0.1.83`: Secret forms from the command line; Let your DNS administrator connect the domain.
- `0.1.82`: Password hashing for your own login.
- `0.1.81`: Replace functions and triggers.
- `0.1.80`: Database changes from the chat; Large saves.
- `0.1.79`: Follow a deletion.
- `0.1.78`: Previews last 24 hours.
- `0.1.72`: Logins stay in containers.
- `0.1.59`: Realtime voice.
- `0.1.57`: Start with Prod only; PDFs from HTML; Refresh Next.js pages on demand.
- `0.1.56`: Manage connected apps and keys.
- `0.1.55`: Domains need proof of ownership; Separate download link for exports.
- `0.1.48`: AI calls without a recorded cost.
- `0.1.47`: AI in your app.
- `0.1.46`: Create a table with one command.
- `0.1.45`: React to changed rows.
- `0.1.44`: Scheduled SQL without its own price.
- `0.1.43`: Shorter credit balance.
- `0.1.42`: Database webhooks and schedules.
- `0.1.41`: Bought credits don't expire; One credit account per workspace; Databases run on PGCF.
- `0.1.39`: Connect with psql.
- `0.1.35`: Astro.
- `0.1.34`: See which account you use.
- `0.1.33`: Next.js 16.4 with Cache Components.
- `0.1.30`: Row-level security.
- `0.1.24`: Share or separate Dev and Prod data.

`ohmyhost whoami` and MCP `identity_get` return the current account's email and the credential's organizations with IDs and current names. Compare that email and workspace with the account the customer intended before changing resources. Service credentials have `email: null`.
