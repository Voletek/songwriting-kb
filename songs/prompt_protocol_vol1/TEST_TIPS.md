# D685 Objective Assessment: Test-Taking Tips

Companion to Track 7, [Read the Question](07_Read_the_Question.md). Every cue-word row is sourced to the official lesson text in [`analysis/prompt_protocol_vol1/D685_lesson_extract.md`](../../analysis/prompt_protocol_vol1/D685_lesson_extract.md) (lesson ID in the Source column).

> **Integrity note:** this sheet contains no actual exam items and makes no claim about what is on the exam. It does not reproduce the lessons' practice questions. It gives general test-taking strategy plus the lesson's own terms and examples.

## The process: read, find, spot, cut, choose

1. **Read** the whole scenario, start to end, before you look at the options.
2. **Find the ask.** Name what the question wants: a category (for example a limitation category), a prompt part, a principle, a context, or a purpose. Answer that, not what you expected.
3. **Spot the cue words** in the scenario. They point to one lesson term (table below).
4. **Cut** the options that fit a different term, overreach, or answer a different purpose.
5. **Choose** the option that answers that question most directly.

Don't overthink: if you are stuck, flag the question, move on and come back. Watch the clock and keep a steady pace, one question at a time.

## Distractor patterns to cut

| Pattern | What it looks like | How to spot it |
|---|---|---|
| True, but a different concept | A correct statement about another term from the same lesson (for example, describing neural networks when the question asks about interfaces) | Ask: is this true about the thing they asked? "True elsewhere still answers wrong." |
| Overreaching wording | "Ensures", "always", "all possible details regardless of relevance" | Absolute or all-inclusive claims are rarely the best answer |
| Irrelevant benefit | Speed or visual appearance when the question is about accuracy or relevance | Match the benefit to the one the question names |
| Different purpose | A reasonable option that serves another goal when the question asks for "one purpose" or the "primary focus" | Re-read the ask; pick the option for that purpose only |

## Cue word → answer

| If the scenario says… | Think | Source |
|---|---|---|
| Trained on labeled data | Supervised learning | L-1.1 |
| Unlabeled data, grouping similar items, detecting anomalies | Unsupervised learning | L-1.1 |
| An agent, an environment, rewards or penalties | Reinforcement learning | L-1.1 |
| Designed for one specific task (chess, recognizing images) | Narrow AI (weak AI) | L-1.1 |
| Hypothetical future, human-level intelligence | General AI (strong AI) | L-1.1 |
| Adjust a pre-trained model's parameters without retraining from scratch | Fine-tuning | L-1.2 |
| Organized in a defined format, stored in databases or spreadsheets | Structured data | L-1.2 |
| Text documents, images, videos, audio, social media posts | Unstructured data | L-1.2 |
| Incorrect, misleading, nonsensical or fabricated output | Hallucination | L-1.3 |
| Performance deteriorates over time as the data distribution changes | AI drift | L-1.3 |
| Carefully crafted perturbations to the input data | Adversarial attack | L-1.3 |
| Lack of true intelligence (common sense), limited by training data, no emotional capacity, open-ended problems | Fundamental limitations | L-1.3 |
| Perpetuating biases, language nuances (sarcasm), no ethical reasoning, predicting human behavior | Practical limitations and challenges | L-1.3 |
| Data privacy, security (adversarial attacks), ethical concerns, decision reliance, filter bubbles, echo chambers, need for oversight | Societal concerns and implications | L-1.3 |
| Randomness or creativity of outputs | Temperature (low = predictable, high = diverse) | L-2.1 |
| Chatbot suggests a return policy for a different product the customer did not buy | False positive | L-2.1 |
| Chatbot correctly says the return policy does not apply to a digital gift card | True negative | L-2.1 |
| Where prompts are used | LLMs, search tools, databases, research | L-3.1 |
| The role or identity the AI assumes | Persona | L-4.1 |
| The user's intent, the core purpose of the prompt | Instructions | L-4.1 |
| The information the user provides for the AI to process | Input content | L-4.1 |
| Bullet points, numbered lists, structure and layout of the response | Output format | L-4.1 |
| Supplementary context or background, parameters or constraints | Additional information | L-4.1 |

Note on hallucination and AI drift: the lesson places them in the "Limited by Training Data" text under Fundamental limitations, introduced with the words "practical limitations". Treat them as consequences of training-data limits and read the ask carefully if a question asks for a category.
