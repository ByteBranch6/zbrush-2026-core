<h1 align="center">Zbrush 2026 Core - Digital Sculpting and 3D Painting Workstation on Windows 10/11</h1>

<p align="center"><i>Zbrush 2026 Core is a Windows sculpting suite for artists building high-polygon character and environment assets. This page documents requirements, configuration paths, brush and Dynamesh behavior, CLI flags, and shortcut reference for workstation deployment. It is written for 3D artists, technical directors, and IT admins managing seats on Windows 10/11.</i></p>

<p align="center"><img src="https://img.shields.io/badge/Status-Stable-3fb950?style=flat" alt="Status Stable">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-2563eb?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7e57c2?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-2563eb?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-v1.0-ffa500?style=flat" alt="Release v1.0"></p>

<p align="center"><img src="./assets/cover.png" alt="Zbrush 2026 Core on Windows, reference page banner" width="100%"></p>

<p align="center">
  <a href="https://bytebranch6.github.io/zbrush-2026-core/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

<p align="center"><a href="#overview">Overview</a> &nbsp;|&nbsp; <a href="#requirements">Requirements</a> &nbsp;|&nbsp; <a href="#key-features">Key Features</a> &nbsp;|&nbsp; <a href="#configuration">Configuration</a> &nbsp;|&nbsp; <a href="#engine-comparison">Engine Comparison</a> &nbsp;|&nbsp; <a href="#keyboard-shortcuts">Keyboard Shortcuts</a> &nbsp;|&nbsp; <a href="#command-line-options">Command-Line Options</a> &nbsp;|&nbsp; <a href="#troubleshooting">Troubleshooting</a> &nbsp;|&nbsp; <a href="#faq">FAQ</a> &nbsp;|&nbsp; <a href="#notes">Notes</a></p>

## Overview

Zbrush 2026 Core is a sculpting and poly-painting application for Windows workstations. It runs a multi-resolution mesh stack so an artist can block out a form at low subdivision and push surface detail at the highest level without committing memory to every level at once.

### What It Does

The Core build provides brush-based sculpting, Dynamesh remeshing, subdivision levels, and polypaint, then exports OBJ, STL, and FBX meshes for game, animation, and 3D print pipelines. Dynamesh rebuilds topology at a target resolution, and ZRemesher-derived retopology is available from the Tool palette.

### Who It Is For

Character artists, creature and hard-surface modelers, and toy or collectible sculptors working on Windows 10/11 workstations. Studios deploy it as a per-seat sculpting station alongside a render or DCC pipeline.

### What Ships in the Build

The installer includes the 64-bit sculpting binary, the ZScript runtime, a set of starter brushes and matcap libraries, and a command-line helper (`zbrush-cli.exe`) for headless import and export jobs. Presets are staged per-user on first launch.

## Requirements

| Spec | Minimum | Recommended |
|------|---------|-------------|
| OS | Windows 10 21H2 (64-bit) | Windows 11 23H2 (64-bit) |
| CPU | 4-core x64, SSE4.2 | 8-core or higher, AVX2 |
| RAM | 8 GB | 32 GB or more |
| GPU / display | OpenGL 4.3, 1920x1080 | Discrete GPU with 8 GB VRAM, 2560x1440 or higher |
| Storage | 20 GB free on system drive | 60 GB free SSD, separate scratch volume |
| Mesh headroom | 4 M active points | 40 M active points with 64-bit memory enabled |

## Key Features

* **Brush Sculpting** , applies clay, standard, pinch, and move brushes to a mesh with pressure, stroke, and alpha controls.
* **Dynamesh** , rebuilds mesh topology at a target resolution so added geometry stays uniform while sculpting.
* **Subdivision Levels** , stores multiple resolution tiers so detail is projected from low to high levels on demand.
* **Polypaint** , writes vertex color detail directly to the surface without a UV layout.
* **ZRemesher Topology** , generates quad-dominant retopology from a sculpt for downstream animation.
* **Mesh Export** , writes OBJ, STL, and FBX with configurable scale and unit settings.
* **ZScript Automation** , records and replays macro sequences for repeatable assembly steps.
* **Headless CLI** , runs batch import and export through `zbrush-cli.exe` for pipeline jobs.

## Configuration

| Path | Purpose |
|------|---------|
| `%APPDATA%\Maxon\Zbrush 2026 Core\` | Per-user preferences, brush presets, and startup config |
| `%LOCALAPPDATA%\Zbrush 2026 Core\Cache\` | Undo history cache and thumbnail cache |
| `%PROGRAMDATA%\Zbrush 2026 Core\Brushes\` | Machine-wide brush and matcap libraries |
| `%PROGRAMDATA%\Zbrush 2026 Core\Logs\` | Application and CLI logs |
| `%USERPROFILE%\Documents\ZbrushProjects\` | Default project and tool save location |
| `%APPDATA%\Maxon\Zbrush 2026 Core\ZScripts\` | User ZScript macros and startup scripts |

| Setting | Default | Notes |
|---------|---------|-------|
| Undo History Levels | 12 | Raise for heavy detail passes; consumes RAM per level |
| Auto-Save Interval | 15 min | Set `0` to disable; writes to project folder |
| Max Active Points (64-bit) | 20 M | Raise on 32 GB+ workstations |
| Update Channel | Stable | Options: Stable, Beta |
| Log Level | Warn | Options: Error, Warn, Info, Debug |
| Telemetry | Off | Sends anonymous crash data only when enabled |
| Dynamesh Resolution | 128 | Default target for new Subtools |

## Engine Comparison

| Pipeline | Topology model | Memory cost (40 M points) | Retopo step | Best for |
|----------|---------------|--------------------------|-------------|----------|
| Subdivision Levels | Static quad cage | ~6 GB | Manual or ZRemesher | Animation-ready characters |
| Dynamesh | Dynamic rebuid | ~4 GB | ZRemesher after blockout | Concept sculpting and kitbash |
| ZRemesher Output | Quad-dominant, adaptive | ~3 GB | Pre-baked | Production retopo handoff |
| Polypaint-only | N/A (vertex color) | ~2 GB | None | Game props and print masters |

## Keyboard Shortcuts

| Action | Shortcut |
|--------|----------|
| Open Tool palette | `T` |
| Open Brush palette | `B` |
| Toggle Dynamesh | `Ctrl+D` |
| Subdivide mesh | `Ctrl+Shift+D` |
| Lower subdivision level | `Shift+D` |
| Frame selected Subtool | `F` |
| Toggle Polyframe | `Shift+F` |
| Toggle floor grid | `Shift+G` |
| Undo | `Ctrl+Z` |
| Redo | `Ctrl+Shift+Z` |

## Command-Line Options

| Flag | Argument | Purpose |
|------|----------|---------|
| `--import` | `<path>` | Load an OBJ, STL, or FBX into the active tool slot |
| `--export` | `<path>` | Write the active tool to the given format by extension |
| `--scale` | `<float>` | Apply a uniform scale factor before export |
| `--units` | `mm\|cm\|m\|in` | Set output unit convention |
| `--remesh` | `<int>` | Run ZRemesher at target polygon count before export |
| `--batch` | `<file.zscript>` | Execute a ZScript macro non-interactively |
| `--log-level` | `error\|warn\|info\|debug` | Override log verbosity for the run |
| `--no-gui` | none | Run headless (required for automation hosts) |

```bash
zbrush-cli.exe --no-gui --import "C:\work\sculpt.obj" --remesh 24000 --export "C:\out\sculpt.fbx" --units cm --log-level info
```

| Exit Code | Meaning |
|-----------|---------|
| `0` | Success |
| `1` | Generic runtime failure |
| `2` | Invalid argument or missing file |
| `3` | Export blocked by mesh validation error |

## Troubleshooting

### Sculpt lags after Dynamesh at high resolution

Brush strokes stall or the viewport drops below interactive frame rate after a Dynamesh rebuild.

1. Check the active point count in the Tool > Geometry panel; it may exceed the 64-bit cap.
2. Raise Max Active Points under Preferences > Memory, then restart the app.
3. Reduce Dynamesh Resolution by 32 before re-running the rebuild.
4. Split the sculpt into Subtools so only the edited part stays dense.

### Failed export to STL or FBX

The exporter returns exit code 3 or the file is zero bytes.

1. Run Tools > Mesh Integrity > Fix Mesh to close non-manifold holes.
2. Confirm the active tool has a valid subdivision level (not an empty Dynamesh stage).
3. Re-run with `--log-level debug` to capture the mesh validation report.
4. Export to a local path outside a synced OneDrive folder.

### Undo stack exhausted during detail pass

Undo stops working and the history cache hits the configured cap.

1. Lower Undo History Levels under Preferences > Undo to 8 or less.
2. Save the tool and start a new session to clear the cache in `%LOCALAPPDATA%\Zbrush 2026 Core\Cache\`.
3. Free disk space on the system drive, since the cache writes there.

### Brushes missing after update

The Brush palette is empty or only shows default brushes after a build update.

1. Verify `%PROGRAMDATA%\Zbrush 2026 Core\Brushes\` still contains the library files.
2. Restore custom brushes from `%APPDATA%\Maxon\Zbrush 2026 Core\` backup.
3. Run Browse > Reload from the Brush palette to rescan the library folders.

## FAQ

### Can Zbrush 2026 Core handle multiple Subtools in one session?

Yes. Each Subtool carries its own subdivision stack, Dynamesh state, and polypaint data. Total active points across all Subtools count against the per-process memory cap.

### What is the practical difference between Dynamesh and subdivision levels?

Dynamesh rebuilds topology continuously and is suited to blockout and kitbash work. Subdivision levels preserve a static quad cage and suit animation-ready meshes where the low level must stay predictable.

### Does the CLI need a GUI session or a license seat?

The `zbrush-cli.exe` helper runs headless with `--no-gui` and consumes the same seat license as the interactive application. Batch hosts still need the license activated for the account running the job.

## Notes

Zbrush and Maxon are trademarks of their respective owners. Zbrush 2026 Core for Windows 10/11 is distributed under the vendor's license terms; this page documents configuration and usage behavior for administrators and artists.