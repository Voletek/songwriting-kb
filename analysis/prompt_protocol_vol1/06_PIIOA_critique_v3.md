# P-I-I-O-A — Professional Critique (v3 Re-Critique)

**Date:** December 2026
**Version analyzed:** v3 (lesson-accuracy pass; song file `songs/prompt_protocol_vol1/06_PIIOA.md` at commit 2ca6875; v2 lyrics in `originals/v2/06_PIIOA.md`, v1 lyrics in `originals/06_PIIOA_lyrics_v1.md`)
**Analyzer:** Critic agent (`core/methodology/critique.md`: Layers 1, 2, 2.5, 3 plus calibration; Lesson Accuracy and Exam Readiness lenses)
**Album context:** The Prompt Protocol: Volume I, Track 6 of 6 (closer; lesson L-4.1 Introduction to the Anatomy of a Prompt). Scored as a study tool in its album slot.
**Previous scores:** v1 Core 7.1 / Advanced 6.4 → v2 Core 7.8 / Advanced 7.2 → v3 Core 7.8 / Advanced 7.2

> **What the scores describe:** v3 lyrics with the applied style (hip-hop rock anthem, G major, 100 BPM, mixed gang vocals), unchanged since v2, so the delta is lyric-only.
>
> **Source:** graded against [D685_lesson_extract.md](D685_lesson_extract.md) (official L-4.1 lesson text). This reverses the v2 "input content is the context" change, which came from secondary study notes and is not in the lesson (extract correction 1). Line findings in [LESSON_ACCURACY_AUDIT.md](LESSON_ACCURACY_AUDIT.md).

---

## Core 12-Category Scores

| Category | Score | Notes |
|---|---|---|
| Hook | 9/10 | "P! I! I! O! A!" at 0s, shouted by mixed gang vocals; unchanged. |
| Lyrics | 8/10 | Each component now carries the lesson's wording and examples (nurse, tutor, support rep; "Tell me about cars"; "Location, units, gluten-free"); V2 and V4 stay definition lists. |
| Prosody | 8/10 | "I — Input — the content to process!" (9) restores the chant meter the v2 13-syllable line broke; no line over 12. |
| Arc | 8/10 | Define → relate → apply (analyst scenario) → quiz → use cases → context and constraints → recap plus scenario quiz; still the album's best arc. |
| Structure | 6/10 | 114 sung lines (v2: 108; ~4:25-4:45), 4,691 chars (over the 4,500 comfort line), a 10-line Breakdown that repeats V3's job, and a 24-line final chorus. |
| Originality | 8/10 | Unchanged. |
| Singability | 7/10 | Chants and calls sing; V2 and V4 are dense half-rapped lists. |
| Commercial (study utility) | 9/10 | Every L-4.1 item is sung in lesson wording with a scenario; length costs loops per study hour. |
| Genre | 8/10 | Unchanged. |
| Arrangement | 8/10 | Unchanged. |
| Voice/Accent | 8/10 | Half-rapped lead plus mixed gang. |
| Emotional Intelligence | 7/10 | Confident closer; unchanged. |

### COMPOSITE SCORE: 7.8/10 (94/12 = 7.83)

---

## Advanced Assessments

| Assessment | Score | Notes |
|---|---|---|
| Functional Layers (Moore) | 8/10 | Unchanged. |
| Soundbox & Proxemics (Lacasse) | 6/10 | Dry throughout; only the strip sections change distance. |
| Musemic Signification (Tagg) | 8/10 | Marching snare and riff signify assembly drill. |
| Scope of Vision (Dodge) | 7/10 | Unchanged. |
| Skip Test (A&R) | 7/10 | V4 (10 lines) and the bridge (8 definition lines) run back to back without a chorus; the half-time switch keeps it a soft window. |

### ADVANCED COMPOSITE: 7.2/10

---

## Suno Optimization Assessment

**Style:** unchanged from v2 (330 chars). **Verdict:** OPTIMAL (on paper).

| Check | Status | Notes |
|---|---|---|
| `[Title:]`, `[Production Direction:]`, `[Vocal Direction:]`, `[End]` | ✅ | All present |
| Lyrics ≤5000 chars | ✅ | 4,691 chars (v2: 4,388); 309 chars of headroom, the least on the album; the validator WARNs above 4,500 |
| Style ≤1000, genre first, BPM | ✅ | |
| Tag count 5-8 | ❌ | 12 descriptors (Tier 3 heuristic) |
| Per-section tags ≤3; `[Call]`/`[Response]` | ✅ | |
| No artist or gear names | ✅ | |

---

## Album-Context Assessment

| Check | Result | Notes |
|---|---|---|
| Position Awareness | PASS | Closer: assembles a full prompt from everything before it. |
| Intention vs Delivery | MATCH | v2 delivered the targets but with a wrong input/context boundary; v3 delivers them as the lesson defines them. |
| Transition Consciousness | STRONG (album end) | "Build the prompt the proper way!" closes the album on the hook. |
| Dramatic Irony | ABSENT | |
| Motif & Callback Accuracy | CORRECT | "Chain of thought: ask it to show its reasoning" no longer overlaps Track 5's Divide Labor ("chain the steps"); summarization agrees with Track 1. |
| Sonic Differentiation | PASS | |

---

## Calibration & Technical Audit

- **Layer audit:** no `()` layers.
- **Production-lyric alignment:** aligned; scenario sections strip to drums and bass.
- **Discovery depth:** MEDIUM-HIGH; the final chorus changes each component line from "what it is" to "what you do" ("define the role", "provide the content").

---

## Lesson Accuracy (v2 findings → v3)

| Status | Findings | Detail |
|---|---|---|
| FIXED | 17 of 18 | HIGH cluster T6-01..T6-06: "Input content is the data you give / The raw material to process"; "I — Input — the content to process!"; "That's input content!"; "I — Input — provide the content!"; "Background, context, and constraints!" for Additional Information; "Context — the circumstances!". Also T6-07 "Bot forgot what you said before? / Context!"; T6-08 "Supplementary background and parameters"; T6-11 "predefined classes"; T6-12 NER and POS as tools for text extraction; T6-13 sentiment as classification; T6-15 chain of thought; T6-16 all constraint types. |
| CARRIED (out of scope) | 1 | T6-10: the key-term glossary's persona sense ("a fictional character or user profile … demographic") is not sung. The lesson body defines persona as the AI's role, which is what the anatomy items test; singing both risks teaching two personas. |

**v3 re-audit:** no contradictions. The Verse 3 call "Exclude passwords, protect private data, / Only use the provided information!" is answered "That's additional information!", which agrees with the lesson ("includes relevant parameters or constraints"). LOW note: "Verbosity — length!" shortens "level of detail or conciseness".

---

## Exam Readiness (graded against the L-4.1 lesson text)

**Scenario recognition:** 9/10 (v2: 9/10, but two v2 scenarios taught the wrong boundary; v3's are accurate). **Lesson coverage:** 97% (v2: 65%; 16 COVERED, 1 PARTIAL of 17 items).

| Lesson item | v3 lyric | Status |
|---|---|---|
| Five parts, in order | chorus, V3 analyst scenario, Breakdown | COVERED |
| Persona (body sense) | "Persona: the role the AI assumes"; "Whose role does the AI take?" | COVERED (glossary sense out of scope) |
| Input content vs additional information vs context | "Input content is the data you give"; "Additional information: background / Parameters and constraints"; "Context: the surrounding circumstances / Preferences, previous interactions / And situational factors" | COVERED |
| Verbosity, tone, factual responses | V2 + "Answer's way too long or too short?"; "Legal advice bot sounds too casual?" | COVERED |
| Summarization, extraction, classification | V4 + "Shrink the report to three bullet points?"; "Pull the author names from the papers?"; "Billing, technical, or product?" | COVERED |
| NER, POS | "Named entity recognition — names, places, dates / Part-of-speech tagging — nouns and verbs / Both are tools for text extraction" | COVERED (no scenario of their own) |
| Pre-warming, chain of thought | "Pre-warming: give the background first / Then ask the question you need"; "ask it to show its reasoning" | COVERED |
| Constraints | "Constraints: character limits, response times / Limits on resources, information, tasks"; "Under a hundred characters?" | COVERED |

---

## Strongest Line

> "Input content is the data you give / The raw material to process" — It is the lesson's own definition ("the raw material" the chatbot "must process and analyze"), it replaces the v2 strongest line, which taught a non-lesson equation ("Input content is the context"), and it sits in the pre-chorus, so the correct boundary is heard right before every chorus.

---

## Flagged Issues

1. **Length and character headroom** (Structure)
   Current: 114 sung lines, 4,691 chars, Breakdown (10 lines) plus a 24-line final chorus.
   Why: the longest track; fewer plays per study hour; 309 chars from the Suno limit.
   Fix: cut the Breakdown (V3's analyst scenario already maps a situation to each component, and the final chorus repeats the component lines). Saves about 300 chars and 20s.

2. **V4 into bridge without a chorus** (Skip Test)
   Fix: if the Breakdown is cut, move "P! I! I! O! A! / Five components lead the way!" between V4 and the bridge as a two-line gang tag.

3. **NER and POS have no scenario of their own** (Exam Readiness, LOW)
   Fix: "[Call] Tag 'Chicago' as a location? / [Response] Named entity recognition!" (8 / 8).

4. **Persona glossary sense** (Lesson coverage, out of scope)
   Note for the student: if an item defines persona as "a fictional character or user profile … representing a demographic", that is the glossary wording; the anatomy answer is the AI's role.

---

## Priority Recommendations

1. Cut the Breakdown (Issue 1; Structure +1 possible).
2. Hook tag between V4 and the bridge (Issue 2).
3. NER scenario (Issue 3), using the recovered characters.

---

## Decision Gate

**Core composite 7.8/10 — 7.0-8.4 revision band; meets the 7.5 goal** (v2: 7.8). Not at 8.5. Core is flat because the accuracy gain shows in Exam Readiness and the length cost shows in Structure. No Album-Context FAIL.

---

## Revision Delta Table (v1 → v2 → v3)

| Category | v1 | v2 | v3 | Δ v2→v3 | Notes |
|---|---|---|---|---|---|
| Hook | 9 | 9 | 9 | 0 | |
| Lyrics | 7 | 8 | 8 | 0 | Accurate; lists remain |
| Prosody | 6 | 7 | 8 | +1 | Input line 9 syllables |
| Arc | 8 | 8 | 8 | 0 | |
| Structure | 6 | 7 | 6 | -1 | 108 → 114 lines; 4,691 chars |
| Originality | 8 | 8 | 8 | 0 | |
| Singability | 6 | 7 | 7 | 0 | |
| Commercial | 8 | 9 | 9 | 0 | |
| Genre | 7 | 8 | 8 | 0 | |
| Arrangement | 7 | 8 | 8 | 0 | |
| Voice/Accent | 6 | 8 | 8 | 0 | |
| Emotional Intelligence | 7 | 7 | 7 | 0 | |
| **CORE COMPOSITE** | **7.1** | **7.8** | **7.8** | **0.0** | **Meets 7.5 goal** |
| Functional Layers | 7 | 8 | 8 | 0 | |
| Soundbox & Proxemics | 5 | 6 | 6 | 0 | |
| Musemic Signification | 7 | 8 | 8 | 0 | |
| Scope of Vision | 7 | 7 | 7 | 0 | |
| Skip Test | 6 | 7 | 7 | 0 | |
| **ADVANCED COMPOSITE** | **6.4** | **7.2** | **7.2** | **0.0** | |
| **Scenario recognition** | **8/10** | **9/10** | **9/10** | **0** | v3 scenarios are now lesson-accurate |
| **Lesson coverage %** | n/m | 65% | 97% | +32 | v1 not measured |

---

## Summary

v3 removes the album's largest lesson error: v2 taught "input content is the context" in four places, and the lesson says no such thing. Input content, additional information and context now carry the lesson's three separate definitions, and every L-4.1 list is sung. Core holds at 7.8 because the track grew; cutting the Breakdown is the clear next step.
