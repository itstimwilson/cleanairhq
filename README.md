> [!WARNING]
> **Clean Air is in beta until 1.0.** Things can break, and fixes come often: the app updates itself,
> so you get them as soon as they're out. If something breaks, tell me on the
> [Discord](https://discord.gg/eCnqstVmHq) and I'll fix it.

> [!NOTE]
> **I'm one developer, building Clean Air in my free time for the sim racing community.** It's free
> and always will be. If it adds something to your racing, any support on
> **[Ko-fi](https://ko-fi.com/twilson)** is appreciated dearly.

<p align="center">
  <img src="docs/images/banner.png" alt="Clean Air: every iRacing overlay you need, in one free app. 18 widgets, Pit Wall, Windows">
</p>

<p align="center">
  <a href="https://github.com/itstimwilson/cleanairhq/releases/latest"><img src="https://img.shields.io/github/v/release/itstimwilson/cleanairhq?label=download&style=for-the-badge&color=3b9eff" alt="Download the latest release"></a>
  &nbsp;
  <img src="https://img.shields.io/badge/Windows%2010%20%2F%2011-64--bit-2b2f36?style=for-the-badge" alt="Windows 10 / 11, 64-bit">
  &nbsp;
  <img src="https://img.shields.io/badge/status-beta-ffc82e?style=for-the-badge" alt="In beta until 1.0">
  &nbsp;
  <img src="https://img.shields.io/badge/price-free-2b2f36?style=for-the-badge" alt="Free">
  &nbsp;
  <a href="https://ko-fi.com/twilson"><img src="https://img.shields.io/badge/support-Ko--fi-ff5e6c?style=for-the-badge&logo=kofi&logoColor=white" alt="Support Clean Air on Ko-fi"></a>
  &nbsp;
  <a href="https://discord.gg/eCnqstVmHq"><img src="https://img.shields.io/badge/chat-Discord-5865f2?style=for-the-badge&logo=discord&logoColor=white" alt="Join the Clean Air Discord"></a>
</p>

<p align="center">
  <img src="docs/images/hero.png" alt="Clean Air on a qualifying lap at Road Atlanta: standings by class, the relative, the delta bar, lap timing and inputs over iRacing">
</p>

I built Clean Air because no app had everything I wanted, the good widgets were often behind a
subscription, and running several overlays cost frames. So it's one app, and all of it is free.
It's a one-person project: I build it on my own, and it grows with what I want in my own rig and
the best ideas from the people who race with it.

- **18 widgets, nothing locked.** No paid tier, no account, no ads.
- **Light.** A native Windows app, under 1% of your CPU with every widget on.
- **Read-only.** It reads iRacing's telemetry and never writes to the sim, your files or your hardware.

**Quick start:** [download the latest release](https://github.com/itstimwilson/cleanairhq/releases/latest),
run it, and set iRacing to **borderless or windowed** (overlays can't show over exclusive
fullscreen). Questions or ideas? **[Join the Discord](https://discord.gg/eCnqstVmHq)**: it's
where new features get picked, and where you talk to me directly.

<p align="center">
  <img src="docs/images/app-tour.gif" alt="A quick look around the Clean Air app: the widgets, the Relative, Standings and Track Map settings with live previews, the Layout page, the Pit Wall, themes and profiles">
</p>

---

## What's new

- **0.25: every widget in OBS.** Add any widget to OBS as a Browser Source, with a transparent
  background, looking exactly as it does over the game. Keep a widget on stream only if you
  like, and change it in Clean Air: OBS follows within a second. [How it works](#widgets-in-obs)
- **0.24: the Lap Map (early testing).** Your lap drawn where you drove it on the Pit Wall:
  throttle, brake, ABS and slides, fresh every lap. Close up it turns with the car and marks
  every corner with your braking point, your slowest speed and gear, and where you got back on
  the throttle. [See it](#lap-map)
- **0.21:** you save your changes: a bar across the top shows what's unsaved, with Save, Save as
  new profile and Discard. The Pit Wall and the overlays are separate, each with its own widgets
  and settings. Gaps on the Relative and the Delta bar use iRacing's own timing.
- **0.20:** the Live Feed keeps the picture on your graphics card and uses a tenth of the
  CPU it did. A− / A+ in edit mode change a widget's text size, not its box.

Every release is on the [releases page](https://github.com/itstimwilson/cleanairhq/releases).

### Widgets in OBS

<img src="docs/images/obs.png" alt="The OBS page in Clean Air: browser sources switched on, sharpness, frames a second, and every widget's address with its size and a Copy button">

Switch on **OBS** in Clean Air and every widget gets its own address on your PC. In OBS, add a
**Browser Source**, paste the address and set the size shown next to it. The widget keeps its
own settings, size and theme, and its background stays transparent. It's drawn only while OBS
shows it and only when what it shows changes, up to 60 frames a second, and **2× sharpness**
keeps text crisp on a 1440p or 4K stream. A widget doesn't have to be on your screen to be on
stream.

### Lap Map

<img src="docs/images/lap-map.png" width="520" alt="The Lap Map close up at Spa's Bruxelles: the path in red, amber and green on the track, a red brake line, the slowest point at 69 km/h in 2nd, a green throttle line and blue ABS stripes">

A Pit Wall widget, in early testing: the lap you're driving, drawn where you drove it. Green on
throttle, red on brake, amber with both, blue where ABS worked and violet where the car slid.
Zoomed out it shows the whole track. Close up it turns with the car, and at each corner shows
where you braked and how fast you were going, your slowest point with speed and gear, and where
you got back on the throttle. iRacing only.

### Pit Wall

<img src="docs/images/pit-wall.png" alt="The Pit Wall on a 4K TV during qualifying at Road Atlanta: the live iRacing picture with standings, track map, weather, fuel, tyres and the lap log around it">

A second window with its own widgets, layout and settings, for a spectator TV, a spare monitor
or a team screen. It's set up on its own page and never changes the overlays over your game.
Full screen on any display, or in a window. Pick a ready-made layout or make your own: make
any widget bigger and the rest flow around it. It can show always, in a session, only in
the car, or only in races.

### Live Feed

Your iRacing picture in the middle of the Pit Wall, with your widgets around it. Fit it whole,
fill the tile, or crop it to any shape to cut out iRacing's on-screen boxes. It's off until you
add it, runs at 30 frames a second unless you raise it, and pauses whenever nothing can see it.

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
- When it gets narrow, the least important columns drop out first.

### Spotter
<img src="docs/images/options-spotter.png" width="720" alt="Five spotter indicator styles: pill, bar, chevrons, bracket and glow">

Lights up on the side where a car is alongside, from the same signal as iRacing's own spotter.
Amber for one car, red for two-wide. Five styles, with the size, position, colours and fade up to you.

### Fuel
<img src="docs/images/widgets/fuel.png" width="460" alt="Fuel widget with lap history, make-it-last targets and stint plan">

Plans your stint: use per lap from green laps, what you need to finish, what to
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
- **Demo mode**, so you can set it all up with iRacing closed.

---

## Performance

- **Every widget on:** 0.7–0.9% of your CPU.
- **Plus the Pit Wall** full screen on a 4K TV with six widgets: 1.0–1.1%.
- **Plus the Live Feed** at 30 frames a second: 0.2–0.25% more and 120 MB of memory, down
  from 2.4% and 350 MB before 0.20. Higher frame rates cost more.

The **Performance** page shows the widgets and the Live Feed apart, so you can see the cost on
your own PC. Measured on a Ryzen 7 9800X3D with the demo race, as a share of the whole processor
the way Task Manager shows it.

---

## Install

1. **[Download the latest release](https://github.com/itstimwilson/cleanairhq/releases/latest)**: `CleanAir-x.y.z.exe`, or the `.zip`.
2. Run it. If Windows shows *"Windows protected your PC"*, click **More info → Run anyway**.
   Releases aren't code-signed. To check your download is the real one, run
   `Get-FileHash .\CleanAir-x.y.z.exe` in PowerShell and compare it with the `sha256` in
   [latest.json](https://github.com/itstimwilson/cleanairhq/releases/latest/download/latest.json).
3. Click **Install**. It installs for your Windows account only, no admin rights needed.

**Run iRacing in borderless or windowed mode.** Overlays can't show over exclusive fullscreen.

**Updates** are offered in the app with an **Update now** button, never while you're on track.
Your settings in `%APPDATA%\CleanAir` are never touched.

**Coming from Overcut or iRacing Overlay?** Same app, renamed. Installing replaces the old one and
keeps your settings, layouts and profiles.

**Uninstall** from Windows Settings → Apps → Installed apps → Clean Air.

---

## Privacy

Clean Air goes online for two things, and you can turn off both on the **About & updates** page:

- **The update check**, when the app starts.
- **An anonymous usage count**, on by default. Now and then it downloads a tiny file from its own
  GitHub releases, and GitHub's download count tells me how many people use it. No ID, no name,
  nothing about your sessions. GitHub sees your IP address like any download; I only see totals.

---

## FAQ

**Is it really free?** Yes, and it will stay that way. Clean Air is built by one person, and
[Ko-fi](https://ko-fi.com/twilson) support is what keeps it free.

**Who makes it?** Just me, Tim. I race with it, add what I want in my own setup, and build the
best suggestions from the [Discord](https://discord.gg/eCnqstVmHq).

**Does it work in VR?** No. The widgets, Pit Wall and Live Feed are for your monitors.

**Can I stream it in OBS?** Yes. Add any widget as a Browser Source from the OBS page in Clean
Air: see [Widgets in OBS](#widgets-in-obs). For the whole Pit Wall, use a Display Capture: Game
Capture leaves Clean Air out, and a Window Capture of the Pit Wall comes out black.

**The Live Feed looks washed out or too dark.** Check your TV's HDMI range: set the TV and the
graphics driver both to Full, or both to Limited.

**Does it work with other sims?** iRacing only. Le Mans Ultimate is next on the
[roadmap](ROADMAP.md).

**Can I run it alongside SimHub or other overlays?** Yes. It only reads telemetry, so it doesn't
get in their way.

**Will it get me in trouble with iRacing?** No. It only reads the telemetry iRacing publishes
for apps like this.

**My track map looks a bit off.** Drive one clean lap: Clean Air checks the built-in map against
your line and switches to yours if they disagree. For an exact map, record a few laps with Alt+L.

**Why can't I see other cars?** There are none in a solo Test Drive. Join a practice or race session.

**What's coming next?** See the [roadmap](ROADMAP.md).

**Bug or idea?** [Open an issue](https://github.com/itstimwilson/cleanairhq/issues) or say so on [Discord](https://discord.gg/eCnqstVmHq). The
log in `%APPDATA%\CleanAir\logs` helps a lot.

---

## Support Clean Air

Clean Air is free and will stay that way. It's built by one person, in my own time: every widget,
every release and every fix. If it helps your racing, a coffee on Ko-fi pays for the time that goes
into new widgets, new sims and keeping up with iRacing.

Not a tipper? Join the [Discord](https://discord.gg/eCnqstVmHq). Tell me what you want in your
setup, report what breaks, and help pick what comes next. That helps just as much.

<p>
  <a href="https://ko-fi.com/twilson"><img src="https://img.shields.io/badge/support%20Clean%20Air-Ko--fi-ff5e6c?style=for-the-badge&logo=kofi&logoColor=white" alt="Support Clean Air on Ko-fi"></a>
  &nbsp;
  <a href="https://discord.gg/eCnqstVmHq"><img src="https://img.shields.io/badge/join%20the-Discord-5865f2?style=for-the-badge&logo=discord&logoColor=white" alt="Join the Clean Air Discord"></a>
</p>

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
