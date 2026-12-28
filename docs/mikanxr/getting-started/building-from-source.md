---
sidebar_position: 3
title: Building from source
---

# Building from source

To modify or debug the tool, build it yourself by following these instructions. The supported build platforms are currently Windows 11, Linux (tested on Linux Mint 22.3 64-bit), and macOS on Apple silicon (tested on 27.2.1).

## Get the source

Clone the repository with its submodules. This step is the same on every platform and needs [Git](https://git-scm.com/downloads):

```console
git clone --recursive https://github.com/MikanXR/MikanXR.git
cd MikanXR
```

If you already cloned without `--recursive`, fetch the submodules from the repository folder:

```console
git submodule update --init --recursive
```

Run every command on this page from the root of the repository.

## Building on Windows

### Prerequisites

1. Visual Studio 2022 or 2026 (the free Community edition works), with these workloads:
    * Desktop development with C++
    * .NET desktop development
1. Set up your build environment using the setup script:

    ```console
    tools\SetupDevEnvironment.bat
    ```

    * It installs Git, CMake, Node.js, the .NET 10 SDK, and Python 3.12. It also adds the workloads above to Visual Studio if they are missing.
    * It installs GStreamer and part of the CUDA Toolkit, which the network and iPhone video sources need. Add `-nogstreamer` to skip both, or `-nocuda` to skip only CUDA.
    * Windows asks for administrator permission during some of the installs.
1. Open a new terminal, so that the newly installed tools are on your `PATH`.

If you would rather install [CMake](https://cmake.org/download/) yourself, Visual Studio 2026 needs CMake 4.2 or newer.

### Initial Setup Script

1. Run `InitialSetup_x64.bat`.
    * This script downloads the prebuilt dependencies into the `deps` folder. Expect several gigs of downloads.
    * It deletes any existing `build` and `deps` folders first, so you only need to run it once.
1. Run `GenerateProjectFiles_X64_VS2022.bat` (or `GenerateProjectFiles_X64_VS2026.bat`) to generate the Visual Studio solution. Run it again if you ever rerun `InitialSetup_x64.bat`.

### Build

1. Open `build\Mikan.sln`.
1. Change the configuration to **Release**, or to **RelWithDebInfo** if you plan to debug.
1. Right-click the solution and choose **Build Solution**.
1. Right-click the **INSTALL** project, in the **CMakePredefinedTargets** folder, and choose **Build**. This copies the build to the `dist\Win64` folder.

You can also build and install from the command line:

```console
cmake --build build --config Release --parallel
cmake --install build --config Release
```

### Run

Start `Mikan.exe` from the `dist\Win64` folder.

To debug in Visual Studio, right-click the **Mikan** project, choose **Set as Startup Project**, and press F5. This doesn't need the **INSTALL** step.

## Building on Linux

The setup script installs packages with `apt`, and is made for Ubuntu 24.04 and distributions based on it, such as Linux Mint 22.

### Initial Setup Script

1. Install the build tools and fetch the dependencies:

    ```console
    ./InitialSetup.sh --apt
    ```

    * `--apt` installs the compiler, CMake, Ninja, the .NET 10 SDK, and the libraries MikanXR needs. It asks for your `sudo` password.
    * The script then fills the `deps` folder. It builds FFmpeg, OpenCV, and Breakpad from source, so the first run takes a while.
    * If a step fails, run the script again. It skips the dependencies that are already there.
1. If you have an NVIDIA graphics card, you can also fetch the libraries that run the machine learning features on it. This downloads about 1.8 GB. Without them, those features run on the CPU.

    ```console
    ./InitialSetup.sh --cuda
    ```
1. Generate the build files:

    ```console
    ./tools/GenerateProjectFiles_Linux.sh
    ```

    This makes a Release build. For a debug build, add `-DCMAKE_BUILD_TYPE=Debug`.

### Build

Build everything, then install it to the `dist/Linux64` folder:

```console
cmake --build build --parallel
cmake --install build
```

### Run

Start the installed copy, which works from any folder:

```console
./dist/Linux64/mikan.sh
```

While you are making changes, you can skip the install step and run the build directly. Start it from the root of the repository, because it looks for the `resources` folder there:

```console
./build/bin/Mikan
```

MikanXR needs an X11 session, or a Wayland session with XWayland.

## Building on macOS

You need a Mac with Apple silicon and macOS 14 or newer.

:::warning[Keep the repository out of iCloud]

Don't clone into a folder that iCloud syncs, which can include `Documents` and `Desktop`. iCloud adds attributes to the files that stop the app from being signed, and the build fails. A folder such as `~/GitHub` works.

:::

### Prerequisites

1. [Xcode](https://developer.apple.com/xcode/). Install the full app and open it once to finish its setup. The Command Line Tools alone are not enough.
1. [Homebrew](https://brew.sh/)

### Initial Setup Script

1. Install the build tools and fetch the dependencies:

    ```console
    ./InitialSetup_macOS.sh --brew
    ```

    * `--brew` installs CMake, Ninja, the .NET 10 SDK, and a few other build tools with Homebrew.
    * The script then fills the `deps` folder. It builds several libraries from source, including FFmpeg and OpenCV, so the first run takes a while.
    * If a step fails, run the script again. It skips the dependencies that are already there.
1. Generate the build files:

    ```console
    ./tools/GenerateProjectFiles_macOS.sh
    ```

    This makes a Release build. For a debug build, add `-DCMAKE_BUILD_TYPE=Debug`.

### Build

Build everything, then install the app to the `dist/MacArm64` folder:

```console
cmake --build build --parallel
cmake --install build
```

### Run

Start the installed app:

```console
open dist/MacArm64/Mikan.app
```

While you are making changes, you can skip the install step and run the build directly. Start it from the root of the repository, because it looks for the `resources` folder there:

```console
./build/bin/Mikan.app/Contents/MacOS/Mikan
```

SteamVR tracking is not available on macOS.

## Starting over

To throw away a broken build, delete the `build` folder and generate the build files again. To fetch the dependencies again as well:

- **Windows:** run `InitialSetup_x64.bat`, which always starts clean.
- **Linux:** run `./InitialSetup.sh --clean`.
- **macOS:** run `./InitialSetup_macOS.sh --clean`.

All three delete the `build` folder too, so generate the build files again afterwards.
