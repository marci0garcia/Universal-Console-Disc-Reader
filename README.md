# Universal Console Disc Reader

An app that makes use of of PS1 and PS2 game discs from your optical drive. It's the disc reading part of the Universal Console project: it turns your physical games into files that the rest of the project can load.

When you insert a disc, the app works out whether it's a PS1 or PS2 game and identifies the title from its serial number, using the PCSX2 and DuckStation game databases. It then dumps the disc into a folder named after the game. The dumping itself is done by [redumper](https://github.com/superg/redumper), a tool built for accurate, preservation quality copies; this app is a simple Qt front end on top of it.

## Installation

The app runs on Windows 10 and 11. Requires an optical drive for disc reading functionality.

### What you Need.
- [Qt](https://www.qt.io/download) 6.10 or  later. The Offline Installer works and includes Qt creator, MinGW compiler kit and CMake.
- A C++20 Compilier and CMake 3.24 or later (Included with QT installation)
- [redumper](https://github.com/superg/redumper) Windows release
- `GameIndex.yaml` from [PCSX2](https://github.com/PCSX2/pcsx2) and `gamedb.yaml` from [DuckStation](https://github.com/stenzek/duckstation).

### Build it
1. Clone the repository, or download as a ZIP and unzip it:
   ```
   git clone https://github.com/marci0garcia/Universal-Console-Disc-Reader.git
   ```
2. Open Qt creater and choose **File > Open File or Project**, then select the repostiory's CMakeLists.txt`.
3. On the **Configure Project** screen, tick the kit named like **Desktop Qt 6.x MinGW 64-bit** and click **Configure Project**.
4. Open the **Projects** tab (`Ctrl+5`), go to **Build**, and set **Build type** to **Release**.
5. Press the hammer icon (`Ctrl+B`) to build.

### Set up the app folder
6. Run Qt's deploy tool so the app can find its Qt libraries. Open the **Qt 6.x (MinGW 64-bit)** command prompt from the Start menu and run it on the built program:
   ```
   windeployqt --release "C:\path\to\build\UniversalConsole.exe"
   ```
   If you built a Debug version, use `--debug` instead of `--release`.
7. Copy `redumper.exe`, `GameIndex.yaml` and `gamedb.yaml` into the same folder as `UniversalConsole.exe`.
8. Launch `UniversalConsole.exe` from that folder.
9. Check the log at the bottom of the window. It should say how many titles were loaded. If it says 0, the databases weren't found (see below).

### Troubleshooting

1. "Qt6Gui.dll was not found" (or another missing DLL) when launching -> Run `windeployqt` on the program (step 6). It works from Qt Creator because Qt Creator adds Qt to the path for you. 
2.  The log says 0 titles loaded -> Put `GameIndex.yaml` and `gamedb.yaml` next to the program and launch it from that folder. 
3. Qt Creator shows no kit -> Go to **Edit > Preferences > Kits > Qt Versions > Add** and select `qmake.exe` from your Qt install's kit folder. 
4. Disc check or dump fails -> Make sure `redumper.exe` is in the same folder and you launched the app from there. 

## Usage

### Starting the app
The app looks for redumper and the game databases relative to where it's launched, so launching it from somewhere else will break the disc check and dump. The log at the bottom of the window should say how many titles were loaded; if it says 0, the databases weren't found.

### Checking a disc
1. Insert a PS1 or PS2 disc and wait for the drive to finish spinning up.
2. Choose your drive letter from the **Drive** list (defaults to `E:`).
3. Click **Check Disc**. The status line will show one of:
   - **Ready to Dump** (green): the game was identified and hasn't been dumped yet, e.g. `[PS2] Gran Turismo 4 (SCUS-97328) — Ready to Dump`
   - **Already Dumped!** (orange): a dump for this game already exists in `dumps/`.
   - **No PS1/PS2 disc found** (red): no disc in that drive, the wrong drive letter, or not a PlayStation disc.

If a game isn't in the datbases, its serial number is shown in place of the title.

### Dumping
1. Click **Start Dump**. The app checks the disc again automatically, so you can skip **Check Disc** if you want.
2. redumper's output appears in the log window and the progress bar tracks it. A dump runs through several stages, so the bar resets a few times. That's normal.
3. Dumps can take anywhere from several minutes to over an hour, depending on the disc, your drive and how scratched the disc is. redumper retries bad sectors up to 50 times.
4. When it finishes, the log shows **[SUCCESS]** and the status changes to **Already Dumped!**. Any other ending shows redumper's exit code; check the log for the reason.
5. Click **Cancel** to stop a dump at any time. A cancelled dump is incomplete and shouldn't be used.

### Where dumps go
Dumps are saved to `dumps/<Game Title>/` in the folder you launched the app from:
- PS2 DVD games produce an `.iso`.
- PS1 and PS2 CD games produce a `.cue` with `.bin` files.
- redumper also writes logs and other data files alongside them.

Discs that aren't recognized as PlayStation are saved to `dumps/disc_dump/`, and each new one replaces the last.

**Dumping a game again overwrites its existing files**, so move or back up a good dump before re dumping.

## Credits
[redumper](https://github.com/superg/redumper), [PCSX2](https://github.com/PCSX2/pcsx2) and [DuckStation](https://github.com/stenzek/duckstation) (game databases).
