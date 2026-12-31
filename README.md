# Engine DJ on Linux — Custom Wine 11.23

Run **Engine DJ 5.4.0** on Linux using a custom build of **Wine 11.23** with six compatibility patches and a dedicated USB export launcher.

This project documents a tested configuration for running Engine DJ on Linux, including USB device detection and export through Engine DJ's Sync Manager.

## Project status

- Engine DJ version: **5.4.0**
- Wine version: **11.23**
- Linux platform tested: **CachyOS (Arch Linux-based)**
- Architecture: **x86_64**
- USB filesystem tested: **exFAT**
- USB export: **Working with the supplied launcher**

## Installation layout

The installation uses a dedicated directory in the user's home directory:

```text
~/wine-enginedj-5.4.0/
├── wine/       # Custom Wine 11.23 installation
└── prefix/     # Dedicated Engine DJ Wine prefix
```

## Acknowledgements

This project is based on the work of **djzogmelbourne2** and the original
[Wine Engine DJ project on Codeberg](https://codeberg.org/djzogmelbourne2/wine-enginedj).

I would like to express my sincere appreciation and gratitude for his work,
research, and contribution. His work provided the foundation and inspiration
for this project.

Thank you for making your work available and helping make Engine DJ on Linux
possible.


## Compatibility patches

This project includes six patches for Wine 11.23:

| Patch | Description |
|---|---|
| `0001` | exFAT filesystem support |
| `0002` | Deterministic audio device GUIDs and topology |
| `0003` | Wineserver FIFO lock queue |
| `0004` | Prevent duplicate drive-letter fixed-device handling |
| `0005` | Clamp short wineserver send timeouts |
| `0006` | Make Explorer honour the select argument |

The patches are stored in the [`patches/`](patches/) directory.

## USB export support

The supplied launcher in [`scripts/enginedj-usb`](scripts/enginedj-usb):

- Detects mounted exFAT USB devices connected over USB.
- Allows selection when multiple eligible drives are mounted.
- Creates Wine drive mappings for the selected USB device.
- Configures the Wine drive as removable so Engine DJ can recognise it.
- Starts Engine DJ using the dedicated Wine prefix.

The launcher also supports starting Engine DJ without a connected USB drive.

## Disclaimer

This is an unofficial community project. It is not affiliated with, endorsed by, or supported by Engine DJ, inMusic, or the Wine project.

Engine DJ and Wine are the property of their respective owners. Users must obtain Engine DJ from its official distribution source and comply with its applicable licence terms.
