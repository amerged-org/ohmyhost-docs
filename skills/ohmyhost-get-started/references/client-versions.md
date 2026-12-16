# Client versions and what each introduced

Use the CLI, local MCP server, and Skills of the same current release together (compare `ohmyhost --version` and Skill `metadata.version` with <https://ohmyho.st/client-release.json> `version` / `skill_version` or MCP `serverInfo.version`):

- `0.1.39`+: Native `psql` access transport.
- `0.1.41` / `0.1.43`+: Updated credits and usage response contracts (`credits` is balance only; older clients fail with `response_contract_invalid`).
- `0.1.42`+: Database webhook, schedule, and execution commands/tools.
- `0.1.45`+: Database `watch` commands and tools.
- `0.1.46`+: Database `table` inspection commands and tools.
- `0.1.47`+: `ai: {enabled: true, jurisdiction: eu|any}` in `ohmyhost.yaml` (served via [orq.ai](https://orq.ai); Vite apps with `ai` use `runtime.mode: edge` + companion Worker).
- `0.1.50`+: Omh Native Auth management commands and tools.
- `0.1.72`+: Oldest client that reliably preserves interactive logins inside containers.
- `0.1.85`+: Private R2 storage and mail gateway bindings included by default on supported apps.
- `0.1.87`+: Local cloud parity CLI (`ohmyhost dev --edge`, `ohmyhost dev cron trigger`, `ohmyhost dev webhook replay`) and live deployment log polling (`ohmyhost deployment logs --project ULID --deployment DEPLOYMENT_ULID --follow --json`).
- `0.1.91`+: Token permission scoping (`--permissions runtime:use` for `@amerged/ohmyhost-runtime` / `resolveOhMyHostEnv`).
- `0.1.95`+: Arbitrary SQL queries/DDL (`database sql`, `psql --mode admin`), independent in-place `database reset`, and full PostgreSQL migrations.
- `0.1.101`+: Automatic friendly two-word project naming when `name` is omitted in `project create` / `project_create`, plus interactive MCP App views (`ui://ohmyho.st/*.html`).
- `0.1.102`+: Optional access protection and share links on Prod `check.omh.st` default URLs and Live Previews.
- `0.1.104`+: Automatic `jobs.ohmyho.st` / `jobs.dev.ohmyho.st` transfer egress admission for `container_job_*`.
- `0.1.106`+: Free workspace one-time top-ups (1–100 packs), `/billing` Paid + Top-up checkout buttons with 1k-credit dropdown steps, `?plan=` / `?organization=` portal deep links, and MCP chat `billing_url` / `billing_plans` guidance.
- `0.1.107`+: Cloud Runtime Bridge scoped per-capability tokens and local `hashPassword` / `verifyPassword` (`@amerged/ohmyhost-runtime`), Skill `metadata.version` + update-nudge footers, MCP `_meta.version` on `skill://ohmyhost/*`, `X-Ohmyhost-Release` header, and `skill_version` / `skills_index_url` on `/client-release.json`.
- `0.1.108`+: Stage-2 public cohort publishing `@amerged/ohmyhost-*@0.1.108`, `metadata.version`-stamped Skills & plugins, synchronized Mintlify Docs (including Free one-time top-ups and `/billing` 1k-step packs), and updated PGCF/R2 pricing figures on `ohmyho.st`.
- `0.1.109`+: Mail sender binding (`mail_binding_get` / `ohmyhost mail binding get`) is readable through the Dev environment and returns the Prod environment it is stored on; local `ohmyhost dev --edge` no longer blocks Neon hosts, matching hosted egress (`runtime.egress.allow`).
- `0.1.110`+: `preview_get` returns `409 preview_not_open` when no preview is open yet, pending managed source operations return `409 managed_source_pending`, MCP App error cards avoid rendering a duplicate empty card, and `public-clients:check` verifies `/api/openapi.json` canonical SHA-256 parity and `/api/openapi.yaml` reachability.
- `0.1.111`+: `OHMYHOST_DATABASE` queries (`query`, `transaction`, `withConnection`, `withRls`) support opt-in `includeFields: true` to return `fields: readonly { name, dataTypeID }[]` (e.g. OID `20` for `int8`/`bigint`) across both WebSocket and PGCF HTTP SQL transports while preserving backwards-compatible default responses.
- `0.1.112`+: Adds read-only `ohmyhost doctor --json` (`--project`, `--environment`) CLI diagnostics across release version, credentials, identity, checkout link, and project context; and adds opt-in `reportRestoring: true` on `OHMYHOST_DATABASE` `query()` / `transaction()` to surface retryable `CustomerRuntimeError` (`code: "database_restoring"`, `retryAfterSeconds`) when an archived database is still waking at the 18 s lease boundary while keeping default `database_unavailable` backwards-compatible.
- `0.1.113`+: Raises the default per-HTTP-request and Free cron subrequest budget from 10 to 50, lets `edge` and `functions` apps configure `runtime.subrequests` (`1` to `250`) in `ohmyhost.yaml` (refused on `static` runtimes), documents Cloudflare's 32 Service Binding invocation cap per request, and surfaces caught subrequest/invocation overflows explicitly as non-retryable `database_subrequest_limit_exceeded` / `gateway_subrequest_limit_exceeded` (and dispatch `503 runtime_resource_limit_exceeded`) instead of `database_unavailable` / `gateway_unavailable`.
- `0.1.114`+: User API tokens accept an optional expiry (`ohmyhost token create --expires-at`, MCP `token_create.expires_at`, the portal's choices) and an existing token's expiry can only be moved earlier (`ohmyhost token expire`, MCP `token_expire`, `POST …/user-api-keys/{key_id}/expire`; expired or later times answer `api_key_expiry_conflict`).
- `0.1.115`+: Raises the Paid organization live database limit to 50; batches managed-source blob staging (`source_changes` / `source_initialize`), adds direct single-file `source_files` reads and single-commit `preview_draft` saves, makes `environment` optional on `preview_open` / `preview_get` and `environment_id` optional on `secrets_list`, adds single-workspace `organization_id` auto-resolution on `feedback_submit` / `organization_credits_get`, accepts snake_case tool names on `api_reference`, and documents exact build reserve conflicts (`job_credit_cap_exceeded`).

`ohmyhost whoami` and MCP `identity_get` return the current account's email and the credential's organizations with IDs and current names. Compare that email and workspace with the account the customer intended before changing resources. Service credentials have `email: null`.
