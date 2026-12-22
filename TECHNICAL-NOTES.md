# Technical notes

[Back to the main page](README.md)

## Shared memory: what I needed and did not find

- weather forecast;
- gap to each car, already calculated;
- track edges, or the car's lateral position in relation to them;
- tyre data of the other cars, at least the compound;
- penalties in seconds and track limit warnings;
- fields that always belong to the player. While watching another car, the "player" fields follow the camera.

Also: with the game in front, Windows shortcuts (`RegisterHotKey`, Print Screen) stop working. Overlays need to poll the keyboard. And the shared memory keeps publishing every car while a replay plays, so a small [recorder](https://github.com/GabrielForchesatto/ams2-overlay/tree/main/tools/gravador-replay) can save the whole race; exporting the replay in an open format would avoid waiting for it to play.

## Dedicated server: what got in the way

- **`Impact`** does not say who hit whom.
- **Penalties and timed bans** are missing from the Lua API.
- **`SavePersistentData`** stops the server while it writes: with 4.8 MB, about 230 ms each time. It could write in the background.
- **Restricted Lua**: `os.remove`, `os.rename`, creating folders and `coroutine` are missing. I found out by trial; a page listing what is allowed would help.
- **`server.cfg`**: an option in the wrong place is ignored in silence. My balance files (`ballastFile`, `powerScalarFile`, `dragScalarFile`) did nothing because they were inside `sessionAttributes`.
- **HTTP API**: in my case it answers 401 to requests from the same PC. I have not confirmed the cause.
- **CGNAT**: people whose provider does not give them a public IPv4 address cannot host, and the server does not support IPv6. A relay such as Steam's would let them.
- **Changed files**: the organiser has no way to tell a very fast driver from a changed car. A check of the car's files when joining would help.
