<p align="center">
  <img src="docs/images/icon.png" width="112" alt="Clean Air icon">
</p>

<h1 align="center">Clean Air</h1>

<p align="center">
  <b>Every iRacing overlay you need, in one free app.</b>
</p>

<p align="center">
  <a href="https://github.com/itstimwilson/cleanairhq/releases/latest"><img src="https://img.shields.io/github/v/release/itstimwilson/cleanairhq?label=download&style=for-the-badge&color=3b9eff" alt="Download the latest release"></a>
  &nbsp;
  <img src="https://img.shields.io/badge/Windows%2010%20%2F%2011-64--bit-2b2f36?style=for-the-badge" alt="Windows 10 / 11, 64-bit">
  &nbsp;
  <img src="https://img.shields.io/badge/price-free-2b2f36?style=for-the-badge" alt="Free">
  &nbsp;
  <a href="https://ko-fi.com/twilson"><img src="https://img.shields.io/badge/support-Ko--fi-ff5e6c?style=for-the-badge&logo=kofi&logoColor=white" alt="Support Clean Air on Ko-fi"></a>
  &nbsp;
  <a href="https://discord.gg/eCnqstVmHq"><img src="https://img.shields.io/badge/chat-Discord-5865f2?style=for-the-badge&logo=discord&logoColor=white" alt="Join the Clean Air Discord"></a>
</p>

<p align="center">
  <img src="docs/images/hero.png" alt="Clean Air's widgets over a race at Spa: standings, relative, delta, shift lights, track map, fuel, tyres, inputs and more">
</p>

I built Clean Air because no app had everything I wanted, the good widgets were often behind a
subscription, and running two or three overlays at once cost frames. So it's one app, and all
of it is free.

- **18 widgets, nothing locked.** No paid tier, no account, no ads, no trial.
- **Light.** A native Windows app, not a web page in a wrapper. Under 1% of your CPU with every widget on.
- **Read-only.** It only reads iRacing's telemetry and never writes to the sim, your files or your hardware.

Clean Air stays free forever because of the people who chip in. If it helps your racing,
**[support Clean Air on Ko-fi](https://ko-fi.com/twilson)**: it keeps the app free and lets me
keep adding new things.

**Quick start:** [download the latest release](https://github.com/itstimwilson/cleanairhq/releases/latest),
run it, and set iRacing to **borderless or windowed**: overlays can't show over exclusive
fullscreen. Full steps are under [Install](#install).

Questions, setups to share, or an idea for the next widget? **[Join the Clean Air Discord](https://discord.gg/eCnqstVmHq)**.

<p align="center">
  <img src="docs/images/app-tour.gif" alt="A quick look around the Clean Air app: the Relative's settings with a live preview, the track map, the Layout page, the Pit Wall, themes and profiles">
</p>

---

## What's new

In 0.20 the **Live Feed keeps the picture on your graphics card**, so it uses about a tenth of the
CPU it did, and A− / A+ in edit mode change the text inside a widget or Pit Wall tile without
changing its size. In 0.19 you **edit your layout right where it shows**: every widget gets a label with A− / A+ for
text size and ✕ to hide it, drags snap to the other widgets and the screen, an edit bar has Undo,
your profiles and a widgets drawer, and the Pit Wall is arranged on the Pit Wall itself. In 0.18, a **Preview widgets** switch in the sidebar puts every widget you've switched on up on
screen at once, in or out of a race, so you can see your setup without driving out. In 0.17,
**Overcut became Clean Air**: same app, new name and icon, with your settings and layouts carried
over. 0.16 added the Pit Wall and the Live Feed. What changed in every release is on the [releases page](https://github.com/itstimwilson/cleanairhq/releases).

### Pit Wall

<img src="docs/images/pit-wall.png" alt="The Pit Wall in the Broadcast theme: the live iRacing picture, with the relative, track map, traffic and delta flowing around it">

A second window with its own widgets and layout, for a spectator TV, a spare monitor, or a team
screen in the same room. Put it full screen on any display, or in a window you can size and move.
Pick a ready-made layout or make your own: make any widget bigger and the rest flow around it,
and adding or removing a widget keeps your layout. The Pit Wall, and each widget on it, can
show always, from the iRacing app's menus on, in a session, only in the car, or only in races.

### Live Feed

Your iRacing picture in the middle of the Pit Wall, with standings, track map, fuel, tyres and
weather around it. It keeps your screen's shape: fit it whole, fill the tile with no black bars,
or crop it (16:9, 21:9 or any shape) to cut out iRacing's on-screen boxes. It's off until you add
it, runs at 30 frames a second unless you raise it, and pauses whenever nothing can see it.
iRacing needs to run in a window or borderless.

---

## The widgets

Every widget can be moved, resized, scaled from 65% to 200%, and given its own opacity and
show/hide rules.

### Relative
<img src="docs/images/widgets/relative.png" width="420" alt="Relative widget">

The cars around you with the real gap to each. Lapped cars in amber, cars lapping you in blue.
- Pick your columns and drag them into order: position, number, driver, gap, iRating,
  licence, last and best lap, places gained, tyres, pit stops, car maker, country flag.
- PIT and OUT badges, and a countdown for your own tow.
- Friends and teammates tinted; header and footer bars for SoF, laps left, incidents and more.

### Standings
<img src="docs/images/widgets/standings.png" width="620" alt="Standings widget with GT3 and GT4 classes">

The whole field, class by class, with your class first.
- Pin the top 1 to 10, keep yourself in view, and still see each other class's leaders.
- Official order or live order, and different columns for race, qualifying and practice.
- On the grid, before the green flag, the whole field shows in starting order.
- Too narrow? The least important columns step aside instead of being cut off.

### Spotter
<img src="docs/images/options-spotter.png" width="720" alt="Five spotter indicator styles: pill, bar, chevrons, bracket and glow">

Lights up on the side where a car is alongside, from the same signal as iRacing's own spotter.
Amber for one car, red for two-wide. Five styles, with the size, position, colours and fade up to you.

### Fuel
<img src="docs/images/widgets/fuel.png" width="460" alt="Fuel widget with lap history, make-it-last targets and stint plan">

A planner, not just "laps left": use per lap from green laps, what you need to finish, what to
save to make it one more lap, and which lap to pit on and how much to add.

### Track map
<img src="docs/images/options-trackmap.png" width="720" alt="Track map in Circuit, Minimap and Lap bar modes">

The whole circuit, a minimap that follows you, or a lap bar. Corner numbers and the pit lane.
About 400 layouts are built in, so the map is there from the first second; record a few laps
(Alt+L in the car) and Clean Air builds an exact map from your own telemetry.

### Delta, inputs and shift lights

| | |
|---|---|
| <img src="docs/images/widgets/delta.png" width="380" alt="Delta"> | **Delta**: live delta to your best, optimal or session-best lap, with sectors and gaps ahead and behind. |
| <img src="docs/images/widgets/inputs.png" width="380" alt="Inputs"> | **Inputs**: pedal trace, gear, speed, an FFB meter to catch clipping, and steering. |
| <img src="docs/images/options-shiftlights.png" width="380" alt="Shift lights"> | **Shift lights**: the car's own shift points or yours, in the shape and colours you like. |

### Everything else

| | |
|---|---|
| <img src="docs/images/widgets/laptiming.png" width="320" alt="Lap timing"> | **Lap timing** and **lap log**: current, last and best laps, sector splits, every lap of the session. |
| <img src="docs/images/widgets/tires.png" width="320" alt="Tyres"> | **Tyres**: temperatures, pressures and wear per corner. |
| <img src="docs/images/widgets/pit.png" width="320" alt="Pit helper"> | **Pit helper**: the speed limit and your pit service as you come in. |
| <img src="docs/images/widgets/traffic.png" width="320" alt="Traffic"> | **Traffic**: a faster class closing from behind, or a slower one you're about to catch. |
| <img src="docs/images/widgets/session.png" width="320" alt="Session"> | **Session**, **flags**, **weather**, **dash** and **G-force**. |

---

## Make it yours

**17 themes**, each with its own colours, fonts and panel style, and all of it adjustable.
Any widget can wear a different theme from the rest.
League themes add your league's colours and logo to the Relative and Standings.

<img src="docs/images/themes.png" alt="The same relative in all 17 theme presets">

**Pick your columns**, from four to fourteen.

<img src="docs/images/options-tables.png" alt="The relative with four default columns, and with more added">

**Simple to set up.** Every widget is a tile with an on/off switch; click it for its own page
with a live preview.

<img src="docs/images/app-widgets.png" alt="The Clean Air app: widgets as tiles with on/off switches">

**Profiles that switch by themselves.** Make a profile for anything you drive differently and
tick what it's for: a car, a type of car (GT3, GT4, open-wheel, ovals and more), races or
qualifying, a series or a league. The car list is read from your own iRacing install. When
you get in the car, the profile that fits best comes up; everything else uses your default.

<img src="docs/images/app-profiles.png" alt="The Profiles page: the profile on screen and why, every profile with what it comes up for, and the cars, types and sessions for the one selected">

- **Move things your way:** drag widgets on screen (Ctrl+Shift+E), or on the Layout page with snapping.
- **Show only when you want:** only in the car, hide in the garage and replays, or always.
- **Hotkeys** for edit mode, hiding everything, and any single widget.
- **Share** a profile or theme, or back up everything in one file.
- **Demo mode**, so you can set it all up with iRacing closed.

---

## Performance

**Under 1% of your CPU with every widget on.** All 18 widgets measured 0.7–0.9%. Adding the
Pit Wall full screen on a 4K TV with six widgets measured 1.0–1.1%.

**The Live Feed is light too, and off until you add it.** From 0.20 the picture stays on your
graphics card from capture to screen. At 30 frames a second, capturing a 4K test window that
changes every frame, the feed added about 0.2–0.25% CPU and about 120 MB of memory. The old way,
which copied every frame through the CPU, added about 2.4% and 350 MB in the same test. It hasn't
been measured in a live iRacing session yet. Higher frame rates cost more. If your PC can't keep
it on the graphics card, it copies frames the old way by itself. It pauses whenever the Pit Wall is
hidden or covered. The **Performance** page shows the widgets and the
Live Feed apart, so you can see its cost on your own PC.

How it's measured: a Ryzen 7 9800X3D, the app's own demo race supplying the data, a 20-second
warm-up and then a 60-second average, shown as a share of the whole processor the way Task
Manager shows it. Clean Air redraws a widget only when something it shows has changed, and
slow-moving widgets like fuel and tyres at most 5 times a second. Your PC will differ.

---

## Install

1. **[Download the latest release](https://github.com/itstimwilson/cleanairhq/releases/latest)**: `CleanAir-x.y.z.exe`, or the `.zip`.
2. Run it. If Windows shows *"Windows protected your PC"*, click **More info → Run anyway**.
   Releases are not code-signed yet. To check your download is the real one, run
   `Get-FileHash .\CleanAir-x.y.z.exe` in PowerShell and compare it with the `sha256` in
   [latest.json](https://github.com/itstimwilson/cleanairhq/releases/latest/download/latest.json).
3. Click **Install**. It installs for your Windows account only, no admin rights needed.

**Run iRacing in borderless or windowed mode.** Overlays can't show over exclusive fullscreen.

**Updates** are offered in the app with an **Update now** button. Nothing downloads until you
press it, and you're never interrupted on track. Your settings live in `%APPDATA%\CleanAir`,
so updates never touch them.

**Coming from Overcut or iRacing Overlay?** Same app: it was called Overcut up to 0.16 and iRacing Overlay before 0.9. Installing or updating replaces the old install, and your settings, layouts and profiles carry over.

**Uninstall** from Windows Settings → Apps → Installed apps → Clean Air.

---

## Privacy

Clean Air talks to the internet for two things, and you can turn off both on the **About & updates** page:

- **The update check**, when the app starts.
- **An anonymous usage count**, on by default. While Clean Air runs, it downloads a tiny file
  from its own GitHub releases every 10 minutes (a different one while you're on track), plus
  one a day, week and month, and once on install. GitHub counts the downloads, which tells me
  how many people use it and how many are racing right now. Nothing else is sent: no ID, no
  name, nothing about your sessions. Like any download, GitHub sees your IP address; I only
  ever see the totals.

---

## FAQ

**Is it really free?** Yes, and it will stay that way. No paid version, no account, no ads.
Support on [Ko-fi](https://ko-fi.com/twilson) is what keeps it free and pays for the time that
goes into new widgets and features.

**Does it work in VR?** Not yet. Clean Air draws on your desktop monitor. The Pit Wall and
Live Feed are for a screen beside the rig, not the headset.

**Does the Pit Wall replace OBS?** No. It's a screen for the room you're in. To stream it, add
a Display Capture of the screen the Pit Wall is on. A Window Capture won't work: each tile on
the Pit Wall is its own window, so it comes out black. A proper OBS source for the Pit Wall is
on the [roadmap](ROADMAP.md). For overlays over the game, use Display
Capture: OBS's Game Capture doesn't include Clean Air.

**The Live Feed looks washed out or too dark.** Check your TV's HDMI range: set the TV and the
graphics driver both to Full, or both to Limited.

**Does it work with other sims?** iRacing only for now. Le Mans Ultimate is next on the
[roadmap](ROADMAP.md).

**Can I run it alongside SimHub or other overlays?** Yes. Clean Air only reads telemetry, so it
doesn't get in their way. Turn off any widget you'd rather take from another app.

**Will it get me in trouble with iRacing?** No. It only reads the telemetry iRacing publishes
for apps like this, and never sends anything to the sim.

**My track map looks a bit off.** Drive one clean lap: Clean Air checks the built-in map against
your line and switches to yours if they disagree. For an exact map, record a few laps with Alt+L.

**Why can't I see other cars?** There are none in a solo Test Drive. Join a practice or race session.

**What's coming next?** See the [roadmap](ROADMAP.md).

**Bug or idea?** [Open an issue](https://github.com/itstimwilson/cleanairhq/issues) or say so on [Discord](https://discord.gg/eCnqstVmHq). The
log in `%APPDATA%\CleanAir\logs` helps a lot.

---

## Support Clean Air

Clean Air is free, with nothing locked and nothing to buy, and it's going to stay that way.
What keeps it free is support from the people who use it. Every coffee on Ko-fi goes into the
time it takes to build new widgets, add new sims and keep up with iRacing's changes.

<p>
  <a href="https://ko-fi.com/twilson"><img src="https://img.shields.io/badge/support%20Clean%20Air-Ko--fi-ff5e6c?style=for-the-badge&logo=kofi&logoColor=white" alt="Support Clean Air on Ko-fi"></a>
</p>

The **Sponsor** button at the top of this page goes there too, and the app has a
**Support Clean Air** link at the bottom of its sidebar.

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
iRacing.com Motorsport Simulations. iRacing is a trademark of its owner.</sub>
