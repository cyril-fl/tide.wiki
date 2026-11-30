# Web app

The web app is where most notes get written. It runs in the browser, on a computer, a tablet or a phone, and talks to the server's [API](API). Its text editor has [its own page](Editor).

![The notes at the root, a folder as a favorite](images/app-notes.png)

## Logging in

The app asks you to log in with an account. An admin creates it (`tide-server user add <name>`, or from Settings > Users), or **Create an account** on the login page: on an admin's invitation (a single-use link, valid for 7 days) or freely if the server allows it. The session lasts 30 days, extended at each use. After several wrong passwords in a row, the login makes you wait longer and longer (30 s, then 1 min, 5 min, 15 min, up to 1 h).

![Login page](images/app-connexion.png)

The same account logs the [CLI](CLI#log-in) in, from the page the CLI points to.

## The account

The avatar at the top of the sidebar opens a menu: **Account**, **Settings**, **Log out**. The Account page changes:

- the **avatar**: a PNG, JPEG, GIF or WebP image, cropped to a square; without one, the initials;
- the **name** used to log in, edited in place from its pencil;
- the **password**, by giving the current one. The other devices are logged out, this one stays logged in.

The API tokens and the agents connected by OAuth are in Settings > Applications ([Settings](Settings#applications)).

![The Account page](images/app-compte.png)

## Search and shortcuts

**⌘K** (or `/`, or the **Search** button) opens the palette: recent notes, search in titles and text (notes whose title contains the text first, then those with a section heading containing it, then the most cited by backlinks, the most recently modified, and the path), actions (new note, new folder, import, graph, trash, and **Replace in every note** in Advanced) and the choice of light or dark mode. Moving over a theme shows it on the whole app; **Enter** keeps it, **Escape** puts the account's back.

![Command palette](images/app-palette.png)

| Key | Does |
|---|---|
| **⌘K** or `/` | Open the palette |
| **⌥N** | New note in the displayed folder |
| **⌥T** | New note that starts with a snippet |
| **⌥⇧N** | New folder |
| **⌘\\** | Collapse the sidebar |
| **⌘Z**, **⌘Y** | Undo, redo the last move or deletion |
| **⌘A** | Select every item of a folder |

These keys do not react while typing, nor in an open menu. Use Ctrl instead of ⌘ outside macOS.

## The sidebar

It is resized by dragging its edge, collapsed with its button or **⌘\\**, and becomes a drawer on a small screen. Collapsed, it stays as an icon bar. From top to bottom:

- the avatar, the search and the **Graph**;
- **Favorites**: the folders marked as favorites;
- **Pinned** and **Recent** (the last 5 modified, excluding pinned notes). A locked note carries its padlock there;
- **Notes**: the root, with a **+** for a new folder, then the folders as a tree;
- **Smart folders** (Normal): saved searches replayed at each opening, which can be grouped in folders of their own (see [Smart folders](#smart-folders));
- **Tags**, at the bottom, as pills: a click filters the tag pages, a right-click renames or deletes a tag (after confirmation, since the tag is erased from the text of its notes);
- **Trash**, **Light / dark mode** and the collapse button. In system mode there is no light / dark button: the system decides.

Settings > Appearance > **Navigation** shows or hides each list, and from Normal reorders them by dragging. The browser tab shows "Tide - " followed by the title of what is open.

## Folders

A folder lists its items as a **list** (with sortable column headers: name, created, modified) or a **grid** of tiles. The choice is stored on the account.

- **Moving**: drag an item onto a folder, in the view or in the sidebar; or **Move to…** from the right-click menu, which searches the folders by path.
- **Selecting**: ⌘-click adds or removes an item, ⇧-click selects a range, **⌘A** selects all, and a **dragged square** on the empty space selects what it covers. The selection's actions (**Move to…**, **Delete**) sit in the footer, **Delete** or **Backspace** removes the selection, and dragging a selected item takes the whole selection along. **Esc** cancels.
- **Sorting and filtering**: one menu in the footer sorts by name, date created, date modified or pinned, and filters folders or notes. Sorts add up, the first turned on deciding first, each showing its way and its rank; **Reset** clears them. Stored on the account.
- **Undo**: **⌘Z** takes back the last move or deletion, **⌘Y** does it again, outside a field or the editor.
- **Right-click**: on a folder, new note, new folder, favorite, rename, delete and **Export** (this folder alone, as a zip with its subfolders and images); on a note, pin, lock, delete, share, export.
- **Preview** (Advanced, from 1024 px): the preview button of a folder, a tag or a search shows a read-only pane beside its list. A click on a note shows it there with its tags (a `[[link]]` in it shows its note in turn); its padlock unlocks it for editing in place, and a double click opens it in the editor.
- Two folders in the same folder cannot share a name, in any case (`Projects` and `projects` clash). Notes can.
- A pinned note shows a pin on its card and row.

## Tag pages

A tag's page lists the notes that carry it. The sidebar's tags filter it: a click includes a tag, a second excludes it, a third leaves it (the filter is in the address). The header has a menu (export its notes, create a smart folder from its tags, rename or delete a single tag) and a **+** that opens a new note with the included tags. Its notes can be selected, exported and deleted like a folder's.

## Smart folders

A smart folder is a search replayed at each opening: tags (each flipped by a click between **must have**, **one of** and **without**, with a choice between all or at least one), included or excluded folders, creation and modification dates, and a text. It appears in the sidebar like a favorite, can be reordered by dragging, can be put in a **group** (a folder of smart folders), and its menu exports the notes it finds as a zip. It is created from the **+** of its sidebar section and managed in Settings > Content. Requires the Normal plan.

## Tabs and panels

In Normal, notes are kept in **tabs**: a note opened replaces the tab of the one shown, **Open in a new tab** opens one of its own, tabs are reordered by dragging, and a tab's menu closes the others.

In Advanced, the editor opens **panels** side by side, up to four (two below 1700 px, three up to 2500 px, four beyond), each with its own tabs:

- ⌘ + click on a `[[link]]`, or **Open beside** in a menu, opens the note in the next panel;
- drag a tab to another panel's bar to move it, or onto a panel's edge to open a new panel there; a panel goes with its last tab;
- panels resize by their handles, and their widths are kept;
- a narrower window folds the panels that no longer fit into the last one, nothing lost;
- on a phone or a narrow tablet the panels stack.

## Trash

Deleted notes and folders stay there for the time chosen in Settings > Data (30 days by default), then are erased. **Restore** puts an item back in its place, the cross deletes it permanently (with what went with it, after confirmation), **Empty** erases everything.

## Live changes

What an agent, the CLI or another device changes shows at once in the open app: the lists, the sidebar and the search read again, and the open note follows when nothing typed waits, or a banner offers to merge ([History and merge](History-and-merge#writing-from-two-devices)).

## Offline and slow networks

A service worker keeps the app's shell and the images, so it opens without a network. A failed save is sent again when the network comes back or the page becomes visible again. API calls time out after 10 s, and an offline or slow-network badge replaces the error messages while the network is down.

## On a phone

On a small screen, the sidebar becomes a drawer, opened by the button at the top left, the list preview sits above the list, and the panels stack.

![The app on a phone](images/app-telephone.png)
