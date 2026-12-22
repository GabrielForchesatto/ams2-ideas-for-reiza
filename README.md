# AMS2 ideas for Reiza

[Português](README.pt-BR.md)

I am running sixth with eight laps to go, and the car ahead looks slower than mine. Do I pass now or wait? It depends on whether he has a drive-through to serve, on how much fuel I have to spare, and on whether I am really faster or just sitting in his slipstream.

Questions like that are why I started making tools for Automobilista 2. First for myself, then for the group I race with, for the server I host and for whoever watches our races.

I am Gabriel Forchesatto, from Brazil. This is where each tool came from, what went wrong along the way, and what I would like to find ready inside the game. All the code is open. The drivers in the images are invented and the screens are in Portuguese, so I say what to look at before each one.

## Pass now or wait?

The standings in my overlay show every driver's last lap and best lap. After two or three laps you can tell who is coming, even if they are still ten seconds back.

The orange label next to a name is a penalty that driver has not served yet. In the image, second place has a drive-through (`DT`) and fourth has a stop & go (`SG`). Whoever is sixth has no reason to take a risk against those two, because they will stop anyway. Sixth, the blue line, also has a `DT`, and had better not forget it.

![Standings with last lap, best lap and pending penalties, next to the relative and the delta](img/pilotagem.png)

The fuel widget makes a first guess on lap one, marked with ≈. Then it switches to measured consumption, keeps half a lap in reserve and says how many litres will be left over or missing at the flag. If I am going to run short, I would rather know on lap 5 than on the last but one.

And there are the pedals. The graph draws the last few seconds of brake and throttle, and the brake line turns from red to yellow while the ABS is working. If the yellow shows up only on the first hit, fine. If it is still there in the middle of the corner, I am asking for more than the tyre can give, and I can fix it on the next lap.

![Fuel: 16.9 laps in the tank and 10.9 litres left at the end. Pedals: the throttle comes off and the brake goes on](img/combustivel-pedais.png)

Almost all of this comes from the shared memory the game already publishes. The gap to each car is not in there, so I note the time each one passes points ten metres apart around the track and compare. The first version used 27% of a processor core, a lot for something that runs alongside the game. I started redrawing only what had changed, and it dropped to about 10%.

> **Project:** [AMS2 Overlay](https://github.com/GabrielForchesatto/ams2-overlay), in use since November.  
> **In the game:** every driver's pending penalty in the standings, and mine on screen until I serve it.

## The good lap I could not repeat

Your time drops by half a second and you cannot say what you did differently. On the next lap the half second is back. As long as that is how it goes, getting faster is luck.

I wanted to look at one corner at a time: where to start braking, how hard, how much speed I can carry to the middle. Telemetry graphs have those answers, if you know how to read them. So the analysis page opens with a sentence. For this lap at Interlagos, it says the biggest loss was at turn 7: the braking came 7 metres early and the car went through 1 km/h slower, 0.21 s in that corner alone. Orange on the track marks where the blue lap lost time to the white one, which is the best.

![Two laps at Interlagos: the sentence with the biggest loss, the track with the orange stretches, and the graphs](img/analise.png)

Further down there is a table with one row per corner. The last column shows how many metres separate my earliest braking from my latest. At turn 5 it is 16 metres. Anyone who varies that much is still guessing the braking point, and that is a good place to start.

![Corner by corner: time lost, minimum speed and where each lap started braking](img/curvas.png)

The overlay records every complete lap: position, speed, pedals, steering and gear, in about 32 KB. The program finds the corners by itself, from a drop in speed during a change of direction. That is why a corner taken flat out never shows up in the list.

> **Project:** part of [AMS2 Overlay](https://github.com/GabrielForchesatto/ams2-overlay). The laps in the images are simulated.  
> **In the game:** comparing two laps at the end of the session. The data is already there.

## Where do I point the camera?

A close race, seen from outside with no information, looks like a queue of cars. I wanted my group's championships to look like a broadcast, so that people who are not racing would want to stay until the end.

A tower, the name of the driver on camera and the battle for position take care of the viewer. Whoever picks the camera has another problem, which is knowing where to look before it happens. For that there is a warning when someone starts the last sector faster than on their own best lap. In the image, Okafor is seventh, 0.215 s under his own time, and could jump to fourth. Without the warning, I would only find out once the lap was over.

![Broadcast graphics: driver on camera, improving lap warning, battle, penalties and events](img/transmissao.png)

The graphics show up over the game or in OBS, using the same data as the overlay.

> **Project:** part of [AMS2 Overlay](https://github.com/GabrielForchesatto/ams2-overlay).  
> **In the game:** these graphics in the spectator view, with the warning about who is worth showing.

## There are rules here

Anyone who has joined an open lobby knows what the first corner is like. On my server, I wanted drivers to notice early that there are rules: hit someone, get points; get too many, you are out.

I turned on the first version in May. In three months it recorded 21,151 incidents, and that file is where the flaw showed up: in about 1,235 crashes, both drivers had been punished. The server says that two cars touched and how hard, but the force is almost the same on both sides. Whoever got hit was paying too.

The new version ignores the force when it looks for the culprit, and goes back over the seconds before. Who was coming faster from behind? Who changed line? Who braked 80 metres earlier than usual on a clear track? To answer that last one, the addon learns where each car model normally brakes on each track. When there is no way to tell, nobody pays.

In the simulation below, car 1 is about to run into the back of car 2. The old addon ("Addon antigo") gave two points to car 2, which did nothing. The new one ("Addon novo") gave them to car 1.

![A simulated crash and the table with who paid in each version of the addon](img/batida.png)

I crashed cars in 23 different ways in that simulator, 40 times each. The old version got one in four right; the new one got two wrong out of 920. The test that matters is still missing: a race with real people.

> **Project:** [Incidents addon](https://github.com/GabrielForchesatto/ams2-incidents-addon).  
> **In the game:** the physics knows who hit whom. If the server passed that on to the addon, nobody would have to work it out from the cars' paths.

## Without letting go of the wheel

Rules need someone to apply them, and on my server that someone is racing too. Opening the lobby menu and looking for a name in the middle of a corner is a good way to become the next incident.

So I say it: the agreed phrase and the driver's name. The recognition runs on the PC, without internet, and only knows the names of whoever is in the lobby, so that ordinary conversation does not kick anyone.

A name like "Carla Nogueira" works right away. "xX_Br4b0_Xx" cannot be pronounced at all. In one of our lobbies, 6 of the 15 nicknames were not recognised, which is how aliases came about ("bravo" takes care of the one above), along with training with your own voice. In the image, the second column is what to say for each driver.

![Drivers in the lobby and what to say for each one](img/voz.png)

> **Project:** [Voice kick](https://github.com/GabrielForchesatto/ams2-voice-kick), for dedicated servers only. The first real kick was on 20 December.  
> **In the game:** an organiser menu that works from the wheel, and a ban for a few minutes besides the plain kick.

## 21:16, out of the race

On 14 December I was in a lobby with 20 drivers, all with a normal ping. At 21:16 the game removed me from the session.

The logs showed that my Steam had lost its login server in that very second, and that Discord went down with it. Steam came back five seconds later. I did not: as far as the game is concerned, whoever loses Steam for a moment has left the race.

To avoid digging through logs every time, I made a recorder that asks the modem, the provider and the internet, once per second, whether they are still answering. When Steam or Discord drops, it shows which of the three had stopped. The image uses example data, with three drops and three different suspects.

![Three connection drops, each with what was still answering and the suspect](img/rede.png)

Another recorder looks after the server, because some nights had stutters too. With 17 drivers, it used 9% of a processor core and 2.7 Mbps of upload. It had plenty to spare: the stutters came from somewhere else, and I have not found it yet.

> **Projects:** [network monitor](https://github.com/GabrielForchesatto/ams2-network-monitor) and [server monitor](https://github.com/GabrielForchesatto/ams2-server-monitor).  
> **In the game:** waiting half a minute for Steam to come back before removing the driver from the race.

## Four programs to open before the start

By then, race night began with me opening the server console, the voice program, the server recorder and the network recorder. At one point the network one had been stopped for six days without my noticing.

The Hub put everything in one window. One button turns the server on, and whatever is ticked goes on with it. Inside, each screen is still a separate program, so I can replace one of them without dropping anyone from the race.

![Hub with the server on, the password and what starts with it](img/servidor.png)

> **Project:** [AMS2 Hub](https://github.com/GabrielForchesatto/ams2-hub). It is installed here and still has to get through a full race night.  
> **In the game:** a window like this for the dedicated server, which today is a text file and a console.

## What is left after the flag

Between November 2025 and August 2026, 451 races and more than 1,300 drivers went through the server. What was left of all that was a file only a program can read.

People who race like having something to show: the pole that came on the last attempt, the fastest lap at Interlagos, the fifth win. Now that file becomes a page for each driver, with races, wins, podiums, poles and points, plus the records for each track. It can stay on the PC, open on a phone at home or become a website for the group.

![An invented driver's page: totals and the list of races](img/piloto.png)

For the championship, a bot takes the same results to Discord. Drivers sign up, see the next race and follow the standings there, and the organiser stops adding up points in a spreadsheet.

> **Projects:** the Results screen in [AMS2 Hub](https://github.com/GabrielForchesatto/ams2-hub) and the [Discord league](https://github.com/GabrielForchesatto/ams2-discord-league), which is still waiting for its first race.  
> **In the game:** a driver profile on each server, with history and records.

## What I would ask for first

Almost every time, the information I needed was already inside the game, and the work was guessing it, measuring it or rebuilding it from the outside. If five things could change, I would start with these:

1. The server saying **who caused the contact**, with the speed and position of both cars.
2. **Surviving a short Steam drop** without removing the driver from the race.
3. **Penalties from the server**: drive-through, stop & go, time. Today an addon can only write in the chat or kick.
4. The **pending penalty on screen** until it is served.
5. A **window for the dedicated server**.

## If you work at Reiza

I would like to help with any of them. I can show how each project works inside, including what did not work, build a prototype for you to try, or test new versions of the server with a group that races for real, with numbers to back it up.

Just open an [issue](https://github.com/GabrielForchesatto/ams2-ideas-for-reiza/issues), in English or Portuguese. The code is MIT, and you can use whatever you want without asking. For whoever works on the shared memory or the dedicated server, the details are in the [technical notes](TECHNICAL-NOTES.md).

Community project, not affiliated with Reiza Studios. Automobilista 2 and its trademarks belong to their owners.
