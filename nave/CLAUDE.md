# CLAUDE.md

Guidance for Claude Code when working in `nave/`.

## Project overview

**The Overgrown Nave**: a game for memorising arbitrary text (prayers, poems, speeches) by heart. Each text is a *pilgrimage* across a night map of Europe. Each church on the route asks a little more of your memory: archways (multiple choice), then first letters, then writing it out, then whole-text recitation from memory. Correct answers raise the church brick by brick. Later stages open only once the text starts to fade, so the map tracks spaced repetition.

Served at `https://etzn.github.io/nave/`. A single file (`index.html`) with no build system, dependencies or package manager. The only external resource is Google Fonts (Cormorant Garamond, UnifrakturMaguntia). Open the file directly in a browser to run it.

## Architecture

Inline `<style>`, an inline SVG scene, the HTML screens, then one `<script>` wrapped in a `{ }` block (nothing leaks to `window`). Sections in the script are marked `/* ---------- name ---------- */`:

- **shape helpers**: `box`, `tri`, `lan` (lancet arch), `rnd`, `dome`, `circ`, `spin` (Gaudí spindle), `rose`. All use absolute coordinates in a 1000×1000 viewBox with the ground at y=930. Don't use `transform` on stone shapes: brick hit-testing relies on `isPointInFill` in user space.
- **the pilgrimage**: `SITES` (14 real churches: name, map label, lon/lat, label offset, fact, `draw()` returning `{s: stone, w: windows, k: sky holes, g: glass, r: ribs, d: deco}`; a stone entry can be `[path, 'tile'|'lead'|'ochre'|'rock']`). The route: `BRITAIN` (Tintern, Salisbury, Durham, Walsingham, Canterbury, one sitting), then Mont-Saint-Michel (the crossing), then `FORK` (`north`/`south`), then Florence, Rome, Istanbul. `CH` gives each church its kind: `tap` (first arches), `fade` (arches with earlier words fading), `letters` (first letters), `write` (passage by passage; with `thr`, also a whole-text final), `recall` (whole text first, drill the slips, recite again at `thr`), `random`. `where(p)` gives the next stop, the fork, lock state or completion. Each leg end (`LEG_ENDS`) sets `openAt` to the text's first fade, capped by `CAPS` (Canterbury 1 day, Mont-Saint-Michel 3, Cologne/Barcelona 5, Rome 21). `migratePils()` maps old three-church saves onto this route (`v: 2`).
- **memory model**: FSRS-6 with its default weights, ported from py-fsrs. `review(m, grade, now)`, `recall(m, now)` (chance of recall), `dueAt(m)` (the moment recall reaches 90%). Same-day reviews (under 24h) use the short-term formula. A passage is "fading" when recall is below 0.9.
- **texts and passages**: `BUILTIN` presets plus `lib()` user texts. `parseText` (the chunker's word splitting) returns words, line and stanza ends, `forced` breaks from `//` (inline or alone on a line), dash-joined words (`glued`, shown without a space) and verse/prose. `chunkSpans` cuts passages by lowest total cost (break costs plus a length cost around a target, with rhyme, refrain and sentence-boundary terms); it is a port of chunker.js. Each passage's memory is keyed by a hash of its own words (`TX.pk`), so editing one passage resets only that passage. `legacyParse`/`legacySplit` keep the previous splitter only so `loadMem` can carry old progress over: a new passage with no record inherits the weakest record of the old passages it overlaps.
- **scene**: builds the night scene, `loadSite(id)` draws a church as a ghost outline, a masked building and a brick clip, `computeBricks()` lists the bricks inside the stone, `setBricks(n)` lays them, `scene(p)` maps progress 0–1 to bricks, fog, stars and the restored state. Tintern uses ivy clearing (`ivy: true`) instead of bricks.
- **screens / map**: `#home` (pilgrimages under way as cards, untouched texts as chips, your own text box, backups) and `#pil` (one text's pilgrimage: the map, a countdown when the road is shut, a detail card for the selected stop with its action, passage-state cells, the text editor, start over / pick up from here). The map is one equirectangular projection (`LANDS`, `proj`); `VIEWS` frame it (Britain, western Europe after Canterbury, all of Europe after Rome) and `setView` keeps dots and labels the same size on screen at any zoom. The first time a pilgrimage is opened after Canterbury, the map zooms out from Britain (`p.revealed`). `remind()` downloads a calendar file for the opening time. There is no explanatory text about mechanics anywhere: players find them in play. The two arch steps carry no label (only a one-time "Which way continues the text?"); first letters and writing-out keep theirs.
- **grading**: `grade(origToks, typed, vocab)` lines up the typed text against the original word by word (longest common subsequence). Typo forgiveness (`same()`) never accepts a word that appears elsewhere in the text, and requires the first letter and the ending to match.
- **session**: `startSession(mode, replaySite)`, where mode is `site`, `practice`, `test` or `replay`. `needs(i)` decides whether a passage still needs work for the current church kind. `next()` picks the next task: mend-the-slip fixes first, then the opening whole-text recitation, new passage introductions, ready drills, and finally the whole-text final. `render()` draws a task: intro, archways (levels 0–1), first letters (level 2), write it out (level 3, cued "What comes next?", split into halves past 12 words), fix, whole. Write-out and fix tasks show one equal-width blank per word in the trail (equal so they don't hint at word length) and a `Check · n/N` button that does nothing until n ≥ N (red when over; correct overflow is forgiven by `trimOverflow`); plain Enter checks; "I'm stuck" submits as is, so missing words become slips to mend. The whole-text recitation has no blanks, counter or word count. `showResult()` applies the outcome (`outcome()`: 2 clean, 1 pass with slips (arch steps only: one slip per 10 words, after which each slipped spot is mended with a short arch run), 0 hold, −1 step back; first letters and writing out need a clean run), XP and memory review, then a glow that moves on by itself. `completeSite()` calls `record()` (per-church stats in the pilgrimage's `rec`: runs, last visit, best accuracy, fewest slips, quickest time; `S.slips` counts slips over the session), records progress and sets the road's opening time (capped at 1 day after Mont-Saint-Michel, 5 days after the fork, 21 days after Rome).
- **wiring**: event listeners; everything is bound inside the block.

## Feature switches

`FEATURES` near the top of the script turns beta-only features on and off per deployment. `pickUp` controls "Pick up from here" (when false, the pilgrimage page only offers Start over).

## Moving players

Deploying never wipes progress (it lives in each player's browser for this site). Lost or moved progress: "How it works, and backups" has Copy backup / Restore, and "Pick up from here", which marks a pilgrimage done up to a chosen church and counts every passage as learned today.

## Storage (localStorage, all keys prefixed `mm-`)

`mm-lib` user texts · `mm-cur` selected text id · `mm-pm` passage memory by passage key · `mm-mem-<hash>` legacy per-text memory (read for migration only) · `mm-pil` pilgrimage per text id (`done`, `road`, `openAt`, `revealed`, `rec` per-church stats) · `mm-sites` the all-texts collection of raised churches · `mm-conf` confused word pairs (feeds the trap archways) · `mm-xp` totals by day. Backup and restore in the setup screen copies every `mm-` key. Always go through `store.get` / `store.set`, which swallow storage errors.

## Key design decisions

- Learning-science basis: retrieval over recognition, help that fades per passage, spacing judged by FSRS (not by guessing whether the player crammed), targeted remediation (mend only the slipped words), trap archways from lookalike words in the text and from the player's own past confusions. Only real words from the text are used as traps; never invent wrong forms.
- Only the *first* graded attempt at a passage in a session counts as a memory review; later attempts only change its help level. Replays count as reviews, but never change help levels or the route.
- Nothing disappears before the player can read it: slips wait for Continue; only clean results move on by themselves (Enter or a tap on the lectern skips the wait).
- Mobile first: typing tasks sit right under the text box so the phone keyboard doesn't cover the blanks; hover styles only apply on devices with a mouse (`@media(hover:hover)`).
- Night palette in both themes. Shown text is escaped (`esc`) or set with `textContent`, never written into the page as raw HTML.

## Testing

No test suite. Changes were checked with headless Chromium (Playwright) bot scripts that play full sessions from the game's own state (correct archway, first letter, or text), with occasional deliberate mistakes, and that fake the clock (`Date.now` offset) to check fading and road opening. After any edit, at minimum syntax-check the script block with `node --check`, then play a pilgrimage through to Mont-Saint-Michel.

## Open ideas (not built)

Different rules for the two roads (precision vs stamina); later stages testing other skills (starting anywhere, what comes before, timed fluency, recitation aloud with self-marking); Jerusalem as the finale (perfect cold recitation after the longest gap), with Constantinople and Qadisha on a second map; a section layer (stanzas or paragraphs) between passages and the whole text for long texts.

## End screen and map
When the next church is open, the end screen leads with "Onward to X": it opens the map with X selected and the new road drawn gold (`toPil(focus, from)`), and the player starts from there. "The map" opens the map on the church just finished. On the map, a finished church shows its record and offers "Return to X" (replay) and "Linger at X" (hides the page to show the restored building; `linger()` / `unlinger()`).

## Home cards
Each pilgrimage under way is a full-width card with a small blueprint-style line drawing on its right (`tileArt`) of the church it is at, or ended at: outlines only, never filled or showing progress, cropped square to the building via `getBBox`. To its left are the title and one status line: the church's name, a live countdown while the road is closed, "A fork in the road", or "Journey's end". The status line never names the fading mechanic.

## Come back later, and hot spots
After a slip in a step-by-step passage (arches or first letters, levels 0–2), a small "Come back later" link appears if at least a third of the passage, and at least 3 words, are still to go, and some other passage still needs work (`laterOK`). It stays until the passage ends. Taking it counts as a miss for FSRS (first attempt of the session) without stepping the help level down, and sets the passage aside for at least two other tasks (`v.hold`; `next()` skips held passages while anything else is available). Once per passage per session (`S.held`).

Every missed word is recorded in `mm-hot`: `{passageKey: {offsetInPassage: count}}`, from arch slips, first-letter misses, and missed words in typed passages and mends. Keyed by passage so edits elsewhere don't scramble it. `makeChoices` gives a hot word an extra, closer trap (four arches even at Tintern). Shown as the weak-spot heat map (below).

## Sharing a text
"Share this text" (top right of the pilgrimage screen) makes a link `…/nave/#share=<base64url of {"t":title,"x":text}>`, via the system share sheet where there is one, otherwise the clipboard, otherwise a selectable box in the text panel. Opening such a link (`takeShare`, also on `hashchange`) clears the hash, adds the text to `mm-lib` (or opens your copy if a text with the same hash exists) and goes to its map. No server; long texts make long links. Links only work from the GitHub Pages copy, not from the artifact preview.

## Sound
All synthesised with Web Audio, nothing downloaded (`SND`, `tone`, `sfx`): a soft pentatonic note per correct word climbing through the passage, a low thud on a slip, a two-note chime when a passage or mend comes out clean, a three-stroke bell (bell partial ratios) when a church is raised, and a quiet low drone (detuned organ fifth through a slowly swept low-pass) while on the play screen. The bell icon in the play HUD toggles it; the choice is kept in `mm-sound` (default on). The AudioContext is created on first use, which is always after a tap.

## Weak spots
A "Weak spots" panel on the pilgrimage screen (hidden until there is data) shows the text with each word shaded red by its `mm-hot` count relative to the worst word (`renderHeat`, run on every `toPil`).
