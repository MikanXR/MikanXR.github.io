---
sidebar_position: 1
title: Installing
---

# Installing

Prebuilt releases for Windows and Linux (x64) are on the [Releases](https://github.com/MikanXR/MikanXR/releases) page. There is no macOS download yet, so on a Mac you need to [build from source](./building-from-source.md#building-on-macos).

Each release has several files. You only need the one named for your platform below. The `ClientSDK` and `symbols` files are for developers.

## Windows

1. Download `Mikan_<version>_Win64.zip`.
1. Extract it to a folder of its own.
1. Run `Mikan.exe` from that folder.

## Linux

The Linux release is made to run inside the Steam Linux Runtime 4.0, which Steam provides. It may not start outside it, depending on your distribution.

1. In Steam, install **Steam Linux Runtime 4.0**. It is listed under **Tools** in your library.
1. Download `Mikan_<version>_Linux64.tar.gz`.
1. Extract it to a folder of its own, because the archive has no top-level folder:

    ```console
    mkdir -p ~/Mikan
    tar -xzf Mikan_<version>_Linux64.tar.gz -C ~/Mikan
    ```
1. Start MikanXR inside the runtime:

    ```console
    ~/.steam/steam/steamapps/common/SteamLinuxRuntime_4/run -- ~/Mikan/mikan.sh
    ```

    If Steam keeps its games in another library folder, use that folder's `steamapps/common` instead.

If you have an NVIDIA graphics card, run `fetch-nvidia.sh` from the extracted folder to download the libraries that run the machine learning features on it. Without them, those features run on the CPU.

## Next step

Continue with [Initial setup](./initial-setup.md).
