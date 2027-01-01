# N+A Barriers

Real fences, walls, hedges, railings, gates and road barriers for **BeamNG.Earth**, built from OpenStreetMap
wherever you drive. By BoxingCake.

<!-- Screenshots: upload them to an images/ folder in this repository with these names, or change the names here.
     Delete any line you have no picture for. -->
![Hedges and fences along a country road](images/hedges.png)

**Install:** paste `https://github.com/B0XINGCAKE/Beamng.Earth-Barriers` into BeamNG.Earth's Add-ons page (Add from
GitHub), Install, then press **Set up the helper** in the game (pause menu > N+A Barriers > Settings). Full steps
[below](#install).

## What's new in 1.1.1

- **Fences round areas** (None / Mapped / Always), and each place gets a fence that suits it: metal round prisons and
  treatment plants; bars, mesh, pickets or a wall round schools; pickets round kindergartens.
- **Set up the helper from the mod**: no second link to paste.
- Fixed the helper links and the Add-ons page options. See `CHANGELOG.md` for everything.

## What it adds

- **Natural barriers:** trimmed hedges (in the game's own bush leaves) and bushy hedge rows. You can drive into a
  hedge and it drags the car, or make hedges solid, or drive straight through.
| | |
| --- | --- |
| ![A school's fence](images/school.png) | ![Construction-site fencing](images/construction.png) |
| ![A gate that matches its fence](images/gate.png) | ![Chain-link round a tennis court](images/tennis.png) |

- **Fences and walls:** wire, post-and-rail, paling, picket, Colorsteel sheet, metal bars, welded mesh, sports nets,
  chain-link, brick and plain walls, railings and handrails. A fence with no type on the map takes one from what is
  around it (a school, a park, a farm, a house).
- **Gates that match their fence:** a wooden fence gets a wooden gate, a mesh fence a mesh gate. Gates on roads are
  drawn across them (or swung open, your choice), and you still drive through.
- **Road barriers:** bollards, blocks, boom gates, cycle barriers, height bars.
- **Fences round areas:** schools, kindergartens, pools, tennis courts, prisons, treatment plants, cemeteries and the
  like get a fence that suits the place, even where none is mapped (Settings: None, Mapped or Always).
- **Construction sites:** temporary steel mesh fencing on concrete feet, with UNDER CONSTRUCTION / KEEP OUT banners,
  open at the entrances.
- **Replaces BeamNG.Earth's own fences:** its chain-link fences, construction-site fences and French fences are
  hidden while ours stand in for them (guard rails and noise walls stay BeamNG.Earth's). BeamNG.Earth's guessed
  front-yard fences can be kept, removed, or swapped for our picket fences.
- **Fast:** nearest barriers first, a quality setting from Potato to Extreme, and everything kept on your computer,
  so a place you have been loads straight from disk.

## Install

1. On BeamNG.Earth's Add-ons page: **Add from GitHub**, paste `https://github.com/B0XINGCAKE/Beamng.Earth-Barriers`, then
   **Install**. This is the mod.
2. Load the BeamNG.Earth level and open pause menu > **N+A Barriers** > Settings. Press **Set up the helper**, then
   **I agree, install**, then **Start the helper**. The helper is a small program that reads the map around your car
   for the mod; it starts with BeamNG.Earth from then on.

(Or add the helper yourself on BeamNG.Earth's Add-ons page: Add from GitHub, `https://github.com/B0XINGCAKE/Barriers-helper`, Install, Start.)

"N+A Barriers loaded" appears when the level loads. If the helper isn't running, the Settings page says so and shows
the **Set up the helper** button again.

Tested with BeamNG.Earth 1.11.6-beta.

## Multiplayer (BeamMP)

BeamMP switches players' own mods off on a server, so the server has to send N+A Barriers itself. Server owners:

1. Download `na_barriers_<version>.zip` from the [Releases](https://github.com/B0XINGCAKE/Beamng.Earth-Barriers/releases) page.
2. Put it in the BeamNG.Earth BeamMP server's `Resources/Client` folder, next to `beamng_earth.zip`.
3. Restart the server. BeamMP now sends it to everyone who joins. To update, swap in the newer zip.

Every player still installs the helper once, as above: BeamMP can send mods but not programs. A player without it
just sees no N+A barriers.

## Settings (pause menu > N+A Barriers)

| Page | What you set there |
| --- | --- |
| Settings | Show barriers, solid barriers, fences following slopes, gates across roads, fences round areas, replacing BeamNG.Earth's fences, guessed yard fences |
| Hedges | Hedge style (Trimmed / Bushy), what driving into a hedge does |
| Performance | Quality, Potato to Extreme: how far away barriers are drawn and how near the car they are solid |
| Storage | What is kept on disk, how long before a place is downloaded again, the storage limit, clearing it |
| Developer | What the mod is doing right now, for bug reports |

If the game stutters near many fences, choose a lower quality.

## Good to know

- The map data is **Overture**, the same data BeamNG.Earth downloads. It is a few weeks behind OpenStreetMap, so a
  fence mapped yesterday shows up later.
- The first visit to a place builds its barriers; later visits come from disk.
- Turning off "Replace BeamNG.Earth's fences" brings BeamNG.Earth's own back at once, handy if a BeamNG.Earth
  update changes how it builds them.

## Something not working?

| You see | What to do |
| --- | --- |
| No N+A barriers at all | Pause menu > N+A Barriers > Settings: if it says the helper isn't running, press **Set up the helper**. |
| "HTTP 404" on the Add-ons page | Check the link: `github.com/B0XINGCAKE/...` is a zero, not the letter O. |
| BeamNG.Earth's fences and ours on top of each other | Settings > "Replace BeamNG.Earth's fences" on. |
| Stutters near lots of fences | Performance > a lower quality. |
| On a BeamMP server, no barriers | The server needs the mod in `Resources/Client`, and you need the helper set up (above). |

## Bugs and beta testing

Found a bug? Open an issue with **Issues > New issue > Bug report** and include a screenshot of the Developer page.
Want to test new versions before they come out? **Issues > New issue > Become a beta tester**.

## Credits

- Map data (c) OpenStreetMap contributors, under the [ODbL](https://opendatacommons.org/licenses/odbl/), via
  [Overture Maps](https://overturemaps.org/).
- Made for [BeamNG.Earth](https://github.com/TecnaGamer/BeamNG.Earth) by TecnaGamer. N+A Barriers is a separate
  add-on, not made by or affiliated with BeamNG.Earth or BeamNG GmbH.

Licence: MIT (see `LICENSE`). Changes: see `CHANGELOG.md`.

