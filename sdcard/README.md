# SD card files

| folder | for |
|---|---|
| `../metadata/` | official firmware (1.0.3 or newer): four slots in a 384 KiB `.sgstates` file, written at normal exit |
| `savestate-firmware/cores/Retro-Bub.SG1000/` | a firmware with on-demand core files (my firmware): individual `.ss0`-`.ss3` files, written immediately |

Copy the JSON files of one variant to a `cores/Retro-Bub.SG1000/` folder on the card and put the bitstream next to them
(`sg1000-gamebub_rev4.bit` for rev4, `sg1000-gamebub_rev2.bit` for rev2; `core.json` lists both).

On the official firmware, states saved during a session are lost if the game does not exit normally. The two kinds
of state files are not converted into each other.
