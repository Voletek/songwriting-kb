# The Prompt Protocol: Volume I — Album Critique Summary

**Date:** December 2026
**Scope:** Six-track educational study album for WGU D685 (Practical Applications of Prompt). Critique run with `core/methodology/critique.md` (Layers 1, 2, 2.5, 3 plus calibration), report format `references/CRITIQUE_REPORT_TEMPLATE.md`, Suno V6 conventions from `references/V6_TAG_DISCOVERY.md` and `references/V6_TAG_REFERENCE.md`. Each report adds an Educational Accuracy lens and an Exam Readiness section.
**Context rule:** every track is scored as a study and memorization tool in its album slot, not as a radio single.
**Source:** v3 lesson accuracy and Exam Readiness are verified against the official WGU D685 lesson text (L-1.1, L-1.2, L-1.3, L-2.1, L-3.1, L-4.1), via the faithful extract [D685_lesson_extract.md](D685_lesson_extract.md). The five-principle definitions are still from the course-video source (Taylor and Phoenix), because the lesson text gives only their names. The v1 and v2 reports used secondary sources (general AI/ML knowledge, the Phoenix & Taylor course text, public study notes); where those differ from the lesson text, the lesson text wins (see the extract's CORRECTIONS section). No exam-dump sites were used.
**Not run (v1):** `tools/validate-song.py` (enforces v5.5 rules and false-fails V6 material). The v2 revision commit ran it once; it reported `[end]` missing on all six (its regex is lowercase-only; the files use canonical V6 `[End]`), a >4,500-char WARN on Track 3 (under the 5,000 limit) and an artist WARN on Track 5 from the "Why changed" note wording (see the revision commit message).
**Revision status:** v3. v2 lyrics (commit ed93007) were revised against the v1 reports; v3 lyrics (commits 0051c34, 2ca6875) were revised against the lesson accuracy audit. The author's original lyrics are in [originals/](originals/), the v2 lyrics in [originals/v2/](originals/v2/). This summary puts the v3 re-critique first, then keeps the v2 and v1 records.

Per-track reports (v1):
[01](01_The_Artificial_Mind_critique.md) ·
[02](02_Data_Is_the_Fuel_critique.md) ·
[03](03_The_Machine_Can_Be_Wrong_critique.md) ·
[04](04_Control_the_Output_critique.md) ·
[05](05_The_Five_Principles_critique.md) ·
[06](06_PIIOA_critique.md)

Per-track re-critiques (v2):
[01](01_The_Artificial_Mind_critique_v2.md) ·
[02](02_Data_Is_the_Fuel_critique_v2.md) ·
[03](03_The_Machine_Can_Be_Wrong_critique_v2.md) ·
[04](04_Control_the_Output_critique_v2.md) ·
[05](05_The_Five_Principles_critique_v2.md) ·
[06](06_PIIOA_critique_v2.md)

Per-track re-critiques (v3):
[01](01_The_Artificial_Mind_critique_v3.md) ·
[02](02_Data_Is_the_Fuel_critique_v3.md) ·
[03](03_The_Machine_Can_Be_Wrong_critique_v3.md) ·
[04](04_Control_the_Output_critique_v3.md) ·
[05](05_The_Five_Principles_critique_v3.md) ·
[06](06_PIIOA_critique_v3.md)

Bonus Track 7 critique: [07](07_Read_the_Question_critique.md)

Lesson audit: [LESSON_ACCURACY_AUDIT.md](LESSON_ACCURACY_AUDIT.md) (v2 findings, v3 re-audit, v3 coverage table) · Lesson source: [D685_lesson_extract.md](D685_lesson_extract.md)

---

## v3 Re-Critique (lesson-verified)

**What the v3 scores describe:** the v3 lyrics (commits 0051c34 and 2ca6875) with the applied styles, which did not change from v2, so every v2 → v3 delta is lyric-only. Same context rule (study album, each track scored in its album slot). Lesson accuracy and Exam Readiness are now graded against the official lesson text ([D685_lesson_extract.md](D685_lesson_extract.md)), not the secondary sources used for v1 and v2; the five-principle definitions are still graded against the course-video source (Taylor and Phoenix) because the lesson text gives only their names. Suno verdicts are on paper; nothing has been rendered.

### v1 / v2 / v3 Scoreboard

| # | Track | Core v1 | Core v2 | Core v3 | Advanced v1 / v2 / v3 | Scenario recognition v1 / v2 / v3 | Lesson coverage v2 → v3 | Lyric chars v3 (limit 5000) | Core ≥7.5 | Core ≥8.5 |
|---|---|---|---|---|---|---|---|---|---|---|
| 1 | The Artificial Mind | 6.2 | 7.3 | **7.6** | 5.8 / 7.0 / 7.2 | 4 / 7 / 8 | 55% → 95% | 4,275 | Yes | No |
| 2 | Data Is the Fuel | 5.8 | 7.1 | **7.5** | 5.4 / 6.6 / 6.8 | 4 / 7 / 9 | 55% → 91% | 4,059 | Yes (no margin) | No |
| 3 | The Machine Can Be Wrong | 6.7 | 7.5 | **7.8** | 6.4 / 7.4 / 7.6 | 5 / 8 / 9 | 74% → 95% | 3,932 | Yes | No |
| 4 | Control the Output | 7.0 | 7.8 | **8.0** | 6.6 / 7.2 / 7.4 | 6 / 8 / 9 | 58% → 100% | 3,504 | Yes | No |
| 5 | The Five Principles | 6.3 | 7.3 | **7.5** | 6.0 / 7.0 / 7.2 | 4 / 7 / 9 | 62% → 96% | 4,118 | Yes (no margin) | No |
| 6 | P-I-I-O-A | 7.1 | 7.8 | **7.8** | 6.4 / 7.2 / 7.2 | 8 / 9 / 9 | 65% → 97% | 4,691 | Yes | No |
| | **Album mean** | **6.5** | **7.5** | **7.7** | **6.1 / 7.1 / 7.2** | **5.2 / 7.7 / 8.8** | **62% → 96%** | | 6 of 6 | 0 of 6 |
| 7 (bonus) | Read the Question | n/a | n/a | **7.8** (draft 7.7) | 7.4 (draft 7.2) | 8 | n/a (test-taking track) | 4,649 | Yes | No |

**Bonus Track 7:** "Read the Question" (indie folk-pop, F major, 96 BPM, female alto lead) is about taking the objective assessment, not a single lesson, so it has no v1/v2 history and is not counted in the album mean. Its first draft scored Core 7.7, below the 8.0 bar set for it; one revision pass (a chant chorus splitting the 31-line drill block, a conflicting guitar tag moved to the Bridge, and "The last line tells you what they want" softened to "The ask is often in the last line") raised it to **7.8** (Advanced 7.2 → 7.4). Scenario recognition is 8/10: all process steps, all four distractor patterns and all 21 cue → answer pairs are sung. Lyrics 4,649 of 5,000 chars (over the 4,500 comfort line), style 339 of 1,000. Report: [07_Read_the_Question_critique.md](07_Read_the_Question_critique.md); first draft: [originals/07_draft.md](originals/07_draft.md); tips sheet: [TEST_TIPS.md](../../songs/prompt_protocol_vol1/TEST_TIPS.md).

Lesson coverage was first measured on v2 (the lesson extract arrived after v1), so v1 has no coverage figure. Coverage % = (COVERED + ½ PARTIAL) / items, from the coverage tables in LESSON_ACCURACY_AUDIT.md.

**Goal check:** all six tracks meet the 7.5 goal; none reaches the 8.5 stretch. Tracks 2 and 5 sit exactly on 7.5, so one lost category point would drop them below it. All six are in the 7.0-8.4 revision band, and no Album-Context check is FAIL.

**Where the v3 gains came from:** Commercial/study utility (+1 on five tracks) and Exam Readiness (scenario recognition mean 7.7 → 8.8, lesson coverage 62% → 96%) moved most. Prosody rose on four tracks because the crammed chorus heads were trimmed (T3 hallucination and adversarial lines, T5 Give Direction, T6 Input). Arc rose on four tracks because final choruses now sort or rehearse rather than repeat. Two scores fell: T3 Lyrics (-1), because the v2 strongest couplet "Recognizing signs of feeling / Isn't empathy itself" was replaced by a flatter line, and T6 Structure (-1), because the track grew to 114 sung lines and 4,691 chars.

### Lesson Accuracy Summary

| Track | v2 findings | HIGH | Fixed in v3 | Carried as LOW residual | v3 lesson contradictions |
|---|---|---|---|---|---|
| 1 | 18 | 4 | 17 | T1-08 regression scenario (outside the lesson, flagged) | 0 |
| 2 | 13 | 1 | 12 | T2-03 byte definition | 0 |
| 3 | 14 | 1 | 13 | T3-14 internet-data reliability (optional) | 0 |
| 4 | 13 | 3 | 13 | none | 0 |
| 5 | 11 | 1 | 11 | none | 0 |
| 6 | 18 | 6 | 17 | T6-10 persona glossary sense | 0 |
| **Album** | **87** | **16** | **83** | **4** | **0** |

Every correction in the lesson extract is in the v3 lyrics: T6 separates input content ("the data you give / The raw material to process"), additional information ("Supplementary background and parameters") and context ("the surrounding circumstances"); T3 sorts by the lesson's own headings; T2 has no semi-structured data; T4 teaches only false positive and true negative, with the lesson's return-policy and digital-gift-card examples; T6 defines pre-warming as giving background first. The v3 re-audit lists 14 LOW residual notes (non-lesson examples that agree with the lesson, key-term elements not sung, one filler pre-chorus) in LESSON_ACCURACY_AUDIT.md "v3 residual items".

**Lesson lists named in the brief:** all 14 are COVERED (application groups and sub-applications; three limitation categories with sub-items; interface reasons and forms; ten-step guide; FP/TN examples; four prompting contexts; five search qualities; database and research roles; five prompt parts; verbosity/tone/factual; summarization/extraction/classification; NER/POS; context; constraints). Eight key-term rows are PARTIAL, each with a reason (unsupervised anomaly detection; chatbot and statistical-analysis glossary wording; byte definition; advancements beyond cybersecurity; hallucination's "misleading, nonsensical"; GAN training process, left out because "adversarial training" is also the attack defense; SQL operations; persona glossary sense, left out to avoid teaching two personas).

### v2 Remaining Issues: status in v3

| v2 issue | v3 status |
|---|---|
| 1. T1, T2, T5 below 7.5 | FIXED: 7.6, 7.5, 7.5 |
| 2. Crammed chorus heads (T3, T5, T6) | FIXED: 11, 9, 9 and 9 syllables |
| 3. T3 and T1 got longer | T3 FIXED (111 → 88 sung lines, 4,568 → 3,932 chars); T1 not shortened (94 lines, 17-line bridge) |
| 4. T3 identical Chorus 2 into a 12-line list | FIXED (7-line V3 with a spoken label) |
| 5. Give-away scenario lines (T4 TN, T5 Evaluate Quality) | FIXED (TN mirrors the FP with the lesson's gift card; "Two prompts — which one performs better?") |
| 6. T6 "Tell the model what surrounds the task" | FIXED ("Supplementary background and parameters") |
| 7. Unmapped supporting material | Mostly FIXED (safeguards tied to attacks; NER/POS/sentiment placed under extraction and classification); interface forms still have no scenario |
| 8. Unverifiable items (semi-structured, FN/TP, pre-warming) | RESOLVED by the lesson extract |
| 9. Style notes (T5 no bass; 12-13 descriptors; five baritone leads) | Unchanged (styles not edited in v3) |

### v3 Character Limits and V6 Compliance

| # | Lyric chars v2 → v3 (limit 5000) | Sung lines v2 → v3 | Est. length v3 | `[Title:]` / `[Production Direction:]` / `[Vocal Direction:]` / `[End]` | Sung-line syllables |
|---|---|---|---|---|---|
| 1 | 4,204 → 4,275 | 93 → 94 | ~3:35-3:55 | All present | ≤12 |
| 2 | 3,554 → 4,059 | 84 → 88 | ~3:20-3:40 | All present | ≤12 |
| 3 | 4,568 → 3,932 | 111 → 88 | ~3:25-3:45 | All present | ≤12 |
| 4 | 3,531 → 3,504 | 85 → 84 | ~3:15-3:30 | All present | ≤12 |
| 5 | 3,810 → 4,118 | 84 → 94 | ~3:35-3:55 | All present | ≤12 |
| 6 | 4,388 → 4,691 (over the 4,500 comfort line) | 108 → 114 | ~4:25-4:45 | All present | ≤12 |

Counts: everything after `## LYRICS:`, stripped, tags included; sung lines are non-tag lines with `[Call]`/`[Response]` text counted (Step B's commit message counted T5 at 92 and T6 at 113 with a slightly different rule). Syllables were counted by a heuristic and hand-checked on every line of 11 or more. `tools/validate-song.py` was not re-run in Step C (no lyric changes); Step B's run reported the known lowercase-`[end]` false MISSING on all six, the T6 >4,500 WARN and the T5 "Why changed" artist WARN.

### Remaining Issues (v3)

1. **Two tracks have no margin on the 7.5 goal (T2, T5).** Both lose points to one long list stretch: T2's V3 runs into the 16-line bridge with no chorus between; T5's V3 is one 13-line block. A two-line hook tag or section split in each is the cheapest protection.
2. **T6 is the longest track and closest to the character limit** (114 sung lines, 4,691 chars, a 10-line Breakdown that repeats V3's job, a 24-line final chorus). Cutting the Breakdown saves about 300 chars and 20s.
3. **Craft losses from accuracy edits.** T3's emotional-capacity couplet ("Recognizing signs of feeling / Isn't empathy itself") and T4's temperature couplet ("Temperature controls the randomness / Not the truth of what is said", cut as non-lesson) were the v2 strongest lines. The T3 couplet is lesson-accurate and worth restoring.
4. **Scenario gaps on tested distinctions:** T1 narrow vs general AI (the lesson's own practice question) and T4 interface forms (text, GUI, API, voice) are defined but have no situation line; T3's data-protection safeguards and T6's NER/POS have none of their own.
5. **LOW lesson residuals** (no contradictions): the T1 regression scenario is outside the lesson; byte, SQL, hallucination and GAN key terms are partly sung; T5's pre-chorus has no lesson content.
6. **Style notes unchanged:** T5's style names no bass (COULD IMPROVE); all six carry 12-13 descriptors; five tracks use a male baritone lead.
7. **Nothing rendered yet.** Term intelligibility on the densest lines (T2 V3, T6 V2/V4) is unverified until Suno renders.

### v3 Recommendations (priority order)

1. **Protect T2 and T5:** a two-line hook tag between T2 V3 and the bridge; split T5 V3 into database and research halves.
2. **Cut T6's Breakdown** and use the recovered characters for an NER scenario.
3. **Add the two missing tested scenarios:** T1 narrow/general ("Plays great chess, can't do more? / Narrow — weak AI!") and T4 interface forms ("Ask a smart speaker out loud? / Voice interface!").
4. **Restore T3's emotional-capacity couplet.**
5. **Render all six** with the applied styles and check term intelligibility before any further lyric pass.

---

## v2 Re-Critique

**What the v2 scores describe:** the revised lyrics AND the applied recommended styles. The v1 scores describe the author's original lyrics and original styles, so each delta mixes the two changes. The same context rule applies (study album, each track scored in its album slot). Source caveat for v2: lesson files were unavailable at the time, so v2 used secondary-source alignment only (superseded by the v3 lesson-verified section above). Suno verdicts are on paper; nothing has been rendered.

### v1 vs v2 Scoreboard

| # | Track | Core v1 | Core v2 | Δ | Advanced v1 | Advanced v2 | Δ | Scenario recognition v1 | Scenario recognition v2 | Suno verdict v2 (applied style) | Gate v2 |
|---|---|---|---|---|---|---|---|---|---|---|---|
| 1 | The Artificial Mind | 6.2 | 7.3 | +1.1 | 5.8 | 7.0 | +1.2 | 4/10 | 7/10 | OPTIMAL | 7.0-8.4: revise (below 7.5 goal) |
| 2 | Data Is the Fuel | 5.8 | 7.1 | +1.3 | 5.4 | 6.6 | +1.2 | 4/10 | 7/10 | OPTIMAL | 7.0-8.4: revise (below 7.5 goal) |
| 3 | The Machine Can Be Wrong | 6.7 | 7.5 | +0.8 | 6.4 | 7.4 | +1.0 | 5/10 | 8/10 | OPTIMAL | 7.0-8.4: revise (meets goal) |
| 4 | Control the Output | 7.0 | 7.8 | +0.8 | 6.6 | 7.2 | +0.6 | 6/10 | 8/10 | OPTIMAL | 7.0-8.4: revise (meets goal) |
| 5 | The Five Principles | 6.3 | 7.3 | +1.0 | 6.0 | 7.0 | +1.0 | 4/10 | 7/10 | COULD IMPROVE (no bass named) | 7.0-8.4: revise (below 7.5 goal) |
| 6 | P-I-I-O-A | 7.1 | 7.8 | +0.7 | 6.4 | 7.2 | +0.8 | 8/10 | 9/10 | OPTIMAL | 7.0-8.4: revise (meets goal) |
| | **Album mean** | **6.5** | **7.5** | **+1.0** | **6.1** | **7.1** | **+1.0** | **5.2/10** | **7.7/10** | | |

**Goal check:** goal is each track at 7.5 or higher (stretch 8.5). Tracks 3, 4 and 6 meet it. Tracks 1 (7.3), 2 (7.1) and 5 (7.3) are below it. No track reaches 8.5. The four tracks that were below 7.0 ("return to concept") are now in the 7.0-8.4 revision band with Tracks 4 and 6, and no Album-Context check is FAIL, so no override applies.

**Where the gains came from:** Arrangement (+1.8 mean), Lyrics (+1.5), Commercial/study utility (+1.2) and Structure (+1.0) moved most. Skip Test rose from a 5.3 mean to 6.8 because the catalogue dead zones are gone. Prosody rose by one point on five tracks; Tracks 3 and 5 stay at 6 and 7 because their most exam-relevant chorus lines are still about 13 syllables. Some of the Genre, Voice/Accent, Soundbox and Sonic Differentiation gain comes from the applied styles rather than the lyric revision.

### HIGH Flags: Before and After

| Track | Before (v1) | After (v2) | Status |
|---|---|---|---|
| 1 | "Summarization makes abbreviations" | "Summaries condense the information" | FIXED; agrees with Track 6 |
| 3 | "Three categories, understand / Fundamental, practical, societal demands"; "Fundamental limitations! / Practical limitations! / Societal implications!" | Pre-chorus "Fundamental — data, sense, no feeling / Practical — bias, ethics, nuance / Societal — what it does to us"; verse and bridge labels; final-chorus sort "[Call] Bound by its training data? / [Response] Fundamental! … [Call] Echo chambers, filter bubbles? / [Response] Societal!"; "Practical challenges!" | FIXED; every study-note item sorted, term matches the lesson |
| 4 | "Tell the model what you want to hear!" | "Tell the model what you need, and steer!" | FIXED; agrees with Track 3 |
| 6 | "I — Input — information!"; "Context, boundaries, limitations!"; "Additional information adds context"; "Context is the surrounding information" | "I — Input — content, the context you give!"; "Constraints, boundaries, limitations!"; "Input content is the context / The raw material you provide / Additional information sets the limits"; "I — Input — provide the context!" | FIXED; one V2 echo remains ("Tell the model what surrounds the task", MEDIUM) |

### v1 Flag Status (all 32 flags)

| Track | HIGH | MEDIUM | LOW | UNVERIFIED | Fixed | Partial | Still unverified |
|---|---|---|---|---|---|---|---|
| 1 | 1 | 3 | 3 | 0 | 7 | 0 | 0 |
| 2 | 0 | 2 | 2 | 1 | 4 | 0 | 1 (semi-structured data) |
| 3 | 1 | 1 | 3 | 0 | 5 | 0 | 0 |
| 4 | 1 | 2 | 1 | 1 | 3 | 1 (backprop wording) | 1 (FN/TP coverage) |
| 5 | 0 | 3 | 2 | 0 | 5 | 0 | 0 |
| 6 | 1 | 2 | 2 | 0 | 5 | 0 | 0 (pre-warming term still unverifiable) |
| **Total** | **4** | **13** | **13** | **2** | **29** | **1** | **2** |

### Memorization Targets: Scenario Line per Target

Every target in the README study table now has at least one "situation → term" line.

| Track | Target | Example scenario line (v2) | Where |
|---|---|---|---|
| 1 | Supervised vs unsupervised vs reinforcement | "Group the shoppers, no tags known? / Unsupervised — patterns shown!" | Post-Chorus x2 |
| 1 | NLP vs computer vision vs robotics | "Chatbot reads a customer's words? / NLP!"; "Arm assembles parts on the line? / Robotics!" | Bridge |
| 1 | Object detection vs image classification | "Find each car and draw the box? / Object detection!"; "One label for the whole photo? / Image classification!" | Bridge |
| 2 | Structured vs unstructured | "Sales in a table? / Structured!"; "Reviews and photos? / Unstructured!" | Post-Chorus 1 |
| 2 | Initial training vs fine-tuning | "Train from scratch on mountains of text? / Initial training!"; "Clinic's model learns its own charts? / Fine-tuning — no fresh start!" | Post-Chorus 2 |
| 2 | Capabilities and industry applications | "Machine about to fail? / Manufacturing — predictive maintenance!" | Bridge (capabilities list in V3 has none) |
| 3 | Hallucination vs drift vs bias | "Cites a case that never was? / Hallucination!"; "Worked last year, now it's slipping? / AI drift!" | Post-Chorus |
| 3 | Fundamental vs practical vs societal | "Takes the sarcasm literally? / Practical!"; "Echo chambers, filter bubbles? / Societal!" | Final Chorus |
| 3 | Security, privacy, ethics, oversight | "Patient records left exposed? / Privacy and security!"; "Loan denied and no one checks? / Human oversight!" | Post-Chorus |
| 4 | High vs low temperature | "Policy wording, same each time? / Low temperature!" | Post-Chorus |
| 4 | False positive vs true negative | "Bot approves a return past ninety days? / False positive!" | Verse 3 |
| 4 | Prompt design and iterative refinement | "Answer's vague and off the mark? / Refine the prompt and iterate!" | Post-Chorus |
| 5 | The five principles | "Needs a table, got a paragraph? / Specify format!" | Post-Chorus |
| 5 | LLM vs search vs database vs research | "Pull every order over fifty dollars? / Databases — schema, syntax, criteria!" | Bridge |
| 6 | PIIOA components | "Act as a cybersecurity analyst! / That's persona!" | Verse 3, Breakdown |
| 6 | Summarization vs extraction vs classification | "Pull every date from the contract? / Extract!" | Final Chorus |
| 6 | Verbosity vs tone vs context vs constraints | "Too stiff, too casual? / Tone!"; "Stay under a hundred words? / Constraints!" | Final Chorus |

### v2 Character Limits and V6 Compliance

| # | Lyrics chars v2 (limit 5000) | Sung lines v1 → v2 | Est. length v2 | `[Title:]` / `[Production Direction:]` / `[Vocal Direction:]` / `[End]` | Style chars (unchanged) |
|---|---|---|---|---|---|
| 1 | 4,204 | 80 → 93 | ~3:30-3:50 | All present | 361 |
| 2 | 3,554 | 90 → 84 | ~3:15-3:30 | All present | 317 |
| 3 | 4,568 (over the 4,500 comfort line) | 95 → 111 | ~4:15-4:40 | All present | 323 |
| 4 | 3,531 | 80 → 85 | ~3:15-3:30 | All present | 291 |
| 5 | 3,810 | 100 → 84 | ~3:15-3:30 | All present | 332 |
| 6 | 4,388 | 108 → 108 | ~4:15-4:30 | All present | 330 |

Length is estimated with the v1 rule (2.5s per sung line) as the upper figure; the lower figure allows for the short call lines. Counts: everything after `## LYRICS:`, stripped, tags included. All six use canonical V6 event tags and `[Call]` / `[Response]` notation, with at most two event tags per section. `tools/validate-song.py` flags `[End]` as missing on all six because its regex only matches lowercase `[end]`; that is a validator limitation, not a lyric issue.

### Remaining Issues (v2)

Album-wide patterns:

1. **Three tracks below the 7.5 goal (1, 2, 5).** Each needs one more targeted pass, not a rebuild: T1's ML task trio (regression, classification, clustering) has no scenario and the bridge's back half reverts to term-to-gloss; T2's capability list (V3) has no scenarios and two rhyme-filler lines remain ("Without starting from zero later", "From the data, meaning surges"); T5's principle scenarios are heard once and the final chorus repeats the intro chant instead of rehearsing them.
2. **Crammed chorus heads on the most exam-relevant lines.** T3 "Hallucination — fabricated information!" and "Adversarial attacks — input manipulation!" (about 13 syllables, three times each) and T5 "Give direction — style or persona, set the role!" (about 13, three times). T6's "I — Input — content, the context you give!" is shorter but jolts the chant meter.
3. **Two tracks got longer.** T3 (111 sung lines, 4,568 chars, 24-line final chorus) and T1 (93 lines, 16-line bridge). Shorter songs mean more repetitions per study hour; T3 also has the least character headroom.
4. **Identical Chorus 2 into a list verse.** T3 (Chorus 2 → 12-line safeguards V3) is the one remaining full dead-zone risk; T2, T4 and T6 repeat Chorus 2 exactly but follow it with a new post-chorus or call-and-response, which resets attention.
5. **Scenario lines that give the answer away.** T4 "Correctly rejects a gift card return? / True negative!" and T5 "Which draft is best? Test and score!" contain their own definition; T4's TN line should mirror the FP line on the same rule ("Bot refuses a return past ninety days?").
6. **One echo of the T6 HIGH-flag blur.** V2 "Tell the model what surrounds the task" attaches the old "surrounding information" definition of context to Additional Information (MEDIUM).
7. **Unmapped supporting material.** T3 safeguards (adversarial training, sanitization, anonymization, consent) are not matched to the risks they mitigate; T6's NER, part-of-speech and sentiment lines and T4's interface types have no scenarios.
8. **Still unverifiable without the lesson files:** semi-structured data (T2), false negatives and true positives (T4), the term "pre-warming" (T6).
9. **Style notes:** T5's applied style names no bass layer (COULD IMPROVE; alternatives in its v2 report). All six styles carry 12-13 descriptors, over the Tier 3 v5.5 count heuristic that is not re-validated for V6. Five tracks still use a male baritone lead.

### Remaining Issues carried into v3 (Step B)

- **T4 interface forms still have no scenario.** Text-based prompts, GUIs, APIs and voice are listed but not drilled (v2 Remaining Issue 7, unfixed in v3).
- **Partial key terms recorded as residuals** in LESSON_ACCURACY_AUDIT.md "v3 Residuals": byte definition, unsupervised anomaly detection, GANs training process, persona glossary sense, hallucination's "misleading, nonsensical".
- **T1 regression scenario is outside the lesson.** "Predict a number, like a price?" is general ML knowledge; the lesson names regression without defining it.

### v2 Recommendations (priority order)

1. **T2, T1, T5 first** (the three below goal): T2 V3 capability scenarios and the two filler lines; T1 regression/clustering scenarios in place of the bridge's back half; T5 scenario calls in the final chorus. Each is 4-8 lines and targets the categories that hold the score down.
2. **Trim the crammed chorus heads** on T3 and T5 and the T6 Input line (one line each).
3. **Cut T3** (final chorus category-name lines, V3 to 8 lines) to recover about 40s and character headroom.
4. **Fix the two give-away scenario lines** (T4 TN, T5 Evaluate Quality) and the T6 V2 "surrounds the task" line.
5. **Render all six** with the applied styles and check term intelligibility on the densest lines before any further lyric pass.

---

## v1 Scoreboard (author's original lyrics and styles)

The sections from here to the end are the v1 critique record and describe the author's original lyrics.

| # | Track | Core composite | Advanced composite | Suno verdict (author's original style) | Gate result | Exam alignment: scenario recognition | Top exam gap |
|---|---|---|---|---|---|---|---|
| 1 | The Artificial Mind | 6.2 | 5.8 | MISMATCHED (4 SUBOPTIMAL) | Below 7.0: return to concept (Stage 1) | 4/10 | Wrong summarization definition; robotics and detection vs classification not in a chorus; no "weak AI" synonym |
| 2 | Data Is the Fuel | 5.8 | 5.4 | COULD IMPROVE (3 SUBOPTIMAL) | Below 7.0: return to concept (Stage 1) | 4/10 | Structured vs unstructured named, never defined, in a chorus; no fine-tuning scenario |
| 3 | The Machine Can Be Wrong | 6.7 | 6.4 | COULD IMPROVE (3 SUBOPTIMAL) | Below 7.0: return to concept (Stage 1) | 5/10 | Three limitation categories named but no item sorted into them |
| 4 | Control the Output | 7.0 | 6.6 | COULD IMPROVE (2 SUBOPTIMAL) | 7.0-8.4: revise (Stage 3) | 6/10 | "Tell the model what you want to hear"; ambiguous false-positive example |
| 5 | The Five Principles | 6.3 | 6.0 | COULD IMPROVE (2 SUBOPTIMAL) | Below 7.0: return to concept (Stage 1) | 4/10 | Give Direction and Divide Labor glosses only partly match the source definitions |
| 6 | P-I-I-O-A | 7.1 | 6.4 | MISMATCHED (4 SUBOPTIMAL) | 7.0-8.4: revise (Stage 3) | 8/10 | "Context" assigned to Additional Information, never to Input Content |
| | **Album mean** | **6.5** | **6.1** | | No track clears 8.5 | **5.2/10** | |

No Album-Context check returned FAIL, so no override applies. The Suno verdicts describe the author's original style prompts; the recommended replacements were applied to the song files at the user's request, with the originals preserved in each file (see Style Changes). All v1 scores in this summary and the v1 reports describe the author's original lyrics and styles (v2 scores are in the v2 Re-Critique section above). "MISMATCHED" for Tracks 1 and 6 comes from the four-SUBOPTIMAL counting rule (omissions and the Track 1 / Track 6 palette duplication), not from a style that fights the lyrics.

**Reading the gate:** four tracks fall below 7.0, which under the methodology means "return to concept". For this album that means a structural rebuild of the verses around the memorization targets and scenarios, not a new topic. Each report's Decision Gate gives the brief. Track 6's structure (define, relate, apply in a scenario, quiz, recap) is the template.

---

## Character-Limit Status (v1 lyrics)

Counted with a Python script over the lyrics as given in each song file (everything after `## LYRICS:`, stripped, section tags included). Style counts are the full style prompt strings.

| # | Lyrics chars (limit 5000) | Lyrics chars without blank lines | Sung lines | Est. length (lines x 2.5s + intro) | Original style chars | Applied style chars (limit 1000) | Status |
|---|---|---|---|---|---|---|---|
| 1 | 2,647 | 2,629 | 80 | ~3:40 | 296 | 361 | PASS |
| 2 | 2,896 | 2,874 | 90 | ~4:05 | 275 | 317 | PASS |
| 3 | 3,181 | 3,159 | 95 | ~4:20 | 295 | 323 | PASS |
| 4 | 2,599 | 2,580 | 80 | ~3:40 | 281 | 291 | PASS |
| 5 | 3,233 | 3,208 | 100 | ~4:30 | 283 | 332 | PASS |
| 6 | 3,460 | 3,434 | 108 | ~4:50 | 323 | 330 | PASS |

All six are under 5000 even after adding the missing `[Title:]`, `[Production Direction:]`, `[Vocal Direction:]`, `[End]` and canonical V6 section tags (about +350 to +600 chars each; Track 6 would reach about 4,000). Tracks 2, 3 and 5 looked long but are not near the limit; their problem is runtime and dead zones, not characters. All six original style prompts carry 12 comma-separated descriptors (over the v5.5 5-8 sweet spot, which is not yet re-validated for V6), and none named a key.

---

## Style Changes (applied to `songs/prompt_protocol_vol1/` at the user's request)

Priorities for "better", in order: (a) intelligibility of dense technical terms, (b) chorus mnemonic memorability, (c) a distinct sonic identity per lesson, (d) a key that fits the lesson's tone, (e) Suno V6 conventions (style = the WHAT, genre first, no artist or gear names, ≤1000 chars). No original scored OPTIMAL, so each track takes the better alternative from its report (Option B in all six). At the user's request these styles were applied to the song files; the author's original is preserved below the new style in each file. Lyrics were unchanged by the style step (they were revised later in the v2 pass). v1 scores describe the original styles; v2 scores include the applied styles.

| # | Original style (author) | New style (applied) | Reason (priority) |
|---|---|---|---|
| 1 | Modern electronic rock, 112 BPM, clear male baritone, driving electronic bass, rhythmic guitars, punchy drums | Synth-pop rock, A minor verses to C major chorus, 112 BPM, warm baritone mixed forward, close-mic verses, gang vocals on key terms, arpeggiated synths, clean guitars, 1980s-inspired textures | (a) clean mix and forward close-mic lead; (b) gang vocals on the learning-type terms; (c) breaks the duplication with Track 6; (d) minor-to-major marks verse detail vs chorus concept |
| 2 | Industrial synth-rock, 120 BPM, rhythmic baritone, mechanical percussion, pulsing synths, distorted bass | Electro-industrial dance-rock, D minor, 118 BPM, four-on-the-floor, half-spoken verses mixed upfront, call-and-response gang chants, sequencer synths, bass below the vocal, minimal reverb | (a) vocal above the bass, no distortion wall; (b) two-part call-and-response hook; (c) dance grid separates it from Track 3; (d) cold D minor |
| 3 | Dark industrial alternative rock, 96 BPM, deep gritty baritone, ominous synths, heavy distorted bass | Cinematic dark rock, C minor, 92 BPM half-time, clear-diction baritone upfront, whispered spoken lines, gang vocal warnings, cello-like synth drones, bass under the vocal | (a) half-time gives 13-15 syllable chorus lines two bars, grit removed; (b) gang warnings on the risk names; (c) drops "industrial" overlap with Track 2; (d) C minor gravity |
| 4 | Upbeat electronic funk-rock, 108 BPM, bass guitar, syncopated guitar, acoustic drums, confident baritone, call-and-response | Neo-soul funk-rock, A major, 106 BPM, baritone lead plus bright female response voice, wah guitar, round bass, ghost-note drums, clavinet-style keys, dry upfront vocals | (a) clean pocket, dry vocals; (b) two voices make term/definition pairs literal call-and-response; (c) the album's only female voice; (d) confident A major |
| 5 | Anthemic stadium rock, 118 BPM, commanding baritone, guitars, kick and snare, triumphant synths, gang vocals | Arena glam-rock anthem, E major, 114 BPM, stomp-clap, baritone mixed forward, gang chants with a clap on every principle, guitars under the vocal, 1980s arena energy, drier verses | (a) slower, guitars under vocal, dry verses; (b) a clap per principle makes the five-name chant the hook; (c) stomp-clap glam is unlike Tracks 4 and 6; (d) bright E major |
| 6 | Rhythmic electronic rock anthem, 114 BPM, gritty baritone, syncopated guitars, electronic bass, powerful drums, gang vocals spelling | Hip-hop rock anthem, G major, 100 BPM, live-drum head-nod groove, half-rapped baritone, mixed male and female gang vocals on each letter, call-and-response breakdown, marching snare, dry upfront lead | (a) half-rapped delivery at 100 BPM suits the densest verses; (b) mixed gang vocals on each letter; (c) breaks the duplication with Track 1; (d) resolved G major closer |

### Distinctness check (all six after the change)

| # | Genre identity | Key / mode | BPM / feel | Lead voice | Signature element |
|---|---|---|---|---|---|
| 1 | Synth-pop rock | A minor → C major | 112, straight | Baritone, close-mic | Arpeggiated analog synths |
| 2 | Electro-industrial dance-rock | D minor | 118, four-on-the-floor | Baritone, half-spoken | Sequencer synths, glitch percussion |
| 3 | Cinematic dark rock | C minor | 92, half-time | Baritone, whispered/spoken lines | Cello-like drones, toms |
| 4 | Neo-soul funk-rock | A major | 106, pocket groove | Baritone + female response | Wah guitar, clavinet-style keys |
| 5 | Arena glam-rock | E major | 114, stomp-clap | Baritone + crowd chants | Hand claps on every principle |
| 6 | Hip-hop rock | G major | 100, head-nod groove | Half-rapped baritone + mixed gang | Marching snare |

Result: PASS. Every track has a unique genre, key, tempo/feel combination and signature element. The closest pair is Track 1 vs Track 2 (both synth-led): they differ in mode, grid (straight vs four-on-the-floor), warmth (analog warm vs cold digital) and vocal delivery, so estimated palette overlap is about 45%. The original set had two pairs at or above 65% (Track 1 vs 6 about 85%, Track 2 vs 3 about 65-70%). Five tracks still use a male baritone lead; Track 4's female response voice and Track 6's mixed gang vocals are the only vocal-identity breaks, and further variation is an option for the author (see Recommendation 7). The Layer 3 Sonic Differentiation results in each report describe the original styles; with the applied styles, Tracks 1, 2, 3 and 6 move to PASS.

---

## Cross-Album Patterns (v1)

1. **Choruses train term recall, not scenario recognition.** Five of six choruses pair a term with a one- or two-word gloss. That supports "name the term" questions but not the applied, scenario-style questions the D685 OA is described as using. Track 6 Verse 4 ("Act as a cybersecurity analyst! / That's persona!") and its Breakdown are the only sections that rehearse mapping a situation to a term. Album scenario recognition averages 5.2/10.
2. **Targets named but not defined in the chorus.** Structured vs unstructured (T2), the three limitation categories (T3), the four prompting environments (T5) and verbosity/tone/context/constraints (T6) each reach a chorus as a list of names only.
3. **Late first chorus everywhere.** Every V1 is three quatrains (12 lines), so every first chorus lands about 48-55s after the first vocal. The intros carry an early hook signal, which keeps Hook scores at 7-9.
4. **Catalogue verses create dead zones.** T2 (V3+V4, ~60s), T5 (V2+V3 and V4+V5) and T6 (V3+bridge) stack list verses with no chorus between them. Skip Test is the lowest advanced score album-wide (mean 5.3).
5. **Rhyme-filler lines on a study album.** Lines that exist for a rhyme ("it might unite", "from the train", "societal demands", "establishes preparation", "neutral conditions") cost more here than in a radio song, because learners try to memorize them.
6. **Cram risk on Latinate terms.** The longest lines (13-15 syllables) sit in T3's chorus and in T2/T6's rapid verses; the applied styles slow or loosen these tracks, but the lines themselves still need trimming.
7. **Suno V6 compliance gaps are identical on all six.** No `[Title:]`, `[Production Direction:]`, `[Vocal Direction:]` or `[End]`; en-dash section labels (`[Verse 3 – Rapid Rhythmic Delivery]`) instead of canonical V6 event tags; call-and-response written but never notated `[Call]` / `[Response]`.
8. **Motif strengths.** "Find the patterns" (T1-T2) and the verify/evaluate thread (T3 "Verify the facts", T4 "Test the answer, evaluate", T5 "Evaluate quality") are consistent callbacks. T3's "Confidence isn't evidence" answering T2's confident outro, and T5's countdown handing to T6's acronym, are the strongest transitions.
9. **Motif conflicts.** T1 "Summarization makes abbreviations" vs T6 "Text summarization — condense the meaning!"; T4 "Tell the model what you want to hear!" vs T3 "Never trust the answer blind"; T5's five principles vs T6's five components with nothing separating them.

---

## Educational Accuracy Flags (v1, all tracks; v2 status in the v2 Re-Critique section)

Severity: HIGH = teaches something wrong or blurs a target distinction; MEDIUM = partial or misleading; LOW = filler or wording.

| Track | Line | Issue | Severity |
|---|---|---|---|
| 1 | "Summarization makes abbreviations" | Wrong: summarization condenses meaning; contradicts T6 | HIGH |
| 1 | "Human-level thought it might unite" | Rhyme filler; narrow = weak AI and general = strong/hypothetical AI synonyms never given | MEDIUM |
| 1 | "Learning features from the train" | Meaningless filler; duplicates the pre-chorus line before it | MEDIUM |
| 1 | "Classification labels the whole image space" | Right distinction, misused term "image space", ~13 syllables | MEDIUM |
| 1 | "Recognizing learned behavior" | Vague description of inference | LOW |
| 1 | "Create new content from what it trained!" | Agent inverted (a model is trained on data) | LOW |
| 1 | "Sentiment detects emotional tone" | Task is sentiment analysis | LOW |
| 2 | "Larger datasets help models train right" | Ignores data quality; conflicts with T3's bias verse | MEDIUM |
| 2 | "Without rebuilding every layer" | Full fine-tuning can update all layers; what it avoids is training from scratch | MEDIUM |
| 2 | "Scientific research — analyze discoveries" | Filler | LOW |
| 2 | "Audio, text and human faces" | "Faces" stands in for images for the rhyme | LOW |
| 2 | Structured vs unstructured only | Semi-structured not covered; unverifiable without L-1.2 | UNVERIFIED |
| 3 | Three categories named, never filled; "practical limitations" vs lesson's "practical challenges" | Cannot answer "which category is X"; inconsistent term | HIGH |
| 3 | "AI drift — performance degradation!" | Symptom without cause (data or conditions change over time) | MEDIUM |
| 3 | "Makes unequal outcomes multiply" | Broken rhyme, overstatement | LOW |
| 3 | "Optimization! / When engagement defeats integrity!" | Should be engagement optimization | LOW |
| 3 | GANs tied to authorship/IP | IP concern applies to all generative AI | LOW |
| 4 | "Tell the model what you want to hear!" | Wrong goal for prompt specificity; conflicts with T3 | HIGH |
| 4 | "To produce the answers we have returned" | Agent inverted | MEDIUM |
| 4 | "Wrong return policy for a purchase? / False positive!" | Does not show what was wrongly accepted | MEDIUM |
| 4 | "Backpropagation corrects predictions" | Loose; backprop assigns error to weights | LOW |
| 4 | FP and TN only | FN/TP absent; unverifiable whether the lesson covers them | UNVERIFIED |
| 5 | "Give direction — define the goal!" | Source: describe desired style or reference a persona | MEDIUM |
| 5 | "Divide labor — break it down!" | Source: split into multiple chained steps | MEDIUM |
| 5 | "Error handling strengthens precision" | Error handling improves reliability, not precision | MEDIUM |
| 5 | "Specify format — output control!" | Correct but vague (no list/table/JSON) | LOW |
| 5 | "From initial question to information" | Filler | LOW |
| 6 | Input vs Additional Information vs "context" | Input Content is also called context; song gives "context" to Additional Information and the bridge | HIGH |
| 6 | "P — Persona — who you are!" | Persona is the model's role, not the user | MEDIUM |
| 6 | "Pre-warming establishes preparation" | Circular filler; term unverifiable | MEDIUM |
| 6 | "Positive, negative, neutral conditions" | Should be labels/classes | LOW |
| 6 | "Identify their classifications" | Filler | LOW |

Concrete 2-3 line fixes for every flag are in the per-track reports (Flagged Issues, Minor Notes and Exam Readiness).

---

## Exam Alignment (v1; secondary-source, not official)

| # | Concepts checked | Match to public course material | Scenario recognition | Highest-value exam fix |
|---|---|---|---|---|
| 1 | Learning types; regression/classification/clustering; narrow vs general AI; NLP/CV/robotics | Learning types and ML tasks correct; summarization wrong; weak/strong AI synonyms missing | 4/10 | Fix summarization; add scenario couplets per learning type ("Group the shoppers, no tags known? / Unsupervised — patterns shown!") |
| 2 | Data types; pre-training vs fine-tuning; real-time; capabilities and industries | Mostly correct; two misleading lines (E1, E2) | 4/10 | Scenario sort in final chorus ("Sales in a table? Structured! / Reviews and photos? Unstructured!") |
| 3 | Hallucination, drift, bias, adversarial; three limitation categories | Risks correct; categories (fundamental = training data, common sense, emotional sense; practical = bias, ethics, nuance; societal = reliance, bubbles, echo chambers, optimization vs integrity, privacy/security, IP) never mapped | 5/10 | Sung category sort ("Training limits — fundamental! / Bias, ethics — practical! / Bubbles, privacy — societal!") |
| 4 | Temperature; FP vs TN; prompt steps; model selection | Correct except the "want to hear" hook line and FP example | 6/10 | Replace the hook line; scenario FP ("Bot approves a return past ninety days? / False positive!") |
| 5 | Five principles (Phoenix & Taylor) | Names match; Give Direction and Divide Labor glosses partial | 4/10 | "Give direction — style or persona, set the role!" / "Divide labor — chain the steps, break it down!" plus one scenario per principle |
| 6 | PIIOA anatomy; task trio; verbosity/tone/context/constraints | Components match; context boundary blurred | 8/10 | "I — Input — content, the context you give!" / "A — Additional — constraints and background!" |

---

## Top Album-Wide Recommendations (v1, priority order; addressed by the v2 revision except where listed under Remaining Issues)

1. **Fix the four HIGH accuracy flags first** (T1 summarization, T3 category sort, T4 "want to hear", T6 context boundary). Each is one to four lines and each removes something an applied exam question could punish.
2. **Add scenario lines to every chorus or post-chorus, using T6 Verse 4 as the model.** One "situation? → term!" line per memorization target lifts album scenario recognition from about 5 to about 7-8 and is the single biggest exam-readiness gain.
3. **Put each target's distinguishing feature in a chorus, not just its name** (T2 structured vs unstructured, T3 categories, T5 environments, T6 verbosity/tone/context/constraints).
4. **Cut catalogue verses and break up back-to-back verse runs** (T2 V3+V4, T5 V2-V5, T6 V3+bridge; trim every V1 to 8 lines). Shorter songs mean more repetitions per study hour and fewer dead zones.
5. **Render with the applied styles** (key, vocal forward, distinct identity per lesson), then check term intelligibility on the densest lines before any lyric revision.
6. **Add the V6 compliance elements on all six:** `[Title:]`, `[Production Direction:]`, `[Vocal Direction:]`, `[End]`, canonical V6 section/event tags, and `[Call]` / `[Response]` notation where call-and-response is written.
7. **Separate the two five-item lists** with one line in T5's outro or T6's intro ("Principles guide how you prompt / Components build what you send"), and consider a further vocal-identity break (for example a female lead on one more track) if renders still blur together.
