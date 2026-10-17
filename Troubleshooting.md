# Troubleshooting

[Italiano](Risoluzione-dei-problemi)

**The overlay does not show.**
- Is **Overlay on the game** ticked in the icon's menu? Ctrl+Shift+F7 toggles it.
- It shows only during a session (on track or in the pits), not in the game's menus.
- Play windowed or borderless full screen: over exclusive full screen it may not show.
- Lost off screen? **Place the overlay** and drag it back.

**No best lap, no gap.**
They need a valid lap begun at the line with a known setup. The out-lap from the pits never
counts, nor laps the game marks invalid.

**The setup is "not known yet".**
The game does not say which setup is on the car when a session starts. Open the setup page and
load the setup (or save it) once. See [How the setup is recognised](How-the-setup-is-recognised).

**A lap went to the wrong setup.**
The game writes its log late, sometimes by a minute or more: mybestlap moves the lap when the
setup line arrives. If it stays wrong, send `events.log` (below).

**Laps of a setup disappeared.**
The setup file was deleted in the game (or from `Car Setups`): its laps leave the archive on
purpose.

**A shortcut does not work.**
Another program uses that combination: mybestlap says so at start. Choose another in Settings.

**Windows warns about the setup.**
The setup is not code-signed. Check its SHA-256 against `SHA256SUMS.txt` of the release and read
`antivirus.txt`; then **More info** → **Run anyway**.

**After a game update.**
Assetto Corsa EVO is in Early Access and an update may change what it publishes. If something looks
off after one, wait for the next mybestlap update or report it.

## Reporting a problem

Open an [issue](https://github.com/agastal/mybestlap-Release/issues) with what you did, the
mybestlap version (in the icon's menu) and the game version, and attach `events.log` from the data
folder (**Open the data folder** in the menu): it holds what the app saw (car, track, setups, laps),
have a look before attaching it.
