# Shared Backends

Let separately deployed apps of one workspace use chosen tables and private folders of one project, the owner. For example, a guest site, an admin app and an operations app each have their own domain and build, and all work on the same bookings. Available on Free and Paid. Guide: <https://docs.ohmyho.st/shared-backends>.

Projects stay separate unless the user asks for a share. Use a share when another app of the same workspace needs the data. Use [scoped database grants](../SKILL.md#scoped-database-data-grants) for a service outside ohmyho.st.

## Rules that decide the design

- Both projects are in the same workspace and region. Dev shares with Dev and Prod with Prod. A Dev share is refused while the owner's Dev app works on Prod data.
- Everything not named stays closed: tables, columns, operations, folders. `replace` and `delete` of files are never implied.
- Only the owner project changes the schema. Run migrations there.
- A share is a right of an app. It signs nobody in. Each app keeps its own users.
- An app cannot pass on what was shared with it.
- One share allows `insert` or `update` on a table, not both: an insert that meets an existing row could read past the limits of the share. If the app needs both, make two shares of the table with different aliases, one for each.
- A table with row-level security cannot be shared, also not through a view or a partition. Turning row-level security on later closes the table for every share. Use a table without it, or let the owner app answer through its own API.

## Who is the user?

| `subject_source`  | Meaning                                              | Allowed limits                                  |
| ----------------- | ---------------------------------------------------- | ----------------------------------------------- |
| `none`            | The app acts for itself                              | Tables, columns, `row_filter_sql`, folders      |
| `consumer_app`    | The app checks its own users; the owner has no proof | The same. The app must filter per person itself |
| `shared_identity` | ohmyho.st checks a linked account                    | Also `row_rule`, `{subject}` folders and roles  |

Never describe `consumer_app` as a login. For an app that shows people their own records, choose `shared_identity`, or check every record in the app's server code. `shared_identity` needs Omh Native Auth in both projects. Omh Native Auth is open to selected projects only; if it is refused, say so and use one of the other two sources.

## Set it up

1. Read what exists with `shared_backend_list` (`direction` is `provided` or `consumed`).
2. Propose with `shared_backend_create` on the owner project. This opens nothing yet:

```json
{
  "consumer_project_id": "01...",
  "alias": "rental",
  "subject_source": "none",
  "database": {
    "tables": [
      {
        "schema": "public",
        "table": "units",
        "operations": ["select"],
        "columns": ["id", "name", "city"],
        "row_filter_sql": "published = true"
      }
    ]
  },
  "storage": { "prefixes": [{ "prefix": "units/", "operations": ["list", "get"] }] }
}
```

3. Show the user the app, the tables, columns, operations and folders. After their yes, read `revision` and `policy_digest` with `shared_backend_get` and call `shared_backend_approve` with `confirmed: true`. The answer must say `state: active`. `activating` means approved but still closed, for files as well: on 409 `shared_backend_refused` correct the table or column the detail names, then send the same approval again; on 503 just send it again. Approve several shares of one owner one after another.
4. Deploy the consumer app once. Only a deployment made after the share can use it; `consumer.connected` tells whether the live one can. A rollback to an older deployment closes the share for the app until it is deployed again. Do not let the app's health check depend on a share: it runs before the deployment is live.

The approval needs publishing rights in both projects. `shared_backend_update` replaces the rights and stops access until the next approval. `shared_backend_revoke` ends a share for good; either project can call it. `shared_backend_events` shows the history. The user can do all of this at <https://app.ohmyho.st/shared-backends>.

CLI: `ohmyhost shared-backends list|get|create|update|approve|revoke|events|people|roles-set|person-set|identity|identity-set`. The rights go into `--input`, for example `ohmyhost shared-backends create --project ULID --environment prod --consumer ULID --alias rental --input '{"storage":{"prefixes":[{"prefix":"units/","operations":["list","get"]}]}}' --json`.

## Use it in the consumer's server code

The three clients need `"@ohmyhost/customer-runtime": "npm:@amerged/ohmyhost-runtime@0.1.125"` or later. A static site has no server code and cannot use a share.

```ts
import { createSharedDatabaseClient } from "@ohmyhost/customer-runtime/shared-database";
import { createSharedStorageClient } from "@ohmyhost/customer-runtime/shared-storage";

const data = createSharedDatabaseClient(env.OHMYHOST_SHARED_DATABASE, "rental");
const { rows } = await data.query({
  request: null,
  text: "SELECT id, name FROM units WHERE city = $1",
  values: ["Berlin"],
});

const files = createSharedStorageClient(env.OHMYHOST_SHARED_STORAGE, "rental");
const { url } = await files.get({ request: null, key: "units/12/front.jpg" });
```

- Name a table without its schema. Each `query` or `transaction` is one transaction; there is no open connection and no batch call for files.
- `request` is required. Pass the user's incoming `Request` with `shared_identity`, and `null` when the app acts for itself. There is no way to name a user. A request without a session is refused.
- Upload from the server with `files.upload(...)`. For a browser upload, call `files.create(...)`, let the browser send the file to `url` with `requiredHeaders`, then call `files.complete(...)`.
- `shared_backend_unavailable`: no active share with this alias, or the live deployment is older than the share. `shared_backend_forbidden`: this user or operation is not allowed. Neither helps by repeating. `database_unavailable` can be repeated.
- The bindings do not exist in local development.

## Common user identity and roles

Off by default. The owner turns it on and defines role names with `shared_identity_set`, names the roles an app may see with `shared_backend_roles_set`, and gives roles to a person with `shared_backend_person_update`. `shared_backend_people_list` shows linked people by user ID, and `shared_identity_get` shows the setting.

A person links their account themselves: `linkSharedIdentity({ alias, callbackURL })` of the Native Auth browser client returns a `url` on the owner app, where they sign in and confirm. Accounts are never linked by email address. A new link has no role.

```ts
import { createSharedAuthServer } from "@ohmyhost/customer-runtime/shared-auth";

const shared = createSharedAuthServer(env.OHMYHOST_SHARED_AUTH, "rental");
const { subject, roles } = await shared.requireRole(request, ["rental_admin"]);
```

`subject` is the owner app's user ID, not the ID in this app. `row_rule: { "column": "guest_id" }` compares that column with it. Still check each record you answer with.

## Ending and changing

- An ended or changed share refuses the next call and undoes a write that has not been committed. A sign-out, a blocked person or a changed role does the same. A file URL already handed out still reads for up to 60 seconds. An upload URL lives up to 300 seconds, but that upload can no longer be completed, also not after the next approval; start it again under another key.
- Deleting the consumer keeps the owner's data. Deleting the owner is refused while shares are open; end them first with the user's consent.
- A migration that drops or retypes a shared column fails with `2BP01` or `0A000`. Update the share first. After a database reset, call `shared_backend_update` with the same rights once the tables exist, then approve.
- The owner pays for database and storage, the consumer for its own requests.
