# Help & Reference

Quick answers first, then a reference for every window.

## FAQ

**Does this modify my game?** Never by itself. Edits are saved as
copies of the originals, and exports go to a folder you choose.
The only way a change reaches the game is you copying an exported
module into `<game>\modules\` — which you can always undo by
restoring your backup.

**Why did my save say "refused"?** The editor checks every save
against the original game data and refuses anything it cannot verify
(a name that's already taken, an item that doesn't exist, a value that
doesn't fit the field). The message says exactly what to fix — nothing
was written.

**I copied my export into the game and nothing changed.** Three things
can hide it:

1. *A `.mod` file.* If `modules\<module>.mod` exists, the game uses that
   and never opens the `.rim`. Some mods and patches install one. Move
   it somewhere else first. The export warns you when it sees one.
2. *A saved game.* A save remembers every level it has been in. Load a
   save from before your first visit to that level.
3. *A file in `Override`.* A template or `.git` there wins over the one
   in the module. Move it away while you test.

**How do I start an export over?** Exports into the same folder add up,
so the second one keeps the changes from the first. To start from the
original level again, tick *Start over* or pick an empty output folder.

**Can I undo?** Ctrl+Z works for anything you do to markers, and for
placing one object or character. Importing a whole level can't be undone;
use File > New Scene. If an import fails, the scene goes back to how it
was.

**I deleted a marker. Is the object gone from the level?** No. Deleting
a marker only removes it from your Maya scene. The export tells you
which markers are missing.

**Why is this thing read-only?** Some things can't be edited yet: where the game put its
NPCs, props and doors, names and descriptions, item damage, and
triggers, encounters and cameras.

**How do I open the in-game console?** `EnableCheats=1` under
`[Game Options]` in `swkotor.ini`, then press `` ` `` in game and type
blind (e.g. `warp danm13`).

## Marker colors

| Color | Meaning |
|---|---|
| Blue | waypoint |
| Yellow | sound |
| Green | store |
| White | ground item |
| Purple | placed object (pending) |
| Red | placed NPC (pending) |

## Level Editor

- **Import Level** brings in the module you typed or picked. **Detect**
  finds a level that is already in the scene.
- **Waypoints, Sounds, Stores, Items** list everything you can move.
  Click one to select it; double-click to frame it. Move it in the
  viewport or type a position below the list.
- **Add +** lists the templates you can place. *Place on Level*, then
  click the ground (Esc cancels). What you placed is written with the next
  export.
- **Check Changes** shows exactly what an export would change, and
  writes nothing. **Reset Selected** and **Reset All** put markers back
  where the game has them.
- **Export Module** writes the level into your output folder: moved
  markers, placed objects and template edits together.
- **Start over** leaves out what earlier exports and template edits put
  in that folder. The old file is kept next to the new one.
- *Marker size*, *Effect markers*, *Snap to floor* and *Walkmeshes* only
  change the view. Walkmeshes are the
  surfaces the game walks on and bumps into, shown as a teal layer.
- Rooms, doors and props show the light the game baked into them. Maya's
  lights and *Use All Lights* change people and creatures, not rooms.

Placed objects are stored in the scene. Save it, open it another day,
and go on. An object you copy with Ctrl+D is exported too.

## Asset Browser

- Pick a kind on the left, or search at the top.
- Drag a card into the viewport, or press **Place** and click the
  ground. Double-click does the same as Place.
- *Group look-alikes* makes one card for templates with the same look.
  The list next to the name has all of them.
- *Show all* also lists what can't be placed in this level, and why.
- **Edit Template**, also with a right-click, opens the Template Editor.
- **Make Pictures** draws the cards from your own game. It runs in the
  background, once, and goes on where it stopped if you close Maya.
- **Refresh Placed Models** makes the models under your placed objects
  again. **Rescan** reads the game's modules again.

## Level Outliner

Everything in the level: NPCs, props, doors, markers and more.
Selecting here selects in the viewport, and the other way around.
Double-click frames it. Click *Shown* to hide something. Right-click to
edit its template or put it in a folder. Folders and hiding are only for
you; they are never exported.

## Template Editor

Right-click an NPC, a prop or a marker and choose *Edit Template*, or
open it from the Asset Browser.

- **Fields**: double-click a value to change it. Numbers are checked
  against what the game accepts.
- **Loot** or **Inventory**: add items, remove them, or change an item's
  cost, stack size and charges. For NPCs, *Added items can be looted*
  makes them drop.
- **Save for This Object** writes a changed copy and makes only the
  chosen object use it. All others stay as they are.
- **Save as New Template...** writes the copy under a new name. Nothing
  in the level uses it yet.

Both write into the Level Editor's output folder and add to what is
already there.

## Item list

All 566 items of the game, with names and descriptions. Open it with
*Browse Items...* in the Template Editor.

## Commands

For Maya's command line. `kotorUiV1 -window levelEditor` opens a window (`importer`,
`assetBrowser`, `outliner` work too). `kotorUiV1 -place footlker001
placeable -at 85 124 8.8` places something at a position in the game's
own coordinates.

## Troubleshooting

| Symptom | Fix |
|---|---|
| KotOR menu missing | Windows > Settings/Preferences > Plug-in Manager: tick *Loaded* and *Auto load* for `kotorImporterV114` |
| Maya asks whether to allow the plug-in | Press Allow. Maya asks this for every plug-in it does not know yet |
| Import Level fails immediately | Check the install path; the folder must contain `chitin.key` |
| Detect finds nothing | There's no imported level in the scene — use Import Level |
| Cards show a letter instead of a picture | Press **Make Pictures** in the Asset Browser. Things without a model keep the letter |
| "already exists" when saving a new template | Pick another name |
| Placed NPC isn't interactive in game | Known beta limitation — added NPCs render but don't respond yet |
| Game shows old data after deploy | Look for `<module>.mod` in the game's `modules` folder, files in `Override`, or a save that has already visited the level (see the FAQ) |
| Import says the viewport is set to DirectX 11 | Preferences > Display > Viewport 2.0: choose *OpenGL - Core Profile*, then restart Maya |
| A `KotOR import:` warning names a door, texture or character | That one piece was skipped or simplified. The rest of the level is fine |
| Files end up in a folder with a slightly wrong name | Use an output folder with plain letters |
| Want the game back to stock | Restore your backed-up module files |
