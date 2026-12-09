# atlas (modded)

ATLAS, the Automated Titan Level 3 Assistant, is a MUSHclient plugin for Aardwolf by **Durel**
(version 1.0.0, 2018). This is Cirrus's modified version of it, with the additions listed below.
All credit for the original plugin goes to Durel. The modified version is **v1.4.2**.

It knows the rooms of Titan level 3 and moves you through them one step at a time, finds the
shortest (and the safest: explored since the last repop) way between rooms, and answers
groupmates' `marco` requests. This version adds a charge mode for knights, a reload command, side
trips to the fountain rooms and the vault, and a trip round level 2.

## About this copy

- **atlas is Durel's work.** Durel never published it, but copies of 1.0.0 have been passed round
  in clan plugin collections for years. Durel has since left Aardwolf and can't be reached, so this
  copy is shared unofficially, to keep the plugin working and to share the changes. It is not made
  or endorsed by Durel.
- **There is no licence for Durel's code**, and this repository doesn't grant one.
- **It will be taken down on request:** if you are Durel, or speak for them, open an issue and it
  goes.

## Install

1. Open [atlas.xml](atlas.xml), click **Raw**, and save it into your MUSHclient `worlds\plugins`
   folder.
2. In MUSHclient, File -> Plugins -> Add, and pick it. If you already have Durel's atlas, remove
   that one first (or save this one over it and reinstall it): they have the same plugin id. Your
   settings (path, pre-move commands, polo, ...) are kept.
3. Type `atlas help`.

Already have this version (1.4.0 or newer)? `atlas update` says whether there is a newer one, and
`atlas update install` then `atlas reload` installs it.

It needs the Lua modules that ship with the Aardwolf MUSHclient package (`gmcphelper`, `wait`,
`check`, `tprint`, `constants.lua`, `aardwolf_colors.lua`) and the Aardwolf GMCP handler.
`atlas commlog on` needs the communication log plugin. `atlas reload` needs scripting on for the
world.

## What this version adds

| Command | What it does | Since |
|---|---|---|
| `atlas charge on\|off` | Knights: `atlas next` charges into the next room instead of walking | 1.1.0 |
| `atlas reload` | Reloads the plugin and shows the version change | 1.1.0 |
| `atlas status tame\|taming\|untame` | What `atlas next` does at the two fountain rooms | 1.2.0 |
| `atlas includevault on\|off` | Picks up the band from the vault, once per repop | 1.2.1 |
| `atlas level2 on\|off` | After a clean lap of L3, a trip round every room of level 2 | 1.3.0 |
| `atlas reset` | Back to laps of L3 at once: drops the level 2 trip (or a side trip) | 1.3.2 |
| `atlas update [install]` | Is there a newer version here? Install it | 1.4.0 |

Each setting is shown by the plain command (`atlas charge`, `atlas status`, ...), listed by
`atlas display`, and kept across reloads.

### Charge mode (`atlas charge on|off`, 1.1.0)

When on, `atlas next` sends `charge <direction>` (`charge north`, `charge down`, ...) instead of the
bare direction, so a knight charges into each room and takes the aggro. Special exits are converted
too: `open door; e` becomes `open door; charge east`. Your pre-move commands (`atlas command`) still
run first. `atlas exit`, `atlas portal` and `atlas safe` still walk. Off by default.

### Reload (`atlas reload`, 1.1.0)

Reloads the plugin from its file, after you've saved a new version say, and the reloaded copy shows
the version change: `[ATLAS] Reloaded: 1.2.0 > 1.3.1` (or `(same version)`). Any other load, a
restart or a reinstall, prints `[ATLAS] Updated: old > new` when the version changed. Durel's 1.0.0
recorded no version, so the first load after it shows `1.0.0 > 1.3.1`.

### The fountain rooms (`atlas status tame|taming|untame`, 1.2.0)

Behind a door west of 38308 is the Fountain of Youth (38311, full HP); behind a door east of 38296 is
the Fountain of Power (38312, full mana). Whoever drinks restores everyone in the room. Each has a
guardian that a shaman, hunter or crafter can tame.

- `untame` (the default): `atlas next` passes them by, as in Durel's version.
- `tame`: at each of those rooms `atlas next` sends, one per press, `open door; <way in>`, then
  `drink fountain; <way out>`, then carries on along the path. Every lap. (Before 1.4.2 each of the
  door, the way in, the drink and the way out was its own press.)
- `taming`: `open door; say tame <east|west>`. Wait for the tamer to say it's done, then `atlas next`
  for the way in, and `drink fountain; <way out>`. Once both fountains have been walked this way the status becomes
  `tame` by itself.
- With charge mode on, the way in still walks (charging in would attack the guardian) and the way
  out charges. Pre-move commands aren't sent with the fountain steps.
- If the walk in doesn't happen (no master key, say), `atlas next` sends it again. Walked in or out
  by hand, `atlas next` carries on from where you are. A dead or rebooted guardian comes back
  untamed: set the status again.

### The vault (`atlas includevault on|off`, 1.2.1)

A band spawns on the floor of the vault under 38287 each repop. When on, and the fountain status is
`tame` or `taming`, `atlas next` sends, one per press at 38287, `open vault; down`, then
`get band; keep band; up`, then carries on along the path. Off by default.

- Under `untame` the vault is passed by, whatever this setting says.
- Once per repop: after `get band` the vault is passed by until the Titans repop, or until you type
  `atlas includevault on` again.
- As with the fountains, the way in walks and the way out charges in charge mode.
- `atlas master` already goes into the vault as part of its path, so with that path this setting
  does nothing.

### Level 2 (`atlas level2 on|off`, 1.3.0)

After a full lap of L3, back to south of Salkin (38285), with no repop during it, `atlas next` goes
round level 2 (the Keep) and back, then starts the next lap. Off by default.

- `s`, `d`, `s` to the L3 portal room, `enter portal` to Before a Portal, `enter stair` down to
  the Crystal Obelisk;
- the inner courtyard: `n e s s w w n n e`; the outer ring: `n e e s s s s w w w w n n n n e e`;
- back: `s s` to the Obelisk, `u` to Before a Portal, `enter portal`, then `n u n` to south of Salkin.

That is every room of level 2. A repop during the lap means another lap of L3 first. The trip moves
like the path: pre-move commands first, and charging in charge mode (`enter portal` and
`enter stair` aren't charged). A move that didn't happen is sent again, walking on by hand is picked
up, and after a reload on level 2 the trip carries on from the room you're in. Off the route on
level 2 it says so and sends nothing; `atlas level2 off` drops a trip under way.

**With level 2 off, on level 2** (1.4.1), `atlas next` just keeps looping level 2: from the Crystal
Obelisk round the inner courtyard and the outer ring and back, over and over (from Before a Portal it
goes down the stair first). It never takes you back to L3; `atlas reset` does.

Leaving level 2 before the trip has been round it (back through the portal, down to L1, out of the
area, a recall or a death) drops the trip the moment you're out, and so does turning back or off on
the way there or on the way back up: `atlas next` follows the L3 path from wherever you are, and
level 2 comes after the next full lap. Going out through the portal at the end of the trip still
carries on up to south of Salkin. On level 2 with no trip after a reset (or after leaving a trip,
with level 2 on), `atlas next` leads you out the shortest way, through the portal.

### Reset (`atlas reset`, 1.3.2)

For when the leader wants to go straight back to laps of L3: wherever you are, `atlas reset` drops
the level 2 trip, a fountain or vault visit under way, and the lap so far, so level 2 comes after
the next full lap from south of Salkin. On level 2, `atlas next` then leads you out. Your settings,
the band and the explored rooms are left alone.

### Help (1.3.1)

`atlas help` lists the new commands, with the command column wide enough for all of them, and ends
with your current settings (1.4.1): charge, status, includevault, level2, polo, commlog, exploder,
zarconis and the pre-move command.

### Updates (`atlas update`, 1.4.0)

`atlas update` looks up the newest version published here and says whether you have it.
`atlas update install` downloads it, checks it (its checksum, and that it is atlas of that version),
keeps your current file as `atlas.xml.<date>-update.bak`, and puts the new one in place. Type
`atlas reload` to load it: it never reloads by itself. The requests run in the background, so the game
doesn't pause, and if anything doesn't check out nothing is changed. `atlas update install force`
installs the newest version even if you have it already.

## All commands

- **The path through L3:** `atlas path <dirs>`, `atlas default`, `atlas moat`, `atlas master`,
  `atlas display`.
- **Moving, one step at a time:** `atlas next`, `atlas exit`, `atlas portal`, `atlas safe`,
  `atlas charge on|off`, `atlas status tame|taming|untame`, `atlas includevault on|off`,
  `atlas level2 on|off`, `atlas reset`.
- **Asking for and giving directions:** `atlas report [channel]`, `atlas marco`, `atlas polo on|off`,
  `atlas route <from> <to>`.
- **Advanced:** `atlas command <cmds>` (pre-move commands), `atlas commlog on|off`,
  `atlas exploder on|off`, `atlas zarconis on|off`.
- **The plugin:** `atlas version`, `atlas reload`, `atlas update [install]`, `atlas help`. Plain
  `atlas` shows the help.

## Changes

- **1.4.2:** the fountain and vault side trips take two presses of `atlas next` instead of four
  (`open door; west`, `drink fountain; east`, `open vault; down`, `get band; keep band; up`); the vault trip now sends `keep band` too, as the master path does.
- **1.4.1:** with level 2 off, `atlas next` on level 2 keeps looping it; `atlas help` shows your
  current settings.
- **1.4.0:** `atlas update` and `atlas update install`.
- **1.3.2:** `atlas level2 on|off` (was `atlas includelevel2`); leaving level 2 part way round
  resets to laps of L3; `atlas reset`.
- **1.3.1:** `atlas help` lines up again with the new commands in it.
- **1.3.0:** level 2 (`atlas includelevel2 on|off`, now `atlas level2`).
- **1.2.1:** `atlas includevault on|off`.
- **1.2.0:** `atlas status tame|taming|untame`.
- **1.1.0:** `atlas charge on|off` and `atlas reload`.
- **1.0.0:** Durel's original.
