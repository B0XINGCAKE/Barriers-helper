# N+A Barriers helper changelog

## 1.1.1 (1 January 2027)

- **A fence that suits the place:** each guessed place picks its fence from its own list:
  - chain-link (4 m) for prisons; chain-link or mesh for treatment plants and substations;
  - bars, mesh, pickets or a brick wall for schools;
  - pickets or bars for kindergartens; a wall, bars or pickets for cemeteries.
  The same place always gets the same one.
- An area mapped as fenced, with no fence type mapped, gets its place's sort of fence too.
- Fences round areas mapped as fenced are sent as area fences, so the mod's **Fences round areas: None** can leave
  them out. Fences mapped as lines never are.
- Guessed fences round cemeteries and power substations (substations only with the developer build's Overpass data).
- Places you have been are built again once.
- Use it with N+A Barriers 1.1.1.

## 1.1.0 (29 December 2026)

- **Guessed fences:** works out a fence round schools, kindergartens, childcare centres, swimming pools, tennis
  courts, dog parks, stadiums, prisons and water works, even where none is mapped. Each is open where roads and paths
  come in, left out where a fence is mapped, and sized to the place (a 1.8 m steel fence round a school, a 1.2 m pool
  fence 1.5 m out from the water, 3 m chain-link round a tennis court).
- Places you have been are built again once, so they get their guessed fences.
- Use it with N+A Barriers 1.1.0.

## 1.0.0 (24 December 2026): first public release

- Reads the map data BeamNG.Earth downloads (Overture) around your car and works out every fence, wall, hedge, gate
  and road barrier for the N+A Barriers mod.
- Nearest map cells first; a cell shows as soon as it is ready.
- Keeps what it downloads and builds on your computer (1 GB by default), so places you have been load straight from
  disk.
- Talks only to the game, on 127.0.0.1 port 47721.
