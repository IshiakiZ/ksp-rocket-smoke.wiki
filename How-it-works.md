# How it works

## It is the explosions' smoke

[Volumetric Explosions](https://github.com/IshiakiZ/ksp-volumetric-explosions) already has smoke that is
somewhere, and since its version 0.4.0 it takes smoke from other mods too. This mod is the one that says where
the rocket engines are and what each is putting out; everything the smoke then does is done there. Since its
version 0.13.0 that mod draws smoke in one of two ways:

* **The simulated air**, on Windows with the game on Direct3D 11: the air itself worked out as a fluid on the
  graphics card, in windows of cells that stand where something happens or go along with a rocket, lit by the
  sun and by its own fires. How finely is that mod's setting "How finely the air is worked out": lowest (24 cells
  of 5 m each way), low (32 of 3.5 m), medium (48 of 2.5 m), high (64 of 2 m), or auto, which times the graphics
  card when the game starts and takes the finest level it is fast enough for, and no finer than its memory allows.
* **The particles**, everywhere else: on OpenGL (a Mac, Linux, or Windows started with `-force-glcore`), on a card
  too slow for any level of the air, or with "Fire and smoke as simulated air" switched off. Puffs in a patch of
  simulated air, with wind, eddies, the ground as it really lies, buildings and ships to go round, put on a grid
  and drawn as one volume that the sun's light is followed through. Every version of this mod before 0.6.0 was
  drawn so.

That mod's page [engines' smoke and flames](https://github.com/IshiakiZ/ksp-volumetric-explosions/wiki/Engines-smoke-and-flames)
has more; what follows is the short form.

## What an engine puts into the air

**To the simulated air** (since 0.6.0), each nozzle says every frame where its mouth is, which way it points, how
the ship is moving, how many kilograms a second go through it (the engine's thrust over the speed of its exhaust,
shared among its nozzles as its thrust is), how fast the exhaust leaves, and what burns. The air takes the jet into
its cells where the jet is slow and wide enough for them, and works out the rest from what each fuel burns to, in
grams for every kilogram of exhaust:

| What burns | White smoke | Soot | Water |
| --- | --- | --- | --- |
| solid fuel | 300 (alumina) | next to none | 90 |
| kerosene | none | next to none low down, up to 12 in thin air | 300 |
| methane | none | next to none low down, up to 0.6 in thin air | 450 |
| the fuels that keep | none | next to none low down, up to 0.2 in thin air | 330 |
| hydrogen, monopropellant | none | none | 900 |
| fuel heated by a reactor | none | | |

The flame burns off a kerosene engine's soot in thick air and not in thin: next to none of it is left below a
few kilometres, half of it where the pressure is a fifth of Kerbin's at sea level, nearly all of it higher up. The
water is vapour, not seen until it turns to cloud (see water in the air). "How much" and the sliders for solid
boosters and liquid engines change the white smoke and the soot in full and the water half as much. While the
craft being flown stands on the ground, its unlit engines are said too, with nothing going through them, so that
the air about it is made ready before the lift-off, not at it.

**To the particles**, one source for each rocket engine: the middle of its nozzles' mouths, as wide as all of
them together, measured from the engine's own model. Every frame it says where that is, which way the jet goes,
how the ship is moving, how hard the engine is running, and what its smoke is like:

| What burns | How much smoke | How light | Hangs, in thick still air |
| --- | --- | --- | --- |
| solid fuel | 1 | white, a little grey in it | 16 s |
| kerosene | 0.13 | pale grey | 9 s |
| hydrogen | 0.01 | white (it is steam) | 5 s |
| methane | 0.02 | pale grey | 5 s |
| the fuels that keep | 0.05 | a dark haze with brown in it | 6 s |
| monopropellant | 0.02 | white | 3 s |
| fuel heated by a reactor | none | | |

In damp air, and high up where the air is cold enough to freeze it, more of it is the exhaust's water, as cloud
or as ice: by how much water each fuel burns to (kerosene's as much as 0.24 of a solid booster's smoke, hydrogen's
0.13, methane's 0.12, the fuels that keep 0.14, monopropellant's 0.06), and more the damper or colder the air.

Which fuel each of the game's engines is taken as burning is the same choice the
[Engine Flames](https://github.com/IshiakiZ/ksp-engine-flames) mod makes, and the same config changes it
for both.

With the particles, since 0.2.0 (with Volumetric Explosions 0.5.0) each engine also says what ship it is on, and
the smoke is made in the jet itself, at the nozzle, in the patch of air that goes along with the ship and holds its
flames: hot, so that it shows nothing while it is in the flame, and coming to show as it cools, over the
flame's second half. So the column turns out of the flame where the flame dies and stays on it as the
rocket climbs. Since Volumetric Explosions 0.6.1 it is the air's from the first: it goes back past the
rocket at the rocket's own speed, widening by how far it has gone, and about one and a half flame lengths
back it gives way to the trail laid in the air the rocket leaves behind, the one going as the other comes
(see that mod's page on engines' smoke for how, and for what was wrong before: a row of balls behind a
fast rocket, and a dome on the flame high up). After that it spreads,
rises a little, and goes with the wind. It thins sooner behind a fast rocket, which tears it apart, and
sooner where the air is thin; in a vacuum there is none. (Before, the smoke began towards the end of the
flame in the trail's own patch, thrown on down the jet at thirty-five to a hundred and ten metres a second,
and seen close to its top came on in lumps and did not join the flame.) With the simulated air the smoke
likewise leaves from the end of the flame: over the first stretch of the jet, too fast and narrow for the cells,
the air has a glowing core of its own, and the smoke comes out of its end. That core is drawn unless Engine Flames
is drawing the flames (a solid booster's is drawn all the same).

## The pad

On a launch pad (0.2.0) the jet goes down through the grate in the pad's middle, and the smoke comes out at
the flame trench's two ends, low in the sides of the pad: fast, along the ground and a little up the ramp
each end is, rolling out and up on both sides. With the simulated air the gas of a jet that lands on the pad
leaves at the trench's ends as one gusting jet along the ground from each. With the particles the fire down in
the trench lights it, the trench takes a moment to fill when the engines light and to empty when they stop, and
the deck round the rocket stays clear until the rocket is high enough for its jet to spread over the pad.
(Volumetric Explosions finds every pad's grate and trench ends from the game's own pad smoke; see its page on
engines' smoke.)

Off the pad, where the jet would go into the ground the smoke begins on the ground instead, still being driven down:
the air turns that along the ground on every side, and the smoke rolls up from it. Off bare ground it takes a share
of dust with it, in the ground's own colour. (On the launch pad, the runway and the space centre's paving there is
none to take.) With the particles it begins half as wide again there and rises faster, and off water takes spray.

While its smoke is drawn for an engine, the game's own smoke for that engine is hidden: every particle
effect on the part with "smoke" in its name. So is the haze of dust the game draws flat on the ground
under an engine, which would lie in the middle of ours. Both come back a moment after the engine stops,
or when the mod is switched off. With the simulated air, Volumetric Explosions also hides the launch pad's own
smoke and the game's dust on the ground while engines are said to it, whatever this mod's "Hide the game's own
smoke" says.

## The pad's water (since 0.3.0)

Real launch pads pour water onto the deck and into the flame trench while the engines light and the rocket climbs away, to
take up the sound and the heat (pad 39B at Kennedy some 1,700 cubic metres in half a minute for the SLS, more than the
rocket's own exhaust by weight). The flame boils a good part of it away, and most of the great white cloud that rolls out
round a launch is that steam, not the exhaust, whatever burns: a kerosene rocket that leaves little behind it in the
open lifts off a pad in white billows. A setting, "The pad's water deluge", pours it or not.

With the simulated air, a jet that lands on a launch pad meets three kilograms of the pad's water for every kilogram of
exhaust ("How much steam off the pad's water" sets how much, 0 to 3 times that). The water quenches most of the exhaust
to a saturated fog and boils for the heat it takes; some of what stays liquid hangs in the air as fine spray, and the
steam leaves with the rest of the gas through the trench's ends. How white the cloud is, and how long it stays, the air
works out from its own warmth and dampness.

With the particles, while an engine's jet falls on a launch pad's deck or down its trench (the box over the grate that
the game drives its own pad smoke from, and some twelve metres round it), its smoke is part steam: as much more of it as
a solid booster's smoke for the jet that strikes the water, as white as steam, lasting sixteen seconds in dry air and up
to thirty-six in damp (the weather's, through Volumetric Explosions; without a weather mod, as at seven tenths). Less as
the rocket climbs, none once it is seventy metres up.

## Water in the air (since 0.3.0)

Every fuel burns partly to water (hydrogen to nothing else), let out as vapour hotter than boiling. Mixing into dry air it
stays vapour and is not seen; mixing into air near saturation, the mix passes through saturation on its way down to the
air's warmth and the water condenses into a white cloud that lasts as long as the air keeps it from drying: the white trail
a hydrogen engine leaves on a humid morning and not on a dry one.

With the simulated air this is worked out in the air itself, cell by cell, from the water each fuel burns to (the first
table above), the air's warmth and how damp it is: the weather mod's, through Volumetric Explosions, where the craft
is; without one, 65 per cent. It makes cloud, not ice.

With the particles, from about seven tenths humidity (as the weather mod says; without one, nothing), by the share of the
exhaust that is water, the trail is thicker, whiter and longer-lived; higher up, in air cold enough, its ice takes over.
"Cloud in damp air" sets how much, for the particles only.

## At dusk (since 0.3.0, in Volumetric Explosions 0.8.0)

Smoke high up sees the sun long after the ground under it is in the planet's shadow: from h above a world of radius R the
horizon lies acos(R / (R + h)) below level, 7.4 degrees from 5 km up on Kerbin and 17.8 from 30 km. So at dusk a rocket's
trail is lit by a sun that has set for everyone below it, the higher the longer, against a darkening sky, and the
planet's shadow climbs it as the sun goes on down (the "twilight phenomenon" of launches seen after sunset). With the
particles, each patch of the trail's air is lit by the sun over its own horizon, as red as the sun on the horizon is where
the light only just clears it: gold low down, whiter higher up. Taken as each patch's own sun height, as it was, all of a
trail went dark with the ground. Seen in a climb from the pad with the sun under the pad's horizon: the trail lit from some
3 km up, over ground already dark.

The simulated air does not do this: it lights each of its windows by how high the sun stands over that window's own
level, as the particles did before, so its trail high up goes dark with the ground.

## A trail kilometres long

**With the simulated air**, a window of air stands where the rocket lifts off, and others go along with the flown
rocket, placed round its jets. Where the coarsest of those goes, it leaves windows of its own size standing behind it
along the rocket's path, each overlapping the last by half, which live on by themselves until nothing has fed them for
as long as the smoke hangs (two minutes as installed). Only so many are kept: one at the lowest level, two at low, four
at medium, six at high. When there are more, the two of one size furthest from the camera become one window of twice the
cell that holds both, so the same number of windows holds a trail that grows longer and coarser towards its far end, up
to cells of 128 m; only when nothing can be merged does the oldest go, fading. A window that is empty and fed by nothing
sleeps.

**With the particles**, the smoke is laid along the way the nozzle went since the last frame, a puff for every so much of
the way, so that a rocket going at any speed leaves a trail and not a row of balls. Behind a fast rocket the
puffs are wider and further apart: the trail is that much wider by the time anyone is near enough to see
it.

A patch of air has a grid of the same number of cells however much it holds, so a trail is left in one
patch after another, each taking three and a half seconds of flight. Two things keep it fine where it
matters, near the rocket:

* **The grid of a trail lies along the trail.** A climbing rocket's smoke would cross a box that lay
  east, up and north cornerwise, in cells metres across. The box is turned to lie along the way the
  rocket is going, and its cells across the trail are as fine as the trail is narrow.
* **None of it is drawn ahead of the engine.** A grid is a frame or two old, and in that time a rocket
  doing three hundred metres a second has gone its own length. The smoke is laid a little way ahead of
  the engine, where it is about to be, and the shader is told every frame exactly where the engine is:
  ahead of that, nothing is drawn yet. So the head of the trail stays where the flame ends, however fast
  the rocket and whatever the frame rate.

The particles' air holds as many patches at once as Volumetric Explosions' setting "Most patches of air at once"
says (12 as installed), explosions' among them. When a trail needs one more, its far end is let thin away over a
couple of seconds.

**Bent by the wind at each height** (the particles; since 0.3.0, in Volumetric Explosions 0.8.0). Aloft the wind turns and
strengthens with height, towards the jet stream and sharply through thin layers of shear, and a launch's trail is kinked and
twisted by it within minutes: the corkscrews and zigzags in every film taken after a launch. A patch with no ground under it
(a trail's, high up) now takes the weather's wind at each height in it, asked every five seconds at every 250 m from 2.5 km
under its middle to 2.5 km over it, and not its middle's wind for all of it. Given one wind each, the patches a trail is
laid in (two kilometres of it each, at speed) had drifted apart as blocks, and the trail broke at their joins. The winds are
Natural Weather's where it is installed; without it, the explosions mod's own likely profile.

**A faint line from far off** (the particles; since 0.3.0, in Volumetric Explosions 0.8.0). Each ray through a pixel meets
the smoke or misses it, so a trail thinner than a pixel, crossing the pixels at a slant, broke up from twenty kilometres off
and from further was not drawn at all. A real one is a faint line, as a camera shows it. So smoke too thin to cover a pixel
and a half from where the camera is, is laid on the grid that wide and as much fainter (its depth through the middle cut by
as much as its width grew, so that what the line hides across its width is kept), worked out afresh at every grid from how
far each puff is. Seen at dusk from some 20 km: the line wider and whole along each patch. Still wrong there: gaps at the
joins between patches, two kilometres apart at speed, where one patch's trail hands over to the next. Since then (Volumetric
Explosions 0.8.0) a trail's next patch takes up its laying where the last one's left off, not a quarter of a second ahead of
the nozzle, so that no stretch of the way goes unlaid between them. Filmed at midday from 2.5 km off at 20 and 26 km up, the
trail was a whole line both ways (the old and the new); filmed again at dusk on 2026-10-20 with the new (the same views as on
the 18th, from the side at 18, 22 and 26 km, and frames from 6 km off), the newest part of the trail, a row of dashes on the
18th, was a whole line in every picture: the gaps at the joins were what the dusk showed; and
from 30 km off, the column left by an engine cut at 45 km was still not to be seen at all (the far line not wide enough
there, or not drawn so far off: to be looked into).

**No bare stretches after a long frame** (the particles; since 0.3.0, in Volumetric Explosions 0.8.0). A fast rocket's trail
was drawn "as separate lengths" (seen paused above 31 km, 2026-10-17). Counted puff by puff along the trail, 50 m at a time:
some 60 puffs in every 50 m but one, which held none, and the picture's gap was there. The patch that lays a trail took any
frame in which the nozzle moved more than 80 m for the craft being put somewhere else, and began the trail again ahead of
it, leaving the stretch between bare: a rocket at 860 m/s does that in a tenth of a second (a film made a tenth of a second
a frame, a stall), one near orbital speed in a frame at 25 frames a second. Now it is a jump only when the nozzle has gone
further than its own speed takes it in that frame, three times over and twenty metres more, or not the way it is going.

## The light

The sun's light is followed through the smoke, so one side of the column is lit and the other is in its
own shade, and thin smoke in front of the sun shines. The sky lights it from above. And each engine's flame
lights its own smoke: at night the head of the trail is lit by the flame it comes from, in that flame's colour.

With the simulated air the light the smoke scatters is passed on from billow to billow, and the smoke's shadow falls
on the ground and on the game's scene. The flame that lights it is the air's own glowing core of the jet, which lights
the smoke even while Engine Flames draws the flame itself. At night the smoke has the game's own night light, as the
ground beside it has.

With the particles, since Volumetric Explosions 0.5.0 the lamps round about (the floodlights, the pad's own
lights, buildings' lamps) light it too; where none reach, it is dark.

## What it costs

**With the simulated air** the work is the graphics card's. The release build on an NVIDIA RTX 4080 SUPER at 1280 by 720
(2026-12-06, unfilmed; not measured at 1440p), a Kerbal X's first 100 s off the pad seen from beside it, frames a second
on average / middle / the slowest one per cent:

| | `lowest` | `low` | `medium` | `high` |
| --- | --- | --- | --- | --- |
| Frames a second | 128 / 159 / 61 | 109 / 116 / 49 | 74 / 80 / 24 | 39 to 45 / 39 to 47 / 13 to 16 |
| The frame in the first 10 s, from 20 to 60 s, and at 80 to 100 s | 10.8, 7.7 to 9.3, 6.0 ms | 10.3, 10.4 to 11.7, 6.7 ms | 10.7, 19.1 to 21.0, 9.2 ms | about 17, 25 to 33, 20 to 26 ms |
| The graphics memory the launch took | 0.37 GB | 0.54 GB | 1.7 GB | 3.3 to 3.7 GB |

The same launch with no smoke at all ran at 152 / 172 / 72 (the frame 8.2, 6.1 to 7.1 and 5.8 ms), and with Volumetric
Explosions' particles (`simulated_air = false`) at 115 / 132 / 27. The test stages this Kerbal X twice 0.6 s apart, so
its outer boosters fall back and burst by the pad 14 to 20 s after ignition; their fire and smoke are in those figures.
Engine Flames' flames against the game's own in the same launch's first 20 s at `high`: 50 frames a second against 55,
0.7 to 2.5 ms a frame while seven engines burn. A craft standing on the pad with no engine lit leaves the air asleep
(the frame 3.9 to 4.3 ms there, the game alone). The dearest stretch is a launch's first minute or so, from about 20 to
60 s, while windows are made behind the climbing rocket and merged; it eases from there, and above some 26 km no smoke is
made: a Dynawing's whole climb to 136 km (215 s, a development build) averaged 112 frames a second at `high`. A first launch in a game can be slower than the next:
the graphics driver makes the final versions of the air's programs, which it is given at the main menu. How finely the
air is worked out is Volumetric Explosions' setting: "auto" takes the finest level the card is fast enough for, and no
finer than its memory allows (no finer than medium under 9 GB of graphics memory, than low under 5 GB).

**With the particles**, one flight each way of a Kerbal X (a Mainsail and six Swivels) from the pad, on an Apple M5 Pro
at 1280 by 720 with Scatterer, EVE, TUFX, Waterfall and Natural Light installed, the game drawing as fast as it could:

| | Standing on the pad | Leaving it | Climbing, from the chase camera |
| --- | --- | --- | --- |
| Neither mod | 50 frames a second | 39 | 45 |
| Engine Flames | 49 | 42 | 49 |
| Rocket Smoke | 50 | 38 | 43 |
| Both | 49 | 39 | 46 |

So with liquid engines it is within what one flight differs from the next by. The smoke was 4,500 puffs
in four patches of air at the end of that climb, and the flames 3,400 bits of gas in one. The work is in
Volumetric Explosions, most of it on other threads than the game's own (see that mod's
[what it costs](https://github.com/IshiakiZ/ksp-volumetric-explosions/wiki/What-it-costs)). Not measured:
solid boosters, whose smoke is four times a liquid engine's and hangs twice as long; the camera inside the
smoke, where every pixel is a walk through it; a slower computer.

## What it does not do

* Smoke where Volumetric Explosions can draw neither its simulated air nor a volume of particles: there the mod
  says so and leaves the game's smoke as it is.
* Smoke in a vacuum, or from jets, ion engines and engines that burn something it does not know. With the
  simulated air, none where the air is under 1 kPa, a hundredth of Kerbin's at sea level (some 26 km up there):
  the game's own smoke is shown there again.
* With the simulated air: no ice (a rocket's trail high up is cloud or nothing; jets' trails of ice are drawn by
  the particles), no spray off water, no lamps lighting the smoke, and no trail kept sunlit at dusk.
* With the simulated air, smoke only inside the air that stands over the pad, round the craft being flown and
  along its trail: another craft's engines away from all of it leave no smoke, and their own is hidden all the same.
* Shadows of the ship or of buildings on the smoke.
* Nobody has tried it at a landing, on a plane, or with several rockets in the air at once.
