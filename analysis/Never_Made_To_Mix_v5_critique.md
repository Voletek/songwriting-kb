# Never Made to Mix (v5) — Professional Critique

**Date:** December 15, 2026
**Version analyzed:** v5 (`songs/standalones/Never_Made_To_Mix_v5.md`, the user's own hand edit of v4; LYRICS section is the user's text, unchanged). Home key D major lifting to E major, 108 BPM, 4/4. The Suno-fitted version belongs in `Never_Made_To_Mix_v5_fit.md` (next step); this report does not edit the song.
**Analyzer:** Critic agent (SOP 02 — Full Multi-Layer Model: Layers 1 + 2 + 2.5 + Calibration; Layer 3 skipped)
**Album context:** Standalone — playful male/female love-song duet; folktronica with psychedelic folk; male = logic / ice (technology-minded), female = emotion / fire (hippy, worldly, Wiccan-type).
**Previous scores:** v1 Core 7.8 / Advanced 7.8 → v2 Core 8.0 / Advanced 7.8 → v3 Core 8.1 / Advanced 7.8 → v4 Core 8.2 / Advanced 8.0 → **v5 Core 8.0 / Advanced 8.0**

**Timing basis:** 108 BPM in 4/4, one bar ≈ 2.22 s. v5 splits v4's long lines into short ones (5-11 syllables), so the tool's default of 2 bars per line overstates the length. `tools/estimate-runtime.py` gives **5:42 at 1 bar per line** (first chorus ~0:58) and **8:06 at 1.5 bars per line** (first chorus ~1:27), against `Length Target: radio` (3:00-3:45, first chorus ≤ 0:50). v4 was ~4:22.

**Deterministic aids:**
- `tools/validate-song.py`: **FAIL** (1 failure, 1 warning). Lyrics **8,199/5,000** by the validator's count (8,200 by Python `len()` on the pasted text; the validator counts through `[End]`). Style 998/1000. 15 exclusion items.
  - WARN: five `[Instrument: …]` tags have no In/Out: `Fingerpicked Guitar Forward`, `Hand Drums Forward`, `Electronic and Organic Call-and-Response`, `Synth Arpeggio and Hammered Dulcimer Counterpoint`, `Single Synth Arpeggio`.
  - INFO: tags per section over the 2-4 guideline in Intro (8), Verse 1 (12), Pre-Chorus (9), Chorus (12), Verse 2 (15), Pre-Chorus 2 (11) when duet labels are counted. `Instrumental` and `Instrumental Interlude` are not V6 structure tags. Eight instrument names are not in the V6 list (Atmospheric Drone, Synth Arpeggio, Fingerpicked Guitar, Glitch Percussion, Hand Drums, Electronic Drums, Hammered Dulcimer, "Percussion Gradually").
- `tools/lyric-lint.py` (heuristic mode): 130 sung lines, **0 lines at 13-15, 0 at 16+** (v4 had 15 at 13-15), 0 clichés. Final Chorus reads open/unstable. 32 sung or spoken lines end in `.`, `!` or `?` (the formatting rule is no end punctuation on sung lines).

**Where the 8,200 characters go** (counted on the pasted text):

| Part | Lines | Characters | Share |
|---|---|---|---|
| Bracket tags of every kind | 156 | 4,812 | 59% |
| …of which `[Production Direction]` + `[Vocal Direction]` | 2 | 1,357 | 17% |
| …of which `[Male Vocal]` / `[Female Vocal]` labels (incl. harmony and delivery forms) | 84 | 1,555 | 19% |
| …of which `[Instrument: …]` | 40 | 1,397 | 17% |
| Sung and spoken words | 130 | 3,278 | 40% |
| Blank lines | 111 | 111 | 1% |

**Duet-convention check:** `[Male Vocal]` / `[Female Vocal]` ✅; harmony on title lines, bridge close, final chorus and last line ✅; no parentheses ✅; `vocal overlap confusion` in Exclude ✅; "no overlap unless tagged" in Style and Vocal Direction ✅. Four consecutive same-voice labels are redundant (Verse 1 ×2, Verse 2, Chorus), 58 characters.

---

## (a) Lyrics length: 8,200 characters against Suno's 5,000 limit

**What Suno does with the overflow:** it does not take it. The 5,000-character lyrics limit is a hard field limit, not a guideline.
- Through the Suno MCP and the API, the request is rejected before anything renders. `references/SUNO_MCP_REFERENCE.md` records that the server enforces the same 1000 / 5000 limits as the UI, and `core/tenets.md` lists the limits as non-negotiable because Suno rejects longer fields. Third-party API docs list V6 lyrics at 5,000 characters ([kie.ai](https://docs.kie.ai/suno-api/generate-music)).
- In the suno.com Custom Mode box the counter stops at 5,000 ([rareconnections.io guide](https://www.rareconnections.io/suno-custom-mode-guide)), so the text past the cap cannot be submitted. If the paste were clipped at the cap, **character 5,000 falls in Chorus 1 at "Watch the colors in between"**. The render would lose the title quatrain, every post-chorus, all of Verse 2, Pre-Chorus 2, Chorus 2, the bridge, the key change, the final chorus and the outro, and `[End]` with it, so Suno would also improvise its own ending.
- The Advanced Options box (Exclude) cannot hold the overflow. It is a separate 1,000-character field for negatives only (`.kiro/steering/suno-formatting.md`, Field Limits: "Lyrics 5000 chars → Trim (no overflow — must fit)"). The legacy v5.5 Step 1 in `suno-optimization.md` mentions overflowing "direction" to Advanced Settings; the V6 steering file supersedes it, and lyrics or positive direction placed in Exclude would be read as things to avoid. What the Exclude box *can* take is the negatives now sitting in the Production Direction ("Never melancholy, theatrical or sentimental"), which saves lyric characters.

**Can it fit without losing words?** Not completely. A trim of everything that isn't sung gets to roughly 5,900:

| Lever | Saves (approx.) |
|---|---|
| Production + Vocal Direction from 1,357 to ~300 (the Style prompt already carries the palette, the section map, both voices and the key change; move the three negatives to Exclude) | ~1,050 |
| Production tags to 2-3 short canonical tags per section (see (b)) | ~1,000 |
| Blank lines inside sections | ~90 |
| Redundant same-voice labels, shorter harmony/delivery labels | ~120 |
| End punctuation on sung lines | ~35 |

The sung words plus their voice labels alone are about 4,775 characters, so **roughly 900-1,000 characters of sung lines and labels (about 20-25 of the 130 lines) also have to go**. The cut list in Priority Recommendations takes them from the places the craft review flags anyway. The alternative that keeps every word is a two-part render (part 1 Intro → Chorus 2, ~4,300 characters; part 2 extended from the end of Chorus 2 with the rest), which the user would need to approve; it also suits the length, since the estimate runs past the MCP's 6:00 per-take cap at the slower phrasing.

---

## (b) Tag density

**Count:** 40 `[Instrument: …]` tags, 11 `[Dynamic: …]` tags, 4 `[Transition: …]` / `[Key Change: …]` tags and 84 voice labels across 15 sections. Production tags alone run 3-8 per section against the V6 guideline of 2-4 (Bridge 6 + transition + key change, Final Chorus 7, Outro 8 counting `[Pause]` and `[End]`).

**Risk 1: ignored or averaged (most likely).** The repo's V6 notes describe heavy stacks as "noise, not control" and expect micro-control to be ignored or averaged (`references/V6_TAG_DISCOVERY.md`, over-tagging artifact; canonical rule 4). Six simultaneous `In` cues at the top of the Final Chorus will most likely be read as "everything, louder", which is fine, but the careful subtractions are the part most likely to be lost: the bridge strip (5 instrument tags) and the Verse 2 switch (6). The only logged V6 evidence for a bundled bridge strip is a full strip on 1 of 2 takes [Tier 3].

**Risk 2: sung or spoken aloud (lower, but real for free-text tags).** Square brackets are not sung for standard tags (`references/SUNO_TAGS_REFERENCE.md`), but the tags most at risk of leaking into the vocal or confusing the parser are the ones that read like sentences or aren't V6 vocabulary:
- `[Pause]` (between two vocal lines in the Outro)
- `[Instrument: Guitar and Synth Resolve Together]`, `[Instrument: Percussion Gradually Out]`, `[Instrument: Electronic and Organic Call-and-Response]`, `[Instrument: Synth Arpeggio and Hammered Dulcimer Counterpoint]`: arrangement descriptions, not instruments
- `[Transition: One-Beat Complete Silence]` (V6 vocabulary: `Stop-Time`, or `[Dynamic: Silence]`)

**Risk 3: tags that contradict the text.**
- Both post-choruses open with `[Instrumental: …]` and then have sung lines ("Like this!" / "Apparently."). An instrumental cue can make Suno skip or swallow the lines that follow, and those lines are the new hook.
- `Forward` is not an In/Out verb; "Fingerpicked Guitar Forward" and "Hand Drums Forward" may do nothing. The organic lead in Verse 2 comes from the three `Out` tags anyway.

**Risk 4: no-op and inconsistent tags.**
- `[Instrument: Sub-Bass In]` in Chorus 2: sub bass never went out in Verse 2 (v4's Minor Note, still open).
- `[Instrument: Acoustic Guitar In]` in the Pre-Chorus: fingerpicked guitar is already in from the Intro. Either a second guitar or a no-op; one name for one instrument would help (`Acoustic Guitar` is the V6 list name).
- `[Instrument: Drums Out]` in the Bridge and Outro while the drums were named `Electronic Drums` and `Full Electronic Drums`; hand drums went `Forward` in Verse 2 and are never sent out before the bridge except by the interlude's "Percussion Gradually Out".

**What to keep:** the choreography itself is good arranging (electronic Verse 1, organic Verse 2, the stripped bridge, the silence, everything back for the lift), and most of it is already in the Style prompt. In the fitted version each section needs only its one or two *changes*, in V6 names: e.g. Verse 2 `[Instrument: Drums Out]` `[Instrument: Arp Out]`; Bridge `[Instrument: Drums Out]` `[Instrument: Sub-Bass Out]` `[Dynamic: pp]`; then `[Transition: Stop-Time]` `[Key Change: D major to E major]`; Final Chorus `[Dynamic: Full Impact]`.

---

## Love & Antics Check (carried over from v4)

**Is their love unmistakable?** More than in v4. The care is still shown through acts (tea and sweater, the documented crystals, the charm worn in the shower, the moon script, the thread on his wrist), and v5 adds two things v4 lacked: a bridge where both drop the jokes ("I still reach across the bed / Before I'm even quite awake", "Every lifetime, too"), and the first spoken "Love you" / "Love you too" in the outro. Said offhand after a joke, it keeps the show-don't-tell spirit.

**Are the antics specific and funny?** Yes, and the best new material is the deadpan:

| Antic | Setup | Comeback | v5 vs v4 |
|---|---|---|---|
| Sage around the laptop | him | her: "Not a single server crashed / You're welcome for the fix" | punchier; she takes credit |
| Wi-Fi "Mercury Retrograde" | her | him: "It went direct in May" | unchanged |
| Mood spreadsheet, tab "Weather" | her | him: "Thunderstorms by Thursday" | unchanged, shorter lines |
| Double-blind tarot | him | her: "The Lovers kept on showing up / Explain that one to me, geek" | clearer; lost the p-value jab in his language |
| "Apparently, I'm stubborn / Apparently, you're mine" | her reading | "Correlation isn't causation" / "Kiss me, you'll be fine" | new exchange; starts the "Apparently" motif |
| Crystals in the server rack | her | him: "documented every one / in the maintenance plans" | now sets up "Preventative maintenance" |
| Rose quartz, facing east, polished weekly | her | him: "Preventative maintenance." | best deadpan in the file; but "you're the only bug I keep" is gone |
| Charm under the hoodie | her | "It's a heat sink" → "very good heat sink" → "performing as designed" → "You're hopeless" / "You're mine" | extended, and better |
| Moon script | him (bridge) | outro: "So technically, the script works" / "So technically, magic works" | paid off twice now |
| Thread around his wrist | her (bridge) | "You never thought to pull" | fixes v4's vague "sticky spells" |

Respect holds: her practice is never the butt of the joke, "witch" is her own word for herself, and he is teased for denial, not for being logical.

---

## (c) Line-level craft checks

**"I told you quartz is just a rock / With a piezoelectricity"** (Verse 2)
- **Grammar:** piezoelectricity is a property (a mass noun), so the indefinite article is wrong. "With piezoelectricity" or "that's piezoelectric" is correct English. "With a" also adds two weak syllables in front of an 8-syllable word.
- **Stress:** the word is stressed pi-E-zo-e-lec-TRIC-i-ty, so the line ends on two unstressed syllables ("-i-ty"). It is meant to rhyme with "ma-CHINE", which ends on a stressed syllable: an unstressed "-ty" answering a stressed "-chine" is the weakest rhyme available and will sound like a miss when sung. It is also the hardest word in the song for Suno to pronounce at speed.
- **Content:** the joke is right (quartz is piezoelectric, which is why it keeps time in watches; v4's "it keeps time in the machine" made the same point in plain words). Keep the science, fix the line.

**"Explain that one to me, geek."** (Verse 1)
- It still reads as affectionate in context: she won his own experiment, the Lovers card is the evidence, and the Vocal Direction asks for audible smiles. The week/geek rhyme is perfect and lands on the punchline.
- It is now the bluntest line in the song. v4's "what's the p-value now, geek" teased him in his own vocabulary, which made "geek" read as a pet name. A bare imperative ending on "geek", with a full stop, can be heard as a jab if the take comes out flat. A possessive softens it without losing the rhyme ("my geek"). Optional fix, not a fault.

**Bridge: "I don't believe in destiny / Or things I cannot prove" / "You don't have to call it magic / Just because it moves you"**
- **Rhyme:** prove/moves is a slant rhyme (same vowel, v vs vz), and the trailing unstressed "you" turns "MOVES you" into a feminine ending against the masculine "PROVE". It holds when sung, but it is loose.
- **Logic:** the intended meaning is generous (she releases him from having to use her word for it), but "You don't have to call it magic just because it moves you" can also be heard as a skeptic's line: "don't call it magic merely because it moves you". That reading belongs to him, not her.
- **Redundancy:** "I don't believe in destiny / Or things I cannot prove" repeats Verse 2's "You say you don't believe in spells / Or anything you cannot see". Same claim, same "cannot" construction, in two sections.
- **Line ends:** five of the bridge's 20 line ends are "you" or "too" (tell you, moves you, choose you, too, you).

**Final chorus: "We don't need to make much sense / We don't need to change a thing" and "You're my favorite contradiction / My impossible equation"**
- sense/thing do not rhyme. The pair runs on anaphora ("We don't need to…"), a legitimate device the song already uses in Pre-Chorus 2, but "make much sense" has a filler "much" and the couplet says less than anything around it.
- contradiction/equation rhyme only on the unstressed suffix. The stressed vowels differ (con-tra-DIC-tion /ɪk/ vs e-QUA-tion /eɪ/), and even the suffix differs (-shən vs -zhən). The lint's "perfect" label is the heuristic matching spelling.
- Result: four unrhymed line ends in a row in the section whose job is to close. The lint flags the Final Chorus as open/unstable. "My favorite contradiction" is a strong phrase and worth keeping; it needs a partner that rhymes on the stress (con-tra-DIC-tion → pre-DIC-tion, FIC-tion, FRIC-tion).

**"Never made to mix / Never made to fit / Nothing says we ought to work / But look at what we did"** (fit/did)
- fit/did is a family rhyme: same vowel, and /t/ and /d/ are the same plosive in unvoiced and voiced form. With "mix" it makes three short-i line ends around one unrhymed line (AAXA), closed and chantable. This is a clear improvement over v4's "Doesn't add up — doesn't have to". Keep it.

**Pre-Chorus: "Apparently, I'm stubborn / Apparently, you're mine / Correlation isn't causation / Kiss me, you'll be fine"**
- The scheme is XAXA: he sings the unrhymed setups (stubborn, causation), she sings both rhymes (mine, fine), so she gets the last word. In Pre-Chorus 2 the roles swap and he closes on "You're mine". That symmetry is good writing.
- The logic works: "Apparently" marks both lines as quotes from her reading of his stars, and "Correlation isn't causation" is exactly the objection a scientist makes to a horoscope. The one risk is that his objection follows straight after "you're mine", so a dry take could sound like he is disputing the relationship. "Kiss me, you'll be fine" settles it, and the post-chorus "Apparently." shows the motif was planned. No change needed.

**Outro: "So technically, the script works." / "So technically, magic works." / "That's not how—"**
- The logic holds. She felt the full moon before his text arrived and read the text too, so both claims are technically true from the same evidence: his script delivered, and her feeling got there first. He starts the obvious objection ("That's not how [magic works]") and she cuts him off with "Love you". "Magic works" also reads a second way, as "the magic of us works", which is a bonus.
- The cost is length and render risk: five spoken lines, a `[Pause]` and two delivery tags in the last 30-45 seconds. Keep the exchange; drop `[Pause]` in the fitted version.

**Other lines found in the full read:**
- **"You're adorable when you speak."** is rhyme-driven filler (east/week/speak): "when you speak" means "always", so it says nothing. It replaced v4's strongest line, "you're the only bug I keep", which rhymed on the same sound.
- **"Yet somehow every road I take / Keeps bringing you to me."** The logic is reversed (the roads he takes would bring him to her), the image is close to stock ("every road leads to you"), and "every road you take" returns in the bridge, so the V2 use spends the image early.
- **"But every time I'd choose you"** needs the comma it implies ("But every time, I'd choose you") to avoid the reading "every time I would choose you [, something happens]". Delivery will usually solve it.
- **"A little bit of magic / A little arithmetic"** rhymes only on the unstressed final syllable (MA-gic / a-RITH-me-tic). It is a fun pair and the chant carries it; noted, not flagged.
- **"But damn, we mix like this!"** is a great belt (open vowel on the downbeat). For sync or a clean edit, "But look, we mix like this!" keeps the shape.

---

## (d) What the user changed from v4, and whether it helped

| Change | Helped? | Why |
|---|---|---|
| **Key: E Dorian → D major, whole-step lift to E major** | ✅ | A major home key fits a song that is in love from the first line (mode is the strongest perceived-emotion cue, Eerola et al.). More important for Suno: a whole-step lift is a real key change with a V6 cue (`[Key Change: …]`), while v4's parallel-mode change (E Dorian → E major, same tonic) had no cue at all (v4 Flag 4). Caveat: the one logged V6 test song modulated on 0 of 2 takes, and the final chorus puts her top note at E5. |
| **Long lines split into short ones** | ✅ (biggest gain) | Fixes v4 Flag 1. Verse lines are now 6-11 syllables instead of 13-15; the lint finds 0 lines at 13+ (v4: 15). The deadpan timing finally has room. |
| **Spoken intro banter** ("Statistically speaking…" / "Oh, here we go." / "And yet, here we are.") | ✅ | Characters and comedy inside the first 7 seconds, the title sung at ~0:05, and "here we go / here we are" is a neat echo. Costs ~100 characters. |
| **New chorus quatrain** (mix / fit / work / did + "But we mix like this") | ✅ | Stronger, more chantable rhyme than v4's "Doesn't add up — doesn't have to", and a clean answer to the title. |
| **"A little bit of magic / A little arithmetic"; Chorus 2 "logic / witch"** | ✅ | Each chorus now differs; "witch" is self-owned and rhymes into "mix". |
| **Post-chorus "Like this!" / "Apparently."** | ✅ | A new call-and-response hook and a callback to the pre-chorus. Tag issue only (see (b)). |
| **Verse 1 rewrites** (server crashed / fix; double-blind tarot; "Explain that one to me, geek") | ✅ mostly | Fixes v4 Flag 5 ("A/B" token gone); clearer jokes. Small loss: the p-value jab. |
| **Pre-Chorus: "Apparently…" / "Correlation isn't causation" / "Kiss me, you'll be fine"** | ✅ | A real exchange where v4 had two loose lines; starts the "Apparently" and "you're mine" motifs. |
| **Verse 2: "documented every one" → "Preventative maintenance."** | ✅ | v4's rhyme-driven "maintenance plans" (v4 Flag 2) now sets up the song's best deadpan line, so it has earned its place. |
| **Verse 2: "With a piezoelectricity"** (replaces "it keeps time in the machine") | ❌ | Grammar, stress and pronunciation (see (c)). |
| **Verse 2: "You're adorable when you speak."** (replaces "Kept it there for luck — and you're the only bug I keep") | ❌ | Lost the v4 critique's strongest line for filler. |
| **Verse 2: spells / "every road I take" couplet** (new) | ➖ | Adds his first concession, but the logic is reversed, the image is near-stock, and the bridge repeats both the claim and the road. |
| **Pre-Chorus 2 extension** ("You haven't taken it off in months / It's performing as designed / You're hopeless / You're mine") | ✅ (best edit) | Takes the heat-sink gag one step further and turns it into a declaration; his "You're mine" answers her "you're mine" from Pre-Chorus 1. |
| **Instrumental interlude** | ➖ | Gives the two-worlds idea an instrumental moment, but it adds ~9-18 s right before a 20-line bridge and uses four non-instrument tags. |
| **Bridge rewrite** (thread on the wrist, reaching across the bed, the light left on, "every lifetime", "glad it led to you") | ✅ content, ❌ length | Fixes v4 Flag 2c (sticky spells) and delivers the vulnerability the Vocal Direction asks for. But it grew from 8 to 20 lines (the method's "prose bridge" pattern starts at 9) and dropped v4's "I feel you at the door before you knock" and "your kind of proof", the lines where her moons became his data. |
| **One-beat silence before the lift** | ✅ | "Silence is content"; makes the modulation an event. Use the V6 word (`Stop-Time`). |
| **Final chorus extension** (math / magic split, "bend the rules / check the logic", contradiction / equation, "But damn, we mix like this!") | ✅ mostly | The split "You do the math / You do the magic" fixes v4's near-stock pairing by making each say it about the other. The middle four lines are unrhymed (see (c)), and the section is now 20 lines. |
| **Outro banter** ("So technically…", "That's not how—", "Love you" / "Love you too") | ✅ | Funniest ending the song has had, and the first spoken "Love you" is earned. Costs ~400 characters and ~30 s. |
| **Heavier tagging** | ❌ for Suno, ✅ as a production plan | The arrangement plan is good; written inline it costs 59% of the field and invites the problems in (b). |

---

## Core 12-Category Scores

| Category | Score | Notes |
|---|---|---|
| Hook | 9/10 | Title sung at ~0:05 after the spoken tease, a closed and chantable title quatrain (mix/fit/did) answered by "But we mix like this", plus a new call-and-response post-chorus ("Like this!" / "Apparently.") and the final-chorus closer "But damn, we mix like this!"; held from 10 by a first chorus at ~1:00-1:25. |
| Lyrics | 8/10 | Several of the best lines in the song's history are new ("Preventative maintenance.", "It's performing as designed.", "I tied a thread around your wrist", "I still reach across the bed"), but so are several weak ones ("With a piezoelectricity", "You're adorable when you speak", "make much sense"), and v4's strongest line was cut. |
| Prosody | 8/10 | The line split solves v4's density problem (0 lines at 13+, most 6-9 syllables), and the short deadpan lines use space well; the misses are stress-level: "piezoelectricity" against "machine", suffix-only rhymes (contradiction/equation, magic/arithmetic) and four unrhymed ends in the final chorus. |
| Arc | 9/10 | The song now transforms as well as deepens: antics → "you're mine" passed from her (PC1) to him (PC2) → a bridge where both drop the jokes → silence → "I'm" becomes "You're" in a new key → a spoken "Love you"; the setup/payoff web (maintenance, Apparently, the moon script, the road) is the tightest yet. |
| Structure | 6/10 | 15 sections, 130 sung lines, a 20-line bridge and a 20-line final chorus put the estimate at 5:42-8:06 against 3:00-3:45, and the lyrics don't fit Suno's field; the form itself (tease intro, two verse-chorus cycles, interlude, bridge, silence, lift, banter outro) is sound. |
| Originality | 9/10 | Double-blind tarot, the Weather tab, a charm defended as a heat sink "performing as designed" and "Preventative maintenance" are still details nobody else has written; "every road… bringing you to me" is the one stock phrase. |
| Singability | 8/10 | Short lines, a chant hook and a shoutable post-chorus; the tokens to watch are "piezoelectricity", "ephemeris" and "arithmetic", plus 32 lines with end punctuation. |
| Commercial Viability | 6/10 | The warm duet lane and the clip-ready heat-sink and outro exchanges are stronger than v4's, but the file can't be submitted as written and the estimated length is 2-4 minutes over the radio target; "damn" needs a clean alternative for sync. |
| Genre Alignment | 8/10 | Folktronica's organic-against-electronic rule is still the couple (Fabbri); the whole-step lift and the skit-like spoken banter push toward pop and musical theatre, which the Production Direction itself warns against ("never… theatrical"). |
| Arrangement/Production | 7/10 | A more complete plan than v4 (post-chorus call-and-response, interlude, stripped bridge, one-beat silence, key change), written in a form Suno is likely to average out: 3-8 production tags per section, non-canonical names and verbs ("Forward"), no-op cues (Sub-Bass In in Chorus 2) and `[Instrumental:]` tags over sung lines. |
| Accent/Voice Coherence | 9/10 | Two distinct characters (Moore): his deadpan one-liners ("It's a heat sink.", "Apparently.", "Preventative maintenance.") against her laughing, mischievous lines, now carried into spoken delivery; the Vocal Direction matches the jokes. |
| Emotional Intelligence | 9/10 | Love shown through care, her practice treated with respect, the bridge's mutual choice ("Every lifetime, too", "I'm glad it led to you") and an offhand "Love you" that is generous without turning sentimental. |

### COMPOSITE SCORE: 8.0/10
(96/12 = 8.0) — v4: 8.2

---

## Advanced Assessments

| Assessment | Score | Notes |
|---|---|---|
| Functional Layers (Moore) | 8/10 | All four layers present and choreographed in and out, the bridge strips to drone and arpeggio and the final chorus brings everything back; sub bass staying through organic-led Verse 2 still blurs the switch, and the plan depends on tags Suno may average. |
| Soundbox & Proxemics (Lacasse) | 9/10 | The spoken intro and outro frame the song as a private conversation (intimate), then dry verses, wide choruses, a near-whisper bridge, a public final chorus and back to intimate for "Love you"; left-right staging is still unspecified. |
| Musemic Signification (Tagg) | 8/10 | D major brightness and the resolved ending signify settled love; the whole-step lift after silence is a familiar pop museme that can read as cheesy, which the silence and the "I'm → You're" swap mostly redeem. |
| Scope of Vision (Dodge et al.) | 9/10 | More ambitious than v4: a framing conversation, motifs that pass between the voices ("Apparently", "you're mine", the moon script, the road) and a real turn, attempted at a length that partly fails on the platform; the rubric rewards the reach. |
| Skip Test (A&R) | 6/10 | Verses and pre-choruses now land a joke every few seconds, but Chorus 2 → interlude (8 bars) → a 20-line bridge is a ~1:30-2:00 stretch without a hook (est. ~5:00-6:30 at slower phrasing), and the bridge's middle (the destiny couplets) repeats Verse 2. |

### ADVANCED COMPOSITE: 8.0/10
(40/5 = 8.0) — v4: 8.0

---

## Suno Optimization Assessment

**Current Style approach (998/1000):** Folktronica with psychedelic folk, D major, 108 BPM, 4/4, playful, warm, bouncy romantic duet, final chorus modulating up a whole step to E major; his electronic palette against her organic palette, electronic verse 1, organic verse 2, both in every chorus; stripped bridge, one beat of silence; dry deadpan baritone, warm breathy mischievous mezzo; spoken banter; 2020s indie production.
**Compliance:** **FAIL** on lyrics length (8,199/5,000). Everything else passes.
**Optimization verdict:** Style **OPTIMAL**; the problem is the Lyrics field, not the Style.

### 7-Point Dimensional Check

| # | Dimension | Current Choice | Assessment | Notes |
|---|---|---|---|---|
| 1 | Genre | Folktronica + psychedelic folk | CORRECT | Organic plus electronic is the couple (Fabbri). |
| 2 | Key / Mode | D major, whole-step lift to E major | CORRECT | Major home key for a love song that is happy throughout; the lift is stated in Style *and* tagged, the strongest setup available. Her top note in E is E5: check it. Log whether the lift renders (one logged test song: 0 of 2). |
| 3 | BPM | 108, half-time bridge (in Production Notes) | CORRECT | Spring for the jokes; the short lines now fit the tempo. |
| 4 | Instruments | Two palettes, eight named sounds | CORRECT | Same palette as v4, described as sounds. |
| 5 | Vocal Style | Dry deadpan baritone / warm breathy mischievous mezzo, spoken banter | CORRECT | "Spoken banter" in Style supports the intro and outro. |
| 6 | Era/Production | "2020s indie production" | CORRECT | |
| 7 | Space/Mood | Dry intimate verses, wide bright choruses, warm resolved ending | CORRECT | Matches the lyrics. |

The Style prompt is at 998/1000 with 27 descriptors (INFO only on V6), so any addition needs a matching cut. No Style alternatives are needed.

### Section-Level Tag Assessment

| Section | Production tags now | Signification | Recommendation for the fitted version |
|---|---|---|---|
| [Intro] | Atmospheric Drone In, Synth Arpeggio In, Fingerpicked Guitar In, p | ALIGNED, over budget | `[Instrument: Drone In]` `[Instrument: Arp In]` (guitar is in the Style). |
| [Verse 1] | Sub-Bass In, Glitch Percussion In, Dry / Close-Mic, mp | ALIGNED | Keep `Sub-Bass In` + `[Vocal: Dry / Close-Mic]`. |
| [Pre-Chorus] | Acoustic Guitar In, Hand Drums In, Crescendo | ALIGNED, guitar duplicate | `[Instrument: Percussion In]` `[Dynamic: Crescendo]`. |
| [Chorus] | Electronic Drums In, Synth Pad In, Hammered Dulcimer In, Full | ALIGNED | `[Instrument: Drums In]` `[Dynamic: Full]`. |
| [Post-Chorus] | `[Instrumental: …Call-and-Response]` | CONTRADICTS the sung lines | Drop the `[Instrumental:]` tag; the section tag is enough. |
| [Verse 2] | 3 Out + 2 "Forward" + mf | ALIGNED intent, invalid verbs | `[Instrument: Drums Out]` `[Instrument: Arp Out]` (add `Sub-Bass Out` if room). |
| [Pre-Chorus 2] | Synth Arpeggio In, Crescendo; Glitch Cut, Hand Drum Fill, Synth Riser | ALIGNED | `[Instrument: Arp In]`; `[Transition: Glitch Cut, Riser]`. |
| [Chorus 2] | Electronic Drums In, Synth Pad In, Sub-Bass In (no-op), Full | ALIGNED | `[Instrument: Drums In]` `[Dynamic: Full]`. |
| [Instrumental Interlude] | 3 descriptive "Instrument" tags | Not V6 vocabulary | Cut the section, or `[Interlude]` alone. |
| [Bridge] | Drums Out, Sub-Bass Out, Acoustic Guitar Out, Single Synth Arpeggio, Warm Drone, pp | ALIGNED, over budget | `[Instrument: Drums Out]` `[Instrument: Sub-Bass Out]` `[Dynamic: pp]`. |
| Silence + key change | One-Beat Complete Silence; D Major to E Major | ALIGNED | `[Transition: Stop-Time]` `[Key Change: D major to E major]`. |
| [Final Chorus] | 6 In tags + ff | ALIGNED, over budget | `[Instrument: Drums In]` `[Dynamic: Full Impact]` (logged ✅ 2 of 2 on V6). |
| [Post-Chorus] (final) | `[Instrumental: Celebratory…]` | CONTRADICTS the sung lines | Drop the `[Instrumental:]` tag. |
| [Outro] | Drums Out, Sub-Bass Out, "Acoustic Guitar and Synth Arpeggio", p, `[Pause]`, "Guitar and Synth Resolve Together", Fade | Over budget, free text | `[Instrument: Drums Out]` `[Dynamic: p]` … `[Dynamic: Fade Out]`. Spoken labels: `[Male Vocal: Spoken Word]`. |

### Compliance Checklist

| Check | Status | Notes |
|---|---|---|
| `[Title:]` present above intro | ✅ | |
| `[Production Direction:]` present | ✅ | 793 characters (very long; duplicates the Style) |
| `[Vocal Direction:]` present | ✅ | 564 characters |
| Style Prompt ≤1000 chars | ✅ | 998/1000 (tight) |
| Lyrics ≤5000 chars (with tags) | ❌ | **8,199/5,000** (64% over) |
| `[End]` at bottom | ✅ | |
| Section tags on own lines | ✅ | |
| Named `()` layers declared in Style | ✅ | none used |
| Exclusions in Exclude field, plain comma-separated, no dash prefix | ✅ | 15 items; room to add melancholy, sentimental, musical theatre |
| V6 format: no `[Tag Vocabulary]` block, no v5.5 global tags, no pipe notation | ✅ | |
| Genre is FIRST in Style Prompt | ✅ | Folktronica |
| Style tag count (v5.5-era Tier 3 heuristic 5-8) | ❌ | 27 descriptors (INFO only; re-validate on V6) |
| No contradictory tags | ❌ | `[Instrumental:]` tags over sung post-chorus lines |
| No artist names | ✅ | |
| No gear/model names | ✅ | |
| BPM/tempo specified | ✅ | 108 |
| V6: 2-4 tags per section | ❌ | 3-8 production tags per section |
| No end punctuation on sung lines | ❌ | 32 lines (some are spoken) |

---

## Calibration & Technical Audit

- **Self-Score Delta:** the user gave no self-score, so there is no delta.
- **Layer Audit:** no parenthetical layers; Mode A labels plus `[Male Vocal & Female Vocal: …]` for shared lines, covered by "no overlap unless tagged" in Style.
- **Production-Lyric Alignment:** aligned in intent: the arpeggio leaves when her world leads Verse 2 and returns under his heat-sink denial, the bridge strips as the jokes stop, the silence and lift land on "You're the fire in my circuit", and the outro drops the drums for spoken "Love you". Two mismatches: the `[Instrumental:]` tags over sung post-chorus lines, and "Never… theatrical" in the Production Direction next to a skit-length spoken outro.
- **Discovery Depth:** HIGH. The second listen finds the "maintenance plans" → "Preventative maintenance" setup, the "Apparently" motif (her reading → his deadpan), "you're mine" passing from her to him, the moon script written in the bridge and texting in the outro, and "every road" moving from his concession to her light left on.

---

## Strongest Line

> "It's performing as designed." — It is the fourth beat of the heat-sink gag (charm → heat sink → very good heat sink → months → this), and it is the moment the denial becomes a confession. He describes wearing her protection charm for months in the language of a spec sheet, which is how he says "it works, and I'm not taking it off". It also hands her the setup for "You're hopeless", which he answers with "You're mine", the line she sang to him in Pre-Chorus 1. Four words, said deadpan, carry the song's thesis: on paper it's hardware, in practice it's love.

Runner-up: "I still reach across the bed / Before I'm even quite awake", the most physical and unguarded image in the song, and the clearest sign the bridge has dropped the jokes.

---

## Flagged Issues

1. **Lyrics field 8,199/5,000 (blocking)**
   Current: 59% of the field is tags; even with every non-sung trim the field stays near 5,900.
   Why: Suno rejects the request (MCP/API) or caps the box (UI); a clipped paste would end in Chorus 1. The Exclude box cannot take lyrics or positive direction.
   Fix: the staged plan in Priority 1 (non-sung trims first, then ~900-1,000 characters of sung lines and labels from the weakest or most redundant passages), or, with the user's approval, a two-part render.

2. **Tag density and non-canonical tags**
   Current: 3-8 production tags per section; "Forward"; arrangement sentences inside `[Instrument: …]`; `[Instrumental: …]` over sung lines; `[Pause]`; a no-op `Sub-Bass In`.
   Why: likely ignored or averaged; free-text tags may be voiced; the post-chorus hook may be swallowed (see (b)).
   Fix: 2-3 change-only tags per section in V6 names (Section-Level Tag Assessment table).

3. **"With a piezoelectricity"**
   Why: ungrammatical article, unstressed rhyme against "machine", hardest word for Suno.
   Fix:
   a) "With piezoelectricity" (minimal: grammar fixed, the user's word kept).
   b) "That keeps the timing clean" (closes the rhyme on a stressed syllable and keeps the science: quartz keeps time).
   c) "It's piezoelectric, that's all it means" (keeps the word, stressed "means" against "machine").

4. **"You're adorable when you speak." replaced the song's best line**
   Why: rhyme-driven filler; "you're the only bug I keep" rhymed on the same sound and said more.
   Fix:
   a) Restore it as his answer: `[Male Vocal]` "Preventative maintenance" / `[Female Vocal: Laughing]` "You're adorable" / `[Male Vocal]` "And you're the only bug I keep".
   b) Give it to her as the tease: "And I'm the only bug you keep".

5. **Final chorus middle: four unrhymed ends**
   Current: "We don't need to make much sense / We don't need to change a thing / You're my favorite contradiction / My impossible equation"
   Why: the closing section reads open; contradiction/equation rhyme only on a mismatched unstressed suffix; "much" is filler.
   Fix:
   a) "You're my favorite contradiction / My most accurate prediction" (stress-matched rhyme; a love line in his forecasting language).
   b) "We don't need to make much sense / Look at all the evidence" (answers "look at what we did"; or cut the couplet in the fit, see Priority 1).

6. **Bridge length and redundancy**
   Current: 20 lines; "I don't believe in destiny / Or things I cannot prove" repeats Verse 2's "don't believe in spells / Or anything you cannot see"; "Just because it moves you" has a second, skeptical reading.
   Why: the method's prose-bridge pattern (9+ lines); the main Skip Test risk; ~280 characters of near-duplicate.
   Fix:
   a) Cut the destiny / moves-you couplets from the bridge (−140 characters; also removes the prove/moves issue).
   b) If kept: "You don't have to call it magic / Just let it move you" (one reading only; stronger prove/move rhyme).

7. **"Yet somehow every road I take / Keeps bringing you to me."**
   Why: reversed logic, near-stock image, spends the bridge's "every road" early.
   Fix: a) cut the couplet along with Flag 6's destiny lines if room is needed (keep one of the two "cannot" claims, not both); b) "Yet every road I've ever mapped / Still brings you back to me" (his world: maps; the logic now runs the right way).

8. **Length and first-chorus time**
   Current: est. 5:42-8:06; first chorus ~0:58-1:27; target 3:00-3:45, ≤0:50.
   Fix: the Priority 1 cuts bring it closer; render and measure before cutting further.

### Minor Notes

- "Explain that one to me, geek." reads affectionate with a smiling delivery; "Explain that one to me, my geek" is the softer option if a take sounds like a jab.
- "But damn, we mix like this!": for sync or a clean edit, "But look, we mix like this!".
- "But every time I'd choose you": "But every time, I'd choose you" if the first render runs the phrase together.
- Strip end punctuation from sung lines (saves ~35 characters); keep it on spoken lines if it helps the delivery.
- Lost from v4 and worth remembering for later versions: "Rose quartz from Rabat" (her worldly side), "what's the p-value now, geek", "I feel you at the door before you knock", "your kind of proof".
- Sage: some pagan communities avoid white sage for sourcing reasons; the user's own text keeps it.
- Female top note in the E major final chorus is E5: check the first render.

---

## (e) Priority Recommendations

1. **Fit the lyrics under 5,000 characters (blocking).** In this order, so the user's words are the last thing cut:
   1. Production + Vocal Direction from 1,357 to ~300 characters; move "melancholy, sentimental, musical theatre" to EXCLUSIONS (~−1,050).
   2. Production tags to 2-3 change-only V6 tags per section; drop both `[Instrumental: …]` tags, `[Pause]` and the interlude's descriptive tags (~−1,000).
   3. Remove blank lines inside sections, redundant same-voice labels and end punctuation; shorten `: Full Harmony` / `: Soft Harmony` to `: Harmony` (~−240).
   4. Then cut ~900-1,000 characters of sung lines and labels, weakest and most redundant first:
      - Instrumental Interlude section (−184)
      - Bridge destiny / moves-you couplets (−140), which also clears Flag 6
      - Final chorus "We don't need to make much sense / We don't need to change a thing" (−66), which also clears half of Flag 5
      - Final post-chorus down to "Like this! / Like this!" (~−45)
      - Verse 2 spells / road couplet (−149) if still over, which also clears Flag 7
      - Outro: keep the banter; trim delivery labels before cutting lines.
   Target budget: directions ≤300, production tags ≤700, sung lines and labels ≤3,950. Validate with `tools/validate-song.py`.
2. **Restore the strongest line.** Old: `[Female Vocal: Laughing]` "You're adorable when you speak." → New: `[Female Vocal: Laughing]` "You're adorable" / `[Male Vocal]` "And you're the only bug I keep".
3. **Fix the quartz line.** Old: "With a piezoelectricity" → New: "That keeps the timing clean" (or the minimal "With piezoelectricity" if the user wants the word).
4. **Close the final chorus.** Old: "You're my favorite contradiction / My impossible equation" → New: "You're my favorite contradiction / My most accurate prediction". Old: "We don't need to make much sense / We don't need to change a thing" → cut (fit) or New: "We don't need to make much sense / Look at all the evidence".
5. **Make the post-chorus hook safe.** Old: `[Instrumental: Synth Arpeggio and Dulcimer Call-and-Response]` and `[Instrumental: Celebratory Folktronica Groove]` above sung lines → New: no tag (the `[Post-Chorus]` section tag is enough), or `[Instrument: Arp In]`.
6. **If the destiny couplets stay in the bridge:** Old: "Just because it moves you" → New: "Just let it move you".
7. **If the Verse 2 road couplet stays:** Old: "Yet somehow every road I take / Keeps bringing you to me." → New: "Yet every road I've ever mapped / Still brings you back to me".
8. **Use V6 names for the silence and the lift.** Old: `[Transition: One-Beat Complete Silence]` → New: `[Transition: Stop-Time]`; keep `[Key Change: D Major to E Major]`.
9. **Render, then measure** runtime, first-chorus time, the key change, the bridge strip, whether the post-chorus lines are sung and whether any tag text is voiced, and her E5; log them in RENDERS and `references/V6_TAG_DISCOVERY.md`.
10. Optional: "Explain that one to me, my geek"; "But look, we mix like this!" for a clean edit.

---

## Decision Gate

**Core composite 8.0/10 — revision band (7.0-8.4); v4 was 8.2.**

→ **Revise: the fitted version is required before any render, because the Lyrics field fails a hard limit.** Priorities 1-5 can all go into the fitted version in one pass (the cuts in Priority 1 already remove several flagged lines). Priorities 6-8 are only needed if those lines survive the cut. The craft is at or above v4's in hook, prosody, arc and singability; the drop comes from structure and commercial fit, both of which the fitted version addresses. Standalone, so no album override applies. Advanced holds at 8.0: soundbox and scope rise, the Skip Test falls with the long bridge.

The cuts are proposals to the user, not decisions: v5 is the user's own edit, so the fitted file should list every line it removed or changed.

---

## Revision Delta Table (v4 → v5)

| Category | v4 | v5 | Δ | Notes |
|---|---|---|---|---|
| Hook | 8 | 9 | +1 | Title quatrain with fit/did, "But we mix like this", "Like this!" / "Apparently." post-chorus |
| Lyrics | 9 | 8 | −1 | Strong new deadpan and bridge lines; piezoelectricity, "adorable when you speak", lost "only bug I keep" |
| Prosody | 7 | 8 | +1 | 0 lines at 13+ (v4: 15); stress-level misses remain |
| Arc | 8 | 9 | +1 | Real bridge turn, "you're mine" passed between them, spoken "Love you" |
| Structure | 8 | 6 | −2 | 130 sung lines, 20-line bridge and final chorus, est. 5:42-8:06, doesn't fit |
| Originality | 9 | 9 | 0 | Heat sink "performing as designed", "Preventative maintenance" |
| Singability | 7 | 8 | +1 | Short lines; "piezoelectricity" is the new hard token |
| Commercial Viability | 8 | 6 | −2 | Can't be submitted as written; far over radio length |
| Genre Alignment | 8 | 8 | 0 | Whole-step lift and spoken skits lean pop/theatre |
| Arrangement/Production | 8 | 7 | −1 | Better plan, over-tagged and partly non-canonical |
| Accent/Voice Coherence | 9 | 9 | 0 | Deadpan sharper; spoken delivery added |
| Emotional Intelligence | 9 | 9 | 0 | Love shown and, at last, said, without sentimentality |
| | | | | |
| **CORE COMPOSITE** | **8.2** | **8.0** | **−0.2** | **Revision band; the fitted version addresses Structure and Commercial** |
| | | | | |
| Functional Layers | 8 | 8 | 0 | Choreographed; relies on tags Suno may average |
| Soundbox & Proxemics | 8 | 9 | +1 | Spoken frame makes the distance change meaningful |
| Musemic Signification | 8 | 8 | 0 | Major home key; whole-step lift after silence |
| Scope of Vision | 8 | 9 | +1 | Motifs passed between voices, framing conversation |
| Skip Test | 8 | 6 | −2 | Chorus 2 → interlude → 20-line bridge |
| | | | | |
| **ADVANCED COMPOSITE** | **8.0** | **8.0** | **0** | **Depth up, pacing down** |

---

## Summary

The user's edit makes the song better written and harder to render. Splitting v4's long lines fixes its main weakness (verse density). The new chorus quatrain, the "Apparently" post-chorus, the extended heat-sink gag and the spoken outro are the funniest material the song has had, and the bridge now carries real vulnerability. Against that, the lyrics are 8,200 characters in a 5,000-character field. Suno will refuse them or cut them off in the first chorus, and nothing can overflow into the Advanced box. 59% of those characters are tags and directions, many of them stacked beyond what V6 is likely to follow. A handful of lines also slipped: "With a piezoelectricity", "You're adorable when you speak" (which displaced "you're the only bug I keep") and the unrhymed middle of the final chorus. Core 8.0 / Advanced 8.0 against v4's 8.2 / 8.0; the fitted version should recover the structure and commercial points.
