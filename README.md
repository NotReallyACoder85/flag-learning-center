# Flag Learning Center

Phone-first web app that teaches our 5th-grade flag football offense: formations, routes, play calls, and how plays beat Cover 3, Cover 2 and Man. Built for the Lake Nona Rams.

**Live app:** https://notreallyacoder85.github.io/flag-learning-center/

Requirements: [docs/BRD.md](docs/BRD.md). Review list for the coach: [docs/REVIEW-CHECKLIST.md](docs/REVIEW-CHECKLIST.md). Visual/behavior reference: [docs/reference/prototype-v2.html](docs/reference/prototype-v2.html).

## What lives on this site

One repo, one site, one folder per tool. Each tool has its own link, so you can send people only what they need.

| Tool | Folder | Link | Status |
|---|---|---|---|
| Learning Center | the app itself (`index.html`, `src/`) | [/flag-learning-center/](https://notreallyacoder85.github.io/flag-learning-center/) | Live |
| Coaches' lineup board | `public/lineups/` | [/flag-learning-center/lineups/](https://notreallyacoder85.github.io/flag-learning-center/lineups/) | Ready, live after the next deploy |
| Playbook | `public/playbook/` | `/flag-learning-center/playbook/` | Planned, not added yet |
| Offer letters | `public/offers/` | `/flag-learning-center/offers/` | Planned, not added yet. Must be password protected first |

To add a tool, put its finished page at `public/<name>/index.html` and publish. The Learning Center's offline mode leaves those folders alone.

**This repo is public.** Anyone can read every file in it, even ones with no link. Never commit player names, photos or the roster. A page that needs them must keep them locked: the lineup board holds none, and loads them from its database only after the coaches' password.

`public/lineups/index.html` is a finished build, so don't edit it by hand.

## Run it

```bash
npm install
npm run dev      # local dev server
npm test         # unit tests
npm run build    # production build into dist/
```

## Folder map

| Path | What lives there |
|---|---|
| `src/data/` | Coach-editable JSON: formations, routes, plays, settings. No code changes needed to edit these. |
| `src/engine/` | Pure logic with no DOM: call parsing, scene building, defenses, result evaluation. |
| `src/ui/` | Rendering and interaction. |
| `src/styles/` | CSS and bundled fonts. |
| `tests/` | Unit tests and the formation x defense x motion sweep. |
| `public/` | Icons, manifest, files copied as-is. |
| `scripts/` | `deploy.sh`, and `playbook-pdf/` (the tools that turned the coach's PDF into `playbook.json`). |
| `docs/` | BRD and reference prototype. |

## Editing the playbook

- Playbook plays (the Playbook tab) are in `src/data/playbook.json`: the coach's 2x2 Attack System plays. Each play has a formation, optional motion, and a drawn route for each receiver (`points` are lateral yards toward his own sideline, then yards deep). To change a route, edit its `points`. To add a play, copy an existing one and give it a new `id`.
- Draw Up's "More routes" (the Route Lab): the Specials and Double moves templates are in `src/data/routelab.json`. Each has a `stem` (yards straight up first, or null) and `steps` (moves after the stem). Stem and Break limits are in the same file.
- The 13 call-coded plays (like `Dubs 21129 Y Cross`) are in `src/data/callbook.json`. The call quiz, Read the defense and the concept cards use them.
- Tune a route: edit its `points` in `src/data/routes.json` (lateral yards, depth yards).
- Move a formation: edit `src/data/formations.json`.
- Quiz length and app name: `src/data/settings.json`.
- How far zone defenses lean toward the strong side (Trips, Quads, or motion that makes trips): `overload` in `src/data/settings.json` (`pxPerReceiver`, `maxPx`). Set both to 0 to turn it off.
- Wording of the tell and result callouts, and the quiz cheers: `src/data/copy.json`.
- Concept cards (Train tab): `src/data/concepts.json`. These are a first draft for the coach to edit.
- Route descriptions (shown after a route quiz answer): the `blurb` on each route in `src/data/routes.json`.
- Coach teaching points to keep in the app: [docs/COACH-NOTES.md](docs/COACH-NOTES.md).
- Ranks, XP per answer, and how hard Beat the Coverage is (`beat.thresholds`, in yards of separation): `src/data/settings.json`.

## Publishing changes

The site is served by GitHub Pages from the `gh-pages` branch. After you change something and commit it to `main`:

```bash
git push
npm run deploy     # runs the tests, builds, and publishes. Live in a minute or two.
```

`npm run deploy` refuses to run with uncommitted changes, so what is live always matches a commit.

Optional upgrade: automatic deploys on every push. That needs a GitHub Actions workflow file, and GitHub only lets a token push one after `gh auth refresh -s workflow` is run once. Until then, `npm run deploy` does the same job by hand.

## Drawing your own routes

In Draw Up, pick a receiver, open the **Draw** tab and tap **Draw a route**. Tap the field once per point (up to 8), choose **Straight** or **Curved**, then **Done** (or Undo point / Cancel). Every route, drawn or not, has an **End** choice: **Arrow** (keep running) or **Circle** (sit in that spot). Drawn routes are saved with the play in My Plays and show on wristbands and the coach call sheet. The field lies flat while you draw.

## Wristband sets

The Wristband tab (next to Playbook) builds arm band sets. A set is 3 inserts, each 4.25" x 2", and each insert is a card of 6 plays (3 across, 2 down), 4 plays beside a narrow route tree column, or the full route tree (number, name and a small picture), so one set holds up to 18 plays (fewer when an insert carries the route tree), numbered 1 to 18. Tap an empty slot to pick a play from the Playbook, My plays, or the play on the field. Drag a play to a new slot and the plays in between shift over (drag to #1 and everything else moves down one); drag it off the inserts to remove it, and Undo brings it back. On a phone, tap a play to select it, then tap where it should go, or tap Remove. The Playbook also has an "Add to wristband" button. Play names are hidden by default so diagrams are bigger. The set picker and options (names, color, route pictures) sit in a collapsed "Set options" section at the bottom. Sets are saved on this device, and you can keep several (for example one per opponent). Print puts every insert of the set, times the number of sets, on a letter sheet at true size: 5 inserts per page upright, 8 sideways. Black and white is the default because it prints best. In the print dialog set Scale to 100% and turn off headers and footers. **Coach call sheet:** the same section has a Print call sheet button that makes one letter page with the same plays in the same order (3 across, 6 rows, matching the inserts), each with its number, diagram, formation, motion and the route every receiver runs.

## Enlarge the field

The expand button in the corner of the field (or the F key) opens the field full-window, with Play, the defense choices and the previous/next arrows. Esc or the close button goes back. It is available in the Playbook and in Draw Up.

## Install and offline

The built app is a PWA. After the first visit it works with no internet, and on a phone it can be added to the home screen (iPhone: Share, Add to Home Screen. Android: menu, Install app). The service worker is generated by `vite.config.js` on every build and lists every file, so there is nothing to maintain by hand. It only runs in the built app, not in `npm run dev`.

To test it: `npm run build && npm run preview`, open the page in Chrome, then stop the server and reload.

## More

Ideas for making it more fun for the kids live in [docs/IDEAS.md](docs/IDEAS.md).

## Notes

- This folder lives outside iCloud Drive on purpose: iCloud can corrupt a git repo with sync conflicts. GitHub is the backup.
