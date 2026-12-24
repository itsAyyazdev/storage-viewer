# Storage Viewer

See what fills your Mac, live, and clear the parts you don't need.

Storage Viewer shows the whole disk as one segmented bar and a map you can click into, folder by folder. It also cleans caches and finds large files.

![Map of the whole disk](screenshots/map-dark.png)

It is one HTML file. It runs as a Mac app through the [Claude desktop app](https://claude.ai/download): you install it from a Claude artifact. The screenshots in this section use the built-in sample data.

| Clean up | Large files |
| --- | --- |
| ![Clean up tab](screenshots/clean.png) | ![Large files tab](screenshots/files.png) |
| **Inside a folder** | **Light mode** |
| ![Inside App data](screenshots/folder.png) | ![Light mode](screenshots/map-light.png) |

## Features

- **Segmented bar and map.** 15 categories in 4 groups: your files, apps and tools, caches and Trash, and macOS. Click any part to open it, down to single files. Switch to a list with one click.
- **Live numbers.** Free space and disk activity refresh every 2 seconds, with a trend of the last 10 minutes. You also see purgeable space, SSD health and swap memory.
- **What changed.** Each category shows how much it grew or shrank since an earlier measurement.
- **Honest totals.** Space that macOS doesn't let the app read is shown as "Not readable" instead of being hidden, and partly private folders carry a lock.
- **Clean up.** Caches are listed with app names and icons, split into *Safe to clean* and *Check first*. Apple's own caches, the Trash and slow downloads such as AI models start unticked. So do caches of apps that are open.
- **Large files.** Every file over 200 MB in your home folder (except the Trash), by type, sorted by size or age. Show it in Finder or move it to the Trash.
- **Menu bar item and mini window** to keep an eye on free space.
- **Opens with your last results.** It measures again only if they are more than 30 minutes old.
- Light and dark mode, keyboard access, and reduced motion is respected.

Shortcuts: <kbd>⌘1</kbd> <kbd>⌘2</kbd> <kbd>⌘3</kbd> switch tabs, <kbd>⌘R</kbd> measures again, <kbd>⇧⌘M</kbd> opens the mini window, <kbd>Esc</kbd> goes up one folder.

## A real clean-up

One clean on a real Mac took free space from 5.45 GB (99% full) to 24.9 GB (95% full). These screenshots are from the first version of the app; the design has changed since.

| Before | After |
| --- | --- |
| ![Before: 5.45 GB free](screenshots/before.png) | ![After: 24.9 GB free](screenshots/after.png) |

## Install

You need the Claude desktop app for macOS.

### Option A: from a shared link

1. Open the shared Storage Viewer artifact link in the Claude desktop app.
2. Click **Install as app** (in the page, or in the artifact's menu).
3. Open **Storage Viewer** from the Dock or `~/Applications/Claude Apps/`.
4. Click **Allow access** and accept the permissions (see below).

### Option B: from this repo

1. Clone the repo.
2. In Claude Code with the Claude artifacts connector enabled, ask Claude to create an artifact from `index.html` and declare the `desktop` capability on it. The manifest inside the file already lists the permissions it needs.
3. Then follow steps 2–4 above.

Opening `index.html` in a normal browser shows the full UI with **sample numbers** and an install hint. Reading your disk works only inside the installed app.

## Permissions

The app's manifest (`claude-artifacts-manifest` in `index.html`) asks for:

| Permission | Used for |
| --- | --- |
| `full-access` | Running macOS tools (`df`, `du`, `iostat`, `diskutil`, `find`, `osascript`), reading folder sizes, and removing what you choose |
| `menu-bar` | The free-space item in the macOS menu bar |
| `notifications` | Low-disk warning and the result of a clean |

macOS also protects some folders. A lock next to a category means part of it is private, and that space is counted in "Not readable". To measure more, allow the app in **System Settings › Privacy & Security › Full Disk Access**, then measure again.

Nothing leaves your Mac. The app makes no network requests of its own.

## What it cleans

| Item | Path | Starts ticked |
| --- | --- | --- |
| App caches | `~/Library/Caches/*` | Yes, unless the app is open |
| Logs | `~/Library/Logs` | Yes |
| Xcode build data | `~/Library/Developer/Xcode/DerivedData` | Yes, unless Xcode is open |
| Simulator caches | `~/Library/Developer/CoreSimulator/Caches` | Yes |
| npm, Bun, Gradle | `~/.npm/_cacache`, `~/.bun/install/cache`, `~/.gradle/caches` | Yes |
| Apple app caches | `~/Library/Caches/com.apple.*` and similar | No |
| Tool caches and AI models | `~/.cache/*` over 50 MB | No |
| iOS device support, Cargo, Dart packages | `~/Library/Developer/Xcode/iOS DeviceSupport`, `~/.cargo/registry`, `~/.pub-cache/hosted` | No |
| Trash | `~/.Trash` | No, and always deleted for good |

A dialog lists everything before anything is removed. You choose **Delete now** or **Move to Trash**, and you can stop halfway. The cleaner doesn't follow links out of a cache folder, and it skips files macOS protects.

Outside the cleaner, the app removes something only when you pick **Move to Trash** (right-click an item in the map, or the bin button when a folder is open) and confirm. That option appears for items inside Documents, Desktop, Downloads, Movies, Music, Pictures and cache folders, and for hidden tool folders such as `~/.vscode`. Hidden folders that can hold keys, chats, settings or running tools (`~/.ssh`, `~/.claude`, `~/.codex`, `~/.config` and others) are protected.

## How it works

- **Free space:** `df -k` every 2 s. Used space is the size of the APFS container minus what is available.
- **Categories:** one `du -skx` per folder, a few at a time, so sizes appear as they are counted. A full pass took about 50 seconds on a 494 GB disk that was 96% full.
- **Not readable:** used space on the data volume minus everything that was measured.
- **App names, icons, open apps and purgeable space:** JavaScript for Automation (`osascript`).
- **Desktop APIs:** the `desktop` capability of Claude artifacts. The app icon and menu bar icon are drawn on a canvas at startup.

## Project layout

```
storage-viewer/
├── index.html        # the whole app: HTML, CSS and JS
├── README.md
└── screenshots/
    ├── map-dark.png, map-light.png, folder.png, clean.png, files.png   # sample data
    └── before.png, confirm.png, after.png                               # first version, real clean
```

## Caveats

- macOS only.
- Free space doesn't include purgeable space, so Finder may show a higher number.
- APFS can share data between copies of a file. `du` counts each copy in full, so some folders can look larger than the space you would get back.
- Sizes use decimal units (1 GB = 1,000,000,000 bytes), as Finder does.

## License

MIT — see [LICENSE](LICENSE).
