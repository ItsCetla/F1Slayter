# Slayter League — f1.cetla.dev

Website for the Slayter League, a CETLA league racing the F1 video game. A static site
(plain HTML, CSS and ES modules, no build step) hosted on GitHub Pages from `main`.

## Pages

| URL | What it shows |
| --- | --- |
| `/` | Next race + countdown, latest result, standings snapshot, champion, schedule, season stats |
| `/schedule/` | Every round of a season with status, podiums, countdown and an "Add to calendar" (.ics) download |
| `/results/` | Season results summary; `?round=N` shows a race classification |
| `/standings/` | Driver standings; `?view=teams` for team standings |
| `/drivers/` | Driver cards; `?id=<driver id>` shows a driver profile with career stats |
| `/analytics/` | Timeline playback, insights and charts (points, gaps, positions, heatmap, form, head-to-head) |
| `/replays/` | Race replays: "coming soon" until videos are added, then a gallery and player (`?round=N`, or `?watch=<id>` for a session outside the rounds) |
| `/replays/player/` | The 3D race viewer from F1 Pit Wall: `?race=<id>` opens one race, with no `race` it lists them |

Every page takes `?season=<season id>` (the header's season picker sets it); without it the
active season is shown. Links from the old site (`pages/*.html`, `analytics.html`) redirect to
the new pages.

## Updating the data

Everything lives in **`data/league.json`**. Standings, points, wins, podiums, gaps, form and the
"next race" are all calculated from race results, so the only thing you ever enter is who
finished where.

### Add a race result

Find the round in the season's `rounds` and fill its `results` — one line per league driver,
using the race position they actually finished (AI cars included, so P14 is fine):

```json
"results": [
  {"driver": "tastethebo", "team": "Williams", "position": 1},
  {"driver": "cbreezyll", "team": "Ferrari", "position": 2, "fastestLap": true},
  {"driver": "comanderhp", "team": "Red Bull", "position": 9}
]
```

- `driver` is the driver's `id` (their name or an alias also works).
- `team` is the team they drove for in that race (colours come from the `teams` list).
- Points follow `league.points` (25-18-15-12-10-8-6-4-2-1). To override a single result, add
  `"points": 12`. Set `"fastestLapPoint": true` in `league` if fastest lap should earn a point.
- Leave out drivers who didn't start; the site shows them as DNS.
- Optional `"highlights": ["...", "..."]` on the round shows on the results page.

### Add a race replay

Add a `replay` link to the round once the video is up:

```json
{"round": 1, "name": "Qatar", "...": "...", "replay": "https://www.youtube.com/watch?v=VIDEO_ID", "results": [...]}
```

A **Replay** button then appears next to that race on the schedule, the results pages and the
home page, and the race shows up on `/replays/` (which says "coming soon" until the first
replay exists). YouTube and Twitch VOD links play right on the site; any other `https://` link
(Google Drive, Streamable, …) opens on its own site. Links that aren't `http(s)` are ignored and
flagged in the `?debug` banner.

### Add a 3D race replay (F1 Pit Wall)

A race recorded with F1 Pit Wall can go up as a 3D replay instead of a video: every car from the
game's own telemetry, with onboard, overhead and broadcast cameras, a timing tower, and any
driver's race lap by lap with their passes and highlights.

1. In Pit Wall, open the race in the Replays tab and press **Export for website** (or run
   `py -3.12 web_build.py "captures\<day>\<session>"`).
2. Copy the `web\player` folder it writes over `replays/player/` here, keeping what is already
   there: each race is its own folder in `replays/player/races/`, and `races/index.json` lists
   them all.
3. Give the round the link the export prints:

   ```json
   {"round": 1, "...": "...", "replay": "https://f1.cetla.dev/replays/player/?race=<id>", "results": [...]}
   ```

After copying a new player in, put this site's phone additions back into it (the phone layout in
`replays/player/mobile.css` and `mobile.js`, and a sharp 3D picture on phones):
`node tools/add-mobile-player.mjs`. The tests fail until it is.

With `"site"` in Pit Wall's `web.json` set to a clone of this repo, steps 2 and 3 happen by
themselves. Every Watch and Replay button for that round (replays page, schedule, results, home) then
opens the race straight in the viewer, and an old `/replays/?round=N` link goes there too. A round has one `replay` link, so a 3D replay takes the
place of a video link on that round. The 3D view loads three.js from cdn.jsdelivr.net; without it
the viewer falls back to the 2D track map.

### Add a highlights video next to a 3D replay

A round (or an extra) can carry a YouTube highlights video as well as its 3D replay, which is easier
to watch on a phone:

```json
{"round": 1, "...": "...", "replay": "https://f1.cetla.dev/replays/player/?race=2026-10-22-losail", "highlightsVideo": "https://youtu.be/VIDEO_ID", "results": [...]}
```

Every Watch and Replay button for that round then opens `/replays/?round=N`, which plays the
highlights with a **Watch the full race in 3D** button under them; the race page shows both
buttons. Without `highlightsVideo`, Watch opens the 3D viewer straight away as before.
(`highlights`, the list of short lines on a race page, is a different field.)

### A replay that isn't a round (preseason, testing)

A session outside the calendar, such as a preseason practice, goes in the season's `extras`, with a
link like a round's `replay`:

```json
"extras": [
  {"id": "preseason", "name": "Preseason practice", "short": "PRE", "circuit": "Lusail International Circuit", "country": "QA", "start": "2026-10-08T21:18:00-04:00", "replay": "https://f1.cetla.dev/replays/player/?race=preseason-2026"}
]
```

It is never counted: no results, no standings, no round number. `/replays/` shows it (leading the page
while the season has no race replays yet), marked "Not a points race". Watch opens it: a 3D replay straight in the viewer, a video on
`/replays/?watch=<id>`.
`short` is the few letters on its thumbnail. `id` is lower-case letters, digits and dashes.

### Schedule a round

```json
{
  "round": 3,
  "name": "Bahrain",
  "grandPrix": "Bahrain Grand Prix",
  "circuit": "Bahrain International Circuit",
  "country": "BH",
  "laps": 57,
  "lengthKm": 5.412,
  "start": "2026-10-20T20:00:00-04:00",
  "trackImage": "assets/tracks/bahrain.avif",
  "results": []
}
```

- `start` is ISO-8601 with the UTC offset (`-04:00` during US daylight time, `-05:00` after
  early November). Times display in the league time zone (`league.timezone`).
- `country` is a two-letter code; it drives the flag.
- A round with a past `start` and no results shows as "Results pending". Add
  `"status": "cancelled"` to a round that won't run.
- Track maps live in `assets/tracks/`. Rounds without one show a placeholder.

### Start a new season

Add an object to `seasons` with `"status": "active"` and set the previous one to
`"status": "complete"` (that's what crowns its champion):

```json
{
  "id": "season-3",
  "label": "Season 3",
  "year": 2027,
  "status": "active",
  "entries": [{"driver": "tastethebo", "team": "Williams"}],
  "rounds": []
}
```

`entries` (optional) lists the roster before any race is run; once results exist the roster
comes from them.

### Add a driver

Add them to `drivers`: `{"id": "newdriver", "name": "NewDriver", "code": "NEW"}`. `aliases`
lets an old gamertag resolve to the same driver.

### Check your edit

Data problems (an unknown driver id, two drivers in the same position, a `start` without a UTC
offset, an invalid time zone) are listed in a yellow banner when you run the site locally, or on
the live site when you add `?debug` to the URL (e.g. `https://f1.cetla.dev/?debug`). Bad results
are left out of every total until they're fixed, so one typo can't make the driver and team tables
disagree.

Every push that touches `data/` also runs the data tests on GitHub (Actions tab, "Check league
data"). To run them yourself with Node installed:

```bash
node --test tests/league.test.mjs tests/player.test.mjs
```

## Running locally

The pages load `data/league.json` with `fetch`, so open them through a local server rather
than `file://`:

```bash
python3 -m http.server 8000
# then visit http://localhost:8000/
```

## Code layout

```
index.html                 home page
schedule/ results/ standings/ drivers/ analytics/ replays/   one index.html per page
404.html                   GitHub Pages not-found page
data/league.json           all league data
assets/js/league.js        data model: loads league.json, derives standings and stats
assets/js/ui.js            page shell (header, nav, season picker, footer) + helpers
assets/js/pages/*.js       one script per page
assets/css/f1.css          design system
assets/css/pages/*.css     page-specific styles
assets/tracks/             circuit maps
replays/player/            F1 Pit Wall's 3D race viewer and its races (copied in from Pit Wall's export)
tools/add-mobile-player.mjs  puts the phone layout and the phone's sharp 3D picture into a newly copied viewer
tests/                     node --test unit tests: the data model, and the viewer keeping its phone layout
pages/, analytics.html     redirects from the old site's URLs
```

External resources: Google Fonts (Titillium Web), country flags from the `flag-icons` package on
jsDelivr, and Chart.js 4.4.1 on the analytics page.

Not affiliated with Formula 1, the FIA or any team.
