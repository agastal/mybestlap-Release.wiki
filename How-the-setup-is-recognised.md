# How the setup is recognised

[Italiano](Come-riconosce-il-setup)

Assetto Corsa EVO does not tell other programs which setup is on the car. mybestlap follows what
you do in the game's setup page, as the game writes it in its log, and watches the setups folder
(`Saved Games\ACE\Car Setups`).

## Variants

- **Load** or **save** a setup and that is the setup in use.
- **Changes you do not save count too.** A lap driven with "TEST03" plus a camber change is a
  variant of its own: "TEST03 + camber F -1.9". Two runs with the same values are the same variant.
- Save a variant under a name later and **the laps already driven take that name**.
- The setup that counts is the one in force when you **leave the pits**.
- Fuel does not count: the same setup with more or less fuel is the same setup.
- Names are per car and track: "TEST01" of one car has nothing to do with "TEST01" of another.

## When the setup is not known

At the start of a session the game does not say which setup is on the car. Until you load or save
one, the setup is "not known yet" (the icon's tooltip says so) and those laps are kept apart as
"setup not known". Loading the setup once in the setup page is enough.

## Deleting setups

Delete a setup in the game and **its laps leave the archive** and the comparison, also when you
delete it with mybestlap closed. Trial setups you throw away do not clutter the comparison.

## Which laps count

For the best lap, the median and the gap, only **valid laps begun at the line**:

- the out-lap from the pits never counts (the pit lane makes it invalid);
- a lap the game marks invalid (track limits) does not count; the overlay knows at once;
- "Back to pits" in the middle of a lap makes it an **aborted** lap;
- a lap far longer than usual (a line crossing the game missed) is dropped.

The game writes its log in bursts, sometimes a minute or more late: a setup change may reach
mybestlap after a lap is over. The lap is then moved to the right setup.
