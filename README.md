# N+A Barriers helper

The small program that runs beside the game for the [N+A Barriers](https://github.com/B0XINGCAKE/Beamng.Earth-Barriers)
mod. It reads the map around your car, works out where every fence, wall, hedge and gate goes, and hands that to the
mod. **You need both**: the mod draws the barriers, the helper finds them.

## Install

**The easy way:** install the mod first, load the BeamNG.Earth level, then pause menu > **N+A Barriers** > Settings >
**Set up the helper** > **I agree, install** > **Start the helper**. That installs this helper for you.

**By hand:** on BeamNG.Earth's Add-ons page, **Add from GitHub**, paste `https://github.com/B0XINGCAKE/Barriers-helper`,
then **Install** and **Start**, and tick **Start with BeamNG.Earth**.

BeamNG.Earth runs it with its own Python, so there is nothing else to install. Update it from the Add-ons page when it
offers a new version: use the helper with the mod of the same version.

## What it does on your computer

- It talks to the game on `127.0.0.1`, port 47721, and to nothing else on your network.
- It reads the map data BeamNG.Earth itself downloads (Overture).
- It keeps what it downloads and builds in `%LOCALAPPDATA%\na-barriers` (1 GB at most by default; change it on the
  mod's Storage page, or clear it there).
- It never installs or changes anything else.

## Something not working?

- **The mod says the helper isn't running:** BeamNG.Earth's Add-ons page > N+A Barriers helper > **Start**, and tick
  **Start with BeamNG.Earth**.
- **"HTTP 404" when adding it:** the link's `B0XINGCAKE` has a zero, not the letter O.
- Bugs: open an issue on the [mod's page](https://github.com/B0XINGCAKE/Beamng.Earth-Barriers/issues).

Map data (c) OpenStreetMap contributors (ODbL), via Overture Maps. Licence: MIT (see `LICENSE`). Changes: see
`CHANGELOG.md`.
