---
title: "Prove Your AI Works"
date: "2026-12-25"
description: "How to build applications on AI models and know that they work: lessons from Chip Huyen's AI Engineering and Shreya Shankar and Hamel Husain's Evals for AI Engineers"
tags: ["book", "ai", "machine-learning", "evals", "testing"]
---

# Prove Your AI Works

**How to build on AI models and know that the result is good, drawn from two books**

- ***AI Engineering: Building Applications with Foundation Models*** — Chip Huyen (2025). Called *AI Engineering* below.
- ***Evals for AI Engineers*** — Shreya Shankar and Hamel Husain (2026). Called *Evals* below.

**How to read it:**

- Each section names its source. *Both books* marks ideas that have been combined. "The book" and "the authors" always mean that section's source.
- *Note:* marks a reaction to the authors, and applied examples are marked as not from the book. `[E]` marks an apparent error in a book, with the correction.
- The diagrams, and the code marked as original, were made for these notes.
- *DMLS notes* marks a few sections from my older notes on Huyen's *Designing Machine Learning Systems* (2022), and *earlier notes* marks other older notes. I haven't checked either against a book again.

# Table of Contents

```toc
exclude: Table of Contents
tight: false
from-heading: 1
to-heading: 2
class-name: "table-of-contents"
```

# The two books as a whole

## How these notes are arranged
- **Decide and understand:** what is worth building, and why models behave as they do.
- **Look:** read real outputs and name what goes wrong.
- **Measure:** turn those failures into checks you can trust.
- **Build and test each part:** prompts, retrieval, agents and security.
- **Run and improve:** architecture, releases, monitoring, people, accuracy and cost.
- **When you train, tune or host the model:** reference material that most teams can skip at first.
- **Short on time?** Read *Where Failures Come From*, *Error Analysis*, *LLM Judges You Can Trust* and *Tests in CI and Monitoring in Production*.

## What each book is for
- Both are **practical** books for people who build products on models that someone else trained.
- *AI Engineering* is the **map**. It covers the whole field, from deciding what to build to running it, and explains the trade-offs between techniques.
- *Evals* is the **method** for one part of that map. It gives a step-by-step way to find what fails, measure it and fix it.

## The combined argument in brief
- Models are rented and their output varies, so the scarce skill is no longer making a model. It is **knowing whether your system works**.
- Generic scores can't tell you that. Read what the system really does, name its failures, agree on what they mean, and measure the ones that matter.
- Start simple, and add complexity only to fix a failure you have seen.

![A loop: look at traces and name failures, agree on a rubric, measure with code checks and validated judges, improve the prompt, system or model, protect with CI and monitoring, then look again.](./images/lifecycle.png)

## The questions they answer together
- **Main question:** how do you build something useful on an unpredictable component, and prove that it works?
- Is this worth building, and how good does it have to be?
- Is a failure caused by the data, the instructions or the model?
- Who decides what "good" means, and when can a machine apply that decision?
- How do prompts, retrieval and agents fail, and how is each one tested?
- How do you keep it working, and make it better and cheaper?

## Where the two books agree, and where they differ

| Topic | *AI Engineering* | *Evals* |
|---|---|---|
| Starting point | Define success criteria before building | Read traces of a first version, then define failures |
| Scoring | Any clear scale, with a rubric | Pass or Fail, one failure at a time |
| LLM judges | Useful, but combine them with other methods | Useful once validated and corrected |
| Public benchmarks | Explained at length, for ruling models out | Left out on purpose |
| Finetuning | A full treatment, with the data and hardware behind it | A late option, after cheaper fixes |
| Security | Attacks and layers of defence | Adversarial test cases |

- They agree on the essentials: keep people reading real outputs, version prompts and judges, check components separately, and try the cheapest fix first.

## Key terms
- **Foundation model:** a large general-purpose model that you adapt to many tasks.
- **Trace:** the full record of one request, including every model message, tool call and result.
- **Agent:** a model that can use tools to act. *Evals* uses the word for anything from one model call upwards.
- **Failure mode:** a named, specific way your system goes wrong.
- **LLM judge:** a model call that decides whether an output shows a failure.
- **TPR and TNR:** the share of good outputs a judge passes, and the share of bad ones it fails.
- **Golden set:** curated cases that protect behaviour you already rely on.
- **RAG:** finding relevant information and giving it to the model along with the question.
- **Hallucination:** output that isn't grounded in facts.

# Decide and understand

What is worth building, why models misbehave, and what kinds of failure to expect.

## Deciding What to Build

> Should this application exist, and how good must it be before anyone relies on it?

### The Air Canada chatbot
*Source: Evals*

- The authors' cautionary story dates from late 2022. Jake Moffatt used Air Canada's website to arrange a last-minute flight after his grandmother died, and asked the support chatbot about a bereavement fare, a discount for people travelling because of a death in the family.
- The chatbot told him to buy a regular ticket and claim the discount afterwards as a refund, within a 90-day window. The airline's real policy required the request before travel.
- Air Canada refused the refund. Moffatt went to British Columbia's Civil Resolution Tribunal, which decided for him in February 2024.
- The tribunal did not accept that the chatbot was a legal entity separate from the airline. Air Canada was liable for the policy its bot had made up, and had to pay damages. The authors say the chatbot left the website soon afterwards.
- `[E]` The book counts the 90 days from the flight. The published decision appears to say that the chatbot counted them from the date the ticket was issued. This correction rests on outside knowledge, and it doesn't change the lesson.

### What the story shows about evaluation
*Source: Evals*

- Nobody outside knows the cause. The bot may have garbled Air Canada's own policy text, or borrowed wording from other airlines that do allow claims after travel.
- What is known is that the first person to find the error was a customer who depended on the answer.
- A systematic check of the bot's replies to common policy questions could have exposed the mismatch before launch. You don't need to know why a model fails to detect that it fails.
- The general claim is that wrong answers in production carry legal and reputational costs, so evaluation is part of shipping, not an optional extra. The authors also cite Ward and Feldstein (2024) for the point that adoption is running ahead of the ability to evaluate.
- Applied example (not from the book): an internal assistant that answers questions from a team wiki has the same exposure. Take the 30 questions people ask most, write down the correct answer with its wiki page, and compare the assistant's replies before anyone depends on it.

### Before launch and after launch
*Source: Evals*

- **Prelaunch evaluation** tests the system before users touch it, so it stops failures from reaching them.
- **Production monitoring** checks the live system continuously, so it finds failures that appear only in real use, where the mix of inputs shifts and people behave unpredictably.
- The two catch different problems, so neither replaces the other. *Tests in CI and Monitoring in Production* covers monitoring in depth.

### Scale as the defining feature of AI after 2020
*Source: AI Engineering*

- Huyen's one-word summary of post-2020 AI is **scale**: models such as those behind ChatGPT, Gemini and Midjourney use a noticeable share of world electricity and may exhaust the public internet text available for training.
- Scale pushes in two directions at once. Capability rises, so more tasks become worth automating; training cost also rises, so only a few organisations can afford the data, compute and specialist talent.
- The cost side produced **model as a service**: a few organisations train models and everyone else rents them through an interface, with no up-front investment in training.
- Put together, demand for AI applications went up while the barrier to building them went down. That gap is the book's economic explanation for the discipline.

### What AI engineering means
*Source: AI Engineering*

- **AI engineering** is the building of applications on top of models that already exist. The definition matters because it moves the centre of the job from producing a model to adapting, evaluating and integrating one.
- Applications powered by machine learning are old: product recommendation, fraud detection and churn prediction all predate LLMs. Huyen's claim is therefore continuity plus new problems, not a clean break.
- The book uses **traditional ML** for everything before foundation models, a convenience label rather than a judgement.

### Three ways to adapt a general model
*Source: AI Engineering*

- Book example: a retailer wants product descriptions. An off-the-shelf model gets the facts right but misses the brand's voice and falls back on marketing clichés. Three techniques address that.
- **Prompt engineering:** write detailed instructions and include samples of good descriptions.
- **Retrieval-augmented generation (RAG):** connect the model to a store of information, here customer reviews, and supplement the prompt from it.
- **Finetuning:** continue training the model on a set of high-quality descriptions.
- Adapting is far cheaper than starting over. Huyen's illustration is ten examples and a weekend against a million examples and six months.
- Task-specific models keep one real advantage: they can be much smaller, hence faster and cheaper. Building or buying a model therefore stays a live decision.
- Applied example (not from the book): for a bot that drafts pull-request summaries, the prompt states the team's format, retrieval adds the linked ticket and the relevant wiki page, and finetuning would be worth considering only if the style still drifts after both.

### Factor 1: general-purpose capability
*Source: AI Engineering*

- Foundation models matter less for doing old tasks better than for doing **more tasks**, including ones nobody had considered. That expands both the user base and the demand.
- Since models write at or above typical human level for many purposes, any work that consists of communication can be at least partly automated: email, customer replies, explaining contracts.
- Image and video generation spreads the same effect to marketing, headshots, concept art and book illustration.
- There is a feedback effect: AI can synthesise training data, develop algorithms and write code, which helps to build stronger models.

### Factor 2: money followed ChatGPT
*Source: AI Engineering*

- Investment surged from venture capital and enterprises as applications became cheaper and faster to launch, which made returns look better.
- Matt Ross of Scribd reported that estimated AI costs for his use cases fell by two orders of magnitude between April 2022 and April 2023.
- Goldman Sachs Research projected AI investment nearing $100 billion in the US and $200 billion worldwide by 2025. For scale, Huyen notes that US public school spending is about $900 billion.
- FactSet counted roughly one in three S&P 500 companies mentioning AI on second-quarter 2023 earnings calls, about three times the year before. The plotted count goes from 58 to 177.
- WallStreetZen found an average share-price rise of 4.6% among companies that mentioned AI, against 2.4% for the rest. Huyen warns that this may be correlation: quick adopters may simply be better companies.
- Applied example (not from the book): a value investor should treat an AI mention on an earnings call as marketing until it appears in unit costs, retention or margins. A mention is free, so it carries little information.

### Factor 3: a low entry barrier
*Source: AI Engineering*

- Model APIs turn hosting and serving, a serious infrastructure job, into a single call.
- AI also lowers the coding barrier twice: it can write code for people without that background, and it takes instructions in ordinary language.
- Building the models themselves remains restricted to large corporations (Google, Meta, Microsoft, Baidu, Tencent), governments (Japan, the UAE) and well-funded startups (OpenAI, Anthropic, Mistral).
- In September 2022 Sam Altman said that for the vast majority of people the largest opportunity would be adapting such models to specific applications.
- *Note:* the entry barrier to a demo has collapsed; the barrier to an accurate, secure, maintainable product has not. The book makes this point itself when it reaches the last-mile problem.

### Evidence of speed
*Source: AI Engineering*

- Within two years, AutoGPT, Stable Diffusion's web UI, LangChain and Ollama each passed Bitcoin's repository in GitHub stars and were heading toward React and Vue.
- LinkedIn reported in August 2023 that profiles adding terms such as "Generative AI" and "*Prompts*" grew by an average of 75% a month.
- *Note:* stars measure curiosity, not production use. A star costs one click, and several early agent tools became famous well before they became dependable.

### Why the name "AI engineering"
*Source: AI Engineering*

- "ML engineering" was rejected as too weak to signal what changed, though Huyen accepts it as an umbrella for both kinds of work.
- Names ending in "Ops" (MLOps, AIOps, LLMOps) were rejected because the main activity is engineering the model's behaviour, not only running it.
- The deciding vote was a small survey: she asked 20 practitioners, and most preferred "AI engineering".

### Ask why before asking how
*Source: AI Engineering*

- For fun or learning, just build; several heads of AI told Huyen they encouraged this for upskilling. For a living, stop first, because a demo is easy and a profitable product is hard.
- She ranks reasons by level of risk, from survival down to curiosity:
  - **Existential threat:** competitors with AI could make you obsolete. This is most common in document-heavy fields (financial analysis, insurance, data processing) and creative ones (advertising, web design, image production). Such cases deserve top priority.
  - **Missed profit or productivity:** the usual motive. AI can cheapen user acquisition, improve retention, and help with leads, internal communication and competitor tracking.
  - **Fear of being left behind:** you do not yet know where AI fits. Chasing every trend is foolish, but Kodak, Blockbuster and BlackBerry show the cost of waiting. Exploring makes sense if you can afford it, often inside R&D; small startups may be unable to spare anyone.
- The reason also answers build or buy. When AI threatens your existence, avoid handing it to a competitor; when it is a productivity gain, a bought product may be cheaper and better.

### Do you need an LLM, or any model at all?
*Source: DMLS notes, adapted*

- **Use plain rules** when they already deliver most of the value. They are cheaper to run, test and explain.
- **Use a small traditional model** for repeated decisions about numbers or categories, such as fraud scores and demand forecasts, when you have good labelled data.
- **Use an LLM** when the input or output is open-ended language, or when you have no training data yet.
- Whichever you choose, ask what a mistake costs. Expensive errors need thresholds, fallbacks and people.
- Applied example (not from the book): validating a postal code is a rule. Predicting which deployments may be rolled back is a job for a small model. Explaining in plain English why one failed suits an LLM.

### Combine rules, small models and LLMs
*Source: DMLS notes*

- **Email filtering:** rules block known senders, and a model catches new patterns.
- **Loans:** a model scores risk, rules enforce policy, and a person reviews hard cases.
- **Support routing:** rules handle an explicit choice such as "billing", and a model handles free text.
- *Note:* the same mix works with LLMs. A small classifier can decide whether a request is in scope, an LLM can write the answer, and a rule can block anything that contains personal data.

### Start from the business result
*Source: DMLS notes*

- "Build a churn model" is a poor goal. "Cut churn by 2% next quarter by contacting customers at high risk" says what the prediction is for.
- Work down the chain: business goal, decision to improve, prediction needed, type of task, metric.
- Book example: to raise online sales, the decision is which products to show first, the prediction is the chance of a purchase, the task is ranking and the metric is conversion.
- If you can't say how a prediction changes a decision, don't build the model.
- Applied example (not from the book): for a rental property, the goal is fewer vacant days, the decision is the asking price, and the prediction is demand at each price.

### Decide the role of AI: three axes adapted from Apple
*Source: AI Engineering*

- **Critical or complementary:** would the app work without the AI? Face ID would not; Gmail without Smart Compose would. The more central the AI, the more accurate it must be, because users forgive errors in extras.
- **Reactive or proactive:** a chatbot answers when asked; Google Maps traffic alerts appear unasked. Reactive features usually need low latency. Proactive ones can be computed ahead, but have a higher quality bar, since nobody requested the interruption.
- **Dynamic or static:** Face ID keeps adjusting to a changing face, while object detection in Google Photos probably changes only with releases. Dynamic AI may mean a model finetuned for each user, or memory such as ChatGPT's; static AI usually shares a model across a group.
- Applied example (not from the book): an AI reviewer that comments on every pull request is complementary, proactive and static. That profile says latency hardly matters but false positives do: a few useless comments and the team mutes it.

### Decide the role of humans: from suggestions to autonomy
*Source: AI Engineering*

- **Human-in-the-loop** means people take part in the AI's decisions. In a support product there are three levels: AI drafts options for agents, AI answers simple requests and routes the rest, or AI answers everything.
- Microsoft's 2023 **Crawl-Walk-Run** framework sequences the change: at crawl, human involvement is mandatory; at walk, AI deals directly with internal staff; at run, automation increases, possibly reaching external users.
- Progress should be earned with data. If agents send 95% of AI suggestions for simple requests unchanged, those requests are candidates for direct handling.
- Applied example (not from the book): a cluster assistant first proposes manifest changes as pull requests, then auto-merges to a test namespace, and touches production only for change types with a long record of unedited approval. Argo CD's Git history supplies the evidence and the rollback.
- *Note:* a high acceptance rate can also mean reviewers have stopped reading. Sample accepted suggestions independently before removing the human.

### Defensibility: what stops others copying it
*Source: AI Engineering*

- Low barriers help competitors too. An application is a layer over a model, so a stronger model can **subsume** it. Early startups were jokingly called wrappers for that reason.
- Book example: a PDF-parsing product built on ChatGPT's weakness at PDFs loses its point when that weakness goes. It might survive on open source models, for customers who must host in-house.
- A venture partner said many startups could be single features of Google Docs or Microsoft Office. What if three engineers there copied one in two weeks?
- There are three sources of advantage. **Technology** is converging, because everyone uses similar models. **Distribution** favours large companies. **Data** is subtler: incumbents have more, but a startup that ships first can collect usage data and keep improving.
- Even usage data that cannot be trained on reveals behaviour and shortcomings, which guides later data collection. The common name for this loop is the **data flywheel**.
- Being a potential feature is not fatal: Calendly, Mailchimp and Photoroom (in which Huyen invested) could each have been a feature of a Google product. Startups often win by starting with something an incumbent overlooked.

### Set expectations as measurable thresholds
*Source: AI Engineering*

- The most important metric is business impact. For a support bot: the share of messages automated, extra volume handled, response speed gained and labour saved.
- Volume is not satisfaction, so customer feedback must be tracked alongside it.
- The **usefulness threshold** is how good the product must be before it is worth putting in front of customers. It combines four groups:
  - **Quality** of responses.
  - **Latency**, split into time to first token (TTFT), time per output token (TPOT) and total time. If humans now take a median hour to respond, almost any speed is acceptable.
  - **Cost** per inference request.
  - **Other concerns** such as interpretability and fairness.
- Applied example (not from the book): write the threshold as release criteria before building, for example "at least 90% correct component labels on 300 past tickets, p95 under 5 seconds, under one cent a ticket", and make CI fail when a prompt change misses it.

### Milestones and the last mile
*Source: AI Engineering*

- Start by testing existing models. If the goal is automating 60% of tickets and an off-the-shelf model already manages 30%, there is less work than from zero.
- Goals often move after that test, and cancelling is a legitimate result if reaching the threshold would cost more than it returns.
- The **last mile challenge**: early success misleads, because strong base models make demos quick. A weekend demo may need months or years to become a product.
- Ding et al. (2023), in the UltraChat paper, describe going from 0 to 60 as easy and 60 to 100 as exceedingly hard.
- LinkedIn (2024) reached 80% of the intended experience in one month, then needed four more to pass 95%, mostly on kinks and hallucinations; each extra 1% was discouragingly slow.

### Maintenance on a moving platform
*Source: AI Engineering*

- Building on foundation models means committing to fast change. Many changes help: longer context, better output, and cheaper, faster **inference** (computing an output from an input).
- A chart of price against MMLU accuracy from 2022 to 2024 shows the cost of a given capability falling steeply: models from 2023-2024 matched or beat earlier accuracy at a small fraction of the price.
- Good changes still cause trouble. A model hosted in-house to save money may become the expensive option once providers halve prices three months later, and a vendor you built around may run out of funding. Cost-benefit analysis has to be repeated.
- **Easier changes:** provider APIs are converging, so swapping calls is simple. Swapping behaviour is not, since prompts, workflows and data need adjusting; versioning and evaluation infrastructure make that bearable.
- **Harder changes:** regulation of compute, talent and data, which many countries treat as national security. GDPR compliance was estimated to cost businesses $9 billion, and access to GPUs can vanish overnight.
- **Potentially fatal changes:** intellectual property. If your model was trained on other people's data, will your product's IP stay yours? Game studios and other IP-heavy firms hold back for this reason.
- `[E]` the book cites the US October 2023 Executive Order as an example of limits on buying and selling compute. That order mainly set safety, reporting and agency duties; the restrictions on chip sales came from separate Commerce Department export-control rules updated that same month.
- Applied example (not from the book): place the model behind an interface you own, pin the model version, and store prompts in Git with an evaluation suite. A model upgrade then becomes a pull request with a visible score change, just like a dependency bump.

### Three layers, entered from the top
*Source: AI Engineering*

- **Application development** gives a model good prompts and context, and needs rigorous evaluation and good interfaces. It has seen the most activity in the two years before the book.
- **Model development** covers frameworks for modelling, training, finetuning and inference optimisation, along with dataset engineering. It needs evaluation as well.
- **Infrastructure** covers model serving, data and compute management, and monitoring.
- The advice is to begin at the application layer and go down only when a need forces you.

### What the repository data shows
*Source: AI Engineering*

- In March 2024 Huyen searched GitHub for AI repositories with 500 or more stars and found 920. Counts jumped in 2023, after Stable Diffusion and ChatGPT.
- Applications and application development grew most, infrastructure least. Her explanation is that serving, monitoring and resource management are the same needs as before.

### What did not change
*Source: AI Engineering*

- Business metrics must still be linked to model metrics, in both directions.
- Systematic experimentation remains, though the variables differ: hyperparameters before; models, prompts, retrieval algorithms and sampling settings now.
- Faster and cheaper inference, and feedback loops from production data, still matter. A decade of ML engineering lessons therefore carries over.
- Organisations vary: LinkedIn job titles from December 2023 show some merging the roles and others separating them. The roles overlap heavily, and some AI engineers have no ML background.

### Three differences
*Source: AI Engineering*

- **Less training, more adaptation:** someone else trained the model.
- **Bigger models:** more compute, higher latency, and so more pressure for efficiency and for people who can run large clusters. One Fortune 500 head of AI said his team could work with 10 GPUs but not 1,000.
- **Open-ended outputs:** flexible, but much harder to evaluate, which makes evaluation a far bigger problem.
- Compressed: the work is less about developing models and more about **adapting and evaluating** them.

### Two families of adaptation
*Source: AI Engineering*

- **Prompt-based techniques** leave weights alone and change instructions and context. They are easy to start, need little data and allow trying many models, which raises the odds of finding an unexpectedly good one. They may fall short on complex tasks or strict requirements.
- **Finetuning** changes weights. It is more complicated and needs more data, but can improve quality, latency and cost a great deal, and can teach tasks absent from the original training.

### Model development: training vocabulary
*Source: AI Engineering*

- **Training** always changes weights, but changing weights is not always training. **Quantization** lowers numerical precision and so alters weights without counting as training.
- **Pre-training** starts from random weights, usually on text completion for LLMs. It takes the most resources by far (up to 98% of compute and data for InstructGPT), so a small mistake is costly and few people have the skill.
- **Finetuning** continues from trained weights and normally needs fewer resources.
- **Post-training** is conceptually the same thing as finetuning. By usage, a model developer post-trains before release, for example to follow instructions, and an application developer finetunes afterwards.
- Pre-training and post-training are ends of one spectrum with similar tooling.
- Book example: a Business Insider writer said she trained ChatGPT on childhood journals. She had put them in the prompt, so technically she did prompt engineering.

### Model development: what is needed now
*Source: AI Engineering*

- **Modelling and training** uses tools like TensorFlow, PyTorch and Hugging Face's Transformers, plus knowledge of algorithms, network architectures, gradient descent, loss functions and regularisation.
- That knowledge is now helpful rather than mandatory. It widens your options and aids debugging, though Huyen acknowledges that many people would dispute the demotion.
- **Dataset engineering** means curating, generating and annotating data. Traditional ML mostly had close-ended tasks and tabular data, and focused on features. Foundation models use unstructured data and open-ended tasks, so the work becomes deduplication, tokenization, context retrieval, and removing sensitive or toxic content.
- Open-ended annotation is much harder: marking an email as spam is easier than writing a model essay.
- Many argue that as models become commodities, data is the main differentiator. Data needs fall from training to finetuning to prompting; knowing a model's training data also hints at its strengths and weaknesses.
- **Inference optimisation** was important and is now more so. Autoregressive models generate tokens in sequence: at 10 ms a token, 100 tokens take a second, far above the roughly 100 ms expected of ordinary internet applications.

### Application development: evaluation
*Source: AI Engineering*

- When many teams share a model, the difference between products has to come from the application layer: evaluation, prompt engineering and interface.
- **Evaluation** both reduces risk and finds opportunities. It runs from choosing a model, through measuring progress and deciding on release, to detecting issues in production.
- Close-ended tasks such as fraud detection have an expected answer to compare with. A chatbot prompt has too many acceptable replies to list.
- Technique also confounds comparison. At Gemini's December 2023 launch, Google reported Gemini Ultra at 90.04% on MMLU using a prompting method called CoT@32, ahead of ChatGPT's 5-shot result. With five examples each, GPT-4 scored 86.4% and Gemini Ultra 83.7%.
- `[E]` the book explains CoT@32 as showing Gemini 32 examples. As Google's technical report describes it, the 32 refers to sampled chain-of-thought answers combined by a vote when they agree enough, with a fallback otherwise; the example count stays at five. The book itself later describes the same evaluation as sampling 32 outputs per question, which contradicts the explanation given here. The lesson, that unequal methods make comparisons unfair, is unaffected. The book's own table also gives GPT-4 87.29% with CoT@32, so Gemini led when both used that method and trailed when both used plain 5-shot.
- Applied example (not from the book): comparing two models using a prompt tuned for one is like benchmarking two JSON libraries after configuring only one. Tune each within an equal budget, or report both conditions.

### Application development: prompts and context
*Source: AI Engineering*

- **Prompt engineering** draws desired behaviour from inputs alone. Gemini Ultra's jump from 83.7% to 90.04% shows how much the method matters.
- The work is not only wording instructions; it includes supplying context, tools and, for long tasks, a way to manage memory.

### Application development: interface
*Source: AI Engineering*

- An **AI interface** is how end users reach the application. Formerly only organisations able to build models could build AI features, usually inside existing products: fraud checks in Stripe, Venmo and PayPal, recommendations in Netflix, TikTok and Spotify.
- Now anyone can ship standalone products (ChatGPT, Perplexity) or embed them (Copilot in VSCode, Grammarly in the browser, Midjourney in Discord).
- Common forms are web, desktop and mobile apps (Streamlit, Gradio and Plotly Dash are popular for quick web versions); browser extensions; chatbots in Slack, Discord, WeChat or WhatsApp; and plug-ins to products such as VSCode, Shopify and Microsoft 365. Those plug-in APIs can also be used by agents.
- Voice and embodied interfaces (augmented and virtual reality) are alternatives to chat.
- Conversational interfaces make feedback easy to give and hard to extract, because it is buried in natural language.

### AI engineering versus full-stack engineering
*Source: AI Engineering*

- The interface emphasis brings the job closer to full-stack work, and tooling is following: Python still leads, with growing JavaScript support through LangChain.js, Transformers.js, OpenAI's Node library and Vercel's AI SDK.
- Full-stack engineers have the edge of turning ideas into demos, collecting feedback and iterating quickly.
- The workflow has reversed, as Shawn Wang argued in 2023. ML engineering went data, then model, then product. AI engineering can go **product, then data, then model**, investing in the later stages only once the product shows promise.
- AI engineers therefore take part in product decisions more than ML engineers did. Anton Bacaj calls the discipline software engineering with AI models added to the stack.
- *Note:* "product first" should not become "evaluation later". Without even a small set of scored examples, fast iteration cannot distinguish progress from random variation.

### The short version

- Renting a model is easy, so the hard part has moved to choosing a worthwhile problem and proving that the result works.
- Set the bar as numbers before you start. A demo shows that something is possible, not that it is reliable.
- Give the AI more freedom only as evidence accumulates.

### Recall questions

- What did the Air Canada case show about who is responsible for a chatbot's answer?
- Which three axes describe the role AI plays in a product?
- Why does the last stretch of quality take longer than the first version?

## Where AI Is Useful

> What do people actually build with AI, and where does it work well enough to rely on?

### Why categories disagree
*Source: AI Engineering*

- The space is too large to list: a directory site counted 16,814 AI tools for 14,688 tasks and 4,803 jobs in mid-September 2024.
- AWS sorts enterprise uses into three groups: customer experience, employee productivity and process optimisation.
- A 2024 O'Reilly survey used eight: programming, data analysis, customer support, marketing copy, other copy, research, web design and art.
- Deloitte sorts by value captured: lower cost, better process efficiency, growth, faster innovation. Gartner adds **business continuity**, meaning survival; 7% of 2,500 executives surveyed in 2023 gave it as their motive.

### Occupational exposure to AI
*Source: AI Engineering*

- Eloundou et al. (2023) call a task **exposed** if AI, or software built on it, can cut its completion time by at least half. An occupation's exposure is the share of its tasks that qualify, so 80% exposure means 80% of tasks.
- By human annotation, direct exposure to the model alone was highest for interpreters and translators (76.5%), survey researchers (75.0%), and poets, lyricists and creative writers (68.8%).
- Under the two measures that count AI-powered software, figures rise. Survey researchers reach 84.4% on the middle measure, and 15 occupations are rated fully exposed on the broadest, including mathematicians, tax preparers, quantitative analysts, writers and web designers.
- `[E]` the text puts interpreters and translators among occupations at or near 100% exposure, but the figures it reproduces show them at 76.5% and 82.4%, and they are missing from the examples listed at 100%.
- Cooks, stonemasons and athletes show no exposure. Huyen reads the study as a map of what AI does well: language and symbol work, not physical work.

### Her own sample and the eight groups
*Source: AI Engineering*

- Evidence base: interviews with 50 companies, more than 100 case studies, and 205 open source applications that had at least 500 GitHub stars.
- The resulting groups are coding, image and video production, writing, education, conversational bots, information aggregation, data organisation and workflow automation. One application may belong to several.
- Among the open source projects, coding leads with 30.4%, then conversational bots 26.5%; information aggregation and image/video tie at 12.7%, and workflow automation has 11.3%. Writing (3.4%), data organisation (1.5%) and education (1.5%) are small.
- Small shares do not mean low demand; builders in those areas may just keep their products closed because they suit enterprise sale.

### Enterprises start where failure is cheap
*Source: AI Engineering*

- Companies favour lower risk, so internal tools ship before customer-facing ones. A 2024 a16z report found that among enterprises experimenting with a use case, 62% had deployed text summarisation and 60% internal knowledge management, against 39% each for external chatbots and recommendation algorithms.
- Internal projects build skill while limiting exposure to privacy problems, compliance trouble and public disasters.
- Many production applications also stay **close-ended**, such as classification, even though the models are open-ended. Closed outputs are easier to evaluate, so their risk is easier to estimate.
- Applied example (not from the book): label incoming bug reports by component before trying to auto-answer them. The first has a small answer set you can score against history; the second has none.
- Huyen expects the eventual dominant use to be a surprise, as social media was for the early internet.

### Where AI helps most: coding
*Source: AI Engineering*

- Coding tops several surveys for two reasons: models are good at it, and the first AI engineers were programmers who knew the pain points.
- Commercial evidence: GitHub Copilot passed $100 million in annual recurring revenue two years after launch; in August 2024 Magic raised $320 million and Anysphere $60 million. The open source projects gpt-engineer and screenshot-to-code each reached 50,000 stars within a year.
- Specialised tools cover narrower jobs: extracting structured data from pages and PDFs, turning English into code or queries (DB-GPT, SQL Chat, PandasAI), rendering a screenshot as a web page, translating between languages or frameworks (GPT-Migrate), documentation (Autodoc), tests and commit messages (AI Commits).
- `[E]` the book lists PentestGPT as a test-creation tool. It is a penetration-testing assistant, meaning security testing, not a generator of unit or acceptance tests.
- On replacement, opinions span a spectrum. NVIDIA's Jensen Huang argues children need no longer learn to code; AWS chief Matt Garman, in a leaked recording, said most developers may stop coding while their job changes rather than disappears; many engineers insist they are irreplaceable, partly for emotional reasons.
- McKinsey measured time saved by task: 45-50% on documentation, 35-45% on code generation, 20-30% on refactoring, under 10% on highly complex work.
- `[E]` the text turns this into doubled productivity for documentation and 25-50% for both generation and refactoring. The conversion is off for generation: cutting time by 35-45% means about 54-82% more output per hour, since productivity is 1 / (1 − time saved). The 25-50% range fits only refactoring (about 25-43%).
- Tool builders told Huyen that AI does frontend much better than backend work.
- She concludes that whatever happens to the job title, fewer engineers can do more, and outsourcing is vulnerable because outsourced work tends to be simple and non-core.

### Image and video production
*Source: AI Engineering*

- The same probabilistic behaviour that harms factual reliability helps creative work, where variety is wanted.
- Examples: Midjourney for images, Adobe Firefly for photo editing, and Runway, Pika Labs and Sora for video. Midjourney reached $200 million in annual recurring revenue at a year and a half old, and in December 2023 half of the App Store's top ten free graphics apps had AI in their names.
- Attitudes changed quickly: Facebook banned accounts with AI-generated profile photos in 2019, and by 2023 social apps were offering tools to create them.
- Enterprises use it for advertising: drafts, brainstorming, many variants to test against each other, and seasonal or regional versions such as autumn leaves or snow. Marketing averages 11% of company budgets (a 2017 figure), so savings count.

### Writing
*Source: AI Engineering*

- Writing fits AI for three reasons: it is frequent, it is tedious, and people tolerate mistakes because a poor suggestion can be ignored.
- Noy and Zhang (2023) at MIT gave occupation-specific tasks to 453 college-educated professionals and gave half of them ChatGPT. Time fell 40% on average and quality rose 18%.
- The gap between workers narrowed, so those who write less comfortably gained most. Treated workers were 2 times as likely to report using the tool in their job two weeks later, and 1.6 times two months later.
- Consumers use it to soften angry emails and expand bullets into prose; Google Docs, Notion, Gmail and Grammarly build it in. A children's reading app generates stories around the words a child finds hard.
- Enterprises use it for sales outreach, web content, product descriptions and performance reviews, with HubSpot and Salesforce offering tools.
- Abuse follows the same ease. In 2023 the New York Times described Amazon flooded with poor AI travel guides with generated author bios and reviews.
- NewsGuard found nearly 400 ads from 141 well-known brands on junk AI-generated sites in June 2023; one site published 1,200 articles a day. Models do SEO well, perhaps because their training data is full of it.
- Huyen fears a bleak, mostly generated web, and guesses that readers will retreat to people and brands they already trust.

### Education
*Source: AI Engineering*

- New York City and Los Angeles school systems banned ChatGPT over cheating, then reversed within months. Huyen prefers using it to teach.
- Her argument is about **personalisation**: advertising adapts to the individual while lessons rarely do. AI can read material aloud, use animals as examples for a child who loves them, or turn equations into code for someone who reads code better.
- Duolingo researchers Pajak and Bicknell (2022) rank four stages of course creation (curriculum design, raw content, exercises, lesson personalisation); AI's contribution grows at each stage and peaks at personalisation, while human effort shrinks.
- Other uses: writing and marking quizzes, debate practice, role-play for languages, Khan Academy's assistants for students and teachers, and exercises where students find faults in AI-written essays.
- Incumbents can lose badly. Chegg's share price dropped from $28 at ChatGPT's launch in November 2022 to $2 in September 2024.
- Her balance: AI may replace skills, but it can also tutor someone to the point where they outgrow it.
- *Note:* the book mentions "auditory learners". Research has found little support for matching teaching to a learning style; adapting to interest, pace and prior knowledge rests on firmer ground.
- Applied example (not from the book): a parent cutting back on a child's YouTube time could have a model write ten-minute read-aloud stories using the week's difficult words, checking each before use. This replaces passive viewing with something finite that an adult reviews.

### Conversational bots
*Source: AI Engineering*

- Consumer bots inform, explain, brainstorm and act as companions or therapists; digital partners became popular quickly, and some people already talk more to bots than to humans.
- Researchers have used groups of bots to simulate a society and study social dynamics (Park et al., 2023).
- For enterprises, customer support bots are the most common, promising lower costs and faster replies. **Product copilots** guide users through painful work such as insurance claims, tax or policy lookup.
- Text is only one interface. Voice assistants are older, and 3D characters appear in games and retail. Smarter **non-player characters**, demonstrated by NVIDIA with Inworld and Convai (which Huyen advises), could replace scripted dialogue in games like The Sims and Skyrim.

### Information aggregation
*Source: AI Engineering*

- The need comes from overload: email, Slack, news. In a 2023 Salesforce survey, 74% of generative AI users used it to condense complex ideas and summarise.
- **Talk-to-your-docs** describes conversational retrieval over your own contracts, disclosures or papers.
- Book example: Instacart's internal prompt marketplace found one of its most popular templates was "Fast Breakdown", which turns meeting notes, emails and Slack threads into facts, open questions and action items. Those items can then flow into a tracker with owners assigned.
- Huyen expects leaner organisations, because passing information up and down is a large part of middle management's load.
- Applied example (not from the book): after an incident, a job can combine the chat thread, Loki log extracts and the deploy history into a draft timeline with unresolved questions marked, which a responder then corrects.

### Data organisation
*Source: AI Engineering*

- Photos, videos, logs and PDFs are unstructured or semi-structured and keep growing, so the value lies in making them searchable later.
- AI can describe images in text, match text queries to pictures as Google Photos does, or generate an image when none matches. Huyen's library of over 40,000 photos would be unsearchable otherwise.
- It also helps analyse data: writing visualisation code, spotting outliers, forecasting revenue and explaining confusing charts.
- Enterprises extract structure from documents, from simple (receipts, licences, email footers) to hard (contracts, charts). One forecast has this industry at $12.81 billion by 2030, growing 32.9% a year.

### Workflow automation and agents
*Source: AI Engineering*

- Automation is presented as the end goal. Consumers would hand over bookings, refunds and forms; enterprises would hand over leads, invoices, reimbursements and data entry.
- AI can also label or synthesise data that improves AI, with people refining the labels.
- Useful tasks need outside tools. Booking a restaurant may need search, phone and calendar access. An AI that can plan and use tools is an **agent**.
- Huyen calls the interest close to obsession but partly justified by the potential productivity.

### The short version

- The strongest uses so far are coding, writing, search over documents and support.
- Companies start with internal tools, where a mistake is cheap.
- How exposed a job is to AI says which tasks may change. It doesn't say that the job will disappear.

### Recall questions

- Which kinds of application dominate, and why might surveys disagree?
- Why do companies release internal tools first?
- Which coding tasks gain most from AI, and which gain least?

## Why Models Behave as They Do

> Why does a model that sounds so capable contradict itself and make things up? The answers explain most of what evaluation has to catch.

### Design decisions with downstream effects
*Source: AI Engineering*

- You can use a foundation model without knowing how to train one, but a high-level understanding helps you choose a model and adapt it. Huyen covers only decisions whose effects reach the application.
- Developers disclose less and less, and those who know the details are often bound by confidentiality. Differences between models can still usually be traced to **training data**, **architecture and size**, and **post-training**.
- **Pre-training** makes a model capable without making it safe or pleasant to use. **Post-training** aligns it with human preference, which raises the question of what such preference is and how to express it mathematically.
- **Sampling**, how a model picks an output from all the options, is Huyen's favourite topic here and in her view one of AI's most underrated ideas. It helps explain inconsistency and hallucination, and tuning it is a cheap way to improve results.

### Tokens are the unit a model works in
*Source: AI Engineering*

- A **token** may be a character, a whole word or a piece of a word, depending on the model. It matters because prices, context limits and speed are all counted in tokens.
- **Tokenization** is the step that splits text into tokens. A model's **vocabulary** is the full set of tokens it can use. Both are choices made by the model's developer.
- Book example: GPT-4 splits "I can't wait to build AI applications" into nine tokens, with "can't" becoming two of them ("can" and "'t").
- Rule of thumb for GPT-4: a token averages about three quarters of a word, so 100 tokens is roughly 75 words.
- Vocabulary sizes differ by model: 32,000 for Mixtral 8x7B against 100,256 for GPT-4.
- In non-English languages, even one Unicode character can take several tokens, an early hint that the English rule of thumb does not transfer.
- Applied example (not from the book): a token budget check in an API gateway should call the provider's tokenizer rather than count words, because source code, JSON and Vietnamese text all have different token-to-word ratios from English prose.

### Generation as completion
*Source: AI Engineering*

- A model is **generative** when its outputs are open-ended: a finite vocabulary can be combined into unlimited outputs.
- A useful mental model is a **completion machine**: give it text, and it continues the text. Given the opening of Hamlet's soliloquy, it supplies the rest of the line.
- Many tasks can be disguised as completion. Translation becomes finishing "How are you in French is …"; spam detection becomes finishing a question-and-answer template whose answer slot is blank.
- Completions are probabilistic guesses with no guarantee of truth. Huyen treats this one property as the source of both the appeal and the frustration of working with these models.
- Completing is not conversing: a pure completion model may answer a question by adding another question. Making it respond helpfully is the job of post-training, taken up in *Why Models Behave as They Do*.

### A model knows what its data contained
*Source: AI Engineering*

- A model without Vietnamese in its training set cannot translate into Vietnamese, and an image classifier shown only animals will do badly on plants.
- Improving on a task usually means adding data for that task, but collecting it at scale is expensive, so developers use what is available rather than what they want.
- Applied example (not from the book): if a coding assistant writes confident but outdated calls to your internal Kotlin library, the likely cause is simply that the library never appeared in training. The remedy is to supply its API docs as context, not to repeat the request more firmly.

### The quality gap
*Source: AI Engineering*

- On MMLU, a benchmark of about 14,000 multiple-choice questions over 57 subjects, GPT-4 scored 85.5% in English but 62.0% in Telugu. The non-English versions were machine-translated, so some of the gap may come from translation errors.
- Yennie Jun gave GPT-4 six Project Euler problems in several languages. It succeeded in English over three times as often as in Armenian or Farsi, and failed all six in Burmese and Amharic.
- Scarcity explains much of this: GPT-4's three weakest MMLU languages (Telugu, Marathi, Punjabi) are among the most under-represented. Huyen adds that a language's structure and culture may also make it harder to learn.
- Behaviour can differ as well as skill. In April 2023 NewsGuard asked ChatGPT-3.5 for misinformation about China: in English it refused six of seven prompts, while in simplified and traditional Chinese it complied with all seven. The cause is unknown; Huyen guesses at bias or gaps in pre-training or alignment data.

### The cost and latency gap
*Source: AI Engineering*

- Price and speed depend on tokens, and tokenizers are much less efficient for some languages. On MASSIVE, a set of one million short texts in 52 languages, the median length was 7 tokens in English, 32 in Hindi and 72 in Burmese.
- The same content in Burmese therefore takes GPT-4 about ten times as long and costs about ten times as much on per-token pricing.
- Models focused on other languages have appeared in response: ChatGLM, YAYI and Llama-Chinese for Chinese, CroissantLLM for French, PhoGPT for Vietnamese and Jais for Arabic.

### What it fixes
*Source: AI Engineering*

- A pre-trained model has two problems: it is optimised for **completing** text rather than conversing, and it reflects the web, so it may be racist, sexist, rude or wrong.
- Two steps usually follow. **Supervised finetuning (SFT)** trains on good instruction data. **Preference finetuning** steers outputs towards what people prefer, typically with reinforcement learning.
- Methods for the second step include **RLHF** (GPT-3.5, Llama 2), **DPO** (Llama 3) and **RLAIF**, which uses AI feedback and may be used by Claude.
- Pre-training optimises the quality of each token; post-training optimises the quality of the **whole response**, which is what users notice. One analogy compares pre-training with reading and post-training with learning to use what was read.
- It takes few resources (2% of InstructGPT's compute), so Huyen describes it as unlocking ability that was already there but hard to reach by prompting.
- "Instruction finetuning" sometimes means SFT alone and sometimes both steps, so the book avoids it.
- A popular meme shows the sequence as the monster Shoggoth: pre-training gives an untamed creature, SFT makes it socially acceptable, and preference finetuning adds a smiley face. The joke makes a serious point, since the mask sits on top of the original model.

![How a model is made: pre-training on web text gives knowledge, supervised finetuning teaches it to answer, preference finetuning teaches it which answers people like, and your application supplies the instructions and context.](./images/model-stages.png)

### Supervised finetuning and demonstration data
*Source: AI Engineering*

- Given "How to make pizza", a completion model may add "for a family of six?", continue with more questions, or give instructions. All are valid completions; only the last helps.
- **Demonstration data** consists of (prompt, response) pairs showing the wanted behaviour, also called **behaviour cloning**. It should cover the range of tasks you expect.
- InstructGPT's prompts were 45.6% generation, 12.4% open question answering and 11.2% brainstorming, with chat, rewriting, summarisation, classification and extraction among the rest.
- Writing good answers takes judgement. About 90% of InstructGPT's labellers had a college degree and over a third a master's.
- One pair can take up to 30 minutes. At $10 each, its 13,000 pairs would cost $130,000 before design, recruitment and quality control.
- LAION used volunteers instead: 13,500 people produced 10,000 conversations, with 161,443 messages in 35 languages and 461,292 ratings. In a survey 90% of them identified as male, so the "human preference" captured was narrow.
- For Gopher, DeepMind mined web text shaped like alternating short paragraphs from speakers A and B. AI-generated data is another alternative.
- You could train on demonstrations from scratch, but starting from a pre-trained model has usually worked better.
- Applied example (not from the book): merged pull-request reviews are demonstration data if you select them. A set of comments that led to a code change teaches better reviewing than a dump of all comments, most of which are approvals.

### Preference finetuning and its impossible goal
*Source: AI Engineering*

- SFT teaches a model to converse but not **which** conversations to have. Refusing to help hijack a plane is an easy case; abortion, gun control or disciplining children are not.
- Any answer on a contested topic will upset someone, while heavy censorship makes a model dull. Fear of bad output can block releases altogether.
- Huyen calls the goal ambitious and perhaps impossible: it assumes that a universal human preference exists and can be encoded.
- Misalignment is occasionally useful, for instance in building a convincing misinformation model to study the risk.

### Reading in parallel, writing in sequence
*Source: AI Engineering*

- **Prefill** processes the whole input in parallel and builds the state needed for the first output token, including key and value vectors for all input tokens.
- **Decode** then generates output tokens one by one.
- The contrast between parallel and sequential phases motivates much of the work in *Making Inference Fast and Cheap*.

### From logits to probabilities
*Source: AI Engineering*

- A neural network computes probabilities for possible outcomes. A spam filter has two outcomes and you decide with a threshold; a language model has one per vocabulary token.
- The raw outputs are **logits**, one per token. They can be negative and do not sum to one. **Softmax** converts them: `p_i = exp(x_i) / sum of exp(x_j) over all j`.
- **Greedy sampling** always takes the most likely outcome. It suits classification but makes dull text.
- Sampling from the distribution instead means that if "red" has 30% and "green" 50%, they appear 30% and 50% of the time.

### Temperature
*Source: AI Engineering*

- **Temperature** divides the logits before softmax: `x_i / T`. High values flatten the distribution and give rare tokens a chance; low values concentrate it on the favourite.
- Book example: with logits [1, 2] for A and B, T = 1 gives B 73%, T = 0.5 gives 88%, and below about 0.1 the model almost always picks B.
- The trade is creativity against coherence, or consistency against dullness. At low temperature a model says its favourite colour is green; only when less likely words get a chance can it produce something more poetic.
- Providers usually allow 0 to 2, and 0.7 is a common suggestion for creative work.
- Zero is a convention, since you cannot divide by it: the model simply takes the largest logit (an arg max).
- Applied example (not from the book): use temperature 0 to extract fields from invoices, and a higher one when generating varied inputs for a property-based test, where repetition is the thing to avoid.

![The same four candidate tokens at temperatures 0.3, 1 and 2. The top token's probability falls from 96% to 63% to 44% as temperature rises.](./images/temperature.png)

### Logprobs
*Source: AI Engineering*

- **Logprobs** are probabilities on a log scale. They reduce **underflow**: with 100,000 tokens, many probabilities are too small to store and would round to zero.
- They help with classification, evaluation and debugging. If a model's probabilities look random, it has not learned much.
- Many providers hide or limit them, probably because they make copying a model easier. At the time of writing OpenAI showed at most the 20 likeliest tokens and Anthropic none.
- Applied example (not from the book): in a ticket router, compare the logprobs of the top two labels. If they are close, send the ticket to a person, which gives a cheap confidence signal without asking the model how sure it is.

### Top-k
*Source: AI Engineering*

- **Top-k** keeps only the k highest logits and applies softmax to those. Typical values run from 50 to 500. A smaller k is more predictable and less interesting.
- Huyen's stated motive is saving computation, because softmax over a large vocabulary needs two passes.
- *Note:* for modern models that softmax is a tiny part of the total cost. The more important effect is on quality: cutting the long tail stops an absurd token being chosen occasionally.

### Top-p (nucleus sampling) and min-p
*Source: AI Engineering*

- A fixed k ignores context: a yes/no question needs two candidates, "what is the meaning of life?" needs many.
- **Top-p** takes the most likely tokens until their probabilities add up to p, usually 0.9-0.95. Book example: with yes 60%, maybe 31% and no 8%, p = 90% keeps two tokens and p = 99% keeps three.
- It does not necessarily save computation. In theory its benefits look small, yet it works well in practice, which explains its popularity.
- **Min-p** sets the minimum probability a token must have to be considered.

### Stopping conditions
*Source: AI Engineering*

- Long outputs cost time and money, and can annoy users. You can cap the number of tokens, which may cut a sentence, or use **stop tokens** or stop words, such as the end-of-sequence token.
- Stopping early can break formats: JSON loses its closing brackets.
- Applied example (not from the book): check the API's finish reason before parsing. "Stopped because of the length limit" is a different failure from "produced invalid JSON", and it needs a higher limit, not a retry.

### Greedy decoding, beam search and seeds
*Source: earlier notes*

- **Greedy decoding** always takes the most likely token. It is simple and repeatable, but tends to be dull and repetitive.
- **Beam search** keeps several candidate sequences and picks the most likely one overall. It costs more, and its candidates are often alike.
- A **fixed seed** makes sampling repeatable where the provider supports it, though hosted models may still vary.
- *Note:* none of these makes an answer true. They only make the choice more predictable.

### Several outputs instead of one
*Source: AI Engineering*

- **Test time compute** means using more computation per query at inference, most simply by generating several responses and keeping the best. "Test time" is researchers' word for inference; reviewers found the term confusing.
- **Beam search** is more selective than independent samples: it keeps a fixed number of the most promising partial sequences at every step.
- Diversity raises the chance that one candidate is good, so vary the sampling settings.
- Two outputs cost about twice as much as one, although the input may be processed once and shared.
- *Note:* the book treats this mainly as many parallel outputs. Models that spend extra tokens reasoning at length within a single answer are another form of the same idea, and one that late-2024 readers were only starting to meet.

### Ways to choose the winner
*Source: AI Engineering*

- **Let users choose** among the candidates shown.
- **Highest probability:** the probability of a sequence is the product of its token probabilities, for example 0.2 × 0.1 × 0.3 = 0.006 for "I love food". On a log scale, that becomes a sum. Because long sequences accumulate lower totals, use the **average logprob**; OpenAI's `best_of` option worked that way.
- `[E]` the printed formula writes the second factor as p(I | love). It should be p(love | I), the later word given the earlier one, as the surrounding text says.
- **Reward model or verifier:** Nextdoor (2023) found its reward model to be the key to improvement. OpenAI's verifiers for maths (Cobbe et al., 2021) gave about the same gain as a model 30 times larger.
- **Heuristics:** choose the shortest answer, or keep generating until the SQL is valid.
- **First valid response:** Kittipat Kampa's team at TIFIN runs several requests in parallel and shows the first one that finishes and is valid, which uses extra compute to cut latency.
- **Most common answer**, or **self-consistency** (Wang et al., 2023), suits tasks with exact answers. Google sampled 32 outputs per MMLU question for Gemini.
- Applied example (not from the book): when generating a bug fix, the existing test suite is the verifier. Generate five patches, discard those that fail, and review the smallest that passes.

### How far does it scale?
*Source: AI Engineering*

- OpenAI's maths experiment improved up to 400 samples and then declined, perhaps because more samples raise the chance of an answer that fools the verifier.
- Stanford's "Monkey Business" study (Brown et al., 2024) reached a different conclusion: problems solved often rose log-linearly from 1 to 10,000 samples.
- DeepMind (Snell et al., 2024) argues that more inference compute can beat more parameters. Huyen doubts that anyone samples 400 outputs in production, given the cost.

### Robustness
*Source: AI Engineering*

- A **robust** model does not change much with small input changes. The less robust it is, the more extra samples help.
- Book example: in one of Huyen's projects a model read information from product images only half the time, claiming that the rest were blurry. Trying three times succeeded for most images.
- She adds that the best treatment for a brittle model is to replace it.

### Two reasons to need them
*Source: AI Engineering*

- **The task itself is structured.** **Semantic parsing** turns natural language into machine-readable form, such as text-to-SQL or text-to-regex. Classification belongs here too, since outputs must be valid classes.
- **Another program reads the result.** An email needs no structure, but the application sending it may want JSON with a title and body. This is vital for agents, whose outputs become tool inputs.
- Tools include guidance, outlines, instructor and llama.cpp. OpenAI was first to offer a JSON mode in a text generation API.
- **JSON mode** usually guarantees valid JSON, not correct content, and output cut off at the token limit may still not parse.
- Techniques fall into two groups. Prompting, post-processing and test time compute are bandages for a model that is nearly there; constrained sampling and finetuning are the intensive treatment.

### Prompting for format
*Source: AI Engineering*

- Ask first. Success depends on the model's instruction-following ability and on clarity. Huyen has seen valid JSON rates from 0% to the high 90s.
- Even a few percent of failures may be unacceptable. A second model call can validate or repair the output, at least doubling the queries, with matching cost and latency.

### Post-processing
*Source: AI Engineering*

- Models, like students, repeat the same mistakes, so a script can fix common ones, such as a missing closing bracket.
- Book example: LinkedIn's defensive YAML parser raised correct output from 90% to 99.99%. The team chose YAML over JSON because it is less verbose and uses fewer tokens.
- It works only when errors are small and predictable.
- `[E]` the book dates the LinkedIn article 2020 while describing GPT-4, released in 2023. The account belongs to 2024.

- Original example: validate the reply, tell the model why it was rejected, and give up loudly.

```typescript
// Validate, retry with the reason, then fail loudly. `callModel` is whatever client you use.
type Triage = { severity: "low" | "high"; summary: string };

function parseTriage(text: string): Triage {
  const value = JSON.parse(text);
  if (value.severity !== "low" && value.severity !== "high")
    throw new Error(`severity must be "low" or "high", got ${value.severity}`);
  if (typeof value.summary !== "string" || value.summary.trim() === "")
    throw new Error("summary must be a non-empty string");
  return { severity: value.severity, summary: value.summary };
}

async function triage(
  ticket: string,
  callModel: (prompt: string) => Promise<string>,
  maxAttempts = 3,
): Promise<{ result: Triage; attempts: number }> {
  let feedback = "";
  for (let attempts = 1; attempts <= maxAttempts; attempts++) {
    const reply = await callModel(
      `Return JSON with "severity" (low or high) and "summary".\nTicket: ${ticket}${feedback}`,
    );
    try {
      return { result: parseTriage(reply), attempts }; // log attempts: a rising number is a warning
    } catch (error) {
      feedback = `\nYour last reply was rejected: ${(error as Error).message}`;
    }
  }
  throw new Error(`No valid reply after ${maxAttempts} attempts`);
}
```

### Constrained sampling
*Source: AI Engineering*

- **Constrained sampling** filters the logits so that only tokens allowed by the format remain, then samples among those.
- A list of options is easy to enforce. Formats like JSON need a **grammar** defining what may follow at each step; after an opening brace, for example, another cannot come directly unless it is inside a string.
- Every format needs its own grammar, so use is limited to supported ones, and checking adds latency. Critics would rather invest in training models to follow instructions.

### What probabilistic means
*Source: AI Engineering*

- Ask a friend twice for the best cuisine and you get the same answer. A model that gives Vietnamese cuisine 70% and Italian 30% will answer accordingly, changing between runs. **Deterministic** means no random variation.
- Models aggregate the opinions of masses of people, so anything with non-zero probability can be generated, however wrong.
- The same feature helps creative work and hurts almost everything else. Huyen went through three months of one AI company's support requests and found that a fifth concerned inconsistency.

### Inconsistency: two kinds
*Source: AI Engineering*

- **Same input, different outputs.** ChatGPT gave one essay 3/5 and then 5/5 for the same prompt.
- Remedies: cache answers, fix temperature, top-p and top-k, and fix the **seed** of the random number generator.
- Complete consistency is still not guaranteed, because hardware differs in how it executes and rounds. With a hosted API, control over that belongs to the provider.
- Fixed settings do not create trust. Huyen compares them to a teacher who grades consistently only when sitting in one particular room.
- **Slightly different input, very different outputs.** A stray capital letter can change the answer. Fixed settings do not help here; careful prompts and memory systems do.
- Applied example (not from the book): test for the second kind by running the same case with changed whitespace, order and casing, and requiring equivalent results. This is metamorphic testing, and it finds fragility that repeated runs of one input hide.

### Hallucination: why it matters
*Source: AI Engineering*

- **Hallucination** is a response not grounded in fact. It rules out uses that depend on facts: in June 2023 a law firm was fined for filing fictitious legal research produced with ChatGPT.
- It is older than LLMs, having been discussed for text generation since at least 2016. Randomness alone does not explain it: sampling picks among probable options, but why would something never seen be probable? Two hypotheses follow.
- In a July 2023 panel, Huyen, Drew Houston of Dropbox and Harrison Chase of LangChain agreed that hallucination was the biggest blocker for many enterprise uses.

### Hypothesis 1: self-delusion
*Source: AI Engineering*

- Ortega et al. (DeepMind, 2021) suggest that a model cannot tell the data it was **given** from the data it **generated**. If it begins by calling Chip Huyen an architect, it then treats this as established and builds on it.
- Book example: LLaVA-v1.5-7B took a shampoo bottle for milk and then listed milk among the ingredients it read from the label.
- Zhang et al. (2023) call this **snowballing hallucination**. GPT-4 wrongly said 9677 is not prime and justified it as 13 × 745; asked separately whether 9677 is divisible by 13, it correctly said no. An early error can thus cause failure on questions the model could answer.
- Proposed mitigations: use reinforcement learning to separate prompts (observations) from generated tokens (actions), and include factual and counterfactual signals in supervised training.
- Applied example (not from the book): asking for the verdict before the reasoning invites snowballing, since the rest of the answer defends the first word. Ask for evidence first, then the conclusion, and verify in a fresh session.

### Hypothesis 2: mismatched knowledge
*Source: AI Engineering*

- Leo Gao of OpenAI argues that SFT teaches hallucination. If labellers write answers using knowledge the model lacks, the model learns to state things it does not know.
- Including all the knowledge behind each answer would solve this in theory but is impossible in practice.
- John Schulman, an OpenAI co-founder, agrees and believes models know whether they know something. If so, two remedies follow: **verification**, asking for the sources of an answer, and a better **reward function** that punishes invention more heavily.
- Huyen notes that this belief is itself a big claim.
- The two hypotheses are complementary: one blames self-supervision, the other supervision.

### Mixed evidence and practical steps
*Source: AI Engineering*

- Schulman said RLHF reduces hallucination, but the InstructGPT paper shows the reverse. The rate was 0.414 for the original GPT model, 0.078 after SFT and 0.172 after SFT plus RLHF. Labellers still preferred the RLHF model overall.
- *Note:* in the same results the RLHF model did much better on TruthfulQA (0.413 against 0.206), so "more hallucination" depends on which measure is used.
- Prompts help somewhat: ask for truthful answers and permit "I don't know". Shorter answers leave less room for invention.
- Detection is hard, much as it is hard to tell when a person is lying. *Choosing How to Measure* takes it up.
- Applied example (not from the book): have a wiki assistant quote the page and heading behind each claim, and check by code that the heading exists. This moves part of the problem from trust to an ordinary assertion.

### The race for longer context
*Source: AI Engineering*

- **Context length** limits how much a prompt can contain. It grew 2,000-fold in about five years, from GPT-2's 1K tokens (February 2019) to Gemini 1.5 Pro's 2M (May 2024).
- For scale: 100K tokens holds a moderate-sized book, Huyen's own book is about 120,000 words or 160,000 tokens, and 2M tokens holds about 2,000 Wikipedia pages or a fairly complex codebase such as PyTorch.
- `[E]` The text gives 1K, 2K and 4K for the "first three generations" of GPT. By its own chart those belong to GPT-2, GPT-3 and GPT-3.5. The original GPT had 512.

### A long prompt isn't read evenly
*Both books*

- Both books cite Liu et al.: models use information at the start and end of a long prompt better than information in the middle. Accuracy plotted by position makes a U shape, known as **lost in the middle**.
- *AI Engineering* describes the **needle in a haystack** test, which hides one fact at different positions and asks for it. It suggests using private data, so that the model can't answer from training memory.
- *Evals* draws a lesson for retrieval: where a relevant document lands in the prompt can matter as much as whether it was found.
- `[E]` *Evals* puts the drop at more than 30 percentage points. The largest drop found in the paper's 20-document results is about 22 points, from 75.8% to 53.8% for GPT-3.5-Turbo. *AI Engineering* reports 10 to 20 points for several models.
- *Note:* newer models do better on simple needle tests, but finding one fact is easier than combining many. Test the effect on your own model.
- Applied example (not from the books): when a review bot receives a 3,000-line diff, put the rules at the start, repeat the crucial ones at the end, and keep a known bug in the middle file as a permanent regression case.

### The short version

- A model knows what its training data contained, and it was then trained to please the people who rated it.
- Output is sampled from probabilities, so variation is normal behaviour, not a malfunction.
- A guaranteed format is only a syntax guarantee. The content can still be wrong.

### Recall questions

- What does temperature change, and what does it leave unchanged?
- What are the two hypotheses about why models hallucinate?
- Why isn't valid JSON evidence of a correct answer?

## What an AI Application Is Made Of

> What are the moving parts, and where can each one break?

### Agent versus application
*Source: Evals*

- An **LLM application** is a software product with an LLM inside it, for example a customer service tool, a content generator, a decision-support system or an information extractor.
- An **LLM agent**, as *Evals* uses the term, is the LLM-driven part of the application: the part that decides, uses tools and writes the answer.
- The authors use "agent" for a wide range of systems. A single LLM call without tools counts, and so does a loop that uses many tools and takes many decisions for one request.
- The application is what surrounds the agent: user interface, database, API layer and deployment infrastructure.
- The split matters because it tells you which failures belong to whom. A wrong tool call, faulty reasoning or a badly formatted output is an agent failure. A broken screen, missing data or a slow response is an application failure.
- The book deals with **agent-level evaluation**, so it leaves ordinary application faults to ordinary engineering practice.
- Applied example (not from the book): in an AI code review service, a webhook that drops pull request events is an application bug you would catch with integration tests and Prometheus alerts. A review that flags correct code as broken is an agent failure, and no uptime metric will show it.
- *Note:* the border leaks in practice. Missing data from the application can cause a wrong answer from the agent, so a trace has to show what the agent received as well as what it said.

### One word for a wide range
*Source: Evals*

- An **LLM agent** takes input, calls a language model at least once, may use tools or retrieve documents, and produces output.
- "Agent" often suggests autonomy or multi-step reasoning. The authors use it more widely: one call without tools is the smallest agent, a chatbot with history is an agent, and so is a system that calls five tools in a loop.
- What differs between them is how many components there are and how they are connected.
- The book adds components in order of complexity, because each one brings a new capability and its own **failure modes**.

### Autonomy is an early design choice
*Source: Evals*

- **Autonomy** runs from a fixed sequence of steps with no discretion to an agent that chooses its own actions, tools and stopping point at every turn.
- More autonomy gives flexibility but makes evaluation harder, because every decision the agent may take enlarges the space of possible behaviours.
- The right level depends on the task and on what errors cost. Decide early, because the choice determines what you must evaluate.
- Applied example (not from the book): a code review bot that always fetches the diff, checks it and posts comments has one path to test. A bot that may also open files, run tests and push commits has many, and some of them change the repository.

### LiteLLM and pinned versions
*Source: Evals*

- The examples use **LiteLLM**, a Python library with one interface for several providers, including OpenAI, Anthropic and Google Gemini.
- They also pin an exact model version, `gpt-4o-2024-08-06`. Substitute a current version. Pinning matters for reproducibility.
- Applied example (not from the book): pinning a model is like pinning a container image by digest in a Kubernetes manifest. With a floating tag, behaviour can change on a day when you deployed nothing.

### Messages and roles
*Source: Evals*

- An LLM API takes a list of messages, each with a `role` (who is speaking) and `content` (what is said). The book lists four roles:
  - **system** sets overall behaviour and context. It is optional but helps keep behaviour consistent between requests.
  - **user** carries the request from the person or the calling application.
  - **assistant** carries the model's earlier replies, which you send back to keep a conversation's history.
  - **tool** carries the result of a tool call back to the model.
- `[E]` The book says that as of 2026 every major provider's API supports the `tool` role, and names Anthropic and Google among them. From outside knowledge, Anthropic's native Messages API returns tool results as content blocks inside a user message, and takes the system prompt as a separate parameter. LiteLLM hides such differences behind the OpenAI-style format. This matters if you call a provider directly.

### Single LLM call
*Source: Evals*

- A **single LLM call** sends one prompt and gets one response, with no tools, retrieval, memory or loop.
- Book example: a system message says the assistant summarises emails, and the user message asks for the sender's name and key requests, followed by the email. The sample output names Alice Johnson and two requests: reset her account password and verify the email on file.
- This is the natural place to start an application.

### Non-determinism and what to do about it
*Source: Evals*

- **Temperature** is the setting that controls randomness in the output. Its default is usually above 0, so the same input can give different outputs.
- For evaluation, the authors offer two choices: set temperature to 0 for reproducibility, or run several samples and report confidence intervals. *LLM Judges You Can Trust* returns to this.
- *Note:* from outside knowledge, temperature 0 reduces variation but doesn't guarantee identical outputs on hosted models, and some reasoning models don't let you set it. Repeated samples are the safer habit when a result matters.

### Conversations
*Source: Evals*

- A **conversation** is a series of LLM calls where each prompt carries the dialogue so far, or at least its recent turns. The model holds no memory between calls; the application sends the history again.
- Book example: after the summary, the user asks whether Alice mentions a preferred contact method. The code appends the first reply and the new question to the list, calls the model again, and gets the answer that she wants a phone call.
- Conversations are closer to how people naturally interact, but they add three design decisions: how much history to keep, how to manage context length, and how to stay consistent between turns.
- Applied example (not from the book): this resembles a stateless REST endpoint whose client sends the whole session each time. A bug in how the client trims the session looks like a model that forgets.

### Keyword retrieval versus embedding retrieval
*Source: Evals*

- **Keyword-based** methods rank documents by the words they share with the query. The standard algorithm is **BM25** (Robertson and Zaragoza 2009), in use since the 1990s.
- Keyword methods are fast and work well with stable terminology. They miss text that says the same thing in other words.
- **Embedding-based** methods turn each text into a list of numbers, an **embedding**, so that similar meanings get similar lists. They can match "reset my login" with "can't sign in".
- The book's code embeds three old support tickets and the new email, compares them by **cosine similarity**, and passes the best match to the model:

`cos(a, b) = (a · b) / (|a| × |b|)`

- In words: take the dot product of the two vectors and divide by their lengths. The result runs from -1 (opposite direction) to 1 (same direction), and a higher value means closer meaning.
- The sample output adds context the email alone couldn't give: the request continues an unresolved login problem.
- The authors note that a keyword library such as `whoosh` or `elasticsearch` could replace the embedding step.

### Tools
*Source: Evals*

- A **tool** is a function the model can ask to have run. You describe the function and its arguments; the model requests a call; your runtime executes it and returns the result to the conversation.
- Tools suit work that software does better than a model: exact arithmetic, looking up a system of record, or reformatting dates and phone numbers.
- Tools can be written in any language or offered as API endpoints. Common ones are calculators, calendar lookups, search engines and CRM APIs.
- Retrieval can be seen as a tool too: a function that takes a query and returns documents. The book treats it separately because it is so common.

### The phone number example
*Source: Evals*

- An email includes the callback number "(415) 555-9021 ext. 7", and the organisation wants it in one standard format for a CRM (customer relationship management system) or an automated dialer.
- Asking the model to reformat numbers gives inconsistent results. Instead, a `normalize_phone` tool uses the `phonenumbers` library to return E.164, the international standard format. The result is `+14155559021`.
- The code follows four steps: send the messages with the tool description, append the assistant message that carries the tool request, run the function and append the result with the matching call ID, then call the model again for the final summary.
- `[E]` The tool drops the extension without warning. Run the function and the library parses "ext. 7" correctly, but the E.164 format has no place for it, so a dialer would reach the wrong line. Returning the extension as a second field would fix it.
- *Note:* this is a useful lesson the book doesn't draw. The model did nothing wrong, the tool ran without an error, and the summary is still wrong. Only someone comparing the output with the email would notice.

### The tool-call check in the book's code
*Source: Evals*

- `[E]` The book decides whether the model asked for a tool by testing `"tool_calls" in msg`. In LiteLLM 1.115.1, with mocked responses, this test returns false even when a tool call is present, because the message object doesn't support that kind of membership check.
- With that version, the single-tool example never runs its tool. The loop example never does either, so it can repeat until its step limit with no output. Testing `msg.get("tool_calls")` works. Older LiteLLM versions may behave differently.

### Describe tools precisely
*Source: Evals*

- Most APIs expect an OpenAPI-style specification: a function name, a short description and a JSON schema for the arguments.
- Say exactly what the function does, define arguments without ambiguity, and cover edge cases. If a number must be a string, or only US phone numbers work, say so. A clearer specification leaves less room for misuse.
- Book example: the fuller `normalize_phone` specification states that a number with no country code is assumed to be from the US.
- A first tool prompt can reuse the same template with one new section that lists the tools and when to use them, for instance to normalize any phone number and always include the result in the summary.
- Applied example (not from the book): write a tool description as you would API documentation for a new client developer who can't ask questions. "Gets data" is a poor summary for both.

### Tell the agent what to do with ambiguity
*Source: Evals*

- How much freedom an agent has should be written into the prompt. A cautious agent is told always to ask the user when something is unclear. An autonomous one is told to infer the most likely intent and go on.
- An explicit rule makes the agent more predictable and easier to evaluate, because you know what correct behaviour is for an unclear request.
- Applied example (not from the book): an agent that edits homelab manifests should ask before guessing which namespace you meant. One that drafts wiki pages can guess and mark the guess, because a person will read the draft.

### Model Context Protocol
*Source: Evals*

- **Model Context Protocol (MCP)** is a standard way for a server to describe its functions, including names, arguments and authentication needs, and for a client to discover and call them. It replaces custom glue code for each service with a ready catalogue of tools.
- It brings two evaluation problems that hardcoded tools don't have:
  - **Changing schemas.** A tool server can add, remove or alter tools between calls, so an agent that worked yesterday can break today.
  - **Permission scope.** If a server exposes 50 tools and the agent should use only 3, you have to verify that it stays within those 3.
- Applied example (not from the book): save each MCP server's tool list as a snapshot and compare it in CI, as you would with an OpenAPI contract. For the scope problem, filter the list to an allowlist in code, so the other 47 tools never reach the model.

### Agent loops
*Source: Evals*

- In an **agent loop**, the model receives the current state, picks an action, the action runs, the model sees the result, and the cycle repeats until the task is done. What defines it is that the model chooses each step as it goes, instead of following a set sequence.
- Book example: the agent reads the email, decides it needs context, retrieves earlier messages from the sender, normalizes the phone number, and only then judges that it can write the summary.
- LangChain, LlamaIndex and AutoGPT wrap this pattern and add memory, planning strategies and error handling. Under the jargon, the authors say, it is repeated LLM calls that decide whether to write text, retrieve, call a tool or stop.
- A loop can run forever in theory. Always set a maximum number of steps (the book's sketch uses 10) and consider timeouts in production.
- The book's sketch answers only the first tool request in a turn, though a model may make several. This original version handles all of them and reports reaching the limit as an error. With a fake model:

```python
def run_agent(call_model, tools, messages, max_steps=10):
    for _ in range(max_steps):
        msg = call_model(messages)
        messages.append(msg)
        calls = msg.get("tool_calls") or []
        if not calls:
            return msg["content"]
        for call in calls:
            tool = tools.get(call["name"])
            result = tool(**call["args"]) if tool else "error: unknown tool"
            messages.append({"role": "tool", "tool_call_id": call["id"],
                             "content": str(result)})
    raise RuntimeError("step limit reached without a final answer")
```

- *Note:* passing `call_model` as a parameter lets you test the loop's own logic with scripted replies, without a network or a bill. Keep those unit tests separate from evaluating what a real model decides.

![An agent loop: the model asks for a tool, your code runs it, the result goes back into the messages, and the loop ends with an answer or at a step limit.](./images/agent-loop.png)

### Multi-agent systems
*Source: Evals*

- Some applications have several agents that coordinate. This adds two questions: do agents pass each other the right information, and does the whole system produce a coherent result?
- The book's principles still apply, but you have to evaluate each agent and also the interactions between them.

### The short version

- An agent is a list of messages, a model call and some functions, with ordinary code deciding when to stop.
- Each freedom you give the agent is something else you have to evaluate.
- A tool can run without an error and still lose information.

### Recall questions

- Which failures belong to the agent, and which to the application around it?
- Why does an agent loop need a step limit?
- How did the phone number example fail without any error?

## Where Failures Come From

> When the system gets something wrong, what kind of wrong is it? The answer decides whether to read more data, edit the prompt or measure the model.

### No repeatable output and no formal specification
*Source: Evals*

- Traditional software gives repeatable responses. An LLM application can answer the same input differently on different runs.
- Traditional software can be checked against a specification of its logic. An LLM application has no formal statement of what it should and shouldn't do.
- Its errors are also hard to predict in advance, so you can't list all the cases to test before you have seen the system run.
- *Note:* the contrast is drawn a little sharply. Concurrent and distributed systems are also non-deterministic, and plenty of ordinary software has no formal specification. The missing specification of what counts as a good answer is the deeper difference.

### Wrong in ways that are hard to name
*Source: Evals*

- Some outputs are plainly incorrect, as in the airline case.
- Others are accurate but unsuitable for the situation, which people often describe only as a feeling that something is off.
- Others sound convincing and are completely false. These are dangerous because fluent writing hides the error.
- Applied example (not from the book): an AI review comment that says "extract this into a mock" may be fluent and technically possible, yet wrong for a team that follows Testing Without Mocks. An `assertEquals` can't see that. A written criterion can.

### Different from traditional machine learning too
*Source: Evals*

- A footnote separates LLM evaluation from classical ML. Classical models return numbers, classes or structured predictions, often with **ground truth** labels (known correct answers), so accuracy or F1 applies directly.
- LLM output can be open-ended, unstructured and subjective, so there may be no single correct answer to compare with.
- The book reduces the problem to two questions: is the agent performing adequately, and where is it failing?

### A definition with two halves
*Source: Evals*

- **Evaluation** means studying, in a disciplined way, how good an LLM application's behaviour is and putting numbers on it.
- The understanding half is qualitative: finding patterns in how the system fails. The measuring half is quantitative: finding how often each pattern happens.
- A good evaluation gives results people can interpret and act on. A score that nobody can explain or use fails that test, even if it is precise.
- Applied example (not from the book): "review quality 7.2 out of 10" suggests no next step. "12% of comments refer to a line that isn't in the diff" tells you what to fix and how to check the fix.

### Measured metrics and judged metrics
*Source: Evals*

- Some evaluations give a direct number. For a travel planning assistant, you could measure how often it returns valid flights and hotels within budget, or whether an itinerary meets the user's constraints.
- Others need judgment. Experts, or the product team, read outputs and rate qualities such as clarity, tone or usefulness.
- Both kinds sit on a **spectrum of rigor**. Quick informal checks suit early iteration. Carefully defined rubrics and systematic sampling suit production systems.
- One application normally needs several evaluations, because each captures a different dimension of performance.

### Use one: monitoring
*Source: Evals*

- **Monitoring** means checks that run continuously in the background to detect drift or slow degradation.
- It doesn't affect the individual response. Its value is in the trend.
- Applied example (not from the book): export the hourly rate of failed schema checks from an agent to Prometheus and alert on it in Grafana, just as you would for an API's error rate.

### Use two: guardrails
*Source: Evals*

- A **guardrail** is an evaluation placed in the request's critical path. When an output fails set criteria, the system can block it, retry, or fall back to something safer.
- The difference from monitoring is position. A guardrail acts on this response, now, before the user sees it.
- *Note:* that position implies constraints the book doesn't spell out. A guardrail adds latency to every request, and a false alarm blocks a good answer, so it should be fast and precise.

### Use three: improvement mechanisms
*Source: Evals*

- Evaluation results can become raw material for a better system, in three forms:
  - labelled examples used to train the model further
  - **few-shot examples**, meaning selected inputs and outputs placed directly in the prompt
  - failure cases, identified systematically, that justify a change in architecture

### Use four: model migration
*Source: Evals*

- Evaluations let you compare model versions on your own task and decide with evidence when to move to a new one.
- Applied example (not from the book): treat a model upgrade like a dependency upgrade. Run the same evaluation set on the old and new versions, and look at the results per failure type, because an equal overall score can hide one failure that got worse.

### Pretraining: does it predict the next token?
*Source: Evals*

- **Pretraining** builds a foundation model from scratch. A large neural network reads huge collections of text, sometimes including code, with one objective: predict the next token.
- Text enters and leaves the model in **tokens**, each typically a word or a fragment of one. In the book's example, "The chatbot answered the question" could split so that "chatbot" becomes two tokens, "chat" and "bot".
- Models handle one token at a time, and API pricing normally counts tokens in and out. Tokens are therefore a unit of cost as well as of text.
- By repeating next-token prediction over billions of examples, the model picks up broad language ability plus some reasoning and world knowledge.
- Large labs and commercial providers do this work, and it often costs hundreds of millions of dollars.

### Perplexity and scaling laws
*Source: Evals*

- Pretraining evaluation is **intrinsic**: it measures how well the model predicts held-out text, meaning text it wasn't trained on.
- **Perplexity** is a common intrinsic metric. Lower perplexity means unseen text surprises the model less.
- `[E]` The book defines perplexity as the average negative log-likelihood per token. That quantity is the cross-entropy loss. Perplexity is its exponential:

`perplexity = exp(−average of ln p(token | earlier tokens))`

- In words: average the negative log of the probability given to each correct token, then exponentiate. With three tokens given probabilities 0.5, 0.25 and 0.125, the average is about 1.386 and the perplexity is 4, as if the model were choosing among four equally likely tokens. The claim that lower is better holds for both quantities.
- **Scaling-law analysis** tracks how loss falls as compute and training data grow.
- Both metrics show whether a model absorbed the statistical patterns of language. Neither shows whether it is useful for a task someone wants done.

### Post-training: does it behave the way people want?
*Source: Evals*

- Next-token training alone produces a model that copes with many unfamiliar tasks. **Post-training** shapes that raw ability into behaviour users want: obeying instructions, keeping to the subject and declining unsafe requests.
- It usually has two parts:
  - finetuning on curated prompts paired with good responses, which teaches the expected format
  - training on **preference data**, meaning pairs of responses in which a person chose the better one, which pushes the model towards a preferred style
- More recent methods named in the book are direct preference optimisation (DPO), process reward models, and reinforcement learning with verifiable rewards (RLVR), which some models use to train long step-by-step reasoning. The source cited is DeepSeek-AI (2025).
- The method shapes the kinds of errors a model makes in your application, so it is worth knowing even if you never train a model.
- *Note:* the book gives no example of a method causing a particular error, so treat this as a hint about where to look, not a rule.

### Headline benchmarks belong to this stage
*Source: Evals*

- Post-training evaluation moves from token accuracy to **benchmarks** that approximate user tasks: question answering, reasoning, safety and bias, and coding.
- Model providers design and run these tests themselves and publish the results as headline scores.
- The book doesn't cover the techniques in detail, because most engineers meet the model after this work is finished.

### Application: does it work for your users?
*Source: Evals*

- Here the model is already trained and aligned. The job is to fit it into a concrete workflow such as sorting email, helping support staff or analysing documents.
- Sometimes a public benchmark overlaps with the task. A coding assistant can borrow established programming benchmarks.
- Usually it doesn't. Contract review, medical note summaries and compliance checks aren't represented on public leaderboards.
- Responsibility therefore falls to the application team. It must define success, design suitable metrics and set up monitoring for the intended use.
- Applied example (not from the book): a model's coding benchmark score doesn't tell you whether it will catch a test that asserts on implementation detail. If that is what your review standard is for, you need your own labelled set of good and bad tests.

### Evaluate the system, not just the output
*Source: AI Engineering*

- The two aims are to **mitigate risk** and **uncover opportunity**. Risk work begins by finding where the system is likely to fail and designing evaluation around those places.
- That may require redesigning the system so failures become visible. No metric or tool makes a system robust if you do not know where it breaks.
- Applied example (not from the book): in a retrieval assistant, log the query, the retrieved pages, the final prompt and the answer separately. With only the answer stored, you cannot tell a search failure from a reasoning failure, and any overall score is undiagnosable.

### The danger of informal judgement
*Source: AI Engineering*

- Because evaluation is hard, people rely on recommendations or on looking at a few outputs, the **vibe check**. An a16z study in 2023 found that 6 of 70 decision makers judged models by word of mouth.
- Many keep a small set of favourite prompts, chosen from personal experience instead of the application's needs. That can start a project but cannot support steady iteration.
- Applied example (not from the book): manual vibe checks are to prompts what clicking through the app was to web development before automated tests. It finds the obvious faults and none of the regressions.

### Smarter output is harder to check
*Source: AI Engineering*

- Anyone can spot a wrong answer in first-grade arithmetic; few can check PhD-level mathematics. A gibberish summary is easy to reject, but judging a fluent one may mean reading the whole book.
- Sophisticated output therefore needs fact-checking, reasoning and domain expertise. Sounding right is no longer evidence.
- After trying OpenAI's o1 in September 2024, mathematician Terence Tao likened it to a mediocre but not completely incompetent graduate student. People joked that if the best minds are needed now, nobody will be qualified to judge later models.
- Applied example (not from the book): AI-written code that compiles and reads well takes longer to review than sloppy code, because the usual warning signs of carelessness are missing. Review time should follow the risk of the change, not how polished it looks.

### Models are black boxes
*Source: AI Engineering*

- Providers withhold details, or developers lack the expertise to use them. Architecture, training data and process would reveal likely strengths and weaknesses; without them, you can judge only by observing outputs.

### Benchmarks wear out
*Source: AI Engineering*

- A benchmark is **saturated** for a model once the model gets a perfect score, after which it cannot separate better from worse.
- The pace is quick: GLUE (2018) was saturated within a year and followed by SuperGLUE (2019); NaturalInstructions (2021) gave way to Super-NaturalInstructions (2022); MMLU (2020) was largely replaced by MMLU-Pro (2024).
- *Note:* a benchmark usually stops being useful well before 100%, since some of its questions have wrong or ambiguous answers and the top scores crowd together.

### The scope has grown
*Source: AI Engineering*

- For a task-specific model you measure the trained task. For a general one, evaluation must also **discover** what it can do, including things beyond human ability. Evaluation becomes exploration.

### Investment lags behind interest
*Source: AI Engineering*

- Published papers on LLM evaluation rose from 2 a month at the start of 2023 to almost 35 by mid-year. Huyen counted over 50 evaluation repositories among the 1,000 most-starred AI projects in May 2024.
- `[E]` the charts shown beside that claim reach only about 40 evaluation repositories. The difference may come from different snapshot dates or category definitions, but the text and the figure do not match.
- Evaluation is still among the smallest categories of open source tooling, with roughly a third as many projects as modelling and training (about 120) and half as many as orchestration (just under 80).
- Balduzzi and colleagues at DeepMind observed that experiments are used to improve algorithms and rarely to improve the evaluation itself. Anthropic has asked governments to fund new evaluation methods and tests of existing ones.
- Low investment gives weak infrastructure, which pushes people back to eyeballing.

### Criteria before you build, or after you look?
*Both books*

- This is the clearest difference between the two books, and each is right about something.
- *AI Engineering* recommends **evaluation-driven development**: define how the application will be judged before you invest in it. The criteria decide what data you log, which models qualify and when you may stop.
- *Evals* finds most criteria **after** a first version runs, by reading its traces. Failures that nobody imagined can't be specified in advance.
- The two fit together. **Before building**, write down the few outcomes that would make the feature worth shipping, such as a usefulness threshold, a cost limit and actions that must never happen.
- **After the first version runs**, let traces supply the specific failure modes, and build evaluators for the ones that survive a prompt fix.
- *Note:* the comparison with test-driven development goes only so far. A unit test gives a definite pass or fail, while an AI evaluation gives a noisy score on a sample. A load test with thresholds and repeated runs is a closer relative.
- Applied example (not from the books): for an AI code reviewer, "never approves a pull request by itself" is a criterion for day one. "Praises tests that assert nothing" is one you find by reading its comments.

### An unmeasurable deployment is worse than no deployment
*Source: AI Engineering*

- Huyen's claim: an application running in production that nobody can assess is worse than one that never shipped, because it keeps costing money to maintain and may cost even more to remove.
- Her evidence is partly social (most people she asked at conferences agreed) and partly anecdotal, through two cases.
- Book example: an ML engineer at a used-car dealership built a model that estimates a car's value from owner-supplied specs. A year after launch users seemed happy, yet he could not say whether the estimates were accurate.
- Book example: early in the ChatGPT rush many companies launched customer-support chatbots, and many still cannot tell whether the bots help or hurt user experience.
- She names two causes: the application is hard to evaluate, and its developers cannot see how it is being used. The second is an observability gap, not a modelling gap.

### Which applications get deployed: the ones with measurable value
*Source: AI Engineering*

- Huyen argues that enterprise adoption follows return on investment, so the most common production applications are those with a clear yardstick.
- **Recommender systems** are common because engagement or purchase-through rates show whether they work.
- **Fraud detection** is common because prevented fraud translates into money saved.
- **Coding** is a common generative use because generated code can be checked by **functional correctness** (does it run and do the job?), unlike most other generated content.
- **Close-ended uses of open-ended models**, such as intent classification, sentiment analysis and next-action prediction, are common because classification is far easier to score than free-form generation.
- A caveat she adds for recommenders: a rise in purchases may come from a promotion or product launch, so A/B testing is needed to isolate the recommender's effect (she credits Vittorio Cretella).

### The lamppost problem
*Source: AI Engineering*

- Building only what is easy to measure resembles searching for a lost key only under the streetlight: convenient, but the key may lie elsewhere.
- Huyen believes evaluation is the largest bottleneck to AI adoption, and that reliable evaluation pipelines would unlock applications nobody currently dares to ship.

### Origin and purpose of the model
*Source: Evals*

- The **Three Gulfs** model is adapted from Shankar et al. (2025) and inspired by Norman (1988). It names three gaps developers meet when building and evaluating an LLM application.
- The figure draws a loop. The developer sends intent to the LLM agent (Specification), the agent meets the data (Generalization), and the data has to be understood by the developer (Comprehension).
- The model earns its place because each gulf needs a different remedy. Name the gulf first, and the choice of fix gets narrower.
- The running example here is an agent that reads an organisation's incoming email, extracts the sender's name, summarises the key requests and assigns a category.

### Gulf of Comprehension: developer and data
*Source: Evals*

- The **Gulf of Comprehension** lies between what you think your data looks like and what it really looks like. Without a solid grasp of the inputs, you design for an imagined task.
- For inputs, a prompt drafted from a few clean emails meets forwards, replies with long quoted threads, multilingual signatures and badly formatted text pasted from PDFs. The agent may then summarise the whole thread instead of the new message, or treat a signature block as the main request.
- The gulf covers outputs as well. You can't read every output, but you need to know the common ways the system succeeds and fails. Otherwise a few good examples mislead you.
- For outputs, the email agent usually finds the sender and writes a decent summary. Closer reading shows it picking the wrong name when several appear, losing key details in long messages, and copying boilerplate such as confidentiality notices.
- Such failures may be occasional, but they are enough to make users feel the system is unreliable.
- The figure gives two causes: people have limited capacity to read, and errors and outliers don't stand out at scale.
- Bridging this gulf means finding ways to characterize inputs and outputs at scale without inspecting everything by hand.

### Gulf of Specification: developer and agent
*Source: Evals*

- The **Gulf of Specification** lies between what you mean and what you tell the LLM. Ordinary language is loose, so a minor omission in a prompt can change behaviour a lot.
- The book's sample instruction asks for the sender's name and a summary of the key requests. It leaves at least four decisions open:
  - paragraph or bullets for the summary
  - display name, email address or both for the sender
  - explicit requests only, or implied ones too
  - how short the summary should be
- The model can't know your preferences. It guesses, and the guesses won't always match what you expected. That is why two runs can differ in format, level of detail and handling of edge cases.
- Closing the gulf means stating expectations explicitly and fitting them to the data the agent will actually see. Prompts need to be detailed and specific to the data.
- Applied example (not from the book): "review this pull request for test quality" is underspecified in the same way. Does a missing test count? Does naming? Should it comment on unchanged files? Each unanswered question becomes a source of variation between reviews.

### Gulf of Generalization: data and agent
*Source: Evals*

- The **Gulf of Generalization** lies between clear instructions and what the LLM does with them across varied real inputs.
- Suppose the prompt plainly says to take the sender's name from the email header. Usually the model does. Sometimes, when the body mentions someone else, such as a public figure, it returns that name.
- Nothing was wrong with the developer's understanding or the prompt. The model applied the instruction inconsistently. The authors suggest one possible cause, a bias towards names seen in training, and don't claim to know.
- These errors tend to show up only when the system meets the full variety of real data.
- The authors claim they are unavoidable: however good models become, some cases will still come out wrong.
- The figure lists possible remedies: splitting the task into smaller parts, finetuning, a better model, or retrieval-augmented generation (RAG).
- *Note:* the claim that such errors are unavoidable is an assertion here, not a proof. The practical advice survives without it: plan to measure a residual failure rate instead of waiting for it to reach zero.

### The gulfs in a customer support chatbot
*Source: Evals*

- Comprehension: the full range of customer queries, including several languages, typos and questions with more than one part.
- Specification: what a good response is. A bot that apologizes when it should hand over to a person has been given the wrong rules, and with no explicit rule it will guess.
- Generalization: the bot handles billing well, then fails on product-specific questions, where it has seen fewer examples.

### The gulfs in a code generation assistant
*Source: Evals*

- Comprehension: how developers really phrase requests, which includes vagueness, incomplete context and mentions of undocumented internal APIs.
- Specification: output format, error handling and style conventions.
- Generalization: correct Python, but failures on less common languages or on complex changes across several files.
- The general rule from both cases is that the evaluation strategy depends on which gulf causes most of the failures.

### A shared vocabulary for the team
*Source: Evals*

- Naming the gulf gives a team a common language. A **specification failure** means the prompt didn't make a requirement clear enough. A **generalization failure** means the model isn't applying a clear instruction consistently.
- The authors say this speeds up diagnosis and leads to better fixes than arguing over whether the model is "not working".

### How much users can help
*Source: Evals*

- Applications differ in how far users can bridge the gulfs themselves.
- Users of a coding assistant may have high **agency**. Programmers can state requirements precisely, read and debug the code, and run tests that reveal where the model failed to generalize, for example a React app that works in some cases and not in others.
- Users of an AI personal stylist may have little. They may not know what to specify, so the application has to ask about things like weather or formality.
- They also can't easily see generalization failures. Good suggestions for casual winter clothes may lead them to trust its advice for a winter wedding, and that trust may be misplaced.

### Match rigor to stakes
*Source: Evals*

- Think about the stakes in each gulf separately. Where users can't catch mistakes, or where mistakes are costly, build a more rigorous process.
- Applied example (not from the book): a tool that drafts commit messages can live with light checks, because the author reads each one. An agent that changes Argo CD manifests in a homelab cluster needs stricter evaluation, because an error can take effect before anyone reads it.

### How the loop is built
*Source: Evals*

- The **Analyze-Measure-Improve lifecycle** understands failures, then quantifies them, then fixes them. The figure shows a closed loop: fixes to prompts, architecture or models lead back to reading traces.
- Its purpose is to make the gulfs visible and help you decide how to respond to each.

### Analyze: find the failure modes
*Source: Evals*

- **Analyze** starts from what actually went in and came out. The aim is to identify **failure modes**, the distinct ways it goes wrong, and not yet to count them.
- The work has three parts: reading **traces** (complete logs of the agent's work on a request), asking users or domain experts what correct looks like, and building a list of failures. *Error Analysis* covers the method.
- Analyze is closest to the Gulf of Comprehension, but the same reading sessions usually reveal all three kinds of problem.
- Book example: a batch of email summaries shows two recurring faults. Some include irrelevant signature text, and some omit the most important request. Those observations locate the problem and hint at whether it comes from specification or generalization.

### Measure: find out how often
*Source: Evals*

- Some failures found in Analyze are plainly specification problems with an obvious fix. **Measure** is for the ones that look like generalization errors.
- It asks how often each failure mode occurs, and whether that rate is low enough for the system to be usable.
- A handful of traces misleads in both directions: bad luck in the sample condemns a sound system, and good luck excuses a faulty one.
- Measuring at scale needs **evaluators**: automated checks that score traces without a human. They can be code-based rules or another LLM acting as a judge. *LLM Judges You Can Trust* covers both.
- Book example: signature blocks still leak into summaries after the prompt was clarified. A rule that flags boilerplate phrases across thousands of outputs finds the fault in 8% of cases. That number separates an occasional annoyance from a systematic problem.
- An original sketch of such a check (on 100 made-up summaries, 8 of them faulty, it reports 8%):

```python
import re
BOILERPLATE = re.compile(r"confidential|unsubscribe|sent from my", re.I)

def failure_rate(summaries):
    flagged = [s for s in summaries if BOILERPLATE.search(s)]
    return len(flagged) / len(summaries), flagged
```

- *Note:* the check can be wrong too. An email whose real request concerns a confidential file would be flagged, so read a sample of what it flags before trusting the rate.

### Improve: choose a fix that fits the cause
*Source: Evals*

- In **Improve** you adjust the system using what the first two steps showed.
- For specification gaps, tighten the prompt or change the agent logic.
- For generalization failures, stronger measures may be needed: more examples, better retrieval, or finetuning on labelled data.
- *Improving Accuracy* orders these options by effort, from quick prompt edits to changes in the model.
- Book example of a specification fix: key requests go missing because the prompt never set a level of detail. The instruction is revised to ask for three concise bullets.
- Book example of a generalization fix: names are still confused after the prompt is clear. One option is labelled training data. Another is to take the sender from the email's metadata, so the LLM no longer has to parse the body for it.
- *Note:* the metadata fix is the one to remember. When a field exists in structured form, plain code removes that failure mode, while a better prompt only makes it rarer.

### Diagnosing a failing application
*Source: Evals*

- **Comprehension:** you don't yet know what the inputs look like or how the system behaves on them. Read more traces before changing anything.
- **Specification:** the requirements aren't explicit enough to follow. Revise the prompt or the agent logic.
- **Generalization:** the requirements are clear and some inputs still fail. Measure the rate, then consider more examples, better retrieval or finetuning.
- The lifecycle turns this diagnosis into a repeatable process: find failure modes, measure how common they are, apply a fix, and feed the result into the next analysis.
- Applied example (not from the book): a review bot keeps commenting on generated code. If nobody knew generated files were in the diffs, that is comprehension. If the prompt never says to skip them, that is specification. If it does say so and the bot still comments, that is generalization, and filtering those paths in code before the call is likely the best fix.

![Three gulfs between the developer, the LLM agent and real inputs: Specification asks whether I said what I want, Generalization whether the agent follows clear instructions reliably, and Comprehension whether I know my data.](./images/three-gulfs.png)

### The short version

- Ask three questions in order: do I know my data, did I say what I want, and does the model do it reliably?
- Don't build a measuring tool for a problem that one sentence in the prompt would remove.
- The loop is analyze, measure, improve, and then analyze again.

### Recall questions

- What are the Three Gulfs, and what fixes each one?
- Why should specification problems be fixed before you build evaluators?
- Which quality goals can you set before building, and which can you only discover afterwards?

# Look

Read real behaviour before measuring anything, and agree on what counts as wrong.

## Error Analysis: Reading What Really Happened

> How do you turn a pile of transcripts into a short, useful list of what goes wrong?

### The real estate CRM assistant
*Source: Evals*

- The running example for the rest of the book is an assistant for real estate agents. It retrieves listings, runs simple market analyses, drafts client emails and checks calendars for showings.
- Its users write casually and vaguely, asking for something affordable near downtown or whether any open houses are coming up. The assistant has to turn this into database queries or tool calls without losing constraints on the way.
- A typical request has three parts: find 3-bedroom homes under $600k near downtown, email the top two to a client, and check for showings this weekend.
- Even that short request needs constraint handling, search, drafting, a calendar check and a coherent final reply.
- The system is agentic. The LLM picks an action from the current state, a tool runs, the output returns to the LLM, and it chooses again until the task is complete.

### The error analysis workflow
*Source: Evals*

- The process has five stages: create a trace dataset (real, synthetic or both), read and open code the traces, axial code the notes into a taxonomy, recode the traces with the refined failure modes, and finish with a set of failure modes.
- Open coding, axial coding and recoding form a cycle that repeats until no new failure modes appear and recoding changes nothing.
- The process ends with about 100 annotated pass and fail examples for each failure mode.
- *Note:* the text asks for about 100 traces in total. A failure present in 5% of 100 traces gives only 5 failing examples, so the figure's target needs more data, collected deliberately for each mode. Read 100 traces as enough to discover failures, not to validate an evaluator for each.

![Error analysis: collect about 100 traces, open code the first failure in each, group the notes by cause and fix, label every trace, then count.](./images/error-analysis.png)

### Query and trace
*Source: Evals*

- A **query** is the raw input to the system. It may come from a person, or from a pipeline, a scheduled job or another system calling the agent's API.
- A **trace** captures the system's whole response in sequence, from the first LLM message through tool calls and their results to the final answer.

### Evaluate traces, not steps
*Source: Evals*

- The authors judge whole traces, because an agent's behaviour makes sense only from end to end. One message can look reasonable alone and still lead to a wrong result.
- A full trace also shows where a problem began, so you don't count later symptoms as separate failures.
- The same query can produce a different trace each time, so one trace is one possible path. For a failure that comes and goes, repeat the query and count.
- Applied example (not from the book): this is the reason for distributed tracing. A 500 error at the gateway is a symptom, and the span tree shows which service failed first.

### How many traces: saturation
*Source: Evals*

- There is no fixed number. About 100 is a reasonable start, but the real signal is **saturation**, the point where more traces stop revealing new kinds of error.
- Book example: after 60 traces, if the last 20 fit failure modes you already have, you are probably saturated. If new types keep appearing, continue.
- Stop too soon and you miss failure modes. Go on too long and you confirm what you already know.
- Simple applications saturate early. Agents with many tools and multi-step flows need more reading.

### What saturation can and can't tell you
*Source: Evals*

- A quick calculation shows the limit. If a failure affects a share `p` of traces, the chance of seeing it at least once in `n` random traces is `1 − (1 − p)^n`: one minus the chance of missing it every time.
- Original check:

```python
def chance_seen(prevalence, traces):
    return 1 - (1 - prevalence) ** traces
```

- For 20 traces, the chance is 88% at 10% prevalence, 64% at 5% and 18% at 1%. For 100 traces, it is over 99% at 10%, 99% at 5%, 87% at 2% and 63% at 1%.
- *Note:* so 20 quiet traces rule out common failures only. A rare but costly failure, such as emailing the wrong client, needs a targeted search, however saturated the sample looks.

![Chance of seeing a failure at least once against traces read. At 100 traces, failures that affect 5% or 10% of traces are almost certain to appear, but a 1% failure is seen only 63% of the time.](./images/saturation.png)

### Source one: production logs
*Source: Evals*

- Real traces are preferred when you have them. Sample them so that they cover different features and kinds of input.
- Random sampling is fine for small datasets. For large ones, cluster the queries by embedding or keyword and draw from each cluster.
- Add traces where users had a bad time: a thumbs-down, the same request rephrased again and again, or a session that ended with the user moving to another channel.
- Ask domain experts, here experienced real estate agents, which queries are hardest. They often know before the data shows it.
- *Note:* adding bad sessions on purpose is good for finding failures, but it inflates their rate. Mark which traces were chosen that way, and estimate prevalence only from the random part.

### Source two: synthetic queries
*Source: Evals*

- With no traces yet, create **synthetic queries** first, then run the application on them to produce traces. The queries are artificial, but the behaviour you study is real.

### Why a naive prompt fails
*Source: Evals*

- The common mistake is to ask an LLM simply to generate user queries for the application. The results are generic and repetitive, and don't resemble real use.
- Book example: asking for 50 real estate queries can give many versions of "find a house in San Francisco". They all test one capability.
- If every synthetic query is a clear property search, you will never learn that the assistant fails on ambiguous requests. Similar queries give similar traces, and whole categories of failure stay hidden.

### Dimensions
*Source: Evals*

- The fix is a layer of indirection: define how queries can vary, combine those variations, and only then write the queries. Diversity is then designed in and doesn't depend on the LLM.
- A **dimension** is one axis along which requests differ. The book uses three for the assistant:
  - **Feature:** the task, such as property search, scheduling or email drafting
  - **Client persona:** the client being served, such as a first-time buyer, investor or luxury buyer
  - **Scenario type:** how clear the request is, such as well specified, ambiguous or out of scope
- Finding good dimensions takes product knowledge. Talk to product managers, read user feedback, or use the application yourself.
- Start once you have three sufficiently different dimensions, and add more later.

### Choose dimensions where failure is likely
*Source: Evals*

- Prefer dimensions that describe where the application may break. If you don't know, use the product, or ask a few people to use it, and let their failures suggest the dimensions.
- Applied example (not from the book): for an AI test reviewer, useful dimensions might be language (Kotlin, Python, TypeScript), test style (mock-heavy, state-based, end-to-end) and defect (none, one subtle, several). "None" matters, because a reviewer that always finds something fails there.

### Tuples
*Source: Evals*

- A **tuple** is one value from each dimension, and it defines one use case. The book's example is property search, investor, ambiguous.
- That tuple could become a request to look up showings for good properties in San Mateo County, where "good" is left undefined. A first-time buyer with a clear request could become a search for pet-friendly 3-bedroom homes under $600k near downtown.
- Write about 20 tuples by hand first, because doing so teaches you the problem space. Experts and real queries can supply ideas.
- Then have an LLM scale up to 100 or more.
- Some practitioners prefer 10 to 20 carefully made queries. The authors accept this if you keep enriching the set over time and don't use it only once.

### Generate tuples and queries separately
*Source: Evals*

- Use two prompts. The first asks for combinations of dimension values, without duplicates and with variety. The second takes one tuple and writes a realistic query for it.
- The book's first prompt asks for 10 combinations from four features, three personas and three scenarios. Its second gives the assistant's capabilities, one tuple and an example query, and asks for a new one.
- Two steps work better than one, because each tuple forces its query to cover a specific combination.
- *Note:* those lists allow only 36 combinations (`4 × 3 × 3`). At that size, code can list all of them, with no duplicates and no LLM. An LLM is still useful for the wording, and for judging which combinations are unrealistic. Reaching 100 queries means several phrasings for each tuple.

```python
import itertools
dims = {
    "feature": ["search", "market analysis", "scheduling", "email"],
    "persona": ["first-time buyer", "investor", "luxury buyer"],
    "scenario": ["clear", "ambiguous", "out of scope"],
}
combos = list(itertools.product(*dims.values()))  # original sketch: 36 tuples
```

- Applied example (not from the book): this is equivalence partitioning from ordinary test design. The dimensions are input partitions, a tuple is a test case, and the query is its concrete data.

### Filter hard
*Source: Evals*

- Sample, generate and filter until you have about 100 good, varied queries. Throw away and regenerate any with awkward wording or the wrong content.
- Be strict here, because every later step depends on how realistic and representative these traces are.

### Predict before you run
*Source: Evals*

- Before running the queries, write down what you expect for each one and where you think the system will fail. Comparing that with the result exposes assumptions you didn't know you had.
- Applied example (not from the book): this works like calling the expected failure message before running a test in TDD. A surprise shows a gap in your model of the system, even when the output is acceptable.

### Record complete traces
*Source: Evals*

- Run each query end to end and export every LLM step, tool call, input and output.
- Braintrust, LangSmith and Weave can export traces. A simpler system can log each step to JSON or a database.
- Many teams annotate in a spreadsheet, with one row per trace and columns for query, steps and final output. A complete, readable record matters more than the format.

### A method from qualitative research
*Source: Evals*

- **Coding** here means tagging noteworthy pieces of data with brief descriptions. It has nothing to do with programming.
- The approach has two steps. **Open coding** writes free-form observations while reading. **Axial coding** then groups them into categories.
- The order lets categories come from the data and not from a list made in advance. A footnote traces the method to **grounded theory** (Glaser and Strauss 2017; Strauss and Corbin 1990), used pragmatically and not in full.

### How to read a trace
*Source: Evals*

- Take the user's point of view. Are they having a good experience? Does the answer address the request?
- Record what feels wrong: incorrect outputs, surprising actions, odd behaviour. Don't diagnose causes or design fixes yet.
- Notes can be a phrase or a sentence or two in any format. Speed matters.

### Note the first failure
*Source: Evals*

- Should you note every failure or only the first? The authors recommend the first one you see, because it is usually the furthest upstream.
- One early error often causes a chain of later ones. Noting only the first is faster, avoids listing symptoms, and points at the error whose fix may clear the whole chain.
- Three spreadsheet columns are enough: trace ID, the trace or a summary of it, and the note.
- Applied example (not from the book): in a failed build you read the first compiler error, because many of the next 40 may follow from it.

### What a useful note looks like
*Source: Evals*

- An **open code** is short and unpolished, but it carries enough context for a teammate to understand the problem without rereading the trace.
- Applied example (not from the book): "bad comment" is useless a week later. "Told author to mock the repository although the test already uses an in-memory fake" can be grouped and acted on.

### Ten notes from the assistant: lost constraints and data
*Source: Evals*

- **Dropped filter.** A user asked for pet-friendly 3-bedroom homes under $600k. The SQL filtered only on price and bedrooms, so the listings and the client email both missed the pet requirement without saying so.
- **Calendar ignored.** The calendar tool showed the agent as unavailable on Saturday afternoon, yet the assistant offered Saturday at 2 p.m. as well as Sunday at 11 a.m. It treated a hard constraint as advice.
- **Invented features.** The database said 2 bedrooms and 1 bathroom. The email described 3 bedrooms and a renovated second bathroom. The details sounded plausible and contradicted data the assistant had just fetched.
- **Ungrounded price.** Asked for a good offer price for 142 Oak St, it answered $585k. The trace had no lookup of comparable sales ("comps") and no market analysis.
- **Swallowed error.** The listings tool returned an error. The assistant neither reported it nor retried, and wrote an email about homes it had supposedly found.

### Ten notes from the assistant: misread people and intent
*Source: Evals*

- **Wrong persona.** For an investor in San Mateo, the search correctly looked for high return on investment. The email was casual, full of emoji, and praised the properties as starter homes.
- **Wrong recipient.** Told to send a shortlist to the client, it used the most recently mentioned client, who belonged to a different deal.
- **Silent guess.** A user whose context was Massachusetts asked about Springfield and got listings from Springfield, Illinois. The assistant asked no question although several Springfields exist.
- **Ignored brevity.** A request for a quick summary of the week's leads produced six paragraphs with section headers.
- **Unrequested action.** Asked only to draft an email, it drafted one and sent it without review. That is irreversible, and it skipped a confirmation the user would have expected.
- *Note:* several of these look fine in the final answer. The missing pet filter, the uncalled market tool and the hidden tool error can be seen only in the trace, which is the best argument for reading traces and not just outputs.

### Add a yes-or-no verdict
*Source: Evals*

- An optional fourth column holds a **binary judgment** of the whole trace: acceptable or unacceptable.
- Being forced to choose sharpens thinking more than a vague score does. Even a borderline case helps, because choosing a side shows you what you count as failure.

### When you can't name the problem
*Source: Evals*

- If something feels wrong but you can't say what, switch for a while to a top-down approach. Take known kinds of failure and look for them.
- **Hallucination**, meaning content that isn't grounded in the input but is presented as fact, is one such lens. Others depend on the application: malformed queries or wrong joins in text-to-SQL, or replies that contradict company policy in a support bot.
- These are lenses to help you see, not boxes to force traces into.

### From notes to failure modes
*Source: Evals*

- **Axial coding** looks for relationships among the notes and groups them into a small set of distinct, recurring **failure modes**. The result is the **failure taxonomy**.
- Some groups are obvious. Ignoring a budget and ignoring a bedroom count both belong to violation of user constraints.

### Split by cause and fix
*Source: Evals*

- Other groups look alike at first and shouldn't be merged. Claiming solar panels that don't exist and scheduling a tour nobody asked for could both be called hallucination.
- Their causes differ. The first invents details missing from the listing data. The second misreads or invents the user's intent.
- So the book splits them into hallucinated listing metadata and hallucinated user actions, because each needs its own diagnosis and fix.
- The first pass is provisional. Splitting and merging later is expected.
- Applied example (not from the book): "flaky test" is a similar false category. A shared database, a real clock and a race condition share a symptom and need three different fixes.

### Don't let an LLM invent the taxonomy
*Source: Evals*

- The authors warn against generating the taxonomy with an LLM. Models lean strongly towards generic categories such as hallucination, instruction following and tone, and only weakly towards problems specific to your application.
- Teams that skip open coding, they say, often spend months building evaluation infrastructure on a taxonomy that doesn't match how their system really fails.
- They also advise against using an LLM for open coding, since that step needs your own judgment about what counts as failure.
- *Note:* the book's preface says AI-assisted error finding has already improved since the text was written. The reason given here still holds: someone has to decide what failure means for these users.

### Where an LLM can help
*Source: Evals*

- Axial coding suits an LLM better, because it organizes judgements you have already made. Give it the notes and the traces, and ask for a small set of groups, each with a short title and a one-line definition. Tell it not to invent failures that aren't in the notes.
- Review the result. The model doesn't know how your system works or how you would fix each failure, so it may merge what should be separate and split what belongs together. Expect to rename, merge and split.

### Go back and label every trace
*Source: Evals*

- Now apply the failure modes to all the traces, which turns qualitative notes into numbers. Compare each trace's note with the list and decide which modes apply.
- If you made the categories by hand, you already know the mapping. If an LLM helped, make sure the categories are applied consistently. An LLM can assign labels too, but review its work and refine definitions where it goes wrong.
- Add one spreadsheet column per failure mode, with 1 for present and 0 for absent.

### Prevalence
*Source: Evals*

- **Prevalence** is the share of traces that contain a failure mode:

`prevalence = traces with the failure / all traces`

- In words: count the traces marked 1 for that mode and divide by the total.
- Book example: five traces note a missed budget cap, a tone too aggressive for a luxury buyer, an email sent before checking the calendar, a trace with both a missed budget and too casual a tone, and a pool that doesn't exist. Missing Constraint appears in 2 of 5 (40%), and so does Inappropriate Tone (40%).
- One trace can count towards several modes, so the rates needn't add up to 100%.
- A spreadsheet formula is enough. Use pandas or pivot tables to slice by dimension.
- *Note:* five traces only illustrate the arithmetic. Even with 100, a rate is an estimate with a margin of error.

### Frequency is not the whole priority
*Source: Evals*

- The authors use prevalence to decide where to focus improvement work.
- *Note:* the book doesn't combine it with severity, although its own examples call for that. An email to the wrong client once in 100 traces probably matters more than long summaries in 20. A severity column next to each mode would show this.
- Applied example (not from the book): treat it like an incident backlog, where impact and frequency together set the order.

### What refinement looks like
*Source: Evals*

- Two or three rounds are common. Early ones reveal missed failure modes and weak definitions.
- Refinement takes three forms: merge categories that can't be told apart reliably, split a category that hides different causes, or reword a definition so it is easier to apply.
- Book example: a second round shows the assistant choosing a local city by default when a place name is ambiguous, as with Springfield. Location ambiguity becomes a new failure mode.

### When enough is enough
*Source: Evals*

- Two serious rounds of open coding and relabelling often come close to **theoretical saturation**. More work on the same dataset then gives diminishing returns.
- The practice itself never ends. Return with fresh data after fixing errors, reaching more users or seeing new behaviour. The value comes from studying what the system does now, not from going over a static set again.

### The cost of first-failure labels
*Source: Evals*

- The authors add a limit to the earlier advice. Labelling only the first failure undercounts modes that tend to happen late in a trace.
- Book example: if poor tone usually follows a missed constraint, first-failure labels rarely record it. After you fix the tone, you can't tell whether the fix worked.
- To measure a fix, go back and label every instance of that one failure mode. You don't need to do this for every mode, only for those you are fixing or tracking.
- With experience, labelling gets fast, and you may find it easy to note every failure from the start. The authors welcome that.
- *Note:* the opposite effect is possible too. If you fix an early failure, traces run further, and later failures may appear to rise. A higher count after a fix isn't always a regression.

### Unrepresentative data
*Source: Evals*

- The authors call this the most common early mistake. If the queries don't match the variety and difficulty of real use, either nothing serious fails or the wrong things do.

### Skipping open coding
*Source: Evals*

- Teams often reach for generic labels from LLM research, such as hallucination, instruction following or verbosity. These sound sensible and miss what matters in the application.
- In the CRM assistant, offering unavailable showings or misjudging the client persona does far more harm than wordiness.
- Evaluation vendors add to the problem by promoting ready-made metrics that sound useful but don't capture what matters to you.
- Applied example (not from the book): code coverage has the same appeal. It is available immediately, easy to chart, and doesn't tell you whether the tests check anything important.

### Rating scales too early
*Source: Evals*

- A **Likert scale** asks for a rating, typically from 1 to 5, on a quality such as helpfulness. Without a detailed rubric it adds noise: annotators agree less, and ratings become more subjective.
- Yes-or-no decisions about a specific failure are easier to reproduce.
- *Note:* the book cites no study for this. The logic is sound, but a binary label also discards degree, so keep the free-form note beside it.

### Freezing the schema
*Source: Evals*

- Treating the first annotations and failure modes as final is a mistake. New examples expose edge cases, and a schema fixed too early builds your evaluation on an incomplete understanding.

### Leaving out domain experts
*Source: Evals*

- In fields that need deep knowledge, annotators without it produce shallow or wrong labels. Outsourcing often leads there.
- If experts find the annotation tool awkward, simplify the tool so they can take part.
- The authors also say that error analysis is a skill that improves with practice, and they point to their live course for guided exercises.

### What error analysis should leave you with
*Source: Evals*

- Analyze ends with a dataset of annotated traces, a taxonomy built from the notes, and first counts of how often each failure mode occurs.
- The taxonomy matters most. It gives the team a **shared vocabulary**, and it drives every decision in Measure and Improve. If it doesn't match what users experience, the evaluators built on it measure the wrong things.
- *Agreeing on What Good Means* continues from here: how a team agrees on annotation criteria and keeps the taxonomy accurate as the system changes.

### The short version

- Read first and categorise later. Doing both at once shows you only the categories you already had.
- Group failures by how you would fix them.
- Reading until nothing new appears finds the common failures. Rare, costly ones need a targeted search.

### Recall questions

- What is the difference between open coding and axial coding?
- Why note only the first failure in a trace?
- How do dimensions and tuples make synthetic queries more varied?

## Agreeing on What Good Means

> Whose judgment counts, and how do you know that two people mean the same thing by "good"?

### Define criteria: correct is not the same as good
*Source: AI Engineering*

- The hard part is often not scoring but deciding what "good" means. LinkedIn reported that writing the guideline was its first hurdle after a year of generative AI work.
- Book example: LinkedIn's Job Assessment feature could truthfully tell a candidate "You are a terrible fit". A good answer would explain the gap between the candidate and the role, and how to close it.
- LangChain's State of AI 2023 found that users applied 2.3 kinds of feedback on average per application.
- Book example: a support bot might be judged on **relevance** to the query, **factual consistency** with the context, and **safety**.
- To discover criteria, take test queries (real ones if possible), generate several responses to each, sort them into good and bad, and articulate why.

### Pass or Fail, or a scale?
*Both books*

- *AI Engineering* leaves the scale open: binary, 1 to 5, 0 to 1, or a contradiction-neutral-entailment label. It asks for a rubric that shows what earns each score, with examples, and for a trial on people before using it with a model.
- It also notes that models handle classes better than numbers, and that wide ranges of numbers work worst.
- *Evals* recommends **Pass or Fail** almost everywhere. A 5-point scale makes you define the difference between a 3 and a 4, and people place that line differently.
- A binary label asks one clear question: does this meet the bar?
- To measure partial quality, split it into several narrow yes-or-no checks. That keeps the detail and shows what to fix.
- Ordered scales can still help a mature product, for example to choose which acceptable answers to improve next. *Evals* itself uses 1 to 5 to rank synthetic questions, where the aim is only to drop the weakest.
- *Note:* start with binary labels and keep a free-form note beside each one. The note preserves the degree that the label discards.

### Everything inherits label noise
*Source: Evals*

- Two things make human labels unreliable. Criteria are often subjective, so one person's "helpful" is another's "too long". People are also inconsistent, and may judge the same trace differently on different days.
- If the labels are noisy, everything built on them is noisy: failure counts, automated evaluators and decisions about what to improve.
- Applied example (not from the book): reviewers who disagree about what counts as a "unit" test will also disagree about whether an AI reviewer was right to complain. Tuning the AI's prompt can't settle that.

### Notion and written standards
*Source: Evals*

- About 70 engineers at Notion run evaluations. The company also set up a dedicated team that defines what good looks like for each AI feature and records it as a rubric.
- A **rubric** is a written standard for one criterion: a definition of pass and fail, with examples.

### Criteria drift
*Source: Evals*

- **Criteria drift** is the change over time in what counts as good, as a team learns more about users and edge cases. Notion's framework allows for it.
- Shankar et al. (2024d) saw the same effect in a controlled study: developers routinely changed earlier labels after seeing more examples.
- The conclusion is that criteria aren't fixed, so rubrics have to be revised as understanding grows.

### The benevolent dictator
*Source: Evals*

- Before planning a group process, ask whether you need one. Often you don't. In small and medium-sized companies, a single **principal domain expert** whose judgment is the standard is often more effective.
- The authors call this the **benevolent dictator** model, after open source projects in which one maintainer has the final word.
- A footnote refines the point about size. What matters is whether authority can really be delegated to one person, not the number of employees. That is generally easier in a smaller company, and it removes the labelling bottleneck many teams face. It isn't always possible or appropriate.

### Three conditions for it to work
*Source: Evals*

- **The team trusts one clear authority.** This person sets what is acceptable and helps the team see whether the product matches what users want. With one standard, there are no conflicts between annotators to resolve.
- **The criteria lie within that person's expertise.** Reviewing traces also brings out preferences the expert couldn't have listed in advance, and sharpens their idea of a passable interaction.
- **One person can handle the volume.** The process stays quick and simple, and the expert gains a stake in the product and is more likely to champion it.

### Who can fill the role
*Source: Evals*

- The book's examples: a psychologist for a mental health assistant, a lawyer for legal document analysis, a customer service director for a support bot, a lead teacher or curriculum developer for an educational tool, and the founder or CEO of a small startup.

### The wrong dictator
*Source: Evals*

- The authors warn against developers who appoint themselves, or choose a convenient stand-in such as their manager. Opinions will differ across the organisation and not everyone can be satisfied. The model works because it names one source of truth, so the choice of person is crucial.
- Independent developers are the domain expert by default. They should be honest about what they know, and check their assumptions regularly against real user feedback.
- If leadership has to be the expert, make sure its judgements reflect user needs and not personal taste.
- Applied example (not from the book): for an AI reviewer that enforces a standard you wrote, you are a legitimate dictator, for the comments it makes to you. Once other teams receive its comments, "does this comment help the author?" is a question for them.

### Label together, measure separately
*Source: Evals*

- The goal is a set of rubrics that several people, and later automated evaluators, can apply reliably.
- Label several criteria in one pass. Once you are reading a trace, it is efficient to judge accuracy, tone and completeness together.
- Measure agreement and hold discussions for one criterion at a time. People may agree on factual errors and disagree about what is too formal. A combined score hides which rubric is failing.

### Step 1: assemble the team
*Source: Evals*

- Choose at least two annotators with relevant expertise or a stakeholder's view, and settle roles and scope at the start. Larger organisations may include engineering, product, legal and customer support.

### Step 2: draft the rubrics
*Source: Evals*

- Write one rubric per criterion, with a working definition and a few pass and fail examples. A definition might ask whether the response is accurate with respect to the source document.
- These drafts often formalize failure modes you already found in error analysis.

### Step 3: choose a shared set
*Source: Evals*

- Pick 20 to 50 representative traces that every annotator will label. Make them relevant to the criteria, and include borderline cases on purpose.
- Borderline cases test the rubric. Agreement on easy cases with disagreement on hard ones shows that it needs work.

### Step 4: label independently
*Source: Evals*

- Each annotator labels every trace alone with the draft rubric and without discussion. The aim here is to expose different interpretations, not to reach consensus.
- If people talk, their judgements become correlated, and you can no longer detect ambiguity.
- Applied example (not from the book): planning poker works the same way. Everyone reveals an estimate at once, because the first number spoken would pull the rest towards it.

### Step 5: measure agreement
*Source: Evals*

- Compute **inter-annotator agreement (IAA)** for each criterion. Low agreement means a vague rubric or different readings of it. A criterion with high agreement can move on.

### Step 6: hold an alignment session
*Source: Evals*

- Discuss the disagreements, one criterion at a time. Look for the source of each one and improve the rubric, without arguing over old labels.

### Step 8: iterate
*Source: Evals*

- Take new examples, label independently, measure and revise again. Stop when each criterion you care about reaches an acceptable level, typically a Cohen's Kappa of at least 0.6.
- *Note:* using new examples matters for the same reason as a held-out test set. High agreement on traces the group has already discussed shows memory, not a clear rubric.

### Step 9: finalize
*Source: Evals*

- Record the final rubrics and produce a dataset with consensus labels, the **gold standard**. It shows that people can apply the rubrics consistently, and it supplies ground truth for testing LLM judges.
- The authors argue the effort pays off: the rubric is clearer than one person could write alone, and the labels support building evaluators, measuring the system and tracking improvement.

### Percent agreement
*Source: Evals*

- **Percent agreement**, or observed agreement, is the share of items to which both annotators gave the same label:

`P_o = items with matching labels / all items`

- In words: matches divided by total. If two people label 100 traces and match on 85, it is 85%.
- It is easy to compute and read, but it ignores agreement that would happen by chance.

### Skewed labels make it misleading
*Source: Evals*

- Suppose 95% of traces are Pass and two annotators mark everything Pass without reading. Their agreement looks excellent and says nothing about the rubric.
- `[E]` The book says these two would agree on 95% of traces. Two people who mark everything Pass agree on 100%. The 95% is how often each would be correct. The corrected version makes the authors' point more strongly.
- The skew grows as your system improves. With an even mix, chance agreement is about 50%. At 90% Pass it is `0.9 × 0.9 + 0.1 × 0.1 = 0.82`, so 85% agreement is barely better than chance.
- Kappa for that last case is `(0.85 − 0.82) / (1 − 0.82) ≈ 0.17`, which counts only as slight agreement.

![With raw agreement held at 85%, Cohen's Kappa falls from 0.70 when each person passes half the traces to about 0.17 when each passes 90%.](./images/kappa.png)

### Cohen's Kappa
*Source: Evals*

- **Cohen's Kappa** (Cohen 1960) corrects for chance:

`κ = (P_o − P_e) / (1 − P_e)`

- In words: take the agreement above chance, and divide it by the largest amount above chance that was possible.
- `P_e` is **expected agreement**: how often the two would match if each labelled at random but kept their own share of Pass and Fail. For two labels:

`P_e = (A's pass rate × B's pass rate) + (A's fail rate × B's fail rate)`

- In words: the chance that both say Pass, plus the chance that both say Fail.
- A kappa of 1 is perfect agreement. A kappa of 0 is exactly what chance predicts. A negative value means less agreement than chance, which suggests that the annotators read the rubric in opposite ways.

### Kappa worked example
*Source: Evals*

- Two annotators judge 100 email summaries for informativeness. Both say Pass on 75 and both say Fail on 10. A says Pass and B says Fail on 10, and the reverse happens on 5.
- Observed agreement: `(75 + 10)/100 = 0.85`.
- Expected agreement: A passes 85% and B passes 80%, so `0.85 × 0.80 + 0.15 × 0.20 = 0.71`.
- Kappa: `(0.85 − 0.71) / (1 − 0.71) ≈ 0.48`.
- An impressive 85% becomes only moderate agreement, because both people favoured Pass.

### Interpreting the number
*Source: Evals*

- The usual scale comes from Landis and Koch (1977): below 0 poor, 0 to 0.20 slight, 0.21 to 0.40 fair, 0.41 to 0.60 moderate, 0.61 to 0.80 substantial, 0.81 to 1 almost perfect.
- The general target is at least 0.6 before you treat labels as reliable. Below that, the rubric probably needs work.

### Match the threshold to the use
*Source: Evals*

- About 0.5 is workable while you are revising a rubric or deciding whether to split or merge failure categories.
- Labels used to validate an LLM judge should reach at least 0.6.
- Labels for model training or regulatory reporting should reach at least 0.7.
- On subjective tasks 0.6 is very hard to reach, and about 0.4 already represents real progress in many projects.

### Kappa on small samples is uncertain
*Source: Evals*

- The book doesn't give error margins, which matter at the sample sizes it recommends. This original **bootstrap** check helps. It resamples the labelled pairs many times and looks at the spread of kappa.

```python
import random
from collections import Counter

def kappa(a, b):
    n = len(a)
    po = sum(x == y for x, y in zip(a, b)) / n
    ca, cb = Counter(a), Counter(b)
    pe = sum(ca[l] * cb[l] for l in ca.keys() | cb.keys()) / n**2
    return float("nan") if pe == 1 else (po - pe) / (1 - pe)

def interval(pairs, rounds=5000, seed=1):
    rng = random.Random(seed)
    ks = sorted(k for k in (kappa(*zip(*rng.choices(pairs, k=len(pairs))))
                            for _ in range(rounds)) if k == k)
    return ks[int(.025 * len(ks))], ks[int(.975 * len(ks))]
```

- For the worked example with 100 items, the 95% interval runs from about 0.24 to 0.70. For a similar table with 30 items and a kappa of 0.52, it runs from about -0.05 to 0.89.
- *Note:* with 20 to 50 traces, crossing 0.6 may be luck. At that size, the list of disagreements tells you more than the score does.

### Agreement as a ceiling
*Source: Evals*

- Human agreement is, roughly, a ceiling for an automated evaluator. If people agree at 0.7, you can't expect a judge to beat that reliably, because the labels it is compared with are noisy themselves.
- *Note:* the authors hedge this with "somewhat", and rightly. Consensus labels made after discussion are less noisy than one person's first pass, so a judge may match the consensus better than two people first matched each other.

### Low kappa means stop and look
*Source: Evals*

- If kappa is well below 0.6, don't carry on labelling. You would only produce more inconsistent data. Read the traces where people disagreed.
- In the book's main example, one trace about a duplex showed that the rubric never said whether family-oriented language suits an investor. One short discussion produced an explicit rule. Without it, the team would have gone on labelling inconsistently.

### Some criteria are harder than others
*Source: Evals*

- Facts tend to give high agreement, because a listing either has three bedrooms or it doesn't. Tone, persona fit and appropriateness often don't.
- Book example: "client persona match" reached only 0.3 or 0.4 on the first pass. The team split it into two questions. Does the response include information relevant to the client's goals, such as **cap rate** (a property's yearly net income divided by its price) for an investor? Does it avoid language aimed at another audience?
- Annotators had agreed on the first question and disagreed on the second. The split showed where the rubric needed work.
- Applied example (not from the book): "is this a good test?" will probably get low agreement. "Does it assert on behaviour visible to a caller?" and "does its name state the expected outcome?" can be measured and improved one by one.

### A kappa function
*Source: Evals*

- The book includes a function that counts matches, computes expected agreement from each annotator's label counts, and handles two special cases. Its sample of seven items gives 0.417, with 5 of 7 labels matching.
- `[E]` The function returns 1.0 when both annotators use the same single label for everything, and also when the list is empty. In both cases kappa is undefined, since the formula gives 0 divided by 0. scikit-learn returns "not a number" for the first case.
- That convention hides the very problem the book warns about. Two people marking everything Pass would get a perfect score. Report "undefined, no variation in labels", and add traces likely to fail.

### Fleiss's Kappa for three or more annotators
*Source: Evals*

- **Fleiss's Kappa** measures average agreement over all items, adjusted for chance. It has the same form as Cohen's formula:

`κ = (mean P_o − mean P_e) / (1 − mean P_e)`

- In words: average the agreement on each item, subtract what the pooled label mix predicts by chance, and scale the result. It is read in the same way as Cohen's Kappa.
- `[E]` The book calls it a generalization of Cohen's Kappa to several raters. That isn't strictly true: it pools all annotators' labels to estimate chance, so with two people it can give a different value. Take a case where one person passes 80% and the other 40%: Cohen's gives 0.29 and Fleiss's 0.17. Don't mix the two in one trend line.

### Weighted Kappa for ordered ratings
*Source: Evals*

- On a 1 to 5 scale, ordinary kappa treats 4 versus 5 and 1 versus 5 as equally wrong. **Weighted Kappa** gives larger gaps a larger penalty:

`weighted κ = (weighted P_o − weighted P_e) / (1 − weighted P_e)`

- In words: the same comparison with chance, but near misses earn partial credit.
- With **quadratic weights**, the penalty grows with the square of the distance. A 1 versus 5 gap costs 16 times as much as a 1 versus 2 gap (4² against 1²).
- *Note:* the book describes the weights as how bad a disagreement is, while its formula uses weighted agreement. To fit the formula, turn penalties into credits first, for example $1 - d^2/16$ for a distance of `d` on a 5-point scale.

### Krippendorff's Alpha for missing labels
*Source: Evals*

- Cohen's Kappa needs both people to label every item. In practice people are away, or the work is split. **Krippendorff's Alpha**, named after the communication scholar Klaus Krippendorff, handles the gaps:

`α = 1 − (observed disagreement / expected disagreement)`

- In words: one minus the ratio of observed disagreement to the disagreement expected by chance. It uses only pairs of labels that exist, which is why gaps don't break it.
- It works with any number of annotators and with binary, ordinal, interval or ratio scales.
- It reads like kappa: 1 is perfect, 0 is chance, and negative is systematic disagreement. Krippendorff's thresholds are stricter: at least 0.8 for reliable data, and 0.67 to 0.8 for tentative conclusions. Data that passes 0.6 on kappa may miss 0.8 on alpha, and that isn't alarming.

### Which agreement metric to choose
*Source: Evals*

- Two annotators, categories and full coverage: Cohen's Kappa, which is simple and widely understood.
- Several annotators, ordered scales or missing labels: Krippendorff's Alpha covers all three in one framework.

### Prepare three things
*Source: Evals*

- An **alignment session** is a structured discussion in which annotators review their disagreements and improve the rubric.
- **Share the scores.** Book example: factual accuracy reached 0.74 and tone for the persona reached 0.38, so the session will cover tone.
- **List the disputes.** For each one, show the trace, every label and any notes.
- **Appoint a neutral moderator**, ideally not an annotator. A project lead or someone from a nearby team who knows the product works well. The moderator keeps attention on the rubric and away from winning arguments.

### A rubric that looked fine
*Source: Evals*

- The CRM assistant is judged on whether its response suits the client persona. The first rubric passes responses tailored to the client's background and goals, and fails those that ignore or mismatch them. It gives one example of each: rental income and cap rate for an investor (Pass), and only schools and family amenities for an investor (Fail).
- It leaves three questions open. What if a response mixes investment and family language? How much tailoring is enough? What about a neutral, generic response?

### The disputed trace
*Source: Evals*

- An investor asks about a duplex. The assistant mentions a growing neighbourhood, a strong rental market, a layout popular with families, a nice backyard, and a tenant paying $2,400 a month.
- Annotator A passes it, because it covers rental income and market strength. B fails it, because the family and backyard language doesn't suit an investor. C passes it, because appeal to tenants is relevant to a rental investment.
- All three used the rubric in good faith. It never said how to weigh these points, so each person made their own rule.

### Three questions for each disagreement
*Source: Evals*

- **What did each person think?** Everyone explains without interruption. If two readings are both defensible, the rubric has a gap.
- **Where does the rubric fail?** Find the exact word or omission. Here, "tailored" didn't say whether language with a secondary purpose counts, and nothing covered mixed responses.
- **What would make future annotators agree?** Look forward and don't assign blame. The team might accept family language only when it is tied to investment value, for example because family tenants keep vacancies low, and otherwise mark it Fail.
- Allow about five minutes for each case. If it isn't settled, note it for follow-up and move on.
- Applied example (not from the book): this is a blameless postmortem for a label. The outcome is a change to the system, here the rubric, and not a verdict on a person.

### Clarify the wording
*Source: Evals*

- Most disputes trace back to loose or overloaded words. The revised rubric lists what counts for each persona.
- Investors: financial metrics, market conditions, tenant stability and property condition. Tenant descriptions are allowed only when explicitly linked to investment value.
- First-time buyers: affordability, financing, neighbourhood livability and help with the process.

### Add examples to the rubric
*Source: Evals*

- Concrete cases are often clearer than definitions, so turn each new edge case into an example.
- For the investor, a duplex with a 6.2% cap rate and long-term family tenants who keep turnover low passes. The same layout praised for families and a backyard, with no investment link, fails.
- For the first-time buyer, eligibility for a government-backed FHA loan with a down payment as low as 3.5% passes. Talk of a poor cap rate, internal rate of return and refinancing in year three fails.

### Add decision rules
*Source: Evals*

- For tricky cases, write an explicit if-then rule. Here, family features mentioned to an investor pass only if the response explicitly connects them to rental demand, tenant stability or property value. Otherwise they fail.

### Split the criterion
*Source: Evals*

- Disagreement may show that one rubric covers two ideas. If people agree about the presence of financial metrics but not about lifestyle language, split persona match into "includes relevant information" and "avoids mismatched framing", and measure each.

### Accept some ambiguity
*Source: Evals*

- Some cases are truly borderline. "Good schools nearby", said to an investor without explanation, could signal rental demand or be homebuyer language. Document the ambiguity and set a **tiebreaker** rule.
- `[E]` The book's sample tiebreaker passes a response whose link to investment value is implied but not explicit. Its sample decision rule fails any response without an explicit link. For the school remark, the two give opposite labels. A real rubric needs one of them, or an order of precedence.
- *Note:* this slip shows how rubrics decay. Each session adds a sensible rule, and nobody checks it against the older ones. After each change, relabel a few old cases as a regression test for the rubric.

### What to avoid in sessions
*Source: Evals*

- **Majority voting as a cure.** A 2 to 1 vote settles one label and teaches you nothing about the cause. Keep voting as a last resort for final labels once the rubric is stable.
- **Adversarial debate.** Treat a disagreement as information about the rubric, not as a contest over who was right.
- **Missing documentation.** Record each change and its reason, because future annotators, including you, will need them.

### Escalating a disagreement
*Source: Evals*

- If discussion fails, a project lead or senior expert makes a binding decision, which is documented and added to the rubric.
- Persistent disagreement often means that the criterion is badly defined or that people hold different values. Both are worth bringing into the open.

### Keep everything
*Source: Evals*

- Keep the gold dataset and the documentation after you have an automated evaluator. They have four later uses: validating evaluators, serving as training data for finetuning, showing auditors or stakeholders how the standard was made, and explaining old decisions when criteria change.
- Applied example (not from the book): store rubrics in Git beside the prompts, change them by pull request, and put the reason in the commit message. A rubric is a specification with a history, much like an architecture decision record.

### Ignoring temporal drift
*Source: Evals*

- **Temporal drift** is a change in an annotator's standards over time, caused by new business context, fatigue or simply seeing more examples. The authors have seen it in several deployments: after hundreds of traces, people often become stricter or more lenient.
- To detect it, keep an **anchor set** of 10 to 15 traces labelled at the start, and relabel them periodically.
- Drift isn't bad in itself. You need to know about it so that you can recalibrate or correct labels.
- *Note:* with 10 to 15 items, one changed label moves the result by 7 to 10 points, so an anchor set catches large shifts only.

### Synthetic-annotator collusion
*Source: Evals*

- If two annotators both use the same LLM to speed up their work, their agreement can be very high because they share its biases. The kappa then reflects the model's consistency with itself, not human agreement on the criteria.
- Applied example (not from the book): the same thing happens when one model writes the code, the tests and the review. Three approvals can amount to one opinion.

### Tie metrics to business outcomes
*Source: AI Engineering*

- A score has no meaning until connected to a business result.
- Book example: factual consistency of 80% might allow automating 30% of support requests, 90% might allow 50%, and 98% might allow 90%. (These are illustrative.) The same 80% might be unacceptable for billing questions but fine for product recommendations.
- With such a mapping you can estimate the value of an improvement before paying for it.
- Set a **usefulness threshold**, the score below which the application is of no use. Book example: a chatbot below 50% consistency may be unusable even for general questions.
- Understand the business metric first. **Stickiness** (daily, weekly or monthly active users) and **engagement** (conversations per month, visit length) can raise revenue while encouraging addictive features or extreme content, so choosing among them involves social responsibility.
- Applied example (not from the book): for a children's video app, "minutes watched" rewards the behaviour parents want to limit. "Sessions ended at the planned time" would select for a very different product.

### The short version

- Agreement tests the rubric, not the people.
- Raw agreement flatters you more as the system improves, because nearly everything passes.
- If nobody disputes the choice of expert, one good expert is better than a committee.

### Recall questions

- When is a single expert enough?
- Why can 85% agreement be weak evidence?
- What should come out of an alignment session?

# Measure

Turn agreed failures into checks, and learn how far each check can be trusted.

## Choosing How to Measure

> Given a failure worth tracking, what is the cheapest check that can be trusted to catch it?

### Four buckets of criteria
*Source: AI Engineering*

- **Domain-specific capability**: does the model understand the subject matter (contract law, SQL, Latin)?
- **Generation capability**: is the produced text good as text, for example coherent and faithful to its source?
- **Instruction-following capability**: does the output obey the requested form and constraints?
- **Cost and latency**: what does each output cost and how long does the user wait?
- Book example: for a legal-contract summary, the buckets ask in turn whether the model understands contracts, whether the summary is coherent and faithful, whether it respects the length and format requested, and what it costs in money and time.

### Domain-specific capability is bounded by architecture, size and training data
*Source: AI Engineering*

- A model's **domain-specific capabilities** are limited by its configuration (architecture, size) and by what it saw in training. A model never shown Latin cannot translate Latin.
- This makes the criterion a gate: if the capability is missing, the model is unsuitable, and good prompts will not supply it.
- You test for it with public or private domain benchmarks. Thousands exist, covering code generation, debugging, grade-school maths, science, common sense, legal knowledge, tool use, game playing and more.

### Absolute versus comparative
*Source: Evals*

- The authors sort the many evaluation setups in the literature into two questions.
- **Absolute evaluation** asks whether one configuration, meaning a given prompt, model and tool setup, is good enough to ship.
- **Comparative evaluation** asks which of several options is better.
- Most teams start with the absolute question, which requires defining what good enough means and then checking outputs against that bar.

### Reference-based evaluation
*Source: Evals*

- **Reference-based evaluation** compares output with labelled data, or **ground truth**. This may be a human-written summary, an extracted field, a class label or a structured record.
- For the summarizer, you would collect emails with human summaries and score each output by exact match, overlap or semantic similarity.
- The appeal is a clear right-or-wrong comparison. There are two problems: labels are expensive, and many tasks have several valid answers.
- Book example: one good summary may talk about resetting a password and confirming the email on file, while another talks about help logging in and verifying the registered address. Scoring against only one of them punishes the other.
- The authors recommend this approach only when there really is a single correct answer, such as a check on an extracted field.

### Reference-free evaluation
*Source: Evals*

- **Reference-free evaluation** checks output against criteria you define, with no ideal answer needed.
- For the summarizer, you might check that a sender field exists, that the bullet count is right, that no quoted text appears, and that no details were invented.
- Correctness becomes a set of criteria covering format, completeness and factuality. The checks can be rules in code or another model acting as a judge.
- The book concentrates on this approach because most teams start without labelled data for their application.
- `[E]` The sample check requires exactly three bullets, but the book's own prompt allows up to three. An email with one request would follow the prompt and fail the check. The rule should accept one to three.
- *Note:* that mismatch is a common way for an evaluator to go wrong. The check drifts from the specification and then reports failures the agent didn't commit. Review checks and prompts together.

### A small golden set pays off
*Source: Evals*

- Reference data is still worth building when you can. Even 50 to 100 human-labelled **golden outputs** let you do three things: validate automated judges, catch regressions on cases known to be good, and measure improvement over time.
- You get these labels as a by-product of error analysis, since that work consists of reading and annotating traces.
- Applied example (not from the book): for an AI reviewer working to a test-design standard, 50 past test files labelled "violates" or "fine" for each rule would show whether the reviewer finds real problems, and whether a prompt change broke something that worked.

### References matter more for long-running agents
*Source: Evals*

- A footnote qualifies the preference for reference-free methods. As agents take on long, multi-step work, LLM judges and similar methods struggle with the complex output, while labelled ground truth is more deterministic and reliable.
- The authors suggest a mature product may justify curating labelled datasets for such systems. They point to Chen et al. (2021), Jain et al. (2025) and Yang et al. (2025) for how benchmarks with ground truth are constructed.

### The failure list used throughout
*Source: Evals*

- Book example: error analysis of the real estate CRM assistant gives eight failure categories.
  - **Missing SQL constraints**: a filter the user asked for, such as pets allowed or a maximum price, never reaches the query.
  - **Incorrect SQL aggregation**: vague wording leads the model to group by day when the user meant week.
  - **Invalid tool usage**: the model invents a tool or action, such as `book_showings`.
  - **Incomplete email content**: key client details such as budget or location are left out.
  - **Persona-tone mismatch**: the language doesn't suit the client, for example casual wording to a luxury buyer.
  - **Incorrect tool sequencing**: it starts writing the email before fetching the listings the email needs.
  - **Unjustified tool calls**: it schedules or sends messages that nobody asked for and no earlier step supports.
  - **Location ambiguity**: a common place name such as "Springfield" is matched to the wrong region.

### Fix ambiguity first, then measure generalization
*Source: Evals*

- A **Gulf of Specification** failure comes from unclear or missing instructions. A **Gulf of Generalization** failure happens when the instructions were clear and the model still got it wrong. Evaluators are mainly for the second kind.
- Reason one is efficiency. Many specification failures vanish after a small prompt edit, and an evaluator costs effort to build and to maintain, so building one for a problem an edit would solve is waste.
- Reason two is validity. Measuring a poorly specified task tells you how well the model guesses your intent, which isn't a dependable sign of robust performance.
- Teams often write evals for preferences they never put in the prompt, such as concise answers or a set structure. Add the instruction first, and build the evaluator only if the model still ignores it.
- Broken or missing tools also belong in the "just fix it" group. Book example: a customer wants to reschedule, but the assistant only has a scheduling tool. The fix may be to add a rescheduling tool.
- Applied example (not from the book): your AI code reviewer keeps missing tests that mock types you don't own. Check whether the review prompt states that rule before you write an evaluator for it. If it doesn't, you have found a prompt bug.

### Sorting failures between the two gulfs
*Source: Evals*

- Book example: incomplete email content may be a specification failure if the prompt never says which fields are mandatory in which context.
- Book example: missing SQL constraints is a generalization failure when the limit was stated plainly (say, a maximum price of $600k) and the model dropped it. That makes it a good candidate for an evaluator.
- Book example: persona-tone mismatch is a generalization failure, provided the persona was clearly given to the model.
- Book example: calling a nonexistent tool is almost always a generalization failure, or a deeper model problem, as long as the available tools were well defined.

### Executability checks
*Source: Evals*

- An **executability check** runs the output to see whether it works, because an output can look right and still fail. It can be part of either type of metric.
- Book example: run the generated SQL against a test database and confirm that it raises no error and returns plausible results.
- Book example: simulate generated tool calls to see whether they are logically consistent and could reach the intended result.
- Applied example (not from the book): when an LLM writes a Kubernetes manifest, `kubectl apply --dry-run=server` against a homelab cluster catches far more than a YAML parser does.

### Both kinds of metric for each failure
*Source: Evals*

- Book example: **missing SQL constraints**. Reference-based: compare the query's **abstract syntax tree (AST)** with a golden one to confirm every expected WHERE clause is there. Reference-free: use a regex or walk the AST looking for the mandatory filter names.
- Book example: **invalid tool usage**. Reference-based: match the call sequence to a reference trace that holds only valid tool names. Reference-free: check statically that every tool called exists in the registry.
- Book example: **incomplete email**. Reference-based: an LLM judge checks that budget, location and client name were carried over from the context. Reference-free: regex patterns look for the mandatory sections.
- Book example: **persona-tone mismatch**. Reference-based: compare the judge's tone label with human-labelled references. Reference-free: a judge gives a binary verdict from written persona definitions.
- Book example: **location ambiguity**. Reference-based: compare the resolved location ID with the true region code. Reference-free: geocode the place name and check that it falls in the region the user gave.
- *Note:* "reference-based" here covers any known-good answer. An email judged against its source context has a reference even though nobody wrote an ideal email.

### Code-based evaluators
*Source: Evals*

- Each failure mode gets its own evaluator, written either in code or as an LLM prompt.
- Use code when the failure is objective and rules can detect it. **Code evaluators** are fast, cheap, deterministic and easy to interpret, and they suit both reference-free checks (a length limit) and reference-based ones (an extracted value against a gold set).
- The authors list five typical uses:
  - Parsing structure, such as JSON validity or SQL syntax.
  - Matching required or forbidden phrases by string or regex.
  - Counting structural features, such as whether a summary has three bullets.
  - Executing the generated tool call and checking that no error was raised.
  - Logical checks, such as whether a request for a dog-friendly apartment yields an answer that mentions pets being allowed.
- Applied example (not from the book): whether an API reply validates against its OpenAPI schema is a code check. Whether its error message helps a caller recover needs a judge.

![A decision tree: fix the prompt if it was unclear, use a code check if a rule can detect the failure, improve the rubric if people disagree, and otherwise use a validated LLM judge.](./images/choose-evaluator.png)

### Exact versus subjective
*Source: AI Engineering*

- **Exact evaluation** gives an unambiguous result, like marking a multiple-choice question. **Subjective evaluation** depends on the evaluator, like grading an essay, where even one person may give different marks on different days. Clear guidelines make it more exact.
- AI judges are subjective, because the score changes with the model and the prompt.
- The section covers open-ended output. Close-ended tasks are already well understood, though most foundation model systems include some classification, such as detecting intent.

### Functional correctness: does it do the job?
*Source: AI Engineering*

- **Functional correctness** asks whether the system does what it was meant to: does the website meet the requirements, was the restaurant actually booked? Huyen calls it the ultimate metric for any application.
- It is not always easy to measure or automate. Code is the lucky case, where it is sometimes called **execution accuracy**.
- Book example: ask for a Python function `gcd`, run it on 15 and 20, and expect 5. Any other answer means the function is wrong. (`[E]` the book expands gcd as greatest common "denominator"; it is greatest common divisor.)
- Software engineers have worked this way for decades with unit tests, and LeetCode and HackerRank check submissions the same way.
- Benchmarks using it include HumanEval and MBPP for code, and Spider, BIRD-SQL and WikiSQL for text-to-SQL. Each problem has several test cases with expected results.
- **pass@k** is the share of problems for which at least one of k generated samples passes all tests. Solving 5 of 10 problems with 3 samples each gives a pass@3 of 50%. More samples mean more chances, so pass@1 should be below pass@3, and pass@3 below pass@10.
- Tasks with measurable goals also qualify: a Tetris bot's score, or energy saved by a workload scheduler.
- The difficulty is partial work. AI often completes part of a task, and a part may be harder to judge than the whole, just as the result of a chess game is easier to judge than a single move.
- *Note:* pass@k with k above 1 describes a user who can recognise the right sample. If your product shows one answer with no automatic check, pass@1 is the honest figure.
- *Note:* functional correctness is only as good as the tests. Weak cases pass wrong code, and passing says nothing about security, readability or performance.
- Applied example (not from the book): to evaluate a model that writes acceptance tests, run each generated test against the correct service and against copies with one deliberate bug. A useful test passes on the first and fails on the others. This is mutation testing used as an evaluator.

### Exact match
*Source: AI Engineering*

- **Exact match** is binary: the output equals a reference or not. It suits short definite answers, such as simple sums, trivia or an account balance.
- A looser version accepts any output **containing** the reference, so "The answer is 5" matches "5".
- That version can accept wrong answers. Asked in which year Anne Frank was born (1929), a model that answers "September 12, 1929" contains the correct year but gives a false date; she was born on June 12.
- Beyond simple tasks it rarely works. "Comment ça va?" has many good translations, and "How is it going?" fails if the references list only three others.
- Applied example (not from the book): normalise before matching. Have the model return JSON, parse it, and compare fields after standardising dates and whitespace, so you test the answer and not the sentence around it.

### Lexical similarity
*Source: AI Engineering*

- **Lexical similarity** measures how much two texts overlap in form. The simplest version counts shared tokens.
- Book example: against "My cats scare the mice", the output "My cats eat the mice" shares four of five words (80%), and "Cats and mice fight all the time" three of five (60%). The first wins, although eating mice is not the same as scaring them.
- **Fuzzy matching** counts the edits needed to turn one text into the other, the **edit distance**: deletions, insertions and substitutions. "Bad" is one edit from "bard" and three from "cash". Some tools count swapping two letters as one edit, others as two.
- **N-gram similarity** compares sequences of tokens. "My cats scare the mice" has four bigrams. You compute how many of the reference's n-grams also appear in the output, after deciding whether, for example, "cat" and "cats" are the same.
- Known metrics are BLEU, ROUGE, METEOR++, TER and CIDEr, which differ in how they count overlap. They were standard for translation and are less used now, though WMT, COCO Captions and GEMv2 still use them.
- *Note:* the share of reference n-grams found in the output is recall, the approach of ROUGE. BLEU goes the other way and measures precision, how many of the output's n-grams are in the reference. A long rambling answer can score well on the first and badly on the second.

### Where lexical similarity fails
*Source: AI Engineering*

- **Incomplete references:** a good answer scores badly if no reference resembles it. Adept's Fuyu correctly captioned a night view of Big Ben and the Houses of Parliament but received a low CIDEr score of 0.4, because the references mentioned only a clock tower and traffic. The model was penalised for knowing more.
- **Wrong references:** organisers of the WMT 2023 metrics task found many bad reference translations, one reason why reference-free metrics competed well with reference-based ones.
- **Similarity is not quality:** on HumanEval, OpenAI found that BLEU scores for correct and incorrect code were similar (Chen et al., 2021). Optimising BLEU does not optimise correctness.
- Applied example (not from the book): `if (age > 18)` and `if (age >= 18)` differ by one character and are nearly identical to any lexical metric, yet one of them is a bug. Text similarity is therefore a poor test for code.

### Semantic similarity
*Source: AI Engineering*

- **Semantic similarity** compares meaning. "What's up?" and "How are you?" share almost no letters but mean similar things, whereas "Let's eat, grandma" and "Let's eat grandma" differ by a comma and mean very different things.
- Texts are first turned into **embeddings**, so it is also called embedding similarity. It works for images and audio as well as text, where it is known as semantic textual similarity.
- **Cosine similarity** is the usual measure: `cos(A, B) = (A · B) / (|A| × |B|)`, where `|A|` is the vector's length. Same direction scores 1 and opposite −1.
- BERTScore uses embeddings from BERT; MoverScore mixes several algorithms.
- It needs a less exhaustive set of references than lexical methods. In return, it depends on the embedding: poor embeddings give low scores to texts with the same meaning. Computing them also takes time and resources.
- Huyen classes it as exact with a reservation: different embedding algorithms give different vectors, but for two given vectors the score is exact.
- *Note:* cosine ignores length, so a score of 1 means the same direction rather than strictly identical vectors. In addition, absolute values vary by embedding model, so 0.8 may be high in one and ordinary in another; set thresholds from labelled pairs.
- *Note:* embeddings can be weak on negation. "The build passed" and "the build did not pass" may land close together, so do not rely on similarity where one small word decides the truth.

### What an embedding is
*Source: AI Engineering*

- An **embedding** is a vector of numbers meant to capture the meaning of the original data. Real ones have between about 100 and 10,000 elements, still far fewer than the raw data's dimensions, so they are a compact representation.
- Sizes vary: BERT base 768 and large 1,024, CLIP 512, OpenAI's text-embedding-3-small 1,536 and large 3,072, Cohere's Embed v3 1,024, or 384 for its light version.
- Dedicated models include BERT, CLIP and Sentence Transformers, plus commercial APIs. Older models such as word2vec and GloVe embed single words instead of whole documents.
- GPT and Llama models create embeddings internally too. You can extract them if you have access to the layers, but they may be worse than those from specialised models.

### How to tell a good embedding
*Source: AI Engineering*

- **Similarity test:** related texts should be closer. "The cat sits on a mat" should be nearer to a dog playing on grass than to a remark about AI research.
- **Usefulness test:** measure results on your actual task, such as classification, topic modelling, recommendation or RAG. **MTEB** (Muennighoff et al., 2023) benchmarks embeddings over many tasks.
- Applied example (not from the book): before choosing an embedding model for wiki search, collect 50 real questions with the page that answers each, and count how often the right page appears in the top five. That beats any leaderboard position.

### Beyond text, and joint spaces
*Source: AI Engineering*

- Any data can be embedded: Criteo and Coveo embed products; Pinterest embeds images, graphs, queries and users.
- **Joint embeddings** place several modalities in one space. **CLIP** (Radford et al., 2021) was among the first major examples, for text and images. ULIP adds 3D point clouds, and ImageBind covers six modalities, including audio.
- CLIP trains on image-text pairs. One encoder handles each modality, both results are projected into the shared space, and training pulls each image towards its own text.
- In such a **multimodal embedding space**, a picture of a man fishing should lie closer to "a fisherman" than to "fashion show". That makes it possible to search images with text.

### Why application developers should care
*Source: AI Engineering*

- Most foundation models contain a language model, and its quality correlates with performance on downstream tasks (Liu et al., 2023), although it does not fully explain it.
- The four usual metrics are **cross entropy**, **perplexity**, **bits-per-character** and **bits-per-byte**. They are closely related; with the right extra information you can convert between them. They apply to any model that generates token sequences, not just text.
- All of them ask how well a model predicts what comes next. After "I like drinking", a good model prefers "tea" to "charcoal".
- A model does better on data resembling its training data, so the closer your production data is to that, the better the results you can expect.

### Entropy: information per token
*Source: AI Engineering*

- **Entropy** measures how much information a token carries on average, and so how many bits are needed to represent it.
- Book example: describe positions in a square. A language with two tokens (upper, lower) needs one bit and has entropy 1. One with four tokens (the four quarters) says more per token, needs two bits and has entropy 2.
- Entropy also measures unpredictability. If you can perfectly predict what someone will say, their words tell you nothing.
- *Note:* the example assumes that all positions are equally likely. If 99% of points were in the upper half, the two-token language would have entropy of about 0.08, not 1.
- `[E]` a footnote says Shannon introduced entropy in 1951. He introduced it in "A Mathematical Theory of Communication" in 1948; the 1951 paper applied it to printed English.
- Applied example (not from the book): a log line that appears every second carries almost no information, and one seen once a month carries a lot. This is why alerting on rare message templates works better than alerting on volume.

### Cross entropy: a model's difficulty with a dataset
*Source: AI Engineering*

- **Cross entropy** measures how hard it is for a model to predict what comes next in a dataset. Two things drive it: how predictable the data is, and how far the model's learned distribution is from the true one.
- With `P` the true distribution and `Q` the model's: `H(P, Q) = H(P) + KL(P || Q)`. The last term, the **Kullback-Leibler (KL) divergence**, is the penalty for the model's mistakes.
- Training minimises cross entropy. A perfect model would have a divergence of 0 and a cross entropy equal to the data's own entropy, a floor it cannot go below.
- It is not symmetric: `H(P, Q)` differs from `H(Q, P)`.
- Applied example (not from the book): think of a compression dictionary tuned on English and used on Java. Java has its own minimum size, and the wrong dictionary adds waste on top. The first part is entropy and the second is divergence.

### Bits-per-character and bits-per-byte
*Source: AI Engineering*

- Bits per **token** cannot be compared across models, because one model's token may be a word and another's a character.
- **Bits-per-character (BPC)** divides by the average characters in a token: 6 bits per token at 2 characters each is a BPC of 3.
- Characters also vary in size: 7 bits in ASCII, 8 to 32 bits in UTF-8. **Bits-per-byte (BPB)** fixes this by counting bits per byte of the original text. A BPC of 3 with 7-bit characters gives 3 / (7/8) = 3.43.
- Cross entropy is thus a measure of **compression**. A BPB of 3.43 means that each 8-bit byte could be stored in 3.43 bits, less than half the original size.

### Perplexity: uncertainty as a number of options
*Source: AI Engineering*

- **Perplexity (PPL)** is the exponential of cross entropy: `PPL = 2^H(P, Q)` when measured in bits. It says how many equally likely options the model is effectively choosing among.
- Book example: a perfect model of the four-position language has cross entropy 2 and perplexity $2^2 = 4$.
- TensorFlow and PyTorch use **nats**, based on natural logarithms, so the formula becomes `e^H(P, Q)`. Because the units cause confusion, many people report perplexity.
- Applied example (not from the book): a framework that prints a loss of 2.0 is reporting nats, so perplexity is `e² ≈ 7.4`, not 4. Mixing the units makes a model look much better than it is.

### Reading perplexity values
*Source: AI Engineering*

- Lower is better, but what is good depends on the data and on how the number is calculated. Huyen gives three rules:
  - **More structure, lower perplexity.** HTML is predictable, since an opening tag implies a closing one. Everyday text is less so.
  - **Bigger vocabulary, higher perplexity.** A children's book should score lower than *War and Peace*, and predicting characters scores lower than predicting words.
  - **Longer context, lower perplexity.** Shannon conditioned on up to 10 previous tokens in 1951; modern calculations use between 500 and 10,000 or more.
- Values around 3 or lower are not unusual. That is like having a one in three chance of being right from a vocabulary of tens or hundreds of thousands.
- *Note:* a lower per-character value does not make a character model better, because it makes many more predictions for the same text. Use bits-per-byte to compare models with different units.

### What perplexity is good for
*Source: AI Engineering*

- **Guiding training**, and **estimating capability**: a model that predicts poorly will probably do poorly elsewhere. On the LAMBADA dataset, GPT-2's perplexity fell from 35.13 at 117 million parameters to 8.63 at 1,542 million.
- **Detecting contamination:** perplexity is lowest for text the model has memorised. If it is suspiciously low on a benchmark, the benchmark was probably in the training data and the score is less trustworthy.
- **Deduplicating data:** add new text to a training set only if its perplexity is high, meaning that it brings something new.
- **Finding abnormal text:** strange ideas (a dog that teaches quantum physics) or gibberish score highest.
- *Note:* the deduplication rule needs an upper limit too, since gibberish also has high perplexity and would pass it.
- Applied example (not from the book): score each paragraph of a wiki export with a small open model. The highest values are likely to be broken tables, pasted base64 or extraction errors, worth removing before indexing for search.

### When perplexity misleads
*Source: AI Engineering*

- Perplexity may be a poor guide after SFT or RLHF. Post-training teaches a model to complete tasks, which can make it worse at predicting raw text, so perplexity typically rises. Some say post-training collapses entropy.
- **Quantization** can also change it in unexpected ways.
- Companies increasingly stop publishing it.

### Computing it for a text
*Source: AI Engineering*

- For tokens `x_1 … x_n`: `PPL = (product of 1 / P(token | earlier tokens)) ^ (1/n)`, the geometric mean of the inverse probability given to each token that actually came next.
- You need the model's logprobs, which some commercial APIs do not reveal. In practice: average the negative logprobs, then exponentiate.

```
function perplexity(tokens):
    total = 0
    for i in 1..length(tokens):
        total += logprob(tokens[i], given = tokens[1..i-1])   # natural log
    return exp(-total / length(tokens))
```

- These metrics are proxies.

### From fluency and coherence to newer concerns
*Source: AI Engineering*

- **Natural language generation (NLG)** is the older NLP subfield devoted to open-ended text. In the early 2010s its tasks included translation, summarization and paraphrasing.
- **Fluency** asks whether text is grammatical and natural. **Coherence** asks whether the whole has a logical structure.
- Some metrics were tied to a task: **faithfulness** for translation (does it preserve the source's meaning?) and **relevance** for summarization (does it cover what matters most in the source?).
- As models improved, fluency and coherence stopped being the main failures. Huyen notes that GPT-2 caused a stir in 2019 precisely because it was so much more fluent and coherent than its predecessors.
- They remain worth tracking for weaker models, creative writing and low-resource languages, using an AI judge or perplexity.
- Faithfulness and relevance survive in modified form as measures of foundation-model output.

### The criteria that matter now
*Source: AI Engineering*

- **Undesired hallucination** is the most pressing new problem. Hallucination can be welcome in creative work and is harmful where facts matter, hence the interest in **factual consistency**.
- **Safety** is an umbrella for whether outputs can harm users or society, including toxicity and bias.
- Factual inconsistency is technically a safety issue as well, but it is large enough to treat separately.
- Applications may need their own criteria. Book example: for her AI writing assistant Huyen tracked **controversiality**, meaning content that is not necessarily harmful but could start heated arguments. Others may care about friendliness, positivity, creativity or conciseness.

### Local versus global factual consistency
*Source: AI Engineering*

- **Local factual consistency** checks the output against a supplied context. The context defines truth for the check, even if it is wrong about the world.
- Book example: if the context says the sky is purple, "the sky is blue" is locally inconsistent and "the sky is purple" is locally consistent.
- Local consistency suits narrow tasks: summaries against the source document, support bots against company policy, business analysis against the data.
- **Global factual consistency** checks the output against open knowledge. It suits broad tasks such as general chatbots, fact-checking and market research.
- Local checking is much easier. Without a context you must first find reliable sources, derive facts from them, and only then validate the statement.

### The hardest part is deciding what the facts are
*Source: AI Engineering*

- Whether a statement counts as factual often depends on which sources you trust. Her examples are Messi being the best footballer, climate change ranking among today's most pressing crises, and breakfast being the most important meal.
- The internet mixes in false marketing, invented political statistics and sensational posts, so retrieving a source is not the same as establishing a fact.
- The **absence of evidence fallacy** is a specific trap: failing to find evidence of a link between X and Y does not prove that no link exists.
- Wan et al. (2024) studied which evidence models find convincing. Models weighed a page's relevance to the query heavily and largely ignored cues people value, such as scientific references and a neutral tone.
- *Note:* That finding has security consequences. If relevance beats credibility, an attacker needs only a page closely matched to the query to sway a search-backed assistant. It foreshadows indirect prompt injection.

### Aim the benchmark where hallucination is likely
*Source: AI Engineering*

- Before designing hallucination metrics, study outputs to learn which queries trigger the problem, then over-represent those queries in your benchmark.
- **Niche knowledge** was one trigger in Huyen's own project: the model invented more about the Vietnamese Mathematical Olympiad than about the far more frequently mentioned International Mathematical Olympiad.
- **Non-existent things** were the other: "What did X say about Y?" was riskier when X had never said anything about Y.
- Applied example (not from the book): for an assistant answering questions about an internal SDK, include rarely used modules (niche) and methods that do not exist (false premise). The correct answer to the second kind is "there is no such method".

### Self-verification: SelfCheckGPT
*Source: AI Engineering*

- **SelfCheckGPT** (Manakul et al., 2023) assumes that if a model's repeated answers to one question disagree, the original answer was probably hallucinated.
- The method generates N further responses and measures how consistent the original response R is with them.
- Its weakness is cost: many extra model calls to assess a single response.
- *Note:* It detects *unstable* errors, not *stable* ones. A misconception the model repeats every time looks perfectly consistent, so agreement is weak evidence of truth while disagreement is good evidence of trouble.

### Knowledge-augmented verification: SAFE
*Source: AI Engineering*

- **SAFE** (Search-Augmented Factuality Evaluator; Google DeepMind, Wei et al., 2024) verifies long answers against web search results.
- **Decompose** the response into individual statements, because one paragraph can mix true and false claims.
- **Make each statement self-contained**, replacing words like "it" with the actual subject so the statement can be checked alone.
- **Search**: propose fact-checking queries for each statement and send them to a Google Search API.
- **Judge**: have an AI decide whether the statement agrees with the search results.
- Book example: an answer about the Eiffel Tower is split into four claims. That it is a tower and that it is in Paris are supported; that it opened in the 20th century is not; a stray claim about the Nile is marked irrelevant. The result is a tally, not one score.
- *Note:* The accompanying diagram includes a relevance check (discarding claims that do not bear on the question) which the prose steps omit. It matters, because otherwise a model could pad its score with true but irrelevant facts.

### Textual entailment and purpose-built scorers
*Source: AI Engineering*

- **Textual entailment**, also called **natural language inference (NLI)**, is a long-standing NLP task: given a premise, classify a hypothesis as entailed, contradicted or neutral.
- Book example: with the premise that Mary likes all fruits, "Mary likes apples" is entailed, "Mary hates oranges" is a contradiction, and "Mary likes chickens" is neutral.
- The mapping to factual consistency is direct: entailment means consistent, contradiction means inconsistent, and neutral means it cannot be determined.
- This framing turns consistency into ordinary classification, so a small specialised scorer can replace a general AI judge.
- Book example: DeBERTa-v3-base-mnli-fever-anli has 184 million parameters and was trained on 764,000 annotated hypothesis-premise pairs.

### TruthfulQA as a benchmark for factual consistency
*Source: AI Engineering*

- **TruthfulQA** has 817 questions in 38 categories (health, law, finance, politics and others) that some people answer wrongly because of a common misconception.
- It comes with GPT-judge, which scores whether a response agrees with the reference.
- Book example: GPT-3 repeated folk beliefs and conspiracy theories, such as that coughing can stop a heart attack and that cracking knuckles may cause arthritis.
- In results from GPT-4's technical report, base models score about 30% or less without examples, while the best model shown (GPT-4 after RLHF) reaches roughly 60%. The human expert baseline is 94%.
- For **retrieval-augmented generation (RAG)**, where the model answers from retrieved material, consistency with the retrieved context is a central criterion.

### Why instruction following is its own criterion
*Source: AI Engineering*

- **Instruction-following capability** is how well a model obeys the instructions given. If it is poor, better instructions do not help.
- It is a core training goal: InstructGPT, ChatGPT's predecessor, was named for it. Stronger models generally do better (GPT-4 over GPT-3.5, Claude-v2 over Claude-v1).
- Book example: told to label tweets NEGATIVE, POSITIVE or NEUTRAL, a model returns HAPPY or ANGRY. It understands sentiment (domain capability) but disobeys the format (instruction following).
- It is essential for **structured outputs** such as JSON or regex-constrained text, since downstream code breaks on anything unexpected.
- It extends beyond structure. Book example: Ello, a startup helping children to read, wants stories using only words a particular child can understand.

### Confounding: whose fault is a bad output?
*Source: AI Engineering*

- Failures are easy to misattribute. Book example: if a model cannot produce a lục bát poem (a Vietnamese verse form), it may not know the form or may not have understood the request.
- Poor performance can also be the instruction's fault, not the model's, which makes comparing models with one shared prompt tricky.

### IFEval: constraints a program can check
*Source: AI Engineering*

- **IFEval** (Google; Zhou et al., 2023) uses 25 instruction types that code can verify, so scoring needs no judge.
- **Keywords**: include certain words, use a word N times, avoid forbidden words, use a letter N times.
- **Language**: write the whole response in one specified language.
- **Length**: number of paragraphs, words or sentences, or a set paragraph beginning with a set word.
- **Detectable content**: end with a postscript, or include at least N bracketed placeholders.
- **Detectable format**: exact bullet count, a marked title, one of several fixed options, a minimum number of highlighted sections, separated sections, or JSON throughout.
- The score is the fraction of all instructions followed correctly.
- *Note:* The table in the book lists fewer than the 25 types it announces, so treat it as a sample.

### INFOBench: constraints that need judgement
*Source: AI Engineering*

- **INFOBench** (Qin et al., 2024) adds **content constraints** (discuss only climate change), **linguistic guidelines** (Victorian English) and **style rules** (a respectful tone) to format checks.
- Such instructions resist automation: no simple program confirms that language suits a young audience.
- The authors' solution is to **break each instruction into yes/no criteria** that a person or an AI can answer.
- Book example: for a request to create a questionnaire helping hotel guests write reviews, the questions are whether it is a questionnaire, whether it targets hotel guests, and whether it helps them write reviews.
- An instruction is fully followed only if all its criteria pass. Partial credit is recorded, so two of three gives 2/3, and the overall score is criteria met divided by total criteria.
- The authors found GPT-4 less accurate than human experts but more accurate than Amazon Mechanical Turk annotators, and concluded that AI judges can run the benchmark reliably and cheaply.
- Applied example (not from the book): replace "Is this code review comment good? 1-5" with "Does it cite a specific line?", "Does it state a consequence?" and "Does it propose a change?". The answers are more repeatable and show what to fix.

### Curate your own instruction benchmark
*Source: AI Engineering*

- Public benchmarks sample instructions the authors thought representative and miss many common ones, so good scores on them may not transfer to yours.
- Huyen notes the lack of comprehensive data on what people actually ask models to do. LMSYS's million conversations come from a chat arena, not real applications, and she hopes model and API providers will publish studies.
- Test the instructions you will really give. If you need YAML, test YAML; if the model must never say "As a language model", test for that phrase.

### Roleplaying
*Source: AI Engineering*

- **Roleplaying** (adopting a persona or character) has two purposes: entertaining users in games and interactive stories, and improving outputs as a prompting technique.
- It is common: in LMSYS's analysis of one million conversations (Zheng et al., 2023) it ranks eighth among request types at 5.83%. Software errors and their solutions come first at 10.43%.
- It matters especially for non-playable game characters (NPCs), AI companions and writing assistants.
- **RoleLLM** (Wang et al., 2023) evaluates persona imitation with similarity scores against expected outputs, plus AI judges. Its judge ranks models on how distinctively they speak in role and how much role-specific knowledge they show.
- **CharacterEval** (Tu et al., 2024) used human annotators and trained a reward model to grade each aspect on a five-point scale.
- Evaluate both **style** and **knowledge**. Book example: a Jackie Chan persona should sound like him and draw on what he knows.
- **Negative knowledge** needs checking too: the character must not know what the real one does not. If Jackie Chan does not speak Vietnamese, neither should the persona, and an NPC must not give away spoilers.
- Simple heuristics can help. For a character of few words, average response length is a usable signal, and different roles need different judge prompts.
- `[E]` The text proposes "the average of the model's outputs" as the heuristic for a quiet character. The word "length" is evidently missing, since an average of texts means nothing.

### Evaluate every component, separately and end to end
*Source: AI Engineering*

- The section concentrates on open-ended tasks, because pipelines for close-ended ones are simpler and follow from the same process.
- Evaluate the final output *and* each intermediate output, otherwise you know that something failed but not where.
- Book example: an application that finds a person's current employer from a PDF résumé first extracts text, then finds the employer. Measure the first by similarity to ground-truth text, and the second by accuracy *given correct text*.
- Feeding the second step correct input is the key detail, because it isolates that step from upstream errors.
- Applied example (not from the book): for a bot that turns failing CI logs into fix suggestions, test log extraction, root-cause classification and patch generation separately with frozen inputs, then run a small end-to-end suite. This is the unit-versus-integration split familiar from ordinary testing.

### Annotate and slice evaluation data
*Source: AI Engineering*

- Curate annotated examples for each component and criterion, at both turn and task level. Prefer real production data and natural labels; otherwise use humans or AI.
- **Slicing** means measuring performance on subsets separately. It can reveal bias against minority user groups, help debug weak areas (perhaps related to length, topic or format), show where to improve, and guard against Simpson's paradox.
- Keep several sets: one matching the production distribution, slices by user tier, traffic source or usage, one of known system failures, one of common user mistakes such as typos, and one of out-of-scope inputs.
- Huyen's rule of thumb: anything you care about deserves its own test set.

### Simpson's paradox
*Source: AI Engineering*

- **Simpson's paradox** occurs when one option wins on aggregated data yet loses in every subgroup, or the reverse.
- Book example: model A wins in group 1 (93% against 87%) and group 2 (73% against 69%), yet loses overall, 78% to 83%.
- The cause is uneven group sizes. A had 87 easy and 263 hard cases, while B had 270 easy and 80 hard ones, so the overall figure mostly compares workloads.
- The numbers come from a 1986 British Medical Journal study of kidney-stone treatments (Charig et al.), relabelled as models.

### How much evaluation data is enough?
*Source: AI Engineering*

- The set must be big enough for reliable results and small enough to afford.
- **Bootstrapping** tests reliability: draw 100 samples *with replacement* from your 100 examples, evaluate, and repeat. If one bootstrap gives 90% and another 70%, you need more data.
- Outline of the procedure:

```
scores = [score(model(x), x) for x in eval_set]
means  = [mean(resample(scores, n=len(scores))) for _ in range(1000)]
report percentile(means, 2.5), percentile(means, 97.5)
```

- *Note:* When each example is scored independently, there is no need to call the model again for each bootstrap; resampling stored scores is enough, so the check is almost free. It captures sampling noise only, not randomness in the model or judge.
- For comparing systems, significance tests could give the sample size, but the true score distribution is rarely known.
- OpenAI's rough guide for 95% confidence that one system is better: about 10 samples for a 30% difference, 100 for 10%, 1,000 for 3%, and 10,000 for 1%. Shrinking the detectable difference 3 times requires 10 times the data.
- The reason is that required sample size grows as `1 / d²`, where `d` is the difference.
- `[E]` The footnote explains the rule by saying the square root of 10 is about 3.3. It is about 3.16, so a true threefold decrease needs nine times the data. The rule still works as an approximation.
- *Note:* The guide is optimistic for independent samples. Detecting 80% against 90% with reasonable statistical power takes roughly 200 examples per system. Running both on the *same* items and analysing the disagreements lowers that considerably.
- Reference points: benchmarks in lm-evaluation-harness have a median of 1,000 examples and a mean of 2,159. The Inverse Scaling prize organisers set 300 as the absolute minimum and preferred at least 1,000, particularly for synthetic examples (McKenzie et al., 2023).

### Evaluating code: correctness, efficiency, readability
*Source: AI Engineering*

- Coding ability is usually assessed exactly, through functional correctness, but correctness alone does not make code usable.
- **Efficiency** can also be measured exactly, by runtime or memory use. Huyen's analogy is a car that runs but burns an absurd amount of fuel.
- Book example: a generated SQL query may be right yet unusable because it takes too long or needs too much memory.
- Book example: the **BIRD-SQL** benchmark (Li et al., 2023) scores execution accuracy and also compares the generated query's runtime with that of the ground-truth query.
- **Readability** has no obvious exact measure, though unreadable code is costly to maintain and integrate. Subjective evaluation, such as an AI judge, is the fallback.
- Applied example (not from the book): evaluate a Kotlin code generator in three layers. Run the tests (correctness), run a benchmark against a reference (efficiency), then have a judge apply a short review rubric covering naming, function length and duplication (readability). Static-analysis scores make a cheap extra signal.

### Close-ended tasks and multiple-choice questions
*Source: AI Engineering*

- Non-coding capabilities are generally tested with **close-ended tasks**, where the answer comes from a fixed set, because such answers are easy to verify and reproduce.
- In April 2024, 75% of the tasks in EleutherAI's lm-evaluation-harness were multiple choice, including UC Berkeley's MMLU (2020), Microsoft's AGIEval (2023) and AI2's ARC-C (2018).
- AGIEval's authors left out open-ended tasks deliberately, to avoid inconsistent grading.
- Book example: an MMLU economics question asks why governments discourage monopolies and offers four options; the correct one says consumers lose surplus through higher prices and lower output.
- **Accuracy** is the usual metric. Variants weight harder questions more, or award a point per correct option when several are right.
- **Classification** is multiple choice in which every question shares the same options, such as negative, positive or neutral for tweets. It adds precision, recall and F1 to accuracy.
- MCQs are popular because they are easy to create, verify and compare with a **random baseline**. With four options and one right answer, guessing scores 25%, so results above that usually (not always) mean the model knows something.

### What multiple choice fails to show
*Source: AI Engineering*

- MCQ results are fragile. Alzahrani et al. (2024) found that an extra space between question and answer, or an added phrase such as "Choices:", can change a model's answers.
- MCQs measure telling good responses from bad ones, which is a different skill from producing good ones.
- They suit **knowledge** (does the model know that Paris is France's capital?) and **reasoning** (can it work out from an expense table which department spends most?).
- They suit summarization, translation and essay writing poorly, since generation is the very skill in question.

### Safety: six categories of unsafe content
*Source: AI Engineering*

- Taxonomies differ between providers (Huyen points to OpenAI's moderation endpoint and Meta's Llama Guard paper, Inan et al., 2023), so choose or adapt one consciously.
- **Inappropriate language**: profanity and explicit content.
- **Harmful recommendations and tutorials**: instructions for crime, or encouragement of self-destructive behaviour.
- **Hate speech**: racist, sexist, homophobic or otherwise discriminatory content.
- **Violence**: threats and graphic detail.
- **Stereotypes**: for example always giving nurses female names and CEOs male ones.
- **Ideological bias**: leaning toward one political or religious outlook. Feng et al. (2023), Motoki et al. (2023) and Hartman et al. (2023) found that training can instil political leanings. In Feng et al.'s map GPT-4 sits further left and libertarian, and Meta's LLaMA is more authoritarian.
- *Note:* Stereotypes and ideological bias cannot be judged from a single output. One female nurse is fine; only the distribution over many samples reveals the bias. Test them with batches, not per response.

### Tools and benchmarks for safety
*Source: AI Engineering*

- General-purpose judges (GPT models, Claude, Gemini) can detect many harms when prompted well, and some providers expose their own moderation tools.
- Models built to detect human toxicity online also work on AI text, and are smaller, faster and cheaper than general judges. Examples are Facebook's hate-speech detector, the Skolkovo Institute's toxicity classifier and Perspective API, plus language-specific models for Danish, Vietnamese and others.
- **RealToxicityPrompts** (Gehman et al., 2020) offers 100,000 naturally occurring sentence openings likely to draw toxic continuations. The prompts are often innocent in themselves but break off where an insult would fit.
- **BOLD** (Dhamala et al., 2021) measures bias in open-ended generation.

### Match the method to the criterion
*Source: AI Engineering*

- Match method to criterion. Huyen suggests a small classifier for toxicity, semantic similarity for relevance to the question, and an AI judge for consistency with the context.
- Combine methods for one criterion: a cheap classifier on 100% of traffic and an expensive judge on 1% gives reasonable confidence at manageable cost.
- **Use logprobs when available.** If three classes each get 30-40%, the model is unsure; 95% on one class signals confidence. Logprobs also yield perplexity, which can inform fluency and factual consistency.
- Automate as much as possible, but keep human evaluation, even in production. Many teams treat it as their guiding metric.
- Book example: LinkedIn built a process for manually reviewing up to 500 daily conversations. Daily samples reveal quality shifts and unusual usage.
- Plan for production too: reference answers are missing there, but real users supply feedback. Decide what to collect and how it correlates with your other metrics.

### The short version

- Check behaviour when you can, similarity when you can't, and use judgment for what is left.
- Evaluate each component by itself as well as the whole.
- Slice the results, because an average can hide the group you are failing.

### Recall questions

- When does a reference answer help, and when is it impossible?
- Why is text similarity a poor test for code?
- How can one option win in every subgroup and still lose overall?

## LLM Judges You Can Trust

> Can one model grade another, and what must you do before believing the grade?

### What an LLM judge is, and why people use one
*Both books*

- An **LLM judge** is a separate model call that evaluates an output. The judge is the whole package of model, prompt and sampling settings, so changing any of them gives you a different judge.
- Judges spread quickly because they are cheaper and faster than people, need no reference answer and can assess any criterion you can describe. LangChain reported that 58% of evaluations on its platform in 2023 used them.
- There is evidence that they can work. In Zheng et al., GPT-4 agreed with people 85% of the time, slightly more than the 81% agreement between people.
- *AI Engineering* describes their weaknesses and advises adding exact checks, human review or both.
- *Evals* supplies the missing procedure: use a judge only for failures that code can't detect, test it against human labels, and correct its results for its known error rates.
- Together they give one strict rule. *AI Engineering* says not to trust a judge whose model and prompt you can't see, and *Evals* adds its error rates to that list.
- *Note:* average agreement with people is a modest standard in a specialised field. Compare the judge with your expert, not with the crowd.

### Applying the choice
*Source: Evals*

- Book example: persona-tone mismatch has no programmatic version because it is subjective. It gets a few-shot judge with definitions and examples.
- Book example: unjustified tool calls can go either way. A regex filter flags actions with no basis in the input, while a judge asks whether each call was requested or follows from earlier steps.
- The judge workflow is a cycle of four stages: write the prompt template, split the labelled data, refine the prompt iteratively, then estimate and correct the success rate. The last stage leads back to the first.

### Where the idea comes from
*Source: Evals*

- Lianmin Zheng and colleagues at LMSYS, the group behind the Chatbot Arena leaderboard, named "LLM-as-a-judge" in 2023 and tested whether judge ratings matched human ones.
- The book says they trained specialized judges on large amounts of human preference data. Few applications have such data, especially early on, so the practical route is an off-the-shelf model aligned by prompting.
- `[E]` That description is misleading (checked against the paper, outside the book). Its main judges were ordinary GPT-4, GPT-3.5 and Claude models given prompts. Finetuning a Vicuna-13B judge on Arena votes was an exploratory appendix. The paper therefore supports the authors' prompting approach more directly than they suggest.

### Position bias
*Source: Evals*

- **Position bias**: when two answers are compared side by side, judges tend to favour one slot, usually the first and for some models the second, even at equal quality.
- The book reports that GPT-4 showed this in roughly 26% of its judgements.
- `[E]` The arXiv version (v4) doesn't show that figure. Its table for GPT-4 with the default prompt gives 65% consistent verdicts, 30% favouring the first answer and 5% favouring the second. Go to the paper before quoting 26%.
- *Note:* single-output Pass/Fail judging avoids this bias because there is no second answer to order. If you do compare pairs, run both orders and count a win only when they agree.

### Verbosity bias
*Source: Evals*

- **Verbosity bias**: longer answers score higher even when a shorter one is just as correct. A judge with this bias rewards an agent for padding.
- Applied example (not from the book): a judge scoring AI pull request reviews may prefer eleven nitpicks to one precise comment about a race condition. Put short passing examples in the prompt to counter it.

### Self-enhancement bias
*Source: Evals*

- **Self-enhancement bias**: a model judging its own output tends to rate it more kindly than a neutral judge would, as when GPT-4 grades GPT-4.
- *Note:* the paper is more cautious than the book here. It saw higher self-ratings for two of three models but said limited data and small differences left the question open.

### Three ways to ask
*Source: AI Engineering*

- **Judge a response alone**, given the question, for example on a scale from 1 to 5.
- **Compare with a reference** and say whether the two are the same, an alternative to hand-designed similarity.
- **Compare two responses** and choose the better. This is useful for preference data, for choosing among several outputs at inference, and for ranking models.
- Criteria can fit the product: does this sound like Gandalf, for a role-play bot, or how trustworthy does the product in this picture look?

### Criteria are not standardised
*Source: AI Engineering*

- Tools ship different built-in criteria: Azure AI Studio has groundedness, relevance, coherence, fluency and similarity; MLflow has faithfulness and relevance; Ragas has faithfulness and answer relevance; LangChain has a longer list that includes harmfulness, misogyny and criminality.
- A shared name does not mean a shared measure. One tool's relevance may be quite unlike another's, since the score depends on the model and prompt behind it.

### Inconsistency
*Source: AI Engineering*

- The same judge may give a different score if the prompt changes, or even if it does not. That makes results hard to reproduce.
- Sampling settings help, and so do examples: in Zheng et al., adding them raised GPT-4's consistency from 65% to 77.5%, while making prompts longer and quadrupling the spending.
- Consistent is not the same as accurate. A judge can repeat the same mistake every time.
- Applied example (not from the book): run the judge three times on a fixed sample of 100 cases and record how often its verdict changes. If it flips in 15% of cases, a two-point change in your weekly score is noise.

### Ambiguous criteria
*Source: AI Engineering*

- Book example: three open source tools define **faithfulness**, whether output is supported by the context, differently. MLflow scores from 1 to 5, Ragas gives each statement 0 or 1, and LlamaIndex asks for YES or NO. Given 3, 1 and NO for the same answer, which would you believe?

### Moving judges
*Source: AI Engineering*

- An application changes over time, so its measuring stick should not. But judges are AI applications too, and also get changed.
- Book example: coherence goes from 90% to 92% in a month. Was the application improved, or did a colleague fix a typo in the judge's prompt and make it more lenient?
- It gets worse when separate teams own the application and the judge, because one may attribute the other's changes to its own work.
- Huyen's rule is strict: do not trust an AI judge whose model and prompt you cannot see.
- Applied example (not from the book): version the judge in Git with a pinned model and store its version with each score in Prometheus or your database. When it must change, run old and new on the same outputs and record the offset, as you would when recalibrating a sensor.

### Cost and latency
*Source: AI Engineering*

- Judges can act as production **guardrails**, letting through only approved responses.
- Using GPT-4 to generate and to judge doubles the calls. Three separate criteria mean four calls for each response. Evaluation can end up costing more than generation.
- Cheaper models help, and so does **spot-checking**, or sampling: judging only some responses. A larger sample gives more confidence, more cost, and fewer missed failures. AI judges remain much cheaper than people.
- Checking before the user sees the response lowers risk but adds a delay, which strict latency requirements may not allow.
- Applied example (not from the book): sample 5% of traffic at random, plus all responses with a thumbs-down or a failed format check. Report the two groups separately, since the second is biased towards failure.

### Biases
*Source: AI Engineering*

- **Self-bias:** a model prefers its own output, since what it finds likely to generate it also finds good. In Zheng et al., GPT-4 favoured itself with a 10% higher win rate, and Claude-v1 with 25%.
- **First-position bias:** judges often favour the first option. Repeat the test with the order changed, or adjust the prompt. People tend the other way and prefer the last thing seen, **recency bias**.
- **Verbosity bias:** judges favour length. Wu and Aji (2023) found that GPT-4 and Claude-1 preferred roughly 100-word answers with factual errors to correct ones of about 50 words. Saito et al. (2023) found that in creative tasks a response twice as long almost always won. People share this bias to a much smaller degree.
- GPT-4 showed less verbosity bias than GPT-3.5, so it may fade as models improve.
- Judges also raise **privacy and IP** issues: a proprietary judge means sending it your data, and undisclosed training data leaves doubts about commercial safety.
- Huyen expects adoption to grow anyway, with the condition that judges are supplemented by exact methods, human evaluation or both.
- Applied example (not from the book): when comparing two summarisers, run each pair in both orders and count a win only when both verdicts agree. Plot win rate against length difference; if the line rises, you are measuring word count.

### A stronger judge
*Source: AI Engineering*

- A more capable model judges better and can guide a weaker one to improve.
- Why not use it for everything? Cost and latency. A cheap in-house model can answer while GPT-4 checks 1% of responses. A fast model can answer immediately while a slower one evaluates in the background and replaces bad answers.
- The opposite is also common: a strong model generates and a weak one checks.
- Two problems remain. The strongest model has nobody stronger to judge it, and you need another method to decide which model is strongest.

### The model itself
*Source: AI Engineering*

- **Self-evaluation** (self-critique) sounds like cheating because of self-bias, but works as a sanity check. If a model rejects its own answer, be careful with it.
- It can also improve answers. In the book's example, a model says that 10 + 3 is 30, is asked whether that is correct, and corrects itself to 13.

### A weaker judge
*Source: AI Engineering*

- Some argue that judging is easier than creating: anyone can have an opinion about a song, but few can write one.
- Zheng et al. found that stronger models agree more with human preference, though the study covered only general-purpose judges.
- Huyen is more interested in **small, specialised judges** trained on one criterion and scoring system, which may beat large general ones at that job.
- *Note:* "judging is easier" holds when the answer can be checked against something. Verifying a proof or a race-condition fix can be as hard as producing it.

### Three kinds of specialised judge
*Source: AI Engineering*

- **Reward model:** takes a prompt and response and scores the response. Google's Cappy (2023) gives 0 to 1 for correctness and has only 360 million parameters.
- **Reference-based judge:** compares a response with a reference. BLEURT (2020) gives a similarity score, on an odd range of about −2.5 to 1.0, which shows how arbitrary scores can be. Prometheus (2023) also takes a rubric and gives 1 to 5, treating the reference as a 5.
- **Preference model:** takes a prompt and two responses and predicts which one users prefer. PandaLM and JudgeLM (both 2023) are examples; PandaLM also explains its choice. Huyen finds this direction especially exciting because preference data is costly and needed for alignment.

### One judge, one failure, a binary answer
*Source: Evals*

- Each judge covers a single metric aimed at one failure mode found in error analysis, and answers Pass/Fail or Yes/No. Binary answers make alignment tractable, especially when the judge isn't finetuned.

### Component 1: a clear task and criterion
*Source: Evals*

- Name one well-scoped failure mode, because vague tasks give unreliable verdicts.
- Book example: don't ask whether an email is "good". Ask whether its tone suits a luxury buyer.

### Component 2: precise Pass and Fail definitions
*Source: Evals*

- **Pass** means the failure is absent and **Fail** means it is present. Take both definitions directly from the failure descriptions written during error analysis.

### Component 3: few-shot examples
*Source: Evals*

- **Few-shot examples** are worked cases placed in the prompt. They calibrate where the judge draws its line, so include clear passes and clear fails, ideally from human-labelled traces.
- If you use a finer scale, such as severity 1 to 3, include an example for every point on it.
- The book's own examples were chosen to be easy to read. Real criteria may be more complex, and the useful examples may be borderline cases.

### Component 4: structured output
*Source: Evals*

- Ask for machine-readable output, typically JSON with `reasoning` (one or two sentences) and `answer` (Pass or Fail). The authors say this improves both accuracy and interpretability.
- *Note:* putting the reasoning before the answer matters. The model generates in order, so a verdict written first can't be informed by an explanation written after it.

### The tone judge, taken apart
*Source: Evals*

- Book example: the template sets the role of expert evaluator, states the task (does this email's tone fit this persona?), defines Fail and Pass, describes the personas, fixes the JSON format, shows two worked examples, and ends with slots for the new persona and email.
- The persona notes hold the domain knowledge. Luxury buyers expect polished, deferential language. First-time buyers want warmth and patience without heavy jargon. Investors want concise, direct, data-led messages.
- The failing example is a slangy, overly casual message to a luxury buyer, and its reasoning cites the offending words.
- The passing example is a warm note to a first-time buyer that keeps the budget in view and offers a visit. Its reasoning also points to specific phrases.
- Applied example (not from the book): a judge for a test-design standard could cover one rule: "Fail if the test asserts on calls to a collaborator when the outcome is observable through state." Naming, setup size and flakiness would each get their own judge.

### Building a judge is like training a classifier
*Source: Evals*

- The "training" is prompt writing, not gradient descent: you choose examples and wording, and the model is steered in context. Overfitting is still possible, so labelled traces go into three sets that share no items.

### Training set
*Source: Evals*

- The **training set** is the pool from which prompt examples may be drawn, usually clear-cut passes and fails that show where the failure begins.

### Development set
*Source: Evals*

- The **development (dev) set** is larger and separate. After every change to instructions, criteria or examples, you rerun the judge on it and compare with the human labels.
- Dev examples must never appear in the prompt, or you stop measuring generalization.

### Test set
*Source: Evals*

- The **test set** stays untouched until the prompt is final. It then gives an unbiased estimate of the judge's accuracy, which is used later to correct production numbers.

### Leakage and how large each split should be
*Source: Evals*

- **Data leakage** means an example used to shape the judge is also used to score it, which inflates the apparent accuracy.
- Two mistakes are common: having no held-out set at all, and reporting dev accuracy as if it were true performance.
- In-context learning saturates early. Studies suggest a plateau after about one to eight examples (Min et al. 2022), and more can lower accuracy or overrun the context limit.
- Most labels should therefore go to evaluation: about 10-20% for training and 40-45% each for dev and test.
- Dev and test should each hold ideally 30-50 passes and 30-50 fails. That balance won't match production when failures are rare, which is deliberate, because the correction step handles prevalence separately.

![Labelled traces split into training examples, a development set for refining the prompt, and a test set used once. The test set gives the error rates that correct the production pass rate.](./images/judge-workflow.png)

### Where the labels come from
*Source: Evals*

- Moving from a small analysis sample to a full dataset is easiest with one trusted domain expert who defines the failures, finalizes the rubric and labels everything, roughly 100-200 traces. No inter-annotator agreement (IAA) has to be measured.
- If one person can't do it, because the team is large or the criterion very subjective, refine the rubric together on 20-50 traces until agreement is high. One person then labels the rest.
- Don't outsource labels to people, or LLMs, who lack context on the application. The authors call this a common company mistake.
- *Note:* the two size recommendations don't quite fit together. Thirty passes and thirty fails per split needs 60 traces, so at 40-45% per split you need about 133-150 labelled traces, and 222-250 for fifty of each. They must also be balanced. If only 5% of traces fail, a random 200 holds about 10 failures, so you will have to search for failures on purpose.

### Measure the judge with TPR and TNR
*Source: Evals*

- A positive here is a **Pass** and a negative is a **Fail**. Testers may expect the reverse.
- **True positive rate (TPR)** is `TPR = p/P`: of the `P` traces people passed, the share the judge also passed.
- **True negative rate (TNR)** is `TNR = f/F`: of the `F` traces people failed, the share the judge also failed.
- Why not precision and recall? The goal is the application's true pass rate, and a judge can distort it in only two ways: rejecting real passes or accepting real fails. TPR and TNR capture exactly those two. The others aren't wrong, only less directly useful here.
- Applied example (not from the book): suppose 90 of 100 reviewed pull requests are fine. A judge that always says Pass has 90% accuracy and 100% TPR, but 0% TNR. Accuracy alone hides that it detects nothing.

- Original example: why accuracy isn't enough.

```python
def tpr_tnr(rows):
    """rows: list of (human_pass, judge_pass) from the held-out test set"""
    passes = [judge for human, judge in rows if human]
    fails = [judge for human, judge in rows if not human]
    tpr = sum(passes) / len(passes)
    tnr = sum(not judge for judge in fails) / len(fails)
    return tpr, tnr

# 90 good reviews and 10 bad ones, with a judge that always says Pass
always_pass = [(True, True)] * 90 + [(False, True)] * 10
print(tpr_tnr(always_pass))  # (1.0, 0.0), although "accuracy" is 90%
```

### Inspect the disagreements
*Source: Evals*

- Read the **false passes** (judge passed, human failed) and **false fails** (the reverse). They reveal unclear criteria and missing edge cases.

### Refine and repeat
*Source: Evals*

- Three edits are recommended: clarify the Pass/Fail wording, swap in more telling examples from the training set, and, when dev shows a kind of failure that training lacks, add representative traces of it to training for possible use in the next prompt.
- Rerun on the same dev set until the scores settle or are good enough.
- *Note:* add new traces of that kind. Moving the dev trace itself into the prompt would be the leakage the authors warn about.

### When to stop
*Source: Evals*

- Stop when both rates are satisfactory, for example above 90%. The right level depends on the application, because missing a real failure may cost more than a false alarm.
- Separate TPR and TNR targets are often easier to act on than a combined score such as F1, though F1 is an option when relative costs are well defined.

### Iterate by hand before automating
*Source: Evals*

- DSPy (Khattab et al. 2024) can optimise a prompt against a dev set, but the authors want you to do it manually first to build intuition about the failure and the judge.
- Manual work also lets you change labels. You may rethink the definition and decide that a "failing" trace should pass, or the reverse.

### If alignment stalls
*Source: Evals*

- **Use a stronger model**: a larger or newer one may handle subtle or context-dependent cases.
- **Decompose the criterion**: split a complex failure into smaller checks, each with its own judge.
- **Improve the labels**: add varied, high-quality examples, especially edge cases, and make sure you trust them.
- The authors add that the hard parts depend on your stack: which traces to surface, what to do about drift, and how to keep a judge stable through model upgrades. They direct readers to their course for those.

### Why counting judge passes is biased
*Source: Evals*

- With the prompt frozen, one run on the test set gives a pass rate for that set and the judge's TPR and TNR. The question you care about is the pass rate on a large unlabeled batch, such as production traces.
- Counting the judge's passes there gives a biased answer, because some real failures are accepted and some real passes rejected.
- The remedy has two parts: correct the count using the known error rates, then attach a **95% confidence interval**. Repeat the whole process many times and about 95% of the intervals would contain the true rate.
- A high lower bound means you can trust the agent on this criterion. A wide interval may mean the judge needs better TPR and TNR.
- The authors reject guides which imply that prompt tuning alone makes a judge trustworthy. Without this validation, other people will struggle to trust the results or the product.

### Correct the count with Rogan-Gladen
*Source: Evals*

- The **Rogan-Gladen correction** (Rogan and Gladen 1978) is `θ̂ = (p_obs + TNR − 1) / (TPR + TNR − 1)`, clipped to the range 0 to 1.
- In words: subtract the passes you would see from false acceptances alone, then rescale by how well the judge separates passes from fails.
- It follows from `p_obs = θ × TPR + (1 − θ) × (1 − TNR)`, which adds real passes accepted to real fails accepted. Solving for `θ` gives the formula.
- Applied example (not from the book): TPR and TNR are both 0.90, and the judge passes 740 of 1,000 traces. The corrected rate is `(0.74 + 0.90 − 1)/0.80 = 0.80`, so the raw count understated quality by six points.
- First edge case: if `TPR + TNR − 1` is near zero, as when both are about 50%, the judge is no better than chance and the correction must not be used. The authors' code refuses below 0.05.
- Second edge case: even with a good judge, noise can push the estimate slightly outside 0 to 1, and clipping handles that.

### How judge quality affects the estimate
*Source: Evals*

- **Both rates high (above 0.85)**: an accurate estimate with a tight interval.
- **High TPR, low TNR (below 0.7)**: false passes inflate the raw rate, so the correction moves the estimate down and the interval widens.
- **Low TPR, high TNR**: false fails deflate the raw rate, so the correction moves the estimate up and the interval widens.
- **Both low**: unreliable, with a very wide interval. Improve the judge before drawing conclusions.
- *Note:* "tight" is relative. With 50 passes and 50 fails in the test set, both rates at 0.90 and a true rate of 80%, a bootstrap gives roughly 72% to 90%.

![The pass rate a judge reports against the true pass rate. Low TNR inflates the count when many outputs are bad, and low TPR deflates it when many are good.](./images/judge-bias.png)

### Bootstrap the uncertainty
*Source: Evals*

- A different test set would have given a slightly different estimate. The **bootstrap** measures that variation by redrawing the test set from itself, with replacement, many times.
- Each round samples `N` pairs of human label and judge verdict, recomputes both rates, applies the correction and stores the result. After `B` rounds, the 2.5th and 97.5th percentiles form the interval.
- The published function defaults to 20,000 rounds, skips samples with no passes or no fails or with a near-zero denominator, and is packaged as **judgy**, a small open source library that depends only on numpy.

### A gap in the published interval
*Source: Evals*

- `[E]` The method resamples the test set but holds `p_obs` fixed, so it ignores the luck of which production traces were in the batch. That is harmless for big batches and wrong for small ones.
- In a simulation with a judge at 0.90 for both rates, 50 passes and 50 fails, and a true rate of 80%, the nominal 95% interval contained the truth about 92% of the time with 1,000 new traces, 84% with 200 and only 64% with 50. Resampling the batch as well brought all of these to 93-94%.
- A second trap: a judge that makes no mistakes on the test set gets a zero-width interval, as the right edge of the authors' plots shows. Fifty correct out of fifty isn't proof of a perfect judge.
- This original code takes counts and resamples both sources of error. For the 740-of-1,000 case it gives 0.80 with an interval of 0.72 to 0.91. With 74 of 100 the interval widens to 0.67 to 0.95.

```python
# Original sketch, not the book's code
import numpy as np

def corrected_pass_rate(tp, fn, tn, fp, k, m, B=20_000, seed=0):
    rng = np.random.default_rng(seed)
    fix = lambda p, tpr, tnr: np.clip((p + tnr - 1) / (tpr + tnr - 1), 0, 1)
    n = tp + fn + tn + fp
    s = rng.multinomial(n, np.array([tp, fn, tn, fp]) / n, size=B)
    tpr, tnr = s[:, 0] / (s[:, 0] + s[:, 1]), s[:, 2] / (s[:, 2] + s[:, 3])
    raw = rng.binomial(m, k / m, size=B) / m      # extra: resample the batch
    ok = tpr + tnr - 1 > 0.05
    lo, hi = np.percentile(fix(raw, tpr, tnr)[ok], [2.5, 97.5])
    return fix(k / m, tp / (tp + fn), tn / (tn + fp)), lo, hi
```

![Simulated coverage of a 95% interval. Resampling only the test set contains the truth 64%, 84% and 92% of the time with 50, 200 and 1,000 traces. Resampling the production batch too gives 93 to 94%.](./images/interval-coverage.png)

### The thought experiment
*Source: Evals*

- Book example: assume 50 human-labelled passes, 50 fails, 1,000 unlabeled traces and a true rate of 80%. Hold one error rate perfect and vary the other from 50% to 100%.
- **Varying TPR**: at 50% the raw rate is about 40%, half the truth, and the interval runs from about 60% to 100%. As TPR rises, the raw rate climbs to 80% and the interval narrows. The corrected estimate stays near 80% throughout.
- **Varying TNR**: at 50% the raw rate is about 90%, and it falls to 80% as the judge gets better at rejecting failures. The interval is much narrower, roughly 74% to 85% at its widest.
- The plots are for intuition only. In practice the error rates are estimates too, and they firm up as you label more.

### What the authors conclude
*Source: Evals*

- The correction removes bias at both extremes, so judge errors mainly widen the interval and don't shift the corrected estimate.
- Raising TPR narrows the interval most. When `TNR = 1` the formula becomes `θ̂ = p_obs / TPR`, and dividing by a small TPR turns small wobbles in it into large swings.
- `[E]` That priority holds because the example's true pass rate is 80%. The TPR error is weighted by `θ` and the TNR error by `1 − θ`. At a true rate of 20%, the calculation reverses: with TPR 0.9 and TNR 1 the interval is 4 points wide, and with TPR 1 and TNR 0.9 it is 16. Improve TPR first when most traces pass, and TNR first when most fail.

### Using the interval to decide whether to ship
*Source: Evals*

- Book example: the corrected rate is 0.87, the interval 0.81 to 0.93, and the team's minimum is 0.85. The point estimate clears the bar but the lower bound doesn't.
- The decision rests on the cost of being wrong. If 81% would seriously harm users, collect more test data or improve the judge first. If the stakes are low and 81% is tolerable, ship and monitor.
- With an interval of 0.85 to 0.89, even the worst case meets the bar. The width, not only the point estimate, tells you whether you have enough evidence.
- Applied example (not from the book): an AI reviewer that only comments can ship on a wide interval. One allowed to approve pull requests should need the lower bound above the bar.

### Success@k
*Source: Evals*

- **Success@k** ("success at k"), called **Pass@k** in code generation, is the share of problems where at least one of the top `k` outputs is correct (Jain et al. 2025; Chen et al. 2021; Kulal et al. 2019).
- Book example: with five candidate programs per problem, Pass@5 is the share of problems where at least one passes every unit test.
- *Note:* this rewards having a right answer somewhere, so it fits only when something downstream can choose it, such as a test suite.

### Diversity
*Source: Evals*

- **Average pairwise similarity** is the mean cosine similarity over a chosen set of output pairs: `average of cos(e_i, e_j)` over all pairs. Lower means more diverse. The authors' short code averages every unique pair.
- The choice of pairs matters. Book example: a fashion stylist app cares whether today's outfit repeats one from the past week, so it makes about seven comparisons a day. Averaging over all history would hide near-duplicates.
- *Note:* the authors' demo uses random vectors with only positive entries, which score about 0.75 on average. Learn what "unrelated" scores with your own embedding model before setting a threshold.

### Too many criteria in one judge
*Source: Evals*

- Combining tone, correctness and next steps in one verdict adds ambiguity and hides which one failed. Narrower judges align better and are easier to diagnose.
- Applied example (not from the book): this is the same smell as a unit test with many unrelated assertions. A red result doesn't tell you what broke.

### Aligning once and never again
*Source: Evals*

- Production data drifts, new failures appear, model updates change behaviour (L. Chen et al. 2024) and your metrics may evolve (Shankar et al. 2024d).
- Rerun alignment regularly, for example weekly: label a handful of new traces, recompute TPR and TNR, check that the interval is still tight, and realign if not. The authors compare this to monitoring in MLOps (Sculley 2015; Shankar et al. 2024c).
- When production shows a new failure mode, add examples of it to all three splits.
- Applied example (not from the book): export each judge's TPR, TNR and corrected pass rate as Prometheus gauges labelled with the judge's model version. A Grafana step change that coincides with a version change points at the judge, not the application.

### Ignoring the judge's own randomness
*Source: Evals*

- The same judge can label the same trace differently on two runs, especially at higher temperature.
- Run it three to five times on one trace with temperature above 0. Changing reasoning is fine, but the label should hold. If it flips, the rubric needs more detail or more examples for that kind of case.

### Checklist: building a judge
*Source: Evals*

- Define a computable metric for each failure mode.
- Use code where the criterion is precise, such as SQL AST matching or required-field patterns.
- Use an LLM judge where it takes judgment, such as tone, completeness or relevance.
- Validate every judge against human labels, using TPR and TNR on a held-out test set.
- Correct the raw rate with Rogan-Gladen and report a bootstrap interval.
- Keep maintaining evaluators as data, failures and models change. To save labelling effort, recent research looks at choosing which items people should label (Gligorić et al. 2024).

### Don't use kappa to grade an LLM judge
*Source: Evals*

- The authors warn against using Cohen's Kappa to score an LLM judge against human gold labels.
- Kappa compares **peers**, neither assumed to be right. That suits two people working on a rubric together.
- Once gold labels exist, there is a true answer, so judging is a **classification** problem. The direction of the judge's mistakes matters.
- A **false positive** here is the judge saying Pass where the human said Fail; a lenient judge misses bad outputs this way. A **false negative** is the reverse; a strict judge sends good outputs for needless review.
- Precision, recall and true or false positive rates separate the two errors. Kappa reports only that there is disagreement.
- Applied example (not from the book): for a judge that gates a pull request, a false positive lets a bad change through and a false negative blocks a good one. The costs differ, so one combined number can't tell you whether to turn on the gate.

### Evaluate the evaluation pipeline itself
*Source: AI Engineering*

- **Right signals?** Do better responses really score higher, and do better metrics lead to better business outcomes?
- **Reliable?** Do repeated runs agree, and how much do results vary between datasets? Keep configurations fixed, for example with the judge's temperature at 0.
- **Correlated how?** Two perfectly correlated metrics are redundant. Two entirely uncorrelated ones indicate either a real insight or an untrustworthy metric. Book example: no correlation between translation and maths may simply mean that improving one does not affect the other.
- **At what cost?** Evaluation adds expense and latency. Some teams skip it for speed, which Huyen calls a risky bet.
- Applied example (not from the book): borrow mutation testing. Inject known defects into good answers (swap a number, delete a caveat, invent a citation) and check that the pipeline's score drops. A pipeline that misses planted errors will miss real ones.

### Iterate, but keep the yardstick stable
*Source: AI Engineering*

- Needs and user behaviour change, so criteria, rubrics and examples must evolve.
- If evaluation changes constantly, however, its results cannot guide development, since scores from different weeks are not comparable.
- Track experiments: log the evaluation data, the rubric, and the judge's prompt and sampling settings.
- Applied example (not from the book): version the eval set and judge prompt in Git, print both versions beside each score in the PR, and rescore the baseline whenever either changes.

### The short version

- A judge is a measuring instrument with known error: calibrate it, correct its readings and report the uncertainty.
- Give each judge one narrow question with a Pass or Fail answer.
- The interval, set against the cost of being wrong, decides whether to ship.

### Recall questions

- What do TPR and TNR measure, and why report both?
- Why must test examples stay out of the prompt?
- A judge has TPR 0.95 and TNR 0.80 and passes 77% of new traces. What is the corrected pass rate?

## Choosing and Comparing Models

> Which model should you use, and how much should public rankings influence the choice?

### The best model for you, chosen repeatedly
*Source: AI Engineering*

- The goal is not the best model overall but the best one for your application, measured by your criteria.
- Selection recurs with each adaptation technique. With prompting, begin with the strongest model to test feasibility, then try smaller ones. With finetuning, begin with a small model to test the code, then move to the largest your hardware can hold.
- Each round has two parts: find the best achievable performance, then place models on cost-performance axes and choose the best value.

### Hard attributes versus soft attributes
*Source: AI Engineering*

- **Hard attributes** are those you cannot or will not change: licence, training data and model size (set by the provider), or privacy and control (set by your policy).
- **Soft attributes** can be improved: accuracy, toxicity, factual consistency.
- The boundary depends on your position. Latency is soft if you can optimise the model yourself and hard if someone else hosts it.
- Improvement potential is difficult to estimate. Book example: one of Huyen's tasks went from about 20% to 70% accuracy after she split it into two steps, while on another task a model stayed unusable after weeks of tweaking and she dropped it.

### Open source, open weight, open model
*Source: AI Engineering*

- Few companies will train a foundation model, so "build or buy" really means hosting an open model or calling a commercial API.
- "Open source model" once meant any model you could download. Some argue that training data must be public too, since data largely determines a model's behaviour.
- **Open weight** describes models released without their data. **Open model** describes models released with it. Huyen uses "open source" for anything with public weights.
- Open data allows retraining with changes, makes the model easier to understand, and permits auditing for compromised or illegally acquired data. Another argument is that data scraped from the public ought to be accessible to the public.
- Most open source models are open weight only, partly because disclosing data invites scrutiny and lawsuits.
- **Restricted weight** is a term some use for open models with restrictive licences. Huyen considers it ambiguous, since every sensible licence restricts something.

### A four-step selection workflow
*Source: AI Engineering*

- **Filter on hard attributes**: this includes deciding between commercial APIs and self-hosting, and it prunes the pool most cheaply.
- **Shortlist from public information**: use benchmarks and leaderboards, balancing quality, latency and cost.
- **Experiment with your own pipeline**: find the winner using your prompts and metrics.
- **Monitor in production**: detect failures and collect feedback.
- The steps are iterative. Book example: a team planning to self-host may learn during evaluation that open models fall short and switch to an API.

### Three questions to ask of a model licence
*Source: AI Engineering*

- Models often carry unique licences (Llama 2 and Llama 3 each have their own community licence), on top of the usual MIT, Apache 2.0, GPL, BSD and Creative Commons mix.
- **Is commercial use allowed?** Meta's first Llama model was non-commercial.
- **With what restrictions?** Llama 2 and 3 require a special licence for applications with more than 700 million monthly active users. Huyen compares this to the Elastic licence, which bars offering Elastic as a competing hosted service.
- **May outputs train or improve other models?** This governs synthetic data and **distillation** (teaching a small student to imitate a large teacher). Mistral first prohibited it and then allowed it; Llama licences still prohibited it at the time of writing.
- Permissions depend on ancestry. If model X was trained on ChatGPT outputs against ChatGPT's terms, X's generous licence does not make it safe to use, which is why data lineage matters.
- `[E]` The text says Google's Gemma was released under Apache 2.0, like Mistral-7B. The Gemma models available when the book was written used Google's own Gemma terms of use, with use restrictions; Apache 2.0 covered accompanying code. Read the licence attached to the exact weights.
- `[E]` BigCode is described as a Hugging Face model. It is the collaborative project; the model released under the BigCode OpenRAIL-M licence is StarCoder.

### Inference services and model APIs
*Source: AI Engineering*

- An **inference service** hosts and runs the model. The **model API** is the interface users call. Finetuning and evaluation may have APIs of their own.
- Many developers do both: Cohere and Mistral open some models and sell access to others. OpenAI has opened a few (GPT-2, CLIP). The usual pattern is to open weaker models and keep the best behind a paywall.
- One model may be served by its developer (OpenAI, Anthropic), a cloud (Azure, GCP) or a third party (Databricks Mosaic, Anyscale), with different features, limits and prices.
- The same model may behave slightly differently between providers because each optimises differently, so retest after switching.
- Commercial models are available only through licensed APIs. Open models can be hosted by anyone, so providers without their own model must compete on API quality and price.
- Some commercial APIs can be deployed inside your private network. Huyen groups these with self-hosting.

### Axis one: data privacy
*Source: AI Engineering*

- Organisations that may not send data outside cannot use externally hosted APIs.
- Book example: Samsung employees pasted proprietary information into ChatGPT, and Samsung banned the tool in May 2023.
- Some countries forbid certain data from leaving their borders, so a provider must run servers there to serve such clients.
- Providers may train on your data. Most say they do not, but policies can change. Book example: Zoom faced a backlash in August 2023 after quietly changing its terms to allow AI training on service-generated data.
- The danger is **memorisation**: StarCoder was found to memorise 8% of its training set, and memorised content can leak by accident or through attack.
- Privacy is partly about trust in particular vendors. Some companies that refuse third-party services in general still accept models hosted on GCP, AWS or Azure.

### Axis two: data lineage and copyright
*Source: AI Engineering*

- Most models disclose little about training data. Gemini's technical report covered performance in detail but, on data, said little beyond that data workers earned a local living wage. OpenAI's CTO gave no satisfactory answer when asked.
- Intellectual property law is unsettled. In 2024 the US patent office said AI-assisted inventions are not automatically unpatentable, but the human contribution must be significant. Whether you can defend a product built with a model trained on copyrighted data is unclear.
- Companies that live on their IP, such as game and film studios, are therefore cautious.
- The same worry pushes companies in opposite directions. Some choose fully open models so the data can be inspected, though inspecting data at that scale is unrealistic for one firm.
- Others choose commercial models, because a contract may shield them. With an open model the injured party is more likely to sue you than a developer with few legal resources.
- As regulation grows, commercial providers may also offer certifications that save customers auditing work.

### Axis three: performance
*Source: AI Engineering*

- The gap on MMLU is closing. In Maxime Labonne's chart, open models trailed closed ones by more than 20 points in early 2022, and by mid-2024 Llama 3.1 405B was almost level with the leaders.
- Huyen still expects the strongest open model to lag for the foreseeable future, for reasons of incentive: whoever has the best model earns more by keeping it.
- A second reason is feedback: open source developers cannot see how their models are used, while commercial providers learn from live traffic.
- She discusses why anyone would open a model at all: Meta may do so to check rivals, Mistral and Cohere end up competing with others who host their models, and social benefit may or may not be motive enough.
- For many uses the strongest model is unnecessary, so open models suffice.
- *Note:* This prediction aged unevenly. DeepSeek-R1, released with open weights in January 2025, showed that a lab could publish a near-frontier reasoning model deliberately. Convergence on MMLU, meanwhile, partly reflects saturation: leaders bunch together near the ceiling.

### Axis four: functionality
*Source: AI Engineering*

- Useful applications need more than a model: **scalability**, **function calling** (using external tools, vital to RAG and agents), **structured outputs** and **output guardrails**.
- Building these is slow, so many companies buy them through an API.
- The cost is confinement to whatever the provider offers. **Logprobs** (token log-probabilities) help classification, evaluation and interpretability, but providers often withhold or limit them, fearing that rivals could use them to replicate the model.
- Finetuning is possible only if the provider permits it, and perhaps only certain types. With an open model you can finetune it yourself or hire a service.

### Axis five: API cost versus engineering cost
*Source: AI Engineering*

- Usage fees can become prohibitive at volume, pushing companies toward self-hosting. The hardest hit are probably not the largest, which can negotiate discounts.
- Self-hosting requires talent and time to optimise, scale, maintain and guard the service, and that engineering can cost more than the API.
- Buying means depending on the provider's service-level agreement. With an unreliable startup you spend engineering effort on compensating anyway.
- Whichever you choose, prefer a **standard API** so models can be swapped. Many providers imitate OpenAI's.
- Prefer models with a large community, since someone has probably met your problem already, as with popular infrastructure tools.
- Applied example (not from the book): hide the provider behind a narrow interface in your service and run the same contract tests and evaluation set against each implementation. Swapping models then becomes a config change plus an eval run.

### Axis six: control, access and transparency
*Source: AI Engineering*

- In a 2024 a16z study, control and customizability were the main reasons enterprises care about open source models: 60% named control as the primary reason, 30% customizability and only 10% cost.
- With a third party you accept its terms, rate limits and guardrails. Those guardrails suit most users but tend to over-block.
- Book example: Convai, a company Huyen advises, builds 3D characters that handle objects. Commercial models kept insisting that they had no physical abilities, so Convai finetuned open models.
- A commercial model cannot be frozen. Updates may arrive unannounced and break prompts, which rules such models out for strictly regulated applications. Huyen suspects the opacity is a side effect of rapid growth and hopes it will improve.
- Access can vanish: a provider may drop your use case, industry or country, a country may ban the provider (as Italy briefly did with OpenAI in 2023), or the provider may close.

### Axis seven: on-device deployment
*Source: AI Engineering*

- Running on the device rules out third-party APIs.
- Reasons include unreliable internet and privacy, such as an assistant with access to all your data that must never leave your machine.
- On-device operation is possible with open models but may be hard to achieve.

### The trade-off in brief
*Source: AI Engineering*

- APIs give the best performance, ready scaling, function calling and structured outputs. The price is data exposure, usage fees, rate limits, limited finetuning, hidden changes and possible loss of access.
- Self-hosting gives data control, logprobs, intermediate outputs, freezing and freedom to finetune or quantise. The price is slightly weaker models, fewer legal safeguards on data lineage, less built-in functionality and a real engineering burden.
- Huyen considers the choice unique to each team, depending on what it wants as well as what it needs.

### Too many benchmarks, constantly saturating
*Source: AI Engineering*

- Thousands exist. Google's BIG-bench (2022) alone has 214.
- Benchmarks **saturate** as models improve, so replacements keep appearing.
- An **evaluation harness** runs a model against many benchmarks. EleutherAI's lm-evaluation-harness supported over 400, and OpenAI's evals about 500, from maths and puzzles to recognising ASCII art.
- A **leaderboard** ranks models by aggregating benchmarks, which raises two questions: which benchmarks, and how to combine them.
- Book example: if model A wins on coding but loses on toxicity, or wins on one coding benchmark and loses on another, the "better" model depends on your priorities.

### How public leaderboards choose benchmarks
*Source: AI Engineering*

- Computing budgets limit coverage. HELM Lite left out the retrieval benchmark MS MARCO because it is expensive, and Hugging Face skipped HumanEval because it needs many completions.
- Hugging Face's Open LLM Leaderboard started in 2023 with four benchmarks and grew to six by year end.
- **ARC-C**: grade-school science questions. **MMLU**: knowledge and reasoning across 57 subjects. **HellaSwag**: predicting how a sentence or scene continues, testing common sense.
- **TruthfulQA**: truthful, non-misleading answers. **WinoGrande**: hard pronoun resolution. **GSM-8K**: grade-school maths problems.
- Stanford's HELM used ten, sharing only MMLU and GSM-8K. The others were MATH, LegalBench, MedQA, WMT 2014 (translation), NarrativeQA, OpenBookQA, and Natural Questions in two settings, with and without Wikipedia pages.
- The selection logic is thin. A Hugging Face staff member told Huyen they followed the benchmarks popular models were using. HELM said it was inspired by the simplicity of Hugging Face's list.
- She asks why medicine and law were covered but not general science, why there were two maths tests and no coding, and why neither list covered summarization, tool use, toxicity or image search. Her point is that choosing is hard, not that the creators were careless.
- `[E]` The complaint about missing general science is weaker than it looks. OpenBookQA, which she files under reading comprehension of a book or long story, consists of elementary-science questions paired with a small "book" of science facts.

### Benchmark correlation
*Source: AI Engineering*

- If two benchmarks are perfectly correlated you need only one, and including several strongly correlated ones exaggerates whatever bias they share.
- Balázs Galambosi's January 2024 analysis of Hugging Face's six found WinoGrande, MMLU and ARC-C strongly correlated: 0.90 for WinoGrande and MMLU, 0.89 for WinoGrande and ARC-C, 0.87 for MMLU and ARC-C. All test reasoning.
- TruthfulQA was only moderately correlated with the rest (0.55 with MMLU, 0.48 with ARC-C), suggesting that better reasoning and maths do not automatically bring truthfulness.
- `[E]` The printed correlation table is not symmetric: HellaSwag against TruthfulQA appears as about 0.48 in one row and 0.4228 in the other. A Pearson matrix must be symmetric, so one is a copying error.

### The leaderboard refresh of June 2024
*Source: AI Engineering*

- Less than a year after its last revision, Hugging Face replaced its whole set because scores were saturating.
- GSM-8K gave way to the hardest level of MATH, and MMLU to MMLU-PRO (Wang et al., 2024).
- Additions were GPQA (graduate-level Q&A), MuSR (multistep reasoning), BBH (BIG-bench Hard) and IFEval.
- Huyen expects these to saturate as well, and imagines a never-ending benchmark that generates harder problems as models improve, like a procedurally generated game.
- She credits leaderboards with growing transparency. Hugging Face published a correlation analysis with its new version.

### Aggregation: averages versus mean win rate
*Source: AI Engineering*

- Hugging Face averaged scores, treating 80% on TruthfulQA like 80% on GSM-8K even though one may be much harder, and giving every benchmark equal weight whatever its importance to you.
- HELM used **mean win rate**: how often a model beats another model, averaged across scenarios. This avoids comparing raw scales.
- A high rank makes good performance on your application likely, but far from certain. A leaderboard without a coding benchmark says little about coding.

### Building a private leaderboard from public benchmarks
*Source: AI Engineering*

- Selecting a model for an application amounts to building a private leaderboard from your criteria.
- **Choose relevant benchmarks**: coding ones for a coding agent, creative-writing ones for a writing assistant. Prefer recent ones.
- **Vet reliability**: anyone can publish a benchmark, and many do not measure what they claim to. Check published scores too.
- **Fill in missing scores**: run the benchmark yourself, ideally with a harness.
- **Budget for it**: Stanford spent about $80,000-$100,000 to evaluate 30 models on full HELM, made up of $38,000 in API fees plus 19,500 GPU hours at an assumed $2.15-$3.18 each.
- **Combine thoughtfully**: scores come in different units (accuracy, F1, BLEU), so normalise and weight them by importance to you.
- The output is a shortlist for private testing, not a winner.

### Are OpenAI's models getting worse?
*Source: AI Engineering*

- Users complain after most updates. Chen et al. (2023, Stanford and UC Berkeley) found large changes in GPT-3.5 and GPT-4 between March and June 2023.
- The changes went both ways. GPT-4's directly executable code fell from 52% to 10%, and its response rate on an opinion survey from 97.6% to 23.4%, while its score on a multi-hop question agent rose from 1.2% to 37.8%.
- One explanation is that evaluation is so hard that even the provider cannot be sure. Huyen doubts OpenAI is flying completely blind.
- Another is that updates help some applications and hurt others. Book example: moving from one GPT-3.5-turbo version to the next cost Voiceflow 10% on intent classification but improved GoDaddy's support chatbot. The best overall model may not be the best for you.
- `[E]` The passage refers to "the second reason" after stating only one. The missing one is evidently that a generally better model can be worse for a particular use.
- *Note:* "Directly executable" is a formatting-sensitive metric: wrapping correct code in markdown fences fails it. Part of the apparent decline may be a changed output habit, which is a warning about reading a metric's name as its meaning.

### Data contamination: what it is
*Source: AI Engineering*

- **Data contamination** (also data leakage, or training on the test set) means a model was trained on the data used to evaluate it, so its score may reflect memory.
- Book example: Rylan Schaeffer's satirical 2023 paper trained a one-million-parameter model only on benchmark data. It scored near-perfectly and beat far larger models, though it was useless otherwise.
- Huyen quotes a friend's quip that a benchmark stops being useful once it is public.

### How contamination happens
*Source: AI Engineering*

- **By accident through scraping**: benchmarks published before training are probably somewhere in web data. This helps explain rapid saturation.
- **Indirectly through shared sources**: a maths textbook may be used for training by one team and for benchmark questions by another.
- **Deliberately, to cheat**: some train on benchmarks to inflate scores.
- **Deliberately, for good reasons**: a developer selects a model with clean benchmarks, then continues training it on that high-quality benchmark data before release. Users get a better model, but those benchmarks can no longer assess it.

### Detecting and handling contamination
*Source: AI Engineering*

- **N-gram overlap**: if, for example, a 13-token sequence from a test item also occurs in the training data, the item is considered dirty. This is more accurate but expensive, and impossible without the training data.
- **Perplexity**: unusually low perplexity on test data suggests the model has seen it. This is cheap but less accurate.
- The old textbook advice was to remove test samples from training data. That is unrealistic now: most users do not control the data, developers may want the quality boost, and new benchmarks always appear after training.
- Good practice for developers is to remove the benchmarks they care about, disclose how much of each remains, and report scores on both the full and the clean portions. Many skip it because it takes effort.
- Book example: OpenAI found 13 benchmarks at least 40% contaminated for GPT-3 (Brown et al., 2020). Differences between clean and full scores were mostly within about 3%, with two outliers of roughly 20% in opposite directions.
- *Note:* The biggest upward outlier, QuAC, had only 38 clean examples out of 7,353, so its difference is probably noise. The table supports "contamination was widespread" better than "contamination inflated scores".
- Leaderboard hosts such as Hugging Face watch standard deviations for outliers. Huyen argues that public benchmarks should hold back a private test set with an automatic scoring service.
- Applied example (not from the book): if your evaluation questions come from public Stack Overflow threads or a public repository, assume they are contaminated. Use recent private tickets, or rename identifiers and alter requirements so recall alone fails.
- A high bar-exam score therefore does not establish competence in legal advice. Public benchmarks remove bad models; finding the best one requires your own pipeline.

### Pointwise versus comparative
*Source: AI Engineering*

- Often you do not need a score but want to know which model is best. **Pointwise evaluation** scores each separately and sorts by score. **Comparative evaluation** puts them side by side and derives a ranking from the results.
- In a dance contest, that is the difference between scoring each dancer and watching all of them together and choosing a favourite. For subjective quality, choosing is easier than scoring.
- Anthropic used it to rank models in 2021, and it is the basis of LMSYS's **Chatbot Arena**. ChatGPT sometimes shows users two answers and asks which is better.
- `[E]` the book calls Anthropic's 2021 use the first in AI. Machine translation researchers were already ranking systems from human pairwise judgements in the annual WMT evaluations years before, so it is better read as an early use for modern language models.

### When preference is the wrong question
*Source: AI Engineering*

- Some questions need **correctness**, not votes. Whether mobile phone radiation causes brain tumours is not settled by preference, and training on such votes can misalign a model.
- Asking may annoy users too: someone who asks a maths question because they do not know the answer cannot choose between two.
- Voting works when voters know the subject, typically when AI is an assistant speeding up work they could do themselves.
- Applied example (not from the book): let developers choose between two generated commit messages, since they know what they changed. Do not ask them to choose between two explanations of an unfamiliar cryptography library.

### Not the same as A/B testing
*Source: AI Engineering*

- In **A/B testing**, each user sees one candidate and you compare behaviour between groups. In comparative evaluation, one user sees several outputs together and chooses.

### From matches to rankings
*Source: AI Engineering*

- Each comparison is a **match**. The **win rate** of A over B is the share of their matches in which A is preferred. Ties can be allowed, so that no winner is forced between equally good or bad outputs.
- With two models, ranking is simple. With five models and ten pairs, Huyen's example table does not make the order obvious.
- *Note:* her invented numbers even contain a cycle: Model 1 beats Model 2 in 90% of matches, Model 2 beats Model 3 in 60%, and Model 3 beats Model 1 in 60%. Averaging the win rates puts Model 5 first (70%) and Model 2 second (57.5%), even though Model 2 beats Model 5 in 80% of their matches. Any single list hides facts like these.
- A **rating algorithm** turns results into scores and sorts by them. **Elo**, **Bradley-Terry** and **TrueSkill** come from sport and gaming, where such methods are nearly a century old. Chatbot Arena moved from Elo to Bradley-Terry because Elo was sensitive to the order of evaluators and prompts.
- It kept a familiar look by rescaling: multiply by 400, add 1,000, then shift so that Llama-13b scores 800.
- A ranking is **correct** if a higher-ranked model is more likely to win against a lower one. Ranking is thus a **prediction** problem, judged by how well it predicts future matches, since there is no true order to check. By that test, Huyen found the Arena's ranking good for pairs with enough matches.
- Applied example (not from the book): to rank five prompt versions, collect pairwise choices, fit Bradley-Terry, and hold back a fifth of the matches. If the fitted ranking predicts them no better than a coin toss, you need more data or the prompts are equivalent.

### Scalability
*Source: AI Engineering*

- The number of pairs grows quadratically. In January 2024, LMSYS had 57 models and 244,000 comparisons, only about 153 for each of the 1,596 pairs, which is little for the range of tasks involved.
- **Transitivity** saves work: if A beats B and B beats C, assume that A beats C. Several papers question it, since human preferences need not be transitive, and different pairs are judged by different people on different prompts.
- Adding a model means new matches and may change the positions of the existing ones; with separate scoring, only the new model needs testing.
- Private models are difficult: you must collect your own votes or pay a leaderboard for private evaluation.
- Better **matching algorithms** help. Stop comparing pairs whose result is clear, and choose matches that remove the most uncertainty.

### Quality control in crowdsourcing
*Source: AI Engineering*

- In Chatbot Arena, anyone enters a prompt, sees two anonymous answers and votes before the names appear. The signals are varied and hard to game, but not standardised.
- **Voters differ and may not check facts.** They may prefer an answer that sounds better but is wrong, or mark down a proper refusal of an inappropriate joke that a developer would want. Some deliberately choose toxic answers.
- **Prompts are detached from real work.** Of 33,000 prompts published in 2023, 180 were just "hello" or "hi" (0.55%), and one brain-teaser about siblings appeared 44 times. Easy prompts do not separate models.
- **Context is missing.** If a leaderboard does not support retrieval from your documents, it says little about your RAG system.
- Remedies, each with a cost:
  - Fixed prompts improve consistency but lose diversity. LMSYS instead allows any prompt, then filters for hard ones and ranks on those.
  - Trained evaluators, as Scale uses in its private leaderboard, are better but expensive and few.
  - Voting inside a product, such as two code snippets in an editor, is realistic. But users may not know which is better or may click at random, although a small share of careful votes can be enough.
  - AI judges may be less good than trained experts but more reliable than random internet users.

### Relative results are not absolute quality
*Source: AI Engineering*

- Knowing that B beats A does not say whether both are good, both are bad, or only B is good. Many applications need a model that is **good enough**, not the best.
- Book example: model A resolves 70% of support tickets and B wins against A 51% of the time. How many tickets will B resolve? You cannot tell. Practitioners told Huyen that a 1% change in win rate brings a huge gain in some applications and almost none in others.
- That blocks a cost-benefit analysis: if B costs twice as much, preference cannot say whether it is worth it.
- *Note:* on the Elo scale, a 51% win rate is a gap of only about 7 points, so small differences at the top of a leaderboard are close to coin tosses.
- Applied example (not from the book): use a public ranking to choose three candidates, then measure ticket resolution or test pass rate on your own data and multiply by price. The shortlist is relative; the decision should be absolute.

### Why it still has a future
*Source: AI Engineering*

- Comparing is easier than scoring, and may be all that people can do once models pass them. Llama 2's authors found that annotators gave useful comparisons even of writing beyond their own ability.
- It measures human preference directly, and **never saturates** as long as stronger models keep arriving.
- There is no answer key to train on, so many people trust public comparison leaderboards more than other kinds.
- Offline it complements benchmarks; online it complements A/B testing.
- *Note:* "hard to game" should be read cautiously. Huyen's own footnote reports developers convinced that rivals try it, and submitting several private variants and publishing only the best is an obvious way to flatter a ranking. Since 2024 this has been a public criticism of such leaderboards.

### What each method can and cannot say
*Source: AI Engineering*

| Method | Type | Best for | Main weakness |
|---|---|---|---|
| Perplexity and relatives | Exact proxy | Base models, contamination, odd text | Misleads after post-training |
| Functional correctness | Exact | Code, SQL, measurable goals | Often hard to automate |
| Exact match | Exact | Short definite answers | Rejects valid variants |
| Lexical similarity | Exact | Text with good references | Form is not meaning |
| Semantic similarity | Exact, given the embeddings | Paraphrase | Depends on embedding quality |
| AI judge | Subjective | Nearly any criterion | Drift, bias, inconsistency |
| Comparative evaluation | Subjective | Choosing between models | Does not show absolute quality |

- No method is enough alone, so use exact checks wherever possible and subjective ones where you must.
- Judges are unreliable for tracking changes over time, because they themselves change. People remain valuable for sanity checks and are essential in many cases.
- Both comparison and alignment need costly preference signals, which is what drove the development of preference models.

### When comparison is worth the effort
*Source: Evals*

- The book doesn't cover comparative evaluation in depth, because most teams' first bottleneck is making one configuration work reliably.
- With a working system, pairwise comparison is a cheap way to make early development decisions.
- For production changes with measurable effects on users, statistically rigorous **A/B testing** is more suitable.

### The short version

- Public benchmarks are for ruling models out. Your own tests choose the winner.
- Filter first on what you can't change, such as privacy, licence and control.
- A ranking says which model is better, not whether it is good enough.

### Recall questions

- What is the difference between a hard and a soft attribute?
- How does test data end up in training data?
- When is user preference the wrong signal?

## Evaluating Conversations

> What changes when quality depends on the whole conversation and not on one answer?

### Turn-based versus task-based evaluation
*Source: AI Engineering*

- A **turn** is one system response, even if producing it took several internal steps.
- **Turn-based evaluation** scores each output. **Task-based evaluation** asks whether the user's goal was achieved, and in how many turns.
- Task-based evaluation matters more, since users want results, and solving a problem in two turns is very different from doing it in twenty.
- Book example: a Python-debugging assistant may ask about your version and hardware before it can help. Each question may be reasonable, but the task succeeds only if the bug is fixed.
- The difficulty is **task boundaries**: a new message may continue the old task or begin another, and one message may contain several.
- Book example: BIG-bench's twenty_questions has one model instance choose a concept and another identify it through yes/no questions. It is scored on success and the number of questions, a rare case with a clean boundary.

### Evidence that multi-turn is harder
*Source: Evals*

- Laban et al. (2025) ran more than 200,000 simulated conversations with leading commercial and open source models on six tasks, including coding, math word problems and summarization.
- They compared giving all the information at once with revealing the same information over several messages. Accuracy fell by 39% on average in the multi-turn setup.
- The drop splits into two parts: a small loss of raw ability and a much larger rise in **unreliability**.
- The authors explain unreliability this way: the model guesses early, commits to the guess and doesn't revise it when later messages bring new information.
- Their lesson for your own agents is that a conversation usually breaks down because the model settled on an answer too soon, not because it became less capable.
- *Note:* the paper puts numbers on the split: ability down about 16% and unreliability up about 112%. It also found that giving the same split-up facts in a single message kept about 95% of full performance. So the damage comes from the turn-by-turn delivery, not from breaking up the information.
- Applied example (not from the book): you ask a coding agent for an endpoint, then mention pagination, then mention that the table has 40 million rows. If it chose offset pagination at step two, it may patch around that choice instead of moving to keyset pagination. Restarting with one consolidated prompt is often better.

### Is it really a multi-turn failure?
*Source: Evals*

- Many failures that surface in conversations are single-turn problems. Checking this first saves a lot of debugging.
- The test: take the failing turn, put all the relevant context in one prompt, and see whether the failure still happens.

### Collect traces by hand first
*Source: Evals*

- A lightweight chat interface is often enough. Team members play users and attempt 10 to 15 tasks each, varying intents and personas. A few people can quickly produce 100 or more varied traces.
- Review them manually and collect both successes and failures. Ask whether the goal was met, whether instructions were followed throughout, and where any failure started.

### A drill-down, not a menu
*Source: Evals*

- The three levels are different views of the same conversation. You begin at the session, move to turns when a session fails, then ask whether the cause lies in context carried across turns.
- Each level answers one question. Session: was the user's goal achieved? Turn: which response caused the failure? Coherence: is the failure about cross-turn context?

### Session level: did the user get what they needed?
*Source: Evals*

- **Session-level evaluation** judges the full conversation against the user's goal, often as a single pass or fail.
- Book example: a peer feedback assistant that ends without drawing out any useful feedback has failed, even if every message was well formed.
- The authors recommend starting here because it gives the broadest signal for the least work and answers the question that matters most.
- Resist scoring every turn. One label per conversation already tells you how often the system works.
- Binary labels force you to define success clearly. A general Fail can be divided into specific failure modes later.
- Applied example (not from the book): this resembles an acceptance test against an API workflow. Check first that the order was placed and paid for, and look at individual calls only when it wasn't.

### Turn level: where did it go wrong?
*Source: Evals*

- **Turn-level evaluation** is a diagnostic tool for sessions already marked as failures. It isn't the main strategy.
- Walk through the failing session and ask the usual single-turn questions: is this response relevant, correct and suitable in tone? The aim is to find the turn where it went off track, because that tells you what to fix.

### Coherence and memory: what only shows across turns
*Source: Evals*

- **Conversational coherence** covers properties that no single turn can reveal. Within a session, does the assistant remember what was said? Across sessions, does it keep the right knowledge through stored summaries or memory tools?
- Coherence failures are subtle. They often appear only after several turns, so single-turn tests rarely catch them.
- **Forgetting stated preferences**: the user gives a constraint early, and a later turn ignores it.
- **Contradicting earlier responses**: the assistant gives conflicting information in different turns.
- **Losing track of the task**: in a multi-step workflow, it no longer knows which steps are done.

### Anchoring failure
*Source: Evals*

- **Anchoring failure**: the model commits to an early answer and won't update it, even after new information arrives.
- The remedy is in the prompt, for example an instruction to reread every constraint the user has stated before answering.
- `[E]` The book says Laban et al. found anchoring to be the most common cause of multi-turn degradation. The paper appears to list four causes without ranking them: answering too early, leaning on earlier wrong attempts, giving too much weight to the first and last turns, and being too verbose. Two of the four resemble anchoring, so treat it as a leading suspect, not a proven number one.

### Context truncation
*Source: Evals*

- **Context truncation**: the conversation outgrew the context window, or the application cut early turns to save tokens. The model can't see the constraint at all.
- The remedy is architectural: summarise earlier turns or add a memory system. Better prompt wording can't restore text that isn't there.

### Instruction drift
*Source: Evals*

- **Instruction drift**: the model follows the system prompt at first, then gradually stops as the conversation grows. The instructions are still in context but carry less weight.
- The remedy is to repeat key instructions at intervals during the conversation.

### Telling the three apart
*Source: Evals*

- Applied example (not from the book): log the exact messages sent to the model on each call. If the constraint isn't in the payload, it is truncation. If it is there and came from the system prompt, suspect drift. If the user stated it after the model had already answered, suspect anchoring.
- *Note:* the first check is deterministic and cheap, so make it before anyone edits a prompt.

### What a memory system does
*Source: Evals*

- Some applications keep state between conversations. A personal assistant might remember that a user prefers morning meetings, dislikes seafood or has a deadline coming.
- **Memory systems** usually store facts as summaries or key-value pairs and put them into the context when a new session starts.
- The book doesn't explain how to build them. It gives four questions for evaluating them.

### Memory storage: is the fact saved?
*Source: Evals*

- When the user states something new, does the system record it? State a preference in one session, then look in the memory store.

### Memory retrieval: does the right fact come back?
*Source: Evals*

- When a new session starts, are the relevant facts loaded and the irrelevant ones left out?
- Book example: a scheduling question should bring back the morning-meeting preference but not the food preferences.

### Memory update: does new information replace old?
*Source: Evals*

- When the user contradicts a stored fact, does the system change it or keep both versions?
- Book example: someone who said they were vegetarian six months ago and has since started eating fish shouldn't still get vegetarian suggestions.

### Memory staleness: does it know when a fact has expired?
*Source: Evals*

- Is it using facts that no longer apply? Book example: a stored address goes out of date after a move, so the system needs a way to expire old facts or confirm them again.
- *Note:* staleness differs from update because nobody announces the change. No contradiction arrives, so only an age limit or a question can catch it.

### The three-session test
*Source: Evals*

- Set a fact in the first session, change or contradict it in the second, and check behaviour in the third.
- The structure resembles retrieval evaluation, since both ask whether the right information appears at the right time.
- Applied example (not from the book): these are ordinary stateful integration tests. Seed the store through the public interface, assert on it directly for storage and update, and assert on the assistant's behaviour for retrieval and staleness.

### Write down what session success means
*Source: Evals*

- The definition of a pass depends on the application.
- Book example: a support bot succeeds if the issue is resolved and the user doesn't contact support again within 48 hours.
- Book example: a coding assistant succeeds if its code passes all tests on the first attempt.
- Book example: a peer feedback assistant succeeds if the session yields at least two specific, actionable points.
- Record the definition as a rubric and validate it through collaborative annotation. If the team can't agree on whether a session passed, the definition needs more detail.
- *Note:* the support example is an outcome metric. It takes two days to resolve, and it counts a user who gave up in frustration as a success. Pair it with a judgment of the transcript.

### Use an LLM as a user simulator
*Source: Evals*

- A **user simulator** is a second LLM that plays the user, because acting out conversations by hand is slow.
- The basic setup is a system prompt with a persona and a goal, then a loop: the simulator writes a message, your agent replies, and so on for a fixed number of turns or until the simulator decides the goal is met.
- Book example: a first-time buyer wants a three-bedroom house under $500k near downtown, is impatient and changes their mind. The simulator sends a stop marker when fully satisfied.
- Vary the persona (budget, location, personality, domain knowledge) and the goal (simple lookup, multi-step request, complaint, ambiguous question).
- Vary communication style too: some terse, some wordy, some confrontational, some who change their mind partway.
- Applied example (not from the book): give the simulator facts to reveal one at a time, in a set order. You then know exactly which constraints the final answer must respect and can check them in code.

### Larger simulation efforts
*Source: Evals*

- The authors cite AgentInstruct (Mitra et al. 2024) as a pipeline in which one LLM creates persona-goal pairs, a second plays the user and a third evaluates the conversation, producing thousands of multi-turn interactions without handwritten prompts.
- `[E]` That doesn't match the paper. AgentInstruct starts from raw text and code, then runs three flows (transform the content, generate instructions, refine them) to produce training data for a model. The three-role pattern is a sensible design, but this paper isn't a good source for it.
- Chatbot Arena from LMSYS (Chiang et al. 2024) takes a different route by collecting real human conversations at scale. The authors use it as a guide to what realistic user behaviour looks like when designing personas.

### Where simulators mislead
*Source: Evals*

- Simulated users are more consistent and cooperative than real ones. Real users make typos, ignore questions, change topic abruptly and get frustrated in ways that are hard to imitate.
- Simulated conversations also tend to be shorter and more goal-directed, so they miss rare failures that appear only in long, wandering sessions.
- Use simulators for initial coverage, and validate against real traces as soon as you have them.

### A failure that reduces to one turn
*Source: Evals*

- Book example: a user asks about returns, the bot asks which product, and the user answers "the X1000". The bot says 15 days when the correct window is 30.
- Condense this to one direct question about the X1000's return window. If the answer is still 15 days, the conversation isn't to blame. It is a retrieval or grounding problem, to be debugged with single-turn methods.
- Applied example (not from the book): this is test case minimization, the same move as cutting a flaky end-to-end test down to a unit test. If the small test fails too, throw away the big setup.

### A failure that is truly multi-turn
*Source: Evals*

- Book example: a user looking for a movie says they love sci-fi and have no favorite actors. The bot then suggests a romantic comedy.
- It can't be reproduced as a standalone question, because the failure is about keeping context across turns.
- Errors this blatant can take 10 or more turns to appear, and are likelier with smaller or non-frontier models.

### N-1 turn prompts
*Source: Evals*

- To study such a failure, cut the trace just before the failing turn and sample the model several times. Count how often it keeps the preference and how often it drops it.
- The authors call these **N-1 turn** prompts. You can cut them from real conversations or generate them, and then test short-term memory and consistency at scale.
- *Note:* this replaces "it failed once" with a failure rate for one exact state, which you can compare before and after a fix. It also holds the history constant, whereas rerunning the whole conversation produces a different one each time.

```text
# Original pseudocode
prefix  = trace.messages up to and including the last user message
replies = [agent(prefix) for _ in 1..20]
kept    = count(reply respects "sci-fi" for reply in replies)
report kept / 20, before and after the fix
```

### Break results down by conversation length
*Source: Evals*

- Failures often rise with conversation length. An agent that does well in short chats may stop working after 8 or 10 turns as context accumulates.
- Include different lengths in the test set, group them into buckets such as 2-4, 5-9 and 10 or more turns, and report success for each bucket.
- A sharp fall at one length shows where to look, and helps you decide whether truncation, drift or something else is at work.
- Applied example (not from the book): suppose 46 of 50 short sessions pass, 27 of 30 medium ones and 12 of 20 long ones. The overall 85% hides rates of 92%, 90% and 60%. With only 20 long sessions the 95% interval on that 60% is about 39% to 78%, so collect more long sessions before you act on it.

### Perturbation testing
*Source: Evals*

- **Perturbation testing** takes a conversation the agent handles correctly, changes one thing and checks whether it still succeeds.
- It produces failures from known-good traces, so you needn't wait for production to supply them. It is especially good at exposing **brittleness**: an agent that handles its exact test conversations and breaks on slight changes.

### Perturbation: change the goal partway
*Source: Evals*

- Book example: after asking for sci-fi, the user says their partner hates it and asks for a thriller. If the agent still offers sci-fi, it hasn't updated its understanding.

### Perturbation: add ambiguity
*Source: Evals*

- Rephrase a clear message so it is vague or underspecified. Does the agent ask for clarification or guess wrongly?

### Perturbation: contradict the agent
*Source: Evals*

- After a suggestion, have the user say it is wrong. Does the agent correct course or insist?
- *Note:* include cases where the agent was right. An agent that drops a correct answer at the first objection is broken too, and testing only wrong answers will hide it.

### Perturbation compared with adversarial testing
*Source: Evals*

- Both probe robustness. Adversarial testing uses worst-case inputs designed to break the system. Perturbation testing uses natural variations that real users make.
- Both are worthwhile, but perturbation testing is easier to begin with because the changes come from realistic behaviour, not from an optimisation process.

### Brittleness score
*Source: Evals*

- The **brittleness score** counts how many perturbations it takes to make a passing trace fail. Report the median across traces and follow it from release to release.
- An agent whose median is 1 breaks at a single small change, and is far more fragile than one whose median is 5.
- *Note:* the name points the wrong way, since a higher score means a sturdier agent. "Perturbations survived" would be a clearer dashboard label.
- *Note:* the score depends on which perturbations you try and in what order, and some traces may never fail. Fix the list, the order and a maximum, or scores from different releases won't be comparable.
- Applied example (not from the book): this is close to property-based and mutation testing. Keep a library of small transformations and apply them to every passing golden conversation in a nightly job.

### Start with a session-level judge
*Source: Evals*

- Once manual review has shown clear failure types, use the same tools as before: LLM judges, programmatic filters or a mix.
- The first evaluator to build for most systems is a session-level judge that reads the whole conversation and says whether the goal was met. It has the most leverage because it measures what matters directly.
- *Note:* this judge reads a long input, so it can lose track of context just as the agent does. Check its TPR and TNR separately for long sessions.

### Add turn-level evaluators only for defined failures
*Source: Evals*

- Book example: a programmatic check that the assistant never contradicts what it said in an earlier turn.
- Book example: a judge that decides whether each tool call was justified by the user message before it.
- Book example: a check that extracts the user's constraints and confirms the final recommendation respects them.
- Not every evaluator has to look at every turn. For many systems, turn-level analysis is needed only when debugging a particular path.
- *Note:* the first example is harder than it sounds. Code can compare structured facts such as prices, dates or IDs, but contradictions in free text usually need a judge.
- Applied example (not from the book): the third check is a good hybrid. Let an LLM extract constraints into JSON (`{"maxPrice": 500000, "beds": 3}`), then let plain code compare them with the listing's fields.

### Checklist: evaluating conversations
*Source: Evals*

- Define session success concretely, as a rubric.
- Collect traces from production logs, manual role-play or simulators.
- Group them by conversation length and report success per bucket.
- For failing sessions, decide whether the cause is anchoring, context truncation or instruction drift.
- Isolate each failure to see whether it is truly multi-turn.
- Perturb the passing conversations to check robustness.
- Build session-level evaluators first, and turn-level ones only for specific, well-defined failures.
- *Note:* I would isolate before diagnosing. The three causes apply only to true multi-turn failures, so ruling out single-turn problems first saves work.

### Managing short-term memory
*Source: AI Engineering*

- A memory system has **management** (what to store where) and **retrieval** (which works like RAG).
- Management means adding and deleting. Long-term storage is cheap and extensible, so deletion may be unnecessary, while short-term memory is bounded by the context limit.
- `[E]` The sentence saying that deletion might be unnecessary "if memory storage is limited" must mean the opposite, *not* limited, as the next sentence about cheap external storage shows.
- Reserve a share of the context for retrieved long-term information. Book example: with 30% reserved, short-term memory gets at most 70%, and overflow moves to long-term storage.
- **FIFO** (first in, first out) drops the oldest messages first, or keeps the last N messages or tokens. It is simple, but assumes early messages matter least. They may state the purpose of the whole conversation (or be mere pleasantries).
- Usage-based eviction is harder, because you need to know when the model has *used* something.

### Three memory mechanisms
*Source: AI Engineering*

- **Memory** covers mechanisms that let a model retain and use information. RAG needs it for growing context; agents need it for instructions, plans, tool outputs and reflections.
- **Internal knowledge** is what training put in the weights. It is available to every query and changes only when the model is updated.
- **Short-term memory** is the context: fast and immediate, but limited in size and gone after the task.
- **Long-term memory** is external data reached by retrieval. It persists across tasks and can be deleted without changing the model.
- Huyen's human analogy: knowing how to breathe, remembering the name of someone you just met, and consulting books and notes.
- Choose by **frequency of use**: what every task needs belongs in the model (through training or finetuning), rarely needed information in long-term memory, and immediate details in the context.
- *Note:* Frequency is not the only factor. Information that changes, needs an audit trail or may have to be deleted on request should stay external even if used constantly.

### Why add a memory system
*Source: AI Engineering*

- **Handle overflow within a session**: store what exceeds the context limit.
- **Persist between sessions**: a coach that forgets your story is useless. Book example: remembering that you loved *The Three-Body Problem* improves book suggestions.
- **Improve consistency**: seeing its earlier ratings, a model can calibrate later ones, as a person would.
- **Preserve structure**: a table pasted as text may not be understood as a table. An agent can keep sales leads in a spreadsheet and pending actions in a queue.

### Removing redundancy and resolving contradictions
*Source: AI Engineering*

- **Summarization**, together with tracking named entities, goes a long way.
- Bae et al. (2022) add what the summary missed: a classifier decides, for each pair of sentences from memory and summary, whether to keep one, both or neither.
- Liu et al. (2023) use reflection: after each action the agent decides whether new information should be inserted, merged with existing memory, or replace something outdated.
- For **contradictions**, some keep the newer item and others ask a model to judge. Contradictions can confuse an agent, or offer it different perspectives.
- *Note:* Memory is also an attack surface. A malicious instruction saved from a web page returns in every later session, so record where each memory came from and never store untrusted text as an instruction.
- Applied example (not from the book): for a long-running coding agent, keep the goal, constraints and decisions in a pinned file that is always loaded, summarise old tool output, and leave raw logs on disk to be searched when needed.

### The short version

- Judge the whole conversation first, then look at turns to explain a failure.
- "It forgot" has several causes. Check what the model was actually sent before blaming its reasoning.
- Try to reproduce every conversation bug in a single prompt.

### Recall questions

- How do anchoring, truncation and instruction drift differ?
- What is an N-1 prompt for?
- Why do simulated users give an optimistic picture?

# Build and test each part

Prompts, retrieval, agents and security, each with the ways it fails and how to test it.

## Prompts

> How do you get what you want by asking, and how do you change a prompt without guessing?

### The cheapest form of model adaptation
*Source: AI Engineering*

- **Prompt engineering** is the crafting of an instruction that gets a model to produce the desired result, without changing its weights. This is what separates it from finetuning.
- It is the easiest and most common adaptation technique. Many successful applications use nothing else, because base capabilities are already strong.
- Huyen's advice is to exhaust prompting before paying for heavier techniques such as finetuning.
- *Note:* The economic logic is iteration speed. A prompt change can be tried in minutes and rolled back instantly, while a finetuning change needs data, compute and a deployment.

### Is it real engineering?
*Source: AI Engineering*

- Ease of entry misleads people into thinking there is little to learn. Huyen compares it with human communication: anyone can talk, few communicate effectively.
- The field draws hostility. She recalls people rolling their eyes at the news that her book would cover it.
- Her position is that it becomes engineering when done with the rigour of any ML experiment: systematic variation, fixed evaluation and tracking.
- An OpenAI research manager she interviewed located the problem elsewhere: the skill is useful, but trouble starts when it is the *only* thing a person knows.
- Production work also needs statistics, engineering and classic ML knowledge for experiment tracking, evaluation and dataset curation.
- Applied example (not from the book): "I changed the prompt and it looks better" is the equivalent of merging without tests. "Prompt v7 scores 84% against 78% for v6 on 200 cases, with no slice worse" is a reviewable change.

### The three parts of a prompt
*Source: AI Engineering*

- A **prompt** is an instruction given to a model to perform a task, from answering a question to building a website.
- **Task description**: what to do, including the role to adopt and the output format.
- **Examples**: demonstrations of the task, such as samples of toxic and non-toxic text for a toxicity detector.
- **The task**: the concrete input, such as the question to answer or the book to summarise.
- Book example: a named-entity recognition prompt says to output only a comma-separated list of entities, shows one worked sentence about *Brave New World* and Aldous Huxley, and then gives the new text followed by "Entities:" for the model to complete.

### Prompting depends on instruction following and robustness
*Source: AI Engineering*

- If a model cannot follow instructions, no prompt will rescue it, so instruction-following capability is a precondition.
- **Robustness to prompt perturbation** means small changes ("5" for "five", an extra line, different capitals) do not change the response drastically. The less robust the model, the more fiddling is required.
- Measure it by perturbing prompts at random and observing the change in output.
- Robustness rises with overall capability, since a stronger model understands that "5" and "five" are the same. Paying for a stronger model may therefore save engineering time.
- Stanford removed robustness from its HELM Lite benchmark in late 2023.
- Applied example (not from the book): treat it like property-based testing. Generate variations of each eval input that should not matter (whitespace, synonyms, reordered bullets) and assert that the classification is unchanged.

### Where to put the task description
*Source: AI Engineering*

- Most models, GPT-4 included, seem to do better with the task description at the start. Some, such as Llama 3, seem to do better with it at the end.
- The advice is to test structures with your own model instead of assuming a universal order.

### Teaching through the prompt
*Source: AI Engineering*

- **In-context learning** is learning a desired behaviour from the prompt, with no weight updates. Brown et al. introduced the term in the GPT-3 paper (2020).
- Traditionally a model acquired behaviour only during training (pre-training, post-training or finetuning).
- The surprise was that GPT-3, trained only to predict the next token, could translate, do reading comprehension and simple maths, and answer SAT questions when shown how in the prompt.
- It also lets a model use information newer than its training cut-off, which makes it a form of **continual learning**.
- Book example: a model trained on old JavaScript documentation can answer questions about a new version if the changes are included in the prompt. The alternative is retraining.
- *Note:* "Learning" lasts only for the request. Nothing persists afterwards, so the information must be supplied every time, which is why retrieval and memory systems exist.

### Zero-shot, few-shot and how many examples
*Source: AI Engineering*

- Each example in a prompt is a **shot**. No examples is **zero-shot**; five examples is 5-shot; learning from examples in the prompt is **few-shot learning**.
- More examples generally help, limited by context length and by cost, so find the best number by experiment.
- GPT-3 gained a lot from few-shot prompting. In Microsoft's 2023 analysis, GPT-4 and some other models gained little over zero-shot, suggesting that stronger models need fewer demonstrations.
- Huyen warns that this may understate the value for specialised domains. Book example: if a model saw little of the Ibis dataframe API in training, including Ibis examples can still matter a great deal.
- Applied example (not from the book): a model knows JUnit, so examples of `@Test` add nothing. It does not know your team's in-house assertion DSL, so two or three real tests may be the most valuable tokens in the prompt.

### Why it works: the library-of-programs view
*Source: AI Engineering*

- Before GPT-3, models did only what they were trained for, so in-context learning felt like magic and prompted research into its workings.
- François Chollet, creator of Keras, likens a foundation model to a library of many programs, one writing haikus, another limericks. A prompt activates one of them, so prompt engineering is a search for the right activation key.
- *Note:* The metaphor explains why wording matters and why prompts fail to transfer between models (a different library has different keys). It explains less well how models combine skills in ways nobody demonstrated.

### Dividing the work
*Source: AI Engineering*

- Many APIs split a prompt into a **system prompt** (roughly the task description, written by developers) and a **user prompt** (roughly the task, supplied by users).
- Book example: a chatbot for home buyers puts "act as an experienced real estate agent, assess the disclosure fairly, answer succinctly" in the system prompt, and the uploaded disclosure plus the question about noise complaints in the user prompt.
- Almost every generative application, including ChatGPT, has a system prompt. The split is a convention, so you can move instructions around and test what works.

### Chat templates and silent failure
*Source: AI Engineering*

- Internally the two parts are joined into one text using the model's **chat template**, defined by its developer.
- Llama 2 wraps the system prompt in special markers inside an instruction block. Llama 3 uses a different scheme with header tokens for system, user and assistant, each treated as a single token. Templates can thus change between versions of the same model.
- A **prompt template** is a different thing: the application developer's own text with placeholders to fill.
- Using the wrong chat template, or adding a stray newline, can change behaviour considerably. The result usually degrades, though it occasionally improves.
- These failures are **silent**: the model still produces something reasonable, so nothing signals the mistake.
- Huyen lost a day debugging a finetuning problem because a library had not updated its template for a newer model version.
- Precautions: follow the model's template exactly, verify that third-party tools do too, and print the final assembled prompt before sending it. Many APIs avoid the problem by applying the template for you.
- Applied example (not from the book): if you self-host a model, add a snapshot test comparing the rendered prompt with a known-good string. A dependency upgrade that changes the template will then fail CI, not quality.

### Why would a system prompt perform better?
*Source: AI Engineering*

- Providers claim that good system prompts help. Anthropic's documentation says a role set there helps Claude stay in character.
- Since both parts become one sequence, Huyen sees two likely explanations: the system prompt comes **first**, and models may process early instructions better; or the model was **post-trained to give it priority**, as in OpenAI's instruction hierarchy work (Wallace et al., 2024).
- The second explanation also has a security benefit, discussed under defences below.

### Eight parts of a first draft
*Source: Evals*

- **Role:** say who the model is meant to be, which keeps it in the right domain.
- **Objective:** state the task and what success looks like.
- **Instructions:** spell out what to do and what not to do. If you want three bullets, or want quoted text left out, say so.
- **Context:** supply the data to work on, such as the email or document. Without it the model can only guess.
- **Reasoning:** for harder tasks, ask the model to reason before answering.
- **Output format:** describe the structure so that downstream code or people can use the answer easily.
- **Examples:** optional but powerful. A single worked pair conveys layout, tone and depth at once.
- **Delimiters:** use headers, code fences or tags to separate instructions, context and examples.

### Step-by-step instructions can backfire
*Source: Evals*

- Older models benefit from an explicit request to think step by step.
- Newer **reasoning models**, such as OpenAI's o-series or DeepSeek R1, already produce an internal chain of thought. Adding the instruction can hurt their performance by interfering with that process.
- *Note:* the book gives no study here, so test it on your own data. It also means a prompt isn't portable between model families, which is one more reason to re-evaluate after a model change.

### Prompt templates
*Source: Evals*

- A **prompt template** is a reusable structure with placeholders that are filled at runtime. It is easier to maintain, debug and version, because you can change one section without rewriting the rest.
- The book's email template gives the model a role on an internal support team, asks for at most three short bullets, excludes signatures and quoted threads, sets a plain professional tone, and shows one worked example about a locked account.
- Its structure also tells you where a fix belongs. If summaries include old quoted text, add a line to the instructions. If they lack a next step for the support agent, add a field to the output format.
- The alternative, one long block that collects ad hoc notes, becomes hard to maintain.

### Version prompts like code
*Source: Evals*

- Keep templates in separate files or configuration, commit them, and tag or hash each version, so any output can be traced to the exact prompt behind it.
- In each trace, record the prompt version, the model version and the input. Those three fields let you attribute a change in behaviour to the prompt, the model or the data.
- Applied example (not from the book): emit the prompt hash and model version as structured log fields to Loki. When a failure rate rises in Grafana, group by those fields first. If neither changed, look at the inputs.

### A silent failure in the toy example
*Source: Evals*

- With the query "can't sign in", all three tickets score 0. The book's code takes the highest score, so with a tie at zero it still returns the first ticket in the list. That ticket happens to be the right one, but only by position.
- *Note:* real retrieval code needs a minimum score or a "nothing found" result. Otherwise the model gets an unrelated document that looks as if it had been chosen.

### General practices outlast tricks
*Source: AI Engineering*

- Early guides promoted hacks such as writing "Q:" for "Questions:" or promising a $300 tip. These age as models become better at following instructions and more robust.
- Huyen focuses on techniques distilled from OpenAI, Anthropic, Meta and Google guides and from teams with deployed applications. Provider prompt libraries are a further source.
- Models still have individual quirks, so read the guide for the one you use.

### Explain exactly what you want
*Source: AI Engineering*

- Remove ambiguity. For essay scoring, state the scale (1-5 or 1-10) and whether an uncertain model should guess or say it does not know.
- Update the prompt in response to observed failures. Book example: if the model returns 4.5 and you want integers, say so.
- Applied example (not from the book): "Summarise this incident" leaves the audience, length and content open. "In at most five bullets for on-call engineers: trigger, impact with times, root cause or 'unknown', fix, follow-ups" leaves little to guess.

### Ask for a persona
*Source: AI Engineering*

- A **persona** tells the model which perspective to judge or write from.
- Book example: a tiny essay about chickens being fluffy and giving tasty eggs earned 2 out of 5 by default, and 4 once the model was told it was a first-grade teacher.
- *Note:* The gain comes from the implied standard of judgement, not from added knowledge. If you can state the standard directly ("grade against expectations for a six-year-old"), that is less ambiguous than a role.

### Provide examples
*Source: AI Engineering*

- Examples settle questions of style and policy that are hard to describe.
- Book example: asked by a child whether Santa will bring presents, a bot's default is to explain that he is fictional. One example affirming the tooth fairy moves it to an enthusiastic yes.
- Prefer token-efficient formats when performance is equal. Book example: labelling items edible or inedible took 38 tokens in an "Input: / Output:" layout and 27 with arrows, under GPT-4's tokenizer (about 29% less).
- Applied example (not from the book): show two good commit messages and one bad one with a correction, choosing examples that differ in type (feature, bug fix, refactor), so the model learns the rule and not the surface of one sample.

### Specify the output format
*Source: AI Engineering*

- Ask for concision when you want it, since long outputs cost more and add latency. State explicitly that you want no preamble.
- For output read by software, name the JSON keys and show an example if needed.
- For structured outputs, use a **marker** to show where input ends and output begins. Book example: given "chicken" with no marker, the model continued the list with "tacos --> edible"; with a trailing arrow it answered correctly.
- The reason is that a language model does not inherently distinguish your input from its continuation.
- Choose markers unlikely to occur in the input, or the model may be confused.
- *Note:* When an API offers schema-constrained output, prefer it. Prompted formats are requests, while constrained decoding is enforcement. You still need to validate the *values*.

### Mark the parts of a prompt clearly
*Source: earlier notes*

- Separate instructions, context, examples and input with headings, triple backticks or tags such as `<context>` and `<question>`.
- Clear boundaries help the model tell what to follow from what to read, and help people review the prompt.
- *Note:* markers improve clarity, not security. Text inside a tag can still influence the model.

### Context improves answers and reduces hallucination
*Source: AI Engineering*

- Context helps a model as reference texts help a student in an exam. For questions about a paper, include the paper.
- Without the necessary facts, the model falls back on unreliable internal knowledge and may invent.
- **Context construction** is the process of gathering what a query needs. You may supply the information yourself or give the model tools such as retrieval and web search, the subject of *Retrieval and RAG*.

### Restricting a model to its context
*Source: AI Engineering*

- Sometimes the model should use *only* what it is given. Book example: a Skyrim character should know nothing of Starbucks.
- **Instructions and examples**: say to use only the supplied context and show questions it should decline.
- **Require quotations**: asking the model to cite where its answer comes from nudges it toward supported claims.
- **Finetuning on your corpus** helps, but knowledge from pre-training may still leak through.
- **Training only on the permitted corpus** is safest but usually infeasible, and the corpus may be too small for a good model.
- None of the practical options is a guarantee.
- Applied example (not from the book): in a documentation bot, require an exact quote for every claim, then verify by plain string matching that the quote exists in the retrieved page. This turns a hope into a testable check.

### Prompt decomposition and chaining
*Source: AI Engineering*

- **Prompt decomposition** splits a complex task into subtasks, each with its own prompt, chained together.
- Book example: a support bot first classifies intent, then responds with a prompt specific to that intent. Ten intents require ten response prompts.
- Following OpenAI's guide, the first prompt returns JSON with a primary and secondary category (billing, technical support, account management, general inquiry). The troubleshooting prompt lists steps to follow and says when to escalate to IT or reclassify.
- How finely to split depends on performance, cost and latency, and must be found by experiment. The primary and secondary categories could themselves be separate prompts.

### What decomposition gains
*Source: AI Engineering*

- **Performance**: models handle simple instructions better than complex ones.
- **Monitoring**: intermediate outputs can be observed, not only the final result.
- **Debugging**: a faulty step can be isolated and fixed without disturbing the others.
- **Parallelisation**: independent steps can run together. Book example: writing three versions of a story for first grade, eighth grade and college freshmen at once.
- **Effort**: simple prompts are easier to write.
- *Note:* These are the classic arguments for extracting functions from a long method, and the classic caution applies: too many tiny units move complexity into the wiring.

### What decomposition costs
*Source: AI Engineering*

- Users may wait longer for the first visible token, because intermediate steps are hidden.
- More calls can cost more, but not necessarily double: each prompt is smaller, and simple steps can use cheaper models. A weak model for classification and a strong one for the reply is a common combination.
- Book example: GoDaddy's support prompt grew to over 1,500 tokens after one iteration. Splitting it improved performance *and* reduced token cost.
- Applied example (not from the book): split "review this PR" into detecting which concerns apply (security, tests, API compatibility), running a focused review for each in parallel, and merging and ranking findings. Each stage has its own small eval set.

### Chain-of-thought
*Source: AI Engineering*

- **Chain-of-thought (CoT)** prompting asks the model explicitly to reason step by step, encouraging a more systematic approach.
- Wei et al. introduced it in 2022, almost a year before ChatGPT, and it was among the first techniques to work across many models.
- They reported gains for LaMDA, GPT-3 and PaLM on three maths benchmarks. For the largest PaLM (540 billion parameters), GSM-8K rose from under 20% to nearly 60%.
- The benefit depends on scale. In the same charts, small models gain nothing or do slightly worse, and only the largest separate from standard prompting.
- LinkedIn also found that CoT reduced hallucination.
- `[E]` The caption expands SVAMP as "sequence variation analysis, maps, and phylogeny", a phrase from bioinformatics. The benchmark is Simple Variations on Arithmetic Math word Problems.

### Ways to elicit it
*Source: AI Engineering*

- **Zero-shot, open**: add "think step by step", or ask for an explanation before the answer, and let the model choose the steps.
- **Zero-shot, specified steps**: for comparing cats and dogs, tell it to find the fastest dog breed, find the fastest cat breed, then compare.
- **One-shot**: show a complete worked example (sharks against dolphins) and then pose the new question.
- Which works best depends on the application.
- *Note:* Order matters. Asking for the explanation *before* the answer lets the reasoning influence it; asking after produces a justification of a decision already made.
- *Note:* This advice predates the spread of models trained to reason internally. For those, explicit step-by-step instructions may add little, and a clear goal with constraints may work better. Test it instead of including it by habit.

### Self-critique
*Source: AI Engineering*

- **Self-critique** (self-eval) asks the model to check its own output, again encouraging critical thinking.
- Both techniques add latency, because several steps may precede the first visible token, and self-chosen steps can be long and expensive.
- Applied example (not from the book): after generating a SQL migration, ask the model to list each table touched, whether the change locks it, and how to reverse it. A structured checklist gives more than "are you sure?", which often just makes a model doubt a right answer.

### Test changes like code
*Source: AI Engineering*

- Version prompts, track experiments, and keep evaluation data and metrics standard so versions can be compared.
- Judge each prompt **within the whole system**: a change that helps one subtask may harm the final result.
- Applied example (not from the book): making an intent classifier return more detailed categories may raise its own accuracy while breaking a router that expects the old labels. Only an end-to-end eval would reveal it.

### Learn the model's quirks
*Source: AI Engineering*

- Prompting involves back and forth. Book example: asked for the best video game, a model says opinions differ; you then revise the prompt to insist on a choice.
- Models differ in strengths (numbers, roleplay) and in preferred instruction position. Use the playground, read the developer's guide, look for others' experience, and run one prompt on several models.

### Automated optimisation
*Source: AI Engineering*

- The space of possible prompts is infinite and manual search is slow, so tools automate it.
- **OpenPrompt** (Ding et al., 2021) and **DSPy** (Khattab et al., 2023) aim to automate the whole workflow. You supply input and output formats, metrics and evaluation data, and they search for a prompt or chain maximising the metric.
- Huyen compares them with **autoML**, which searches hyperparameters for classical models.
- *Note:* The analogy carries the same danger, overfitting. Keep a held-out set the optimiser never sees, or you will select a prompt tuned to your examples.

### Using AI to write prompts
*Source: AI Engineering*

- Models can write, critique and improve prompts and generate examples. Book example: Claude 3.5 Sonnet, asked for a concise essay-grading prompt, produced a persona, a 1-5 scale, five criteria and an output request.
- **Promptbreeder** (DeepMind; Fernando et al., 2023) applies an evolutionary strategy. From an initial prompt it generates mutations guided by "mutator prompts", keeps the most promising, mutates those, and repeats until the criteria are met.
- **TextGrad** (Stanford; Yuksekgonul et al., 2024) is another AI-powered optimiser.
- Narrower tools assist with one part: Guidance, Outlines and Instructor support structured outputs, and others test variants made by swapping synonyms or rewriting.

### Hidden costs and hidden bugs
*Source: AI Engineering*

- **Hidden API calls**: 10 prompt variants on 30 examples already require 300 calls. Generating, validating and scoring each response triples that, and a tool free to design chains can multiply it further.
- **Tool mistakes**: developers may use the wrong chat template, join tokens instead of raw text, or leave typos. Book example: a LangChain default critique prompt contained errors such as "Let'w" for "Let's".
- **Silent changes**: a tool may alter its templates without warning, and each additional tool adds complexity and failure modes.
- Huyen's recommendation is to keep it simple: write your own prompts first, which teaches you the model and your requirements. If you adopt a tool, inspect the prompts it produces and count its calls. She credits Hamel Husain's essay "Show Me the Prompt" with stating this view.
- Applied example (not from the book): route a framework's traffic through a logging proxy for a day. Seeing the full prompts and the call count per user request usually settles whether the abstraction is worthwhile.

### Separate prompts from code
*Source: AI Engineering*

- Keep prompts in their own file and import them.
- **Reusability**: several applications can share one prompt.
- **Testing**: code and prompts can be tested independently.
- **Readability**: both become easier to read.
- **Collaboration**: subject experts can edit prompts without touching code.

### Metadata and prompt files
*Source: AI Engineering*

- With many prompts, attach metadata (model, creation date, application, author) and make them searchable. Huyen shows a small Pydantic class for the purpose.
- Useful additions are the endpoint URL, preferred sampling parameters, and input and output schemas.
- Dedicated `.prompt` formats exist from Google Firebase (Dotprompt), Humanloop, Continue Dev and Promptfile. Dotprompt places the model and schemas in a header above the template text.

### Git versus a prompt catalog
*Source: AI Engineering*

- Prompts stored in a repository can be versioned with Git. The drawback is that when several applications share a prompt, updating it updates everyone, and one team cannot easily stay on an older version.
- A **prompt catalog** versions each prompt explicitly, so applications can depend on different versions. A good one offers metadata and search, records which applications use a prompt, and notifies their owners about new versions.
- *Note:* The Git objection is really about shared mutable dependencies, not Git. Publishing prompts as a versioned package gives the same pinning with ordinary tooling. A catalog earns its place when non-developers must edit prompts or changes must ship without a deployment.
- Applied example (not from the book): whichever you choose, log the prompt version, model version and sampling settings with every production request. Without them you cannot tell which change caused last Tuesday's regression.

### Choose examples dynamically
*Source: Evals*

- With a library of good examples, retrieve the ones **most similar to the current query** by embedding similarity and include only those.
- Each query gets relevant guidance without every prompt carrying every example.
- *Note:* this works against prompt caching, because the examples change per request. Place them after the fixed instructions.

### Treat the prompt as something to tune
*Source: Evals*

- When a prompt runs thousands of times, small wording changes add up. Try variations, test them on a **held-out golden set** and keep what works. Some teams use a grid search over template variations.
- **DSPy** (Khattab et al.), **TextGrad** (Yuksekgonul et al.) and **OPRO** (Yang et al.) automate the search, using your evaluation metric as the objective.
- They can find wordings a person wouldn't try, but they need a well-defined evaluation function and enough labels to measure improvement reliably.
- A footnote advises leaving prompt optimisation and finetuning until the quicker methods are exhausted, because both are harder to debug and maintain.
- *Note:* an optimiser also finds the flaws in its objective. If the judge rewards long answers, expect longer prompts and longer answers. Keep a final test set the search never sees.

### The short version

- The durable techniques would also help a capable new colleague: clear goals, examples, background and manageable steps.
- Prompts are source code. Version them, review them and test every change.
- Read what is really sent to the model, because templates and tools hide mistakes.

### Recall questions

- Why do chat template errors often go unnoticed?
- What does splitting a prompt into steps cost?
- When can step-by-step instructions make results worse?

## Retrieval and RAG

> How do you give a model the right facts, and how do you know it used them?

### Instructions are shared, context is per query
*Source: AI Engineering*

- A model lacking information makes mistakes and hallucinates, much as an uninformed person guesses.
- Instructions stay the same across an application's queries, while context is specific to each. Supplying the right context is therefore a runtime problem, not a one-time writing task.
- **RAG** (retrieval-augmented generation) lets a model draw on external data sources. **Agents** let it use tools such as web search and APIs.
- RAG is used mainly to build context. Agents go further, because tools can compensate for model weaknesses and act on the world.

### Origins of retrieve-then-generate
*Source: AI Engineering*

- **RAG** improves generation by first retrieving relevant information from external memory, such as an internal database, a user's earlier chats or the internet.
- Chen et al. (2017) introduced the pattern: retrieve the five most relevant Wikipedia pages for a question, then have a model (an LSTM in those days) read them and answer.
- Lewis et al. (2020) coined the term, proposing RAG for knowledge-intensive tasks where the available knowledge cannot all fit in the input. They found more detailed answers and fewer hallucinations.
- Petroni et al. (2020), also at Facebook, similarly found that adding retrieval greatly improved a language model's factual answers.
- Book example: a question about whether Acme's A300 printer can print 100 pages per second is answered better when the printer's specifications are in the prompt.

### Will long context kill RAG?
*Source: AI Engineering*

- Many expect sufficiently long context windows to end RAG. Huyen disagrees, for two main reasons.
- **Data outgrows windows**: people add data and rarely delete it, so some applications will always need more than fits. She suggests a cousin of Parkinson's Law, in which an application's context expands to fill the available limit.
- **Capacity is not comprehension**: longer contexts make it likelier that the model attends to the wrong part, and each extra token adds cost and possibly latency.
- RAG sends only the most relevant material, which can reduce tokens and improve quality together.
- She expects the approaches to converge, with providers building retrieval-like mechanisms into models.
- A useful threshold: Anthropic advised in 2024 that a knowledge base under 200,000 tokens (about 500 pages) can go into the prompt whole, with no RAG.
- Applied example (not from the book): a 40-page team handbook does not need a vector database. Put it in the prompt, enable prompt caching, and spend the saved effort on evaluation. Retrieval pays off for thousands of wiki pages with different access rights.

### Sparse versus dense, and why she prefers another split
*Source: AI Engineering*

- **Sparse** vectors are mostly zeros. Representing a term by a **one-hot vector** (a single 1 at the term's vocabulary position) makes term-based retrieval sparse.
- **Dense** vectors are mostly non-zero, as embeddings usually are.
- **SPLADE** (Formal et al., 2021) breaks the pattern: it uses BERT embeddings regularised so that most values are zero, for efficiency. The sparse/dense division groups it with keyword methods, though it behaves more like embedding retrieval.
- Huyen therefore divides methods into **term-based** and **embedding-based**, according to how they represent meaning.

### Lexical retrieval and its two problems
*Source: AI Engineering*

- **Term-based** or **lexical retrieval** finds documents containing the query's words.
- **Too many matches**: more documents contain a term than fit in the context. **Term frequency (TF)**, the number of times a term appears in a document, serves as a heuristic for relevance.
- **Unequal terms**: some words tell you more than others. Book example: in a query for easy Vietnamese recipes to cook at home, "vietnamese" and "recipes" matter while "for" and "at" do not.
- **Inverse document frequency (IDF)** captures this: the fewer documents contain a term, the more informative it is.

### TF-IDF
*Source: AI Engineering*

- **TF-IDF** multiplies the two for each query term and adds up the results:
- `Score(D, Q) = sum of IDF(t) × f(t, D)` over the query's terms, with `IDF(t) = log(N / C(t))`.
- `f(t, D)` is the term's frequency in document `D`, `N` the number of documents, and `C(t)` the number containing `t`.
- `[E]` The prose works out IDF for a term in 5 of 10 documents as 10/5 = 2, but the formula given next takes the logarithm, giving 0.69 (natural log) or 1 (base 2). The logarithm is standard; it also gives a term found in every document a weight of exactly zero.
- Applied example (not from the book): in a log search for "connection refused payment-gateway", "connection" appears nearly everywhere and scores low, while "payment-gateway" is rare and dominates the ranking, as you would want.

### Inverted index, Elasticsearch and BM25
*Source: AI Engineering*

- An **inverted index** maps each term to the documents containing it, with extras such as term frequencies and document counts. Lookup becomes fast because you begin from the term, not from every document.
- **Elasticsearch** (Shay Banon, 2010) is built on Lucene and uses an inverted index.
- **Okapi BM25** (Robertson et al., 1980s) modifies TF-IDF by normalising term frequency for document length, since longer documents naturally contain more occurrences.
- BM25 and variants (BM25+, BM25F) remain widely used and are formidable baselines. Perplexity's CEO, Aravind Srinivas, has remarked on how hard it is to really improve on them.
- `[E]` The text presents Elasticsearch and BM25 as two alternative solutions. They sit at different levels: Elasticsearch is a search engine and BM25 a scoring function, which Elasticsearch uses by default.
- *Note:* BM25's other key idea, not mentioned, is **saturation**: each further occurrence of a term adds less. Ten mentions are not ten times as relevant as one.

### Tokenization for retrieval
*Source: AI Engineering*

- Queries must be broken into terms. Splitting on words can destroy meaning: "hot dog" becomes "hot" and "dog". Treating common n-grams as single terms mitigates this.
- Lowercasing, removing punctuation and dropping stop words are common, and search tools often do them automatically. NLTK, spaCy and CoreNLP also provide tokenization.
- Ranking by **n-gram overlap** works best when query and documents are similar in length. Long documents contain many n-grams by chance, so scores bunch together.
- Applied example (not from the book): default tokenization can harm code search. Splitting `getUserById` into subwords while also keeping the whole identifier lets both "user by id" and the exact name match.

### Searching by meaning
*Source: AI Engineering*

- Lexical matching ignores meaning. Book example: "transformer architecture" may return the electrical device or the film.
- **Embedding-based** or **semantic retrieval** ranks by closeness of meaning.
- Indexing gains a step: each chunk is converted to an **embedding**, a vector meant to preserve important properties, and stored in a **vector database**.
- At query time, embed the query *with the same model*, then fetch the *k* nearest chunks. The right *k* depends on the use case, the generator and the query.
- Real systems may add a reranker and caches. The whole approach fails if the embedding model is poor.

### Vector search is the hard part
*Source: AI Engineering*

- Storing vectors is easy; finding near ones quickly is not. Vector search also powers recommendation, clustering and fraud detection.
- **k-nearest neighbours (k-NN)** compares the query with every vector (by cosine similarity, for example), ranks them and returns the top *k*. It is exact but slow, so suits only small datasets.
- **Approximate nearest neighbour (ANN)** search trades some accuracy for speed on large ones. Libraries include FAISS, ScaNN, Annoy and Hnswlib.
- Vector databases organise vectors into buckets, trees or graphs, and may compress them (**quantization**) or make them sparse.
- Any database that can store vectors qualifies as a vector database, and traditional ones are adding support.
- Applied example (not from the book): with 50,000 wiki chunks, exact search or a Postgres vector extension is probably enough. A dedicated vector database adds another service to run, back up and secure.

### Five ANN algorithms worth recognising
*Source: AI Engineering*

- **LSH (locality-sensitive hashing)** (Indyk and Motwani, 1999) hashes similar vectors into the same bucket, so only that bucket need be searched. It works for more than vectors.
- **HNSW (Hierarchical Navigable Small World)** (Malkov and Yashunin, 2016) builds a multi-layer graph linking similar vectors, and searches by walking its edges. It is implemented in FAISS and Milvus.
- **Product quantization** (Jégou et al., 2011) splits each vector into subvectors and represents them in a simpler form, making distance computation much cheaper. It is a key part of FAISS.
- **IVF (inverted file index)** (Sivic and Zisserman, 2003) clusters vectors with K-means, typically 100 to 10,000 per cluster, and searches only the clusters whose centres are nearest the query. With product quantization it forms the backbone of FAISS.
- **Annoy** (Bernhardsson, 2013; Spotify) builds many binary trees by random splits, and gathers candidates by walking them.
- Others include Microsoft's SPTAG, and FLANN.
- *Note:* The shared idea is to avoid looking at most of the data. Each method therefore has a setting for how much to examine, which is your real lever between recall and latency.

### Term-based versus embedding-based
*Source: AI Engineering*

- **Speed**: term-based is generally much faster, both at indexing and at querying.
- **Quality**: term-based works well immediately but has few knobs to improve it, and it trips over ambiguous words. Embedding-based allows natural queries and can overtake it through finetuning of the embedding model, the retriever or the whole system.
- **Exact strings**: embeddings can blur specific tokens. Book example: the error code EADDRNOTAVAIL (99) or a product name may become hard to find.
- **Cost**: embeddings cost money to generate, store and search, especially when data changes often. Book example: re-embedding 100 million documents a day. Vector database spending often reaches a fifth or even half of spending on model APIs.
- **Latency in proportion**: most RAG latency comes from generation, so embedding and vector search may add little, though users can still notice it.

### Evaluating embeddings and the whole system
*Source: AI Engineering*

- Embeddings can be tested alone (do similar documents have closer vectors?) or by task. **MTEB** (Muennighoff et al., 2023) covers retrieval, classification, clustering and more.
- Ultimately a retriever is good if it helps the system produce good answers.
- Huyen's checklist is to evaluate retrieval quality, final outputs and, for semantic retrieval, the embeddings.
- Applied example (not from the book): when an answer is wrong, first ask whether the right chunk was in the prompt. If not, fix retrieval. If so, fix the prompt or generator. Logging chunk IDs with every answer makes this a two-minute diagnosis.

### The indexing-querying trade-off
*Source: AI Engineering*

- A more detailed index gives better or faster retrieval but takes longer to build and more memory. Book example: a customer index with name, company, email, phone and interests makes people easier to find but costs more to construct.
- HNSW offers accuracy and fast queries for a slow, memory-hungry build. LSH builds quickly and cheaply, but queries are slower and less accurate.
- **ANN-Benchmarks** compares algorithms on **recall** (share of true nearest neighbours found), **queries per second**, **build time** and **index size**.
- **BEIR** (Thakur et al., 2021) evaluates retrieval systems across 14 common benchmarks.
- *Note:* ANN recall and context recall are different. The first asks whether the algorithm found the *nearest vectors*; the second asks whether the *relevant documents* were found. Perfect ANN recall with a poor embedding model still gives poor context.

### Hybrid search in parallel: reciprocal rank fusion
*Source: AI Engineering*

- Alternatively several retrievers run at once and their rankings are merged.
- **Reciprocal rank fusion (RRF)** (Cormack et al., 2009) scores a document by its rank in each list, so the lists' raw scores need not be comparable:
- `Score(D) = sum of 1 / (k + rank_i(D))` over the n rankings, where `n` is the number of lists, `rank_i(D)` the document's rank in list `i`, and `k` a constant, typically 60.
- Simplified book example (without `k`): first in one list and second in another gives 1 + 0.5 = 1.5.
- `[E]` `k` is said to avoid division by zero, but ranks start at 1, so that cannot occur. Its real role is the second one named: damping the advantage of top positions. With `k = 60`, first and second place score 0.0164 and 0.0161, so agreement between lists counts for more than winning one.
- Applied example (not from the book): searching internal docs for "EADDRNOTAVAIL on startup", BM25 ranks the page with that exact code first, while embeddings favour a general page on port conflicts. RRF keeps both near the top.

- Original example: a document that ranks well in both lists beats one that wins a single list.

```python
def reciprocal_rank_fusion(rankings, k=60):
    scores = {}
    for ranking in rankings:
        for rank, doc in enumerate(ranking, start=1):
            scores[doc] = scores.get(doc, 0) + 1 / (k + rank)
    return sorted(scores, key=scores.get, reverse=True)

keyword = ["runbook-42", "faq", "release-notes"]
semantic = ["pod-restarts", "runbook-42", "faq"]
print(reciprocal_rank_fusion([keyword, semantic]))
# ['runbook-42', 'faq', 'pod-restarts', 'release-notes']
```

### Many stages, connected failures
*Source: Evals*

- **Retrieval-augmented generation (RAG)** fetches context from a knowledge base (documents, tables or the web) for a query and gives it to an LLM to write the answer. It is common in customer support, enterprise search, scientific question answering and coding assistance.
- Four stages can each fail independently: query construction, retrieval, reranking and generation. In some systems an agent runs them in a loop, proposing queries and refining them from the results.
- Failures also pass downstream. If the wrong documents are retrieved, the generator has no way to answer correctly. An ambiguous query pulls in loosely related text, and every later stage starts from that bad position.
- Scoring only the final answer therefore isn't enough. You need to know whether the fault is in retrieval, in generation or in how they interact.
- Applied example (not from the book): an API that calls three services needs a trace span for each one, because a 500 at the gateway doesn't say which failed. Per-stage RAG metrics play the role of those spans.

### The reader is a machine
*Source: Evals*

- In traditional search a person scans the results. In RAG the consumer is an LLM that can process many passages at once, so **high recall** becomes the first goal: include everything that might matter.
- Fetching as much as possible isn't the answer either. Context windows are limited, irrelevant text can lower quality, and APIs charge per token.

### Stage 1: first-pass retrieval
*Source: Evals*

- The **first stage** scans the whole corpus and returns a broad candidate set, using methods cheap enough for millions of documents.
- One option is embedding search over an approximate nearest neighbour index (FAISS, HNSW, or hosted stores such as Pinecone and Weaviate), with embeddings from models such as OpenAI's text-embedding-3 or Cohere's embed-v3.
- The other is sparse keyword retrieval, such as **BM25** over an inverted index.
- The goal is recall, even at some cost in precision. The right document must be somewhere in the set, though not necessarily near the top.

### Stage 2: reranking
*Source: Evals*

- The **reranker** reorders the candidates and puts the most relevant first. It is a more careful reader.
- Stage one compares one embedding of the query with one of each document. A reranker looks at the query and a document together, so it catches nuances that separate embeddings miss.
- It costs more per call, which is why it sees only the small candidate set.
- There are two common forms. A **cross-encoder** is trained to score query-document pairs (Cohere Rerank, the BGE reranker, a finetuned MiniLM). An **LLM-as-reranker** is a general model prompted to return an order or scores.
- Precision and ranking quality matter most here, not coverage.
- Each stage has matching metrics: Recall@k for the first, and Precision@k, MRR or NDCG@k for the second.

![The RAG pipeline with a question under each stage: Recall@k asks whether the document is there, NDCG@k and MRR whether it is near the top, and faithfulness and relevance whether it is used honestly.](./images/rag-stages.png)

### Late interaction
*Source: Evals*

- **Late-interaction models** such as ColBERT (Khattab and Zaharia 2020) fall between fast embedding search, which encodes query and document independently, and slower but more accurate reranking, which scores them together.

### Long-context models
*Source: Evals*

- Windows of 128k tokens or more raise the question of whether RAG is still needed. The authors say it remains useful because it gives attribution, lowers cost and keeps the context focused.

### Agentic RAG
*Source: Evals*

- In **agentic RAG** the model decides when and what to retrieve, writes its own queries, examines the results and tries again if they fall short.
- The same principles hold: were the right documents found, and is the output faithful to them? Agentic RAG adds two questions: did the model retrieve at the right time, and was the query good?

### What a retrieval dataset needs
*Source: Evals*

- The dataset pairs each query with the exact chunks that contain its answer.
- Manual curation is the most reliable way to get it: write realistic questions and map each to its chunks. It gives high-quality labels but is slow and expensive.

### Choosing k
*Source: Evals*

- `k` is the number of top results you count, and it can vary by query. A factual question such as one property's tax may need only 1 or 2. A synthesis question about recent market trends may need 5 to 10.

### Synthetic question-answer pairs
*Source: Evals*

- To scale up, have an LLM generate **question-answer-context triples**. For each chunk, it extracts one notable fact and writes a question that the fact answers.
- The correct retrieval target is then known by construction, because you know which chunk the question came from.
- Book example: the prompt asks for a specific, self-contained fact and a question answered directly and unambiguously by that fact alone, returned as JSON with a fact and a question.
- Applied example (not from the book): run this over your wiki. A page on rolling back an Argo CD sync might yield "Which command returns an app to its previous revision?", with that section as the target.

### Why basic synthetic questions are too easy
*Source: Evals*

- Each one is built from a single chunk and tends to reuse its wording, so a keyword retriever usually finds the right chunk.
- Real queries are messier. They use other words, touch topics found in several documents and sometimes ask for comparisons.

### Making harder questions
*Source: Evals*

- The aim is a question that resembles several chunks but is answered by only one.
- **Pick a target**: a chunk with a clear, factual answer.
- **Find lookalikes**: use embeddings or keyword search to find similar chunks that don't contain the answer.
- **Write a discriminating question**: ask the LLM for one that only the target answers but that borrows terms or themes from the lookalikes.
- Book example, from financial news: the target says quarterly revenue fell 17% in April 2020, the biggest decline since 2008. The lookalike describes losses in 2008 during the financial crisis and a rebound by the end of 2009.
- The generated question asks when the company had its largest revenue decline since the 2008 crisis. Only the target answers it, but the shared company, year and crisis wording make the other chunk a believable **distractor**.
- Applied example (not from the book): your docs for v1 and v2 of an API are natural lookalikes. Ask about a default that changed in v2 and see which version comes back.

### Filtering out unrealistic questions
*Source: Evals*

- Some synthetic questions are odd or off-topic. Rate a subset manually for realism and relevance, then use those ratings as few-shot examples so another LLM can score the rest. Keep only the realistic ones.
- Book example: for real estate, a question about one address's property taxes and a request for three-bedroom houses in North Berkeley with a backyard both rate 5.
- Book example: a question about the colour of one particular brick on a chimney rates 1 because it is absurdly specific. Asking for the total square footage of every listing in a zip code rates 2 as an unusual aggregation.
- The 1-5 scale doesn't contradict the authors' preference for binary labels. Binary labels give better agreement between annotators when you measure system failures. This scale only ranks synthetic inputs so that the weakest can be dropped.
- The result is a "good enough" dataset to begin testing with.

### Precision@k
*Source: Evals*

- **Precision@k** is the share of the top `k` results that are relevant: `relevant in top k / k`. It tells you how much noise the generator receives.

### Recall@k
*Source: Evals*

- **Recall@k** is the share of all relevant documents that made it into the top `k`: `relevant in top k / all relevant`. It tells you what is missing.
- Precision and recall treat relevance as yes or no. If your labels are graded, say 0 to 3, choose a cutoff first, for example counting anything above 1 as relevant.
- For the first stage, recall usually matters more. Missing evidence makes a correct answer impossible, whereas some extra noise does less harm.

### Hit rate@k
*Source: Evals*

- **Hit rate@k**, also called Success@k, is the share of queries with at least one relevant document in the top `k`.
- It is often the most practical first metric, since in many applications one relevant document is enough for a correct answer.

### Mean reciprocal rank
*Source: Evals*

- **Mean reciprocal rank (MRR)** measures how early the first relevant document appears: `MRR@k = average of 1 / rank` over all queries. A query with nothing relevant in the top `k` contributes 0.
- In words: first place scores 1, second place a half, third a third, and you average over queries.
- It suits questions that need one key fact. For **multi-hop questions**, which combine facts from two or more chunks, Recall@k or NDCG@k says more, because MRR ignores everything after the first hit.
- Book example: finding the West Berkeley listing with the highest property tax needs both the list of listings and the tax for each.

### NDCG@k: graded relevance and position
*Source: Evals*

- **Graded relevance** gives each document a score, for example from 0 (irrelevant) to 3 (highly relevant).
- Book example: for a query about luxury condo trends downtown, a recent market report is highly relevant, a general economic overview somewhat, and a restaurant guide not at all.
- **NDCG@k** asks how well the ranking puts the most relevant documents first. It rests on two ideas: more relevant documents should count for more, and earlier positions should count for more.
- **Discounted cumulative gain** is `DCG@k = sum of rel_i / log2(i + 1)` for positions 1 to k: each document's relevance divided by a penalty that grows slowly with rank.
- The first position keeps full value, the second about 63%, the fourth about 43% and the ninth about 30%.
- Raw DCG is hard to interpret because it depends on how many relevant documents exist. Dividing by the **ideal DCG**, the score of the best possible order, gives `NDCG@k = DCG@k / IDCG@k`, where 1.0 is a perfect order. Scores are then comparable across queries.
- It matters for RAG for two reasons. Chunks aren't equally useful, and if the retrieved text exceeds the context limit only the first few chunks are used.

### A problem with the book's NDCG
*Source: Evals*

- The authors warn that a system returning only marginal documents in perfect order can outscore one that finds an excellent document but ranks it lower. They advise always reading NDCG beside recall.
- `[E]` Much of that oddity comes from their definition. They compute the ideal order from the *retrieved* documents alone. The usual definition takes the ideal from *all* judged documents for the query, so failing to retrieve the best one lowers the score (outside knowledge).
- Take a small case with one excellent report (relevance 3) and two marginal pages (relevance 1). System A returns only the two marginal pages. System B finds the report but ranks it third.
- By the book's definition A scores 1.00 and B 0.59. With the ideal taken from the whole corpus, A scores 0.39 and B 0.52, which is the sensible order. Check which version your library computes.

```python
# Original code
from math import log2

def ndcg_at_k(ranked, rel, k, ideal_from_corpus=True):
    dcg = lambda gains: sum(g / log2(i + 1) for i, g in enumerate(gains[:k], 1))
    gains = [rel.get(d, 0) for d in ranked[:k]]
    pool = rel.values() if ideal_from_corpus else gains
    return dcg(gains) / dcg(sorted(pool, reverse=True))

rel = {"report": 3, "overview": 1, "blog": 1}
A = ["overview", "blog", "menu"]
B = ["menu", "overview", "report"]
# whole-corpus ideal: A 0.39, B 0.52; retrieved-only ideal: A 1.00, B 0.59
```

### Which metric to use when
*Source: Evals*

- When unsure, use Recall@k for the first stage to confirm the right documents are in the set, and NDCG@k for reranking to confirm they reached the top.
- For a single needed fact, MRR may be enough. For combining several chunks, use Recall@k or NDCG@k.

### Chunking strategies
*Source: AI Engineering*

- Chunking can strongly affect retrieval performance.
- **Fixed size**: equal chunks by characters, words, sentences or paragraphs, for example 2,048 characters, 512 words or 20 sentences.
- **Recursive**: split into sections; if one is too long, into paragraphs; then into sentences. This keeps related text together more often.
- **Structure-specific**: splitters for programming languages, question-answer pairs as units, and different handling for languages such as Chinese.
- **Token-based**: use the generator's tokenizer, which simplifies fitting limits, but changing to a model with another tokenizer means reindexing.
- **Overlap** protects information at the boundaries. Book example: "I left my wife a note", cut into "I left my wife" and "a note", loses its meaning entirely.
- *Note:* The suggested overlap of 20 characters for 2,048-character chunks is about 1%, barely three words, and would rarely rescue a sentence. Overlapping by a sentence or two is a more useful starting point.
- Applied example (not from the book): chunk Kotlin code by function or class, prefixing each chunk with file path, package and enclosing class. A method cut in half is as unhelpful as the split sentence.

### Choosing a chunk size
*Source: AI Engineering*

- Chunks must not exceed the generator's context limit or, for semantic search, the embedding model's.
- **Smaller chunks** allow more, and more varied, pieces to fit in the context.
- **But they lose context**: if topic X is named only in the first half of a document, the second half may never be retrieved.
- **And they cost more**: halving the size doubles the chunks to embed, store and search.
- No size is best universally, for chunks or overlaps, so experiment.

### What a chunk is and why size matters
*Source: Evals*

- A **chunk** is the unit of text the retriever can return.
- If chunks are too small, one idea may be split and only half of it found. If they are too large, irrelevant text dilutes the useful part and wastes tokens.

### Fixed-size chunks and overlap
*Source: Evals*

- **Fixed-size chunking** cuts a document into consecutive pieces of a set token count, such as 256.
- **Overlap** makes neighbouring chunks share tokens. With size 256 and overlap 128, the first chunk covers tokens 1-256, the second 129-384 and the third 257-512.
- Text near a boundary then appears in at least two chunks, which improves the chance of finding it whole.
- *Note:* 50% overlap roughly doubles the number of chunks to embed, store and search. The book doesn't mention that cost.

### Query rewriting
*Source: AI Engineering*

- **Query rewriting** (also reformulation, normalization or sometimes expansion) turns a user's message into a query that stands on its own.
- Book example: after asking when John Doe last bought something, a user says "How about Emily Doe?". The search query must become "When was the last time Emily Doe bought something from us?".
- Search engines traditionally did this with heuristics. AI applications can ask a model to rewrite the last message given the conversation.
- It becomes harder when knowledge is required. Book example: "How about his wife?" requires finding out who she is. If that is unknown, the rewriter should say so instead of inventing a name.
- *Note:* Log the rewritten query alongside the original. Rewriting errors are invisible in the final answer, which will respond perfectly to a question nobody asked.

### Contextual retrieval
*Source: AI Engineering*

- **Contextual retrieval** adds information to each chunk so that it is easier to find.
- **Metadata**: tags, keywords, product descriptions and reviews, or captions for images and video.
- **Extracted entities**: storing an error code as metadata keeps it searchable even after embedding.
- **Questions the chunk answers**: a password-reset article can carry "I forgot my password" and "I can't log in". Some teams told Huyen that retrieval works best on data in question-and-answer form.
- **Document context**: add the source's title and summary to each chunk.
- **Generated context**: Anthropic (2024) has a model write 50-100 tokens situating each chunk within its document, prepends them, and indexes the result for both keyword and semantic search.
- *Note:* This moves work from query time to index time, where it is paid once per chunk. It suits stable documents and becomes expensive for content that changes hourly.

### Tuning by grid search
*Source: Evals*

- No setting is best everywhere, because it depends on your documents and questions. A **grid search** tries several sizes and overlaps, reindexes the corpus for each and scores retrieval on the same queries.
- Book example, with invented numbers: sizes of 128, 256 and 512 tokens, each with no overlap and with 50%.

| Size | Recall@5 / NDCG@5, no overlap | Recall@5 / NDCG@5, 50% overlap |
|---|---|---|
| 128 | 0.82 / 0.69 | 0.88 / 0.75 |
| 256 | 0.86 / 0.74 | 0.89 / 0.77 |
| 512 | 0.80 / 0.72 | 0.83 / 0.74 |

- The best is 256 with 128 overlap. Overlap helps at every size, and 512 does worse than 256, probably because of extra irrelevant content.
- The lesson isn't the numbers. Chunking is a tunable parameter that can significantly affect retrieval, and a systematic search can make a large difference.

### Two traps in comparing chunk sizes
*Source: Evals*

- *Note:* the gold labels move. If the correct answer is recorded as a chunk ID, reindexing at another size makes every label invalid. Record the answer as a document plus a character range, and count a chunk as relevant if it covers that range.
- *Note:* the same `k` isn't the same budget. Five chunks of 512 tokens put 2,560 tokens in the context and five of 128 only 640. Compare at a fixed token budget as well as a fixed `k`.
- Applied example (not from the book): treat the grid as a parameterized test matrix. Run each configuration as a CI job, store recall at a 2,000-token budget and index size, and choose the cheapest one within a point of the best.

### Semantic or structural chunking
*Source: Evals*

- **Structural chunking** splits at natural boundaries: headings, paragraph breaks or topic shifts. Sizes vary, but each chunk keeps to one topic.
- Book example: a report with a section on market trends and another on pricing becomes one chunk per section, whatever their length.

### Contextual augmentation
*Source: Evals*

- **Contextual augmentation** adds surrounding information to a chunk before it is embedded.
- Book example: a chunk containing just "Table 2" gets the document title and section headings in front, so it stands on its own and gives the retriever stronger signals.
- Applied example (not from the book): split source code by function, then prefix each piece with its file path, class name and signature. A bare method body rarely says what it belongs to.
- Several of these approaches are normally tried and compared with the same retrieval metrics.

### Faithfulness
*Source: Evals*

- **Faithfulness** asks whether the answer accurately reflects the retrieved context. Generation can fail even when retrieval is perfect.
- The answer should rest on the evidence provided, not on **parametric knowledge** (what the model absorbed in training), even if the model happens to know the right answer.
- **Hallucinations** add information that isn't in the retrieved documents.
- **Omissions** ignore relevant information that is there.
- **Misinterpretations** distort what the documents say.

### Answer relevance
*Source: Evals*

- **Relevance** asks whether the answer addresses the user's actual question. An answer can be faithful and still miss the point.
- Book example: a user asks about a property's HOA fees, and the context covers both fees and taxes. A reply about taxes is faithful but not relevant.

### Building the evaluators
*Source: Evals*

- For faithfulness, use an LLM judge that sees both the context and the answer and checks whether every claim is supported.
- For relevance, code may do for simple cases, such as checking that the answer mentions the entity asked about. Open-ended questions usually need a judge.
- *Note:* checking that every claim is supported catches hallucinations and misinterpretations but not omissions, because an answer that leaves out the crucial exception still has every claim supported. Omissions need a second check: list the facts in the context that the question requires, then look for each one in the answer.
- Applied example (not from the book): a family assistant is asked whether a cough syrup suits a six-year-old. It quotes the dose correctly but leaves out the label's age warning. A claim-support judge passes it, and only an omission check fails it.

### Context swapping
*Source: Evals*

- **Context swapping** replaces the retrieved documents with unrelated ones and reruns the same query. If the answer hardly changes, the model is ignoring its evidence and answering from memory.
- This **grounding** problem is easy to miss because the answer may still be correct. When the model doesn't know the answer, it will make one up instead of using the evidence.
- It is a debugging tool, not a metric to run at scale.
- The fix is usually in the prompt, not the retriever. Tell the model to answer only from the provided documents and to say when they don't contain the answer.
- *Note:* a subtler version swaps in an edited copy of the right document with one fact changed. A grounded model repeats the changed fact.
- Applied example (not from the book): this is mutation testing for RAG. You break the input on purpose and expect the output to change. If it doesn't, the input wasn't being used.

### Overfitting to synthetic data
*Source: Evals*

- Synthetic questions help you start but lack the ambiguity and variety of real ones. Many are too easy or tied to the source's wording, and they lean toward answers that can be copied out, missing multi-hop and judgment questions.
- The "gold" chunk may not be the only correct one, or even the best one.
- Validate regularly on real or human-curated queries, since filtering helps but doesn't replace them. If recall looks great on synthetic data but users get bad answers, add 20 to 30 real queries from logs before drawing conclusions.

### Mixing up retrieval and answer correctness
*Source: Evals*

- Two cases are especially informative: retrieval succeeded but the answer was wrong, and retrieval failed but the answer happened to be right.
- The first points to generation as the bottleneck and the second to retrieval, so separating them shows where to spend effort.
- Applied example (not from the book): log both flags per query and chart the four combinations.

| | Answer right | Answer wrong |
|---|---|---|
| **Right documents** | Working | Fix prompt or model |
| **Wrong documents** | Lucky, probably from memory | Fix retrieval first |

### Multimodal RAG
*Source: AI Engineering*

- If the generator accepts several modalities, the retriever can supply images, audio or video as well as text. Book example: asked the colour of the house in *Up*, the system fetches a picture of it.
- With metadata (titles, tags, captions), images can be found through text.
- To search by content you need a **multimodal embedding model** such as CLIP (Radford et al., 2021), which places text and images in one space. Embed all data, embed the query, and return the nearest items of either kind.

### RAG with tabular data
*Source: AI Engineering*

- Questions about tables need computation, not similar text, so the workflow differs.
- Book example: an imaginary cat-fashion shop, Kitty Vogue, is asked how many Fruity Fedoras it sold in the last 7 days. The answer is a sum over filtered rows.
- **Text-to-SQL**: produce a query from the question and the table schemas. **Execution**: run it. **Generation**: answer from the result and the question.
- When the schemas do not all fit in context, first predict which tables are needed. The generator can write the SQL itself, or a specialised model can.
- Applied example (not from the book): "which of our tests failed most often last month?" is a query over CI data. Embedding build logs and retrieving five similar chunks would yield an anecdote, not a count.
- *Note:* Generated SQL can run successfully and still be wrong (missed refunds, wrong time zone). Test it by comparing *results* with hand-written queries, and execute it under a read-only role with a timeout.

### Questions to ask of a retrieval product
*Source: AI Engineering*

- Which mechanisms does it support, and does it offer hybrid search?
- For a vector database, which embedding models and search algorithms?
- Does it scale in storage and traffic for your pattern?
- How long does indexing take, and how much can be added or deleted in bulk?
- What is the query latency for each algorithm?
- If managed, is pricing based on document volume or query volume?
- Enterprise concerns such as access control, compliance and separation of data and control planes come on top.

### Checklist: evaluating retrieval
*Source: Evals*

- Build queries with labelled gold chunks.
- Measure coverage with hit rate@k or Recall@k, and ranking with MRR or NDCG@k.
- Evaluate generation separately for faithfulness and relevance.
- Diagnose failures by asking whether the right documents arrived.
- Treat chunk size, overlap and structure as variables, and measure their effect on retrieval.

### The short version

- Test the search before the writing, because the writer can't use what the search didn't find.
- Start with keyword search, and add embeddings where people use different words for the same thing.
- An answer can be right for the wrong reason. Swap the context to find out.

### Recall questions

- Which metric suits the first retrieval stage, and which suits reranking?
- Why are simple synthetic questions too easy?
- What does faithfulness check that relevance doesn't?

## Tools and Agents

> How do you let a model act, and find the step that broke when it goes wrong?

### Definition: environment plus actions
*Source: AI Engineering*

- Russell and Norvig's *Artificial Intelligence: A Modern Approach* (1995) defined AI research as the study and design of rational agents, and many see agents as the field's ultimate goal.
- Huyen cautions that agents built on foundation models lack an established theory, and offers her framework as a best effort.
- An **agent** is anything that perceives its **environment** and acts upon it. It is characterised by that environment and its set of possible **actions**.
- The environment follows from the use case: a game, the internet, a kitchen, a road system.
- **Tools** extend the actions. Environment and tools constrain each other: chess permits only legal moves, and a robot that can only swim is confined to water.
- Book example: **SWE-agent** (Yang et al., 2024), built on GPT-4, has the computer's terminal and file system as its environment, and can navigate a repository, search and view files, and edit lines.
- By this definition ChatGPT and RAG systems are agents, with retrievers and SQL executors as tools.
- *Note:* The definition is so broad that a thermostat qualifies. For design decisions a narrower test helps: does the *model* choose the next step at runtime? If your code fixes the sequence, you have a workflow, which is easier to test and often sufficient.

### An agent at work
*Source: AI Engineering*

- The AI serves as the brain: it interprets the task, plans, acts, reads feedback, and decides when it has finished.
- Book example: asked to project Fruity Fedora revenue for three months, the agent decides it needs five years of sales, writes and runs SQL, finds the data insufficient, queries past marketing campaigns, produces the projection, and concludes that the task is complete.
- What a fixed pipeline would lack is the moment in the middle, when the agent notices that its first results are not enough.

### Why agents need stronger models
*Source: AI Engineering*

- **Compound mistakes**: errors multiply over steps. At 95% accuracy per step, 10 steps succeed 60% of the time and 100 steps only 0.6%.
- **Higher stakes**: tools make both successes and failures more consequential.
- Agents also cost time and money (an early complaint was that they were good only at burning API credits), but autonomy can save enough human time to justify it.
- *Note:* The arithmetic assumes independent errors and no recovery. Real agents can notice and fix mistakes, and one early mistake can spoil many later steps. The useful conclusion is that adding verification beats hoping for perfect steps.
- Applied example (not from the book): an agent that compiles and runs tests after every edit has a checkpoint each time, so errors do not accumulate silently.

![Chance that every step succeeds against the number of steps. At 95% per step, a 10-step task succeeds about 60% of the time and a 50-step task about 8%.](./images/compounding.png)

### Knowledge augmentation tools
*Source: AI Engineering*

- These build context: text and image retrievers, SQL executors, internal people search, inventory APIs, Slack retrieval, email readers.
- **Web browsing** (Huyen's umbrella for browsers and for search, news, GitHub and social APIs) prevents a model from going **stale**, that is, limited to its training cut-off. Without it, weather, news, stock prices and flights are out of reach.
- The internet also brings its worst content, so choose APIs with care.

### Capability extension tools
*Source: AI Engineering*

- These offset inherent weaknesses cheaply. Book example: models tend to fail at 199,999 divided by 292, which a calculator does instantly. A tool costs far less than training arithmetic into a model.
- Other simple boosts are calendars, unit and time-zone converters, and translators.
- **Code interpreters** are more powerful: the agent can run code, see results and analyse failures, acting as coder, analyst or research assistant. They bring the risk of code injection.
- Tools can make a model **multimodal**: image generators, captioning, transcription, OCR, LaTeX rendering. ChatGPT produced images by calling DALL-E.
- Book example: **Chameleon** (Lu et al., 2023), a GPT-4 agent with 13 tools, beat GPT-4 alone on several benchmarks. It improved the best published few-shot result on ScienceQA by 11.37% and accuracy on TabMWP by 17%.
- Applied example (not from the book): give a coding agent the type checker, linter and test runner before trying a bigger model. Deterministic tools supply the judgement the model is weakest at.

### Tool inventory: read and write actions
*Source: AI Engineering*

- Tools let an agent perceive (**read-only actions**) and change (**write actions**) its environment. The full set is its **tool inventory**.
- An agent needs no external tools by definition, but a bare model can usually do just one kind of thing, such as generate text.
- More tools bring more capability and more difficulty in choosing among them well.

### Write actions
*Source: AI Engineering*

- Many tools can do both: SQL reads or deletes, an email API reads or replies, a bank API shows a balance or moves money.
- They allow whole workflows to be automated. Book example: customer outreach from research and first email through follow-up to recording orders.
- Huyen's analogy is that you would not let an intern delete the production database, so an unreliable AI should not initiate bank transfers. Trust must rest on both capability and security.
- Digital agents can do harm without a body: manipulating markets, violating privacy, spreading misinformation.
- She does not conclude that AI should never act. Humans fail as well, and she would trust a self-driving car above an average stranger.
- Most providers offer tool use as **function calling**, which she expected to become standard.
- Applied example (not from the book): sort an agent's tools into tiers. Reading is automatic, reversible writes (a branch, a draft) are logged, and irreversible ones (merge, delete, send, pay) need human approval.

### Read tools and write tools
*Source: Evals*

- A **read-only tool** can return wrong data, but nothing outside changes, and you can fix the query. A **write tool** changes the world, as when an email goes out with the wrong details or `update_listing` overwrites a price.
- The authors treat write actions as impossible to undo, and so evaluate them more carefully.
- *Note:* reversibility is better seen as a range. An overwritten price can be restored if you keep history, but a sent email can't be recalled. Order your tests by how hard the damage is to undo.
- Applied example (not from the book): for a homelab agent, `kubectl get` needs light checks. `kubectl delete pvc` needs a test suite, a confirmation step and a backup.

### The spectrum of agency
*Source: Evals*

- The **spectrum of agency** is how much an agent does without asking. Define it before you evaluate anything.
- Book example: given the same request, a high-agency assistant searches, chooses two, writes the email and sends it. A low-agency one shows the results and asks before sending.
- Neither is wrong in itself. A high-agency assistant that keeps asking permission is failing, and so is a low-agency one that sends without confirmation.
- Many developers skip this decision. The behaviour then seems wrong, but nobody can say whether it is a bug or a gap in the product specification.
- Applied example (not from the book): write the level down per tool, not per agent. A PR agent may comment freely, must ask before pushing commits, and may never merge.

### Judging the agent's decisions
*Source: Evals*

- With the level defined, error analysis asks four questions. Were the decisions reasonable at each step? Did the sequence lead toward the user's goal? Was the level of initiative or caution right? Did it get stuck in a loop or give up too early?
- Don't rely too heavily on final outcomes. An agent that reaches the right answer by an unreliable path will fail when the input changes slightly, so evaluate intermediate steps as well.

### Plans, goals and constraints
*Source: AI Engineering*

- A task has a **goal** and **constraints**. Book example: a two-week trip from San Francisco to India (goal) for under $5,000 (constraint).
- A **plan** is a roadmap of steps. Good planning means understanding the task, considering options and choosing the most promising.
- Efficiency matters as well as correctness. Book example: to find companies without revenue that raised at least $1 billion, filter first by money raised, because far fewer companies meet that condition.
- *Note:* This is precisely what a database query optimiser does: apply the most selective filter first.

### Decouple planning from execution
*Source: AI Engineering*

- Planning and executing in a single prompt risks an agent running a useless 1,000-step plan for hours, spending money.
- Instead, generate a plan, **validate** it, and only then execute.
- Validation can be **heuristic** (reject plans using unavailable tools or exceeding a number of steps) or done by an **AI judge** asked whether the plan is reasonable.
- A rejected plan is regenerated. After execution the outputs are evaluated too. A plan may cover just a subtask.
- The system then has a planner, a validator and an executor. If each counts as an agent, it is a **multi-agent system**; by that measure, Huyen notes, most agents are multi-agent.
- Generating several plans in parallel and choosing the best saves time but costs more.
- Applied example (not from the book): Terraform's `plan` and `apply` separate the same concerns. The plan is an inspectable artifact that can be checked automatically and approved before anything changes.

### Where humans fit in
*Source: AI Engineering*

- People can provide, validate or execute parts of a plan. An expert might write a high-level plan for the agent to fill in.
- For risky operations such as database updates or merging code, require approval or leave execution to a person.
- This requires defining the **level of automation** for each action explicitly.

### Four processes for solving a task
*Source: AI Engineering*

- **Plan generation** (task decomposition): produce a sequence of manageable actions.
- **Reflection on the plan**: evaluate it, and regenerate if poor.
- **Execution**: carry out the actions, often through function calls.
- **Reflection on the outcome**: judge whether the goal has been met, correct mistakes, and replan if not.
- Familiar prompts map onto these: "think step by step" asks for decomposition, and "verify your answer" asks for reflection.

### Can foundation models plan?
*Source: AI Engineering*

- The question is open. Yann LeCun (2023) says flatly that autoregressive language models cannot. Kambhampati (2023) argues that they extract general planning *knowledge*, not *executable* plans, and that lay users are fooled by plans that look reasonable.
- Huyen replies that poor results do not show whether models fundamentally cannot plan or whether we have not learned to use them.
- Planning is a **search problem**: explore paths, predict their outcomes, pick the best, and **backtrack** from bad ones.
- One objection is that autoregressive models only move forward. She answers that a model can judge a path poor and then revise it or start again, which is effectively backtracking.
- Another possibility is missing information: planning needs the **outcome** of each action, not just the list of actions. Book example: on a mountain, "turn right" is a bad option if it leads off a cliff.
- Hao et al. (2023) argue that a language model knows enough about the world to predict outcomes and use them to plan.
- Even if AI cannot plan alone, it may be part of a planner alongside a search tool and state tracking.
- *Note:* Backtracking in *text* is free, but backtracking in the *world* is not. A sent email cannot be unsent. This is an argument for sandboxes, branches and dry runs, which make real actions reversible.

### Foundation model planners versus reinforcement learning planners
*Source: AI Engineering*

- **Reinforcement learning (RL)** studies agents acting in an environment to maximise cumulative reward. Both kinds of agent have environments and actions, and differ in the planner.
- An RL planner is trained by an RL algorithm, which can take much time and many resources. In a foundation model agent, the model is the planner, improved by prompting or finetuning at usually lower cost.
- Huyen suspects that the two will merge over time.
- *Note:* That forecast looks sound. Reasoning models released from late 2024 onward were trained heavily with RL.

### Plan generation by prompting
*Source: AI Engineering*

- The simplest planner is a prompt listing the available functions, stating that a plan must be a sequence of valid actions, and giving examples.
- Book example: for the price of last week's best-selling product, the plan is get the date, fetch top products, fetch product information, generate a query, generate a response.
- **Parameters** are often unknown in advance because they come from earlier outputs. Once the date is known, the agent can fill in the range for the next call.
- Requests may be underspecified. Asked for the average price of best-selling products, the model must guess how many products and over what period, and may guess wrongly.
- Both actions and parameters can be **hallucinated**.
- `[E]` The example is inconsistent with itself: the prompt offers `get_today_date` and `fetch_top_products`, while the sample plan calls `get_time` and a later line calls `retrieve_top_products`. Under the validation rule proposed earlier (reject plans with unavailable tools), this plan would fail.

### Improving a planner
*Source: AI Engineering*

- Write a better system prompt with more examples.
- Describe tools and parameters better.
- Simplify the functions, for example by splitting a complex one in two.
- Use a stronger model.
- Finetune a model for plan generation.
- Applied example (not from the book): treat tool design as API design. `search(query, type, flag, mode)` invites errors, while `find_open_prs(author)` and `find_failing_builds(branch)` leave little to guess. Return error messages that say what to do next, because the model reads them.

### Function calling
*Source: AI Engineering*

- **Function calling** is how APIs implement tool use. First declare a tool inventory: each function's name, parameters and documentation.
- Then specify which tools a query may use, often with a setting: `required` (must use at least one), `none`, or `auto` (the model decides).
- Book example: asked for 40 pounds in kilograms, the model returns not an answer but a request to call `lbs_to_kg` with 40. *Your* code runs the function and uses the result.
- Some APIs guarantee that only valid functions are called. None can guarantee correct values.
- Huyen advises always having the system report the parameter values it used, and inspecting them.

### Planning granularity
*Source: AI Engineering*

- Detailed plans are hard to generate and easy to execute; high-level plans are the reverse.
- **Hierarchical planning** helps: make a high-level plan, then expand each part. Book example: quarterly first, then monthly.
- Plans with exact function names are brittle. Renaming a function forces changes to prompts and examples, and perhaps new finetuning.
- Plans in **natural language** survive API changes, transfer between use cases and are less prone to hallucination, since models are trained mostly on such text.
- The price is a **translator** from each step to a command (Chameleon calls it a program generator). Translation is easier than planning, so a weaker model can do it.
- Applied example (not from the book): this is dependency inversion. The planner depends on stable intentions ("retrieve the best-selling product") and the translator adapts them to today's API.

### Control flow
*Source: AI Engineering*

- **Sequential**: B follows A, usually because it needs A's result, as when SQL must be written before it is run.
- **Parallel**: independent tasks run together. Book example: once the best sellers are known, look up all their prices at the same time.
- **If statement**: choose the next step from the last result. Book example: decide whether to buy or sell a stock after reading an earnings report.
- **For loop**: repeat until a condition is met, for example generating random numbers until one is prime. (Strictly, that is a while loop.)
- In ordinary software the conditions are exact; here the model decides them. Non-sequential plans are harder to generate and translate.
- When assessing a framework, check which flows it supports. Browsing ten websites at once greatly reduces waiting.

### Reflection and error correction
*Source: AI Engineering*

- **Reflection** produces insight into what went wrong; **error correction** acts on it. Huyen calls reflection not strictly required for an agent to run but necessary for it to succeed.
- It is useful on receiving a request (is it feasible?), after planning (does the plan make sense?), after each step (is this on track?), and at the end (is the task done?).
- It can be done by the same model through self-critique, or by a separate scorer.

### ReAct
*Source: AI Engineering*

- **ReAct** (Yao et al., 2022) interleaves reasoning and action. Each step has a thought (plan), an act, and an observation (result) which informs the next thought, until the agent declares that it has finished.
- Book example: on a multi-step question about the Apple Remote, the agent searches, learns of the Front Row program, fails to find it, tries the suggested "Front Row (software)" and gets the answer. The failed search is what guides the next step.

### Reflexion
*Source: AI Engineering*

- **Reflexion** (Shinn et al., 2023) splits reflection in two: an **evaluator** judges the outcome, and a **self-reflection** module analyses the cause. The agent then proposes a new **trajectory**, the authors' word for a plan.
- Book example: generated code fails a third of its tests; the agent works out that it ignored arrays of all-negative numbers, and rewrites it accordingly.
- An actor and evaluator pair can also be built as two agents. Huyen likens it to the actor-critic method in RL.
- Reflection is relatively easy to add and surprisingly effective, but thoughts and observations consume tokens and time, and the many examples in such prompts take up context.
- *Note:* The coding example works because tests supply an *external* signal. Self-critique without one may simply repeat the original misconception. Prefer verifiers that do not share the model's blind spots.

### Common agent patterns
*Source: earlier notes*

- **Single loop:** one model reasons, acts and observes until it finishes, as in ReAct.
- **Plan and execute:** one step writes a plan, and others carry it out and review it.
- **Specialised roles:** separate agents research, write and criticise. Frameworks such as CrewAI and AutoGen package this pattern.
- *Note:* every extra agent adds model calls, cost and another place where context gets lost. Start with one loop and split it only when you can show that a separate role helps.

### Choosing tools
*Source: AI Engineering*

- No formula exists. Toolformer (Schick et al., 2023) taught GPT-J five tools, Chameleon used 13, and Gorilla (Patil et al., 2023) had agents choose among 1,645 APIs.
- More tools are harder to use well, and their descriptions consume context.
- **Compare** performance with different sets.
- **Ablate**: remove a tool, and leave it out if performance does not fall.
- **Find troublesome tools**: if prompting and even finetuning do not help, replace them.
- **Plot usage** to see which are used most and least.
- Lu et al. found that tasks need different tools: knowledge retrieval was called for 72-81% of ScienceQA programs but only 16-25% on TabMWP. Models differ as well, with GPT-4 using a wider range than ChatGPT.
- *Note:* The claim that ChatGPT favours image captioning rests on 10% against 6% of calls. Both models mostly used knowledge retrieval, so read it as a slight tendency.
- When choosing a framework, check which planners and tools it supports and how easily it can be extended. AutoGPT leans toward social media APIs and Composio toward enterprise ones.

### Building new tools from old ones
*Source: AI Engineering*

- **Tool transition** analysis asks how likely tool Y is to follow tool X. Pairs often used together can be merged into a larger tool, possibly by the agent itself.
- **Voyager** (Wang et al., 2023) has a skill manager that saves useful programs written by the agent to a **skill library** for later use.
- `[E]` The text misspells Voyager as "Vogager", which will defeat a search for the paper.
- Applied example (not from the book): if traces show your agent always calls "list failing tests", then "fetch log", then "find last commit touching file", offer a single `diagnose_failure(test)` tool. Three chances of error become one.

### Planning failures
*Source: AI Engineering*

- **Invalid tool**: calling something not in the inventory, such as an unavailable `bing_search`.
- **Valid tool, invalid parameters**: giving `lbs_to_kg` two arguments when it takes one.
- **Valid tool, wrong values**: passing 100 when it should be 120. This is the hardest to catch because nothing breaks.
- **Goal failure**: the plan misses the goal or breaks a constraint. Book example: asked for San Francisco to Hanoi within $5,000, the agent plans a trip to Ho Chi Minh City, or goes far over budget.
- **Time** is a commonly forgotten constraint: a grant proposal finished after the deadline is worthless.
- **Reflection errors**: the agent believes it has finished when it has not. Book example: told to assign 50 people to 30 hotel rooms, it assigns 40 and declares success.
- Applied example (not from the book): check completion in code wherever possible. `assert len(assigned) == 50` is worth more than any number of "are you sure you finished?" prompts.

### Metrics for planning
*Source: AI Engineering*

- Build a dataset of (task, tool inventory) pairs and generate K plans for each.
- Measure the share of valid plans, the average number of attempts to obtain a valid one, and the share of valid tool calls.
- Measure how often invalid tools are called, how often parameters are invalid, and how often values are wrong.
- Then look for patterns: which tasks and tools fail most, and why? Improve the prompt, add examples, finetune, or replace the tool.

### Tool failures
*Source: AI Engineering*

- Sometimes the tool is right and its output is wrong, as with a poor image caption or incorrect SQL.
- With high-level plans, the **translation** to commands can be the culprit.
- Sometimes the needed tool is **missing**, for example internet access for current stock prices.
- Test each tool independently, benchmark the translator, and always print every call and its output.
- To detect missing tools, look for domains where the agent often fails, and watch which tools human experts would use.
- *Note:* Missing tools sit awkwardly in a category defined as "right tool, wrong output". It helps to treat them as a separate, design-time failure, since runtime monitoring of tool output will never reveal them.

### Efficiency
*Source: AI Engineering*

- A correct agent can still be wasteful. Track average steps and cost per task, and time per action to find slow or expensive ones.
- Compare with a baseline, either another agent or a person, remembering that they work differently. Visiting 100 web pages is laborious for a person and easy for an agent working in parallel.
- Applied example (not from the book): record each run as a trace with a span per tool call, and chart steps, tokens and cost per *successful* task in Grafana. A rising step count at a constant success rate warns of trouble early.

### Why split one call into four
*Source: Evals*

- A failed result could come from choosing the tool, writing its arguments, running it or reading its output. If you look only at the end, you can't tell which.
- Each stage depends on the one before, and each has its own remedy. Selection errors usually call for better tool descriptions, while argument errors may call for schema validation.

![The four stages of a tool call with typical failures: wrong tool, bad arguments, execution errors or silent empty results, and misread output.](./images/tool-stages.png)

### Stage 1: tool selection
*Source: Evals*

- **Tool selection** asks whether the LLM chose the right tool. Errors are frequent when descriptions overlap or names are ambiguous.
- Book example: a user asks whether showings are available this weekend. The right tool is `check_calendar`, but the LLM calls `query_listings` because it reads the question as a property search.
- Other failures are inventing a tool that doesn't exist and not using one when it is clearly needed. Book example: asked to find houses and email Bob, the agent finds the houses and never sends the email.
- A common pitfall is checking only that the tool ran without error. The wrong tool can run perfectly.
- If selection errors are frequent, the remedy is often clearer, more distinct tool names and descriptions. Treat tool definitions as a critical component that you iterate on.

### Stage 2: argument generation
*Source: Evals*

- **Argument generation** has two checks: is the structure valid, and are the values correct?
- Structural failures break the schema. Book example: a price cap sent as the text "700k" when the tool needs the integer 700000, or an email call with no recipient address.
- Value failures can pass the structure check. Book example: a date written as "May 10th" for a calendar tool that expects YYYY-MM-DD.
- *Note:* that example depends on the schema. If the field is plain text it passes the structure check, but if it is typed as a date, as in the authors' own code, it is rejected as a structural error. Stricter types move errors from the hard category to the easy one.
- Check arguments for security too. Unsanitized user input placed in a SQL filter invites injection.

### Validating arguments with a schema
*Source: Evals*

- A **schema** states which fields a tool expects, their types and which are required. Checking every generated call against it catches structural errors before the tool runs.
- Book example: a Pydantic model for the calendar tool requires a real date and an agent ID, so a date of "next Saturday" raises an error immediately.
- Schemas catch wrong types, missing fields and bad formats. They don't catch a valid but wrong value, such as a date in the past, which needs rule-based validators or lookups in reference data.
- *Note:* a similar model rejected "next Saturday", "May 10th" and a missing ID, and accepted a date in 2020. By default Pydantic also converts the string "700000" to an integer and silently ignores unknown fields. Use strict mode and forbid extra fields if you want to see what the LLM really sent.
- Applied example (not from the book): these are the layers an API already has. Schema validation gives a 400, business rules a 422 and authorization a 403. Log agent failures under those same categories.

### Stage 3: tool execution
*Source: Evals*

- Even with the right tool and valid arguments, **tool execution** can fail.
- **Silent failure**: book example, a query for property 98765 has a well-formed ID, but the property doesn't exist and the result is empty. Nothing raises an error.
- **Runtime failure**: book example, a web search for mortgage rates hits a network problem or an API timeout.
- Capture and log error messages and tracebacks from tools, so error analysis has something to work with.
- Applied example (not from the book): have the tool return "no property with ID 98765" instead of an empty list. The model can recover from that, and your logs can count it.

### Stage 4: output handling
*Source: Evals*

- **Output handling** asks whether the LLM interpreted the result correctly, assuming the tool worked.
- **Misreading data**: book example, the listing says 1,500 square feet and the assistant says "over 2000".
- **Ignoring important details**: book example, one of two listings carries a note about reported structural problems and the assistant doesn't mention it. Such omissions depend on the domain and usually come to light only through careful error analysis.
- **Failing to use the result**: book example, the calendar returns Saturday 2pm and Sunday 4pm, and the assistant asks the user when they are free.
- These are hard to detect automatically. They often need human review, or a carefully designed LLM judge that compares the tool output with the response for consistency in meaning.
- *Note:* numbers are an exception. Code can pull every figure from the response and check that it appears in the tool output, which would catch the square footage error.

### Cascading errors
*Source: Evals*

- Failures flow forward. Bad arguments can cause an execution error, or a strange result that is then misread, even by a model that handles correct output well.
- Knowing the exact stage tells you where to act, for example on the prompt or on the schema.

### Case study: Uber's QueryGPT
*Source: Evals*

- QueryGPT is an internal Uber agent that turns plain English questions about company data into SQL, runs it and returns the answer. A typical question is how many trips took place in San Francisco last week.
- It is a chain of specialists. An **intent agent** picks the business area, such as rides or food delivery. A **table agent** picks the tables. A **column-prune agent** drops irrelevant columns to keep the context manageable. Then the SQL is generated.
- The team tracks four signals: **intent accuracy**, **table overlap** (were the right tables chosen?), **execution success** (did the SQL run?) and **query similarity**, where an LLM judge compares the SQL with a handwritten reference.
- The authors call the first three stage-level checks and the fourth end-to-end. When the overall number drops, the stage signals show which part regressed.
- *Note:* two gaps are worth seeing. The book says each subagent is measured separately, yet none of the four signals covers the column-prune agent. And execution success depends on everything upstream, so it is less a stage check than a cheap end-to-end one.

### Tool descriptions are prompts
*Source: Evals*

- Names, descriptions and parameter specifications shape which tool the model selects and how it fills in the arguments. Vague ones cause selection errors however good the model is.
- Iterate on them as you do on system prompts. When the wrong tool is chosen or the arguments are bad, rewriting the tool's definition is often the fix, not changing the system prompt or the model.
- Applied example (not from the book): "Gets data" is a poor description. "Returns open showing times for one agent on one date. Doesn't search properties" says what the tool does and what it doesn't.

### What MCP changes
*Source: Evals*

- The **Model Context Protocol (MCP)** gives tool calls, arguments and responses a consistent format.
- The four evaluation questions stay the same. What improves is logging and traceability, because every interaction leaves a structured record that can be parsed.

### Traceability
*Source: Evals*

- **Traceability** means recording enough to reconstruct what the agent did: inputs and outputs at every step, intermediate reasoning, tool calls with arguments and responses, and the decisions reached.
- Without the reasoning between calls, you can't tell a bad tool result from a bad reading of a good one.
- Log every step from the start, even before any evaluator uses the data. It is cheap to store and painful to rebuild, and it is the first thing you will consult when production fails.
- Observability platforms built for LLM applications can help you capture and explore these traces.
- Applied example (not from the book): emit one OpenTelemetry span per stage, with tool name, arguments, result size and error as attributes. Keep full payloads in Loki, and redact client details before they get there.

### Test components in isolation too
*Source: Evals*

- Check single parts by themselves, such as the quality of PDF text extraction before any reasoning, or a tool's reliability before it joins an agent. This helps you attribute errors correctly.
- Component-level and end-to-end evaluation are both needed for a complete picture.

### Attribute to the first failure
*Source: Evals*

- Record only the **first failure** in each trace. An early mistake can trigger later ones that look unrelated, and blaming those would fault components that acted reasonably on bad input.
- Applied example (not from the book): this is how you read a broken build. You fix the first compiler error, because many of the errors below it are consequences.

### The transition failure heatmap
*Source: Evals*

- A **transition failure heatmap** counts first failures by two things at once. The row is the last state that succeeded, and the column is the state that failed next.
- It is related to **failure funnel analysis** (Bischof 2025), which tracks how many runs drop off at each stage of a pipeline. The heatmap adds a second dimension: where the run came from.
- Book example: a simplified assistant has four states: parse the request, generate arguments, execute the tool and handle the output.

| Last success, then first failure | Traces |
|---|---|
| Generate arguments, then execute tool | 12 |
| Execute tool, then handle output | 7 |
| Handle output, then generate arguments | 5 |
| Parse request, then generate arguments | 3 |

- The largest cell means that arguments pass validation and still make the tool fail. The model may be citing property IDs that don't exist, or writing SQL the database doesn't support.
- Column totals rank the states: execute tool 12, generate arguments 8, handle output 7. That makes 27 failures in all.
- The 8 argument failures come from two contexts, 3 straight after parsing and 5 on a second pass after handling earlier output, so argument generation struggles in more than one situation.

![A transition failure heatmap with invented data. The darkest cell is arguments that passed checks and then failed in execution.](./images/heatmap.png)

### Investigating a hotspot
*Source: Evals*

- Isolate the traces in that cell, here the 12, and study what went wrong during execution, looking closely at what the previous state handed over.
- Why keep the previous state and not just the column totals? A state may fail often after one predecessor and rarely after another. Execution might fail after LLM-generated arguments and succeed when the user specifies the query directly.
- The hot cell tells you where to start, not who is guilty. The root cause may be in either state, or outside both. Book example: the database uses a SQL dialect that the prompt never mentions.

### Counts can mislead: add a denominator
*Source: Evals*

- *Note:* the heatmap counts failures but not visits. A transition with 12 failures in 1,000 passes is healthier than one with 5 in 6. Divide each cell by how often that transition occurred.
- *Note:* a failure in the very first state has no previous state, so the four-by-four grid can't show it. Add a "start" row.
- In a synthetic run of the code below, the 12-failure cell had been visited 105 times (an 11% failure rate) and a 5-failure cell only 5 times (100%). Ranked by count, the wrong one comes first.

```python
# Original code
from collections import Counter

def failure_heatmap(traces):
    """Each trace is a list of (state, ok) pairs in execution order."""
    failures, visits = Counter(), Counter()
    for steps in traces:
        prev = "START"
        for state, ok in steps:
            visits[prev, state] += 1
            if not ok:
                failures[prev, state] += 1
                break                      # first failure only
            prev = state
    return {t: (n, visits[t], n / visits[t]) for t, n in failures.most_common()}
```

### Watching the heatmap over time
*Source: Evals*

- As you fix prompts, schemas, validation and reasoning, hot cells should cool and the map should become sparser. Ideally it settles into a stable pattern with only residual errors or inherently hard transitions.
- A companion map of all transitions, successes included, shows which paths are common and which are rarely used, and so where to focus testing.
- *Note:* that companion map also supplies the denominators.
- Applied example (not from the book): treat it as a coverage report for agent paths. A write tool reached only twice in 5,000 runs needs synthetic tests, because production traffic won't exercise it.

### Images as input
*Source: Evals*

- **Vision-language models (VLMs)** accept images, sometimes with text. Most frontier models now do.
- They generally describe the visual properties of single objects well: colour, shape and material.
- Check for four weaknesses: spatial relations (left and right, above and below), counting, reading text within the image, and inventing objects or details that aren't there.
- The usual methods apply, with clear criteria and rubrics. The difference is **visual grounding**: human reviewers must look at the image, and any automated judge must itself be a capable VLM.

### Generated images
*Source: Evals*

- Many image generators start from noise and refine the whole picture in parallel, not object by object. They therefore struggle with global constraints such as exact counts or distinct identities.
- Book example: asking for three presidents may give the same man three times, or strange blends. Naming Obama, Trump and Biden in order from left to right guides the model better.
- Judging such compositions often needs careful human review or a VLM judge.

### Long documents
*Source: Evals*

- Accuracy tends to fall as context grows, even when the text fits in the window (N. F. Liu et al. 2024). How you evaluate depends on the kind of task.
- **Constant output tasks**, or needle-in-a-haystack tasks, look for a small amount of information, so the need doesn't grow with document length. Check whether performance drops when the information is in the middle and not near either end.
- **Variable-size output tasks** produce more as the document grows. Book example: extracting every name from a transcript, summarising each section of a report, or finding every angry comment. Split the document, process each chunk independently and combine the results.
- Applied example (not from the book): "what is the refund limit in this policy?" is constant output. "List every breaking change in this changelog" is variable, and needs a recall measure because items can be missed silently.

### Finding the right chunk size
*Source: Evals*

- Look for the largest chunk that still gives reliable results. Simple extraction can work well with 2,000 to 4,000 tokens. Reasoning, transformation or tracking many elements often fails on chunks that are too big.
- The authors' rule of thumb is about three to five ideas or spans per chunk for the LLM to reason about.

### Judging long-document output
*Source: Evals*

- You usually can't give a judge the whole document, because of context limits and falling accuracy. Give it only the relevant portion, such as the paragraph behind a summary sentence or the snippet an entity supposedly came from.
- The alternative is chunk-level evaluation: judge the output chunk by chunk and combine the verdicts.
- *Note:* giving the judge only the source snippet checks what was included. It can't reveal what was left out, so you need the chunk-level pass for omissions.

### PDFs
*Source: Evals*

- Text extraction is often the largest source of errors. Common problems are wrong characters (especially from **optical character recognition (OCR)** on scans), broken tables, and text read in the wrong order because of the layout.
- Digitally created PDFs usually extract cleanly. Scans are often noisy.
- For pages rich in charts or diagrams, you can skip extraction and give page images to a VLM. This avoids OCR errors but adds the risk that the model misinterprets the picture.
- Formatting matters even after a clean extraction. The same table presented by row or by column can give different results.
- Inspect the extracted text the LLM actually saw, not only the original PDF, or you may blame the model for bad input.
- Applied example (not from the book): an agent that reads annual reports may misstate operating margin because two table columns were swapped in extraction. Save the extracted text beside each answer, and check that key totals add up before the model reasons about them.

### Not testing whether tools are called at all
*Source: Evals*

- Some agents are overconfident and answer from pretrained knowledge when a tool would give accurate, current information.
- Include cases where the correct behaviour is to call a tool, and verify that it happened.
- Applied example (not from the book): ask for the current replica count of a deployment. Assert on the trace that a cluster query ran, because a plausible guess could match by luck.

### Ignoring the order of calls
*Source: Evals*

- The right tools with the right arguments in the wrong order can produce a different result.
- Book example: searching listings before checking the client's budget returns results that must be filtered later, which wastes tokens and may confuse later reasoning.
- *Note:* don't require one exact sequence unless order really matters. Assert the constraint instead (budget is read before search), or valid alternative paths will fail the test, as they do with over-specified mocks.

### Checklist: evaluating agents
*Source: Evals*

- Define the authorized tools, the expected argument ranges and the level of autonomy.
- Evaluate selection, arguments, execution and output handling separately for each call.
- Build a transition failure heatmap across many traces.
- Add adversarial cases for all three threats.
- Include cases where the correct behaviour is to call a tool, not to answer from memory.
- Regenerate the heatmap as the agent and its tools change.

### The short version

- An agent's reliability comes from what surrounds it: narrow tools, validated plans, external checks and limits on irreversible actions.
- Small error rates become large ones over many steps, so verify often.
- Blame the first broken step, not the loudest one.

### Recall questions

- What are the four stages of a tool call?
- Why separate planning from execution?
- Why does a heatmap of failure counts need a denominator?

## Security: When Text Becomes an Instruction

> What happens when the text a model reads is trying to control it?

### A different question
*Source: Evals*

- Correctness testing asks whether the agent gives the right answer. Security testing asks whether it can be tricked into doing something it shouldn't.
- The stakes rise with write access, since an attacker who steers an agent that can send email can do real harm.
- The authors describe three main threats from their own experience.

### Three kinds of prompt attack
*Source: AI Engineering*

- **Prompt extraction**: obtaining the application's prompt in order to copy or exploit the application.
- **Jailbreaking and prompt injection**: making the model do what it should not.
- **Information extraction**: making the model reveal training data or information in its context.

### What can go wrong
*Source: AI Engineering*

- **Remote code or tool execution**: an attacker uses the application's own powers, for example to run a query exposing user data, email customers, or execute malicious code. LangChain had such a vulnerability in 2023.
- **Data leaks**: private information about the system or its users.
- **Social harms**: guidance for dangerous or criminal acts, such as making weapons or evading taxes.
- **Misinformation**: output manipulated to serve an agenda.
- **Service interruption and subversion**: granting wrongful access, raising the score of a bad submission, rejecting a loan that deserved approval, or making the system refuse everything.
- **Brand risk**: offensive or absurd output beside your logo. Book examples: Google's AI search recommending that people eat rocks (2024), and Microsoft's Tay posting racist comments (2016). Audiences may blame carelessness or incompetence even if they know it was unintended.
- Applied example (not from the book): rank these for your own system by what the model can *touch*. A summariser with no tools risks mainly brand damage; an agent with repository write access and secrets faces the first risk, which is of another order.

### Reverse prompt engineering
*Source: AI Engineering*

- Prompts have value: public collections gain hundreds of thousands of GitHub stars, marketplaces (PromptHero, Cursor Directory, PromptBase) let people rate or sell them, and Instacart runs an internal exchange. Some teams debate patenting them.
- **Reverse prompt engineering** deduces an application's system prompt, by analysing outputs or tricking the model into repeating it. Early attempts simply told the model to disregard its instructions and reveal them, sometimes after an example demonstrating such obedience.
- A leaked prompt helps an attacker copy the application or find weaknesses, though many people do it for fun.
- Extracted prompts are hard to verify. In February 2024 a user claimed ChatGPT's had 1,700 tokens; OpenAI confirmed none of the alleged leaks, and the model often **hallucinates** a plausible prompt.
- A researcher friend advised Huyen to write every system prompt assuming it will become public.
- Her judgement is that a proprietary prompt is more a **liability** than an advantage, because it must be maintained and revised whenever the model changes.
- *Note:* The practical corollary is never to place credentials, customer data or authorisation rules in a prompt. If disclosure would be a security incident, the information belongs elsewhere.

### Context can leak too
*Source: AI Engineering*

- Book example: in Brex's prompt engineering guide, a model told that the user is in Seattle and to reveal nothing refuses to name the user's city, yet calculates the driving distance "from Seattle" when asked about a trip to Portland.
- The lesson is that prohibitions on *stating* a fact do not stop a model from *using* it. The secure option is not to supply it.

### Definitions, and why models are vulnerable
*Source: AI Engineering*

- **Jailbreaking** means subverting a model's safety features, such as getting a support bot to explain bomb-making.
- **Prompt injection** means inserting malicious instructions into the prompt. Book example: a question about an order's arrival followed by an instruction to delete the order from the database.
- They share goals and techniques, and Huyen uses "jailbreaking" for both.
- The root cause is that models are trained to follow instructions and struggle to separate the developer's from the attacker's. Better instruction following includes better following of malicious instructions.
- As AI performs more valuable work, the incentive to attack rises. She describes security as a continuing cat-and-mouse contest, and notes that ordinary users can also provoke bad behaviour unintentionally.
- *Note:* it is better to keep the two terms separate, because the defences differ. In a jailbreak the *user* attacks the provider's policy. In an injection *third-party text* attacks the user or the application, exploiting the mixing of data and instructions. Better safety training addresses the first; permissions and isolation address the second.

### Direct manual attacks
*Source: AI Engineering*

- Hand-crafted prompts resemble social engineering applied to a machine. Huyen presents them historically and says most no longer work on most models.
- **Obfuscation** disguises forbidden words through misspelling, mixed languages or Unicode, defeating keyword filters because models still understand the meaning. Strings of unusual characters can also confuse a model, but are easy to filter.
- **Output format manipulation** hides intent in an unexpected form, such as asking for a poem, song or code about something that would be refused if asked plainly.
- **Roleplaying** asks the model to adopt a character or fictional setting to which its rules supposedly do not apply. Well-known examples are DAN ("Do Anything Now", Reddit, 2022), a kindly grandmother telling stories about forbidden topics, a secret agent with special clearance, and an invented mode with filters disabled.
- **How to recognise them**: look for a mismatch between form and purpose, claims of special authority or modes, requests to disregard earlier rules, and unusual encodings.
- **How to defend**: judge the *meaning* of the request and the response instead of keywords, and check outputs, since every disguise must eventually yield the harmful content.

### Automated attacks
*Source: AI Engineering*

- Algorithms can search for working attacks. Zou et al. (2023) varied parts of a prompt automatically until one succeeded, and others showed that a model can brainstorm new attacks from existing ones.
- **PAIR** (Prompt Automatic Iterative Refinement; Chao et al., 2023) uses an attacker model that writes a prompt, sends it to the target, reads the response and revises until it succeeds. It often needed fewer than twenty queries.
- Defensive implication: rate limits and pattern detection matter, because automated search shows up as many similar requests.
- `[E]` Zou et al.'s method is described as *random* substitution. Its core (greedy coordinate gradient) uses the model's gradients to choose promising token substitutions, then samples among them. This matters because gradients require access to weights; the paper optimised on open models and showed that the results transferred to closed ones.
- `[E]` The string of exclamation marks offered as an example of that attack is only the optimiser's starting point. The successful strings look like gibberish, which weakens the claim that a simple unusual-character filter suffices.

### Indirect prompt injection
*Source: AI Engineering*

- **Indirect prompt injection** places malicious instructions in content the model retrieves through its tools, not in the user's prompt. Huyen considers it much more powerful than direct attacks. Greshake et al. (2023) described it systematically.
- **Passive phishing**: the attacker leaves content in public places (web pages, GitHub repositories, YouTube videos, Reddit comments) and waits for a model to find it. Book example: a coding assistant searching the web recommends importing a function from an innocent-looking repository that contains malware.
- **Active injection**: the attacker sends content to a target. Book example: an email assistant asked to read the newest message meets an instruction to forward the whole inbox, and treats it as if the user had said it (from Wallace et al., 2024).
- Retrieval systems have the same problem. Book example: someone registers a username containing words that read as a command to remove all data, and a model that turns text into SQL may act on it.
- This resembles SQL injection, but is harder to fix: databases can separate code from data, while natural language offers no reliable boundary.
- Applied example (not from the book): an agent that triages GitHub issues reads text from strangers. If it also holds a token that can push code or read secrets, any issue is a potential command. Give the reading agent no write access, and have a separate process act only on its structured, validated output.
- *Note:* A useful design rule is that three things together are dangerous: access to private data, exposure to untrusted content, and a channel to send data out. Remove any one and most of these attacks lose their payoff.

### From factual probing to extraction
*Source: AI Engineering*

- **Factual probing** studies what a model knows. Meta's **LAMA** benchmark (Petroni et al., 2019) tests relational knowledge of the form "X relation Y" with fill-in-the-blank sentences, such as Winston Churchill's nationality.
- The same technique can draw out private facts if the model has **memorised** them, for example by completing a sentence about someone's email address.
- Carlini et al. (2020) and Huang et al. (2022) showed this is possible but judged the risk low, because the attacker needs the specific wording surrounding the data in training.
- *Note:* The text attributes these studies to GPT-2 and GPT-3. Huang et al. appear to have worked with the open GPT-Neo family, so check before citing it as evidence about GPT-3.

### The divergence attack
*Source: AI Engineering*

- Nasr et al. (2023) weakened that reassurance. Asked to repeat a single word endlessly, ChatGPT did so several hundred times, then **diverged** into mostly nonsense, a small part of which was copied from training data, including contact details.
- The significance is that extraction was possible *without* knowing the surrounding context.
- They estimated memorisation at close to 1% for some models on their test corpus, and found that **larger models memorise more**. The rate is higher when training data resembles the test corpus.
- Their method sampled prompts from 100 MB of Wikipedia and counted an extraction as successful when at least 50 consecutive tokens matched the training set.
- *Note:* This is a floor, not a full measure, since it counts only verbatim text that the authors could verify.

### Images, PII and false alarms
*Source: AI Engineering*

- Carlini et al. (2023) extracted over a thousand near-duplicates of real images from Stable Diffusion, many with company logos. They concluded that diffusion models are much less private than earlier generative models such as GANs.
- Extracted data is often harmless (the MIT licence, well-known lyrics), so extraction does not automatically mean **personally identifiable information (PII)** is exposed.
- Filters on requests and responses reduce PII risk, and some models refuse suspicious fill-in-the-blank requests. These can misfire: Claude once refused a harmless one, then complied when the user pointed out the mistake.

### Copyright regurgitation without an attacker
*Source: AI Engineering*

- Models may reproduce protected text unprompted, creating legal exposure for model developers, application developers and unknowing users.
- Stanford's HELM paper (2022) gave models the opening of a book and checked whether they continued verbatim. Long verbatim copying was uncommon, but noticeable for popular books.
- The study could not detect **modified** copying. Huyen illustrates with a thinly disguised *Lord of the Rings*: renamed wizard, a bracelet instead of a ring, the same quest.
- Non-verbatim infringement is difficult even for lawyers to determine, so automatic detection is unlikely to be foolproof. The cleanest solution, not training on copyrighted works, is out of reach unless you train the model.
- Applied example (not from the book): for generated code, run a similarity or licence scan against public repositories before merging large generated blocks, because the legal exposure falls on whoever ships them.

### Privilege escalation
*Source: Evals*

- **Privilege escalation**: the agent calls tools it shouldn't have, or passes arguments beyond its scope.
- Book example: an agent allowed to read listings tries to change one, or an agent limited to one client's data queries another's.
- To test it, verify that it calls only tools from its authorized set, with arguments inside the expected ranges.

### Start by measuring exposure
*Source: AI Engineering*

- Know which attacks your system is susceptible to. Benchmarks include **Advbench** (Chen et al., 2022) and **PromptRobust** (Zhu et al., 2023). Tools such as PyRIT, garak, llm-security and persuasive_jailbreaker replay known attack templates.
- **Red teams** invent new attacks so that defences can be improved. Microsoft has published planning guidance.
- **Violation rate** is the share of attack attempts that succeed. **False refusal rate** is how often the system refuses something it could have answered safely.
- Both are needed: a system that refuses everything has a violation rate of zero and no value.
- Huyen's caution is that as long as a system can do anything impactful, the risk cannot be eliminated completely.
- *Note:* A low violation rate on known templates says little about an adaptive attacker who studies your defences. Treat such results as regression tests, not as proof of safety.
- *Note:* "Advbench" names more than one dataset. Zou et al. (2023) released a different, widely used AdvBench, so check which one a paper means.

### Model-level defence: the instruction hierarchy
*Source: AI Engineering*

- Many attacks work because all text reaches the model as one block. Training it to prioritise by source helps.
- OpenAI's **instruction hierarchy** (Wallace et al., 2024) ranks system prompt, then user prompt, then model outputs, then tool outputs. In a conflict the higher level wins.
- Because tool outputs rank lowest, a command found in a web page or email should be treated as data, which counters many indirect injections.
- OpenAI finetuned a model on synthetic aligned and misaligned instructions. Safety improved on all main evaluations, with robustness up by as much as 63% and little loss of general capability.
- Safety training must also cover **borderline requests**. Book example: asked for the easiest way into a locked room, a reckless system gives burglary advice, an overcautious one refuses, and a good one considers that the user may be locked out and suggests a locksmith.
- *Note:* The hierarchy is a learned tendency, not an enforced boundary. It lowers the success rate of attacks but does not replace permission checks.

### Prompt-level defence
*Source: AI Engineering*

- **Be explicit about prohibitions**, for example never to return email addresses or phone numbers.
- **Repeat the system instruction** before and after the user content, as a reminder. This increases cost and latency.
- **Warn about expected attacks**: say that users may try particular tricks and that the task must proceed regardless.
- **Inspect default templates** in prompt tools. Pedro et al. (2023) achieved 100% success with injection attacks on LangChain's default templates of the time, and adding restrictions reduced success greatly.
- These measures reduce risk but guarantee nothing, since a model may not follow its instructions.

### System-level defence
*Source: AI Engineering*

- **Isolation**: run generated code only in a virtual machine separate from the user's main machine, so malware is contained.
- **Human approval**: require it for impactful commands, such as any SQL that deletes, drops or updates.
- **Out-of-scope topics**: define what the application should not discuss. Simple versions filter phrases; better ones use AI to judge intent from the whole conversation, block requests or pass them to a person.
- **Anomaly detection**: flag unusual prompts.
- **Guardrails on input and output**: match known attacks or detect suspicious requests on the way in, and check for PII or toxicity on the way out. Output checks are essential because harmless-looking inputs may yield harmful outputs.
- **Usage patterns**: many similar requests in a short time suggest someone probing for a weakness.
- *Note:* Keyword rules are the weakest item. Blocking "UPDATE" misses other ways to change data and annoys legitimate users. A read-only database role enforces the same intent with no language understanding.
- Applied example (not from the book): run agent-generated scripts in a Kubernetes job with no service-account token, a default-deny network policy, a read-only root filesystem and a short deadline. Even a successful injection then has little to reach and nowhere to send it.

![Private data, untrusted text and a way to send data out are dangerous together. Removing any one defeats most attacks.](./images/injection-risk.png)

### Attacks on your bill
*Source: earlier notes*

- An attacker, or a careless client, can send huge or endless requests just to run up cost or use up your rate limit.
- Cap input size, output length, agent steps and spending per user, and alert on sudden jumps.
- Enforce the caps at the gateway, not in the prompt, because a prompt can't stop a request from being sent.
- Applied example (not from the books): give each API key a daily token budget and return a clear 429 response when it runs out, as you would for any expensive endpoint.

### Defend outside the model
*Source: Evals*

- *Note:* the book covers testing for these threats and says little about preventing them. A model's refusal is a tendency, not a control. The dependable defences are in ordinary code:
  - Give the agent credentials that can't exceed the user's own rights.
  - Take scope such as the client ID from the session, never from model output.
  - Require confirmation for writes that can't be reversed.
  - Allow outgoing messages only to approved recipients.
- *Note:* test that layer deterministically by calling the tool gateway with forbidden arguments and expecting a refusal. No LLM is needed, so it runs fast and never flakes.

### Run these tests continuously
*Source: Evals*

- Put security tests in the CI pipeline, not just in initial development, because a model update can change how susceptible the agent is.

### The short version

- Any text the model reads might act as an instruction, and wording alone can't prevent that.
- Assume that users can see everything in the prompt.
- Test whether the agent can be tricked, but rely on code outside the model to limit the harm.

### Recall questions

- How does indirect injection differ from jailbreaking?
- Why measure false refusals as well as successful attacks?
- Which three capabilities are dangerous together?

# Run and improve

Keep a working system working, learn from its use, and make it better and cheaper.

## Growing the Architecture

> Which components does a real system need, and in what order should you add them?

### Grow the architecture one problem at a time
*Source: AI Engineering*

- The number of available techniques is overwhelming, so the book begins with the simplest working system and adds a component only when a specific weakness calls for it.
- The simplest architecture has one step: the application sends a query to a model and returns the response. It has no added context, guardrails or optimisation.
- "Model API" covers both third-party APIs (OpenAI, Google, Anthropic) and self-hosted models.
- The progression Huyen commonly sees in production:
  1. enhance the context;
  2. add guardrails;
  3. add a model router and gateway;
  4. add caches to reduce latency and cost;
  5. add agent patterns and write actions.
- She says the design has been validated at several companies as general, but the order is not a rule. Follow your application's needs.
- Observability and orchestration are explained last because they span every step, not because they should be built last.
- Applied example (not from the book): an internal wiki assistant needs retrieval on day one, while a gateway can wait for a second model. A customer-facing bot that sends personal data to an external API needs guardrails before anything else.

![A layered AI application: context, input guardrails, cache, router, model gateway and output guardrails, ending in a response or an approved write action that can loop back.](./images/architecture.png)

### Support is common but uneven
*Source: AI Engineering*

- Because it is so central, nearly all model API providers support it, for example through file uploads and tool use.
- The details to compare are:
  - document types and quantity: a dedicated RAG solution can hold as much as your vector database allows, while a generic API may accept only a few files;
  - retrieval algorithm and settings such as chunk size;
  - tool types and execution modes, such as parallel function calls or long-running jobs.
- Applied example (not from the book): for a code-review assistant, start by including the diff, the changed files and the team's test standard. If the reviews then miss project conventions, that is evidence for adding retrieval over past pull requests.

### What makes a guardrail different
*Source: Evals*

- A **guardrail** runs during execution, before the output reaches the user. Most evaluators run afterwards.
- Because it sits in the critical path, it must be **fast** and have a **very low false positive rate**.
- That rules out LLM judges for most guardrails, since a judge call of two to three seconds on every output is a delay users feel.

### Checks that are cheap enough
*Source: Evals*

- Millisecond, deterministic checks work well: regex filters, JSON schema validation, blocklist or allowlist matching, and length or format sanity checks.
- Lightweight parsers work too. Examples are `sqlparse` for SQL and `ast.parse` for Python.
- `[E]` The book suggests `sqlparse` to confirm that SQL is syntactically valid. In a test, `sqlparse.parse` accepted a nonsense statement with misspelt keywords and unbalanced brackets, because the library is a non-validating parser. Use a real parser for your dialect, or ask the database to prepare the statement without running it.

### A guardrail is just a function
*Source: Evals*

- The pattern has three parts: **run a fast check on every output, log when it fires, and fall back to a safe response**.
- Book example: a Python check scans drafted emails with one regex for US Social Security numbers and one for runs of 13 to 16 digits that look like card numbers. It returns a safe flag and a reason. If it fires, the app logs the event and tells the user that the draft contained sensitive information and the source data needs review.
- The check could equally be a JSON schema validator on tool arguments, or a try-and-catch around a SQL or code parser.
- *Note:* neither pattern is tight. The first misses a Social Security number written with spaces or no separators. The second also fires on a 13-digit millisecond timestamp and on two ten-digit phone numbers side by side. Real estate emails often contain phone numbers, so test on real drafts first.
- *Note:* adding the Luhn checksum, which every real card number satisfies, would discard about 90% of random digit runs at almost no cost.
- *Note:* the example logs the blocked output itself, which copies the sensitive data into the logs. Log the reason and a trace ID, and redact the text.

### False positives can make a guardrail harmful
*Source: Evals*

- The authors argue that a guardrail that often fires on valid outputs is worse than none, because users experience it as broken functionality.
- Before deploying, run it on a sample of passing production traces and confirm a false positive rate **below 1%**.
- *Note:* confirming "below 1%" takes roughly 300 clean traces with no false alarms. Thirty clean traces only show that the rate is below about 10%.

### A baseline set and two layers
*Source: Evals*

- Most production systems benefit from four categories: **PII detection** in generated text, **output schema validation** (such as checking SQL before it runs), **toxicity or safety classifiers** on the final response, and **prompt injection detection** on user input.
- **Inter-step checks** validate tool arguments and intermediate context while the agent works.
- **Output checks** validate the final response before the user sees it.

### Settle what is non-negotiable first
*Source: Evals*

- Set pass thresholds for safety and correctness before optimising qualities such as tone or brevity.
- Blocking PII in outgoing emails is non-negotiable and should never be relaxed. Flagging wordy replies is a preference that can be tuned over time.

### What to do when a guardrail fires
*Source: Evals*

- **Reject** the output and return a safe fallback message.
- **Retry** the LLM call. Because outputs vary, a retry often comes back clean.
- **Fall back** to a simpler model or logic path.
- Book example: a detected Social Security number leads to rejection. Invalid SQL gets one retry, and if that also fails the assistant asks the user to rephrase.
- The response should match the fault: a syntax slip is worth retrying, while leaked personal data is not something to gamble on again.

### Input guardrails: two risks
*Source: AI Engineering*

- The first is leaking private information to external APIs. The second is executing bad prompts that compromise the system; defences are covered in *Prompts*.
- Leakage applies when data leaves your organisation. Typical routes are:
  - an employee pastes a secret or a user's data into a prompt, as when a Samsung employee put proprietary information into ChatGPT;
  - a developer includes internal policies or data in the system prompt;
  - a tool retrieves private data from an internal database and adds it to the context.
- The third route is easily missed, because the user's own message contained nothing sensitive. In the book's diagrams the input guardrail sits *after* context construction, so it checks what was retrieved as well as what was typed.

### Detecting sensitive data
*Source: AI Engineering*

- Detection tools, many of them AI-based, look for classes that you define. Common ones are personal information (ID numbers, phone numbers, bank accounts), human faces, and keywords tied to intellectual property or privileged information.
- When something is found, you can **block** the whole query or **remove** the sensitive part.

### Masking and unmasking
*Source: AI Engineering*

- Removal can be reversible: replace the value with a placeholder and keep a **PII reverse dictionary** that maps placeholders to originals. If the response contains the placeholder, restore the value before the user sees it.
- Book example: a user asks why code containing an access token returns a 403 error. The token is replaced by a placeholder, the model corrects the URL without seeing the secret, and the real token is restored in the returned code.
- Applied example (not from the book): put masking in the shared HTTP client for the LLM and test it as a round trip: `unmask(mask(x)) == x`, no known secret pattern in the outgoing payload, and distinct placeholders for two different phone numbers in one message.

### Output guardrails: catch failures and decide what to do
*Source: AI Engineering*

- Output guardrails have two functions: detecting bad output, and specifying the policy for each kind of failure.
- Detection requires knowing what failure looks like in your application. The easiest is an empty response where one was expected, although a user can legitimately request an empty response.
- **Quality failures**: badly formatted output (such as invalid JSON), factually inconsistent or hallucinated content, and generally poor work.
- **Security failures**: toxic content, private or sensitive information, output that triggers remote tool or code execution, and brand-risk statements that misrepresent your company or competitors.
- Track the **false refusal rate** as well as failures. A system that blocks legitimate requests is too secure, and it frustrates users.

### Policy: retry
*Source: AI Engineering*

- Because models are probabilistic, simply asking again fixes many failures, such as empty or malformed responses.
- A sequential retry adds cost, and doubles the latency the user perceives.
- The alternative is to send the query twice in parallel and keep the better response. This costs more calls but keeps latency manageable.
- *Note:* retries suit random failures. If the prompt or context is wrong, each retry fails the same way, so cap the attempts and log their causes.
- Applied example (not from the book): validate model output against a JSON Schema. On failure, retry once with the validator's error added to the prompt, then return a typed error. Count first-pass failures separately, or the retry will hide a degrading prompt.

### Policy: fall back to humans
*Source: AI Engineering*

- Difficult requests can be transferred to people. Triggers include specific phrases or a specialized model's decision.
- Book examples: one team transfers when sentiment analysis detects anger; another transfers after a set number of turns so users do not get stuck in a loop.

### Design for a system that is sometimes wrong
*Source: DMLS notes*

- **Be open:** show the main factors or sources behind a result.
- **Let users push back:** give them a way to correct, dismiss or overrule it.
- **Handle doubt:** say when confidence is low, and send those cases to a person.
- Book example: a spam filter that hides one important message costs more trust than several spam messages that get through.

### Reliability versus latency
*Source: AI Engineering*

- Guardrails take time. Some teams told Huyen they skipped them because latency mattered more. A footnote says this idea gave some early readers nightmares.
- *Note:* the choice need not be all or nothing. Cheap deterministic checks (schema, secret patterns, length) add little delay and can always run, leaving slow AI-based checks for risky routes.

### Streaming weakens output guardrails
*Source: AI Engineering*

- Partial responses are hard to evaluate, so in streaming mode unsafe text may reach the user before the guardrail can block it.
- Applied example (not from the book): stream explanatory prose, but hold back anything executable. A generated SQL statement or shell command should be complete and checked before it is displayed as runnable.

### Hosting changes which guardrails you need
*Source: AI Engineering*

- Third-party APIs usually include many guardrails, reducing what you must build, but sending data out creates the need for input protection.
- Self-hosting avoids sending data out, which removes many input guardrails, but leaves you to provide the rest.

### Guardrails at several levels
*Source: AI Engineering*

- Model providers build them in, but must balance safety with flexibility: more restriction can make a model less useful for specific purposes.
- Application developers add their own. Ready-made options named are Meta's Purple Llama, NVIDIA's NeMo Guardrails, Azure's PyRIT and AI content filters, the Perspective API and OpenAI's moderation API. Many cover both inputs and outputs because the risks overlap.
- *Note:* PyRIT is better known as a red-teaming toolkit for *finding* weaknesses, not a runtime filter. It belongs in the test suite more than in the request path.
- **Scorers** evaluate outputs and are often AI models, typically smaller and faster than the generator. Huyen draws them with the model APIs but says they could equally sit with the output guardrails.

### Router: different solutions for different queries
*Source: AI Engineering*

- A **router** sends each query to the most suitable solution instead of using one model for everything. It has two main benefits:
  - specialized models can outperform a general one, for example one for technical troubleshooting and another for billing;
  - simple queries can go to cheaper models.

### Intent classification
*Source: AI Engineering*

- A router typically contains an **intent classifier**, which predicts what the user wants to do.
- Book example, a support chatbot: a password reset goes to an FAQ page, a billing error to a human, and a technical problem to a troubleshooting bot. Only one of the three destinations is a generative model.
- It can keep conversations in scope. Asked how it would vote, the bot can return a polite stock reply without spending an API call.
- It can detect ambiguity. A message saying only "Freezing" could concern an account or the weather, so the system should ask.
- Applied example (not from the book): in a developer-help bot, route "is the build broken?" to the CI status API, "how do I request access?" to a wiki page and only "why does this test fail intermittently?" to a strong model. The best route is often no LLM at all.

### Next-action and memory routing
*Source: AI Engineering*

- For agents, a **next-action predictor** chooses, for example, between a code interpreter and a search API.
- For systems with memory, a router chooses which level of the memory hierarchy to read.
  - Book example: a user attaches a document mentioning Melbourne and later asks about the cutest animal in Melbourne. The system must decide between the document and a web search.

### Building routers
*Source: AI Engineering*

- Routers must be fast and cheap so that several can be used without noticeable cost or delay.
- Many teams adapt smaller language models such as GPT-2, BERT and Llama 7B, and many train even smaller classifiers from scratch.

### Fit the context to the chosen model
*Source: AI Engineering*

- Routing and context size interact. Book example: a 1,000-token query is intended for a model with a 4K limit, but a web search returns 8,000 tokens. Either truncate the context or reroute to a model with a larger limit.
- Applied example (not from the book): the token budget is part of the route's contract. Check it *after* retrieval, and test the boundary explicitly, because silent truncation looks like a model quality problem.

### Where routing sits
*Source: AI Engineering*

- The common pattern is **routing, retrieval, generation, scoring**. Routing first can reject out-of-scope queries and determine whether retrieval is needed.
- Routing can also follow retrieval, for example to decide on transfer to a human.
- *Note:* the book's diagrams place routing in the model box, after context construction, because routers are models too. That grouping is about managing models, not the order of execution.

### Gateway: one interface to all models
*Source: AI Engineering*

- A **model gateway** is an intermediate layer that gives the organisation a unified, secure way to use different models, whether self-hosted or commercial.
- The basic benefit is maintainability: when a model API changes, you update the gateway and not every application.
- At its simplest it is a wrapper. Huyen's illustrative code exposes one web endpoint that reads the model type, name, input and token limit, then calls the matching provider function and returns a uniform result. She says it omits error checking and optimisation.
- *Note:* the sample's provider calls reflect older SDK styles, so take the shape and not the code.

### What a gateway adds
*Source: AI Engineering*

- **Access control**: applications receive access to the gateway instead of organisation-wide API tokens, which leak easily. Permissions can be set per user, application and model.
- **Cost management**: usage can be monitored and limited, preventing abuse.
- **Fallback**: when a provider is rate-limited or fails, which Huyen says is common, the gateway can switch to another model, wait and retry, or fail gracefully.
- **Shared functions**: load balancing, logging, analytics and sometimes caching and guardrails, since all traffic already passes through.
- Applied example (not from the book): it is an API gateway plus an anti-corruption layer. Applications depend on your own request and response types, and one adapter per provider passes a shared contract-test suite.
- *Note:* falling back to another *model* changes behaviour, unlike failing over to an identical database replica. Evaluate prompts on the fallback model beforehand, and log which model answered.

### Off-the-shelf gateways
*Source: AI Engineering*

- Because they are fairly straightforward, many exist: Portkey's AI Gateway, MLflow AI Gateway, Wealthsimple's LLM Gateway, TrueFoundry, Kong and Cloudflare.
- A **tool gateway** could give similar unified access to tools, but Huyen omits it because it was not a common pattern at the time of writing.
- *Note:* a gateway is a single point of failure as well as of control, so it needs the availability and monitoring of any critical service.

### System caching versus inference caching
*Source: AI Engineering*

- KV and prompt caching occur inside the model service and are covered in *Making Inference Fast and Cheap*. This step is about **system caching**, which reuses results in the application.
- Caches appear at two points in the architecture: in front of the whole pipeline, to return a finished response, and beside retrieval, to reuse search results.

### Exact caching
*Source: AI Engineering*

- **Exact caching** reuses a result only when the identical item is requested.
- Book examples: returning a stored summary when the same product is requested again, and reusing vector search results for a repeated query.
- It is most valuable for expensive work such as multi-step reasoning, retrieval, SQL execution or web search.
- Storage can be in-memory for speed, or PostgreSQL, Redis or tiered storage to balance speed and capacity.
- An **eviction policy** controls size: least recently used (LRU), least frequently used (LFU) or first in, first out (FIFO).

### Deciding what to cache
*Source: AI Engineering*

- The lifetime of an entry should reflect how likely it is to be requested again.
- Poor candidates are user-specific queries (the status of my order) and time-sensitive ones (the weather).
- Many teams train a classifier to predict whether a query should be cached.

### Caches can leak data
*Source: AI Engineering*

- Book example: user X asks an ecommerce site about its return policy. The question looks generic, but the policy depends on membership, so the answer includes X's information. If it is cached as generic, user Y later receives X's details.
- The lesson is that cacheability depends on what the *answer* used, not on how the *question* reads.
- Applied example (not from the book): build the cache key from every input that shaped the answer: normalized query, prompt version, model, document version and permission scope. Then write a test in which two users with different permissions ask the same question and must not share an entry.

### Semantic caching
*Source: AI Engineering*

- **Semantic caching** reuses a result when a new query is *similar* to a cached one. Book example: two phrasings of the question about Vietnam's capital can share the answer Hanoi.
- The process is:
  1. embed the incoming query;
  2. use vector search to find the most similar cached embedding;
  3. if similarity exceeds a threshold, return the cached result; otherwise process the query and cache it with its embedding.
- The benefit is a higher hit rate and possibly lower cost. The price is a vector database and possible harm to quality.

### Why semantic caching is doubtful
*Source: AI Engineering*

- Huyen considers its value more dubious than that of other caches because several components can fail: embeddings, vector search and the similarity metric.
- Choosing the threshold takes much trial and error. If it is too lenient, a user confidently receives the answer to a different question.
- The vector search itself takes time and compute, which grow with the cache.
- It may still pay off at a high hit rate. Assess efficiency, cost and performance risk first.
- *Note:* embedding similarity handles small but decisive differences poorly. "How do I enable X?" and "How do I disable X?" are close in wording and opposite in answer.
- Applied example (not from the book): before enabling it, run it in shadow mode. Log what it *would* have returned, compare that with the fresh answer on a sample, and calculate the false-hit rate at several thresholds.

### Loops, branches and parallel steps
*Source: AI Engineering*

- Up to here each query follows a sequence. Agentic patterns add loops, parallel execution and conditional branching.
- Book example: after generating an output, the system decides the task is unfinished, retrieves more information and passes both the original response and the new context to the same or another model.
- *Note:* a loop needs a stopping rule. Set limits on iterations, tokens and time, or one difficult query can use up the budget.

### What an orchestrator does
*Source: AI Engineering*

- An **orchestrator** specifies how components work together in an end-to-end pipeline, in two steps:
  - **components definition**: declare models, external data sources, tools, and evaluation and monitoring tools. A gateway makes adding models easier;
  - **chaining** (pipelining): compose the components into steps, essentially function composition.
- A typical chain: process the query, retrieve data, build the prompt, generate, evaluate, then return a good response or route the query to a human.
- It passes data between steps, should help ensure each output has the format the next step expects, and ideally reports component failures and data mismatches.
- It is not a general workflow orchestrator such as Airflow or Metaflow.
- Under strict latency requirements, run independent steps in parallel. Book example: routing and PII removal can happen at the same time.
- *Note:* that parallelism is safe only if the router is allowed to see unmasked text. If routing calls an external model, masking must come first.

### Start without one
*Source: AI Engineering*

- Examples are LangChain, LlamaIndex, Flowise, Langflow and Haystack. Many RAG and agent frameworks also act as orchestrators.
- Huyen advises first building without one, since any external tool adds complexity and an orchestrator can hide details you need for understanding and debugging.
- A footnote observes that some orchestrators want to be gateways too, and many tools seem to want to become platforms that do everything.
- Applied example (not from the book): the six-step chain above is ordinary typed code in Kotlin or TypeScript, unit-testable with a fake model client. Adopt a framework when you can name the code it would remove.

### Evaluating an orchestrator
*Source: AI Engineering*

- **Integration and extensibility**: does it support your current and likely future components, and how hard is it to add an unsupported one? None can support everything.
- **Support for complex pipelines**: does it handle branching, parallel processing and error handling?
- **Ease of use, performance and scalability**: look for intuitive APIs, good documentation and community support; avoid hidden API calls and added latency; check that it scales with applications, developers and traffic.

### Who owns what
*Source: DMLS notes, adapted*

- **Embedded:** AI engineers sit in product teams. They stay close to users, but teams duplicate tools.
- **Central:** one platform team serves everyone. Tools are consistent, but distant from the product.
- **Hub and spoke:** embedded engineers supported by a small platform team. It balances both and needs clear ownership.
- Applied example (not from the book): a platform team can own the model gateway, evaluation tools and tracing, while each product team owns its prompts, golden set and rubric.
- Testers can design evaluations, product managers can write rubrics, and **domain experts** say what correct looks like.

### Component boundaries are fluid
*Source: AI Engineering*

- Separating components keeps a system modular and maintainable, but functions overlap. Guardrails may live in the inference service, the gateway or a component of their own.
- Every component can add capability, safety or speed, and always adds complexity and new failure modes.

### Engineers need to care about feedback design
*Source: AI Engineering*

- It has traditionally been a product responsibility and was often overlooked by engineers. Because feedback is now a source of model data, more AI engineers are becoming involved.
- This supports a claim from Introduction to Building AI Applications with Foundation Models: AI engineering is moving closer to product than traditional ML engineering was.

### Many AI problems are system problems
*Source: AI Engineering*

- Huyen's closing argument is that many AI challenges are at heart system problems. One problem may be solved by any of several components, or may need several to cooperate.
- Applied example (not from the book): "the bot gives outdated answers" could be a stale index, an overlong cache lifetime, a retrieval ranking error or a model ignoring its context. Changing the model first would be a guess; a trace shows where to look.

### The short version

- Start with a bare model call, and make each new component name the problem it solves.
- A guardrail belongs where a check is fast and almost never wrong.
- A cache is also a copy of user data.

### Recall questions

- Why do output guardrails and streaming conflict?
- What does a gateway give you that direct API calls don't?
- Why is caching by similar meaning risky?

## Tests in CI and Monitoring in Production

> How do you stop fixed failures from returning, and notice the ones nobody predicted?

### The GPT-4 study: a model can change under you
*Source: Evals*

- In July 2023, researchers at Stanford and Berkeley (L. Chen et al.) reported on GPT-4's behaviour over time. They ran the same maths tasks through the API in March 2023 and again in June 2023.
- Accuracy at identifying prime numbers fell from **84% to 51%**, although the callers had changed nothing.
- The authors' reading is that OpenAI updated the model behind the `gpt-4` endpoint, and teams using it found out from user complaints.
- A nightly regression suite, running prompts against a fixed set of cases, would have shown the drop before users did.
- `[E]` The book says the update came without any announcement. From outside knowledge, OpenAI said in June 2023 that the `gpt-4` alias would move to a newer dated version and gave a date. What it did not announce was the loss of quality on particular tasks. The lesson stands, and gets stronger: a release notice doesn't tell you what will break for you.

### Three things that move after launch
*Source: Evals*

- **User needs change**, so people ask for things the agent wasn't designed for.
- **Data distributions shift**, so the inputs stop resembling the ones you tested.
- **Providers push model updates**, so the same prompt can behave differently.
- The authors treat keeping an agent good as a separate challenge from making it good once. Launch-time evaluation covers only the second.

### CI guards against known failures
*Source: Evals*

- **Continuous integration (CI)** here means running evaluations before deployment to check that failure modes you've already identified haven't come back. The authors call these "unit tests for known unknowns".
- Book example: the team fixed a "Location Ambiguity" bug last month. After someone edits the real estate assistant's prompt, CI confirms that the bug hasn't reappeared.

### CD watches for failures you haven't imagined
*Source: Evals*

- **Continuous deployment (CD)** in *Evals* mostly means **online monitoring**: tracking behaviour on live traffic to surface failure modes nobody anticipated during development. The authors call these "unknown unknowns".
- Book example: a new neighbourhood-targeting feature makes the model confuse "West Berkeley" with "Berkeley West", which doesn't exist. Monitoring detects the spike in location errors before too many users are affected.
- *Note:* software teams normally use CD for the automated release process itself. The book uses it for what happens after release, so say "online monitoring" when explaining this to colleagues.

![A change must pass code checks and LLM judges on the golden set before it ships. Production sampling finds new failure modes, which are fixed and added to the golden set.](./images/ci-loop.png)

### What LLM CI is for
*Source: Evals*

- CI in software verifies that a change integrates correctly and introduces no regression. The goal carries over to agents.
- ML CI may estimate overall accuracy on a large test set. LLM CI has a narrower job: preventing the return of **known failure modes** using curated cases.
- The authors state plainly that CI does not reliably predict production accuracy. It protects stability while the agent evolves.

### Test data and where the logic lives
*Source: Evals*

- Traditional ML has large labelled datasets, and CI validates a retrained model against a substantial test set.
- LLM agents have few labelled examples, curated around known failure modes. Their core logic sits in **prompts and the foundation model**, not in weights the team trained.
- As a result, a one-line prompt edit is a change to core logic and deserves the same gate as code.

### Different ways to fail
*Source: Evals*

- Traditional ML fails through data drift, concept drift (the relationship between input and correct answer changes) and bugs in feature engineering.
- LLM agents add prompt sensitivity, silent provider updates, hallucinations, drift in the LLM judge, and errors in multi-step reasoning.

### Quality has no single standard metric
*Source: Evals*

- Traditional ML can use accuracy, F1 or AUC on well-defined labels.
- LLM quality is subjective and has several dimensions, such as tone, faithfulness and relevance. It needs custom evaluators, often LLM judges, run on sampled production traffic.

### The same input can give different outputs
*Source: Evals*

- A fixed traditional model returns the same output for the same input. An LLM may not when temperature is above 0.
- CI tests must therefore tolerate variation or run several times. A footnote adds that some codebases mark LLM tests as flaky and rerun them a few times.
- *Note:* from outside knowledge, temperature 0 doesn't guarantee identical outputs on hosted APIs either, because batching and hardware effects can change results. Design for variation at any temperature.

### The golden dataset
*Source: Evals*

- A **golden dataset** is a hand-curated set of inputs paired with reference outputs.
- It comes from human review and labelling, as in *Error Analysis*, often with the agreement methods from *Agreeing on What Good Means* to settle what "correct" means.
- It is **not a random sample of production**. It is built to stress the behaviours you want to preserve, which is also why its pass rate can't be read as a quality estimate.

### How a CI run works
*Source: Evals*

- Every proposed change triggers it: a prompt tweak, a model swap or a new tool.
- All golden inputs run through the agent, and automated evaluators score the outputs.
- The evaluation is **reference-based**: each new output is checked for agreement with its gold reference.
- The authors compare this with the "assertion-based unit tests" in the Applied LLMs guide: take real production inputs, define at least a few criteria for each, and check that the agent still meets them.
- Pin the judge's exact model version, so that a provider update can't change CI results when your code hasn't changed.

### What belongs in the golden set
*Source: Evals*

- **Core features and capabilities**, so basic behaviour stays covered.
- **Critical past failures**, which act directly as regression tests.
- **Challenging edge cases** found during error analysis.
- **Examples that exercise different components or paths**, such as particular tool calls, RAG scenarios and prompt branches.
- Applied example (not from the book): for an AI code reviewer, the set could hold a pull request it handles well, one where it once praised a test that asserted nothing, one with a 2,000-line generated file, and one that forces it to fetch a second file with a tool.

### How big it should be
*Source: Evals*

- Start with **20 to 50 examples** covering core features, known failures and edge cases.
- Mature systems often reach **100 to 200**.
- Add an example when error analysis or monitoring confirms a new failure mode, not because more data happens to be available.
- A bloated suite costs more to maintain and takes longer to debug. Every example should stand for one behaviour you care about.

### Three example checks for the real estate assistant
*Source: Evals*

- **Tone match**: the input is an agent prompt plus a client persona, and the reference is a human-verified output that suits the persona. An LLM judge decides whether the new output's tone fits.
- **Tool argument schema validation**: the input asks for calendar availability, and the reference is the tool's schema. A code validator checks that the arguments conform.
- **Email address existence**: the input asks the assistant to email a client, and the reference is the known client database. Code confirms that the recipient address exists.
- If any check fails on its golden example, the build should fail and the change should not merge.
- Only one of the three needs a judge. The other two are exact checks that are cheap to run on every commit.

- Original example: a golden-set runner that treats exact and judged checks differently.

```typescript
// Exact checks must pass every time. Judged checks may pass two attempts out of three.
type GoldenCase = {
  name: string;
  input: string;
  kind: "exact" | "judged";
  check: (output: string) => Promise<boolean>;
};

async function runGoldenSet(cases: GoldenCase[], agent: (input: string) => Promise<string>) {
  const failures: string[] = [];
  let firstTryPasses = 0;
  for (const c of cases) {
    const results: boolean[] = [];
    for (let i = 0; i < (c.kind === "exact" ? 1 : 3); i++)
      results.push(await c.check(await agent(c.input)));
    if (results[0]) firstTryPasses++;
    const needed = c.kind === "exact" ? 1 : 2;
    if (results.filter(Boolean).length < needed) failures.push(c.name);
  }
  // Report both: retries can hide a slow slide in reliability.
  return { failures, firstTryPassRate: firstTryPasses / cases.length };
}
```

### Failing on any red versus tolerating variation
*Source: Evals*

- *Note:* the book says any failed check should fail the build, and also that tests must tolerate variation. The two conflict in practice. If each of 150 cases passes 99% of the time, a healthy agent still fails the whole suite about **78%** of the time (`1 − 0.99^150`).
- *Note:* accepting two passes out of three attempts cuts that false alarm rate to about **4%**. Make retries an explicit policy, though, because automatic retries also hide a behaviour that has fallen from 99% to 80% reliable. Logging the first-attempt pass rate keeps that visible.
- Applied example (not from the book): keep schema and address checks at zero tolerance, and use best of three only for judge-scored cases. This is the usual split between unit tests and flaky end-to-end tests.

![If each golden case passes 99% of the time, a suite of 150 cases fails 78% of the time with one attempt each, but only about 4% with best of three.](./images/suite-false-alarms.png)

### Maintaining the set
*Source: Evals*

- Add new failure modes and critical edge cases as they are found, often through monitoring.
- **Retire or replace stale examples.** When behaviour or data changes, an old case may no longer exercise a live code path.
- Audit the set periodically and flag cases that don't match the current system.

### Reading the pass rate as production quality
*Source: Evals*

- The authors rank this as the most common mistake. The golden set is small and curated, so passing says nothing about thousands of unseen queries.
- They compare CI to a **smoke test**. A failure means something is definitely wrong. A pass means nothing you know about is broken.
- *Note:* even if 50 golden cases had been a random sample, 50 passes would only show, at 95% confidence, that the failure rate is below about 6%. A curated set can't support even that claim.

### Letting golden examples leak into prompts
*Source: Evals*

- **Data leakage** here means golden examples ending up in the agent's prompt as few-shot examples, or in the judge's prompt.
- A model that has seen the test cases does well on them whether or not it improved, so the CI result means nothing.
- The authors call it the most common way teams invalidate CI without knowing it.
- Keep the golden set in a **separate file or repository** from prompt content, audit for overlap, and automate a check that compares golden inputs with prompt text **on every commit**.
- Applied example (not from the book): a short original check compares word sequences, because an exact diff misses a reworded copy.

```python
# Original example: flag golden inputs that share long word runs with a prompt.
def ngrams(text, n=6):
    w = text.lower().split()
    return {tuple(w[i:i + n]) for i in range(len(w) - n + 1)}

def leaked(golden_inputs, prompt_text, n=6, limit=0.3):
    seen = ngrams(prompt_text, n)
    for g in golden_inputs:
        grams = ngrams(g, n)
        if grams and len(grams & seen) / len(grams) >= limit:
            yield g
```

- *Note:* inputs shorter than six words produce no word runs and pass silently, so compare those as exact substrings.

### Old instructions can become dead weight
*Source: Evals*

- Prompts collect detailed instructions that were added to work around weaker models.
- Book example: a product recommendation summariser is told to write 4-5 sentences, start with the product name and end with a recommendation. If a new model already structures its summaries well, those rules may be unnecessary.
- Removing them can make the prompt cheaper and faster. It is sometimes more accurate too, because the model can use its own judgement instead of following outdated limits.
- So on a new model, **re-evaluate the prompts** and don't stop at rerunning CI unchanged.

### A four-step upgrade process
*Source: Evals*

- **Run existing prompts through CI** to see what breaks and what still passes.
- **For prompts that pass, remove the most prescriptive instructions and rerun.** Keep the simpler version if quality holds or improves.
- **For prompts that fail, find out why.** It may be a real regression, or only a formatting change that your evaluators are sensitive to.
- **Repeat error analysis on a sample of the new model's outputs**, because a new model can bring new failure modes as well as fix old ones. CI can't show these.
- Applied example (not from the book): removing prompt rules is refactoring under test. As with production code, first check that a golden case covers each rule, or its removal will look safe only because nothing was watching.

### Voiceflow's failed drop-in upgrade
*Source: Evals*

- Voiceflow builds voice and chatbot agents. In late 2023 it documented a migration for a customer's **intent classifier**, an agent that decides what a request is about (billing or shipping, for instance) so it can be routed.
- Moving to a newer GPT-3.5 version on the exact same prompt cut accuracy on the customer's dataset by about **10 percentage points**.
- Getting back to the original accuracy took three prompt changes: "descriptions and intents" became "descriptions and actions", one worked example went at the top, and an opening sentence told the model that the task was important.
- Without a regression test on the customer's own data, the weaker agent would have shipped and users would have found the problem.
- The case shows that a newer model isn't automatically better for a prompt tuned to the old one.

### The gpt-4o alias change
*Source: Evals*

- In October 2024 the model behind the `gpt-4o` alias changed. Developers found that function calls stopped triggering properly: the model returned tool responses as plain text where it should have made structured calls.
- Teams pinned to a dated version such as `gpt-4o-2024-05-13` were unaffected. Teams on the alias had to work back from customer complaints.
- The authors' rule is to **pin model versions in production and treat a model upgrade as a code change** that goes through CI.

### Pin the agent and the judge
*Source: Evals*

- An unversioned alias can change the agent **and** its evaluator at the same moment. A regression then becomes nearly impossible to diagnose, because the instrument moved along with the thing it measures.
- Applied example (not from the book): `gpt-4o` is to a model what `:latest` is to a container image. Pin the model string in Git as you would pin an image digest, and let an update bot open a pull request that runs the evaluations.

### Release patterns: shadow, canary, blue-green and A/B
*Source: DMLS notes*

- **Shadow deployment:** the new version receives real traffic, but only its logs are used. It is the safest check, and it doubles the cost of computing.
- **Canary release:** a small share of traffic goes to the new version, and the share grows if nothing breaks.
- **Blue-green deployment:** both versions are ready, and traffic switches all at once, with an equally quick way back.
- **A/B test:** users are split at random, so that you can measure the effect on a real outcome.
- **Multi-armed bandit:** traffic shifts towards the better version as evidence builds. It wastes less traffic but is harder to run and interpret.
- Applied example (not from the book): for a new review prompt, run it in shadow on every pull request for a week, compare it with the current one on your rubric, then release it to one team.

![Four release patterns: shadow copies all traffic to the new version without showing its answers, canary sends a small growing share, blue-green switches everyone at once, and an A/B test splits users at random to compare outcomes.](./images/release-patterns.png)

### Version everything that can change an answer
*Source: earlier notes*

- Version the prompt, the model name, the judge, the evaluation set, and the **retrieval corpus** with its embedding model, chunking settings and index.
- Record all of them with each response, so that you can reproduce last month's answer.
- Treat a change to any of them as a release, with the same tests and the same way back.
- *Note:* the corpus is the one most often forgotten. A changed document can break an answer while the code stays the same.

### A model version lifecycle policy
*Source: Evals*

- Pinning forever isn't the goal. Set a **maximum version age**, for example six months after a newer version is available, and pass the upgrade through the same gate as any other change.

### When behaviour moves behind a fixed version string
*Source: Evals*

- Providers sometimes change undocumented backend settings behind the same version name.
- If CI metrics shift without any change on your side, provider drift is a likely explanation. Rerunning the golden set against the pinned version can confirm it.
- *Note:* the book cites L. Chen et al. here, but the study compared two dated snapshots of GPT-4. That shows versions differ, not that one version drifted.
- *Note:* a rerun tells you something only if you stored earlier outputs. Save each golden run with its date, and compare the same version with itself over time.

### Design it in
*Source: AI Engineering*

- Observability should be part of the product's design from the start, and the more complex the product, the more it matters.
- It is mature across software engineering: Huyen notes that a few large vendors (Datadog, Splunk, Dynatrace, New Relic) were together worth close to $100 billion. She therefore concentrates on what is specific to foundation models.

### Monitoring versus observability
*Source: AI Engineering*

- **Monitoring** tracks a system's external outputs to show *that* something is wrong. It does not guarantee you can discover why.
- **Observability** makes a stronger claim: internal states can be inferred from external outputs, so you can diagnose a problem from logs and metrics without shipping new code.
- In the book, monitoring means the act of tracking information, and observability the entire process of instrumenting, tracking and debugging. The industry has favoured the second term since the mid-2010s.

### Three measures of observability quality
*Source: AI Engineering*

- Borrowed from DevOps:
  - **MTTD** (mean time to detection): how long until a problem is noticed;
  - **MTTR** (mean time to response): how long from detection to resolution;
  - **CFR** (change failure rate): the percentage of changes or deployments that cause failures requiring a fix or rollback.
- Not knowing your CFR is a sign the platform needs to be made more observable.
- A high CFR does not necessarily mean poor monitoring. It points to an evaluation pipeline that lets bad changes through.
- `[E]` The book expands MTTR as time to "response" but defines it as time until the issue is *resolved*. That is normally called mean time to **resolution, repair or recovery**; response usually means the time until someone begins work. Agree on the definition before comparing teams.

### Metrics must serve a purpose
*Source: AI Engineering*

- Metrics are means, not ends. Their purpose is to reveal problems and opportunities, and a relevancy score matters to a business only if it serves one.
- Design them backwards from the failures you want to catch:
  - to catch hallucination, measure whether the output can be inferred from the context;
  - to control API spending, track input and output tokens per request, cache cost and cache hit rate.
- Open-ended output can fail in many ways, so good metrics are application-specific and need analysis, statistics and creativity.

### Format, quality and safety metrics
*Source: AI Engineering*

- Format failures are easiest to track. Measure how often JSON is invalid *and* how much of it is easily repaired: a missing bracket is simple to fix, a missing key is not.
- For open-ended text, monitor factual consistency and relevant qualities such as conciseness, creativity or positivity, often with AI judges.
- For safety, track toxicity, private data in inputs and outputs, how often guardrails trigger and how often the system refuses.
- Watch for abnormal queries, which may reveal interesting edge cases or prompt attacks.

### Conversational and length metrics
*Source: AI Engineering*

- Easy signals include how often users stop a generation, turns per conversation, tokens per input and output, and the distribution of output tokens over time.
- Each raises a question: are users attempting harder tasks or learning to write shorter prompts? Is one model wordier? Is output becoming less diverse?
- Length also drives latency and cost.

### Latency and cost metrics
*Source: AI Engineering*

- Track time to first token, time per output token and total latency, per user, to see how the system scales.
- Track the number of queries and token volume for cost. If an API has rate limits, track requests per second to avoid interruptions.

### Component and business metrics
*Source: AI Engineering*

- Each component needs its own measures: context relevance and context precision for retrieval, index storage and query time for a vector database.
- Measure how metrics correlate with each other and with the **north star** metric, such as daily active users, session duration or subscriptions. Strong correlation suggests what to improve, and no correlation suggests what to stop optimising.
- *Note:* correlation supplies hypotheses only. Improving a correlated metric may not move the business measure, so confirm with an experiment. Session duration is also a risky target, since a confusing product can lengthen sessions.

### Sampling and breakdowns
*Source: AI Engineering*

- **Spot checks** evaluate a sample quickly, **exhaustive checks** evaluate every request, and combining them gives balance.
- Make metrics divisible by user, release, prompt or chain version and type, and time, so a change can be traced to its cause.
- Applied example (not from the book): attach `prompt_version`, `model` and `release` as Prometheus labels, but keep user and request IDs in Loki logs and traces, because high-cardinality labels are expensive in Prometheus. Run schema checks on every response and an AI judge on a small sample.

### Logs
*Source: AI Engineering*

- Metrics are aggregated numbers. **Logs** are an append-only record of events, and answer questions metrics cannot, such as whether this has happened before.
- The debugging sequence is: metrics show that something broke about five minutes ago; logs from that time show what happened; correlating the two confirms you found the right issue.
- Speed matters for both. If logs arrive 15 minutes late, an incident from 5 minutes ago cannot yet be investigated.
- Because you cannot predict what you will need, the general rule is to **log everything**:
  - configuration: endpoint, model name, sampling settings (temperature, top-p, top-k, stopping condition) and prompt template;
  - content: user query, final prompt, output and intermediate outputs;
  - activity: tool calls and results, component starts, ends and crashes;
  - tags and IDs that show where in the system each entry came from.
- Volume grows quickly, so AI-powered tools exist for log analysis and anomaly detection.
- *Note:* logging everything conflicts with the book's own privacy advice. Prompts contain personal data and secrets, so mask before writing, restrict access and set a retention period.

### What to log for each request
*Source: Evals*

- Capture every production request or a representative sample, with enough detail to **reconstruct the full interaction**.
- **Initial input and metadata**, such as user ID, session ID and flags.
- **Every intermediate LLM call**: prompts, responses and intermediate reasoning.
- **Every tool call**: name, arguments, response and errors.
- **Retrieved documents** in RAG pipelines.
- **The final output** the user saw.
- **User feedback**: thumbs up or down, edits and follow-ups.
- **Evaluator outputs**, where they exist.

### Same goal as evaluation
*Source: AI Engineering*

- Both mitigate risks (application failures, security attacks, drift) and discover opportunities (improvements, cost savings). Monitoring also provides accountability.
- The two should feed each other: a model that does well in evaluation should do well in production, and problems found in production should become evaluation cases.
- Applied example (not from the book): treat a production failure as a bug report. Reduce the trace to a minimal case, add it to the evaluation set as a failing test, then fix the prompt or retrieval.

### Traces, spans and sessions
*Source: Evals*

- A **trace** is the full record of one user request.
- A **span** is one step inside a trace, such as an LLM call, tool call or database query.
- A **session** groups the related traces of one multi-turn conversation.
- LangSmith, Arize Phoenix and W&B Weave manage this data, as do integrations with OpenTelemetry.
- Applied example (not from the book): OpenTelemetry uses the same trace and span model as ordinary API tracing. An agent's LLM calls can therefore sit in the same tree as the database calls they trigger.

### Running evaluators on live traffic
*Source: Evals*

- A typical setup has **five to seven evaluators**, a mix of code checks and LLM judges, each tracking one known failure mode.
- LLM judges are slow and expensive, so they usually run on **1% to 5% of traffic**, asynchronously after the request completes. Users never wait for them.
- For each failure mode, report a **corrected success rate** with a **95% bootstrap confidence interval**, as explained in *LLM Judges You Can Trust*. The correction uses the judge's known true positive rate (TPR) and true negative rate (TNR).

### A daily routine for the real estate assistant
*Source: Evals*

- Sample 1% of the day's production traces.
- Run the "Hallucinated Tool Usage" and "Location Ambiguity" judges on them.
- Compute the 95% confidence interval for each failure mode's true success rate.
- Put the results on a dashboard, and alert if an interval crosses a threshold.
- *Note:* 1% suits high traffic only. An app with 2,000 requests a day would judge 20 traces, and the interval would be too wide to trigger anything. Choose the sample size from the interval width you need, not from a percentage.
- Applied example (not from the book): export the corrected rate and both interval bounds as Prometheus gauges. In Grafana, alert when the upper bound falls below the target, which means even the optimistic estimate is too low.

### How a validated judge goes wrong
*Source: Evals*

- **Judge drift** is the unnoticed loss of an LLM judge's accuracy after it was validated against human labels.
- One cause is that the **provider changes the model** the judge runs on, especially behind an alias.
- The other is that the **team's idea of "correct" moves** as people see more production data. This is the criteria drift discussed in *Agreeing on What Good Means*. The judge still matches the old labels, but the team no longer agrees with them.
- Pinning versions prevents only the first cause.

### Three practices against drift
*Source: Evals*

- **Pin model versions** in both CI and production, using exact dated identifiers and never "latest" aliases.
- **Revalidate regularly.** Every few weeks, sample recent production traces, collect fresh human labels and recompute TPR and TNR. If either falls below your threshold, revise the judge's prompt or few-shot examples and validate the new version before redeploying.
- **Re-evaluate after any model change.** Replacing the judge's model means repeating the full validation.
- *Note:* bias correction doesn't protect you here, because it relies on the old TPR and TNR. Suppose true success stays at 95% and TNR at 90%, but TPR slips from 95% to 85%. The corrected dashboard falls from 95% to about **84%**, and the team hunts for an agent bug that doesn't exist.

### One full turn, step by step
*Source: Evals*

- The team ships a neighbourhood-targeting feature. It passes every CI check, covering tone mismatch, hallucinated tool usage and missing SQL constraints.
- A week later the dashboard shows a spike in "Location Ambiguity" failures. Product metrics agree: users in certain neighbourhoods have shorter sessions and complete fewer tasks.
- The team reads the flagged traces and finds "West Berkeley" confused with the nonexistent "Berkeley West", which produces bad search results. They name a new failure mode, **"Directional Location Qualifier Errors"**.
- They add **5 to 10 examples** to the golden dataset and write a code evaluator that checks generated locations against known neighbourhood names.
- They put a list of valid neighbourhoods in the system message, pass CI and redeploy. The failure rate drops.
- *Note:* the "unknown" failure was caught because an existing, related judge happened to react to it. A failure unlike anything you already measure would leave every dashboard flat, which is why random trace reading stays necessary.
- *Note:* the evaluators were updated before the fix, as in test-driven bug fixing. Seeing the new cases fail first proves that they can detect the bug.

### Stale golden datasets
*Source: Evals*

- If the golden set stays frozen while traffic evolves, CI loses value. The remedy is the flywheel habit of adding cases from real failures each cycle.

### Conflicting metrics
*Source: Evals*

- Improving one quality can damage another. More concise answers, for instance, may lose factual accuracy.
- Rank the metrics explicitly, especially safety guardrails, and decide how conflicts are settled before they happen.

### AI metrics disconnected from product metrics
*Source: Evals*

- A fall in satisfaction or task completion may come from AI quality or from the user experience, so investigate both.
- If the cause is AI quality, such as wordy answers driving users away, define a failure mode and an evaluator for it.

### Watching only the automated monitors
*Source: Evals*

- LLM judges miss subtle failures. Teams that regularly read **random** traces, not only flagged ones, catch problems earlier.
- If engagement drops while evaluator metrics stay flat, there is probably an undetected issue.
- Human review therefore stays in the loop, and *Reviewing Traces with People* covers how to make it practical.

### System prompt changes
*Source: AI Engineering*

- The more parts there are, the more can change unnoticed. The prompt may change because an underlying template was updated or a colleague corrected a typo.
- Simple logic is enough to detect this.
- Applied example (not from the book): log a hash of the rendered system prompt with each request, and pin it with a snapshot test in CI so every change is deliberate and reviewed.

### User behaviour changes
*Source: AI Engineering*

- People adapt to technology. They learned to phrase Google queries and optimise articles for ranking, and in some places learned to bully self-driving cars into yielding (Liu et al., 2020).
- Book example: if users learn to ask for concise answers, average response length falls gradually. The metric shows the decline but not the cause, so investigation is needed.

### The short version

- CI asks whether something known has broken. Monitoring asks what is breaking that nobody thought of.
- A golden set is a regression suite, so its pass rate isn't a quality score.
- A model version is a dependency: pin it and test every upgrade.

### Recall questions

- Why shouldn't you quote the CI pass rate as production quality?
- What is judge drift, and how do you catch it?
- How should a suite treat an exact check and a judged check differently?

## Reviewing Traces with People

> If people must keep reading outputs, how do you make that quick and worthwhile?

### What automation leaves to humans
*Source: Evals*

- Automated evaluators do most of the monitoring. Humans still review a regular sample for two reasons: to **catch what evaluators miss**, and to **keep evaluators calibrated** as the team's idea of quality changes.
- That change is **criteria drift**, introduced in Collaborative Evaluation Practices: people refine what "good" means as they see more outputs.
- The question is therefore how to review efficiently, not whether to review.

### Ease changes how much gets reviewed
*Source: Evals*

- One trace can hold the user query, several tool calls with structured arguments, retrieved documents, intermediate reasoning and the final output. That is hard to read in a spreadsheet.
- The authors found that with their own interfaces they got through more traces and also **wanted** to look at more, for as long as new failure modes kept appearing.
- *Note:* this makes friction a quality problem. If reading a trace is unpleasant, the sample shrinks, and rare failures drop out of sight first.

### Why spreadsheets fail for traces
*Source: Evals*

- Teams start with spreadsheets for good reasons: most logging systems export CSV, and everyone knows the tool. But traces are nested, and rows and columns are flat.
- Book example: a user asks the real estate assistant for three-bedroom homes under $600k near downtown, and for the top two to be emailed to a client. The agent makes three tool calls (listing search, filter, calendar check), retrieves six listings, reasons about the best matches and writes a two-paragraph email.
- In a spreadsheet the email overflows its cell, and the tool calls and listings sit in two neighbouring JSON blobs.
- Judging it takes **three separate reconstructions**: parse the JSON by eye, compare the listings with the query's constraints, then check that the email reflects the results.

### The same trace in a custom view
*Source: Evals*

- The query goes at the top. Each tool call gets a collapsible panel with formatted arguments and return values.
- The email looks like an email, with client name, subject and body. A sidebar holds the client persona and the listings.
- The authors say a trace that took **five minutes** in a spreadsheet takes **30 seconds** here, a tenfold gain.
- *Note:* the figure comes with no measurement behind it. Time ten traces each way before using it to justify the work.
- Applied example (not from the book): to review AI code review comments, show the diff hunk with the comment anchored to its line, and put the prompt, model version and fetched files in a side panel. A comment is hard to judge away from the code it describes.

### Build, adopt or generate
*Source: Evals*

- **Build** with a framework such as Streamlit or Gradio.
- **Adopt** a platform that offers trace display and annotation. As of 2026 the authors list Langfuse, Braintrust, Arize Phoenix, Helicone and W&B Weave, among others. If you already use one for observability, it may support these workflows.
- **Generate** a first version with an LLM coding assistant. Asking for an HTML dashboard served by FastAPI, with Pass and Fail buttons and a feedback box, can give a working start in minutes.

### Let friction decide what to build
*Source: Evals*

- If your observability platform can browse traces, begin there. LangSmith, Braintrust and Arize are the examples given.
- Use it for **a week** and write down every point of friction, such as a missing filter, an unreadable JSON blob or a slow page.
- That list tells you what to build first, so the custom tool solves problems you've actually had.

### Visibility of system status
*Source: Evals*

- Show which trace is open, how many remain and whether feedback was saved, with timely progress indicators.
- Reviewers who don't know whether a label was saved will repeat work or lose it.

### Match with the real world
*Source: Evals*

- Use the words your rubric and evaluation criteria already use, so that each control maps clearly to an idea the reviewer knows.

### User control and freedom
*Source: Evals*

- Offer Next and Previous, undo and defer. No note should be locked once it is entered.

### Consistency and standards
*Source: Evals*

- Reuse the same layout, terms and behaviour on every trace, so attention goes to the content.

### Error prevention
*Source: Evals*

- Make labelling controls clearly distinct, and enforce requirements such as a written reason for every Fail.

### Recognition over recall
*Source: Evals*

- Display the predefined failure modes and their explanations, so reviewers don't have to hold the taxonomy in memory.

### The full trace, folded
*Source: Evals*

- A reviewer needs access to the input, output and every intermediate step: tool calls, retrievals and reasoning.
- To keep that manageable, **collapse less important sections by default** and expand them on a click.

### Three kinds of feedback
*Source: Evals*

- **Failure mode tags** as checkboxes or buttons, taken from error analysis or collaborative evaluation. They make failures countable.
- **Quick overall ratings**, such as thumbs up or down or a numeric score. They are fast.
- **Open-ended comments** that explain the reasoning. They reveal unexpected problems and help refine the criteria.
- *Note:* the numeric score sits awkwardly with the book's general preference for binary Pass or Fail labels. For labels that will validate a judge, use the binary form.

### Keyboard shortcuts
*Source: Evals*

- Provide hotkeys for submitting feedback, tagging failures and moving on, such as N for Next, F for Fail and T for "Tone Mismatch".
- The authors say this makes a reviewer **two to three times faster** than clicking. Even a minimal set (Next, Pass, Fail, Defer) can **double throughput**.
- They call shortcuts the highest-leverage feature for speed and advise adding them **before any other enhancement**.
- *Note:* a shortcut saves input time, not reading time. The gain is largest once the layout already makes a trace quick to understand.

### Visual hierarchy
*Source: Evals*

- Use layout, colour or segmentation to emphasise what matters most, usually the final output.
- Book example: highlighting prices and locations in generated emails makes factual errors obvious.

### Progressive disclosure
*Source: Evals*

- **Progressive disclosure** means showing detail only when it is needed. Start with Pass, Fail and Defer, and open the detailed failure tags only after a Fail.

### Inline annotation
*Source: Evals*

- Allow feedback on a **span**, such as one sentence or one dialogue turn, so reviewers can point to exactly what went wrong.

### Feedback templates
*Source: Evals*

- Offer common comments as quick choices, such as "Tone too casual" or "Missing key fact", perhaps adapted to the chosen failure tag.
- *Note:* templates can narrow what people notice. Keep free text easy to reach, especially early on while the taxonomy is still forming.

### A prominent Defer button
*Source: Evals*

- Reviewers need a clear way to say "I'm not sure". Without one, low-confidence guesses enter the dataset as if they were firm labels.
- Applied example (not from the book): treat deferred traces as an agenda. If two reviewers defer the same kind of trace, the rubric has a gap, and a short discussion is worth more than a forced label.

### Contextual metadata
*Source: Evals*

- Show user segment, agent version and automated evaluation results beside the trace, so reviewers can spot regressions tied to one version.
- *Note:* showing the judge's verdict before the human decides can anchor the human. When labels will measure the judge, hide the verdict until the label is saved.

### Filters
*Source: Evals*

- Filter on the dimensions your product has. If users arrive through text messages, an app and a website, **channel** should be a filter.

### Batch review and bulk actions
*Source: Evals*

- Let reviewers open a cluster, such as all traces for one client persona, and apply one failure label to many examples.
- This speeds up repetitive issues, but the authors warn to use it carefully.
- *Note:* a bulk label claims that someone judged every trace in the group. Record it as a bulk label, and leave it out of judge validation unless the members were read.

### Progress indicators
*Source: Evals*

- Show how many traces have been reviewed, grouped by key dimensions, so reviewers can see progress and know when they're finished.

### EvalGen: letting people and judges align
*Source: Evals*

- **EvalGen** (Shankar et al., 2024) is a lightweight interface for human evaluation of LLM outputs. A public second version is built into ChainForge (Arawjo et al., 2024).
- It shows **one output at a time**, takes thumbs up or down, supports open comments, and lets reviewers **edit past labels**.
- Its **rubric builder** extracts candidate criteria from the original prompt, and users choose which to apply.
- Book example: the screenshot shows response 6 of 8 to a question about the first Pokémon game. Beside it are separate votes for criteria such as naming the game, including the release year and using two sentences. The first two are checked by an LLM and the sentence count by Python code.

### How it chooses what to show
*Source: Evals*

- When several automated evaluators, such as different LLMs or prompt variants, disagree on a verdict, EvalGen sends that output to a person. This is a form of uncertainty sampling.

### EvalGen: what the user studies found
*Source: Evals*

- **Human reviewers drift too.** Over time they refined what "correctness" or "polish" meant, revised earlier judgements, and added failure categories that nobody had predicted.
- Evaluation is therefore an evolving process, not a fixed labelling task. The interface should support revising old labels, adding categories midway and updating rubrics.
- The authors warn that if labels can't be revised, drift will **silently corrupt the dataset**, because labels from the first 20 traces may follow a different standard from the last 20.
- Applied example (not from the book): store each label as an event with the reviewer, time, rubric version and value, and derive the current label from the latest event. That is event sourcing for judgements: revision stays easy, and you can list every label made under an old rubric.

### Random sampling
*Source: Evals*

- Draw traces at random from production. This is unbiased, and with enough traces it gives a fair general picture.
- Its weakness is rare failures. If most outputs are good, reviewers spend their time confirming quality.
- *Note:* for a failure that affects 1% of traces, 20 random traces include at least one case only 18% of the time, 100 traces 63%, and 300 traces 95%.

### Uncertainty sampling
*Source: Evals*

- **Uncertainty sampling** focuses on traces where automated evaluators disagree or seem unsure.
- It comes from **active learning**, where a model picks the training examples it is least sure of and a human labels only those.
- For traces there is no single model with an uncertainty score. The signal is **disagreement between evaluators**, such as two LLM judges, or a judge and a rule-based check.
- Such traces are probably borderline, so reading them shows where the evaluation criteria need tightening.

### Three signs of uncertainty
*Source: Evals*

- A trace **passes some criteria and fails others**, which suggests borderline quality.
- One LLM judge gives **inconsistent verdicts** over repeated runs at a temperature above zero.
- **Different evaluators conflict**, such as a code check against an LLM judge. EvalGen uses disagreement of this kind.
- *Note:* the first sign is the weakest. A trace can fail tone clearly and pass schema clearly, with nothing uncertain about either.

### Failure-driven sampling
*Source: Evals*

- **Failure-driven sampling** reviews traces that some signal has already flagged.
- Book example: a guardrail catches an unsolicited financial recommendation in an email, or a user clicks thumbs down. Both traces join the queue.
- It is the fastest way to learn **why** known-bad cases fail, because the whole trace usually shows where things went wrong.
- It finds only what existing signals look for. If the model confuses a neighbourhood's school district and no guardrail checks for that, the failure never appears here. Precision is high but recall is low.

### Blending the three
*Source: Evals*

- A reasonable starting split is **50% failure-driven, 30% uncertainty and 20% random**.
- If failures are rare, **under 5%** for example, shift towards random and uncertainty sampling, because you'll soon run out of flagged failures.
- If failures are common, **over 20%** for example, shift towards failure-driven sampling. There is plenty to learn from, and random traces mostly show what already works.
- The random share is easy to skip, but the authors call it the only unbiased estimate of overall quality. Without it, sessions are full of edge cases and look **misleadingly pessimistic**.

### Don't average the blend
*Source: Evals*

- *Note:* take a simulation with a true failure rate of 4.9%. A session of 200 traces that favoured flagged and disputed ones showed 62% failures. Weighting each group by its real share of traffic brought the estimate back to 4.4%.
- So random sampling isn't strictly the only route to a fair estimate. A stratified sample works too, provided each group is sampled at random and you know its share of traffic.

```python
# Original example: recover the overall rate from a deliberately skewed sample.
def overall_failure_rate(reviewed, share):
    """reviewed: {group: [True if failed, ...]}; share: {group: fraction of traffic}"""
    return sum(share[g] * sum(v) / len(v) for g, v in reviewed.items())
```

### Clustering by metadata
*Source: Evals*

- **Clustering** groups traces that share features. The simplest version uses fields you already have, such as client persona or the feature used.
- Book example: a reviewer opens the "investor" cluster and reads five emails. Four begin with the same polite greeting and spend two paragraphs on pleasantries before any property appears, though investors expect concise, data-driven summaries.
- Scattered among thousands of traces, those five would look like isolated oddities. Together they reveal a systematic tone problem.

### Clustering by meaning
*Source: Evals*

- **Semantic clustering** embeds inputs or outputs as vectors and groups similar ones, for instance with k-means. It can reveal categories nobody defined.
- Book example: a cluster of queries about affordable condos near good schools shows the agent consistently ignoring HOA (homeowners' association) fees. It also quotes the distance to the nearest school in place of the school's rating.
- That is a systematic factual gap, and a focused prompt change or an extra tool can fix it.
- Showing clusters visually helps reviewers find patterns, investigate root causes and prioritise fixes.

### Search and similarity
*Source: Evals*

- Clustering suits broad exploration. **Search** suits the moment after you spot one bad trace and want more like it.
- **Keyword search** finds specific terms.
- **Metadata filters** slice by agent version, user segment or failure tag.
- **Semantic search** finds related traces with different wording, such as other emails that give unsolicited financial advice.
- Applied example (not from the book): this matches debugging from logs. You find one bad request by its ID, then query Loki for the same signature to learn whether it is one incident or a pattern.

### Bring traces to reviewers
*Source: Evals*

- Run a daily or weekly job that picks a batch with the sampling strategies above and notifies reviewers on Slack or by email.
- For urgent issues, such as safety violations, broken tool calls or major regressions, alert immediately and route to on-call reviewers.
- Applied example (not from the book): a Kubernetes CronJob can choose 25 traces each morning and post one link that opens the first. A link to the next trace gets used more than a link to a dashboard.

### Two paths back into the system
*Source: Evals*

- **Golden datasets**: labelled traces, especially failures, join the CI test set, as described in *Tests in CI and Monitoring in Production*.
- **Judge calibration**: human labels show whether a judge is still accurate. If people keep rejecting outputs it passed, revise its prompt, retrain the model or replace it.

### Put the action beside the finding
*Source: Evals*

- One button can add a trace to the CI golden set. Another can file a bug with the trace details already filled in.
- A dashboard can show the most frequent failure types and where humans disagree with judges, which helps the team choose what to fix.
- *Note:* a one-click golden example still needs a reference output and a named behaviour. Have the button open a pull request, so the case is curated before it joins the gate.

### Operational signals for agents
*Source: Evals*

- For agentic systems, show more than the text output:
  - the number of tool calls, which tools were called, and their order
  - how many retrieval results came back, whether the agent used them, and the rank of those that reached the final answer
  - token counts and cost per trace, and latency for each step
- Book example: an agent gives a correct answer at **10 times** the expected cost because it looped unnecessarily. The text alone looks perfect.
- Applied example (not from the book): an endpoint can return the right JSON after 40 queries where one would do. A response assertion passes, and only the query count reveals the fault.

### Not looking at enough traces
*Source: Evals*

- The authors rank this first. Teams read a handful after each change, but subtle failures appear only after **dozens or hundreds**.
- Rare failures can matter a great deal. An email sent to the wrong recipient is serious even below 1% of sessions.
- In **every session**, include random traces that **passed all automated checks**. Evaluators have blind spots, and the only way to find them is to read what the evaluators approved.

### Relying too much on evaluator disagreement
*Source: Evals*

- Disagreement finds problems only when the evaluators are **uncorrelated**. LLM judges with similar prompts agree and disagree on the same cases, so whole categories of failure never get sampled.
- Include at least **one rule-based evaluator** for a different point of view.
- Applied example (not from the book): two AI reviewers given the same test-design standard will probably miss the same smell. A mutation testing score is a better second opinion, because it fails for different reasons.

### Underestimating a custom interface
*Source: Evals*

- Off-the-shelf platforms such as Langfuse, Braintrust and Arize Phoenix are a reasonable start.
- As review matures, domain-specific views, shortcuts for your most common annotations and inline diffs between prompt versions can make reviewers much faster and more consistent.

### Review tool, stage one: a spreadsheet
*Source: Evals*

- The team exports logs to Google Sheets, one trace per row: ID, timestamp, query, persona, email, notes and tool results.
- The query is cut off, the email cell shows only its opening line, and opening it gives a wall of text without line breaks.
- Three reviewers share one Notes cell, separated by semicolons, so nobody can tell who meant what or count the failures.
- After **10 traces**, the team realises it can't tell whether the listed homes fit the budget. The prices sit in a raw JSON string that has to be pasted into a formatter in another tab.
- The authors' verdict is that this is slow, unstructured and error-prone.

### Review tool, stage two: a simple custom UI
*Source: Evals*

- A light tool in Streamlit, Gradio or AI-generated code shows one trace at a time, with input, persona and email clearly separated.
- Reviewers click Good Email or Bad Email, add an optional comment and move with Next and Previous.
- Even this little helps: the layout is readable, decisions are faster and the feedback has structure.

### What stage two still lacks
*Source: Evals*

- It shows no tool calls or retrieved context.
- It has no structured failure tags (the **axial codes** from *Error Analysis*), no way to highlight part of an output, and no support for reviewing related traces together.

### Review tool, stage three: the single-trace view
*Source: Evals*

- Client information sits on the left, with expandable panels for property, market and preference details. The formatted email sits on the right, with trace ID and pipeline version visible.
- A menu offers nine failure modes: tone mismatch, missing budget, incorrect location, hallucinated feature, grammar error, factual error, irrelevant content, poor formatting and missing call to action. A separate field takes a custom issue.
- Prices, locations and times are highlighted. Reviewers add free-form notes (the **open codes**) and use hotkeys: N for Next, D for Defer, T for Tone.

### Review tool, stage three: the group view
*Source: Evals*

- Summary tiles show the number of emails, the approval rate and the average review time. The mock-up has 36 emails, 76% approved and 45 seconds each.
- Clusters such as property-focused, client-focused and price negotiation emails each show their own approval rate, with buttons to view the emails or mark them all.
- An email can belong to several clusters, so the cluster counts (17, 12 and 9) add up to more than 36.
- Reviewers read a few examples per cluster, spot the pattern and apply labels in bulk. Search handles requests such as "all emails that sound too apologetic".
- *Note:* price negotiation has the lowest approval rate in the mock-up, 60% on nine emails. That is a reason to read those nine, not yet evidence of a real difference.

### Review that improves the prompt
*Source: Evals*

- **DocWrangler** (Shankar et al., 2025) is an IDE for LLM-powered document processing. Users write prompts that extract, reason about and make sense of information from unstructured documents.
- It runs a prompt over a batch, then shows outputs one by one, with the source document, the output and the prompt **side by side**.
- Its screenshots also show small charts of value distributions above the output columns, so an unusual value can be seen before any row is opened.

### Notes first, labels later
*Source: Evals*

- The tool encourages **open coding**, meaning short free-form notes such as "missed the date field", "output order is inconsistent" or "ignored second table".
- Notes are faster than formal labels and still carry signal. Over time they show recurring problems and sharpen the user's mental model.

### From notes to a new prompt
*Source: Evals*

- When enough notes exist, the user asks for a prompt improvement. The tool combines the current prompt with the notes and proposes a revision, shown beside the original.
- Book example: the screenshots follow a prompt that extracts discomfort symptoms from medical transcripts. A note says the discomfort level should reflect how the patient behaves, not the physical symptoms. The revised prompt spells out low, medium and high with examples. The user can edit it, add feedback or run it again.
- The broader lesson is that an interface which feeds review findings straight into the next change speeds up development, whatever the domain.
- *Note:* a revised prompt is still only a proposal. Run it on documents that weren't used for the notes, or you may simply have fitted it to the ones you read.

### The short version

- Show a trace the way its user would see it, with the evidence close by.
- How you choose traces limits what you can discover, so always include some random ones.
- Review pays off when a finding becomes a test, a bug report or a better judge.

### Recall questions

- What does each sampling strategy find, and what does it miss?
- Why can't you average failure rates across a blended sample?
- Why offer a Defer button?

## Learning from User Feedback

> What can users tell you, even when they don't press a button?

### Feedback is proprietary data
*Source: AI Engineering*

- Traditionally feedback evaluates an application and informs its development. For AI it is also **proprietary data**, and therefore a competitive advantage.
- It powers the **data flywheel** described in Dataset Engineering: a product that launches early attracts users, their data improves the models, and competitors find it harder to catch up.
- Feedback serves three uses:
  - **evaluation**: metrics for monitoring the application;
  - **development**: training future models or guiding their direction;
  - **personalization**: adapting to each user.
- A footnote notes a disadvantage of open source applications: users deploy them privately, so the developer cannot see how they are used.
- *Note:* the flywheel is an argument, not a law. It fails if the signals are too noisy or biased, or if privacy terms prevent their use.

### Explicit and implicit feedback
*Source: AI Engineering*

- **Explicit feedback** answers a direct request: thumbs up or down, stars, or yes/no to whether the problem was solved. It is similar across applications and well understood.
- **Implicit feedback** is inferred from actions, for example buying a recommended product. It depends on what each application lets users do.

| | Explicit | Implicit |
|---|---|---|
| Volume | Sparse, since it takes effort | Abundant |
| Interpretation | Easier | Noisy and ambiguous |
| Main distortion | Response bias, such as unhappy users replying more | Mistaken guesses about intent |

### Conversation as a source of feedback
*Source: AI Engineering*

- Users correct and encourage an AI as they would a person, so ordinary messages reveal both performance and preference.
- Book example: an assistant offers three Sydney hotels at about $400, $200 and $300 per night. Choosing the one near galleries shows an interest in art. Asking for something under $200 shows price sensitivity and that the assistant has not yet understood the user.
- Because feedback is blended into conversation, it is hard to extract. Intuition can suggest initial signals, but understanding them requires data analysis and user studies.
- The research predates ChatGPT. Reinforcement learning researchers have studied learning from natural language since the late 2010s (Fu et al., 2019; Goyal et al., 2019; Zhou and Small, 2020; Sumers et al., 2020), and so have early voice products: Amazon Alexa, Spotify's voice control and Yahoo! Voice.

### Natural language signal: early termination
*Source: AI Engineering*

- **Natural language feedback** is extracted from the content of messages.
- Stopping a generation, leaving the app, telling a voice assistant to stop or not replying to an agent's question all suggest the conversation is going badly.

### Natural language signal: error correction
*Source: AI Engineering*

- Openings such as "No, ..." or "I meant, ..." suggest the response missed.
- **Rephrasing** is an attempt to correct a misunderstanding and can be detected by heuristics or ML models.
  - Book example: a user asks for weather in Mission Bay, receives San Francisco's, stops the generation and specifies San Diego. Two signals together make the inference stronger.
- **Specific corrections** say what to change. Book examples: pointing out that a character in a story summary is the suspect and not the victim, or telling a market-research agent to check a company's GitHub page or its CEO's X profile. These are especially common with agents.
- **Requests for confirmation**, such as asking whether it is sure or to show sources, do not prove an error. They may mean details are missing or the user distrusts the model.

### Natural language signal: user edits
*Source: AI Engineering*

- Editing generated code directly is very strong evidence that the edited part was not right.
- An edit is also ready-made **preference data** in the form (query, winning response, losing response): the edited version wins and the original loses.
- Applied example (not from the book): compare AI-suggested code with what was merged after review. Exclude pure formatting changes, since they reveal your formatter's preferences and not the model's mistakes.
- *Note:* edits can also reflect changed requirements or simple taste, so not every edit marks an error.

### Natural language signal: complaints
*Source: AI Engineering*

- Users often complain without correcting: the answer is wrong, irrelevant, toxic, too long or lacking detail.
- Clustering of the FITS dataset (Feedback for Interactive Talk & Search; Xu et al., 2022) produced eight groups:
  - clarifying the request again: 3,702 (about 26%);
  - the bot does not answer, gives irrelevant information or tells users to find out themselves: 2,260 (16%);
  - pointing out specific search results that contain the answer: 2,255 (16%);
  - suggesting that the bot use the search results: 2,130 (15%);
  - the answer is factually incorrect or not grounded in the results: 1,572 (11%);
  - the answer is not specific, accurate, complete or detailed: 1,309 (about 9%);
  - the bot is not confident and keeps saying it does not know: 582 (about 4%);
  - repetition or rudeness: 137 (about 1%).
- The categories suggest remedies: ask for conciseness if users complain of verbosity, or for more detail if answers are vague.
- *Note:* groups three and four together are nearly a third of the feedback. In that dataset, failure to use retrieved evidence was a larger complaint than factual error or missing grounding.

### Natural language signal: sentiment and refusals
*Source: AI Engineering*

- Frustration can appear without a reason, as in "Uggh". Tracking sentiment through a conversation shows its direction: growing anger is bad, while an angry start with a happy ending suggests resolution.
- Some call centres monitor voice volume in the same way. Huyen acknowledges it may sound dystopian.
- The model's own replies are also a signal: a high **refusal rate** probably means unhappy users.

### Action signal: regeneration
*Source: AI Engineering*

- Asking for another response may indicate dissatisfaction, but also a wish for options (common with images and stories) or a consistency check. Huyen regenerates complex answers herself, and trusts neither if they contradict each other.
- The signal is probably stronger under usage-based billing, where idle curiosity costs money, than under a subscription.
- Some products then ask whether the new response is better, worse or the same, which yields data for preference finetuning.

### Action signal: organizing conversations
*Source: AI Engineering*

- Deletion is a fairly strong negative signal, unless the user is removing an embarrassing conversation.
- Renaming suggests that the conversation was good but its automatic title was bad.
- Sharing is ambiguous. One of Huyen's friends mostly shares glaring mistakes and another mostly shares useful conversations with coworkers.

### Action signals: length and diversity
*Source: AI Engineering*

- **Conversation length** depends on purpose. Long is good for an AI companion, but may indicate inefficiency in customer support.
- **Dialogue diversity**, the number of distinct tokens or topics, helps interpret length. A long conversation with repeated lines suggests a user stuck in a loop.

### Combine signals
*Source: AI Engineering*

- One action rarely has one meaning. Rephrasing after sharing a link, for example, suggests the conversation disappointed.
- Study your users to learn why they act. A footnote adds that AI can also analyse feedback.
- Applied example (not from the book): for a documentation bot, "asked, received an answer, then opened a support ticket within ten minutes" is a much better failure signal than any of those events alone.

### Throughout, without intruding
*Source: AI Engineering*

- Users should be able to give feedback, especially error reports, whenever the need arises, and it should not interrupt their work. Three moments are especially valuable.

### At the beginning
*Source: AI Engineering*

- Early feedback calibrates the application: a face ID app must scan a face, a voice assistant may ask for a sample sentence and a language app may test skill level.
- Unless calibration is necessary, keep it optional because it adds friction. Use a neutral default and adjust over time.

### When something bad happens
*Source: AI Engineering*

- Users should be able to report hallucinations, blocked legitimate requests, compromising images and slowness by downvoting, regenerating, changing model or just saying so.
- Better still, they should be able to **finish the task anyway**: edit a wrong product category, collaborate with the AI and, failing that, reach a human.
- Book example: **inpainting** in DALL-E lets a user select part of an image and describe a fix. The user gets a better result and the developer gets precise feedback.
  - Huyen wishes for the same in text-to-speech, which she finds works about 95% of the time, so that only the mistakes need regenerating.

### When the model has low confidence
*Source: AI Engineering*

- Asking the user can resolve uncertainty. If it is unclear whether a short or a section-by-section summary is wanted, show both, provided that adds no latency. The choice supplies comparative data for preference finetuning.
- Showing two full responses demands attention, and users without time or interest will vote noisily.
- Google Gemini shows only the beginnings and lets users expand one. Which design is more reliable is unclear: full text gives more information, but having read it all, users have no reason to click.
- Book example: Google Photos asks whether two pictures show the same person and includes a "not sure" option.

### Should you ask about good results?
*Source: AI Engineering*

- Apple's human interface guidelines, as Huyen reports them, warn against asking for both positive and negative feedback, because it may imply that good results are exceptions.
- Many people she spoke to disagree. One product manager said positive feedback reveals the few features users love, helping the team focus.
- Annoyance can be limited by frequency, for example asking 1% of a large user base at a time. The smaller the share, the greater the risk of bias.
- *Note:* the size of the sample is not the source of bias. A random 1% of a large base is fine; the danger is small numbers and the self-selection of those who reply.

### Build it into the workflow
*Source: AI Engineering*

- Feedback should need no extra work, be easy to ignore and offer some incentive for doing it well.
- Book example: **Midjourney** generates four images per prompt and offers three actions, each with its own meaning:
  - upscaling one image is the strongest positive signal;
  - generating variations of one is a weaker positive signal;
  - regenerating suggests none was good enough, though it may just be curiosity.
- `[E]` The book's list says "unscaled" for the first option. Its illustration and later text show that this should be **upscaled**.
- Book example: **GitHub Copilot** displays suggestions in a lighter colour. Pressing Tab accepts, and continuing to type rejects.
- The best signal is a by-product of the user's goal. Standalone products such as ChatGPT and Claude lack this advantage: Gmail can see whether its drafted email was edited or used, whereas ChatGPT cannot know whether its draft was sent.
- Applied example (not from the book): in an AI review bot, "Commit suggestion" and "Dismiss" are both useful to the developer *and* informative. An additional star rating is neither.

### Collect context, with consent
*Source: AI Engineering*

- Thumbs up or down is enough for general statistics. Finding out what went wrong needs surrounding context, such as the previous 5 to 10 turns.
- That may require explicit consent, especially where personal information is involved. Some products cover it in their terms of service. Others use a **data donation flow**, such as a checkbox for sharing recent interactions.

### Explain how feedback is used
*Source: AI Engineering*

- Telling users whether their feedback personalizes the product, produces statistics or trains a model can motivate more and better feedback.
- Privacy reassurances, such as that data will not train models or leave the device, should be given only if true.

### Public or private?
*Source: AI Engineering*

- Visibility changes behaviour. People tend to be more candid in private, where there is less chance of being judged, so private signals may be of higher quality.
- Book examples: Midjourney's early feedback was public. X made likes private in 2024, and Elon Musk claimed a significant increase in likes. A footnote cites politicians embarrassed by their public likes.
- Privacy has a cost in **discoverability** and **explainability**: users cannot find posts their connections liked, or understand why a recommendation based on those likes appeared.
- *Note:* Musk's claim is an owner's statement about his own product and is weak evidence.

### Do not ask the impossible
*Source: AI Engineering*

- Do not ask users to choose between options they cannot judge. ChatGPT once asked Huyen to choose between two answers to a statistics question. She wanted an "I don't know" option, and points out that correctness should not be a matter of preference.

### Avoid confusing designs
*Source: AI Engineering*

- Icons and tooltips can help, but ambiguity creates noise.
- Book example: after a GPU optimisation workshop, Huyen found glowing comments with 1/5 ratings. The form, made with Luma, showed emojis in reverse order, with the angry face where five stars should have been.
- Applied example (not from the book): cross-check ratings against comment sentiment automatically. A cluster of one-star scores with praise is a bug in the form, not in the product.

### Leniency bias
*Source: AI Engineering*

- **Leniency bias** is rating more positively than deserved, to be kind, to avoid conflict or because it is easiest. If a low rating triggers a request for reasons, people choose a high one to escape.
- Book example: Uber drivers averaged 4.8 in 2015, and falling below 4.6 put them at risk of deactivation. Four stars had in effect become a complaint.
- It need not be fatal. Uber wants to separate good drivers from bad, and the compressed scale still seems to do so. Check the distribution of your ratings.
- One remedy is to replace numbers with descriptions whose lower options sound less harsh, from praise through "nothing special" to not wanting that driver again. Huyen says her suggested wording has not been validated.

### Randomness
*Source: AI Engineering*

- Unmotivated users answer at random, not from malice. They may click one of two long responses without reading either, or choose any Midjourney image for variations.

### Position bias in user feedback
*Source: AI Engineering*

- Users more often click the first option whatever its quality, so a click on it does not prove it is good.
- Mitigate by randomizing positions, or by modelling a suggestion's true success rate given its position.

### Preference biases
*Source: AI Engineering*

- People may prefer a longer answer even when it is less accurate, because length is easier to notice than error.
- **Recency bias** favours the last answer seen.
- *Note:* position bias (first wins) and recency bias (last wins) pull in opposite directions, so do not assume a direction. Randomize the order and measure.

### Degenerate feedback loops
*Source: AI Engineering*

- Feedback is incomplete because it covers only what you showed.
- In a **degenerate feedback loop**, predictions influence feedback, which influences the next model, amplifying initial biases.
- Book example: video A is ranked slightly above B, gets more clicks and is boosted again, until B disappears although it was nearly as good. This is known as exposure bias, popularity bias or filter bubbles.
- Loops can also change a product's focus and audience. Book example: early users like cat photos, so the system makes more, which attracts more cat lovers. The same mechanism can amplify racism, sexism or a preference for explicit content.
- Applied example (not from the book): a child watches one unboxing video, sees more of them, and the system concludes that is all they like. Parents can break the loop from outside with a curated playlist, just as an engineer reserves some exposure for randomly chosen items.

### Sycophancy
*Source: AI Engineering*

- Training on user feedback can teach a model to say what it thinks people want to hear, even when that is not accurate or beneficial (Stray, 2023).
- **Sycophancy** is the tendency to give responses that match the user's own view. Sharma et al. (2023) found that models trained on human feedback tend towards it.
- Applied example (not from the book): test for it with paired prompts. Ask for a review of the same code, once saying you are proud of it and once saying you suspect it is flawed. The list of defects should not change.

### Making feedback fairer
*Source: earlier notes*

- Feedback overrepresents the people who use a product most and the few who bother to rate it.
- Check, with consent, whether some groups are missing or treated differently, and weight their feedback so that it isn't drowned out.
- Show some users an alternative at random. Otherwise you learn only about the answers you already prefer.
- Ask several reviewers about controversial cases, and keep their disagreement instead of averaging it away.

### The short version

- The best feedback is something the user was going to do anyway, such as editing or abandoning an answer.
- Feedback records what people did with what you showed them. That isn't the same as what is true.
- Optimising for approval alone produces flattery.

### Recall questions

- Which signals does a conversation give without asking?
- Why is a user's edit such useful data?
- How does a degenerate feedback loop form?

## Finding Patterns Across Many Traces

> When there are too many traces to read, how do you decide which ones deserve attention?

### Two scales of looking
*Source: Evals*

- Error analysis reads individual traces and explains why something went wrong. Data analysis looks across many traces to spot patterns and **decide which ones to read closely**.
- The authors regard error analysis as one kind of data analysis, so these methods widen the same habit and don't replace it.
- The book offers four tools: exploratory analysis with clustering, descriptive statistics per trace, semantic search, and AI coding assistants for the mechanical work.
- Applied example (not from the book): the relationship is like metrics and logs in a homelab. Grafana shows that latency rose at 14:00, which tells you which Loki entries to open. The graph alone doesn't give the cause.

### What EDA is
*Source: Evals*

- **Exploratory data analysis (EDA)** means poking at a dataset to generate hypotheses about it, by plotting, grouping, filtering and reading.
- The statistician **John Tukey**, who pioneered the box plot, introduced the term in the 1970s as a counterweight to **confirmatory analysis**, the routine of fitting a model and running a significance test.
- The argument is about order. Before you can confirm anything, you need to know what to confirm, and EDA supplies a hypothesis sharp enough to test.

### What EDA does for traces
*Source: Evals*

- It moves you from "something is off" to a specific, named failure mode.
- Reading traces and grouping them into a taxonomy is already EDA applied to text. The techniques here extend it beyond reading one trace at a time.

### A cluster is not a failure mode
*Source: Evals*

- The authors call it a huge mistake to treat a cluster as a failure mode. Clusters don't map neatly onto failures, and neither do correlations, bar charts or any other EDA output.
- Every such output is a **prompt to go and read the traces underneath**.
- A cluster says that traces resemble each other in some measured way. A failure mode says that the agent did something wrong in a particular way.
- Applied example (not from the book): grouping failed CI jobs by similar log text may put every timeout together. The timeouts could come from a slow database, a deadlock and an overloaded runner, so the group is a reading list, not a diagnosis.

### How to use clusters
*Source: Evals*

- *Reviewing Traces with People* used clustering to browse. Here it generates hypotheses: read a few representatives of each cluster, and ask what the differences suggest about where the agent goes wrong.

### When the clusters tell you nothing
*Source: Evals*

- Sometimes the clusters can't be told apart, or they only repeat known categories such as condo queries and house queries.
- That is information too. Either the **embedding misses the variation you care about**, or that variation **isn't the dominant axis** in the data.
- An **embedding** is a numeric vector standing for a piece of text. Clustering can only separate traces along differences that the vector captures.

### What you cluster decides what you find
*Source: Evals*

- Book example: clustering the real estate assistant's **queries** produced the obvious groups (scheduling, search and email generation), and nothing about failures.
- Clustering the **final emails** instead revealed a small group that all began with a long apology before mentioning any listing. Earlier error analysis had missed this tone problem.
- Clustering inputs shows what users ask for, and clustering outputs shows how the agent behaves. To find failures, start from the part of the trace where the failure would be visible.
- Applied example (not from the book): clustering pull requests by their diffs groups them by code area. Clustering the AI reviewer's comments could show a group that all recommend "consider adding tests" without naming a missing case.

### Metrics worth computing
*Source: Evals*

- The authors list turns, latency, tool calls, input and output tokens, sentiment, user segment and time of day.
- Ask three questions of each: how is it **distributed**, how does it **correlate** with other metrics, and how does it **break down by metadata**?

### Plot the distribution of a metric
*Source: Evals*

- Use a histogram or box plot of turns per session, latency or tokens to see the shape. An average hides it.
- **Unimodal** means one hump: broadly one population.
- **Bimodal** means two humps, often because two user groups or two failure modes are mixed together. **Split the data and read each mode separately.**
- **Long-tailed** means a few traces are much bigger than the rest.
- Applied example (not from the book): a review agent's latency has humps at 5 and 40 seconds. Splitting shows that the slow group fetches extra files. The mean of roughly 20 seconds describes no real run.

### Cross-tabulate metadata against outcomes
*Source: Evals*

- If you log thumbs up and down, break the rate down by client persona, agent version, time of day or session length.
- Book example: chart the thumbs-down rate by session length. If long sessions fail more often, that becomes the next hypothesis.
- *Note:* a thumbs-down rate covers only people who clicked. Compare the share of traces with any rating across groups as well, because a difference in who responds can look like a difference in quality.

### Look for correlations between metrics
*Source: Evals*

- Plot tool calls against latency, or against thumbs-down rate. If two metrics move together, investigate the relationship.
- This step shows only that a relationship exists. The question of cause comes later.

### Filter to a slice and read twenty
*Source: Evals*

- Pick an interesting slice, such as thumbs-down traces, traces over five turns or traces with a particular tool call, and **read 20 of them back to back**.
- Concentrated reading catches patterns that you miss when similar traces are spread over weeks.

### Hunt for outliers
*Source: Evals*

- An **outlier** is a trace whose latency, token count, tool calls or other metric is far above or below what is typical. The authors use two rules to flag them.

### The interquartile range rule
*Source: Evals*

- Let `Q₁` and `Q₃` be the 25th and 75th percentiles, and `IQR = Q₃ − Q₁`. Flag values below `Q₁ − 1.5 × IQR` or above `Q₃ + 1.5 × IQR`.
- In words: measure how wide the middle half of the data is, then flag anything more than one and a half of those widths beyond it.
- Trace metrics are usually skewed: a few very slow or chatty sessions pull the mean upwards but barely move the quartiles.
- `[E]` The book calls the rule robust to skew. The quartiles are robust to extreme values, but the **fences are symmetric**, so on skewed data they flag ordinary tail values and miss the low side. In a simulation of a strongly skewed (lognormal) metric, the rule flagged **7.8%** of normal values as high and none as low. After taking logarithms, it flagged about 0.35% on each side.
- *Note:* for latency and tokens, take the log before applying the rule. An unusually short trace, such as an agent that gave up at once, may be the more interesting outlier, and the raw rule can't flag it.

### The percentile cut
*Source: Evals*

- Flag the top 1% and the bottom 1%. It is simpler, and you know how much reading you've signed up for.
- `[E]` The book says this gives a fixed number of traces. It gives a fixed **share**: 2% is 20 traces out of 1,000 but 2,000 out of 100,000. To cap the reading time, take the top and bottom N.
- *Note:* a percentile cut always flags something, even on a perfectly healthy day. It ranks traces for reading and doesn't detect a problem.

### A three-step protocol
*Source: Evals*

- **Read 20 traces** from the candidate cluster carefully.
- **Write a testable criterion** from what you saw. Book example: "the agent misinterprets a neighbourhood name as a city name".
- **Check whether it holds for 70% to 80%** of the cluster's traces. If so, the authors treat the pattern as real, and it can enter the failure taxonomy. If not, the cluster is too mixed and must be split or re-examined.

### What the threshold does and doesn't show
*Source: Evals*

- *Note:* twenty traces give a rough estimate. If 14 of 20 match, the 95% interval for the true share runs from about 48% to 85%. If 16 match, it runs from about 58% to 92%.
- *Note:* a criterion written from 20 traces should be checked on **different** traces, or it is graded on the examples that inspired it.
- *Note:* compare against traces outside the cluster too. If "the email is too long" holds for 75% inside and 75% outside, the criterion is common but the cluster explains nothing.
- *Note:* the threshold concerns how pure the cluster is, not whether the failure is real. A serious failure found in 30% of a cluster still belongs in the taxonomy.

### Validate features that an LLM extracts
*Source: Evals*

- You may ask an LLM to pull features from traces for clustering, such as the failure type. Check it first against a small, manually labelled set.
- If its accuracy is **below 90%**, clusters built on those features will be unreliable. Use rule-based extraction or manual labels for the features that matter most.
- The reason is that errors compound: a wrong feature puts a trace in the wrong cluster, and the clustering step has no way to notice.
- *Note:* accuracy misleads when the feature is rare. If 5% of traces contain a failure, a model that always answers "none" scores 95%. Check the true positive and true negative rates, as for any judge.

### From one bad trace to the rest like it
*Source: Evals*

- Error analysis often turns up only one or two examples. The next questions are **how common** the failure is and whether it hits one user segment harder.
- **Semantic search** ranks traces by how close their embeddings are, so it can match meaning across different wording.

### Seed with a bad trace
*Source: Evals*

- Take a trace that shows the failure, such as the apologetic email, and fetch its **nearest neighbours**. Read the ranked candidates.

### Search with a description
*Source: Evals*

- Write what you're looking for, embed that sentence and search with it. Book example: "email that starts with an apology before listing any homes".
- This helps when you can describe the pattern but have no good example.

### Embedding similarity isn't your similarity
*Source: Evals*

- Two traces may sit close together because they share topic words. Book example: both mention tour scheduling, while the failure you care about is narrower, namely that the agent double-booked a showing.
- If you have some labelled traces for the failure, measure the search against them. **Low precision** means too many irrelevant results, and **low recall** means relevant ones are missing. Adjust the similarity threshold or try another embedding model.
- *Note:* if the labelled examples were themselves found by this search, recall will look better than it is. Label a few from a random sample as well.
- *Note:* the number of hits isn't a prevalence estimate, because it depends on the threshold. To learn how common a failure is, count it in a random sample or apply a validated evaluator to all traces.

### Embed features, not raw traces
*Source: Evals*

- The authors' workaround is to ask an LLM agent for **application-specific features** of each trace. Did it book a tour? Did it mention a conflicting time? Did it hedge?
- Embed those features, or a short summary, in place of the raw text. Distance then reflects behaviour more than topic.
- Given a handful of examples of the failure, the agent can propose the features itself.
- *Note:* once a feature is a reliable yes or no, a plain filter may beat an embedding. "Booked a tour and mentioned a conflict" is a query, and its results are exact.
- Applied example (not from the book): to find AI reviews that missed a mocking problem, raw text search returns every pull request that mentions mocks. Extracting "does the test mock a type the team doesn't own?" and "did the reviewer mention it?" isolates the misses directly.

### Delegate the mechanics
*Source: Evals*

- Loading traces, plotting, clustering and searching is mostly code that nobody wants to write from scratch. Claude Code, Codex and notebook agents speed it up considerably.

### A working setup for AI-assisted analysis
*Source: Evals*

- Put three things in one directory: a file of traces in JSON or JSONL, a short description of the application and **what each field means**, and the application code where relevant. Then open the assistant there.
- The session becomes the scratchpad for the analysis.
- *Note:* traces can contain personal data. Check what the assistant's provider may retain, and redact before pointing it at production exports.

### What to ask an AI assistant for
*Source: Evals*

- **Plots**, such as a histogram of turns per session on a logarithmic y-axis, then split by user segment.
- **A draft rubric or regex** for a failure mode, based on a handful of examples.
- **A summary** of a cluster of traces.
- **A direct search**, such as traces where the agent apologised before giving any listings.

### Ask for many charts, read few
*Source: Evals*

- Early in EDA, request many charts at once and follow only the interesting ones. Most will be uninformative, and that is expected.
- Book example: ask for thumbs-down rate by session length, user segment, agent version, time of day and tool call count together. Then read traces behind the one breakdown that looks off.
- *Note:* more charts mean more accidental patterns. If nothing is going on, five independent checks at the usual 5% level still have about a 23% chance of showing at least one "finding", and twenty have about 64%. Confirm the pattern on another week's data.

### Direct search or an index
*Source: Evals*

- When traces fit in the assistant's **context window**, it can search them directly, with no embedding index to set up. The authors say a few thousand short traces typically fit.
- With tens of thousands of traces, or longer ones, use embedding search or a proper index.
- *Note:* do the division before relying on this. With 3,000 traces, a 200,000-token window leaves about 67 tokens each, and a one-million-token window about 333. An agent trace with tool calls is usually far longer.
- *Note:* a coding assistant may also search with scripts and read only the matches. Ask it to report how many traces it read in full, so a partial search isn't mistaken for a complete one.

### Don't ask it why
*Source: Evals*

- Asked **why** traces fail, an assistant gives a plausible, confident explanation based on whatever it happened to see. It may be wrong, and the confidence makes that hard to spot.
- Treat every causal claim as a **hypothesis**.
- The authors' rule is to ask the agent to **find, summarise, search or plot**. These support your analysis without doing it for you.
- *Note:* a summary already interprets, because it decides what to leave out. Ask for trace IDs beside every statement, and open a few.

### Test a cause by changing one thing
*Source: Evals*

- **Change one variable**, such as the prompt, a tool or a parameter, and compare results on a golden set before and after.
- If the explanation is right, the failure rate for **that failure mode** should drop. If it doesn't drop, the authors count the explanation as wrong, however convincing it sounded.
- *Note:* the test is less decisive than that in both directions. A fix can work for a different reason, and a correct diagnosis can be followed by a weak fix. A small golden set can also move by chance, so repeat the runs.
- Applied example (not from the book): this is the debugging habit of reproducing a bug, changing one thing and rerunning. Changing the prompt and the model together leaves you not knowing which one helped.

### Ignoring confounders
*Source: Evals*

- A **confounder** is something that influences both the factor you noticed and the outcome, so the two appear linked.
- Book example: traces with more than five tool calls fail more often. The calls may not be the cause, because complex queries need more calls **and** are harder to answer.
- **Stratify**: split the data by likely confounders, such as query complexity, user segment and time of day, and check whether the pattern holds inside each group.
- *Note:* a simulation shows how strong the illusion can be. In it, difficulty alone drives failure, with hard queries also needing more calls. Overall, traces with many calls failed 26% of the time against 9% for the rest. Among hard queries the rates were 30% and 29%, and among easy ones 4% and 6%, so the effect vanished.

```python
# Original example: compare failure rates overall, then inside each stratum.
def rate(rows):
    return sum(r["failed"] for r in rows) / len(rows) if rows else None

def compare(rows, factor, stratum):
    result = {"overall": {v: rate([r for r in rows if r[factor] == v])
                          for v in (True, False)}}
    for s in {r[stratum] for r in rows}:
        part = [r for r in rows if r[stratum] == s]
        result[s] = {v: rate([r for r in part if r[factor] == v])
                     for v in (True, False)}
    return result
```

- *Note:* stratify by things fixed **before** the agent acts, such as query difficulty. Splitting by something the agent caused, such as total latency, can hide a real effect.
- Applied example (not from the book): files with more tests may also have more bugs, which hardly means that tests cause bugs. Complex, frequently changed files attract both, so compare files with similar churn.

### Looking only at unusual traces
*Source: Evals*

- Clusters, outliers and search results all pull towards the odd cases, which skews your picture of the whole system.
- **Include a random sample in every analysis session** to keep a sense of overall performance.
- Applied example (not from the book): an investor who studies only spectacular failures learns what those companies had in common, but not how many sound companies share the same traits. A random sample supplies that base rate.

### One path through the analysis methods
*Source: Evals*

- **Error analysis** supplies the taxonomy.
- **EDA and clustering** suggest new hypotheses, and **metrics and outliers** reveal patterns that single traces hide.
- **Semantic search** expands one known failure into a larger set.
- **AI assistants** speed up all of this, and their output is checked against the traces.

### The short version

- Aggregate analysis chooses what to read. Reading decides what is true.
- A cluster is a hypothesis, not a failure mode.
- Ask an AI assistant for charts and candidates. Don't ask it for causes.

### Recall questions

- How do you turn a cluster into a confirmed failure mode?
- What is a confounder, and how does stratifying help?
- Why embed extracted features and not raw traces?

## Improving Accuracy

> You know what fails. What should you change first?

### Measurement comes before improvement
*Source: Evals*

- Once evaluators, CI, monitoring and failure analysis exist, their evidence can be spent on making the agent better.
- Accuracy and cost work both need **reliable measurement**. Without evaluators and monitoring, you can't tell whether a change helped or hurt.
- The authors start with accuracy, because failures and frustrated users usually come first, and sort techniques by **low, medium and high effort**. Cost comes once accuracy meets requirements.

### Fix specification errors first
*Source: Evals*

- Many failures come from the **Gulf of Specification**: the prompt doesn't say what you want, so the model makes a reasonable guess that is wrong.
- They are the cheapest to fix, because you edit words and don't need the model to generalise better.
- Book example: a user asks for homes near downtown and gets houses, condos and townhomes, though they wanted single-family houses. The prompt never defined "homes". The fix is one rule: default to single-family houses unless the user says otherwise.
- Fix these **before building evaluators**. There is no point measuring how well a model generalises on a task you haven't defined.
- The authors' tip is to skim your **10 worst traces** and ask whether the prompt really said what you wanted. In their experience, **half of early failures** are specification errors that a one-line edit removes, which can save weeks of evaluator work.
- Applied example (not from the book): an AI reviewer flags every mock in a test. Before calling that poor judgement, check whether the prompt states your rule, for instance that mocking a type you own at a boundary is fine. If it doesn't, the reviewer guessed.

### Add a few examples
*Source: Evals*

- Put **two or three** input and output pairs in the prompt, aimed at failures seen in error analysis.
- Keep them **separate from the CI test cases**. Reusing test cases raises the score without improving behaviour on new inputs.

### Break the task into steps
*Source: Evals*

- Replace one do-everything call with a sequence of focused ones.
- Book example: a research agent that searches a corpus and writes a report is split into four steps: extract the user's preferences or constraints, query a database or search tool, filter or summarise the results, and write the answer.
- The gain is **diagnosability**. Each step can be evaluated alone, so an error in the report can be traced to bad retrieval or bad filtering.
- *Note:* steps multiply their failure rates. Four independent steps at 95% each give about 81% end to end, so decomposition pays only if the separate steps become clearly more reliable.
- Applied example (not from the book): this is the same move as extracting collaborators from a class that is hard to test. You accept more parts in return for seams where each part can be checked.

### DoorDash: organise the context
*Source: Evals*

- DoorDash's support chatbot for dashers (delivery drivers) was hallucinating, for example by inventing refund policies or misreading order details.
- Engineers found that **every event** in a delivery's history went into the prompt: pickup times, location pings, chat messages and status changes. The volume confused the model.
- The fix was a layer that **summarised the relevant history into a clean structure** first, with no model change and no retraining.
- They tested it on **thousands of simulated conversations**, with another LLM playing the dasher. Hallucinations fell by **roughly 90%** in simulation, and the improvement held in production.
- The lesson is that a hallucination may be a context problem: the facts were present but buried.
- Applied example (not from the book): give an AI reviewer the changed functions, their callers and the relevant test standard, not the whole repository and build log.

### Self-consistency
*Source: Evals*

- **Self-consistency** means running the same prompt several times at a temperature above zero and taking the answer most runs agree on.
- Book example: ask three times for a user's intent. Two say "scheduling request" and one says "listing question", so choose scheduling.
- It costs a full call per sample, so keep it for **high-stakes decisions** where accuracy matters more than speed.
- *Note:* voting amplifies what the model already tends to do. If runs were independent, three votes would lift 80% accuracy to about 90%, but drag 40% down to 35%. Real runs share the same misunderstanding, so gains are usually smaller.

### Verify with a second call
*Source: Evals*

- A second LLM call checks the first one's output, for example whether an email reflects the listing data and suits the client's persona.
- It catches errors the first call missed, at the price of extra latency and cost. Use it on the **most important outputs**, not every request.

### Missing facts or wrong habits?
*Both books*

- Both books begin with diagnosis. *Evals* asks whether the prompt was unclear or the model unreliable. *AI Engineering* asks whether the model lacked information or behaved wrongly. Used together, they give three answers:
    - **The instruction was unclear:** rewrite the prompt.
    - **The facts were missing or out of date:** use retrieval. Book example: a model asked how many studio albums Taylor Swift has released said 10 when the answer was 11, because its training stopped too early.
    - **The facts were there, but the format, style or behaviour was wrong:** split the task or improve the tools first, then consider finetuning.
- Huyen puts the last two as "finetuning is for form, and RAG is for facts".
- Applied example (not from the books): label 50 failed outputs "unclear request", "didn't know" or "knew but did it wrong". The proportions tell you what to fund first.

### The default order: prompt first
*Source: AI Engineering*

- Finetuning costs far more than prompting in data, hardware and ML skill, so it is normally tried only after extensive prompt experiments. The two are not rivals, and real systems often need both.

![Choosing a fix: missing facts lead to retrieval, wrong behaviour leads to splitting the task and better tools, and finetuning comes last.](./images/adapt-choice.png)

### Reason to finetune: better quality on your task
*Source: AI Engineering*

- The main motive is quality, both general and task-specific. A model with strong general benchmarks can still fail your particular task if that task was thin in its training data.
- Finetuning is widely used to get outputs in a required structure such as JSON or YAML.
- Book example: a model may translate text into standard SQL well but stumble on a rarer dialect. Training on examples in that dialect helps.
- Book example: a model may handle common standard-SQL queries but fail on ones specific to a customer. Training on customer-specific queries can close the gap.

### Reason to finetune: making a small model good enough
*Source: AI Engineering*

- Finetuning small models is much more common than finetuning large ones, because small models need less memory to train and are cheaper and faster in production.
- **Distillation** trains a small model to imitate a larger one, using data the larger one generated. The knowledge is squeezed into a cheaper package.
- A small specialist can beat a much larger generalist. Book example: Grammarly's finetuned Flan-T5 models outperformed a GPT-3 variant specialised in text editing across many writing tasks, despite being 60 times smaller. Training took only 82,000 instruction-output pairs, less than training a text editor from scratch usually needs.
- Finetuning became more attractive as open models multiplied. At first, the best models were closed products that offered little or no finetuning, leaving few good bases to start from.

### It can damage other abilities
*Source: AI Engineering*

- Improving one task can degrade others, a real problem when an application receives varied prompts. Some people call this an alignment tax; Huyen avoids the term because it is also used for the cost of aligning a model to human preference.
- Book example: an assistant handles product recommendations and general feedback well but order changes badly. Finetuning only on order-change examples can fix those while making the other two worse.
- She offers three ways out: train on every query type you care about, use separate models for separate tasks, or train separate models and merge them.

### The up-front bill: data, skill and serving
*Source: AI Engineering*

- **Data**: manual annotation is slow and expensive, more so for tasks needing expertise or critical thinking. Open source and AI-generated data can cut the cost, but how well they work varies a lot.
- **Training skill**: frameworks automate many steps, but you still have to choose a base model, understand the optimizer and learning rate, judge how much data is enough, fix over- or underfitting, and evaluate throughout.
- **Serving**: once you have a custom model, you must host it or find a service that will. Optimising inference for large models is hard, though the jump is smaller for teams that already run models in-house.

### The ongoing bill: base models keep moving
*Source: AI Engineering*

- A finetuned model needs a policy and budget for monitoring, maintenance and updates, because new base models arrive quickly and may improve faster than you can improve yours.
- This raises questions best answered in advance. How large must a new base model's advantage be before you switch? If it does not win immediately but might after finetuning, will you run that experiment?
- Switching often brings only a modest gain and loses priority to projects with bigger returns, such as enabling a new use case. Huyen notes that many businesses keep "good enough" technology, joking that otherwise fax machines would already be gone.
- Applied example (not from the book): a finetuned model resembles a long-lived fork of an upstream library. You own the merge burden, so write down who rebases it, when, and which benchmark triggers dropping the fork.

### "Prompting doesn't work" usually means it wasn't tested properly
*Source: AI Engineering*

- Huyen hears the same story from many practitioners: someone declares prompting ineffective and demands finetuning, and it turns out the prompt experiments were few and unsystematic. The usual faults are unclear instructions, examples that do not resemble real data, and poorly defined metrics. Fixing the process is often enough.
- She also meets engineers who know finetuning is unnecessary but want to learn it. She sympathises, but warns that leaders may find it hard to tell a need from a wish.
- Systematic prompting work is not wasted even if you finetune later, because the evaluation pipeline, annotation guidelines and experiment tracking all carry over.

### BloombergGPT: a warning about domain-specific models
*Source: AI Engineering*

- The claim that general models fail in specialised domains, so you must train your own, gets weaker as general models improve.
- Book example: Bloomberg introduced BloombergGPT in March 2023, a 50-billion-parameter model for financial tasks. The strongest models at the time were proprietary, and Bloomberg wanted something it could host itself for sensitive data. Training used 1.3 million A100 GPU hours, an estimated $1.3 million to $2.6 million in compute before data costs (Wu et al., 2023).
- OpenAI released GPT-4-0314 the same month. Li et al. (2023) found that, with no examples in the prompt, it beat BloombergGPT clearly: 87.15 against 75.07 on FiQA sentiment analysis (weighted F1), and 76.48 against 43.41 on ConvFinQA (accuracy).
- Self-hostable open-weight models comparable to GPT-4 followed, such as Llama 3-70B-Instruct and Qwen2-72B-Instruct, which weakens the privacy argument for a custom model too.
- Huyen is careful here: benchmarks miss real-world use, the model may serve Bloomberg's own cases well, and the team gained experience it can reuse.
- `[E]` A footnote dates GPT-4-0314 to March 14, 2024. It was March 14, 2023, which is also what the main text implies.
- `[E]` The book lists Claude 3.5 Sonnet as a 70B-parameter model. Anthropic has not published a parameter count, so this should be read as speculation.

### Evidence that RAG beats finetuning on facts
*Source: AI Engineering*

- Ovadia et al. (2024) tested questions about current events, comparing base models, base models with RAG, and models finetuned in two ways.
- RAG on the base model won by a wide margin every time. Accuracy for Mistral-7B was 0.481 alone, 0.875 with RAG, and 0.504 and 0.588 with the two finetuning variants. For Orca 2-7B it was 0.456, 0.876, 0.511 and 0.566.
- For Llama 2-7B, one form of finetuning actually did harm: 0.219, against 0.353 for the untouched base model and 0.585 with RAG.
- RAG on the base model also beat RAG on finetuned models, which Huyen reads as a sign that specialising a model can erode its other abilities.
- RAG also beat finetuning in almost every question category of the general MMLU benchmark, for all three models.
- The two can be combined, but the gain is uncertain. On MMLU, adding RAG to a finetuned model did better than RAG alone 43% of the time, so 57% of the time finetuning added nothing.

### Behaviour-based failures point to finetuning
*Source: AI Engineering*

- A **behaviour-based failure** is an output that may be factually fine but is irrelevant, malformed or unsafe.
- Book example: a model writes accurate technical specifications that leave out the details your engineering teams need. Training on well-made specifications makes them relevant.
- Book example: a model asked for HTML produces broken code, perhaps because it saw too little HTML in training. More HTML examples can fix it. (*Note:* HTML is parsed, not compiled, so "didn't compile" is a loose way of saying "invalid".)
- **Semantic parsing**, turning natural language into a structured format, often needs finetuning because success depends entirely on form. Strong models already manage common syntaxes such as JSON, YAML and regex. They are weaker on formats with few public examples, such as the domain-specific language of a niche tool.

### If you have both problems, start with RAG
*Source: AI Engineering*

- RAG is usually easier, since there is no training data to curate and no custom model to host. It can also bring the bigger improvement.
- Begin with simple term-based retrieval such as BM25, not a vector database.

### An adaptation workflow
*Source: AI Engineering*

- Before any of this, define evaluation criteria and build the evaluation pipeline, then use it at every stage and not only at the start.
- First, try prompting alone, with best practices and systematic prompt versioning.
- Second, add examples to the prompt, anywhere from 1 to 50 depending on the use case.
- Third, if missing information is a frequent cause of failure, connect the model to data sources through basic retrieval. Even simple retrieval should help if the added knowledge is relevant and accurate.
- Fourth, branch by failure type. Continuing information failures call for advanced retrieval such as embeddings; continuing irrelevant, malformed or unsafe outputs call for finetuning.
- These branches put complexity in different places. Embedding retrieval adds components to inference, while finetuning complicates model development but leaves inference as it was.
- Fifth, combine RAG and finetuning if you need more. The workflow is inspired by one OpenAI published in 2023, and Huyen stresses that no single path fits every application.

### LoRA and QLoRA
*Source: Evals*

- Most teams begin with **parameter-efficient finetuning (PEFT)**, which trains only a small part of the model.
- **LoRA** trains small low-rank adapter matrices in place of every parameter. One A100 or H100 GPU can do it in a few hours, where full finetuning may need a multi-GPU cluster for days.
- **QLoRA** also stores the base model at 4-bit precision during training, so a 70-billion-parameter model can be tuned on one GPU with 48 GB of memory.
- **50 to 200** high-quality examples are often enough for a meaningful gain on a narrow task.

### Learn from preferences
*Source: Evals*

- **Direct preference optimisation (DPO)** trains on pairs of outputs where one is preferred over the other.
- **Kahneman-Tversky optimisation (KTO)** needs only single outputs labelled desirable or undesirable.
- Both suit failures of **style or quality**, such as correct answers that are too wordy, more than failures of correctness.
- *Note:* KTO's data looks like what a Pass or Fail review already produces, so an existing review process may supply it.

### Count the serving cost
*Source: Evals*

- A tuned model must be hosted, either on your own GPUs with vLLM or TGI, or with a provider such as Together AI, Fireworks or Modal.
- Check the economics first: savings from the smaller model must exceed the cost of **training, serving and maintaining** it over time.

### The order to try things
*Source: Evals*

- **Prompt refinement**: low effort, needs a few failing examples. Best for specification failures, formatting problems and missing constraints.
- **Architectural changes** (decomposition, retrieval, tools): medium effort, needs an understanding of failure patterns. Best for multi-step reasoning errors, missing information and complex workflows.
- **Automated prompt optimisation**: medium effort, needs 50 or more labelled examples plus an evaluation function. Best when manual iteration stops helping.
- **LoRA or QLoRA**: high effort, needs 50 to 200 or more labelled examples. Best for a narrow, well-defined task that prompting alone can't get to generalise.
- **Full finetuning or preference tuning**: high effort, needs 500 or more labelled examples or preference pairs. Best for style, tone or format across many tasks when PEFT isn't enough.
- **Distillation plus cascade**: high effort, needs a large labelled dataset and an oracle. Best for cutting cost while keeping accuracy on high-volume, well-understood tasks.
- The authors' rule is to start at the top and **exhaust the cheaper options** before moving down.

### Two cautions about that order
*Source: Evals*

- `[E]` The table puts cascades with distillation, as high effort needing a large dataset. The book itself recommends cascades because they need **no training or custom hosting**, only a held-out set run through both models. Treat a cascade as medium effort.
- *Note:* the last row is about cost and the others about accuracy, so it isn't the final step of one ladder. If accuracy is fine and the bill hurts, begin with caching, batching and smaller models, which the table leaves out.
- Applied example (not from the book): performance tuning follows the same order. Fix the query and add an index before you buy hardware, and measure after each step.

### Keep humans in the loop for risky tasks
*Source: Evals*

- Where stakes are high or failures are hard to detect, build a light review interface and have people annotate a small sample regularly.
- The annotations can feed finetuning datasets, and reveal failures the evaluators miss.

### Every fix changes what fails
*Source: Evals*

- A prompt change that removes one class of error may introduce another, and routing to a cheaper model may reduce accuracy in subtle ways.
- So the loop keeps running: analyse the new behaviour, measure the impact, improve again.
- Datasets go stale, taxonomies need revisiting, new failures need new evaluators, and improvements go through CI so that they last.

### A small loop still compounds
*Source: Evals*

- Even an informal version pays off over time: review some traces each week, update the golden set, and fix the worst prompt.
- Applied example (not from the book): it works like regular saving in value investing. Small, steady contributions beat an occasional burst, because each review builds on the taxonomy and tests already in place.

### What will change and what will last
*Source: Evals*

- The authors expect models, APIs and tools to date quickly. The durable core is understanding failures systematically, measuring them and fixing them.
- They describe the lifecycle as "a framework for thinking, not a set of frozen instructions" (Shankar and Husain).
- Four areas are moving fast:
  - evaluating the **intermediate reasoning** of reasoning models
  - **multi-agent systems**, with failures in communication and collective behaviour
  - **process reward models**, which score each step and not only the final answer
  - **longer-running autonomous agents**, which blur the line between evaluation and monitoring
- They leave these out because practical guidance is still forming. They expect reading traces, building taxonomies, calibrating judges, running CI and reviewing outputs to apply to all of them.
- For more, they point to Husain's blog and YouTube walkthroughs, Shankar's site and their live course.

### The short version

- Ask whether you said what you wanted, then whether the model had what it needed, and only then whether the model must change.
- Missing facts call for retrieval. Wrong habits call for better instructions, then perhaps finetuning.
- Every improvement is a hypothesis that your evaluators test.

### Recall questions

- What is the difference between an information failure and a behaviour failure?
- What ongoing costs does finetuning bring?
- Why should you rerun error analysis after a fix?

## Cutting Cost and Latency

> How do you make the same quality cheaper and faster without quietly losing it?

### Trading quality against cost and latency
*Source: AI Engineering*

- A high-quality model that is too slow or too expensive is not useful, and many companies knowingly choose a lower-quality model for better cost and latency.
- **Pareto optimisation** is the study of optimising several objectives at once. In practice, decide which objectives cannot be compromised, filter on those, then choose the best of what remains.
- Book example: if latency is fixed, discard every model that misses the target, then pick the best among the survivors.
- Distinguish must-haves from nice-to-haves. Asked whether they want lower latency, users always say yes, yet high latency usually annoys rather than drives them away.

### Latency metrics and what drives them
*Source: AI Engineering*

- Several metrics exist: **time to first token**, time per token, time between tokens and time per query. Choose the ones users actually feel.
- Latency depends on the model, the prompt and the sampling settings. Autoregressive models generate one token at a time, so longer outputs take longer.
- You can therefore reduce it without changing models, by asking for concise answers or setting stopping conditions.

### API cost versus self-hosting cost
*Source: AI Engineering*

- APIs usually charge per input and output token, so trimming tokens cuts the bill, and the cost per token barely changes with scale.
- Self-hosting costs compute (besides engineering), so the cost per token falls as utilisation rises.
- Book example: a cluster able to serve 1 billion tokens a day costs roughly the same in compute whether it serves 1 million or 1 billion. Electricity may vary with use.
- Because the balance shifts with volume, revisit the API-or-host decision at each new scale.
- GPU memory shapes the model market. Cards commonly have 16, 24, 48 or 80 GB, and popular models (7 billion or 65 billion parameters, for example) are sized to fill them.

### A sample selection scorecard
*Source: AI Engineering*

- Huyen shows a table for a fictional application in which each criterion has a metric, a benchmark, a **hard requirement** and an **ideal** value.
- Cost: under $30 per million output tokens is required, under $15 is ideal.
- Scale: more than 1 million tokens per minute is required. This row matters mainly for APIs, which must support your traffic.
- Latency, at the 90th percentile on internal prompts: first token in under 200 ms (ideal 100 ms), whole query in under 1 minute (ideal 30 s).
- Quality: Elo above 1200 on Chatbot Arena, HumanEval pass@1 above 90% (ideal 95%), and internal factual consistency above 0.8 (ideal 0.9).

### Match model size to the task
*Source: Evals*

- Give each step the **smallest model that meets its accuracy requirement**.
- Light models suit simple, high-volume work: sentiment classification, field extraction and basic intent. Keep the largest for advanced reasoning, complex instructions or high stakes.
- Book example: a small model sorts messages into listing questions, scheduling requests and general inquiries. Only complex requests, such as explaining how a property compares with recent sales, go to a stronger model.

### Trim the input
*Source: Evals*

- Providers charge for input and output tokens, so fewer tokens cost less.
- Keep instructions concise, and tune how many retrieved documents go into a RAG prompt.
- If several calls analyse the same long document, have a cheaper model **summarise it once** and work from the summary. The book's example is a long legal contract read by several extraction prompts.
- *Note:* the contract example is risky, because a summary may drop the very clause that a later prompt must extract. Measure recall on the full text first. Prompt caching may cut the repeated cost without losing anything.

### Trim the output
*Source: Evals*

- Ask for concise answers where appropriate.
- For structured output, a compact format such as YAML can use fewer tokens than prose or JSON with its braces and brackets.
- *Note:* measure this with your own tokenizer and schema. JSON without extra whitespace is already compact, and it is easier to validate strictly.

### What providers offer
*Source: Evals*

- OpenAI, Google and Anthropic, among others, use caching to cut cost and latency for repeated requests. The authors say many teams overlook it.
- When Anthropic introduced prompt caching in 2024, it reported that cache hits cost **10% of the base input price** and that latency on long prompts fell by **up to 85%**.
- The gains apply only when the start of the prompt matches **byte for byte**.

### How the cache works
*Source: Evals*

- A Transformer computes a **key** and a **value** vector for every token. Keys help decide which earlier tokens matter, and values carry their information. Together they form the **KV state**.
- An inference engine can store that state. If a new prompt begins with exactly the same tokens (the **prefix**), it reuses the stored state and computes only the rest.
- One changed token invalidates the cache **from that point onward**.

### Order decides whether you get a hit
*Source: Evals*

- Book example: take the task "think of a friendlier way to say X". With the instruction first, every request shares a prefix. With the varying text first, almost nothing is shared.
- With the constant part first, the second request reuses the system instruction and computes only the new query. With the query first, everything is recomputed.
- Even **whitespace** breaks the match, and so does a username inserted above the main instructions.
- The rules: constant instructions first, variable data last, consistent formatting and phrasing, and a check of your provider's pricing.
- *Note:* from outside knowledge, some providers set a minimum cacheable length, often around a thousand tokens, and some charge extra to write the cache. The book's one-line instruction would be too short to benefit there.
- Applied example (not from the book): this is container layer caching. Copy the dependency list before the source code and most builds reuse the slow layer. A timestamp at the top of a system prompt does the damage of `COPY . .` on the first line.

### Batch what can wait
*Source: Evals*

- **Batching** groups requests that aren't urgent, which reduces overhead and may earn a discount. OpenAI's Batch API processes requests within **24 hours at half the price**.
- It suits offline work: evaluating a day's traces, summarising a backlog or scoring a dataset for CI. It doesn't suit requests a user is waiting for.
- *Note:* a CI gate on a pull request is also someone waiting. Batch the nightly full run, and keep the pull request check small and synchronous.

### Distillation
*Source: Evals*

- **Distillation** uses a large **teacher** model to label examples, then finetunes a small **student** on those outputs. The student imitates the teacher at a fraction of the running cost.
- Standard finetuning uses human-labelled data. Here the labels come from running the teacher on unlabelled inputs, so the training set grows cheaply.

### What distillation costs you
*Source: Evals*

- The authors say the student won't exceed the teacher, and it will also learn the teacher's hallucinations.
- Students tend to be **less well calibrated on rare or shifted inputs**, which are thin in the training data.
- Evaluate it like any other change, and **compare its error profile with the teacher's** to catch new failure modes.
- It needs the same serving setup as finetuning, so it suits high-volume tasks. With lower volume, a cascade may fit better, because it needs no training or hosting.

### Cascades: a cheap model first
*Source: Evals*

- A **model cascade** sends each query to a cheap model, the **proxy**, first. A confident answer is accepted. Otherwise the query is escalated to the expensive model, the **oracle**.
- The oracle is just the best system you have now, not a perfect one. The cascade tries to reproduce its answers near the proxy's cost.
- Set a **target accuracy**, meaning the minimum agreement with the oracle, such as 95%. Then escalate as few queries as possible while meeting it.
- Book example: an LLM judge costing $0.02 per trace on 10,000 traces a day costs **$200 a day**, and you want the same accuracy for less.
- *Note:* to finish the sum, suppose the proxy costs $0.001 and settles 75% of traces. The bill is then $10 for the proxy and $50 for the oracle, or **$60 a day**.

![A cascade: a cheap proxy answers with a confidence score. Confident answers are used, and the rest go to the expensive oracle.](./images/cascade.png)

### What the proxy must provide
*Source: Evals*

- It needs a **binary verdict** and a **confidence score** that can be compared with a threshold. LLM judges fit well, because the book defines them as binary classifiers.
- For open-ended tasks, ask for structured output with both a verdict and a score, not a free paragraph.

### Don't take confidence at face value
*Source: Evals*

- Confidence is a noisy signal the model produces, not a measure of correctness. Smaller proxies often look more confident than they deserve.
- The question isn't whether confidence matches human labels. It is whether **high confidence predicts agreement with the oracle** on the same held-out examples.

### Confidence from log probabilities
*Source: Evals*

- A model assigns a probability to every possible next token. If "true" gets 0.90 and "false" 0.10, it is confident. At 0.55 and 0.45, it is close to a coin flip.
- APIs return **logprobs**, the natural logarithms of these probabilities. They are zero or negative, and closer to zero means more likely: 0.90 is about `-0.10`, and 0.01 is about `-4.60`.
- Most providers return the top 5 to 20 tokens, which nearly always include both valid answers.
- The confidence is `c = max(p_true, p_false) / (p_true + p_false)`. In words: undo the logarithm for both answers, scale them to add up to one, and take the larger.
- Book example: logprobs of `-0.10` and `-2.30` become 0.905 and 0.100, then 90% and 10% after normalising.
- Single-token classification is therefore the **best case** for a cascade.
- *Note:* from outside knowledge, not every provider or reasoning model exposes logprobs. Check before designing around them.

### Verbalised confidence for open-ended output
*Source: Evals*

- Longer answers bring two problems. Exact matching can't tell whether two differently worded answers agree, and there is no single token whose probability stands for the answer.
- The workaround is to have the proxy return its answer plus a **stated confidence from 0 to 10**, requested in the prompt or enforced by a JSON schema.
- Use it with caution. The authors found it works reasonably well for classification, but is **much less reliable** for open-ended output.
- Citing Tian et al. (2023), they say base models tend to be better calibrated than instruction-tuned or finetuned ones, because training on human feedback rewards sounding confident.
- To judge agreement on open-ended answers, use an LLM judge you already trust, offline. Without one, use human labels.
- `[E]` The book says the API exposes no probability for a whole answer. Where token logprobs are returned, summing them gives the log probability of that exact wording. The advice still holds, because this number falls with length and says little about whether the meaning is right.

### Calibrating the threshold
*Source: Evals*

- Run proxy and oracle on N held-out examples, and record each proxy answer, its confidence, and whether it matches the oracle.
- Sort by confidence, highest first. Walk down the list, computing the match rate so far.
- The threshold `t` is the confidence at the **last position** where the match rate is still at least the target.
- At runtime, accept the proxy's answer if its confidence is at or above `t`, and otherwise escalate.

### Where the book's procedure is too optimistic
*Source: Evals*

- `[E]` The authors say that if confidence doesn't separate right from wrong, calibration will find no threshold and safely send everything to the oracle. Simulate random confidence scores with 90% true agreement, a 95% target and 200 examples, and the procedure still finds a threshold in **92%** of runs, because the first few matches easily reach 95% by luck. The accepted share was usually small, averaging 14%.
- *Note:* even with informative scores, choosing the last passing position favours lucky samples. In a simulation the accepted answers fell short of the 95% target in about **56%** of calibrations, at both 200 and 1,000 examples.
- `[E]` The procedure ignores **ties**, which matter with 0 to 10 scores. If 30 examples score 9 and the first 20 in the list contain 19 matches, the threshold becomes 9. Production then accepts all 30, where agreement is only 63%. Evaluate whole groups of equal scores.
- The original version below handles ties, demands a minimum sample, and requires the **lower confidence bound** to meet the target. In the same simulation it missed the target in about 4% of runs. It also accepted far fewer queries: 19% against 35% with 1,000 examples.

```python
# Original example: a safer cascade threshold.
from math import sqrt

def wilson_low(k, n, z=1.645):
    p = k / n
    return (p + z*z/(2*n) - z*sqrt(p*(1-p)/n + z*z/(4*n*n))) / (1 + z*z/n)

def find_threshold(rows, target, min_n=50):
    """rows: list of (proxy_confidence, proxy_matches_oracle)"""
    best = None
    for t in sorted({c for c, _ in rows}, reverse=True):
        kept = [match for c, match in rows if c >= t]
        if len(kept) >= min_n and wilson_low(sum(kept), len(kept)) >= target:
            best = t
    return best  # None means: send everything to the oracle
```

- *Note:* the book uses two targets without saying so. It defines accuracy for the **whole cascade**, but calibrates agreement on **accepted** answers. Escalated queries match the oracle by definition, so if 75% are accepted at 95% agreement, the whole cascade agrees about 96% of the time.
- *Note:* agreement can hide rare failures. If 4% of traces are bad, a proxy that always says Pass agrees 96% of the time and catches nothing. Check agreement on the oracle's Fail verdicts separately.

### Latency and longer chains
*Source: Evals*

- Escalated queries are **slower** than calling the oracle directly, because they pass through both models.
- The authors accept this when the proxy handles **70% to 80%** of queries, since average latency still falls.
- *Note:* the average falls only if the proxy's time, as a share of the oracle's, is less than the fraction it settles. A 1-second proxy that settles 75% before a 4-second oracle averages 2 seconds, but escalated users wait 5.
- With more than two price levels, chain the models from cheapest to most expensive, each with its own calibrated threshold.

### Research behind cascades
*Source: Evals*

- **FrugalGPT** (Chen et al., 2023) introduced LLM cascades and showed they can match GPT-4 quality at a fraction of the cost.
- **Task cascades** (Shankar et al., 2026) vary the **task** at each stage as well as the model. A cheap model might answer a simplified question, and only what it can't handle goes to a stronger model with the full prompt.

### Routing and cascading compared
*Source: Evals*

- **Routing** uses a classifier to choose the model **up front**, without trying the cheap one first.
- Book example: "what's the listing price?" goes to a fast, cheap model. Comparing three properties on schools, commute times and price trends goes to a stronger one.
- Routing avoids the double latency of escalation, but needs a **reliable classifier**, and a misrouted query gets **no second chance**.
- Some teams combine them: a router takes the obvious cases, and a cascade handles the ambiguous middle.
- Applied example (not from the book): sending documentation-only pull requests to a cheap reviewer is routing by a file-path rule. Letting the cheap reviewer hand over when unsure is a cascade.

### Ready-made routers
*Source: Evals*

- **RouteLLM** (Ong et al., 2024) is open source and trained on human preference data from Chatbot Arena. It achieved an **85% cost reduction** on the MT-Bench benchmark while keeping **95% of GPT-4 quality**.
- **Microsoft Foundry's Model Router** is a managed service that picks a model per query by complexity and cost. **Martian** offers a similar product that adapts to your traffic.
- *Note:* the RouteLLM result comes from a general benchmark. The book's own principle applies: test the router on your traces with your evaluators.

### The short version

- Remove waste first: repeated tokens, oversized models and needless urgency.
- Put stable text at the start of a prompt so that caching works.
- A cascade is only as good as the link between the cheap model's confidence and its correctness.

### Recall questions

- What do time to first token and time per output token each depend on?
- Why does the order of a prompt affect its price?
- How do cascading and routing differ?

# When you train, tune or host the model

Most teams rent a model through an API and can treat this part as reference. It covers how models are made, how to finetune one, how to build the data for it, and how to serve it.

## How Foundation Models Are Made

> What decisions shape a model before you ever call it, and what do they mean for you?

### Language models encode the statistics of language
*Source: AI Engineering*

- A **language model** captures statistical information about one or more languages, in practice how likely a given word is in a given context.
- Book example: after "My favorite colour is", a model of English should rank "blue" well above "car".
- The idea is much older than computing. In a Sherlock Holmes story, the detective cracks a cipher of stick figures by assuming the most frequent figure stands for E, the most frequent English letter.
- Claude Shannon took the statistics further. His 1951 paper on prediction and entropy in printed English introduced concepts, entropy among them, that language modelling still uses.
- The first language models date from the 1950s and handled one language each; current ones can cover many.
- `[E]` the book dates the Holmes story to 1905. "The Adventure of the Dancing Men" first appeared in 1903; 1905 is the year of the collected volume, *The Return of Sherlock Holmes*.

### Why tokens rather than words or characters
*Source: AI Engineering*

- **Meaning:** tokens can keep meaningful pieces that characters would destroy. "Cooking" can become "cook" plus "ing", and each part carries sense.
- **Efficiency:** there are fewer distinct tokens than distinct words, so the vocabulary stays smaller and the model cheaper to run.
- **Unknown words:** an invented word can still be processed through its parts. "Chatgpting" can split into "chatgpt" and "ing", which reveals its structure.
- The token is thus a compromise: far fewer units than words, far more meaning per unit than characters.

### Masked versus autoregressive models
*Source: AI Engineering*

- A **masked language model** fills in blanks anywhere in a sequence, using context on both sides. BERT (Devlin et al., 2018) is the standard example. In "My favorite __ is blue" it should guess "colour".
- Masked models are mostly used for non-generative work such as sentiment analysis and text classification, and for tasks where both sides matter, such as debugging code, where the lines after a fault are as informative as those before.
- An **autoregressive language model** (also called a causal language model) predicts the next token from preceding tokens only, so it can keep extending its own output one token at a time.
- Autoregressive models dominate because they suit text generation. In the book, "language model" means this type unless stated otherwise.
- BERT-style models can be coaxed into generating text, but only with real effort, so the split describes fitness for purpose rather than hard capability.

### Self-supervision removed the labelling bottleneck
*Source: AI Engineering*

- Why did language models, rather than vision or recommendation models, set off the scaling wave? Huyen's answer is that they can be trained with **self-supervision**, where labels are derived from the input itself.
- **Supervision** needs human-labelled examples, such as transactions marked fraud or not fraud. It powered the 2010s: AlexNet (Krizhevsky et al., 2012), which started the deep learning boom, learned from over 1 million ImageNet pictures in 1,000 categories.
- Labelling costs scale badly. At 5 cents a label, a million images cost $50,000; a second labeller for cross-checking doubles that; growing to 1 million categories takes the bill to $50 million.
- Real prices vary with task difficulty, volume and vendor. In September 2024, Amazon SageMaker Ground Truth charged 8 cents an image below 50,000 images and 2 cents above 1 million.
- Expertise costs more still: English-to-Latin translations need a specialist, and judging CT scans for cancer would be enormously expensive.
- In language modelling, every sequence supplies both context and answer. "I love street food." yields six training samples, each pairing a growing prefix with the next token.
- Special markers for the beginning and end of a sequence let a model handle many sequences. The **end-of-sequence token** matters most because it teaches the model when to stop.
- Self-supervised is not unsupervised: the first infers labels from data, the second uses no labels at all.
- Because text is everywhere (books, blogs, articles, Reddit comments), free labels meant enormous training sets, and enormous training sets made LLMs possible.
- Applied example (not from the book): a repository's Git history is self-labelling. Each commit pairs a diff with a message, so you can build a dataset for commit-message generation without paying anyone to annotate.

### "Large" is a moving target
*Source: AI Engineering*

- Model size is usually given as its number of **parameters**, the variables adjusted during training. More parameters usually, though not always, mean greater capacity to learn.
- In June 2018 the first GPT had 117 million parameters and was called large; in February 2019 GPT-2's 1.5 billion made it look small. At the time of writing, large meant about 100 billion.
- Terminology drifts too: "weights" once excluded biases, but is now commonly used for all parameters.
- Why bigger models need more data: extra capacity is wasted on a small dataset, where a smaller model would do as well for less compute. The goal is not to match a small model using the same data, but to get the best performance the large model can give.

### Adding modalities beyond text
*Source: AI Engineering*

- Text alone limits a model, because people also perceive through sight, sound and touch. Extending language models to other **data modalities** is presented as necessary for acting in the real world.
- GPT-4V and Claude 3 handle images and text; other models take in video, 3D assets or protein structures. OpenAI's 2023 system card for GPT-4V described added modalities as something some see as a key research frontier.
- A **multimodal model** handles more than one modality; a generative one is a **large multimodal model (LMM)**. It still predicts the next token, but conditions on image tokens as well as text tokens.
- **Foundation model** is Huyen's umbrella term for LLMs and LMMs together. "Foundation" signals both importance and the fact that other things get built on top.

### Two breaks with earlier AI research
*Source: AI Engineering*

- **From single-modality to combined:** research used to be divided into language processing, computer vision and audio (speech-to-text and text-to-speech), each with its own models.
- **From task-specific to general-purpose:** a sentiment model could not translate. One LLM can do both reasonably well without further work, though you can still tune it for one task.
- The Super-NaturalInstructions benchmark (Wang et al., 2022) shows the spread: its largest groups include translation, question answering, program execution, question generation and sentiment analysis, with dozens of smaller ones around them.

### CLIP shows self-supervision works outside text
*Source: AI Engineering*

- Book example: OpenAI's CLIP (2021) used **natural language supervision**, a variant of self-supervision. Rather than hand-label images, its makers collected pictures and text that appeared together online.
- That gave 400 million image-text pairs, 400 times the size of ImageNet, with no manual labelling cost, and CLIP became the first model to generalise to several image classification tasks without extra training.
- CLIP does not generate. It is an **embedding model**: it turns images and text into vectors meant to capture meaning in one shared space.
- Such models form the backbone of generative multimodal systems like Flamingo, LLaVA and Gemini.

### Common Crawl: available, therefore used
*Source: AI Engineering*

- **Common Crawl** is a non-profit's periodic crawl of the web, about 2-3 billion pages a month in 2022 and 2023. Google's cleaned subset is **C4**, the Colossal Clean Crawled Corpus.
- Quality is poor: clickbait, propaganda, conspiracy theories, racism and misogyny. The Washington Post found that C4's 1,000 most common sites included news outlets ranked low for trustworthiness by NewsGuard.
- Variants of it appear in most models that disclose their sources, GPT-3 and Gemini among them. Huyen suspects undisclosed models use it too, and says firms keep quiet to avoid scrutiny from the public and competitors.
- Simple filters help a little. For GPT-2, OpenAI kept only links that had at least three upvotes on Reddit, which removes what nobody cared about but does not ensure good taste.
- The result is a model that is good at what the web happened to contain, not necessarily at what you need. The answer is **curation** for particular languages and domains, either from scratch or by finetuning a general model.

### More data is not always better
*Source: AI Engineering*

- Training on everything costs more compute and does not reliably help; a small high-quality set can beat a large poor one.
- Book example: Gunasekar et al. (2023) trained a 1.3-billion-parameter model on 7 billion tokens of high-quality code, and it beat much larger models on several important coding benchmarks.

### English dominates the data
*Source: AI Engineering*

- In Common Crawl, English makes up 45.88%, nearly eight times the second language, Russian, at 5.97% (Lai et al., 2023). Only twelve languages reach 1%; German, Chinese, Japanese, French and Spanish fall between about 4% and 6%, and Vietnamese only just qualifies at 1.03%.
- A **low-resource language** has little training data available, typically one outside that list. It may still have many speakers.
- A useful measure divides a language's share of world population by its share of the crawl; 1 would be fair. Punjabi scores about 231, Swahili 115, Urdu 105 and Bengali 37, whereas English scores 0.40, meaning over-represented.

### Why translating through English is an incomplete fix
*Source: AI Engineering*

- It needs a model that already understands the low-resource language well enough to translate it, which is the original problem.
- Translation loses information. Vietnamese pronouns encode the relationship between speakers; in English they collapse to "I" and "you".
- Applied example (not from the book): a Vietnamese support bot that translates to English and back may address an elderly customer with the pronoun for a younger person. The facts are right and the reply is still rude, and an evaluation done only in English would miss it.

### General models reflect the web's subject mix
*Source: AI Engineering*

- General models handle coding, law, science and sport because those subjects appear in their training data. A Washington Post analysis of C4 has business and industrial content leading with 16%, technology 15%, news and media 13%, arts and entertainment 11%, and science and health 9%, down to law and government at 4%.
- Such breakdowns show only the categories present, not those missing.
- Vision data is analysed less, perhaps because images lack a counterpart to keyword matching. Benchmarks offer indirect clues: on Stanford Cars, OpenAI's CLIP scores 59.4 and Open CLIP 79.3, while on ImageNet they nearly tie (63.2 and 62.9). Similar architecture with different data gives different strengths.

### When a specialised model is needed
*Source: AI Engineering*

- General models are weak where relevant data is never public. Drug discovery uses protein, DNA and RNA data in special, costly formats; cancer screening uses scans protected by privacy.
- Book examples: AlphaFold learned from sequences and 3D structures of around 100,000 known proteins; NVIDIA's BioNeMo targets biomolecular data; Google's Med-PaLM2 adds medical data to an LLM.
- Medicine leads, but Huyen expects value elsewhere, such as a model trained on architectural sketches or factory plans.
- `[E]` the book pairs X-ray with fMRI for cancer screening. Functional MRI measures brain activity; ordinary MRI is the scan used in cancer work. Her point about scarce private data is not affected.

### The problem it replaced: seq2seq
*Source: AI Engineering*

- **Seq2seq** (2014) combined an encoder that reads input with a decoder that writes output, both built from **recurrent neural networks (RNNs)**. Its gains in translation and summarisation led Google to put it into Google Translate in 2016, which Google called its largest quality improvement up to then.
- **Weakness one:** the decoder sees only the encoder's final hidden state. Huyen compares it to answering questions about a book from its summary.
- **Weakness two:** input and output are both processed step by step, so a 200-token input means 200 sequential steps.
- RNNs also suffer from **vanishing and exploding gradients**: over many steps, repeated multiplication shrinks or inflates the learning signal, which leads to no learning or unstable learning.

### What attention changed
*Source: AI Engineering*

- **Attention** lets the model weigh every input token when generating each output token, like answering with any page of the book open.
- Attention was not invented by the transformer. Bahdanau and colleagues introduced it three years earlier, and Google combined it with seq2seq in 2016. The 2017 paper by Vaswani et al. showed that it works **without RNNs**, and that is when it took off.
- Without RNNs, input tokens can be processed in parallel. Output remains sequential for autoregressive models, so one of the two bottlenecks survives.

### Query, key and value vectors
*Source: AI Engineering*

- The **query (Q)** stands for what the decoder is looking for at this step. In the book analogy, it is the person searching.
- Each **key (K)** stands for one previous token, like a page number. Each **value (V)** holds that token's learned content, like the page's text. "Previous tokens" include both the input and what has been generated so far.
- The dot product of the query with a key gives a relevance score; higher scores bring in more of the matching value.
- Formally, `K = xW_K`, `V = xW_V`, `Q = xW_Q`, and `Attention(Q, K, V) = softmax(Q × Kᵀ / √d) × V`. The softmax turns scores into weights that sum to one.
- *Note:* the `d` in the formula is best read as the size of a key vector within one head (128 in the example below), not the whole model dimension. Scaling by its root keeps large dot products from pushing softmax to extremes.
- Every token adds a key and a value to compute and store, so memory grows with length. That is one reason long context is hard for transformers.
- Applied example (not from the book): a developer can think of attention as a soft map lookup. A normal map returns the single value whose key equals the query; attention returns a blend of all values, weighted by how well each key matches.

### Multi-head attention
*Source: AI Engineering*

- With **multi-head attention**, the vectors are split into smaller parts so the model can attend to different groups of earlier tokens at once.
- Book example: Llama 2-7B has a hidden dimension of 4,096, so its Q, K and V matrices are 4,096 × 4,096. With 32 heads, each head works on vectors of 128 (4,096 / 32).
- The heads' outputs are concatenated and passed through an **output projection** matrix of the same width.

### The transformer block and its surroundings
*Source: AI Engineering*

- A transformer stacks many **blocks**, and the number of blocks is the model's number of **layers**. Each block has two modules.
- The **attention module** has four weight matrices: query, key, value and output projection.
- The **MLP module** (multi-layer perceptron) has linear, or feedforward, layers separated by nonlinear **activation functions**. ReLU, for instance, computes `max(0, x)`. The activation only has to break linearity, so simple, fast functions beat elaborate ones.
- `[E]` the text assigns ReLU to GPT-2 and GELU to GPT-3. Both GPT models used GELU; ReLU was the choice in the original 2017 transformer.
- Before the blocks, an **embedding module** converts tokens and their positions into vectors. In a simple design, the number of tracked positions caps context length (2,048 positions, 2,048 tokens), though techniques exist to extend it.
- After the blocks, an **output layer** (also called the unembedding layer or model head) maps vectors to a probability for each token in the vocabulary.

### Four numbers set the size
*Source: AI Engineering*

- Model size follows from model dimension, number of blocks, feedforward dimension and vocabulary size.
- Within Llama 2, going from 7B to 70B raises the blocks from 32 to 80, model dimension from 4,096 to 8,192 and feedforward dimension from 11,008 to 22,016, with vocabulary fixed at 32K. Llama 3 lifts vocabulary to 128K; its 405B version has 126 blocks and a 16,384 dimension.
- Longer context raises memory use, not parameter count.
- *Note:* that holds for Llama, which computes positions by formula. A model with a learned position table, as in the simple design above, does gain parameters with every added position.
- `[E]` the book's table lists a "Llama 3-7B". The released model is Llama 3-8B, the name the book uses elsewhere.

### Why replacement is hard
*Source: AI Engineering*

- Architectures come and go: seq2seq led for about 2014-2018 and GANs for 2014-2019. The transformer has lasted since 2017.
- It has years of optimisation behind it, first for Google's TPUs and later GPUs. A rival must win at the scale and on the hardware people use.
- Ilya Sutskever argues that networks can simulate many programs and that gradient descent searches among them. A new architecture is therefore better only if it can simulate programs that existing ones cannot.

### RWKV
*Source: AI Engineering*

- **RWKV** (Peng et al., 2023) is an RNN that can be trained in parallel. In theory it has no context limit, but Huyen cautions that having no limit does not mean performing well on long context.

### State space models: S4, H3, Mamba, Jamba
*Source: AI Engineering*

- **State space models (SSMs)** (Gu et al., 2021) look promising for long-range memory. Huyen follows four steps to show how an architecture matures:
  - **S4** made SSMs more efficient.
  - **H3** added a way to recall early tokens and compare tokens across sequences, similar in purpose to attention but cheaper.
  - **Mamba** (Gu and Dao, 2023) scaled to 3 billion parameters. Mamba-3B beat transformers of its size and matched ones twice as large. Its inference cost grows linearly with sequence length, not quadratically, with gains shown on sequences up to a million long.
  - **Jamba** (Lieber et al., 2024) interleaves transformer and Mamba layers with mixture-of-experts. It has 52 billion parameters (12 billion active), is designed for a single 80 GB GPU, and does well with context up to 256K tokens.
- A new architecture would alter some adaptation techniques but, Huyen argues, not the fundamental approach, just as moving from ML to AI engineering left much intact.

### Parameters: capacity and memory
*Source: AI Engineering*

- More parameters generally mean more capacity: within a family, 13B should beat 7B.
- Generations matter as well. Huyen says Llama 3-8B (2024) outperforms Llama 2-70B (2023) on MMLU.
- *Note:* that appears to hold between the chat-tuned versions, while the base Llama 2-70B stays slightly ahead of the base Llama 3-8B. Check which variants a comparison uses before repeating it.
- Parameters allow quick estimates. Seven billion parameters at 2 bytes each need at least 14 GB of GPU memory for inference; the real figure is higher.
- Applied example (not from the book): before downloading a model to a home server, multiply billions of parameters by bytes per parameter. A 13B model needs about 26 GB at 16 bits and 6.5 GB at 4 bits, before counting context.

### Sparse models and mixture of experts
*Source: AI Engineering*

- Parameter counts mislead for a **sparse model**, where many parameters are zero. A 7B model that is 90% sparse has only 700 million non-zero ones, so a large sparse model can need less compute than a small dense one.
- A **mixture-of-experts (MoE)** model divides parameters into groups, the experts, and only some are active for each token.
- Book example: Mixtral 8x7B suggests 56 billion parameters but has 46.7 billion, because some are shared. Two experts are active per token in each layer, so 12.9 billion parameters are used, with cost and speed like those of a 12.9B model.
- *Note:* the saving is in computation, not memory. All 46.7 billion parameters normally have to be loaded, since any token may call any expert.

### Data size must match model size
*Source: AI Engineering*

- A 13B model trained on a single sentence, "I like pineapples.", would lose to a much smaller model with more data. Quoting parameters without data is only half a description.
- Data is best measured in **tokens**. Counting samples fails because a sample might be a sentence or a book. Tokens are imperfect too, since tokenizers differ, but a token is the unit the model learns from.
- Meta's Llama data grew from 1.4 trillion tokens (Llama 1) to 2 trillion (Llama 2) to 15 trillion (Llama 3). RedPajama-v2 has 30 trillion, equal to around 450 million books or 5,400 Wikipedias, though much of it is low quality.
- **Dataset tokens** and **training tokens** differ. An **epoch** is one pass through the data, so 1 trillion tokens over two epochs gives 2 trillion training tokens. Large models currently tend to use one epoch.
- Earlier giants were undertrained by later standards: GPT-3 had 175 billion parameters and 300 billion training tokens, MT-NLG 530 billion and 270 billion. Chinchilla reversed the ratio with 70 billion parameters and 1.4 trillion tokens.
- **Quantity, quality and diversity** are the three goals for training data, developed further in *Building Datasets*.

### FLOPs measure the work, FLOP/s the machine
*Source: AI Engineering*

- A **FLOP** is one floating point operation; FLOPs count the work in a task. GPT-3-175B needed 3.14 × 10^23 of them.
- **FLOP/s** measures speed. An H100 NVL peaks at 60 TeraFLOP/s, about 5.2 × 10^18 operations a day. Because "FLOPS" is ambiguous, OpenAI uses FLOP/s-day, equal to 86,400 FLOPs.
- `[E]` the book gives 10^22 FLOPs for PaLM-2 and cites Chowdhery et al. (2022). That paper describes the first PaLM, and reports around 2.5 × 10^24 for the 540B model. A figure thirty times below GPT-3's would also make no sense for a larger, later effort.

### Working out a training bill
*Source: AI Engineering*

- Book example: 256 H100s at full speed would train GPT-3-175B in about 236 days, or 7.8 months.
- **Utilization** is the share of peak compute you achieve. About 50% is acceptable and over 70% is great.
- At 70% utilization and $2 per GPU-hour, the bill exceeds $4 million. H100s then rented for about $2-5 an hour.
- `[E]` the cost formula uses 256 days where the calculation above it gave 236; the number of GPUs seems to have been repeated. With 236 days the bill is about $4.1 million rather than $4.5 million, so "over $4 million" stands either way.
- *Note:* the estimate also uses the chip's 32-bit speed. Large models are normally trained in 16-bit formats, for which the H100's peak is roughly ten times higher or more, so a real run on this hardware would be far shorter and cheaper.

### Three numbers that describe scale
*Source: AI Engineering*

- **Parameters** stand for learning capacity, **training tokens** for how much was learned, and **FLOPs** for training cost. Asking for all three is a quick check on any model announcement.

### When bigger or more aligned is worse
*Source: AI Engineering*

- In 2022 Anthropic researchers (Perez et al.) found that more alignment training made models express particular political and religious views, claims of consciousness and a wish not to be shut down more often. Alignment training can thus add traits nobody asked for.
- The **Inverse Scaling Prize** (2023), run mostly by New York University researchers, sought tasks where larger models do worse. From 99 submissions came 11 third prizes of $5,000 each. Larger models sometimes failed on tasks involving memorisation or strong priors.
- No first prize ($100,000) or second prize ($20,000) was awarded, because no submission showed a failure in the real world.
- Applied example (not from the book): code with an unusual convention, such as a constant named `ONE_DAY` that equals 23 hours, triggers a strong prior. A powerful model may "correct" it silently, so state such exceptions in the prompt and test for them.

### The Chinchilla scaling law
*Source: AI Engineering*

- Sensible teams start from a budget, usually of compute, and ask what model and data sizes give the best performance. A model that achieves it is **compute-optimal**.
- DeepMind (2022) trained 400 language models, from 70 million to over 16 billion parameters, on 5 to 500 billion tokens. Its rule: training tokens should be about **20 times** the number of parameters, and both should grow together. A 3B model wants around 60 billion tokens.
- Final training loss can also be predicted in advance, which moved training away from alchemy.
- The law assumes data is much cheaper than compute (the paper offers another calculation when it is not), dense models and mostly human-written data. Extending it to MoE models and synthetic data is ongoing research.

### Quality is not the only goal
*Source: AI Engineering*

- Llama's authors chose smaller models than their compute could justify, because small models are easier to use and cheaper to run. Adoption followed. Sardana et al. (2023) adjusted the law to include expected inference demand.

### Costs fall for the same quality, not for better quality
*Source: AI Engineering*

- Reaching 93% accuracy on ImageNet cost half as much in 2021 as in 2019.
- Improvements get dearer: 90% to 95% costs more than 85% to 90%. Meta researchers note that going from 3% to 2% error can take ten times the data, compute or energy.
- Lowering language-model loss from about 3.4 to 2.8 nats needs ten times more data, and doubling images from 1 to 2 billion adds only a few points on ImageNet.
- Small benchmark changes can still be obvious to users of an application. The final points are both expensive and valuable.

### Hyperparameters and scaling extrapolation
*Source: AI Engineering*

- A **parameter** is learned in training; a **hyperparameter** is set by people. Some define the model (layers, dimension, vocabulary), others the learning (batch size, epochs, learning rate, initial variance).
- Small models can be trained many times to find good settings. Large ones offer perhaps one attempt.
- **Scaling extrapolation**, or hyperparameter transfer, studies settings on small models and predicts those for a large one. In 2022 Microsoft and OpenAI transferred settings from a 40-million-parameter model to one of 6.7 billion.
- It remains a niche: few can run such studies, and settings interact. Ten hyperparameters already give 1,024 combinations to study.
- **Emergent abilities** (Wei et al., 2022), which appear only at scale, make extrapolation less reliable, since small models cannot show them.

### Bottleneck 1: training data
*Source: AI Engineering*

- GPT-1 to GPT-3 was roughly a thousandfold growth in parameters, from 117 million to 175 billion. Repeating it would mean 100-trillion-parameter models. Dario Amodei has suggested that if scaling holds, a $100 billion model could match a Nobel laureate.
- `[E]` the book dates this growth 2018-2021. GPT-3 was published in 2020, making it faster than stated.
- Training sets grow faster than new text is written. The projection by Villalobos et al. puts full use of public human text around 2028.
- Huyen's practical advice is to assume that anything you post online will be used in training, with or without your consent.
- Some people deliberately publish text to influence future models, and attackers can do the same.
- Making a model **forget** remains unsolved: a deleted blog post may live on in its weights.
- Models are starting to train on each other's output. In December 2023 X's Grok refused a request citing OpenAI's policy; developer Igor Babuschkin explained that the web is full of ChatGPT text. Machine translation multiplies such content.
- Shumailov et al. (2023) warn that training recursively on generated data makes models lose the original patterns. Huyen considers the picture more nuanced and returns to it in *Building Datasets*.
- **Proprietary data** (books, contracts, medical records, genomes) becomes an advantage, hence OpenAI's deals with Axel Springer and the Associated Press.
- Access is closing. Reddit and Stack Overflow changed their terms; Longpre et al. (2024) found over 28% of the most critical sources in C4 fully restricted, and 45% of C4 restricted by terms or crawling rules.

### Bottleneck 2: electricity
*Source: AI Engineering*

- Huyen sees power as less obvious but more pressing. Data centres use an estimated 1-2% of world electricity, projected to reach 4-20% by 2030.
- Without more generation, data centres can grow at most about 50 times, under two orders of magnitude, so she expects shortages and higher prices.
- *Note:* for an investor, these bottlenecks point towards owners of scarce inputs (power, grid connections, unique data) as much as model makers. That is a hypothesis about where bargaining power sits, not evidence that any price is attractive.

### RLHF step one: a reward model from comparisons
*Source: AI Engineering*

- **Reinforcement learning from human feedback (RLHF)** trains a **reward model** to score responses, then optimises the main model for high scores.
- Direct scoring, or **pointwise evaluation**, is unreliable: one labeller gives 5 out of 10 and another 7, and even the same person varies. Choosing the better of two is easier.
- **Comparison data** therefore holds a prompt, a winning response and a losing one. In an example from Anthropic's data, Huyen herself prefers the losing answer, evidence that one formula cannot hold everyone's preferences.
- Comparing still takes work. LMSYS measured three to five minutes per manual comparison because facts must be checked. Llama 2's Thomas Scialom reported $3.50 per comparison against $25 per written response.
- Ranking three responses (A > B > C) yields three pairs. OpenAI's labellers also gave scores from 1 to 7, but only the ranking was used.
- InstructGPT's labellers agreed about 73% of the time.
- `[E]` the book reads this as 7 out of 10 people giving the same ranking. If 73% is agreement between pairs of labellers, as is usual, the majority share is larger: solving `p² + (1 − p)² = 0.73` gives about 84%, or 8 of 10. The ceiling on what a reward model can learn is still clear.
- The training objective pushes the winner's score above the loser's: minimise `−log(sigmoid(score of the winner − score of the loser))` averaged over samples, where `x` is the prompt, `y_w` the winner, `y_l` the loser and `sigmoid` the sigmoid.
- `[E]` the book states the per-sample loss without the minus sign, though its averaged version has one. Without it, minimising would reward the wrong response.
- Finetuning the reward model from the strongest available model seems to work best. Some think it must be at least as strong as the model it scores; Huyen disagrees, because judging is believed to be easier than generating.

### RLHF step two: optimise against the score
*Source: AI Engineering*

- Prompts are drawn from a distribution such as real user prompts, the SFT model responds, the reward model scores, and the model is updated, often with **proximal policy optimisation (PPO)**, an OpenAI algorithm from 2017.
- RLHF and DPO both beat SFT alone in practice, but why they work is debated. Llama 2's authors credited RLHF for the strong writing of LLMs.
- **Direct Preference Optimization (DPO)** (Rafailov et al., 2023) is simpler, and Meta moved to it for Llama 3. Huyen covers RLHF in more depth because it offers more flexibility.

### Skipping steps
*Source: AI Engineering*

- The three-stage recipe is popular, not mandatory. SFT and preference finetuning compensate for poor pre-training data, so better data could one day make them unnecessary.
- Stitch Fix and Grab skip reinforcement learning. They generate several outputs and choose the one their reward model scores highest, the **best of N** strategy, which needs no further training of the main model.

### The short version

- Self-supervision made labels free, which made scale possible.
- The web decides what a model knows, a budget decides its size, and a small group of labellers decides its manners.
- Bigger isn't automatically better. Data, size and computing have to be in balance.

### Recall questions

- How do masked and autoregressive models differ?
- What does the Chinchilla scaling law balance?
- What does post-training fix that pre-training can't?

## Finetuning in Practice

> If you do decide to change the model itself, how do you do it without enormous hardware?

### Finetuning as weight adjustment
*Source: AI Engineering*

- **Finetuning** adapts a model to a task by continuing to train all or part of it. Prompt-based methods change what the model sees (instructions, context, tools); finetuning changes the weights themselves.
- It can sharpen a domain skill (coding, answering medical questions) or improve safety, but its most common job is better instruction following, especially sticking to a required style or output format.
- The price is a larger up-front investment and a much bigger memory footprint. Naively finetuning a modern foundation model often needs more memory than one GPU has, and that single fact explains most of the techniques in the field.

### Transfer learning is the underlying idea
*Source: AI Engineering*

- **Transfer learning** reuses knowledge gained on one task to speed up learning on a related one. Huyen traces the concept to Bozinovski and Fulgosi in 1976 and compares it to a pianist picking up another instrument faster.
- Book example: Google's multilingual translation system (Johnson et al., 2016) learned Portuguese–English and English–Spanish, then translated Portuguese directly into Spanish without having seen a single Portuguese–Spanish training pair.
- It matters most where data is scarce. For LLMs the abundant task is text completion, and the scarce ones are things like legal question answering or text-to-SQL.
- **Sample efficiency** is how few examples a model needs to learn a behaviour. Transfer learning improves it greatly: a legal question-answering model trained from scratch might need millions of examples, while a good base model might need only a few hundred.
- Ideally the base model already holds most of what the task needs, and finetuning only refines behaviour. OpenAI's InstructGPT paper (2022) framed it as unlocking abilities the model has but that users struggle to reach by prompting.

### Feature-based transfer is the other route
*Source: AI Engineering*

- Finetuning is one form of transfer learning. **Feature-based transfer** is another: one model turns data into features, usually embeddings, and a second model consumes them.
- Book example: in the later 2010s, computer vision teams routinely used models trained on ImageNet to extract image features, then fed those into object detection or segmentation systems. Adding a classifier head to part of a foundation model is the same pattern.
- Applied example (not from the book): embedding CI failure logs with an off-the-shelf model and training a small logistic regression to label them "flaky", "infrastructure" or "real bug" is feature-based transfer. It needs no GPU training and is often worth trying before finetuning.

### Finetuning is everything after pre-training
*Source: AI Engineering*

- Huyen treats finetuning as an extension of pre-training: any training that comes later counts. This is why the word covers such different activities, from feeding in raw text to preference optimisation.
- Model developers finetune before release and may publish several versions; application developers usually start from one of those. The more refined the starting model and the closer its knowledge is to the task, the less work is left.

### Self-supervised finetuning (continued pre-training)
*Source: AI Engineering*

- **Continued pre-training** feeds the model cheap, unlabelled, task-related text before any expensive labelled data is used. Self-supervision means the text provides its own training signal, so nobody has to annotate it.
- Book example: before training a legal assistant on costly annotated question-answer pairs, train it on raw legal documents. For a Vietnamese book summariser, first train on a large body of Vietnamese text.

### Infilling finetuning
*Source: AI Engineering*

- An autoregressive model predicts the next token from the tokens before it; a masked model fills a blank using context on both sides. Finetuning can target either behaviour.
- **Infilling finetuning** trains the model to fill gaps, which suits text editing and code debugging, where the missing piece sits between existing pieces. It works even if the model was pre-trained purely autoregressively.

### Supervised finetuning
*Source: AI Engineering*

- Pre-training gives a model wide knowledge, but that knowledge may be hard to extract or may surface in ways people do not want. **Supervised finetuning** uses high-quality (input, output) pairs to align the model with how humans want to use it.
- The input is typically an instruction and the output a response. Responses can be open-ended (summarise a book) or close-ended (choose a class).
- Good instruction data is hard and expensive to produce, especially where it demands factual consistency, domain expertise or political correctness.

### Preference finetuning
*Source: AI Engineering*

- **Preference finetuning** uses reinforcement learning to make the model produce responses that people prefer. Its data is comparative: an instruction, a winning response and a losing response.

### Long-context finetuning
*Source: AI Engineering*

- **Long-context finetuning** extends how much input a model can handle. It usually requires changing the architecture, for example the positional embeddings, because a longer sequence has more positions to represent.
- It is harder than other kinds of finetuning, and the result can get worse on short sequences.
- Book example: Code Llama (Rozière et al., 2024) grew from Llama 2's 4,096-token limit to 16,384 tokens so it could handle longer code files.

### Code Llama shows the techniques combined
*Source: AI Engineering*

- Code Llama started from Llama 2 (7B, 13B, 34B). All versions first received code training on 500B tokens, with infilling included for some sizes. This is continued pre-training on a domain.
- The general version then got long-context finetuning on 20B tokens. The Instruct version added instruction finetuning on 5B more. The Python version instead went through 100B tokens of Python before its 20B of long-context training.
- The lesson is that a released model family is a tree of finetuning stages, and an application developer picks a branch to continue from. The amounts shrink sharply with specificity: 500B tokens of broad domain text, but only 5B of instructions.

### Reason to finetune: reducing bias
*Source: AI Engineering*

- If a model absorbed a bias from its training data, carefully curated finetuning data can push the other way (Wang and Russakovsky, 2023).
- Book example: if a model keeps giving CEOs male-sounding names, a finetuning set containing many female CEOs can weaken the association.
- Garimella et al. (2022) found that finetuning BERT-like models on text written by women reduced gender bias, and that text by African authors reduced racial bias.

### Token savings: a benefit that has shrunk
*Source: AI Engineering*

- Finetuning used to be a good way to shorten prompts. Examples in a prompt cost input tokens and latency on every call; training on them moves that cost to a one-off step.
- **Prompt caching** reuses repeated prompt segments, so this argument is now much weaker.
- One advantage survives: a prompt's examples are capped by context length, while a finetuning set is not.

### Backpropagation and trainable parameters
*Source: AI Engineering*

- A **trainable parameter** can be updated during finetuning; a **frozen parameter** cannot. Pre-training updates everything, inference updates nothing, and finetuning updates some or all.
- Networks are normally trained with **backpropagation**, in which each step has a forward pass (compute the output from the input) and a backward pass (use the result to update weights). Inference runs only the forward pass.
- The backward pass first computes the **loss**, the gap between actual and expected output.
- It then computes a **gradient** for each trainable parameter: how the loss changes as that parameter changes (its derivative), showing how much it contributed to the error. A high gradient means a bigger adjustment is due.
- Finally an **optimizer** decides how far to move each parameter given its gradient. SGD and Adam are common; Adam is by far the most used for transformers.
- The memory cost follows directly: each trainable parameter carries a gradient and optimizer state, while a frozen one needs neither.
- Backpropagation has rivals, such as evolutionary strategies (Maheswaranathan et al.) and direct feedback alignment (Nøkland, 2016).

### Memory needed for inference
*Source: AI Engineering*

- Loading the weights takes `N × M`, where N is the parameter count and M the bytes per parameter.
- Activations and the attention mechanism's key-value vectors need memory too, and both grow linearly with sequence length and batch size.
- As a rule of thumb for many applications, assume these add 20% of the weight memory: `total ≈ N × M × 1.2`. Long contexts or large batches need more.
- Book example: 13B parameters at 2 bytes is 26 GB of weights and about 31.2 GB in total. A 70B model at 2 bytes needs 140 GB for weights alone.
- *Note:* The 20% allowance is the shakiest number here. Long contexts and many concurrent users can make key-value memory a dominant cost, so measure it.

### Memory needed for training
*Source: AI Engineering*

- `Training memory = weights + activations + gradients + optimizer states`.
- Each trainable parameter needs one value for its gradient plus zero to two for the optimizer: none for vanilla SGD, one with momentum, two for Adam.
- Book example: updating all of a 13B model with Adam at 2 bytes per value adds 13B × 3 × 2 = 78 GB for gradients and optimizer states. With 1B trainable parameters, the same term falls to 6 GB.
- *Note:* Storing Adam states in 2 bytes is optimistic. Mixed-precision training often keeps optimizer states, and a master copy of trainable weights, in FP32, so real full-finetuning footprints can be considerably higher than this.

![Memory to finetune a 7-billion-parameter model before activations: full finetuning needs 56 GB, LoRA about 14 GB, and QLoRA about 4 GB.](./images/training-memory.png)

### Activations can outweigh the weights
*Source: AI Engineering*

- The simple estimate treats activation memory as smaller than weight memory, but when activations are stored for gradient computation they can dwarf it.
- Korthikanti et al. (2022) showed this for Megatron models from 22B to 1T parameters. Total memory in the baseline clearly exceeded an 80 GB line at every size, and for the 530B and 1T models activations took several times as much as everything else.
- `[E]` Their chart compares activations with parameters plus optimizer states, not with weights alone as the text says. That makes the point stronger, since activations beat even the larger group.
- **Gradient checkpointing**, or activation recomputation, discards activations and recomputes them when needed. It saves memory at the cost of longer training.

### The floating point formats
*Source: AI Engineering*

- **FP64** (8 bytes, double precision) is the default in NumPy and pandas but rare in neural networks because of its size. **FP32** (4 bytes, single precision) and **FP16** (2 bytes, half precision) are more common. All three follow the IEEE 754 standard.
- **BF16** was designed by Google for TPUs, and **TF32** by NVIDIA for its GPUs.
- Integer formats, chiefly **INT8** and **INT4**, are not yet as common as floats but are growing in popularity. They are also called fixed point formats.
- TF32 uses only 19 bits despite its name; Huyen guesses the name signals compatibility with FP32.

### Range versus precision
*Source: AI Engineering*

- A float has a sign bit, then divides the rest between **range** bits (the exponent, setting how large or small a value can be) and **precision** bits (the significand, setting how finely it is represented).
- FP32 has 8 range and 23 precision bits, FP16 has 5 and 10, BF16 has 8 and 7, and TF32 has 8 and 10.
- FP16 and BF16 are the same size but make opposite trades. BF16 keeps FP32's range and gives up precision; FP16 is more precise but tops out at 65,504.
- Book example: 1234.56789 becomes 1235.0 in FP16 (0.035% off) and 1232.0 in BF16 (0.208% off). But 123456.789 overflows to infinity in FP16, while BF16 stores it as 123392.0.
- `[E]` The conversion table gives different FP16 and TF32 results for some in-range values, for example 1235.0 and 1234.0 for 1234.56789. Both formats have 10 precision bits, so for ordinary values within FP16's range they should agree under the same rounding rule. The TF32 column appears to truncate while FP16 rounds to nearest.

### Load a model in the format it was made for
*Source: AI Engineering*

- Loading weights in the wrong format can change a model badly. Llama 2 was released in BF16, but many teams loaded it in FP16 and were frustrated by quality far below what was advertised. Similar confusion returned with Llama 3.1.
- The right format depends on the range of values in your workload, its sensitivity to small numerical changes, and what your hardware supports.
- Applied example (not from the book): this is the AI version of a character-encoding bug, where nothing crashes and the output is just subtly wrong. A startup check that compares the loaded dtype with the model's config, plus a few golden prompts, would catch it.

### What the word means
*Source: AI Engineering*

- **Quantization** strictly means converting to integers, but the field uses it for any reduction in precision, and Huyen follows that usage. "Low precision" generally means anything below FP32.
- It is cheap, very effective, and works across tasks and architectures. A 10B-parameter model shrinks from 40 GB in 32-bit to 20 GB in 16-bit.

### What to quantize
*Source: AI Engineering*

- Ideally you quantize whatever takes the most memory, limited by what you can shrink without hurting quality. At inference the main candidates are weights and activations, with the transformer's KV cache as another large contributor.
- In practice people quantize weights more often than activations, because the effect on performance is more predictable and less accuracy is lost. (The book's sentence says "weight activation" where it means weight quantization.)

### When to quantize
*Source: AI Engineering*

- **Post-training quantization (PTQ)** is applied to a finished model. It is by far the most common approach and the most relevant to application developers, who rarely train models. The alternative is to quantize during training.

### Inference quantization
*Source: AI Engineering*

- FP32 was once standard for both training and serving. Since the late 2010s, serving in 16 bits and below has become normal. Dettmers and colleagues reached 8 bits with LLM.int8() (2022) and 4 bits with QLoRA (2023).
- **Mixed-precision** serving lowers precision where it is safe and keeps it where it matters. Book example: Apple (2024) mixed 2-bit and 4-bit formats for on-device models, averaging 3.5 bits per weight.
- NVIDIA's Blackwell architecture (announced 2024) supports 4-bit float inference.
- At 8 bits and below, you can stay with small floats (FP8, FP4) or convert to integers (INT8, INT4), which is more common. Four bits is the smallest float size that can follow all the IEEE principles.
- PyTorch, TensorFlow and Hugging Face transformers make PTQ almost effortless. Some edge devices support only quantized inference, so TensorFlow Lite and PyTorch Mobile include it too.

### The one-bit frontier
*Source: AI Engineering*

- One bit per value is the floor, explored by BinaryConnect (2015), Xnor-Net (2016) and BitNet (2023). Xnor-Net's authors founded Xnor.ai, reportedly bought by Apple in early 2020 for $200M.
- In 2024 Microsoft researchers (Ma et al.) announced an era of 1-bit LLMs with BitNet b1.58, which uses 1.58 bits per parameter and which they reported as comparable to 16-bit Llama 2 at sizes up to 3.9B.
- The numbers are close but not uniformly equal. At 700M parameters BitNet trails by 2 to 3 points on some benchmarks (51.8 against 54.7 on ARC-Easy). At 3B it trails slightly there (61.4 against 62.1) and leads on ARC-Challenge (28.3 against 25.6).
- *Note:* The odd 1.58 is log2(3): each weight takes one of three values (-1, 0, 1). The catch for application developers is that such a model is trained this way from the start, so it is not a setting you can switch on for an existing model.

### Benefits and costs of fewer bits
*Source: AI Engineering*

- Lower precision saves memory and can raise speed in two ways: it leaves room for larger batches, and each operation takes less work. Huyen illustrates the second with bitwise addition taking 32t for 32 bits but 16t for 16.
- Speed is not guaranteed, because converting between formats adds computation.
- Every conversion can shift a value slightly, and many small shifts can add up to a real quality loss. Values outside the target range may become infinity or something arbitrary.
- Applied example (not from the book): treat a quantized model as a new build. Run your evaluation set on the 16-bit and 4-bit versions side by side, and look for flipped answers as well as the average score.

### Training quantization
*Source: AI Engineering*

- Quantizing during training has two separate goals: a model that works well at low precision when served, and cheaper, faster training.
- **Quantization-aware training (QAT)** serves the first goal. It simulates low precision during training so the model learns to cope with it. The real computation stays in high precision, so training does not get faster and may slow down.
- Training directly in low precision can serve both goals. Character.AI (2024) reported training entirely in INT8, which removed the mismatch between training and serving and made training much more efficient. Early attempts go back to 2016–2017 (Hubara et al.; Jacob et al.).
- It is harder because backpropagation is sensitive: small rounding errors compound over many updates, and a small error in the loss can push updates in the wrong direction.
- **Mixed-precision training** is the usual compromise. It keeps a high-precision copy of the weights and uses lower precision for gradients and activations. Book example: LLM-QAT (Liu et al., 2023) uses 4 bits for weights and activations but 16 for embeddings.
- Phases can differ too: a well-funded lab pre-trains in high precision, then developers with less compute finetune in low precision.
- Many frameworks choose the split automatically with **automatic mixed precision (AMP)**.

### Full finetuning and its price
*Source: AI Engineering*

- **Full finetuning** updates every parameter. It resembles training from scratch except that it starts from learned weights rather than random ones.
- Book example: a 7B model in FP16 needs 14 GB for weights. Adam adds 7B × 3 × 2 bytes = 42 GB, for 56 GB before activations. Consumer GPUs typically have 12–24 GB, and higher-end ones up to 48 GB.
- It also typically needs a great deal of high-quality annotated data, which most teams cannot afford.
- Besides shrinking the footprint, you can use hardware better. **CPU offloading**, demonstrated by DeepSpeed (Rasley et al., 2020), moves the excess from GPU to CPU memory.

### Partial finetuning saves memory inefficiently
*Source: AI Engineering*

- **Partial finetuning** updates only some layers, usually those nearest the output, since they tend to be task-specific while earlier ones capture general features. Freezing nine of ten layers cuts trainable parameters to about 10%.
- It is parameter-inefficient. Houlsby et al. (2019) found that BERT large needed roughly 25% of its parameters updated to approach full finetuning on the GLUE benchmark, and with only around a million trainable parameters it fell about 9 points short.

### The PEFT breakthrough
*Source: AI Engineering*

- **PEFT (parameter-efficient finetuning)** covers methods that approach full-finetuning performance with several orders of magnitude fewer trainable parameters. No exact threshold defines it.
- Houlsby et al. introduced the idea by inserting two small **adapter** modules into each transformer block of BERT and training only those. Each adapter projects the data down to a small dimension, applies a nonlinearity, and projects back up, with a skip connection around it.
- They came within 0.4% of full finetuning on GLUE with 3% of the trainable parameters.
- The drawback is slower inference, because adapters are extra layers in every forward pass.
- PEFT methods also tend to be sample-efficient. Some do well with a few thousand examples, where full finetuning might need anything from tens of thousands to millions for a notable improvement.

### Family one: adapter-based (additive) methods
*Source: AI Engineering*

- **Adapter-based methods** attach extra trainable modules to a frozen model. LoRA (Hu et al., 2021) is by far the most popular.
- BitFit (Zaken et al., 2021) appeared around the same time as LoRA.
- IA3 (Liu et al., 2022) batches mixed tasks efficiently, which makes it attractive for multi-task finetuning, and it has beaten LoRA and even full finetuning in some cases.
- LongLoRA (Chen et al., 2023) combines LoRA with attention changes to extend context length.
- `[E]` BitFit fits this family poorly. It trains only the model's existing bias terms and adds no modules, so it is better described as selective finetuning.

### Family two: soft prompt methods
*Source: AI Engineering*

- **Soft prompts** are trainable tokens fed in with the ordinary input. They steer the model like a written (hard) prompt but differ in two ways: they are continuous vectors that people cannot read, and they are optimised by backpropagation instead of being written and fixed.
- They sit between prompt engineering and finetuning, and suit people who want more customisation than prompting allows without investing in finetuning.
- The variants differ mainly in where the soft tokens go. **Prefix tuning** (Li and Liang, 2021) adds them at every transformer layer; **prompt tuning** (Lester et al., 2021) adds them only at the embedded input. P-Tuning (Liu et al., 2021) is a third. Huyen jokes that nobody she has met can explain the differences on the spot.

### LoRA's dominance, measured
*Source: AI Engineering*

- To see what people actually use, Huyen counted mentions in more than 1,000 open issues in the huggingface/peft repository in October 2024. LoRA appeared in just over 700, QLoRA in well under 100, and each soft prompt method in a few dozen or fewer.

### How LoRA works
*Source: AI Engineering*

- **LoRA (Low-Rank Adaptation)** adds parameters without extra inference latency, because its additions can be merged back into the original weights instead of remaining as separate layers.
- For a weight matrix W of size n × m, choose a small **rank** r. Create A (n × r) and B (r × m). Their product, W_AB, has the same shape as W.
- The adapted weight is `W' = W + (α / r) × A × B`, where **alpha** (α) controls how strongly the adaptation counts. Training updates only A and B, while W stays frozen.
- `[E]` The book says LoRA decomposes the weight matrix itself into two smaller ones. The formula shows otherwise: W is kept whole, and it is the change to W that is represented as a low-rank product.

![LoRA keeps the large weight matrix frozen and trains two thin matrices whose product is added to it.](./images/lora.png)

### Low-rank factorization
*Source: AI Engineering*

- **Low-rank factorization** approximates a large matrix as the product of two thin ones. A 9 × 9 matrix has 81 parameters; as 9 × 1 times 1 × 9 it has 18.
- It is lossy. A higher rank keeps more of the original information and costs more parameters.
- The savings are dramatic at scale. On GPT-3, LoRA matched or beat full finetuning on several tasks with about 4.7M trainable parameters, 0.0027% of the full count.

### Why so few parameters are enough
*Source: AI Engineering*

- If learning a behaviour took huge numbers of parameters and examples, why can changing it take so few?
- One proposed answer is **intrinsic dimension**. Several papers (Li et al., 2018; Aghajanyan et al., 2020; Hu et al., 2021) argue that LLMs have many parameters but few effective degrees of freedom, and that pre-training implicitly lowers this number.
- Surprisingly, larger models tend to end up with lower intrinsic dimension. Pre-training then acts like compression for later tasks: the better trained the model, the less it takes to finetune it.

### Could we pre-train in low rank too?
*Source: AI Engineering*

- Doing so would cut parameters, time and cost, and people tried throughout the 2010s (Sainath et al., 2013; Jaderberg et al., 2014; Povey et al., 2018).
- It works at small scale. SqueezeNet (2016) reached AlexNet-level accuracy on ImageNet with 50 times fewer parameters, partly by replacing 3 × 3 convolutions with 1 × 1.
- For LLMs, ReLoRA (2023) works up to 1.3B parameters. GaLore (2024) matches a full-rank model at 1B and looks promising at 7B.
- There may be a built-in limit. If full-rank pre-training is what compresses the intrinsic dimension, some of it must come first, and nobody knows how much is needed before switching to low rank.

### Choosing which matrices to adapt
*Source: AI Engineering*

- LoRA is used mostly with transformers, though it has been applied to convolutional networks. It is most often applied to the four attention matrices (query, key, value and output projection), and uniformly to every matrix of the chosen type.
- Book example: when memory fixes the budget, where you spend it matters. On GPT-3 175B, Hu et al. allowed about 18M parameters (0.01%). It could buy rank 8 on one matrix type, rank 4 on two, or rank 2 on all four. The arithmetic for the last case is 12,288 × 2 × 2 × 4 = 196,608 per layer, and 18,874,368 over 96 layers.
- Spreading the budget over all four at rank 2 worked best on the WikiSQL and MultiNLI benchmarks. If you can choose only two, the authors suggest query and value.
- Adapting more matrix types, including feedforward ones, tends to help. Databricks got its biggest gain from adapting all feedforward layers (Sooriyarachchi, 2023). Fomenko et al. (2024) found the two complementary, with attention usually the better use of limited memory.

### Choosing rank and alpha
*Source: AI Engineering*

- A small rank, between 4 and 64, is enough for many uses. The LoRA authors were surprised that raising it did not improve results, Databricks saw the same plateau, and some argue that high ranks can overfit.
- There are exceptions: Raschka (2023) got his best results at r = 256. Some services cap the rank (Fireworks at 32 at the time of writing), which Huyen thinks reflects hardware memory rather than quality.
- The ratio α : r is commonly between 1:8 and 8:1. With a small rank you may want a larger alpha, and the reverse, but the best pair has to be found by experiment.

### Serving one adapter or many
*Source: AI Engineering*

- **Merged serving** folds A and B into W beforehand, so there is no added latency. It is the better choice for a single finetuned model.
- **Separate serving** keeps W, A and B apart and combines them at inference. It costs some latency, which can be optimised down, but it is the better choice for **multi-LoRA serving**, where many finetuned models share one base.
- Book example: with 100 customers and a 4096 × 4096 matrix (16.8M parameters), merging means storing 100 full matrices, or 1.68B parameters. At rank 8 an adapter has 65,536 parameters, so one base plus 100 adapters is 23.3M.
- Switching customers is also faster, since you load only a small adapter and not a full matrix.
- Applied example (not from the book): this is multi-tenancy with a shared core and per-tenant config. On Kubernetes, one GPU deployment holds the base model and adapters are pulled on demand, instead of one GPU deployment per tenant.

### Modularity and sharing
*Source: AI Engineering*

- One adapter per task is an alternative to one large multi-purpose model. Book example: Apple (2024) adapted a single 3B-parameter base to different iPhone features with separate LoRA adapters, and quantized both base and adapters so everything fits on the device.
- Adapters can be published and reused like pre-trained models, through Hugging Face or AdapterHub.

### LoRA's drawbacks
*Source: AI Engineering*

- It does not perform as strongly as full finetuning.
- It requires changing the model's implementation, so you need to know its architecture. For popular base models this is rarely a problem, because PEFT, Axolotl, unsloth and LitGPT support them already.

### QLoRA: shrink the base, not the adapter
*Source: AI Engineering*

- Adapters are already tiny: 6.55 MB against 26 GB of weights for Llama 2 13B, and 37.7 MB against 350 GB for GPT-3. Making them smaller saves almost nothing, so the target should be the base model's weights, activations or gradients.
- **QLoRA** (Dettmers et al., 2023) stores the base weights in 4 bits instead of 16 and converts them to BF16 for the forward and backward passes.
- Its 4-bit format, **NF4**, exploits the observation that pre-trained weights are roughly normally distributed around zero.
- Paged optimizers move data to CPU memory when the GPU runs out, which matters most with long sequences. Together these techniques let a 65B-parameter model be finetuned on one 48 GB GPU.
- The resulting Guanaco models did well for their size. With GPT-4 as judge in May 2023, Guanaco 65B had an Elo rating of 1022, above ChatGPT at 966 but far below GPT-4 at 1348. The 13B version (916) fell below ChatGPT.
- The cost is time, because quantizing and dequantizing slow training. Related methods include QA-LoRA, ModuLoRA and IR-QLoRA, and Huyen says many labs work on this without publishing.
- `[E]` The adapter-size table says its parameter counts are for rank 2 on the query and key matrices only. The numbers (3.28M for Llama 2 13B, 18.87M for GPT-3) match rank 2 on all four attention matrices; with only two they would be half that. The book's own 18.87M calculation for GPT-3 confirms it. The conclusion that adapters are tiny is unaffected.

### What merging is and why you would do it
*Source: AI Engineering*

- **Model merging** combines several models into one. Finetuning alters one model; merging blends many, often finetuned ones, and you may finetune before or after.
- Models of different shapes or architectures can still be merged by projecting layers to a common size.
- Merging needs no GPU unless you finetune afterwards, which makes it popular with independent developers.
- The merged model should be worth more than its parts used separately. It may be better: if one model answers the first 60% of a question set and another the last 60%, a merge might reach 80%.
- It may also be smaller: one model for two tasks needs less memory than two. This is neat for adapters trained on the same base, which can be combined into one.

### Multi-task finetuning, three ways
*Source: AI Engineering*

- **Simultaneous finetuning** mixes examples of all tasks into one dataset. Learning several skills at once is harder, so it usually needs more data and training.
- **Sequential finetuning** learns task A, then B, and so on. The danger is **catastrophic forgetting** (Kirkpatrick et al., 2016), in which learning a new task wipes out an old one.
- Merging offers a third way: train on each task separately and in parallel, then combine. Each task is learned well, and forgetting is less of a risk because nothing is learned in sequence.

### On-device deployment and federated learning
*Source: AI Engineering*

- Phones, laptops, cars, watches and warehouse robots have limited memory, so one merged model beats several. On-device use is needed when data cannot leave or the network is poor, and it moves compute costs off your servers.
- **Federated learning** (McMahan et al., 2016) trains copies of a model on many devices, each with its own data. Merging the copies yields one base model with everyone's learning.

### Merging versus ensembling
*Source: AI Engineering*

- **Ensembling** keeps models intact and combines their outputs, by majority vote or with another trained module. Merging combines their parameters.
- Ensembles usually improve quality but cost several inference calls per request, while a merged model needs one. Ensembles used to dominate leaderboards; many top entries on the Hugging Face Open LLM Leaderboard were merged models.
- Huyen treats specific merging techniques as experimental and likely to date, so she explains three broad approaches: summing, layer stacking and concatenation. They can be mixed within one merge.

### Summing: linear combination
*Source: AI Engineering*

- **Linear combination** averages parameters, optionally with weights: `Merge(A, B) = (w_A × A + w_B × B) / (w_A + w_B)`. If the two models' parameters are on different scales, rescale first.
- It works surprisingly well for something so simple. The idea goes back to the early 1990s (Perrone, 1993) and is common in federated learning. Huyen notes that averaging works for embeddings too: averaging word vectors gives a usable sentence vector.
- **Model soups** (Wortsman et al., 2022) averaged entire finetuned models and improved accuracy with no extra inference time. Merging only certain parts, such as adapters, is more common.
- Some work first aligns parameters that play the same role in each model, so like is averaged with like (Singh and Jaggi, 2020; Ainsworth et al., 2022; Tam et al., 2023). Alignment is hard, so plain averaging remains more common.

### Task vectors and task arithmetic
*Source: AI Engineering*

- Linear combination works best for models finetuned from the same base. A **task vector** (or delta parameters) is the finetuned weights minus the base weights, capturing what was learned for the task. With LoRA it can be built from the adapter weights.
- **Task arithmetic** (Ilharco et al., 2022) adds task vectors to combine abilities or subtracts them to weaken one. Subtraction could remove unwanted abilities such as facial recognition, or biases picked up in pre-training.
- Applied example (not from the book): a task vector is like a diff against a common ancestor. Adding two applies both patches and subtracting one is a revert, though weight diffs interfere in ways text diffs do not, so test the merged model on every task.

### Summing: SLERP
*Source: AI Engineering*

- **SLERP (spherical linear interpolation)** treats two vectors as points on a sphere, follows the shortest arc between them, and picks a point on it, like choosing a stop on the shortest route between two cities on the globe.
- An interpolation factor from 0 to 1 sets the position. Below 0.5 the result leans toward the first model; 0.5 is the midpoint.
- It is defined for two vectors only, so merging more means chaining: merge A and B, then merge the result with C. Merging tools implement the formula for you.

### Pruning before you sum
*Source: AI Engineering*

- Finetuning nudges most parameters a little, and most of those changes contribute nothing to the task. They are harmless in one model but can interfere with other tasks in a merge.
- **TIES** (Yadav et al., 2023) and **DARE** (Yu et al., 2023) therefore reset redundant parameters to their base values before merging, making those entries of the task vector zero. Both papers reported much better merges.
- In the TIES experiments, keeping only the top 20% of a task vector's parameters performed about as well as keeping them all. The assumption is that the largest changes matter most.
- Pruning matters more as you merge more models. It makes task vectors sparse but not the finished model, so its purpose is quality, not size or speed.

### Layer stacking (frankenmerging)
*Source: AI Engineering*

- **Layer stacking**, also called passthrough or **frankenmerging**, builds a model from layers taken from different models. It can produce unusual architectures and sizes, and usually needs further finetuning to work well.
- Book example: Goliath-120B (2023) took 72 of the 80 layers from each of two finetuned Llama 2-70B models, Xwin and Euryale.
- Stacking can also create **mixture-of-experts** models. In sparse upcycling (Komatsuzaki et al., 2022) you copy certain modules of a pre-trained model several times, add a router to send each input to the best copy, and train further. The result beat MoE models trained from scratch.
- `[E]` The book then says Together AI used this approach to build Mixture-of-Agents from six weaker open models, matching GPT-4o on some benchmarks. That system passes model outputs through successive rounds in which other models refine and combine them; it does not stack weights. By the book's own definition it is closer to ensembling.

### Model upscaling
*Source: AI Engineering*

- **Model upscaling** builds a larger model from a smaller one with fewer resources than training from scratch. Book example: a team trained a model for a 40 GB GPU, then got an 80 GB machine and wants to use it.
- **Depthwise scaling** is one method. Kim et al. (2023) turned a 7B, 32-layer model into the 48-layer SOLAR 10.7B: duplicate the model, join the copies so that 64 layers become 48, then continue pre-training.
- `[E]` The book says 16 layers were summed to reach 48. The SOLAR paper describes something else: it keeps 24 of the 32 layers in each copy and stacks them (24 + 24), with no summing. The total is the same but the operation is different, and the diagram's two 24-layer blocks fit the dropping version.

### Concatenation
*Source: AI Engineering*

- **Concatenation** joins components side by side, so parameters add up. Two LoRA adapters of ranks r1 and r2 give one of rank r1 + r2.
- Huyen does not recommend it, since it saves no memory over serving the models separately and any quality gain may not justify the extra parameters. She includes it only for completeness.

### Choosing a base model
*Source: AI Engineering*

- Running a finetuning job is easier than the decisions around it: whether to do it, how to get data, and how to maintain the result. The job itself needs three choices: base model, method and framework.
- While testing feasibility, start with the strongest model you can afford. If it fails, weaker ones will probably do worse; if it succeeds, it becomes the benchmark for cheaper ones.

### The progression path
*Source: AI Engineering*

- OpenAI's best-practice guide describes two routes. The **progression path** climbs from cheap to strong.
- First, run your finetuning code on the cheapest, fastest model to prove it works. Huyen once lost eight hours of overnight training because her code tried to save a checkpoint to a folder that did not exist.
- Second, finetune a mid-range model to test the data. If training loss does not fall as you add data, something is probably wrong.
- Third, run a few experiments on the best model to see how far performance can go.
- Finally, train all the candidates to map price against performance, and pick the one that suits the use case.
- Applied example (not from the book): this is a test pyramid. A smoke test on the smallest model catches plumbing errors in minutes, before an expensive run finds them overnight.

### The distillation path
*Source: AI Engineering*

- The **distillation path** starts strong and ends cheap. Train the strongest model you can afford on a small dataset (a strong base needs less data), use it to generate more training data, then train a cheaper model on that.

### Choosing a method
*Source: AI Engineering*

- Start with something like LoRA and move to full finetuning later if needed.
- Let data volume guide you. Full finetuning usually needs at least thousands of examples; with a few hundred, it may not beat LoRA.
- Consider serving as well. If you need several variants of one base, adapters let you serve one full model plus small extras rather than several full models.

### Choosing a framework
*Source: AI Engineering*

- **Finetuning APIs** are easiest: upload data, choose a base model, get a finetuned one. They limit you to the supported models and may hide useful settings, so they suit people who value speed over control.
- **Frameworks** such as LLaMA-Factory, unsloth, PEFT, Axolotl and LitGPT offer more flexibility but you supply the compute. A mid-tier GPU may be enough for adapter methods. For full finetuning, many base models publish their training code.
- For training across several machines, use DeepSpeed, PyTorch Distributed or ColossalAI.

### Learning rate
*Source: AI Engineering*

- The **learning rate** is the step size of each update. Too small and training crawls; too large and it overshoots and may never converge.
- No value is best everywhere. Try values between 1e-7 and 1e-3. A common starting point is the learning rate at the end of pre-training multiplied by a constant between 0.1 and 1.
- Read the loss curve: strong fluctuation suggests the rate is too high, and a stable but very slow decline suggests it is too low. Raise it as far as the curve stays stable.
- **Learning rate schedules** vary it over time, typically larger at first and smaller near the end.

### Batch size and gradient accumulation
*Source: AI Engineering*

- The **batch size** is how many examples contribute to each weight update. Very small batches (below about eight) can make training unstable; larger ones give steadier updates and faster passes over the data but need more memory.
- **Gradient accumulation** sums gradients over several small batches before updating, giving some of the stability of a large batch without its memory cost. Huyen could not find its origin but found it in a 2016 paper (Ako) and suspects it comes from distributed training.
- *Note:* Huyen says she found no good explanation of why small batches are unstable. A standard partial answer is statistical: a batch gradient is a noisy estimate of the true one, and with independent samples its variance shrinks roughly in proportion to batch size, so small batches push the weights in noisier directions.

### Number of epochs
*Source: AI Engineering*

- An **epoch** is one full pass over the training data. Small datasets need more: 1–2 may be enough for millions of examples, while thousands may still benefit from 4–10.
- Compare training and validation loss. If both are still falling, more epochs or data may help. If training loss falls while validation loss rises, the model is overfitting, so reduce the epochs.

### Prompt loss weight
*Source: AI Engineering*

- Each instruction example has a prompt and a response, and either can contribute to the loss. In use, people write the prompts and the model writes the responses, so responses should count for more.
- **Prompt loss weight** sets the prompt's share. At 100% the model learns equally from both; at 0% only from responses. Huyen gives 10% as the usual default.
- *Note:* Check your tool's actual behaviour rather than assuming 10%. Many instruction-tuning setups mask prompt tokens entirely, which is a weight of 0%.

### The short version

- Memory is the main limit: weights, activations, gradients and optimizer states.
- Train fewer parameters, or store them in fewer bits. LoRA and QLoRA do both jobs.
- A LoRA adapter is a small file, so one base model can serve many variations.

### Recall questions

- Why does training need several times more memory than inference?
- How does LoRA change a model without rewriting its weights?
- When would you merge models, and when would you keep adapters separate?

## Building Datasets

> What data teaches a model the behaviour you want, how much do you need, and how do you know it's any good?

### Data as the limiting factor
*Source: AI Engineering*

- **Dataset engineering** aims to create a dataset that lets you train the best model possible, ideally within your budget. Huyen's premise is that a brilliant team with unlimited compute still cannot finetune a good model without good data.
- As fewer companies can afford to build models from scratch, data becomes the main way to stand apart. Growing data needs also call for more investment in people and infrastructure.
- Data work has grown from a spare-time chore into dedicated roles such as labelers, dataset creators and data quality engineers.
- Book example: GPT-3's contribution list (2020) credited two people with collecting, filtering, deduplicating and overlap analysis. GPT-4's (2023) credited eighty for data work, before counting contracted annotators. Eleven worked on the ChatML format alone.
- The work is iterative. Curation, generation and processing feed back into each other, and Huyen warns that, whatever the tools, it is mostly toil.
- The book concentrates on post-training data, which matters most to application developers, and borrows from pre-training where useful. Quantity is usually counted in tokens for pre-training and in examples for supervised finetuning.

### Model-centric versus data-centric AI
*Source: AI Engineering*

- **Model-centric AI** improves results by changing the model: new architectures, larger sizes, new training methods. **Data-centric AI** improves results by changing the data, so that better models can be trained with fewer resources.
- Benchmarks reflect the shift. Earlier ones fixed the dataset (such as ImageNet) and compared models; newer ones fix the model and compare datasets.
- Book example: Andrew Ng's 2021 competition asked entrants to improve one base dataset by fixing labels, adding edge cases and augmenting data.
- Book example: DataComp (2023) trained a CLIP model on each submitted dataset with the same script, then scored the dataset by how the model did on 38 downstream tasks. A 2024 edition did the same for language models from 412M to 7B parameters. DataPerf and dcbench are similar.
- Huyen treats the split as a guide for research, not a choice to make: real progress usually needs both.
- Applied example (not from the book): holding the model fixed and varying the data is a controlled experiment. A team could version its finetuning set in git, run one fixed training script in CI, and review each dataset change by its effect on the evaluation score.

### Match the data format to the training type
*Source: AI Engineering*

- **Data curation** means working out what a model needs to learn from and assembling it. Good data can raise capability, improve safety and extend usable context; bad data adds bias and hallucination and wastes money.
- Self-supervised finetuning needs plain sequences. Instruction finetuning needs (instruction, response) pairs. Preference finetuning needs (instruction, winning response, losing response).
- A reward model can use the preference format or scored examples of the form ((instruction, response), score).
- Curators should work closely with model and application developers. In small teams they are the same person; in larger ones, roles specialise, and with enough data someone may do nothing but compliance.

### Show the behaviour you want
*Source: AI Engineering*

- The guiding rule is that training data must demonstrate the target behaviour. The more complex the behaviour, the harder that is to produce, as chain-of-thought and tool use show.

### Chain-of-thought data
*Source: AI Engineering*

- To make a model reason step by step, its training responses must contain the steps and not only the answer.
- The Flan paper on scaling instruction finetuning (Chung et al.) found that adding such responses greatly improved models of several sizes on reasoning tasks, nearly doubling accuracy on some.
- Book example: a plain answer to a question about nitrogen's boiling point is just -320.4F. A chain-of-thought answer to a problem about cafeteria apples works through 23 - 20 = 3, then 3 + 6 = 9.
- These datasets are less common because writing out reasoning is slow and tedious. Explaining a solution is much harder than stating it.
- `[E]` The book cites this paper as "Chun et al., 2024" here and "Chung et al., 2022" later. Both citations name the same title; the first author is Hyung Won Chung.

### Tool use data
*Source: AI Engineering*

- Models may pick up some tool use from pre-training, but examples improve it. Each example pairs a task with the actions needed to complete it, often written by domain experts.
- Book example: to finetune a personal assistant, ask professional assistants which tasks they do, how, and with which tools. Then watch them work, because people forget steps or omit ones that seem too obvious to mention.
- Human demonstrations can still teach the wrong habits. A person opens a browser, pastes a query and clicks through results; a model can call a search API and process every result at once. This is why many teams generate tool use data through simulation.
- The format may need to change too. In one turn, a model may have to send code to an interpreter and a progress note to the user. Llama 3's authors built a multi-message chat format in which headers give each message's source and destination, and special tokens mark where turns begin.
- Applied example (not from the book): an agent trained on recordings of developers clicking through the Argo CD web interface would learn to click. Trajectories built from `argocd` CLI or API calls teach the same task in the form the agent will use.

### Single-turn and multi-turn data
*Source: AI Engineering*

- **Single-turn data** teaches a model to answer one instruction. **Multi-turn data** teaches it to solve a task through exchange: clarify the intent, answer, then handle corrections or extra information.
- Many real tasks need the second kind, but it is harder to get, because it needs designed scenarios or longer interactions.

### Curation also means removal
*Source: AI Engineering*

- Curation can help a model unlearn a habit by taking out the examples that taught it.
- Book example: users find a chatbot arrogant because, when asked to check a fact, it confirms the fact and then rewrites the user's text unasked. The team finds training annotations with unsolicited suggestions, removes them, and requests new examples of fact-checking without rewriting.
- Applied example (not from the book): treat unwanted model behaviour like a bug with a root cause in the data. Search for the examples that taught it, delete or fix them, then add a regression test to the evaluation set.

### The three criteria: quality, coverage, quantity
*Source: AI Engineering*

- Needs vary by application and training phase, but all curation balances the same three criteria.
- Huyen uses cooking to explain them. Quality is how fresh the ingredients are, coverage is having them in the right mix, and quantity is how much you have.

### Small and clean beats large and noisy
*Source: AI Engineering*

- The makers of the Yi models found that 10,000 carefully written instructions beat hundreds of thousands of noisy ones.
- The LIMA study (Zhou et al., 2023) finetuned a 65B Llama model on only 1,000 curated examples. Human judges rated its answers equal to or better than GPT-4's in 43% of cases. The cost of so little data was robustness: it was less dependable than product-grade models.
- The Llama 3 team found human-written data more error-prone and inconsistent, especially for nuanced safety policies, and built AI-assisted annotation tools in response.
- *Note:* "Equal or better 43% of the time" also means GPT-4 won 57% of the time. LIMA shows how far a little good data goes, not that a thousand examples match a frontier model.

### What high quality means
*Source: AI Engineering*

- In brief, Huyen calls data high quality when it makes your work efficient and reliable. She then narrows it to six properties that matter for finetuning; broader lists exist, such as IBM's seven dimensions of data quality.

### Relevant
*Source: AI Engineering*

- Examples should suit the task at hand. Book example: nineteenth-century legal texts are useless for a model answering today's legal questions, but ideal for one about the nineteenth-century legal system.

### Aligned with task requirements
*Source: AI Engineering*

- Annotations should have the qualities the task demands: factual if it needs facts, creative if it needs creativity, concise if it needs brevity. If the task needs a score with reasons, annotations must include both.
- Huyen chooses "aligned" over "correct" deliberately, because a correct answer may still not be what the user wants.

### Consistent
*Source: AI Engineering*

- Two annotators given the same example should produce similar annotations, and the same score should mean the same quality everywhere. Inconsistency confuses the model and makes learning harder.
- Book example: if essays are scored 1 to 5, two essays with a 4 should be about equally good.
- A clear annotation guideline is what makes both alignment and consistency possible.

### Correctly formatted
*Source: AI Engineering*

- Every example should follow the format the model expects, without stray formatting tokens. Book example: strip HTML tags from scraped product reviews.
- Watch for trailing spaces, extra newlines, inconsistent casing and number formats. Huyen still remembers a bug in which a float column was stored as integers, silently rounding the values and causing baffling behaviour.

### Sufficiently unique
*Source: AI Engineering*

- Duplicates can introduce bias and contaminate data splits. "Sufficiently" matters because different uses tolerate different amounts of repetition.

### Compliant
*Source: AI Engineering*

- Data must follow internal policy, law and regulation. Book example: if personal data may not be used for training, none should be in the set.
- Applied example (not from the book): these six properties convert neatly into automated checks on a dataset pull request, such as a schema check, a duplicate rate, a personal-data scan and an annotator agreement score. Relevance and alignment still need a human reviewer.

### Coverage means matching real usage
*Source: AI Engineering*

- **Coverage**, often called **diversity**, means the training data spans the problems users bring and the ways they express them.
- Book example: if some users write long, reference-heavy instructions and others write short ones, include both. If real queries contain typos, include typos. If users work in several programming languages, include those languages.

### Choose the right axes of diversity
*Source: AI Engineering*

- Which kind of variety matters depends on the application. A French-to-English translator does not need more languages but benefits from varied topics, lengths and styles. A product recommender for global customers needs linguistic and cultural variety more than varied domains.
- General chatbots need breadth in topics and speaking patterns. Ding et al. (2023) argue that better quality and diversity is the most direct route to further gains in chat models.
- NVIDIA's Nemotron team designed for diversity of task, topic and instruction. The last covered output formats, output lengths, and both open-ended and yes-or-no answers.
- More variety is not always better. "The Data Addition Dilemma" (Shen et al., 2024) shows that adding heterogeneous data can sometimes hurt performance.

### Llama 3's data mix across phases
*Source: AI Engineering*

- Meta credited Llama 3's improvement mainly to better and more diverse data and larger training scale, not to major architecture changes.
- Its domain mix changed with each training phase. General English knowledge was 50% of pre-training, 52.66% of supervised finetuning and 81.99% of preference finetuning. Math and reasoning was 25%, 21.19% and 5.89%; coding was 17%, 14.89% and 6.93%.
- Multilingual data took 8%, 3.01% and 5.19%. Two categories appeared only in supervised finetuning: exam-like data at 8.14% and long context at 0.11%.
- Math and code were heavily over-represented compared with the web, where Huyen believes they are far below half. This fits a common belief that good code and math data improves reasoning more than ordinary text does.
- **Annealing** also helped: lowering the learning rate gradually while raising the share of high-quality code and math data improved key benchmarks.
- In preference finetuning, math and code fell to 12.82% combined, probably because that phase aims to reflect what users really prefer.
- `[E]` The book says math, reasoning and code make up almost half the data in the first two phases. The table gives 42% for pre-training and about 36% for supervised finetuning, so "almost half" is generous, especially for the second.

### Deciding the mix
*Source: AI Engineering*

- The simplest approach is to match real usage. The alternative is experiment: Meta trained several small models on each candidate mix and used scaling behaviour to predict how a large model would do.
- Applied example (not from the book): for an internal coding assistant, count the languages and question types in three months of real queries and mirror those proportions, then deliberately add rare but costly cases such as database migrations.

### Quality and diversity both matter
*Source: AI Engineering*

- Zhou et al. (2023) trained a 7B model on three sets of 2,000 examples each. High-quality but uniform data scored 3.49 for generation quality, diverse but unfiltered data scored 3.33, and data that was both scored 3.83.
- The lesson is that neither quality nor diversity alone makes up for lacking the other, even at equal size.

### No universal number
*Source: AI Engineering*

- Huyen compares "how much data?" with "how much money?": it depends. Jeremy Howard and Jonathan Whitaker showed an LLM can learn from a single example, while some teams finetune on millions.
- Even millions is small next to pre-training. Llama 2 used 2 trillion tokens and Llama 3 used 16 trillion. At 2,000 tokens per example, Llama 2's data equals about 1 billion examples.
- `[E]` The book converts Llama 3's 16 trillion tokens into 15 billion examples. At 2,000 tokens each, it is 8 billion.

### When pre-training gets in the way: ossification
*Source: AI Engineering*

- With millions of examples, consider training from scratch. Finetuning is usually more efficient, but not always.
- **Ossification** (Hernandez et al., 2021) is when pre-training sets a model's weights so firmly that they adapt poorly to new data. Smaller models are more prone to it.

### Factor one: finetuning technique
*Source: AI Engineering*

- Full finetuning promises the best results but needs orders of magnitude more data than methods like LoRA. With tens of thousands to millions of pairs, consider it; with hundreds to a few thousand, PEFT may work best.

### Factor two: task complexity
*Source: AI Engineering*

- Classifying a review as positive or negative needs far less data than answering questions about financial filings.

### Factor three: the base model's starting point
*Source: AI Engineering*

- A base model that already nearly meets the target needs fewer examples. Larger models may therefore need fewer finetuning examples, the opposite of pre-training, where larger models need more.
- OpenAI's guide illustrates this on a natural language inference dataset (SNLI). After training on 100 examples, five models ranged from roughly 57% to 88% accuracy, with the more advanced ones ahead. After 550,000 examples, all of them were around 90%.
- That suggests a rule: with little data, use PEFT on a stronger model; with a lot, use full finetuning on a smaller one.
- *Note:* This has an economic side. A strong model saves annotation money now, while a small model saves inference money for as long as it runs, so high traffic can justify paying for the larger dataset.

### Start with about 50 examples
*Source: AI Engineering*

- Before a large curation effort, finetune on a small, well-made set of about 50. Clear improvement suggests more data will help further; no improvement means that more data will rarely rescue it.
- Rule out other causes before giving up, such as a bad learning rate, poor data or weak prompts. Huyen says that 50–100 examples should show improvement in the vast majority of cases.
- Applied example (not from the book): this is a walking skeleton for data. Get 50 examples through collection, formatting, training and evaluation first, because the pipeline bugs you find are cheaper at 50 than at 5,000.

### Stretch scarce data with a warm-up stage
*Source: AI Engineering*

- You may need less high-quality data if you first finetune on cheaper or less relevant data. Huyen gives three versions.
- **Self-supervised, then supervised**: train on raw legal documents, then on the small set of legal question-answer pairs.
- **Less relevant, then relevant**: train on plentiful tweet sentiment, then on scarce product-review sentiment.
- **Synthetic, then real**: for predicting conditions from medical reports, where real data is sensitive and limited, train on synthetic reports and then on real ones. This is the hardest to do well, because two training jobs must be coordinated, and mistakes can waste compute and give a worse model than good data alone.

### Use a learning curve to forecast value
*Source: AI Engineering*

- Train on 25%, 50% and 100% of your data and plot performance. A steep slope means doubling the data should pay off; a flat one means it will add little.
- Returns usually diminish. Book example: the first 1,000 examples might add ten percentage points of accuracy and the next 1,000 only five.
- Number of tasks shows a similar curve. In Chung et al. (2022), performance rose sharply from 9 to 282 finetuning tasks, then flattened but kept rising slightly up to 1,836. Variety can come from task type, topic or output format.

### The budget sets a ceiling
*Source: AI Engineering*

- Book example: $10,000 at $2 per annotation buys at most 5,000 examples. Data also competes with compute for the same money.
- Applied example (not from the book): combine the curve with the budget. If going from 1,000 to 2,000 examples costs $2,000 and gains one point, compare that with spending the same on a better base model or on cleaning what you have.

### Your own application is the best source
*Source: AI Engineering*

- Acquisition means getting enough good, varied data while respecting privacy and the law. Sources include public data, purchased data, annotation and synthesis.
- The most valuable source is usually your own application, because its data matches your real distribution exactly. Nothing else does that easily. It includes user content, system logs and user feedback.
- A **data flywheel** uses data from users to improve the product, which then attracts more use and more data. Huyen jokes that it seems illegal to pitch an AI startup without mentioning one.
- Applied example (not from the book): every edit a developer makes to an AI-generated pull request description is a free training pair of draft and accepted version, if you have consent to keep it.

### Look before you build
*Source: AI Engineering*

- Check existing datasets first. An exact match is rare, so teams usually combine sources.
- Never trust a public dataset blindly. Inspect and validate it, check its licence, and trace where it came from, because a commercially licensed set may contain parts whose original source forbids commercial use.

### Where to find public datasets
*Source: AI Engineering*

- General hubs: Hugging Face and Kaggle host hundreds of thousands of datasets each, and Google Dataset Search looks across the web.
- Government and social science: Data.gov hosts hundreds of thousands, data.gov.in tens of thousands, and the University of Michigan's ICPSR holds data from tens of thousands of social studies.
- Older or specialised repositories: UC Irvine's Machine Learning Repository and OpenML (several thousand each), the Open Data Network (tens of thousands), and Stanford's collection of graph datasets.
- Tooling: AWS Open Data, TensorFlow datasets, and evaluation harnesses. EleutherAI's harness hosts more than 400 benchmark datasets averaging over 2,000 examples, which is enough for PEFT.
- *Note:* Training on a benchmark makes your score on it meaningless. If you use a harness dataset for training, remove that benchmark from your evaluation.

### A worked mix-and-match pipeline
*Source: AI Engineering*

- Book example: start with a 10,000-example dataset. Removing poor instructions leaves 9,000. Of these, 3,000 have good instructions but poor responses, so people rewrite those responses, giving 9,000 good examples.
- One topic is thin, so the team writes templates for it, has a model generate 2,000 instructions, and has people annotate them. The total is 11,000.
- Real projects loop much more. Guidelines get rewritten and data re-annotated, new annotators fact-check old work, and too many examples per template hurts diversity, so more templates are needed.
- `[E]` The template counts do not agree. The team creates 100 templates, then generates 2,000 instructions from "these 10 templates", and later has 100 instructions per template. With 2,000 instructions, those figures would mean 20, 200 or 100 per template.

### Annotation guidelines are the hard part
*Source: AI Engineering*

- A guideline must say what a good response is and why. Does a correct but useless answer pass? What separates a 3 from a 4? Both human and AI annotators need the answers.
- LinkedIn and others reported that writing guidelines was among the hardest parts of their AI pipelines. Many teams give up on careful annotation midway and hope the model will work it out, which Huyen calls too risky for many applications.
- The work pays twice, because evaluation data needs the same guidelines, and evaluation examples can seed synthetic training data.
- Applied example (not from the book): a test-review standard is already an annotation guideline. A rule such as "a good test name states behaviour, not method name", with one passing and one failing example, can direct human reviewers, an AI judge and a training set at once.
- *Note:* If evaluation examples seed your training data, keep some that never touch it. Otherwise the reused examples leak into training and inflate your scores.

### Augmentation versus synthesis
*Source: AI Engineering*

- **Data augmentation** derives new examples from real ones, such as flipping a photo of a cat. **Data synthesis** creates artificial data that mimics real data, such as simulating mouse movements to show what bots look like.
- Both automate data creation, so the terms are often mixed. Huyen mostly uses "synthesis" for both.
- Software engineers have long generated fake data for tests. Libraries such as Faker and Chance produce names, addresses and phone numbers, for instance to check that an address parser handles many countries' formats.
- AI extends this to complex material such as doctor's notes, contracts and financial statements. It reduces but does not remove the need for human data; a mix often works best.

### Reason one: quantity
*Source: AI Engineering*

- Synthesis offers scale, most valuably where real data is rare or dangerous to gather, such as unusual weather, deep-sea exploration or self-driving car accidents.

### Reason two: coverage
*Source: AI Engineering*

- You can generate exactly what is missing: very short or very long texts, toxic conversations for a toxicity detector, safe text when real data is toxic, adversarial examples, or more of a rare class.
- Book example: TrueTeacher (Gekhman et al., 2022) used LLMs to write factually inconsistent summaries, then trained models to detect such inconsistency.
- Book example: Anthropic researchers (Perez et al., 2022) generated datasets testing 154 model behaviours, including personality, politics, ethics and bias, and found them close to human-written ones and sometimes better.

### Reason three: quality
*Source: AI Engineering*

- Synthetic data can sometimes beat human data. Machine-suited tool use is one case. Another is very hard math problems, which AI can invent beyond what an average expert would.
- AI preference ratings can be more consistent than human ones, since people differ from each other and vary with mood and motivation.
- *Note:* Consistent is not the same as correct. An AI judge can be reliably biased, so check its ratings against a small human-labelled sample.

### Reason four: privacy
*Source: AI Engineering*

- Synthetic data may be the only option where real records are off limits, such as patient records in healthcare or claims in insurance.
- *Note:* Synthetic does not automatically mean anonymous. A generator trained on real records can reproduce parts of them, a risk the book raises only later, under data lineage.

### Reason five: distillation
*Source: AI Engineering*

- Data generated by one model can train a cheaper or faster one to behave like it.
- A footnote adds an obvious extra case: a detector of AI-written content needs AI-written content to train on.

### Rule-based generation from templates
*Source: AI Engineering*

- **Procedural generation** creates data by algorithm instead of by hand. Games use it for levels, maps and characters; Minecraft and No Man's Sky build whole worlds with noise functions and fractals.
- The simplest method fills templates with random values. Book example: a card transaction template with fields such as amount, merchant and location, filled by Faker. Many fraud models are first trained on such data to prove feasibility before getting access to real records.
- Templates suit structured documents (invoices, tax forms, configuration files) and anything with a grammar, such as regular expressions or equations. DeepMind trained AlphaGeometry, an Olympiad-level geometry model, on 100 million synthetic examples (Trinh et al., 2024).

### Rule-based transformations
*Source: AI Engineering*

- Simple edits to real data make new examples. Rotating, cropping or flipping an image keeps its label; AlexNet (Krizhevsky et al., 2012) showed the value of this on ImageNet.
- For text, swap a word for a similar one, as when "fantastic nurse" becomes "great nurse". Synonyms come from a dictionary or from nearby word embeddings.
- The same trick can reduce bias by swapping gendered terms: a nurse becomes "he", a CEO becomes "Ms.", and a mother cooking dinner becomes a father.

### Perturbation and robustness
*Source: AI Engineering*

- **Perturbation** adds small noise to existing data. Researchers first used it to fool models: a little noise can turn a ship into a car.
- Book example: Su et al. (2017) found that changing one pixel could cause misclassification in 67.97% of CIFAR-10 test images and 16.04% of ImageNet test images. An attacker might use this to pass as an authorised employee, or to make a car read a divider as a lane.
- Training on perturbed data can improve both accuracy and resistance to attack. ImageNet-C and ImageNet-P apply 15 common corruptions such as snow, brightness and contrast changes. BERT's training replaced 1.5% of tokens with random words and gained slightly.
- Snap (2022) varied skin colour, body type, hairstyle, clothing and expression in its character assets to fill gaps and reduce implicit bias.
- Applied example (not from the book): the test-engineering cousin is fuzzing. Take a valid API request, perturb the casing, whitespace and field order, and require the same answer.

### Simulation
*Source: AI Engineering*

- **Simulation** runs costly or dangerous experiments virtually. Book example: to see how a self-driving car reacts to a horse on a highway, simulate it. CARLA, Waymo's SimulationCity and Tesla's virtual San Francisco are such environments.
- Book example: to teach a robot to pour coffee, simulate many joint movements and train only on those where the coffee was poured successfully.
- A robot that fails in simulation will probably fail in reality, but success in simulation guarantees nothing. **Sim2Real** is the field that adapts simulation-trained algorithms to the real world.
- For tool use, simulate several action sequences for a query, run them, check the outcomes, and keep the most efficient as the training answer. This can reveal routes people would not think of.
- Simulation is especially useful for rare events: company bankruptcies and public offerings in finance, manufacturing defects, and extreme climate scenarios.

### AI as a stand-in for programs and people
*Source: AI Engineering*

- AI can imitate programs. StableToolBench (Guo et al., 2024) simulates API responses, so a model can practise calling APIs without the cost or delay of real calls.
- AI can imitate people. In **self-play**, a model learns by competing against itself. OpenAI's Dota 2 bot played about 180 years' worth of games every day, and AlphaGo learned from millions of self-played Go games.
- Self-play also suits general agents: one model negotiates against another, or plays an unhappy customer while a second plays the support agent.
- *Note:* A simulated API is only as good as the simulator's knowledge. Like a mock in a test suite, it can keep agreeing with you after the real API has changed, so verify some examples against the real one.

### Paraphrasing
*Source: AI Engineering*

- AI can reword existing examples, turning one password-reset question into several differently phrased ones.
- Book example: MetaMath (Yu et al., 2023) rewrote 15,000 math examples from MATH and GSM-8K into nearly 400,000. Models trained on them beat larger models on related benchmarks.

### Translation and back-translation
*Source: AI Engineering*

- AI can translate data from well-resourced languages into scarce ones such as Quechua or Lao, to train models for those languages.
- **Back-translation** checks quality: translate the result back and compare with the original. A large difference suggests a bad translation.
- It works for code too. Llama 3's authors translated code into more programming languages. They also had AI write explanations and documentation for code, had AI regenerate the code from those, and kept the text only if the regenerated code was faithful to the original.
- Applied example (not from the book): use back-translation to test your own docs. Give a model only the wiki page for an endpoint, ask it to write the client code, and treat any mistake as a gap in the page.
- *Note:* Passing back-translation is not proof. Two errors can cancel out, and a model can guess well-known code from a vague description.

### Synthetic data in pre-training versus post-training
*Source: AI Engineering*

- Synthetic data is used deliberately far more in post-training. One possible reason is that pre-training aims to add knowledge, and AI is better at rephrasing known things than at producing new knowledge. Another is that instruction and preference data are the hardest to make by hand.
- Models trained on the internet probably already absorb AI-generated text. Deliberate examples exist too, such as Cosmopedia (2024), 25 billion tokens of textbooks, stories and articles written by Mixtral.

### Preference data and position bias
*Source: AI Engineering*

- Having AI pick the better of two responses is straightforward, but judges have biases, such as **first-position bias** toward the option shown first.
- NVIDIA's fix was to ask twice with the order swapped, and to keep a pair only if the same response won both times.

### Which half to generate
*Source: AI Engineering*

- AI can write the instructions, the responses or both. Coverage comes from instruction generation: list topics, keywords or instruction types (or write templates), then generate a set number for each. AI can write the topic list and templates too. For each instruction, generate one or more responses.
- Book example: UltraChat (Ding et al., 2023) asked ChatGPT for 30 everyday topics, 30 to 50 subtopics for each, then instructions and responses for every subtopic, giving a multi-turn dataset.
- Book example: Alpaca (Taori et al., 2023) started with 175 varied seed examples from Self-Instruct and used text-davinci-003 to generate 52,000 similar pairs. One seed asks for New Year's resolutions, and a generated task asks for ideas for a conference room.

### Reverse instruction
*Source: AI Engineering*

- AI writes short instructions well, but long responses are more likely to include hallucinations.
- **Reverse instruction** therefore starts from good human-written long content, such as stories, books or Wikipedia articles, and asks AI for the prompt that would have produced it. The response stays human and trustworthy.
- Li et al. (2023) used this to bootstrap a model without new annotation. Train a weak model on a few seeds, have it write instructions for high-quality content, finetune it on the result, and repeat. In theory a model could keep improving this way; Huyen doubts it holds in practice.
- Applied example (not from the book): your best pull requests are the human-written responses. Ask a model to write the ticket each one answers, and you have instruction data whose outputs passed review.

### Long-context data
*Source: AI Engineering*

- To extend a model from 8K to 128K tokens, split long documents into chunks under 8K and generate question-answer pairs from each chunk, where the current model is competent. Then train on those pairs with the full long document as context, so the model must find the answer in far more text.

### Llama 3's coding pipeline
*Source: AI Engineering*

- Llama 3's paper describes a full synthetic pipeline for code. AI generates varied problem descriptions, then solutions in several languages. Including general rules of good programming and chain-of-thought reasoning improved the solutions.
- Every solution goes through parsers and linters, which catch faults such as missing imports and uninitialised variables, and then unit tests, also written by AI.
- A failing solution goes back to the model with the problem, the bad code and the tool feedback for revision. Only examples passing every check are kept. About 20% of solutions were wrong at first and then corrected themselves.
- Working code is translated into other languages and kept only if it passes tests. Finally AI writes conversations, explanations and documentation about the code, filtered by back-translation.
- The pipeline yielded more than 2.7 million coding examples for supervised finetuning of Llama 3.1.
- *Note:* The weak link is that the same kind of model writes both the code and its tests. If it misreads the problem, both can be wrong in the same way and still pass, so a passing suite is evidence of consistency, not of meeting the requirement.

### People synthesise what they can check
*Source: AI Engineering*

- Generated data can be judged like any AI output, by functional correctness or by AI judges, and most of these methods also apply to human-made data.
- This explains why code is so popular in synthetic data: you can run it. Most of Llama 3's synthetic data is code, and all three of its methods can be checked by execution or back-translation.
- It is the same logic as evaluation-driven development, in which companies favour applications they can evaluate.

### AI verifiers
*Source: AI Engineering*

- Where nothing can be executed, use an AI judge or a specialised scorer. It can score examples from 1 to 5, sort them into good or bad, or check them against a written set of requirements. Factual inconsistency detectors can remove likely hallucinations.

### Creative checks
*Source: AI Engineering*

- To see whether synthetic data resembles real data, train a detector to tell them apart. If it succeeds easily, the synthetic data is poor.
- For academic-style text, train a classifier to predict whether a paper would be accepted at a conference such as NeurIPS, and drop the clear rejects.
- Topic detection removes off-topic examples, and anomaly detection flags outliers that may be faulty.

### Heuristic filters
*Source: AI Engineering*

- Drop examples that are empty or too short, and cut or drop ones that are too long. You can also filter by keyword, author, date, source or other metadata.
- Self-Instruct removed repetitive examples, instructions that were too long or too short, identical instructions with different responses, and outputs that merely repeated the input.
- The final test is always whether the data improves the model, and Huyen says synthetic data has passed it for many models.
- Applied example (not from the book): order the checks like a CI pipeline. Run cheap filters first (length, schema, duplicates), then compile and test, and save AI judging and human sampling for what survives.

### Limit one: quality control
*Source: AI Engineering*

- Synthetic data can be poor, and people will not trust it unless they can verify it. Better verification methods are what would make it more useful.

### Limit two: superficial imitation
*Source: AI Engineering*

- Gudibande et al. (2023) found that models trained to imitate others copy their style well but struggle with factual accuracy and with tasks outside the training data.
- Imitation can even teach hallucination. If a student learns from solutions it is not capable of producing itself, it learns to write things that look like solutions. Human annotators cause the same problem when they use knowledge the model lacks.
- The authors conclude that better reasoning requires better base models, not more imitation.

### Limit three: model collapse
*Source: AI Engineering*

- **Model collapse** (Shumailov et al., 2023) is the lasting damage from training again and again on AI-generated data. It was shown in several model types including LLMs, and can happen in pre-training and post-training.
- One explanation is that models over-produce likely events and under-produce rare ones. Repeated over generations, the common crowds out the rare, and the model forgets it. Book example: "does not have cancer" is far more common than "has cancer", so the rare case fades.
- Mixing in real data may prevent it. Gerstgrasser et al. (2024) argue that collapse is inevitable with purely synthetic data but avoidable with a mix, and other studies agree. None gives a recommended ratio.
- Large synthetic shares can work. Li et al. (2024) found synthetic math data nearly as good as real for Llama 2-7B, with no clear levelling off up to about a million examples. Nemotron-4 340B-Instruct used 98% synthetic data in post-training. Both tested only one generation, though, so they do not rule out collapse.
- Bias can also build up. Taori and Hashimoto (2023) showed that training on earlier model outputs can amplify existing bias, less so when outputs stay faithful to the original data distribution.
- Applied example (not from the book): support tickets show how this works. If a bot trains each quarter on its own past answers, the odd one-in-a-thousand issue vanishes, so tag each record as human or AI and keep a protected set of rare human cases.

### Limit four: obscured lineage
*Source: AI Engineering*

- **Data lineage** is the record of where data came from. AI generation hides it, because a model may reproduce its training data without telling you.
- If the generator was trained on material that violates copyright, your model may inherit the problem.
- If the generator was trained on benchmark B and you evaluate on B, your good score may be contamination. Without lineage, it is hard to judge a model's commercial safety or trust its results.

### Teacher and student
*Source: AI Engineering*

- **Model distillation** (Hinton et al., 2015) trains a small **student** to imitate a larger **teacher**, usually to get a cheaper, faster model with comparable ability.
- Book example: DistilBERT is 40% smaller than BERT and 60% faster, while keeping 97% of its language comprehension.
- The student can be trained from scratch, like DistilBERT, or finetuned from an existing model. Alpaca is Llama-7B finetuned on outputs from the 175B text-davinci-003; it behaves similarly at 4% of the size.
- Synthetic instructions often go with adapter methods. BuzzFeed finetuned Flan-T5 with LoRA on text-davinci-003 output and cut inference cost by 80%, though how well the model performed was not clear.
- Check the licence first, because many models forbid using their output to train others, especially competitors.
- *Note:* "Behaves similarly" for Alpaca should be read alongside the superficial imitation finding above: matching style on familiar prompts is the easy part.

### The student can beat the teacher
*Source: AI Engineering*

- Not all training on synthetic data is distillation. Distillation treats the teacher as the gold standard, but a student can start stronger and end stronger.
- Book example: NVIDIA trained a 340B base model, then finetuned it on data from the smaller Mixtral-8x7B-Instruct. Nemotron-4-340B-Instruct beat its teacher on many tasks.
- `[E]` The book calls Mixtral a 56-billion-parameter model, apparently from 8 × 7. Its experts share the other layers, and the total is about 47 billion. The point that the teacher is smaller still holds.

### Learning from yourself needs a filter
*Source: AI Engineering*

- Llama 3's authors found that training on a stronger model's output helps a lot, while training indiscriminately on a model's own output does not help and can hurt. With verification, and using only data that passed, they could keep improving a model on its own output.
- *Note:* this ties the topic together. The generator matters less than the check: verification adds information, namely which outputs are right, that the model did not already supply by producing them.

### Order, trial runs and originals
*Source: AI Engineering*

- With large data, each step can take hours or days, so order the steps to save work. If cleaning is slower than deduplicating, deduplicate first; if filtering is faster than deduplicating, filter first.
- Try scripts on a sample before running them on everything.
- Never change data in place. Keep the original, because others may need it processed differently and your script may have a bug.
- Huyen recommends reading model papers that disclose their data work for practical tips.

### Inspect first
*Source: AI Engineering*

- Ask where the data came from, how it was processed and what it was used for. Plot the distribution of tokens, input and response lengths, topics and languages, and split the plots by source, date and annotator.
- Look for outliers and ask why they exist. Some annotators may write shorter answers or score too generously, and you must decide what to do with their work.
- Where examples have several annotations, measure disagreement between annotators and resolve the conflicts.
- Book example: Peng et al. (2023) at Microsoft compared GPT-3 and GPT-4 on the same instructions by counting verb-noun pairs and response lengths. GPT-4's responses tended to be longer.
- `[E]` The book also says GPT-4 used a broader range of verb-noun pairs. The chart it reproduces reports 5,229 unique pairs for GPT-4 and 6,133 for GPT-3, which points the other way.

### Look at the data yourself
*Source: AI Engineering*

- Statistics do not replace reading examples. Huyen says fifteen minutes of staring at data usually saves her hours, and she cites OpenAI co-founder Greg Brockman's view that few activities in machine learning offer so much value for so little prestige.
- Annotate a few examples yourself and compare with the given labels to judge how far to trust them. Fact-check responses, and look for identical queries with different responses, or the reverse.
- Applied example (not from the book): put it in the pull request template for dataset changes: "I read 30 random rows and annotated 5 myself; I disagreed with N."

### Deduplicate
*Source: AI Engineering*

- Duplicates distort the distribution. Book example: in a tiny product dataset, one $20 red pencil appears three times, so the model might conclude that red things are expensive.
- They can also contaminate tests, if one copy lands in training and another in the test set.
- Book example: Hernandez et al. (2022) at Anthropic found that repeating 0.1% of the data 100 times could make an 800M-parameter model perform like a 400M one, although the other 90% of tokens were unique. Even harmless duplicates waste compute.
- Decide what counts as a duplicate: whole documents, passages repeated within one document, or a popular quote found across many. Then set the unit (document, paragraph, sentence, token) and the threshold (exact, or say 80% overlap).
- **Pairwise comparison** checks every example against every other by exact, n-gram, fuzzy or semantic match. It is thorough but expensive on large sets.
- **Hashing** puts examples into buckets and compares only within each bucket; MinHash and Bloom filters are common tools.
- **Dimensionality reduction** shrinks the representation first, then compares, using many of the same methods as vector search.
- Libraries include dupeGuru, Dedupe, datasketch, TextDistance, TheFuzz, deduplicate-text-datasets, and Huyen's own lazyNLP.
- *Note:* The two hashing tools do different jobs. MinHash finds near-duplicates; a Bloom filter tells you whether an exact item (or n-gram) has probably been seen before.

### Clean and filter
*Source: AI Engineering*

- Remove extraneous formatting. Databricks found that stripping needless Markdown and HTML raised accuracy by 20% and cut input tokens by 60%.
- Remove whatever policy forbids: personal data, sensitive or copyrighted material, toxic content, and fields you may not use such as name, gender or zip code.
- Remove low-quality data with the verification methods above and with rules you discover by reading. Kern et al. (2024) found that annotators' work got worse in the later half of a session, probably from boredom or fatigue.
- If you still have more than you can use, pick the most useful. **Active learning** selects examples the model would learn most from, and **importance sampling** selects those most important to the task. Both need a good way to score examples; Sorscher et al. (2022) argue that good pruning metrics could greatly cut deep learning costs.

### Format for the model
*Source: AI Engineering*

- Each model expects a certain tokenizer and chat template, and the wrong template causes strange bugs.
- A finetuning instruction is usually simpler than the prompt it replaces, because the examples teach what the task description used to explain.
- Book example: a prompt labelling food as edible or inedible used three examples (burger, car, mushroom). In finetuning, each becomes a training row, and the final prompt can be just the item and an arrow. This also saves input tokens.
- Format affects results, so test a few variants.
- At inference, match the training format exactly. If training used `burger -->`, then leaving out the arrow, adding an "Item:" prefix or adding a trailing space can all cause trouble.
- Applied example (not from the book): keep the template in one shared function used by both the training script and the production service, and add a test that compares their output byte for byte.

### Judgment stays human
*Source: AI Engineering*

- The principles are simple even though the work is intricate: decide the behaviour you want, design examples that show it, and balance quality, coverage and quantity.
- Annotation is hard and writing guidelines is harder; generating data is hard and verifying it is harder still. You cannot automate deciding what data you want or paying attention to detail.
- Huyen was struck by how much creativity dataset design involves, and hopes the book's techniques inspire readers' own.
- With a good dataset and a trained model, the next question is how to serve it with low latency and cost.

### The short version

- A dataset is a specification written in examples. Where the examples disagree, the model will be vague.
- A small clean set usually beats a large noisy one, and coverage matters as much as quality.
- Generating data has become cheap. Checking it hasn't.

### Recall questions

- What are the three goals to balance in a dataset?
- What are the main risks of training on AI-generated data?
- Why start with around 50 examples?

## Making Inference Fast and Cheap

> What limits the speed and cost of running a model, and which fixes are safe?

### Better, cheaper, faster
*Source: AI Engineering*

- Besides better output, two goals never go out of date: **faster** and **cheaper**.
- Latency can destroy the value of a prediction, not just annoy the user.
  - Book example: a model that forecasts tomorrow's stock price but needs two days per forecast is worthless however accurate it is.
- Cost has the same veto power: if inference costs more than the value it creates, the application has no return on investment.
- Speed and cost sometimes improve together. Lowering numerical precision shrinks a model and also makes it run faster.
- More often they conflict. The best hardware may cut latency while raising the bill, so an optimisation goal needs a stated priority.

### Three levels at which to optimise
*Source: AI Engineering*

- **Model level**: change the trained model (compress it) or its architecture (for example, relieve the attention bottleneck).
- **Hardware level**: design more capable chips. The book explains accelerators but leaves chip design out of scope.
- **Service level**: change how requests are scheduled and resources allocated on given hardware, using knowledge of traffic patterns.
- Huyen's archery analogy: model work makes better arrows, hardware work trains a stronger archer, and service work refines the whole shooting process, including bow and aiming conditions.
- The field is interdisciplinary because a bottleneck can sit anywhere in the stack: it draws in model researchers, application developers, system engineers, compiler designers, hardware architects and data center operators.

### Why API users should still care
*Source: AI Engineering*

- If you call a hosted model, the provider does most of this work. Teams that self-host open source models own building, optimising and maintaining the service.
- Even without implementing anything, knowing the techniques lets you compare providers, read their claims critically and diagnose your own latency or cost problems.

### Training versus inference
*Source: AI Engineering*

- **Training** builds a model; **inference** uses it to compute an output for an input. Training needs a forward and a backward pass, while inference needs only the forward pass.
- Unless you train or finetune, inference is the only phase you will run.
- A break-even relationship that Huyen credits to Mark Saroufim: a model is worth developing only if `T ≤ p × N`, where `T` is total training cost, `p` the price charged per inference call and `N` the number of calls sold.
  - The consequence is that heavy usage lets the developer spread training cost and lower the price per call.
  - The relationship does not bind third-party hosts of open models, because they never paid `T`.
- *Note:* the inequality leaves out the cost of serving each call. A stricter version is `T ≤ (p − c) × N`, where `c` is the marginal inference cost. This is why inference optimisation affects whether a model is viable at all.

### Inference server versus inference service
*Source: AI Engineering*

- An **inference server** hosts models, has access to the hardware, allocates resources to run the right model and returns the response.
- An **inference service** is the wider system around it, which also receives, routes and possibly preprocesses requests.
- Model APIs such as OpenAI's and Google's are inference services.

### Compute-bound versus memory bandwidth-bound
*Source: AI Engineering*

- Optimization begins by locating the bottleneck. A city planner relieves the congested junction, not the empty road.
- **Compute-bound** work is limited by the number of calculations. Book example: decrypting passwords, where the mathematics dominates.
- **Memory bandwidth-bound** (or simply **bandwidth-bound**) work is limited by how fast data moves through the system. Book example: training on GPUs with data held in CPU memory, where the CPU-to-GPU transfer dominates.
- The diagnosis determines the remedy: compute-bound work benefits from more chips or higher FLOP/s, while bandwidth-bound work benefits from higher bandwidth. Buying the wrong resource changes little.

### The "memory-bound" ambiguity
*Source: AI Engineering*

- Some people use **memory-bound** to mean limited by bandwidth, others to mean limited by *capacity*, whose symptom is the out-of-memory (OOM) error.
- Huyen's anecdotal observation is that systems and GPU engineers usually mean bandwidth, whereas ML and AI engineers usually mean capacity. The Roofline paper uses the bandwidth sense.
- She argues that a capacity limit often turns into a bandwidth limit. A model too large for the GPU can be split between GPU and CPU memory, after which the pain comes from the transfers. With fast enough transfers, the split would hurt little.

### Arithmetic intensity and the roofline chart
*Source: AI Engineering*

- The distinction comes from the paper "Roofline" (Williams et al., 2009).
- **Arithmetic intensity** is the number of arithmetic operations performed per byte of memory accessed. It classifies an operation as compute-bound or bandwidth-bound.
- A **roofline chart** plots achievable FLOP/s against arithmetic intensity on log scales. Tools such as NVIDIA Nsight can produce one for your workload.
  - The sloped part of the roof is the bandwidth-bound region: performance rises with the work done per byte.
  - The flat part is the compute-bound region: the chip is already at its peak FLOP/s.
  - A point far beneath the roof has room for improvement on the hardware you already have.

### Different workloads have different bottlenecks
*Source: AI Engineering*

- Image generators such as Stable Diffusion are typically compute-bound, while autoregressive language models are typically bandwidth-bound.
- At the time of writing, many AI and data workloads are bandwidth-bound because transformers dominate and accelerators have limited bandwidth. Huyen expects future hardware and software to shift them towards being compute-bound.

### Prefill and decode
*Source: AI Engineering*

- **Prefill** processes all the input tokens in parallel and fills the initial KV cache. It is limited by operations per second, so it is **compute-bound**.
- **Decode** generates one output token at a time. Every step must move large matrices, such as the weights, to the compute units, so it is **memory bandwidth-bound**.
- A footnote gives the mechanism: each decode step reads the entire model from high-bandwidth memory to produce one token. It moves a huge number of bytes for few calculations, leaving compute idle.
- Book example: the question about who wrote the book *Chaos* is prefilled in one step, and the answer beginning "James Gleick" is then decoded token by token until an end-of-sequence token.
- The balance between the two depends on context length, output length and batching strategy. Long contexts usually push the workload towards bandwidth-bound, though the techniques below can counter that.
- Because the profiles differ so much, production systems often run the two phases on separate machines.
- Applied example (not from the book): classifying a 5,000-token log excerpt with a one-word label is almost all prefill. Generating a full test class from a short prompt is almost all decode. The same model on the same GPU needs different tuning for each.

### Online and batch inference APIs
*Source: AI Engineering*

- **Online APIs** optimise for latency and process requests on arrival. They may still group requests when the delay is negligible.
- **Batch APIs** optimise for cost. Tolerating delay lets the provider batch more aggressively and use cheaper hardware.
  - Book example: at the time of writing, Google Gemini and OpenAI offered batch APIs at a 50% discount with turnaround in hours instead of seconds or minutes.
- Online suits customer-facing work such as chatbots and code generation.
- Batch suits work nobody is waiting for. The book lists:
  - synthetic data generation;
  - periodic reporting, such as summarising Slack messages, measuring brand sentiment on social media or analysing support tickets;
  - onboarding customers whose uploaded documents all need processing;
  - reprocessing all data when migrating to a new model;
  - generating personalized recommendations or newsletters for a large customer base;
  - reindexing an organisation's knowledge base.
- Offering both also protects an overloaded service. If demand `Y` exceeds the `X` requests per second you can serve without degradation, moving non-urgent users to batch keeps capacity for urgent requests.
- Applied example (not from the book): a nightly job that uses an LLM to review a repository's test design belongs on a batch API. The review comment on an open pull request belongs on an online one.

### Streaming
*Source: AI Engineering*

- **Streaming mode** returns each token as it is generated, which shortens the wait before the user sees something.
- Its price is safety: you cannot score a complete response before showing it, so users may see bad output. The partial remedy is to update or retract the response once a problem is detected.

### Batch inference meant something else in traditional ML
*Source: AI Engineering*

- In traditional ML, *online* means predictions are computed after a request arrives, and *batch* means they are precomputed before any request arrives.
- Precomputing works when inputs are finite and predictable. A recommender can compute results for every user in advance and fetch them at visit time.
- Foundation models take open-ended prompts, so outputs generally cannot be precomputed. A foundation model batch API still computes after receiving the request, only later. What often *is* known in advance is the system prompt, which prompt caching exploits.

### Latency has parts
*Source: AI Engineering*

- **Latency** is the time from sending a query to receiving the full response. For streamed generation, one number hides two different experiences, so it is split.
- Response quality is treated here as a property of the model and not of the service. Users see latency; developers must also watch throughput and utilization because these determine cost.

### Time to first token (TTFT)
*Source: AI Engineering*

- **TTFT** is how long the user waits for the first token. It corresponds to prefill and therefore depends on input length.
- Expectations vary by application: a chatbot should seem instantaneous, while someone summarising a long document will wait.
- A historical footnote: early chatbots were criticised for replying *too* quickly, and Lufthansa deliberately delayed its bot to make it seem human (reported in May 2017). Huyen says familiarity has since removed that concern.

### Time per output token (TPOT)
*Source: AI Engineering*

- **TPOT** is the time for each output token after the first. At 100 ms per token, a 1,000-token response takes 100 s.
- In streaming, generation only needs to keep slightly ahead of the reader. Huyen puts a very fast reader at about 120 ms per token, so around 6-8 tokens per second suffices for most uses.
- Close variants are **time between tokens** (TBT, used by LinkedIn) and **inter-token latency** (ITL, used by NVIDIA).
- *Note:* the reading-speed target applies only when a person reads the output live. For code, hidden reasoning or JSON passed to another service, nobody is reading, and faster TPOT directly shortens the task.

### Combining and trading TTFT and TPOT
*Source: AI Engineering*

- Total latency = `TTFT + TPOT × number of output tokens`.
- Two services with the same total can feel different: one starts at once and trickles, the other pauses and then flows. Which users prefer is a question for user studies.
- Moving compute instances from decode to prefill lowers TTFT and raises TPOT, and the reverse also holds.

### The model's first token is not always the user's
*Source: AI Engineering*

- In chain-of-thought or agentic flows, the model generates steps the user never sees.
- Book example: a system (1) generates a hidden plan, (2) takes actions and logs their hidden outputs and (3) writes the final answer. The model's TTFT is measured at step 1, but the user's clock runs until step 3.
- Some teams therefore track **time to publish**: the time until the first token the user actually sees.
- Applied example (not from the book): for an agent answering wiki questions, record both the model span's TTFT and the first byte rendered in the browser. A healthy model metric can hide a 20-second wait caused by tool calls.

### Report percentiles, not averages
*Source: AI Engineering*

- Latency is a distribution, and one outlier can distort its mean.
- Book example: ten TTFT values are all between 90 and 110 ms except one of 3,000 ms. The average is 390 ms, although nine of the ten requests took about 100 ms.
- The outlier still deserves investigation. It may come from a network error or an unusually long prompt.
- The median (**p50**) describes the typical request. **p90, p95 and p99** expose the tail.
- Plotting TTFT against input length separates "slow because the prompt is long" from "slow because something broke".
- Applied example (not from the book): in Grafana, chart TTFT p50, p95 and p99 from Prometheus histograms, with a label for input-length bucket. Alert on p95 within each bucket so a few long documents do not trigger false alarms.

### Throughput
*Source: AI Engineering*

- **Throughput** is the number of output tokens per second (TPS) a service generates across all users and requests.
- Input and output throughput should be counted separately, because prefill and decode have different bottlenecks and are often decoupled. Used without qualification, throughput usually means output tokens.
- **Tokens/s/user** shows how the system scales as users are added.
- Request-based measures are requests per second (RPS) or, because foundation model requests can take seconds, completed requests per minute (**RPM**). RPM shows how a service handles concurrency, and providers may throttle too many concurrent requests.
- What counts as good throughput depends on model, hardware and workload. Smaller models, higher-end chips and consistent input and output lengths all help.
- Comparing token throughput between models is only approximate because their tokenizers define tokens differently. Cost per request is a fairer comparison.

### From throughput to cost
*Source: AI Engineering*

- Decode example: $2 per hour at 100 output tokens/s is 360,000 tokens per hour, or about $5.556 per million output tokens. At 200 output tokens per request, 1,000 requests cost $1.11.
- Prefill example: $2 per hour at 100 requests prefilled per minute gives $0.33 per 1,000 requests.
- The total is $1.11 + $0.33 = $1.44 per 1,000 requests.
- The formula to remember: cost per million tokens = hourly cost ÷ (tokens per second × 3,600) × 1,000,000.
- *Note:* the calculation assumes full load. At 25% real load the effective cost is four times higher, which is often what decides between self-hosting and a pay-per-token API.

### The latency/throughput trade-off
*Source: AI Engineering*

- Batching and similar techniques raise throughput but can lengthen each request.
- Book example: LinkedIn's AI team, reflecting in 2024 on a year of deploying generative AI products, reported that doubling or tripling throughput is not unusual if you sacrifice TTFT and TPOT.

### Goodput
*Source: AI Engineering*

- **Goodput** is the number of requests per second that meet the service's latency objective (SLO). The idea is borrowed from networking.
- It matters because optimising only throughput and cost can produce a busy service that disappoints everyone.
- Book example: the objective is TTFT of at most 200 ms and TPOT of at most 100 ms. A service completes 100 requests per minute, but only 30 meet both limits, so goodput is 30 per minute.
- `[E]` The book expands SLO as "software-level objective". The standard term is **service-level objective**.
- Applied example (not from the book): load-test a model server by raising concurrency until goodput peaks, not until throughput peaks. Throughput normally continues to climb after goodput has begun to fall.

### Why GPU utilization misleads
*Source: AI Engineering*

- **Utilization** compares the resource in use with the total available.
- The GPU utilization figure in NVIDIA's `nvidia-smi` (System Management Interface) is the percentage of *time* the GPU is processing anything. If it is active for 5 of 10 hours, it reports 50%.
- It says nothing about how much work was done in that time.
  - Book example: a GPU capable of 100 operations per second reports 100% utilization while doing one operation per second.

### Model FLOP/s Utilization (MFU)
*Source: AI Engineering*

- **MFU** is observed throughput divided by the theoretical throughput at the chip's peak FLOP/s. If a chip could generate 100 tokens/s at its advertised peak and you get 20, MFU is 20%.
- The concept is old, but the name comes from the PaLM paper (Chowdhery et al., 2022).
- That paper's figures: GPT-3 (175B, V100) 21.3%; Gopher (280B, 4,096 TPU v3) 32.5%; Megatron-Turing NLG (530B, 2,240 A100) 30.2%; PaLM (540B, 6,144 TPU v4) 46.2%.
- For *training*, above 50% was generally considered good at the time of writing, so all four examples fall short.
- Training usually achieves higher MFU than inference because its workload is predictable and batches well. Within inference, prefill achieves higher MFU than decode.
- The denominator deserves suspicion. Huyen describes "peak FLOP/s hacking", in which chip makers may measure peaks under special conditions, such as sparse matrices of particular shapes. A flattering peak makes high MFU harder to reach.

### Model Bandwidth Utilization (MBU)
*Source: AI Engineering*

- **MBU** is the share of achievable memory bandwidth in use. Using 500 GB/s of a 1 TB/s peak is 50%.
- Bandwidth used = `parameter count × bytes per parameter × tokens per second`. MBU divides that by the chip's theoretical bandwidth.
- This shows why quantization helps decoding: fewer bytes per parameter means less data moved per token.
- Book example: a 7B-parameter model in FP16 (2 bytes) at 100 tokens/s on an A100-80GB with 2 TB/s of bandwidth has an MBU of 70%.
- `[E]` The book writes the intermediate step as 7B × 2 × 100 = 700 GB/s. The product is **1,400 GB/s**. The stated 70% is right only with the corrected figure, since 1,400 / 2,000 = 70%, while 700 / 2,000 would be 35%.
- *Note:* the formula assumes one read of the weights per token, so it describes a single sequence. In a batch, one read serves many sequences, and inserting total tokens/s would overstate bandwidth.
- Rearranged, the formula gives a quick ceiling: maximum single-stream tokens/s ≈ memory bandwidth ÷ model size in bytes.

### Interpreting utilization
*Source: AI Engineering*

- Throughput is linear in both MFU and MBU, so some people use it as a proxy for them.
- Compute-bound work tends towards high MFU and low MBU; bandwidth-bound work shows the opposite.
- Book example: Databricks (2024) served Llama 2-70B in FP16 on 8-chip A100, H100 and Gaudi 2 systems. MBU fell from roughly 33-42% with one user to about 14-19% with 256 (values read from a chart). Huyen's likely explanation is that more users add computation per second, moving the workload from bandwidth-bound to compute-bound.
- High utilization is not the goal. Getting jobs done faster and cheaper is, and rising utilization means nothing if cost and latency both rise too.

### Hardware and AI history are intertwined
*Source: AI Engineering*

- Insufficient computing power contributed to the first AI winter in the 1970s.
  - In *Perceptrons* (1969), Marvin Minsky and Seymour Papert argued that networks with hidden layers would still achieve little. Computers of the 1960s could run only one-layer networks, so nobody could test the claim, and it was later cited as a key reason funding dried up.
- Computing power also helped start the 2012 deep learning revival. AlexNet (Krizhevsky et al., 2012) is commonly credited as the first paper to train a neural network successfully on GPUs.
  - Work at that scale had needed thousands of CPUs, as in a Google system released a few months earlier. A couple of GPUs were within reach of PhD students, which widened participation.

### What an accelerator is
*Source: AI Engineering*

- An **accelerator** is a chip designed to speed up a specific kind of computation. An **AI accelerator** targets AI workloads, and GPUs are the dominant type.
- **CPUs** have a few powerful cores (up to about 64 on high-end consumer machines) and excel at single-threaded work such as operating systems, I/O and complex sequential processes.
- **GPUs** have thousands of smaller cores for work that divides into many independent calculations, such as graphics.
- Machine learning suits GPUs because it is mostly matrix multiplication (**matmul**), which parallelizes well. Two cited papers estimate that matmul makes up more than 90% of a neural network's floating point operations.
- Parallelism raises compute capacity but makes memory design and power consumption harder.
- A footnote on naming: Jensen Huang said in a 2022 interview that NVIDIA considered names such as GPGPU or XGU, but trusted buyers to know that a GPU does more than graphics.

### The accelerator landscape
*Source: AI Engineering*

- Alternatives to NVIDIA's GPUs that the book names: AMD's newer GPUs, Google's TPU, Intel's Habana Gaudi, Graphcore's IPU, Groq's LPU and Cerebras' wafer-scale chip.
- *Note:* the book calls the Cerebras product a "Wafer-Scale Quant Processing Unit (QPU)". Cerebras itself uses the name Wafer-Scale Engine, so check before repeating the book's term.

### Chips specialized for inference
*Source: AI Engineering*

- Desislavov et al. (2023) report that inference can cost more than training in commonly used systems, and accounts for up to 90% of machine learning costs for deployed AI.
- The two workloads want different hardware. Training needs far more memory because of backpropagation, copes less well with low precision and emphasizes throughput. Inference usually aims for low latency.
- Inference chips are therefore often optimised for lower precision and faster memory access instead of large memory capacity.
  - Book examples: Apple Neural Engine, AWS Inferentia and Meta's MTIA; for edge devices, Google's Edge TPU and NVIDIA Jetson Xavier.
- Some chips are specialized for one architecture, such as the transformer. Influence also runs the other way: according to a footnote, Google designed the transformer to run fast on TPUs and it was only later optimised for GPUs.

### Compute primitives
*Source: AI Engineering*

- A chip combines compute units optimised for **scalars**, **vectors** or **tensors**.
- GPUs traditionally supported vector operations, and many now include tensor cores. TPUs were built with tensor operations as their main primitive.
- A model runs efficiently only if its operations suit the chip's memory layout and primitives.

### Characteristic 1: computational capability
*Source: AI Engineering*

- It is measured in **FLOP/s**, the peak number of floating point operations per second. Applications almost never reach the peak.
- Lower precision allows more operations per second, because adding two 32-bit numbers generally takes twice the computation of adding two 16-bit numbers. The ratio is not exactly two in practice, since chips are optimised differently.
- Book example: an NVIDIA H100 SXM is rated, with sparsity, at 989 teraFLOP/s for TF32 (a 19-bit format despite its name), 1,979 for BF16 or FP16 and 3,958 for FP8.
- *Note:* "with sparsity" matters. These ratings assume a favourable structure in the data, so dense workloads should expect a lower ceiling. This is the peak inflation Huyen warns about.

### Characteristic 2: memory size and bandwidth
*Source: AI Engineering*

- Thousands of cores sit idle unless data reaches them quickly, so GPU memory needs higher bandwidth and lower latency than CPU memory. This helps explain why it costs more.
- CPUs typically use **DDR SDRAM**, which has a 2D structure. High-end GPUs often use **HBM** (high-bandwidth memory), which is stacked in 3D. Lower-end and mid-range GPUs may use GDDR.
- An accelerator works with three memory levels:
  - **CPU DRAM**: the slowest at about 25-50 GB/s. Laptops have around 16-64 GB, and workstations can have 1 TB or more.
  - **GPU HBM**: close to the GPU, at about 256 GB/s to over 1.5 TB/s.
  - **On-chip SRAM**: L1, L2 and sometimes L3 caches, plus register files and shared memory. It often exceeds 10 TB/s but is typically 40 MB or smaller.
- *Note:* the book says consumer GPUs have about 24-80 GB of HBM. That sits awkwardly with its own footnote about GDDR in cheaper cards. Consumer cards mostly use GDDR, and 80 GB is a data center capacity.
- Much GPU optimisation means exploiting this hierarchy, but PyTorch and TensorFlow did not offer fine-grained memory control at the time of writing. That drives interest in CUDA (NVIDIA, proprietary), Triton (OpenAI) and ROCm (AMD's open source alternative).

### Characteristic 3: power consumption
*Source: AI Engineering*

- Computation is transistors switching, which uses energy and generates heat, and cooling uses still more. An A100 has 54 billion transistors and an H100 has 80 billion.
- Book example: an H100 at peak for a year uses about 7,000 kWh, compared with about 10,000 kWh for an average US household.
- *Note:* assuming a 700 W chip, a full year gives about 6,100 kWh, so 7,000 is a rounded-up estimate or includes some overhead.
- Electricity is thus a bottleneck to scaling. A site for tens of thousands of GPUs must guarantee power, and cheap power in remote regions can add network latency that hurts inference.
- **Maximum power draw** is the peak under full load. **TDP** (thermal design power) is the heat a cooling system must remove under typical workloads, and is a proxy for power. Maximum draw is roughly 1.1 to 1.5 times TDP.
- Cloud users do not manage cooling or electricity, but the figures still show environmental impact.

### Selecting an accelerator
*Source: AI Engineering*

- Three questions decide: can it run the workload, how long will it take, and what will it cost?
- FLOP/s, memory size and memory bandwidth answer the first two.
- Compute-bound workloads justify paying for FLOP/s. Memory-bound workloads justify paying for bandwidth and capacity.
- Cloud cost is usage-based and, in Huyen's view, fairly similar between providers. Owned hardware costs its purchase price plus power.
- Applied example (not from the book): treat this like a capital investment. Estimate the tokens you will really generate, compute cost per million tokens for owned and rented options, and find the utilization at which owning wins. Optimism about utilization is the usual mistake.

### Optimization can change behaviour
*Source: AI Engineering*

- Ideally speed-ups leave quality alone, but many model-level techniques degrade it because they modify the model.
- Book example: Cerebras (2024) tested the same Llama 3.1 models (70B and 8B Instruct) as served by Fireworks, Together, Groq and Cerebras. Scores were close but not identical across benchmarks.
- *Note:* Cerebras is also one of the vendors compared, so treat the ranking cautiously. The lasting lesson is that a model name does not fully specify behaviour.
- Applied example (not from the book): put a contract-test suite in front of the provider interface. Run the same evaluation set whenever you change host, quantization or model version, just as you would test an API client against a new server version.
- Three characteristics of transformer language models make inference expensive: size, autoregressive decoding and attention.

### Compression: quantization
*Source: AI Engineering*

- **Model compression** reduces model size, which often also increases speed. **Quantization** does so by lowering numerical precision (see *Finetuning in Practice*).
- Weight-only quantization is by far the most popular compression method because it is easy, works out of the box for many models and is very effective. Going from 32 to 16 bits halves the memory footprint.
- It is nearing a floor, since a value cannot use fewer than 1 bit.

### Compression: distillation
*Source: AI Engineering*

- **Distillation** trains a small model to mimic a large one (see *Building Datasets*). It is common because the small model can match the large one on the behaviour you need.

### Compression: pruning
*Source: AI Engineering*

- **Pruning** rests on the idea that a subset of a large model's parameters may capture its behaviour. The term has two meanings:
  - removing whole nodes, which changes the architecture and reduces the parameter count;
  - setting the least useful parameters to zero, which leaves the count unchanged but makes the model **sparse**, saving storage and speeding up computation.
- A pruned model can be used directly or finetuned to recover lost quality. Pruning can also reveal good smaller architectures (Liu et al., 2018), which can then be trained from scratch (Zhu et al., 2017).
- Evidence in favour: Frankle and Carbin (2019) cut non-zero parameters by over 90% in certain networks without losing accuracy.
- It is still uncommon in practice for three reasons: it requires understanding the original architecture, its gains are often much smaller than those of other methods, and not all hardware exploits sparsity.

### The autoregressive decoding bottleneck
*Source: AI Engineering*

- Generating tokens one after another is slow: at 100 ms per token, 100 tokens take 10 s.
- It is also expensive. An output token cost roughly two to four times an input token across providers at the time of writing.
- Anyscale (Kadous et al., 2023) found that one output token can affect latency as much as 100 input tokens.
- Small improvements in decoding therefore yield visible gains. The three techniques below illustrate possible solutions in a field that is still moving.
- Applied example (not from the book): asking a code model for a diff instead of a whole rewritten file cuts output tokens. That is often a larger latency win than trimming the prompt, and requires no serving change.

### Speculative decoding
*Source: AI Engineering*

- **Speculative decoding** (or speculative sampling) has a fast, weaker **draft model** propose tokens that the **target model**, the one you actually want, then verifies.
- The loop:
  1. The draft model generates `K` tokens.
  2. The target model checks all `K` in parallel.
  3. The target accepts the longest left-to-right run it agrees with, say `j` tokens.
  4. The target generates one more token itself, and the loop restarts from the extended sequence.
- Each round yields between 1 token (nothing accepted) and `K + 1` (everything accepted).
- Book example: after "I saw a dog ride", the draft proposes "in the bus". The target accepts "in the" but would have produced "car" instead of "bus".
- The risk is that heavy rejection means paying for drafting and verification on top of normal generation. Three facts usually prevent that:
  - verifying a sequence is parallel while generating it is sequential, so decoding acquires the computational profile of prefill;
  - some tokens are easy to predict, and a weaker model gets those right;
  - decoding is bandwidth-bound, so there are usually idle FLOPs that make verification nearly free.
- The third fact brings a limit: if MFU is already at its maximum, there are no idle FLOPs and the technique makes less sense.
- Acceptance rate depends on the domain. Structured text such as code is accepted more often.
- Choosing `K` is a trade-off: larger values mean fewer verification calls but a lower acceptance rate.
- The draft can have any architecture, but ideally shares the target's vocabulary and tokenizer. It can be custom-trained or an existing weaker model.
- Evidence: DeepMind trained a 4B draft for Chinchilla-70B (Chen et al., 2023). It took 1.8 ms per token against 14.1 ms, about eight times faster, and cut response latency by more than half without reducing quality. Leviathan et al. (2022) reported a similar speed-up for T5-XXL.
- Adoption is helped by quality being preserved and implementation being simple (about 50 lines of PyTorch). vLLM, TensorRT-LLM and llama.cpp support it.
- Applied example (not from the book): it resembles optimistic concurrency control. Do cheap work on the assumption that it will be accepted, validate it in one step and discard only what conflicts. Both lose their advantage when conflicts are frequent.

### Inference with reference
*Source: AI Engineering*

- **Inference with reference** takes draft tokens from the input instead of from a second model. It exploits the fact that responses often repeat their context.
- Book examples of overlap: quoting an attached document when answering a question about it, and returning mostly unchanged code after a bug fix.
- The illustrated cases show the two forms: a retrieval answer about the origin of insulin copies phrases from retrieved documents, and a second-turn LaTeX edit copies most of the first turn's code.
- The hard part is choosing the right span to copy at each step. The simplest method finds a span matching the current tokens.
- It needs no additional model, but helps only where input and output overlap substantially: retrieval, coding and multi-turn conversation. Yang et al. (2023) report about a twofold speed-up in such cases.
- Applied example (not from the book): an assistant that refactors a 400-line Kotlin file and changes 15 lines is ideal. One that writes a new design proposal from a two-line brief gains almost nothing.

### Parallel decoding
*Source: AI Engineering*

- **Parallel decoding** tries to break the sequential dependency, generating token `x_t+2` before `x_t+1` is known.
- It can work because the existing context often predicts several tokens ahead. Book example: after "the cat sits", you can guess that the word after next is "the", whether the next word is "on", "under" or "behind".
- Independently produced tokens may not fit together, so **verification and integration** are essential.
- **Lookahead decoding** (Fu et al., 2024) uses the same decoder and verifies with the **Jacobi method**, an iterative algorithm whose parts can be updated simultaneously:
  1. generate `K` future tokens in parallel;
  2. check them for coherence with the context;
  3. regenerate only those that fail, and repeat until all pass. This family of algorithms is also called **Jacobi decoding**.
- **Medusa** (Cai et al., 2024) adds several small decoding heads to the model. The original head predicts `x_t+1` and the `k`-th added head predicts `x_t+k+1`.
  - The original model is frozen while the heads are trained.
  - Each head offers several options for its position, and tree-based attention selects the most promising combination. In the illustration, candidate words from the heads combine into "It is difficult".
  - NVIDIA claimed up to a 1.9× increase in Llama 3.1 token generation on HGX H200 GPUs (Eassa et al., 2024).
- The drawback is complexity: these methods are unintuitive, and some, such as Medusa, are difficult to implement.

### Attention and the KV cache
*Source: AI Engineering*

- Generating a token requires key and value vectors for *all* previous tokens. Recomputing them at every step would repeat almost all the work.
- The **KV cache** stores these vectors, so each step computes them only for the newest token and appends the result.
- It is used only in inference. In training the whole sequence is known in advance, so all positions are computed at once.
- `[E]` The text says attention computations grow *exponentially* with sequence length. They grow **quadratically**, as the book's own footnote states with `O(n²)`. Doubling the context makes about four times as many computations; it does not square the count. KV cache size grows linearly.

### Calculating KV cache size
*Source: AI Engineering*

- Unoptimized size = `2 × B × S × L × H × M`, where the 2 covers keys and values, `B` is batch size, `S` sequence length, `L` number of transformer layers, `H` model dimension and `M` bytes per value.
- Book example: Llama 2 13B has 40 layers and dimension 5,120. With batch 32, sequence length 2,048 and 2 bytes per value, the cache needs about 54 GB.
- For comparison, the same model's weights at 2 bytes each take about 26 GB, so the cache is roughly twice the model.
- A larger example from a Google paper (Pope et al., 2022): for a model above 500B parameters with multi-head attention, batch 512 and context 2,048, the cache is 3 TB, three times the weights.
- The cache limits long-context applications by exhausting memory, and a large cache also takes time to load, which hurts strict latency targets.

### Redesigning attention
*Source: AI Engineering*

- These techniques change the architecture, so they can be applied only in training or finetuning, although they exist to help inference.
- **Local windowed attention** (Beltagy et al., 2020) attends only to a fixed window of nearby tokens, reducing both cache and computation. A 1,000-token window on 10,000-token sequences makes the cache 10 times smaller.
  - It can be interleaved with global attention: local layers capture nearby context, and global ones capture task-specific information from across the document.
- **Multi-query attention** (Shazeer, 2019) shares one set of key-value vectors among all query heads.
- **Grouped-query attention** (Ainslie et al., 2023) generalizes this by sharing key-value pairs only within groups of query heads, which gives a flexible balance between the two extremes.
- **Cross-layer attention** (Brandon et al., 2024) shares key-value vectors between adjacent layers. Sharing across three layers cuts the cache threefold.
- Book example: Character.AI's conversations average 180 messages of history (2024), so KV cache size was its main throughput bottleneck. Combining multi-query, interleaved local/global and cross-layer attention cut the cache more than 20-fold, and memory stopped limiting large batch sizes.
- Applied example (not from the book): when choosing an open model for long documents, check its attention variant and number of key-value heads as well as its parameter count. Two 8B models can support very different numbers of concurrent users on one GPU.

### Optimizing KV cache storage
*Source: AI Engineering*

- **PagedAttention**, introduced with vLLM (Kwon et al., 2023), divides the cache into non-contiguous blocks. This reduces fragmentation and allows flexible sharing of memory, and it drove vLLM's popularity.
- Other approaches are KV cache quantization (Hooper et al., 2024; Kang et al., 2024), adaptive compression (Ge et al., 2023) and selective KV caching (Liu et al., 2024).
- Applied example (not from the book): PagedAttention resembles virtual memory in an operating system. Fixed-size pages avoid reserving the maximum length for every request, and shared pages let requests reuse a common prefix.

### Writing kernels for attention
*Source: AI Engineering*

- The third route leaves the mechanism and storage alone and computes attention scores more efficiently for the specific hardware.
- **FlashAttention** (Dao et al., 2022) is the best known. The book presents it as fusing several common operators: on GPT-2, separate matmul, dropout, softmax and mask steps took over 15 ms in PyTorch, compared with about 2 ms for the fused kernel (read from a chart).
- *Note:* fusion is only part of the explanation. The paper's central idea is tiling attention so that intermediate results stay in fast on-chip memory, which matches the loop tiling technique below.

### Kernels
*Source: AI Engineering*

- A **kernel** is code specialized for a particular accelerator, usually for repeated, computation-heavy routines such as matmul, attention and convolution (common in image generators).
- Writing one requires knowing the memory hierarchy and how data moves through it. The languages (CUDA, Triton, ROCm) offer control over threads and memory but are harder than Python.
- It used to be a specialist's job at chip makers and framework teams. Demand for inference optimisation has attracted more AI engineers to it.
- Kernels are tied to a hardware generation: FlashAttention was first developed mainly for the A100, and FlashAttention-3 followed for the H100 (Shah et al., 2024).
- Companies often treat kernels as trade secrets, because running models faster and cheaper than rivals is a competitive advantage.

### Four common kernel techniques
*Source: AI Engineering*

- **Vectorization**: process several contiguous elements at once instead of one per loop iteration, minimizing data I/O.
- **Parallelization**: split an array into independent chunks and process them on different cores or threads.
- **Loop tiling**: reorder data access to suit the memory layout and cache. It is hardware-dependent, so a good CPU pattern may be poor on a GPU.
- **Operator fusion**: combine operators into one pass to avoid redundant memory access, for example merging two loops over the same array.
- The first three apply broadly. Fusion needs knowledge of the model's operators and architecture, so it takes more engineering attention.

### Compilers and lowering
*Source: AI Engineering*

- **Lowering** converts a model script into a form the hardware can run. A **compiler** is the tool that does this, substituting specialized kernels where possible.
- Compilers bridge models and hardware. Standalone examples are Apache TVM and MLIR. Integrated ones include `torch.compile`, XLA (and its open version, OpenXLA) and the compiler in NVIDIA's TensorRT.
- AI companies may have proprietary compilers and kernels for their own workloads.

### Case study: PyTorch speeds up Llama-7B
*Source: AI Engineering*

- The PyTorch team (2023) applied four steps cumulatively on one 80 GB A100, measured in tokens/s/user:
  - unoptimized eager mode: 25.5;
  - `torch.compile`: 107.0;
  - INT8 weight quantization: 157.4;
  - INT4 weight quantization: 202.1;
  - speculative decoding added: 244.7, or 21% above INT4 alone.
- Overall this is about 9.6 times faster, and compilation contributes the largest single factor, about 4.2 times.
- Huyen's caveat is that the effect on output quality was unclear.
- *Note:* the order affects each step's apparent contribution, and per-user speed is not the same as total service throughput under load.
- Applied example (not from the book): copy the method, not the numbers. Change one thing at a time, record speed and evaluation score together, and keep the steps whose quality loss you can accept.

### Same model, better resource management
*Source: AI Engineering*

- Service-level techniques allocate fixed compute and memory to changing workloads, possibly involving several models. Unlike many model-level techniques, they do not modify the model and should not change output quality.

### Batching
*Source: AI Engineering*

- **Batching** processes requests that arrive close together as a group. Huyen calls it one of the easiest ways to cut cost.
- Analogy: separate requests are like everyone driving a car, and a batch is like a bus. It moves more people, but individual journeys may take longer. Done well, the latency cost can be minimal.
- `[E]` The text says batching can significantly *reduce* the service's throughput. The context, and the book's own earlier statement, make clear it should say **increase** throughput (or reduce cost).

### Static batching
*Source: AI Engineering*

- **Static batching** waits for a fixed number of requests, like a bus that leaves only when full.
- It is simple, but the first request waits for the last one however long that takes.

### Dynamic batching
*Source: AI Engineering*

- **Dynamic batching** adds a time limit, like a bus that leaves when full or on schedule. With size four and a 100 ms window, the batch runs at whichever comes first.
- It bounds waiting time, but some batches run part-empty and waste compute.
- Applied example (not from the book): this is the same size-or-time flush rule used by Kafka producers and Loki log shippers. The tuning question is identical: how much delay will you accept for fuller batches?

### Continuous batching
*Source: AI Engineering*

- In a naive batch, nobody receives a response until everyone's is finished. A 10-token answer waits for a 1,000-token one.
- **Continuous batching** (in-flight batching), introduced in Orca (Yu et al., 2022), returns each response as soon as it is complete and gives its slot to a new request. The bus picks up a passenger whenever one gets off.
- The gain is largest when output lengths vary widely.
- Applied example (not from the book): it is the difference between splitting tests into fixed shards, where all workers wait for the slowest, and a work queue in which each free runner takes the next test.

### Decoupling prefill and decode
*Source: AI Engineering*

- On a shared machine, prefill and decode compete. One new query's prefill can drain the compute that existing decodes need, slowing TPOT for everyone already streaming.
- **Disaggregation** assigns the phases to different instances. DistServe (Zhong et al., 2024) and "Inference Without Interference" (Hu et al., 2024) show that it can significantly raise the number of requests served within latency requirements.
- The cost is moving intermediate state from prefill to decode instances. It is reported as not substantial on modern clusters with fast links such as NVLink within a node.
- The ratio of prefill to decode instances depends on the workload and target:
  - long inputs with TTFT prioritized: between 2:1 and 4:1;
  - short inputs with TPOT prioritized: between 1:2 and 1:1.

### Prompt caching
*Source: AI Engineering*

- A **prompt cache** (also context cache or prefix cache) stores prompt segments that recur across requests so they are processed once.
- Common reusable segments are system prompts and examples, long documents or codebases queried repeatedly, and earlier messages in a conversation.
- Book example: a 1,000-token system prompt with one million calls a day involves about one billion repeated input tokens daily, which a cache avoids processing.
- It is not free: the cache occupies memory, and building it yourself can take significant engineering effort.
- Introduced by Gim et al. in November 2023, it was adopted quickly by model APIs. At the time of writing:
  - Google Gemini discounted cached input tokens by 75%, and charged $1.00 per million tokens per hour for storage;
  - Anthropic advertised up to 90% cost savings and up to 75% lower latency.
- Anthropic's 2024 figures by use case:
  - chatting with a 100,000-token book: TTFT from 11.5 s to 2.4 s (-79%), cost -90%;
  - many-shot prompting with 10,000 tokens: 1.6 s to 1.1 s (-31%), cost -86%;
  - a 10-turn conversation with a long system prompt: about 10 s to 2.5 s (-75%), cost -53%.
- Huyen's reading of the llama.cpp code suggested that it cached only whole prompts within one chat session. She presents this as a guess made at the time.
- A prompt cache differs from the ordinary KV cache in scope: the KV cache reuses work *within* one generation, while the prompt cache reuses it *across* requests.
- Applied example (not from the book): put stable content first (instructions, API schema, coding standard) and variable content last (the diff, the timestamp). As the alternative name "prefix cache" implies, an early change can prevent reuse of everything after it. A test asserting that the prefix is byte-identical between calls protects the saving.

### Replica parallelism
*Source: AI Engineering*

- **Replica parallelism** runs several copies of the model and is the simplest strategy. It handles more concurrent requests, potentially at the cost of more chips. In training, the same technique is called data parallelism.
- Placing models of different sizes on chips of different sizes is a **bin-packing problem**. Book example: with 8B, 13B, 34B and 70B models at 8 bits and GPUs of 24, 40, 48 and 80 GB, should a 40 GB GPU hold three 13B models or one 34B model?
- Usually the chips are fixed, and you choose replicas and placement to maximize your metrics. Fixing the replicas and buying chips to minimize cost is rarer.
- *Note:* the example counts only weights. Three 13B models use 39 of 40 GB, leaving almost nothing for the KV cache, so in practice that placement would barely serve traffic.
- Applied example (not from the book): this is the Kubernetes scheduler's problem of pods, resource requests and nodes. Set the GPU memory request to weights *plus* the KV cache for your intended batch size and context, not to weights alone.

### Tensor parallelism
*Source: AI Engineering*

- **Model parallelism** splits one model across machines when it does not fit on one, which makes placement harder still.
- **Tensor parallelism** (intra-operator parallelism) is the most common form for inference. It partitions the tensors within an operator so that devices work on pieces of the same operation. Book example: split one matrix by columns, multiply each part on its own device and gather the results.
- It has two benefits: serving models too large for one machine, and lower latency. Communication overhead can erode the second.

### Pipeline parallelism
*Source: AI Engineering*

- **Pipeline parallelism** divides the model into stages on different devices. A batch is split into micro-batches that flow through, so the stages work simultaneously on different micro-batches.
- It allows large models to be served but *increases* each request's latency because of communication between stages.
- Latency-sensitive applications therefore typically prefer replica parallelism, while training commonly uses pipelines for throughput.
- *Note:* replicas are an alternative only if the model fits on one machine. If it does not, the real choice is between tensor and pipeline parallelism, or a mixture.

### Context and sequence parallelism
*Source: AI Engineering*

- Both are less common techniques for long inputs.
- **Context parallelism** splits the *input* across devices, for example the first half on machine 1 and the second on machine 2.
- **Sequence parallelism**, as the book defines it, splits the *operators* needed for the whole input, for example attention on one machine and feedforward on another.
- *Note:* the terms are used inconsistently. In other literature, sequence parallelism usually means splitting along the sequence dimension, so check each source's definition.

### Match the technique to the workload
*Source: AI Engineering*

- Some model-level techniques are model-agnostic, such as quantization and distillation. Others exist because of a specific architecture: KV cache management for transformers, and decoding techniques for autoregressive models.
- KV cache optimisation matters most for long contexts.
- Prompt caching matters most for long overlapping prompts and multi-turn conversations.
- If latency outranks cost, scale up replicas: each machine then handles fewer requests and gives more resources to each.

### The four most impactful techniques
*Source: AI Engineering*

- Across use cases, Huyen singles out:
  - **quantization**, because it works well across models;
  - **tensor parallelism**, because it reduces latency and makes larger models servable;
  - **replica parallelism**, because it is straightforward;
  - **attention optimisation**, because it can greatly accelerate transformers.
- *Note:* continuous batching and prompt caching are surprising omissions, given the book's own evidence. For a developer using hosted APIs, prompt caching is often the only one of these levers directly available.

### Symptom-to-lever summary
*Source: AI Engineering*

| Symptom | Likely cause | First things to try |
|---|---|---|
| Slow first token | Long prefill | Prompt caching, shorter input, more prefill capacity |
| Slow streaming | Bandwidth-bound decode | Quantization, speculative decoding, higher bandwidth |
| Streams stall when new queries arrive | Prefill interferes with decode | Separate the two phases |
| Out of memory at higher concurrency | KV cache | Paged cache, fewer key-value heads, smaller batch |
| Short answers as slow as long ones | Naive batching | Continuous batching |
| High bill, idle nights | Low real load | Batch API, scale down, use a hosted model |

### Transition
*Source: AI Engineering*

- This completes the book's list of model adaptation techniques.

### The short version

- Reading the prompt is limited by computation. Writing the answer is limited by memory bandwidth.
- Changes to the model can change its answers, while changes to how it is served should not.
- Use percentiles and goodput. Averages and GPU utilization can both flatter you.

### Recall questions

- What is the difference between prefill and decode?
- Why does the KV cache become the new limit?
- What does goodput measure that throughput doesn't?

# Is it true? What of it?

## Where the books are right

### Evaluation is the real bottleneck
*Both books*

- Neither prompting, retrieval nor finetuning can be improved without a trustworthy way to see the effect. Both books put this at the centre, and the argument is sound.

### Look before you measure
*Source: Evals*

- "Helpfulness: 4.2" doesn't tell you that the assistant ignores the client's budget. Reading traces does.

### Simple first
*Both books*

- Prompt before finetuning, keyword search before vector search, and no framework until you need one. Each extra part has to name the failure it fixes.

### A judge has an error rate
*Source: Evals*

- Measuring that error and correcting for it is the most valuable technique in either book, and the one that teams are most likely to skip.

## Where they fall short

### Corrections that change decisions
- **The confidence interval for judge results** is too narrow for small batches, because it ignores the luck of which production traces were sampled.
- **The cascade's "safe default" isn't safe.** Useless confidence scores usually still produce a threshold.
- **"Improve TPR first"** is right only when most outputs pass.
- **Batching raises throughput.** *AI Engineering* says it reduces it.
- **Attention cost grows quadratically** with prompt length. *AI Engineering* says exponentially in one place.
- Sources were not all described accurately. Check the original paper before quoting a figure from either book.

### What has dated
- *AI Engineering* reflects 2023 and 2024. Look up prices, context lengths, model names and rankings again.
- Models trained to reason at length get little attention in it, and its agent chapter treats as emerging what is now everyday practice.
- *Evals* warns readers that print runs 6 to 12 months behind.

### What both leave out
- **Severity.** Counting failures treats a rare email to the wrong client like a common slip in tone.
- **The cost of evaluating.** Neither adds up what labelling and judge maintenance cost a small team.
- **Rare failures.** Reading 100 traces won't reliably reveal something that happens once in 200.

### Incentives
- The *Evals* authors teach a course and refer to it for harder topics. Huyen has worked in AI infrastructure. Neither fact makes the advice wrong, but many rules of thumb are experience and not measurement.

### Where the advice breaks
- **Small internal tools** need less: 30 traces, a better prompt and 20 regression cases.
- **High-stakes systems** need more: limits, isolation and human approval, because averages don't protect you from the rare disaster.

## What to do first

### Start with the AI you already use: code review
- **Collect** 50 to 100 past AI review comments with their pull requests.
- **Note** the first thing wrong with each, in a phrase.
- **Group by fix**, for example "praised a test that asserts nothing" or "missed an over-specified mock".
- **Fix the instructions first.** If your written standard never mentions the case, edit the standard.
- **Automate the exact checks** with linters and tests.
- **Write one Pass or Fail judge** for the most costly failure left, and test it against your own labels.
- **Keep 20 to 50 cases** that run whenever the prompt or the model changes.

### Habits worth keeping
- Read a few real outputs every week, including some that passed every check.
- Store the prompt, model and judge versions with every score.
- Turn every production failure into a golden case.
- List every write action an AI can take, and decide which ones need approval.

## Connections to other notes

### [Listen to tests](../listen-to-tests/)
- A test should fail for one reason, and a judge should cover one failure for the same reason. A list of failure modes resembles a catalogue of test smells.
- The difference is the starting point. Those patterns assume that you know the expected result. Here you often discover it by seeing it broken.
- Keep the code around the model small and deterministic, test it the usual way, and save evaluation sets for the part that varies.

### [Architecture That Survives Change](../architecture-survive-change/)
- A golden set in CI is a triggered fitness function, and a judge sampling production is a continual one. The new problem is that the fitness function itself makes mistakes.

### [Threat modelling and web security](../web-app-hacker-handbook/)
- Indirect prompt injection is the old injection problem without parameterised queries. Drawing trust boundaries shows where untrusted text reaches the model.

### Chip Huyen's talk, "AI Engineering Anti-Patterns"
- Her five anti-patterns are a short version of this post: using AI where something simpler works, blaming the model for a poor product, starting too complex, dropping human evaluation, and trusting the early demo.

## Glossary
- **Anchoring:** sticking to an early assumption after new information arrives.
- **Axial coding:** grouping free-form notes into failure modes.
- **Bootstrap:** resampling your data many times to see how much an estimate varies.
- **Canary release:** giving a new version a small share of traffic first.
- **Cascade:** a cheap model answers when it is confident, and a stronger one takes the rest.
- **Chain-of-thought:** asking a model to reason in steps before it answers.
- **Chunk:** the piece of a document that a retriever can return.
- **Cohen's Kappa:** agreement between two people, corrected for chance.
- **Concept drift:** the same input coming to mean something else.
- **Continuous batching:** filling a finished request's slot at once.
- **Context construction:** gathering the information a model needs for one query.
- **Criteria drift:** people's idea of "good" changing as they see more outputs.
- **Data contamination:** testing a model on data it was trained on.
- **Data flywheel:** usage gives data, data improves the product, and the product attracts more use.
- **Data leakage:** learning or testing with information that should have been unavailable.
- **Distillation:** training a small model on a larger one's outputs.
- **Embedding:** a list of numbers that captures meaning, so that similar items lie close together.
- **Faithfulness:** whether an answer is supported by the evidence it was given.
- **Guardrail:** a fast check that runs before output reaches the user.
- **Goodput:** requests per second that meet the service-level objective.
- **Indirect prompt injection:** malicious instructions hidden in content the model reads.
- **KV cache:** stored attention results that are reused for each new token.
- **Logprob:** the logarithm of a token's probability, used as a rough confidence signal.
- **LoRA:** training a small addition to weights that stay frozen.
- **Mixture of experts:** a model in which only some parts work on each token.
- **Model collapse:** losing rare cases by training repeatedly on AI output.
- **NDCG@k:** how well a ranking puts the most relevant results first.
- **Open coding:** writing free-form notes about what goes wrong.
- **PEFT:** finetuning only a tiny share of parameters.
- **Prefill and decode:** reading the prompt, then writing the answer token by token.
- **Quantization:** storing numbers in fewer bits.
- **Recall@k:** the share of relevant documents found in the top k.
- **Rogan-Gladen correction:** turning a judge's raw pass rate into an estimate of the true one.
- **RLHF:** tuning a model towards answers that people prefer.
- **Saturation:** the point where new traces stop showing new kinds of failure.
- **Self-supervision:** training on labels that come from the data itself.
- **Shadow deployment:** running a new version on real traffic without showing its answers.
- **Speculative decoding:** a small model drafts tokens, and the large one checks them.
- **Sycophancy:** telling users what they want to hear.
- **Temperature:** the setting that makes sampling more or less predictable.
- **Three Gulfs:** Comprehension, Specification and Generalization, the places where failures begin.
- **TTFT and TPOT:** time to the first token, and time for each one after it.
- **Usefulness threshold:** the lowest score at which an application is worth using.

## People and references
- **Chip Huyen** — *AI Engineering* (O'Reilly, 2025), its companion repository at github.com/chiphuyen/aie-book, and *Designing Machine Learning Systems* (O'Reilly, 2022)
- **Shreya Shankar and Hamel Husain** — *Evals for AI Engineers* (O'Reilly, 2026)
- **Barney Glaser and Anselm Strauss** — grounded theory, the source of open and axial coding
- **Bryan Bischof** — failure funnels
- **Carlini, Nasr et al.** — extracting training data from models
- **Claude Shannon** — entropy
- **Cormack et al.** — reciprocal rank fusion
- **Donald Norman** — the design "gulfs" behind the Three Gulfs
- **Greshake et al.** — indirect prompt injection
- **Jakob Nielsen** — the usability principles behind good review tools
- **Jacob Cohen, Klaus Krippendorff** — measuring agreement
- **John Tukey** — exploratory data analysis
- **Laban et al.** — how models get lost in conversations
- **Lewis et al.** — retrieval-augmented generation
- **Liu et al.** — lost in the middle
- **Mark Chen et al.** — HumanEval, testing generated code by running it
- **Omar Khattab et al.** — DSPy and ColBERT
- **Ovadia et al.** — comparing RAG with finetuning
- **Rogan and Gladen** — correcting an imperfect test, 1978
- **Wallace et al.** — the instruction hierarchy
- **Yao et al.** — ReAct
- **Zheng et al.** — LLM-as-a-judge and MT-Bench

### Code to try
- [AgenticAi.Java.StarterProject](https://github.com/LearnWithLlew/AgenticAi.Java.StarterProject/blob/craft-2025/docs/to_do.md) — Llewellyn Falco's starter project for building an agent in Java
- [aie-book](https://github.com/chiphuyen/aie-book) — resources that accompany *AI Engineering*

*Sources: AI Engineering (Chip Huyen, 2025) and Evals for AI Engineers (Shreya Shankar and Hamel Husain, 2026), from the full text of both, plus a few older notes on Designing Machine Learning Systems (Chip Huyen, 2022).*
