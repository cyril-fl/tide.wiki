# Tide

Markdown note-taking, a bit like Obsidian: notes filed in folders, linked together by their `#tags`.

Current version: **v1.25.0**.

## The parts

| Part | Role | Doc |
|---|---|---|
| `tide-server` | The HTTP API and the admin's commands, in Go, on PostgreSQL (Bun ORM); files in Silo (S3) | [README](https://github.com/cyril-fl/tide/blob/develop/README.md), [reference](https://github.com/cyril-fl/tide/blob/develop/docs/reference.md) |
| `tide` | The CLI and the MCP server for agents, clients of the API | [README](https://github.com/cyril-fl/tide/blob/develop/README.md), [MCP](https://github.com/cyril-fl/tide/blob/develop/MCP.md) |
| `web/` | Web app in Nuxt and Nuxt UI, serverless: the browser calls the API | [README](https://github.com/cyril-fl/tide/blob/develop/web/README.md) |

The CLI and the MCP server go through the API, which holds the business code: a rule (title, tags, trash...) applies the same way on every side.

The whole stack starts from the root of the repo with `make up` and stops with `make down`.

## Pages

- [Web app](Web-app): what the app does and how to use it
- [Titles and tags](Titles-and-tags): how a note gets its title, its tags and its links
- [Agents](Agents): entrusting your notes to an agent, what it can do and for which account
- [Theme](Theme): choosing a theme, adding one, the fonts
- [Data](Data): the database tables
- [Versions](Versions): what each version brought

Installation, the CLI commands, the API routes and the MCP server setup are in the READMEs, kept up to date with the code.
