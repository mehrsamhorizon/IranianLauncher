# Iranian Launcher

[![Latest release](https://img.shields.io/github/v/release/mehrsamhorizon/IranianLauncher?style=flat-square&color=FF4D6D)](https://github.com/mehrsamhorizon/IranianLauncher/releases/latest)
[![License: GPL-3.0](https://img.shields.io/badge/license-GPL--3.0-FFB347?style=flat-square)](LICENSE)
[![Platform: Windows 10/11 x64](https://img.shields.io/badge/platform-Windows%2010%2F11%20x64-2DE2C5?style=flat-square)](#requirements)

A cinematic, GTA VI-inspired Persian launcher for Xbox Series X|S (GDK) compatibility layers on Windows. It installs, builds, updates and launches community runners, with live port progress, in-app update notifications and estimated FPS for your own hardware.

Iranian Launcher is a GPL-3.0 fork of [Americas Launcher](https://github.com/isaac-btw/AmericasLauncher) by isaac-btw. See [Credits](#credits).

> This project is intended **only for games you legally own**, unpacked on your own PC. Iranian Launcher does **not** include, download or distribute games, keys or console SDK files.

## Screenshots

| Home | Launch | Settings |
|---|---|---|
| ![Iranian Launcher - Home](docs/images/home.png) | ![Iranian Launcher - Launch](docs/images/launch.png) | ![Iranian Launcher - Settings](docs/images/settings.png) |

## Features

- **Cinematic interface:** a dark, poster-style Persian visual identity with custom window chrome.
- **One-click install and update:** checks for Git, Visual Studio C++ Build Tools and Rust, installs what is missing with `winget`, then clones and builds source-based runners locally. Leila and Darner download prebuilt executables instead.
- **Integrated console:** runner build and update output streams into the launcher's log box, with no separate CMD window. Game output is written to a log file and shown in batches, so the launcher can never block the game.
- **Stop Game:** the Launch button turns into Stop Game and closes the game plus any runner process it left behind.
- **Xbox Series X / S selector:** chooses the console per runner where the runner supports it. Every runner starts with the option off.
- **GPU selector and recommended settings:** applies the settings each runner's own project recommends for AMD or Nvidia. Your own launch options take priority.
- **Dedicated runner pages:** Darner (Old Nvidia-VIctory) has its own page with last/old installs and framegen; FoxHound has its own install and launch page.
- **XCL support:** runs the game from its unpacked folder through an overlay, without modifying the game folder.
- **Custom Runners:** add up to three runners of your own from a GitHub repository that builds like a VIctory fork.
- **Quick Play:** set a runner up once on Home, then check for updates, build and play from one place.
- **Saves and mods:** open the game's save and mod folders, and install community save zips with Auto Save.
- **Live port status:** built-in tracker powered by [Portwatch VI](https://portwatch-vi.xyz/), with each build's reported FPS and test GPU.
- **Estimated FPS for your PC:** detects your CPU and GPU, then shows an approximate 1080p FPS range for every runner. Estimates, not benchmarks.
- **In-app notifications:** a bell in the title bar reports launcher releases and new Darner/FoxHound builds. Launcher updates install from inside the app; runner alerts jump straight to the update.
- **Faster navigation:** search the runner list, copy or clear the build log from its context menu, and use Ctrl+1…9, Ctrl+F and F5.
- **Diagnostics:** one click exports logs, config, system information and runner data as a zip for bug reports.
- **Languages:** English, Russian, Spanish, French, Turkish, Polish, Portuguese (BR), Simplified Chinese and Italian. Logs and release notes stay in English.
- **Self-update:** checks GitHub Releases, shows the latest release notes and can install updates from inside the app. An optional Auto Update switch installs new versions on startup.
- **Storage and cache:** shows how much space each runner and the shader/pipeline cache use, and can remove them.

## Requirements

- Windows 10 or 11, 64-bit
- [winget](https://learn.microsoft.com/windows/package-manager/) (App Installer) for dependency setup
- A Direct3D 12 GPU with Shader Model 6.6 and mesh shaders. XCL also needs the Windows SDK's DXC and the system XGameRuntime.
- Several GB of free disk space and an internet connection for the first runner setup
- [.NET 8 SDK](https://dotnet.microsoft.com/download) only if you build the launcher from source

## Install and run

1. Download the latest `IranianLauncher-v*-win-x64.zip` from [Releases](https://github.com/mehrsamhorizon/IranianLauncher/releases).
2. Extract it anywhere. There is no installer.
3. Run `IranianLauncher.exe`.
4. Open **Settings**, choose your **Game Folder** and **Game Executable**, then pick a runner on **Launch** and click **Install / Update**.

The first setup can take several minutes because the launcher may install Visual Studio C++ Build Tools and Rust.

## Supported runners

Runners are third-party projects that the launcher builds from source on your PC. Review a runner's code before you run it. Runners are configured in the launcher's `Data\runners.json`.

| Runner | Based on | Best with | Repository |
|---|---|---|---|
| **XCL** | Independent Xbox Series compatibility layer | Both | [xcl-dev/xcl](https://github.com/xcl-dev/xcl) |
| **Darner (Old Nvidia-VIctory)** | VIctory fork (Nvidia) | Nvidia | [TrustNo1/Darner](https://git.gtahub.st/TrustNo1/Darner) (git.gtahub.st) |
| **CGBJ - Victory Based** | VIctory fork | Nvidia | [DoubleGhosty/cool_fox](https://github.com/DoubleGhosty/cool_fox) |
| **ReVIctory** | VIctory fork (AMD RDNA 4) | Both | [ReTerryDavis/ReVIctory](https://github.com/ReTerryDavis/ReVIctory) |
| **VIctory - SandBar** | VIctory fork | Unknown | [SandBar-developer/VIctory-SandBar](https://github.com/SandBar-developer/VIctory-SandBar) |
| **Leila** | Independent (prebuilt `leila.exe`, nothing is built) | Unknown | [tshadofr/Leila](https://github.com/tshadofr/Leila) |
| **Custom Runner 1 / 2 / 3** | Your own repository (builds like a VIctory fork) | Unknown | The GitHub URL you enter in **Settings > Custom Runners** |

## Settings and data

Iranian Launcher stores its configuration, logs and runner sources in:

```text
%LocalAppData%\IranianLauncher\
```

| Path | Contents |
|---|---|
| `config.json` | Game paths, runner choices and launcher settings |
| `logs\` | Runner and game logs |
| `sources\` | Cloned runner source code |
| `update.log`, `crash.log` | Update and crash diagnostics |

On first start, if the old `%LocalAppData%\AmericasLauncher` folder exists and the new folder does not, the launcher copies the old contents once. The old folder is never deleted or modified, and an existing new folder is left untouched.

## Source

The launcher is GPL-3.0. Until the full repository is published, the complete corresponding source for every release is attached to that release as `IranianLauncher-v*-source.zip`.

```powershell
# after extracting the source archive
cd IranianLauncher/src/AmericasLauncher
dotnet build
dotnet run
```

To create a self-contained release build:

```powershell
dotnet publish -c Release -r win-x64 --self-contained true `
  -p:PublishSingleFile=true `
  -p:IncludeNativeLibrariesForSelfExtract=true `
  -o publish
```

The published launcher is `publish\IranianLauncher.exe`. The release workflow builds the same zip on every `v*.*.*` tag.

## License

Iranian Launcher is free software under the [GNU General Public License v3.0 only](LICENSE) (`GPL-3.0-only`).

## Credits

**Based on Americas Launcher by isaac-btw (GPL-3.0).**

- Upstream project: [github.com/isaac-btw/AmericasLauncher](https://github.com/isaac-btw/AmericasLauncher)
- Iranian Launcher is an independent fork. It is not affiliated with, endorsed by or maintained by isaac-btw.
- The original copyright and license notices are retained. See [NOTICE](NOTICE) for details.

## Disclaimer

Iranian Launcher has **no affiliation, association, authorization, endorsement or connection whatsoever with Grand Theft Auto (GTA), Rockstar Games or Take-Two Interactive**. It is also not affiliated with the developers of XCL, VIctory, Darner, FoxHound, Leila, Portwatch VI or any other runner listed here; those projects are developed separately under their own licenses. Use only with game files you legally own. Pirated or leaked content is not supported.
