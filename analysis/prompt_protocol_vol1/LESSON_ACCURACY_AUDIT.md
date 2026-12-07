# Lesson Accuracy Audit — The Prompt Protocol: Volume I (v2 lyrics)

**Audited:** the v2 lyrics in `songs/prompt_protocol_vol1/01..06` (every sung line, intro to outro).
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

## Coverage Table (v2 lyrics vs lesson key terms and lists)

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

## v3 Residuals (recorded in Step B; Step C re-audit confirms)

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
