# AMS2 ideas for Reiza

[Português](README.pt-BR.md)

Tools for Automobilista 2 and its dedicated server: what each one solves, what it does, and a suggestion for the base game. The code is open under the MIT licence. The images use example data, and the interfaces are in Brazilian Portuguese.

| Project | What it solves |
|---|---|
| [AMS2 Overlay](#ams2-overlay) | Information during the race, on the broadcast and in lap analysis |
| [AMS2 Hub](#ams2-hub) | Running the dedicated server and the championship results |
| [Incidents addon](#incidents-addon) | Identifying who caused each crash |
| [Voice kick](#voice-kick) | Kicking a driver without letting go of the wheel |
| [Network monitor](#network-monitor) | Locating the failure when the connection drops |
| [Server monitor](#server-monitor) | CPU, memory and internet use of the server |
| [Discord league](#discord-league) | Registration, calendar, standings and results of a league |

## AMS2 Overlay

Repository: [ams2-overlay](https://github.com/GabrielForchesatto/ams2-overlay)

Reads the game's shared memory and shows the data on screen, in broadcast graphics and in a lap analysis page. It does not change any game file.

### During the race

- **Standings:** gap, last lap, best lap and pending penalty of each driver (`DT` is a drive-through, `SG` a stop & go).
- **Relative:** cars ahead and behind on track, with the gap in seconds.
- **Delta:** difference to the best lap, predicted lap and ideal lap.

![Standings with pending penalties, relative and delta](img/pilotagem.png)

- **Fuel:** consumption per lap, laps left, and litres left over ("sobra") or missing at the end.
- **Pedals:** brake and throttle history. The brake line turns yellow while the ABS is active.

![Fuel and pedals widgets](img/combustivel-pedais.png)

**Suggestion for the base game:** pending penalty in the standings and on the driver's screen until it is served.

### Lap analysis

Compares two laps. At the top is the biggest time loss; below it, the track with the losses in orange and the graphs for speed, brake, throttle, steering and gear.

![Comparison of two laps at Interlagos](img/analise.png)

For each corner, the table shows the time lost, the minimum speed, the braking point of each lap and how much the braking point varies.

![Comparison table by corner](img/curvas.png)

**Suggestion for the base game:** lap comparison at the end of the session.

### Broadcast

Graphics for viewers, on screen or in OBS: standings, tower, map, driver on camera with live sectors, battle for position, penalties and events. In qualifying, an alert points out a driver who starts the last sector ahead of their own best lap.

![Driver on camera, improving lap alert, battle, penalties and events](img/transmissao.png)

**Suggestion for the base game:** broadcast graphics in the spectator view.

## AMS2 Hub

Repository: [ams2-hub](https://github.com/GabrielForchesatto/ams2-hub)

Brings the operation of the dedicated server, today done through a text file and a console, into one window.

- Starts and stops the server and sets the join password.
- Starts the selected programs together with it: voice kick and monitors.
- Holds the screens for results, voice, incidents and monitors.

![Server screen in the Hub](img/servidor.png)

The **Results** screen uses the file recorded by the server itself. It shows the championship standings, each race, the records per track and each driver's history, with wins, podiums, poles and points. It can stay on the PC, open on the local network or become a website.

![A driver's history in the Results screen](img/piloto.png)

**Status:** tested for a short time with the real server. The Results screen was checked with 451 races.

**Suggestion for the base game:** a window for the dedicated server, and a page with results and records for each server.

## Incidents addon

Repository: [ams2-incidents-addon](https://github.com/GabrielForchesatto/ams2-incidents-addon)

Incident points on the dedicated server, charged only to whoever caused the contact. The server reports that two cars touched, but not who caused it; the addon decides by the path of the cars in the seconds before.

- Recognises hits from behind, dives, closing the door, rejoining on top of another car and braking for no reason.
- With no clear culprit, nobody gets points.
- Three modes: record only, warn in chat, or warn and kick.

In the simulation below, car 1 hits the back of car 2. The table compares the decision of the previous version ("Addon antigo"), based on the force of the impact, with the current one ("Addon novo").

![Simulated crash and points charged by each version](img/batida.png)

**Status:** 918 right decisions in 920 simulations. Not used in a real race yet.

**Suggestion for the base game:** the `Impact` event reporting who hit whom, the relative speed and the position of both cars. Penalties such as drive-through, stop & go and time available in the Lua API.

## Voice kick

Repository: [ams2-voice-kick](https://github.com/GabrielForchesatto/ams2-voice-kick)

Kicks a driver from the dedicated server by voice command.

- Configurable phrase, followed by the driver's name.
- Recognition on the PC itself, without internet, limited to the names in the lobby.
- Aliases and recordings of your own voice for nicknames that are hard to recognise.

The **Como falar** column shows what to say for each driver.

![List of drivers and how to say each name](img/voz.png)

**Status:** already used in a real race.

**Suggestion for the base game:** an organiser menu that works from the wheel, and temporary bans in the Lua API.

## Network monitor

Repository: [ams2-network-monitor](https://github.com/GabrielForchesatto/ams2-network-monitor)

When Steam loses its login server for a few seconds, the game removes the driver from the session, even with the internet working. The monitor tests the modem, the provider and the internet once per second and shows which part failed in each drop.

![Three example drops, with the likely point of failure](img/rede.png)

**Suggestion for the base game:** waiting 30 to 60 seconds for Steam to reconnect before removing the driver from the session.

## Server monitor

Repository: [ams2-server-monitor](https://github.com/GabrielForchesatto/ams2-server-monitor)

Records CPU, memory, upload and ping of the dedicated server once per second and compares two races. In a measurement with 17 drivers, the server used about 9% of one processor core and 2.7 Mbps of upload.

**Suggestion for the base game:** these numbers on the server's screen and in its API.

## Discord league

Repository: [ams2-discord-league](https://github.com/GabrielForchesatto/ams2-discord-league)

A bot that runs a league on Discord.

- Registration, next race, standings and driver profile through buttons, in one channel.
- Result sent by the server at the end of the race; the organiser only confirms the round.
- Hosted on Cloudflare's free plan.

**Status:** online, with no official race yet.

**Suggestion for the base game:** automatic delivery of results by the dedicated server, and leagues inside the game.

---

The [technical notes](TECHNICAL-NOTES.md) list the limitations found in the shared memory and in the dedicated server.

Community project, not affiliated with Reiza Studios. Automobilista 2 and its trademarks belong to their owners.
