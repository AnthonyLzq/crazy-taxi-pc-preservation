# Steam Input config for Crazy Taxi (PC, 2002) on the ROG Ally X

`crazy taxi (1999) - xbox rog ally x_0.vdf` is the Steam Input configuration
(controller_mappings v3) installed for the "Crazy Taxi (1999)" shortcut and
published by the owner as workshop **3859986350**. It maps the Ally pad to the
game's default keyboard controls (see `preservation-guides/crazy-taxi.md`).

## Mapping

| Ally control | Key sent | In-game action |
| --- | --- | --- |
| Left stick | Arrow keys | Move cursor / steering |
| D-pad | Arrow keys | Move cursor / steering |
| RT | ↑ | Accelerate |
| LT | ↓ | Brake |
| A | A | Accept / Confirm · Reverse gear |
| B | S | Cancel / Back · Forward gear |
| X | Enter | Start game / Pause |
| Y | Tab | Destination reminder |
| LB | A | Reverse gear |
| RB | S | Forward gear |
| L3 | Tab | Destination reminder |
| R3 | Tab | Destination reminder |
| Menu (Start) | Enter | Start game / Pause |
| View | Tab | Destination reminder |

The game reads DirectInput and the Ally pad is XInput: the Steam Input layout is what
makes the controller work, so the game must be launched from Steam.

## Where Steam stores it

```
Steam\steamapps\common\Steam Controller Configs\<account id>\config\<game name lowercased>\<controller id>.vdf
```

For this game on the Ally X: `...\config\crazy taxi (1999)\b05-1b4c-af78bb5.vdf`, indexed by
`configset_b05-1b4c-af78bb5.vdf` (entry `"crazy taxi (1999)"` → `"workshop" "3859986350"`).

## Published layout

- Workshop id: **3859986350**
- Link: `steam://controllerconfig/3320440772/3859986350`
- Title: Crazy Taxi (1999) - Xbox Rog Ally X
- Author (Steam alias): xdxdxd
- Evidence: `layout-screenshot.png` (Steam Layout Details dialog, captured on the Ally)

## Apply

1. In Steam: open the `steam://controllerconfig/3320440772/3859986350` link (or the game's
   Controller settings → browse community layouts → "Crazy Taxi (1999) - Xbox Rog Ally X").
2. Or copy the VDF over `...\config\crazy taxi (1999)\b05-1b4c-af78bb5.vdf` with Steam closed
   (backup the old file) and keep `configset_b05-1b4c-af78bb5.vdf` pointing to the workshop entry.
3. Keep the Windows XP SP3 compatibility flag on `Crazy_Taxi_PC.exe` (`~ HIGHDPIAWARE WINXPSP3`)
   and the disc image mounted at `F:`.
4. Launch "Crazy Taxi (1999)" from Steam (Steam Input only injects into processes Steam starts).

## Grid art

`grid/3320440772*.png` (header 460x215, portrait 600x900, hero 1920x620, logo 256x256,
icon 64x64) — installed in `Steam\userdata\<account id>\config\grid\`. Built from the
owner's covers in `covers/` (masters also live in the owner's cover library
`Pictures\Portadas\` with their original names).
