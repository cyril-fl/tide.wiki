# Plans

An account has a **plan**, chosen in Settings > General. Plans are not about payment: they are a progression of use, so a new account sees a simple app and turns on more as it needs. Each plan includes the ones before it, and it is stored on the account, so it follows it from one device to another.

| Plan | For | Stored as |
|---|---|---|
| **Light** (default) | Writing, linking and finding notes | `base` |
| **Normal** | Everyday use of a larger collection | `pro` |
| **Advanced** | Power use: panels, previews, maintenance tools | `ultra` |

Settings > General compares the plans feature by feature, grouped into Display, Editing, Navigation and Data; the account's plan is the highlighted column.

![The comparison table of the plans](images/app-formules.png)

## Light

Everything needed to write and link notes:

- folders, favorites, pins, the trash, search and the ⌘K palette;
- the editor: markdown, the `/` menu, tables, callouts, code highlighting, Mermaid diagrams and LaTeX formulas, the source mode, the padlock, snippets, images, attachments and link cards ([Editor](Editor));
- `[[links]]`, `![[inclusions]]`, backlinks and `#tag` suggestions ([Titles and tags](Titles-and-tags));
- **copies** of a note and merging them back, from its **Versions** menu ([History and merge](History-and-merge#copies-and-merging-back));
- the [graph](Graph);
- themes, import and export, and the usage bar of the storage.

## Normal

Adds what an everyday use wants:

- a **New note** button in the sidebar;
- **tabs**, the **focus mode**, the **context panel** (outline, related notes, history, mini-graph) and the **word counter**;
- the **version history**: compare and restore ([History and merge](History-and-merge));
- **smart folders**;
- `[[` suggestions sorted by shared tags, and the palette's **Move to…**, **Rename** and **Change theme**;
- the settings as a sidebar, one page per section;
- reordering and hiding the sidebar's lists, including the folders;
- **note previews** in the grid view.

## Advanced

Adds the tools for a large vault:

- **panels**: up to four notes side by side, listed in the sidebar's **Open** section;
- your own **agent skills** ([Agents](Agents#skills));
- the **list preview** beside a folder, a tag or a search;
- **replace in every note** (`tide replace`);
- the list of **broken links** and the list of **stored files**;
- sorting the snippets, and the graph's hover lines and always-visible tags.

## How a plan is enforced

The API refuses the routes of a feature to the plans without it, so the CLI and the agents obey the same plans as the app. A plan is only a gate on features: it never hides or encrypts notes. Tables and callouts already written stay readable and editable in every plan.

The list is `domain.Features` in `core/domain/users.go`, one entry per feature with the first plan that has it; see [Contributing](Contributing#add-a-setting).
