# AMS2 ideas for Reiza

[Português](README.pt-BR.md)

I am Gabriel Forchesatto, from Brazil. I race Automobilista 2, host a dedicated server for my group and broadcast some of the races. Whenever something got in the way of a race night, I tried to solve it myself.

This page follows one of those nights, from opening the server to checking who won. Each chapter tells **the problem I had, the solution I thought of, how I built it and the project it became**. It closes with what the base game could have, so that nobody else needs my workaround.

| Moment | The problem | What came out of it |
|---|---|---|
| Before the race | [Hosting means a text file and a console](#1-hosting-means-a-text-file-and-a-console) | [AMS2 Hub](https://github.com/GabrielForchesatto/ams2-hub) |
| During | [I race without knowing who still has to stop](#2-i-race-without-knowing-who-still-has-to-stop) | [AMS2 Overlay](https://github.com/GabrielForchesatto/ams2-overlay) |
| During | [In a crash, the victim pays too](#3-in-a-crash-the-victim-pays-too) | [Incidents addon](https://github.com/GabrielForchesatto/ams2-incidents-addon) |
| During | [Someone has to be kicked, and I am driving](#4-someone-has-to-be-kicked-and-i-am-driving) | [Voice kick](https://github.com/GabrielForchesatto/ams2-voice-kick) |
| During | [I drop out of the race and do not know why](#5-i-drop-out-of-the-race-and-do-not-know-why) | [Network](https://github.com/GabrielForchesatto/ams2-network-monitor) and [server](https://github.com/GabrielForchesatto/ams2-server-monitor) monitors |
| During | [Whoever watches the broadcast gets lost](#6-whoever-watches-the-broadcast-gets-lost) | Broadcast graphics in the [overlay](https://github.com/GabrielForchesatto/ams2-overlay) |
| After | [I know I was slower, but not where](#7-i-know-i-was-slower-but-not-where) | Lap analysis in the [overlay](https://github.com/GabrielForchesatto/ams2-overlay) |
| After | [Who won, and who leads the championship?](#8-who-won-and-who-leads-the-championship) | Results in the [hub](https://github.com/GabrielForchesatto/ams2-hub) and the [Discord league](https://github.com/GabrielForchesatto/ams2-discord-league) |

The screens are in Brazilian Portuguese, so the text before each image says what to look at. Every driver shown is invented. All the projects are open, under the MIT licence.

---

## Before the race

### 1. Hosting means a text file and a console

**The problem.** To open the server I edited `server.cfg` by hand and left a console window open the whole time. An option in the wrong place is ignored in silence: my balance files did nothing because they were one level too deep in the file.

**The solution.** One window with what the host really uses: a button to start and stop, the password, how many drivers are in and what should start together with the server.

**How I built it.** A Windows program that writes the password to `server.cfg`, starts the dedicated server and follows its log. The server runs apart from it, so closing the window does not end the race. In the image, the server is on, with 9 of 24 drivers.

![Hub with the server on, the password and what starts with it](img/servidor.png)

**The project:** [AMS2 Hub](https://github.com/GabrielForchesatto/ams2-hub). Tested for a short time with the real server; a full race night is still pending.

**In the base game:** an official window for the dedicated server, with a warning when an option is going to be ignored.

---

## During the race

### 2. I race without knowing who still has to stop

**The problem.** The car ahead has a drive-through to serve. If I knew, I would not risk an overtake. My own penalty shows up as a message, goes away, and forgetting it means disqualification.

**The solution.** Put on screen what changes a decision: each driver's pending penalty, the gap to the cars around, the fuel until the end and the ideal lap.

**How I built it.** A program that reads the shared memory the game already publishes and draws over it, without touching the game's files. It works out what the game does not give, such as the gaps and the ideal lap. The first version used 27% of one core; today it uses about 10%.

In the image, I am the blue line. The orange labels on the left are pending penalties (`DT` drive-through, `SG` stop & go): second and fourth still have to stop, and so do I. On the right, the current lap is 0.184 s slower than my best, and the last line is the ideal lap.

![Standings with pending penalties, relative and delta](img/pilotagem.png)

**The project:** [AMS2 Overlay](https://github.com/GabrielForchesatto/ams2-overlay). In use with the game since November.

**In the base game:** a penalty column in the standings and a notice that stays until the penalty is served.

### 3. In a crash, the victim pays too

**The problem.** I wanted incident points, as in other simulators. The server says that two cars touched, but not who caused it. My first version used the force of the impact, which is similar on both sides, and almost always charged both.

**The solution.** Look at what happened before the contact. Whoever came faster from behind, dived, closed the door or braked for no reason is the one to blame. When in doubt, nobody pays.

**How I built it.** An addon that keeps the last seconds of every car's position and decides by the path of both. To test it without ruining real races, I built a simulator with 23 kinds of incident, repeated 40 times each. The first version got about 25% right; the current one, 918 of 920.

In the image, car 1 is about to hit car 2 from behind. In the table, the old version ("Addon antigo") gave 2 points to car 2, the victim. The new one ("Addon novo") gives them to car 1.

![Simulated crash: the old version blames the victim, the new one the right driver](img/batida.png)

**The project:** [Incidents addon](https://github.com/GabrielForchesatto/ams2-incidents-addon). Tested only in simulations so far; a real race is still pending.

**In the base game:** the physics already knows who hit whom. If the server's `Impact` event said so, with the relative speed and both positions, fair incident points would be simple.

### 4. Someone has to be kicked, and I am driving

**The problem.** When a driver is ruining the race, the organiser has to open the lobby menu and find the name. In my races the organiser is me, and I am driving.

**The solution.** Say it. A phrase and the driver's name, without letting go of the wheel.

**How I built it.** Speech recognition that runs on the PC, without internet, and only accepts the names that are in the lobby at that moment. The program passes the request to an addon in the server, which kicks the driver. The phrase can be changed, and difficult nicknames can be trained with your own voice.

In the image, the list of drivers and, in the second column, what to say for each one. "xX_Br4b0_Xx" cannot be pronounced, so it got the nickname "bravo".

![Drivers in the lobby and how to say each name](img/voz.png)

**The project:** [Voice kick](https://github.com/GabrielForchesatto/ams2-voice-kick), for dedicated servers. The first kick in a real race was on 20 December 2026.

**In the base game:** an organiser menu that works from the wheel, and bans with a duration in the server's Lua API.

### 5. I drop out of the race and do not know why

**The problem.** I was dropped in the middle of races, and other nights had stutters. I could not tell whether it was the server, my PC, my internet or the game.

**The solution.** Record everything during the race and look at it afterwards.

**How I built it.** Two small recorders. One notes, every second, the server's processor, memory and upload. The other pings the modem, the provider and the internet, and matches that with the moment Steam and Discord dropped.

The image, with example data, shows three drops in one night, each with its suspect. In the first, no ping was lost in the minute before: the internet was fine, and the connections were cut.

![Three connection drops, each with its suspect](img/rede.png)

**What I found out:** with 17 drivers, the server uses only about 9% of one core and 2.7 Mbps. And when Steam loses its login for a few seconds, the game removes that driver from the session, even with the internet working.

**The projects:** [network monitor](https://github.com/GabrielForchesatto/ams2-network-monitor) and [server monitor](https://github.com/GabrielForchesatto/ams2-server-monitor), both already used in races.

**In the base game:** wait 30 to 60 seconds for Steam to come back before removing the driver, and let them return to the same position.

### 6. Whoever watches the broadcast gets lost

**The problem.** The game's image alone does not tell the viewer the gaps, who is fighting for what or who has a penalty. And a good qualifying lap can end before I point the camera at it.

**The solution.** Television graphics, and a warning for whoever chooses the camera.

**How I built it.** The overlay already had the data, so I drew it again for viewers, on screen or as pages for OBS. The warning compares each driver's first two sectors with their own best lap.

In the image, the driver on camera is at the top left. At the top right is the warning: Okafor is 0.215 s faster than his best and can jump to fourth, so it is time to show him. Below, the battle for fifth, the penalties and the latest events.

![Broadcast graphics: driver on camera, improving lap, battle, penalties and events](img/transmissao.png)

**The project:** part of [AMS2 Overlay](https://github.com/GabrielForchesatto/ams2-overlay).

**In the base game:** broadcast graphics in the spectator view, with a camera suggestion for battles and fast laps.

---

## After the race

### 7. I know I was slower, but not where

**The problem.** The result says how much slower I was. Telemetry graphs would tell me where, but reading them takes practice.

**The solution.** Say it in words, and show it on the track.

**How I built it.** The overlay records every complete lap. A page finds the corners, lines up two laps by the distance travelled and works out how much was lost in each one.

In the image, my lap (blue) against the best one (white). The sentence at the top says: "The biggest loss was at turn 7: 0.21 s. You braked 7 m earlier and went through 1 km/h slower". On the track, orange marks where time was lost.

![A lap compared with the best one at Interlagos](img/analise.png)

**The project:** part of [AMS2 Overlay](https://github.com/GabrielForchesatto/ams2-overlay). The laps in the image are simulated.

**In the base game:** lap comparison at the end of the session. The game already has all the data; here, each lap takes 32 KB.

### 8. Who won, and who leads the championship?

**The problem.** The server records every race, in a file made for machines. To have a championship, someone has to copy the results to a spreadsheet, and the drivers depend on the organiser to know their points or the next race.

**The solution.** Let the result go by itself from the server to where people look: a table on the PC, a website for whoever wants one, and Discord.

**How I built it.** The hub reads the server's file after each race, adds up the points and can write a ready-made website, without SteamIDs. For Discord, a bot receives the same result, updates the standings and takes care of registration and calendar.

In the image, the standings after six invented races: points, races, wins, podiums, poles and average finish.

![Championship standings](img/resultados.png)

**The projects:** the Results screen in [AMS2 Hub](https://github.com/GabrielForchesatto/ams2-hub), checked with 451 races of my server, and the [Discord league](https://github.com/GabrielForchesatto/ams2-discord-league), online and waiting for its first race.

**In the base game:** a results page for each server and, later on, leagues inside the game.

---

## What these stories have in common

In almost all of them, the information already exists inside the game, and I had to guess it, measure it or rebuild it from the outside. So, if I could ask for only five things, they would be these:

1. **Say who caused the contact**, in the server's `Impact` event. It is what is missing for fair incident points ([story 3](#3-in-a-crash-the-victim-pays-too)).
2. **Survive a short Steam drop** instead of removing the driver from the race ([story 5](#5-i-drop-out-of-the-race-and-do-not-know-why)).
3. **Penalties through the server's Lua API**: drive-through, stop & go, time and black flag. Today an addon can only write in the chat or kick ([stories 3](#3-in-a-crash-the-victim-pays-too) and [4](#4-someone-has-to-be-kicked-and-i-am-driving)).
4. **A pending penalty always on screen**, for the driver and in the standings ([story 2](#2-i-race-without-knowing-who-still-has-to-stop)).
5. **A window for the dedicated server** ([story 1](#1-hosting-means-a-text-file-and-a-console)).

## How I can help

- **Show how each project works**: the code, the decisions, what went wrong and what I would do differently.
- **Turn an idea into a proposal**: screens first, then a prototype to try. Several projects here started that way.
- **Test as someone who hosts**: dedicated server, Lua addons, shared memory and online races with a real group, with measurements and not only impressions.
- **Write examples and documentation** for the server's Lua API and the shared memory, in Portuguese and English.

Open an [issue](https://github.com/GabrielForchesatto/ams2-ideas-for-reiza/issues) in Portuguese or English and I will answer. The code is MIT: use whatever is useful, with no need to ask.

## Technical notes

For whoever works on these parts of the game, the details behind the stories.

<details>
<summary><b>Shared memory</b>: what I needed and did not find</summary>

- weather forecast;
- gap to each car, already calculated;
- track edges, or the car's lateral position in relation to them;
- tyre data of the other cars, at least the compound;
- penalties in seconds and track limit warnings;
- fields that always belong to the player. While watching another car, the "player" fields follow the camera.

Also: with the game in front, Windows shortcuts (`RegisterHotKey`, Print Screen) stop working. Overlays need to poll the keyboard. And the shared memory keeps publishing every car while a replay plays, so a small [recorder](https://github.com/GabrielForchesatto/ams2-overlay/tree/main/tools/gravador-replay) can save the whole race; exporting the replay in an open format would avoid waiting for it to play.

</details>

<details>
<summary><b>Dedicated server</b>: what got in the way</summary>

- **`Impact`** does not say who hit whom.
- **Penalties and timed bans** are missing from the Lua API.
- **`SavePersistentData`** stops the server while it writes: with 4.8 MB, about 230 ms each time. It could write in the background.
- **Restricted Lua**: `os.remove`, `os.rename`, creating folders and `coroutine` are missing. I found out by trial; a page listing what is allowed would help.
- **`server.cfg`**: an option in the wrong place is ignored in silence. My balance files (`ballastFile`, `powerScalarFile`, `dragScalarFile`) did nothing because they were inside `sessionAttributes`.
- **HTTP API**: in my case it answers 401 to requests from the same PC. I have not confirmed the cause.
- **CGNAT**: people whose provider does not give them a public IPv4 address cannot host, and the server does not support IPv6. A relay such as Steam's would let them.
- **Changed files**: the organiser has no way to tell a very fast driver from a changed car. A check of the car's files when joining would help.

</details>

Community project, not affiliated with Reiza Studios. Automobilista 2 and its trademarks belong to their owners.
