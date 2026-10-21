# How it works

## It is the explosions' smoke

[Volumetric Explosions](https://github.com/IshiakiZ/ksp-volumetric-explosions) already has smoke that is
somewhere: puffs in a patch of simulated air, with wind, eddies, the ground as it really lies, buildings
and ships to go round, put on a grid and drawn as one volume that the sun's light is followed through.
Since its version 0.4.0 that air takes smoke from other mods too. This mod is the one that says where
the rocket engines are and what each is putting out; everything the smoke then does is done there. That
mod's page [engines' smoke and flames](https://github.com/IshiakiZ/ksp-volumetric-explosions/wiki/Engines-smoke-and-flames)
has the whole of it; what follows is the short form.

## What an engine puts into the air

One source for each rocket engine: the middle of its nozzles' mouths, as wide as all of them together,
measured from the engine's own model. Every frame it says where that is, which way the jet goes, how the
ship is moving, how hard the engine is running, and what its smoke is like:

| What burns | How much smoke | How light | Hangs, in thick still air |
| --- | --- | --- | --- |
| solid fuel | 1 | white, a little grey in it | 16 s |
| kerosene | 0.24 | grey-brown | 9 s |
| hydrogen | 0.13 | white (it is steam) | 5 s |
| methane | 0.12 | pale grey | 5 s |
| the fuels that keep | 0.14 | a dark haze with brown in it | 6 s |
| monopropellant | 0.06 | white | 3 s |
| fuel heated by a reactor | none | | |

Which fuel each of the game's engines is taken as burning is the same choice the
[Engine Flames](https://github.com/IshiakiZ/ksp-engine-flames) mod makes, and the same config changes it
for both.

Since 0.2.0 (with Volumetric Explosions 0.5.0) each engine also says what ship it is on, and the smoke is
made in the jet itself, at the nozzle, in the patch of air that goes along with the ship and holds its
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
and seen close to its top came on in lumps and did not join the flame.)

## The pad

On a launch pad (0.2.0) the jet goes down through the grate in the pad's middle, and the smoke comes out at
the flame trench's two ends, low in the sides of the pad: fast, along the ground and a little up the ramp
each end is, rolling out and up on both sides, with the fire down in the trench lighting it. The trench
takes a moment to fill when the engines light and to empty when they stop, and the deck round the rocket
stays clear until the rocket is high enough for its jet to spread over the pad. (Volumetric Explosions
finds every pad's grate and trench ends from the game's own pad smoke; see its page on engines' smoke.)

Off the pad, where the jet would go into the ground the smoke begins on the ground instead, still being driven down:
the air turns that along the ground on every side, and the smoke rolls up from it. It begins half as
wide again there, rises faster, and off bare ground or water takes a share of dust or spray with it, in
the ground's own colour. (On the launch pad, the runway and the space centre's paving there is none to
take.)

While its smoke is drawn for an engine, the game's own smoke for that engine is hidden: every particle
effect on the part with "smoke" in its name. So is the haze of dust the game draws flat on the ground
under an engine, which would lie in the middle of ours. Both come back a moment after the engine stops,
or when the mod is switched off.

## The pad's water (since 0.3.0)

Real launch pads pour water onto the deck and into the flame trench while the engines light and the rocket climbs away, to
take up the sound and the heat (pad 39B at Kennedy some 1,700 cubic metres in half a minute for the SLS, more than the
rocket's own exhaust by weight). The flame boils a good part of it away, and most of the great white cloud that rolls out
round a launch is that steam, not the exhaust, whatever burns: a kerosene rocket that leaves a thin grey-brown haze in the
open lifts off a pad in white billows. So while an engine's jet falls on a launch pad's deck or down its trench (the box
over the grate that the game drives its own pad smoke from, and some twelve metres round it), its smoke is part steam: as
much more of it as a solid booster's smoke for the jet that strikes the water, as white as steam, lasting a few seconds in
dry air and twenty in damp (the weather's, through Volumetric Explosions). Less as the rocket climbs, none once it is
seventy metres up. A setting, "The pad's water deluge".

## Water in the air (since 0.3.0)

Every fuel burns partly to water (hydrogen to nothing else), let out as vapour hotter than boiling. Mixing into dry air it
stays vapour and is not seen; mixing into air near saturation, the mix passes through saturation on its way down to the
air's warmth and the water condenses into a white cloud that lasts as long as the air keeps it from drying: the white trail
a hydrogen engine leaves on a humid morning and not on a dry one. From about four fifths humidity (as the weather mod says;
without one, nothing), by the share of the exhaust that is water, the trail is thicker, whiter and longer-lived; above the
cold air higher up its ice takes over (see the trail high up).

## At dusk (since 0.3.0, in Volumetric Explosions 0.8.0)

Smoke high up sees the sun long after the ground under it is in the planet's shadow: from h above a world of radius R the
horizon lies acos(R / (R + h)) below level, 7.4 degrees from 5 km up on Kerbin and 17.8 from 30 km. So at dusk a rocket's
trail is lit by a sun that has set for everyone below it, the higher the longer, against a darkening sky, and the
planet's shadow climbs it as the sun goes on down (the "twilight phenomenon" of launches seen after sunset). Each patch of
the trail's air is lit by the sun over its own horizon, as red as the sun on the horizon is where the light only just
clears it: gold low down, whiter higher up. Taken as each patch's own sun height, as it was, all of a trail went dark with
the ground. Seen in a climb from the pad with the sun under the pad's horizon: the trail lit from some 3 km up, over
ground already dark.

## A trail kilometres long

The smoke is laid along the way the nozzle went since the last frame, a puff for every so much of the
way, so that a rocket going at any speed leaves a trail and not a row of balls. Behind a fast rocket the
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

The air holds nine patches at once, explosions' among them. When a trail needs one more, its far end is
let thin away over a couple of seconds.

**Bent by the wind at each height** (since 0.3.0, in Volumetric Explosions 0.8.0). Aloft the wind turns and strengthens with
height, towards the jet stream and sharply through thin layers of shear, and a launch's trail is kinked and twisted by it
within minutes: the corkscrews and zigzags in every film taken after a launch. A patch with no ground under it (a trail's,
high up) now takes the weather's wind at each height in it, asked every five seconds at every 250 m from 2.5 km under its
middle to 2.5 km over it, and not its middle's wind for all of it. Given one wind each, the patches a trail is laid in (two
kilometres of it each, at speed) had drifted apart as blocks, and the trail broke at their joins. The winds are Natural
Weather's where it is installed; without it, the explosions mod's own likely profile.

**A faint line from far off** (since 0.3.0, in Volumetric Explosions 0.8.0). Each ray through a pixel meets the smoke or misses
it, so a trail thinner than a pixel, crossing the pixels at a slant, broke up from twenty kilometres off and from further was
not drawn at all. A real one is a faint line, as a camera shows it. So smoke too thin to cover a pixel and a half from where
the camera is, is laid on the grid that wide and as much fainter (its depth through the middle cut by as much as its width
grew, so that what the line hides across its width is kept), worked out afresh at every grid from how far each puff is.
Seen at dusk from some 20 km: the line wider and whole along each patch. Still wrong there: gaps at the joins between
patches, two kilometres apart at speed, where one patch's trail hands over to the next. Since then (Volumetric Explosions
0.8.0) a trail's next patch takes up its laying where the last one's left off, not a quarter of a second ahead of the
nozzle, so that no stretch of the way goes unlaid between them. Filmed at midday from 2.5 km off at 20 and 26 km up, the
trail was a whole line both ways (the old and the new); filmed again at dusk on 2026-10-20 with the new (the same views as on
the 18th, from the side at 18, 22 and 26 km, and frames from 6 km off), the newest part of the trail, a row of dashes on the
18th, was a whole line in every picture: the gaps at the joins were what the dusk showed; and
from 30 km off, the column left by an engine cut at 45 km was still not to be seen at all (the far line not wide enough
there, or not drawn so far off: to be looked into).

**No bare stretches after a long frame** (since 0.3.0, in Volumetric Explosions 0.8.0). A fast rocket's trail was drawn "as
separate lengths" (seen paused above 31 km, 2026-10-17). Counted puff by puff along the trail, 50 m at a time: some 60 puffs
in every 50 m but one, which held none, and the picture's gap was there. The patch that lays a trail took any frame in which
the nozzle moved more than 80 m for the craft being put somewhere else, and began the trail again ahead of it, leaving the
stretch between bare: a rocket at 860 m/s does that in a tenth of a second (a film made a tenth of a second a frame, a
stall), one near orbital speed in a frame at 25 frames a second. Now it is a jump only when the nozzle has gone further than
its own speed takes it in that frame, three times over and twenty metres more, or not the way it is going.

## The light

The sun's light is followed through the smoke, so one side of the column is lit and the other is in its
own shade, and thin smoke in front of the sun shines. The sky lights it from above. And each engine is a
light of its own on its smoke: at night the head of the trail is lit by the flame it comes from, in that
flame's colour. Since Volumetric Explosions 0.5.0 the lamps round about (the floodlights, the pad's own
lights, buildings' lamps) light it too; where none reach, it is dark.

## What it costs

One flight each way of a Kerbal X (a Mainsail and six Swivels) from the pad, on an Apple M5 Pro at 1280 by
720 with Scatterer, EVE, TUFX, Waterfall and Natural Light installed, the game drawing as fast as it could:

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

* Smoke where Volumetric Explosions cannot draw a volume: there the mod says so and leaves the game's smoke
  as it is. (On Windows that mod's shaders are built for Direct3D, and the smoke was seen there on 2026-10-10, by
  day and by night, of liquid engines and of solid boosters; and on 2026-10-11, by day, the smoke as reworked in
  Volumetric Explosions 0.6: out of the trench's two ends, the column, its shadow.)
* Smoke in a vacuum, or from jets, ion engines and engines that burn something it does not know.
* Shadows of the ship or of buildings on the smoke.
* Nobody has tried it at a landing, on a plane, or with several rockets in the air at once.
