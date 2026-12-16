# I Don't Know What to Do (Duet v3) — Professional Critique

**Date:** December 16, 2026
**Version analyzed:** Duet v3 (`songs/standalones/I_Dont_Know_What_To_Do_Duet_v3.md`): v2 with the vocals interblended at the user's request ("interblend the vocals eg allow areas where they sing together and areas where they're backup sing with each other"). Same sound, story, key plan (D minor → E minor), 150 BPM half-time/full-tempo design, cold-open hook, Pre-Chorus stop and bridge handling as v2.
**Analyzer:** Critic agent (SOP 02: Layers 1 + 2 + 2.5 + Calibration, plus the Viral Readiness layer used for v2 and a new Vocal Blend layer for this request; Layer 3 skipped)
**Album context:** Standalone men's mental health duet, aimed at short-form video as an alt-rock anthem.
**Previous scores:** RAW Core 6.0 / Advanced 4.4 / Viral 4.3 → v2 (revised) Core 8.2 / Advanced 8.0 / Viral 8.8

**Thesis (unchanged):** A man who has run out of answers admits he doesn't know what to do, and the woman beside him doesn't pretend to know either; she stays, and that is what changes.

**Deterministic aids (run on this file):** `tools/validate-song.py`: PASS (0 failures, 0 warnings; INFO only: Style 996/1000, Lyrics 4,949/5,000, the same tags-per-section INFO as v2, which counts voice labels). Python `len()` on the field text extracted by `tools/songfile.py`: LYRICS 4,949 (target ≤4,950), STYLE PROMPT 996 (≤1,000), EXCLUSIONS 237. `tools/lyric-lint.py`: 71 sung lines including echoes, 3 lines at 13-14 syllables (the same three verse lines as v2), 0 at 16+. `tools/estimate-runtime.py --bpm 150`: 2:56 (1.5 bars per line, 4-bar interlude) to 4:00 (2 bars per line, 8-bar interlude); the tool counts each echo as a full line, so it overstates the top end. The file's plan is 3:25-3:35.

---

## What changed (v2 → v3)

The vocal arrangement moved from strict one-line-each trading (v2 overlapped only on three joint lines) to four modes:

| Mode | Where |
|---|---|
| Solo trading | Cold open, Verse 1, both Pre-Chorus money/phase couplets, the Pre-Chorus stop (bare), most of Verse 2, the bridge's "If I disappear" exchange |
| Backup: her under him | Chorus 1 "(what to do)" ×2; Pre-Chorus 2 "(again and again)" on the crescendo |
| Backup: him under her | Verse 2 "(someday)"; Chorus 2 "(not alone)", "(piece by piece)"; bridge "(we're not through)" with `[distant echo layer]`; outro "(leave the light on)" |
| Together | Chorus 1 closer; Chorus 2 "I'm so damn tired / I don't know what to do" (restores the user's RAW `[Both]` line); Post-Chorus gang chant; outro "Just trying to be alright" and the last two lines |
| Counterpoint | Final Chorus: he belts the second "I don't know what to do" while she sings "(I'm still here — I'm still here with you)" across it |

Lyric changes are limited to what the blend needed: her final-chorus answer "I'm still here with you" became the counter-line, the "We don't know what to do / But we're not letting go" couplet moved into the new Post-Chorus after two chanted hooks, and the added echoes repeat words already in the lead lines.

---

## Core 12-Category Scores

| Category | v2 | v3 | Notes |
|---|---|---|---|
| Hook | 9 | 9 | Still the first sung line; now echoed in Chorus 1 and gang-chanted twice before the "We" turn. Already at the ceiling the untested `[Intro]` lyrics risk allows. |
| Lyrics | 8 | 8 | No new lyric content beyond echoes of existing words; the counter-line reuses v2's "I'm still here with you". |
| Prosody | 8 | 8 | Echoes are 2-5 syllables placed in the second bar of each chorus call, where v2 had space. Chorus 2 gains one joint line. The counter-line (9 syllables) over a 6-syllable belt needs the melody to move against his held vowel, which is normal counterpoint but untested here. |
| Arc | 8 | 9 | The v2 critique's one Arc complaint was that his side moved less than hers. In v3 his voice carries a visible arc: from lead only, to echoing her words back ("someday", "not alone", "piece by piece", "we're not through", "leave the light on"), to singing "we" with her. The vocal mode tracks the story. |
| Structure | 8 | 8 | The Post-Chorus adds about 13 s, which puts the plan at 3:25-3:35, at or just over the 3:00-3:30 target. The final chorus is one line shorter than v2's. |
| Originality | 8 | 8 | Echo-the-answer backing in a call-and-response duet is common; the direction reversal (him starting to echo her) is the song's own touch. |
| Singability | 8 | 9 | A crowd can now join at three levels: the one-word echoes, the "I'm so damn tired" joint line, and the gang chant. |
| Commercial Viability | 8 | 8 | Stronger shout-along ending; runtime crept to the top of the target, and three Suno behaviours are still unlogged (lyrics under `[Intro]`, the stop length, the relative parentheses rule). |
| Genre Alignment | 8 | 9 | Gang vocals on the last hook, echo backing in the choruses and a held stop are core alt-rock/emo moves; her harmony a third above keeps her in the genre's female-lead register. |
| Arrangement/Production | 8 | 8 | The vocal layer now builds with the band (bare stop → echoes → joint lines → gang), and the stop gains contrast because the choruses around it are denser. Offsetting that: more tags whose V6 behaviour is unlogged (`[distant echo layer]`, the relative rule). |
| Accent/Voice Coherence | 8 | 8 | Two identities survive the blend: she stays steady and short, he stays raw. Her echoes are only in his choruses and his only under her lines, so neither voice becomes the other's choir. |
| Emotional Intelligence | 9 | 9 | The "If I disappear / I'm here — I'm listening / Would they even know / I would know" exchange stays bare; the only bridge echo comes after it, on "we're not through". Nothing decorates the dark line. |

### CORE COMPOSITE: 8.4/10 (v2: 8.2)
(101/12 = 8.42). No core metric is below 7.5.

---

## Advanced Assessments

| Assessment | v2 | v3 | Notes |
|---|---|---|---|
| Functional Layers (Moore) | 8 | 9 | The vocal layer now has its own density curve, matched to the band's: one voice in the stop, lead + echo in the choruses, two voices together, then a group. |
| Soundbox & Proxemics (Lacasse) | 8 | 8 | Echoes sit behind the lead (one step back), the bridge echo further back (distant), the gang chant at the most public distance. Same intimate/public pattern as v2, with more steps in between. |
| Musemic Signification (Tagg) | 8 | 8 | Gang vocal signifies "everyone's been here", which fits a men's mental health anthem; unchanged otherwise. |
| Scope of Vision (Dodge et al.) | 8 | 8 | Same ambition; the blend adds craft rather than scope. |
| Skip Test (A&R) | 8 | 8 | Verse 2 is still the weakest 26 seconds; its single echo arrives on the last line only. |

### ADVANCED COMPOSITE: 8.2/10 (v2: 8.0)
(41/5)

---

## Vocal Blend Assessment (new for v3)

| Criterion | Score | Notes |
|---|---|---|
| Mode coverage (solo / backup both ways / together / counterpoint / gang) | 10/10 | Every mode the request named is present, both backing directions appear more than once, and the gang chant is on the last hook. |
| Blend clarity on the page | 8/10 | One notation rule, stated word for word in the Style Prompt and the Vocal Direction (checked by string match); every parenthesis sits under a single-voice tag; no parentheses under `[Male Vocal & Female Vocal]`; the voice after the counter-line is re-tagged. Minus two: the rule is relative ("the OTHER voice"), which a reader understands at once but a model has to resolve per line, and the backing lines are written after the lead line, so the page can't show "under" versus "after". |
| Contrast preserved | 9/10 | The Pre-Chorus stop has no backing and the Vocal Direction says so; the bridge has one echo, after the dark exchange. |

### Voice-assignment risk (Suno confusing who sings what): MEDIUM

Not HIGH, so no revision is required, but it is the main render risk in v3.

| Risk point | Likelihood | Effect if it goes wrong | Mitigation already in the file |
|---|---|---|---|
| The relative rule itself ("OTHER voice from the current tag"). The repo has no logged V6 evidence for a context-dependent parentheses rule; logged duet declarations are absolute ("female voice for lines in parentheses"). | Medium | Some echoes get sung by the lead voice as a self-double. | Every echo repeats or answers words in the lead line, so a self-double still makes musical sense; the rule is stated twice; `vocal overlap confusion` stays excluded. |
| Him echoing her ("(someday)", "(not alone)", "(piece by piece)", "(we're not through)", "(leave the light on)"). Plain parentheses usually read as softer backing, and models often default backing to the female voice. | Medium | The reversal (him taking her words) is lost; the song still works. | Five instances give Suno repeated context; each sits directly under a `[Female Vocal]` tag. |
| Final Chorus counter-line rendered after his hook instead of across it. | Medium | Counterpoint becomes call-and-response; still clear, less layered. | Line is in parentheses and the next lead line is re-tagged `[Male Vocal]`. Fallback: add `[Vocal: Female Counter]` (in the V6 vocal list) to the Final Chorus. |
| `[distant echo layer]` after the bridge echo. | Low | Ignored, or the effect lands on the wrong line. | Brackets are not sung; worst case the echo is dry. |
| Gang chant under `[Male Vocal & Female Vocal]` + `[Vocal: Gang Vocal]`, with "choir" excluded. | Low | Only the two leads sing the chant. | Gang Vocal is the one vocal tag logged 2 of 2 on V6 (`references/V6_TAG_DISCOVERY.md`); "choir" is a different texture. |

### VOCAL BLEND COMPOSITE: 9.0/10 (27/3), risk MEDIUM

---

## Viral Readiness

| Criterion | v2 | v3 | Notes |
|---|---|---|---|
| Hook timing | 9 | 9 | Unchanged: cold open at ~0:01; same `[Intro]` lyrics risk. |
| Clip-able moment | 8 | 8 | Unchanged lines and tags; the bare stop now contrasts with echo-filled choruses on both sides, but the stop-length risk (5-6 s instead of 10) remains. |
| Chantability | 9 | 10 | A dedicated gang-vocal chant of the hook ×2 before the "We don't know what to do" turn gives a stitch-ready shout-along at ~3:05; the echoes give a crowd single words to shout in the earlier choruses. |
| Dark-moment safety | 9 | 9 | Bridge exchange bare, 988 note unchanged with the on-screen instruction. The gang chant uses the hook, not any bridge line, so a viral clip of the loudest moment carries no dark line. |

### VIRAL READINESS COMPOSITE: 9.0/10 (v2: 8.8)
(36/4)

---

## Suno Optimization Assessment

**Verdict:** COULD IMPROVE (same single SUBOPTIMAL dimension as v2: Space/Mood words; not worth changing at 996 characters).
**Compliance:** PASS (validator 0/0).

### Section-Level Tag Check

| Section | Change from v2 | Check | Note |
|---|---|---|---|
| [Chorus] | two `(what to do)` echoes | CORRECT | |
| [Verse 2] | `(someday)` | CORRECT | |
| [Pre-Chorus 2] | `(again and again)` before the stop | CORRECT | Echo rides the crescendo; the stop still lands before her bare line. |
| [Chorus 2] | two male echoes, joint "I'm so damn tired" | CORRECT | |
| [Bridge] | `(we're not through)` + `[distant echo layer]` | CORRECT | Only after the dark exchange. |
| [Final Chorus] | counter-line in `( )`, re-tagged `[Male Vocal]` | CORRECT | |
| [Post-Chorus] (new) | `[Vocal: Gang Vocal]`, `[Dynamic: Full Impact]`, joint tag | CORRECT | Gang tag kept to its own section so it can't spread over the final chorus answers (the v2 `[Vocal: Harmony]` lesson). |
| [Outro] | joint "Just trying to be alright", `(leave the light on)` | CORRECT | |

### Compliance Checklist

| Check | Status | Notes |
|---|---|---|
| `[Title:]`, `[Production Direction:]`, `[Vocal Direction:]`, `[End]` | ✅ | |
| Style ≤1000 / Lyrics ≤4,950 target | ✅ | 996 / 4,949 |
| Same `( )` rule in Style and Vocal Direction | ✅ | identical sentence (string match) |
| No nested brackets in the direction blocks | ✅ | rule names voices without brackets |
| No pipe notation, no `[Tag Vocabulary]`, no v5.5 globals | ✅ | |
| No hums, beatboxing; overlaps only where tagged | ✅ | all echoes are words; Exclusions unchanged |
| Structure summary and TikTok audience line in Style | ✅ | structure now ends "gang chant, outro" |
| Pre-Chorus stop bare | ✅ | |
| Bridge at most one echo | ✅ | one |
| 988 note in PRODUCTION NOTES | ✅ | unchanged |

---

## Flagged Issues

1. **Relative parentheses rule is unlogged on V6** (voice-assignment risk MEDIUM). Render 3-4 takes and listen to Chorus 2: if "(not alone)" and "(piece by piece)" come out female, retag just Chorus 2 with the explicit form `[Female Vocal, Male Backing Vocals]` and log the result. Don't switch the whole song unless two or more sections fail.
2. **Counter-line may sequence instead of overlap.** If the Final Chorus plays it after the hook, add `[Vocal: Female Counter]` to the Final Chorus (a fifth tag, INFO only).
3. **Runtime at the top of the target.** If takes run past 3:35, cut the Post-Chorus to one chanted hook + the "We" couplet (saves ~3 s) before touching anything else.
4. **Carried from v2:** check the cold-open lines are sung, time the Pre-Chorus stop, and listen for a rushed `[Feel: Double-Time]` chorus.

---

## Strongest Line (blend)

> "(not alone)" — two words in his voice under her "You're not in this alone". In v2 he never repeated anything she said. Here he says it back, quietly, behind her, which is what someone does when they start to believe a thing but can't say it out loud yet. It sets up "(we're not through)" in the bridge and the shared "we" of the chant.

---

## Decision Gate

**Core 8.4 / Advanced 8.2 / Viral 9.0 / Vocal Blend 9.0, voice-assignment risk MEDIUM.** No core metric is below 7.5 and the risk is not HIGH, so the revise-once trigger does not fire and no revision was made. The remaining items are render checks. Next step: render when the user asks, starting with Chorus 2 and the Final Chorus to confirm voice assignment.
