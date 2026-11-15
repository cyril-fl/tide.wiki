# Notes

Markdown note-taking, a bit like Obsidian: notes filed in folders, linked together by their `#tags`.

Current version: **v0.95.0**.

## The parts

| Part | Role | Doc |
|---|---|---|
| `notes-go` | CLI, HTTP API and MCP server in Go, on PostgreSQL (Bun ORM) | [README](https://github.com/cyril-fl/notes/blob/develop/notes-go/README.md) |
| `notes-app` | Web app in Nuxt and Nuxt UI, serverless: the browser calls the API | [README](https://github.com/cyril-fl/notes/blob/develop/notes-app/README.md) |

The CLI, the API and the MCP server share the same business code: a rule (title, tags, trash...) applies the same way on all three sides.

The whole stack starts from the root of the repo with `make up` and stops with `make down`.

## Pages

- [Web app](Web-app): what the app does and how to use it
- [Titles and tags](Titles-and-tags): how a note gets its title, its tags and its links
- [Agents](Agents): entrusting your notes to an agent, what it can do and for which account
- [Theme](Theme): choosing a theme, adding one, the fonts
- [Data](Data): the database tables
- [Versions](Versions): what each version brought

Installation, the CLI commands, the API routes and the MCP server setup are in the READMEs, kept up to date with the code.
