# Web app

The app asks you to log in with an account. An admin creates it (`tide-server user add <name>`, or from Settings > Users), or **Create an account** on the login page: on an admin's invitation (a single-use link, valid for 7 days, received from them) or freely if the server allows it, by choosing your own name and password. The session lasts 30 days, extended at each use. After several wrong passwords in a row, the login makes you wait longer and longer (30 s, then 1 min, 5 min, 15 min, up to 1 h).

![Login page](images/app-connexion.png)

## Account

The avatar at the top of the sidebar, beside the search (collapsed or not), opens a menu: **Account**, **Settings**, **Log out**. The Account page changes:

- the **avatar**: a PNG, JPEG, GIF or WebP image, cropped to a square; without one, the initials;
- the **name** used to log in;
- the **password**, by giving the current one. The other devices are logged out, this one stays logged in;
- the **API tokens**, for a script or an agent: you name the token, choose its duration (7, 30, 90 days, 1 year or unlimited) and whether it is **Read only** (it can then change nothing), and it is shown only once, with a button to copy it. Each token shows its creation, its last use and its expiry, and is revoked after confirmation. A token acts on notes, folders, tags and files, but does not manage the account (neither tokens, nor password, nor settings). The agents connected with OAuth (Claude, ChatGPT…) are listed there too, with the end of their connection: revoking one disconnects it.

![The Account page: the avatar, the name, the password and the API tokens](images/app-compte.png)

![The notes at the root, a folder as a favorite](images/app-notes.png)

## Palette and shortcuts

- **⌘K** (or `/`, or the **Search** button) opens the palette: recent notes, search in titles and text (notes whose title contains the text first, then those with a section heading containing it, then the most cited by backlinks, the most recently modified, and the path), actions (new note, new folder, import, graph, trash, and in the Ultra plan **Replace in every note**) and choice of light or dark mode.

![Command palette](images/app-palette.png)
- **⌥N** creates a note in the displayed folder, **⌥T** a note that starts with a snippet, **⌥⇧N** a folder, **⌘\\** collapses the sidebar. These keys do not react while typing, nor in an open menu (`/` menu, right-click).

## Sidebar

It is resized by dragging its edge (its width is kept from one visit to the next), collapsed with the button at the bottom right or ⌘\\, and becomes a drawer on a small screen. Collapsed, it stays visible as an icon bar: search, notes, graph, trash, settings, theme, and the button to expand it.

At the top, the avatar (see [Account](#account)), the search and the **Graph**: the notes connected by their links and their shared tags. Then its lists, in their default order (each account can change it, see **Navigation** further down):

- **Favorites**: the folders marked as favorites.
- **Pinned** and **Recent** (the last 5 modified, excluding notes already pinned). A locked note carries its padlock there too; the **Search** palette shows it the same way.
- **Notes**: the root, with a **+** for a new folder. The folders are displayed as a tree below.
- **Smart folders** (advanced mode): under the folders, each with its icon; they are reordered by drag and drop. A smart folder is a search replayed at each opening: tags (any or all), included or excluded folders, creation and modification dates, a text. It is created from **Smart folder** in the root's creation menu, and edited or deleted in Settings > Smart folders.
- Settings > Appearance > **Navigation** chooses whether or not to show the **Favorites**, **Pinned**, **Recent**, **Folders**, **Smart folders** and **Tags** lists; in the Advanced plan, they are reordered by drag and drop (handle to the left of each row), and hiding the folders requires the Ultra plan. This choice follows the account from one device to another.
- **Tags**: at the bottom, as pills. A click filters the tag pages (see [Tag pages](#tag-pages)); a right-click offers to rename or delete it (after confirmation, since the tag is also erased from the text of its notes).
- At the very bottom, **Trash**, **Light / dark mode** and the button that collapses the sidebar. In system mode, there is no light / dark button: the system decides. **Settings** are in the avatar's menu.

The browser tab shows "Tide - " followed by the title of the open note, folder or tag.

## Folders

- The button at the top right switches between **list** and **grid**. The choice applies to all views and is stored on the account: it follows it from one device to another.
- **Dragging and dropping** an item onto a folder (in the view or in the sidebar) moves it there.
- **Sort**: a menu in the folder's header sorts by name, date created or date modified, pinned items first or last; choices add up (the first turned on decides first), each going ascending, descending then off. Stored on the account.
- **Multiple selection**: ⌘-click (Ctrl outside macOS) adds or removes an item, ⇧-click selects a range, **⌘A** selects every item. The selection's actions (**Move to…** with a searchable folder list, **Delete**) sit in the folder's footer; dragging a selected item takes the whole selection along. Esc cancels.
- **⌘Z** (Ctrl elsewhere) takes back the last move or deletion, **⌘Y** (or ⌘⇧Z) does it again, outside a field or the editor. The right-click menu of a note or folder also has **Move to…**, and a note found in the ⌘K palette has that menu from its **…** button, a right-click or **→**.
- **Right-click** on a folder: new note, new folder, add to favorites, rename, delete, **Export** (this folder alone, as a zip, with its subfolders and its images). A folder is also renamed from the ⌘K palette in Advanced, and deleted with a selection. On a note: pin, delete, share, export. A selection is exported the same way.
- An empty folder directly offers to create a note or a folder.
- Two folders in the same folder cannot carry the same name, in any case (`Projects` and `projects` clash); notes can.

## Editor

- The text is in markdown, with a toolbar (headings, lists, checkboxes, links...).
- **No title field**: the title comes from the content, see [Titles and tags](Titles-and-tags). Starting the note with a heading (`# Groceries`) is enough.
- Writing `#idea` in the text creates the tag and links it to the note. Typing `#` suggests the existing tags.
- A comment, `%%text%%` or `<!--text-->`, is hidden in the editor and kept as written in the markdown; the source mode shows it.
- Typing `[[` suggests notes: choosing one inserts a `[[Title]]` link. A click on a link opens the note. See [Titles and tags](Titles-and-tags).
- A **web link** or an **email address** is shown as a hyperlink, a **mini** card or a **large** card, as in Apple Notes. A click opens the link; a right-click (or a long press) offers the three sizes, **Hyperlink**, **Mini** and **Large**. A new link, pasted or added, is a mini card; an email address becomes a `mailto:` link. The card shows the text, the domain and the site's icon, which the browser fetches from the site itself (the server is not involved). In the markdown, the size is the link's title: `[Text](https://… "mini")`.
- **Pasting or dragging an image** (PNG, JPEG, GIF, WebP, 20 MB at most) inserts it at that spot. It follows the note into the trash; removed from the text, it stays as long as a version of the note cites it, otherwise for the duration of the trash, in case you undo.
- A click on an image opens it in a new tab; a right-click (or a long press) offers its size: **Original size** (default), **Small**, **Medium** or **Large** (the full width of the note). The menu stays visible while scrolling the note, even along a large image. In the markdown, the size is the image's title: `![photo.png](/api/files/… "small")`, as for link cards.

  ![A selected image and its size menu: original size, small, medium, large](images/app-note-image-taille.png)
- Typing `;;` suggests the **snippets** (see Settings): the chosen one is inserted at the cursor, and its `#tags` are added to the note.
- Saving is automatic, about a second and a half after the last keystroke, and also when leaving the page.
- If the note changed on another device while the editor is open, the two texts merge line by line at the next save, losing nothing, with a message warning of the merge. Lines changed at the same spot on both sides open a **Conflicts** window, **Here**, **Result** and **Other device** side by side: for each conflict, choose **Mine**, **Theirs** or **Both** (or take a single line with its arrow), then **Save**, active once every conflict is resolved; **Keep theirs everywhere** saves at once with the other device's text for all of them; your text stays in the history anyway. If the merge is not possible, the app warns that nothing is saved anymore, and **Reload** keeps your text in the history before reading the note again as saved elsewhere.
- When the text changes, the old one is kept as a version of the note: one per writing session (a 15-minute pause closes it), at least one per hour, with no limit on the number. The history can be viewed in advanced mode.
- The **Source mode** button, at the bottom of the note, shows its markdown as plain text in a CodeMirror editor: multi-cursor (Ctrl+G adds a cursor on the next occurrence, Ctrl+Shift+G on all of them, ⌥-click adds one where you click) and its own search and replace (⌘F). What you type there is saved as in the editor; pressing the button again goes back to the editor, which restarts from that text. The panel's outline and the word counter are not shown there.
- The toolbar has a code block button and a button to insert an image or a file (from the camera on a phone). On a touch screen, it gains **Undo**, **Redo**, **Select all** and **Clear the note** (once confirmed), and scrolls on its own without scrolling the note. A long press in the text opens the phone's native copy-paste menu rather than the app's right-click menu; on a link, a card or an image it opens their menu.
- `![[Note]]` includes that note read-only under the link that designates it, `![[Note#Heading]]` includes only a section; tables, callouts and diagrams of the included note are drawn. Typing `![[` suggests the notes to include.
- A PDF, a zip, a sound or a video cited in a note becomes an **attachment**, as a link that downloads it.
- A `` ```mermaid `` code block is drawn as a diagram (code visible while the cursor is in it), and LaTeX formulas `$inline$` or `$$block$$` are drawn with KaTeX; a click on a formula or a diagram reopens its code to edit. A menu above a code block chooses its language, Mermaid included, and turns a LaTeX block into a formula.

![A Mermaid diagram and a LaTeX formula drawn in a note](images/app-diagramme-formule.png)
- A note emptied of its text goes to the trash when you leave it ("Empty: goes to the trash when you leave it").
- **Pin** in a note's menu (right-click in a list or the sidebar, the **…** of the palette) pins or unpins it, without changing its modification date.
- The **padlock** at the bottom of the note locks it read-only ("Lock read-only"): the text can no longer be modified, neither in the editor nor in source mode, its toolbar disappears, and "Rename" in the palette is refused. A new click unlocks it. This prevents a clumsy tap on the phone from modifying a reference note. The locked note carries a small padlock in its folder (card or list), in **Pinned**, in **Recent** and in the search palette.

![A folder as a grid: the locked note carries a padlock on its card](images/app-note-verrouillee.png)
- **⌘F** searches in the text of the open note (rich editor): each occurrence is highlighted, a counter ("3/12") locates it, and you replace one occurrence or all. Source mode has the search of its own editor.
- Under the note, **Related notes**: its **Links**, its **Backlinks** (the notes that cite it), the **Unlinked mentions** (notes that name it without a link), for a copy the note it was **Forked from** and for an original its **Forks**, and the notes with the **Same tags** (Settings > Appearance > **Notes with the same tags**; the others are counted, with links to their tags). In advanced mode, on a large screen, they move to the context panel.

![An open note, with a link and its tags](images/app-note.png)

![An image in a note, and the snippets suggested after ;;](images/app-note-image.png)

![A note in source mode: its markdown as plain text](images/app-pro-source.png)

## Graph

- Each note is a dot, and so is each tag, bigger the more notes it carries. A line connects a note to its tags, a thicker line two notes linked by a `[[link]]`. A rare tag pulls its notes harder than a tag everyone carries.
- Hovering a note (or a tag) brings it to the front with its neighbors and the lines that connect them.
- Titles appear according to the zoom: all of them on a small graph, otherwise the biggest tags first, then the notes as you zoom in.
- The server computes the layout and keeps it: all devices see the same graph, and a modified note only moves what changed. The first time, a large account waits a few seconds ("Placing the notes…").
- **Drag** the background to move around. A click on a note opens it.
- **Zoom** with the wheel, by pinching the trackpad or with the + and − buttons at the bottom right: the notes move apart, the titles keep their size. **Recenter** restores the starting view.
- From the linked notes under the note or the mini-graph of the context panel, **Show the graph** opens the full graph with the note highlighted. The path at the bottom of the graph lets you go back to its folder.

![The graph in dark mode](images/app-graphe.png)

![The graph opened from a note, with the path back to its folder](images/app-graphe-retour.png)

## Tag pages

A tag's page lists (or shows as a grid) the notes that carry it. The sidebar's tags filter it: a click includes a tag, a second excludes it, a third leaves it (the filter is in the address). The header has a menu (export its notes, create a smart folder from its tags in Advanced, rename or delete a single tag: the text of all its notes is fixed) and a **+** opening a new note with the included tags.

## Tabs and split view

In Ultra, notes are kept in tabs: a note opened replaces the tab of the one shown, **Open in a new tab** opens one of its own, tabs are reordered by dragging, and a tab's menu closes the others. A second note opens beside the first with ⌘ + click on a link or **Open beside** in a menu; each panel has its own tab bar. On a phone or a narrow tablet the note beside sits under the other.

## Trash

Deleted notes and folders stay there for the time chosen in Settings > Data (30 days by default), then are erased. **Restore** puts an item back in its place, the cross deletes it permanently (with what went with it, after confirmation), **Empty** erases everything immediately.

## Settings

The avatar menu at the top of the sidebar (or "Settings" in the palette) opens the settings page. They are stored on the account (`PATCH /api/me`): they follow it from one device to another.

They are split into sections:

- **General**: in Standard, the logged-in account, with a link to the Account page (in Advanced, the settings menu has its own); the language (French or English), the plan (see [Advanced mode](#advanced-mode)), and for an admin the server version.
- **Appearance**:
  - the **theme**, chosen with a click on its thumbnail (Notes, Dracula, Catppuccin, Nord, Gruvbox, Everforest, Tokyo Night, Vue), and the **mode** (system, light, dark). See [Theme](Theme).
  - **Navigation**: the sidebar's lists (favorites, pinned notes, recent notes, folders, smart folders, tags), each shown or hidden, the same on every device. From Advanced they are reordered by dragging; hiding the folders is an Ultra feature.
  - **Notes with the same tags**: how many show around a note, in its related notes and its graph (20, 50 by default, 100 or all).
  - **Note previews** (Ultra): in the grid view, a note shows the start of its text instead of its icon (on by default).
- **Editor**: **After a merge**, what becomes of a copy once merged into its original note: **Ask every time** (the default), **Move the copy to the trash** or **Keep the copy**.
- **Content**:
  - the **snippets**, named markdown, added, modified or deleted here. Its content can start from the text of an existing note (**From a note…** in the snippet window, without the note's title, which becomes the name if it is empty). It is inserted into a note with `;;`, or gives the starting text of a new note (**⌥T**, or "New note from a snippet" in the palette); this note is only created once you type in it. A `#tag` of the snippet becomes a tag of the note. **Import or export**: a snippet is exported alone as a `.md` file named after it, or all of them in `snippets.zip`; the import takes `.md` files (one snippet each, named after the file) or a zip of them. A name already taken is reported: **Replace** or **Keep both**. In Ultra, the list is sorted like a folder (name, dates).
  - the **Links** (Advanced): the pending and ambiguous links, a `[[Note#Heading]]` whose target note does not have that heading, and the cited files the server no longer has, for all the account's notes.
- **Data**:
  - **Export** downloads all the notes as a zip: one directory per folder, one `<title>.md` file per note, the images in `_files/`. Links become `[[Title]]` again. A folder or a selection is exported alone the same way, from its right-click.
  - **Import** opens a window: **Import into** chooses the destination folder (the root by default), then you drop or choose a zip (an export, an Obsidian vault...), `.md` files and their images, or a whole folder, dropped in the area or chosen with **Pick a folder** (its subfolders become folders; only the `.md`, the images and the attachments are sent, not the zips it contains). A zip is imported alone, with no other files next to it; its hidden files (`.obsidian`, the `__MACOSX` of a Finder zip) are ignored. Two files with the same name added one by one are reported and block the import: remove one, or import their folders. It is all or nothing: if a folder already exists at that spot, nothing is imported.

    ![The import window: the destination folder, the area to drop the files, the Pick a folder button and two notes ready to import](images/app-import.png)

    A text without a title takes the name of its file. An image cited by a relative path becomes an image of the note, like an Obsidian image written `![[image.png]]`, found by its name wherever it is in the vault. Its width `![[image.png|300]]` becomes a size: small up to 300 px, medium up to 600 px, its original size beyond. The files a note cites as a link or as an `![[inclusion]]` become attachments.
  - **Storage**: the space used on the server and the number of files, by type (images, documents, sounds, videos), with the number of notes and their size, visible to everyone; the detailed list, in pages of 20, is reserved for advanced mode.
  - **Trash**: the time before permanent erasure (7, 30, 90, 365 days, or never).
  - **Danger zone**: permanently deletes all the account's notes, folders, tags and images, trash included, after confirmation. The account and its settings stay.
- **Smart folders** (Advanced): the list of smart folders (virtual folders replaying tags, dates and included or excluded folders), each editable or deletable.
- The account's **plan**, Standard, Advanced or Ultra, is chosen in General, in tabs, with a table comparing them feature by feature, grouped into Display, Editing, Navigation and Data; the account's plan is the highlighted column.

![The comparison table of the Standard, Advanced and Ultra plans](images/app-formules.png)
- **Users** (admin account only): the server's accounts (search, deletion after confirmation) and the pending invitations, each with its link to copy and an expiry date; **Invite** creates a new one, valid for 7 days, single-use. For a forgotten password, **Reset the password** creates a new password, shown only once (to pass on to the person), and logs out all their devices.

![Settings > Users: the server's accounts, searchable, with the reset-password and delete buttons, and Invite](images/app-utilisateurs.png)

![The settings, Dracula theme in dark mode](images/app-reglages-dracula.png)

![The Editor, Content and Data sections in Standard: the snippets, export, import, the trash, the storage and the danger zone](images/app-reglages-snippets.png)

![Settings > Appearance: the eight themes and the sidebar's lists, shown, hidden or dragged into another order](images/app-reglages-apparence.png)

## Advanced mode

The account's **Advanced** plan (Settings > General, Standard by default; **Ultra** adds [tabs and split view](#tabs-and-split-view), replacing in every note, hiding the sidebar's folders, sorting the snippets and the note previews of the grid view) adds tools for advanced use. It is stored on the account: it follows it from one device to another. Syntax highlighting, diagrams and formulas are for everyone; tables and callouts already written stay readable and editable in Standard, only inserting them (and the `/` entries for a formula or a diagram) is reserved for Advanced.

- **Context panel**: on a large screen (1024 px and up), a panel to the right of the note shows:
  - its **outline**, the note's headings; a click on one leads to it;
  - its **related notes**: links, backlinks (with the line carrying the link) and same tags, which then leave the foot of the note;
  - its **history**: the note's versions, collapsible like the related notes. The most recent is the current text, dated from its last save: a note never modified, an imported note for example, therefore already has one. The following ones are the old texts, one per writing session (a 15-minute pause closes it) and at least one per hour, with no limit on the number. A click on a version shows it; **Compare**, **New note from this version** and **Restore this version** are icons with a tooltip. Restoring puts the text back in the note, like a keystroke (saved, undoable with **⌘Z**); a new note takes the version's text and tags. On the current text, only **New note from this version** is active. A note created this way remembers its original: **Merge into the original note** brings its changes back there, line by line from the text the copy departed from. If the copy and the original changed at the same spot, the **Conflicts** window lets you choose for each line **Keep the copy**, **Keep the original** or **Both** (or **Keep the original everywhere**); nothing is saved if you cancel, and the original's old text stays in its history. The merge is refused if the original is deleted or locked. On a phone, with no panel, the history is under the text;
  - at the bottom, the **graph** of the note and its neighbors (the notes that share a `[[link]]` or a tag with it). Each note is an icon there; hovering it opens its card, as on the Graph page. The wheel scrolls the panel, ⌘ (or Ctrl) + wheel zooms. A link added or removed, or a renamed note, shows there without reloading.
- **Focus mode**: the button at the bottom right of the note, or **⌘.**, leaves only the note on screen, with no sidebar or panel. It is turned off the same way, or by changing page.
- **`/` menu**: typing `/` at the start of a word opens a menu under the cursor to change the line into text, quote, code block, separator, table, formula or diagram, with the submenus **Headings** (1 to 3), **Lists** (bulleted, numbered, tasks) and **Callouts**. You move in it with the mouse, the arrows or by typing an entry's first letter; the choice erases the `/`, **Backspace** erases it and closes the menu, a second `/` is written (`//`), **Esc** leaves it in the text. In a code block, `/` stays text.
- **Tables**: "Table" in the `/` menu inserts a table with its header row; **Tab** moves to the next cell. In the table, a bar above adds a row or a column, or deletes the row, the column or the table. It is saved as a Markdown table.
- **Callouts**: a quote that starts with `[!type]` (`> [!note]`, the Obsidian and GitHub syntax) becomes a colored callout, with its type above, written in the account's language (NOTE, TIP, WARNING, DANGER): note in blue, tip (`tip`) and `success` in green, warning (`warning`) and `important` in orange, danger, `caution` and `error` in red, other types in blue. A title on the same line (`> [!tip] Luggage`) is kept. The "Callouts" submenu of the `/` menu inserts one.
- **Diagrams and formulas**: the `/` menu inserts a formula or a Mermaid diagram. Drawing them works in every plan: a `` ```mermaid `` code block is drawn as a diagram, the code staying visible while the cursor is in it; a LaTeX formula, `$inline$` or `$$block$$` (over several lines), is drawn with KaTeX, loaded on demand. A click reopens the code to edit; during editing, the code is above the drawing in the same box, an error showing there in red. A menu above a code block chooses its language, Mermaid included, and turns a LaTeX block into a formula. A diagram is also drawn in a note included by `![[Note]]`.
- **Right-click**: in a note, the right-click opens the same menu as `/`, with its submenus, applied to the clicked line (not on a touch screen, nor in a locked note).
- **`[[` sorted by tags**: the menu offered when typing `[[` first offers the notes that share the most tags with the open note.
- **Extended palette**: the **⌘K** palette adds **Move to…** for the displayed note or folder (the destination folder is searched by its path), **Rename** for the displayed note, folder or tag (a note's new name is written in its first heading, or in a heading added at the top if it has none; the editor and source mode show it right away) and **Change theme**, the current theme checked.
- **Word counter**: the foot of the note shows its word count, updated as you type; punctuation and emoji do not count.
- **Settings**: the sidebar becomes the settings menu, with one page per section.
- **Storage**: the detailed list of the account's files, in pages of 20 (the usage bar by type stays visible to everyone).

![A note in advanced mode: the outline, the related notes, the history and the graph in the context panel; a link card in the text](images/app-pro-panneau.png)

![A table in a note, and the bar to add or delete rows and columns](images/app-pro-tableau.png)

![A syntax-highlighted Go code block in a note](images/app-pro-code.png)

![Note, tip, warning and danger callouts in a note](images/app-pro-encadres.png)

![The / menu open under the line, and its Callouts submenu](images/app-pro-menu-slash.png)

![The right-click menu in a note, and its Headings submenu](images/app-pro-clic-droit.png)

![The ⌘K palette and its themes, the current theme checked](images/app-pro-palette-theme.png)

![The same note in focus mode](images/app-pro-focus.png)

![The settings in advanced mode, one page per section](images/app-pro-reglages.png)

## On a phone

On a small screen, the sidebar becomes a drawer, opened by the button at the top left.

![The app on a phone](images/app-telephone.png)
