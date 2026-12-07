# Smart Dev Console

A Windows desktop app that gives every development project its own PowerShell console and a sidebar of ready-made commands.

Import a project folder and the app detects what it is (Flutter, Dart, .NET, Node.js, React, Angular, Android, Tauri, Git) from its files. It opens a real, interactive PowerShell console in that folder and lists the commands that fit the project. Click a command, for example **Flutter › Get packages**, and it runs in the active console as if you had typed it. Interactive tools such as `flutter run` (hot reload with `r` / `R`) work normally.

Highlights:

- **New project** (Ctrl+N): create a Flutter, Dart, .NET, React, Vue, Angular, Next.js, Node.js or Tauri project (or an empty folder) from a template. The folder is added to your list and the tool's create command runs in its console.
- One or more console tabs per project; consoles keep running while you switch projects.
- **Project groups:** right-click a project › *Move to group…* to organise the sidebar into collapsible sections (e.g. Clients, Personal).
- **Backup and restore:** About (ⓘ) › *Back up…* saves projects, groups, favorites, history, settings and My commands to one zip; *Restore from backup…* brings them back (your current data is kept as a safety copy).
- **Choose your PowerShell:** every installed version is listed (PowerShell 7.x and previews from Program Files, Microsoft Store/winget, dotnet tool, Scoop or PATH, plus Windows PowerShell 5.1). Pick the default for new tabs, or open a tab with a specific version, from the menu next to **+** or the shell name in the status bar.
- Status per console (ready, running, last command succeeded/failed) through PowerShell shell integration.
- Command parameters (`{{package}}`, `{{branch}}`…) are asked for, validated and safely quoted, so a value can never run as a second command.
- Destructive commands (force-push, `reset --hard`, recursive deletes, publishing…) always ask for confirmation.
- **Favorites** (★) and **Recent** commands per project, with ✓/✗ for the last run.
- **Your own commands:** the **+** button in the Commands panel creates a command in *My commands*; right-click any command to edit, duplicate (built-in ones too), delete, favorite or copy it.
- **Shared project commands:** a project can contain `.smartdev/commands.json` (right-click the project › *Edit shared project commands*). Commit it and everyone on the team gets the same commands. Because it may come from any cloned repository, its commands only appear after you review and trust them, and again after every change to the file.
- Add your own command packs: import a `*.json` pack from the Commands panel, or drop it into `Documents\Smart Dev Console\Command Packs`. See `docs/examples/my-flutter-utilities.json`.

Distributed through the Microsoft Store as an MSIX package (see `docs/STORE.md`).

## Requirements

| To run | To build |
|---|---|
| Windows 10 version 2004 or later, or Windows 11 (x64 or ARM64) | Everything in "To run" |
| Microsoft Edge WebView2 Runtime (already included in Windows 11 and current Windows 10) | .NET 10 SDK (10.0.100 or later) |
| PowerShell 7 recommended (`winget install Microsoft.PowerShell`); Windows PowerShell 5.1 also works | Visual Studio 2022 17.14+ / Visual Studio 2026, or Rider, or just the SDK and a terminal |
| | For Store packages: Windows SDK (`winget install Microsoft.WindowsSDK.10.0.26100`) |

## Build

```powershell
git clone <your-repo-url> smart-dev-console
cd smart-dev-console
./scripts/build.ps1                 # restore + Release build
```

Run the app:

```powershell
dotnet run --project src/SmartDevConsole.App
```

or open `SmartDevConsole.slnx` in Visual Studio and press F5 (startup project: `SmartDevConsole.App`).

Build the Store package (MSIX bundle for x64 + ARM64):

```powershell
./scripts/package-msix.ps1 -Version 1.0.0 -Target Dev     # signed with a test certificate, for local install
./scripts/package-msix.ps1 -Version 1.0.0 -Target Store   # for Partner Center upload
```

Testing, releasing and Store publishing are described in [docs/TESTING.md](docs/TESTING.md), [docs/RELEASE.md](docs/RELEASE.md) and [docs/STORE.md](docs/STORE.md).
