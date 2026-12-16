# I Don't Know What to Do (Duet v4) — Professional Critique

**Version analyzed:** Duet v4 (`songs/standalones/I_Dont_Know_What_To_Do_Duet_v4.md`): an atmospheric alt-rock heavy-drop restyle of v3, at the user's request ("give me option 1"). v3's lyric lines, interblended vocal arrangement, parentheses rule, vocal map, bridge sensitivity handling and 988 note are kept. The style, tempo (150 → 78 BPM), key (D minor → C minor, lifting to D minor) and arrangement changed, and two repeated lines were trimmed.
**Analyzer:** Critic agent (SOP 02: Layers 1 + 2 + 2.5 + Calibration, plus the Viral Readiness and Vocal Blend layers used for v3; Layer 3 skipped)
**Album context:** Standalone men's mental health duet, aimed at short-form video.
**Previous scores:** v3 Core 8.4 / Advanced 8.2 / Viral 9.0 / Vocal Blend 9.0, voice-assignment risk MEDIUM

**Thesis (unchanged):** A man who has run out of answers admits he doesn't know what to do, and the woman beside him doesn't pretend to know either; she stays, and that is what changes.

**Deterministic aids (run on this file):**
- `tools/validate-song.py`: PASS (0 failures, 0 warnings). INFO only: Style 996/1000, Lyrics 4,940/5,000, 29 style descriptors, and tags-per-section over 2-4 in six sections. That count includes the voice labels; see the tag check below.
- Python `len()` on the field text extracted by `tools/songfile.py`: LYRICS 4,940 (v3: 4,949; target ≤4,950), STYLE PROMPT 996 (v3: 996; limit 1,000), EXCLUSIONS 288 (v3: 237).
- The parentheses rule sentence appears word for word in both the Style Prompt and the Vocal Direction (checked by Python substring match).
- `tools/lyric-lint.py`: 69 lines, 3 at 13-15 syllables (the same verse lines as v3), 0 at 16+, 0 clichés.
- `tools/estimate-runtime.py --bpm 78 --bars-per-line 1`: 3:32. That figure leaves out the bar of air, the two half-bar stops and the held end chord, which the file's plan adds to reach about 3:40. Both are inside the 3:15-3:45 target.

---

## What changed (v3 → v4)

| Area | v3 | v4 |
|---|---|---|
| Sound | High-energy alt-rock, emo edge, post-grunge weight | Atmospheric alt-rock: reverb-washed verses, heavy drop choruses, post-rock lead line |
| Tempo / feel | 150 BPM, half-time verses, `[Feel: Double-Time]` choruses | 78 BPM, half-time throughout (tagged once) |
| Key | D minor → E minor | C minor → D minor (drop-C tonic = open low string) |
| Male vocal | gritty, raspy belts | clean, emotional belts, no screams/growls/rasp |
| Pre-Chorus hush | band hard-cut, dry close-mic | kick out, pp near-silence, `[Dynamic: Rest]` bar of air, then the drop |
| Interlude | 4-bar full-band hit after the cold open | removed; the lead line's first phrase plays under the cold open |
| Gang chant | fast, hook ×2 | slow stomp (`[Feel: Steady Stomp]`), hook ×1 |
| Chorus 2 closer | joint "I'm so damn tired / I don't know what to do" | joint "I don't know what to do" |

**Trims (both repeats, both 1 bar):** Chorus 2's joint "I'm so damn tired" (it repeated his line two lines earlier), and the second chanted "I don't know what to do" in the Post-Chorus (the first cut the v3 critique named if the runtime ran long). The trims are needed: v3's 71 lines plus the interlude would run about 3:50-4:00 at 78 BPM.

---

## Core 12-Category Scores

| Category | v3 | v4 | Notes |
|---|---|---|---|
| Hook | 9 | 9 | Still the first sung line (~0:01). The post-rock lead line now plays the hook melody in the answer bars, which adds a production hook. The untested `[Intro]` lyrics risk still caps it. |
| Lyrics | 8 | 8 | No new content. The two trims removed repeats, not ideas. |
| Prosody | 8 | 9 | At 78 BPM each line gets a 3.08 s bar. The six-syllable hook can be held on the open "do" vowel, and her short answers are no longer squeezed into a 1.6 s bar. The three 13-15 syllable verse lines run at about 4.5 syllables per second in one bar, a conversational pace. The verse 1 / verse 2 syllable mismatches lint flagged are unchanged from v3. |
| Arc | 9 | 9 | The sound now follows the story: a close, nearly empty room in the verses, then the weight lands in the drops. The vocal arc (him starting to echo her) is intact. |
| Structure | 8 | 8 | 3:32-3:40, inside the target but near the top. Removing the interlude means the first full-band moment is the first drop, which helps the contrast. If Suno sings the short chorus lines over two bars instead of one, the song overruns. |
| Originality | 8 | 8 | The quiet verse into a heavy drop is a well-used format. A clean male/female duet with echo backing on top of it is less common. |
| Singability | 9 | 9 | The slow stomped chant is easier for a crowd than v3's fast one. Chorus 2 loses the joint "I'm so damn tired", which was one of the places a crowd could join. The echoes and the joint closers remain. |
| Commercial Viability | 8 | 8 | The hush-into-drop is ready-made short-form edit material. Offsetting that, the song is about 10 s longer than v3's plan, and the key lift is still 0 of 2 on V6. |
| Genre Alignment | 9 | 9 | Clean swells, a half-time drop, downtuned guitars and a lead line carrying the melody are the genre's core moves, and the Style Prompt names them in that order. The exclusions block the nearest wrong neighbours (metalcore breakdown, screams, growls, EDM drop, pop-punk). |
| Arrangement/Production | 8 | 9 | The quiet/loud design is now the spine of the arrangement. Drums and bass go in and out in pairs at every section change, and the bass waits for the first drop. Minus one: the Bridge carries five non-voice tags (Drums Out, Bass Out, p, Stop-Time, Reverb Tail), one over the 2-4 guideline. `[Instrument: Kick In/Out]` and `[Dynamic: Rest]` are in the V6 dictionary but have no logged renders. |
| Accent/Voice Coherence | 8 | 8 | Dropping the rasp removes the gritty-versus-clear contrast between the two voices. They are now told apart by register and timbre (warm, worn versus strong, clear), plus the third-above harmony. The difference is still clear on the page, but it will be smaller in a render. |
| Emotional Intelligence | 9 | 9 | The "If I disappear / I'm here — I'm listening / Would they even know / I would know" exchange stays bare, now with drums and bass both out. The only echo in the bridge still comes after it. |

### CORE COMPOSITE: 8.6/10 (v3: 8.4)
103/12 = 8.58. No core metric is below 7.5.

---

## Advanced Assessments

| Assessment | v3 | v4 | Notes |
|---|---|---|---|
| Functional Layers (Moore) | 9 | 9 | The band layer and the vocal layer now build on the same curve: one voice over a kick pulse, near-silence, then the full band plus echoes, joint lines and the gang. |
| Soundbox & Proxemics (Lacasse) | 8 | 9 | The range from near to far is wider. Close-mic vocals in a reverb wash sit at intimate distance, and the drop and the gang chant at the most public. The hush is the closest point in the song, right before the widest. |
| Musemic Signification (Tagg) | 8 | 8 | The heavy drop reads as weight landing, which suits "Everything keeps piling up". The atmospheric sound reads as exhaustion more than v3's defiance did, which fits the lyric's "I'm so damn tired" better. |
| Scope of Vision (Dodge et al.) | 8 | 8 | Same song, new setting. |
| Skip Test (A&R) | 8 | 8 | Verse 2 is still the weakest stretch: 25 s of ambient guitar after the first drop, and the single echo comes on its last line. The drums-out return to the swells sets up Chorus 2, but a listener can still drift there. |

### ADVANCED COMPOSITE: 8.4/10 (v3: 8.2)
42/5

---

## Vocal Blend Assessment

| Criterion | v3 | v4 | Notes |
|---|---|---|---|
| Mode coverage | 10 | 10 | Every mode is still present: solo, backup in both directions, together, counterpoint and gang. Trim 1 removed one joint line, but the joint closers in Choruses 1 and 2, the chant and the outro remain. |
| Blend clarity on the page | 8 | 8 | Same rule, same placement, every parenthesis under a single-voice tag, none under `[Male Vocal & Female Vocal]`. Same two deductions: the rule is relative, and the page can't show "under" versus "after". |
| Contrast preserved | 9 | 9 | The hush is now emptier, because the band drops out instead of hitting a stop. One deduction: an atmospheric prompt invites Suno to fill silence with a reverb pad. |

### VOCAL BLEND COMPOSITE: 9.0/10 (v3: 9.0), voice-assignment risk MEDIUM (v3: MEDIUM)

### Voice-assignment risk: MEDIUM

The risk is not HIGH, so no revision is required. The slower tempo lowers one risk and the reverb-heavy sound adds one, so the level stays the same.

| Risk point | v3 | v4 | Why |
|---|---|---|---|
| Relative parentheses rule is unlogged on V6 | Medium | Medium | Unchanged. |
| Him echoing her (5 male echoes) defaults to female backing | Medium | Medium | Unchanged. Every echo repeats words from the lead line, so a wrong voice still makes sense. |
| Final Chorus counter-line comes after his hook instead of across it | Medium | Low-Medium | At 78 BPM his hook fills a 3.08 s bar on a held vowel, so a 9-syllable counter-line fits across it at about 3 syllables per second. At 150 BPM it had 1.6 s. |
| Echoes swallowed by the reverb wash and heard as the lead's own delay (new) | n/a | Medium | The verse and bridge echoes ("(someday)", "(we're not through)") sit in the most reverb-heavy sections. The echo is still sung; the risk is that nobody hears who sings it. `[Vocal: Reverb Tail]` comes after the bridge echo, so the reverb treatment lands on it on purpose. |
| Gang chant read as a choir | Low | Low | Gang Vocal is 2 of 2 on V6, and "choir" is excluded. |

---

## Does the slower tempo fix v3's crowded double-time choruses?

**Yes, on the page.** In v3 each chorus call had one 1.6 s bar at 150 BPM double-time, with the echo squeezed into its second half (about 0.8 s) and the counter-line racing a 6-syllable belt. In v4 each line gets 3.08 s. "(what to do)" has about 1.5 s after the held "do", her answers aren't rushed, and the counter-line has room to move against his held vowel. All 9 lines of Chorus 1 fit in about 28 s with no line competing for the same half-bar. The double-time tag is gone, and "double-time" and "fast tempo" are now in the exclusions. The remaining risk is in the render: Suno could sing a 78 BPM song with a 156 BPM vocal feel. The first render should check that.

---

## Viral Readiness

| Criterion | v3 | v4 | Notes |
|---|---|---|---|
| Hook timing | 9 | 9 | Unchanged: cold open at ~0:01, same `[Intro]` lyrics risk. |
| Clip-able moment | 8 | 9 | Near-silence, three bare lines, one bar of air, then the biggest drop (0:37-0:52) is the most-used quiet-to-heavy short-form edit, and it comes before 1:00. At 78 BPM the three lines take about 9 s, enough to read the captions. Minus one: `[Dynamic: Rest]` and `[Instrument: Kick Out]` have no logged renders, so the gap could come out shorter or filled in. |
| Chantability | 10 | 9 | A slow stomped chant is easier to shout. It now sings the hook once instead of twice, so there is one fewer bar to join before the "We" turn. |
| Dark-moment safety | 9 | 9 | Unchanged: the bridge exchange is bare, the 988 note is in the file with the on-screen instruction, and the loudest clip moments carry no dark line. |

### VIRAL READINESS COMPOSITE: 9.0/10 (v3: 9.0)
36/4

---

## Suno Optimization Assessment

**Compliance:** PASS (validator 0 failures, 0 warnings). No pipe notation, no `[Tag Vocabulary]` header, no v5.5 globals, no artist names, no nested brackets in the direction blocks. Every tag used is in the V6 dictionary (`references/V6_TAG_REFERENCE.md`).

### Section-Level Tag Check (non-voice tags; voice labels excluded)

| Section | Tags | Count | Check |
|---|---|---|---|
| Intro | Electric Guitar In, Dry / Close-Mic | 2 | CORRECT |
| Verse 1 | Half-Time, Kick In, p | 3 | CORRECT (the only Feel tag, because the feel never changes) |
| Pre-Chorus | Crescendo, Kick Out, pp, Rest | 4 | CORRECT. The kick-out and pp land at the hush, not at the section top, which is right because that is where the change happens. |
| Chorus | Drums In, Bass In, Full Impact, Belt | 4 | CORRECT |
| Verse 2 | Drums Out, Bass Out, mp | 3 | CORRECT |
| Pre-Chorus 2 | Crescendo, Stop-Time | 2 | CORRECT |
| Chorus 2 | Drums In, Bass In, Full Impact | 3 | CORRECT |
| Bridge | Drums Out, Bass Out, p, Stop-Time, Reverb Tail | 5 | OVER by one. Acceptable: each tag marks a real change, and the in/out pair is needed because Chorus 2 brought both in. Not worth cutting before a render shows a problem. |
| Final Chorus | Key Change, Drums In, Bass In, ff | 4 | CORRECT |
| Post-Chorus | Gang Vocal, Steady Stomp, Full Impact | 3 | CORRECT |
| Outro | Drums Out, Bass Out, p, Sustain | 4 | CORRECT |

### Compliance Checklist

| Check | Status | Notes |
|---|---|---|
| `[Title:]`, `[Production Direction:]`, `[Vocal Direction:]`, `[End]` | ✅ | |
| Style ≤1000 / Lyrics ≤4,950 | ✅ | 996 / 4,940 |
| Same `( )` rule in Style and Vocal Direction | ✅ | identical sentence (substring match) |
| No `[Feel: Double-Time]` left | ✅ | 0 occurrences |
| Style: sound + vocal-assignment rules, structure summary, TikTok men's mental health line, no artists | ✅ | |
| Exclusions: added screamed vocals, growls, metalcore breakdown, fast tempo, double-time, punk, pop-punk; kept lo-fi, EDM, trap, hums, beatboxing, vocal overlap confusion | ✅ | 23 items |
| Pre-Chorus hush bare | ✅ | |
| Bridge: at most one echo, after the dark exchange | ✅ | |
| 988 note in PRODUCTION NOTES | ✅ | unchanged |
| RENDERS table empty | ✅ | |

### Note correction made during this critique (not a revision)

The Change log quoted a Style Prompt sound part that didn't match the actual field ("with post-rock swells…", "volume swells, light kick pulse", "deep distorted bass"). The quote was corrected to the real text, with a note that v3's "huge chantable chorus" was dropped. No lyric, tag or field text changed, so the measured lengths are unchanged (LYRICS 4,940, STYLE PROMPT 996).

---

## Flagged Issues

1. **Tempo feel in the drop.** On the first render, check that the choruses sit at 78 BPM half-time and that the vocal isn't sung at double-time speed. If it is, add `[Feel: Half-Time]` again at the Chorus (a fifth tag in that section) before changing anything else.
2. **Hush length.** Time the Pre-Chorus near-silence and the bar of air. If Suno fills the gap or skips it, try `[Dynamic: Silence]` in place of `[Dynamic: Rest]` and log the result in `references/V6_TAG_DISCOVERY.md`.
3. **Male echoes under reverb.** Listen to "(someday)" and "(we're not through)" for voice. If they come out female or can't be told apart, retag that spot with `[Female Vocal, Male Backing Vocals]`, the same fallback as v3.
4. **Runtime.** If takes run past 3:45 (the short chorus lines sung over two bars), first remove the closing `[Dynamic: Sustain]` hold. After the two trims, the remaining lines are not repeats, so any further cut is a lyric decision for the user. Leave the hush and the chant alone.
5. **Key lift.** The logged V6 rate for `[Key Change]` is 0 of 2. If the lift doesn't fire, the song still works in C minor; keep the take.
6. **Carried from v3:** check that the cold-open lines are sung, and check whether the counter-line overlaps the hook or follows it.

---

## Strongest Moment (restyle)

> "I keep saying I'm alright / You don't have to lie / I don't think I am", then one bar of nothing, then the first drop under "I don't know what to do". In v3 the band stopped and slammed back. In v4 the room empties out, so his admission is the quietest thing in the song, and the weight that lands next is the weight he just admitted to.

---

## Decision Gate

**Core 8.6 / Advanced 8.4 / Viral 9.0 / Vocal Blend 9.0, voice-assignment risk MEDIUM** (v3: 8.4 / 8.2 / 9.0 / 9.0, MEDIUM). No core metric is below 7.5 and the risk is not HIGH, so the revise-once trigger does not fire and no revision was made. The only edit was the Change log correction above. Next step: render when the user asks, checking the drop's tempo feel, the hush length and the male echoes first.
