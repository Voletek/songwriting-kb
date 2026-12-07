# Control the Output — Professional Critique (v3 Re-Critique)

**Date:** December 2026
**Version analyzed:** v3 (lesson-accuracy pass; song file `songs/prompt_protocol_vol1/04_Control_the_Output.md` at commit 2ca6875; v2 lyrics in `originals/v2/04_Control_the_Output.md`, v1 lyrics in `originals/04_Control_the_Output_lyrics_v1.md`)
**Analyzer:** Critic agent (`core/methodology/critique.md`: Layers 1, 2, 2.5, 3 plus calibration; Lesson Accuracy and Exam Readiness lenses)
**Album context:** The Prompt Protocol: Volume I, Track 4 of 6 (turn to practice; lesson L-2.1 Exploring Chatbot Prompt Basics). Scored as a study tool in its album slot.
**Previous scores:** v1 Core 7.0 / Advanced 6.6 → v2 Core 7.8 / Advanced 7.2 → v3 Core 8.0 / Advanced 7.4

> **What the scores describe:** v3 lyrics with the applied style (neo-soul funk-rock, A major, 106 BPM, male lead plus female response voice), unchanged since v2, so the delta is lyric-only.
>
> **Source:** graded against [D685_lesson_extract.md](D685_lesson_extract.md) (official L-2.1 lesson text), including the lesson's own false-positive and true-negative examples. Line findings in [LESSON_ACCURACY_AUDIT.md](LESSON_ACCURACY_AUDIT.md).

---

## Core 12-Category Scores

| Category | Score | Notes |
|---|---|---|
| Hook | 8/10 | "What goes in? / What comes out?" at 0s; "Be specific! Make it clear!" chorus; unchanged. |
| Lyrics | 8/10 | The return-desk pair ("She asks to return her blender / Bot cites the rules for a phone she never bought?") is the album's most concrete image; the v2 "Temperature controls the randomness / Not the truth of what is said" couplet was cut as non-lesson. |
| Prosody | 8/10 | All ≤12; the two-line FP/TN calls give the longest scenarios a breath in the middle. |
| Arc | 8/10 | Model and interface basics → ten steps → output parameters → the mirrored FP/TN pair → model choice → ten-step chant; the mirrored pair is a small narrative turn (v2: 7). |
| Structure | 7/10 | 84 sung lines (~3:15-3:30); V2 is still a 12-line list before Chorus 2. |
| Originality | 8/10 | Mirroring the false positive and true negative on the same customer at the same return desk is a fresh teaching device (v2: 7). |
| Singability | 8/10 | Two-voice call-and-response; unchanged. |
| Commercial (study utility) | 9/10 | Every L-2.1 list and both lesson examples are sung; interface forms lack a scenario. |
| Genre | 8/10 | Unchanged. |
| Arrangement | 8/10 | Unchanged. |
| Voice/Accent | 8/10 | Male call, female response maps onto question and answer. |
| Emotional Intelligence | 8/10 | Practical and friendly; "Tell the model what you need, and steer!" agrees with Track 3. |

### COMPOSITE SCORE: 8.0/10 (96/12 = 8.00)

---

## Advanced Assessments

| Assessment | Score | Notes |
|---|---|---|
| Functional Layers (Moore) | 8/10 | Bass, ghost-note drums, keys, wah, two voices. |
| Soundbox & Proxemics (Lacasse) | 7/10 | Dry upfront vocals vs stripped post-chorus. |
| Musemic Signification (Tagg) | 8/10 | Funk pocket signifies "in control". |
| Scope of Vision (Dodge) | 7/10 | The mirrored-example device (v2: 6). |
| Skip Test (A&R) | 7/10 | V2 list into identical Chorus 2 is the soft window. |

### ADVANCED COMPOSITE: 7.4/10

---

## Suno Optimization Assessment

**Style:** unchanged from v2 (291 chars). **Verdict:** OPTIMAL (on paper).

| Check | Status | Notes |
|---|---|---|
| `[Title:]`, `[Production Direction:]`, `[Vocal Direction:]`, `[End]` | ✅ | All present |
| Lyrics ≤5000 chars | ✅ | 3,504 chars (v2: 3,531) |
| Style ≤1000, genre first, BPM | ✅ | |
| Tag count 5-8 | ❌ | 12 descriptors (Tier 3 heuristic) |
| Per-section tags ≤3; `[Call]`/`[Response]` | ✅ | |
| No artist or gear names | ✅ | |

---

## Album-Context Assessment

| Check | Result | Notes |
|---|---|---|
| Position Awareness | PASS | First prompting track; turns the album from "what AI is" to "how to ask it". |
| Intention vs Delivery | MATCH | |
| Transition Consciousness | ADEQUATE | "Control the output!" leads to Track 5's principles chant. |
| Dramatic Irony | ABSENT | |
| Motif & Callback Accuracy | CORRECT | "Test the prompt … Evaluate" carries the evaluate thread from Track 3 into Track 5's Evaluate Quality. |
| Sonic Differentiation | PASS | Only track with a female response voice. |

---

## Calibration & Technical Audit

- **Layer audit:** no `()` layers.
- **Production-lyric alignment:** aligned; the response voice sings every term.
- **Discovery depth:** MEDIUM; the TN call repeats the FP call's opening ("She asks to return …"), so the contrast is heard as one decision.

---

## Lesson Accuracy (v2 findings → v3)

| Status | Findings | Detail |
|---|---|---|
| FIXED | 13 of 13 | HIGH T4-01 FP now the lesson example ("a phone she never bought"); HIGH T4-04 specificity key term in the chorus ("Tailored to your needs, preferences / And current context"); HIGH T4-05 V2 in lesson order with specificity as step 4; T4-02 TN mirrors the FP with the digital gift card; T4-10 "Reasoning trades speed and cost for depth"; T4-12 "Temperature, false positive, true negative!" |

**v3 re-audit:** no contradictions. LOW notes: the chorus tail "Test the answer, evaluate / Refine the prompt and iterate!" is a loose summary of steps 7, 9 and 10 (the lesson's step 7 is "Test the Prompt"; V2 and the final chorus give the exact order); the chat/reasoning scenarios ("A quick FAQ answer?", "Multi-step analysis?") are non-lesson examples that agree with the lesson's speed/cost vs depth trade-off. No false negative or true positive appears, as the lesson requires.

---

## Exam Readiness (graded against the L-2.1 lesson text)

**Scenario recognition:** 9/10 (v2: 8/10). **Lesson coverage:** 100% (v2: 58%; 13 COVERED of 13 items).

| Lesson item | v3 lyric | Status |
|---|---|---|
| Prompt, interface (key terms) | "A prompt: a query, command or input"; "An interface is how we interact" | COVERED |
| Four interface forms | "Text, graphical, voice or API" | COVERED (no scenario) |
| Four reasons interfaces matter | "Input control and user experience / Output interpretation too / Feedback loops allow corrections" | COVERED |
| Ten-step guide, in order | V2 and final chorus ("Identify! Clarify! / Formulate and specify! …") | COVERED |
| Specificity | "Tailored to your needs, preferences / And current context — that's specificity!" | COVERED |
| Temperature | "Low temperature — predictable! / High temperature — creative!" + scenarios | COVERED |
| Three output parameters | "Temperature, false positive, true negative!" | COVERED |
| False positive (lesson example) | "She asks to return her blender / Bot cites the rules for a phone she never bought?" | COVERED |
| True negative (lesson example) | "She asks to return a digital gift card / Bot says the policy doesn't apply?" | COVERED |
| Chat vs reasoning | "Chat is faster and it costs less / Reasoning trades speed and cost for depth" | COVERED |

---

## Strongest Line

> "She asks to return her blender / Bot cites the rules for a phone she never bought?" — It is the lesson's false-positive example made specific (a named product, a wrong product), and the next call reuses its opening for the gift-card true negative, so the student hears the two outcomes as a pair at the same desk. The answer "Seems relevant, but it's wrong!" is the lesson's own framing.

---

## Flagged Issues

1. **Interface forms have no scenario** (Exam Readiness; carried from v2 Remaining Issue 7)
   Fix (lesson example "voice devices like smart speakers"): add to the post-chorus or bridge:
   a) "[Call] Ask a smart speaker out loud? / [Response] Voice interface!"
   b) "[Call] An app sends prompts in code? / [Response] API!"

2. **Chorus tail blurs step order** (Lesson accuracy, LOW)
   Current: "Test the answer, evaluate / Refine the prompt and iterate!"
   Fix: "Test it, submit, evaluate / If it's off, then iterate!" (8 / 7), which keeps steps 7-10 in order.

3. **V2 list into identical Chorus 2** (Skip Test)
   Fix: add `[Instrument: Wah Guitar Out]` to the first half of Chorus 2, or give the response voice the Civil War example as a call ("[Call] Tell me about history? / [Response] Too broad — name the war!").

---

## Priority Recommendations

1. Interface-form scenarios (Issue 1).
2. Chorus tail order (Issue 2).
3. Chorus 2 variation (Issue 3).

---

## Decision Gate

**Core composite 8.0/10 — 7.0-8.4 revision band; meets the 7.5 goal; highest on the album.** Not at 8.5. No Album-Context FAIL.

---

## Revision Delta Table (v1 → v2 → v3)

| Category | v1 | v2 | v3 | Δ v2→v3 | Notes |
|---|---|---|---|---|---|
| Hook | 8 | 8 | 8 | 0 | |
| Lyrics | 6 | 8 | 8 | 0 | Return-desk image gained; temperature couplet lost |
| Prosody | 7 | 8 | 8 | 0 | |
| Arc | 6 | 7 | 8 | +1 | Mirrored FP/TN turn |
| Structure | 7 | 7 | 7 | 0 | |
| Originality | 7 | 7 | 8 | +1 | Mirrored-example device |
| Singability | 7 | 8 | 8 | 0 | |
| Commercial | 8 | 9 | 9 | 0 | |
| Genre | 8 | 8 | 8 | 0 | |
| Arrangement | 6 | 8 | 8 | 0 | |
| Voice/Accent | 7 | 8 | 8 | 0 | |
| Emotional Intelligence | 7 | 8 | 8 | 0 | |
| **CORE COMPOSITE** | **7.0** | **7.8** | **8.0** | **+0.2** | **Meets 7.5 goal** |
| Functional Layers | 8 | 8 | 8 | 0 | |
| Soundbox & Proxemics | 5 | 7 | 7 | 0 | |
| Musemic Signification | 7 | 8 | 8 | 0 | |
| Scope of Vision | 6 | 6 | 7 | +1 | |
| Skip Test | 7 | 7 | 7 | 0 | |
| **ADVANCED COMPOSITE** | **6.6** | **7.2** | **7.4** | **+0.2** | |
| **Scenario recognition** | **6/10** | **8/10** | **9/10** | **+1** | Lesson FP/TN examples |
| **Lesson coverage %** | n/m | 58% | 100% | +42 | v1 not measured |

---

## Summary

v3 replaces the v2 false-positive example, which taught the wrong case (approving a late return), with the lesson's own example, mirrors it with the digital-gift-card true negative, and puts the ten steps and the specificity definition in lesson order and wording. It is the only track at 100% lesson coverage. Core is 8.0; interface-form scenarios are the last gap.
