# I Don't Know What to Do (Duet) — Professional Critique

**Date:** December 16, 2026
**Version analyzed:** Duet RAW (`songs/standalones/I_Dont_Know_What_To_Do_Duet_RAW.md`): the user's current duet lyrics, saved byte-for-byte, with no style prompt, key, tempo, exclusions, direction blocks or production notes. The user has asked for a redo; this report is the baseline for it.
**Analyzer:** Critic agent (SOP 02 — Full Multi-Layer Model: Layers 1 + 2 + 2.5 + Calibration; Layer 3 skipped)
**Album context:** Standalone — men's mental health duet in the user's best-performing theme and Formula 1 (Vulnerability) lane: a burned-out, broke, exhausted man, answered line by line by a supportive female voice.

**Inferred thesis (not stated in the file):** A man at the end of his strength admits he doesn't know what to do, and the voice beside him answers that he doesn't have to know it alone.

**Timing basis used throughout:** no tempo was given, so timings assume 76 BPM in 4/4 (inside the 72-85 BPM vulnerability band in `references/SUNO_STYLE_GENRE_REFERENCE.md`), where one bar lasts 3.16 s. The song mixes 3-6 syllable chorus lines with 10-15 syllable verse lines, so the estimate uses 1.0-1.5 bars per sung line. `tools/estimate-runtime.py --bpm 76 --target ballad`: **4:37 at 1.0 bar per line, 6:56 at 1.5**, first chorus at **~41-62 s** after the first sung word (there is no intro, so track time is the same). No `Length Target:` is given; the closest preset is `ballad` (4:00-5:00, first chorus ≤ 1:10).

**Deterministic aids:** `tools/lyric-lint.py` (heuristic mode): 9 sections, 88 sung lines, 4 lines at 13-15 syllables, 0 at 16+, 1 cliché flagged ("falling apart"), 1 cliché rhyme pair (face/place); rhyme labels were checked by hand. `tools/validate-song.py` was not run: the RAW carries `<!-- validate: skip -->` because it is not a render file. Lyrics as submitted: 3,704 characters (of 5,000), before any tags or direction blocks are added. Line counts by voice (counted from the file): Male 39, Female 37, Both 12.

**Duet-convention check (user's preferences in `.kiro/steering/output-preferences.md`):** Male then Female per exchange ✅ (every section opens with him); about 4 exchanges per verse ✅; `[Male Vocal]` / `[Female Vocal]` capitalized ❌ (the file uses `[Male]` / `[Female]` / `[Both]`); separation and harmony declared in a Style Prompt ❌ (no Style Prompt); `vocal overlap confusion` in Exclude ❌ (no Exclude field); a duplicated `[Male]` tag in the Final Chorus (two in a row before "Nobody hears me").

---

## Core 12-Category Scores

| Category | Score | Notes |
|---|---|---|
| Hook | 7/10 | "I don't know what to do" is a raw, textable confession hook (Lyric/Title) with a chantable second hook in "I'm so damn tired", but it first arrives ~41-62 s after the first sung word with no intro tease, and the chorus around it changes shape every time (18, 14 and 15 lines, different closers), so the hook never settles into one repeatable unit. |
| Lyrics | 6/10 | Real moments ("Every dollar's gone — before it hits my hand", "Smile on my face", "You didn't have me back then", "Then borrow mine") sit among stock phrases ("falling apart", "slams in my face", "losing control", "not a machine — you've got a heart", "find the light"), an identical rhyme (dark/dark), one incomplete line ("you don't gotta hold") and one unclear line ("carry it all for two"). |
| Prosody | 6/10 | Lines run 3-15 syllables, with four at 13-15 ("Then let it break for a minute — you don't have to hold it in" is 15); the em-dashes give natural breaths and the shrinking 6/5/5 pre-chorus turn is excellent, but identical rhymes stack up (dark/dark, do/do, through/through, "apart" three times across V2 and the bridge) and the two `[Both]` couplets put words in the wrong mouth. |
| Arc | 7/10 | V2 adds new information (the sleepless night, doors slamming, faith running out), Pre-Chorus 2 turns on "You didn't have me back then", and the final chorus moves from "I" to "We don't know what to do / But we're not letting go"; the cost is that she answers in the same fix-it mode from the first line to the last, so only one of the two characters moves. |
| Structure | 5/10 | V-PC-C-V-PC-C-B-FC-Outro with no intro, 4:37-6:56 at 76 BPM against a 4:00-5:00 ballad norm; the choruses run 14-18 lines (~45-60 s each), the bridge is 10 lines (a prose-bridge length), and nothing is marked for space or contrast. |
| Originality | 6/10 | The territory is well mapped, and the line-by-line dialogue between the struggling man and the person who hears him is the song's fresh angle; the best moves ("I keep saying I'm alright / You don't have to lie / I don't think I am", "You didn't have me back then", "If I'm still breathing / Then you're not through") are surrounded by about ten familiar phrases. |
| Singability | 7/10 | The short chorus lines on open vowels ("do / know / through / slow / go") are easy to sing and hum, and "I'm so damn tired" is a natural chant; the 13-15 syllable lines crowd at 76 BPM, "tired" can be one or two syllables, and the `[Both]` lines will make two singers trip over "I'm" and "you're". |
| Commercial Viability | 6/10 | It is the user's best-performing theme and a duet widens the audience (mental-health playlists, short-form clips of the "I keep saying I'm alright" exchange), but it is not render-ready, the hook is late, and the likely runtime is long for streaming and may exceed the 6:00 render cap at slower phrasing. |
| Genre Alignment | 6/10 | The lyric honors the semiotic and behavioural rules of a confessional duet (Fabbri: first-person, plain-spoken dialect, call and response), but no genre, key, tempo or palette is declared, so the genre identity is left to Suno. |
| Arrangement/Production | 3/10 | No production is specified; the only arrangement information is the voice labels, so Suno would choose the dynamic arc, instrumentation, contrast and how the two voices are staged. |
| Accent/Voice Coherence | 6/10 | Two clear song characters (Moore) in a consistent plain-spoken voice ("ain't", "don't gotta", "it don't end like that"), but she is one-note: 13 of her 37 lines start with "Then" and 11 contain "you don't have to / gotta", the `[Both]` couplets blur who is speaking, and no vocal identity is given for either singer. |
| Emotional Intelligence | 7/10 | Authentic and generous where she stays with him ("You don't have to lie", "You didn't have me back then", "I hear every breath"), but too many of her lines offer fixes or false answers ("We'll find another way — it don't end like that", "Or maybe it's pushing you — to a different place"), and her reply to "If I disappear" is "Don't say that", which shuts the disclosure down instead of hearing it. |

### COMPOSITE SCORE: 6.0/10
(72/12 = 6.0)

---

## Advanced Assessments

| Assessment | Score | Notes |
|---|---|---|
| Functional Layers (Moore) | 3/10 | Only the melodic layer (two voices) exists; no beat, bass or harmonic filler is named, so layer balance and subtraction are left to Suno. |
| Soundbox & Proxemics (Lacasse) | 4/10 | The lyric implies an intimate two-person conversation (a kitchen at night, "I hear every breath") that begs for close, dry staging with her voice just beside his, but nothing stages it and nothing changes the distance across the song. |
| Musemic Signification (Tagg) | 3/10 | No timbre, texture or space is named; a default render of "drowning", "screaming inside" and "so damn tired" is as likely to come out as a big pop-rock power ballad as an intimate confession. |
| Scope of Vision (Dodge et al.) | 7/10 | Turning a solo confession into a dialogue where support answers each line is an ambitious and right idea for this theme, and the I → we ending reaches for something; the execution keeps her in advice mode, which holds the idea back. |
| Skip Test (A&R) | 5/10 | No intro and the first hook at ~41-62 s; the "tired" block and "Nobody hears me — when I'm drowning slow" return in every chorus, so the second half of each 45-60 s chorus is the window where a casual listener drifts; the 10-line bridge has a turn but takes ~30-45 s to reach it. |

### ADVANCED COMPOSITE: 4.4/10
(22/5)

---

## Suno Optimization Assessment

**Current Style approach:** None. No Style Prompt, genre, key, BPM, vocal identities, instrument palette, exclusions, direction blocks or V6 section tags were provided.
**Compliance:** ISSUES — missing Style Prompt, Exclude field, `[Title:]`, `[Production Direction:]`, `[Vocal Direction:]`, `[Intro]`, `[End]`, the duet declaration (who sings, separation, where they sing together), and every V6 production tag; voice labels are `[Male]` / `[Female]` / `[Both]` instead of the user's standard `[Male Vocal]` / `[Female Vocal]` / `[Male Vocal & Female Vocal]`.
**Optimization verdict:** MISMATCHED (all 7 dimensions unset; Suno would infer genre, vocals and arrangement from the words alone). Build the render layer before any render.

### 7-Point Dimensional Check

| # | Dimension | Current Choice | Assessment | Notes |
|---|---|---|---|---|
| 1 | Genre | None | WRONG (unset) | Male vulnerability maps to dark indie, lo-fi indie rock, atmospheric folk or neo-soul (SUNO_STYLE_GENRE_REFERENCE, Genre-Emotion table). Unset, "screaming inside", "drowning" and "losing control" could pull Suno toward a belted pop-rock ballad. |
| 2 | Key / Mode | None | WRONG (unset) | Minor mode is the right primary cue (Eerola, Friberg & Bresin). A minor or E minor are the lane defaults; both sit well for a baritone lead and a mezzo answer. A lift to the relative major (C or G) only under the final "we're not letting go" would make the I → we turn audible. |
| 3 | BPM | None | WRONG (unset) | 72-80 BPM: conversational, and slow enough for the 10-12 syllable verse lines without rushing. |
| 4 | Instruments | None | WRONG (unset) | Needed: a small, warm, acoustic palette (fingerpicked guitar or felt piano, soft bass, brushed or muted kit, a low pad or strings saved for the choruses) and a bridge stripped to one instrument. |
| 5 | Vocal Style | None | WRONG (unset) | Two identities must be declared: a raw, tired, close baritone that cracks but is never belted, and a warm, low, steady female voice that sounds present and unhurried, not bright or preachy. |
| 6 | Era/Production | None | N/A | Not required; "intimate, dry, close-mic, room tone" production words do more than an era would. |
| 7 | Space/Mood | None | WRONG (unset) | The song is two people in one room; two or three space words (dry close verses, slightly wider choruses, intimate ending) would carry it. |

### Section-Level Tag Assessment

The submission has section labels and voice labels only. Recommended V6 tags (2-4 per section, canonical grammar, no pipe notation):

| Section | Current Tags | Signification Check | Recommendation |
|---|---|---|---|
| [Intro] (missing) | none | MISMATCHED (absent) | Add `[Intro]` with `[Instrument: Acoustic Guitar In]`, `[Dynamic: pp]`, and optionally his spoken "Long day again" as a 7-second cold open. |
| [Verse 1] | voice labels only | MISMATCHED (untagged) | `[Instrument: Piano In]`, `[Dynamic: p]`, `[Vocal: Close-Mic]` |
| [Pre-Chorus] | voice labels only | MISMATCHED (untagged) | `[Instrument: Bass In]`, `[Dynamic: Crescendo]`, and a `[Dynamic: Silence]` or hard stop before "I don't think I am" |
| [Chorus] | voice labels only | MISMATCHED (untagged) | `[Instrument: Drums In]`, `[Dynamic: Full]` (keep "full" modest in this lane) |
| [Verse 2] | voice labels only | MISMATCHED (untagged) | `[Instrument: Drums Out]`, `[Dynamic: mp]` |
| [Pre-Chorus 2] | voice labels only | MISMATCHED (untagged) | `[Dynamic: Crescendo]`, `[Transition: Drum Fill]` |
| [Chorus] (2) | voice labels only | MISMATCHED (untagged) | `[Instrument: Strings In]`, `[Dynamic: Full]` so Chorus 2 has a new colour |
| [Bridge] | voice labels only | MISMATCHED (untagged) | `[Instrument: Drums Out]`, `[Instrument: Bass Out]`, `[Dynamic: pp]`, `[Vocal: Half-Spoken]` |
| [Final Chorus] | voice labels only | MISMATCHED (untagged) | `[Instrument: Drums In]`, `[Instrument: Bass In]`, `[Dynamic: Full]`; `[Key Change: Up a whole step]` is not recommended here (it would read as triumph) |
| [Outro] | voice labels only | MISMATCHED (untagged) | `[Instrument: Drums Out]`, `[Dynamic: Fade Out]`, then `[End]` |

### Style Alternatives

Both prompts put genre first, name the key and tempo, contain no artist or gear names, and declare the duet. Pair either with this Exclude field:

```
trap drums, autotune, EDM drops, bright pop production, happy energy, stadium rock, belted vocals, operatic vocals, choir, vocal overlap confusion
```

**Option A (dark indie acoustic ballad, A minor, 76 BPM):**
```
Dark indie acoustic ballad with soft cinematic swells, A minor, 76 BPM, 4/4. Intimate late-night conversation in a quiet kitchen: fingerpicked acoustic guitar and sparse felt piano in the verses, warm bass and a soft muted kick from the pre-chorus, slow full drums and a low string pad only in the choruses, bridge stripped to piano alone. Dry, close-mic verses, slightly wider choruses, intimate ending. Vocal arrangement: male and female duet with clear separation, alternating lines, never overlapping except where tagged together. Male baritone lead: raw, tired, imperfect, audible breaths, cracking but never belted. Female mezzo answer: warm, low, steady and unhurried, close beside him, calm rather than bright, never preachy. They harmonize only on the last lines of the final chorus and the outro. Weary, honest, quietly hopeful. English lyrics.
```
(854 characters)
Reasoning: Formula 1 as the reference tables define it (dark indie, minor, 72-85 BPM, close imperfect vocal, minimal), with the swells held back for the choruses so the verses stay a two-person room. Declaring her as low and unhurried is the production half of "presence, not advice".
Expected improvement: a quiet, believable conversation instead of a power ballad; clear male/female separation; harmony saved for the "we" ending, so the turn is heard as well as read.
Slider recommendation (optional, v5.5-era starting points): Weirdness 40% / Style Influence 65%.

**Option B (slow soul ballad with lo-fi texture, E minor, 72 BPM):**
```
Slow soul ballad with lo-fi texture, E minor, 72 BPM, 4/4. Warm and worn: soft Rhodes and room tone in the verses, round upright-style bass from the pre-chorus, brushed drums with a lazy backbeat in the choruses, faint tape saturation, a low organ pad under the final chorus, bridge down to Rhodes and voice. Close, dry and conversational throughout, opening only a little in the last chorus. Vocal arrangement: male and female duet with clear separation, alternating lines, singing together only where tagged. Male baritone lead: tired, husky, half-sung, breaking on the high words, never belted. Female alto answer: warm, grounded and patient, sung softly beside him, more listening than telling. Harmony only on the final lines. Exhausted, tender, steady. English lyrics.
```
(774 characters)
Reasoning: soul carries comfort and endurance as well as pain (Tagg), which suits a song where one voice holds the other up; the slower tempo and Rhodes give the long verse lines more room.
Expected improvement: more warmth and a stronger sense of the second person in the room, at the cost of some of the indie rawness the user's lane is known for; a useful A/B against Option A.
Slider recommendation (optional, v5.5-era starting points): Weirdness 40% / Style Influence 60%.

### Compliance Checklist

| Check | Status | Notes |
|---|---|---|
| `[Title:]` present above intro | ❌ | Add `[Title: I Don't Know What to Do]` |
| `[Production Direction:]` present | ❌ | Missing |
| `[Vocal Direction:]` present | ❌ | Missing |
| Style Prompt ≤1000 chars | ❌ | No Style Prompt (Options A/B: 854 and 774) |
| Lyrics ≤5000 chars (with tags) | ✅ | 3,704 as submitted; only ~1,300 left for tags and direction blocks, another reason to shorten the choruses |
| `[End]` at bottom (legacy `[end]` accepted) | ❌ | Missing |
| Section tags on own lines | ✅ | Yes |
| Named `()` layers declared in Style | ✅ | None used |
| Exclusions in Exclude field (`## EXCLUSIONS:`), plain comma-separated, no dash prefix | ❌ | No Exclude field |
| V6 format: no `[Tag Vocabulary]` block, no v5.5 global tags, no pipe notation | ✅ | None present (nothing to migrate) |
| Genre is FIRST in Style Prompt | ❌ | No Style Prompt |
| Style tag count (v5.5-era heuristic: 5-8, not >10 -- re-validate on V6) | ❌ | No Style Prompt (INFO only on V6) |
| No contradictory tags | ✅ | No tags |
| No artist names in Style/Production Direction | ✅ | None |
| No gear/model names | ✅ | None |
| BPM/tempo specified | ❌ | Missing |
| V6: 2-4 tags per section (not per line) | ❌ | 0 production tags in every section; voice labels are non-standard |

---

## Calibration & Technical Audit

- **Self-Score Delta:** no self-score was provided, so there is no delta to report.
- **Layer Audit:** no parenthetical layers. The duet uses per-line voice labels (Mode A), which is right for this conversation, but the labels need the user's standard names and a Style declaration of separation and harmony.
- **Production-Lyric Alignment:** unspecified, so this is a risk, not a finding. "Screaming inside — but I don't let it show" only works if the music doesn't scream; an undirected render is likely to belt the choruses and turn a confession into an anthem. The `[Both]` lines will most likely be sung in unison, which makes the pronoun clashes audible.
- **Discovery Depth:** MEDIUM. A second listen rewards the shift from "I don't know what to do" to "We don't know what to do", the pun in "If I'm still breathing / Then you're not through" against all the "getting through" lines, and "You didn't have me back then" recasting "again and again".

---

## Strongest Line

> "You didn't have me back then" — Six syllables that answer "Feels like I've been here — again and again" without denying it. She doesn't tell him this time is different because things will improve; she tells him one fact that is different, which is her. That is the companionship move `MUSIC_PRODUCTION_THEORY.md` asks of this song (support without dismissing, no false answer), and it is the only time the female voice gives presence instead of a plan. The v2 redo should write her whole part from this line.
>
> Close second: the pre-chorus turn "I keep saying I'm alright / You don't have to lie / I don't think I am" (6 / 5 / 5). The lines shrink as the mask comes off, she gives permission instead of advice, and he answers with the truest sentence in the song. The hook, "I don't know what to do", earns its place the same way: a plain confession that needs no image (Tenet 2).

---

## Flagged Issues

1. **No Suno render layer**
   Current: lyrics and voice labels only. There is no Style Prompt, Exclude field, `[Title:]`, `[Production Direction:]`, `[Vocal Direction:]`, `[Intro]`, `[End]`, duet declaration or V6 section tags.
   Why: Arrangement/Production (3), Genre (6) and Commercial (6) are capped by this gap, and the whole advanced layer sits at 3-5. The song depends on staging two people in one quiet room (Lacasse), and an unset render may belt it.
   Fix: build the render layer from Style Option A or B, the Exclude field above, `[Title: I Don't Know What to Do]`, a `[Production Direction:]` (intimate, dry, two people in one room; choruses lift only a little; bridge stripped; no big key-change finish), a `[Vocal Direction:]` naming both identities and the arc (he goes from guarded to cracked open to steadier; she stays low and steady and gets closer), the section tags in the table above, and `[End]`.

2. **The female voice gives advice instead of presence (pattern)**
   Current: 13 of her 37 lines open with "Then" ("Then let it break", "Then lean some on me", "Then drop the mask", "Then borrow mine", "Then stop trying alone", "Then rest right here", "Then hold onto me", "Then let it out", "Then slow it down", "Then stay right here", "Then stay — we'll find the light"...), and 11 contain "you don't have to / you don't gotta". Two lines go further into false answers: "We'll find another way — it don't end like that" and "Or maybe it's pushing you — to a different place".
   Why: "Then..." makes each of her lines a response to a problem statement, so she answers every confession with an instruction. Over the song she sounds like a coach, which is the opposite of the brief for this song: offer companionship, not false answers, and support without dismissing (`MUSIC_PRODUCTION_THEORY.md`, A18). "Maybe it's pushing you to a different place" is a silver lining offered to a man whose doors are slamming, and "it don't end like that" is a promise she can't keep. It also makes her one-note (Accent/Voice 6) and keeps her from changing across the song (Arc 7).
   Fix: cut "Then" from most of her lines and let her witness, share or stay. Keep at most one or two instructions per section. Examples:
   a) "Deadlines stacking up — I'm breaking again" / "I see it in your hands — I see it when you come in" (presence: she notices, she doesn't instruct).
   b) "Every dollar's gone — before it hits my hand" / "I know what's in the drawer — I've seen the bills, I understand" or "Then it's gone for both of us — I'm in this with you, man" (shares the problem instead of promising a way out).
   c) "Every door I knock — slams in my face" / "I heard every one — I was standing in that place" (she was there; no silver lining).
   d) Model her on "You didn't have me back then": statements of fact about herself ("I'm still here", "I stayed up too", "I'm not going anywhere") rather than about what he should do.

3. **"If I disappear / Would they even know?": the reply shuts the disclosure down**
   Current (Final Chorus, lines 10-13, not the bridge): "[Male] If I disappear / [Female] Don't say that / [Male] Would they even know? / [Female] You already know"
   Why: this is the most serious moment in the song: he voices passive suicidal thinking. Including it is honest and can help a listener who has had the same thought, but her first response, "Don't say that", is the response support guidance warns against: it tells him to stop talking about it. "You already know" is ambiguous; a listener in a bad place can hear it as "yes, you already know nobody would notice". The moment is also squeezed into four short lines inside the final chorus, where the song is trying to resolve, so the most important exchange gets the least room.
   Fix (keep his lines; change hers so she takes it seriously, stays, and answers the question with herself):
   a) "[Male] If I disappear / [Female] I'm listening / [Male] Would they even know? / [Female] I would know" (she asks him to keep talking and answers with one plain fact).
   b) "[Female] Say it — I'm right here" for line 2 and "[Female] I'd know — I'd be the one at your door" for line 4 (physical, specific, no lecture).
   c) Move the exchange into the bridge, where the turn has space, and let the final chorus answer it ("We don't know what to do / But we're not letting go").
   For release, add a short content note with a crisis line to the description and any lyric video, as was done for Echoes in the Silence: "If you're struggling, you don't have to carry it alone. In the US, call or text 988 ([988lifeline.org](https://988lifeline.org)). Elsewhere, find a local line at [findahelpline.com](https://findahelpline.com)."

4. **`[Both]` lines one voice can't truthfully sing**
   Current: Chorus 1 "[Both] I'm just trying to get through / That's what I'm here to do"; Choruses 1 and 2 "[Both] I'm so damn tired / Yeah, you're so damn tired"
   Why: "I'm just trying to get through" is his line and "That's what I'm here to do" is hers; sung together, each singer sings one false line. In the "tired" couplet both singers sing "I'm" and then both sing "you're", so the pronouns cancel out, the same fault the user's Never Made to Mix payoff had. In unison the listener hears two people contradicting themselves at the emotional peak.
   Fix:
   a) Split them: "[Male Vocal] I'm just trying to get through / [Female Vocal] I'm here to see you through".
   b) Turn the tired couplet into companionship, the "me too" move named for this song in `MUSIC_PRODUCTION_THEORY.md`: "[Male Vocal] I'm so damn tired / [Female Vocal] I'm tired too", or sing it together as "[Male Vocal & Female Vocal] We're so damn tired".
   c) Save shared lines for the "we" ending only, so unison itself becomes the payoff.

5. **The chorus is long, and it changes every time**
   Current: Chorus 1 is 18 lines, Chorus 2 14, Final Chorus 15 (about 45-60 s each at 76 BPM). Chorus 1 ends "I don't know what to do / We'll find a way through", Chorus 2 has no closer, and his line 4 slot moves around ("I'll figure it out with you", "I'm right here with you", "I've been barely getting through").
   Why: a chorus this long sags in its second half (Skip Test 5), and because the frame keeps changing, the listener can't learn where the hook will come back. The strong device here is that his lines stay the same while her answers change; that only reads if his lines really are fixed.
   Fix: write one 8-line chorus skeleton where his four lines are identical every time ("I don't know what to do" ×2, "Everything keeps piling up", "I'm so damn tired") and only her answers evolve, moving her from listening (C1) to staying (C2) to sharing (FC). Move the "Nobody hears me — when I'm drowning slow" quatrain to a post-chorus used once or twice, or into the verses. That also frees about 600-900 characters for the render layer.

6. **Identical rhyme in Verse 2: dark/dark**
   Current: "Another night awake — staring into the dark" / "You don't gotta fix your whole life — in the dark"
   Why: an identity rhyme on the line that should answer him (Pattison: rhyme types), and she starts with yet another "you don't gotta".
   Fix:
   a) "I'm awake here too — sitting where you are" (she shares the sleepless night; are/dark is an assonance rhyme that keeps the "ar" chain into "apart / heart").
   b) "Leave the list till morning — let me hold your arm" (physical; arm/dark assonance).

7. **Incomplete line: "you don't gotta hold"**
   Current: "Then drop the mask — you don't gotta hold"
   Why: "hold" has no object (hold it in? hold on? hold the mask?), and the line was bent to rhyme with "control" (rhyme forcing).
   Fix:
   a) "Drop the mask — let me see you whole" (perfect-family rhyme with "control"; she wants to see him, not fix him).
   b) "Drop the mask — it's just me at home" (control/home assonance; places them in the room).

8. **Unclear line: "carry it all for two"**
   Current: "You forgot — you don't have to carry it all for two" (13 syllables)
   Why: it can be read as "you don't have to carry it for both of us", which makes her sound like part of his load, when the meaning she wants is "there are two of us to carry it". It is also the longest line in the bridge.
   Fix:
   a) "You forgot — there's two of us to carry this" (10).
   b) "You forgot — I've got the other end of this" (10; a physical image of lifting something heavy together, with no lecture).

9. **Ten-line bridge with two long lines and a repeated "apart"**
   Current: the bridge runs 10 lines, two of them 13-14 syllables ("If I stop for a second — everything falls apart", "You forgot — you don't have to carry it all for two"), and "apart" ends two of its lines after already ending a V2 line.
   Why: 9+ lines is a prose-bridge length (critique.md flag patterns); the turn ("If I'm still breathing / Then you're not through") is strong but arrives 30-45 s into the section.
   Fix: trim to 4-6 lines that keep "If I stop for a second", "There ain't one answer — you've been strong too long" and the "still breathing / not through" exchange; or use the bridge for the "If I disappear" exchange (Issue 3c) and let "still breathing / not through" be her reply.

10. **Non-standard voice tags and a duplicate tag**
    Current: `[Male]`, `[Female]`, `[Both]`; two `[Male]` tags in a row in the Final Chorus before "Nobody hears me".
    Why: the user's standard is `[Male Vocal]` / `[Female Vocal]` (and `[Male Vocal & Female Vocal]` for shared lines, as in Never Made to Mix); consistent labels plus a Style declaration are what keep Suno's two singers apart.
    Fix: rename throughout, merge the duplicate, and declare the duet in the Style Prompt.

11. **Stock phrases in the verses**
    Current: "falling apart", "Every door I knock — slams in my face" (face/place cliché pair), "Running out of answers — running out of faith", "You're not a machine — you've got a heart", "losing control", "Then stay — we'll find the light".
    Why: these could sit in any song on this subject (Originality 6); the verses are where the song should show his life (Tenet 2 and Tenet 6), as "Every dollar's gone — before it hits my hand" does. "Nobody hears me — when I'm drowning slow" is a chorus confession and can stay (Tenet 2).
    Fix: replace with physical detail from the burned-out, broke, exhausted brief, for example: "Fell asleep at a red light — on the long drive home", "Phone face down on the counter — so I don't see the bank", "Kids asleep before I'm home", "Twelve-hour shift — and the light's still on at the shop". She can answer with a matching detail instead of a maxim.

12. **Late hook and no intro**
    Current: the first "I don't know what to do" arrives after 13 sung lines (~41-62 s), with no intro.
    Why: past the 5-30 s hook-signal window; the 7-second window is carried only by his first line.
    Fix: add a short intro with the hook tease (him alone, near-spoken: "I don't know what to do"), or trim Verse 1 to 6 lines and the pre-chorus to the 3-line turn.

### Minor Notes

- "Then let it break for a minute — you don't have to hold it in" is 15 syllables; "Let it break a minute — you don't have to hold it in" (13) or "Let it break — you don't have to hold it in" (10).
- Outro "Just trying to find a way out" can be heard as escape in a song that has just voiced "If I disappear"; "Just trying to find a way through" ties back to Chorus 1's "We'll find a way through" and removes the double reading.
- Three lines end in a question mark ("it never ends?", "what did I lose?", "Would they even know?"); the repo rule is no end punctuation, though questions often help Suno's inflection, so keep them if the render sounds right.
- "Then why's it feel like — it never ends?" is one of her best lines: she gently refuses his "just a phase" without arguing. Keep it (without "Then").
- "If I'm still breathing / Then you're not through" is a good pun on all the "getting through" lines; keep it, perhaps without "Then" ("You're still breathing — so you're not through").
- "It ain't the walls — it's the weight that you never confess" (13) is a strong reframe; trim "that" to tighten it.
- "tired" can be one or two syllables; the four "tired" lines will be sung however Suno chooses, so check the first render.

---

## Priority Recommendations

1. Rewrite her part from "You didn't have me back then": presence, shared experience and plain facts about herself instead of "Then..." instructions and false answers (Issue 2). Expected: Emotional Intelligence +1-2, Accent/Voice +1-2, Arc +1.
2. Rewrite her side of "If I disappear" so she takes it seriously and answers with herself ("I'm listening" / "I would know"), give the exchange room (bridge), and add the 988 note at release (Issue 3). Expected: Emotional Intelligence +1, and lower release risk.
3. Build the render layer: Style Option A (or B), Exclude, `[Title:]`, both direction blocks, `[Male Vocal]` / `[Female Vocal]` labels, V6 tags, intro and `[End]` (Issues 1, 10, 12). Expected: Arrangement +4-5, Genre +2, Commercial +1, and the advanced composite roughly doubles.
4. Fix one 8-line chorus skeleton (his lines fixed, her answers evolving) and move the "drowning slow" quatrain to a post-chorus (Issue 5). Expected: Structure +2, Hook +1, Skip Test +2, and runtime near 4:00.
5. Split the `[Both]` lines, using "I'm tired too" for the companionship beat (Issue 4). Expected: Prosody +1, Singability +1.
6. Fix dark/dark, "you don't gotta hold" and "carry it all for two" (Issues 6-8), and trim the bridge to 4-6 lines (Issue 9). Expected: Lyrics +1, Prosody +1.
7. Replace the verse stock phrases with physical detail from his work, money and home life (Issue 11). Expected: Lyrics +1, Originality +1.
8. Keep, unchanged in meaning: the hook "I don't know what to do", the "I keep saying I'm alright / You don't have to lie / I don't think I am" turn, "You didn't have me back then", "Every dollar's gone — before it hits my hand", "Then why's it feel like it never ends", "still breathing / not through", and the I → we final line.

---

## Decision Gate

**Core composite 6.0/10 — Falls below 7.0**

→ **Return to writing with a new approach (Stage 1 → 2).** The user has already asked for a redo, so the v2 file is that rewrite. Keep the thesis, the hook and the three strengths named in Recommendation 8; rebuild her role around presence instead of advice, rebuild the chorus as one fixed skeleton, handle the "If I disappear" exchange with care, and add the full render layer.

The advanced composite (4.4) is lower than the core because nothing about the sound is specified, not because the song lacks depth: its Scope of Vision is 7. Once the render layer exists, the gap should close quickly.
