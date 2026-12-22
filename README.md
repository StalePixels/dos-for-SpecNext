# DOS for SpecNext

What the DOS PC cores of the ZX Spectrum Next have in common on the SD card.

| Folder | Contents |
|---|---|
| `boot/` | FAT32 code that finds and loads `KERNEL.SYS`, for the boot ROM of a core |
| `dos/` | The script that makes the FreeDOS zip for the card, and its files |

The cores start from the same card and the same root folder, so they use the same FreeDOS files.

GPL-3. `boot/fat32lba.inc` is from the FreeDOS kernel's boot sector, GPL version 2 or newer.
