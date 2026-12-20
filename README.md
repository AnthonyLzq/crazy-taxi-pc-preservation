# Crazy Taxi PC Preservation (1999/2002)

Working preservation and playability restoration for **Crazy Taxi** (PC/Windows, 2002, Strangelite port of Sega's 1999 NAOMI arcade game), tested on the ROG Ally X.

- Portfolio guide: https://www.anthonylzq.dev/preservation/crazy-taxi/
- Archive.org item: https://archive.org/details/crazy-taxi-pc-preservation-pack

## Contents

- `preservation-guides/crazy-taxi.md` - the working configuration: verified multi-language Rerelease ISO with SHA-256, interactive InstallShield 6 install, disc-mount for the disc check, Windows XP compatibility, controls, Steam Input and the problem/fix table.
- `preservation-guides/steam-layouts/` - the owner's Steam Input layout (.vdf, workshop `3859986350`) as exported by Steam.
- `configs/crazy-taxi/steam-input/` - the same layout, the grid art (`grid/`), the owner's cover art masters (`covers/`, with SHA-256) and the mapping README.
- `CHECKSUMS.txt` - SHA-256 of the Archive.org item files; verify with `shasum -a 256 -c CHECKSUMS.txt`.

## Sources

- Multi-language Rerelease (MyAbandonware `crazy-taxi-cko`): `Crazy-Taxi_Win_EN-FR-DE-ES-IT_ISO-Version-Rerelease.zip`, SHA-256 `6c65595f30a69ac4b581d280aecb1ec668124097e8371a86bc569367253489cf` → `Crazy Taxi (Italy) (En,Fr,De,Es,It) (Rerelease).iso`, SHA-256 `4091c374a20e8202bc334fb49f8513abacae825fcf11f6752afa226a1a89bac6`.

## Archive.org item

The item [crazy-taxi-pc-preservation-pack](https://archive.org/details/crazy-taxi-pc-preservation-pack) holds the original multi-language Rerelease ISO ZIP, the guide and configs (16 files, md5-verified).
