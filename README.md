<p align="center">
  <img src="docs/images/icon.png" width="112" alt="Overcut icon">
</p>

<h1 align="center">Overcut</h1>

<p align="center">
  <b>Every iRacing overlay you actually use. Free, all of it.<br>
  About half a percent of your CPU with all 18 widgets on.</b>
</p>

<p align="center">
  <a href="https://github.com/itstimwilson/overcut-releases/releases/latest"><img src="https://img.shields.io/github/v/release/itstimwilson/overcut-releases?label=download&style=for-the-badge&color=e8a33d" alt="Download the latest release"></a>
  &nbsp;
  <img src="https://img.shields.io/badge/Windows%2010%20%2F%2011-64--bit-2b2f36?style=for-the-badge" alt="Windows 10 / 11, 64-bit">
  &nbsp;
  <img src="https://img.shields.io/badge/price-free-2b2f36?style=for-the-badge" alt="Free">
</p>

<p align="center">
  <a href="#why-overcut">Why Overcut</a> ·
  <a href="#the-widgets">The widgets</a> ·
  <a href="#make-it-yours">Make it yours</a> ·
  <a href="#performance">Performance</a> ·
  <a href="#install">Install</a> ·
  <a href="#faq">FAQ</a>
</p>

<p align="center">
  <img src="docs/images/hero.png" alt="Overcut's widgets over a race at Spa: standings, relative, delta, shift lights, track map, fuel, tyres, inputs and more">
</p>
<p align="center"><sub>All 18 widgets, drawn by the app itself from its built-in demo race. No iRacing footage is used on this page.</sub></p>

---

## Why Overcut

I built Overcut because I couldn't find the overlay I wanted.

**No app had everything.** One had a great relative but no fuel planner. Another had the
track map, but the spotter bars were an afterthought. So you end up running two or three
apps at once, each with its own settings, its own tray icon and its own idea of where things
go on your screen.

**And when an app did have it all, the good parts cost extra.** Track maps, input traces,
delta bars: the widgets you want most are the ones that tend to sit behind a monthly
subscription.

**Overlays also cost frames.** An overlay runs the whole time you're racing, right next to
the sim, on the same processor. Every bit of CPU it takes is CPU iRacing doesn't get. I
wanted an overlay you can't feel.

So Overcut is one app with every widget, and all of it is free:

- **18 widgets** in one app: relative, standings, delta, inputs, fuel, flags, track map,
  spotter, lap timing, session, tyres, shift lights, pit helper, traffic, dash, G-force,
  weather and lap log.
- **Nothing is locked.** There is no paid tier, no account, no login and no trial.
- **Light on your PC.** It's a native Windows app, not a web page in a wrapper. Widgets
  redraw only when a number they show actually changes. With all 18 widgets on, it measured
  **0.50% of the CPU** ([how it's measured](#performance)).
- **Read-only.** Overcut only reads iRacing's telemetry. It never writes to the sim, your
  files or your hardware, and the only thing it asks the internet for is the update check,
  which you can turn off.

---

## The widgets

The core four that most drivers keep on screen are first: the **relative**, the
**standings**, **fuel** and the **spotter**. Everything below is a real render from the app.
Every widget can be moved, resized, scaled from 65% to 200%, and given its own opacity,
background and show/hide rules.

### Relative
<img src="docs/images/widgets/relative.png" width="420" alt="Relative widget">

The cars around you on track with the real gap to each one. Cars a lap down show in amber,
cars lapping you in blue, and a class stripe shows who's who in multiclass.

- Choose how many cars ahead and behind. The box keeps the same height all race, so it
  never jumps.
- Columns you pick and **drag into order**: position, class position, number, driver,
  gap, iRating, licence chip, last lap, best lap, places gained, tyre compound,
  pit badge, last stop, car maker, country flag and estimated iRating change.
- Driver names as Full, F. Last, Last or 3-letter. iRating shown as 2.3k, 2k or 2345. Gap
  decimals of your choice. Pit cars shown, dimmed or hidden.
- **PIT** badges flash as a car turns in, **OUT** shows for 10 s after a car rejoins, and
  **TOW** counts down your own tow.
- Friends and teammates are tinted. Header and footer bars can each show up to four
  items: SoF, laps or time left, incidents, track temperature and more.

### Standings
<img src="docs/images/widgets/standings.png" width="620" alt="Standings widget with GT3 and GT4 classes">

The whole field, class by class, with your class first.

- **Pin the top 1 to 10** leaders, keep yourself in view with a window of cars around
  you, and still see each other class's leaders. A thin line marks skipped places.
- Official order, or **Live order** that re-sorts by distance every moment.
- Different column sets for race, qualifying and practice.
- If the box gets too narrow, the least important columns step aside instead of being cut
  off. If it gets too short, it gives way gracefully.
- The class's fastest lap shows in purple and your personal best in green, with an
  optional ◆ mark so it never depends on colour alone.

### Spotter (left / right)
<img src="docs/images/options-spotter.png" width="720" alt="Five spotter indicator shapes: pill, bar, chevrons, bracket and glow">

Lights up on the side where a car is alongside you, using the same signal iRacing's own
spotter uses. Amber means one car, red means two-wide.

- Five shapes: **pill, bar, chevrons, bracket, glow**.
- Set the indicator's width, length, vertical position and inset, its colours for one car
  and two-wide, its fade time, and what it shows when the side is clear.
- In Overlap mode, the lit part sits where the other car actually is.

### Fuel
<img src="docs/images/widgets/fuel.png" width="460" alt="Fuel widget with lap history, make-it-last targets and stint plan">

Not just "laps left". A planner.

- Fuel per lap, averaged over the last 3, 5 or 10 laps or the whole stint, from green laps
  only.
- **To finish**: what you have spare, or exactly how much you're short.
- **Lap history**: this stint's use lap by lap against the average.
- **Make it last**: the per-lap use that stretches the tank one, two or three more laps, or
  to the flag, and how much saving that means.
- **Stint plan**: which lap to pit on and how much to add, all the way to the finish.
  Timed races use your median recent lap, not your best.
- Pick only the sections you want, and the box resizes to fit. Litres or gallons, with a
  safety margin you set.

### Track map
<img src="docs/images/options-trackmap.png" width="720" alt="Track map in Circuit, Minimap and Lap bar modes">

- Three modes: the **whole circuit**, a **minimap** that zooms around you heading-up, or a
  **lap bar** with every car on one line.
- Corner numbers, the pit lane with the cars on it, the position or car number in each
  dot, and rings around class leaders, friends and teammates.
- **A map from the first second.** A built-in pack of about 400 iRacing layouts draws the
  map as you join. Overcut checks it against your first clean lap and switches to your
  own line if they disagree.
- **Exact maps from your own laps.** If you record telemetry in iRacing (Alt+L), Overcut
  builds the map from the GPS in those files.

### Delta
<img src="docs/images/widgets/delta.png" width="440" alt="Delta bar with sector chips and gap bars">

Live delta against your best, optimal or session-best lap. An optional sector bar with
S1/S2/S3 chips, and gap bars to the car ahead and behind. The widget drops the extra rows by
itself when you make it shorter.

### Inputs
<img src="docs/images/widgets/inputs.png" width="500" alt="Input trace with throttle, brake, gear, speed, FFB and steering">

Throttle, brake and clutch trace (3, 5, 8 or 10 seconds), pedal bars, gear and speed, an FFB meter
to catch clipping, a steering angle bar, an RPM LED strip and engine warning chips. Each part
can be switched on or off.

### Shift lights
<img src="docs/images/options-shiftlights.png" width="640" alt="Shift lights: round, square and bar styles">

Uses the car's own shift points from the sim, or your own percentages. Set the number of
lights, the shape (round, square, bar), the colour set, and whether they fill from the left,
the sides or the centre. Flash at the shift point and at the limiter, in colours and at a
speed you choose.

### Everything else

| | |
|---|---|
| <img src="docs/images/widgets/laptiming.png" width="360" alt="Lap timing"> | **Lap timing**: the current lap running, last and best, live sector splits and their deltas. |
| <img src="docs/images/widgets/laplog.png" width="360" alt="Lap log"> | **Lap log**: every lap of the session with its delta to your best, fuel used and PB / IN / OUT tags. |
| <img src="docs/images/widgets/tires.png" width="360" alt="Tyres"> | **Tyres**: temperatures, pressures and wear per corner, inner/outer zones, and laps on the set. |
| <img src="docs/images/widgets/pit.png" width="360" alt="Pit helper"> | **Pit helper**: appears as you approach pit entry. Shows the limiter, the speed limit against your speed, and the service you've asked for. |
| <img src="docs/images/widgets/traffic.png" width="360" alt="Traffic"> | **Traffic**: warns you of a faster class closing from behind, or a slower class you're about to catch, with a closing bar. |
| <img src="docs/images/widgets/flags.png" width="360" alt="Flags"> | **Flags**: the flag that's out, big and clear. |
| <img src="docs/images/widgets/session.png" width="360" alt="Session info"> | **Session**: track, session, time and laps left, position, incidents, temperatures and SoF, in the fields you pick. |
| <img src="docs/images/widgets/dash.png" width="360" alt="Dash"> | **Dash**: a big gear plus the readings you choose. The gear turns your accent colour at the shift point. |
| <img src="docs/images/widgets/weather.png" width="360" alt="Weather"> | **Weather**: air and track temperature, surface, rain, and wind with a compass relative to your car. |
| <img src="docs/images/widgets/gforce.png" width="180" alt="G-force"> | **G-force**: a G-ball with a trail and peak marks, at a scale you set. |

---

## Make it yours

### 15 themes, then make them your own
<img src="docs/images/themes.png" alt="The same relative in all 15 theme presets">

**Overcut** (the default), **Apex**, **Pit Wall**, **Ice**, Classic, Dark Glass, Carbon
Minimal, High Contrast, Broadcast, Stealth, Spotlight, Neon, Digital HUD, **Colour-blind
safe** (Okabe-Ito colours and shape marks), **Night** (dim and warm for a dark room) and
**VR Legible**. From any preset you can choose glass or flat panels, lines, zebra or plain
rows, and how your own row stands out, then change the accent colour, corner radius, font
scale, panel opacity and label style. A short flash when a car gains or loses a place, and a
small pop for a new lap time or flag; nothing moves the rest of the time, and you can switch
it off.

### Columns: four or fourteen
<img src="docs/images/options-tables.png" alt="The relative with four default columns, and with flags, car maker, licence, iRating and last lap added">

### An app that's easy to find your way around
<img src="docs/images/app-widgets.png" alt="The Overcut app: a sidebar of pages and the widgets as tiles grouped by Race, Timing, Awareness and Car, each with an on/off switch">

Every widget is a tile with an on/off switch, grouped by what it's for. Click one to open its
own page: display, content, when it shows, and where it sits, each in its own card, with the
widget drawn live beside them.

<img src="docs/images/app-widget-page.png" alt="The Relative widget's page: display and content settings with a live preview of the widget">

### Set it up once, and it follows you
- **Layout page**: your whole screen in miniature, with every widget drawn live. Drag to
  move, drag a corner to resize, and snap to screen and widget edges. Or press
  **Ctrl+Shift+E** to drag the real widgets on your desktop.
- **Live preview**: change an option and see the widget change with it, right beside the setting.
- **One universal layout, plus car layouts**: give a car its own layout and it comes up
  whenever you drive that car.
- **Automatic profiles**: pick a saved profile by session type, category (sports car,
  formula, oval, dirt), series or league, and it switches by itself.
- **Show and hide rules**: only in the car, any session, or always; hide in the garage,
  in replays, when watching another car, or show on pit road only. Set them app-wide or
  per widget.
- **Hotkeys**: edit mode, hide all, next profile, and an on/off key for any widget. Map a
  wheel button to a spare key such as F13 and bind that.
- **Import and export**: share a layout, or back up everything in one file.
- **Demo mode**: with iRacing closed, a simulated race keeps every widget alive, so you
  can set things up away from the track.
- **Stale-data dimming**: if iRacing stops sending data, the widgets dim, so you never race
  on a frozen number.

---

## Performance

<img src="docs/images/cpu.png" alt="CPU use: 0.10% with no widgets, 0.52% with 4 widgets, 0.50% with all 18">

Overcut runs at the sim's 60 Hz and redraws a widget only when something it shows has
changed. Slow-moving widgets like fuel and tyres redraw at most 5 times a second. There's no
browser engine underneath: it's a native .NET / WPF app.

**How these numbers were measured:** version 0.7.0, a Ryzen 7 9800X3D (8 cores, 16 threads),
iRacing not running (the app's demo race supplies the data), a 20-second warm-up and then a
60-second average, with the app window closed to the tray. Shown as a share of the whole
processor, the same way Task Manager shows it. Runs vary by about ±0.1%. Your numbers will
depend on your PC. You can check them yourself: the **Performance** page in the app shows its
own live CPU and memory use.

---

## Install

1. **[Download the latest release](https://github.com/itstimwilson/overcut-releases/releases/latest)**:
   `Overcut-x.y.z.exe`, or the `.zip` if you prefer.
2. Run it. If Windows shows *"Windows protected your PC"*, click **More info → Run
   anyway**. Releases are not code-signed yet.
3. Choose **Install**. It installs for your Windows account only, with no admin rights
   needed, and adds a Start menu entry. Or choose *Run without installing* to just try it.

**Run iRacing in borderless or windowed mode.** Overlays draw on top of your desktop, so
they can't show over exclusive fullscreen.

**Updates**: Overcut checks for a new version when it starts. When there's one, a bar in the
app offers **Update now**. Nothing downloads until you press it, and you're never interrupted
on track. Your layouts and settings live in `%APPDATA%\Overcut`, so updates never touch them.

**Coming from iRacing Overlay?** It's the same app, renamed in 0.9. Your settings, layouts
and profiles are copied across the first time Overcut starts.

**Uninstall**: Windows Settings → Apps → Installed apps → Overcut. You'll be asked whether to
keep your settings.

---

## FAQ

**Is it really free? What's the catch?**
No catch. There's no paid version, no account and no ads. It's an app I built for my own
racing and I'm sharing it.

**Does it work in VR?**
Overcut draws on your desktop monitor. It has no VR mode of its own yet.

**Will it get me in trouble with iRacing?**
Overcut only reads the telemetry iRacing publishes for apps like this. It never sends
anything to the sim.

**My track map looks a bit off.**
Drive one clean lap: Overcut compares the built-in map with your line and switches to yours
if they disagree. For exact maps, record a few laps with Alt+L in the car.

**Why can't I see other cars?**
There are no other cars in a solo Test Drive. Join a practice or race session.

**I found a bug / I want a feature.**
Please [open an issue](https://github.com/itstimwilson/overcut-releases/issues). The log in
`%APPDATA%\Overcut\logs` helps a lot with bugs.

---

## Credits

- Track map pack: from [SIMRacingApps](https://github.com/SIMRacingApps/SIMRacingAppsServer)
  by Jeffrey Gilliam, under the Apache License 2.0.
- Country flags: [Flagpedia](https://flagpedia.net), public domain.
- [YamlDotNet](https://github.com/aaubry/YamlDotNet) (MIT) reads iRacing's session info.
- Full notices are in `THIRD-PARTY-NOTICES.txt`, included with every download.

<sub>Overcut is an independent project. It is not made by, endorsed by or affiliated with
iRacing.com Motorsport Simulations. iRacing is a trademark of its owner.</sub>
