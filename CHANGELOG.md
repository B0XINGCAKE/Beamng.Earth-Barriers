# N+A Barriers changelog

## 1.1.1 (1 January 2027)

- **Fixed the links:** the "Set up the helper" button, the helper notice and the README pointed at GitHub
  repositories that don't exist (BoxingCake/na-barriers-helper: "HTTP 404"). They now point at
  `github.com/B0XINGCAKE/Barriers-helper` and `github.com/B0XINGCAKE/Beamng.Earth-Barriers`.
- **Fixed BeamNG.Earth's Add-ons page options** not reaching the mod when it was added from
  B0XINGCAKE/Beamng.Earth-Barriers.
- **Fences round areas** setting (Settings page, and BeamNG.Earth's Add-ons page), in place of the Guessed fences
  switch:
  - **None:** only fences mapped as lines.
  - **Mapped:** also a fence round areas the map marks as fenced.
  - **Always** (the default): also guessed fences where none is mapped.
  If you turned Guessed fences off in 1.1.0, you get Mapped.
- **Each place gets its own sort of fence:** metal chain-link or mesh round prisons, treatment plants and
  substations; bars, mesh, pickets or a brick wall round schools (each school keeps its own); pickets round
  kindergartens; a wall, bars or pickets round cemeteries. An area mapped as fenced gets the same sort when the map
  doesn't say what its fence is.
- Guessed fences round cemeteries and power substations too.
- Needs helper 1.1.1.

## 1.1.0 (29 December 2026)

- **Set up the helper from the mod.** Pause menu > N+A Barriers > Settings: **Set up the helper**, then **I agree,
  install** (BeamNG.Earth's own install notice), then **Start the helper**. No second link to paste.
- **Guessed fences.** Schools, kindergartens, childcare centres, swimming pools, tennis courts, dog parks, stadiums,
  prisons and water works get a fence even where none is mapped. They are open where roads and paths come in, and left
  out where a fence is mapped. A **Guessed fences** switch on the Settings page turns them off.
- If the helper isn't running 25 seconds after the level loads, the mod says where to set it up.
- **Multiplayer (BeamMP):** how to put N+A Barriers on a BeamNG.Earth server: put the mod's zip in the server's
  `Resources/Client` folder (see the README).
- Needs helper 1.1.0 (the guessed fences come from it).

## 1.0.0 (24 December 2026): first public release

- Fences, walls, hedges, railings, gates and road barriers from the map, wherever you drive in BeamNG.Earth.
- Trimmed and bushy hedges you can drive into; gates that match their fence; gates on roads drawn across them.
- Construction-site fencing with UNDER CONSTRUCTION / KEEP OUT banners.
- Replaces BeamNG.Earth's chain-link, construction-site and French fences; its guessed yard fences kept, removed or
  swapped for picket fences.
- Nearest barriers first, Potato to Extreme quality, and a Storage page: places you have been load from disk.
- A pause menu tab: Settings, Hedges, Performance, Storage, Developer, About.

## Before 1.0.0

Private alphas (0.1 to 1.0.0-alpha.9, December 2026), tested by a few testers: hedges, the farm data, any location,
railings and gates, replacing BeamNG.Earth's fences, loading speed, and storage.
