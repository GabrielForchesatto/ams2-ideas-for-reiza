# Technical notes

[Back to the main page](README.md)

## Shared memory

Data that cannot be accessed through an API or the shared memory:

- weather forecast (on a dedicated server, the API provides it);
- gap to each car, already calculated;
- track edges, or the car's lateral position in relation to them;
- tyre data of the other cars, at least the compound;
- penalties in seconds and track limit warnings (on a dedicated server, the API reports when a car leaves the track);
- fields that always belong to the player. While watching another car, the "player" fields follow the camera.

With the game in front, Windows shortcuts (`RegisterHotKey`, Print Screen) stop working, and overlays have to read the keyboard directly.

During a replay, the shared memory keeps publishing every car. A [recorder](https://github.com/GabrielForchesatto/ams2-overlay/tree/main/tools/gravador-replay) saves that data while the replay plays. Exporting the replay in an open format would remove this step.

## Dedicated server

- **`Impact`** does not say who hit whom.
- **Penalties and timed bans** are missing from the Lua API.
- **`SavePersistentData`** stops the server while it writes: with 4.8 MB, about 230 ms each time. It could write in the background.
- **Restricted Lua**: `os.remove`, `os.rename`, creating folders and `coroutine` are missing. A list of what is allowed would be useful.
- **`server.cfg`**: an option in the wrong place is ignored in silence. Example: `ballastFile`, `powerScalarFile` and `dragScalarFile` inside `sessionAttributes` have no effect.
- **HTTP API**: on the server tested, it answers 401 to requests from the same PC. Cause not confirmed.
- **CGNAT**: people whose provider does not give them a public IPv4 address cannot host, and the server does not support IPv6. A relay such as Steam's would let them.
- **Changed files**: the organiser has no way to tell a very fast driver from a changed car. A check of the car's files when joining would help.
