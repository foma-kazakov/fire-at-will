# Fire at Will: Game Design

Knowledge base for the game, extracted from the original design conversation (19 Oct 2026, artifact version 82).

## The game

A tower defense game. You place towers on grass tiles beside the road, and enemies walk the road toward your base. Each enemy that reaches the base costs a life.

- **Device choice:** at the start the player picks Computer (horizontal map) or Phone (vertical map). Every level has both layouts.
- **Main menu:** Play, Settings, Units, Powers, Encyclopedia, Achievements and DLC, plus a gem counter. Testing is not in the game: it is the separate **Fire at Will Testing** app (see below).
- **Campaign map:** an island with 7 regions of 6 levels each. Only the levels listed below are built so far; unbuilt levels show an X.
- **Gems:** earned the first time you win a level (+5). Spent on units and slots.
- **No stars:** a level is simply beaten or not (beaten levels show a ✓ on the map). Star ratings were removed on 20 Oct 2026. Beating a level unlocks the next one.
- **Waves:** you can call the next wave early once 2/3 of the current wave is gone. Each wave pays a gold bonus when it's fully cleared. Otherwise the next wave starts by itself 4 seconds after a clear.
- **Halloween island (added 22 Oct 2026):** a separate dead-land island west of the Dark Forest (in the phone layout it sits above). Three locations on its trail: **The Graveyard** (3 levels), **Pumpkin Farm** (4) and **Ashen Wastes** (2, the 9th is a boss; ash and coal ground with thin magma cracks and lava waterfalls into the sea). **Wretched Woodland** (darker grass, horror-movie trees) holds 2 extra level spots shown as faint "?" marks; they'll appear once a certain level is cleared (rule still to come, hook `wretchedOpen()`). None of the island's levels are playable yet: the user will send new tiles and build them. Location names are placeholders. The island is Halloween DLC: it only appears once [dlc/halloween.json](../dlc/halloween.json) (`"map": "halloween"`) is dropped on the DLC screen or put in the desktop DLC folder (`halloweenOn()`). Data: `ISLE_REGIONS`, `ISLE_COAST`, `WRETCHED_SLOTS`; island levels aren't in `LEVELS` yet, so saved progress is untouched.
- **Glowshroom Valley (Shroomed DLC, added 22 Oct 2026):** a small night island off the bottom-right corner of the campaign map (bottom-right in the phone layout too; the map grows to make room). Dark blue grass `#1B2B52`, a slightly lighter path `#455C92`, a moonlit beach, drifting glowing spores. Trees are big white glowshrooms with glowing light-blue spots of different sizes, 3 looks (`glowcap`, `glowshelf`, `glowtwin` in `TREE_KINDS`/`SHROOM_CAPS`). 5 level spots (X, not built) plus 1 extra "?" spot (`SHROOM_SLOT`, hook `shroomExtraOpen()`). Any map on the valley grass plays at night (`drawNight`: darkened land, the mushrooms' spots glow through), in the game and the sandbox, and its random trees grow as glowshrooms. Sandbox gets a "Glowshroom Valley" tab (Glowshroom tool) and the valley colours on the sliders; slider colours only show for installed DLCs. Gated by [dlc/shroomed.json](../dlc/shroomed.json) (`"map": "shroomed"`, `shroomedOn()`). Data: `SHROOM_REGIONS`, `SHROOM_COAST`. Valley blocks (sandbox "Glowshroom Valley" tab, 22 Oct 2026): **Glowshroom path** (road decor, little glowing fungi along the sides and sometimes the middle; `shroomPaths`), **Glowshroom house** (2×2 giant mushroom, door at the foot of the stem, lit windows in the cap, blocks building; `shroomHouses`), **Fungi corpse** (1 tile, a fallen knight with shield, sword and plumed helm overgrown with glowshrooms, 2 looks, blocks building; `corpses`). **Glowshroom forest** is still to come (details from the user). Valley enemies (22 Oct 2026, region `glowshroom`): **Fungling** 50 HP, speed 1.7, reward 5; swarms of 5–8 pop out of a random glowshroom house door or glowshroom-path tile once a third of each wave is out (`funglingWave`). **Glowshroom Warrior** 120 HP, speed 0.95, reward 14, hits units ×1.5; on death a spore burst deals 35 to your units within 1.5 tiles and poisons them 3 s. **Glowshroom Abomination** 400 HP, speed 0.45, reward 28; when one of your units is 0.5–2.5 tiles ahead of it on its line it stops and throws a glowshroom every second (4 damage + 5 s poison). Numbers beyond the HP were Claude's picks.
- **Devil's Docks (DLC, added 21 Dec 2026, foma):** an area north-east of the Deserts, above them: misty shallow water (murky teal under drifting mist, `docksArea`/`docksMist`) with small dark burnt islands scattered over it, 5 of them with a level spot (X, not built yet) linked by a faint ember trail; the islands have broken burnt piers and red lanterns, plus 6 bare rocks. With the DLC in, the campaign map gets `DOCKS_OFF` (330) of sea added along the top. Data: `DOCKS_SHALLOWS`, `DOCKS_ISLES` (main-map coordinates, y negative). Gated by [dlc/devils-docks.json](../dlc/devils-docks.json) (`"map": "docks"`, `docksOn()`). Levels will come from foma later (no `LEVELS` slots yet; when they arrive, push them after the Pumpkin extra and before `TEST_SLOT` so progress keys don't shift). Sandbox gets a "Devil's Docks" tab with Sea and **Dock** (`docks` in the level code, always a subset of `seas`): a wooden dock on posts over a sea tile; the water under it is drawn darker; docks next to each other (or to land) join into one pier, a lone one gets a mooring post. You can build towers on a dock (Claude's pick; sea tiles otherwise block building). A Bridge on the same tile still makes a shore instead.
- **Halloween style (skin pack, 25 Oct 2026, foma):** once the Halloween DLC is in, a "🎃 Download Halloween style" button sits above the campaign map and downloads `halloween-style.json` (`HSTYLE_PACK`, also in `dlc/`, DLC field `"style": "halloween"`). Dropped on the DLC screen, it turns the button into a "🎃 Halloween style" on/off switch (on by default; the DLC card has a switch too; stored as `style` in `fireAtWill.dlc`). While on (`HSTYLE`): towers are repainted through `hCol` (greens to purple, sandbags/wood/brass to pumpkin orange, skin to ghoul green, blues to ghost-fire green) and each gets a lit jack o' lantern, buildings a cobweb; ordinary enemies wear costumes (grunt pumpkin head, runner witch hat, gunner skull, thief vampire, brute/husker Frankenstein head, rat red eyes; island, ashen, shroom, forest creatures and bosses unchanged); field/forest trees grow as autumn and graveyard trees, bushes go autumn red, the ground gets a purple dusk with little pumpkins and candles, bats fly over and bullets glow green. Art only, no gameplay change.
- **Graveyard level 1, Restless Graves (22 Oct 2026, map by the user):** the first playable Halloween island level. Island levels live in `ISLE_DEFS` and get `LEVELS` slots after every other level (`ISLE_IDX`, all 9 reserved; Restless Graves is index 45) so saved progress never shifts; `TEST_SLOT` now sits after them. The island's first level opens as soon as the Halloween DLC is installed, each next one when the one before is beaten. Balance (Claude's picks): 450 gold, 20 lives, hp ×1.6, speed ×1.05, 10 waves of zombies, skeletons, zombie grunts, skeleton knights from wave 5 and gravediggers on waves 7 and 10; the 14 graves let out a zombie each on the last wave. **Graveyard trees:** dead tree (with a crow), weeping willow, cypress (`GRAVE_KINDS`); on graveyard grass ordinary trees draw as these (oak to dead tree, apple to willow, birch to cypress; `treeKindHere`), and random sandbox trees there are graveyard ones.
- **Graveyard level 2, Mourners' Crossing (23 Oct 2026, map by the user):** large map, 3 spawns, 2 bases, a walled graveyard that sends the dead out all game, 2 abandoned houses and 27 graves (27 zombies on the last wave). Opens after Restless Graves. Balance (Claude's picks): 600 gold, 20 lives, hp ×1.75, speed ×1.05, 12 waves building to skeleton knights and gravediggers. Unlocks Footmen.
- **Graveyard level 3, The Last Vigil (24 Oct 2026, map by the user):** the Graveyard's last level. Large map, 4 spawns (three from the top, one from the pumpkin-field corner on the right), 3 bases guarded by 6 candle shrines, a walled graveyard, a crypt, 6 abandoned houses, 3 jack o' lanterns, 7 bone piles, 4 open graves (4 zombies every wave) and 23 graves (23 zombies on the last wave). Opens after Mourners' Crossing. Balance (Claude's picks): 700 gold, 20 lives, hp ×1.85, speed ×1.05, 13 waves; pumpkin bombers join from wave 5, gravediggers on waves 6, 9, 11 and 13.
- **Pumpkin Farm level 1, Harvest Moon (24 Oct 2026, map by the user):** small map, 2 spawns (top and right), 1 base, two big corn fields (the right road runs through one), thorny paths near both spawns, a well, 7 pumpkins and 4 jack o' lanterns. Opens after The Last Vigil. Balance (Claude's picks): 500 gold, 20 lives, hp ×1.8, speed ×1.05, 10 waves of zombies, zombie grunts, skeletons, lots of pumpkin bombers, marching jack o' lanterns from wave 5 and skeleton knights from wave 7; the well's tumorlings start on wave 3 (default).
- **Pumpkin Farm level 2, Scarecrow Rows (24 Oct 2026, map by the user):** 4 spawns (three hidden in corn), 2 bases, three big corn fields, thorny paths on most of the roads, a well, 12 pumpkins and 3 jack o' lanterns. Opens after Harvest Moon. Balance (Claude's picks): 550 gold, 20 lives, hp ×1.85, speed ×1.05, 11 waves; pumpkin bombers from wave 2, marching jack o' lanterns from wave 5, skeleton knights from wave 7, one gravedigger on wave 9.
- **Pumpkin Farm level 3, Old Barn Road (25 Oct 2026, map by the user, name Claude's):** large map, 3 spawns (one hidden in corn) to 1 base, thorny paths, 2 wells, a barn, 2 scarecrows, 3 jack o' lanterns. Claude's balance: 600 gold, 20 lives, hp x1.9, speed x1.05, 12 waves; corn runners on waves 2, 5, 8, 11, 12, farmers from wave 3, gravediggers on wave 9; the barn opens on waves 4, 8 and 11 (`barnWaves`). Beating it unlocks the **Pumpkin Farm** tower.
- **Pumpkin Farm level 4, Headless Hollow (25 Oct 2026, map by the user, name Claude's; boss level):** large map, 3 spawns to 2 bases, a Pompeii pyramid on an ashen strip along the west edge (undead every wave), a thorny path through a big corn field, 5 jack o' lanterns. Claude's balance: 800 gold (extra for the pyramid's undead), 20 lives, hp x2, speed x1.05, 13 waves; the **Headless Rider** comes 30% into wave 13. Level defs can now set `boss:true` (big skull node on the map, `boss` on the level).
- **Pumpkin Farm extra level, The Lantern Field (25 Oct 2026, map by the user, name Claude's):** the 5th spot on the Pumpkin Farm (`PUMPKIN_SLOT`, level `PUMPKIN_X` after the valley's levels so progress never shifts). Claude's unlock rule: a faint "?" until Old Barn Road is beaten, then an orange ★ node (`pumpkinExtraOpen()`). Large map, 5 spawns to 3 bases, 297 corn tiles (51 of 79 road tiles hidden), 10 jack o' lanterns, a well, 2 scarecrows; only ~64 buildable tiles. Claude's balance, softer because of that: 750 gold, 25 lives, hp x1.75, speed x1.05, 12 waves; corn runners on waves 2, 5, 7, 10, 12, farmers from wave 3, jack o' lanterns from wave 4, gravediggers on wave 9.
- **Sandbox spawns and spawner routes (23 Oct 2026):** any number of Spawns can be placed (the old cap was 4). With routes shown, every other spawner (graves, open graves, bones, jack o' lanterns, sewers, graveyards, crypts, abandoned houses, glowshroom houses and paths, egg sacs) draws a lilac dashed route: straight to the closest bit of road, then along it to a base, the same way the game sends them (`roadFrom`).
- **More Glowshroom Valley blocks (23 Oct 2026, picked by the user):** **Glow pool** (1 tile on grass, blocks building; works like a well: from wave 2, every 9 s, 2–3 funglings crawl out and walk to the nearest road; route shown in the sandbox; `glowPools`). **Puffball** (1 tile on grass, blocks building; when a tower shoots an enemy within about a tile of it, it bursts and blinds (disables) the towers on the 8 tiles around it for 4 s, then regrows in 30 s; `puffballs`). **Mycelium path** (road tile of glowing roots; enemies on it heal 5 HP/s up to full; `myceliums`). Numbers are Claude's picks.
- **Flatcap Golem (23 Oct 2026, designed by the user):** Glowshroom Valley enemy, 300 HP (user), speed 0.75, reward 30 (Claude's picks). When a Backup soldier or the Heavy Force tank comes within 1.6 tiles it digs in (`burrows`, `under`), stops, and the running units pass over it without fighting; it surfaces about 0.75 s after they have gone. Towers still hit it while it's dug in. No natural spawner yet.
- **Fixes (23 Oct 2026):** glowshroom paths are pure decor again (no fungling swarms from them, no route shown; swarms come only from glowshroom houses). The sandbox has one **Forest** block (Plains tab) that takes the look of the grass it grows on (`forestLook`: dark pines on dark grass, leafy on light grass; old webbed forests stay webbed); the Plains forest and Webbed forest tools are gone. Backup soldiers, Heavy Force and alchemists each pick a road at random among the roads they could take, weighted towards roads with more enemies (`pickRoute`: weight 1 + 3 × enemies on that road), instead of always the first route.
- **Glowshroom Valley levels (23 Oct 2026):** the valley's 5 levels sit after the island levels in `LEVELS` (`SHROOM_DEFS` / `SHROOM_IDX`, `shroom:true`, each opens once the one before it is beaten and the Shroomed DLC is in), so progress keys never shift; the hidden test slot moved after them. Level 1 **Glowcap Hollow** (foma's map): 450 gold, 20 lives, hpMul 1.5, 10 waves. Funglings and Warriors first, the Abomination from wave 6, Flatcap Golems from wave 8. Levels 2 to 5 and the extra spot are still waiting for foma's maps.
- **Glowshroom house mix and the Puffball enemy (23 Oct 2026, foma's odds):** once per wave, a third of the way in, a glowshroom house sends 2 to 5 mushrooms instead of 5 to 8 funglings: fungling 55%, Glowshroom Warrior 20%, Puffball 15%, Abomination 10% (`HOUSE_MIX`). The **Puffball** (`puffer`) is now also a walking enemy: 70 HP, speed 0.85, reward 8; when it dies it bursts and blinds every tower within 1.5 tiles for 4 seconds (`puffPop`). The puffball block in the sandbox stays as it was.
- **Glowcap Hollow rebalance (23 Oct 2026, foma):** 7 waves of funglings and Glowshroom Warriors only; the first 2 warriors join in the middle of wave 3 (a wave group can take a 4th number, `W(type,count,gap,0.5)`, for where in the wave it comes). A level can set its own glowshroom house mix with `houseMix` (third number = first wave it can appear); here houses send funglings 75% and, from wave 4, warriors 25%.
- **A forest for every biome (23 Oct 2026, foma):** the one Forest block takes the look of the location whose grass is closest to the map's (`forestLook`, `FOREST_BY_REGION`, `paintBiomeGrove`): Fields leafy trees, Dark Forest pines, Deserts cactus thicket, Mountains snowy pines, Jungle palms, Scorched Depths burnt trees with embers, Kingdom apple trees, Graveyard gnarled mossy trees, Pumpkin Farm autumn trees, Ashen Wastes pale ash trees, Wretched Woodland drooping pines with eyes, Glowshroom Valley tall glowshrooms. Each has its own forest floor colour (`FOREST_FLOOR`). Webbed forest stays as it was.
- **Flatcap fixes (23 Oct 2026, foma):** units running over a dug-in flatcap are drawn on top of it (`drawAlly` is called again after the enemies for units within 1.2 tiles of one). A frozen flatcap cannot dig in; one frozen while dug in stays dug in until it thaws (foma's correction). Freeze it before your units arrive.
- **Sandbox tidy and mycelium redesign (23 Oct 2026, foma):** the Lake tool moved from the Plains tab to the Dark Forest tab (next to Lake spawn). Mycelium paths: after foma turned down a braided-rope version, they are a mat of glowing roots spread over the whole tile: three long roots from edge to edge forking into finer threads, with softly breathing swellings where they fork. No moving sparks.
- **Beach tab (23 Oct 2026, foma designed, Claude picked numbers):** a sandbox-only location, always there (no DLC, no campaign island). **Sand** paints tiles as the `beach` location (`BEACH_REGIONS`, stored in `biomes` like the Biome brush; tap again to remove); sand has wind ripples, shells, pebbles, starfish and seaweed instead of grass tufts and flowers. **Sea** is a lake tile marked as sea (`seas` ⊆ `lake`), so nothing is built on it, but it never sends tumorlings, gets no piers and draws as blue sea with lapping surf (`freshLake`, `drawSea`). **A Bridge on the sea becomes a shore**: a strip of sand with surf on both sides (`drawShore`). **Rock**: on sand every tree draws as one of 3 boulders (`BEACH_SWAP` in `treeKindHere`); still clears for 100 gold. **Crab nest** (1 tile, `crabNests`): from wave 2, every 8 s, 1–3 **Crabs** (75 HP, speed 1.1, reward 7) scuttle to the nearest road; on sand a crab digs in and runs 2.5 tiles underground at double speed, unseen and unshootable, then waits 4 s before digging again (`sandUnder`). **Beach ball** (1 tile, `beachBalls`): splash damage within half a tile of it, or any enemy dying within 5 tiles, makes it explode once and stun 4 random towers for 10 s. Later the same day foma had the Beach path block and the whole-map Beach colour on the Grass/Path sliders taken out again.
- **Biome brush (23 Oct 2026, foma):** a sandbox basic tool next to the Eraser. Pick a location in the 'Paint as:' row (DLC locations only when their DLC is on) and drag over tiles: they take that location's grass, road colour, ground details, forest look, and a tree on the tile regrows as that place's tree (graveyard trees, glowshrooms). 'Map grass' or the Eraser turns a tile back. Each painted grass is laid over the map's as one patch, blurred as a whole, so joins and inside corners are smooth (foma reported notched corners with the first per-edge fade). Stored in level code as `biomes:[[r,c,regionId],...]` (`biomeTiles`, `themeAt`, `groundAt`); old codes load unchanged and the phone flip turns the tiles too. Whole-map effects (night in the valley, ambience) still follow the map's own grass.
- **Faded biome borders (15 Dec 2026, foma):** on any map with two kinds of grass (a `split` level like Edge of the Wood, or Biome-brush tiles) the kinds fade into each other over about a tile instead of meeting on a hard tile edge. `themeAtPx(x,y)` looks up the grass under a pixel after nudging it by a smooth wobble plus grain; the ground colour is laid in quarter-tile bits with it and blurred, every texture bit (flecks, tufts, blades, clover, flowers, farm weave and straw, pumpkin vines) picks its own grass that way so both kinds mingle at the border, and the road colour fades the same way where it crosses (blurred, clipped to the road). Maps with one grass draw exactly as before. Trees and forests still follow their own tile.
- **Sandbox layout (23 Oct 2026, foma):** a strip at the top with the canvas sizes and Back; the building materials (location tabs and their blocks) across the top under it; the Waves window on the left (always open, every change saved with the map at once; the old separate Waves control screen is gone); the map in the middle (waves and tools windows match its height; the waves list scrolls); a Tools window on the right, 310 px wide; the material blocks are big, centred buttons (Path, Spawn, Base, Eraser, Biome brush and its picker, Description, Routes, colours, Play, level code). Under 1150 px wide it stacks: map, tools, waves. New wave blocks: **House** (`{house:n}`) breaks abandoned house n's door at that moment, **FungiHouse** (`{fungi:n}`) makes glowshroom house n let out its 2-5 mushrooms (usual random mix). Houses are numbered in placing order and the sandbox shows the number on each. With any House block in a level's waves, abandoned houses no longer break on a random wave; with any FungiHouse block, glowshroom houses no longer go off by themselves.
- **The Seashroom Shore (renamed from "The Sporeshroom Lands" by foma, 1 Nov 2026; first made 23 Oct 2026, foma, inspired by Hollow Knight's Fungal Wastes; nothing copied):** the Glowshroom Valley's far corner around the extra level is its own biome (second entry in `SHROOM_REGIONS`, `levels:0`): misty teal ground `#355A63` glowing into soft yellow-green haze (foma, 23 Oct: inspired by the background of a Fungal Wastes screenshot; earlier tries were teal `#2F4B47`, olive `#76813A`, `#A3A846` and `#8DA83A`, all still counted as this biome via `oldGrounds`). Big teal and yellow-green glows and soft out-of-focus light spots are baked into the ground (so the sandbox shows them), and in a level teal/yellow-green mist drifts with floating yellow spore sparks, dark mossy path `#3A4038` (old `#6B5A3E` / `#5E7468` paths in saved sandbox maps switch over via `oldPaths`), mushrooms with yellowish-white stems bent to one side, tilted greenish-turquoise caps and spots a bit yellower than the stem (foma, 23 Oct), and acid-green pools on the map. In the sandbox it is a grass colour and a Biome brush location (with the Shroomed DLC), with its own ground details (acid puddles, tiny bent turquoise caps, spongy pores, olive stones) and forest (bent turquoise caps round a little acid pool). Also: road tiles now take a brushed tile's path colour, and brushed patches blend right up to the map edge.
- **Sandbox zoom** (2026-10-23): − / + / Fit buttons above the sandbox map zoom it from 100% (fits the window) to 300% without changing the tile count; it starts at 150% and the map scrolls when bigger than its window. The zoom is remembered per browser under `fireAtWill.sbxZoom`.
- **Glowcap Hollow is valley level 2 (23 Oct 2026, foma):** foma will send the real level 1 later. Until then slot 1 is `null` in `SHROOM_DEFS.glowshroom` (shown on the map as not built yet), and `levelUnlocked` skips an unbuilt previous level so Glowcap Hollow still opens first.
- **Sandbox Lighting switch (23 Oct 2026, foma):** "Lighting: Night / Bright" in the sandbox Tools. By default the grass decides (Glowshroom Valley grass is night); pressing it overrides that for the map and saves `"night":true|false` in the level code. Sandbox play and DLC levels honour it (`theme.night`, checked in `drawNight`).
- **Location ground details (22 Oct 2026):** graves draw one of 5 markers picked by their spot (rounded headstone, ringed stone cross, obelisk, crooked wooden cross, broken slab); the Enemy tester has a DLC folder per installed DLC (Halloween, Glowshroom Valley). every DLC location has its own small ground details and ambience, picked by grass colour (`groundRegion`, `drawGroundBit`): Graveyard has bones, half-buried skulls, dead grass and headstone chips, with low mist; Pumpkin Farm has hay, autumn leaves, baby pumpkins on vines and corn kernels, with leaves tumbling down; Ashen Wastes has glowing cracks, coal, ash heaps and charred twigs, with rising embers and ash flakes; Wretched Woodland has thorn brambles, sickly toadstools, black leaves and clawing roots, with pale green will-o'-wisps; Glowshroom Valley has little glowing fungi (they light up at night, `groundGlows`), blue moss, puffballs and moonlit stones, with blue spores. The fungling has no face (eerie, not funny) and the abomination's glowshrooms grow out of its body on stalks, some forked.
- **Halloween map pieces (sandbox "Halloween" tab, only with the Halloween DLC installed; added 22 Oct 2026):**
  - **Grave** (1 tile): lets out one zombie when the last wave starts, then shows an open hole.
  - **Graveyard** (2×2): must have one whole side against 2 road tiles; its open gate sits in the middle of that side. Tap it again in the sandbox to turn the gate to another side that touches the road. From the first wave on it never stops: a zombie or skeleton every 5–11 s (they don't hold up the win, like spider nests).
  - **Crypt** (1×2): skeletons only, from the dark door on its right end (bottom end in the phone layout), one every 9–18 s, never stopping.
  - **Bones** (changed from decor): work like a sewer, 5 skeletons once on wave 3 (`bonesWave`); 5 random looks like trees. They move from the Spiders tab to the Halloween tab when the DLC is installed.
  - **Abandoned house** (2×2, anywhere off the road, door at the bottom): stays shut (boarded door, which cracks the wave before) until one random wave between wave 2 and the last; 1.5–6 s into that wave the door bursts and 3–7 zombie grunts pour out, counting toward that wave. Each house breaks only once; the break wave is kept when a run is saved.
  - **Crypt door** (fixed 22 Oct 2026): the doorway sits in the crypt's right end wall, drawn at an angle, not on the right of its front. Stood upright in the phone layout, that end faces down.
- **Halloween colours in the sandbox:** with the Halloween DLC installed, the Path and Grass sliders also offer The Graveyard, Pumpkin Farm, Ashen Wastes and Wretched Woodland colours (added at the end of the lists, so old maps keep their colours).
- **Pumpkin Farm grass** (22 Oct 2026, the user's colour): ochre #8B611F (sampled from the user's picture) with soft darker blotches, a fine dotted weave and wisps of dry straw, with pumpkin vines (leaves, curling tendrils, the odd little pumpkin) creeping over it and stopping at the road. Maps using the old olive #6A6237 draw the same way.
- **No deep grasses** (22 Oct 2026): the sandbox Grass slider no longer has the "(deep)" variants. Maps or codes that use a deep colour load with that area's normal grass (`undeep()`).
- **Pumpkin Farm pieces (sandbox "Pumpkin Farm" tab, Halloween DLC only; added 22 Oct 2026):**
  - **Pumpkin** (1 tile, 3 random looks): blocks building and can't be cleared in a game (the sandbox eraser removes it).
  - **Jack o' lantern** (1 tile): blocks building while asleep. Its face lights up the wave before its random wave (wave 2 to the last); 1.5–6 s into that wave roots push it out of the ground (about 1 s) and it walks to the road as a Jack o' Lantern enemy, counting toward that wave. The tile is free afterwards. The wave is kept when a run is saved.
  - **Thorny path** (road tile): road tangled in spiky roots. Any of your units standing on it (Firework soldiers, Backup, machines, tanks) loses 6 health a second and flashes red; enemies are not hurt.
  - **Corn rows** (road or grass, drag to plant; user's design 22 Oct 2026): tall thick corn. Enemies on a corn tile are hidden: not drawn, no health bar, and no tower (including rockets and the Scorchwood) can target them; splash and powers still hit them. The stalks sway harder while enemies push through. On grass it blocks building.
  - **Well** (grass, 1 tile): works like a small lake. From `wellWave` (default 3), every 12 s during a wave one well lets 1–2 tumorlings climb out and walk to the nearest road tile that reaches a base (a lake sends 2–4 every 7 s). Like lake creatures, they don't hold up the end of a wave. Blocks building.
  - **Barn** (2 tall × 3 long, the user's "2x3"): its big door is on its right gable end wall, seen at an angle. Stood upright in the phone layout, the door end faces down. Does nothing yet; it is for upcoming enemies.
  - **Candle shrine** (grass, 1 tile; user's design): towers on the 8 tiles around it reload 20% faster (their cooldown ticks 1.2× as fast). Blocks building.
  - **Open grave** (grass, 1 tile; user's design): every wave, once half of that wave's enemies are out, a hand reaches up and a zombie climbs out (counted in the wave). Blocks building.
  - **Scarecrow** and **Fence** (grass, 1 tile; user's design 24 Oct 2026): field decor stored as tree kinds (`scarecrow`, `fence` in the trees list). They work like trees (block building, clear for 100 gold) but never turn into another location's tree. Fences next to each other join up; drag to draw a line.
  - Graveyard mix: zombie 42%, skeleton 38%, skeleton knight 15%, gravedigger 5%. Crypt mix: skeleton 80%, skeleton knight 20%.
- **Halloween enemies (designed by the user, 22 Oct 2026; balance by Claude):**
  - **Zombie**: 120 hp, grunt speed (1.0), 12 gold. Its bite infects a standing unit (firework-station soldiers, Backup soldiers; not machines or tanks): the unit turns green and rises as a zombie 2.5 s later.
  - **Skeleton**: 125 hp, speed 1.0, 13 gold, knife on its belt. Stops for about 0.4 s to throw a knife at a tower within 150 px (not farms or menders), stunning it for 1.5 s; 2.5 s recharge.
  - **Skeleton knight**: 250 hp, speed 0.85, 24 gold, deals double damage to units.
  - **Jack o' Lantern** (enemy, Claude's stats): 200 hp, speed 0.9, 18 gold, a pumpkin head on a body of roots; no special ability yet.
  - **Gravedigger** (user's design, Claude's stats): 280 hp, speed 0.55, 26 gold. Every 6 s (first after 3 s) it stops for 0.75 s and digs a grave on the road where it stands, 3 at most, never right next to another road grave. A road grave has 500 hp and blocks Backup soldiers and the Heavy Force tank like a web wall (each loses what the other had: 3 soldiers × 250 break one grave, the 1000 hp tank breaks two). Enemies walk over it. On the last wave every road grave lets out one zombie 2 s after the wave starts (or 2 s after it is dug), counted in the wave. Road graves are not kept in a mid-level save.
  - **Pumpkin bomber** (user's design, Claude's stats): 90 hp, speed 1.5, 14 gold, a carved pumpkin with a fizzing fuse that rolls along the road. When a tower is within 2.2 tiles it veers off the road straight at it and blows up: that tower is knocked out for 10 s and towers within 1.3 tiles for 4 s. Towers aren't destroyed (they have no health). If the tower is sold first, it goes back to the road. No natural spawner yet; used in level waves.
  - **Corn runner** (user's design 24 Oct 2026, Claude's stats): 40 hp, speed 2.8 (fastest enemy), pays 100 gold. Never costs a life: if it reaches a base it just runs off (`noLeak`). Comes 1–3 at a time, mid-wave.
  - **Farmer** (user's design 24 Oct 2026; 140 hp as the user asked, speed 0.9 and 20 gold Claude's): his pitchfork kills any soldier he touches at once (Backup soldiers, Footmen, Firework soldiers) and he takes no damage from them (`forks`). Machines and the Heavy Force tank fight him normally.
  - **Barn** (user's design 25 Oct 2026): opens 3 times a level, a few seconds into its wave, and lets out 10-15 **Chickens** and then 1 Farmer, all counting towards that wave. A level can name the waves with `barnWaves`, otherwise they are spread evenly (a third, two thirds and the last wave).
  - **Chicken** (user's design: 25 hp, fast, can't be stopped, costs a life; speed 2.3 and 4 gold Claude's): `unstoppable`, so soldiers, freezing (Time Machine, Ice Age), holds and poison slow never stop it. Only killing it in time works.
  - **Pumpkin Farm tower** (user's design 25 Oct 2026, reward for Old Barn Road): a pumpkin patch with a calm farmer hoeing it, 1.5x the Farm: 3.75 gold every 70 frames and +15 per wave (Farm: 2.5 and +10). Cost 110, max 5 per level (Claude's). Most players get it before the Farm, whose rainy-cloud secret stays hidden.
  - Jack o' lanterns are drawn after the corn, so tall stalks on the tile below never cover them; corn placed on a jack's own tile replaces it.
  - Pumpkin Farm waves (Claude's pick): Harvest Moon has corn runners on waves 3, 6, 8, 10 and farmers from wave 4; Scarecrow Rows has corn runners on waves 2, 5, 8, 11 and farmers from wave 3.
  - **Ashen Wastes enemies** (user's design 25 Oct 2026; HP and the rules are the user's, speeds and gold Claude's; all `region:'halloween'`, drawn by `drawAshenShape`):
    - **Phoenix**: 200 hp, speed 1.15, 20 gold, `flies` (Backup, the tank, Footmen and Firework soldiers ignore it and it is never hidden in corn; drawn up in the air with its shadow on the ground). On death it burns to ashes and a **Baby Phoenix** (175 hp, speed 2.3 = twice, 14 gold, also flies) digs out of the same spot.
    - **Magma Golem**: 1750 hp, speed 0.4, 70 gold, `blastOnly`: only explosions hurt it (Cannon, Artillery, Grenade Throwers, Rocket Launcher, the Heavy Force tank blowing up; `hurt(e,dmg,kind,blast)`). Bullets, arrows, lightning, Fire Rain, poison, fire and soldiers do nothing (Claude's reading: Cannon counts as an explosive, Fire Rain meteors don't). A leak costs 3 lives (`lifeCost`). It crushes Backup soldiers, can't be swallowed by the Scorchwood. Not a boss.
    - **Undead**: 250 hp, speed 0.85, 18 gold. On death it falls and gets up as a **Risen Undead** (500 hp, speed 1.275 = 1.5x, 22 gold, burning crest and red eyes).
    - Reborn enemies (`reborn` in ENEMIES, `rebirth()`) keep the parent's HP/speed scaling and wave, and start `down` (baby 80 frames, risen 110): they don't move, can't be targeted or hurt and units pass them, so the wave doesn't end early.
  - **Pompeii pyramid** (sandbox Ashen Wastes tab, 2×2, door at the bottom): stepped tufa pyramid dusted with ash, temple porch with two columns, ember brazier on top. The only place undead come from: every wave, 1.5–4.5 s in, the door opens and 2–4 Undead walk out to the nearest road, counting towards the wave.
  - **Lava river, magma crack, ember brazier** (25 Oct 2026, the user picked them from Claude's suggestions; sandbox Ashen Wastes tab, data in `lavas`, `lavaSpawns`, `magmaCracks`, braziers are trees of kind `brazier`):
    - **Lava river**: lake tiles marked as lava, like the sea (`l.lava`, `freshLake()` skips them): no building, no tumorlings. A Bridge on lava is a **stone bridge** (`drawStoneBridge`). A **Lava spawn** on a lava tile sends **Lava Slimes** out where the river meets the road (`lavaExits`, worked out like a lake spawn's): from wave 2, 1-2 every 9 s (Claude's numbers).
    - **Lava Slime** (Claude's numbers): 160 hp, speed 0.75, 16 gold. Every road tile it crosses turns to lava for 7 s (`lavaPools`, max 48); it leaves one last puddle when it dies (`lavaSplat`).
    - Lava puddles and **magma cracks** (a road overlay like the thorny path) work like the Poison Lake's poison tiles but against you: your units on them (Backup, tanks, Footmen, Firework soldiers) catch fire, losing 12 hp a second until 1.5 s after they step off (`burning`, `UNIT_BURN_DPS`). Enemies aren't hurt (coordinator's reading of the user's "like poison tiles but for you").
    - **Ember brazier**: decor only (a fire bowl on three legs); works like a tree (blocks building, clear for 100 gold). The lava, its puddles, the cracks and braziers glow at night (`drawAshGlows`).
  - **Cinder Crossing** (Ashen Wastes level 1, 25 Oct 2026, the user's map): two roads from the top edge meet just before the base. The west one crosses the lava river on a 2-tile stone bridge with magma cracks on both ends; the east one has a magma crack stretch. Claude's balance: 650 gold, 20 lives, ×2 HP, ×1.05 speed, 11 waves of phoenixes from wave 1, Magma Golems from wave 4 (1, then 2–3), with zombies, grunts, skeletons and skeleton knights mixed in. No undead or lava slimes, since the map has no pyramid or lava spawn.
  - **Ashfall Citadel** (Ashen Wastes level 2, the island's 9th and boss spot, 25 Oct 2026, the user's large map): 4 spawns (two on the west edge, one top right, one at the bottom), two bases, the bottom road crosses a 3-tile stone bridge, 2 pyramids send undead and 2 lava spawns send lava slimes. Meant as maximum difficulty. Claude's balance: 900 gold, 20 lives, ×1.1 speed, 15 waves building to 42 phoenixes and 10 Magma Golems in the last wave. Beating it unlocks Thrice Loyalty.
  - **Magma Titans** (Ashfall Citadel boss, user's design 25 Oct 2026; `magmatitan`, `updateMagmaTitans`, `titanDown`, `drawTitanShape`): three of them in the last wave, 1500 HP each, extremely slow (0.22). Every 10 s each hurls a magma rock at a random tower anywhere on the map (a red ring marks it during the 1.3 s flight) and the tower is destroyed. Any unit in their way (soldiers, footmen, Backup, the Heavy Force tank) is eaten. When one dies the others roar: HP, max HP and speed ×1.5 and they throw 1.5× as often (stacks). Each titan drops a third of Thrice Loyalty with a special banner (`showLoyaltyBanner`, #loyaltyBanner); the third grants the power at once (not in test runs). Reaching the base = instant defeat. Throw rate, warning ring and what "1.5x stronger" covers are Claude's.
  - **Location trees** (25 Oct 2026, user's ask): on Pumpkin Farm ground every tree grows as an Autumn maple, Golden birch or Hollow oak (`FARM_SWAP`); on Ashen Wastes ground as a Charred tree (glowing cracks), Ash-covered pine or Petrified tree (`ASH_SWAP`). Scarecrows and fences stay as they are.
  - **Thrice Loyalty** power (user's design 25 Oct 2026): reward for beating Ashfall Citadel, the last Ashen Wastes level (`powerReward:'thriceLoyalty'` on the level def, given in `endGame`). 15 seconds of chaos: a lightning bolt on a random enemy every 0.5 s for 150, 2 poison puddles (the Poison Lake tiles, Claude's reading of "puddles") on the road every second, and a literal rain of fire drops that keeps every enemy burning (16 hp/s, lasting 3 s after). Cooldown 90 s. Numbers are Claude's.
  - Note (found 25 Oct 2026): levels with a `def` ignore `hpMul` (`makeEnemy` uses scale 1 for them), so the island/valley levels' hpMul values don't change enemy HP.
  - **Zombie grunt**: pours out of an abandoned house when its door breaks; a grunt (100 hp, 1.0, 11 gold) that looks infected and bites like a zombie.
- **Map obstacles:** trees and webbed ruins block building and can be cleared for gold: trees 100, ruins 75, webs 25. Solid webs can't be removed.
- **Pause menu:** Resume, Settings, Shop ("coming soon"), and Save & Exit, which saves the run so you can continue it later from the main menu.
- **DLC:** extra level packs as JSON files, loaded on the DLC screen; the desktop app reads `Documents/Fire at Will/DLC` by itself. Format and details in [dlc.md](dlc.md). Added 21 Oct 2026.
- **Languages:** English, Russian (full), Spanish, Hindi, Chinese, French, Arabic and Ukrainian (the last six cover menu basics only).
- **Music:** generated in code. It starts on load, or on the first tap if the browser blocks sound. The Testing app has its own two tracks: a calm electric-piano "lab" groove on its screens and a faster E-minor synth drive in test battles.

### Regions, in order
1. **The Fields**
2. **Dark Forest**, plus 3 blue bonus levels that appear after level 12
3. **The Deserts**
4. **Cold Mountains**
5. **The Jungle**
6. **Scorched Depths**
7. **The Kingdom**

### Built levels
**Lives (21 Dec 2026, foma):** every level starts with **10 lives**: campaign, bonus, Halloween island, Glowshroom Valley, the sandbox and DLC levels that don't set their own (the history notes below still say 20 or 25, which was the old value). Only the Enemy Tester keeps 999.

| # | Name | Waves | Start gold | Notes |
|---|------|-------|-----------|-------|
| 1 | First Steps | 5 | 220 | Tutorial |
| 2 | Quick Feet | 7 | 200 | |
| 3 | Open Ground | 10 | 190 | |
| 4 | Suppressing Fire | 8 | 210 | Unlocks Mender |
| 5 | Grassmer | 7 | 240 | Fields boss |
| 6 | Edge of the Wood | 8 | 340 | Unlocks Firework Station |
| 7 | Sewer Run | 10 | 360 | Sewers |
| 8 | The Fork | 13 | 400 | |
| 9 | Rotwood Thicket | 15 | 420 | Unlocks Scorchwood |
| 10 | The Foul Pool | 9 | 460 | Lake, tumorlings |
| 11 | The Webbed Trail | 12 | 480 | 9 spiders at wave 7, big spider at wave 12 |
| 12 | The Mire Crossing | 14 | 700 | Dark Forest boss: 4 spawns, lake spawn, the Drowned from wave 3, the Tumor Mother in the last wave. Unlocks Triple Gunner |
| B1 | Twin Dens | 12 | 560 | Bonus; 19×12; 2 spider dens, ruins |
| B2 | The Silk Warren | 14 | 1000 | Bonus; 25×16; 5 dens, 2 spider nests, egg sacs, 2 bases |
| B3 | The Queen's Lair | 15 | 900 | Bonus; 31×20; the Spider Queen climbs out of her lair in the last wave (boss), lakes with lake spawns, silk bridge |
| 13 | Sandy Crossing | 11 | 620 | Deserts 1 (21 Dec 2026, foma's map): 2 spawns joining before the base, tumbleweeds, 3 Egyptian ruins, sandy path; bandits, mummies, scorpions; mirages in waves 6 and 9. Gold and waves are Claude's picks |
| 14 | Town Ruins | 12 | 680 | Deserts 2 (21 Dec 2026, foma's map): 3 spawns, 2 bases, ancient path, Egyptian ruins, sandstorm totem, 2 scorpion nests, ancient ruins (mummies); mirages in waves 5 and 10. Gold and waves are Claude's picks |

**Tumor Mother (24 Oct 2026, designed by foma; first of the boss update):** the Dark Forest boss, arriving about a third of the way into the final wave of The Mire Crossing. A huge heaving mound of flesh with pustules, a cluster of eyes and tumorlings budding off its back. foma set 3000 HP, slow, spawns tumors, jumps to the opposite road, spits slime that stuns a tower for 7 s. Claude's picks (`MOTHER` in the code, `updateTumorMother`): speed 0.3 (slower than a Tumor), reward 120; every 8 s it stops and births 3 tumorlings, every third birth one full Tumor instead; every 12–20 s it leaps (about a second in the air) to the road furthest from it, landing at the same distance from the base, so the jump never gains or loses ground; every 6 s it spits a slime ball at the nearest tower within 4 tiles (not Farms or Menders), which drips with slime while stunned. Immune to poison, can't be infected or swallowed by Scorchwood.

**Zombie Husk (24 Oct 2026, designed by foma; second boss):** the Graveyard boss, about a third of the way into the final wave of The Last Vigil (Graveyard 3). Half rotting zombie, half bare skeleton, with a glowing hole in its ribs. foma set 1500 HP, pulls an enemy of the location out of its ribs and throws it to a random place, bursts into many enemies on death that must be killed before the level is won. Claude's picks (`HUSK` in the code, `updateZombieHusk`, `huskBurst`): speed 0.55, reward 100; every 9 s (first after 6 s) it stops for 2/3 s, reaches into its ribs and throws a random Graveyard enemy (zombie, skeleton, zombie grunt, skeleton knight or gravedigger) onto a random road spot, never in the last 30% of a road before the base; on death 10 of the dead spill out (4 zombies, 2 zombie grunts, 3 skeletons, 1 skeleton knight). The level can't be won while a thrown enemy is still in the air.

**Headless Rider (25 Oct 2026, designed by foma; third boss):** the Pumpkin Farm boss, last wave of Headless Hollow. A headless rider in a tattered cloak on a black horse, holding his burning pumpkin head. foma set 2300 HP, throws his head which jumps across several towers stunning them and comes back, sometimes drops explosive rolling pumpkins. Claude's picks (`RIDER` in the code, `updateHeadlessRider`, `riderDown`): speed 0.7, reward 110; every 8 s (first after 4 s) the head hops onto up to 4 towers (nearest within 3.6 tiles, then nearest not yet hit from there), each stunned 4 s, then flies back; every 12 s (first after ~7 s) he drops 2 Pumpkin bombers on the road. Menders free stunned towers as usual.

**Spider Queen (4 Nov 2026, designed by foma; fifth boss):** the boss of The Queen's Lair (Dark Forest bonus B3), about a third of the way into the final wave. The queen who sat in her lair as decoration gets up: she climbs (2.5 s) from the lair down onto the road spot nearest her mouth, leaving only her silk mat, then crawls to the base. foma set 2500 HP, slow, instantly kills any unit in her way, sometimes stomps her feet and a swarm of different spiders comes out. Claude's picks (`QUEEN` in the code, `updateSpiderQueen`, `queenUnit`/`queenKill`, `queenDown`, `drawQueenBossShape`): speed 0.32, reward 130; kills footmen, tower guards, Backup soldiers and the Heavy Force tank on contact (not while frozen, like the Magma Titans); every 11 s (first ~5 s after she lands) she stomps for 1.6 s, then 10 spiders burst out of the ground around her: 6 Spiderlings, 3 Spiders, 1 Big Spider. **Spiderling** is new (Claude's stats, only from her stomps so far): 35 HP, speed 2.3, reward 4, no webs. Without a lair queen on the map (Enemy tester, sandbox) she simply walks in from a spawn. Defeating her earns **Arachnophobia**.

**The Deserts, first batch (4 Nov 2026, from foma's sketches; foma: keep the blueprint, add details):**
- **Bandit** (`bandit`, region `desert`): a grunt but a bit better: 150 HP, speed 1.1, reward 14 (numbers Claude's picks). Dusty long coat, red sash, bandolier, sand-coloured head wrap with a loose tail, a black face mask over nose and mouth, a curved knife (`drawBanditShape`).
- **Sand Worm** power (`sandWorm`, `startWorm`/`updateWorms`/`drawWorms`): can't be bought; it will be the reward of an upcoming Deserts level (set `powerReward:'sandWorm'` on it; until then the card says "Comes after a Deserts level (coming soon)", `hint` on the power). Recharge 2 min 30 s (foma). A massive ridged worm with a round toothed maw and two hooked mandibles comes up at your base and dives in and out of the sand all along the road with the most enemies (`pickRoute`), up to the spawn: the holes stay put while the body slides through them. Its mouth eats any enemy it reaches while out of the sand or breaking it (gold is paid as usual; undead/phoenix don't come back); bosses aren't eaten but take a 250 bite (Claude's pick). Humps of body out of the sand deal 3 damage a second to enemies they pass over (foma). Takes about 8–10 s on a normal map.
- **Hungry** achievement: eat 20 enemies with the Sand Worm in one level (`wormEats`, resets each level). No reward.
- **New Factory look** (foma's "factory new"): a long dark-brick works with lit windows, a door on the right with a turning cog over it, a raised roof light, and a tall chimney on the left puffing big clouds of smoke. Art only.
- **Sandbox Deserts tab (4 Nov 2026, foma's blocks, always there, no DLC):** **Tumbleweed** (tree kind `tumbleweed`, decor): sits still; on a map with tumbleweeds a breeze blows across every 15–35 s (`updateBreeze`, dusty wind streaks), and each tumbleweed has a 50% chance to tear loose and roll, hopping and spinning, off the map. While it sits it blocks building like the other decor (clear for 100). **Sandy path** (`sandPaths`, road decor: drifts and wind ripples over the road). **Ancient path** (`oldPaths`, road decor: worn sandstone slabs laid along the road, cracked, sand creeping back). **Egyptian ruin** (tree kinds `eruin1`–`eruin5`: broken columns, obelisk, sphinx head, statue feet, temple wall), blocks building, clears for 125 gold (`ERUIN_COST`, `treeCost`); tap a ruin again in the sandbox for the next look. **Tombs**: foma will explain later. Looks and breeze timing are Claude's picks.
- **Sandbox Deserts tab, second batch (12 Nov 2026, foma's ideas; numbers and looks are Claude's picks):**
  - **Quicksand** (`quicksands`, road tile, `QS_*`): a churning pit of wet sand on the road. Walkers go at half speed on it (flyers, crabs under the sand and the barn chicken aren't slowed). Each time an enemy with 100 base health or less steps onto a quicksand tile it has a 12% chance to be swallowed: it stops, sinks out of sight in about 1 s (untargetable) and dies, paying its gold. Bosses are never swallowed.
  - **Oasis** (`oases`, 2×2, blocks building, `OASIS_*`): a palm pool. Works for both sides (foma said "heals enemies or boosts towers"; Claude picked both): towers on the 12 tiles around it reload 25% faster (stacks with candles), and enemies walking on those tiles heal 6 HP a second (green sparkles).
  - **Sandstorm totem** (`totems`, 1 tile, blocks building, `STORM_*`): a carved post with a ram skull. During a wave, every 20–35 s (first one sooner) its eyes glow for 1.5 s, then a sandstorm whirls 2.5 tiles round it for 4 s; enemies inside it (`e.inStorm`) are hidden from towers, Scorchwood, rockets and Thrice Loyalty.
  - **Scorpion nest** (`scorpNests`, 1 tile, routes like a crab nest): from wave 2, every 9 s 1–2 **Scorpions** crawl out to the nearest road. Scorpion (`scorpion`, region desert): 90 HP, speed 1.15, reward 9, poisonous (`poisonHit` 300: a unit that fights it is poisoned 5 s). Not counted in the wave, like crabs.
  - **Mirage** (21 Dec 2026, foma: "make mirage an event, not a block"): no longer a sandbox block. It is an event: a **Mirage** block in the Testing app's Waves control (`{mirage:N}`, N = 1–12 fake bandits, default 4) or a level's `mirageWaves:[...]` list (one mirage a random 3–12 s into each of those waves; for levels without exact waves). The whole map shimmers with heat haze for 8 s (`mirageHaze`, `drawMirageHaze`) and N fake bandits fade in at spread-out spots on the roads, never within 2 tiles of a gate (`mirageEvent`). The fakes work as before: `mirageFoes`, separate from `enemies`; towers shoot at them (`towerFoes()`), a fake melts after 5 hits or 8 s and never costs a life or gives gold.
- **The Deserts, third batch (21 Dec 2026, foma's text; numbers and looks are Claude's picks unless marked foma):** module `updateDesertBosses`/`drawPharaohFx`.
  - **Mummy** (`mummy`, region desert): 125 HP (foma), speed 0.7 ("a slow grunt", foma), reward 12. Linen bandages head to toe, arms stretched out, a loose strip trailing, amber eyes (`drawMummyShape`).
  - **Ancient ruins** (`ancientRuins`, 2×2, blocks building, door at the bottom): a half-buried temple between a papyrus column and a broken one. All through every wave, every 12 s (first 4–8 s into wave 1) 1–2 Mummies shuffle out of the doorway and walk to the nearest road (`spawnDead`). Not counted in the wave, like scorpions.
  - **Sarcophagus** (`sarcophagi`, 2 wide × 3 tall, blocks building): a gold anthropoid coffin on a stone plinth; its eyes glow on the last wave. On the last wave (2.5 s in) its lid slides aside and the **Pharaoh** steps out and walks to the nearest road. One Pharaoh per sarcophagus; if the last wave already sends a `pharaoh`, he comes out of the sarcophagus instead of the spawn (like the Spider Queen and her lair).
  - **Pharaoh** (`pharaoh`, boss, region desert, sixth boss): 2250 HP (foma), speed 0.36, reward 140, r 26 (tall). Gold death mask, striped nemes, crimson cloak, staff with a sun disc and green gem (`drawPharaohShape`). Attacks (foma): (1) every 16 s (first after 7 s) he raises his staff and 4–7 mummies rise from the sand on the roads, spread out, never within 3 tiles of any gate (`phSummon`, they count for his wave); (2) every 19 s (first after 13 s) he strikes the ground and stones fall on a third of your towers (rounded up), stunning them 9 s (`phSlam`, rubble drawn on them); (3) once, at 500 HP, he roars (3.5 s, stands still) and about 26 bolts of lightning strike across the map on your towers, your units, his own army and the road: towers within 0.8 tile are stunned 5 s, units and non-boss enemies take 120 damage (`phStorm`); (4) any unit (soldier, footman, Backup, tank) within reach of his staff is squashed at once (`pharaohUnit`/`pharaohSquash`). Frozen (Ice Age) = no attacks. Reaching the base = instant defeat (generic boss rule). Death (foma): he topples over, a sand worm bursts up under him, bites and drags him under the sand (`phFalls`, about 4 s; victory waits for it).
- Still to come from foma: the **Savage** achievement and the **scavengers' tent** (sketched, not explained yet), Deserts levels, blocks, more enemies.

**Bosses end the battle (24 Oct 2026, foma):** any boss (anything with `boss:true`: Grassmer, Tumor Mother, Zombie Husk and later ones) that reaches the base sets lives to 0 and the level is lost at once.

**Harder waves (23 Oct 2026, foma):** levels 4–5 of the Fields and every Dark Forest level (bonus levels too) get about 12% more enemies in each group (rounded, so small groups of 1–4 barely change). Done in one line right after `LEVEL_DEFS`; the counts in the code are the old ones.

The bonus levels unlock in order, top → middle → bottom. In code their level indexes are 42, 43 and 44, and the bonus levels are built straight from their sandbox level codes.

### Towers (units)
| Tower | Cost | How you get it |
|---|---|---|
| Gunner | 50g | Start |
| Triple Gunner | 140g | Level 12 reward (The Mire Crossing) |
| Footmen | 130g | Halloween island reward (Graveyard 2, Mourners' Crossing) |
| Cannon | 100g | Start |
| Sniper | 150g | Start |
| Farm | 75g | "Make it Rain" achievement; max 5 per level |
| Grenade Throwers | 125g | "Smart Target" achievement |
| Time Machine | 500g | 200 gems |
| Steam Workshop | 70g | 30 gems; builds Robot, Tank and Tech Giant |
| Factory | 150g | 70 gems |
| Rocket Launcher | 125g | 55 gems |
| Scorchwood | 160g | Level 9 reward |
| Firework Station | 50g | Level 6 reward |
| Turret | 75g | "Smells Fire" achievement |
| Police Station | 175g | "Policeman" achievement |
| Mender | 120g | Level 4 reward |
| Fire Brazier | 120g | 40 gems; burns nearby webs, but not solid webs or web walls |
| Artillery | 180g | "Bombardment" achievement |

**Triple Gunner** (23 Oct 2026, designed by the user): three gunners in one nest on one tile, each with the Gunner's stats (8 damage, range 100, same fire rate) and its own aim and reload. Barrel 1 shoots the enemy furthest along the road, barrel 2 the next one, barrel 3 the third; when fewer enemies than barrels are in range, the spare barrels wrap round to the front ones instead of sitting idle (`updateTriple`). Cost 140g (Claude's pick: a small discount on three Gunners). Players who had already beaten The Mire Crossing get it when the game loads.

**Footmen** (23 Oct 2026, designed by the user): a 1x1 stone house that sends footmen out of its door to posts on the nearest road (within 2.2 tiles), side by side along it, up to 3 at a time. They walk out, stand guard and fight whatever reaches them, holding it in place like Firework soldiers. Claude's picks (`FOOTMAN` in the code): 200 HP each, 14 damage per strike (0.6 s), shields cut damage taken by 20%, the first three come out quickly and a fallen one is replaced after 6 s; cost 130g. Zombie bites still turn them. Dots on the roof show how many are out. Players who had already beaten Mourners' Crossing get it when the game loads.

You start with 5 unit slots, which can be raised to 7 with gems.

### Powers
| Power | How you get it |
|---|---|
| Fire Rain | Buy (it also burns webs) |
| Heavy Force | Buy |
| Backup | Buy |
| Poison Lake | Buy |
| Arrow Rain | Achievement |
| Ice Age | Achievement |
| Lightning | Achievement |
| Thrice Loyalty | Beat Ashfall Citadel (last Ashen Wastes level) |

You start with 2 power slots, which can be raised to 3 with gems.

### Enemies
| Enemy | HP | Notes |
|---|---|---|
| Grunt | 100 | |
| Runner | 70 | |
| Gunner | 140 | Shoots towers and disables them |
| Thief | 50 | Hides in bushes and steals a tower |
| Husker | 125 | Carries a shield |
| Brute Husker | 240 | Bigger shield |
| Rat | 75 | Comes out of sewers |
| Tumor | 250 | Infects nearby enemies when it dies |
| Tumorling | 60 | Comes out of lakes |
| Drowned | 150 | Slow; poisons your units for 5 seconds |
| Spider | 75 | Fast; leaves webs that drag down your units |
| Big Spider | 120 | Leaves webs |
| Spiderling | 35 | Very fast; comes out of the ground when the Spider Queen stomps |
| Grassmer | 2600 | Boss; sprouts grunts |
| Zombie Husk | 1500 | Graveyard boss; throws Graveyard enemies onto the road, bursts into 10 of the dead when it dies |
| Spider Queen | 2500 | Dark Forest bonus boss (The Queen's Lair); kills any unit in her way, stomps out swarms of 10 spiders every 11 s |
| Mummy | 125 | Slow grunt; comes out of ancient ruins and rises at the Pharaoh's call |
| Pharaoh | 2250 | Deserts boss from the sarcophagus; raises 4–7 mummies, stones stun a third of your towers 9 s, one lightning storm at 500 HP, squashes units |
| Headless Rider | 2300 | Pumpkin Farm boss; throws his head across up to 4 towers (4 s stun each), drops 2 pumpkin bombers every 12 s |
| Tumor Mother | 3000 | Dark Forest boss; births tumorlings and Tumors, leaps to another road, spits slime that stuns a tower for 7 s |

### Encyclopedia discovery (4 Nov 2026, foma)
- An enemy's stats show in the Encyclopedia only after you meet it in a level. Until then its card is a dark silhouette named "???", and tapping it says to meet it in a level first. Met enemies are saved in progress as `seenEnemies`.
- The first time a new enemy walks onto the road, a pulsing round "!" button appears at the top left of the battlefield (with a count if several are waiting). Tapping it pauses the battle and opens that enemy's stats window; closing it resumes. Ignoring it is fine, the enemy is discovered anyway.
- Old saves: enemies from the waves of levels already beaten count as met (done once, flag `seenSeeded`). Enemies that only come from sewers, lakes, houses and so on are found the next time they appear.
- DLC levels show the button but don't save the discovery (DLC never touches progress). The Testing app saves it in its own progress; the Enemy tester never shows the button.

### Achievements
- **Make it Rain:** click the gray cloud on the main menu.
- **First shot, then what?:** destroy your first enemy.
- **Snipe, recharge:** kill an enemy with a single hit.
- **Bombardment:** get more than 3 units targeting the same enemy at once.
- **Policeman:** destroy 5 thieves in one level.
- **Smells Fire:** have more than 10 Gunners built in one level.
- **Smart Target:** damage more than 6 enemies with a single artillery shell.
- **Two "???" achievements** whose conditions aren't decided yet; they will unlock Ice Age and Lightning.
- **Woodcutter** (4 Nov 2026, foma): cut 50 trees across the whole game. The count is saved in progress as `treesCut` and shown on the locked card (`Trees cut: n/50`). Fences, scarecrows, braziers and Beach rocks don't count; ruins don't either.
- **Ready to sell!** (4 Nov 2026, foma): clear every obstacle on a level, meaning every tree, decor piece (fence, scarecrow, brazier, rock) and webbed ruin. It unlocks the moment the last one goes, even before the level is won. Spider webs don't count, since enemies keep spinning new ones and solid webs can't be cut.
- **Close** (4 Nov 2026, foma): win a level with exactly 1 heart left.
- **Arachnophobia** (4 Nov 2026, foma): defeat the Spider Queen. No reward.
- **Dear diary** (4 Nov 2026, foma): open 3 new-enemy windows (the "!" button, see Encyclopedia discovery below) during battles. Count saved as `diaryOpens`.
- These five give no reward. Like every achievement they only count in the main campaign: DLC levels and everything in the Testing app (where the sandbox lives) never unlock them or add to the tree count.
- Achievement toasts queue up, so several unlocked at once (or with a level's unit reward) each show in turn.

### Redeem codes (Settings → code box)
| Code | Effect |
|---|---|
| `GEMS` | +100 gems |
| `GEMS2` | +1000 gems |
| `TDH` | Unlock all units |
| `TBH` | Lock units back to the starting three |
| `AC` | Unlock all powers |
| `DC` | Lock all powers |
| `LVLS` | Unlock all levels |
| `LUSS` | +5000 gold at the start of every level |
| `BUSS` | Remove the LUSS bonus |
| `RESET` | Wipe all progress |
| `TEST` | Says Testing is its own app now |
| `SOUND` | Switches the Sound Pack on again (needs dlc/sound-pack.json installed) |
| `CLASSIC` | Back to the classic music |

**Sound Pack (3 Nov 2026, foma):** a DLC file, [dlc/sound-pack.json](../dlc/sound-pack.json): drop it on the DLC screen and the game gets new music and sounds (foma: the sounds come from the file, not built into the game). Music: 17 synth tracks (no audio files) for the main menu, campaign map, each main land, the Halloween lands, Glowshroom Valley, Seashroom Shore, the Beach, and a Boss theme while any boss is on the field; sandbox maps pick by ground colour. Sounds (`sfx`): shoot, death, build, wave, win, lose. The game only has the player (synth instruments, ambience like birds/waves/fire); every note is in the file, so editing it changes the sound. With the pack installed, `CLASSIC` switches back to the old music and sounds and `SOUND` on again (without the pack `SOUND` says to drop the file). The choice is in `fireAtWill.soundtrack`, never in progress; on by default once installed (off in Testing, where it is built in). Track choices are mine.

---

## Fire at Will Testing (separate app)
A separate app with its own play link and desktop builds: `fire-at-will-testing.html`, made from `fire-at-will.html` by `scripts/make-testing.js` (it switches `TESTING_APP` on). Its home screen is the Testing screen (Test a level, Sandbox, Enemy tester, DLC) plus Settings. Every DLC in `dlc/` is built into it (it can still take dropped DLC files), and it saves under `fireAtWillTesting.progress`, so it never touches the game's progress.
- **Test a level:** pick any built level with a slider and play it. Nothing is saved.
- **Sandbox:** a level editor.
  - **Description button** (added 22 Oct 2026): turn it on, then tap any block on the map or any tool button to see its size, where it can go and what it does (English and Russian). The texts live in `BLOCK_INFO` in `fire-at-will.html`, one entry per block in top-first order; every new sandbox block needs an entry there.
  - **Waves control** (added 22 Oct 2026): a Scratch-style screen for the sandbox map's waves. Each wave is a stack of **Enemy** blocks (enemy, count, one every N seconds) and **Cooldown** blocks (wait N seconds before the next group); drag to add, reorder or delete (drop outside), tap a palette block to add it to the last wave, duplicate or delete whole waves. Every block shows its exact start and end second. Saved with the sandbox map and in the level code as `waveScript` (a list of waves, each a list of `{"type","count","every"}` or `{"wait"}`); levels and DLC levels built from that code play those waves with exact timing (`exactWaves`, `waveTimeline`). Without it the sandbox uses its 8 default waves.
  - **Map sizes:** Computer 19×12, Phone 10×18, Large 25×16 and Huge 31×20.
  - **Colours:** sliders for path and grass colour.
  - **Tools:** Path, Spawn, Base and Eraser, plus three tabs:
    - **Plains:** Tree, Lake, Bridge, Plains forest, Bush, Big bush.
    - **Dark Forest:** Forest, Lake spawn, Sewer.
    - **Spiders:** Web path, Webbed forest, Spider den, Spider nest, Spider queen (3×4), Web, Solid web, Web wall (1500 HP), Cocoon, Egg sacs, Silk bridge, Tunnel in/out, Webbed ruin, Bones.
  - **Level code:** "Copy level code" gives the JSON the user sends to Claude to turn a map into a real level.
- **Enemy tester:** one road, infinite gold, every tower and power. You can send any enemy, filter enemies by region, stop time, and use pick mode to drag enemies around.

---

## Design notes and history
- **Visuals:** recently got a big polish.
  - **Battlefield:** muzzle flashes, explosions, floating "+gold" numbers, screen shake, fireflies, cloud shadows and a red flash when an enemy reaches the base.
  - **Menus:** tower icons on the build buttons, a wave banner, and a win screen with a trophy and confetti.
- **Roads:** clean edges, with no grass blobs or blades over them; inside corners are shaded smoothly.
- **Campaign map:**
  - **Sea:** animated sea with foam, sailboats and a compass.
  - **Regions:** each has its own details (windmill, dunes and oasis, lava cracks, fog, snow, river from a spring to a lake).
  - **Names:** region names are written across each region in one size, kept clear of levels.
  - **Level buttons:** coin-style; boss levels have spiked rims, and a bouncing arrow marks your next level.
  - **Route:** each region's levels are scattered over its land in a zig-zag (hand-placed in `FLOW_NODES`; the Dark Forest keeps its loop around its bonus levels), joined by twisting trails that swing side to side (`twistPath`). The dotted trail between levels is semi-transparent (45% opacity) so the land shows through. Region order goes Fields → Forest → Deserts → Mountains → Jungle → Depths → Kingdom.
- **User dislikes:** things that "look AI": rivers that end nowhere, floating parts, labels scattered at random. Keep the art coherent and logical.
- **Money:** discussed. No in-game store, since a single HTML file with no server can't take payments safely. Ideas for later: itch.io (pay what you want), a Ko-fi support button, or web portals like CrazyGames or Poki. Any payout account needs an adult account holder.

## Ideas waiting for later
- **Spider enemies (details to come from the user):**
  - Spiderling
  - Weaver
  - Trapdoor spider
  - Jumping spider
  - Venom spitter
  - Wolf spider mother
  - Spider queen boss: built 4 Nov 2026 as the Spider Queen (see above), with stomp swarms instead of spiderlings from her mouth
- **Big bush:** intended to spawn enemies later; it has no use yet.
- **The "big spider kingdom" level:** the user is building it in the sandbox.
- **Remaining regions:** the rest of the Deserts (Sandy Crossing and Town Ruins are built), Mountains, Jungle, Depths and Kingdom levels aren't built yet.
- **Achievements:** conditions for the two "???" ones.
- **Shop:** in the pause menu, currently "coming soon".
- **Other projects (separate):** **Last Stand**, a spin-off tower defense, and **Fire at Will: Hold 'Em**, a multiplayer tower defense inspired by Kingdom Rush Battles.

### Testing menu side panel (2026-10-22)
The Testing app's main menu has a panel on the right (below on phones): language (English/Русский), theme, Encyclopedia and Notes.
- Themes: **Classic** (the blueprint look), **Metal** (steel and rust, from the first Last Stand's "Ironfront" theme), **Sunset** (the dusk sky of the first Fire at Will Hold 'Em). Stored in `fireAtWillTesting.theme`.
- **Notes**: a list of notes for ideas and level codes, stored in `fireAtWillTesting.notes` (never in progress). The desktop app keeps them across self-updates; in a browser a warning comes first, and "Save as file" downloads them as text.
- **Devlog** (Testing app): foma posts entries (owner login), anyone comments with a nickname. Stored in foma's Supabase project; `DEVLOG_URL`/`DEVLOG_KEY` in the HTML are the public project URL and anon key (safe to publish). Row-level security there (setup SQL in project files, devlog/supabase-setup.sql) lets only a signed-in user post or delete; sign-ups are switched off so foma is the only user.
