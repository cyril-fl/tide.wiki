# Tide

Tide is a self-hosted markdown note-taking app, a bit like Obsidian. Notes live in folders and connect through their `[[links]]` and `#tags`. A Go server on PostgreSQL keeps them, encrypted, and serves three ways to use them: a web app, a command-line tool and an MCP server for AI agents.

Current version: **v2.5.0**.

![A note in the Tide web app](images/app-note.png)

## Three ways in

All three talk to the same API, which holds the business rules: a title, a tag or a trashed note behaves the same whichever you use.

| | What it is | Use it to | Start with |
|---|---|---|---|
| **Web app** | A Nuxt app in the browser, made to work on a phone and a tablet too | Write, organize, browse the graph, manage the account | [Web app](Web-app), [Editor](Editor) |
| **CLI** (`tide`) | A terminal client of the API, with every reading command in `--json` | Script, batch-edit, import and export, browse in the terminal | [CLI](CLI) |
| **MCP** (`tide mcp`) | A server that gives an agent (Claude, Codex…) 26 tools on your notes | Let an assistant search, read, tag and file your notes | [Agents](Agents) |

## Where to start

| You want to | Read |
|---|---|
| Try it on your machine, or host it | [Installation](Installation) |
| Understand how a note gets its title, tags and links | [Titles and tags](Titles-and-tags) |
| Use the editor to its full extent | [Editor](Editor) |
| Go back to an old text, or merge a copy of a note | [History and merge](History-and-merge) |
| Know what each plan unlocks | [Plans](Plans) |
| Run a server for several accounts | [Administration](Administration) |
| Call the API or work on the code | [API](API), [Architecture](Architecture), [Contributing](Contributing) |

## All the pages

**Using Tide**

- [Web app](Web-app): sidebar, palette, folders, tags, tabs, trash, phone
- [Editor](Editor): markdown, links, images, diagrams, formulas, snippets, source mode
- [History and merge](History-and-merge): versions, restoring, copies, merging, conflicts
- [Graph](Graph): the map of notes and tags
- [Titles and tags](Titles-and-tags): the rules that turn a text into a title, tags and links
- [Settings](Settings): appearance, content, import and export, storage
- [Plans](Plans): Light, Normal and Advanced
- [Theme](Theme): the themes, and how to add one

**Terminal and agents**

- [CLI](CLI): install, log in, the commands
- [Agents](Agents): the MCP server, for which account, how to connect a client

**Hosting and development**

- [Installation](Installation): local and production
- [Administration](Administration): accounts, admin screen, server settings, encryption, backup
- [API](API): sessions, tokens, routes
- [Architecture](Architecture): how the code is laid out
- [Contributing](Contributing): run, test, and add a command, a setting or a theme
- [Data](Data): the database tables
- [Versions](Versions): what each version brought
