# DOS for SpecNext

What the DOS PC cores of the ZX Spectrum Next have in common on the SD card.

| Folder | Contents |
|---|---|
| `dos/` | The script that makes the FreeDOS zip for the card, and its files |
| `third_party/freedos-kernel` | Submodule with the FreeDOS kernel's source, never edited here |

The cores start from the same card and the same root folder, so they use the same FreeDOS files.

`third_party/freedos-kernel` is the [FreeDOS kernel](https://github.com/FDOS/kernel), from the branch `specnext` of [our fork](https://github.com/StalePixels/freedos-kernel-for-SpecNext). The fork adds `boot/fat32lba.inc`, the FAT32 code that finds and loads `KERNEL.SYS`, for the boot ROM of a core. Clone with `--recurse-submodules` to get it. `dos/build.py` does not need it.

GPL-3. The FreeDOS kernel, `fat32lba.inc` included, is under the GPL, version 2 or newer.
