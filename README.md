# DXPeditions Tracker

A Windows desktop tool for chasing DXCC. For a chosen month, it pulls every announced DXpedition and special-event activation from five sources, cross-references the callsigns against your own ADIF log, and tells you which ones you actually still need — then hands you a ready-to-paste GridTracker 2 regex, plus the same regex split into blocks sized for Ham Radio Deluxe DX Cluster Alarms, so you don't have to build either by hand.

Built by Jeremy S. Gaynor, K5JSG.

## Features

- **Five sources in one pass**: ng3k.com, dx-world.net, qsl.net/va3rj, ham365.net, and 425dxn.org. If one source is slow or unreachable, the others still come through — it's noted on the status line rather than failing the whole fetch.
- **"Needed" is computed from your own log**, not from what a DXpedition claims it will operate: an entity counts as needed if you have zero QSOs for it, zero *confirmed* QSOs (LoTW or a paper card only — no eQSL/QRZ/ClubLog/HRDLog), or you're missing a confirmed QSO on any of the 11 standard HF+6m bands or on CW/SSB/Digital.
- **Entities you've never worked before are highlighted** in the results grid.
- **Robust DXCC resolution**: falls back from an exact name match, to IOTA reference lookup, to matching the callsign's own prefix against the DXCC entity table — so an odd source-specific spelling (a sub-national descriptor, an abbreviation, a garbled title) doesn't get silently mislabeled as "never worked."
- **Workable-bands filter**: uncheck any band your station can't work and entities whose only unmet band need is on a band you can't use drop out of the needed count, the results grid, and both regex outputs. An entity counts as needed only if at least one checked band is still missing a confirmation in some mode (e.g. 40m SSB confirmed but 40m CW not); unchecked bands are ignored entirely. Changing a checkbox after a Fetch updates everything immediately, without fetching again. The checked bands and the pane splitter positions are remembered between runs.
- **Fast on repeat runs**: dx-world.net's per-article fetch (normally the slow part) is skipped whenever a cheaper source already has the same callsign's dates, and whatever's still fetched is cached locally between runs. IOTA reference data is cached too and only re-checked about once a month.
- **One-click output**: a GridTracker 2 "Regex Limiter" string, plus the same regex split into blank-line-separated blocks of 300 characters or less for pasting into HRD DX Cluster Alarms, each with its own Copy to Clipboard button.
- **Choose your own log** — the **Log file...** button picks the ADIF log to read (WSJT-X's `wsjtx_log.adi` is the default). The choice is remembered, and the app asks if the file can't be found.
- **Branded app icon and in-window logo** — the DXPeditions logo is the exe/taskbar/title-bar icon and is also shown full-size in the main window.

## Installation

Download the latest installer from the [Releases](../../releases) page and run it. The app is self-contained — no separate .NET runtime install is required.

The app runs on .NET 11, which needs a supported version of Windows: Windows 11 (Windows 10 22H2 is not on Microsoft's official support list for .NET 11).

Running a newer installer upgrades the existing copy in place: Installed Apps keeps a single entry showing the new version, and your shortcuts stay where they are. It also removes any other installed copy of DXPeditions Tracker and any file an older version installed that the new one no longer ships. Your settings and caches live in `%LocalAppData%\DXPeditions` and are never touched.

## Building from source

Requirements: [.NET 11 SDK](https://dotnet.microsoft.com/download) (Windows, with the Windows Desktop workload) and, optionally, [Inno Setup](https://jrsoftware.org/isdl.php) if you want to build the installer.

```powershell
dotnet build DXPeditions.slnx
dotnet test DXPeditions.slnx
```

To produce a self-contained release build and installer:

```powershell
.\build.ps1 -Version <version>
```

This publishes a self-contained, single-file executable to `publish\` and, if Inno Setup is installed, builds the installer into `dist\`.

## Releasing

Bump `Version`/`FileVersion`/`AssemblyVersion` in `src\DXPeditions.App\DXPeditions.App.csproj`, commit, then push a version tag:

```powershell
git tag V1.1.0
git push origin master V1.1.0
```

Pushing a `V*.*.*` tag runs `.github\workflows\release.yml` on GitHub Actions, which builds the exe and installer itself (via `build.ps1`, same as building locally) and publishes the release.

## License

GNU General Public License v3.0 — see [License.txt](License.txt).

Copyright © 2026 Jeremy S. Gaynor, K5JSG. All rights reserved.
