# Building Custom Wine 11.23 for Engine DJ 5.4.0

## Overview

This document describes how to build and install a custom Wine 11.23 environment for running Engine DJ 5.4.0 on Linux.

The build includes six compatibility patches and a dedicated USB launcher to support exporting playlists to exFAT-formatted USB drives.

The installation uses a separate Wine directory and prefix, leaving existing Wine installations untouched.

## Tested Environment

| Component | Version / Details |
|---|---|
| Linux distribution | CachyOS |
| Architecture | x86_64 |
| Wine | 11.23 |
| Engine DJ | 5.4.0 |
| USB filesystem | exFAT |
| DJ hardware | Denon Prime 4 G2 |
| USB export | Verified working |

## Wine Source

The project is based on Wine 11.23.

The source archive used for this build was:

`wine-11.23.tar.xz`

SHA-256 checksum:

`b3eeee8837383b3eefb65e5b95851a2568d1dc54702cb100207dd0082b1a227f`

The source was extracted into:

`~/wine-enginedj-build/wine-11.23`

## Compatibility Patches

Six patches were applied to the Wine 11.23 source tree, in the following order:

1. `0001-exfat-filesystem-support.patch`
2. `0002-audio-device-deterministic-guids-and-topology.patch`
3. `0003-wineserver-fifo-lock-queue.patch`
4. `0004-mountmgr-prevent-duplicate-drive-letter-fixed.patch`
5. `0005-wineserver-clamp-short-send-timeouts.patch`
6. `0006-explorer-honor-select-argument.patch`

All six patches applied successfully.

The patches are maintained in the project's `patches/` directory.

### Applying the Patches

After extracting the Wine 11.23 source archive, open a terminal and change to the Wine source directory:

```bash
cd ~/wine-enginedj-build/wine-11.23
```

Set the path to the project's patches directory:

```bash
PATCH_DIR="$HOME/Github-EngineX-Stem/EngineDJ-Wine/patches"
```

Apply the six patches in the specified order:

```bash
patch -p1 < "$PATCH_DIR/0001-exfat-filesystem-support.patch"
patch -p1 < "$PATCH_DIR/0002-audio-device-deterministic-guids-and-topology.patch"
patch -p1 < "$PATCH_DIR/0003-wineserver-fifo-lock-queue.patch"
patch -p1 < "$PATCH_DIR/0004-mountmgr-prevent-duplicate-drive-letter-fixed.patch"
patch -p1 < "$PATCH_DIR/0005-wineserver-clamp-short-send-timeouts.patch"
patch -p1 < "$PATCH_DIR/0006-explorer-honor-select-argument.patch"
```

Each command should report the files being patched. Check that no patch failures or rejected hunks are reported before continuing with the build.

## Build Configuration

From the Wine source directory, configure the build using:

```bash
./configure --enable-archs=i386,x86_64 \
    --prefix="$HOME/wine-enginedj-5.4.0/wine"
```

This enables both i386 and x86_64 Windows architectures and sets the installation directory to a dedicated location in the user's home directory.

## Compilation

Compile Wine using:

```bash
make -j20
```

Install the compiled Wine build using:

```bash
make install
```

Verify the installed version:

```bash
~/wine-enginedj-5.4.0/wine/bin/wine --version
```

Expected output:

```text
wine-11.23
```

## Installation Layout

The custom Wine installation and Engine DJ prefix use the following directory structure:

```text
~/wine-enginedj-5.4.0/
├── wine/
│   └── Custom Wine 11.23 installation
└── prefix/
    └── Dedicated Engine DJ Wine prefix
```

## Initialising the Wine Prefix

Create the installation directory:

```bash
mkdir -p ~/wine-enginedj-5.4.0
```

Initialise the dedicated Wine prefix:

```bash
WINEPREFIX="$HOME/wine-enginedj-5.4.0/prefix" \
~/wine-enginedj-5.4.0/wine/bin/wineboot --init
```

This creates a separate Windows environment for Engine DJ without modifying existing Wine prefixes.

## Installing Engine DJ

Install the official Engine DJ 5.4.0 Windows installer into the new prefix:

```bash
WINEPREFIX="$HOME/wine-enginedj-5.4.0/prefix" \
~/wine-enginedj-5.4.0/wine/bin/wine \
"$HOME/Downloads/Engine_DJ_5.4.0_37ba517494_Setup.exe"
```

The application is installed at:

```text
C:\Program Files\Engine DJ\Engine DJ.exe
```

## Launching Engine DJ

The application can be launched directly with:

```bash
WINEPREFIX="$HOME/wine-enginedj-5.4.0/prefix" \
"$HOME/wine-enginedj-5.4.0/wine/bin/wine" \
"$HOME/wine-enginedj-5.4.0/prefix/drive_c/Program Files/Engine DJ/Engine DJ.exe"
```

## USB Launcher

The project includes a dedicated USB launcher:

`scripts/enginedj-usb`

The launcher is configured to use:

```bash
ROOT="$HOME/wine-enginedj-5.4.0"
PREFIX="$ROOT/prefix"
WINE="$ROOT/wine/bin/wine"
```

The launcher provides:

- Detection of mounted USB drives.
- Selection of the USB drive to use.
- Wine drive mappings for USB access.
- Removable-drive configuration.
- Launching Engine DJ using the dedicated Wine prefix.
- Support for launching Engine DJ without a USB drive connected.

Check the launcher syntax with:

```bash
bash -n scripts/enginedj-usb
```

## Verified USB Export Workflow

The following complete workflow was successfully tested:

1. Connect an exFAT-formatted USB drive to Linux.
2. Mount the USB drive.
3. Start Engine DJ using the project USB launcher.
4. Open Sync Manager.
5. Select the USB drive.
6. Export a playlist.
7. Close Engine DJ.
8. Unmount the USB drive safely in Linux.
9. Connect the USB drive to a Denon DJ deck.
10. Confirm that the exported tracks are available and play correctly.
11. Reconnect the USB drive to Linux.
12. Mount the drive and launch Engine DJ again.
13. Confirm that the USB drive and Engine DJ library continue to work correctly.

**Result:** Playlist export, playback on Denon DJ hardware, and subsequent reconnection to Linux were all successfully verified.

## Important Notes

- This is an unofficial community project.
- Existing Wine installations and prefixes should be kept separate from this custom build.
- Obtain Engine DJ from its official distribution source and comply with its licence.
- USB drives should be safely unmounted before disconnecting them from Linux.

## Acknowledgements

Thanks to `djzogmelbourne2` for the original Wine Engine DJ project and the work that helped make this project possible.

Original project:

https://codeberg.org/djzogmelbourne2/wine-enginedj

This project builds upon that work with updated patches, a dedicated Wine 11.23 installation, and a tested USB export workflow.
