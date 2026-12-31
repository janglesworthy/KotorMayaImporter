# Tutorial: your first editing session

About 20 minutes. At the end you loot a chest *you* stocked, in the real
game. It uses Dantooine's Jedi Enclave (`danm13`), but any level works.

## 0. Once

Install the editor as `README.md` says. For testing, also
turn on the game's console: in `swkotor.ini`, under `[Game Options]`, add
`EnableCheats=1`.

Then open **KotOR > Asset Browser** and press **Make Pictures**. The
pictures come from *your* game, so they can't be shipped. It runs in the
background; go straight on with step 1.

## 1. Import a level

1. **KotOR > Level Editor**
2. Set *KotOR folder* to your game folder, the one with `chitin.key`.
3. Type `danm13` in *Module* and press **Import Level**.
4. After half a minute or so the courtyard is there, and the panel lists
   what you can move.

## 2. Look around

- The coloured cubes are markers: **blue** waypoints, **yellow** sounds,
  **green** stores, **white** items. *Marker size* scales them.
- Clicking any part of an NPC selects all of it.
- **KotOR > Level Outliner** lists everything in the level.
- **Right-click** an NPC, a prop or a marker: *Edit Template* is at the
  top of Maya's menu.

## 3. Move something and export

1. Click a blue cube. The panel shows where it is and which way it faces.
2. Move it with Maya's Move tool, or type a new X.
3. **Check Changes** shows exactly what would change in the file.
4. Set *Output folder* and press **Export Module**. A new `danm13.rim` is
   in your output folder. Nothing in the game has changed yet.

## 4. Test it in the game

1. **Make a backup** of `<game>\modules\danm13.rim`.
2. Copy your exported `danm13.rim` over it.
3. Start the game, load a save, press `` ` `` and type `warp danm13`. The
   console is invisible, so you type blind.
4. Done? Copy your backup back, and the game is as it was.

## 5. Place a chest

1. **KotOR > Asset Browser**, then *Objects > Containers*.
2. Drag a footlocker onto the floor in the viewport, or press **Place**
   and click the floor. Move it where you want it.
3. Press **Export Module** in the Level Editor. Your chest is now in the
   file from step 3, together with the waypoint you moved.

## 6. Fill the chest

1. Right-click a chest and choose **Edit Template**.
2. On the *Loot* tab, press **Browse Items...**, search "blaster", and
   add one.
3. To change its price, select the row and press **Edit Item
   Numbers...**
4. Press **Save for This Object**. Only this chest changes: it gets its
   own copy of the template.
5. Copy the exported file into the game and loot your chest.

## 7. Give an NPC something to drop

Right-click an NPC, choose **Edit Template**, and add an item on the
*Inventory* tab. Leave *Added items can be looted from the body* on, and
save.

## 8. Make a new template

Change what you like on the *Fields* tab, then press **Save as New
Template...** and give it a name. No object in the level changes.

## 9. Where things are

| What | Where |
|---|---|
| Exported levels and template edits | Your output folder |
| Pictures | `Documents\KotorLevelEditor\asset_thumbs` |
| Placed objects you have not exported | In your Maya scene |

**Always back up a module file before you replace it.**
