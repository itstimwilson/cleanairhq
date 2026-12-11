<p align="center">
  <img src="docs/images/banner.png" alt="Clean Air: every sim racing overlay you need, in one free app. Widgets, Pit Wall, Windows">
</p>

<h1 align="center">Clean Air</h1>

<p align="center"><b>Every sim racing overlay you need, in one free app.</b></p>

<p align="center">
  <a href="https://github.com/itstimwilson/cleanairhq/releases/latest"><img src="https://img.shields.io/github/v/release/itstimwilson/cleanairhq?label=download&style=for-the-badge&color=3b9eff" alt="Download the latest release"></a>
  &nbsp;
  <img src="https://img.shields.io/badge/Windows%2010%20%2F%2011-64--bit-2b2f36?style=for-the-badge" alt="Windows 10 / 11, 64-bit">
  &nbsp;
  <img src="https://img.shields.io/badge/price-free-2b2f36?style=for-the-badge" alt="Free">
  &nbsp;
  <a href="https://discord.gg/eCnqstVmHq"><img src="https://img.shields.io/badge/chat-Discord-5865f2?style=for-the-badge&logo=discord&logoColor=white" alt="Join the Clean Air Discord"></a>
  &nbsp;
  <a href="https://ko-fi.com/twilson"><img src="https://img.shields.io/badge/support-Ko--fi-ff5e6c?style=for-the-badge&logo=kofi&logoColor=white" alt="Support Clean Air on Ko-fi"></a>
</p>

<p align="center">
  <img src="docs/images/hero.png" alt="Clean Air on a qualifying lap at Road Atlanta: standings by class, the relative, the delta bar, lap timing and inputs over iRacing">
</p>

I built Clean Air because no app had everything I wanted, the good widgets were often behind a
subscription, and running several overlays cost frames. So it's one app, and all of it is free.
It's a one-person project: I build it on my own, and it grows with what I want in my own rig and
the best ideas from the people who race with it.

- **36 widgets, nothing locked.** No paid tier, no account, no ads.
- **Light.** A native Windows app, under 1% of your CPU with every widget on.
- **Read-only.** It reads your sim's telemetry and never writes to the game, your files or your hardware.

---

## Install

Clean Air is in beta until 1.0. It updates itself, so fixes land as soon as they're out.

1. **[Download the latest release](https://github.com/itstimwilson/cleanairhq/releases/latest)**: `CleanAir-x.y.z.exe`, or the `.zip`.
2. Run it. If Windows shows *"Windows protected your PC"*, click **More info → Run anyway**.
   Releases aren't code-signed yet. To check your download is the real one, run
   `Get-FileHash .\CleanAir-x.y.z.exe` in PowerShell and compare it with the `sha256` in
   [latest.json](https://github.com/itstimwilson/cleanairhq/releases/latest/download/latest.json).
3. Click **Install**. It installs for your Windows account only, no admin rights needed.

**Run your sim in borderless or windowed mode.** Overlays can't show over exclusive fullscreen.

**Updates** are offered in the app with an **Update now** button, never while you're on track.
Your settings in `%APPDATA%\CleanAir` are never touched.

**Coming from Overcut or iRacing Overlay?** Same app, renamed. Installing replaces the old one and
keeps your settings, layouts and profiles.

**Uninstall** from Windows Settings → Apps → Installed apps → Clean Air.

Questions or ideas? **[Join the Discord](https://discord.gg/eCnqstVmHq)**: it's where new
features get picked, and where you talk to me directly.

---

## Career

<img src="docs/images/career.png" width="720" alt="The Career page: races, wins and average finish, licence cards with iRating and Safety Rating, and an iRating chart over four months">

**In early testing.** Every session you drive is saved on your PC, and the Career page shows
what it adds up to. In iRacing: your licences, iRating and Safety Rating over time, an estimate
of each race's iRating change until iRacing's own number comes in, and SoF. In every sim: your
results, best laps, the days you drove and every race with its field, your laps and what
happened lap by lap. Races group by series and week in iRacing, and by track and car elsewhere.
Past iRacing races can be read from its telemetry files. Nothing leaves your PC, and you can
turn recording off on the General page.

---

## Pit Wall, Live Feed, OBS, Broadcast and the Lap Map

### Pit Wall

<img src="docs/images/pit-wall.png" alt="The Pit Wall on a 4K TV during qualifying at Road Atlanta: the live iRacing picture with standings, track map, weather, fuel, tyres and the lap log around it">

A second window with its own widgets, layout and settings, for a spectator TV, a spare monitor
or a team screen. It's set up on its own page and never changes the overlays over your game.
Full screen on any display, or in a window. Pick a ready-made layout or make your own: make
any widget bigger and the rest flow around it. It can show always, in a session, only in
the car, or only in races.

### Live Feed

<img src="docs/images/live-feed.jpg" alt="The Live Feed on the Pit Wall: the iRacing picture from the cockpit at Road Atlanta, with weather, fuel, inputs, tyres and the lap log below it">

Your game's picture in the middle of the Pit Wall, with your widgets around it. Fit it whole,
fill the tile, or crop it to any shape to cut out the game's on-screen boxes. It's off until you
add it, runs at 30 frames a second unless you raise it, and pauses whenever nothing can see it.

### Widgets in OBS

<img src="docs/images/obs.png" alt="The OBS page in Clean Air: browser sources switched on, sharpness, frames a second, and every widget's address with its size and a Copy button">

Switch on **OBS** in Clean Air and every widget gets its own address on your PC. In OBS, add a
**Browser Source**, paste the address and set the size shown next to it. The widget keeps its
own settings, size and theme, and its background stays transparent. It's drawn only while OBS
shows it and only when what it shows changes, up to 60 frames a second, and **2× sharpness**
keeps text crisp on a 1440p or 4K stream. A widget doesn't have to be on your screen to be on
stream.

### Broadcast

<img src="docs/images/broadcast.png" alt="The Open wheel broadcast template: a 20-car timing tower down the left, a fastest-lap banner, the name strip for the car on camera and a battle box along the bottom">

A whole TV-style broadcast in one OBS source, in early testing: a timing tower, a name strip for
the car on camera, a battle box and race news, laid out inside the safe area at the edges of the
picture. It has its own page and its own switch, apart from the Pit Wall and the OBS widgets.
- **Six templates** from TV and league broadcasts: Open wheel, Endurance, Oval, Bottom bar,
  League and Minimal.
- **1080p, 1440p or 4K.** The same layout at every size, drawn sharp for it.
- **Make it yours:** drag pieces on a preview of the frame, size them, pick the corner each one
  holds as it grows, and add any other widget, like the track map or the flags.
- **It follows the camera.** Switch cars while spectating or in a replay and the whole broadcast
  switches with it.
- **Its own window**, with your game behind it, for a second screen, a commentator or a capture
  card. Black, dark or green screen behind it instead, if you'd rather.

### Lap Map

<img src="docs/images/lap-map.png" width="520" alt="The Lap Map close up at Spa's Bruxelles: the path in red, amber and green on the track, a red brake line, the slowest point at 69 km/h in 2nd, a green throttle line and blue ABS stripes">

A Pit Wall widget, in early testing: the lap you're driving, drawn where you drove it. Green on
throttle, red on brake, amber with both, blue where ABS worked and violet where the car slid.
Zoomed out it shows the whole track. Close up it turns with the car, and at each corner shows
where you braked and how fast you were going, your slowest point with speed and gear, and where
you got back on the throttle. In iRacing, Le Mans Ultimate and Assetto Corsa EVO.

---

## The widgets

All 32: **Relative**, **Standings**, **Standings strip**, **Spotter**, **Radar**, **Fuel**, **Track map**, **Delta**,
**Delta trace**, **Inputs**, **Shift lights**, **Lap timing**, **Lap log**, **Lap time spread**,
**Tyres**, **Pit helper**, **Traffic**, **Faster classes**, **Session**, **Flags**, **Race events**, **Weather**, **Dash**,
**G-force**, **Splits**, **Stage profile**, **Suspension**, **Car attitude**, **Wheelspin**,
**Brake temps**, **Damage** and the **Lap Map**. Widgets marked *early testing* are new and still
being tried out in real races.

Every widget can be moved, resized, scaled from 65% to 200%, and given its own opacity and
show/hide rules.

### Relative
<img src="docs/images/widgets/relative.png" width="420" alt="Relative widget">

The cars around you with the real gap to each. Lapped cars in amber, cars lapping you in blue.
- Pick your columns and drag them into order: position, number, driver, gap, iRating,
  licence, last and best lap, places gained, tyres, pit stops, car maker, country flag.
- PIT and OUT badges, and a countdown for your own tow.
- Friends and teammates tinted; header and footer bars for SoF, laps left, incidents and more.
- Risky drivers in red, with how many times they've gone off or their safety rating, so you know
  who to give room.

### Standings
<img src="docs/images/widgets/standings.png" width="620" alt="Standings widget with GT3 and GT4 classes">

The whole field, class by class, with your class first.
- Pin the top 1 to 10, keep yourself in view, and still see each other class's leaders.
- Official order or live order, and different columns for race, qualifying and practice.
- On the grid, before the green flag, the whole field shows in starting order.
- When it gets narrow, the least important columns drop out first.

### Spotter
<img src="docs/images/options-spotter.png" width="720" alt="Five spotter indicator styles: pill, bar, chevrons, bracket and glow">

Lights up on the side where a car is alongside, from the same signal as the game's own spotter.
Amber for one car, red for two-wide. Five styles, with the size, position, colours and fade up to you.

### Fuel
<img src="docs/images/widgets/fuel.png" width="460" alt="Fuel widget with lap history, make-it-last targets and stint plan">

Plans your stint: use per lap from green laps, what you need to finish, what to
save to make it one more lap, and which lap to pit on and how much to add.

### Track map
<img src="docs/images/options-trackmap.png" width="720" alt="Track map in Circuit, Minimap and Lap bar modes">

The whole circuit, a minimap that follows you, or a lap bar. Corner numbers and the pit lane,
with corner names beside the numbers at 25 road courses.
About 400 layouts are built in, so the map is there from the first second; record a few laps
(Alt+L in the car) and Clean Air builds an exact map from your own telemetry.

### Delta, inputs and shift lights

| | |
|---|---|
| <img src="docs/images/widgets/delta.png" width="380" alt="Delta"> | **Delta**: live delta to your best, optimal or session-best lap, with sectors and gaps ahead and behind. |
| <img src="docs/images/widgets/inputs.png" width="380" alt="Inputs"> | **Inputs**: pedal trace, gear, speed, an FFB meter to catch clipping, and steering. |
| <img src="docs/images/options-shiftlights.png" width="380" alt="Shift lights"> | **Shift lights**: the car's own shift points or yours, in the shape and colours you like. |

### New, in early testing

| | |
|---|---|
| <img src="docs/images/widgets/bc-tower.png" width="160" alt="Timing Tower"> | **Timing Tower** *(early testing)*: the running order the way TV shows it, with three-letter names, class colours and the car on camera lit up. Gaps to the car ahead or the leader. |
| <img src="docs/images/widgets/bc-oncamera.png" width="380" alt="On Camera"> | **On Camera** *(early testing)*: a name strip for the car on camera, with position, number, flag, iRating, licence, gaps and last lap. |
| <img src="docs/images/widgets/bc-battle.png" width="260" alt="Battle Box"> | **Battle Box** *(early testing)*: appears when two cars are close and shows the fight and the gap. |
| <img src="docs/images/widgets/bc-feed.png" width="380" alt="Race Ticker"> | **Race Ticker** *(early testing)*: race news as it happens: fastest laps and pit stops, each held on screen for a few seconds. |
| <img src="docs/images/widgets/radar.png" width="380" alt="Radar"> | **Radar** *(early testing)*: the cars around you from above, the ones alongside marked. The Spotter also gets blind-spot bars that fill as a car comes alongside. In iRacing and Le Mans Ultimate. |
| <img src="docs/images/widgets/closing.png" width="380" alt="Faster classes"> | **Faster classes** *(early testing)*: in multiclass races, the faster cars catching you, the seconds until they reach you and the corner where they will. In iRacing and Le Mans Ultimate. |
| <img src="docs/images/widgets/ticker.png" width="380" alt="Standings strip"> | **Standings strip** *(early testing)*: the standings in one line across your screen, around you or the whole field, for streams and ultrawide screens. |
| <img src="docs/images/widgets/deltatrace.png" width="380" alt="Delta trace"> | **Delta trace** *(early testing)*: your live delta across the lap, green where you're ahead and red where you're behind, with your last lap behind it and the corners numbered. |
| <img src="docs/images/widgets/spread.png" width="380" alt="Lap time spread"> | **Lap time spread** *(early testing)*: your class laid out by lap time, with you, your friends and the fastest marked, and your gap to P1 pace. In iRacing and Le Mans Ultimate. |
| <img src="docs/images/widgets/events.png" width="380" alt="Race events"> | **Race events** *(early testing)*: off-tracks, pit stops, passes and incidents as they happen, for you, your rivals or everyone. In iRacing, Le Mans Ultimate and AC EVO. |

### Everything else

| | |
|---|---|
| <img src="docs/images/widgets/laptiming.png" width="320" alt="Lap timing"> | **Lap timing** and **lap log**: current, last and best laps, sector splits, every lap of the session. |
| <img src="docs/images/widgets/tires.png" width="320" alt="Tyres"> | **Tyres**: temperatures, pressures and wear per corner. |
| <img src="docs/images/widgets/pit.png" width="320" alt="Pit helper"> | **Pit helper**: the speed limit and your pit service as you come in. |
| <img src="docs/images/widgets/traffic.png" width="320" alt="Traffic"> | **Traffic**: a faster class closing from behind, or a slower one you're about to catch. |
| <img src="docs/images/widgets/session.png" width="320" alt="Session"> | **Session**: time left, your place, incidents and SoF in one strip. |
| | **Flags**: the flag that's out right now, big and clear. |
| | **Weather**: air and track temperature, rain and wind. |
| | **Dash**: a compact dash of the numbers you pick. |
| | **G-force**: cornering and braking force, with a short trail. |
| | **Splits**: split times against your best, sector by sector, or evenly along a rally stage. |

### Chassis and stages

| | |
|---|---|
| | **Suspension**: travel at each corner, and air time over jumps. |
| | **Car attitude**: pitch and roll, drawn as the car from the side and from behind. |
| | **Wheelspin**: spin and lock-ups at each wheel. |
| | **Brake temps**: each corner's brake temperature, from cold to fading. |
| | **Damage**: body and suspension damage, part by part. |
| | **Stage profile**: the stage's climbs and drops, with you on it and the climb left. |

Each widget's page in the app shows which sims it works in.

---

## Make it yours

<p align="center">
  <img src="docs/images/app-tour.gif" alt="A quick look around the Clean Air app: the widgets, the Relative, Standings and Track Map settings with live previews, the Layout page, the Pit Wall, the OBS page, themes and profiles">
</p>

**17 themes**, each with its own colours, fonts and panel style, and all of it adjustable.
Any widget can wear a different theme from the rest.
League themes add your league's colours and logo to the Relative and Standings.

<img src="docs/images/themes.png" alt="The same relative in all 17 theme presets">

**Pick your columns**, from four to fourteen.

<img src="docs/images/options-tables.png" alt="The relative with four default columns, and with more added">

**Simple to set up.** Every widget is a tile with an on/off switch; click it for its own page
with a live preview.

<img src="docs/images/app-widgets.png" alt="The Clean Air app: widgets as tiles with on/off switches">

**Profiles that switch by themselves.** Make a profile for a car, a type of car (GT3, open-wheel,
ovals and more), a session type, a series or a league. When you get in the car, the profile that
fits best comes up. Your changes show at once and go into the profile when you save, so a
profile is always the way you left it.

<img src="docs/images/app-profiles.png" alt="The Profiles page: the profile on screen and why, every profile with what it comes up for, and the cars, types and sessions for the one selected">

<img src="docs/images/app-save-bar.png" alt="The bar across the top of the app when there are unsaved changes: Save to Default, Save as new profile and Discard">

- **Move things your way:** drag widgets on screen (Ctrl+Shift+E), or on the Layout page with snapping.
- **Show only when you want:** only in the car, hide in the garage and replays, or always.
- **Hotkeys** for edit mode, hiding everything, and any single widget.
- **Share** a profile or theme, or back up everything in one file.
- **Demo mode**, so you can set it all up with your sim closed.

---

## Performance

Each figure is Clean Air's total share of your CPU:

- **Every widget on:** 0.7–0.9%.
- **Every widget, plus the Pit Wall** full screen on a 4K TV with six widgets: 1.0–1.1%.
- **All of that, plus the Live Feed** at 30 frames a second: 1.2–1.35%, and 120 MB more memory.
  Before 0.20 the Live Feed alone took 2.4% and 350 MB. Higher frame rates cost more.

The **Performance** page shows the widgets and the Live Feed apart, so you can see the cost on
your own PC. Measured on a Ryzen 7 9800X3D with the demo race, as a share of the whole processor
the way Task Manager shows it.

---

## What's new

**0.32: broadcast** *(early testing)*. The Broadcast page: a whole TV-style broadcast in one OBS source, with six templates, 4K output and its own window. Four broadcast widgets, risky drivers on the Relative, weather calls on the radio and corner names on the Track map. [See it](#broadcast)

**0.30: awareness** *(early testing)*. The Radar, blind-spot bars on the Spotter, Faster classes and the Standings strip, plus an LED flag panel look, a fuel-saving line on Fuel and wind on the Track map.

**0.29: Career** *(early testing)*. Every session you drive is saved on your PC: your licences,
iRating and Safety Rating over time, your results and best laps, and a Race events widget.
[See it](#career)

**0.28: pace** *(early testing)*. The Delta trace and Lap time spread widgets, with a key on each
widget's page to reading it.

Every release, and what changed in each, is on the
[releases page](https://github.com/itstimwilson/cleanairhq/releases).

---

## FAQ

**Is it really free?** Yes, and it will stay that way.

**Does it work in VR?** No. The widgets, Pit Wall and Live Feed are for your monitors.

**Can I stream it in OBS?** Yes. Add any widget as a Browser Source from the OBS page in Clean
Air: see [Widgets in OBS](#widgets-in-obs). For a whole broadcast laid out for you, turn on the
[Broadcast](#broadcast) page. For the whole Pit Wall, use a Display Capture: Game
Capture leaves Clean Air out, and a Window Capture of the Pit Wall comes out black.

**The Live Feed looks washed out or too dark.** Check your TV's HDMI range: set the TV and the
graphics driver both to Full, or both to Limited.

**Which sims does it work with?** iRacing, Le Mans Ultimate, Assetto Corsa EVO and Assetto
Corsa Rally. Clean Air finds the one you're running by itself. iRacing has every widget; the
other three are in early testing, and the [roadmap](ROADMAP.md) says what's next.

**Can I run it alongside SimHub or other overlays?** Yes. It only reads telemetry, so it doesn't
get in their way.

**Will it get me in trouble with my sim?** No. It only reads the telemetry each sim shares for
apps like this.

**Does it send anything online?** Two things, and you can turn off both on the **About &
updates** page: the update check when the app starts, and an anonymous usage count. The count
downloads a tiny file from Clean Air's GitHub releases now and then, and GitHub's download count
tells me how many people use it. No ID, no name, nothing about your sessions.

**My track map looks a bit off.** Drive one clean lap: Clean Air checks the built-in map against
your line and switches to yours if they disagree. For an exact map, record a few laps with Alt+L.

**Bug or idea?** [Open an issue](https://github.com/itstimwilson/cleanairhq/issues) or tell me on
Discord and I'll fix it. The log in `%APPDATA%\CleanAir\logs` helps a lot.

---

## Support Clean Air

Clean Air is free and will stay that way. It's built by one person, in my own time: every widget,
every release and every fix. If it helps your racing, a coffee on [Ko-fi](https://ko-fi.com/twilson)
pays for the time that goes into new widgets, new sims and keeping up with every sim.

Not a tipper? Join the [Discord](https://discord.gg/eCnqstVmHq): it's where you get help, ask for
features and vote on what comes next. Tell me what you want in your setup and report what breaks.
That helps just as much.

---

## License

Clean Air is free to use and to share. The source code isn't public.

---

## Credits

- Track map pack: [SIMRacingApps](https://github.com/SIMRacingApps/SIMRacingAppsServer) by Jeffrey Gilliam (Apache License 2.0).
- Country flags: [Flagpedia](https://flagpedia.net) (public domain).
- [YamlDotNet](https://github.com/aaubry/YamlDotNet) (MIT) reads iRacing's session info.
- Full notices are in `THIRD-PARTY-NOTICES.txt`, in every download.

<sub>Clean Air is an independent project. It is not made by, endorsed by or affiliated with
iRacing.com Motorsport Simulations, Motorsport Games, Studio 397 or Kunos Simulazioni. iRacing, Le Mans
Ultimate and Assetto Corsa are trademarks of their owners.</sub>
