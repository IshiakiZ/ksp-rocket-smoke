# Rocket Smoke

Makes the smoke from your launches look real, so it rolls out over the pad, climbs with the rocket and drifts in the wind.

<picture><source type="image/avif" srcset="src/RocketSmoke/img/rocket-smoke-liftoff.avif"><img alt="The shuttle lifting off" src="src/RocketSmoke/img/rocket-smoke-liftoff.webp"></picture>

**Download:** [0.7.0 (pre-release)](https://github.com/IshiakiZ/ksp-rocket-smoke/releases/latest) · [SpaceDock](https://spacedock.info/mod/4681)

| Without my mods | With my mods |
| --- | --- |
| ![Without my mods](src/RocketSmoke/img/launch-without.jpg) | ![With my mods](src/RocketSmoke/img/launch-with.jpg) |

## What it does

* Smoke pours out of the flame trench and spreads over the ground
* The trail stays in the sky and leans with the wind
* Solid boosters leave thick white smoke, and liquid engines leave a lot less
* The water on the pad turns into steam
* The sun and the flames light it up

| In the evening | From farther away, twice as fast |
| --- | --- |
| <picture><source type="image/avif" srcset="src/RocketSmoke/img/rocket-smoke-evening.avif"><img alt="In the evening" src="src/RocketSmoke/img/rocket-smoke-evening.webp"></picture> | <picture><source type="image/avif" srcset="src/RocketSmoke/img/rocket-smoke-trail.avif"><img alt="From farther away, twice as fast" src="src/RocketSmoke/img/rocket-smoke-trail.webp"></picture> |

| From the side | At night | In strong wind |
| --- | --- | --- |
| <picture><source type="image/avif" srcset="src/RocketSmoke/img/rocket-smoke-far.avif"><img alt="From the side" src="src/RocketSmoke/img/rocket-smoke-far.webp"></picture> | <picture><source type="image/avif" srcset="src/RocketSmoke/img/rocket-smoke-night.avif"><img alt="At night" src="src/RocketSmoke/img/rocket-smoke-night.webp"></picture> | <picture><source type="image/avif" srcset="src/RocketSmoke/img/rocket-smoke-wind.avif"><img alt="In strong wind" src="src/RocketSmoke/img/rocket-smoke-wind.webp"></picture> |

*Filmed with the 0.7.0 pre-release and all eight of my mods on, with Scatterer, EVE and TUFX.*

## You need

* KSP 1.12.x
* [Keystone](https://github.com/IshiakiZ/ksp-keystone)
* [Volumetric Explosions](https://github.com/IshiakiZ/ksp-volumetric-explosions), because that's what draws the smoke. The simulated smoke needs Windows with DirectX 11, and on a Mac, Linux or OpenGL you get particles instead.

The 0.7.0 pre-release goes with Volumetric Explosions 0.15.0.

## Install

Put the `RocketSmoke` folder in `GameData`, next to `Keystone` and `VolumetricExplosions`.

## Settings

Press Alt+K to change how much smoke there is, how long it stays and whether the game's own smoke is hidden. The quality level is on Volumetric Explosions' page.

## Good to know

* I can only test on one PC (Windows 11 with an RTX 4080 Super), so tell me how it runs on yours.
* It's pretty heavy, and you can see [how fast it runs](https://github.com/IshiakiZ/ksp-volumetric-explosions#speed) on Volumetric Explosions' page.
* It only works on rocket engines, and in really thin air (above about 26 km on Kerbin) you see the game's own smoke instead.

## Feedback

Press **Feedback** on the mod's page in [Keystone](https://github.com/IshiakiZ/ksp-keystone), or [open an issue](https://github.com/IshiakiZ/ksp-rocket-smoke/issues).

More in the [wiki](https://github.com/IshiakiZ/ksp-rocket-smoke/wiki).

## License

[CC BY 4.0](LICENSE), so you can use it, change it and share it as long as you credit Ishiaki and link back here.
