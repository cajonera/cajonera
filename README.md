<h1 align="center">Cajonera</h1>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: light)" srcset="docs/assets/cajonera-header-light.png">
    <img src="docs/assets/cajonera-icon.png" alt="Cajonera" width="72">
  </picture>
</p>

<p align="center"><strong>Every folder in its drawer.</strong></p>

<p align="center">Native file manager for Linux, Windows and macOS · Pre-alpha</p>


<p align="center">
  <a href="#features">Features</a> ·
  <a href="#make-it-yours">Make it yours</a> ·
  <a href="#install">Install</a> ·
  <a href="#shortcuts">Shortcuts</a> ·
  <a href="#performance">Performance</a>
</p>

<p align="center"><img src="Cajonera-004.webp" width="100%" alt="Cajonera in action: files gathered in the drawer, tabs dragged into split panes, folders that peek, six themes and a paper ball in the bin"></p>

**Status:** v0.8.1 is a pre-alpha. It adds custom context menu actions, batch rename with `F2`, richer Quick Look previews, a disk usage map, a file picker mode and lighter background work.

## Features

<table>
  <tr>
    <td colspan="2" valign="top"><img src="docs/assets/features/drawer.webp" width="100%" alt="Files from January, Portraits and Design dropped into the drawer and copied together into Picks"><br><b>The drawer</b><br>Pick up files from different folders, keep browsing with the drawer open, then copy or move them all to one place.</td>
  </tr>
  <tr>
    <td colspan="2" valign="top"><img src="docs/assets/features/tabs.webp" width="100%" alt="Tabs dragged beside, below and above to build four panes, and one copied by holding Ctrl"><br><b>Tabs that become panes</b><br>Drag a tab to any edge and it docks there, up to four panes with their own tabs. Hold <code>Ctrl</code> to copy it.</td>
  </tr>
  <tr>
    <td colspan="2" valign="top"><img src="docs/assets/features/cascade.webp" width="100%" alt="A photo held over a folder: its subfolders open one after another until it is dropped three levels down"><br><b>Cascading folders</b><br>Hold a file over a folder and its subfolders open in a row. Drop it as deep as you want in a single drag.</td>
  </tr>
  <tr>
    <td colspan="2" valign="top"><img src="docs/assets/features/search.webp" width="100%" alt="Ctrl+P pressed inside the Design folder: typing Luna finds a photo stored in Archive, August, and jumps to it"><br><b>Search the whole PC with <code>Ctrl+P</code></b><br>Wherever you are, it finds files and folders anywhere on the computer and takes you there.</td>
  </tr>
  <tr>
    <td width="50%" valign="top"><img src="docs/assets/features/windows.webp" width="100%" alt="A tab dragged out of the window becomes a new window and then goes back"><br><b>Tabs between windows</b><br>Drag one outside and it opens in its own window. Drag it back whenever you like.</td>
    <td width="50%" valign="top"><img src="docs/assets/features/stack.webp" width="100%" alt="Three photos dragged as a stack, switching tabs before dropping them"><br><b>Drag files as a stack</b><br>Move several at once, and switch tabs without letting go.</td>
  </tr>
  <tr>
    <td width="50%" valign="top"><img src="docs/assets/features/peek.webp" width="100%" alt="Folders whose photos peek out as the cursor passes over them"><br><b>Folders that show what they hold</b><br>Hover over a folder and its files peek out, without opening it.</td>
    <td width="50%" valign="top"><img src="docs/assets/features/quick-look.webp" width="100%" alt="The space bar opens a photo and then a text file in a quick preview"><br><b>Quick preview</b><br>Press <code>Space</code> to look at a photo or read a text file, and again to close it.</td>
  </tr>
  <tr>
    <td width="50%" valign="top"><img src="docs/assets/features/photos.webp" width="100%" alt="The Photos view with panoramic, vertical and square pictures, scrolling through the months"><br><b>Photos view</b><br>Every picture uncropped, with a timeline to jump to any month.</td>
    <td width="50%" valign="top"><img src="docs/assets/features/previews.webp" width="100%" alt="Icons growing to show the cover of a PDF, a spreadsheet, a photo, a video frame and a book cover"><br><b>Know each file at a glance</b><br>The page, cover or frame it holds, or an icon for its type. <code>Ctrl</code> + wheel changes the size.</td>
  </tr>
  <tr>
    <td width="50%" valign="top"><img src="docs/assets/features/space.webp" width="100%" alt="Free Up Space finding two copies of the same photo and selecting one of them"><br><b>Free Up Space</b><br>Clear safe caches, review the heaviest files and find duplicates. One copy always stays.</td>
    <td width="50%" valign="top"><img src="docs/assets/features/throw.webp" width="100%" alt="A sketch crumpled into a paper ball that touches the rim and drops into the bin"><br><b>Throw to Trash</b><br>Crumple the file and sink the shot. Glorious nonsense.</td>
  </tr>
</table>

## Make it yours

<table>
  <tr>
    <td width="50%" valign="top"><img src="docs/assets/features/themes.webp" width="100%" alt="The same window in purple, light pink, green, light blue, light peach and midnight"><br><b>Your colors</b><br>Dark, light or gray, with your accent, background tint, image and opacity.</td>
    <td width="50%" valign="top"><img src="docs/assets/features/views.webp" width="100%" alt="Remember Here keeps one folder in photos and another as a list"><br><b>Each folder, its own view</b><br>Photos here, a list there. It remembers the view and the order, and can apply them to the folders inside.</td>
  </tr>
  <tr>
    <td width="50%" valign="top"><img src="docs/assets/features/home.webp" width="100%" alt="A folder pinned to the Home page and a hidden block shown again"><br><b>A Home page</b><br>Pinned items, favorites, layouts, recents, disks and tags in every new tab. Move or hide each block.</td>
    <td width="50%" valign="top"><img src="docs/assets/features/menu.webp" width="100%" alt="Typing in the context menu to find Add to Drawer and pinning it to the top"><br><b>A menu you can search</b><br>Right-click, type to find an action and pin the ones you use most.</td>
  </tr>
  <tr>
    <td width="50%" valign="top"><img src="docs/assets/features/toolbar.webp" width="100%" alt="The Share button dragged into the toolbar"><br><b>Your own toolbar</b><br>Choose its buttons, their order and which ones show text.</td>
    <td width="50%" valign="top"><img src="docs/assets/features/shortcuts.webp" width="100%" alt="The PC-wide search shortcut changed from Ctrl+P to Ctrl+K"><br><b>Your own shortcuts</b><br>Change the keys for each action from Settings.</td>
  </tr>
  <tr>
    <td width="50%" valign="top"><img src="docs/assets/features/identity.webp" width="100%" alt="A folder painted pink, another with a cat as its icon and a file with a tag"><br><b>Colors, icons and tags</b><br>Paint a folder, give it a picture as its icon and tag your files.</td>
    <td width="50%" valign="top"><img src="docs/assets/features/sidebar.webp" width="100%" alt="The sidebar section icons changing from purple to orange on a color wheel"><br><b>A sidebar your way</b><br>Arrange its sections in two panels and choose their icons, colors and density.</td>
  </tr>
</table>

## And much more

**Browse and find**

- **Four views:** details, list, icons and columns, with folder sizes and hidden files (`Ctrl+H`).
- **Filters:** by type, date and size, and you can save the ones you repeat.
- **Search in a folder:** as you type, with or without subfolders (`Ctrl+Shift+F`).
- **Preview panel:** picture, text and details of the selected file (`F11`).
- **Saved layouts:** open your set of panes and folders whenever you need it.
- **Session:** it reopens with the same tabs and panes. `Ctrl+Alt+W` brings back a closed tab.
- **Web bookmarks:** links in collections, next to your folders.

**Work with files**

- **Undo and redo:** `Ctrl+Z` and `Ctrl+Shift+Z`, with a history (`Ctrl+Alt+Z`).
- **Copies under control:** progress, cancellation and a choice for each conflict: skip, rename, keep both, merge or replace.
- **Paste images:** `Ctrl+V` saves a screenshot or copied image as a PNG in the current folder.
- **Trash:** see what is inside and restore it.
- **Properties:** size on disk, permissions, photo, video and PDF details, and SHA-256.

**Your computer and beyond**

- **Drives:** free space at a glance. On Linux, mount and eject them from the sidebar.
- **Network:** opens network folders already mounted on your system (SMB, NFS, SSHFS, WebDAV) and the Windows connections it remembers. It does not discover servers or create connections.
- **Phones:** sends files with KDE Connect and browses paired devices, on Linux.
- **Your system:** open with any app, a terminal in the folder (`F4`) and Cajonera as your default file manager, if you want.
- **Ten languages:** English, Spanish, French, German, Italian, Brazilian Portuguese, Simplified and Traditional Chinese, Japanese and Korean.

## Install

[View all releases](../../releases)

| Platform | Download | Run |
|----------|----------|-----|
| **Windows x64** | [Cajonera-x64.7z](../../releases) | Run installer → launch Cajonera |
| **Linux x64** | [Cajonera-Linux-x64.run](../../releases) | `chmod +x` → run installer |
| **macOS Apple Silicon** | [Cajonera-macOS-arm64.dmg](../../releases) | Open DMG → drag to Applications |
| **macOS Intel** | [Cajonera-macOS-x64.dmg](../../releases) | Open DMG → drag to Applications |

- Linux needs glibc 2.35 or later (Ubuntu 22.04 or newer).
- The Windows installer is per user and unsigned, so SmartScreen may warn.
- macOS support is experimental. Apple has not checked the app, so macOS blocks it the first time: after trying to open it, go to **System Settings → Privacy & Security** and press **Open Anyway**.

## Shortcuts

| Action | Keys |
| --- | --- |
| New tab / close tab | `Ctrl+T` / `Ctrl+W` |
| Move tab left / right | `Ctrl+Shift+PageUp` / `Ctrl+Shift+PageDown` |
| New Window | `Ctrl+N` |
| Split right / down | `Alt+Shift+→` / `Alt+Shift+↓` |
| 1, 2 vertical, 2 horizontal, 3 or 4 panes | `Alt+Shift+U` / `V` / `H` / `T` / `C` |
| Focus pane 1–4 / close pane | `Alt+1…4` / `Alt+Shift+W` |
| Search the whole PC | `Ctrl+P` |
| Edit location / search | `Ctrl+L` / `Ctrl+F` |
| Search subfolders | `Ctrl+Shift+F` |
| Hidden files | `Ctrl+H` |
| Quick preview | `Space` |
| Undo / redo | `Ctrl+Z` / `Ctrl+Shift+Z` |
| Preview / properties | `F11` / `Alt+Enter` |
| Terminal here / settings | `F4` / `Ctrl+,` |

## Performance

Cajonera is written in Rust on [Rune](https://github.com/anomalyco/rune), with no embedded browser. Large folders stream in and views only draw what is visible.

**Windows 11 · desktop · Ryzen 7 7800X3D · RTX 4080 SUPER**

| Measure | Result |
| :--- | ---: |
| First frame (median, 6 launches) | **0.23 s** |
| Memory at rest | **115 MiB** |
| Memory with 10,000 entries | **121 MiB** |
| CPU at rest | **0.1%** of one core |

These are demo scenes, not real folders, on a fast machine: the reference laptop (HP Pavilion 15) has not been measured yet.

## Privacy

Cajonera has no accounts and no telemetry. Settings, session and thumbnails stay on your computer, and deleted files go to the system Trash. `Ctrl+P` keeps a local index of file and folder names, never of their contents.
