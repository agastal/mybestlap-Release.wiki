# Installation

[Italiano](Installazione)

## Requirements

- Windows 10 or 11, 64 bit.
- Assetto Corsa EVO played **windowed or borderless full screen**. mybestlap draws its overlay in a
  window of its own over the game: over exclusive full screen it may not show.

## Install

1. Download `mybestlap-<version>-setup.exe` from the
   [latest release](https://github.com/agastal/mybestlap-Release/releases/latest).
2. Run it. It installs for your user only, with no administrator rights, and shows what the app
   reads and stores before installing.
3. The mybestlap icon appears in the notification area, by the clock (it may be among the hidden
   icons behind the arrow: drag it out to keep it in sight).
4. Start Assetto Corsa EVO, load or save a setup in the setup page and drive.

The setup is not code-signed, so Windows SmartScreen may say it "protected your PC" the first
time: click **More info**, then **Run anyway**. To check the file first, see
[Checking the download](#checking-the-download).

## First laps

- The overlay shows during a session, with the game's window visible. Place it where you like
  with **Place the overlay** in the icon's menu (or Ctrl+Shift+F8): drag it, double-click to fix it.
- The best lap and the gap appear once a setup has a **valid lap begun at the line**: the out-lap
  from the pits never counts.
- If you did not load or save a setup in this session, the setup is "not known yet": open the
  setup page and load it (or save it) once. See [How the setup is recognised](How-the-setup-is-recognised).

## Checking the download

Each release has `SHA256SUMS.txt` and `antivirus.txt`, a Microsoft Defender scan of that exact
setup. Compare the hash of the file you downloaded:

```powershell
Get-FileHash mybestlap-<version>-setup.exe -Algorithm SHA256
```

## Uninstall

Windows Settings → Apps → mybestlap → Uninstall. At the end it asks whether to delete your laps and
settings too (`%LOCALAPPDATA%\mybestlap`); the answer proposed is no, so they are there if you install
it again.
