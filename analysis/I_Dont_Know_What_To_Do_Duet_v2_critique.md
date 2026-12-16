# I Don't Know What to Do (Duet v2) — Professional Critique

**Date:** December 16, 2026
**Version analyzed:** Duet v2 (`songs/standalones/I_Dont_Know_What_To_Do_Duet_v2.md`): the high-energy alternative-rock redo written at the user's request ("can we make this a high alt-rock viral song"). D minor lifting to E minor, 150 BPM with half-time verses, full render layer. Scored as written, then revised once in place (see Revision), then re-scored.
**Analyzer:** Critic agent (SOP 02 — Full Multi-Layer Model: Layers 1 + 2 + 2.5 + Calibration, plus a Viral Readiness layer requested for this song; Layer 3 skipped)
**Album context:** Standalone — men's mental health duet in the user's best-performing theme, now aimed at short-form video (TikTok stitches and reels) as an alt-rock anthem.
**Previous scores:** RAW Core 6.0 / Advanced 4.4 → v2 (as written) Core 8.0 / Advanced 8.0 → v2 (revised) Core 8.2 / Advanced 8.0

**Thesis (stated in the file):** A man who has run out of answers admits he doesn't know what to do, and the woman beside him doesn't pretend to know either; she stays, and that is what changes.

**Timing basis:** 150 BPM in 4/4, one bar = 1.6 s. Half-time verse lines take 2 bars; chorus calls 2 bars and answers 1 bar (the file's plan). Planned total about 3:15-3:25; `tools/estimate-runtime.py --bpm 150` brackets it at 2:52-3:53. Length Target in the file: 3:00-3:30, intro ≤ 20 s, hook ≤ 1:00.

**Deterministic aids (run on this commit):** `tools/validate-song.py`: PASS (0 failures, 0 warnings), before and after the revision. `tools/lyric-lint.py`: 10 sections, 69 sung lines, 3 lines at 13-14 syllables, 0 at 16+, 0 clichés flagged (the linter's list is short; stock phrases below were found by hand). Character counts by Python `len()` on the extracted field text: see Revision.

---

## Core 12-Category Scores (v2 as written, before revision)

| Category | Score | Notes |
|---|---|---|
| Hook | 9/10 | "I don't know what to do" is the first sung line (~0:01, close-mic over muted guitar), returns three times in every chorus (his lines 1 and 3, then both voices on the closer), and pays off as "We don't know what to do"; the lead riff plays its melody in the interlude, so there is also an instrumental hook. |
| Lyrics | 7/10 | Her side is now concrete and present ("I see it in your hands", "I've seen the bills too — I know where we stand", "Borrow mine a while — give it back someday"), but four stock phrases remain on his side of Verse 2 and the bridge ("slams in my face", "losing control", "running out of faith", "drowning slow"). |
| Prosody | 8/10 | Chorus lines are 3-8 syllables, the 6/5/5 pre-chorus turn is intact, the `[Both]` pronoun clashes are gone; three verse lines run 13-14 syllables (fine over two half-time bars), and the do/do identity rhymes in the chorus are the deliberate hook repeat. |
| Arc | 8/10 | She moves from noticing (V1) to staying (C2 "I'm tired too") to hearing the worst thing he says (bridge "I would know") to "me neither", and the I → we ending is earned; the cost of the cuts is that his side moves less than hers between Verse 1 and Verse 2. |
| Structure | 8/10 | Cold open, 7-second riff, verse, stop-pre-chorus, 9-line chorus at ~0:58, stripped bridge, lifted final chorus, short outro, about 3:15-3:25; nothing bloated, and contrast comes from half-time/full-tempo switches and two dead stops. |
| Originality | 7/10 | The duet frame (his chorus lines fixed, her answers changing until she admits "me neither") is fresh for an alt-rock anthem, which usually runs on solo defiance; the same stock phrases that cap Lyrics also cap this. |
| Singability | 8/10 | Short chorus lines on open vowels ("do", "know", "go") are easy to shout; "I'm so damn tired" is the natural scream line; the 14-syllable "Smile for everybody — but I'm losing control" is the densest line, and "tired" (one or two syllables) needs a check on the first take. |
| Commercial Viability | 8/10 | Hook at 0:01, first chorus at ~0:58, radio length, a designed clip moment and an audience line in the style prompt fit short-form video well; it still depends on two Suno behaviours that are not logged yet (lyrics under `[Intro]`, a held band stop). |
| Genre Alignment | 8/10 | Honours alt-rock's formal rules (drop-tuned chug, half-time verse to full-tempo chorus, stop-time, riff interlude) and behavioural rules (raspy male belt, gang-chant hook); the female voice is declared strong rather than breathy, which keeps it in the genre. |
| Arrangement/Production | 8/10 | Clear dynamic arc with real negative space (Pre-Chorus hard cut, bridge drums out, two one-beat stops); one tag problem: `[Vocal: Harmony]` at the top of the Final Chorus tells Suno to harmonize the whole section, against the song's "one voice per line" rule. |
| Accent/Voice Coherence | 8/10 | Two distinct song characters (Moore): his plain-spoken "ain't"/"got nothing left" voice cracking into a belt, hers steady and short; "Then" openers went from 13 to 1, so she no longer sounds like a coach. |
| Emotional Intelligence | 9/10 | Companionship, not answers: "You don't have to know", "I'm tired too", "That's alright — me neither", "Rest — I'll stay awake"; the "If I disappear" exchange is heard and answered ("I'm here — I'm listening", "I would know") with no method, no detail and no romance, and the song ends on the two of them, not on a fix. |

### COMPOSITE SCORE: 8.0/10
(96/12 = 8.0). Lyrics (7) and Originality (7) are below the 7.5 revision threshold, so v2 was revised once in place (see Revision).

---

## Advanced Assessments

| Assessment | Score | Notes |
|---|---|---|
| Functional Layers (Moore) | 8/10 | All four layers are named (big live drums, punchy bass, distorted rhythm guitars, two voices plus lead guitar) and they thin on purpose: muted guitar alone in the cold open, one feeding-back guitar in the stop, drums out in the bridge and outro. |
| Soundbox & Proxemics (Lacasse) | 8/10 | Distance changes with meaning: intimate cold open → public chorus → intimate stop on "I don't think I am" → public → intimate half-spoken bridge → public lifted final chorus → close outro; the choruses put a two-people-in-a-room conversation at public distance, which is the genre's trade and a deliberate one here. |
| Musemic Signification (Tagg) | 8/10 | Minor mode, drop-tuned distortion and a strained raspy belt signify exhaustion turned into defiance; the lift stays minor so it does not read as triumph, and the outro's held VI chord reads as open rather than solved. |
| Scope of Vision (Dodge et al.) | 8/10 | Making a viral scream-along anthem that also handles passive suicidal thinking responsibly is hard, and the song does both by putting the dark exchange in the quietest section and giving her the last word in it. |
| Skip Test (A&R) | 8/10 | No 15-second dead zone: every chorus changes her answers, the bridge has the turn, the outro has a new line; the 26-second half-time Verse 2 right after the first chorus is the one window where a casual listener could drift. |

### ADVANCED COMPOSITE: 8.0/10
(40/5)

---

## Viral Readiness (requested for this song)

Scored 1-10 on the four criteria in the brief. These are Tier 3 platform heuristics, not measured outcomes.

| Criterion | v2 | Notes |
|---|---|---|
| Hook timing (hook in the first 15-20 s) | 9/10 | Sung at ~0:01 as a cold open, then the band hits at ~0:06. One point off for an untested risk: Suno sometimes treats `[Intro]` as instrumental and drops or mumbles lyrics placed there [Tier 3, not logged in this repo]. If the first take skips it, the hook still arrives at ~0:58, so check this first. |
| Clip-able moment (10-15 s stop/drop on the three bare lines, then slam back) | 8/10 | Designed and tagged: `[Transition: Hard Cut]` + `[Vocal: Dry / Close-Mic]` before "I keep saying I'm alright / You don't have to lie / I don't think I am", `[Dynamic: Full Impact]` on the chorus. Planned at ~0:45-0:58. Risk: 16 syllables only fill ~10 s if Suno leaves space between them; nothing tells it how long to hold the stop, so it may run 5-6 s. |
| Chantability (tight chorus, easy to scream, ~3:00-3:30) | 9/10 | 9-line choruses, his four lines identical every time, hook three times per chorus, "I'm so damn tired" as the scream line, about 3:15-3:25. |
| Dark-moment safety (handled with care, never glamorized) | 9/10 | Bridge is drums out, half-spoken, p; she answers each line, so his lines can't be clipped without hers; "way out" became "way through"; the 988 note is in PRODUCTION NOTES with an instruction to put it on screen for any clip using the bridge. Residual risk sits with whoever cuts the clip, not with the song. |

### VIRAL READINESS COMPOSITE: 8.8/10
(35/4)

---

## Suno Optimization Assessment

**Current Style approach:** genre first (high-energy alternative rock with emo edge and post-grunge weight), key, BPM, meter, feel switch and lift; palette as sounds; mood words; audience line; the two-part vocal block with the user's exact assignment rules; per-voice identities; plain-English structure summary. No artist or gear names.
**Compliance:** PASS (validator 0/0).
**Optimization verdict:** COULD IMPROVE (1 dimension SUBOPTIMAL: Space/Mood).

### 7-Point Dimensional Check

| # | Dimension | Current Choice | Assessment | Notes |
|---|---|---|---|---|
| 1 | Genre | Alt rock + emo edge + post-grunge weight | CORRECT | Signifies exhaustion and defiance; the two modifiers are neighbours, not an anti-pair. |
| 2 | Key / Mode | D minor → E minor | CORRECT | Minor is the right cue; D suits drop tuning and puts his belt at F4-A4. The lift is 0 of 2 on V6 so far, and the song survives without it. |
| 3 | BPM | 150, half-time verses | CORRECT | Inside the brief's 140-160; half-time gives the long verse lines room. |
| 4 | Instruments | Drop-tuned guitars, live drums, punchy bass, lead riff | CORRECT | Described as sounds, efficient. |
| 5 | Vocal style | Gritty mid-range male, strong clear female | CORRECT | Matches the genre's behavioural rules and the arc. |
| 6 | Era/Production | "Modern rock production" | CORRECT | Enough; an era anchor would spend characters the prompt doesn't have (981/1000). |
| 7 | Space/Mood | "Raw, desperate, defiant, hopeful" | SUBOPTIMAL | Four mood words, no space words; the intimate-vs-public switch lives only in the section tags. Not worth changing at 981 characters unless a render flattens the stop and bridge. |

### Section-Level Tag Assessment

| Section | Tags | Signification Check | Recommendation |
|---|---|---|---|
| [Intro] | Muted Guitar In, Dry / Close-Mic, Hit | CORRECT | Keep; check the first take actually sings the two lines. |
| [Interlude] | Drums In, Electric Guitar In, Full Impact | CORRECT | Keep. |
| [Verse 1] | Half-Time, Bass In, mf | CORRECT | Keep. |
| [Pre-Chorus] | Crescendo, Hard Cut, Dry / Close-Mic | CORRECT | Keep; if the stop is too short, add `[Instrument: Drums Out]` after the hard cut. |
| [Chorus] / [Chorus 2] | Double-Time, Full Impact, Belt (C1) | CORRECT | Watch: `[Feel: Double-Time]` is meant as "back to full tempo"; if a take doubles the 150 feel, swap to `[Feel: Straight]`. |
| [Verse 2] / [Pre-Chorus 2] | Half-Time, mp / Crescendo, Stop-Time | CORRECT | Keep. |
| [Bridge] | Half-Time, Drums Out, p, Stop-Time | CORRECT | Keep. |
| [Final Chorus] | Key Change, Drums In, ff, Harmony | MISMATCHED (before revision) | `[Vocal: Harmony]` applies to the whole section and invites both voices on every line; no feel tag leaves the band in the bridge's half-time. Fixed in the revision: Harmony → `[Feel: Double-Time]`. |
| [Outro] | Drums Out, p, Sustain | CORRECT | Keep. |

### Style Alternatives

The verdict is COULD IMPROVE on one dimension only, so these are A/B options, not required changes.

**Option A (as written, plus space words):** replace "Raw, desperate, defiant, hopeful." with "Desperate, defiant. Dry verses, wide choruses." (the prompt goes from 981 to 994 characters, measured with `len()`). Expected: a sharper close/public contrast at the stop and bridge, at the cost of "hopeful", which the lyric already carries.

**Option B (heavier, for an A/B take):** swap "emo edge and post-grunge weight" for "post-hardcore edge" and "Modern rock production" for "Tight punchy modern rock mix". Expected: harder chorus hits and more aggression; risk that her clear voice gets buried, so keep "cutting through the band".

Sliders: no recommendation (V6 UI exposure unknown).

### Compliance Checklist

| Check | Status | Notes |
|---|---|---|
| `[Title:]` above intro | ✅ | |
| `[Production Direction:]` | ✅ | |
| `[Vocal Direction:]` | ✅ | |
| Style Prompt ≤1000 chars | ✅ | 981 |
| Lyrics ≤5000 chars (target ≤4,950) | ✅ | 4,435 as written; 4,450 after revision |
| `[End]` at bottom | ✅ | |
| Section tags on own lines | ✅ | |
| Named `()` layers declared | ✅ | none used |
| Exclusions in `## EXCLUSIONS:`, plain comma-separated | ✅ | 237 chars; blocks lo-fi, acoustic ballad, piano ballad, EDM, trap |
| V6 format: no `[Tag Vocabulary]`, no v5.5 globals, no pipe notation | ✅ | |
| Genre first in Style Prompt | ✅ | |
| No contradictory tags | ⚠️ → ✅ | `[Vocal: Harmony]` section-wide vs "one voice per line"; fixed in revision |
| No artist names | ✅ | |
| No gear/model names | ✅ | |
| BPM specified | ✅ | 150 |
| V6: 2-4 tags per section | ✅ | 3-4 per section (voice labels not counted); `[Dynamic: Sustain]` before `[End]` is the allowed ending event |
| Duet: `[Male Vocal]` / `[Female Vocal]` / `[Male Vocal & Female Vocal]`, vocal-assignment rules in Style | ✅ | exact user wording present |
| Audience line, structure summary, header note on the alt-rock redo | ✅ | |

---

## Calibration & Technical Audit

- **Self-Score Delta:** v2 carries no self-score.
- **Layer Audit:** no `()` layers; per-line voice labels (Mode A), right for a call-and-response duet.
- **Production-Lyric Alignment:** the loudest sections carry the chant lines and the quietest carry the confession ("I don't think I am", "If I disappear"), so production reinforces meaning. One mismatch fixed in the revision (Final Chorus harmony tag). The RAW concern that "Screaming inside — but I don't let it show" would clash with a screaming band is gone because the line was cut.
- **Discovery Depth:** MEDIUM-HIGH. Second listens reward his fixed chorus lines against her changing answers, "I would know" answering his question with his own word, "Then we're not through" against the old "you're not through", and "me neither" turning the hook into a shared admission.

---

## Strongest Line

> "That's alright — me neither" — Seven syllables that do what the whole song is trying to do. In the RAW she answered the final "I don't know what to do" with "you don't have to", which is permission from above. Here she admits she doesn't know either, which is companionship from beside him, and it sets up "We don't know what to do / But we're not letting go" without a single promise. Close second: "I would know", three syllables that answer "Would they even know" with a plain fact about herself.

---

## Flagged Issues (v2 as written)

1. **Stock phrases left on his side of Verse 2** (caps Lyrics 7 and Originality 7)
   Current: "Smile for everybody — but I'm losing control" (14 syllables), "Every door I knock — slams in my face".
   Why: both could sit in any song on this subject; Verse 2 is where his life should show (Tenet 2), as "Every dollar's gone — before it hits my hand" does in the Pre-Chorus. This was RAW Recommendation 7 and v2 did not apply it.
   Fix (applied, keeping her answers and their rhymes): "Smile through every shift — hold it in on the drive home" (home/whole with "Drop the mask — let me see you whole"); "Every call I make — ends in not today" (today/same with "I heard every one — and I love you just the same", which now means she heard the calls). Alternatives: "Smile at work all day — then I sit outside the house alone"; "Every place I try — tells me not today".
   Left as written: "Running out of answers — running out of faith" (it sets up her "Borrow mine a while", one of her best lines) and "Nobody hears me — when I'm drowning slow" (a chorus-weight confession the user wrote; RAW critique said keep).

2. **`[Vocal: Harmony]` on the whole Final Chorus**
   Current: `[Key Change]`, `[Instrument: Drums In]`, `[Dynamic: ff]`, `[Vocal: Harmony]` above alternating lines.
   Why: section tags apply to the section, so this invites both voices on every line, the "vocal overlap confusion" the user excludes. Also, nothing moves the band out of the bridge's `[Feel: Half-Time]`.
   Fix (applied): replace with `[Feel: Double-Time]`. The `[Male Vocal & Female Vocal]` label on the last couplet already carries the harmony, as it does in Choruses 1 and 2. Tag count stays at 4.

3. **Lyrics under `[Intro]` may not be sung** (render check, not a lyric fault)
   Why: [Tier 3, community observation, not logged in this repo] Suno sometimes treats `[Intro]` as instrumental. The cold open is the hook-timing plan.
   Fix: render first and check 0:00-0:06. If the lines are skipped, keep the `[Intro]` tags but move the two sung lines into a short `[Pre-Chorus]` section placed right after them and before `[Interlude]`, so Suno reads them as a sung section. Log the result in `references/V6_TAG_DISCOVERY.md`.

4. **The Pre-Chorus stop may be shorter than 10 s**
   Why: three lines of 6/5/5 syllables only fill 10-13 s if Suno leaves rests between them; `[Transition: Hard Cut]` says the band stops but not for how long.
   Fix: check the first take. If it runs 5-6 s, add `[Instrument: Drums Out]` after the hard cut, or put an em-dash pause inside the lines ("I keep saying — I'm alright"). Don't pre-empt it; the current tags may be enough.

5. **`[Feel: Double-Time]` on the choruses could double the felt tempo**
   Why: intended as "back to 150 after half-time", and the V6 reference lists Double-Time as a lift, but a literal reading would be a frantic ~300 feel.
   Fix: listen for it; swap to `[Feel: Straight]` if the chorus sounds rushed.

6. **The cut "There ain't one answer — you've been strong too long"**
   Why: the RAW critique wanted it kept; it was cut for length and is a good line for an extended cut. Not a fault at radio length.

### Minor Notes

- "tired" (one or two syllables) on "I'm so damn tired / I know you're tired / I'm tired too": check the first take.
- "Why's it feel like — it never ends" lost its question mark per the repo rule; if the render flattens her inflection, restore it.
- Verse 2 line lengths differ from Verse 1 (linter INFO); Suno may reuse the verse melody and crowd the longer lines. Two bars per line at half-time gives room.
- Style Prompt is at 981/1000; any addition needs a matching cut.

---

## Revision (applied once, in place)

Trigger: Lyrics 7 and Originality 7 were below 7.5. Changes, all inside `songs/standalones/I_Dont_Know_What_To_Do_Duet_v2.md`:

| Where | Before | After |
|---|---|---|
| Verse 2, his line 2 | Smile for everybody — but I'm losing control | Smile through every shift — hold it in on the drive home |
| Verse 2, his line 3 | Every door I knock — slams in my face | Every call I make — ends in not today |
| Final Chorus tags | `[Vocal: Harmony]` | `[Feel: Double-Time]` |

Not changed: the hook, both cold-open lines, the Pre-Chorus stop, every female line, the bridge, the style prompt, the exclusions, the header and the 988 note. The change log in PRODUCTION NOTES was updated (Chorus 1 "Smile" entry, a new Verse 2 entry, the "Verse 2 kept" list, a Final Chorus tags entry, the Verse 2 rhyme scheme now dark/are, home/whole, today/same, faith/someday, and the measured counts).

**Re-check (Python `len()` on the exact field text, after revision):** LYRICS 4,450 (was 4,435; limit 5,000, target ≤4,950). STYLE PROMPT 981 (unchanged; limit 1,000). EXCLUSIONS 237. `tools/validate-song.py`: PASS (0 failures, 0 warnings). `tools/lyric-lint.py`: 3 lines at 13-14 syllables, 0 at 16+.

### Re-score after revision

| Category | Before | After | Why |
|---|---|---|---|
| Lyrics | 7 | 8 | Verse 2 now shows his day (the shift, the drive home, the calls that end in "not today") instead of two stock lines; "drowning slow" and "running out of faith" are the remaining familiar phrases. |
| Originality | 7 | 8 | With the two stock lines gone, the familiar phrases are down to two, both doing structural work; the fixed-lines/changing-answers frame is the song's own. |
| Arrangement/Production | 8 | 8 | The harmony-tag contradiction is fixed; the untested intro-lyrics and stop-length risks keep it at 8. |
| All other core categories | — | unchanged | |

**Core composite after revision: 8.2/10** (98/12 = 8.17). No core metric is below 7.5.
**Advanced composite after revision: 8.0/10** (unchanged).
**Viral readiness after revision: 8.8/10** (unchanged; the revision didn't touch the hook, the stop or the bridge).

---

## RAW vs v2 Comparison

### Core

| Category | RAW | v2 (as written) | v2 (revised) | Change RAW → final |
|---|---|---|---|---|
| Hook | 7 | 9 | 9 | +2 |
| Lyrics | 6 | 7 | 8 | +2 |
| Prosody | 6 | 8 | 8 | +2 |
| Arc | 7 | 8 | 8 | +1 |
| Structure | 5 | 8 | 8 | +3 |
| Originality | 6 | 7 | 8 | +2 |
| Singability | 7 | 8 | 8 | +1 |
| Commercial Viability | 6 | 8 | 8 | +2 |
| Genre Alignment | 6 | 8 | 8 | +2 |
| Arrangement/Production | 3 | 8 | 8 | +5 |
| Accent/Voice Coherence | 6 | 8 | 8 | +2 |
| Emotional Intelligence | 7 | 9 | 9 | +2 |
| **Core composite** | **6.0** | **8.0** | **8.2** | **+2.2** |

### Advanced

| Assessment | RAW | v2 (revised) | Change |
|---|---|---|---|
| Functional Layers | 3 | 8 | +5 |
| Soundbox & Proxemics | 4 | 8 | +4 |
| Musemic Signification | 3 | 8 | +5 |
| Scope of Vision | 7 | 8 | +1 |
| Skip Test | 5 | 8 | +3 |
| **Advanced composite** | **4.4** | **8.0** | **+3.6** |

### Viral readiness

| Criterion | RAW | v2 (revised) | Why it moved |
|---|---|---|---|
| Hook timing | 3 | 9 | RAW hook at ~41-62 s with no intro; v2 sings it at ~0:01. |
| Clip-able moment | 5 | 8 | RAW had the three lines but no stop; v2 cuts the band for them and slams back. |
| Chantability | 4 | 9 | RAW choruses ran 14-18 lines and changed shape, runtime 4:37-6:56 at 76 BPM; v2 choruses are 9 lines with fixed male lines, ~3:15-3:25. |
| Dark-moment safety | 5 | 9 | RAW answered "If I disappear" with "Don't say that" and the ambiguous "You already know" inside the final chorus, and ended on "find a way out"; v2 moves it to a quiet bridge, answers "I'm here — I'm listening" / "I would know", ends on "a way through", and has the 988 note. |
| **Composite** | **4.3** | **8.8** | **+4.5** |

What v2 kept from the RAW, as the RAW critique asked: the hook, the "I keep saying I'm alright / You don't have to lie / I don't think I am" turn, "You didn't have me back then", "Every dollar's gone — before it hits my hand", "Why's it feel like — it never ends", the "still breathing / not through" exchange, and the I → we final line. What it lost: most of the RAW bridge, including "There ain't one answer — you've been strong too long".

---

## Priority Recommendations

1. On the first render, check that the cold-open lines under `[Intro]` are sung (Issue 3). Expected: protects Hook timing 9; if they're skipped, the hook falls back to ~0:58.
2. On the same take, time the Pre-Chorus stop; add `[Instrument: Drums Out]` after the hard cut only if it runs under ~8 s (Issue 4). Expected: Clip-able moment 8 → 9.
3. Listen for a rushed chorus from `[Feel: Double-Time]`; swap to `[Feel: Straight]` if needed (Issue 5).
4. Log the `[Key Change]`, `[Intro]` lyrics and stop-length results in `references/V6_TAG_DISCOVERY.md` (the key change is 0 of 2 so far).
5. Optional: A/B Style Option A (space words) if the takes flatten the close/public contrast.
6. Optional, for an extended cut: bring back "Tell me what's right — what I'm doing wrong / There ain't one answer — you've been strong too long" in the bridge (Issue 6).
7. For any clip, visualizer or caption, use the 988 note from PRODUCTION NOTES, on screen for clips that include the bridge.

---

## Decision Gate

**Core composite 8.2/10 (revised) — in the 7.0-8.4 band: revise, then re-critique.**

The one revision the workflow allows has been made and re-scored here, and every core metric is now 8 or higher. The remaining items are render checks (Issues 3-5), not writing problems, so the next useful step is a render when the user asks for one, not another rewrite. The advanced composite (8.0) matches the core, so the song is well made and has depth; the viral readiness composite (8.8) is the strongest of the three.
