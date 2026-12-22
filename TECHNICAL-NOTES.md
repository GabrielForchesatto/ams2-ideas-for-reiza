# Suggested improvements

[Back to the main page](README.md)

## Shared memory

Data that cannot be accessed through an API or the shared memory:

- weather forecast (on a dedicated server, the API provides it);
- gap to each car, already calculated;
- track edges, or the car's lateral position in relation to them;
- tyre data of the other cars, at least the compound;
- penalties in seconds and track limit warnings (on a dedicated server, the API reports when a car leaves the track).

With the game in front, Windows shortcuts (`RegisterHotKey`, Print Screen) stop working, and overlays have to read the keyboard directly.

## Dedicated server

- **No anti-cheat**: the dedicated server only checks whether the account has a VAC ban (`secure` option). There is no option to check the car's files, and each car's physics run on the driver's PC. The organiser has no way to tell a very fast driver from a changed car. Checking the car's files when joining would already help.
- **`Impact`** does not say who hit whom.
- **Penalties and timed bans** are missing from the Lua API.
- **`SavePersistentData`** stops the server while it writes: with 4.8 MB, about 230 ms each time. It could write in the background.
- **Restricted Lua**: `os.remove`, `os.rename`, creating folders and `coroutine` are missing. A list of what is allowed would be useful.
- **`server.cfg`**: an option in the wrong place is ignored in silence. Example: `ballastFile`, `powerScalarFile` and `dragScalarFile` inside `sessionAttributes` have no effect.
- **CGNAT**: people whose provider does not give them a public IPv4 address cannot host, and the server does not support IPv6. A relay such as Steam's would let them.

## Multiplayer suggestions

These would improve the quality of life of people who play online, but they depend on the game itself: there is no data or command available to build them from outside.

- **Bans and ballast in lobbies created from the game**, with the same functions as the dedicated server.
- **Penalties given by the race director**: time, flag, stop & go and drive-through.
- **Free session length**, not limited to multiples of 5.
- **Championships inside the game**: scheduling, for example, 3 races in a row, with a built-in points table.
