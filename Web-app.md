# Web app

The web app is where most notes get written. It runs in the browser, on a computer, a tablet or a phone, and talks to the server's [API](API). Its text editor has [its own page](Editor).

![The notes at the root, a folder as a favorite](images/app-notes.png)

## Logging in

The app asks you to log in with an account. An admin creates it (`tide-server user add <name>`, or from Settings > Users), or **Create an account** on the login page: on an admin's invitation (a single-use link, valid for 7 days) or freely if the server allows it. The session lasts 30 days, extended at each use. After several wrong passwords in a row, the login makes you wait longer and longer (30 s, then 1 min, 5 min, 15 min, up to 1 h).

![Login page](images/app-connexion.png)

The same account logs the [CLI](CLI#log-in) in, from the page the CLI points to.

## The account

The avatar at the top of the sidebar opens a menu: **Settings** and **Log out**. From the Normal plan, **Settings** is a submenu that leads to **Account** and to each section; on the settings pages, the menu leads back to **Notes** and the **Graph**. In Light, the Account page is linked from Settings > General. The Account page changes:

- the **avatar**: a PNG, JPEG, GIF or WebP image, cropped to a square; without one, the initials;
- the **name** used to log in, edited in place from its pencil;
- the **password**, by giving the current one. The other devices are logged out, this one stays logged in.

It also holds your data and the way out:

- **Export my data** downloads `account.json`: everything Tide keeps of the account besides the notes (profile, settings, saved searches, note history, activity log, tokens and sessions). The notes are exported in [Settings](Settings#data);
- **Delete my account** erases the account and all it holds, for good, after your password. The last admin cannot leave.

The API tokens and the agents connected by OAuth are in Settings > Applications ([Settings](Settings#applications)).

![The Account page](images/app-compte.png)

## Search and shortcuts

**⌘K** (or `/`, or the **Search** button) opens the palette: recent notes, search in titles and text (notes whose title contains the text first, then those with a section heading containing it, then the most cited by backlinks, the most recently modified, and the path), actions (new note, new folder, import, graph, trash, and in Advanced **Replace in every note** and **Open a note on the right…**, below on a phone) and the choice of light or dark mode. Moving over a theme shows it on the whole app; **Enter** keeps it, **Escape** puts the account's back.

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

It is resized by dragging its edge (its width is kept from one visit to the next), collapsed with the button at the bottom right or **⌘\\**, and becomes a drawer on a small screen. Collapsed, it stays visible as an icon bar: the avatar, search, notes, graph, new note (Normal), trash, theme, and the button to expand it. From top to bottom, in their default order (each account can change it):

- the avatar (see [The account](#the-account)), the search and the **Graph**: the notes connected by their links and their shared tags ([Graph](Graph));
- **New note** (Normal), in the folder shown;
- **Open** (Advanced): the tabs of the editor's panels, each panel named by its place (**Left**, **Right**, **Top**…). A panel folds, a click on a tab goes back to it, and a right-click closes it or the others;
- **Favorites**: the folders marked as favorites;
- **Pinned** and **Recent** (the last 5 modified, excluding pinned notes). A locked note carries its padlock there;
- **Notes**: the root, with a **+** for a new folder, then the folders as a tree;
- **Smart folders** (Normal): under the folders, each with its icon, reordered by drag and drop; saved searches replayed at each opening, which can be grouped in folders of their own (see [Smart folders](#smart-folders));
- **Tags**, at the bottom, as pills: a click filters the tag pages, a right-click renames or deletes a tag (after confirmation, since the tag is erased from the text of its notes), and a reset button clears the picked tags. On a phone, the drawer stays open while you pick them;
- **Trash**, **Light / dark mode** and the collapse button. In system mode there is no light / dark button: the system decides.

Settings > Appearance > **Navigation** shows or hides each list (the same on every device), and from Normal reorders them by dragging (a handle to the left of each row); hiding the folders is a Normal feature too. The browser tab shows "Tide - " followed by the title of what is open.

## Folders

A folder lists its items as a **list** (with sortable column headers: name, created, modified) or a **grid** of tiles. The choice is stored on the account.

- **Moving**: drag an item onto a folder, in the view or in the sidebar; or **Move to…** from the right-click menu, which searches the folders by path.
- **Selecting**: ⌘-click adds or removes an item, ⇧-click selects a range, **⌘A** selects all, and a **dragged square**, started on the empty space or on the blank part of a row, selects what it covers. The footer shows the count, a right-click on a selected item moves, exports or deletes the whole selection, **Delete** or **Backspace** removes it, and dragging a selected item takes the whole selection along. **Esc** cancels.
- **Selecting with a finger**: a long press opens a row's menu; moving on drags the row, or the selection, into a folder; holding longer enters a **selection mode**, with a checkbox on each row. Taps check rows, a drag from the checkboxes draws the square, and **Done** at the top leaves.
- **Sorting and filtering**: one menu in the footer sorts by name, date created, date modified or pinned (pinned notes and favorite folders), pinned first or last, and filters folders or notes. A click on a sort goes ascending, a second descending, a third turns it off. Sorts add up, the first turned on deciding first, each showing its way and its rank; **Reset** clears them. Folders always come before notes. Stored on the account, the same on all devices.
- **Undo**: **⌘Z** takes back the last move or deletion, **⌘Y** does it again, outside a field or the editor.
- **Right-click** (or long press): a note or a folder has the same menu wherever it shows. On a folder: open, new note, new folder, **Copy**, add to favorites, rename, move, **Export** (this folder alone, as a zip with its subfolders and its images) and delete. On a note: where to open it (see [Tabs and panels](#tabs-and-panels)), **Copy**, pin, lock, share, move, export and delete. **Copy** puts the link, the ID or the title (a folder's name) on the clipboard, over HTTPS only. The empty space of a folder offers new note, new folder, sort and copy. In Advanced, a folder is also renamed from the ⌘K palette. A note found in the palette has the same menu from its **…** button, a right-click or **→**.
- **Preview** (Advanced, from 1024 px): the preview button of a folder, a tag or a search shows a read-only pane beside its list. A click on a note shows it there with its tags (a `[[link]]` in it shows its note in turn); its padlock unlocks it for editing in place, and a double click opens it in the editor.
- An empty folder directly offers to create a note or a folder.
- Two folders in the same folder cannot share a name, in any case (`Projects` and `projects` clash). Notes can.
- A pinned note shows a pin on its card and row.
- Coming back from a note, a folder, a search, a tag page or the trash keeps its scroll position.

## Tag pages

A tag's page lists (or shows as a grid) the notes that carry it. The sidebar's tags filter it: a click includes a tag, a second excludes it, a third leaves it (the filter is in the address). The header has a menu (export its notes, create a smart folder from its tags, rename or delete a single tag) and a **+** that opens a new note with the included tags. Its notes can be selected, exported and deleted like a folder's.

## Smart folders

A smart folder is a search replayed at each opening: tags (each flipped by a click between **must have**, **one of** and **without**, with a choice between all or at least one), included or excluded folders, creation and modification dates, and a text. It appears in the sidebar like a favorite, can be reordered by dragging, can be put in a **group** (a folder of smart folders), and its menu exports the notes it finds as a zip. It is created from the **+** of its sidebar section and managed in Settings > Content. Requires the Normal plan.

## Tabs and panels

In Normal, notes are kept in **tabs**: a note opened replaces the tab of the one shown, **Open in a new tab** opens one of its own, tabs are reordered by dragging, and a tab's menu closes the others.

In Advanced, the editor opens **panels** side by side, up to four (two below 1700 px, three up to 2500 px, four beyond), each with its own tabs:

- a note's menu offers **Open in the editor** when no other note is open or this one is already on screen, else **Open on the left** or **Open on the right** (**on top** or **below** on a phone);
- ⌘ + click on a `[[link]]`, a tab or a note of the sidebar opens it on the right (below on a phone);
- drag a tab to another panel's bar to move it, or onto a panel's edge to open a new panel there; a panel goes with its last tab;
- panels resize by their handles, and their widths are kept;
- a narrower window folds the panels that no longer fit into the last one, nothing lost;
- on a phone or a narrow tablet the panels stack.

## The footer

Every page has the same footer: the path on the left, one **status tag** in the middle, the page's tools on the right. On a note, the tag says **Saved**, **Saving…** or **Not saved**; on any page it says when you are offline or the network is slow. On a phone the tag is an icon alone, and the path is a single folder button whose menu holds the parent folders, back and forward.

A note's tools are its word count (Normal), **Lock**, **Pin**, **Versions** ([History and merge](History-and-merge)), **Source mode** and **Focus mode** (Normal, large screens). Those that do not fit go into a **⋯** menu.

## Trash

Deleted notes and folders stay there for the time chosen in Settings > Data (30 days by default), then are erased. **Restore** puts an item back in its place, the cross deletes it permanently (with what went with it, after confirmation), **Empty** erases everything.

## Live changes

What an agent, the CLI or another device changes shows at once in the open app: the lists, the sidebar and the search read again, and the open note follows when nothing typed waits, or a banner offers to merge ([History and merge](History-and-merge#writing-from-two-devices)).

## Offline and slow networks

A service worker keeps the app's shell, the icons, the images and the last answer of what you read, so the app opens and reads without a network. It also loads the pinned notes and the most recent ones ahead (**Offline notes** in [Settings](Settings#data)). A failed save is sent again when the network comes back or the page becomes visible again, and a text not sent yet survives a reload, or a tab the phone closes: it goes when the note is opened again. API calls time out after 10 s, and the footer's tag says offline or slow network instead of error messages.

## On a phone

On a small screen, the sidebar becomes a drawer, opened by the button at the top left, the list preview sits above the list, and the panels stack, with a bar to resize them. The app stays clear of the notch, the rounded corners and the home bar.

![The app on a phone](images/app-telephone.png)
