# Lesson Accuracy Audit — The Prompt Protocol: Volume I (v2 lyrics, with v3 re-audit)

**Audited:** the v2 lyrics in `songs/prompt_protocol_vol1/01..06` (every sung line, intro to outro). The v3 lyrics (commit 2ca6875) are re-audited in [v3 Re-Audit](#v3-re-audit-step-c) at the end of this file, with a v3 coverage table that replaces the v2 one for current status.
**Against:** [D685_lesson_extract.md](D685_lesson_extract.md), the faithful extract of the six official WGU D685 lesson pages (L-1.1, L-1.2, L-1.3, L-2.1, L-3.1, L-4.1). It overrides the Quizlet-style secondary sources used in v1 and v2. The five-principle definitions are the one exception: the lesson text gives only the video titles, so those definitions come from the Taylor/Phoenix (Brightpool) course source quoted in the extract.

**Finding types:** WRONG (contradicts the lesson or a lesson example) · MISLEADING (true-ish but invites a wrong exam answer) · NON-LESSON (term or claim the lesson does not use) · OMITS (drops a lesson-tested distinction or key-term element) · FILLER (no lesson content; flagged in the v2 Remaining Issues).
**Severity:** HIGH = an exam question could directly punish a student who learned the line · MED = weakens a tested definition or list · LOW = wording, precision, or polish.

**Findings per track:** T1 18 · T2 13 · T3 14 · T4 13 · T5 11 · T6 18 · total 87 (HIGH 16, MED 35, LOW 36).

---

## Track 1 — The Artificial Mind (L-1.1)

| ID | Sev | Type | Lyric (v2, quoted) | Lesson evidence (quoted from extract) | Fix for v3 |
|---|---|---|---|---|---|
| T1-01 | LOW | MISLEADING | Intro: "Understand the human voice" | AI characteristics: "learning, problem-solving, decision-making, understanding language" | "Understand the words we use" (language, not voice/speech) |
| T1-02 | MED | OMITS | V1: "Machines performing human tasks" | AI: "machines and computer systems capable of performing tasks that typically require human intelligence" | "Tasks that need human intelligence" |
| T1-03 | MED | OMITS | V1: "Does one specific task just right" | Narrow AI: "designed and trained for a specific task or narrow set of tasks"; "lacks flexibility/adaptability" | "Built for specific tasks, can't adapt" |
| T1-04 | HIGH | OMITS | V1: "Human-level, not yet in sight" | General AI: "human-level intelligence; any intellectual task" (the practice question's distinguishing phrase) | "Human-level, any intellectual task" |
| T1-05 | MED | OMITS | Pre-Ch: "Machine learning underneath" | machine learning: "enables computers to improve their performance through experience without needing explicit programming" | "Machine learning: improve through experience / No explicit programming" |
| T1-06 | HIGH | OMITS | Chorus: "Unsupervised — find patterns unknown!"; Final: "Unsupervised — pattern exploration!" | Supervised: "LABELED data"; Unsupervised: "patterns/relationships in UNLABELED data" | Sing "unlabeled": "Unsupervised — unlabeled data!" (keep "Supervised — the labels show!") |
| T1-07 | MED | OMITS | Chorus: "Reinforcement — rewards and penalties! / Learning from actions and consequences!" | Reinforcement: "an AI AGENT learns by interacting with an ENVIRONMENT and receiving REWARDS OR PENALTIES" | "An agent acts in its environment" |
| T1-08 | MED | NON-LESSON / OMITS | V2: "Regression predicts numerical values / Classification assigns a class" | "Algorithms include techniques such as regression, classification, clustering, and deep learning"; algorithms: "defined methods or processes employed to train models, generate predictions, and execute tasks using data". The lesson never defines regression; the "algorithms" key term is never sung | Name them as algorithm techniques and sing the algorithms definition. Scenario lines must stay lesson-safe: clustering = "grouping similar items together"; classification = "assigns a label or category" (lesson wording for image classification). Regression has no lesson definition, so keep its line to naming it (or a plainly general "predicts a number" flagged as outside the lesson) |
| T1-09 | LOW | OMITS | V2: "Activation guides the flow" | "processes them using an ACTIVATION FUNCTION, and produces an output signal" | "An activation function sends it out" |
| T1-10 | LOW | OMITS | V2: "Deep learning stacks many layers" | Deep learning: "uses artificial neural networks to learn from large amounts of data" | "Deep learning: networks, huge amounts of data" |
| T1-11 | LOW | OMITS | V2: "Large language models learn from text" | LLMs: "trained on massive amounts of text data to understand and generate human-like language" | "LLMs train on massive text" |
| T1-12 | MED | OMITS | V3: "Computer vision interprets images / Robotics handles physical tasks" | CV → "facial recognition, object detection, image classification"; robotics → "manufacturing ... healthcare (surgery, delivering medications, physical therapy), space exploration"; robotics: "designing, constructing, and operating robots" | Add facial recognition; give robotics its three sub-applications |
| T1-13 | MED | MISLEADING | V3: "What's the picture? Classification states" | Image classification "assigns a label or category to an image" (distinct from ML classification and L-4.1 text classification) | Use the full term "image classification" |
| T1-14 | LOW | OMITS | Bridge: "[Response] Forecast what may come!" | Predictive modeling: "forecast future from historical data" | "Forecast from historical data!" |
| T1-15 | LOW | OMITS | Bridge: "[Response] Does evidence support the claim?" | Hypothesis testing: "whether a claim about a population is supported by sample data" | "Does sample data support the claim?" |
| T1-16 | HIGH | WRONG | Bridge: "[Call] Generative AI! [Response] Create new content from what it's learned!" and Final: "Generative AI — create!" listed with NLP, vision, robotics | "Applications of AI (four groups + AI tools): NLP, Computer vision, Robotics, Statistical analysis; AI tools". Generative AI is a model type (ML section), not an application group | Replace in the application list with "AI tools — software that assists AI tasks"; keep generative AI in the chorus model lines |
| T1-17 | HIGH | NON-LESSON | Final: "Statistical models — analyze!" | Group name is "statistical analysis: ... collecting, organizing, examining, and interpreting data to identify patterns and make predictions"; the bridge never names this parent group | "Statistical analysis — predict!"; tag the three bridge sub-items with "Statistical analysis" |
| T1-18 | MED | MISLEADING | Final: "Deep learning — neural computation!" as the fourth line after supervised/unsupervised/reinforcement | "Machine learning algorithms can be categorized into three main types: supervised, unsupervised, reinforcement"; deep learning is "a subset of machine learning" | Replace with "Three types of machine learning!" or "Deep learning — a subset of ML!" set apart from the three |

## Track 2 — Data Is the Fuel (L-1.2)

| ID | Sev | Type | Lyric (v2, quoted) | Lesson evidence | Fix for v3 |
|---|---|---|---|---|---|
| T2-01 | HIGH | WRONG | V1: "Bigger isn't always better / Clean and varied data trains it right" | "Large datasets often necessary, especially in computer vision and NLP, to achieve high accuracy" | "Large datasets raise accuracy / Most of all in vision and language" |
| T2-02 | MED | OMITS | V1: "Unstructured data, free-form content / Emails, audio, photos, phrases" | "Structured is easy for computers to process; unstructured (text, images, audio) requires specialized AI techniques"; unstructured: "text documents, images, videos, audio recordings, social media posts" | Replace "phrases" filler with "social posts"; add a line that unstructured needs specialized AI techniques |
| T2-03 | LOW | OMITS | V1: "A billion bytes, one gigabyte / A trillion bytes, one terabyte" | GB "approximately one billion bytes"; TB "approximately one trillion bytes"; byte: "a unit of digital information" | Keep; if room, "About a billion bytes" |
| T2-04 | LOW | FILLER | Pre-Ch: "From the data, meaning surges" | No lesson content (v2 Remaining Issue). Lesson: "Models can learn from raw data such as raw text or raw PIXEL VALUES" | "Raw text and raw pixel values" |
| T2-05 | MED | NON-LESSON | Chorus: "Without retraining from the start" | fine-tuning: "without retraining it from scratch" (exact key-term phrase) | "Without retraining from scratch" |
| T2-06 | LOW | OMITS | Chorus: "Fine-tune the weights!" | "adjusting a pre-trained AI model's parameters (weights and biases)" | "Fine-tune a pre-trained model!" |
| T2-07 | LOW | FILLER | V2: "Without starting from zero later" | No new content (v2 Remaining Issue). Lesson examples: "medical diagnosis, financial forecasting" | "For medical diagnosis or financial forecasting" |
| T2-08 | LOW | NON-LESSON | Post-Ch 2: "[Response] Initial training!" | Lesson: "train on a large dataset, then fine-tune on a smaller, more specific dataset"; "pre-trained" | "Pre-training on a large dataset!" |
| T2-09 | MED | OMITS | V3 capability list (eight bare verbs: "Summarize a document" … "Help developers debug routines") | Core capabilities also include "work automation (schedule meetings, manage tasks, prioritize)" and "AI assistants (agents that navigate applications, manipulate data, execute actions)"; software development = "autocomplete code, explain errors, optimize programs"; computer vision = objects, people, text "in images/video" (not "on a screen") | Turn into scenario lines; add work automation and AI assistants; "autocomplete code, explain errors" |
| T2-10 | LOW | NON-LESSON | Bridge: "Manufacturing — predictive maintenance!" | "manufacturing: optimize production, predict equipment failures, minimize downtime" | "Manufacturing — predict equipment failure!" |
| T2-11 | LOW | NON-LESSON | Bridge: "Healthcare — diagnostic data!" | "healthcare diagnostic imaging"; Table 1.1 Healthcare: "disease prediction, risk assessment, pandemic management" | "Healthcare — diagnostic imaging!" |
| T2-12 | LOW | MISLEADING | Bridge: "[Call] Fraud and credit scoring? [Response] Banking!" | Table 1.1 row: "Finance and banking (automated trading, fraud detection ...; credit scoring, loan decisions ...)". The call states the answer's own content | "Approve a loan, score the credit? / Finance and banking!" |
| T2-13 | MED | OMITS | (absent) | Real-time sources: "social media, news articles, SENSOR DATA (cameras, microphones, temperature sensors)"; Table 1.1 "Sales and marketing (lead scoring)", "Agriculture (drones/robots planting and harvesting)"; "cybersecurity detects ANOMALOUS BEHAVIOR" | Add sensor data to the real-time line; add sales/marketing or agriculture and cybersecurity calls if room |

## Track 3 — The Machine Can Be Wrong (L-1.3)

| ID | Sev | Type | Lyric (v2, quoted) | Lesson evidence | Fix for v3 |
|---|---|---|---|---|---|
| T3-01 | HIGH | OMITS | V1 and Pre-Ch: "Fundamental — data, sense, no feeling" (first heading absent) | FUNDAMENTAL heading 1 "Lack of True Intelligence: no independent reasoning, self-awareness, or consciousness; good at KNOWN UNKNOWNS ..., struggles with UNKNOWN UNKNOWNS"; common sense is a sub-point of it | Add "No true intelligence, no self-awareness / Known unknowns yes, unknown unknowns no" |
| T3-02 | MED | OMITS | Pre-Ch: "Fundamental — data, sense, no feeling" | FUNDAMENTAL heading 4 "Struggles with Open-Ended Problems: ... can assist hypothesis testing but struggles to formulate new hypotheses" | Add open-ended problems to the fundamental list and the sort |
| T3-03 | MED | OMITS | Pre-Ch: "Practical — bias, ethics, nuance"; V2: "People's motives, thoughts and fears / Can't be read so easily" | PRACTICAL heading 4 "Predicting Human Behavior: emotions, experiences, cognition hard to model" | Name it: "Predicting human behavior — hard to model" |
| T3-04 | LOW | NON-LESSON | Pre-Ch "Practical —", "Societal —"; Final: "Practical challenges! / Societal implications!" | "fundamental limitations of AI, practical limitations and challenges, and societal concerns and implications" | "Practical limits and challenges! / Societal concerns, implications!" |
| T3-05 | MED | MISLEADING | Final: "Responsible implementation!" as the fourth line of the category list | The lesson has three categories; goal: "AI should complement human intelligence, not replace it" | Drop the fourth category-shaped line or recast it clearly as the goal |
| T3-06 | MED | OMITS | V1: "Bound by data it was given / But there's knowledge it may lack" | "Limited by Training Data: cannot generalize beyond training data"; HALLUCINATIONS and AI DRIFT are described inside this sub-section; correction 2: teach them as consequences of being limited by training data | "Can't generalize past its training"; link hallucination and drift to training-data limits without assigning them a single category |
| T3-07 | MED | OMITS | Chorus: "Hallucination — fabricated information!" (also ~13-syllable crammed head) | hallucination: "an incorrect, misleading, nonsensical, or entirely fabricated output" | "Hallucination — false or made-up output!" |
| T3-08 | LOW | FILLER/PROSODY | Chorus: "Adversarial attacks — input manipulation!" | Content matches "deliberate attempts to deceive or manipulate AI systems by introducing carefully crafted perturbations to the input data"; line is crammed (v2 Remaining Issue) | "Adversarial — crafted input tricks!" |
| T3-09 | MED | WRONG (example) | Post-Ch: "[Call] Hidden text that tricks the model?" | Lesson example: "stickers on road signs fool autonomous vehicles" (subtle disturbances to input data) | "Stickers fool a car's sign reader?" |
| T3-10 | LOW | NON-LESSON | V3: "Privacy protects the person / Security protects the data" | Headings "Data Privacy Concerns" and "Security Concerns"; privacy "not a direct limitation of AI itself" | "Data privacy, security concerns" |
| T3-11 | LOW | NON-LESSON | V3: "Help improve system resiliency" | Lesson word: "lack of robustness" | "Help make the system robust" |
| T3-12 | MED | OMITS | Bridge: "Intellectual property! / Who owns what the generator makes?" | GANs: "a type of deep learning model that uses an adversarial training process to create new data"; Ethical Concerns: "GANs and questions of authorship, originality, intellectual property" | "GANs make new art — who's the author?" |
| T3-13 | MED | OMITS | Final sort (six calls; no adversarial attack, no human behavior, no open-ended problems) | Correction 2: "Adversarial attacks, privacy, ... = SOCIETAL"; "predicting human behavior = PRACTICAL"; "open-ended problems = FUNDAMENTAL" | Add "Stickers on a road sign? / Societal — security!" and one call each for the missing headings; trim elsewhere for length |
| T3-14 | LOW | OMITS | (absent) | Limited by Training Data text: "internet data can be unreliable/inaccurate/outdated; AI cannot easily tell reliable information from misinformation"; "lacks creativity to generate novel ideas" | Optional one line; low exam priority |

Note (not a finding): "Filter bubbles! When opposing views are blocked!" and "Echo chambers! When familiar views repeat!" split two terms the lesson treats together ("curated feeds limit diverse perspectives"). Both responses stay consistent with that, so they stay.

## Track 4 — Control the Output (L-2.1)

| ID | Sev | Type | Lyric (v2, quoted) | Lesson evidence | Fix for v3 |
|---|---|---|---|---|---|
| T4-01 | HIGH | WRONG (example) | V3: "[Call] Bot approves a return past ninety days? [Response] False positive!" | FP example: "chatbot mistakenly suggests a return policy for a DIFFERENT PRODUCT THE CUSTOMER DID NOT PURCHASE; seems relevant but is incorrect" | "Customer asks to return her blender / Bot quotes the policy for a phone she never bought?" → False positive |
| T4-02 | MED | MISLEADING | V3: "[Call] Correctly rejects a gift card return?" | TN example: "customer asks about returning a DIGITAL GIFT CARD; chatbot correctly responds that the return policy does not apply" | Mirror the FP on the same return desk, without the give-away word "correctly": "Asks to return a digital gift card / Bot says the policy doesn't apply?" → True negative |
| T4-03 | MED | MISLEADING | V3: "False positive! / An incorrect acceptance!"; Final: "False positive — incorrectly accepted!" | false positive: "occurs when the model incorrectly generates outputs that are not relevant or accurate to the input or task" | "False positive — seems to fit, but wrong!" |
| T4-04 | HIGH | OMITS | (chorus "Be specific! Make it clear!"; specificity never defined) | specificity: "the degree to which prompts are tailored to the individual user's needs, preferences, and current context" | Add "Specific — fit my needs, preferences, context" |
| T4-05 | HIGH | WRONG (order) | V2: "Give the model useful context" (as step 4) … "Check it for specificity" (after "Test the prompt") | Ten steps in order: "1 Identify ... 2 Clarify ... 3 Formulate ... 4 Specificity; 5 Consider the Scope; 6 Refine the Language; 7 Test ..." | Replace "Give the model useful context" with the specificity line; delete the later "Check it for specificity"; the final chorus already has the right order |
| T4-06 | MED | OMITS | V1: "Backprop traces wrong predictions" | BACKPROPAGATION: "neural networks adjust their internal parameters based on errors in predictions" | "Backpropagation adjusts from errors" |
| T4-07 | LOW | NON-LESSON | V1: "Finding patterns, predicting what's next" | LLMs "trained on massive text datasets (books, articles, social media posts, websites)" | "Books, articles, posts and websites" |
| T4-08 | LOW | OMITS | V1: "An interface connects the user" | interface: "the means by which users interact with and provide input to AI models to generate desired outputs" | Acceptable; tighten if room |
| T4-09 | LOW | OMITS | Chorus: "High temperature — more variable!" | temperature: "randomness or creativity"; higher → "more diverse, imaginative" | "High temperature — creative!" |
| T4-10 | MED | OMITS | Bridge: "Chat models for straightforward tasks / Reasoning models when problems run deep" | "choosing a model and reasoning level trades SPEED AND COST against DEPTH" | "Chat is fast and cheap / Reasoning trades speed for depth" |
| T4-11 | LOW | NON-LESSON | Bridge: "Not the truth of what is said" | Not stated in the lesson (true, but unsupported) | Cut to recover room |
| T4-12 | LOW | OMITS | (absent) | "Prompt Output Parameters (three): TEMPERATURE, FALSE POSITIVE, TRUE NEGATIVE" | One line naming the three output parameters |
| T4-13 | LOW | OMITS | V1: "Enter a prompt, receive an output" | prompt: "a user query, command, or input in an AI interface" | "A prompt — query, command or input" |

## Track 5 — The Five Principles (L-3.1)

| ID | Sev | Type | Lyric (v2, quoted) | Lesson / source evidence | Fix for v3 |
|---|---|---|---|---|---|
| T5-01 | HIGH | OMITS | V2: "Search tools need relevant keywords / Clarity and precision guide" | Search tools' five qualities: "CLARITY AND PRECISION, RELEVANCE, ACCURACY, EFFICIENCY, PERSONALIZATION" (only the first, and relevance by implication, are sung) | "Clarity, precision, relevance / Accuracy, efficiency, personalization" |
| T5-02 | MED | NON-LESSON | V3: "Fields and tables, SQL syntax too" | Databases: "consider DATABASE SCHEMA and QUERY SYNTAX"; SQL key term: "a specialized programming language used for managing and manipulating relational databases" never sung | "Schema and query syntax too"; one SQL definition line |
| T5-03 | MED | OMITS | V3: "Specify the retrieval criteria / Tell the system what to do" | Database roles: "communication bridges; improving data retrieval efficiency ...; ensuring data accuracy and consistency (validation checks; ERROR-HANDLING ...); facilitating user understanding and engagement" | Replace "Tell the system what to do" with the roles (efficiency, accuracy and consistency, error handling) |
| T5-04 | MED | MISLEADING | Bridge: "[Call] Same instructions across every study? [Response] Research — objectives and methodology!" | Research roles: "promoting consistency and reproducibility (standardized instructions, replication)" | Response "Research — consistency, reproducibility!" |
| T5-05 | LOW | OMITS | V3: "Inclusion and exclusion rules / Reproduce results every time" | "minimizing bias and subjectivity (clear INCLUSION AND EXCLUSION criteria)"; "promoting consistency and reproducibility"; "facilitating data collection" also missing | "Inclusion, exclusion criteria / Cut the bias, help replicate" |
| T5-06 | MED | FILLER (give-away) | Post-Ch: "[Call] Which draft is best? Test and score!" | Evaluate Quality = "identify errors and rate responses / test what drives performance" (Taylor/Phoenix). The call states the answer | "Two prompts — which one performs?" |
| T5-07 | LOW | OMITS | Chorus: "Provide examples — show it done, demonstrate!" | Provide Examples = "insert diverse test cases where the task was done correctly" | "Provide examples — diverse, done right!" |
| T5-08 | LOW | PROSODY | Chorus: "Give direction — style or persona, set the role!" (~13 syllables) | Give Direction = "describe the desired style in detail or reference a relevant persona" (content correct) | "Give direction — style or persona!" |
| T5-09 | LOW | OMITS | V1: "Reduce confusion and repetition" | LLM benefits: "streamlined communication (fewer repetitive/clarifying exchanges), contextual understanding, ethical and inclusive interactions" | Name "streamlined communication"; optional inclusive line |
| T5-10 | LOW | NON-LESSON | Outro: "Four environments!" | "Four contexts where prompts are used: LLMs, SEARCH TOOLS, DATABASES, RESEARCH" | "Four places prompts are used!" (avoid "context", a separate L-4.1 key term) |
| T5-11 | LOW | OMITS | (absent) | Lesson examples: "What's the situation in Phoenix?" → "latest COVID-19 statistics and guidelines in Phoenix, Arizona"; "best restaurants" → "top-rated Italian restaurants in downtown Chicago" | Optional: one search-tool scenario using a lesson example |

Non-accuracy v2 Remaining Issue carried to Step B: the final chorus repeats the intro chant instead of the principle scenarios.

## Track 6 — P-I-I-O-A (L-4.1)

| ID | Sev | Type | Lyric (v2, quoted) | Lesson evidence | Fix for v3 |
|---|---|---|---|---|---|
| T6-01 | HIGH | WRONG | Pre-Ch: "Input content is the context" | Input content: "the information provided by the user that the chatbot must process and analyze to generate a response"; "The lesson does NOT name input content 'context'" (correction 1) | "Input content is the data you give" |
| T6-02 | HIGH | WRONG | Chorus: "I — Input — content, the context you give!" (also crammed) | Same; correction 1 calls this a non-lesson equation | "I — Input — the content to process!" |
| T6-03 | HIGH | WRONG | V3: "[Response] That's input — the context!" | Same | "That's input content!" |
| T6-04 | HIGH | WRONG | Final: "I — Input — provide the context!" | Same | "I — Input — provide the content!" |
| T6-05 | HIGH | OMITS | Chorus/Final: "A — Additional information! / Constraints, boundaries, limitations!" | Additional information: "any supplementary context or background that can aid in understanding or refining the user's query"; "includes relevant PARAMETERS OR CONSTRAINTS" | "Background, context, and constraints!" |
| T6-06 | HIGH | WRONG | Final: "Context — what you give!" | context: "the surrounding information or circumstances that influence the meaning and interpretation of a user's query"; "user preferences, previous interactions, situational factors" | "Context — the circumstances!" |
| T6-07 | MED | MISLEADING | Final: "[Call] Model doesn't know your data? [Response] Give it context!" | The user's data to process is input content; context = circumstances, preferences, previous interactions | "Bot forgot what you said before? / Context!" (previous interactions) |
| T6-08 | MED | MISLEADING | V2: "Tell the model what surrounds the task" | This is the context definition ("surrounding information") applied to additional information (v2 Remaining Issue) | "Supplementary background and parameters" |
| T6-09 | LOW | MISLEADING | V2: "Input content supplies the evidence" | Input = information to "process and analyze"; "evidence" belongs to factual responses | "Input content supplies the material" (lesson: "the raw material") |
| T6-10 | MED | OMITS | V1: "Persona is the role assumed / The identity the model takes" | Lesson body: "the role or identity that the AI assumes"; key-term glossary: "a fictional character or user profile created to represent a specific demographic" | Keep the body definition as the anatomy answer; optionally one line noting the glossary sense so an exam item using it is recognizable |
| T6-11 | MED | OMITS | V4: "Text classification — categorize topics!" | text classification: "categorizing text ... into predefined classes or categories based on their content, themes, or characteristics" | "Text classification — predefined classes!" |
| T6-12 | MED | OMITS | V4: "Named entities — people, places, dates / Part-of-speech — the nouns and verbs" | Text extraction uses "NER and POS tagging"; NER: "persons, organizations, locations, dates"; POS: "assigning grammatical categories or tags to each word" | "Extraction uses NER — names, places, dates / POS tagging — nouns and verbs" |
| T6-13 | MED | MISLEADING | V4: "Sentiment — positive, negative, neutral / Labels for the tone of words" | Sentiment positive/negative/neutral is the lesson's TEXT CLASSIFICATION example; "tone" is a separate key term ("emotional or expressive quality") | Attach sentiment to classification: "Classify sentiment: positive, negative, neutral" |
| T6-14 | LOW | OMITS | V4: "Code summarization — explain the logic!" | summarizing code: "condensing a software program ... into a shorter, more digestible form while preserving its functionality and logic" | "Code summarization — condense, keep the logic!" |
| T6-15 | LOW | MISLEADING | Bridge: "Complex problems broken into steps" | Chain of Thought: "get AI to show its reasoning"; splitting a task into chained steps is Divide Labor (T5) | "Ask the model to show its reasoning" |
| T6-16 | MED | OMITS | Final: "Stay under a hundred words? / Constraints!" (only constraint type sung) | Constraints: "CHARACTER LIMITS, RESPONSE TIME FRAMES, AVAILABLE RESOURCES, limits on types of information ..., limits on tasks (financial transactions, medical diagnoses)" | Add one line listing time frames, resources, information and task limits |
| T6-17 | LOW | OMITS | Chorus: "O — Output — format too!" | output format: "the structure, layout, and presentation style of the results" | "O — Output — format, the layout!" |
| T6-18 | LOW | PROSODY | Chorus head "I — Input — content, the context you give!" (~13 syllables) | v2 Remaining Issue; resolved by T6-02 fix | See T6-02 |

---

## Coverage Table (v2 lyrics vs lesson key terms and lists; historical, see v3 table below)

COVERED = the lesson content is sung in lesson-consistent form (lyric quoted). PARTIAL = named or gestured at, with a tested element missing or mis-stated (finding ID given). MISSING = not sung. Five-principle definitions are graded against the Taylor/Phoenix source.

### L-1.1 (Track 1)

| Item | Status | Evidence / finding |
|---|---|---|
| AI (key term) and four characteristics | PARTIAL | "Learning, solving, making choices / Understanding what we ask"; definition T1-02 |
| Narrow AI / weak AI | PARTIAL | "Narrow AI, also called weak"; T1-03 |
| General AI / strong AI | PARTIAL | "Strong or general AI — hypothetical"; T1-04 |
| Algorithms (key term; regression, classification, clustering, deep learning) | PARTIAL | techniques named in V2; key term missing, T1-08 |
| Machine learning (key term) | MISSING | T1-05 |
| AI model (key term) | MISSING | no line; "a computer program designed to make predictions or decisions based on input data" |
| Three ML types | COVERED | chorus "Supervised … Unsupervised … Reinforcement" (but T1-18 muddies the count) |
| Supervised learning | COVERED | "Supervised — the labels show!"; "Emails tagged as spam or not?" |
| Unsupervised learning | PARTIAL | "Group the shoppers, no tags known?"; "unlabeled" never sung, T1-06; anomaly detection missing |
| Reinforcement learning | PARTIAL | "Reinforcement — rewards and penalties!"; agent/environment, T1-07 |
| Neural networks (neurons, layers, activation function, weights, training) | COVERED | "Neurons take an input signal … Training changes weighted connections"; T1-09 wording |
| Deep learning | PARTIAL | "Finds the features on its own"; T1-10 |
| Generative AI | COVERED | "Generative AI creates new content / From the patterns it internalized" |
| LLMs | PARTIAL | "Large language models learn from text"; T1-11 |
| Application group: NLP → chatbots, sentiment analysis, text summarization | COVERED | "NLP understands human language / Chatbots carry conversations / Sentiment analysis reads the tone / Summaries condense the information" |
| Application group: Computer vision → facial recognition, object detection, image classification | PARTIAL | object detection and image classification sung; facial recognition missing, T1-12/T1-13 |
| Application group: Robotics → manufacturing, healthcare, space exploration | PARTIAL | "Arm assembles parts on the line?" (manufacturing only), T1-12 |
| Application group: Statistical analysis → predictive modeling, hypothesis testing, data visualization | PARTIAL | three sub-items sung in bridge; group name wrong, T1-17; T1-14, T1-15 |
| AI tools (key term) | MISSING | T1-16 |
| NLP, chatbots, computer vision, robotics, statistical analysis (key terms) | PARTIAL | named; robotics/statistical analysis definitions missing |

### L-1.2 (Track 2)

| Item | Status | Evidence / finding |
|---|---|---|
| Data (key term) | PARTIAL | "Training builds the model / From the information it receives!" |
| Structured data | COVERED | "Structured data, rows and columns / Spreadsheets and databases" |
| Unstructured data | PARTIAL | "Emails, audio, photos, phrases"; T2-02 |
| No semi-structured data | COVERED (absent, correct) | no line mentions semi-structured |
| Byte, GB, TB | PARTIAL | "A billion bytes, one gigabyte / A trillion bytes, one terabyte"; byte T2-03 |
| Large datasets needed for accuracy | WRONG | T2-01 |
| Real-time processing / fraud detection / sensor data | PARTIAL | "Card swiped twice in different countries? Real-time fraud detection!"; sensor data T2-13 |
| Fine-tuning (key term, weights and biases, from scratch, large → smaller dataset) | PARTIAL | "Weights and biases are modified"; "Then use smaller, focused data"; T2-05, T2-06 |
| Core capabilities (10) | PARTIAL | 8 of 10 in V3; work automation and AI assistants missing, T2-09 |
| Industries (Table 1.1 + advancements) | PARTIAL | manufacturing, healthcare, retail, banking, education, transportation; sales/marketing, agriculture, cybersecurity missing, T2-13 |

### L-1.3 (Track 3)

| Item | Status | Evidence / finding |
|---|---|---|
| Three categories (names) | PARTIAL | "Fundamental limitations! / Practical challenges! / Societal implications!"; T3-04, T3-05 |
| Fundamental 1: Lack of True Intelligence (self-awareness, known/unknown unknowns, common sense) | PARTIAL | "Limited in common sense" only; T3-01 |
| Fundamental 2: Limited by Training Data | PARTIAL | "Bound by data it was given"; T3-06 |
| Fundamental 3: Lack of Emotional Capacity | COVERED | "Emotion read but never felt / Recognizing signs of feeling / Isn't empathy itself" |
| Fundamental 4: Open-Ended Problems | MISSING | T3-02 |
| Practical 1: Perpetuating Biases | COVERED | "Historical discrimination / Can be learned and reproduced"; "Turns down one group more than others?" |
| Practical 2: Language Nuances | COVERED | "Sarcasm, humor, subtle meaning / May be taken literally" |
| Practical 3: Ethical and Moral Reasoning | COVERED | "Ethical and moral reasoning / Cannot be left to code alone" |
| Practical 4: Predicting Human Behavior | PARTIAL | "People's motives, thoughts and fears"; T3-03 |
| Societal 1: Data Privacy | COVERED | "Patient records left exposed? Privacy and security!" |
| Societal 2: Security (adversarial attacks; adversarial training, input sanitization; encryption, anonymization, access controls; informed consent) | COVERED | V3 "Encryption and access controls … Anonymize … Require consent … Adversarial training, input sanitization"; example T3-09 |
| Societal 3: Ethical Concerns (engagement, GANs/IP) | PARTIAL | "Engagement optimization!"; "Intellectual property!"; GANs T3-12 |
| Societal 4: Decision-making (decision reliance, echo chambers, filter bubbles, optimization; remedies) | COVERED | bridge calls; "Digital literacy and critical thinking" |
| Societal 5: Human oversight and ethical guidelines | COVERED | "Loan denied and no one checks? Human oversight!" |
| Hallucination (key term) | PARTIAL | "Cites a case that never was?"; T3-07 |
| AI drift (key term) | COVERED | "AI drift — data shifts, performance degrades!" |
| Adversarial attack (key term) | COVERED | "Adversarial attacks — input manipulation!"; example T3-09 |
| GANs (key term) | MISSING | T3-12 |
| Complement, not replace | COVERED | "AI should complement, not replace / The judgment of the human mind!" |

### L-2.1 (Track 4)

| Item | Status | Evidence / finding |
|---|---|---|
| Backpropagation | PARTIAL | "Backprop traces wrong predictions"; T4-06 |
| Prompt (key term) | PARTIAL | T4-13 |
| Interface (key term) | PARTIAL | "An interface connects the user"; T4-08 |
| Interfaces: four forms (text, GUI, API, voice) | COVERED | "Text, graphical, voice or API" |
| Interfaces: four reasons (UX, input control, output interpretation, feedback loop) | COVERED | "Input control and user experience / Output interpretation too / Feedback loops allow corrections" |
| Chat vs reasoning models (speed and cost vs depth) | PARTIAL | "Quick FAQ answer? Chat model!"; T4-10 |
| Ten-step specific-prompt guide | PARTIAL | final chorus has the correct order ("Identify! Clarify! / Formulate and specify! / Consider scope! Refine the phrase! / Test … / Submit! Evaluate! / If it fails, then iterate!"); V2 misorders it, T4-05 |
| Specificity (key term) | MISSING | T4-04 |
| Temperature (key term, low/high) | COVERED | "Low temperature — predictable!"; "Policy wording, same each time?"; "Brainstorm slogans, wild and new?"; T4-09 wording |
| Three output parameters | MISSING | T4-12 |
| False positive (definition + lesson return-policy example) | PARTIAL | definition framing T4-03; example WRONG T4-01 |
| True negative (definition + digital gift card example) | PARTIAL | "A correct rejection!"; example T4-02 |
| Only FP and TN (no FN/TP) | COVERED (absent, correct) | no false negative or true positive line |

### L-3.1 (Track 5)

| Item | Status | Evidence / finding |
|---|---|---|
| Four prompting contexts (LLMs, search tools, databases, research) | COVERED | "A prompt can guide a language model / … search across the net / … query structured data / Or guide the research"; "LLM — tone! Search — keywords! / Database — schema! Research — method!" |
| LLM prompting (instructions/context, tone/style/content, benefits) | PARTIAL | "Give clear instructions, style and tone / Include the necessary context"; benefits T5-09 |
| Search tools: five qualities | PARTIAL | clarity and precision only; T5-01 |
| Database prompts: schema, query syntax, retrieval criteria | PARTIAL | "Databases need a defined schema"; "Specify the retrieval criteria"; T5-02 |
| Database roles (4) | MISSING | T5-03 |
| SQL (key term) | MISSING | T5-02 |
| Research roles (objectives, methods, data collection, consistency/reproducibility, inclusion/exclusion) | PARTIAL | "Research starts with clear objectives / Choose the methods"; "Inclusion and exclusion rules"; T5-04, T5-05 |
| Five principles (names) | COVERED | intro chant and "Direction! Format! Examples! / Quality! Divide labor!" |
| Give Direction (source def) | COVERED | "Give direction — style or persona, set the role!"; "Wrong tone, wrong voice?" |
| Specify Format | COVERED | "Specify format — list, table, JSON — control!"; "Needs a table, got a paragraph?" |
| Provide Examples | PARTIAL | "show it done, demonstrate!"; T5-07 |
| Evaluate Quality | PARTIAL | "test it and rate!"; scenario give-away T5-06 |
| Divide Labor | COVERED | "Divide labor — chain the steps, break it down!"; "Too big for one prompt?" |

### L-4.1 (Track 6)

| Item | Status | Evidence / finding |
|---|---|---|
| Five prompt parts (names, order) | COVERED | "P — Persona … I — Instructions … I — Input … O — Output … A — Additional information!" |
| Persona (body: role the AI assumes; glossary sense) | PARTIAL | "Persona is the role assumed / The identity the model takes"; glossary sense T6-10 |
| Instructions (intent, heart of the prompt) | COVERED | "Instructions are the heart of prompting / Define the task and clarify intent" |
| Input content | WRONG | equated with context, T6-01..T6-04 |
| Output format | PARTIAL | "Output format shapes presentation"; "Return a table of suspicious events!"; T6-17 |
| Additional information (supplementary context/background, parameters/constraints) | PARTIAL | "Constraints and background as a guide"; chorus drops context/background, T6-05, T6-08 |
| Verbosity | COVERED | "Verbosity is the level of detail"; "Too long, too short? Verbosity!" |
| Tone | COVERED | "Tone is style and attitude"; "Too stiff, too casual? Tone!" (T6-13 collision) |
| Factual responses | COVERED | "Factual responses rely on evidence / Accuracy must be pursued" |
| Text summarization / code summarization | PARTIAL | "Text summarization — condense the meaning!"; code T6-14 |
| Text extraction | COVERED | "Text extraction — retrieve specific details!"; "Pull every date from the contract? Extract!" |
| Text classification | PARTIAL | "Sort the tickets by topic? Classify!"; predefined classes T6-11; sentiment T6-13 |
| NER / POS (and their role in extraction) | PARTIAL | "Named entities — people, places, dates / Part-of-speech — the nouns and verbs"; T6-12 |
| Context (key term) | WRONG | T6-06, T6-07 |
| Pre-warming | COVERED | "Pre-warming: give the context first / Then you ask the question" |
| Chain of Thought | PARTIAL | T6-15 |
| Constraints (five types) | PARTIAL | "Stay under a hundred words? Constraints!"; T6-16 |

### Coverage roll-up

| Track | Items | COVERED | PARTIAL | MISSING | WRONG | Coverage % (COVERED + ½ PARTIAL) |
|---|---|---|---|---|---|---|
| T1 | 20 | 5 | 12 | 3 | 0 | 55% |
| T2 | 10 | 2 | 7 | 0 | 1 | 55% |
| T3 | 19 | 11 | 6 | 2 | 0 | 74% |
| T4 | 13 | 4 | 7 | 2 | 0 | 58% |
| T5 | 13 | 5 | 6 | 2 | 0 | 62% |
| T6 | 17 | 7 | 8 | 0 | 2 | 65% |
| Album | 92 | 34 | 46 | 9 | 3 | 62% |

WRONG and MISSING rows score 0. The two "absent, correct" rows (no semi-structured data, no FN/TP) count as COVERED. The T4 false-positive row is PARTIAL because its definition is half right, though its example is WRONG (T4-01).

Out-of-scope by design (no lyric needed): L-1.1 "The Impact of AI" section and the "AI evolves fast" note (no tested definition in the extract); L-2.1 generative-AI product list (chatbots, virtual assistants, translation, content creation), already sung in T1; L-3.1 structured-outputs and constraints videos (covered by Specify Format and T6 constraints).

---

## Priorities for Step B (exam-punishable first)

1. T6 input/context/additional-information boundary: T6-01..T6-08 (HIGH cluster from correction 1).
2. T4 lesson examples and order: T4-01 (FP example), T4-02 (TN mirror), T4-05 (ten-step order), T4-04 (specificity).
3. T1 group/term errors: T1-16 (generative AI is not an application group; AI tools missing), T1-17 ("statistical analysis"), T1-06 ("unlabeled"), T1-04 ("any intellectual task").
4. T2-01 (large datasets raise accuracy) and T5-01 (five search qualities).
5. T3 category completeness: T3-01 (true intelligence, known/unknown unknowns), T3-02, T3-03, T3-13, T3-12 (GANs).
6. MED/LOW wording to the exact lesson terms ("from scratch", "image classification", "query syntax", "predefined classes", "named entity recognition", "part-of-speech tagging", "practical limitations and challenges", "societal concerns and implications").

v3 residual check: Step B/C re-runs this audit on the v3 lyrics and lists any residual items in its own section here.

## v3 Residuals (recorded in Step B; confirmed by the Step C re-audit below)

These items are not lesson contradictions. Step C carries them into the v3 coverage table and critiques.

| Item | Status in v3 lyrics | Reason |
|---|---|---|
| Byte key term ("a unit of digital information") | MISSING | T2 sings sizes ("About a billion/trillion bytes") but not the definition; low exam weight, no line budget spent. |
| Unsupervised learning: anomaly detection | PARTIAL | T1 sings unlabeled data and grouping ("Group similar items, no labels? / Clustering — unsupervised!"); detecting anomalies is not sung. |
| GANs definition (deep learning, adversarial training process) | PARTIAL | T3 "GANs create a brand-new image?" covers only creating new data; the training process is not sung. |
| Persona glossary sense | PARTIAL | T6 sings the lesson body's sense ("the role the AI assumes"); the glossary's wording is not sung, to avoid teaching two personas. |
| Context: situational factors | COVERED in v3 | T6 bridge: "Preferences, previous interactions / And situational factors". |
| Hallucination key term | PARTIAL | T3 chorus "Hallucination — false or made-up output!" covers incorrect and fabricated; "misleading, nonsensical" not sung. |
| Regression scenario "Predict a number, like a price?" | FLAG: outside the lesson | True general ML knowledge; the lesson names regression only as a technique with no definition. Keep the flag in the v3 critique. |
| T4 interface forms (text, GUI, API, voice) | PARTIAL, no scenario | v2 Remaining Issue 7, still open; recorded in ALBUM_SUMMARY.md. |
| Education (advancements list), T3-14 internet-data reliability | MISSING | Not sung; low exam weight. |
| Database roles (four) | COVERED in v3 | T5 V3: "Prompts are communication bridges / Faster, more efficient retrieval / ... Keep it accurate and consistent / Help users understand and engage". |

---

## v3 Re-Audit (Step C)

**Audited:** the v3 lyrics in `songs/prompt_protocol_vol1/01..06` at commit 2ca6875, every sung line intro to outro (call and response text included), against [D685_lesson_extract.md](D685_lesson_extract.md) and its CORRECTIONS section. Same finding types and severities as above. Five-principle definitions are graded against the Taylor/Phoenix course-video source quoted in the extract.

**Result: zero lesson contradictions in the v3 lyrics.** No v3 line is WRONG or contradicts a lesson example. Each correction in the extract is honoured: input content is not called context (T6); the T3 sort follows the lesson headings, and hallucination and drift are tied to training-data limits without a single category; no semi-structured data (T2); only false positive and true negative, using the lesson's return-policy and digital-gift-card examples (T4); pre-warming is defined as giving background first (T6).

### v2 findings: status in v3

| Track | Findings | FIXED | Carried as residual | Carried IDs |
|---|---|---|---|---|
| T1 | 18 | 17 | 1 | T1-08 (regression scenario outside the lesson; flag) |
| T2 | 13 | 12 | 1 | T2-03 (byte definition) |
| T3 | 14 | 13 | 1 | T3-14 (internet-data reliability; optional) |
| T4 | 13 | 13 | 0 | |
| T5 | 11 | 11 | 0 | |
| T6 | 18 | 17 | 1 | T6-10 (persona glossary sense) |
| **Album** | **87** | **83** | **4** | All 16 HIGH findings FIXED |

### v3 residual items

None is a contradiction. Each is LOW severity: a non-lesson example or remedy that agrees with the lesson, a key-term element not sung, or an optional item.

| Track | Lyric (v3) | Type | Lesson evidence | Disposition |
|---|---|---|---|---|
| T1 | "Predict a number, like a price? / Regression!" | NON-LESSON (flag) | Lesson names regression only as a technique: "techniques such as regression, classification, clustering, and deep learning" | Keep, flagged. True general ML knowledge; no lesson definition to contradict. |
| T1 | "Emails tagged as spam or not?"; "Group the shoppers, no labels known?"; "Robot learns by trial and error?" | NON-LESSON example | Lesson examples: "images with identified objects or text with labeled entities"; "grouping similar items together"; "interacting with an environment and receiving rewards or penalties" | Keep. Each example agrees with the lesson definition it illustrates. |
| T1 | "Robotics designs and operates robots" | OMITS (LOW) | robotics: "designing, constructing, and operating robots" | Keep; final chorus "Robotics — build and operate!" carries "constructing". |
| T2 | "About a billion bytes, a gigabyte" (no byte definition) | OMITS (LOW) | byte: "a unit of digital information" | Out of scope (low exam weight); optional line in the T2 v3 critique. |
| T2 | "[Response] Retail — demand forecasting!" | OMITS (LOW) | Table 1.1 row "E-commerce and retail" | Keep; optional wording in the T2 v3 critique. |
| T3 | "AI drift — monitor it over time!" | NON-LESSON remedy | AI drift: "performance … deteriorates over time as the underlying data distribution changes" | Keep. The remedy follows from the definition; the lesson states no drift remedy. |
| T3 | "Hallucination — false or made-up output!" | OMITS (LOW) | hallucination: "an incorrect, misleading, nonsensical, or entirely fabricated output" | Keep; "misleading, nonsensical" not sung. |
| T3 | "GANs create a brand-new image?" | OMITS (LOW) | GANs: "a type of deep learning model that uses an adversarial training process to create new data" | Out of scope on purpose: "adversarial training" is also the lesson's adversarial-attack defense (sung in T3 V3); adding the GAN process to the same song invites a wrong answer on the defense question. |
| T4 | "Test the answer, evaluate / Refine the prompt and iterate!" | MISLEADING (LOW) | Steps 7 "Test the Prompt", 9 "Evaluate the Response", 10 "Iterate if Necessary" | Keep; V2 and the final chorus give the exact lesson order. Optional rewording in the T4 v3 critique. |
| T4 | "A quick FAQ answer? / Chat model!"; "Multi-step analysis? / Reasoning model!" | NON-LESSON example | "choosing a model and reasoning level trades SPEED AND COST against DEPTH" | Keep; agrees with the trade-off. |
| T5 | "SQL for relational databases" | OMITS (LOW) | SQL: "managing and manipulating relational databases … data retrieval, insertion, updating, and deletion" | Optional line in the T5 v3 critique. |
| T5 | Pre-chorus "Don't just ask and hope it's right …" | FILLER (LOW) | No lesson content | Optional replacement with the lesson's Phoenix example (T5 v3 critique). |
| T6 | "Persona: the role the AI assumes" (glossary sense not sung) | OMITS (LOW) | Glossary: "a fictional character or user profile created to represent a specific demographic" | Out of scope on purpose: the lesson body and the anatomy section use the AI's-role sense; singing both teaches two personas. |
| T6 | "Verbosity — length!" | OMITS (LOW) | verbosity: "the amount of detail or brevity" | Keep; V2 sings "Verbosity is the level of detail". |

Also not sung, low exam weight: unsupervised anomaly detection (T1), the advancements list beyond cybersecurity (education, scientific research, environmental science; T2), internet-data reliability (T3-14), the lesson's LLM example "latest COVID-19 statistics … in Phoenix, Arizona" (T5).

---

## Coverage Table (v3 lyrics)

COVERED = sung in lesson-consistent form (v3 lyric quoted). PARTIAL = sung with a key-term element missing; the reason it is left out is given. No item is MISSING or WRONG in v3. Coverage % = (COVERED + ½ PARTIAL) / items, the same formula as the v2 table.

### L-1.1 (Track 1)

| Item | Status | v3 lyric / reason |
|---|---|---|
| AI (key term) and four characteristics | COVERED | "Tasks that need human intelligence / Learning, solving, making choices / Understanding language too" |
| Narrow AI / weak AI | COVERED | "Narrow AI, also called weak / Built for specific tasks, can't adapt" |
| General AI / strong AI | COVERED | "Strong or general AI — hypothetical / Human-level, any intellectual task" |
| Algorithms (key term; regression, classification, clustering, deep learning) | COVERED | "Algorithms are defined methods / To train models, predict, and execute tasks / Regression, classification / Clustering and deep learning too" |
| Machine learning (key term) | COVERED | "Machine learning improves through experience / No explicit programming" |
| AI model (key term) | COVERED | "An AI model is a program / Predictions and decisions from input data" |
| Three ML types | COVERED | "Supervised — labeled data! / Unsupervised — unlabeled data! / Reinforcement — rewards and penalties! / Three types of machine learning!" |
| Supervised learning | COVERED | "Supervised — the labels show!"; "Emails tagged as spam or not?" |
| Unsupervised learning | PARTIAL | "Unsupervised — unlabeled data!"; "Group similar items, no labels? / Clustering — unsupervised!". Anomaly detection not sung (low exam weight; one optional call in the T1 v3 critique). |
| Reinforcement learning | COVERED | "Reinforcement — rewards and penalties! / An agent acts in its environment!" |
| Neural networks | COVERED | "Neurons take an input signal / An activation function sends it on / Training adjusts the weights between them" |
| Deep learning | COVERED | "Deep learning: networks, large amounts of data / Finds the features on its own" |
| Generative AI | COVERED | "Generative AI creates new content / From the patterns in existing data" |
| LLMs | COVERED | "LLMs train on massive text / Understand, generate human-like language" |
| NLP → chatbots, sentiment analysis, text summarization | COVERED | "NLP understands human language / Chatbots, sentiment analysis / Text summarization makes it concise / Main ideas from a longer text" |
| Computer vision → facial recognition, object detection, image classification | COVERED | "Computer vision: facial recognition / Object detection, image classification"; "Find each car and draw the box?"; "One label for the whole photo?" |
| Robotics → manufacturing, healthcare, space exploration | COVERED | "Robotics designs and operates robots / Manufacturing, healthcare, space exploration"; "Robot paints the parts of a car?" |
| Statistical analysis → predictive modeling, hypothesis testing, data visualization | COVERED | "Forecast from historical data? / Predictive modeling!"; "Does sample data support the claim? / Hypothesis testing!"; "Show the data in charts and maps? / Data visualization! / All three are statistical analysis!" |
| AI tools (key term) | COVERED | "Software that assists AI tasks? / AI tools!" |
| NLP, chatbots, computer vision, robotics, statistical analysis (key-term definitions) | PARTIAL | "NLP — understand our language! / Computer vision — interpret images! / Robotics — build and operate! / Statistical analysis — predict!". The chatbot definition ("engage in natural conversations …") and statistical analysis's "collecting, organizing, examining, and interpreting" are not sung; the group names and scenarios carry the tested distinction. |

### L-1.2 (Track 2)

| Item | Status | v3 lyric / reason |
|---|---|---|
| Data (key term) | COVERED | "The raw information that trains / And helps the model predict and decide!" |
| Structured data | COVERED | "Structured data, rows and columns / In databases and spreadsheets"; "Sales numbers in a table? / Structured!" |
| Unstructured data | COVERED | "Unstructured: text, images, audio / Videos and social media posts"; "Unstructured needs specialized techniques" |
| No semi-structured data | COVERED (absent, correct) | no line mentions it |
| Byte, GB, TB | PARTIAL | "About a billion bytes, a gigabyte / About a trillion bytes, a terabyte". Byte definition not sung (low exam weight). |
| Large datasets needed for accuracy | COVERED | "Large datasets raise accuracy / Most of all in vision and language" |
| Real-time processing, fraud detection, sensor data | COVERED | "Card swiped twice in different countries? / Real-time fraud detection!"; "Cameras, mics, temperature sensors? / Real-time sensor data!" |
| Fine-tuning (key term) | COVERED | "Fine-tune a pre-trained model! / Adjust its weights and biases! / Without retraining from scratch"; "Train first on a large dataset / Then fine-tune on smaller, specific data" |
| Core capabilities (10) | COVERED | V3: "Shrink the report — document summarization … Agents that act in your apps — AI assistants" (all ten) |
| Table 1.1 industries (7) | COVERED | Bridge: manufacturing, healthcare, finance and banking, retail, sales and marketing, agriculture, transportation and logistics |
| Advancements list | PARTIAL | "Strange log-ins, anomalous behavior? / Cybersecurity!". Education, scientific research and environmental science not sung (no key term; low exam weight). |

(The v2 "Industries (Table 1.1 + advancements)" row is split into two rows here; the v2 figure stays 55% under either split.)

### L-1.3 (Track 3)

| Item | Status | v3 lyric / reason |
|---|---|---|
| Three categories (exact names) | COVERED | "Fundamental limitations / Practical limitations and challenges / Societal concerns and implications" |
| Fundamental 1: Lack of True Intelligence | COVERED | "No true intelligence, no self-awareness / Known unknowns, yes — unknown unknowns, no / Lacks the common sense for context" |
| Fundamental 2: Limited by Training Data | COVERED | "Can't generalize past its training data / Hallucination and drift can follow" |
| Fundamental 3: Lack of Emotional Capacity | COVERED | "Reads emotion, never feels it"; "No feelings, no new hypotheses? / Fundamental!" |
| Fundamental 4: Open-Ended Problems | COVERED | "Struggles with open-ended problems" |
| Practical 1: Perpetuating Biases | COVERED | "Biased data from the past / Is perpetuated and amplified"; "Turns down one group more than others? / Bias!" |
| Practical 2: Language Nuances | COVERED | "Sarcasm, humor, figurative language / Taken too literally" |
| Practical 3: Ethical and Moral Reasoning | COVERED | "Lacks ethical and moral reasoning" |
| Practical 4: Predicting Human Behavior | COVERED | "Predicting human behavior / Emotions, cognition — hard to model" |
| Societal 1: Data Privacy | COVERED | "Data privacy, security concerns"; "Stickers on a road sign? Privacy? / Societal!" |
| Societal 2: Security (attacks, defenses, data protection, consent) | COVERED | "Encrypt it, anonymize it / Access controls and informed consent / Against attacks: adversarial training / And input sanitization"; "Stickers fool a car's sign reader?" |
| Societal 3: Ethical Concerns | COVERED | "GANs create a brand-new image? / Authorship, intellectual property!"; "Engagement optimization!" |
| Societal 4: Decision-making and critical thinking | COVERED | "Decision reliance! … Filter bubbles! … Echo chambers! …"; "Digital literacy and diverse teams" |
| Societal 5: Human oversight and ethical guidelines | COVERED | "Human oversight and ethical guidelines"; "Loan denied and no one checks? / Human oversight!" |
| Hallucination (key term) | PARTIAL | "Hallucination — false or made-up output!"; "Cites a case that never was?". "Misleading, nonsensical" not sung (line budget; incorrect and fabricated are the tested core). |
| AI drift (key term) | COVERED | "AI drift — data shifts, performance degrades!"; "Worked last year, now it's slipping?" |
| Adversarial attack (key term) | COVERED | "Adversarial — crafted input tricks!"; "Stickers fool a car's sign reader?" |
| GANs (key term) | PARTIAL | "GANs create a brand-new image?". The "adversarial training process" is left out on purpose (collides with the adversarial-training defense). |
| Complement, not replace | COVERED | "AI should complement, not replace / The judgment of the human mind!" |

### L-2.1 (Track 4)

| Item | Status | v3 lyric / reason |
|---|---|---|
| Backpropagation | COVERED | "Backpropagation adjusts parameters / Based on errors in predictions" |
| Prompt (key term) | COVERED | "A prompt: a query, command or input" |
| Interface (key term) | COVERED | "An interface is how we interact" |
| Interfaces: four forms | COVERED | "Text, graphical, voice or API" (no scenario; see T4 v3 critique) |
| Interfaces: four reasons | COVERED | "Input control and user experience / Output interpretation too / Feedback loops allow corrections / Improving models over time" |
| Chat vs reasoning models | COVERED | "Chat is faster and it costs less / Reasoning trades speed and cost for depth" |
| Ten-step specific-prompt guide (order) | COVERED | V2 "Identify the topic first … Iterate if necessary / Ten steps to a specific prompt"; final chorus "Identify! Clarify! / Formulate and specify! / Consider scope! Refine the language! / Test the prompt, and then submit! / Evaluate! Iterate!" |
| Specificity (key term) | COVERED | "Tailored to your needs, preferences / And current context — that's specificity!" |
| Temperature | COVERED | "Low temperature — predictable! / High temperature — creative!"; "Temperature sets randomness" |
| Three output parameters | COVERED | "Three output parameters? / Temperature, false positive, true negative!" |
| False positive (definition + lesson example) | COVERED | "Seems relevant, but it's wrong!"; "She asks to return her blender / Bot cites the rules for a phone she never bought?" |
| True negative (definition + lesson example) | COVERED | "Correctly spots what doesn't qualify!"; "She asks to return a digital gift card / Bot says the policy doesn't apply?" |
| Only FP and TN | COVERED (absent, correct) | no false negative or true positive line |

### L-3.1 (Track 5)

| Item | Status | v3 lyric / reason |
|---|---|---|
| Four prompting contexts | COVERED | "A prompt can guide a language model / A prompt can search across the net / A prompt can query a database / Or steer the research"; "Four places where prompts are used!" |
| LLM prompting (instructions, tone/style, benefits) | COVERED | "Clear instructions, tone and style / Streamlined communication / Contextual understanding / Ethical, inclusive interaction" |
| Search tools: five qualities | COVERED | "Clarity and precision / Relevance, accuracy / Efficiency, personalization / Five qualities a search prompt needs" |
| Database prompts: schema, query syntax, criteria | COVERED | "Databases: schema and query syntax"; "Precise criteria, like a price range"; "Customers who ordered last month?" |
| Database roles (4) | COVERED | "Prompts are communication bridges / Faster, more efficient retrieval / … Validation checks, error handling / Keep it accurate and consistent / Help users understand and engage" |
| SQL (key term) | PARTIAL | "SQL for relational databases". Retrieval/insertion/updating/deletion not sung (one optional line in the T5 v3 critique). |
| Research roles | COVERED | "Research: objectives and methods first / Guide the data you collect / Standard instructions, reproducible / Inclusion, exclusion criteria / Cut the bias and subjectivity" |
| Five principles (names) | COVERED | "Give direction! / Specify format! / Provide examples! / Evaluate quality! / Divide labor!" |
| Give Direction (source) | COVERED | "Give direction — style or persona!"; "Answer sounds too stiff and plain?" |
| Specify Format (source) | COVERED | "Specify format — list, table, JSON!"; "Needs a table, got a paragraph?" |
| Provide Examples (source) | COVERED | "Provide examples — diverse, done right!"; "Keeps on guessing what you mean?" |
| Evaluate Quality (source) | COVERED | "Evaluate quality — rate and test!"; "Two prompts — which one performs better?" |
| Divide Labor (source) | COVERED | "Divide labor — chain the steps!"; "Task too big for just one prompt?" |

### L-4.1 (Track 6)

| Item | Status | v3 lyric / reason |
|---|---|---|
| Five prompt parts (names, order) | COVERED | "P — Persona — the model's role! / I — Instructions — what to do! / I — Input — the content to process! / O — Output — format, structure too! / A — Additional information!" |
| Persona | PARTIAL | "Persona: the role the AI assumes / The identity the model takes / A nurse, a tutor, a support rep". Glossary sense left out on purpose (two definitions would teach two personas; the anatomy items use the AI's-role sense). |
| Instructions | COVERED | "Instructions are the heart of the prompt / The user's intent, the core purpose / Not 'Tell me about cars' — be clear" |
| Input content | COVERED | "Input content is the data you give / The raw material to process"; "Here are the logs from the last three days! / That's input content!" |
| Output format | COVERED | "O — Output — format, structure too!"; "Output format shapes presentation"; "Return a table of suspicious events!" |
| Additional information | COVERED | "Additional information: background / Parameters and constraints"; "Supplementary background and parameters / Location, units, gluten-free"; "Background, context, and constraints!" |
| Verbosity | COVERED | "Verbosity is the level of detail"; "Answer's way too long or too short? / Verbosity!" |
| Tone | COVERED | "Tone is the emotional quality"; "Legal advice bot sounds too casual? / Tone!" |
| Factual responses | COVERED | "Factual responses rely on evidence / Accurate, objective, verified" |
| Text summarization / code summarization | COVERED | "Text summarization — keep the main ideas! / Code summarization — keep the logic!"; "Shrink the report to three bullet points? / Summarize!" |
| Text extraction | COVERED | "Text extraction — pull specific details!"; "Pull the author names from the papers? / Extract!" |
| Text classification | COVERED | "Text classification — predefined classes!"; "Classify the sentiment of a review / Positive, negative, or neutral / Route the ticket: billing or tech"; "Billing, technical, or product? / Classify!" |
| NER / POS (role in extraction) | COVERED | "Named entity recognition — names, places, dates / Part-of-speech tagging — nouns and verbs / Both are tools for text extraction" |
| Context (key term) | COVERED | "Context: the surrounding circumstances / Preferences, previous interactions / And situational factors"; "Bot forgot what you said before? / Context!" |
| Pre-warming | COVERED | "Pre-warming: give the background first / Then ask the question you need" |
| Chain of Thought | COVERED | "Chain of thought: ask it to show its reasoning" |
| Constraints (five types) | COVERED | "Constraints: character limits, response times / Limits on resources, information, tasks"; "Under a hundred characters? / Constraints!" |

### Coverage roll-up (v3)

| Track | Items | COVERED | PARTIAL | MISSING | WRONG | Coverage % v3 | Coverage % v2 |
|---|---|---|---|---|---|---|---|
| T1 | 20 | 18 | 2 | 0 | 0 | 95% | 55% |
| T2 | 11 | 9 | 2 | 0 | 0 | 91% | 55% |
| T3 | 19 | 17 | 2 | 0 | 0 | 95% | 74% |
| T4 | 13 | 13 | 0 | 0 | 0 | 100% | 58% |
| T5 | 13 | 12 | 1 | 0 | 0 | 96% | 62% |
| T6 | 17 | 16 | 1 | 0 | 0 | 97% | 65% |
| **Album** | **93** | **85** | **8** | **0** | **0** | **96%** | **62%** |

### Lesson lists named in the task brief

| Lesson list | v3 status | Where |
|---|---|---|
| AI application groups and sub-applications (NLP, computer vision, robotics, statistical analysis, AI tools) | COVERED | T1 V3, bridge, final chorus |
| Three limitation categories with sub-items (lesson headings) | COVERED | T3 pre-chorus, V1-V3, bridge, final-chorus sort |
| Interfaces: four reasons and four forms | COVERED | T4 V1, pre-chorus |
| Ten-step specific-prompt guide | COVERED | T4 V2, final chorus |
| FP/TN lesson examples | COVERED | T4 V3 |
| Four prompting contexts | COVERED | T5 V1, bridge, outro |
| Search tools' five qualities | COVERED | T5 V2 |
| Database and research roles | COVERED | T5 V3, bridge |
| Five prompt parts | COVERED | T6 throughout |
| Verbosity / tone / factual responses | COVERED | T6 V2, final chorus |
| Summarization / extraction / classification | COVERED | T6 V4, final chorus |
| NER / POS | COVERED | T6 V4 |
| Context | COVERED | T6 bridge, final chorus |
| Constraints | COVERED | T6 bridge, final chorus |

Every list in the brief is COVERED. The eight PARTIAL rows are key terms with an element left out; each row gives the reason.

### Out of scope (no lyric needed), with reasons

| Item | Reason |
|---|---|
| L-1.1 "The Impact of AI" section; "AI evolves fast" note | No tested definition or list in the extract. |
| L-1.2 pattern-recognition and problem-solving examples (environmental conservation, finance advice chatbots); advancements beyond cybersecurity | No key term; Table 1.1 industries and the ten capabilities carry the tested content. |
| L-1.3 internet-data reliability (T3-14); hallucination "misleading, nonsensical" | Line budget; the tested core (fabricated output, training-data limits) is sung. |
| L-1.3 GAN "adversarial training process" | Deliberately omitted to avoid confusion with the adversarial-training defense against adversarial attacks. |
| L-2.1 generative-AI product list (chatbots, virtual assistants, translation, content creation) | Already sung in T1 (chatbots, generative AI). |
| L-3.1 structured-outputs and constraints videos | Covered by Specify Format ("list, table, JSON") and T6 constraints. |
| L-3.1 five-principle definitions from lesson text | The lesson text has none; graded against the Taylor/Phoenix course-video source. |
| L-4.1 persona glossary sense | Deliberately omitted; the lesson body and anatomy items use the AI's-role sense. |
| Byte definition, SQL operations, chatbot and statistical-analysis glossary wording, unsupervised anomaly detection | Low exam weight; optional lines are offered in the v3 critiques. |
