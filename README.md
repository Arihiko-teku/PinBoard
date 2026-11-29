# PinBoard Start

A Start menu and taskbar for Windows 10/11 in the style of Windows 10. The Start menu has a sidebar, an A-Z list of every app, search, and groups of live-looking tiles (small / medium / wide / large) -- where almost every part of the look can be changed in Settings.

PinBoard Start is a desktop app with its own window for Windows, made with Python and PyQt6.
It listens for its hotkeys even while another program is in front, has an icon in the system tray and presses keys and moves the mouse for you.

## What it does

- Listens for its hotkeys even while another program is in front.
- Has an icon in the system tray.
- Presses keys and moves the mouse for you.
- Scans folders for files.
- Runs other programs for you.
- Lets you drag files onto its window.
- Reads or changes Windows registry settings.
- Does slow work in the background so it doesn't freeze.

## How to run it

### What you need

- Windows 10 or 11 (64-bit)
- Nothing else to install: everything it needs is in the folder.

### Steps

1. Get the files: on this page click the green **Code** button, then **Download ZIP**, and unzip it. Or, if you have Git, run:

   ```
   git clone https://github.com/Arihiko-teku/PinBoard.git
   ```

2. Keep everything in that folder together: `PinBoard.exe` needs the `_internal` folder next to it. (To put it somewhere else, copy the whole folder.)
3. Double-click **`PinBoard.exe`** to start it.
4. If Windows says **Windows protected your PC**, click **More info** and then **Run anyway**. Windows shows this for new programs that aren't signed by a well-known publisher.

## How to use it

Start it (see above) and the **PinBoard Start** window opens.

The window has these tabs: **Look**, **Menu position**, **Tiles**, **Menu layout**, **Keys & startup**, **Behaviour**, **Taskbar**.

**Buttons**

- **Open Start**: show menu
- **Personalize Start  taskbar**: open settings
- **Exit PinBoard**: quit
- **New group**: add group
- **Use default**: default color
- **Choose picture**: pick image
- **Remove**
- **Browse**: pick target
- **Import look**
- **Export look**
- **Show Start**
- **Reset everything**: reset all
- **Done**
- **Choose**
- **Clear**
- **Reset the position**

**Options you can turn on or off:** *Show the name on the tile*, *Start this taskbar when I sign in to Windows*, *Same height as the Windows taskbar (takes its exact place)*, *Sidebar*.

**Controls**

- **Esc**: clear focus
- **Enter**: current item
- **Up arrow**: current row
- **Esc**: hide
- **Down arrow**: first app row
- **Esc**: text
- **Esc**: is visible

## How it works

`PinBoard.exe` is a ready-made 64-bit Windows program with its own window. It was made from Python 3.12 code (`pinboard.py`, 569 functions) with PyInstaller, and this README was written by reading that code inside the program. The `_internal` folder next to it holds Python itself and the libraries it uses (PyQt6). It brings its own files with it: `icon.ico`. Its window is built with PyQt6. Slow jobs run in the background, so the program keeps responding while they work.

### The main parts

- **NOTIFYICONDATA32**: NOTIFYICONDATAW as Shell_NotifyIcon sends it to the taskbar: handles are always 32-bit there, whatever the app's bitness.
- **Input hooks**: Low-level keyboard + mouse hooks on their own thread (own message loop), so a busy Qt thread can never stall the user's keyboard/mouse.
- **Icon loader**: Loads shell icons on a background thread (COM, STA).
- **Palette**: Every colour the menu uses, derived from a few settings so that light and dark themes both work without extra options.
- **Tile widget**: One tile.
- **Tile grid**: The tiles of one group, positioned by pack_tiles().
- **Group header**: Group name.
- **Group widget**: a part of the window
- **Tiles canvas**: All groups, laid out masonry-style in N columns.
- **Letter grid**: Windows 10 jump grid: click a letter header to jump to a letter.
- **Side button**: a part of the window
- **Sidebar**: a part of the window

## Settings and saved files

It saves `error.log`, `layout.json`, `layout.v1.bak.json`, `settings.json` and `taskbar_restore.json` in `%APPDATA%\PinBoard`, so your choices are remembered next time. Delete that folder to start fresh.
