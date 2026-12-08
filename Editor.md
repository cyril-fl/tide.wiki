# Editor

A note is a markdown text edited in place: what you see is rendered markdown, and the **source mode** shows the markdown itself. There is no title field: the title, the tags and the links all come from the text ([Titles and tags](Titles-and-tags)).

![An open note, with a link and its tags](images/app-note.png)

## Cheat sheet

Use **Ctrl** instead of **⌘** outside macOS. The plan in the last column is the one that has the feature ([Plans](Plans)); empty means Light.

### Typing triggers

| Type | Gives | Plan |
|---|---|---|
| `;;` | The list of your **snippets**; the chosen one is inserted and its `#tags` join the note | |
| `[[` | Suggests notes to link; then `#` suggests a note's headings (`[[Note#Heading]]`) | sorted by shared tags: Normal |
| `[[#` | Suggests the headings of the note itself | |
| `![[` | Suggests notes to **include** read-only (`![[Note]]`, `![[Note#Heading]]`) | |
| `#` + word | Creates a tag and suggests existing ones | |
| `/` at the start of a word | The **block menu**: text, headings 1 to 6, lists, quote, code block, separator, table, formula, diagram, callouts | |
| `[!` at the start of a line | Callouts by name, and the foldable block | |
| `> [!tip]` | A colored callout (`note`, `tip`, `success`, `warning`, `important`, `danger`, `caution`, `error`); `+` or `-` after it makes it foldable | |
| `` ```mermaid `` | A diagram, drawn when the cursor leaves it | |
| `$x$`, `$$x$$` | A LaTeX formula, inline or block | |
| `%%text%%`, `<!--text-->` | A comment, hidden in the editor and kept in the markdown | |

### Keys

| Key | Does | Plan |
|---|---|---|
| **⌘F** | Search and replace in the open note (source mode has its own) | |
| **⌥T** | New note that starts with a snippet | |
| **⌥N**, **⌥⇧N** | New note, new folder (outside the text field) | |
| **⌘Z**, **⌘⇧Z** | Undo, redo while typing | |
| **⌘.** | Focus mode on and off | Normal |
| **⌘⇧E** | Switch between the editor and the source mode, even while typing | |
| **⌘B**, **⌘I**, **⌘⇧S**, **⌘E** | Bold, italic, strikethrough, inline code | |
| **⌘⌥1**, **⌘⌥2**, **⌘⌥3** | Heading 1, 2, 3 | |
| **⌘⇧7**, **⌘⇧8**, **⌘⇧9** | Numbered list, bulleted list, task list | |
| **⌘⇧B** | Quote | |
| **⌘⌥C** | Code block | |
| **Tab** | Next cell, in a table | |
| **Esc** | Closes a menu and leaves the `/` in the text | |
| **Backspace** | In the `/` menu: erases the `/` and closes it | |

In **source mode**: **Ctrl+G** adds a cursor on the next occurrence, **Ctrl+Shift+G** on all of them, **⌥-click** adds one where you click, **⌘F** searches.

### Markdown typed as you go

| Type | Becomes |
|---|---|
| `# `, `## `, `### ` at the start of a line | A heading |
| `- ` or `* ` | A bulleted list |
| `1. ` | A numbered list |
| `[ ] ` | A task list |
| `> ` | A quote |
| ` ``` ` | A code block |
| `**text**`, `*text*`, `~~text~~`, `` `text` `` | Bold, italic, strikethrough, inline code |

### Mouse and touch

| Gesture | Does |
|---|---|
| Click on a `[[link]]` | Opens the note; **⌘-click** opens it on the right, below on a phone (Advanced) |
| Right-click in the text | The block menu on the clicked line (not on a touch screen) |
| Right-click or long press on an image | Size: original, small, medium, large |
| Right-click or long press on a web link | Hyperlink, mini card, large card |
| Click on a formula or a diagram | Reopens its code |
| Long press in the text, on a touch screen | The phone's copy-paste menu (on a link, card or image: their menu) |
| Paste or drop an image or a file | Inserts it at that spot |
| Padlock at the bottom of the note | Locks it read-only |

## Writing

- A toolbar offers headings, lists, checkboxes, links, a code block, a table and an image or file button (the camera on a phone). The tools that do not fit its width go into a **⋯** menu.
- Markdown pasted as plain text is read as markdown.
- **Saving is automatic**, about a second and a half after the last keystroke, and when you leave the page. Each change of text also keeps the old one as a version ([History and merge](History-and-merge)).
- **⌘F** searches in the open note: each occurrence is highlighted, a counter ("3/12") locates it, and you replace one or all.
- A note emptied of its text goes to the trash when you leave it.
- **Comments** `%%text%%` or `<!--text-->` are hidden in the editor and kept as written in the markdown; the source mode shows them.

## Tags and links

- Writing `#idea` creates the tag and links it to the note. Typing `#` suggests the existing tags.
- Typing `[[` suggests notes: choosing one inserts a `[[Title]]` link, and a click on a link opens the note. In Normal and Advanced, the notes sharing the most tags with the open note come first.
- `[[Note#Heading]]` links a heading of another note and opens it there; `[[#Heading]]` scrolls to a heading of the note itself.
- `![[Note]]` **includes** that note read-only under its link, `![[Note#Heading]]` only a section. Tables, callouts and diagrams of the included note are drawn.
- Under the note, **Related notes** lists its **Links**, its **Backlinks** (the notes that cite it, with the line where), the **Unlinked mentions** (notes that name it without a link), for a copy the note it was **Forked from** and for an original its **Forks** ([History and merge](History-and-merge)), and the notes with the **Same tags**. How many of those show is **Notes with the same tags** in Settings > Appearance (the others are counted, with links to their tags). In the Normal plan, on a large screen, these lists move to the context panel.

The rules are in [Titles and tags](Titles-and-tags).

## Images, files and link cards

- **Pasting or dragging an image** (PNG, JPEG, GIF or WebP, 20 MB at most) inserts it at that spot. A click opens it in a new tab; a right-click (or a long press) offers its size: **Original size** (default), **Small**, **Medium** or **Large** (the full width). The size is written as the image's title in the markdown: `![photo.png](/api/files/… "small")`.
- A PDF, a zip, a sound or a video becomes an **attachment**, shown as a link that downloads it. A PDF cited as an image shows as that link where the browser cannot draw it.
- A note's tile in the grid view shows its images, shrunk by the server.
- A **web link** or an **email address** is shown as a hyperlink, a **mini** card or a **large** card, as in Apple Notes. A click opens the link; a right-click (or a long press) offers the three sizes, **Hyperlink**, **Mini** and **Large**. A new link, pasted or added, is a mini card; an email address becomes a `mailto:` link. The card shows the text, the domain and the site's icon, which the browser fetches from the site itself (the server is not involved). In the markdown, the size is the link's title: `[Text](https://… "mini")`.
- An image follows its note into the trash. Removed from the text, it stays as long as a version of the note cites it, otherwise for the duration of the trash, in case you undo. The size menu stays visible while you scroll the note, even along a large image.

![A selected image and its size menu](images/app-note-image-taille.png)

## Diagrams and formulas

- A `` ```mermaid `` code block is drawn as a diagram.
- A LaTeX formula, `$inline$` or `$$block$$`, is drawn with KaTeX. `$5 and $10` stays text.
- The code stays visible while the cursor is in it; a click on the drawing reopens it to edit. While editing, the code is above the drawing in the same box, and an error shows there in red. A formula can span several lines (**⌘↵** confirms it). A menu above a code block chooses its language, Mermaid included, and turns a LaTeX block into a formula.
- Both are loaded on demand, and are drawn in an included note too.

![A Mermaid diagram and a LaTeX formula drawn in a note](images/app-diagramme-formule.png)

## Snippets

Typing `;;` suggests your **snippets**, reusable markdown you write in [Settings](Settings#content). The chosen one is inserted at the cursor, and its `#tags` are added to the note. **⌥T** starts a new note from a snippet.

![An image in a note, and the snippets suggested after ;;](images/app-note-image.png)

## Source mode

The **Source mode** button at the bottom of the note, or **⌘⇧E**, shows its markdown as plain text in a CodeMirror editor, saved as you type. It has multiple cursors (**Ctrl+G** adds a cursor on the next occurrence, **Ctrl+Shift+G** on all of them, **⌥-click** adds one where you click) and its own search and replace (**⌘F**). What you type there is saved as in the editor. Pressing the button again goes back to the editor, which restarts from that text. The panel's outline and the word counter are not shown in source mode.

![A note in source mode](images/app-pro-source.png)

## Locking a note

The **padlock** at the bottom of the note locks it read-only: neither the editor nor the source mode can change the text, the toolbar disappears, and the API refuses a write. A second click unlocks it. It keeps a clumsy tap on a phone from altering a reference note. **Rename** in the palette is refused on a locked note too. A locked note carries a small padlock in its folder, in **Pinned**, in **Recent** and in the search palette.

![A folder as a grid: the locked note carries a padlock on its card](images/app-note-verrouillee.png)

## Pinning

The **pin** button at the bottom of the note, or **Pin** in a note's menu (right-click, or the **…** of the palette), pins it at the top of its folder and in **Pinned**, without changing its modification date.

## Menus, tables and callouts

### The `/` menu and the right-click menu

Typing `/` at the start of a word opens a menu under the cursor to turn the line into text, a quote, a code block, a separator, a table, a formula or a diagram, with submenus for **Headings** (1 to 6), **Lists** (bulleted, numbered, tasks) and **Callouts**. Move with the mouse, the arrows or the first letter of an entry. **Backspace** erases the `/` and closes the menu, a second `/` writes `//`, **Esc** leaves the `/` in the text. In a code block, `/` stays text. A right-click in a note opens the same menu on the clicked line (not on a touch screen, nor in a locked note).

![The / menu open under the line, and its Callouts submenu](images/app-pro-menu-slash.png)

### Tables

"Table" in the `/` menu inserts a table with its header row, and the toolbar's table button picks its size on a grid; **Tab** moves to the next cell. While the cursor is in a table, each column and row has a **handle**: a click opens its menu (insert before or after, delete), a drag moves it elsewhere. The row that lands first becomes the header. The trash in the corner deletes the table. It is saved as a Markdown table.

![A table in a note, with the handles of its columns and rows](images/app-pro-tableau.png)

### Callouts

A quote that starts with `[!type]` (`> [!note]`, the Obsidian and GitHub syntax) becomes a colored callout: note in blue, tip and `success` in green, warning and `important` in orange, danger, `caution` and `error` in red, other types in blue. A title on the same line (`> [!tip] Luggage`) is kept, and the type label follows the account's language.

Typing `[!` at the start of a line offers the callouts by name, and a **foldable block** like Apple Notes'. A callout followed by `+` or `-` (`> [!warning]+`) is foldable as in Obsidian, with its chevron in the margin; a foldable callout without a title folds to its label alone.

![Note, tip, warning and danger callouts in a note](images/app-pro-encadres.png)

### Code

Code blocks are syntax-highlighted. A menu above a block chooses its language.

![A syntax-highlighted Go code block](images/app-pro-code.png)

## More in Normal and Advanced

Some tools are kept for the larger plans ([Plans](Plans)). **Normal** adds the context panel, the focus mode and the word counter below, the version history ([History and merge](History-and-merge)), `[[` suggestions sorted by shared tags, and these actions of the ⌘K palette: **Move to…** for the displayed note or folder (the destination folder is searched by its path), **Rename** for the displayed note, folder or tag (a note's new name is written in its first heading, or in a heading added at the top if it has none; the editor and the source mode show it right away) and **Change theme**, the current theme checked.

### Context panel

On a screen of 1024 px and up, a panel to the right of the note shows:

- its **outline**, the note's headings: a click on one leads to it;
- its **related notes**: links, backlinks (with the line carrying the link) and same tags, which then leave the foot of the note;
- its **history**, collapsible like the related notes ([History and merge](History-and-merge));
- the **graph** of the note and its neighbors (the notes that share a `[[link]]` or a tag with it). Each note is an icon there; hovering it opens its card, as on the Graph page. A link added or removed, or a renamed note, shows there without reloading.

On a phone, with no panel, the related notes are under the text and the history is in the **Versions** menu of the footer.

![A note with the context panel](images/app-pro-panneau.png)

### Focus mode

The button at the bottom right of the note, or **⌘.**, leaves only the note on screen. The button or the same key turns it off, and so does changing page.

![The same note in focus mode](images/app-pro-focus.png)

### Word counter

The foot of the note shows its word count, updated as you type; punctuation and emoji do not count.

## On a touch screen

The toolbar gains **Undo**, **Redo**, **Select all** and **Clear the note** (after confirmation). A long press in the text opens the phone's native copy-paste menu; on a link, a card or an image it opens their menu.
