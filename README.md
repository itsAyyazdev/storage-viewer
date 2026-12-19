# Storage Viewer

A live disk-space viewer and cache cleaner for macOS. It shows your whole disk as one segmented bar, refreshes free space every 2 seconds, puts free space in the menu bar, and clears the caches you tick.

It is one HTML file. It runs as a Mac app through the [Claude desktop app](https://claude.ai/download): you install it from a Claude artifact.

| Before cleaning | After cleaning |
| --- | --- |
| ![Before: 5.45 GB free, 99% full](screenshots/before.png) | ![After: 24.9 GB free, 95% full](screenshots/after.png) |

These are real screenshots from one Mac. One click on **Clean** freed about 19.5 GB: free space went from 5.45 GB (99% full) to 24.9 GB (95% full).

## Features

- **Segmented storage bar.** The disk is split into Applications, Documents, Desktop, Downloads, Photos/Music/Movies, Developer, App data, Caches & logs, Trash, System & other, and free space. Hover over a segment to see its size.
- **Live free space.** `df` runs every 2 seconds. A trend line shows the last 10 minutes, with "X freed / used in the last minute".
- **Breakdown list.** Each category shows its size, measured with `du`, and a button that opens the folder in Finder.
- **Cache cleaner.** It finds app caches (`~/Library/Caches`, per app), logs, Xcode DerivedData, Simulator caches, and npm, Bun and Gradle caches, plus the Trash, each with its size.
- **Safe defaults.** Apple system caches (`com.apple.*`) and the Trash start unticked. Before anything is removed, a confirmation sheet lists every item and asks you to choose **Delete now** or **Move to Trash**.
- **Menu bar item** that shows free space, with Open, Rescan and how much cache can be cleaned.
- **Notifications** when the disk drops below 5% free and after a clean.
- **Keyboard shortcuts:** <kbd>⌘R</kbd> rescan, <kbd>⌘K</kbd> clean selected.
- Light and dark mode, and reduced motion is respected.

![Confirmation sheet](screenshots/confirm.png)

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
| `full-access` | Running `df`, `du`, `diskutil` and `find`, reading folders, and deleting or trashing the caches you choose |
| `menu-bar` | The free-space item in the macOS menu bar |
| `notifications` | Low-disk warning and "cleaned X" messages |

macOS also protects some folders. If **Documents**, **Desktop**, **Downloads** or **Trash** show **No access**, allow the app in **System Settings › Privacy & Security › Files and Folders** (or **Full Disk Access**), then press **Rescan**. Until then, their size is counted in "System & other".

## What it cleans

| Item | Path | Notes |
| --- | --- | --- |
| App caches | `~/Library/Caches/*` | Each app folder can be ticked on its own; `com.apple.*` start unticked |
| Logs | `~/Library/Logs/*` | App and crash logs |
| Xcode DerivedData | `~/Library/Developer/Xcode/DerivedData/*` | Xcode rebuilds it |
| Simulator caches | `~/Library/Developer/CoreSimulator/Caches/*` | |
| npm cache | `~/.npm/_cacache/*` | |
| Bun cache | `~/.bun/install/cache/*` | |
| Gradle caches | `~/.gradle/caches/*` | |
| Trash | `~/.Trash/*` | Always deleted for good; unticked by default |

Only items that exist and are larger than zero are listed. It never touches your documents, photos, apps or anything outside these paths.

Apps rebuild their caches when they need them, so the first launch after a clean can be a little slower. Quit big apps (browsers, Xcode) before cleaning for the best result. Files an app has locked, or that macOS protects, are skipped and counted in the result message.

## How it works

- **Free space:** `df -k /System/Volumes/Data` every 2 s. Used space = container size − available, which matches Finder on APFS.
- **Categories:** `du -skx` per folder, at most 3 at a time. "App data" is `~/Library` without Caches, Logs and Developer. "System & other" is used space minus everything measured.
- **Cleaning:** each child of a selected folder is removed with `fs.rm` (Delete now) or moved with `shell.trashItem` (Move to Trash). Free space is read again afterwards to show what was really freed.
- **Desktop APIs:** the `desktop` capability of Claude artifacts. It provides `childProcess`, `fs`, `shell`, `tray`, `notification`, `Menu` and the Dock icon. The app icon and menu bar icon are drawn on a canvas at startup.

## Project layout

```
storage-viewer/
├── index.html        # the whole app: HTML, CSS and JS
├── README.md
└── screenshots/
    ├── before.png
    ├── confirm.png
    └── after.png
```

## Caveats

- macOS only (it uses `df`, `du` and `diskutil` paths from macOS).
- "Available" does not include purgeable space, so Finder may show a slightly higher number.
- Sizes use decimal units (1 GB = 1,000,000,000 bytes), as Finder does.

## License

MIT — see [LICENSE](LICENSE).
