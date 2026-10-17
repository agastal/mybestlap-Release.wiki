# Privacy and data

[Italiano](Privacy-e-dati)

## What mybestlap reads

All read only; it changes nothing in the game:

- the game's **shared memory**, the official telemetry Assetto Corsa EVO publishes for other
  programs: car, track, lap times, temperatures, speed, fuel;
- the game's **log** (`Saved Games\ACE\Logs`), for the setup loaded, saved or changed;
- the **setups folder** (`Saved Games\ACE\Car Setups`), to tell setups apart and notice the ones you
  delete.

## What it stores

Only on your PC, in `%LOCALAPPDATA%\mybestlap` (**Open the data folder** in the menu):

| File | What it holds |
| --- | --- |
| `laps.jsonl` | one line per lap: car, track, setup, lap time, validity, temperatures, speed, fuel, slip, the time at every 1 % of the lap |
| `aliases.jsonl` | names given later to unsaved variants |
| `config.ini` | your settings |
| `events.log` | what the app saw, for troubleshooting |
| `report.html` | the last setup comparison |

## What it sends

Nothing. Its only connection is the **update check**: once a day it asks GitHub for the latest
release of this repository, and downloads the setup when you install an update. No account, no
statistics. The check can be turned off in Settings.

Uninstalling asks whether to delete the data folder too.
