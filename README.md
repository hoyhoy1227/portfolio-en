# Lee Ho-young | AI & Data Portfolio

**I use AI and data to turn ideas into practical, testable outcomes.**

I select tools according to the problem, examine the results carefully, and refine the work through testing and iteration. This portfolio highlights projects in conversational AI, childcare documentation, Korean Sign Language (KSL), and text analytics.

[Portfolio materials on Notion](https://app.notion.com/p/4091f16ffcf08115a1a7f27daf54e656)<br>
**Certifications and language**<br>
ADsP (Advanced Data Analytics Semi-Professional, Korea; 2024.09) · SQLD (SQL Developer, Korea; 2025.04) · OPIc Advanced Low (2026.07)<br>
AWS Certified Cloud Practitioner (CLF-C02, 2026.11)

## Contents

- [Technical Skills](#technical-skills)
- [AI-Powered Game for Financial Scam Awareness](#fraud-awareness-game)
- [BODAM: AI Agents for Childcare Records and Weekly Planning](#bodam-childcare-ai)
- [Korean-to-KSL Gloss Generation](#ksl-gloss-generation)
- [Text Analysis of Brokerage Blogs and Investor Forums](#brokerage-text-analysis)
- [Project Archive](#project-archive)

<a id="technical-skills"></a>
## Technical Skills

| Area | Tools and technologies | How I applied them |
| --- | --- | --- |
| Data collection and processing | <img src="portfolio/assets/skills/data-processing.svg" alt="Python · pandas · Selenium · Kiwi · soynlp" width="480"> | Prepared sign-language training data; collected brokerage blog posts and cleaned text |
| Model fine-tuning | <img src="portfolio/assets/skills/model-finetuning.svg" alt="PyTorch · Transformers · PEFT / LoRA" width="480"> | Fine-tuned pko-T5-base for Korean-to-KSL text-to-gloss generation |
| AI conversations and web development | <img src="portfolio/assets/skills/ai-web.svg" alt="Gemini API · React · JavaScript · TypeScript" width="480"> | Integrated AI conversations and co-developed a browser-based game |
| Analysis and collaboration | <img src="portfolio/assets/skills/analysis-collaboration.svg" alt="SQL(SQLD) · TF-IDF · Git · GitHub" width="480"> | Compared topics with TF-IDF and tracked project changes with Git and GitHub |
| AI development tools | <img src="portfolio/assets/skills/ai-tools.svg" alt="ChatGPT · Codex · Gemini" width="480"> | Used AI tools to support implementation, reproduce issues, and define validation criteria |

---

<a id="fraud-awareness-game"></a>
## 01 · [AI-Powered Game for Financial Scam Awareness](https://github.com/hoyhoy1227/whatfraud)

A browser-based educational game that helps players practice responding to smartphone-enabled financial scams. Players talk with AI-driven characters, inspect information, and choose what to do. After a playthrough, the game provides a personalized report that reviews the player’s checks, decisions, and actions.

> **Format** · Competition entry · Co-developed by a two-person team<br>
> **My role** · Scenario design, conversation feature implementation, playtesting, and music production with Suno<br>
> **Project period** · 2026.08–2026.09

### Key Contributions and Outcomes

- Co-developed three interactive financial-scam scenarios in which players question AI characters and decide how to respond.
- Designed a personalized post-game report based on the information players checked, the decisions they made, and their in-game actions.
- Contributed to scenario design, implementation of the conversation feature, and playtesting; also helped create music using Suno.

### Talk to Characters and Choose a Response

The scenarios follow three stages of a scam: a request made in the name of someone the player knows, instructions and additional payment demands in an investment chat room, and a follow-up message claiming that lost money can be recovered. At key moments, players can ask questions or share in-game records. The AI character responds according to the character and the current situation.

Players compare details such as contact information, payment recipients, and guidance materials. They can choose to verify information, wait, block a contact, or make a simulated transfer. The gameplay loop is:

**Ask questions → compare answers and records → choose a response → review a personalized report → replay with a different response**

### A Personalized Post-Game Report

The report reviews what the player checked first, whether they made a simulated transfer, and whether they saved evidence. It highlights effective actions as well as decisions that may deserve a second look.

| Example from the playthrough | What the report can help the player review |
| --- | --- |
| The player says they will verify a request, then makes a simulated transfer | A mismatch between what the player said and what they did |
| The player checks a clue or saves evidence | What was verified, when it was checked, and how the player responded |

The report is generated from the playthrough record using predefined analysis rules. Players can rewind to just before a decision, try another response, and compare the outcomes.

### Conversation Issues Found During Playtesting

The following issues were observed during playtesting, along with the changes made to address them. Some fixes still require confirmation against live AI responses.

| Player input or situation | Issue observed | Change made |
| --- | --- | --- |
| The player says they have already stopped an additional payment | The AI recommends an action the player has already taken | Added the player’s completed actions and the current scenario stage to the prompt |
| The player tells the real Junho about an impersonation attempt | The AI tells the player to verify the information with another contact, even though they are speaking with Junho | Updated responses to account for what the character knows and what the player has already done |
| The player attaches an “investment return proof” post when messaging Jisoo | The server rejects an attachment selected in the interface, preventing a response | Aligned the attachment lists used by the interface and server |
| A valid follow-up line is entered | Validation rules about sentence count and question marks block the response | Separated language checks from game-progression checks and revised fallback dialogue |

The AI generates character dialogue, while the game engine controls scenario state, balances, and endings.

[Play the game](https://whatfraud.hoyhoy1227.chatgpt.site/) · [Dialogue, personalized reports, and development process](https://github.com/hoyhoy1227/hoyhoy1227/blob/main/projects/whatfraud.md) · [Issue and fix log](https://github.com/hoyhoy1227/hoyhoy1227/blob/main/projects/whatfraud-errors.md)

---

<a id="bodam-childcare-ai"></a>
## 02 · BODAM: AI Agents for Childcare Records and Weekly Planning

BODAM is an AI-assisted documentation workflow designed to reduce the administrative workload of early-childhood educators. Teachers record how children play each day and use those observations to plan activities for the following week. BODAM helps turn observation notes into daily childcare records and messages for families, then reviews a week of records to support the creation of a weekly childcare plan.

> **Format** · University course project · Four-person team<br>
> **My role** · Team lead for scheduling and coordination; designed, implemented, and tested the record-review and weekly-plan-generation features<br>
> **Project period** · 2026.03–2026.06

### Key Contributions and Outcomes

- Designed, implemented, and tested two AI agents: one for reviewing childcare records and another for generating weekly childcare plans.
- Improved the review workflow so it retrieves the applicable curriculum before evaluating records: Korea’s Standard Childcare Curriculum for children aged 0–2, and the Nuri Curriculum for children aged 3–5.
- Used Google Apps Script to generate weekly plans in Word format for individual classes.

### Three Agents for Childcare Documentation

| Agent | Output for teachers |
| --- | --- |
| Daily record and family-message writer | A daily childcare record organized from observation notes, plus a message that can be shared with a child’s family |
| Childcare-record reviewer | A report reviewing five days of records against age-appropriate criteria and identifying areas to improve |
| Weekly-plan writer | A class-specific Word document for the coming week that can incorporate suggestions from the review |

### What Teachers Receive

- **Childcare-record review report:** Checks whether the records meet age-appropriate play-time guidelines and suggests improvements. For example, it can flag a record that reports enough play time but does not explain how the teacher will support children during the next play activity.
- **Weekly Word plan:** Can incorporate activities suggested by the review. For example, Monday’s outdoor activity might be bubble play, with indoor alternatives—such as rolling a ball or following a balloon—listed separately in case of poor weather.

### Retrieving Age-Appropriate Standards First

In early tests, the AI sometimes missed whether the recorded activities met the required play-time guidelines, even when the activities were described in the records. I worked on both the review and planning features, connecting the GPT API through Dify and changing the workflow to retrieve the relevant curriculum first. The review distinguishes outdoor play time from total daily play time. It then checks a draft plan’s time allocation and activity mix before Google Apps Script places it into a class-specific Word template.

I shared test results for all three agents with the team. I passed feedback to the agent responsible for record writing and incorporated team feedback into the prompts and validation checklist for the two features I owned: record review and weekly-plan generation.

[Presentation materials](https://app.notion.com/p/41f1f16ffcf08108ba37d21ec7d3a67f)

---

<a id="ksl-gloss-generation"></a>
## 03 · [Korean-to-KSL Gloss Generation](https://github.com/molba2see/adv-pj-a/tree/llm2-v4-to-v8-improvements/llm)

This project developed a model that converts Korean sentences into KSL gloss: a written representation of sign-language signs and grammatical features. The system also identifies grammatical constructions and provides explanations with references to a KSL grammar resource. Gloss is a linguistic notation, not a word-for-word translation or a complete visual representation of a signed utterance.

> **Format** · X:AI university AI society team project<br>
> **My role** · Data collection and preparation, error analysis, and model fine-tuning<br>
> **Project period** · 2026.07–2026.08

### Key Contributions and Outcomes

- Fine-tuned pko-T5-base with LoRA to convert Korean sentences into KSL gloss.
- On the same evaluation set, the team model’s Word Error Rate (WER) decreased from 0.6400 in v4 to 0.5391 in v8. WER measures word-level insertions, deletions, and substitutions against reference glosses; a lower score means fewer such errors on this evaluation set.
- Grouped 700 evaluation rows into 695 unique Korean sentences and accounted for multiple reference glosses per sentence.
- Contributed to collecting and preparing training data, analyzing model errors, and improving fine-tuning experiments.

### How Korean and KSL Can Differ in Word Order

The example below illustrates a difference in question formation: the question word “why,” which appears near the beginning of the Korean sentence, appears at the end of the KSL grammar example. Raised eyebrows and widened eyes also mark the question.

| English meaning of the Korean example | Simplified order in the cited KSL grammar example |
| --- | --- |
| “Why have you not arrived yet?” | ARRIVE · NOT-YET · WHY |

The English sentence conveys the meaning of the Korean example; the gloss order is simplified for readers of this portfolio. Source: National Institute of Korean Language, *A Study of Korean Sign Language Grammar (2020)*, p. 90 ([publication page](https://www.korean.go.kr/front/reportData/reportDataView.do?mn_id=207&report_seq=1042)).

### Model Output and Grammar Explanations

The model can pair a generated gloss with an explanation of the grammar it identified. The example below is an English rendering of the gloss sequence, included to make the output easier to understand; the model itself generates Korean gloss tokens.

| English meaning of the input | Simplified English rendering of the model’s gloss |
| --- | --- |
| “My friend said, ‘Let’s go together.’” | FRIEND1 · TOGETHER1 · GO1 · SAY1 |

This experiment used a sentence written for testing. The system identifies the reported speech (“my friend said”) and the suggestion (“let’s go together”), then cites section 3.4, “Suggestions,” p. 175 of the grammar resource. It can also identify constructions such as negation and questions and provide related grammar sections and page numbers. [Model output and grammar-explanation improvements](https://github.com/molba2see/adv-pj-a/tree/llm2-v4-to-v8-improvements/llm)

### When the Model Generated Words Not in the Input

The inputs below are English translations of example sentences used to describe the observed errors. The output fragments are rendered in English for this portfolio; they represent the meaning of the original Korean gloss tokens.

| Example input → observed output fragment | Issue and follow-up |
| --- | --- |
| “Would you like to visit an exhibition this weekend?” → `INSTRUCTION1` | An early KE-T5 model produced a single word unrelated to the sentence. I investigated whether the model was memorizing training examples or could transform unseen sentences. |
| “I ate lunch alone because my colleague was away.” → `GRANDFATHER1` | An early KE-T5 model introduced a person who was not in the input. I checked token notation separately from whether the output preserved the input’s meaning. |
| “Could you explain what that gesture means?” → `GESTURE · GESTURE` | pko-T5 v4 omitted numbering and repeated a word. I recorded this remaining error as an item to investigate in subsequent training. |

### Model Development and Expanded Training Data

1. **Initial conversion model:** After examining early output problems, I applied LoRA to pko-T5 and trained the output layer that selects gloss tokens. I split the data to prevent the same Korean sentence from appearing in both training and evaluation. Numbered and unnumbered gloss data were processed separately.
2. **v4:** Added data from the National Institute of Korean Language’s 2024 corpus to the existing numbered-gloss model. Following evaluation, this became the shared numbered-gloss model for processing 2024 and 2025 data.
3. **v8 improvements:** Expanded training to include 2025 sentences. The team cleaned annotations in 2024 training sentences and adjusted data balance, training methods, and gloss-number corrections. Experiment logs showed fewer conversion errors, but not every type of error was resolved.

For evaluation, the 700 rows were grouped by Korean input into 695 unique sentences and assessed against multiple references where available. The team model’s WER decreased from 0.6400 in v4 to 0.5391 in v8.

The training data came from the National Institute of Korean Language’s [Korean Sign Language–Korean Parallel Corpus](https://kli.korean.go.kr/corpus/) (2024 and 2025).

[Model development, evaluation setup, and experiment log](https://github.com/hoyhoy1227/hoyhoy1227/blob/main/projects/ksl-gloss.md) · [Issue and response log](https://github.com/hoyhoy1227/hoyhoy1227/blob/main/projects/ksl-gloss-errors.md)

---

<a id="brokerage-text-analysis"></a>
## 04 · Text Analysis of Brokerage Blogs and Investor Forums

This four-person course project examined the topics promoted by Korean securities firms and the issues that attracted investor attention. We collected and analyzed posts from the official blogs of five Korean brokerages and public investor discussion boards for individual stocks.

> **Format** · Text analytics course project · Four-person team<br>
> **My role** · Collected and analyzed brokerage blog data; analyzed investor discussion-board posts<br>
> **Project period** · 2026.03–2026.06

### Key Contributions and Outcomes

- Collected and analyzed 14,279 official blog posts from five Korean brokerages and 7,880 investor-forum posts.
- Compared brokerage content themes and investor responses using topic modeling and sentiment analysis.
- Identified 842 high-engagement posts using a threshold of 14 or more combined recommendations, dislikes, and comments. This threshold corresponded to the top 10% by engagement; the mean sentiment score for these posts was below zero for all five brokerages.

### Data Collection and Analysis Approach

I used Python and Selenium to collect 14,279 official blog posts and adapted the collection code to account for differences in each company’s page structure. To prevent boilerplate and common finance terms from obscuring company-specific topics, I reviewed word clouds and refined the stop-word list before comparing topics with topic modeling.

For the 7,880 investor-forum posts, I analyzed frequently used expressions, dictionary-based sentiment scores, recommendations, dislikes, and comments. I also examined how responses varied with stock prices, company-related events, and posting time.

### Brokerage Blogs: Differences in Research Focus

After filtering common financial terms, the analysis showed different areas of emphasis across firms. Samsung posts focused more on markets and macroeconomics; Mirae Asset on industry and company analysis; and NH on retirement and financial knowledge, including wealth-management content. Hanwha frequently covered ETFs and exports, while Kiwoom focused more on U.S. markets and technology stocks.

### Investor Forums: Topics and Reactions

Samsung-related discussions featured dividends, expectations of rising share prices, and a larger share of recommendations. Hanwha-related discussions more often focused on Dunamu and Bitcoin and showed more dislikes. Even among posts about securities firms, investors focused on different issues and responded differently depending on the company.

There were 842 posts with at least 14 combined recommendations, dislikes, and comments. This cutoff represented the top 10% of posts by engagement. Despite their higher engagement, the average sentiment score for these posts was below zero for all five firms. The result illustrates why engagement should not be treated as a direct measure of positive sentiment: it is useful to examine the language of a post alongside how other users reacted to it.

[Presentation and full analysis](https://app.notion.com/p/9c428e602e8c47c98ea96ea5edb8d5d9?source=copy_link)

---

<a id="project-archive"></a>
## Project Archive

[GitHub profile](https://github.com/hoyhoy1227) · [Portfolio materials on Notion](https://app.notion.com/p/4091f16ffcf08115a1a7f27daf54e656)
