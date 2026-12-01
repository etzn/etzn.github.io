# CLAUDE.md

Guidance for Claude Code when working in `nave/`.

## Project overview

**The Overgrown Nave**: a game for memorising arbitrary text (prayers, poems, speeches) by heart. Each text is a *pilgrimage* across a night map of Europe. Each church on the route asks a little more of your memory: archways (multiple choice), then first letters, then writing it out, then whole-text recitation from memory. Correct answers raise the church brick by brick. Later stages open only once the text starts to fade, so the map tracks spaced repetition.

Served at `https://etzn.github.io/nave/`. A single file (`index.html`) with no build system, dependencies or package manager. The only external resource is Google Fonts (Cormorant Garamond, UnifrakturMaguntia). Open the file directly in a browser to run it.

## Architecture

Inline `<style>`, an inline SVG scene, the HTML screens, then one `<script>` wrapped in a `{ }` block (nothing leaks to `window`). Sections in the script are marked `/* ---------- name ---------- */`:

- **shape helpers**: `box`, `tri`, `lan` (lancet arch), `rnd`, `dome`, `circ`, `spin` (Gaudí spindle), `rose`. All use absolute coordinates in a 1000×1000 viewBox with the ground at y=930. Don't use `transform` on stone shapes: brick hit-testing relies on `isPointInFill` in user space.
- **the pilgrimage**: `SITES` (11 real churches: name, map label, lon/lat, label offset, fact, `draw()` returning `{s: stone, w: windows, k: sky holes, g: glass, r: ribs, d: deco}`). A stone entry can be `[path, 'tile'|'lead'|'ochre'|'rock']`. The route structure: `LEGS` (stage 1 = Tintern, Salisbury, Mont-Saint-Michel; then a fork; then Florence, Rome; then Hagia Sophia), `FORK` (`north` and `south` roads), and `CH` (the challenge kind for each site: `tap`, `letters`, `write`, `recall`, `random`, plus a threshold `thr`). `where(p)` works out a pilgrimage's next stop, fork choice, lock state, or completion.
- **memory model**: FSRS-6 with its default weights, ported from py-fsrs. `review(m, grade, now)`, `recall(m, now)` (chance of recall), `dueAt(m)` (the moment recall reaches 90%). Same-day reviews (under 24h) use the short-term formula. A passage is "fading" when recall is below 0.9.
- **texts and passages**: `BUILTIN` presets plus `lib()` user texts. `parseText` keeps line and stanza ends and detects verse. `splitVerse` / `splitProse` cut passages: couplets for verse, sentences for prose, with long sentences broken at a comma or dash. Each passage's memory is keyed by a hash of its own words (`TX.pk`), so editing one passage resets only that passage.
- **scene**: builds the night scene, `loadSite(id)` draws a church as a ghost outline, a masked building and a brick clip, `computeBricks()` lists the bricks inside the stone, `setBricks(n)` lays them, `scene(p)` maps progress 0–1 to bricks, fog, stars and the restored state. Tintern uses ivy clearing (`ivy: true`) instead of bricks.
- **screens / map**: setup screen (text chips, route strip, passage-state cells, a collapsible editor), the atlas (equirectangular map from the `LANDS` polygons; `proj(lon, lat)`), end screen.
- **grading**: `grade(origToks, typed, vocab)` lines up the typed text against the original word by word (longest common subsequence). Typo forgiveness (`same()`) never accepts a word that appears elsewhere in the text, and requires the first letter and the ending to match.
- **session**: `startSession(mode, replaySite)`, where mode is `site`, `practice`, `test` or `replay`. `needs(i)` decides whether a passage still needs work for the current church kind. `next()` picks the next task: mend-the-slip fixes first, then the opening whole-text recitation, new passage introductions, ready drills, and finally the whole-text final. `render()` draws a task: intro, archways (levels 0–1), first letters (level 2), write it out (level 3, split into halves past 12 words), fix, whole. `showResult()` applies the outcome (`outcome()`: 2 clean, 1 good enough, 0 hold, −1 step back), XP and memory review, then a glow that moves on by itself. `completeSite()` records progress and sets the road's opening time (capped at 1 day after Mont-Saint-Michel, 5 days after the fork, 21 days after Rome).
- **wiring**: event listeners; everything is bound inside the block.

## Storage (localStorage, all keys prefixed `mm-`)

`mm-lib` user texts · `mm-cur` selected text id · `mm-pm` passage memory by passage key · `mm-mem-<hash>` legacy per-text memory (read for migration only) · `mm-pil` pilgrimage per text id (`done`, `road`, `openAt`) · `mm-sites` the all-texts collection of raised churches · `mm-conf` confused word pairs (feeds the trap archways) · `mm-xp` totals by day. Backup and restore in the setup screen copies every `mm-` key. Always go through `store.get` / `store.set`, which swallow storage errors.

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
