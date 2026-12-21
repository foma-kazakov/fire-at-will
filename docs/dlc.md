# Fire at Will: DLC files

A DLC is one JSON file with extra levels. The game reads it on its **DLC** screen (main menu → DLC).

## Where DLC files go

- **Desktop app (Windows, Mac, Linux):** the DLC folder is `Documents/Fire at Will/DLC`. The app makes it on first launch, with a README inside. Every `.json` or `.fawdlc` file in it appears on the DLC screen by itself, even while the game is running. The DLC screen shows the folder's path and has an **Open DLC folder** button. Dropping a file on the DLC screen copies it into this folder. To remove a DLC, delete its file from the folder.
- **Browser and the Automator Mac wrapper:** a web page can't watch a folder, so drop the file on the DLC screen (or tap the drop zone to choose it). The game keeps it in the browser under `fireAtWill.dlc`, and each card has a **Remove** link.

DLC levels never touch campaign progress (`fireAtWill.progress`). They give no gems or achievements; the game only remembers which DLC levels you have beaten (a ✓ on the level button), also in `fireAtWill.dlc`. The player's own units and powers are used.

## Format

```json
{
  "fireAtWillDLC": 1,
  "id": "spider-kingdom",
  "name": "Spider Kingdom",
  "author": "foma",
  "version": "1.0",
  "description": "Short text shown on the DLC card.",
  "levels": [
    {
      "name": "Silk Gate",
      "region": "forest",
      "startGold": 500,
      "lives": 20,
      "hpMul": 1.4,
      "waves": [
        [["grunt", 10, 560]],
        [["grunt", 10, 500], ["runner", 5, 360]]
      ],
      "code": { "...": "the sandbox level code" }
    }
  ]
}
```

| Field | Needed | Meaning |
|---|---|---|
| `fireAtWillDLC` | yes | Always `1`. Marks the file as a DLC. |
| `id` | yes | Unique name for the pack. Two files with the same id count as one (the DLC folder wins). |
| `name` | yes | Shown on the DLC card. |
| `author`, `version`, `description` | no | Shown on the card (version is stored for later). |
| `levels` | yes | One or more levels, played in any order. May be empty (`[]`) when `map`, `style` or `music` is set. |
| `map` | no | Extra land the pack switches on in the campaign map. `"halloween"`: the Halloween island west of the Dark Forest. `"shroomed"`: the Glowshroom Valley, a night island off the bottom-right corner. `"docks"`: the Devil's Docks, misty shallows with small dark islands north-east of the Deserts (adds the Dock block to the Sandbox) (its art, like the Halloween island's, is in the game itself). |
| `style` | no | A new look for the whole game (a skin pack). `"halloween"`: the Halloween style. Towers are repainted in purple and pumpkin orange with a lit jack o' lantern each, ordinary enemies wear costumes (pumpkin heads, witch hats, skulls, vampires, Frankenstein heads), field and forest trees grow as autumn and graveyard trees, bushes turn autumn red, the ground gets a purple dusk with little pumpkins and candles, and bats fly over. Once the Halloween DLC is in, a button above the campaign map downloads this pack ([dlc/halloween-style.json](../dlc/halloween-style.json)); after it is dropped on the DLC screen, the button becomes an on/off switch (the DLC card has one too). The switch is kept in `fireAtWill.dlc`. In the Testing app the pack is built in and starts off. |
| `music`, `tracks` | no | New music. `"sound"`: the Sound Pack ([dlc/sound-pack.json](../dlc/sound-pack.json)), with `tracks` keyed by place: `menu`, `map`, a land id (`fields`, `forest`, `desert`, `mountain`, `jungle`, `hell`, `kingdom`, `graveyard`, `pumpkin`, `ashen`, `wretched`, `glowshroom`, `fungal`, `beach`) or `boss`. A track has `bpm`, optional `swing`, `rev` (reverb), `dly` (echo), `amb` (sounds of the place: `birds`, `gulls`, `crows`, `owl`, `crickets`, `drips`, `bubbles`, `twinkle`, `fire`, `wind`, `waves`) and `layers`: `{i: instrument, v: volume, p: pattern}`, where each pattern token is one 16th note (`C4`, `C4+E4+G4` chord, `.` rest, `-` hold, `x`/`o` drum hit/soft hit). `sfx` holds sound effects (`shoot`, `death`, `build`, `wave`, `win`, `lose`), each a list of `[instrument, note, volume, start seconds, length seconds]`. All music and sounds come from the file. Once installed, the codes `CLASSIC` and `SOUND` switch it off and on, and the DLC card has a switch. |
| `openFrom`, `openUntil` | no | Dates the DLC is open between, like `"2026-12-13"` and `"2026-12-31"` ("open from the 13th to the 31st"). A bare `openUntil` date stays open to the end of that day. A time can be added: `"2026-12-31 18:00"`. Either one can be left out. Times are the player's own clock. |
| `opensIn` | no | Opens after a wait, counted from the moment the game first sees the DLC: `"30m"`, `"1d"`, `"2h 30m"` (units `w`, `d`, `h`, `m`, `s`; a plain number is minutes). |
| `openFor` | no | Stays open only this long once it opens, like `"5h"` or `"2d"`. Counted from `openFrom` or `opensIn` when given, otherwise from the moment the game first sees the DLC. |

**Timed DLC.** The four timer fields can be mixed, for example `"opensIn": "1d", "openFor": "12h"`. While a DLC is closed it is still there but nothing in it can be clicked: its card is greyed out with a countdown ("Opens in 3d 8h", "Open, closes in 4h 12m", "Closed. It was open until 31 Dec"), its level buttons do nothing, its island stays on the campaign map but its levels are locked (clicking one shows the countdown), and a style or music pack stays off. Everything opens and closes by itself the moment the time comes, even while the game is running. The moment the game first saw each timed DLC is kept in `fireAtWill.dlc` (never in progress), so removing the file and adding it again does not restart the clock.

Each level:

| Field | Default | Meaning |
|---|---|---|
| `code` | needed | The sandbox's "Copy level code" JSON, as an object or as a string. Computer, Large and Huge maps get a phone layout by turning the map on its side, like the bonus levels. |
| `name` | `Level N` | Level name (stays English). |
| `region` | `fields` | Look of a region: `fields`, `forest`, `desert`, `mountain`, `jungle`, `hell`, `kingdom`. The map's own grass and road colours from the code are kept. |
| `startGold` | 400 | Gold at the start. |
| `lives` | 20 | Lives. |
| `hpMul`, `speedMul` | 1 | Enemy health and speed multipliers (campaign Dark Forest levels are about 1.6–2.2 health). |
| `waves` | sandbox waves | A list of waves; each wave is a list of `[enemy, count, gap in ms]` groups (or `{"type","count","gap"}`). Enemies: `grunt`, `runner`, `gunner`, `thief`, `husker`, `brute`, `rat`, `tumor`, `tumorling`, `drowned`, `spider`, `bigspider`, `grassmer`, `zombie`, `skeleton`, `skeletonknight`, `zombiegrunt`, `jack`, `gravedigger`, `pumpkinbomber`, `fungling`, `shroomwarrior`, `abomination`. |
| `waveScript` | from the code | Waves made in the Testing app's Waves control (the level code carries them). Each wave is a list of `{"type":"grunt","count":5,"every":0.5}` enemy blocks `{"wait":3}` cooldowns, `{"house":2}` (abandoned house number 2 breaks its door at that moment) and `{"fungi":1}` (glowshroom house number 1 lets out its 2-5 mushrooms), played with exact timing. Houses are numbered in the order they were placed; with any House or FungiHouse block in the waves, those houses no longer go off on their own. Used when `waves` is left out. |
| `code.night` | grass decides | `true` makes the level night (dark, only glowing things give light), `false` keeps it bright. Set with the sandbox's Lighting switch; left out, Glowshroom Valley grass is night and everything else is bright. |
| `sewerWave`, `lakeWave` | auto | Wave when rats leave sewers / tumorlings leave lakes (0 = never). Only filled in by themselves when `waves` is left out. |
| `bonesWave` | 3 if the map has bones | Wave when skeletons crawl out of bones (0 = never). |
| `wellWave` | 3 | Wave when tumorlings start climbing out of wells (0 = never). |
| `spiders`, `bigSpiderWave` | auto | `{"wave": 5, "count": 9}` for spiders from dens, and the wave of the big spider. |

A DLC is data only: it can add levels built from the game's existing towers, enemies and map pieces, but not new units or code. A file the game can't read shows as a card with the reason (for example "Level 2 has no road from a spawn to a base.").

An example pack is in [dlc/example-pack.json](../dlc/example-pack.json). The Halloween pack, which only adds the island for now, is [dlc/halloween.json](../dlc/halloween.json), and the Shroomed pack (the Glowshroom Valley) is [dlc/shroomed.json](../dlc/shroomed.json).
