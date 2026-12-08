# Graph

The graph maps your notes by what they share: a **tag** or a `[[link]]`. Open it from the **Graph** entry at the top of the sidebar, or from **Show the graph** in a note's related notes or its context panel.

## How to read it

The graph is a grid of shaded squares. Each square holds the notes that sit close together; the darker a square, the more notes it holds, and a legend gives the number of notes each shade stands for at the current zoom. Notes that share tags are placed near one another, a rare tag pulling its notes harder than a tag everyone carries.

- **Hovering** a square shows a card with the notes it holds, and lights the tags they carry. In Advanced, lines join it to the squares its notes link to by `[[links]]` or share a tag with; Settings > Appearance chooses which lines.
- Tags are labeled for the hovered square, or for the open note. In Advanced, the main tags stay labeled at rest, and a switch in Appearance turns that off.
- A click on a note opens it.
- On a touch screen, a long press on a square shows its card and lines.

## Moving around

- **Drag** the background to move.
- **Zoom** with the wheel, by pinching the trackpad or with the + and − buttons: each step splits a square in four, from 25 % up to 3200 %, no deeper than needed for a square to hold two notes. **Recenter** restores the starting view.
- The pointer reaches the nearest square from the space around it (10 px with a mouse, 16 px with a finger).

## Where the layout comes from

The server computes the layout and keeps it: all devices see the same graph, and a modified note only moves what changed. The first time, a large account waits a few seconds ("Placing the notes…").

## From a note

Under a note, and in the context panel, the **related notes** list its links, its backlinks and the notes with the same tags. **Show the graph** opens the full graph with the note highlighted, and the path at the bottom leads back to its folder. The panel's mini-graph shows the note and its neighbors, and updates without reloading when a link is added or a note renamed.

In the terminal, `tide graph` walks between notes that share tags ([CLI](CLI)).
