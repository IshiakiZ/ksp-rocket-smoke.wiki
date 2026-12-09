# Rocket Smoke: the long description

The front page is kept short. This is what it said in full until 2026-10-12, when it was cut down: what the mod
does at length, what is good to know, and what was tried on each system. Nothing was lost in the cutting.

A rocket's smoke as a true volume: it rolls out over the pad at lift-off, climbs after the rocket in a
column, hangs and drifts in the wind, and is lit by the sun and by the flame.

![Smoke coming out of the two ends of the launch pad's trench at lift-off, the column behind a climbing rocket, the trail from afar, and a launch at night](img/rocket-smoke.jpg)

*The second and fourth pictures are with [Engine Flames](https://github.com/IshiakiZ/ksp-engine-flames) installed as well, which
this smoke is made to go with; the other two have the game's own flames.*

For Kerbal Space Program 1.12.x. Needs [Volumetric Explosions](https://github.com/IshiakiZ/ksp-volumetric-explosions) 0.13.0 or
later, whose smoke this is, and [Keystone](https://github.com/IshiakiZ/ksp-keystone) 0.11 or later. Each is a separate download, and this mod does not load without both:
[Volumetric Explosions](https://spacedock.info/mod/4669/Volumetric%20Explosions) and [Keystone](https://spacedock.info/mod/4665/Keystone) on SpaceDock.

**Two ways of drawing it.** On Windows, with the game on Direct3D 11, Volumetric Explosions works the smoke out
as moving air on the graphics card, its simulated air. Since 0.6.0 this mod tells it, nozzle by nozzle, how much
goes through, how fast and what burns, and the air works out the rest, the pad's water and the cloud in damp air
among it. On OpenGL (a Mac, Linux, or Windows started with `-force-glcore`), on a graphics card too slow for
that air, or with "Fire and smoke as simulated air" switched off on Volumetric Explosions' page, that mod draws
the smoke as particles, from this mod's own figures for each fuel, as it did before 0.6.0. Where it can draw no
volume at all, this mod says so in its settings and leaves the game's smoke as it is.

## What it does

* **Smoke that comes out of the flame** (0.2.0). It is made in the jet itself, hot and unseen, and shows as
  it cools, where the flame ends: the column is one with the flame and stays on it as the rocket climbs.
  It is carried on down the jet, stopped by the air, spreads, rises, and is taken by the wind: the same
  simulated air, and the same lit volume, as an explosion's smoke in Volumetric Explosions.
* **Down the trench** (0.2.0). On a launch pad the jet goes down through the grate, and the smoke comes out
  of the trench's two ends, low and fast, and rolls out over the ground on both sides. Where the jet lands
  on open ground the smoke is turned along the ground and rolls up from it on every side, off bare ground
  with the ground's dust in it. With the particles, also: at night the trench's ends glow with the fire
  inside, and off water the jet throws up spray.
* **A trail that stays.** The column stands behind the rocket for as long as the smoke hangs, a
  kilometre and more of it, leaning with the wind.
* **Lit as it lies.** The sun lights one side of it and its own thickness shades the other; at night it
  is lit by the flame it comes from.
* **What burns shows.** A solid booster's smoke is thick, white and stays. A liquid engine's is far less, and
  most of it is the water it burns to: cloud where the air is damp enough, next to nothing where it is dry.
  With the simulated air a kerosene engine's soot shows only high up, where the air is too thin to burn it
  off. With the particles each fuel has a look of its own: kerosene a thin pale streak, the fuels that keep a
  thin dark haze with brown in it, hydrogen, methane and monopropellant next to nothing.

![The same launch with the game's own smoke and with Rocket Smoke](img/rocket-smoke-beside.jpg)

*Each pair is one rocket at one moment of its flight, each picture taken in a scene loaded afresh, with the
camera's exposure held still. "Before" is the game's own smoke and its dust on the ground; the flames in
both are the game's and the Waterfall mod's.*

## Install

Install [Keystone](https://github.com/IshiakiZ/ksp-keystone) and [Volumetric Explosions](https://github.com/IshiakiZ/ksp-volumetric-explosions) first: each is a download
of its own, and its folder goes into your KSP `GameData`. Then copy the `RocketSmoke` folder from this mod's download
into `GameData` beside them.

## Settings

In the Keystone window (the keystone button on the game's toolbar, or Option-K on a Mac, Alt-K elsewhere). With Keystone
0.11.0 the page has a Simple view (the settings most worth knowing) and an Advanced one (every setting): the fine details
marked *Advanced* are in the Advanced view only, and with an older Keystone on the page with the rest. Each as installed
is the smoke as it was before them. With the particles every one does what its line says; the last column says what
each does where Volumetric Explosions' simulated air draws the smoke.

| Setting | Installed as | | With the simulated air |
| --- | --- | --- | --- |
| Rocket smoke | on | off: the smoke the game draws | acts |
| How much | 1 | | acts: in full on the smoke and the soot, half as much on the exhaust's water (2 makes one and a half times the water) |
| From solid boosters *Advanced* | 1 | how much smoke a solid booster makes (thick, white, and it stays), 0 (none) to 3 | acts, as "How much" does |
| From liquid engines *Advanced* | 1 | how much every other rocket engine makes, 0 (none) to 3. The looks named beside it on the page (kerosene's thin pale streak, hydrogen's little white steam, the brown haze of fuels that keep) are the particles' | acts, as "How much" does |
| Cloud in damp air *Advanced* | 1 | how much more of a white cloud the exhaust is where the air is nearly saturated (the weather mod's, through Volumetric Explosions), for the water in it, 0 (none) to 3 | does nothing: the air turns the exhaust's water to cloud itself, by its own dampness |
| How long it hangs | 1 | | acts: how long the air keeps smoke that nothing feeds any more, two minutes as installed |
| Hide the game's own smoke | on | off: both are drawn | acts on each engine's own smoke; the launch pad's own smoke and the game's dust on the ground are hidden by Volumetric Explosions itself while engines run, whatever this says |
| Jets' trails | on | high up, where the air is cold enough, a jet's white trail of ice | acts: drawn as particles |
| How thick jets' trails are *Advanced* | 1 | 0 (none) to 3 | acts: drawn as particles |
| The pad's water deluge | on | the water poured under a rocket lifting off, boiled away by its flame into white billows | acts |
| How much steam off the pad's water *Advanced* | 1 | 0 (the water left out) to 3 | acts: how much water each kilogram of exhaust meets, three kilograms as installed |

How finely the simulated air works the smoke out is on Volumetric Explosions' page in the same window: "How finely the
air is worked out" (auto, lowest, low, medium or high), and "Fire and smoke as simulated air" switches it off; both from
the next flight.

## Good to know

* Rocket engines only, and only where there is air to hold smoke: none in a vacuum. The simulated air makes
  none where the air is under 1 kPa, a hundredth of Kerbin's at sea level (some 26 km up there), and the game's
  own smoke is shown there again; with the particles it is less and shorter-lived as the air thins. Jets, ion
  engines and engines that burn something it does not know keep the smoke they had.
* While its smoke is drawn for an engine, the game's smoke for that engine is hidden, and so is the flat
  haze of dust the game draws on the ground under it. With the simulated air, Volumetric Explosions also
  hides the launch pad's own smoke while engines run.
* Flames are not its business: [Engine Flames](https://github.com/IshiakiZ/ksp-engine-flames) does for those what this does
  for smoke, and the two are made to be used together.
* At night it is lit by the flame. With the particles, since Volumetric Explosions 0.5.0, also by the lamps
  round about (the floodlights, the pad's own lights, buildings' lamps).
* What it costs with the simulated air (an NVIDIA RTX 4080 SUPER at 1280 by 720; not measured at 1440p):
  standing on the pad with no engine lit, nothing; a Kerbal X's first 100 s off the pad at 128 frames a second on
  average at `lowest`, 109 at `low`, 74 at `medium` and 39 to 45 at `high`, against 152 with no smoke at all; the
  graphics memory the launch took, 0.37, 0.54, 1.7 and 3.3 to 3.7 GB. It is the graphics card's work. Volumetric Explosions' "auto" level times the card when the game starts
  and takes the finest level it is fast enough for, and no finer than its memory allows: no finer than medium
  under 9 GB of graphics memory, than low under 5 GB.
* With the particles, what it costs grows with the resolution and with how much of the screen the smoke fills, since every pixel it covers
  is traced through the cloud: at 1440p, or with the camera inside the cloud, it costs far more than below
  ([a player's measurements](https://github.com/IshiakiZ/ksp-rocket-smoke/issues/1)). Where it was first measured: a
  Kerbal X (seven engines) left the pad at 39 frames a
  second without it and at 38 with it, and climbed at 45 and at 43; with Engine Flames as well, 39 and 46
  (one flight each way, on an Apple M5 Pro at 1280 by 720, with Scatterer, EVE, TUFX, Waterfall and
  Natural Light). A solid booster's smoke is several times a liquid engine's, and was not measured.
* Made on 2026-10-09 and looked at in pictures and frame by frame: lift-off and climb by day and by
  night, with solid boosters and with liquid engines. The simulated air's smoke was built and measured against
  photographs and films of real launches, and tried in the game on Windows.
* 0.6.0 was made and tried on Windows 11 with Direct3D 11. The first versions were made on a Mac, and tried
  there up to 0.3.0 (see below).

## Where it works

| System | |
| --- | --- |
| Mac | Made and tried here up to 0.3.0 (KSP 1.12.5, OpenGL). On OpenGL the smoke is Volumetric Explosions' particles, as before 0.6.0: untried with 0.6.0. |
| Windows | **0.6.0:** made and tried on Windows 11 with Direct3D 11, with Volumetric Explosions 0.13's simulated air, on one computer (an NVIDIA RTX 4080 SUPER at 1280 by 720). Not tried on a laptop or any other card. Before that: tried on Windows 11 (KSP 1.12.5, Direct3D 11), with Volumetric Explosions' shaders built for Direct3D: Kerbal X's lift-off and climb, its trail drawn as the explosions' smoke, and the page saying "No engine is running where there is air to hold smoke" once it had left the air. Then at night: the steam and smoke round the pad lit warm by the engines (Natural Light) and by the floodlights, 72 frames a second at lift-off; and solid boosters at night (Kerbal 1-5's two Hammers): their smoke thrown out across the pad at ignition, lit by the floodlights and the flames, then a thick trail glowing near the nozzles. Again on 2026-10-11, by day, with Volumetric Explosions 0.6.3's reworked smoke (its shaders built for Direct3D again that day): Kerbal X filmed from 75 m: smoke out of both ends of the pad's trench from ignition on, rolling out over the ground, a dark column standing behind the rocket and thinning over a quarter of a minute, its shadow on the grass; Kerbal 1-5's two solid boosters: pale smoke pouring out of the trench's ends and rolling out wide on both sides, a dark column above. Both as on OpenGL on the same computer, and the first again with TUFX taken out. With Natural Weather's clouds in the sky the far clouds were at first drawn over the smoke (Direct3D draws the whole scene with one camera): mended in Natural Weather that day, and then seen right. |
| Linux | **Never run.** On OpenGL it would draw the particles, with the same OpenGL shader as the Mac. |

More: [how it works](How-it-works).
