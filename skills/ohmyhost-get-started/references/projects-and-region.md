# Projects, region and repositories

Use `projects_list` to reuse a project and `project_context_get` when resuming one. Preserve an existing project's region. For a new project, default to US (`us`) and pass EU (`eu`) only when the customer explicitly requests EU / GDPR hosting. If neither US nor EU is specified, ask once for US (default) or EU before the workspace's first project is created, without steering toward EU; for a later project use the API default `us` or ask. Never infer customer location or EU placement from a browser hint, user locale, or agent/server IP. The API default remains US. New projects provision their PGCF database, new files and builds in the selected region; the customer API cannot change it later. `database_compute_get` reports actual database location. Existing projects migrated to US with their owner's authorization use US databases, while their existing R2 object locations remain recorded. Read `Storage jurisdiction` in `project_context_get` before changing established storage configuration.

For a repository containing several apps, run local `init` from its Git root and check that the
repository-root `ohmyhost.yaml` selects the intended `applicationRoot` before planning the pushed
commit. For example, `applicationRoot: apps/web` selects that app's sources and migrations;
an `ohmyhost.yaml` inside `apps/web` does not override the repository's selection. Compare the
local result with the plan's `application_root` and keep any admission diagnostic visible.
