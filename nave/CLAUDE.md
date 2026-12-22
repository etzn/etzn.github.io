# The Overgrown Nave

Guidance for Claude Code when working in `nave/`.

## Run and edit

Open `index.html` in a modern browser. The app ships as one self-contained file with inline CSS, HTML, JavaScript, SVG and WebP artwork. There is no build step, package manager, external font download or backend. The GitHub Pages target is `https://etzn.github.io/nave/`. Opening a local copy uses a different storage context from the hosted site.

The script lives inside a block. Search for function names rather than relying on globals or line numbers. The `plates` declaration is a single multi-megabyte line. Exclude it from searches and diffs where practical. Keep the embedded artwork intact when editing unrelated code.

## Design priorities

- Any text can travel any route. Keep the text, its section boundaries, its memory records and its itinerary separate.
- Preserve the progression from recognition to unaided retrieval, the cost-based chunker and the FSRS model when changing presentation.
- **Practice is always available.** Time determines when a review can earn the next stamp. Practising early or replaying a stop must leave the itinerary and scheduled review time unchanged.
- Keep the travel-book look, warm paper, dark green ink, rust accents and illustrated approaches. The traveller moves as the player answers. There are no jumping controls or timed platforming challenges.
- **Places unlock as the player arrives.** Future stops are listed and mapped by name but cannot be opened. An unreached current stop shows only the opening stretch of its plate (`art(n,true)`). The full plate is the reward for finishing.
- Both colour themes are native, set through variables on `:root`. Keep page backgrounds flat and add a dark value for every new colour. Without them, browsers and extensions recolour the page themselves.
- Use real places in a defensible order. Label selected waypoints and imagined itineraries honestly. The artwork is an interpretation of each place. Keep route notes and links with the route data.
- Keep the app usable on a phone with the keyboard open. Respect reduced motion, maintain keyboard controls, and escape user text with `esc()` or assign it through `textContent`.

## Screens and flow

1. **Home** (`#home`, `renderHome`). Choose a preset or saved text, paste a new one, resume a journey or manage backups. A text appears under “Continue your journey” as soon as it has a route, even with zero stamps. New texts need at least four normalised words.
2. **Setup and journey** (`#pil`, `openText`, `toPil`, `renderPil`). Without a route, `#setup` shows the three choices. With a route, `#trip` shows the selected place, its illustration, the exercise or next review, the passport and section health. “Review & edit sections” is available before and after route selection. The source text has its own editor. Editing a preset creates a personal copy when saved.
3. **Play** (`#play`). The HUD, illustrated walk, lectern and task panel share one screen. “Rest” returns to the journey. Persisted section progress survives leaving, but the exact unfinished prompt is transient.
4. **Results** (`#end`). `completeSite` handles stops and replays. `endSession` handles practice and tests. `finishArt` displays the destination. “Onward” returns to the journey or offers practice if the next review is later. At journey’s end, the final stop offers a printable certificate.

## Routes, passport and artwork

| Route index | Route | Selected stops | Extent |
| --- | --- | ---: | --- |
| 0 | Camino Francés | 16 | Saint-Jean-Pied-de-Port to Santiago de Compostela |
| 1 | Philmont Trek | 6 | Abreu to the Tooth of Time, drawn from 2026 itinerary 9-6 |
| 2 | The Grand Tour | 11 | London to Naples, one imagined British itinerary |

`routes` holds names, regions, covers, source links, notes and `places` tuples of `[name, fact, longitude, latitude, imageIndex]`. Missing image indices default to the zero-based stop index. `drawBook` renders the map and passport. `routeMap` draws from `MAPS[route]`, a north-up window with `x=(lon-w)*kx`, `y=(n-lat)*k`, hand-placed labels in `lab` (one per stop, in order) and baked layers. The Camino and Grand Tour use Natural Earth relief, coast, rivers and borders. Philmont is a topographic sheet: 200-foot contours interpolated from the camp and summit elevations in Philmont’s 2017 UTM guide, so it is a sketch rather than surveyed terrain. Adding or moving a stop means updating `lab` (and `alt` for Philmont). Selecting a visited or current place changes `sel` for browsing. Later stops carry no `data-stop`. `where(p)` determines the actual next stop from `p.done.length` and `p.openAt`.

Initialisation builds `r.ids`, the stop lookup `BY` and the challenge lookup `CH`. IDs such as `r0s5` encode array positions. **Reordering routes or inserting stops can silently misidentify saved progress.** Migrate existing IDs, stamps and records when changing their meaning.

`plates` contains seven embedded WebP sheets. `art(n)` selects a row through CSS variables and `.painting`. Sheets 0–5 contain five rows each. Sheet 6 contains the three route covers, also used at individual stops.

| Image indices | Subject |
| --- | --- |
| 0–14 | Camino through Monte do Gozo |
| 15–19 | Philmont through Big Red |
| 20–29 | Grand Tour except Florence |
| 30, 31, 32 | Santiago, Tooth of Time, Florence |

`loadSite` builds the scene in `#walk`, a 2:1 frame that shows about two fifths of a plate and pans from its left edge to its right. `TRAVELLERS` holds one costume per route on a shared jointed figure. `pose` sets the joints for a point in the stride, and `mover`/`tread` animate the pan, the gait and the road together so planted feet do not slide. `stride` moves the traveller on correct word choices and initials. Written work advances after grading. `siteProgress` weights completed sections by token count and reserves part of recall progress for the final recitation. `scene` keeps distance monotone within a session and hands the target to `mover`, which updates `--walk` and `--road`. Reduced motion jumps straight to the target. Check crops at narrow and wide widths after changing a sheet.

## Text and memory

`RETIRED` holds withdrawn presets. `migratePils` copies one into the personal library if a journey with it has at least one stamp. `BUILTIN` contains the Scout Law, Scout Oath, Gettysburg Address, Macbeth’s “Tomorrow, and tomorrow”, The Tyger, Nicene Creed (2011), Confiteor (2011), Sanctus and Ave Maria. `lib()` supplies personal texts. `curText()` caches the current parse in `TX`. Invalidate that cache after changing boundaries.

- `parseText` preserves line and stanza ends, dash joins, verse/prose hints and forced breaks written as `//`. `chunkSpans` minimises length and boundary costs, including rhyme, refrain and sentence terms. `automatic` folds punctuation-only spans into neighbouring sections.
- `splitPassages` uses saved end offsets when available. Each passage is a half-open token range `[a,b)`. `renderCuts` and `setCuts` let the player tap the first word of a section to join it to the previous one, or another word to split there. Changes save immediately. Restoring automatic breaks removes the override and honours `//` again. The source text stays unchanged.
- Manual boundaries are keyed by the hash of the trimmed source. `passKeys` instead hashes normalised words per passage and adds an occurrence number for repeated passages. Identical passages can share memory across texts. Changed boundaries may produce new keys. `loadMem` also supports legacy per-text records and inheritance from the weakest overlapping legacy passages via `legacyParse`, `legacySplit` and `inherited`.
- FSRS-6 uses the default weights ported from py-fsrs. `review` updates a passage, `recall` estimates retention and `dueAt` gives the 90% point. Reviews under 24 hours use the short-term formula. `pState` distinguishes unseen, learning, secure and fading. A passage’s due time and the itinerary’s next eligible review are separate values.

## Exercises and scheduling

`startSession(mode, replaySite)` builds `S`. Modes are `site`, `practice`, `test` and `replay`. Only a successful advancing site session adds a stamp. `saveS` preserves the original help levels and introduction flags during replay while allowing memory reviews. `record` tracks visits, last visit, fastest time, fewest slips and best accuracy when available.

| Stop, counting from 1 | Challenge |
| --- | --- |
| 1 | `tap` — read each passage and choose successive words through archways |
| 2 | `fade` — choose words as earlier context disappears |
| 3 | `letters` — enter first letters |
| 4 | `write` — write each passage from memory |
| 5 | `recall` — first whole-text recitation, 90% final target |
| Later | Whole-text review, except nonfinal stops 7, 10, 13 and 16 when present, which use `random` section order |
| Final | Whole-text recall with a 100% target |

Later recall targets are 95% at stops 6–8 and 98% thereafter, with the final stop taking precedence. `finishWhole` checks each passage on the opening recitation. Any missed passage goes to remediation even when total accuracy meets the target. The subsequent final uses the target plus an extra-word limit.

After stop 5 and each later nonfinal stop, `completeSite` uses the earliest due time among reviewed passages, with a one-day minimum and successive caps of 1, 3, 5, 7, 10, 14, 21, 28, 35, 42 and 50 days, then 60. `remind` downloads an ICS reminder. At completion `openAt` is zero.

An early `site` request becomes `practice`. Practice prioritises introduced passages that are still learning or fading. With none due, `S.shortPractice` selects one to three passages ranked by recall and stability and skips the whole-text final. “Recite it all now” starts a separate `test`. Completed stops can be replayed through the passport.

## Grading and feedback

- `needs` and `next` prioritise queued fixes, opening recitation, introductions, drills and the final. `render` draws the current task. `showResult` updates help, XP and memory. The first eligible graded attempt drives the review. Repeated drills in the same session mainly adjust assistance.
- `makeChoices` draws distractors from the text using resemblance, past confusions and weak spots. A small fallback word pool fills missing choices. A hot word can trigger four arches even at the first stop.
- `grade` aligns normalised words by longest common subsequence. `same` rejects substitutions from the passage vocabulary, permits certain adjacent transpositions and applies stricter first-letter and ending checks for other typos.
- Written sections over 12 tokens split into two parts. Equal-width blanks conceal word lengths. Check waits for enough words, `trimOverflow` forgives correct continuation, and “I’m stuck” submits partial work. Whole-text recitation omits counts and blanks. Enter checks a passage, Ctrl/Cmd+Enter checks a whole text, and number keys select arches.
- `outcome` allows one slip per ten words on arch tasks, followed by short mends. Initials and written drills require a clean result. Slips wait for confirmation. Clean results advance automatically or on a lectern tap.
- `laterOK` allows one deferral per passage per session after a slip on levels 0–2 when at least three words and a third of the passage remain and other work exists. `comeBackLater` holds it for two tasks where possible without lowering help. `renderHeat` shades missed words by relative frequency.
- Web Audio synthesises steps, slips, chimes, bells and the play-screen drone. The HUD bell controls `SND`. Sound defaults on.

## Persistence, migration and sharing

Use `store.get` and `store.set` for normal reads and writes. Failed writes go into `temporary` and show a warning. The backup exporter includes temporary values. Browser storage is per origin. Moving from a local file to GitHub Pages or changing browsers may require a backup.

| Key | Contents |
| --- | --- |
| `mm-lib`, `mm-cur` | Personal texts and selected text ID |
| `mm-breaks` | Manual end offsets by source hash |
| `mm-pm`, `mm-mem-<hash>` | Passage memory and legacy per-text memory |
| `mm-pil` | Journey per text ID, including `v`, `route`, `done`, `openAt`, `rec` and `stamps` |
| `mm-hot`, `mm-conf` | Miss counts by passage and offset, plus confused word pairs |
| `mm-xp`, `mm-sound`, `mm-seen-arch` | XP totals, sound preference and first-use hint |

`migratePils` runs on startup and restore. It maps older journeys to version 3 on the Camino by completed-stop count, preserving old IDs in `legacy`. Migrated and skipped stops appear as visited without fabricated dates. Backup and restore copy all `mm-` keys, including obsolete keys.

“Change route” replaces the itinerary while retaining passage memories. “Start over” also removes current passage memory keys, which can affect other texts sharing those keys. `FEATURES.pickUp` controls the recovery shortcut. It marks earlier stops visited, raises help levels to match progress and seeds unreviewed memories from the writing milestone onward.

Hosted sharing encodes title and source text in a base64url `#share=` fragment. `takeShare` clears the fragment and reuses an existing text by hash or adds a copy. Route, manual offsets and progress stay local. Under `file:`, sharing copies plain text or selects it for manual copying.

## Verification

No test runner ships with the app. Syntax-check the inline script from the project root with Node installed.

```sh
node -e "const h=require('fs').readFileSync('index.html','utf8');process.stdout.write(h.split('<script>')[1].split('</script>')[0])" | node --check
```

For changes to progression, use a disposable browser profile and a short custom text with two sections.

1. Split, join, reload and restore automatic breaks. Check verse, dash joins and explicit `//` breaks.
2. Play through stop 5. Make a deliberate mistake, mend it and inspect Weak spots. Leave and resume mid-journey.
3. Record `done` and `openAt`. Practise early, replay and test. Verify neither value changes. Advance a test clock to the due time and earn the next stamp. Philmont is the shortest full route.
4. Check a random-order stop on a longer route, the final 100% target, certificate printing, backup restoration and migration from a version 2 save.
5. Inspect the illustrated walk, route cards, text input and keyboard focus on desktop and mobile, including reduced motion. A simulated session cannot verify layout or animation.
