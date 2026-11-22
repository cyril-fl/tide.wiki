# Agents (MCP)

In addition to the web app and the CLI, an account's notes can be entrusted to an **agent**: an
assistant like Claude, which searches, reads, writes and files the notes on demand, in natural language.
"Find my note about taxes", "file my November meeting notes in
Work/Meetings", "summarize my notes tagged `#recipe`".

It is the CLI's `tide mcp` command that makes this possible. MCP is the protocol through which an
agent discovers the tools it is given and calls them. Here, the tools are the notes.

## What an agent can do

| It can | Detail |
|---|---|
| Search | In the title and the content, with the matching line; recent notes; the notes of a tag |
| Read | A note's content, its path, its tags; a folder's content; the list of tags; a note's version history; its links, backlinks and notes with the same tags, and the account's broken links; images (which it sees) and attachments |
| Write | Create notes in markdown (its first heading becomes the title, its `#tags` its tags), rewrite a note or only a passage, a section or its title, add or remove tags on many notes at once, replace a text in every note (Ultra), attach a file, import markdown files |
| File | Create a folder, rename it, move a note or a folder, rename, merge or delete a tag, export to markdown; read and write the snippets and the smart folders (Advanced) |
| Delete | Move a note or a folder to the trash, see the trash, take an item out of it |

It goes through the same business code as the app and the CLI: a note it creates gets its title, its tags
and its links exactly like a hand-written note, and it is encrypted the same way.

What it cannot do: read the full graph (it sees its neighborhood note by note), touch
the plan, the settings and the accounts, create a tag alone, and empty the trash for good.

## For which account

The agent has no account and no password: it acts for the **account logged in on the machine where it
runs**, the one from `tide login`. Log in once, and the agent inherits it.

An agent that cannot log in where it runs (a container, a hosted agent) receives a token
through the `TIDE_SESSION` variable instead. `tide login --print-token`, run on a machine where
you can log in, creates a separate session and prints its token; `tide logout` with the same
variable cuts it off, without touching the machine's own. This token opens the whole account: keep it
like a password, in the secrets of the agent's platform, never in a shared or versioned
configuration file.

Three things to know before using it:

- **The agent has all the rights of the account**, including that of moving a whole folder to the
  trash. Read-only exists only for the MCP over HTTP, with a read-only API token or OAuth connection: the
  writing tools are then not offered. There is no account reserved for agents.
- **Renaming or deleting a tag rewrites the text of the notes** that carry it, as from the app; each
  changed note keeps its previous text in its history.
- **The server asks no confirmation.** Each tool tells the client whether it only reads or deletes and
  overwrites, so the client can ask before acting; one that has each action validated is the right way to start, and a backup before a big reorganization remains useful.

Nothing is lost for all that: a deletion goes through the trash, and a rewritten note keeps its
previous text in its history. But the trash empties itself once the account's retention period has passed.

## Setting up

The agent does not run in the app: it is an MCP client (Claude Code, Claude Desktop...) that launches
`tide mcp` on a machine that reaches the server — in practice the computer from which the CLI is already used: it is a
client of the API, like the CLI.

The setup, the declaration with the client and the detail of the twenty-four tools are in
[MCP.md](https://github.com/cyril-fl/tide/blob/develop/MCP.md), kept up to date with the code.

## Reaching it from Claude on the web

For a client that cannot launch `tide mcp` itself (Claude on the web or phone), the server exposes the MCP
over HTTPS through a tunnel. Tested with Claude on 2026-11-15:

- **Tailscale Funnel must be on port 443.** Claude does not reach another port (8443 was tried and fails).
- **To try it, run the funnel in the foreground** (without `--bg`): it closes with `Ctrl+C`, so nothing stays
  open to the internet after the test.
- **If port 8081 is already taken** on the machine, the server container does not start (`address already in
  use`). Set `TIDE_MCP_LISTEN` in `.env` to another local address and point the tunnel at it.

The exact commands are in [MCP.md](https://github.com/cyril-fl/tide/blob/develop/MCP.md).
