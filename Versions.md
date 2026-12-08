# Versions

The plans were named Standard, Advanced and Ultra until v1.45.0; they are now Light, Normal and Advanced ([Plans](Plans)). Entries below keep the names of their time.

The upgrade commands mentioned below (`sync-tags`, `sync-titles`, `sync-links`, `sync-entities`) were removed after v0.17.0: every database had been migrated.

## v2.5.0: skills as SKILL.md files (8 Dec 2026)

- Skills are exported and imported as `SKILL.md` files, their name and description read from the frontmatter. An imported snippet takes the name of its frontmatter.
- Snippets, skills and smart folders are each a paged list in Settings > Content, with one add button.
- Tokens, invitation links and new passwords can be copied over plain HTTP too.
- First published image since v2.3.0: it carries everything from v2.3.1 on.

## v2.4.0: one footer on every page (8 Dec 2026)

- Every page has the same footer: the path, one status tag in the middle (saved, saving, not saved, offline, slow network; an icon on a phone) and the page's tools. The offline badge no longer floats over the page.
- A note's footer folds the buttons it cannot hold into a **⋯** menu. On a phone the path is one folder button, with the parents, back and forward.
- On a phone the app stays clear of the notch, the rounded corners and the home bar. Icons show offline.
- Snippets and skills are written in one window with three editors under one toolbar, full screen, with the whole `SKILL.md` in source mode.

## v2.3.2, v2.3.1: toolbar overflow (8 Dec 2026)

- The editor tools that do not fit go into a **⋯** menu instead of a scrolled toolbar.
- The size menu of an image shows again, and the phone's sidebar drawer opens without an accessibility warning.

## v2.3.0: selection with a finger, table handles (7 Dec 2026)

- On a touch screen, a long press opens a row's menu, moving on drags the row into a folder, and holding longer enters a selection mode with checkboxes.
- A right-click on a selected item moves, exports or deletes the whole selection; the footer keeps only the count.
- Tables get a handle on each column and row (insert, delete, drag), a corner trash and a size grid in the toolbar.

## v2.2.6, v2.2.5, v2.2.4: images on tiles, source mode shortcut (6 Dec 2026)

- A note's tile shows its images, shrunk by the server (`/api/files/<id>?w=256`).
- **⌘⇧E** switches between the editor and the source mode. The selection square also starts from the blank part of a row.
- A PDF cited as an image shows as a link where the browser cannot draw it.
- Developers: a plain `go test` on a database package is refused, use `make test`.

## v2.2.3, v2.2.2, v2.2.1, v2.2.0: your data, your account (6 Dec 2026)

- The Account page exports the account's data (`account.json`) and deletes the account, with its password.
- New server setting `inactive_accounts` (`never` by default): deletes accounts unused for 90 days to 2 years.
- Admin: `tide-server user delete`, `purge` and `sessions`, with the same actions on the account's sheet.
- The sidebar's tags get a reset button.
- Fixes: an account with agent skills can log in again.

## v2.1.0: open notes in the sidebar (6 Dec 2026)

- An **Open** section lists the tabs of the editor's panels (Advanced), first by default; a **New note** button sits under the graph (Normal).
- The avatar menu leads from the notes to the settings' sections and back.
- `tide trash empty [<uuid>]` deletes the trash for good. The CLI takes the colors of the Notes theme.
- The admin's accounts list shows and sorts each account's storage.
- Fixes: a right-click on a link opens its menu again; a long press on a graph square works on touch screens.

## v2.0.7, v2.0.6, v2.0.5, v2.0.4, v2.0.3, v2.0.2: context menus (3 to 6 Dec 2026)

- Each list view has one context menu: the item's under the pointer, else the view's. Long presses and right-clicks no longer stack menus or open the note under them.
- The skills shipped with Tide are the help of its MCP tools.
- A tile follows the text typed in the list preview.

## v2.0.1, v2.0.0: agent skills and server administration (2 Dec 2026)

- **Update the CLI**: `go install github.com/cyril-fl/tide/v2/cmd/tide@latest` (the module path now ends in `/v2`; v2.0.0 could not be installed this way).
- **Breaking for scripts and agents**: the CLI prints JSON, never YAML, and every write takes `--json`; lists give 50 items by default; `--max-chars` is now `--truncate`; search filters are renamed (`--tag-any`, `--tag-not`, `--text-not`, `--folder-not`, `--edited-before`); `search --duplicates` is now `show duplicates`; `show tag` alone lists the tags. The MCP and the API name the filters alike.
- Agent skills: Tide serves its own over MCP, and an Advanced account keeps its own, from the settings, the CLI or the MCP.
- Server administration: `tide-server admin`, `status`, `settings`, `restart`, `cleanup`, `activity`, `user list`/`plan`/`disable`/`enable`/`revoke`, and an activity journal. `TIDE_ADD_USER_MODE` and `TIDE_CLI_TOKEN_LIFETIME` are now initial values: the server settings in the database decide.
- Offline: what you read stays readable, pinned and recent notes are loaded ahead, and a text not sent survives a reload.

## v1.48.1, v1.48.0: the note's footer (2 Dec 2026)

- The footer gathers the copy actions in a **Versions** menu (with the history on a phone) and gains a pin button.
- A `tide-server` command run while the server is busy no longer fails on a deadlock.

## v1.47.4, v1.47.3, v1.47.2, v1.47.1, v1.47.0: where a note opens (1 and 2 Dec 2026)

- A note's menu says where it opens: in the editor, on the left or on the right (top or bottom on a phone). "Open beside" is gone.
- One right-click menu per note or folder, with a **Copy** submenu, and a menu on a folder's empty space.
- Grid tiles draw tables, code, callouts and formulas, and hide comments.
- Lists keep their scroll position when you come back; the sidebar drawer stays open while you pick tags.

## v1.46.1: development fix (30 Nov 2026)

- Developers: the development server no longer reloads the page the first time the source mode or a diagram is used.

## v1.46.0: tide login through the web app (30 Nov 2026)

- `tide login` works like `gh auth login`: it prints a code and the page where your account allows it (`/device` of the web app, opened in the browser when there is one), then keeps a token. **Breaking for the CLI**: it no longer asks a password, and `--print-token` is gone; an agent that cannot log in where it runs takes an **API token** made in the web app's settings, through `TIDE_SESSION`. Update the server before the CLI.
- The `/device` page takes the code in eight boxes (`XXXX-XXXX`); a pasted code fills them all. Wrong codes in a row make the next try wait longer.
- Two kinds of token: the **API token** of a script or an agent (`notes_…`) and the **CLI token** of a `tide login` (`tide_cli_…`), marked "CLI" in Settings > Applications. The CLI token acts as the account, but cannot change the password nor reach the admin's panel.
- New server variable `TIDE_CLI_TOKEN_LIFETIME` (`tide-server serve --cli-token-lifetime`): `7d`, `30d`, `90d`, `1y` or `never`, `90d` by default.
- `tide logout` keeps the server: `tide login` alone logs in again to it.
- The graph labels only the tags of the hovered square or the open note; in Advanced, the main tags stay labeled at rest, with a switch **Show all tags** in Settings > Appearance.

## v1.45.2: formatted tile previews (30 Nov 2026)

- A note's tile shows its start formatted, title included, as in Apple Notes: headings, lists, tasks, marks and `[[links]]`.

## v1.45.1: links on touch screens (30 Nov 2026)

- A `[[Note#Heading]]` opened beside scrolls its panel to the heading.
- A long press on a `[[link]]` on iPhone and iPad opens its menu, not Safari's text selection and link preview.

## v1.45.0: plans by use, theme preview (30 Nov 2026)

- Hovering or arrowing over a theme in the ⌘K palette shows it on the whole app; **Enter** keeps it, **Escape** puts the account's theme back.
- The plans follow the use and are named **Light**, **Normal** and **Advanced** (ids `base`, `pro`, `ultra` unchanged): the `/` menu, tables, callouts and right-click are in Light; tabs, hidden folders and tile previews in Normal; list preview, broken links, stored files and panels in Advanced. See [Plans](Plans).
- A merge or a rebase mentions the history only on plans that show it.
- `tide` alone in a terminal welcomes with the account, its last changed notes and the commands to start with; the CLI help is shorter and colored in a terminal.

## v1.44.4, v1.44.3: the Notes theme (29 Nov 2026)

- The Notes theme's greys are warm, from the silent black `#33332f` as the dark background, no longer tinted blue; its dark error red is lightened to keep WCAG AA on them.
- Its dark accent is the citrusy olive `#d2e3b5`, greener than the yellowish olive it replaces.

## v1.44.2, v1.44.1: selection beside the preview (29 Nov 2026)

- The lasso keeps the rows it covered once they scroll out of sight, and follows the list when it scrolls while dragging.
- In a list beside the preview, a plain click on a note empties the selection, the note shown is not lit while a selection is made, and a ⇧-click range starts from the note shown.

## v1.44.0: live changes (29 Nov 2026)

- What an agent (MCP), the CLI or another device changes shows at once in the open web app. A stream of the account's changes (`GET /api/events`, server-sent events) makes the lists, the sidebar and the search read again; the open note follows when nothing typed waits, or a banner offers to merge. The reverse proxy must not buffer that route.
- A lost session, a login or a signup empties the browser's caches; deleting the data or an import refreshes an open preview.

## v1.43.2, v1.43.1, v1.43.0: foldable blocks, the MCP pins and locks (29 Nov 2026)

- A foldable block (Apple Notes style) and Obsidian's foldable callouts, offered by `[!` at the start of a line; the `/` menu offers headings down to level 6. Callouts read as in Obsidian (listed by their name, chevron in the margin, a foldable callout without a title folds to its label alone).
- Task lists (`- [ ]`, `- [x]`) show in the read-only preview beside a list and in embedded notes.
- The MCP pins, locks and restores like the CLI: `create_item` takes `pin` and `lock`, `edit_note` takes `pin`, `lock` and `restore_version`.
- `tide show tag` takes `--prefix` and `--min-notes` for `--list` and `--similar`, `--limit` and `--offset` for a tag's notes; `tide search` takes `--offset`.
- The `--json` outputs of the CLI are a contract held by a test: fields are only added, a list stays an array.
- A pinned note shows a pin on its card and row; the menu of a note locks or unlocks it.
- Fix: an open note shows its text as a tag deleted or renamed left it, instead of writing the old one back at the next edit.

## v1.42.0, v1.41.0: the graph as squares (29 Nov 2026)

- The graph is a grid of shaded squares with a legend and zoom steps; its lines on hover are chosen in Settings > Appearance, an Advanced feature. See [Graph](Graph).
- The squares are easier to hover and tap: the pointer reaches the nearest square from the space around it (10 px with a mouse, 16 px with a finger), and the hovered square holds against a near neighbor.
- On a phone, the list preview and the editor's panels stack cleanly; a file inserted while an image is selected goes after it instead of replacing it.

## v1.40.0, v1.39.0: Content and Applications sections (29 Nov 2026)

- The settings' Editor, Content and Smart folders sections become one **Content** section; the API tokens and the agents connected by OAuth move to their own **Applications** section.
- The account's name is edited in place, from a pencil, with save and cancel beside the field. On the settings and account pages, the avatar menu links back to the notes.

## v1.38.0, v1.37.0: one page frame and one list (29 Nov 2026)

- Folders, tags, searches and smart folders share one page frame and one list: each pane has its own bar and footer, the same rows, selection, move and shortcuts; the preview on a phone sits above the list.
- One menu in a folder's footer sorts and filters: each sort shows its way and its rank, a Type row goes to the next type at each click, Reset clears both.

## v1.36.0, v1.35.2, v1.35.1: offline and slow networks (29 Nov 2026)

- A service worker keeps the app's shell and the `/api/files` images, so the app opens offline.
- API calls time out after 10 s, a `GET` is tried once more, and an offline or slow-network badge replaces the toasts while offline.
- A failed save of a note is sent again when the network comes back or the page is visible again.

## v1.35.0, v1.34.0, v1.33.1, v1.33.0: list preview (25 to 26 Nov 2026)

- A folder, a tag, a search or a smart folder (Advanced, screens from 1024 px) gets a preview button: its notes in rows beside a read-only pane. A click shows the note there with its `#tags` (a `[[link]]` in it shows its note in turn), its padlock unlocks it to edit in place, a double click opens it in the editor, and the grid stays available beside the preview. The choice is kept on the device.
- The folder list has sortable column headers (name, created, modified); the list beside the preview resizes, its date columns hiding when it gets narrow.
- A right-click on a web link card or an image already selected opens its size menu again.

## v1.32.3, v1.32.2, v1.32.1, v1.32.0: panels (25 Nov 2026)

- The editor in panels (Advanced): up to four notes side by side, each panel with its own tabs: two below 1700 px (stacked on a phone or a tablet held upright), three up to 2500 px, four beyond. Drag a tab to another panel's bar to move it, or onto a panel's edge to open a new panel there; a panel goes with its last tab. Panels resize by their handles, their widths kept; a narrower window folds the panels that no longer fit into the last one.
- A smart folder dragged onto a group goes inside it, at the end. A smart folder that needs one tag and one of several others (`a AND (b OR c)`) keeps that rule when it is opened and saved again.
- Fix: the folders, tags, searches, graph, trash, account and settings pages show their title and buttons again.

## v1.31.0: smart folder tags (24 Nov 2026)

- A smart folder picks its tags in one input: each tag is flipped between with and without by a click, and a choice between all of the tags and at least one appears from two tags.

## v1.30.0: the CLI does everything the MCP does (24 Nov 2026)

- `tide show note` reads several notes in one request, `--max-chars` keeps the start of each; `tide show folder` shows the root, pages with `--limit` and `--offset` and adds each note's tags, length and preview; `tide show links <note>` lists its links, backlinks and the notes sharing its tags.
- `tide add/show file`, `add/show/remove snippet`, `add/show/edit/remove search` for the saved searches.
- `tide edit search` and the MCP's `save_search` keep a deleted tag's id instead of refusing it.

## v1.29.1, v1.29.0: the CLI catches up with the API (23 Nov 2026)

- `tide show note` gives tags, dates, the lock, and `--json`, `--history` and `--version`; `tide edit note --restore-version` brings a version back; `tide add note` takes `--pin` and `--lock`.
- `tide show links` lists broken links; `tide replace` replaces a text in every note with `--dry-run` and `--summary`; `--json` on every command that reads.

## v1.28.0: smart folder groups (23 Nov 2026)

- Smart folders can be grouped in the sidebar (a **+** menu adds a smart folder or a group, groups open and close). **Delete** or **Backspace** removes the selected notes in a folder and on a tag page. A big import no longer slows down while uploading.

## v1.27.0: the MCP works in batches (23 Nov 2026)

- `delete_item`, `move_item` and `restore_item` take several notes or folders, `delete_tag` and `rename_tag` several tags, in one call; `PATCH /api/tags` renames several tags to one name in a single transaction.

## v1.26.0: selecting with a square (22 Nov 2026)

- Select items with a dragged square on the empty space of a folder or a tag page; the notes of a tag page can be selected with ⌘-click or ⇧-click and exported or deleted from the footer.

## v1.25.3: no tag from a wiki link (22 Nov 2026)

- A `#word` inside a `[[link]]`, such as `[[#Heading]]`, no longer tags the note. A note already tagged this way loses that tag at its next save.

## v1.25.2: snippet shortcut label (22 Nov 2026)

- Settings > Content names the shortcut of a new note from a snippet **Option T**, the key the app answers to.

## v1.25.0: move from the right-click menu (22 Nov 2026)

- The right-click menu of a note or folder moves it to a folder picked in a searchable list; **⌘Z** brings it back.
- A note found in the ⌘K palette has that same menu, from its **…** button, a right-click or **→** once the text is typed.

## v1.24.0: tabs in both panels, selection in the footer (22 Nov 2026)

- Each panel of the split view has its tab bar (close, close others, close all, drag); a `[[link]]` of the second panel opens there, ⌘-click in the first one.
- In a folder, the selection's actions sit in the footer with a searchable **Move to…** list; **⌘A** selects every item.
- **⌘Z** takes back the last move or deletion, **⌘Y** (or ⌘⇧Z) does it again, outside a field or the editor.

## v1.23.1: server logs (22 Nov 2026)

- The server logs internal errors and slow or failing requests, with status and duration.

## v1.23.0: tag pages and note previews (22 Nov 2026)

- The sidebar's tags filter a tag page: a click includes a tag, a second excludes it, a third leaves it; the filter lives in the address.
- A tag page's header has a menu (export its notes, create a smart folder from its tags, rename or delete a single tag) and a **+** opening a new note with the included tags.
- Note tiles show the start of their text in folders, tags and smart folders; an Ultra setting of the Appearance section (on by default) turns it off.
- In a note, a click opens a web link, a card or an image; a right click or a long press opens its size menu.

## v1.22.1: fix (22 Nov 2026)

- A new note opened from a folder, the home page or the Alt+N shortcut no longer breaks the editor with a Vue error.

## v1.22.0: Ultra tabs (22 Nov 2026)

- A note opened replaces the tab of the one shown; **Open in a new tab** in a note's menu opens one of its own; one note open shows no bar.
- A tab's menu closes the other tabs, a button closes them all, and tabs are reordered by dragging.
- In the storage of the settings, a click on an image's row shows the image under it.

## v1.21.0: export a smart folder (22 Nov 2026)

- A smart folder can be exported from its menu, as a zip of the notes it finds.

## v1.20.0 to v1.20.0: no user-visible change in the web app

## v1.19.0: comments in notes (22 Nov 2026)

- `%%text%%` (as in Obsidian) or `<!--text-->`, inline or alone on their lines, is a comment: hidden in the editor as soon as typed, kept as written in the markdown, visible in the source mode. An HTML comment is no longer dropped when a note is saved.

## v1.18.5: graph fix (22 Nov 2026)

- The graph no longer fails when several new notes join the same node of the saved layout.

## v1.18.0: split view on every screen (18 Nov 2026)

- On a phone or a narrow tablet the note beside sits under the other; a right click or a long press on a `[[link]]` offers to open its note beside.

## v1.17.5: file upload progress (18 Nov 2026)

- An image or a file sent in a note shows its progress in a toast with a **Cancel** button; a send that moves no byte for 30 s stops with a message.

## v1.17.3: sort choices add up (18 Nov 2026)

- A folder's sort choices (name, date created, date modified, pinned) add up, the first turned on deciding first, each going ascending, descending then off; the neutral order by name is the default.

## v1.17.2: import progress (18 Nov 2026)

- The import shows how much it has sent, then that the server is creating the notes; **Cancel** stops the upload, and an upload that sends nothing for 30 s stops with a message.

## v1.17.1: plan table on a phone (18 Nov 2026)

- The plan comparison of the settings fits an iPhone and scrolls sideways when too wide.

## v1.17.0: sort a folder (18 Nov 2026)

- A folder sorts by name, date created or date modified from a menu in its header, like the Finder; folders first, then notes, pinned ones at the head of each. The choice is stored on the account.

## v1.3.3: no overwritten snippets (17 Nov 2026)

- The web app no longer overwrites snippets or smart folders saved meanwhile by an agent: it redoes the change once on a conflict and tells you if it still fails.

## v1.1.0 to v1.18.4: agents and CLI (16 to 18 Nov 2026)

- Changes of the MCP server and the `tide` CLI for agents (batch tagging, previews, filters, dry runs, tag merging, similar tags, several notes created at once). See the READMEs and [Agents](Agents).
- v1.2.0: an import turns markdown links to an imported `.md` note into note links; an unresolved one shows among broken links.
- v1.0.1: tags are no longer read inside the text of a link nor in indented code blocks; an unclosed fence no longer hides the tags after it (v1.4.5).

## v1.0.0: Tide 1.0 (15 Nov 2026)

- The first stable version of the app formerly called Notes. Versions now follow semantic versioning: a breaking change of the API, the CLI or the data means a new major version.
- The notes theme gets its own palette and gray scale, the sidebar pins and tags take the accent color, and the smart folder dialog lays its criteria out like the settings.

## v0.104.0: Tide (15 Nov 2026)

- The app is called Tide: the `tide` command and the `tide-server` server.

## v0.103.0: update a fork (15 Nov 2026)

- A fork can update from its original like a rebase, conflicts asked in the same dialog.

## v0.102.0: unlinked mentions (15 Nov 2026)

- The related notes list the notes citing the title of the note as a whole word without a link, under **Unlinked mentions**.

## v0.101.0: safer replace in every note (15 Nov 2026)

- Replacing in every note no longer breaks links, backlinks, the graph or images, keeps the spaces of the texts typed, and accepts an empty replacement to remove a text everywhere.

## v0.100.0: MCP sign-in (15 Nov 2026)

- Tide is the OAuth authorization server of its MCP over HTTP: a client connects with the URL alone and signs in on a consent page (optionally read only). Each connection is listed and revoked with the API tokens on the Account page.
- The related notes list the forks of a note, and a fork the note it comes from. The smart folder dialog shows only the criteria in use and how many notes match before saving.

## v0.99.0: merge from the original (15 Nov 2026)

- A copy is merged from its original note, like a merge request: a dialog shows what the text becomes and offers to trash the copy; the **After a merge** setting (ask, trash the copy, keep it) can skip it.

## v0.98.0: undo a merge (15 Nov 2026)

- A fork's last merge can be undone: the original gets back its text, kept in its history.

## v0.95.0: merge a copy into its note (15 Nov 2026)

- The history lists the current text as its most recent version: any note, even one never edited or just imported, can therefore be copied into a new note.
- A copy made from the history remembers its original note: **Merge into the original note** brings its changes back into it line by line; lines changed on both sides open the **Conflicts** dialog (**Keep the copy**, **Keep the original**, **Both**), which can be cancelled with nothing saved. The original's old text stays in its history.
- The server alone says which plan gives which feature.

## v0.94.0: a better-ranked search (15 Nov 2026)

- A search lists first the notes whose title contains the text, then those with a section heading that contains it, then the most cited (backlinks from notes that are not deleted), the most recently modified, and finally by path. As fast as before at 50,000 notes.
- The plan is chosen in Settings > General, with the table of plans; the Advanced mode section disappears.

## v0.93.0: find and replace, API tokens (15 Nov 2026)

- **⌘F** in a note finds and replaces (occurrences highlighted, counter, replace one or all).
- From the ⌘K palette, **Replace in every note** (**Ultra** plan), after confirming the exact number of notes and occurrences; locked notes are left as they are, and each changed note keeps a version of its previous text.
- The server refuses the features of a plan that the account does not have (history, broken links, files, smart folders, replace in every note).
- Account page: API tokens, for a script or an agent, created with a name and a duration, shown only once, revocable.

## v0.92.0: faster broken links (14 Nov 2026)

- Broken links check the headings of `[[Note#Titre]]` from the notes index, without opening the notes.

## v0.91.0: the CLI becomes a client of the API (14 Nov 2026)

- The `notes` CLI and the MCP go through the server's API, with no direct access to the database; the administration commands are in the `notes-server` server binary. Details in the README.

## v0.90.0: faster lists, Ultra plan, sidebar à la carte (14 Nov 2026)

- A search, a saved search and a tag page open only the notes of the page shown; recent notes answer in 34 ms instead of 3.4 s; responses of 2 KB or more are compressed.
- New setting (Appearance): the number of notes with the same tags shown around a note, 20, 50 (default), 100 or all, the others being counted with links to their tags.
- The first display of the graph of a large account (more than 6,000 notes) starts from a sample of 3,000 notes.
- New **Ultra** plan, above Standard and Advanced (Settings > Advanced mode).
- Settings > Appearance > **Navigation**: the sidebar lists (favorites, pinned, recent, folders, smart folders, tags) are shown or hidden, and in the Advanced plan reordered by drag and drop; hiding folders is Ultra. The choice follows the account on every device.
- The tiles of a tag page show the dates of their notes, like a folder.
- A snippet can start from the text of an existing note ("From a note…" in its dialog, Settings > Editor).

## v0.89.3: fast search, links and import at 50,000 notes (14 Nov 2026)

- A search answers in 10 ms instead of 0.6 to 1.7 s, creating a note takes 20 ms, importing 1,000 notes takes 33 s instead of about 15 min, broken links take 0.6 s instead of 7 s. Each note keeps an index of its text chunks and of the headings its `[[links]]` expect; an upgraded database is indexed once at server startup.
- The `[[` menu queries the server as you type, without downloading the list of all the notes.

## v0.89.2: a lighter full graph (14 Nov 2026)

- The full graph answers in about 260 ms and 3.2 MB on 50,000 notes.

## v0.89.1: an account setting is no longer lost (14 Nov 2026)

- Fix: a modified account setting is no longer lost when a component is remounted.

## v0.89.0: lists read by pages (14 Nov 2026)

- A tag page, the search and the saved searches read their notes by pages and draw only the visible rows.

## v0.88.0: forgotten password (14 Nov 2026)

- An admin resets an account's password from Settings > Users: the new password is shown only once and the account's devices are logged out.

## v0.87.0: folders by pages (14 Nov 2026)

- A folder lists its items by pages, in a list that draws only the visible rows; opening it is faster.
- Settings > Data > Storage shows the number of notes and their size.
- **Import** is in the ⌘K palette.
- Going from one note to another keeps the panel's linked notes and graph until the new ones are read.
- Open sign-up: the same address waits longer and longer after each account created (after four, the server answers 429 with Retry-After).

## v0.86.0: a session token for a hosted agent (14 Nov 2026)

- An agent that cannot log in where it runs (a container, a hosted agent) receives its session through the `NOTES_SESSION` variable, which takes precedence over the session file. `notes login --print-token` creates a separate session and prints only its token. This token opens the whole account: it goes in no versioned configuration file. See [Agents](Agents).
- Fix: the sidebar no longer loads all the content of the folders to display the tree.
- Fix: choosing the language of a code block leaves the cursor in the editor.

## v0.85.0: the graph laid out by the server (14 Nov 2026)

- The server computes the graph layout and keeps it: every device sees the same graph, and a 50,000-note account displays in a few seconds the first time, in under a second afterwards.

## v0.84.0: an agent that also touches files and history (14 Nov 2026)

- An agent reads the version history of a note, its links, backlinks and the account's broken links, reads and attaches files, exports and imports notes, renames or deletes a tag. The tools are grouped by domain, to cost it less context.

## v0.83.0: a graph that holds 50,000 notes (14 Nov 2026)

- **Tags become points of the graph**, linked to their notes, instead of lines between notes that share them.
- The graph is drawn on a canvas: only what is on screen is drawn, titles appear according to the zoom, the hovered note and its neighbors come to the front.
- Its layout is kept: a new visit shows it at once, a change only repositions what changed.

## v0.82.2: open a note without loading the graph (14 Nov 2026)

- Fix: opening a note no longer downloads the whole graph, only its neighbors.

## v0.82.0: smart folders (13 Nov 2026)

- Saved searches become **smart folders**, created from the creation menu of the root and shown under the folders with their own icon, reordered by drag and drop.

## v0.81.0: saved searches, invitation links, server version (13 Nov 2026)

- Advanced mode: **saved searches**, virtual folders of the sidebar replayed at every opening (tags, dates, text, included or excluded folders).
- Settings > Users shows again the link of each pending invitation.
- Settings > General shows the server version to an admin.

## v0.80.0: entrust your notes to an agent (13 Nov 2026)

- An agent (Claude, Codex…) searches, reads, writes, files and trashes the notes of the account logged in to the CLI, through the `notes mcp` MCP server. See [Agents](Agents).

## v0.79.0: account creation from the app (13 Nov 2026)

- The login page offers **Create an account**: on an admin's invitation (single-use link, valid for 7 days) or freely if the server allows it. You choose your own name and password there.
- **Settings > Users** (admin account only): the list of the server's accounts (search, deletion after confirmation), and the pending invitations with their link to copy and a **Revoke**.

## v0.78.1: the source mode's multi-cursor on every system (13 Nov 2026)

- Fix: Ctrl+G (add the next cursor) works on Windows and Linux, not only on a Mac.

## v0.78.0: source mode in CodeMirror, sidebar lists in the settings (13 Nov 2026)

- The **source mode** becomes a CodeMirror editor: multi-cursor (Ctrl+G adds the next cursor, Ctrl+Shift+G removes it, Ctrl+D under Safari), and its own find and replace (Ctrl+F), styled like the app.
- **Settings > Appearance** chooses whether or not to show the **Favorites**, **Pinned** and **Recent** lists of the sidebar.
- The sidebar lists become sub-options of a **Navigation** row in the settings.

## v0.77.0: share and export a note from its menu (12 Nov 2026)

- A note's menu (right click, or its card's menu) offers **Share** and **Export**, in addition to its existing entries.
- Fix: a large import is written to disk instead of being kept in memory, so as to stop exhausting the server's memory.

## v0.76.7: unreadable image reported on the Account page (12 Nov 2026)

- Fix: an avatar that the browser cannot read is reported instead of failing silently.
- Fix: changing the language of a code block redraws it at once.
- A snippet's dialog has its source mode, and no longer explains by itself what a snippet is.

## v0.76.6: a formula keeping its escaped `$` (12 Nov 2026)

- Fix: a formula that contains an escaped `$` (`\$`) is no longer destroyed at the note's next save.

## v0.76.5: no more file listing without an index (12 Nov 2026)

- Fix: the web server no longer answers with the list of files of a directory that has no `index.html`.
- A snippet is now written in the note's own editor, in its dialog.

## v0.76.4: a file sent while leaving the note is no longer lost (12 Nov 2026)

- Fix: leaving a note while a file is being sent no longer loses it silently.

## v0.76.3: a broken attachment opens a tab instead of breaking the note (12 Nov 2026)

- Fix: clicking the link of a broken attachment opens a new tab with the error, instead of replacing the note with the API's error.

## v0.76.2: duplicating an old version keeps its tags (12 Nov 2026)

- Fix: making a new note from an old version keeps the tags of that version, not those of the current text.

## v0.76.1: importing a folder keeps its attachments (12 Nov 2026)

- Fix: importing a folder keeps the PDFs, audio and video files it contains, not only the notes and the images.

## v0.76.0: touch toolbar, the [[ menu suggests nearby notes (12 Nov 2026)

- On a touch screen, the editor toolbar gains **Undo** and **Redo** (where there is no Ctrl+Z), and a button to import an image or a file, from the camera on a phone.
- In advanced mode, typing `[[` first suggests the notes that share the most tags with the open note.
- Light, dark or system mode is chosen with three tabs with an icon, like the plan; below a phone's width, the tabs and a settings button keep only their icon, their text remaining readable by a screen reader.
- On a phone, the toolbar groups (headings, styles, blocks) each collapse into a single menu.
- A diagram or a formula being written is a single box, the code above and the drawing below; its error is shown in that same gray box rather than in place of the note.
- Fix: a code block with no language is colored only if the detection is sure, so as to stop mistaking `dd` for bash or a sentence for Kotlin.
- A callout's banner is on the same line as its label.

## v0.75.2: touch toolbar, code block language (10 Nov 2026)

- The editor toolbar gains, on a touch screen: **Select all** (where there is no Ctrl+A), a button to clear the note (once confirmed), and a code block button next to the quote.
- A menu above a code block chooses its language, Mermaid included, and turns a LaTeX block into a formula.
- Fix: turning a code block into a formula asks first, code already filled in, so that an empty block no longer disappears.
- Fix: a broken diagram or formula shows its error in a red box rather than as text of the note; while being written, the box is gray.
- Fix: on a narrow screen, a setting's row wraps instead of crushing its label into a vertical column.

## v0.75.1: copy and paste on a phone (10 Nov 2026)

- Fix: a long press in a note opens the phone's native copy-paste menu, no longer the app's right-click menu.
- Fix: the editor toolbar scrolls by itself on a narrow screen, no longer the whole note.
- Fix: no more useless focus mode button below the width where the sidebar is already a drawer.

## v0.75.0: settings save on an older database (10 Nov 2026)

- Fix: settings save again on a database made by an older version of Notes: the missing columns are added at server startup, with nothing to do.

## v0.74.0: Storage and Links loaded from another section (9 Nov 2026)

- Fix: in advanced mode, the **Storage** and **Links** sections of the settings load properly when you arrive from another section, not only when entering them directly.

## v0.73.0: multi-line formulas, diagrams in included notes (9 Nov 2026)

- A block formula is written on several lines in its box.
- A Mermaid diagram is also displayed in a note included by `![[Note]]`.
- The `/` menu inserts a formula or a diagram, next to headings, lists and callouts.
- The **Storage** section joins the **Data** section of the settings, next to export, import and the trash.

## v0.72.0: Mermaid diagrams and LaTeX formulas (9 Nov 2026)

- A `` ```mermaid `` code block is drawn as a diagram, its code staying visible while the cursor is in it.
- LaTeX formulas, `$inline$` and `$$block$$`, are drawn with KaTeX (loaded on demand); a click on a formula reopens its code to edit.

## v0.71.0: include only one section of a note (9 Nov 2026)

- `![[Note#Titre]]` includes only that section of the note, not the whole note.
- The tables and callouts of an included note are drawn, instead of staying as plain text.
- The settings comparison table now lists all the app's features, basic features included, with a **Data** group.

## v0.70.1: the Storage bar for everyone, the list in advanced mode (9 Nov 2026)

- The **Storage** section shows the usage bar by file type to every account; the detailed list of files, by pages of 20, remains reserved for advanced mode.

## v0.70.0: missing files in the Links section (9 Nov 2026)

- The settings' **Links** section also lists the files that a note cites but that the server no longer has.
- An ambiguous link (several notes with the same title) is seen directly in the note, not only in the settings.

## v0.69.0: the settings' Storage section (9 Nov 2026)

- New **Storage** section in the settings: the space used on the server and the number of files, by type (images, documents, sounds, videos) in advanced mode.

## v0.68.0: write an inclusion or a link cleanly (9 Nov 2026)

- Typing `![[` suggests the notes to include, as `[[` suggests the notes to link.
- An inclusion in the middle of a sentence is shown as a link, on a code block background; the included note's title is shown only once.
- Fix: a hand-typed `[[link]]` no longer keeps brackets around it once resolved.

## v0.67.0: attachments follow import and export (9 Nov 2026)

- Importing a folder or a zip turns into attachments the files that its notes cite as a link or as an `![[inclusion]]`.
- Fix: an exported Office document keeps the extension of its name (`.docx`…), not `.zip`.

## v0.66.0: attach a PDF, a zip, a sound or a video (9 Nov 2026)

- A note can cite a PDF, a zip, a sound or a video: the file is attached, cited as a link that downloads it.

## v0.65.0: include a note in another (9 Nov 2026)

- `![[Note]]` displays that note, read-only, under the link that designates it.

## v0.64.0: missing heading reported in Links (9 Nov 2026)

- The settings' **Links** section lists a `[[Note#Titre]]` whose target note does not have that heading.

## v0.63.0: link a heading of the note itself (9 Nov 2026)

- `[[#Titre]]` links a heading of the note itself; the click scrolls the note to it.
- In the history, **Compare**, **New note from this version** and **Restore** become icons with a tooltip.
- **New note from this version** creates a note next to it, with the text and tags of that version.

## v0.62.0: the backlink shows its line (9 Nov 2026)

- A backlink shows the line of the note that contains the link, like a search result.

## v0.61.0: broken and ambiguous links in the settings (9 Nov 2026)

- The settings list the broken and ambiguous links of all the notes; a pending link shows which of the two it is.

## v0.60.1: tests of the two-device conflict (9 Nov 2026)

- Nothing changes in use: an end-to-end test with two devices checks the line-by-line merge, and that a note locked elsewhere does offer to reload.

## v0.60.0: export a folder or a selection (9 Nov 2026)

- A folder, or a selection of notes and folders, exports on its own as a zip, with its subfolders and its images.

## v0.59.0: one version per writing session, without limit (9 Nov 2026)

- The history keeps one version per writing session (a 15-minute pause closes it), at least one per hour, and no longer discards versions beyond 50.
- Code blocks are colored according to their language for every account, it is no longer reserved for advanced mode.
- The account's **plan** (Standard or Advanced) is chosen in tabs, no longer a simple switch.

## v0.58.0: merge after a conflict (9 Nov 2026)

- After a conflict between devices, the two texts merge line by line; passages changed in both places are asked about in a dialog, one by one.
- A version of the history is compared with the note's current text.

## v0.57.0: link a heading of another note (9 Nov 2026)

- `[[Note#Titre]]` links a specific heading of a note and opens the note at that spot. Typing `#` after a note's name in the `[[` menu suggests its headings; the link follows that heading even if it is renamed, and the export writes it again as `[[Note#Titre]]`.

## v0.56.0: a conflict's text stays in the history (9 Nov 2026)

- After a conflict, **Reload** keeps the text you had typed in the note's history, no longer only in the clipboard.

## v0.55.7: the history no longer rereads in a loop (9 Nov 2026)

- Fix: the history panel rereads the versions only when a new one may exist, no longer every 30 seconds while writing.

## v0.55.6: the images of a restored old version (9 Nov 2026)

- Fix: the images that an old version cites are kept; restoring it after the trash delay no longer gives broken images.

## v0.55.5: the last words before the phone locks (8 Nov 2026)

- Fix: if the last words typed before the phone locks fail to be sent, they stay pending and are sent again once the connection or the server is back.
- Fix: inline code that ends a line no longer continues onto the next one after Enter, so that a ` ``` ` right after does make a code block.

## v0.55.4: restoring a version keeps the one it replaces (8 Nov 2026)

- Fix: restoring a version keeps in the history the text it replaces, even within the 5 minutes following the last version.

## v0.55.3: moving a note no longer blocks its editing (8 Nov 2026)

- Fix: moving a note from another device no longer touches its version; an editor left open on it keeps saving.

## v0.55.2: an interrupted import no longer leaves orphan files (8 Nov 2026)

- Fix: an import or an image upload cut by the phone removes the files already sent from storage.

## v0.55.1: large images on a slow connection (8 Nov 2026)

- Fix: a large image displays even on a slow connection, no longer cut after 30 seconds.

## v0.55.0: advanced mode, export that fails cleanly (8 Nov 2026)

- The **Pro mode** is now called the **advanced mode**: a denser interface, not a paid plan.
- Fix: an export that fails along the way is shown as failed, instead of being kept as a finished but broken zip.

## v0.54.2: image sizes (8 Nov 2026)

Groups versions v0.52.0 to v0.54.2.

- A click on an image in a note offers its size: **Original size**, **Small**, **Medium** or **Large**, which takes the full width of the note. The size is written in the markdown (`![image](… "small")`).
- The menu above an image or a link follows the note's scrolling and stays visible along a large image.
- An imported Obsidian vault keeps the width of its `![[image.png|300]]` images: up to 300 px they become small, up to 600 px medium, beyond that they keep their original size.
- Import accepts a folder **dropped** in the zone, with its tree, and no longer only chosen.
- Login: attempts sent at the same time also wait after wrong passwords.

## v0.51.0: version history, source mode for everyone (8 Nov 2026)

- Each note keeps its old versions: when its text changes, the old one is kept, at most once every 5 minutes (the last 50). The `note_versions` table is created at server startup.
- In Pro mode, the **history** is shown in the context panel, collapsible like the linked notes (on a phone, under the text): a click on a version displays it, **Restore this version** puts its text back in the note.
- The **source mode** is no longer reserved for Pro: the button at the bottom of the note shows its markdown as plain text for everyone.
- The panel's linked notes lose their "Show the graph" link, already offered by the mini-graph below.

## v0.50.0: reload after a conflict between devices (8 Nov 2026)

- When a note has changed on another device, the message offers **Reload**: your text is copied to the clipboard, then the note is reread as saved elsewhere. If the copy fails, nothing is reloaded.

## v0.49.0: images of an imported Obsidian vault (8 Nov 2026)

- An imported Obsidian vault keeps its images written `![[image.png]]`: the image is found by its name, wherever it is in the vault.
- The padlock of a locked note is also shown after its title in the search and on the Search page.

## v0.48.15: save checked when leaving the page (8 Nov 2026)

- Nothing changes in use: the scenarios where you leave a note after writing are now checked, including creating a new note and trashing an emptied note.

## v0.48.14: the padlock follows the note in navigation (8 Nov 2026)

- A locked note now shows its padlock in **Pinned**, **Recent** and the **Search** results, not only in its folder.

## v0.48.13: safer command-line editing (8 Nov 2026)

- Nothing changes in the web app.

## v0.48.12: the last keystrokes of a large note checked (8 Nov 2026)

- Nothing changes in use: sending the last words of a note over 64 KB when the app goes to the background is now checked.

## v0.48.11: deleted folder, clear message (8 Nov 2026)

- Creating or moving a note or a folder into a folder already in the trash is refused with an explanation in French, instead of letting the item leave with that deleted folder.

## v0.48.10: nothing gets created in the trash (8 Nov 2026)

- A note or a folder can no longer be created in a folder already in the trash: it is no longer lost with its parent.

## v0.48.9: locking the phone after writing (8 Nov 2026)

- Nothing changes in use: saving the last words right before the iPhone locks is now checked.

## v0.48.8: note size limit explained (8 Nov 2026)

- A note that is too long now shows "This note is too long (10 MB at most)" in French, instead of a technical message.

## v0.48.7: import limit explained (8 Nov 2026)

- An import that is too large gives its explanation in the account's language: 200 MB at most, or 400 MB once the zip is unpacked.

## v0.48.6: large photos from the phone (8 Nov 2026)

- A large photo sent from the phone no longer fails after 30 seconds.

## v0.48.5: a note shows only once in the sidebar (8 Nov 2026)

- A pinned note is no longer repeated in **Recent**: it appears only once, and its open state lights up only at that place.

## v0.48.4: safer navigation in the graph (8 Nov 2026)

- From a note or its context panel, **Show the graph** opens the full graph on that note. Its path remains visible at the bottom to go back to its folder.
- Leaving a note of the mini-graph while its card is closing no longer causes an error.

## v0.48.3: a folder that contains a zip imports (8 Nov 2026)

- A folder chosen with **Pick a folder** that contains a zip (`attachments/backup.zip` in a vault) no longer grays out the **Import** button: the zip is left out of the list, as the server would have ignored it, and the folder's notes and images import.

## v0.48.2: Finder zips import cleanly (8 Nov 2026)

- A zip made with "Compress" in the Finder imports without its hidden `__MACOSX` folder: it no longer creates an empty `__MACOSX` folder, and a second Finder zip imported in the same place is no longer refused because of it.

## v0.48.1: two files with the same name at import (8 Nov 2026)

- Two files with the same name added one by one to the import (two `README.md` from different folders) no longer give a single note without warning: the dialog shows "Two files are named README.md: remove one or import their folders." and the **Import** button stays grayed out. With **Pick a folder**, their paths differ and everything imports.

## v0.48.0: the padlock in the folder, the Pro mode comparison (8 Nov 2026)

- A locked note is visible in its folder: a small padlock on its grid card, and next to its title in a list.
- **Settings > Pro mode** compares Standard and Pro in a table, feature by feature (Display, Editing, Navigation), with the current mode marked. Locking a note appears there, included in both.

## v0.47.1: a note left open no longer overwrites the other device (8 Nov 2026)

- A note left open on one device (the tablet since the morning) no longer erases what has since been written on another (the phone): the server refuses its text, and the app shows "This note changed on another device: copy your text then reload the page, it is no longer saved." It then saves nothing more: copy what you had just typed, reload, then paste it back.

## v0.47.0: lock a note read-only (8 Nov 2026)

- The **padlock** at the bottom of a note locks it read-only: the editor and the source mode only read, and the server refuses any change to its text until it is unlocked. For every account, without Pro mode.

## v0.46.0: import .md files or a folder (8 Nov 2026)

- **Settings > Data > Import** opens a dialog: the destination folder, then a zip as before, or `.md` files and their images dropped or chosen, or a whole folder (**Pick a folder**), whose subfolders become folders. No more need to zip your notes before importing them.

## v0.45.1: tables and callouts kept without Pro mode (8 Nov 2026)

- Without Pro mode, editing a note no longer damages its tables and callouts (`> [!note]` stayed written `> \[!note\]`): those written with the CLI, imported or created in Pro mode are displayed and kept for everyone. Only their insertion (`/` menu, table bar) remains reserved for Pro mode.

## v0.45.0: rename the note from the palette (8 Nov 2026)

- Pro mode: the **⌘K** palette offers **Rename** for the displayed note. The new name is written in its first heading, or in a heading added at the top if it has none, and the editor like the source mode shows it at once.

## v0.44.2: source mode without outline or counter (8 Nov 2026)

- Pro mode: in source mode, the context panel's outline and the word counter are no longer displayed (they stayed frozen on the previous text).
- An end-to-end test (duplicate folder refused) no longer reads the notification's message twice.

## v0.44.1: context panel tests (8 Nov 2026)

- Nothing changes in use: the Pro mode context panel (outline, linked notes and backlinks, mini-graph, focus mode) is now checked by an end-to-end test.

## v0.44.0: source mode (8 Nov 2026)

- In Pro mode, the **Source mode** button at the bottom of a note (next to the focus mode) shows its markdown as plain text. What you type there is saved as in the editor, and the editor restarts from that text when you press the button again.
- In Safari, the `/` menu's arrows keep focus in the menu: a key no longer sends you back into the text.

## v0.43.0: extended ⌘K palette (8 Nov 2026)

- In Pro mode, the **⌘K** palette offers **Move to…** for the displayed note or folder (you search for the destination folder by its path), **Rename** for the displayed folder or tag, and **Change theme**, the current theme checked. A note is still renamed by its first line.
- A second `/` typed in the `/` menu is written (`//`) and closes the menu.

## v0.42.1: / menu from the keyboard (8 Nov 2026)

- In the `/` menu, **Backspace** erases the `/` and closes the menu, as in the text.
- A second `/` typed in the menu is written (`//`) and closes the menu.
- The arrows keep focus in the menu under Safari, submenus included: it no longer falls back into the editor.
- Letters typed in the `/` menu or in the right-click menu no longer trigger the page's shortcuts (`/` the palette, `N` a note, `T` the snippets).
- Also included: in Pro mode, the palette (⌘K) moves the open note or folder, renames the folder or tag, changes the theme.

## v0.42.0: / menu in submenus (8 Nov 2026)

- In Pro mode, typing `/` opens a menu under the cursor, arranged in submenus: **Headings** (1 to 3), **Lists** (bulleted, numbered, tasks) and **Callouts** (note, tip, warning, danger), next to text, quote, code block, divider and table. The right click opens exactly the same menu.
- The menu is no longer filtered by typing the rest (`/titre`): you move in it with the mouse, the arrows or the first letter of an entry. The choice erases the `/`; **Esc** leaves it in the text.
- A key typed in the `/` menu or in the right-click menu stays for the menu (`t` no longer opens the snippets).
- In a code block, `/` stays text: the menu does not open.
- A callout's type, shown above it, follows the account's language: NOTE, ASTUCE, ATTENTION, DANGER in French. The markdown does not change (`> [!tip]`).

## v0.41.2: account command tests (8 Nov 2026)

- Nothing changes in the application: new tests check that the command line's account commands (login, account creation, password reset, secret change, logout, account purge) properly read their arguments and the password, typed twice or passed on standard input, and display their message or their error; the purge touches nothing as long as the name typed is not exactly the account's.

## v0.41.1: tests of the password, the secret change and Silo (8 Nov 2026)

- Nothing changes in the application: new tests check that after a reset the old password is refused, that a change of `NOTES_SECRET` leaves the notes, images and tags readable (or changes nothing if it fails along the way), and that files do go through Silo.

## v0.41.0: right-click menu (8 Nov 2026)

- In Pro mode, the right click (or long press) in a note opens the `/` menu's commands on the clicked line; the four callouts are arranged in a "Callout" submenu.

## v0.40.0: word counter, Tokyo Night and Vue themes (8 Nov 2026)

- In Pro mode, the note's footer shows its word count, updated as you type.
- Two more themes in Settings > Appearance: Tokyo Night (red accent) and Vue (mint accent on dark teal).

## v0.39.0: callouts (8 Nov 2026)

- In Pro mode, Obsidian and GitHub callouts (`> [!note]`, `> [!tip]`, `> [!warning]`, `> [!danger]`…) are displayed as colored blocks, and `/callout` inserts one. They stay saved as they are, title included.

## v0.38.1: pinning and editing a note in one go on the command line (8 Nov 2026)

- On the command line, pinning a note while editing it follows the same rule as the application: everything is saved, or nothing. Nothing changes in the application.

## v0.38.0: colored code blocks (8 Nov 2026)

- In Pro mode, code blocks are colored according to their language (```go, ```js…), guessed when the block does not state one. The colors follow the theme.

## v0.37.1: pinning cancelled if saving fails (8 Nov 2026)

- A refused save (invalid tag or title) no longer pins the note or folder along the way: everything is saved, or nothing.

## v0.37.0: tables (8 Nov 2026)

- In Pro mode, `/table` inserts a table in a note; a bar above adds or removes rows and columns. It is saved as a Markdown table, readable outside the application.

## v0.36.0: / commands in the editor (8 Nov 2026)

- In Pro mode, typing `/` in a note opens a menu to turn the line into a heading, list, tasks, quote, code block or divider.

## v0.35.6: saving in one request (8 Nov 2026)

- Each save of a note now makes only one round trip with the server instead of two: the save's response is enough to update the tags, links and title.

## v0.35.5: Pro editor features from the start (8 Nov 2026)

- A note opened directly (reload, link) waits for the account to load before displaying the editor: the editor features reserved for Pro mode are there from the start.

## v0.35.4: faster context panel (8 Nov 2026)

- In Pro mode, a note's context panel (neighbors, links, backlinks) loads faster: the folders' paths are read only once per opening.

## v0.35.3: editor in modules (8 Nov 2026)

- Nothing changes in use: the notes editor is reorganized into modules (formatting, links, suggestions), to more simply host the next Pro mode features (slash commands, tables).

## v0.35.2: Data settings, system mode (8 Nov 2026)

- The trash duration and the deletion of all data join the **Data** section of the settings, next to export and import.
- In system mode, the sidebar no longer has a light / dark button: the system decides.
- A settings section's page is reserved for Pro mode; turning Pro mode on or off switches from one presentation to the other.

## v0.35.1: Pro settings without flicker (8 Nov 2026)

- Fix: in Pro mode, the settings open directly on their section and their sidebar, without first displaying the simple page.

## v0.35.0: settings in sections (8 Nov 2026)

- The settings are arranged in sections: **General**, **Appearance**, **Editor**, **Data**, **Pro mode**.
- In Pro mode, the sidebar becomes the settings menu, with one page per section.

## v0.34.0 (8 Nov 2026)

- Same commit as v0.33.5, nothing more. The settings in sections arrive in v0.35.0.

## v0.33.5: title renamed everywhere (8 Nov 2026)

- Fix: a renamed note shows its new title in the graph, the linked notes and the `[[` suggestions, without reloading the page.

## v0.33.4: scrolling above the mini-graph (8 Nov 2026)

- The wheel above the panel's graph scrolls the panel; ⌘ (or Ctrl) + wheel zooms.

## v0.33.3: mini-graph icons (8 Nov 2026)

- The icons of the panel's graph hide the lines that pass beneath them.

## v0.33.2: mini-graph at the bottom of the panel (8 Nov 2026)

- The context panel's graph moves to the bottom. Each note is an icon there; hovering it opens the same card as on the Graph page.

## v0.33.1: mini-graph up to date (8 Nov 2026)

- Fix: a `[[link]]` added or removed updates the note's graph and linked notes.

## v0.33.0: neighbor graph (8 Nov 2026)

- The context panel draws the graph of the note and its neighbors: the notes that share a `[[link]]` or a tag with it, and the links between them.

## v0.32.0: context panel (8 Nov 2026)

- In Pro mode, on a large screen, a panel to the right of the note shows its **outline** (a click on a heading leads there) and its **linked notes**: links, backlinks, same tags. They then leave the note's footer.
- The focus mode hides the panel.

## v0.31.0: Pro mode, focus mode (8 Nov 2026)

- A **Pro mode** is turned on in the Settings. It is stored on the account (`PATCH /api/me`, `pro`) and follows from one device to another.
- First Pro feature: the **focus mode** leaves only the note on screen (button under the note, or ⌘.).
- For an existing database: `ALTER TABLE users ADD COLUMN IF NOT EXISTS pro boolean NOT NULL DEFAULT false`.

## v0.30.0: link cards (8 Nov 2026)

- A web link or an email address is displayed as a **hyperlink**, a **mini** card or a **large** card, as in Apple Notes. A click on the link offers the three sizes and "Open link".
- A new link, pasted or added, is a mini card. An email address typed, pasted or given to the link button becomes a `mailto:` link.
- The size is the markdown link's title (`[Texte](https://… "mini")`): the note stays markdown readable elsewhere. No network call: the card shows the text, the domain and the site's icon.

## v0.29.0: tab title (8 Nov 2026)

- The browser tab shows "Notes - <title>" of the open note, folder or tag.

## v0.28.8: Graph link at the top (8 Nov 2026)

- The **Graph** link is under the search, at the top of the sidebar, always visible.

## v0.28.7: large imports and exports (8 Nov 2026)

- Fix: a large import or export is no longer cut after 30 s.

## v0.28.6: session purge (8 Nov 2026)

- The server deletes expired sessions in its hourly purge.

## v0.28.5: per-device wait behind `tailscale serve` (8 Nov 2026)

- When the API is published only on the loopback, `notes serve` trusts `X-Forwarded-For` with no setting to think about.

## v0.28.4: logout tests (8 Nov 2026)

- Tests: a lost device stays logged out after its session expires or a password change.

## v0.28.3: a wrong password only blocks its device (8 Nov 2026)

- Fix: the wait after several wrong passwords now blocks only the device that made the mistake.

## v0.28.2: the CI builds the image (8 Nov 2026)

- The CI builds the server image and runs it: a broken Dockerfile fails before the release.

## v0.28.1: `go install` (8 Nov 2026)

- The CLI installs with `go install github.com/cyril-fl/notes/notes-go@latest`. See the `notes-go` README.

## v0.28.0: image names encrypted (8 Nov 2026)

- Image names are encrypted in turn. Still in the clear: dates and the tree.

## v0.27.1: accent sorting (8 Nov 2026)

- Lists, search and tags sort accented names next to their base letter (`École` near `Ecole`), and faster on large accounts.

## v0.27.0: Docker image, tag suggestions (7 Nov 2026)

- Each version publishes a server image on ghcr.io, run by `compose.prod.yaml`. See the README.
- `notes serve --web` also serves the web app, on the same origin as the API.
- Typing `#` in a note suggests the existing tags.

## v0.26.0: everything is encrypted, titles and tags included (7 Nov 2026)

- Note titles, folder names and tags are encrypted in the database, and images in Silo, each by its account's key.
- To find a name again and keep it unique, the database keeps an HMAC fingerprint of the lowercased name. Paths, sorting and search are done in the API.
- Still in the clear: image names, dates and the tree.
- In a note, the toolbar and the footer stay in place: only the text scrolls.
- The CI checks `swagger.yaml` and `api.d.ts`, then runs the e2e tests. The app moves from Node and pnpm to Bun.

## v0.25.0: encrypted notes (7 Nov 2026)

- The text of notes and the snippets are encrypted in the database (AES-256-GCM). Each account has its own key, itself encrypted by the server secret `NOTES_SECRET`. A stolen database, backup or disk stays unreadable without this secret.
- `notes rotate-secret` re-encrypts the accounts' keys with a new secret, without touching the notes.
- Not yet encrypted: titles, tags, folder names and images. See the `notes-go` README (Encryption).

## v0.24.0: snippets (7 Nov 2026)

- **Snippets** are created in the Settings: named markdown, whose `#tags` become those of the note where it lands.
- `;;` in a note suggests the snippets and inserts the chosen one at the cursor.
- **T**, or "New note from a snippet" in the palette, starts a note with a snippet. It is created only once you type in it.

## v0.23.0: wait after a wrong password, square avatar (7 Nov 2026)

- After several wrong passwords in a row, login and password change make you wait longer and longer, like an iPhone: nothing up to 3 failures, then 30 s, 1 min, 5 min, 15 min, and 1 h from 8.
- The avatar is cropped to a square and reduced to 256 px before being sent.
- `notes account purge` empties the logged-in account, once its name is typed.

## v0.22.0: Account page, danger zone (7 Nov 2026)

- The avatar at the bottom of the sidebar opens a menu: Account, Settings, Log out.
- **Account** page: the avatar (an image, the initials without it), the name and the password. Changing the password logs out the other devices.
- **Danger zone** in the Settings: deletes all the account's notes, folders, tags and images, trash included. The account and its settings stay.
- `make purge` empties all the accounts after a backup.

## v0.21.0: images in notes, readable themes (7 Nov 2026)

- Pasting or dragging an image (PNG, JPEG, GIF, WebP, 20 MB at most) into a note inserts it there. It is stored in Silo, an S3 storage launched by `make up`.
- An image follows its note into the trash, and leaves with it when the note is erased for good.
- The export puts the images in `_files/`, the import takes back those that a note cites by a relative path. `make backup` backs them up too.
- Each theme reaches WCAG AA contrast, in light as in dark, and its color shows on the active line and the folders. In light mode, the pages stay white.

## v0.20.1: hand-typed links (7 Nov 2026)

- Fix: a hand-typed `[[link]]` is displayed linked as soon as the API has resolved it, without reloading the page.

## v0.20.0: favorites from the CLI (7 Nov 2026)

- `notes edit folder <folder> --pin` makes a folder a favorite, `--unpin` removes it.

## v0.19.0: themes, light or dark mode, trash per account (7 Nov 2026)

- Six color themes, chosen with a click on their thumbnail in the Settings: Notes, Dracula, Catppuccin, Nord, Gruvbox, Everforest. See [Theme](Theme).
- Light, dark or system mode becomes a separate setting.
- Trash retention per account: 7, 30, 90, 365 days or never. The server purges each account according to its own.
- The theme, the mode, the view (list or tiles) and the trash are stored on the account (`PATCH /api/me`): they follow from one device to another.
- The CLI takes its colors from a single palette, and displays a note's markdown with it.

## v0.18.0: French and English (7 Nov 2026)

- The app exists in French and English. The language is chosen in the Settings and stored on the account (`PATCH /api/me`, `locale`).
- Reicon icons, those of Lucide where Reicon has none.

## v0.17.0: accounts and login (7 Nov 2026)

- Each note, folder and tag belongs to an account; an account never sees those of the others.
- Accounts created by the CLI (`notes user add`), login in the app (login page, logout in Settings) and in the CLI (`notes login`).
- Forgotten password: `notes reset-password <name>` on the server.
- On an existing database, the first account created takes over all the notes.

## v0.16.0: < > & saved as they are (7 Nov 2026)

- Fix ([#1](https://github.com/cyril-fl/notes/issues/1)): the editor saved `<`, `>` and `&` as HTML entities (`&lt;`, `&gt;`, `&amp;`), which damaged the text, the title and the search.
- `notes sync-entities` repairs the notes saved before the fix.

## v0.15.0: graph zoom, multiple selection (7 Nov 2026)

- Graph: zoom with the wheel, by pinching or with buttons, and "Recenter".
- Folders: multiple selection (⌘-click, ⇧-click) to move or delete several items.
- Trash: permanent deletion of a single item (`DELETE /api/trash/{id}`).
- The end-to-end tests no longer leave anything behind; new drag-and-drop and trash journeys.

## v0.14.0: favorites, tag menu, collapsed bar (7 Nov 2026)

- A folder is made a favorite by right click and appears under "Favorites" in the sidebar.
- Right click on a tag in the sidebar: rename, delete (with confirmation).
- When collapsed, the sidebar stays on screen as an icon bar.
- Settings: import goes into the chosen folder (`POST /api/import?parent=`).

## v0.13.0: Settings page, export and import from the app (7 Nov 2026)

- New Settings page, with Export (zip of `.md`) and Import (zip).
- API: `GET /api/export` and `POST /api/import`.

## v0.12.0: markdown export and import (7 Nov 2026)

- `notes export <directory> [folder]` writes the notes as `<title>.md` files, one directory per folder. Links become `[[Titre]]` again.
- `notes import <directory> [--parent folder]` adds a directory of `.md` files (an export, an Obsidian vault…), all or nothing. A text without a title takes its file's name.

## v0.11.0: adaptable sidebar, unique folder names (7 Nov 2026)

- Resizable, collapsible (⌘\\) sidebar, a drawer on mobile.
- Two folders in the same folder can no longer bear the same name: the API answers 409, the app explains it. Existing duplicates are renamed `Nom (2)` at startup.

## v0.10.0: keyboard and quick access (7 Nov 2026)

- ⌘K palette: recent, search, actions, theme. Shortcuts `/`, `N`, `⇧N`.
- Pinned notes (menu, the note's page, `notes edit note --pin`) and recent ones in the sidebar.
- Light / dark theme button, interface in French.
- End-to-end tests in Chrome (Playwright): `make e2e`.

## v0.9.1 (7 Nov 2026)

- Fix: a click on a `[[link]]` does open the note.

## v0.9.0: links between notes (7 Nov 2026)

- `[[Titre]]` (or `[[/Dossier/Titre]]`) links two notes. As soon as it designates a single note, the link becomes `[Titre](note:<id>)` and follows that note by its id.
- Links and backlinks under each note, links in the graph.
- In the editor, typing `[[` suggests the notes, a click on a link opens it.
- New command `notes sync-links` for an existing database.

## v0.8.1: lighter style (7 Nov 2026)

- Warm grays Notion-style, deeper and better-contrasted dark mode.
- Lists without lines between rows, gray folder icons, tags as small flat labels.
- Reduced margins and rounded corners, page titles in semi-bold.

## v0.8.0: titles drawn from the content (6 Nov 2026)

- A note's title is its first markdown heading, otherwise its first words. See [Titles and tags](Titles-and-tags).
- The editor no longer has a title field.
- **Incompatible**: the API refuses `title` for a note, the CLI no longer has `--title` nor `--no-title` for notes.
- New command `notes sync-titles` to upgrade an existing database.

## v0.7.0: new design (6 Nov 2026)

- Design taken from the previous version: floating panels, neutral grays, blue, Reddit Sans and Geist Mono fonts served by the app.
- **Tile** view in addition to the list, in folders, search and tags.
- Tags as pills at the bottom of the sidebar, note count on the tag page.
- Empty screens explained, with an action offered.
- Graph: moving by dragging, no scroll bar.
- Colors adjustable by key (see [Theme](Theme)), full-width pages.
- Renaming and deleting a folder go through the right click.

## v0.6.0: notes graph (5 Nov 2026)

- Notes linked by their common tags, in the app and through the API.

## v0.5.0: web app (5 Nov 2026)

- Folders with drag and drop, editor with automatic saving, linked notes, tag pages, search and trash.
- `make up` / `make down` start and stop the whole stack from the root.

## v0.4.0: tags drawn from the text (5 Nov 2026)

- The `#words` of the text are the note's tags; renaming or deleting a tag fixes the text.
- `notes sync-tags` command.

## v0.3.0: OpenAPI contract (4 Nov 2026)

- OpenAPI contract generated from the routes, route to empty the trash.

## v0.2.0: API (2 Nov 2026)

- `notes serve`: HTTP API limited to the machine and the app's origin, run in Docker.
- Full CLI: notes, folders, tags, moving, finder, graph, search, recents, trash, paths instead of UUIDs, `--json` output.

## v0.0.1 and v0.0.0 (Oct 2026)

- New project architecture, database and tables.
