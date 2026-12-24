# N+A Barriers helper

The small program that runs beside the game for the [N+A Barriers](https://github.com/BoxingCake/na-barriers) mod.
It reads the map around your car, works out where every fence, wall, hedge and gate goes, and hands that to the mod.

## Install

On BeamNG.Earth's Add-ons page: **Add from GitHub**, paste `https://github.com/BoxingCake/na-barriers-helper`, then
**Install** and **Start**, and tick **Start with BeamNG.Earth**. Install the mod too
(`https://github.com/BoxingCake/na-barriers`).

BeamNG.Earth runs it with its own Python, so there is nothing else to install.

## What it does on your computer

- It talks to the game on `127.0.0.1`, port 47721, and to nothing else on your network.
- It reads the map data BeamNG.Earth itself downloads (Overture).
- It keeps what it downloads and builds in `%LOCALAPPDATA%\na-barriers` (1 GB at most by default; change it on the
  mod's Storage page, or clear it there).

Map data (c) OpenStreetMap contributors (ODbL), via Overture Maps. Licence: MIT (see `LICENSE`).
