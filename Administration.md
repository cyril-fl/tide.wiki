# Administration

For whoever runs a Tide server. Installing it is in [Installation](Installation).

## Accounts

Each note, folder and tag belongs to an account, and an account never sees those of the others.

The **first account** in the database is the admin. Only it invites, lists and deletes the others, from Settings > Users. It is created in one of three ways:

- on an empty database, the app leads straight to the account creation page;
- if `TIDE_HOST_NAME` and `TIDE_HOST_PASSWORD` are set in the `.env`, Tide creates it at startup (then empty those two lines);
- `tide-server user add <name>` works in every case.

After that, the `add_user_mode` [server setting](#server-settings) decides who can create an account:

| Mode | Behavior |
|---|---|
| `invitation` (default) | The admin creates an invitation link in the settings and sends it. It works once and expires after 7 days. The invitee chooses their own name and password. Without an invitation, the account creation page is closed. |
| `public` | Anyone who can reach the app can create an account. Reserve it for a trusted network (Tailscale), since nothing limits the number of creations beyond a growing delay per address. |

### Admin commands

They belong to `tide-server` and run on the server, in the container (`-i` alone with `--password-stdin`):

```sh
docker exec -it tide-api /tide-server user add cyril              # asks for the password twice (8 characters at least)
docker exec -it tide-api /tide-server user reset-password cyril   # forgotten password: new password, all devices logged out
docker exec -it tide-api /tide-server user list                   # plan, status, notes, storage, last activity (--json)
docker exec -it tide-api /tide-server user plan cyril ultra       # base, pro or ultra
docker exec -it tide-api /tide-server user disable cyril          # no login, sessions and tokens refused, data kept; enable gives it back
docker exec -it tide-api /tide-server user sessions cyril         # its live sessions and tokens (--json)
docker exec -it tide-api /tide-server user revoke cyril           # every device logs in again
docker exec -it tide-api /tide-server user purge cyril            # empties the account after typing its name; the account stays
docker exec -it tide-api /tide-server user delete cyril           # deletes it for good after typing its name; not the last admin
docker exec -it tide-api /tide-server rotate-secret               # re-encrypts the accounts' keys with a new TIDE_SECRET
```

Make a backup before `purge` or `delete`.

- `--password-stdin` reads the password from standard input, for `user add` and `user reset-password`.
- The admin flag is set on the first account created in an empty database. To move it or add one, touch the database: `UPDATE users SET admin = true WHERE name = '<name>'`.
- Deleting an account permanently erases its notes, folders, tags and images. In the web app an admin cannot delete their own account from Settings > Users; each account can delete itself from its Account page. The last admin is never deleted.
- `tide account purge` empties the logged-in account (notes, folders, tags, images, snippets, saved searches), after typing its name. The account and its settings stay.

## The admin screen

`tide-server admin` is a terminal screen for all of this, readable on 60 columns (`docker exec -it tide-api /tide-server admin`, `make admin` on the development stack). Five tabs (`←→` or `1` to `5`, `q` to quit); a destructive action asks first.

| Tab | Shows | Does |
|---|---|---|
| **Status** | `api`, `mcp`, `web`, `postgres`, `silo`: state, version, address, ping, and why one fails | Restart the API or the MCP, turn the MCP or the web app on and off |
| **Accounts** | Each account's plan, status, notes, storage and activity; sortable and filterable | Add, change the plan, reset the password, disable, revoke one session or all, purge, delete |
| **Storage** | Database, files (and those no note cites), trash | Run the cleanup now |
| **Settings** | The server settings | Change one, rotate the secret |
| **Activity** | The journal of what each account did | Filter by period, account, action or client |

The same from a plain shell:

```sh
tide-server status                                      # the parts, the storage and the accounts (--json)
tide-server restart api                                 # or mcp, in the running process
tide-server cleanup                                     # the hourly round, now
tide-server activity cyril --period 90d --kind delete   # the journal (7d by default, --limit, --json)
```

The **activity journal** keeps who did what, when, on which item and from which client (app, CLI, MCP, API). Titles in it are encrypted with the account's key, and it lasts as long as the account. Only the server's admin reads it, from these commands.

## Server settings

Five settings live in the database and apply to a running server without a restart:

| Setting | Values |
|---|---|
| `mcp_enabled` | Serves the MCP over HTTP or not |
| `web_enabled` | Serves the web app or not; the API stays |
| `add_user_mode` | `invitation`, `public` |
| `cli_token_lifetime` | `7d`, `30d`, `90d`, `1y`, `never` |
| `inactive_accounts` | `never` (default), `90d`, `180d`, `1y`, `2y` |

```sh
tide-server settings
tide-server settings set mcp_enabled false
```

The first start stores the flags and variables of `serve` as their initial values; after that the database decides.

> **`inactive_accounts` deletes data.** Past that time without a login, a request, a token use or an action, the hourly cleanup erases the account and everything in it, with no notice. Admins are never deleted.

## Encryption

The text and titles of notes, the names of folders, the tags, the snippets, the skills and the names of images are encrypted in the database, and the images in Silo (AES-256-GCM). Each account has its own key, drawn at random at its first login and stored in `users.data_key`, itself encrypted by the server secret `TIDE_SECRET`. A stolen database, backup or disk stays unreadable without this secret. A compromised server, on the other hand, holds it: encryption does not protect against that.

- Generate the key with `openssl rand -base64 32`, and use the same one wherever the server runs.
- **Keep a copy of the key in a password manager, never in a backup.** If you lose it, the notes become unreadable, even with a backup.
- A forgotten password loses nothing: the admin resets it in Settings > Users (or `tide-server user reset-password`, the only recourse for their own account), since the keys do not depend on the password.
- `tide export` outputs clear text.
- Not encrypted: the dates and the tree (which item is in which folder). To find a tag, a folder or a note by name and keep names unique, the database keeps an HMAC fingerprint of the lowercase name.

### Changing the secret

1. `make backup`.
2. Put the new secret in `TIDE_SECRET`.
3. Run `TIDE_OLD_SECRET=<old> tide-server rotate-secret` (in the container: `docker exec -e TIDE_OLD_SECRET=<old> -e TIDE_SECRET=<new> tide-api /tide-server rotate-secret`). Only the accounts' keys are re-encrypted, not the notes.
4. Put the new secret in the server's environment and restart. A second pass does nothing.

## Security

Every request must come from a logged-in account. Keep the API on `127.0.0.1` behind Tailscale or an HTTPS proxy: the password and the cookie must never travel in clear. The session cookie requires HTTPS, which the proxy provides.

- A request whose `Origin` header differs from `WEB_ORIGIN` is refused (403). Without it, no web page can call the API. The `SameSite=Strict` cookie adds protection against other sites.
- A request without `Origin` (`curl`, scripts) is accepted if it carries a session or a token.
- The `Host` header must be `localhost`, `127.0.0.1`, `[::1]` or the host of `WEB_ORIGIN`, which blocks DNS rebinding.
- After consecutive wrong passwords, the login answers 429 with a growing delay (nothing up to 3 failures, then 30 s, 1 min, 5 min, 15 min, and 1 h from 8). The counts are kept in the database, so a restart forgets none.
- The MCP address only serves `/mcp` and its OAuth sign-in, a token or a sign-in required, so a tunnel can open it to the Internet while the rest stays private ([Agents](Agents)).
- Behind a proxy on `127.0.0.1`, the server takes each device's address from `X-Forwarded-For`, so the delay only blocks the faulty device.

## Cleanups

The server purges every hour: the notes and folders past the trash's retention, the files no note cites (and their thumbnails), the expired invitations, sessions and tokens, and the inactive accounts when that [setting](#server-settings) is on.

## Monitoring

`tide-server status` and the [admin screen](#the-admin-screen) show what runs. `GET /api/version` (the admin sees it in Settings > General) gives the running version, to spot a deployment that is behind. The Docker logs of the server are its log.

## Back up

See [Installation](Installation#back-up-and-restore).
