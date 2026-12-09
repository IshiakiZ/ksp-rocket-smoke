# Rocket Smoke

A rocket's smoke as a true volume: it rolls out of the launch pad's trench at lift-off, climbs after the rocket in a
column, hangs and drifts in the wind, and is lit by the sun and by the flame.

![Smoke coming out of the two ends of the launch pad's trench at lift-off, the deluge boiling into billows from close by, the billows left over the pad after the launch, and a launch at night](src/RocketSmoke/img/rocket-smoke.jpg)

![Lift-off: the pad's water deluge boiling into white billows, smoke out of both ends of the trench, the billows left drifting over the pad](src/RocketSmoke/img/rocket-smoke-liftoff.gif)

For Kerbal Space Program 1.12.x. **Needs two other mods**, each a separate download, and does not load without both:
[Keystone](https://github.com/IshiakiZ/ksp-keystone) 0.11 or later ([on SpaceDock](https://spacedock.info/mod/4665/Keystone)) and
[Volumetric Explosions](https://github.com/IshiakiZ/ksp-volumetric-explosions) 0.13 or later
([on SpaceDock](https://spacedock.info/mod/4669/Volumetric%20Explosions)), whose smoke this is.

On Windows, with the game on Direct3D 11, Volumetric Explosions works the smoke out as moving air on the graphics card
(its simulated air): this mod tells it what goes through each nozzle, and the air does the rest. On OpenGL (a Mac,
Linux, or Windows started with `-force-glcore`), on a graphics card too slow for that air, or with it switched off on
Volumetric Explosions' page, that mod draws the smoke as particles instead, as it did before 0.6.0.

## What it does

* **Smoke that comes out of the flame,** is carried down the jet, spreads, rises and is taken by the wind.
* **Down the trench:** on a launch pad it comes out of the trench's two ends and rolls out over the ground.
* **A trail that stays:** the column stands behind the rocket, a kilometre and more of it, leaning with the wind.
* **What burns shows:** a solid booster's smoke is thick and white. A liquid engine leaves far less, as a real one does:
  mostly the water it burns to, which shows as cloud where the air is damp enough. With the simulated air a kerosene
  engine's soot shows only high up, where the air is too thin to burn it off; with the particles kerosene leaves a faint
  pale streak in dry air, thick and white in damp.
* **The pad's water and the air's:** at lift-off the deluge under the rocket boils into white billows; in damp air the
  exhaust's own water stays as cloud. With the particles, also: at dusk the trail high up stays sunlit after the ground
  has gone dark.

## Install

Copy the `RocketSmoke` folder from the download into your KSP's `GameData`, beside `Keystone` and
`VolumetricExplosions`.

## Settings

In the Keystone window (the keystone button on the game's toolbar, or Alt-K; Option-K on a Mac): how much, how long
it hangs, and whether the game's own smoke is hidden. With Keystone 0.11.0, five finer details in its Advanced view: how
much smoke solid boosters and liquid engines each make, how much cloud the exhaust makes in damp air, how thick jets'
trails are, and how much steam the pad's water makes. With the simulated air all of them act but the cloud in damp air,
which that air works out for itself; jets' trails are drawn as particles either way. How finely the air is worked out,
and whether it runs at all, is on Volumetric Explosions' page in the same window.
[All of them](https://github.com/IshiakiZ/ksp-rocket-smoke/wiki/The-long-description#settings).

## Good to know

* Rocket engines only, and only where there is air to hold smoke. The simulated air makes none where the air is under
  1 kPa (on Kerbin, above some 26 km): there the game's own smoke is shown again.
* Made to go with [Engine Flames](https://github.com/IshiakiZ/ksp-engine-flames), which draws the flames this smoke comes out of.
* What it costs with the simulated air (an NVIDIA RTX 4080 SUPER at 1280 by 720; not measured at 1440p): standing on
  the pad with no engine lit, nothing. A Kerbal X's first 100 s off the pad, seen from beside it, at 128 frames a second
  on average at `lowest`, 109 at `low`, 74 at `medium` and 39 to 45 at `high`, against 152 with no smoke at all and 115
  with the particles. It is the graphics card's work, and Volumetric Explosions' "auto" level picks how finely to do it
  by how fast the card is.
* With the particles, what it costs grows with the resolution and with how much of the screen the smoke fills: every
  pixel it covers is traced through the cloud. At 1280 by 720 with the camera some way off, a seven-engine rocket left
  the pad at 39 frames a second without it and at 38 with it; at 1440p, or with the camera inside the cloud, it costs
  far more ([a player's measurements](https://github.com/IshiakiZ/ksp-rocket-smoke/issues/1)).

## Works on

Windows 11 with Direct3D 11: this version tried, with the simulated air, on one computer (an NVIDIA RTX 4080 SUPER at
1280 by 720); not on a laptop or any other card. OpenGL (a Mac, Linux): the particles, untried with this version; the
Mac last tried with 0.3.0. Linux: never run.

**More:** [the long description](https://github.com/IshiakiZ/ksp-rocket-smoke/wiki/The-long-description) (everything in full, and what
was tried on each system) and the rest of the [wiki](https://github.com/IshiakiZ/ksp-rocket-smoke/wiki).

## Feedback

Keystone 0.12.0 or later has a **Send feedback** button in its window (at the foot of the list of mods, and **Feedback**
on this mod's page there) that sends a bug, an idea or a question straight to the author's inbox, with the mod's version
and, if you leave it ticked, your setup. Or open an issue here.

## Licence

[CC BY 4.0](LICENSE): use it, change it and pass it on as you like, as long as you credit Ishiaki and link back here.
