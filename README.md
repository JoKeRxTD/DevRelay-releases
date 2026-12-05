<p align="center">
  <img src="docs/devrelay-mark.svg" width="88" alt="DevRelay logo">
</p>

<h1 align="center">DevRelay</h1>

<p align="center">
  <b>A desktop workspace for Windows that keeps your projects, editor, terminals and AI tools in one window.</b><br>
  Built for FiveM and web developers who juggle a lot of projects.
</p>

<p align="center">
  <a href="https://github.com/JoKeRxTD/DevRelay-releases/releases/latest"><img alt="Latest release" src="https://img.shields.io/github/v/release/JoKeRxTD/DevRelay-releases?label=download&color=A78BFA"></a>
  <img alt="Windows x64" src="https://img.shields.io/badge/Windows-x64-20243A">
</p>

![DevRelay editing a FiveM resource](docs/devrelay-screenshot.png)

## What is DevRelay?

DevRelay gives each of your projects a home. Switch projects with one click and everything comes back: open tabs, run commands, terminals and notes about where you left off. It has a code editor (Monaco, the editor inside VS Code), terminals, Git, and tools made for FiveM servers. It works on your project folders where they already are; nothing is uploaded or copied anywhere.

It isn't trying to replace VS Code. **Open in VS Code** is one click away when you need extensions or a debugger.

## What it can do

### Projects and editing
- **Project switcher.** Add any number of project folders and switch between them. Each one remembers its tabs and settings. **Remove from workspace** only forgets the project in DevRelay; the folder stays on your PC.
- **Code editor** with tabs, Quick Open (Ctrl+P), Find in Files (Ctrl+Shift+F), the Command Palette (Ctrl+Shift+P), an outline, breadcrumbs, a minimap, snippets and Prettier formatting.
- **Compare files** side by side, or compare your unsaved edits with what is on disk.
- **File history.** A copy is kept each time you save, so you can compare and restore an earlier version.
- **Problems, TODOs and Ports.** See errors and warnings, TODO/FIXME comments, and which process is using which port.
- **Themes.** Built-in themes, a full theme editor, and import of VS Code colour themes.

### Running your project
- **Terminals** (PowerShell and more) open in the project folder.
- **Run profiles** save commands like `npm run dev`. **Run Stack** starts several in order, for example a database, then an API, then the site.
- **Safe Launch** checks that required environment variables and `.env` files are in place before a run starts.
- **Notifications** when a run fails, a port starts listening, or a long task finishes.

### FiveM tools
- **Start and stop FXServer** with its console inside DevRelay. Saving a resource file can `ensure` it for you.
- **Autocomplete and hover help** for common natives, and your own event names.
- **Lua checks** catch `while true do` loops without `Wait()`, leaked globals, unused locals and natives called with the wrong number of arguments.
- **Event map**: every event, where it is triggered and where it is handled.
- **Resource dependency graph**, a **server.cfg editor** for `ensure` lines and convars, a **locale manager**, and a **NUI preview** for UI pages.
- **Generate a resource**: a starter resource for standalone, ESX, QBCore or Qbox, with an optional NUI page.

### Git and AI
- **Git Changes**: see diffs, stage files, commit, and fetch, pull or push.
- **AI Terminal** runs Claude Code or Codex in your project. Send selected code to it with Ctrl+Alt+A. **Review AI Changes** shows every file it added, edited or deleted.
- **Checkpoints and the Resume card**: write down what works and what to try next, so you can pick up where you left off, or hand the project to someone else.

### Everything else
- **Project activity** timeline, a **focus timer** and **time per project**, **workspace layouts**, and **Zen mode**.
- **Plugins**: add your own commands and panels with small sandboxed scripts.
- **Settings backup** to move your setup to another PC.
- Optional **Discord Rich Presence**. It is off by default.

## Install

1. Download `DevRelay-Setup-<version>-x64.exe` from the [latest release](https://github.com/JoKeRxTD/DevRelay-releases/releases/latest).
2. Run it. The installer is not code-signed, so Windows SmartScreen may warn you. Choose **More info → Run anyway** if you trust the source.
3. Add a project with the **+** next to **Projects**.

Requires Windows 10 or 11 (x64). To use the AI terminals, install Claude Code or Codex separately.

## Updates

DevRelay 1.6.0 and later update themselves. They check this repository, download updates in the background, and install them when you restart. You can turn this off in **Application settings → Updates**. After an update, **What's new** shows the changes.

Each release includes a `.sha256` file if you want to check the installer by hand:

```powershell
Get-FileHash .\DevRelay-Setup-<version>-x64.exe -Algorithm SHA256
```

## Privacy

Your projects, notes and settings stay on your PC (in `%APPDATA%\DevRelay`). DevRelay sends no telemetry. Crash logs are written to a local file and are only shared if you copy them yourself. The only network requests are update checks to this repository, plus Discord and the AI tools if you turn them on.

---

This repository holds only the installers and update files. The source code is private.
