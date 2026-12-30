# Show the app in its preview

Use the private live preview on Free or Paid. It follows saved versions without a
deployment. Open it after a successful save, when continuing an app that needs no
new save, or to show a new starter. Show the real app and its main action.

Read the workspace plan with `identity_get` or `organization_account_get` and the
environments with `project_status`. For `preview_open`, pass `environment: dev`
for a Paid workspace with Dev. Otherwise pass `environment: prod`. If the plan is
unavailable, get it from the workspace Owner.

After `project_create`, call `preview_open` to show the starter. It waits briefly for
managed source preparation. If it reports pending source, wait `retry_after_seconds`
and call `preview_open` again.

When `ready_to_show` is false, read `preview_get` about every 10 seconds for up to
two minutes. Follow `next_step`. If there is a `failure`, end the polling loop. Save
the required fix before opening again, or wait and reopen if the result asks you to
wait. Use the [troubleshooting workflow](../../ohmyhost-troubleshoot-deployment/SKILL.md)
for the cause and recovery. A preview still getting ready can be described that way.

| Preview result | What to do                                                                  |
| -------------- | --------------------------------------------------------------------------- |
| `cold`         | If a start is pending, wait for it. Otherwise open the preview to start it. |
| `starting`     | Check again as directed. A start usually takes under a minute.              |
| `sleeping`     | Opening the preview or its link wakes it.                                   |
| `ready`        | Check `ready_to_show` before sharing the link.                              |

When `ready_to_show` is true, check that the app loads if you can open it. Share the
returned `url` exactly as returned, using the [customer voice](../../ohmyhost-get-started/references/customer-voice.md).
For GitHub source, the preview follows the bound branch. Compare
`applied_source.commit_sha` with the requested deployment commit before saying
which version is shown. If they differ or the applied commit is unavailable,
say that the preview follows the branch and the requested commit is unverified
there. Keep the user's exact commit as the deployment target.
If only the customer can open it, give them the link and state only what the service
confirmed. Keep the link private and out of source, notes and logs. Later saves
update the same URL while it is valid. A link works for at most 24 hours
(`expires_at`). Opening again after expiry creates a fresh preview and a new link.

For a data app, give the preview link first. Check `data.environment` and
`data.shares_data_with` before testing. A write can change live records in Prod,
including when Dev shares the Prod database. Use only authorized test data.
`ready_to_show` identifies the displayed version. A ready schema does not prove
that saving works. Verify an authorized save by reading it back in a fresh session.
When building or preparing a data app whose preview reports `needs_database`
or `migrations_pending`, follow the [database setup workflow](database-setup.md)
to ask where to apply the saved changes. A request only to see the preview calls
for the link and the applicable data warning. Skip any follow-up asking if the customer
wants to see the preview you just shared.

After the requested deployment, verify the main saving action on that published site
once its tables are ready. Submit a permitted test record and read it back after a
reload. If the host cannot do this or a real write needs the customer's permission,
give the customer the site link and ask them to try it. Report what was verified.

Use `preview_stop` or `preview_rotate` (CLI `ohmyhost project preview get`, `ohmyhost project preview stop`, `ohmyhost project preview rotate`) for the requested link change. Stop clears
preview backups and preserves the URL through its deadline. Rotation closes old
connections and replaces the URL while keeping the original deadline. Reuse the
same key after an uncertain change.

Live Preview URLs and Prod default URLs (`<handle>.check.omh.st`) are `public` by default and can optionally be switched to token-based `protected` mode (using Dev-style persistent encrypted share links and one-hour single-use tickets; custom Prod domains stay unaffected and unclaimed loginless guest drafts stay `public`). For a Live Preview in `dev` or `prod`, manage protection with `project_preview_access_mode_set`, `project_preview_share_link_get`, `project_preview_share_link_rotate`, `project_preview_share_link_revoke`, or `project_preview_access_create` (CLI `ohmyhost project preview access-mode --project ULID --environment dev|prod --mode protected|public --idempotency-key KEY --yes --json`, `ohmyhost project preview share-link --project ULID --environment dev|prod --json`, `ohmyhost project preview share-rotate --project ULID --environment dev|prod --idempotency-key KEY --yes --json`, `ohmyhost project preview share-revoke --project ULID --environment dev|prod --idempotency-key KEY --yes --json`, `ohmyhost project preview access-create --project ULID --environment dev|prod --json`). A Prod preview works on the live data, so these calls need the same write right for it as for the live site; a key limited to Dev access manages Dev previews only. For a Prod default URL, use `project_prod_access_mode_set`, `project_prod_share_link_get`, `project_prod_share_link_rotate`, `project_prod_share_link_revoke`, or `project_prod_access_create` (CLI `ohmyhost project prod-access mode --project ULID --mode protected|public --idempotency-key KEY --yes --json`, `ohmyhost project prod-share link --project ULID --json`, `ohmyhost project prod-access create --project ULID --json`).

Dev is a deployed test site for Paid workspaces. Prod is the live site. For a customer
request for a protected Dev address, share the persistent `share_url` from
`project_dev_share_link_get` (or issue a one-use owner verification ticket with `project_dev_access_create` / `ohmyhost project dev-access create`). Explain when
it is unavailable. Use the Dev site access workflow for private verification.
