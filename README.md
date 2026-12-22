# AMS2 ideas for Reiza

[Português](README.pt-BR.md)

I am Gabriel Forchesatto, from Brazil. I race Automobilista 2 online, host a dedicated server for my group and broadcast some of the races. Whenever something was missing, I built it. This page shows **what I built, why, and what I would love to see in the base game**. Each project has its own repository, open under the MIT licence, with invented sample data.

**If you work at Reiza:** I would be glad to help bring any of this to the game. See [how I can help](#how-i-can-help).

![Lap analysis](https://raw.githubusercontent.com/GabrielForchesatto/ams2-overlay/main/docs/img/analise-de-voltas.png)

## If only five things could be done

1. **Say who caused the contact.** Put who hit whom, the relative speed and both positions in the dedicated server's `Impact` event. Fair incident points, by Reiza or by the community, depend on it.
2. **Do not end the session on a short Steam drop.** When Steam loses its login for a few seconds, the online session closes even with the internet working.
3. **Penalties through the server's Lua API**: drive-through, stop & go, time and black flag. Today an addon can only write in the chat or kick.
4. **A pending penalty always on screen**, for the driver and in the standings.
5. **A window for the dedicated server**, in place of a text file and a console.

## What I built and what the game could have

### On track

| What I built | Why | Idea for the base game |
|---|---|---|
| Relative and standings with gaps and each driver's penalty · [overlay](https://github.com/GabrielForchesatto/ams2-overlay) | To know if the car ahead still has a penalty to serve | Penalty column and a notice that stays until it is served |
| Delta with predicted lap and ideal lap · [overlay](https://github.com/GabrielForchesatto/ams2-overlay) | To see how much is left in the car, sector by sector | Ideal lap in the native HUD |
| Fuel estimated from the first lap, remembered per track and car · [overlay](https://github.com/GabrielForchesatto/ams2-overlay) | To know early whether you reach the end | Fuel to the end in the HUD, using previous races as a start |
| Display pages changed with the wheel's d-pad · [overlay](https://github.com/GabrielForchesatto/ams2-overlay) | Everything in one place, hands on the wheel | A native multi-page display that works the same in every car |
| Lap analysis: two laps compared corner by corner, both cars on the track at the same moment · [overlay](https://github.com/GabrielForchesatto/ams2-overlay) | Telemetry graphs are hard to read. A sentence such as "you braked 7 m earlier" is easy | Lap comparison after the session |

### Broadcast

| What I built | Why | Idea for the base game |
|---|---|---|
| Tower, focused driver with live sectors, battle, map, events and session bar, on screen or in OBS · [overlay](https://github.com/GabrielForchesatto/ams2-overlay) | The viewer needs gaps, battles and penalties | Broadcast graphics in the spectator view |
| Alert when a driver starts sector 3 ahead of their own best · [overlay](https://github.com/GabrielForchesatto/ams2-overlay) | The director changes the camera before the lap ends | Suggested camera for battles and fast laps |
| Recorder that saves every car while a replay plays · [overlay, `tools/gravador-replay`](https://github.com/GabrielForchesatto/ams2-overlay/tree/main/tools/gravador-replay) | To study a race after it ends, you have to let the whole replay run | Export of the replay data (position, speed, laps) in an open format |

### Fair racing online

| What I built | Why | Idea for the base game |
|---|---|---|
| Incident points charged only to whoever caused the crash, by trajectory, with brake check detection · [incidents addon](https://github.com/GabrielForchesatto/ams2-incidents-addon) | The server reports the contact, not who caused it. Charging both is unfair | Native incident points with the physics' own data, and limits set by the organiser |
| Kick by voice on a dedicated server, offline, with your own phrase and only for names in the lobby · [voice kick](https://github.com/GabrielForchesatto/ams2-voice-kick) | The organiser is racing too | Organiser menu on the wheel, voice or button commands, bans with a duration |
| *Not built, only an idea:* compare top speed and sectors between equal cars and flag what does not fit | The organiser has no way to tell a very fast driver from a changed file | A report for the organiser, and a check of the car's files when joining |

### Hosting

| What I built | Why | Idea for the base game |
|---|---|---|
| One program, only for the dedicated server, to start it, set the password and follow everything · [hub](https://github.com/GabrielForchesatto/ams2-hub) | Hosting means editing a text file and leaving a console open | Official window for the dedicated server, with addons and their settings |
| CPU, upload and ping recorded every second, with comparison between races · [server monitor](https://github.com/GabrielForchesatto/ams2-server-monitor) | To know whether a stutter comes from the server, the PC or the internet | Server health on its own screen and in its API |
| Record of Steam and Discord drops and where the connection failed · [network monitor](https://github.com/GabrielForchesatto/ams2-network-monitor) | Lobbies closed in the middle of races | Tolerance to short drops, and return to the same session |

### Leagues and community

| What I built | Why | Idea for the base game |
|---|---|---|
| League inside Discord: registration, calendar, standings and automatic results · [Discord league](https://github.com/GabrielForchesatto/ams2-discord-league) | To run a league without a spreadsheet | Leagues in the game, or at least a results webhook in the server |
| Championship inside the hub: standings, drivers and track records, with an optional page for the network or a website · [hub](https://github.com/GabrielForchesatto/ams2-hub) | To give the group's races a history | A page for each server, with records per track and class |

## For whoever works on the shared memory

What I needed and did not find:

- weather forecast;
- gap to each car, already calculated;
- track edges, or the car's lateral position in relation to them;
- tyre data of the other cars, at least the compound;
- penalties in seconds and track limit warnings;
- fields that always belong to the player. While watching another car, the "player" fields follow the camera.

Also: with the game in front, Windows shortcuts (`RegisterHotKey`, Print Screen) stop working. Overlays need to poll the keyboard.

## For whoever works on the dedicated server

- **`Impact`**: say who hit whom, with relative speed and positions.
- **Penalties and timed bans** in the Lua API.
- **`SavePersistentData`** stops the server while it writes: with 4.8 MB, about 230 ms each time. It could write in the background.
- **Restricted Lua**: `os.remove`, `os.rename`, creating folders and `coroutine` are missing. I found out by trial; a page listing what is allowed would help.
- **`server.cfg`**: an option in the wrong place is ignored in silence. My balance files (`ballastFile`, `powerScalarFile`, `dragScalarFile`) did nothing because they were inside `sessionAttributes`.
- **HTTP API**: in my case it answers 401 to requests from the same PC. I have not confirmed the cause.
- **CGNAT**: people whose provider does not give them a public IPv4 address cannot host, and the server does not support IPv6. A relay such as Steam's would let them.

## What has been tested

| Project | Status on 22 December 2026 |
|---|---|
| Overlay | In use with the game since November. Some newer screens were only tested with simulated data |
| Voice kick | Used in a race; first kick on 20 December |
| Server and network monitors | Used in real races |
| Hub | Short test with the real server; full race night pending. The results screen was checked with 451 races of my server |
| Discord league | Online, automatic tests pass; first real race pending |
| Incidents addon | 920 simulated crashes in each of six network conditions; real race pending |

## How I can help

- **Show how each project works**: the code, the decisions, what went wrong and what I would do differently.
- **Turn an idea into a proposal**: screens first, then a prototype to try. Several projects here started that way.
- **Test as someone who hosts**: dedicated server, Lua addons, shared memory and online races with a real group, with measurements and not only impressions.
- **Write examples and documentation** for the server's Lua API and the shared memory, in Portuguese and English.

Open an [issue](https://github.com/GabrielForchesatto/ams2-ideas-for-reiza/issues) in Portuguese or English and I will answer. The code is MIT: use whatever is useful, with no need to ask.

Community project, not affiliated with Reiza Studios. Automobilista 2 and its trademarks belong to their owners.
