It seems that both the existing README content and the new content you want to incorporate are empty. To help you improve the README.md file, I can provide a general template and suggestions for common sections that are typically included in a README. You can then fill in the specific details of your project.
# RE5 Custom Mod Menu

Offline mod menu and save editor for **Resident Evil 5 Gold Edition**.

## Project

- **Project:** Project Hydra
- **Developer:** FG
- **Target:** Windows / .NET 9
- **Game:** Resident Evil 5 Gold Edition
- **Mode:** Offline use

## Features

- Select the RE5 game folder and launch `Launcher.exe`.
- Configure offline mode and local lobby settings in `codex.ini`.
- Toggle unlimited health, ammo, coins, grenades, eggs, and Mercenaries timers.
- Apply Chris and Sheva costumes.
- Enable native infinite ammo.
- Set coins, exchange points, campaign chapter, stage, difficulty, and Mercenaries score.
- Select a custom `savedata.bin` file.
- Unlock save content and update saved coins and exchange points.
- Automatically create a `.bak` backup before modifying a save.
- Restore the selected save backup.

## Requirements

- Windows
- Resident Evil 5 Gold Edition
- A compatible offline game installation and save file
- To build from source: .NET 9 SDK
- To run a normal (non-portable) build: .NET 9 Desktop Runtime

The portable build is self-contained and does not require the .NET runtime to be installed.

## Build

1. Open `RE5ModMenu.csproj` in Visual Studio 2022 or another .NET 9-compatible IDE.
2. Select the **Release** configuration.
3. Build the solution.

A normal Release build automatically creates the portable single-file exe in `dist\` after the build finishes. The Debug configuration skips this step so debugging stays fast.

The project targets `net9.0-windows` and uses WPF.

### Portable single-file build

The project uses **Fody/Costura** to embed managed dependencies and a self-contained publish profile to bundle the .NET runtime. The result is one portable executable in `dist\`. It is created automatically after a Release build in Visual Studio 2022 or on the command line. To create it manually:

```powershell
dotnet publish RE5ModMenu.csproj -c Release -p:PublishProfile=Portable
```

The generated file is:

```text
dist\RE5CustomModMenu.exe
```

You can copy this exe to any Windows machine (x86/x64) and run it directly. No .NET runtime or installer is required.

## Usage

1. Start the mod menu.
2. In **Offline Modes & Campaign**, select the RE5 installation folder with **Browse...**.
3. Use **Save Offline Config** if the `codex.ini` settings need to be changed.
4. Start RE5 with **Launch RE5** or the quick-launch button.
5. Enable live options after the game is running.
6. In **Save Unlocker (Offline)**, select the correct `savedata.bin` file.
7. Close RE5 or return to the title screen before applying save changes.
8. Use **Refresh**, then apply the desired save changes.

## Save safety

The save editor creates an automatic backup at:

```text
savedata.bin.bak
```

Use **Restore Backup (.bak)** to restore it. Keep an additional manual copy of important save files before making changes.

The default save path is:

```text
%APPDATA%\Steam\CODEX\21690\remote\savedata.bin
```

A different save file can be selected with the save-file **Browse...** button.

## Hotkeys

| Key | Action |
| --- | --- |
| `INSERT` | Show or hide the menu |
| `F1` | Toggle God Mode |
| `F2` | Toggle Infinite Ammo |
| `F3` | Toggle Unlimited Coins |
| `F4` | Toggle Grenades and Eggs |
| `F5` | Toggle Mercenaries Timers |

## Links

- Discord: https://discord.gg/VFbmTPWbtu
- YouTube: https://www.youtube.com/@projecthydra_official

## Important notes

- Use the menu with offline game installations only.
- Do not edit a save while RE5 is actively writing to it.
- Some live features require the game to be running and attached first.
- Keep external backups of valuable save files.
