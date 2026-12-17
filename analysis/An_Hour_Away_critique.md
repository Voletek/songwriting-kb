# An Hour Away — Professional Critique

**Date:** December 17, 2026
**Version analyzed:** RAW first draft (`songs/standalones/An_Hour_Away_RAW.md`): the writer's first pass of a new, personal, first-person song for the user about being on call, the hour-plus commute, and being an hour from the people he loves. Lo-fi indie rock ballad with ambient post-rock swells, B minor, 74 BPM, 4/4, solo male. Not rendered.
**Analyzer:** Critic agent (SOP 02 — Full Multi-Layer Model: Layers 1 + 2 + 2.5 + Calibration, plus the Viral Readiness layer used for the user's recent songs; Layer 3 skipped)
**Album context:** Standalone — men's vulnerability lane (Formula 1), aimed at on-call workers and long-commute parents on short-form video.

**Thesis (stated in the file):** A man on call drives over an hour each way for a job that never fully lets him go, and the distance itself becomes the fear: if the people he loves ever need him, he is an hour away.

**Timing basis:** 74 BPM in 4/4, one bar = 3.24 s. The file plans one bar per sung line. Length Target in the file: 3:00-3:45, intro ≤ 15 s, hook ≤ 1:00.

**Deterministic aids (run on this file, uncommitted):**
- `tools/validate-song.py --strict`: PASS (0 failures, 0 warnings). Style 957/1000, Lyrics 3,244/5,000, 21 exclusions, 26 style descriptors (INFO).
- Python `len()` on the extracted fields: Style 957, Exclusions 279, Lyrics 3,244 (from `[Title:` through `[End]`).
- `tools/estimate-runtime.py --bpm 74`: **2:49 at 1.0 bar per line** (first chorus ~0:42) and **4:13 at 1.5 bars per line** (first chorus ~1:03). The 1.0 figure is under the 3:00 floor; the 1.5 figure is over 3:45.
- `tools/lyric-lint.py` (heuristic mode, no `pronouncing`): 10 sections, 52 sung lines, 1 line flagged at 13 syllables, 0 at 16+, 0 clichés. The flagged line ("If something goes wrong — while I'm stuck in this lane") counts 11 by hand, so that flag is a heuristic false positive. By hand, "And the answer never changes — it's always too slow" is 13 and is the one real long line.
- V6 tag check against `references/V6_TAG_REFERENCE.md`: every tag used (`Drone`, `FX / Texture`, `Kick`, `Dry / Close-Mic`, `Half-Spoken`, `Swell`, `Cut`) is in the dictionary. No pipe notation, no `[Tag Vocabulary]` block, no v5.5 global tags.

---

## Core 12-Category Scores

| Category | Score | Notes |
|---|---|---|
| Hook | 9/10 | "I'm an hour away" is a five-syllable confession that IS the emotional state, sung as the first line (~0:03-0:07) and ending on the open, holdable vowel of "away"; it returns in lines 1, 2, 4 and 6 of every chorus and turns to "and I'm on my way" at the end, with "All this love — and it don't drive any faster" as a textable second hook. |
| Lyrics | 8/10 | The verses show instead of tell (phone face-up on the nightstand, the creak by the kids' door, the plate in foil, the goodnight that freezes on a gas-station screen), but "You mumble drive safe — and you're gone" can be heard as her leaving or dying, "Hands on the wheel — still shaking from the day" is the one generic line, and the daily drive in traffic gets only one line ("Brake lights for miles"). |
| Prosody | 8/10 | Lines run 5-11 syllables with em-dash breaths in natural places, and the chorus identity rhymes on "away" are the deliberate hook repeat; one real 13-syllable line in Pre-Chorus 2, and Verse 2 lines 1 and 5 run 10 syllables against 7 in Verse 1, so Suno's reused verse melody will crowd them. |
| Arc | 8/10 | Verse 2 adds the cost at home ("You don't even sigh anymore") and the body giving out, Pre-Chorus 2 answers Pre-Chorus 1's question ("it's always too slow"), the bridge is a real turn, and the final chorus moves from fear to return; the regular dark-both-ways commute (the user's first ask) never becomes its own beat in the story. |
| Structure | 7/10 | Lean and well ordered (cold-open hook, chorus by ~0:42-0:49, 5-line bridge), but the length depends on instrumental bars that exist only in the Production Notes timing plan: nothing in the lyric field tells Suno to play a guitar break after Chorus 1, a bar of air after the bridge, or the two-bar lead on D after the Final Chorus, so the most likely render runs short or the gaps land in random places. |
| Originality | 8/10 | On-call plus commute distance is rarely sung, and "The only hour nobody needs me / Is the same hour that keeps me from you" is a fresh, true paradox; "Leave the porch light on" and "Brake lights for miles" are familiar road-song images. |
| Singability | 8/10 | Short chorus lines on "away" sit easily in the voice and can be hummed after one listen; "it don't drive any faster" flows; the one 13-syllable line and the two 10-syllable Verse 2 openers are the only dense spots at one bar per line. |
| Commercial Viability | 8/10 | A clearly named audience, a hook in the first seven seconds, a chorus inside a minute and a 3:00-3:45 target fit short-form well; the runtime is uncertain (2:49-4:13) and there is no single big sonic moment to cut a clip on, only the bridge re-entry. |
| Genre Alignment | 8/10 | Honours lo-fi indie's formal and behavioural rules (worn clean guitar, tape warmth, close imperfect male vocal, slow steady pulse) and post-rock's swell-not-drop growth; "lo-fi" as the genre anchor slightly works against the planned ff final chorus, since Suno tends to keep lo-fi renders small. |
| Arrangement/Production | 7/10 | The arc on paper is strong (drone and tick throughout, bass in at the pre-chorus, drums only in choruses, bridge stripped, cut at the end), but the parts that make it distinctive are not choreographed in the tags: the brushed kit is tagged as plain `Drums In`, Chorus 1 and Chorus 2 have the same instruments, the post-rock lead guitar never enters, and the phone buzz rests on one generic `FX / Texture In`. |
| Accent/Voice Coherence | 8/10 | One plain-spoken working man alone in a car, consistent from "Cold seat — cold coffee" to "still coming home"; the single "it don't" reads as tired speech rather than a dialect, and one voice with no harmonies is the right persona choice (Moore: song character alone). |
| Emotional Intelligence | 9/10 | It expresses exhaustion and fear without melodrama, names nothing worse than "If something goes wrong", gives the partner "I'm not tired of you — I'm just tired" (generous to both of them), and ends on endurance and love with no fake fix: still on call, still an hour away, on his way. |

### COMPOSITE SCORE: 8.0/10
(96/12 = 8.0). Structure (7) and Arrangement/Production (7) are below the 7.5 revision threshold, so the final version needs the fixes below and a re-score.

---

## Advanced Assessments

| Assessment | Score | Notes |
|---|---|---|
| Functional Layers (Moore) | 8/10 | All four layers are present and breathe: the tick works as the explicit beat in the drumless verses, bass enters at the pre-chorus and leaves for the bridge, guitar is the harmonic filler throughout, and the voice plus the planned lead guitar carry the melody; the lead guitar layer is planned but untagged. |
| Soundbox & Proxemics (Lacasse) | 8/10 | Distance follows meaning: intimate whispered cold open → intimate verses (dry, close) → public echoing chorus belts → intimate half-spoken bridge in the "car" → public final chorus → a dry, close last line; the one static spot is that both choruses are staged at the same distance. |
| Musemic Signification (Tagg) | 8/10 | Minor mode, a highway drone (the hour of road), a turn-signal tick (time he can't speed up) and a phone buzz (dread) all signify the right things, and swells that never explode say "keep driving"; the risk is that Suno reads the tick as a metronome or hi-hat and the buzz as noise. |
| Scope of Vision (Dodge et al.) | 7/10 | It stays inside the user's proven Formula 1 lane, so the risk is modest; it reaches beyond it by building the arrangement out of the commute itself (drone, tick, buzz) and by making the distance, not the job, the subject. |
| Skip Test (A&R) | 8/10 | No 15-second window without new information: every chorus changes lines 2-3, the bridge turns, the outro adds new lines; the soft spot is the straight drop from Chorus 1 into Verse 2 (both choruses identical in production, no planned guitar break actually tagged). |

### ADVANCED COMPOSITE: 7.8/10
(39/5)

---

## Viral Readiness

Scored 1-10 on the criteria used for the user's recent songs, with relatability added because this song is aimed at a named audience. These are Tier 3 platform heuristics, not measured outcomes.

| Criterion | RAW | Notes |
|---|---|---|
| Hook timing (hook in the first 15-20 s) | 9/10 | Whispered "I'm an hour away" at ~0:03-0:07 right after the phone buzz. One point off for an untested risk: Suno sometimes treats `[Intro]` as instrumental and drops or mumbles a lyric placed there [Tier 3, not logged in this repo]; if it does, the hook still arrives at ~0:42-0:49. |
| Clip-able moment (10-20 s that works on its own) | 7/10 | The file names the bridge into the Final Chorus (~2:13-2:40) as the clip: "The only hour nobody needs me / Is the same hour that keeps me from you / I'm not tired of you — I'm just tired", then the band returns on "Leave the porch light on". It is the right moment, but the bar of air that makes the re-entry land is not tagged, so Suno may run the bridge straight into the chorus. |
| Chantability / repeatability | 8/10 | Five-syllable hook, five times per chorus, on an open vowel; easy to sing along in a car. It is a sing-along, not a scream-along, which fits the song. |
| Relatability / caption-ability | 9/10 | "All this love — and it don't drive any faster" and "I'm not tired of you — I'm just tired" are on-screen-caption lines; nurses, medics, IT on-call and long-commute parents can stitch it with their own dashboard or 3 a.m. phone footage. |
| Dark-moment safety | 9/10 | No self-harm and no crash; "If something goes wrong" stays unnamed. "Window down in the cold — just to stay awake" admits drowsy driving honestly without making it look brave, so no crisis note is needed. |

### VIRAL READINESS COMPOSITE: 8.4/10
(42/5)

---

## Suno Optimization Assessment

**Current Style approach:** genre first (lo-fi indie rock ballad + emo + ambient post-rock), key, BPM, sound motifs, guitar/bass/drum palette, arc, mood, production, solo male vocal identity, structure summary, audience line. 957 chars.
**Compliance:** PASS (validator strict, 0 failures, 0 warnings).
**Optimization verdict:** COULD IMPROVE (2 dimensions SUBOPTIMAL).

### 7-Point Dimensional Check

| # | Dimension | Current Choice | Assessment | Notes |
|---|---|---|---|---|
| 1 | Genre | Lo-fi indie rock ballad, emo undertones, ambient post-rock swells | CORRECT | "Male vulnerability → lo-fi indie, emo" (`MUSIC_PRODUCTION_THEORY.md`); post-rock swell signifies endurance. Three genre words is one more than the 70/30 rule likes, but emo reads as vocal colour, not a second genre. |
| 2 | Key / Mode | B minor, final line touches D | CORRECT | Minor is the right primary cue (Eerola, Friberg & Bresin) for a song that solves nothing; B2-F♯3 verses and D4-E4 belts put the strain where the lyric needs it. |
| 3 | BPM | 74 | CORRECT | Inside the 70-85 vulnerability band and close to a real turn-signal rate, so the tick sounds like a blinker. |
| 4 | Instruments | worn clean electric guitar, round bass, soft brushed drums, layered guitars, drone, tick, phone buzz | SUBOPTIMAL | The Style names brushed drums and a lead guitar, but the lyric tags bring in generic `Drums` and never bring in the lead, so the two are left to chance. A "turn-signal tick on every beat" can come out as a metronome click or hi-hat [Tier 3]. |
| 5 | Vocal style | solo male, mid-low baritone, breathy, close-mic, slight cracks, weary verses to strained echoing belts | CORRECT | Matches Formula 1 and the arc; `female vocals, duet, choir, gang vocals` in Exclude protect the "alone in the car" persona. |
| 6 | Era/Production | "Bedroom-recorded intimacy, modern lo-fi warmth", tape saturation | CORRECT | No era needed; modern lo-fi warmth is the right mix character. |
| 7 | Space/Mood | "reverb-washed", "ambient wash", "Weary, aching, tender, enduring", "Bedroom-recorded intimacy" | SUBOPTIMAL | More than three atmosphere and mood words, and "bedroom intimacy" plus "lo-fi" pull against "final chorus fullest". 26 descriptors overall (INFO on V6). |

### Section-Level Tag Assessment

| Section | Current Tags | Signification Check | Recommendation |
|---|---|---|---|
| [Intro] | Drone In, FX / Texture In, Vocal: Whisper, Male Vocal | CORRECT | Keep. Optionally `[Instrument: Room Tone In]` instead of `FX / Texture In` if the buzz renders as noise; log the result. |
| [Verse 1] | Electric Guitar In, Dynamic: p, Vocal: Dry / Close-Mic | CORRECT | Keep. |
| [Pre-Chorus] | Bass In, Dynamic: Crescendo | CORRECT | Keep. |
| [Chorus] | Drums In, Dynamic: Swell, Vocal: Belt | SUBOPTIMAL | `[Instrument: Brushes In]` instead of `Drums In`, so Chorus 1 is soft and Chorus 2 has somewhere to grow. |
| (after Chorus) | none | MISSING | Add `[Interlude]` with `[Instrument: Electric Guitar In]` (lead line) and `[Dynamic: mf]`, 2-4 bars. |
| [Verse 2] | Drums Out, Dynamic: mp | CORRECT | `[Instrument: Brushes Out]` if Chorus 1 uses brushes. |
| [Pre-Chorus 2] | Kick In, Dynamic: Crescendo | CORRECT | Keep. |
| [Chorus 2] | Drums In, Dynamic: Full, Vocal: Belt | CORRECT | Now the first full kit (contrast with Chorus 1's brushes). |
| [Bridge] | Drums Out, Bass Out, Dynamic: pp, Vocal: Half-Spoken | CORRECT, but the exit is untagged | Add `[Transition: Breath]` on its own line after "So tired — and I still turn the key" for the planned bar of air; to stay inside 2-4, drop `[Dynamic: pp]` (the two Outs already thin it). |
| [Final Chorus] | Drums In, Bass In, Dynamic: ff, Vocal: Belt | CORRECT | Keep. |
| (after Final Chorus) | none | MISSING | Add `[Instrumental Solo]` with `[Instrument: Electric Guitar In]`, 2 bars on D, before `[Outro]`. |
| [Outro] | Drums Out, Dynamic: Diminuendo, Vocal: Breathy, Transition: Cut | CORRECT | Keep. `Cut` is in the dictionary; render behaviour not yet logged. |

### Style Alternatives

**Option A (same lane, tighter, choreography stated; 993 chars):**
```
Lo-fi indie rock ballad with ambient post-rock swells, B minor, 74 BPM, 4/4, slow steady pulse. A low highway drone and a soft turn-signal tick on every beat run under the whole song; a phone vibration buzz opens it. Warm worn clean electric guitar with tape saturation and reverb-washed volume swells; round bass from the pre-chorus; soft brushed drums in the first chorus, fuller drums later; choruses open wide with layered guitars and a lead guitar playing the vocal melody; bridge drops back to guitar and drone; final chorus fullest, then back to the tick. Weary, tender, enduring. Vocals: solo male, mid-low baritone, breathy, close-mic, slight cracks, conversational and imperfect; weary half-sung verses rising to strained, echoing belts in the choruses. Structure: whispered hook cold open, two verses with pre-choruses, swelling choruses, stripped car-quiet bridge, fullest final chorus, ticking outro. For on-call workers, nurses, first responders, IT, long-commute parents TikTok.
```
Reasoning: keeps the writer's genre choice, cuts the mood/space words to three, drops "bedroom intimacy" (which fights the ff final chorus), and states the brushes-then-drums growth and the lead guitar so the Style and the lyric tags say the same thing.
Expected improvement: Chorus 1 and Chorus 2 sound different, the lead guitar shows up in the breaks, and the final chorus is allowed to get big.
Slider recommendation (optional, v5.5-era starting points): Weirdness 45% / Style Influence 65%.

**Option B (atmospheric alt-rock, one heavy moment saved for the final chorus; 957 chars):**
```
Atmospheric alt-rock ballad with lo-fi verses, B minor, 74 BPM, 4/4, half-time feel. A low highway drone and a soft turn-signal tick on every beat under the verses; a phone vibration buzz opens it. Verses: one warm, worn clean electric guitar, tape-saturated, close and dry. Pre-choruses add round bass and a muted kick. Choruses: slow wide drums, layered reverb guitars, a lead guitar on the vocal melody. Bridge stripped to guitar and drone. Final chorus is the only heavy moment: thick distorted guitars and big drums, held back until then; the outro falls back to the tick. Weary, aching, enduring. Vocals: solo male, mid-low baritone, breathy, close-mic, slight cracks, conversational; weary half-sung verses to strained, echoing belts. Structure: whispered hook cold open, two verses with pre-choruses, rising choruses, stripped bridge, heavy final chorus, ticking outro. For on-call workers, nurses, first responders, IT, long-commute parents TikTok.
```
Reasoning: the brief allowed the atmospheric alt-rock lane the user just picked for another song. Saving one heavy lift for "Leave the porch light on" gives the clip a sonic payoff without turning every chorus into a breaking point. If used, remove `wall of distortion` from Exclude.
Expected improvement: a stronger clip moment and a bigger final chorus, at the cost of sounding closer to "I Don't Know What to Do" v4. Worth an A/B render against Option A; the writer's reasons for the softer lane (endurance, not collapse; separation from v4) still hold, so Option A stays the default.
Slider recommendation (optional, v5.5-era starting points): Weirdness 45% / Style Influence 60%.

### Compliance Checklist

| Check | Status | Notes |
|---|---|---|
| `[Title:]` present above intro | ✅ | `[Title: An Hour Away]` |
| `[Production Direction:]` present | ✅ | |
| `[Vocal Direction:]` present | ✅ | |
| Style Prompt ≤1000 chars | ✅ | 957 |
| Lyrics ≤5000 chars (with tags) | ✅ | 3,244 (brief target ≤4,950 also met) |
| `[End]` at bottom | ✅ | |
| Section tags on own lines | ✅ | |
| Named `()` layers declared in Style | ✅ | None used |
| Exclusions in `## EXCLUSIONS:`, plain comma-separated, no dash prefix | ✅ | 21 items, 279 chars |
| V6 format: no `[Tag Vocabulary]`, no v5.5 global tags, no pipe notation | ✅ | |
| Genre is FIRST in Style Prompt | ✅ | |
| Style tag count (v5.5-era heuristic 5-8) | INFO | 26 descriptors; Option A trims the mood words |
| No contradictory tags | ✅ | Mild tension only: "lo-fi / bedroom intimacy" vs "final chorus fullest" |
| No artist names | ✅ | |
| No gear/model names | ✅ | |
| BPM/tempo specified | ✅ | 74 |
| V6: 2-4 tags per section | ✅ | Intro and Bridge at 4; adding a transition to the Bridge needs one tag dropped |
| `[Male Vocal]` present | ✅ | In the Intro |
| No end-of-line punctuation | ✅ | |
| RENDER SETTINGS v6, voice: ask the user | ✅ | |

---

## Calibration & Technical Audit

- **Self-Score Delta:** the draft carries no self-score, so there is no delta.
- **Layer Audit:** no parenthetical layers. That is right for one voice alone in a car.
- **Production-Lyric Alignment:** strong. "Turn signal ticking like a clock" is sung over a real tick. "This car is the only quiet I get" sits in the quietest section. The last "I'm an hour away" is dry and soft. One gap: the lyric says "Phone face-up on the seat" in the outro while the Production Notes say the buzz never returns. That is a deliberate choice and a good one. A single soft buzz under the outro's last line would also work, but it is optional.
- **Timing plan vs lyric field:** the Production Notes plan about 9 instrumental bars (~29 s) that the lyric field never asks for. This is the main technical gap (Flag 1).
- **Discovery Depth:** MEDIUM-HIGH. A second listen catches several layers. The tick under the lyric about the tick. The "same math" in both pre-choruses getting its answer. "If the kids wake up" moving from fear (Chorus 1) to a message (Final Chorus). "an hour away" rhyming into "on my way" only once, at the end.

---

## Strongest Line

> "The only hour nobody needs me / Is the same hour that keeps me from you" — The whole thesis in two lines and one paradox. The drive is his only rest and also the thing he fears most, and it's said plainly enough to read as a caption. The enjambment means the listener only gets the second half of the thought after the breath, so the turn lands on "you".
>
> Close second: "I'm not tired of you — I'm just tired". Eight syllables that say the thing an exhausted parent most needs his family to hear, with no image and no rhyme. Tenet 2 permits it in the bridge, and the song earns it there.

---

## Flagged Issues

1. **The planned instrumental bars aren't in the lyric field (runtime and clip timing)**
   Current: the Production Notes plan two bars of lead guitar after Chorus 1, one bar of air after the bridge, two bars of lead on D after the Final Chorus, and two bars of tick at the end (~9 bars, ~29 s). The lyric field has no section or tag for any of them. `tools/estimate-runtime.py` gives 2:49 at one bar per line.
   Why: Suno plays what the lyric field asks for. Untagged gaps either vanish (the song runs ~2:50, under the 3:00 floor) or show up somewhere else. The clip moment depends on the bar of air before "Leave the porch light on", and that bar is also untagged.
   Fix: add the sections to the lyric field.
   a) After Chorus 1: `[Interlude]` / `[Instrument: Electric Guitar In]` / `[Dynamic: mf]` (lead guitar on the hook melody, 2-4 bars).
   b) End of Bridge: `[Transition: Breath]` on its own line after "So tired — and I still turn the key"; drop `[Dynamic: pp]` from the Bridge to stay at 4 tags.
   c) After the Final Chorus: `[Instrumental Solo]` / `[Instrument: Electric Guitar In]` / `[Dynamic: Sustain]` (2 bars on D) before `[Outro]`.
   Together with the existing intro this brings the one-bar-per-line estimate to about 3:10-3:20. Update the timing plan to match, and add the measured length to the RENDERS log on the first render.

2. **Chorus 1 and Chorus 2 are produced the same, and the brushes and lead guitar are untagged**
   Current: both choruses use `[Instrument: Drums In]` + `[Vocal: Belt]`, differing only in `Swell` vs `Full`. The Style promises "soft brushed drums" and "a lead guitar line that plays the hook melody", but neither is choreographed.
   Why: the growth from Chorus 1 to Chorus 2 to the Final Chorus is the arrangement's whole arc (Arrangement 7). Without distinct tags, Suno will likely render Chorus 1 at full kit, leaving the Final Chorus less headroom.
   Fix: Chorus 1 `[Instrument: Brushes In]`; Verse 2 `[Instrument: Brushes Out]`; Chorus 2 `[Instrument: Drums In]` (first full kit); Final Chorus as is. Bring the lead in via the Interlude and Instrumental Solo from Flag 1. Use Style Option A so the Style and tags agree.

3. **"You mumble drive safe — and you're gone" reads as loss**
   Current: Verse 1, line 6.
   Why: in a song whose fear is something happening to the people at home, "you're gone" can be heard as her leaving or dying, not falling back asleep. It is the wrong ambiguity in the first verse.
   Fix (keeps the gone/on rhyme):
   a) "You mumble drive safe — and I'm gone" (he is the one who leaves; it sets up the distance).
   b) "You mumble drive safe — then you're back asleep" (clear, loses the rhyme).
   c) "You mumble drive safe — I'm already gone" (10).

4. **The everyday dark commute is missing as its own image**
   Current: traffic appears once ("Brake lights for miles — and I'm not moving"). The drives shown are call-outs (2:47 a.m., dinner) and the drive home at the end. The brief and the user's first message ("commuting to work, getting stuck in traffic") ask for the dark drive in and the dark drive home.
   Why: the regular commute is the user's baseline experience. Without it, the song is about call-outs alone, and the "over an hour each way" every day is implied, not shown.
   Fix: put "dark both ways" into one line without adding length.
   a) Pre-Chorus 2, line 2: "Dark both ways — hands still shaking from the day" (10; keeps awake/day, and replaces the one generic line).
   b) Outro, line 1: "Dark when I left — and it's dark again" (9; also removes the line-end "on").
   c) Verse 2, line 5: "Dark both ways — and the brake lights for miles" (10).

5. **One long line in Pre-Chorus 2**
   Current: "And the answer never changes — it's always too slow" (13 by hand).
   Why: 13 syllables in one 3.24 s bar is ~4 per second, too fast for a weary half-sung delivery, and it is the line that lands the pre-chorus.
   Fix:
   a) "And the answer never changes — too slow" (10).
   b) "And the answer's always the same — too slow" (10).

6. **Verse 2 openers are longer than the Verse 1 melody**
   Current: "Fork halfway up when it rings at dinner" (10) and "Brake lights for miles — and I'm not moving" (10) against 7 syllables in Verse 1 lines 1 and 5 (lint INFO).
   Why: Suno usually reuses the verse melody, so the extra syllables get crammed in.
   Fix:
   a) "Halfway through dinner — it rings" (7).
   b) "Brake lights for miles — not moving" (7), or the dark-both-ways line from Flag 4c if that option is used.

7. **Style Prompt mood and space words stack up**
   Current: "reverb-washed", "ambient wash", "Weary, aching, tender, enduring", "Bedroom-recorded intimacy, modern lo-fi warmth" (26 descriptors in total).
   Why: more than three atmosphere words dilute each other [Tier 3]. "Bedroom intimacy" also argues against the ff final chorus.
   Fix: use Style Option A (993 chars), or Option B for an A/B render.

### Minor Notes

- "And I'm dressed before I even know" leaves "know" without an object. It reads as "before I know it" and works as half-asleep speech (Tenet 1). Optional: "And I'm dressed before I'm awake" (8). That costs the glow/know rhyme.
- The chorus sings "I'm an hour away" five times in six lines, twice back to back on line 6. This is the user's proven formula and works. If the final version wants one more fresh line, line 6 of Chorus 2 is the spot. Otherwise keep it.
- "Two forty-seven" is unusual but specific, and it anchors the page in the first verse. It is earned temporal specificity, and the personalize list already flags it.
- Option: one soft phone buzz under "Phone face-up on the seat" in the outro would close the motif. The notes' choice to keep it silent is also valid.
- The personalize list is complete. If the user personalizes the job, the bridge ("This car is the only quiet I get") or Verse 2 line 1 is the best place for it, because neither changes a rhyme.

---

## Priority Recommendations

1. **Tag the instrumental bars** (Flag 1): Interlude after Chorus 1, `[Transition: Breath]` at the bridge exit, Instrumental Solo after the Final Chorus. This fixes the runtime floor and the clip re-entry, and moves Structure toward 8.
2. **Choreograph the chorus growth** (Flag 2): Brushes in Chorus 1, full Drums in Chorus 2, lead guitar in the new breaks, Style Option A. This moves Arrangement/Production toward 8.
3. **Fix "and you're gone"** (Flag 3), preferably option a, "and I'm gone".
4. **Add the dark-both-ways commute** (Flag 4), preferably option a in Pre-Chorus 2. It also replaces the one generic line.
5. **Trim the 13-syllable Pre-Chorus 2 closer** (Flag 5).
6. **Match the Verse 2 openers to the Verse 1 melody** (Flag 6).
7. **Tighten the Style mood words** (Flag 7) via Option A. Render Option B as an A/B only if the user wants a heavier final chorus.

The hook, the bridge, the key, the tempo, the solo-male persona and the ending are working. None of the fixes touches them.

---
---

# Pass 2 — Final Version vs RAW (v1)

**Version analyzed:** Final (`songs/standalones/An_Hour_Away.md`), written from the RAW draft with every flagged issue addressed. Not rendered.
**Analyzer:** Critic agent (SOP 02, same layers as pass 1: 1 + 2 + 2.5 + Calibration + Viral Readiness)

**Deterministic aids (run on the final file):**
- `tools/validate-song.py --strict`: PASS (0 failures, 0 warnings). Style 993/1000, Lyrics 3,422/5,000, 21 exclusions, 21 style descriptors (INFO, down from 26). One INFO: `Electric Guitar` re-enters without an Out (Interlude and Instrumental Solo). This is deliberate, since the re-entry is the cue for the lead line over the rhythm guitar that is already playing. It is a render risk, covered below.
- Python `len()`: Style 993, Exclusions 279, Lyrics 3,422 (`[Title:` through `[End]`).
- `tools/estimate-runtime.py --bpm 74 --instrumental-bars 2`: **3:01 at 1.0 bar per line** (first chorus ~0:42), **3:43 at 1.25** (first chorus ~0:53), 4:25 at 1.5. RAW gave 2:49 at 1.0, so the most likely phrasing now lands inside 3:00-3:45.
- `tools/lyric-lint.py`: 52 sung lines, 1 line flagged at 13 syllables ("If something goes wrong — while I'm stuck in this lane"). That is the same heuristic false positive as pass 1; it is 11 by hand. The real 13-syllable line is gone. 0 clichés.
- V6 tag check: `Brushes`, `Interlude`, `Instrumental Solo`, `Breath`, `Sustain` are all in `references/V6_TAG_REFERENCE.md`. All sections are at 2-4 tags. The Bridge has 3 tags plus `[Transition: Breath]` as its exit event. No pipe notation.

## Fix Verification

| Flag (pass 1) | Fix in the final | Status |
|---|---|---|
| 1. Instrumental bars untagged | `[Interlude]` (Electric Guitar In, mf) after Chorus 1; `[Transition: Breath]` after "So tired — and I still turn the key" (Bridge `Dynamic: pp` dropped); `[Instrumental Solo]` (Electric Guitar In, Sustain) before the Outro. Timing plan updated to ~3:24 with 11 instrumental bars. | Fixed |
| 2. Chorus growth not choreographed | Chorus 1 `Brushes In` → Verse 2 `Brushes Out` → Pre-Chorus 2 `Kick In` → Chorus 2 `Drums In` (first full kit) → Bridge out → Final Chorus `Drums In` + `Bass In` + ff. The Style says the same thing (Option A). | Fixed |
| 3. "and you're gone" | "You mumble drive safe — and I'm gone" | Fixed |
| 4. Daily dark commute missing | Pre-Chorus 2: "Dark both ways — hands still shaking from the day". It also replaces the one generic line. "same dark road" → "same long road" so "dark" isn't sung twice in two lines. | Fixed |
| 5. 13-syllable line | "And the answer never changes — too slow" (10) | Fixed |
| 6. Verse 2 openers | "Halfway through dinner — it rings" (7), "Brake lights for miles — not moving" (7) | Fixed |
| 7. Style mood words | Option A used (993 chars, 21 descriptors, three mood words, "bedroom intimacy" removed) | Fixed |

## Core 12-Category Scores (v1 → Final)

| Category | v1 | Final | Notes |
|---|---|---|---|
| Hook | 9 | 9 | Unchanged by design. The lead guitar now plays the hook melody in two tagged breaks, so the hook is also instrumental. |
| Lyrics | 8 | 8.5 | The verses no longer suggest she is gone. "Dark both ways" shows the everyday commute and replaces the generic line. Traffic is still only one line ("Brake lights for miles"), but with "dark both ways" and "stuck in this lane" the commute is now shown, not just implied. |
| Prosody | 8 | 8.5 | No line over 11 syllables. The Verse 2 openers match the Verse 1 melody, and "too slow" lands alone on the F♯. |
| Arc | 8 | 8.5 | Pre-Chorus 2 now carries both the daily grind and the call-outs, so the path from routine to cost to confession to return is complete. |
| Structure | 7 | 8 | Every planned bar is in the lyric field. The estimate is 3:01-3:43 at 1.0-1.25 bars per line, chorus by ~0:42-0:53, and the bridge exit has a tagged breath. The length still depends on Suno's phrasing, and the cold-open hook in `[Intro]` may be dropped [Tier 3]. |
| Originality | 8 | 8 | Unchanged. The paradox in the bridge is still the freshest idea. |
| Singability | 8 | 8.5 | The dense spots are gone. Every line fits one bar at a weary, half-sung pace. |
| Commercial Viability | 8 | 8 | Runtime now inside target. There is still no single big sonic moment beyond the bridge re-entry, which fits the lane. Option B is the A/B if the user wants one. |
| Genre Alignment | 8 | 8 | Dropping "bedroom intimacy" lets the final chorus get big without leaving lo-fi indie. "Lo-fi" as the anchor may still keep the ff modest. |
| Arrangement/Production | 7 | 8 | Brushes → kit → everything gives three distinct chorus levels, and the lead guitar has two tagged entrances. Risk: `Electric Guitar In` while the guitar is already playing may be read as redundant rather than as a lead [Tier 3]. If the render ignores it, try `[Instrumental Solo]` alone, or log `Slide Guitar In` as an experiment. |
| Accent/Voice Coherence | 8 | 8 | Unchanged. |
| Emotional Intelligence | 9 | 9 | Unchanged. "I'm gone" now means leaving for work, which keeps the fear on distance and off loss. |

### COMPOSITE: v1 8.0 → Final 8.33/10
(100/12). No core metric is below 7.5, so no third revision is needed.

## Advanced Assessments (v1 → Final)

| Assessment | v1 | Final | Notes |
|---|---|---|---|
| Functional Layers | 8 | 8.5 | The melodic layer now passes from voice to lead guitar in the breaks. |
| Soundbox & Proxemics | 8 | 8.5 | The choruses are now staged at three distances (brushes, kit, everything) instead of one. |
| Musemic Signification | 8 | 8 | Unchanged. The tick and buzz render risk stays, and the notes give a Room Tone fallback. |
| Scope of Vision | 7 | 7 | Still inside the proven Formula 1 lane. Right for a personal song. |
| Skip Test | 8 | 8.5 | The Interlude breaks up the straight drop from Chorus 1 into Verse 2. |

### ADVANCED COMPOSITE: v1 7.8 → Final 8.1/10
(40.5/5)

## Viral Readiness (v1 → Final)

| Criterion | v1 | Final | Notes |
|---|---|---|---|
| Hook timing | 9 | 9 | Unchanged (~0:07, with the `[Intro]` lyric risk). |
| Clip-able moment | 7 | 8 | The tagged breath before "Leave the porch light on" makes the bridge-to-final-chorus clip (~2:20-2:50) land as planned. |
| Chantability | 8 | 8 | Unchanged. |
| Relatability / caption-ability | 9 | 9 | "Dark both ways" adds a caption line for the commuters who are not on call. |
| Dark-moment safety | 9 | 9 | "and I'm gone" removes the one ambiguous loss reading. |

### VIRAL READINESS COMPOSITE: v1 8.4 → Final 8.6/10
(43/5)

## Suno Optimization (Final)

**Verdict:** OPTIMIZED for the chosen lane. Instruments (dimension 4) is now CORRECT, because the Style and the tags agree on brushes, then kit, then lead guitar. Space/Mood (dimension 7) is now CORRECT, with three mood words and no "bedroom intimacy" against the ff. The remaining risks are render-only and Tier 3: the tick may come out as a hi-hat, the buzz as noise, the `[Intro]` lyric may be dropped, and the lead-guitar re-entry may be ignored. Log each one in RENDERS on the first render.

## Remaining Minor Notes (not blocking)

- "And I'm dressed before I even know" is kept as half-asleep speech.
- The five "I'm an hour away"s per chorus are kept, because that is the user's proven formula.
- The outro has no phone buzz. The silence is deliberate.
- The job type, road, kids' names and real minutes are still generic on purpose. They are in the personalize list.
