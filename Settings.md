# Settings

Open them from the avatar menu at the top of the sidebar, or **Settings** in the ⌘K palette. They are stored on the account (`PATCH /api/me`), so they follow it from one device to another. From the Normal plan, the sidebar becomes the settings menu, one page per section, with a link back to the notes.

![The settings, Dracula theme in dark mode](images/app-reglages-dracula.png)

## General

In Light, the logged-in account with a link to the Account page (from Normal, the settings menu has its own); the **language** of the interface (French or English), the **plan** (see [Plans](Plans)) and, for an admin, the server version.

## Appearance

- **Theme**, chosen with a click on its thumbnail (Notes, Dracula, Catppuccin, Nord, Gruvbox, Everforest, Tokyo Night, Vue), and **mode** (system, light, dark). See [Theme](Theme).
- **Navigation**: show or hide each list of the sidebar (open notes, favorites, pinned, recent, folders, smart folders, tags). From Normal they are reordered by dragging, and hiding the folders is a Normal feature too.
- **Notes with the same tags**: how many notes show around a note, in its related notes and its graph (20, 50 by default, 100 or all).
- **Note previews** (Normal): in the grid view, a note's tile shows the start of its text, formatted as in Apple Notes, instead of its icon. On by default.
- **Graph** (Advanced): the lines drawn when hovering a square, and whether the main tags stay labeled at rest.

![Settings > Appearance](images/app-reglages-apparence.png)

## Content

Snippets, skills and smart folders are each a paged list with its own add button.

- **After a merge**: what becomes of a copy once merged into its original note: **Ask every time** (the default), **Move the copy to the trash** or **Keep the copy**. See [History and merge](History-and-merge#copies-and-merging-back).
- **Snippets**: named markdown, added, modified or deleted here. A snippet can start from the text of an existing note (**From a note…** in the snippet window, without the note's title, which becomes the name if it is empty). It is inserted into a note with `;;`, or gives the starting text of a new note (**⌥T**, or "New note from a snippet" in the palette), created only once you type in it. A `#tag` of the snippet becomes a tag of the note. **Import or export**: a snippet is exported alone as a `.md` file named after it, or all of them in `snippets.zip`; the import takes `.md` files (one snippet each, named after the `name` of its frontmatter, else after the file) or a zip of them, and a name already taken is reported, offering **Replace** or **Keep both**. In Advanced, the list is sorted like a folder.
- **Skills** (Advanced): your own instructions for AI agents, served by Tide's MCP ([Agents](Agents#skills)). Each has a name (lowercase letters, digits and hyphens, 64 characters at most), a description that tells the agent when to use it (1,024 characters at most) and its markdown. They are exported and imported as `SKILL.md` files, their name and description read from the frontmatter.
- Snippets and skills are written in the same window: name, description and text under one toolbar, full screen if you like; its source mode shows the whole file.
- **Smart folders** (Normal): the list, each editable or deletable. See [Web app](Web-app#smart-folders).
- **Links** (Advanced): for all notes, the pending links, the ambiguous ones (several notes with the same title), a `[[Note#Heading]]` whose note has no such heading, and the cited files the server no longer has. See [Titles and tags](Titles-and-tags#links).

![The Content section: snippets, skills and smart folders](images/app-reglages-snippets.png)

## Applications

What reaches your notes from outside the web app:

- **API tokens**, for a script, the CLI or an agent. You name the token, choose its duration (7, 30, 90 days, 1 year or unlimited) and whether it is **Read only**; it is shown once, with a button to copy it. Each token shows its creation, its last use and its expiry, and is revoked after confirmation. The tokens made by `tide login` are listed there too, marked **CLI**.
- **Agents connected by OAuth** (Claude, ChatGPT…), with the end of their connection. Revoking one disconnects it.

A token acts on notes, folders, tags and files, but does not manage the account (neither tokens, nor password, nor settings). See [API](API#tokens) and [Agents](Agents).

## Data

- **Export** downloads all the notes as a zip: one directory per folder, one `<title>.md` per note, the images in `_files/`. Links become `[[Title]]` again. A folder, a tag's notes, a smart folder or a selection is exported alone the same way, from its menu.
- **Import** opens a window: **Import into** chooses the destination folder (the root by default), then you drop or choose a zip (an export, an Obsidian vault…), `.md` files and their images, or a whole folder, dropped in the area or chosen with **Pick a folder** (its subfolders become folders; only the `.md`, the images and the attachments are sent, not the zips it contains).
  - A zip is imported alone, with no other files next to it; its hidden files (`.obsidian`, the `__MACOSX` of a Finder zip) are ignored. The size is limited to 200 MB, 400 MB once unpacked.
  - Two files with the same name added one by one are reported and block the import: remove one, or import their folders.
  - It is all or nothing: if a folder already exists at that spot, nothing is imported.
  - A text without a title takes the name of its file. An image cited by a relative path, or Obsidian's `![[image.png]]`, becomes an image of the note, found by its name wherever it is in the vault. Its width `![[image.png|300]]` becomes a size: small up to 300 px, medium up to 600 px, original beyond. Files a note cites as a link or an inclusion become attachments.
- **Storage**: the space used on the server and the number of files, by type (images, documents, sounds, videos), with the number of notes and their size. The detailed list of files, in pages of 20, is an Advanced feature.
- **Trash**: the time before permanent erasure (7, 30, 90, 365 days, or never).
- **Offline notes**: how many recent notes, besides the pinned ones, this device loads ahead to read without a network (off, 50, 100 by default, 200). The setting belongs to the device, not the account.
- **Danger zone**: permanently deletes all the account's notes, folders, tags and images, trash included, after confirmation. The account and its settings stay; deleting the account itself is on the [Account page](Web-app#the-account).

![The import window](images/app-import.png)

The same export and import exist in the terminal: `tide export` and `tide import` ([CLI](CLI)).

## Users

For the admin account only: the server's accounts (search, deletion after typing the name; neither your own nor the last admin) and the pending invitations, each with its link to copy and an expiry date. **Invite** creates a new link, valid for 7 days, single-use. For a forgotten password, **Reset the password** creates a new one, shown only once, and logs out all the person's devices. See [Administration](Administration#accounts).

![Settings > Users](images/app-utilisateurs.png)
