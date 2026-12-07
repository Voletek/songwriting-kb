# D685 Lesson Extract (official WGU lesson text, pasted by the student)

This is a condensed but faithful extract of the six official D685 lesson pages (L-1.1, L-1.2, L-1.3, L-2.1, L-3.1, L-4.1). Key-term definitions are VERBATIM. Section outlines preserve the lesson's own headings and grouping. Ungraded practice questions were omitted. This file is the AUTHORITATIVE source for accuracy; it overrides earlier secondary sources (Quizlet notes) wherever they differ.

---

## L-1.1 Exploring AI

Section structure: Exploring AI (narrow vs general) → Machine Learning, AI Models, and Generative AI → Applications of AI → The Impact of AI.

- AI characteristics: learning, problem-solving, decision-making, understanding language.
- Narrow AI = also known as WEAK AI; specific tasks (playing chess, recognizing images); lacks flexibility/adaptability. General AI = also called STRONG AI; hypothetical future; human-level intelligence; any intellectual task.
- Algorithms include techniques such as regression, classification, clustering, and deep learning. ML algorithm types: supervised, unsupervised, reinforcement.
- Supervised: trained on LABELED data (images with identified objects, text with labeled entities). Unsupervised: patterns/relationships in UNLABELED data (grouping similar items together, detecting anomalies). Reinforcement: an AI AGENT learns by interacting with an ENVIRONMENT and receiving REWARDS OR PENALTIES based on its actions (sequential decisions).
- Neural networks: interconnected nodes/neurons in layers; each neuron receives input signals, processes them with an ACTIVATION FUNCTION, produces an output; learn by adjusting connections called WEIGHTS; through TRAINING can do classification, regression, pattern recognition. Used in image and speech recognition, NLP, autonomous vehicles.
- Deep learning: subset of ML using artificial neural networks on large amounts of data; automatically learns features and patterns; image recognition, NLP, speech recognition.
- Generative AI: creates new content (images, text, audio) from patterns in existing data.
- LLMs: trained on massive text data (books, articles, websites); translation, question answering, text generation.
- Applications of AI (four groups + AI tools):
  - NLP → chatbots, sentiment analysis, text summarization. Text summarization = "the process by which an AI system generates a concise summary of a longer text, helping people quickly grasp its main ideas."
  - Computer vision → facial recognition, object detection, image classification. Object detection = "locates and identifies specific objects within an image, such as cars, people, or animals." Image classification = "assigns a label or category to an image based on its content, indicating whether it depicts a landscape, a portrait, or a still life."
  - Robotics → manufacturing (assembling products, painting car parts), healthcare (surgery, delivering medications, physical therapy), space exploration.
  - Statistical analysis → predictive modeling (forecast future from historical data), hypothesis testing (whether a claim about a population is supported by sample data), data visualization (charts, graphs, maps).
  - AI tools: software programs designed to assist users in performing AI-related tasks.
- Note: AI evolves fast; verify current functionality before relying on a tool.

Key terms (verbatim):
- artificial intelligence (AI): the study of creating machines and computer systems capable of performing tasks that typically require human intelligence
- narrow AI: artificial intelligence that is designed and trained for a specific task or narrow set of tasks
- general AI: a hypothetical future AI system that would possess human-level intelligence
- algorithms: defined methods or processes employed to train models, generate predictions, and execute tasks using data
- machine learning: a branch of AI that enables computers to improve their performance through experience without needing explicit programming
- AI model: a computer program designed to make predictions or decisions based on input data
- supervised learning: a technique where a model is trained using data that includes labeled examples, such as images with tagged objects or text with marked entities
- unsupervised learning: a type of machine learning where the model is trained on unlabeled data without explicit guidance or supervision
- reinforcement learning: a type of machine learning where an AI agent learns through interactions with an environment, garnering rewards or penalties contingent on its actions
- neural networks: computational models inspired by the structure and function of the human brain's neural networks that learn from data called training to recognize patterns, make predictions, and perform tasks such as classification, regression, and pattern recognition
- deep learning: a powerful subset of machine learning that uses artificial neural networks to learn from large amounts of data
- generative AI: AI systems that can create new content
- large language models (LLMs): a type of machine learning model that is trained on massive amounts of text data to understand and generate human-like language
- natural language processing (NLP): the field of AI concentrated on enabling computers to understand and engage with human language, mirroring the intricacies of human communication
- chatbots: AI programs designed to engage in natural conversations with people, providing information, answering questions, and even offering emotional support
- computer vision: a field of artificial intelligence that enables computers to interpret and analyze visual information from the real world, such as images and videos
- robotics: the field of AI that focuses on designing, constructing, and operating robots
- statistical analysis: a technique employed in AI that involves collecting, organizing, examining, and interpreting data to identify patterns and make predictions
- AI tools: software programs designed to assist users in performing AI-related tasks

---

## L-1.2 Data and Core AI Capabilities

- Data = raw material; forms: text, images, audio, video. STRUCTURED (organized in databases) vs UNSTRUCTURED (free form). Structured is easy for computers to process; unstructured (text, images, audio) requires specialized AI techniques. Models can learn from raw data such as raw text or raw PIXEL VALUES. NO mention of semi-structured data.
- Dataset sizes: gigabytes to terabytes or larger. GB ≈ one billion bytes; TB ≈ one trillion bytes. Large datasets often necessary, especially in computer vision and NLP, to achieve high accuracy.
- Real-time data processing from social media, news articles, SENSOR DATA (cameras, microphones, temperature sensors); applications from customer-service chatbots to self-driving vehicles. Real-time example: FRAUD DETECTION in financial transactions (flag suspicious patterns instantly).
- Fine-tuning: adjust parameters (weights and biases) of a pre-existing neural network model to fit a new set of examples / specific task, WITHOUT RETRAINING FROM SCRATCH; train on a large dataset, then fine-tune on a smaller, more specific dataset (e.g., medical diagnosis, financial forecasting).
- Pattern recognition (facial recognition, speech recognition, NLP), problem-solving in context (healthcare diagnostic imaging; manufacturing: optimize production, predict equipment failures, minimize downtime), environmental conservation (trends, climate research, predicting natural disasters, wildlife tracking), finance (market analysis, chatbots offering personalized financial advice).
- Core capabilities list: document summarization; language processing (rephrasing/rewriting in different styles while preserving meaning); recommendation systems; work automation (schedule meetings, manage tasks, prioritize); computer vision (identify objects, people, text in images/video); data analysis; audio processing (transcribe, identify speakers, remove noise, generate speech); software development (autocomplete code, explain errors, optimize programs); creative generation; AI assistants (agents that navigate applications, manipulate data, execute actions).
- Table 1.1 industries: Manufacturing and automation (robots; efficiency, fewer manual labor jobs); Healthcare (disease prediction, risk assessment, pandemic management; may impact radiologists); E-commerce and retail (personalized recommendations, smart search, demand forecasting, inventory/staffing, chatbots); Sales and marketing (predictive marketing via data mining; lead scoring, targeted outreach); Finance and banking (automated trading, fraud detection, customer support; credit scoring, loan decisions, risk management); Transportation and logistics (self-driving navigation; route and fleet optimization); Agriculture (drones/robots planting and harvesting).
- Advancements: autonomous vehicles update models from real driving; cybersecurity detects ANOMALOUS BEHAVIOR; logistics route optimization (traffic, weather, deadlines); education personalized learning + AI language partners; scientific research (astronomy: exoplanets, gravitational waves; materials science simulations); environmental science (drones monitor wildlife, satellite imagery tracks deforestation).
- AI excels at automating repetitive tasks, analyzing large datasets, optimizing complex systems.

Key terms (verbatim):
- byte: a unit of digital information
- data: the raw information that is used to train machine learning models or to make predictions and decisions
- fine-tuning: process of adjusting a pre-trained AI model's parameters to improve its performance on a specific task or dataset without retraining it from scratch
- gigabyte (GB): a unit of digital information equal to approximately one billion bytes
- structured data: data that is organized in a well-defined format and is typically stored in databases or spreadsheets
- terabyte (TB): a unit of digital information equal to approximately one trillion bytes
- unstructured data: includes text documents, images, videos, audio recordings, social media posts, and other types of data that do not fit neatly into a structured format

---

## L-1.3 Fundamental Limitations of AI

"The limits of AI can be organized into three categories: fundamental limitations of AI, practical limitations and challenges, and societal concerns and implications." Goal: AI should complement human intelligence, not replace it; avoid overreliance.

THE LESSON'S OWN GROUPING (use exactly this for the category sort):

FUNDAMENTAL LIMITATIONS (section headings):
1. Lack of True Intelligence: no independent reasoning, self-awareness, or consciousness; good at KNOWN UNKNOWNS (gaps humans are aware of), struggles with UNKNOWN UNKNOWNS (hidden areas no one realizes exist); answers questions rather than discovering; LACK OF COMMON SENSE (struggles with context, nuances, intent; e.g., autonomous driving, natural language understanding).
2. Limited by Training Data: cannot generalize beyond training data; new/unusual situations fail; need diverse, representative data. NOTE: this sub-section's text also says "AI systems face many practical limitations": internet data can be unreliable/inaccurate/outdated; AI cannot easily tell reliable information from misinformation; stereotypes/biases → perpetuate racism, sexism; language imprecision; HALLUCINATIONS (nonsensical or unrealistic content that does not align with the given data); AI DRIFT (performance becomes less accurate over time vs when first trained). Also: lacks creativity to generate novel ideas beyond training data.
3. Lack of Emotional Capacity: can recognize emotional cues and simulate responses but does not feel emotions; AI artwork lacks emotional nuance.
4. Struggles with Open-Ended Problems: ill-structured problems needing creativity; can assist hypothesis testing but struggles to formulate new hypotheses; human scientists needed.

PRACTICAL LIMITATIONS AND CHALLENGES (section headings):
1. Perpetuating Biases: biased training data → perpetuate and amplify; examples: bank loan model trained on historical lending discrimination; medical diagnosis trained mostly on wealthy communities misses underserved populations.
2. Understanding Language Nuances: sarcasm, humor, figurative language taken too literally; emotional cues (tone of voice, facial expressions, sentiment); affects sentiment analysis and emotion detection.
3. Lacks Ethical and Moral Reasoning: no inherent ethics beyond what it is trained on; need ethical guidelines and human oversight; consumer privacy and surveillance concerns.
4. Predicting Human Behavior: emotions, experiences, cognition hard to model (e.g., mental-health treatment response); privacy/autonomy concerns; need diverse development teams (e.g., predictive hiring).

SOCIETAL CONCERNS AND IMPLICATIONS (section headings):
1. Data Privacy Concerns ("not a direct limitation of AI itself"): secure training data; lack of robustness; facial recognition privacy risks.
2. Security Concerns: ADVERSARIAL ATTACKS (subtle disturbances to input data; e.g., stickers on road signs fool autonomous vehicles); defenses = ADVERSARIAL TRAINING and INPUT SANITIZATION; data protection = ENCRYPTION, ANONYMIZATION, ACCESS CONTROLS; transparent communication and INFORMED CONSENT.
3. Ethical Concerns: social media engagement vs healthy discourse; healthcare cost-effectiveness vs patient well-being; recommendation systems reinforcing consumerism; predictive policing bias; GANs and questions of authorship, originality, intellectual property.
4. Impact on Human Decision-Making and Critical Thinking: DECISION RELIANCE (overreliance erodes independent judgment); ECHO CHAMBERS and FILTER BUBBLES (curated feeds limit diverse perspectives); OPTIMIZATION algorithms maximizing engagement or profitability over deliberation/ethics; remedies = digital literacy, cognitive resilience, interdisciplinary dialogue, diverse teams.
5. Need for Human Oversight and Ethical Guidelines: oversight in personalized learning, credit scoring, criminal justice risk tools, autonomous-vehicle job displacement; guidelines on privacy protection, algorithmic transparency, human well-being.

Key terms (verbatim):
- hallucination: an incorrect, misleading, nonsensical, or entirely fabricated output generated by an AI model
- adversarial attack: deliberate attempts to deceive or manipulate AI systems by introducing carefully crafted perturbations to the input data
- AI drift: the phenomenon where the performance of an AI model deteriorates over time as the underlying data distribution changes
- generative adversarial networks (GANs): a type of deep learning model that uses an adversarial training process to create new data

---

## L-2.1 Exploring Chatbot Prompt Basics

- LLMs trained on massive text datasets (books, articles, social media posts, websites); use neural networks; BACKPROPAGATION = neural networks adjust their internal parameters based on errors in predictions.
- Generative AI powered by LLMs: chatbots, virtual assistants, translation, content creation (articles, stories, poetry, images, audio, video).
- Interface = platform for inputting prompts and receiving responses (web chat windows, mobile apps, voice devices like smart speakers). Forms: text-based prompts, GUIs, APIs, voice. Autocompletion and suggestion prompts help users. Why interfaces matter (four): USER EXPERIENCE (UX), INPUT CONTROL (specify parameters, constraints, context), OUTPUT INTERPRETATION (present outputs understandably), FEEDBACK LOOP (users provide corrections to improve models over time).
- Chat models vs reasoning models: choosing a model and reasoning level trades SPEED AND COST against DEPTH.
- Hallucination (videos): can produce confident but false information.
- "Designing Specific Prompts: A Step-by-Step Guide" (10 steps, in order): 1 Identify the Topic or Concept; 2 Clarify the Objective; 3 Formulate a Specific Prompt (e.g., not "Tell me about history" but "What were the causes of the American Civil War?"); 4 Specificity; 5 Consider the Scope (neither too broad nor too narrow); 6 Refine the Language (avoid ambiguous or subjective language); 7 Test the Prompt; 8 Submit the Prompt; 9 Evaluate the Response (accuracy and relevance); 10 Iterate if Necessary.
- Purpose of specific prompts: help the AI understand the user's NEEDS more accurately → more relevant and useful outputs.
- Prompt Output Parameters (three): TEMPERATURE, FALSE POSITIVE, TRUE NEGATIVE. The lesson covers ONLY false positives and true negatives (NO false negatives or true positives).
  - Temperature: lower → more deterministic/predictable, conservative stories; higher → more diverse, imaginative, unexpected twists.
  - False positive example (verbatim gist): customer asks about returning a product; chatbot mistakenly suggests a return policy for a DIFFERENT PRODUCT THE CUSTOMER DID NOT PURCHASE; seems relevant but is incorrect because it does not match the specific question asked.
  - True negative example: customer asks about returning a DIGITAL GIFT CARD; chatbot correctly responds that the return policy does not apply to digital gift cards; correctly classifies the request as negative.

Key terms (verbatim):
- prompt: a user query, command, or input in an AI interface
- interface: the means by which users interact with and provide input to AI models to generate desired outputs, such as text, images, or other forms of content
- specificity: the degree to which prompts are tailored to the individual user's needs, preferences, and current context
- temperature: a parameter in the LLM that influences the level of randomness or creativity in generated outputs
- false positive: occurs when the model incorrectly generates outputs that are not relevant or accurate to the input or task
- true negative: refers to instances where the model correctly identifies inputs or conditions as not meeting certain criteria or expectations

---

## L-3.1 Making Prompts Effective

- Four contexts where prompts are used: LLMs, SEARCH TOOLS, DATABASES, RESEARCH.
  - LLMs: clear instructions or context; specify desired tone, style, or content; without good prompts output may be irrelevant or nonsensical. Benefits: streamlined communication (fewer repetitive/clarifying exchanges), contextual understanding, ethical and inclusive interactions (clarity, neutrality, inclusivity reduce bias). Example: not "What's the situation in Phoenix?" but "Can you provide the latest COVID-19 statistics and guidelines in Phoenix, Arizona?"
  - Search tools: keywords/phrases reflecting user intent; narrow results; improve precision. Five qualities: CLARITY AND PRECISION, RELEVANCE, ACCURACY, EFFICIENCY, PERSONALIZATION. Examples (ineffective → effective): "best restaurants" → "top-rated Italian restaurants in downtown Chicago" / "top-rated sushi restaurants near me"; "weather tomorrow" → "weather forecast for Los Angeles tomorrow"; "home improvement" → "DIY home improvement tips for small spaces".
  - Databases: structured information; prompts specify criteria for retrieving records; consider DATABASE SCHEMA and QUERY SYNTAX. Roles: communication bridges; improving data retrieval efficiency (precise criteria, e.g., price range or availability; autocomplete, dynamic filtering); ensuring data accuracy and consistency (validation checks; ERROR-HANDLING mechanisms give informative feedback on invalid inputs, promoting data integrity); facilitating user understanding and engagement. SQL example: given a Customers/Orders schema, write a query for customers who purchased in the last month.
  - Research: clarifying research objectives; guiding methodological choices (e.g., qualitative → interviews/focus groups); facilitating data collection; promoting consistency and reproducibility (standardized instructions, replication); minimizing bias and subjectivity (clear INCLUSION AND EXCLUSION criteria).
- The Five Principles of Prompting are covered ONLY by video titles in the lesson: "Give Direction", "Specify Format", "Provide Examples", "Evaluate Quality", "Divide Labor" (Udemy, Brightpool course = Mike Taylor / James Phoenix, authors of Prompt Engineering for Generative AI). The lesson TEXT gives no definitions; definitions must come from that source (Give Direction = describe the desired style in detail or reference a relevant persona; Specify Format = define rules and the required structure of the response; Provide Examples = insert diverse test cases where the task was done correctly; Evaluate Quality = identify errors and rate responses / test what drives performance; Divide Labor = split tasks into multiple steps chained together).
- Structured outputs video: JSON, XML. Constraints video.

Key term (verbatim):
- structured query language (SQL): a specialized programming language used for managing and manipulating relational databases, facilitating tasks such as data retrieval, insertion, updating, and deletion, while also enabling database administration and schema definition

---

## L-4.1 Introduction to the Anatomy of a Prompt

- "The anatomy of a prompt is dissected into five parts": 1 PERSONA, 2 INSTRUCTIONS (Intent and Heart of the Prompt), 3 INPUT CONTENT, 4 OUTPUT FORMAT, 5 ADDITIONAL INFORMATION.
  1. Persona: "the role or identity that the AI assumes when interacting with the user" (e.g., customer service rep, caring nurse, language tutor, friend; formal vs informal; tailored to audience). The AI's role, NOT the user. (The key-term glossary defines persona differently, as a fictional character/user profile representing a demographic; the lesson body defines it as the AI's role.)
  2. Instructions: the user's intention, query, or instructions; the core purpose; clarity and specificity determine relevance and accuracy; ambiguous prompts ("Tell me about cars") vs clear ("What are the safety features of electric cars?"); the heart of the prompt dictates tone and style of the interaction.
  3. Input content: "the input content, or text, represents the information provided by the user that the chatbot must process and analyze to generate a response"; "the raw material"; must be structured/formatted, cleaned, preprocessed; examples: printer not connecting, symptoms and medical history, flight request New York to Los Angeles. Input MAY CONTAIN implicit context or cues (tone, phrasing, location). The lesson does NOT name input content "context".
  4. Output format: how the response should be presented (bullet points, numbered lists; grammar/punctuation; voice clarity/tone/pacing; images, video, links).
  5. Additional information: "any supplementary context or background that can aid in understanding or refining the user's query"; includes relevant PARAMETERS OR CONSTRAINTS that define scope (e.g., location, Celsius/Fahrenheit, gluten-free/vegan); contextual cues prompting clarification; background knowledge; alternative suggestions.
- Verbosity (level of detail or conciseness; balance between overly verbose and too terse), Tone (style or attitude; formal legal-advice bot vs friendly assistant), Factual responses (accuracy and reliability, evidence-based).
- Chain of Thought (CoT) prompting video: get AI to show its reasoning.
- Use cases: TEXT SUMMARIZATION and CODE SUMMARIZATION (condense; example: "Summarize ... using three bullet points"); TEXT EXTRACTION (identify and extract relevant info from unstructured text or code using NER and POS tagging; example: "extract the author names"); TEXT CLASSIFICATION (categorize into predefined classes; example: classify sentiment as positive, negative, or neutral; support bot routing billing vs technical vs product inquiries).
- Context: "the surrounding information or circumstances that influence the meaning and interpretation of a user's query"; includes user preferences, previous interactions, situational factors; maintaining conversation coherence. Videos "Ask for Context" and "Pre-Warming Chats" (PRE-WARMING is a real course term: priming the AI with background information / building context across turns).
- Constraints: limitations or restrictions on responses: CHARACTER LIMITS, RESPONSE TIME FRAMES, AVAILABLE RESOURCES, limits on types of information accessible (sensitive/inappropriate content), limits on tasks (financial transactions, medical diagnoses).

Key terms (verbatim):
- persona: a fictional character or user profile created to represent a specific demographic, behavior pattern, or set of characteristics
- input content: the information or data provided to a system, model, or application as input for processing or analysis
- output format: the structure, layout, and presentation style of the results or outputs generated by a system, model, or process
- additional information: supplementary data or details provided alongside the main content to provide context, clarification, or background information
- constraints: limitations, conditions, or rules that restrict the behavior, actions, or design choices of a system, model, or process
- verbosity: the amount of detail or brevity in the prompt's language, affecting the extent of information communicated to the AI chatbot
- tone: the emotional or expressive quality conveyed in a piece of text or communication
- factual responses: statements or answers that provide accurate, objective information based on verifiable facts or evidence
- summarizing text: the process of condensing a longer piece of text into a shorter, more concise version while retaining the key information and main ideas
- summarizing code: condensing a software program or codebase into a shorter, more digestible form while preserving its functionality and logic
- text extraction: the process of automatically identifying and extracting specific pieces of text or information from a larger document, dataset, or source
- named entity recognition (NER): an NLP task that involves identifying and classifying named entities (such as names of persons, organizations, locations, dates, and other proper nouns) within a piece of text
- part-of-speech (POS): an NLP task that involves assigning grammatical categories or tags to each word in a sentence based on its syntactic function and role within the sentence
- text classification: an NLP task that involves categorizing text documents or instances into predefined classes or categories based on their content, themes, or characteristics
- context: the surrounding circumstances, conditions, or information that influence the interpretation, meaning, or significance of something

---

## CORRECTIONS TO EARLIER ASSUMPTIONS (found by comparing this text to the earlier secondary sources)

1. T6 context boundary: the earlier HIGH flag (from Quizlet notes) said "Input Content is also called context" and the v2 revision changed the chorus to "I — Input — content, the context you give!". The OFFICIAL lesson does NOT say that. It defines Additional Information as "supplementary context or background ... parameters or constraints", and defines Context separately as the surrounding circumstances. The v2 Input line therefore teaches a non-lesson equation; revert toward the lesson: Input = the content/data you provide to process; Additional Information = supplementary context, background, parameters, constraints. Persona = the role the AI assumes.
2. T3 category sort: use the lesson's own headings above. Note hallucination and AI drift appear inside the Fundamental section's "Limited by Training Data" sub-section text, introduced with "AI systems face many practical limitations". Do not assert a single category for hallucination/drift beyond what the text supports; safest exam-aligned teaching: hallucination and drift are consequences of being limited by training data. Adversarial attacks, privacy, decision reliance, filter bubbles, echo chambers, optimization, GANs/IP, oversight = SOCIETAL. Bias, language nuance, lack of ethics, predicting human behavior = PRACTICAL. Lack of true intelligence (self-awareness, known/unknown unknowns, common sense), training-data limits, lack of emotional capacity, open-ended problems = FUNDAMENTAL.
3. Semi-structured data: NOT in the lesson. Do not add it.
4. False negatives / true positives: NOT in the lesson. Only false positive and true negative. Use the lesson's exact examples (return policy for a different product the customer did not purchase = false positive; digital gift card correctly excluded = true negative).
5. "Pre-warming" IS a course term (video "Pre-Warming Chats"): priming the AI with background information before the request. Keep it, defined correctly.
6. Five principles: names confirmed by lesson; definitions come from the Brightpool/Taylor & Phoenix videos (see L-3.1).
7. Specificity (course definition): tailored to the user's needs, preferences, and current context.
8. Interfaces: four reasons (UX, input control, output interpretation, feedback loop) and four forms (text prompts, GUIs, APIs, voice).
9. Search tools: five qualities (clarity and precision, relevance, accuracy, efficiency, personalization).
10. Ten-step specific prompt guide, in lesson order (see L-2.1).
