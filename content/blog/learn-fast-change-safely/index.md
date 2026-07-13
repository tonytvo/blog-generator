---
title: "Learn Fast, Change Safely"
author: "David Farley, Donald G. Reinertsen, Nicole Forsgren, Jez Humble and Gene Kim"
date: "2026-12-25"
description: "Why software work gets stuck and how to make it flow: lessons from Modern Software Engineering, The Principles of Product Development Flow and Accelerate"
tags: ["book", "software-engineering", "continuous-delivery", "lean", "software-design"]
---

# Learn Fast, Change Safely

**Why software work gets stuck, and how to make it flow, drawn from three books**

- ***Modern Software Engineering*** — David Farley (2021). Called *Modern* below.
- ***The Principles of Product Development Flow*** — Donald G. Reinertsen (2009). Called *Flow* below.
- ***Accelerate: The Science of Lean Software and DevOps*** — Nicole Forsgren, Jez Humble and Gene Kim (2018). Called *Accelerate* below.

**How to read it:**

- *Modern* and *Flow* are the core. *Accelerate* comes in where it adds evidence, or something the other two leave out.
- Each section names its source. *Both core books* and *All three books* mark ideas that have been combined. "He", "the author" and "the book" always mean that section's source.
- *Note:* marks a reaction to the authors, and applied examples are marked as not from the book. `[E]` marks an apparent error in a book, with the correction. `[D]` marks an author's opinion or estimate, `[V]` a claim that is easy to verify, and `[P]` one worth checking before you repeat it.
- The diagrams, and the code marked as original, were made for these notes.

# Table of Contents

```toc
exclude: Table of Contents
tight: false
from-heading: 1
to-heading: 2
class-name: "table-of-contents"
```

# The three books as a whole

## How these notes are arranged

- **Change the picture:** software is discovery, delay has a price, and a few measures tell you whether you're improving.
- **Make work flow:** why work waits, and what batches, limits and order do about it.
- **Learn fast:** iteration, feedback, experiments, and uncertainty used to your advantage.
- **Keep it changeable:** the design ideas that make small steps possible.
- **Deliver:** pipelines, trunk-based work, security and approvals.
- **People:** who decides, what culture does, and what leaders add.
- **Short on time?** Read *Price Before You Argue*, *Small Batches*, *Fast Feedback* and *What to do first*.

## What each book is for

- *Modern* is about **how to work and design**. It argues that developers must become experts at learning and at managing complexity.
- *Flow* is about **why work is slow and what that costs**. It takes economics, queueing theory and statistics, and applies them to product development.
- *Accelerate* is about **what goes with success**. It reports four years of surveys, with over 23,000 responses from more than 2,000 organizations.

## The combined argument in brief

- Software work is **discovery**, but it's often managed like a factory. People are kept busy, plans are followed, and change is treated as failure.
- That creates queues nobody can see. Work waits, feedback comes late, and mistakes grow.
- The cure in all three books is the same: **take a small step, find out quickly whether it was right, and keep the system easy to change** so that the next step is small too.
- The three need each other. You can't take small steps in tangled code. You can't keep code untangled without fast feedback. And without a price on delay, nobody will pay for either.

![Price the work, take one small batch, get fast feedback, then keep, stop or change. Changeable design makes the small step possible, and what you learn feeds the next choice.](./images/three-books.png)

## The questions they answer together

- **Main question:** how do you make steady, sensible progress when you don't yet know the right answer?
- What does it cost to be late, and who knows that number?
- Why does everything take so long when everybody is busy?
- How small should a step be, and what stops us from making it smaller?
- How do we find out that we're wrong while it's still cheap?
- How should code and teams be divided so that one part can change alone?
- Who should decide, and how do separate decisions stay aligned?
- What do these habits do to the people who follow them?

## Where the books agree, and where they differ

| Topic | *Modern* | *Flow* | *Accelerate* |
|---|---|---|---|
| Starting point | How do we learn? | What does delay cost? | What do good performers have in common? |
| Kind of support | Reasoning and experience | Mathematics and analogy | Survey statistics |
| Small steps | They test ideas sooner | They shorten queues | Slice work to under a week |
| Loose coupling | Keeps thinking and change local | Lets batches move separately | The strongest predictor of continuous delivery in one year |
| Speed | Commit to deployable within an hour | As fast as the economics justify | Four measures, compared over time |
| Limits on unfinished work | Hardly mentioned | Powerful by themselves | Weak unless work is visible and obstacles are removed |
| Releases | Always ready, many times a day | At a regular rhythm | On demand |
| Who decides | The team, without asking | Whoever sees the facts first, guided by prices | The team, supported by leaders |
| Main gap | What to do with legacy code | How to calculate cost of delay | How strong each effect is |

- *How Strong Is the Evidence?* near the end says how far each kind of support can be trusted.

## Key terms

- **Cost of delay** — profit or other value lost for each unit of time that something is late.
- **Batch size** — how much work moves to the next step at once: a release, a pull request, a requirements document.
- **Transaction cost** — the fixed effort of sending one batch, such as a manual deployment.
- **Queue** — work that is waiting. **WIP**, work in progress or in process, is everything started and not finished.
- **Feedback** — information about a result that reaches the person who can act on it.
- **Coupling** — how far one part must change because another did.
- **Continuous delivery** — keeping software always ready to release.
- **Stability and throughput** — the quality of what is delivered, and how efficiently it's delivered.
- **Generative culture** — one where information goes where it's needed, including bad news.

# Change the picture

What kind of work is this, what is it worth, and how do we know whether it's going well?

## Discovery, Not Production

> Why does advice that works in factories do harm in software? *Modern* and *Flow* begin from the same mistake.

### We copied the wrong model
*Both core books*

- In most industries, **making** the thing is the hard part, so industrial habits are about production. In software, production is triggering the build. Copies are practically free.
- Everything we find difficult is therefore **design**: working out what the thing should be.
- Factories repeat known work. Their jobs are alike in size and urgency, and every identical copy is worth something. Making the same *design* twice creates nothing.
- Development has to change something to add value, and change brings uncertainty. A process that removes all uncertainty also removes the point of the work.
- Waterfall is a production line for software: a tool for a problem we don't have.
- Applied example (not from the book): a manager asks for "developer output per week". That makes sense for a line that repeats a known job. A team doing discovery needs to know how quickly it's finding out what is true.

### Why lean manufacturing isn't enough either
*Source: Flow*

- Lean manufacturing taught the value of small batches, and Reinertsen borrows it gladly. But it was made for repetitive work.
- First in, first out is fine when jobs are alike. Development jobs differ in size, value and urgency, so it's almost never the best order.
- Lean treats variation as waste. In development, some variation is where the profit comes from.
- He calls his approach **Flow-Based Product Development** to mark the difference.

### Good practice lives underground
*Source: Flow*

- After about thirty years as an adviser, Reinertsen noticed that **what works differs from the standard advice**. He compares today's development management with Western manufacturing before lean.
- Good practice already exists, underground. Officially, one phase must finish before the next begins. In his surveys **95 percent of managers admit they start design before requirements are complete**, on average when about half are known.
- Everyone stays politely silent about it. Sensible behaviour survives in spite of the process.
- Isolated success is not enough. To spread it you must understand *why* it works, and that means finding principles.

### Twelve faults that hold each other up
*Source: Flow*

- Reinertsen charges ordinary development management with twelve faults. The right-hand column shows where these notes answer each one.

| Fault | What it looks like | Answered in |
|---|---|---|
| Economics quantified wrongly | We measure stand-ins such as efficiency, and can't say what a week is worth | *Price Before You Argue* |
| Blindness to queues | Unfinished work is on nobody's report | *Why Work Waits* |
| Worship of efficiency | Everyone is busy, so nothing can move | *Why Work Waits* |
| Hostility to variability | Safe products that nobody wants | *Make Uncertainty Pay* |
| Worship of conformance | The plan is followed after the facts have changed | *Iterate Toward a Moving Target* |
| Large batches | Everything passes the gate at once | *Small Batches* |
| Little use of cadence | Each review has to be arranged | *Rhythm, Order and Route* |
| Managing timelines, not queues | Finer schedules with more padding | *Why Work Waits* |
| No limits on unfinished work | Starting is easy and finishing is rare | *Limit Unfinished Work* |
| Inflexibility | Specialists loaded to the limit | *Limit Unfinished Work* |
| Flow control without economics | First come, first served | *Rhythm, Order and Route* |
| Centralized control | Decisions wait for people who know less | *Decide Close to the Work* |

- They lock together. Fix one and the others cancel the benefit, so people conclude that the fix failed. For example, *efficiency is good* plus *queues are invisible* gives overloaded people and no explanation.
- His survey numbers, all from people who attended his courses, show how rare the alternatives were:
    - only 15 percent knew their cost of delay;
    - about 2 percent measured queues;
    - 3 percent limited unfinished work, and 3 percent tried to reduce batch size;
    - the executives reported running at 98.5 percent of capacity.

### What engineering means
*Source: Modern*

- Farley's definition is to use an **empirical, scientific approach** in the search for **efficient, economic answers to practical problems**.
- *Empirical* means that answers are checked against reality. *Economic* means that cost is part of the problem. *Practical* means that it has to be useful to somebody.
- In software the word came to mean paperwork and rigid process. In other fields it simply means **what works**. That gives a sharp test: if a practice doesn't help you build better software faster, it isn't engineering, and you should change it.
- Engineering isn't the code. It's everything it takes to make software, including planning and culture.
- Two skills follow:
    - **Be an expert at learning:** iteration, feedback, incrementalism, experimentation and empiricism.
    - **Be an expert at managing complexity:** modularity, cohesion, separation of concerns, abstraction and loose coupling.
- *Note:* the test is useful and slightly circular. If whatever fails is "not engineering", engineering can never be shown to fail. Measurement is the way out, and *Measure the System* supplies it.

### Even bridges are not built like "bridge building"
*Source: Modern*

- The first bridge of a new kind poses two problems: production, which software can ignore, and design, which it cannot.
- Physical designers cannot iterate cheaply, so they model: scale models, simulations, mathematics. Every model is an approximation.
- Software has an enormous advantage. **Our model is the product.** When we test it we test the real thing, and changing it is cheap.

### Test even when the calculation is done
*Source: Modern*

- While Farley was writing, SpaceX was destroying Starship prototypes on purpose.
- Changing from 4 mm to 3 mm stainless steel sounds safe. SpaceX had tensile data and test results for the thicker steel, did the calculations, and *still* built test pieces and pressurized them until they burst.
- The lesson: they expected their model to be wrong somewhere they could not predict.

### Margaret Hamilton and failing safely
*Source: Modern*

- Her Apollo team had no rule book. The software had to work first time, detect its own errors and recover in real time.
- She was fascinated by errors: what makes a whole *class* of them happen, and how to prevent that class.
- She coined the term partly to win respect from engineers who looked down on software.
- **Failing safely.** You can never code for every situation, so build systems that cope with the unexpected and still make progress.
- During the Apollo 11 descent the computer was overloaded and raised 1201 and 1202 alarms. Each time it restarted, resumed essential jobs such as steering the engine, and dropped the mistakenly scheduled radar jobs. Mission control knew the restart behaviour had been thoroughly tested, and said "Go".
- *Note:* `[P]` Farley credits the behaviour to Hamilton personally. The priority-scheduling design was the work of several people at MIT, Hal Laning in particular. The engineering lesson is unaffected.
- Applied example (not from the book): a checkout page that hides recommendations when that service is down, and still takes the order, is failing safely. One that returns an error page because recommendations timed out is not.

### Measure instead of waiting
*Source: Modern*

- A system fails after two weeks of running. It is restarted, and fails again two weeks later.
- The craft response is a **soak test**: run it for three weeks and wait for the failure.
- The engineering response is to **measure more precisely**, so that the leak is visible in minutes during ordinary testing.
- Farley's kitchen makes the same point. A pipe leaked under concrete. He found out when water reached the surface. The plumber found the spot within inches, using a microphone sensitive enough to hear the hiss.
- Applied example (not from the book): instead of waiting for an out-of-memory crash, run the same operation 10,000 times in a test and assert that live memory after a forced collection is back near its starting point.

### What an engineering decision sounds like
*Source: Modern*

- In 2019 SpaceX switched Starship from carbon fibre to stainless steel, even though most rockets are aluminium.
- The reasons were stated and checkable: far lower cost per kilogram, better strength than aluminium at re-entry temperatures, and better strength than both alternatives at cryogenic temperatures.
- Farley asks when you last heard a software decision justified like that.
- Even so it was still an experiment. They pressurized structures with water and then liquid nitrogen to check.
- Applied example (not from the book): "We chose Postgres because everyone uses it" versus "We chose Postgres because we need multi-row transactions, our data will be under 200 GB for three years, and four of six engineers have run it in production. We load-tested at five times the expected peak." The second can be shown to be wrong. That is its strength.

### Craft is valuable, and limited
*Source: Modern*

- Craft makes excellent one-off things, and we love the human trace in them. But every item differs, and quality is capped by human senses.
- A skilled hand might work to a tenth of a millimetre. Machines can move single atoms.
- In software terms: a person notices change at about 13 milliseconds at best. In that time a 3 GHz processor runs about **39 million** instructions. Judging software by watching it means sampling one part in 39 million.
- *Note:* this is a comparison of scale, not proof of missed defects. It makes a good case for automated measurement all the same.

### Engineering keeps the craft
*Source: Modern*

- The software craftsmanship movement was right to restore **skill, creativity, freedom to innovate and apprenticeship** after decades of command-and-control process.
- Its mistake is to assume that engineering means production engineering, and so to treat those four as belonging to craft alone.
- Design engineers show all four constantly. New graduates in other engineering fields learn beside experienced people; nobody hands them a bridge.
- Craft is **not wrong but not enough**. Engineering is craft plus measurement, grown until it scales.

### Machines check what people can't
*Source: Modern*

- **Precision** means working at a finer resolution than hands and eyes allow.
- **Scalability** matters more. Tools can build finer tools, so engineering is not capped by human ability.
- A person testing by hand might manage one test a minute. Farley has run about 30,000 test cases in two minutes. Google reports 150 million test executions a day, about 104,000 a minute. `[V]`
- And the machine keeps that pace as long as there is electricity.

### Proof helps in narrow places
*Source: Modern*

- In the late 1980s and early 1990s many universities taught **formal methods**, which prove code correct mathematically.
- They did not spread widely, because specifying and proving a complex system is even harder than writing it.
- Proof can work in narrow, deterministic, well-bounded contexts. Concurrency, human users or a complex domain make the difficulty explode.
- Aerospace companies use a great deal of mathematics and still build and test real aircraft. Mathematics informs; reality decides.
- *Note:* this is a little hard on formal methods. Model checking of protocols and distributed algorithms is used in industry precisely where testing is weakest, in concurrency. It fits Farley's own approach well: a cheap experiment on a design before the code exists.

### Shared principles without authority
*Source: Modern*

- If every team invents its approach from nothing and everyone can veto everything, the field cannot build on what it has learned.
- But fixed rules handed down from above are dangerous too, because some of them will be wrong.
- Science solves this. It has agreed ways of working *and* a built-in way to overthrow ideas, whoever proposed them.
- Applied example (not from the book): a team standard can carry its own test. "We squash commits because it makes reverts easier; we will drop the rule if reverts have not become easier by March." That is a principle with a falsifier attached.

### Tools matter only as far as they move something deeper
*Source: Modern*

- Farley writes from a conference on serverless computing. Nearly every talk is about vendor toolkits. Hardly any ask the important questions: where does state live, how is the system divided, how do you navigate a design whose unit is a function?
- It is like teaching a carpenter the difference between two kinds of screw without explaining when to use a screw instead of a nail.
- He does think serverless matters, because it encourages modularity and changes the economics from cost per byte stored to cost per CPU cycle. That may favour denormalized data and eventual consistency.
- **Tools matter only as far as they move something more fundamental.**
- Applied example (not from the book): the same filter works on AI coding tools. "Which model writes the nicest function?" is a screwdriver question. "How will we verify ten times as many changes?" is a design question.

### No tenfold gains, but plenty of tenfold losses
*Source: Modern*

- Fred Brooks argued that no single technology would make us ten times better within a decade. He missed something, says Farley: teams can be ten times *worse*. He once advised a large organization that had released nothing to production for more than five years.
- We find it hard to learn new ideas and nearly impossible to drop old ones.
- Applied example (not from the book): this matches an old investing rule, that avoiding big losses matters more than finding big winners. Removing a two-week approval queue will usually beat adopting a cleverer framework.

### The short version

- We copied factories when we should have copied laboratories and design offices.
- The faults of factory-style management support one another, so one fix alone may disappoint at first.
- A decision is engineered when its reasons can be checked and might turn out wrong.
- Expect surprises, and build so that they do little harm.

### Recall questions

- Why does making the same design twice create no value?
- How do two of the twelve faults reinforce each other?
- What are the two skills, and what are the five ideas behind each?
- Contrast the soak-test response with the measurement response to a failure that takes two weeks to appear.

## Price Before You Argue

> How can we compare speed, quality, risk and cost? By turning them into the same unit. This is what *Flow* adds to the other two books.

### The sixty-day test
*Source: Flow*

- Ask ten people on one project what a 60-day delay would cost in pretax profit. Over twenty years the usual spread has been **50 to 1**.
- No wonder managers won't delegate. Without shared economics, delegation would be reckless, so bureaucracy fills the gap.

### If you quantify one thing, quantify cost of delay
*Source: Flow*

- Without it, you can't tell whether time is worth buying.
- A manager adds padding to reach 80 percent confidence in a date. He has bought certainty and paid in time. Was it a good deal? Only the cost of delay can say.
- It also prices queues, spare capacity, smaller batches and lower variation. He calls it the key that opens many doors.
- It can be worked out for *any* milestone. A late handover to manufacturing costs money through rushed work, scrap and warranty claims, even if the launch date holds.
- Applied example (not from the book): a feature should bring $20,000 a month for its useful life. If a delay simply pushes its start back while the end date stays fixed, each month late costs about $20,000 of margin.

### How to estimate a cost of delay
*Not from the books*

- *Flow* calls cost of delay the most important number and then gives no full worked example. This is one simple way to begin.
- **Pick the kind of delay.** Most work fits one of these:
    - *A steady loss:* each week late loses about the same amount. Example: a cost saving that starts later.
    - *A lost window:* the end is fixed, so a late start is never recovered. Example: tax season, or a competitor's launch.
    - *A cliff:* nothing is lost until a date, and then a lot is. Example: a legal deadline or an expiring certificate.
- **Multiply out one period.** Customers affected × share who change behaviour × value per customer per month.
- **Give a range, not a number.** Ask three people separately, and discuss the gap before the average.
- For example, with invented numbers: 4,000 trial users a month, a better sign-up that converts 2 percent more of them, and $50 a month of margin from each customer.
    - Each month of trials adds 80 customers, worth $4,000 a month between them.
    - If those customers stay for ten months, one month's delay loses about **$40,000**, or roughly $9,000 a week.
- Now "should we wait two weeks for the shared test environment?" has an answer. It costs about $18,000.
- *Note:* for work with no revenue, count what people lose instead, such as hours of waiting, risk carried or complaints. Some things shouldn't be priced at all: safety, the law, and promises about people's data.

### The project economic framework
*Source: Flow*

- Treat the project as a box that produces life-cycle profit. Change one input at a time and see how profit responds. This is **sensitivity analysis**.
- The five usual inputs: **product cost, product value, development expense, cycle time and risk**.
- You can add technical ones: what is a kilogram of weight worth, or a thousand hours of reliability?
- The result is a set of prices, which become decision rules.
- Applied example (not from the book): for a software product, compute profit for the base case, then with a one-month slip, 10 percent higher hosting cost, 10 percent fewer sales and 10 percent more development cost. Four subtractions give you four prices.
- Then ask the real question. "Who is in favour of removing waste?" is easy. "How much delay will you accept to remove this much waste?" needs the prices.

### Value added means economic value
*Source: Flow*

- Lean says the customer decides what adds value. Reinertsen calls that wrong and dangerous.
- The value an activity adds is the **difference in what a rational buyer would pay for the work before and after it**.
- *Testing* is "necessary waste" in lean. But a drug that has passed a trial with even odds is worth far more, though the drug hasn't changed. Only the risk has. **Reducing risk adds value.**
- It follows that waste is failing to make the best economic choice. An idle designer and a two-week queue are both waste, and must be compared in money.

### Watch the work, not the worker
*Source: Flow*

- The greatest waste isn't slow engineers. It's **work sitting still**.
- People praised Toyota because its engineers spend 80 percent of their time adding value. But pushing that number up in variable work creates queues that cost more than they save.
- Factories learned this long ago, when keeping every machine busy produced mountains of stock.
- Applied example (not from the book): follow one ticket from idea to production. Mark the hours it was worked on and the hours it waited. The ratio is usually startling.

### Are four weeks worth $18,000?
*Source: Flow*

- Choose by total economic impact, not by the merits of one measure.
- *Should an imperfect product go to the factory?* It is usually argued as philosophy. With numbers: fixing defects there costs ten times as much ($20,000 instead of $2,000) but finds them in one week instead of five. So the question becomes: **are four weeks worth $18,000?**

### Expect U-shaped trade-offs
*Source: Flow*

- Important trade-offs often have a U-shaped cost curve, with the best point somewhere in the middle.
- Two consequences: the extremes are never best, so you need numbers; and **the bottom is flat, so rough numbers are enough**.
- *Note:* `[E]` the book says a 10 percent error in batch size raises cost by 2 to 3 percent. By the formula it gives later, the increase is about half of one percent. The lesson gets stronger.

### Imperfect answers still help
*Source: Flow*

- The aim is to decide better than today, and today's standard is low.
- Having no model doesn't stop people deciding. It drives the decision underground, into intuition.
- Even a rough framework cuts the spread from 50:1 to about **2:1**.
- Building one also shows which assumptions matter, so you know where to look harder.

### Improve the many small decisions
*Source: Flow*

- Companies polish a few large decisions and neglect thousands of small ones.
- **The Pareto paradox:** because everyone manages the important 20 percent, more unused opportunity lies in the neglected 80 percent.
- A factory that took 100 days to do 2 days' work didn't have three big delays. It had **98 small ones**, each too minor for anyone to notice.

### Look for the good part inside a bad choice
*Source: Flow*

- A semiconductor company depended on outside design work and wanted a backup. A full parallel project was unaffordable.
- They found a smaller version: **one engineer** to follow the supplier closely, so that they could take over quickly if needed. Most of the protection, a fraction of the cost.
- Break a bad option into parts, price each one, and keep the good ones.
- Applied example (not from the book): you can't afford a full rewrite. You may well afford to extract the one module that causes most of the incidents.

### Harvest the cheap early opportunities
*Source: Flow*

- Beginners use cost of delay to justify expensive rescues at the end. The bargains are at the beginning.
- One company lets every engineer buy up to four weeks of schedule at no more than $500 a week, with higher limits for managers and directors. When an engineer uses up the limit, the decisions are reviewed and the allowance renewed.
- Risk is contained by the limit, not by asking permission.

### Publish a price and let people decide
*Source: Flow*

- A good **decision rule** does four things: it aligns choices, makes them right for the *whole system*, moves them safely downward, and makes them quick.
- *Boeing 777:* weight and cost had always been allotted to each subsystem, so one group might pay $5,000 to save a pound while another ignored a $50 opportunity. Boeing published one price: spend up to **$300 of unit cost to save a pound**.
- Five thousand engineers could then make the right trade-off alone. Management controlled the decision **without taking part in it**.
- Applied example (not from the book): "Spend up to $200 a month on infrastructure to remove 100 milliseconds from checkout." One sentence replaces a great many meetings.

### Let deciders feel both cost and benefit
*Source: Flow*

- If priority is free, everyone wants it, and managers must ration it. That makes projects exaggerate their needs, as in a centrally planned economy.
- One defence contractor's CAD department offered normal service at normal cost, and 48-hour service at **125 percent**. Projects chose for themselves, and the premium paid for the spare capacity.
- If everybody buys the premium, the market is telling you to add capacity.
- One computer company gave each project a few coffee mugs with its logo, and managers used them to buy priority. "Is it important enough to give me a mug?" worked as a **limited currency**.
- Hotels and airlines charge more when they're busy, and flexible customers move. Near full load, even a small shift shortens the wait a lot. Reinertsen suggests a premium of 20 to 50 percent to begin with.

### Each decision has its own best time
*Source: Flow*

- Neither "decide everything early" nor "wait until the last responsible moment" is always right.
- Airline tickets can be bought too early *or* too late. A product's colour can wait; its shape can't.
- Decide **when waiting no longer improves the expected result**.

### Shorten the time it takes to decide
*Source: Flow*

- Opportunities shrink and obstacles grow while we wait. So **measure and shorten decision time**.
- The people nearest the work see these things first, which argues for letting them decide.

### Compare marginal cost with marginal value
*Source: Flow*

- Ask only what the *next* step adds and what it costs.
- *Feature creep:* each feature adds something, but perhaps less than its cost and delay.
- *Where to work next:* one feature has met its target, the other is 10 percent short. Most teams work on the second. The better choice is whichever gives most per unit of effort, often the one going well.
- *The last 5 percent:* reaching 95 percent may be quick. Is the rest worth the time?

### Ignore sunk costs
*Source: Flow*

- Money already spent has no place in the decision.
- An average project is 90 percent complete when a better one appears. Finishing needs only the last 10 percent of the investment for all of the return. The new project must offer **ten times** the average return to deserve priority.
- *Note:* this cuts both ways. It usually protects nearly finished work, a point people forget when they quote sunk cost only as a reason to stop.

### Pay for information, but no more than it's worth
*Source: Flow*

- A one-in-a-million ticket for $1 million is worth $1. If you learn the first digit, it's worth $10. So that information is worth **at most $9**.
- Failures can pay in information. Windows 1.0 failed in the market and taught Microsoft a great deal.
- Drug trials run in stages so that doomed candidates stop before the expensive ones.
- **Do cheap tests that remove a lot of risk first**, and look for the "killer test".

### What feedback is worth: the two-digit lottery
*Source: Flow*

- A ticket costs $1 and pays $100 if both digits match. Buy it whole and the expected gain is zero.
- Now buy one digit for 50 cents, learn whether it is right, and only then decide on the second. Ninety percent of the time you stop there.
- The expected gain becomes **45 cents**. Nothing changed except when the information arrived.
- Applied example (not from the book): a two-day technical spike before a two-month build is the first digit.

### Backups are insurance, so price them
*Source: Flow*

- Developing several solutions in parallel, called set-based concurrent engineering, is often presented as always good. It's insurance.
- If one path fails 10 percent of the time, two fail together 1 percent, three 0.1 percent. Each extra path costs the same and adds less. The best number may be **one**.
- *Note:* this assumes independent failures. Two designs that share a supplier or a false belief fail together, so real protection is smaller still.

### Speak the language of money
*Source: Flow*

- The people who control budgets think economically, so present proposals that way.
- When told that management decides too slowly, Reinertsen asks to see the proposal. Costs and benefits are nearly always missing or vague. With a clear case, managers decide remarkably fast.

### The short version

- One currency turns arguments into arithmetic.
- Rough numbers beat confident opinions, because the cost curve is forgiving near its best point.
- The most neglected cost is waiting.
- Publish the price, and people can decide without a meeting.
- Judge the next dollar, not the last one.

### Recall questions

- Why does testing add value in the economic view, and not in the lean view?
- How did Boeing control weight decisions without taking part in them?
- Why must a new project offer ten times the average return to displace one that is 90 percent complete?
- What are the three shapes of delay cost?

### Try this

- Ask five people on your project what a month's delay would cost. Compare the answers before you discuss them.
- Turn one recurring argument into a price that anyone may apply.

## Measure the System

> How do we know that a change made things better? *Accelerate* supplies the measures, *Modern* uses them as a yardstick, and *Flow* explains what moves them.

### Measures that mislead
*All three books*

- **Lines of code.** Paying for more lines creates bloat, and paying for fewer creates riddles. The best solution may need no code. *Accelerate* points to an old story from Apple's Lisa team, known as "negative 2,000 lines of code".
- **Velocity.** It was made for planning within one team. Once it's compared or rewarded, estimates swell and helping another team becomes expensive.
- **Utilization.** Busy is good only up to a point. Near 100 percent, lead time heads toward infinity. *Why Work Waits* shows the curve.
- **Test coverage.** People reach the number and not the goal, as the next section shows.
- **Conformance to plan.** It rewards following a guess after better facts have arrived.
- They share two faults: they count **output** instead of outcome, and they judge **parts** instead of the whole.

### A metric with a bonus attached
*Source: Modern*

- A client wanted better code and set a target of **80 percent test coverage**, with bonuses attached. The target was met.
- Later analysis showed that **more than 25 percent of the tests asserted nothing**. The company had paid people to test nothing.
- What it wanted was quality, so it should have measured **stability**.
- A second example is subtler. Farley's trading system aimed for 100,000 messages a second at 2 ms latency, measured as an average. But real peaks ran to *millions* a second, and in that market 2 ms was a **limit**, not an average. Outliers were what mattered.
- They were measuring the wrong thing, but precisely enough to find that out.
- Applied example (not from the book): "90 percent of pull requests reviewed within a day" invites instant approvals. Measure defects that escape review, or how often a review changed something.

### What a good measure needs
*Source: Accelerate*

- A **global outcome**, so that teams don't work against each other. Reward developers for speed and operations for stability, and you build a wall between them.
- **Outcomes, not effort.**

### Four measures of delivery
*Both Accelerate and Modern*

- **Throughput**, which *Accelerate* calls tempo:
    - *Lead time* — how long a change takes to get out.
    - *Deployment frequency* — how often changes reach production. It stands in for **batch size**, which is hard to compare between teams: the more often you deploy, the smaller each batch.
- **Stability:**
    - *Change failure rate* — the share of changes that cause trouble and need a fix, a rollback or a patch.
    - *Time to restore* — how long recovery takes. In complex systems that keep changing, failure is certain, so this is a better question than the time *between* failures.
- **The two books start the lead-time clock at different moments.** *Accelerate* measures from commit to running in production. *Modern* describes it as going from idea to working software. Decide which one you mean before you compare numbers.
- *Accelerate* leaves out the first part on purpose. Design is uncertain work with variable outcomes, while delivery should be predictable. Reinertsen's name for the start is the **fuzzy front end**.
- *Note:* measure the front end separately. A team can have an excellent delivery lead time while its ideas wait a year before anyone writes code.

![The path from idea to first commit is the fuzzy front end and often the longest wait. Accelerate measures from commit to production. Whether users value the result needs product feedback.](./images/lead-time.png)

### What the groups looked like
*Source: Accelerate*

- They used **cluster analysis**, which puts similar answers together without knowing what "good" means.
- Every year the four measures produced distinct groups. In 2017:

| | High | Medium | Low |
|---|---|---|---|
| Deployment frequency | On demand, several a day | Weekly to monthly | Weekly to monthly* |
| Lead time | Under an hour | One week to one month | One week to one month* |
| Time to restore | Under an hour | Under a day | A day to a week |
| Change fail rate | 0–15% | 0–15% | 31–45% |

- \* The same median as the medium group, but lower on average.

### Speed and stability rise together
*Both Accelerate and Modern*

- High performers were better at **all four** measures. In 2017, compared with low performers, they deployed 46 times as often, had a lead time 440 times shorter, recovered 170 times faster, and had one fifth of the change fail rate.
- Farley's reasoning for why: high quality makes you fast, fast feedback makes quality possible, and good engineering gives you both.
- *Flow* adds the mechanism. A small change is easier to test, easier to understand when it fails, and quicker to undo.
- Low performers kept the same speed from 2014 to 2016, then tried to go faster in 2017 and lost stability. "Work harder" doesn't remove the obstacles.
- *Note:* the ratios compare broad answer ranges, such as "less than an hour" against "a week to a month". Read them as "a very different world", not as precise multiples.

### It may get worse before it gets better
*Source: Accelerate*

- In 2016 the medium performers had a *worse* change fail rate (31–45%) than the low performers (16–30%).
- They also reported the most unplanned work and rework, at 32 percent, and more manual deployment and approval than the low performers.
- One explanation is that they're in the middle of changing. New automation uncovers old debts, and people add manual checks to cope. The book calls this a **J-curve**.
- So warn people about the dip *before* it happens.

### Does it matter to the business?
*Source: Accelerate*

- Respondents rated their organization on profitability, market share and productivity. High performers were **twice as likely to exceed their goals**, year after year.
- The same held for non-commercial goals: quantity and quality of services, efficiency, customer satisfaction, mission.
- *Note:* the business results are the respondents' *own ratings*. The scale has been tested elsewhere, but it's still opinion about one's employer.
- One harder number: in 2014, for the listed companies among 355 that respondents named, high performers had **50 percent higher growth in market value** over three years. Later samples were too small to repeat it.

### Things that didn't predict performance
*Source: Accelerate*

- Age of the application or its technology, such as mainframe or brand new.
- Whether operations or development does the deployment.
- Whether a change approval board exists.
- *Note:* `[E]` the last item doesn't fit with a later chapter, where approval by an external body goes with *lower* performance. Trust the later, more detailed account.

### The same measures today
*Not from the books*

- The research has continued since these books under the name DORA, now at Google. Its [guide](https://dora.dev/guides/dora-metrics/) lists five measures instead of four.
    - Time to restore became **failed deployment recovery time**. The guide counts it under throughput, although both books put recovery under stability.
    - **Deployment rework rate** is new: the share of deployments that were [unplanned work to fix bugs](https://dora.dev/insights/dora-metrics-history/).
- In 2025 the yearly report [stopped sorting teams](https://redmonk.com/rstephens/2025/12/18/dora2025/) into low, medium, high and elite, so "becoming elite" is no longer even a defined goal. Compare yourself with yourself.
- The two underlying ideas, throughput and stability, have lasted.

### Measures that explain the four
*Source: Flow*

- The four delivery measures tell you *that* you're slow. These tell you *why*, and earlier. If you believe efficiency brings success, you measure utilization. If you believe in plans, you measure conformance. Reinertsen believes success comes from **good economic choices based on fresh information**, so he measures:
  - **Queues** — inventory in process, queue size and trend, cost, age of items.
  - **Batch size** — size and trend, transaction cost and its trend.
  - **Cadence** — how many processes have one, and whether it is kept.
  - **Capacity utilization** — for long-term planning only.
  - **Feedback** — speed, decision time, age of open problems.
  - **Flexibility** — breadth of skills, multipurpose resources, processes with alternative routes.
  - **Flow** — efficiency of flow and *DIP turns*.
- *DIP turns* compare revenue with design work in process, like inventory turns. Two turns a year means about 183 days of flow time. *Note:* `[E]` the text defines it as DIP to revenue. For the arithmetic to work it must be revenue divided by DIP.
- When queues are measured, someone will rename them. Count **everything in process** instead. Companies have cut cycle time 5- to 8-fold by measuring total DIP and driving it down. `[D]`
- **Counting items is enough.** Software managers say that estimating a bug takes nearly as long as fixing it. If you must, use rough classes: easy 1 hour, moderate 4, difficult 16.
- Put a price on the queue: waiting time times cost of delay.

### Which practice moves which measure
*Source: Accelerate*

- **Lead time** went with version control and automated tests.
- **Deployment frequency** went with continuous delivery and thorough version control.
- **Time to restore** went with version control and **monitoring**.
- So pick the lever by the number that hurts. To recover faster, look at monitoring first.

### Measuring isn't controlling
*Source: Flow*

- "What gets measured gets done," a professor told Reinertsen. Then he noticed what happens with bathroom scales.
- A metric is **one part** of a control system. You also need a goal, a response, and someone who acts.

### Watch what moves profit most
*Source: Flow*

- If 10 percent more project expense costs 1 percent of profit, and 10 percent more unit cost costs 50 percent, watch unit cost.

### Control what you can influence cheaply
*Source: Flow*

- Selling price matters hugely, but the market sets it. Unit cost matters nearly as much and is yours.
- Queue size has strong influence *and* gives early warning, so it beats both expense and cycle time.

### Prefer signals that predict
*Source: Flow*

- An experienced manager watched task **start** times, not finish times. If the right person started on time, the task usually ended on time. If not, he still had options.
- Steering early costs less and achieves more.
- Applied example (not from the book): the age of an open pull request predicts a late feature well before the due date does.

### Set alarms at equal economic damage
*Source: Flow*

- A small slip in an important measure and a large slip in a minor one may cost the same. Trigger at the same money value, for example **$50,000**, on every project and every measure.
- Three usual mistakes:
  - controlling proxies with no link to money;
  - **ranking** them ("schedule first, then cost"), as if the smallest delay outweighed the largest overspend. Measures have exchange rates, not ranks;
  - using absolute limits, such as four weeks late, so that a $10,000 problem gets attention and a $100,000 one doesn't.

### Use measures on systems, never on people
*Both Accelerate and Modern*

- Compare a team with itself over time, and test whether a change helped. Don't rank teams or people.
- W. Edwards Deming warned that where there is fear, you get wrong numbers. In a culture of blame, measures become weapons and people hide the truth, so **work on culture first**.
- The measures can't tell you whether you're building the right thing. If stability and throughput are good and the business is failing, look at the product idea or the strategy.
- For any choice, Farley asks two questions: does it improve stability, and does it improve throughput? If it harms neither, choose what you like. If it harms one, why do it?
- Applied example (not from the book): a manager publishes a league table of change fail rates. Next quarter the rates fall, because incidents are now recorded as "planned maintenance".

### Leaders overestimate how far they have come
*Source: Accelerate*

- Forrester found that 31 percent of the industry wasn't using practices considered essential, and that **executives overestimate progress** compared with the people doing the work.
- Two conclusions: there's more left to gain than leaders think, and progress must be *measured*, not reported upward by impression.
- Applied example (not from the book): ask a director and three engineers how long a one-line fix takes to reach production. The gap between answers is a finding in itself.

### Capabilities, not maturity
*Source: Accelerate*

- Maturity models are popular, and the authors reject them for four reasons:

| Maturity model | Capability model |
|---|---|
| You arrive, and you're done | You keep improving, since the world moves |
| Same steps for everyone | Each team works on what matters most in its context |
| Counts tools and skills | Starts from outcomes and asks which levers move them |
| Fixed definition of "good" | "Good" changes each year |

- Their data supports the last point: a performance that was excellent one year was ordinary soon after.
- Applied example (not from the book): "We are at level 3 for testing" tells you nothing to do. "Our tests fail at random twice a week, so nobody trusts them" tells you what to do on Monday.

### The short version

- Two numbers for speed, two for safety, and they improve together.
- Pick measures that can't be won by hurting a colleague.
- Queue size and age warn you early. Lead time confirms it late.
- A measure is a thermometer, not a whip.

### Recall questions

- What do lines of code, velocity and utilization have in common?
- Where does the lead-time clock start in each book?
- What is the J-curve, and why should you mention it early?
- Why is ranking schedule above cost an economic mistake?

### Try this

- Work out your four numbers from last month's version control and incident history. Rough is fine.
- Note the time from idea to first commit separately. It may dwarf the rest.

# Make work flow

Most delay is waiting, not working. These chapters are mainly *Flow*, which explains the causes better than the other two books.

## Why Work Waits

> If we have enough people, why does everything take so long? Because work waits, and hardly anybody counts it.

### Unfinished work is invisible
*Source: Flow*

- A finance chief can state the factory's inventory to the dollar. Ask about unfinished designs and the answer is "none".
- A Hewlett-Packard manager put it well: their inventory was bits on a disk, and they had very big disks.
- You can see it through its effects: long cycle times, late feedback, shifting priorities, endless status reports.

### Queues cause most of the waste
*Source: Flow*

- They are bigger than factory queues, and nothing hunts them. Some companies even boast about a full pipeline.
- Six kinds of damage:
  - **Longer cycle time.**
  - **More risk** — markets and technology move while work waits.
  - **More variability** — a heavily loaded system magnifies small disturbances.
  - **More overhead** — a traditional factory with a 16-week lead time may track an order through 60 moves; a lean one needs two.
  - **Lower quality** — a wrong assumption found tomorrow costs a day; found in thirty days, it is built into a month of code.
  - **Lower motivation** — why hurry, if the work will only wait?
- Only the first depends on the critical path. **The other five hurt everywhere.**
- Reinertsen asks conference audiences who measures cycle time: everyone. Who measures queues: about 2 percent.

### Busy people make slow work
*Source: Flow*

- In the simple model, with utilization written as ρ:

| Quantity | Formula |
|---|---|
| Items waiting | ρ² ÷ (1 − ρ) |
| Items in the whole system | ρ ÷ (1 − ρ) |
| Share of cycle time spent waiting | ρ |
| Cycle time ÷ working time | 1 ÷ (1 − ρ) |

- So at 95 percent utilization, work spends **95 percent of its time waiting**, and takes 20 times as long as the work itself.
- Each time you halve the spare capacity, you roughly double the wait: 60 to 80 percent, 80 to 90, 90 to 95.
- *Note:* `[E]` the book says this of the queue. It is exactly true of cycle time. The number of waiting items grows faster at first, from 0.9 to 3.2 to 8.1 to 18. Also, "exponentially" is loose; the curve is hyperbolic, which is worse, since it has no limit at 100 percent.
- You can rarely measure utilization in development. A 10 percent error in demand and another in capacity can leave you unsure whether you're at 55 or 95 percent, and the queues at those points differ about 25 times.
- Applied example (not from the book): a team planned to 100 percent of its capacity has planned to be late. Leaving 20 percent unplanned isn't slack; it's what makes the other 80 percent move.
- *Accelerate* and *Modern* reach the same place by different roads: without slack there is no room for the unexpected, or for improvement.

![Cycle time as a multiple of working time. At 60% of capacity it is 2.5 times, at 80% 5 times, at 90% 10 times and at 95% 20 times.](./images/utilization.png)

### See it for yourself
*Original code*

- This short simulation has one worker, jobs that arrive at random, and jobs of random length. It compares how long a job takes in total with the work inside it.

```python
import random

def slowdown(utilization, jobs=400_000, seed=1):
    """Average time in the system divided by average working time."""
    rng = random.Random(seed)
    now = free_at = total = 0.0
    for _ in range(jobs):
        now += rng.expovariate(utilization)   # next job arrives
        work = rng.expovariate(1.0)           # average length: 1
        free_at = max(now, free_at) + work    # wait for the worker, then work
        total += free_at - now
    return total / jobs

for u in (0.60, 0.80, 0.90, 0.95):
    print(f"{u:.0%} busy: {slowdown(u):.1f}x")
```

- The exact answers are 2.5, 5, 10 and 20. One run lands near them, and the busiest case varies most, which is a lesson too: an overloaded team is slow *and* unpredictable.
- *Note:* real teams choose their work, share it and can say no, so don't expect these exact numbers. The shape of the curve is what carries over.

### Rare long queues do most of the harm
*Source: Flow*

- A two-item queue is less likely than a one-item queue, but it delays two jobs. At 75 percent utilization it does **150 percent** of the damage.
- So worry about the unlikely, crowded states.

### Variability matters, but less
*Source: Flow*

- Queues grow in proportion to the average of arrival variability and service variability (the squares of their coefficients of variation). This is the Allen–Cuneen approximation.
- Make every job take exactly the same time, an extraordinary achievement, and you only **halve** the queue. Random arrivals still cause the rest.
- *Note:* `[E]` the text says a Poisson distribution has a coefficient of variation of one because its mean equals its variance. The property belongs to the *exponential* gaps between arrivals, as the figure correctly says.

### High load amplifies every disturbance
*Source: Flow*

- The same small change in load has **25 times** the effect on cycle time at 95 percent as at 75 percent.
- Reinertsen calls this variability a self-inflicted wound.
- *Note:* `[E]` the text ties the slope to the square of utilization. The formula in the figure ties it to the square of *spare capacity*, 1 − ρ, and that is what gives 25.

### One shared queue beats one each
*Source: Flow*

- At an airport, separate lines mean one difficult passenger blocks everyone behind. One shared line spreads the delay thinly.
- A single fast server gives shorter service times, which helps most when traffic is light. But if it fails, or meets an impossible job, everything stops.
- Development often has one queue per person, the worst arrangement.
- Applied example (not from the book): assigning tickets to named people at planning creates a queue per server. A shared, ordered backlog pulled by whoever is free is one queue with many servers.

### One queue feeds the next
*Source: Flow*

- What leaves one process arrives at the next. A queue can work as a buffer and smooth the flow.
- Traffic lights on Los Angeles freeway ramps release cars evenly, so that bunches don't cause shock waves.
- Road works narrow four lanes to three a mile early, keeping the turbulence away from the narrow point.
- So **the process before a bottleneck matters as much as the bottleneck**.
- Even with the bottleneck unchanged, its queue shrinks when the work *before* it arrives more evenly.

### The right queue size is a trade-off
*Source: Flow*

- More capacity costs money, and so does waiting. The best capacity is the arrival rate plus a margin, and the margin grows with cost of delay and shrinks as capacity gets dearer.
- *Note:* `[E]` the text says the margin is proportional to cost of delay. The formula shows it rises with the *square root* of delay cost divided by capacity cost.
- "Queues are evil" is a philosophy, and gives the same answer whatever the numbers. A calculation changes when conditions change.
- At 90 percent load, **10 percent more capacity** cuts the queue about as much as eliminating *all* variation in service time.

### Draw a cumulative flow diagram
*Source: Flow*

- Plot total arrivals and total departures over time.
  - The **vertical gap** is the queue now.
  - The **horizontal gap** is the time through the process.
  - The **slopes** are demand and capacity.
- A plain count shows *that* the queue grew. This shows *why*: too much arriving, or too little leaving.
- Jagged lines reveal large batches.

![Two rising lines, items arrived and items finished. The vertical gap is work in process now. The horizontal gap is the wait. The gap is widening because arrivals are faster.](./images/flow-diagram.png)

### Little's Formula
*Source: Flow*

- **Average wait = average queue ÷ average processing rate.** Ten litres draining at one litre a minute takes ten minutes. It holds for nearly any arrangement.
- Fifty projects in progress and ten finished a year means **five years** each.
- It defeats the excuse "nothing is waiting; we're working on all of it". Count everything in the system.
- To find hidden waiting: rush one job through as a "hot lot" and compare its time with the average. Or divide hours worked by jobs finished. If a job gets 4 hours of work and takes 40, then 90 percent is waiting.
- A queue off the critical path isn't free. It may *become* critical, and it still delays feedback.

### Control queue size, not utilization
*Source: Flow*

- You can't measure utilization well enough. But because the curve is steep, holding the queue within a broad range holds utilization within a narrow one.
- Supermarkets do this: when more than three people are waiting, open another checkout.

### Control queue size, not cycle time
*Source: Flow*

- Cycle time is known only when a job *finishes*. The queue shows trouble at once.
- In Reinertsen's airport example, 400 passengers join a line of 100. The queue shows it immediately; doubled cycle time shows 20 minutes later. He puts the warning at 20 times faster.

### Queues wander, and stay away
*Source: Flow*

- Flip a fair coin 1,000 times, adding one for heads and subtracting one for tails. People expect the total to hover near zero. It wanders.
- William Feller showed there is only an even chance that it crosses zero *at all* in the last 500 flips.
- Development has far more randomness than a coin. Left alone, queues will wander into bad states and remain there for long periods.

### Chance won't fix what chance has caused
*Source: Flow*

- After drifting ten above zero, getting ten tails in a row is about a 1-in-1,000 event. The next arrival doesn't know the queue is long.
- With 20 jobs waiting, a five-minute hold-up costs 100 job-minutes. With two, ten.
- So **step in early and firmly**. This leads directly to WIP limits.

### Nine usual suspects
*Source: Flow*

- *Marketing* — many opportunities, few people. Low spending hides a high cost of delay.
- *Analysis* — scarce specialists, variable demand, judged on efficiency.
- *CAD* — the same pattern.
- *Purchasing* — tuned for factory buying; it hunts for low prices while R&D waits.
- *Prototyping* — late in the process, and it delays feedback.
- *Testing* — the most common queue on the critical path, near the end, often with oversized batches.
- *Management reviews* — phase gates deliver work in lumps.
- *Tooling* — waits for complete information because that seems efficient.
- *Specialists of any kind* — scarce, loaded to the limit, and therefore involved late.
- Applied example (not from the book): in software look at code review, security approval, the shared staging environment and the one person who understands billing.

### The short version

- Busy people and moving work are different goals, and near full capacity they conflict.
- Count what's waiting today, instead of asking later how long it took.
- Spare capacity buys speed, and near the limit it's a bargain.
- Luck won't rescue a long queue, so step in early.

### Recall questions

- What share of cycle time is waiting at 95 percent utilization?
- Name the six kinds of damage queues do. Which one depends on the critical path?
- What do the vertical gap, horizontal gap and slopes of a cumulative flow diagram mean?
- Why is queue size a better control than cycle time?

### Try this

- Count everything your team has started and not finished. Divide by what you finish in a week. That's your real cycle time.
- Follow one ticket from idea to production, and mark the hours it was worked on and the hours it waited.

## Small Batches

> What's the cheapest way to shorten queues and learn sooner? Move less at a time. This is where the three books meet.

### One idea with many names
*All three books*

- *Flow* says **small batches**, *Modern* says **working iteratively and incrementally**, and *Accelerate* measures whether features are **sliced to less than a week**. Agile, rapid prototyping, continuous integration and test-driven development are all batch size reductions.
- Because few people name the mechanism, they don't apply it elsewhere: to budgets, requirements documents, design reviews or migrations.
- The reasons differ by book and add up:
    - *Flow*: queues shrink in proportion to the batch, without changing demand or capacity.
    - *Modern*: each step tests your ideas sooner, relies on its assumptions for less time, and loses less when it fails.
    - *Accelerate*: you avoid building things that turn out to have no value.
- An **MVP** (minimum viable product) is the same idea applied to a product: just enough to learn something real.

### Small batches shorten cycle time
*Source: Flow*

- With steady arrivals, the queue is proportional to the batch. By Little's Formula, so is the time.
- You gain this **without changing demand or capacity**, often by a factor of ten or more.

### Small batches smooth the flow
*Source: Flow*

- A restaurant copes with groups of four all evening, and is overwhelmed by a coach party of 80: first the door, then the orders, the kitchen, the clearing. He pictures an elephant passing through a boa constrictor.
- If 100 engineers go to lunch together, they queue. Send half at 11:30 and half at noon, and you may not need a bigger cafeteria at all.

### Small batches speed up feedback
*Source: Flow*

- Every decision supports later ones, so an undetected error spreads through hundreds of them. **Rework grows with delay.**
- This benefit doesn't depend on the critical path or a high cost of delay.

### Small batches lower risk
*Source: Flow*

- Three reasons: less time for the world to change, several small bets instead of one, and cheaper errors.
- *The internet's packets.* Send 10 megabytes as one block over a line with one error per million bytes, and the chance of it arriving clean is 1 in 22,026. Split it into 10,000 packets and you resend about ten, an overhead of 0.1 percent.

### Small batches cut overhead
*Source: Flow*

- People expect more overhead. But with 300 open bugs, every new report must be compared with 300 others, marketing wants the status of all 300, and each lives ten times as long. With 30, all that shrinks.

### Small batches raise real efficiency
*Source: Flow*

- Reviewing 200 drawings at once *feels* efficient. But the same wrong assumption is in all of them. Review the first 20, and the next 180 are better.
- Debugging gets harder far faster than the number of changes, because changes interact. The book says as 2 to the power n.
- And memory fades. A programmer remembers yesterday's code, not last quarter's.
- **Uninterrupted work helps the individual and may harm the system.**

### Small batches motivate
*Source: Flow*

- If I owe one module in five days, I feel responsible. If I owe one of 100 modules due in 100 days, somebody else will probably be later.
- Quick results also give a sense of control. Even bad news is better early.

### Large batches make slippage explode
*Source: Flow*

- Reinertsen suggests plotting planned length against percentage overrun for ten years of your projects. One organization found slippage growing with the **fourth power** of duration, so twice the length meant 16 times the slippage.
- *Note:* one company's curve is an anecdote. The suggestion to plot your *own* is the valuable part.

### Large batches breed larger ones
*Source: Flow*

- After four years of promises, nobody can call a halt. The more we've invested, the more kindly we read the evidence.
- Then the project **cannot be allowed to fail**, so everything can be justified by attaching it: new equipment, favourite features. Reinertsen calls such projects the black holes of development.
- Applied example (not from the book): the release train that leaves twice a year. Because missing it is so costly, everyone squeezes something in, so it's riskier, so it leaves less often.

### The worst item sets the pace
*Source: Flow*

- Put 30 tests in one package where two concern safety, and all 30 must finish before work can go on.
- Schedules that insist an activity must be *finished* before the next begins do the same. Split the activity and the next one can start.

### Batch size is a U-shaped trade-off
*Source: Flow*

- Sending a batch costs a fixed amount (**transaction cost**). Not sending it costs something too (**holding cost**).
- Ford W. Harris published the formula in 1913. The best batch size is √(2 × fixed cost per batch × items per year ÷ holding cost per item per year).
- Three useful properties:
  - *Continuous:* if you test 300 at a time, try 299. No leap needed.
  - *Reversible:* go back if it doesn't help. New capacity is hard to undo.
  - *Forgiving:* near the best point, errors cost little.

### Make each release cheap, then make it small
*All three books*

- This may be the most important link between the books. *Flow* explains it, *Accelerate* names it, and *Modern* shows what it costs and brings.
- **In *Flow*:** the "fixed" cost of a batch isn't fixed. Changing dies took American car factories 24 hours, and Shigeo Shingo's methods brought it below ten minutes. Lower that transaction cost and small batches become the *economic* choice.
- **In *Accelerate*:** a key goal of continuous delivery is to change the economics of delivery, so that sending out one change costs very little.
- **In *Modern*:** the classic curve says that change gets dearer with time, which pushes you to make the big decisions first, when you **know least**. Instead, ask what would make the curve flat. Automated tests, one-command deployment and quick rollback all do that.
- So "just release more often" fails when nothing else changes. If a deployment takes a day and three people, releasing daily only causes misery. Attack the cost first, and the habit follows.
- *Note:* `[E]` *Flow* says that halving the transaction cost halves the total cost at the new best point. By its own formula, the total falls by about **29 percent**. To halve it, you must cut the transaction cost to a quarter. Still well worth doing.

![Total cost against batch size. With a costly release the best batch is 6. With the release cost cut to a ninth, the best batch falls to 2 and the total cost falls to a third.](./images/batch-size.png)

### The savings are larger than the formula says
*Source: Flow*

- The formula assumes a fixed transaction cost, no penalty for large batches and steadily growing holding cost. In development all three are wrong, and all in the same direction.
- One printer company saved **twice** what it had predicted.
- Rule of thumb: whatever batch size you think is best, **try 30 percent less**. If you're wrong and land a third below the optimum, total cost rises only about 8 percent. `[V]`

### The batch that matters is the one you hand over
*Source: Flow*

- Distinguish the **production batch** (how much you do in one setup) from the **transport batch** (how much you pass on at once).
- Run 1,000 tests without stopping, but **report each result as it finishes**.
- Small transport batches let activities overlap and speed up feedback.

### Small batches fill the gaps
*Source: Flow*

- Put large rocks in a jar first, then pour in sand. Likewise schedule the large jobs first and fill in with small ones.
- The old telephone network reserved a line for your whole call. The internet slips packets into any gap.

### Fewer features per release
*Source: Flow*

- Limit the number of new features per release and release more often.
- Mix difficult jobs with easy ones, so that a string of hard ones doesn't build a queue. Factories call this *heijunka*.

### Nearness makes small batches cheap
*Source: Flow*

- People who sit together talk in small pieces, at once, with an immediate reply. Scattered teams send long messages and wait.
- Small emails don't help much if the answer takes a day.
- *Note:* written before today's remote tools. Calls, shared screens and chat recover part of the benefit, but only if people answer quickly.

### Invest in infrastructure
*Source: Flow*

- Test automation and test beds make small batches possible, and allow parts to progress separately.
- Companies skimp on it, because testing the whole system seems cheaper and more realistic. But that happens late, on the critical path, when changes cost most. Use the economic framework to justify the investment.

### Do the risky, cheap part first
*Source: Flow*

- Small batches let you *choose the order*. A car powered by perpetual motion needs a motor ($5 million, 5 percent chance) and the rest of the car ($100 million, certain).
  - Motor first: expected cost **$10 million**.
  - Car first: expected cost **$105 million**.
- **Do the risky, cheap thing first.**
- If product cost drives profit, settle the costliest part first. If time drives it, start with the longest lead time.
- Applied example (not from the book): test whether the model can do the task at all before building the login page.

### Cut batch size before attacking bottlenecks
*Source: Flow*

- Toyota's 100-fold gains came from smaller batches, not from adding capacity.
- In development, bottlenecks come and go and move around, so capacity added at one may be wasted.
- In Goldratt's *The Goal*, the slowest scout, Herbie, leads the line. As a scout leader, Reinertsen did otherwise: he **split the group in two**. The fast scouts went ahead and prepared the camp, waiting at forks and streams. Goldratt had assumed the group had to stay one batch.

### Change batch size as conditions change
*Source: Flow*

- Early in a project risk is high, so work in small batches and learn. When testing finds few defects, larger batches are fine.
- In drug development cost of delay rises near the end, so meetings should become *more* frequent there.

### Twelve places to look
*Source: Flow*

- *Project scope* — some companies allow only three major improvements per product.
- *Funding* — one large request needs heavy justification. Venture capitalists control risk by releasing money in rounds.
- *Phases* — gates move 100 percent of the work at once. Grant **limited authority** instead of none.
- *Requirements* — freeze them progressively, those that engineering needs first.
- *Planning* — plan the near weeks in detail and the rest roughly, like walking in fog.
- *Testing* — from every 60 days to every day.
- *Capital spending* — one company lets teams spend 10 percent of the budget before design is verified.
- *Drawing release* — release the dimensions the toolmaker needs first.
- *Design reviews* — review as drawings are finished.
- *Manufacturing release* — many small reviews, then one final check of what changed.
- *Market research* — small early tests of the riskiest questions.
- *Post-mortems* — a day every 90 days, while it can still help this project. Reinertsen compares it with a regular physical examination.

### Iterative and incremental are different
*Source: Modern*

- **Iterative** work improves the same thing over repeated passes. **Incremental** work adds and releases the system piece by piece.
- Farley borrows a picture from Jeff Patton's *User Story Mapping* to show the contrast.
- Complex systems need both. The incremental half delivers value sooner, in simpler steps.
- Applied example (not from the book): for a reporting product, *incremental* means shipping the sales report first and the tax report next. *Iterative* means shipping a plain sales report, then improving it after watching people use it.

### The short version

- If small batches are painful, the pain is transaction cost, and that's the thing to fix.
- The size of the handover matters more than the size of the work.
- Put the doubtful part first.
- Whatever batch size you think is best, try about a third less.

### Recall questions

- Give six benefits of small batches.
- What are the two costs in the batch size trade-off, and which should you attack?
- What's the difference between a production batch and a transport batch?
- Why does releasing more often fail in some companies?

### Try this

- Name your team's five largest batches: release, pull request, requirements document, test cycle, budget. Cut one by a third this month.
- Time each step of a deployment and automate the longest.

## Limit Unfinished Work

> Small batches can't absorb day-to-day randomness. What can? A limit on how much may be unfinished at once.

### Why a second tool is needed
*Source: Flow*

- It's easier to start work than to finish it.
- Batch size changes too slowly to deal with short random swings, and those swings add up into large queues.
- Toyota uses WIP limits, and so does the internet. The internet's are more advanced, because it *assumes* variation instead of having removed it.

### Limit WIP to control cycle time
*Source: Flow*

- Crowded states are rare, lasting and harmful. Prevent them by refusing work when full.
- There's a price: some work is turned away, and capacity sometimes stands idle. For a simple queue at 90 percent load:

| Limit (compared with normal average WIP) | Cycle time saved | Capacity lost | Work turned away |
|---|---|---|---|
| Twice the average | 28% | 1% | 1% |
| Equal to the average | 52% | 5% | 5% |
| Half the average | 72% | 21% | 13% |

- In Reinertsen's costed example, the loosest limit saves about $460,000 in delay for under $50,000 of extra cost, nearly **ten to one**.
- So **even a gentle limit pays well**. Start there.

![Limiting work to twice the normal average saves 28% of cycle time for 1% of capacity. Equal to the average: 52% for 5%. Half the average: 72% for 21%.](./images/wip-limit.png)

### Does a limit help by itself?
*Flow against Accelerate*

- *Flow* treats the limit as powerful in itself. By the arithmetic above, it is.
- *Accelerate* found something different: limits **alone** didn't strongly predict delivery performance. They did when combined with visible work and with feedback from production.
- Its survey asked more than "do you limit WIP?" It asked whether limits *reveal* obstacles, and whether teams then *remove* them.
- The two fit together. The arithmetic describes a limit that's enforced. Many real limits aren't.
- Applied example (not from the book): a column limited to three is always at four, with a shrug. The number exists, but nothing follows from it. A limit works only if reaching it starts a conversation.

### Reaching the limit is where management begins
*Source: Flow*

- Monitoring is the easy part. There are nine possible responses, listed next: three reduce demand, five add capacity, and one changes the mix.

### Nine responses when you hit the limit
*Source: Flow*

- **Reduce demand:**
    - *Block* new work, or keep it in an earlier queue where waiting costs less.
    - *Purge* work of low value. Companies hate to kill projects, so they starve them instead. These **zombie projects** are neither alive nor dead, and Reinertsen's advice is to kill them.
    - *Shed requirements* with marginal value. Choose in advance which ones could go, and design them so that they detach easily.
- **Add capacity:**
    - *Pull in help quickly.* Queues grow faster than they shrink, so even someone 20 percent as productive as the expert makes a big difference.
    - *Use part-timers* who already know the project. Someone giving it three hours a day can surge to seven, while a full-time person can only add overtime.
    - *Send in the big guns*, the few people who solve the hardest problems. Keep them **less than fully loaded**, or they can't come.
    - *Develop T-shaped people*, deep in one field and reasonably broad in others, and reward the breadth.
    - *Cross-train neighbours.* When a limit stops the people upstream, they're the ones who are free.
- **Change the mix:** if testing is overloaded, work on parts that need much design and little testing.
- *Note:* the case for part-timers treats switching between projects as free. For deep technical work it isn't, so use it when the other work can truly be dropped.

### Global limits suit fixed bottlenecks
*Source: Flow*

- Goldratt's Theory of Constraints releases work at the speed of the bottleneck. It needs only one number.
- Two weaknesses: a temporary bottleneck elsewhere gives no signal, and when the main one stops, all the work piles up in front of it and starves the rest.

### Local limits suit moving bottlenecks
*Source: Flow*

- **Kanban** limits each pool. With six pallets holding five parts each, no more than 30 parts can wait. No empty pallet, no work.
- Any blockage signals backward step by step, wherever it occurs. When it clears, every step has work ready.
- It's quick: in Reinertsen's example, about 3 minutes against 20 hours for a weekly planning system, **400 times faster**.
- Long control loops can also become unstable and swing between too much and too little.

### Allow a range, not a fixed number
*Source: Flow*

- Let the pool vary between zero and the limit, and neighbours can use different batch sizes and timing.

### Tune the limit
*Source: Flow*

- **A limit matches speeds.** If the pool between two steps can't grow, the first step can't outrun the second. That's how a slow computer can talk reliably to a fast one.
- **Slow down before you're full.** Refusing everything at the limit keeps the system close to full, and makes flow stop and start. The internet begins to slow traffic earlier. In development, ask for higher returns from new projects as the pipeline fills.
- **Raise it gently, and cut it hard.** Internet senders speed up slowly until data is lost, then slow down sharply. Likewise, allow more unfinished work when testing is fast, and quickly allow less when it slows.
- **Agree on an escalation rule.** For example, anything waiting more than seven days goes to the department manager. Age alone isn't an economic reason, though. If old jobs really cost more, their cost of delay should show it.

### Three examples
*Source: Flow*

- A limit on finished code waiting for test.
- Detailed planning for no more than 60 days ahead.
- **A limit on active projects.** Do two at a time instead of four and the first two finish early, while the last two finish no later. Those last two also gain: they learn from the others, set requirements later, and choose newer technology.

### Watch the oldest items
*Source: Flow*

- Averages hide the job that has been stuck for months. Look at the *age* of items, as accountants do with unpaid invoices at 90 or 120 days. An old item usually has a hidden problem.

### Offer different levels of service
*Source: Flow*

- Divide the work into classes with their own capacity and limits. Reinertsen's example for one department with 40 hours a week:

| Work | Share of time | Jobs per week | Target time (weeks) | WIP limit |
|---|---|---|---|---|
| Manufacturing support | 30% | 3 | 1 | 3 |
| Regulatory questions | 15% | 6 | 0.5 | 3 |
| Routine engineering | 55% | 11 | 3 | 33 |

- The limit is just jobs per week times target time, Little's Formula again.
- One software company allows **one hot job** at a time. It goes to the head of each queue but doesn't interrupt work under way.

### Stop work from expanding
*Source: Flow*

- Conceptual design will fill any time you give it. Some jobs never end.
- Two defences: a **time limit**, as operating systems use, and a **minimum rate of progress**, stopping when more effort brings little improvement.
- Applied example (not from the book): "Spend two days on this investigation, then tell us what you know."

### Limit WIP where waiting is dearest
*Source: Flow*

- Planes wait on the ground, not circling. Keep project ideas in a ready queue, not half-started.
- A Hewlett-Packard manager wanted his team to work only on fresh bugs.

### Small reductions add up
*Source: Flow*

- Always finish slightly more than you start. One R&D organization went from **220 days to 30** over several years this way.

### Make the work visible
*Both Flow and Accelerate*

- Information can't be seen, so give it a body: cards on a board, with a colour for each class of work.
- *Accelerate* asked what a good display does: it shows quality and failures openly, shares information widely, and is easy to reach. The visibility matters, not the board.
- Its Lean management practices, used together, also predicted less burnout and a more open culture.

### The short version

- A limit isn't a restriction on productivity. It turns starting into finishing.
- Decide what you'll do at the limit before you get there.
- A loose limit gives most of the benefit, and tight ones begin to cost.
- A limit that nobody reacts to is decoration.

### Recall questions

- What does a limit of twice the average save, and what does it cost?
- What did *Accelerate* find about limits, and how can both books be right?
- Name the nine responses, grouped by demand, capacity and mix.
- Why does kanban handle moving bottlenecks better than one global limit?

### Try this

- Set a limit near today's average, and agree on two responses for when you hit it.
- Sort open work by age. Finish, kill or escalate the oldest three.
- Count the unfinished projects at home, and start nothing new until two are done.

## Rhythm, Order and Route

> Limits control how much is in progress. What about when it happens, in what order, and by which path?

### Congestion: busy and slow
*Source: Flow*

- **Congestion** means high utilization with *low* output.
- Highway flow equals density times speed. At very low speed and at very high density, little moves. Bruce Greenshields showed the arched curve in 1934.
- On the fast side, the system corrects itself. On the slow side, more cars mean less flow, which means more cars. It slides quickly into a jam.
- Development does the same. Late projects lead marketing to ask for more features and more projects, which makes everything later.

### Congestion can collapse suddenly
*Source: Flow*

- In October 1986 an internet link at Berkeley lost capacity by a factor of about 1,000. Delayed senders assumed their packets were lost and sent them again, adding load.
- Factories do it through expediting: each rush job interrupts others, output falls, and more jobs need rushing.
- Systems with such loops don't fade; they **fall**. Stay safely below the edge.

### Control how much is in, and speed follows
*Source: Flow*

- Going from 5 to 45 miles an hour can multiply a road's flow by five, with the same road and the same cars.
- Control the number of cars and the speed follows. Ramp lights do this for highways; limiting active projects does it for you.

### Show expected waiting time
*Source: Flow*

- Disneyland doesn't tell you there are 500 people ahead. It says **30 minutes**. The Paris ring road shows driving times to the next exits, so drivers can choose.
- Divide what's in progress by the current rate and publish the result.
- Applied example (not from the book): "Security review: currently nine working days" on the request form will change behaviour more than a reminder to plan ahead.

### A rhythm stops lateness from piling up
*Source: Flow*

- As a boy Reinertsen waited for New York buses that came in pairs. A late bus finds more passengers and gets later; the one behind finds fewer and catches up.
- The cure is a timetable: an early bus must wait. Variation is confined to one interval instead of growing.
- When you intervene, go back to the **centre** of the range, not just inside the edge. In his coin game, topping up by one dollar means an even chance of needing help on the next flip. Topping up by five makes it 1 in 32.

### Cadence makes waiting predictable
*Source: Flow*

- With releases every six months, a good idea that misses one knows when the next will leave.
- Without a rhythm, nobody knows, so everyone fights to get into the current one. It becomes a **feature magnet**.
- To hold the date, let something cheaper vary: scope, expense or unit cost.

### A rhythm makes small batches cheap
*Source: Flow*

- A drawing review every Wednesday at one needs no invitations. Lower set-up cost allows smaller batches.

### Fit small rhythms inside large ones
*Source: Flow*

- A daily test inside a weekly one, monthly accounts inside quarterly and annual ones.

### Rhythm and coordination need spare capacity
*Source: Flow*

- A bus timetable works only if there's time to catch up. Regular launches also need margin at the earlier milestones.
- **Cadence** repeats at a rhythm, and **synchronization** makes things happen together. When many flights feed one long-haul flight, the latest one sets the time.
- So the more things you try to bring together, the more margin you need.
- Compare the cost of that margin with the damage of slippage that keeps piling up.

### Meet often and regularly
*Source: Flow*

- Daily meetings needn't cost more: in Reinertsen's experience the weekly total comes out about the same as for one long session. `[D]`
- A four-hour weekly meeting can be divided into fixed parts, so people attend only theirs.
- "We'll meet when we need to" sounds faster and isn't. If it takes three days to gather busy people, the answer takes 72 hours. A daily meeting answers within 24.

### Eleven examples of cadence
*Source: Flow*

- *Product launches* — many Hewlett-Packard businesses launched at fixed intervals, tied to trade shows or sales training.
- *Testing* — daily builds with a firm deadline. Miss it and you wait one day.
- *Prototypes* — once or twice a month, whatever is ready goes in.
- *Portfolio screening* — opportunities reviewed on a schedule.
- *Program status* — on the first Monday, ready or not. With reviews tied to deliverables, the projects in trouble get reviewed *least*.
- *Access to resources* — a chip company ran a shared test wafer every week. With ten programs on it, each had ten times as many chances. Elsewhere a buyer sat with the team from eight to nine each morning, and a two-week wait became 24 hours.
- *Project meetings* — including calls between sites.
- *Design reviews* — an aerospace firm reviews drawings weekly before the formal review.
- *Prototype parts* — one hour a day on the production line.
- *Supplier visits* — everyone hurries just before a visit, so make visits regular.
- *Coffee breaks* — engineers at HP met twice a day around the cart, and solved each other's problems. The company replaced the cart with coffee stations to save money. The coffee remained; the **reason** for it was lost.

### Release on demand, meet on a rhythm
*All three books*

- Here the books seem to disagree. *Flow* wants launches at fixed intervals. *Accelerate* and *Modern* want software that can be released at any time.
- The difference is transaction cost. A rhythm is a way to make an expensive event cheaper and more predictable. When a release needs people, meetings and marketing, a fixed date helps.
- When release is one command, there's nothing left to schedule, and waiting for Thursday only makes the batch larger.
- So keep a rhythm for things that need **several people at once**: reviews, planning, supplier calls, big announcements. Let changes to the software flow when they're ready.
- Feature flags let you do both. Deploy continuously, and turn the feature on when the launch date comes.

### Combine projects to share fixed costs
*Source: Flow*

- The shared wafer gives large-batch economy *and* small batches for each program.
- One company reviewed each project for four hours every eight weeks. It changed to four projects in one session every two weeks, one hour each. Same total time, four times the frequency.

### Bring functions together at once
*Source: Flow*

- A company moved engineering changes into software so that each department could review when convenient. Each rejected for its own reasons, and changes went round and round.
- It replaced this with one weekly meeting of all reviewers. Average time fell from **40 days to 5**, and more changes passed first time.
- Applied example (not from the book): a proposal that has spent two weeks in comments needs thirty minutes with the three people who disagree.

### Match the batch and timing of neighbours
*Source: Flow*

- If the next step is ready exactly when your batch arrives, hardly any queue forms. In Reinertsen's example it shrinks **seven-fold**, with the same batches and utilization. Green waves on city streets work like this.
- It doesn't break queueing theory, since the arrivals are no longer random.

### Keep prioritization simple
*Source: Flow*

- Sequencing matters most when queues are long. **Shorten the queue and you need less of it.**
- Don't refine a ranking of nearly equal jobs based on poor data. Avoid the big, stupid mistakes.
- The right model is an emergency room, not a factory.
- Priorities based on economics are also steadier than priorities based on the latest phone call.

### Rank by cost of delay divided by duration
*Source: Flow*

- If jobs take the same time, do the one that loses most by waiting. If delay costs the same, do the shortest. If both differ, rank by **cost of delay ÷ duration**, known as weighted shortest job first. Reinertsen's example:

| Project | Duration | Cost of delay | Weight |
|---|---|---|---|
| 1 | 1 | 10 | 10 |
| 2 | 3 | 3 | 1 |
| 3 | 10 | 1 | 0.1 |

- Three common mistakes:
  - *Return on investment* — a high-return project may lose little by waiting. Ask how delay **changes** the return.
  - *FIFO* — imagine an emergency room run that way.
  - *Critical Chain* (least slack first) — reduces the number of late projects, not the cost of lateness.
- Each job served blocks the resource, so benefit *and* time must both count.
- *Note:* the rule is best when delay costs a steady amount per week and jobs share one resource. Fixed deadlines, such as a legal date, need separate treatment. Popular frameworks replace these numbers with relative scores. That's convenient, but the result is no longer an economic calculation.
- Applied example (not from the book): a two-day fix worth $2,000 a week beats a ten-week project worth $8,000 a week. In days, that's $1,000 per day of work against $160.

![Three jobs with total delay cost shown as area. Doing the longest first costs 189. Ranking by cost of delay divided by duration costs 36.](./images/job-order.png)

### The same example in code
*Original code*

```python
def delay_cost(jobs):
    """Each job is (cost of delay per week, duration in weeks)."""
    clock = total = 0
    for cost_per_week, weeks in jobs:
        clock += weeks                   # this job finishes now
        total += clock * cost_per_week   # and was late by this much
    return total

jobs = [(1, 10), (3, 3), (10, 1)]
best = sorted(jobs, key=lambda job: job[0] / job[1], reverse=True)

print(delay_cost(jobs))   # 189, longest first
print(delay_cost(best))   # 36, same people, same work
```

- Nothing was done faster. The order alone removed about four fifths of the cost.

### Priorities are local
*Source: Flow*

- Urgency belongs to the project; **time needed** belongs to the resource. So the same project may rank first in one queue and fourth in another.
- A company-wide ranking lets a trivial task on the top project push aside a vital task on the second.

### Unknown length: share the time
*Source: Flow*

- You can't rank by duration if you don't know it, and some jobs may be impossible. Operating systems use **round-robin**: each job gets a slice of time, then goes to the back.
- Short jobs finish quickly, though nobody knew they were short.
- Choose the slice so that about **80 percent** of jobs finish in one turn. Too large and it's FIFO; too small and switching eats the time.

### Don't interrupt unless switching is cheap
*Source: Flow*

- Letting a job go to the *head of the line* removes most of its waiting. Interrupting the job being served wastes capacity.
- Interrupt only if switching costs little and the difference is large: stop treating a cold for a cardiac arrest.

### Match work to the right person
*Source: Flow*

- One expert can do advanced vibration analysis. If such a job will arrive soon, it may be better to let her wait briefly than to fill her time with routine work.
- This needs sight of what's coming and who's about to be free.

### Tailor the route
*Source: Flow*

- Internet packets visit only the nodes they need. Company processes send every project through every step.
- One consumer goods company defined about 250 modules. An average project uses **50 to 60**, so 75 to 80 percent of the standard steps would have added little.
- Standardize the **modules**, not the top-level route.
- Do cheap steps that remove much risk early. That place differs from project to project.
- Applied example (not from the book): a copy change and a new payment provider shouldn't pass through the same checklist.

### Choose the route late
*Source: Flow*

- The cheapest path depends on congestion *now*. If the internal test lab is full when you arrive, use the external one.

### Keep alternative routes open
*Source: Flow*

- An alternative that's never used won't work when you need it. Send a trickle through it, and treat the extra cost as insurance.
- You don't need one everywhere, only at predictable points of congestion such as testing.
- People are routes too. Part-timers, T-shaped people and cross-trained neighbours let work go around a blockage.

### Assign work late
*Source: Flow*

- An old telephone call reserved its line throughout, even in silence. A packet takes capacity only at the moment it needs it.
- Assign tasks far ahead and you rely on guesses about everything before them. Assign late, and you know. This is **late binding**.

### Let neighbours see each other's work
*Source: Flow*

- Tell the next step what's coming, and the previous one when there'll be room.
- A whiteboard, sticky notes and a short daily stand-up do this well. Reinertsen has never seen software match them. `[D]`
- *Note:* that was 2009, and for teams in one room. Distributed teams need a digital board, but his warning stands: tools tend to become elegant and less used.

### Prepare flexibility in advance
*Source: Flow*

- Mark requirements as mandatory, important or optional at the start, and design the optional ones to detach.
- Keep possible helpers informed: invite them and send them the notes.
- Navy ships have no idle fire brigade. The watch reports and fights, then the damage control party comes, then the whole ship. All of it is **planned and drilled**, unlike small children chasing a football.

### Centralized resources can shorten queues
*Source: Flow*

- Pooling demand from several projects smooths it, so a shared group can respond *faster*, if it isn't overloaded.
- Marines prize initiative and still control heavy artillery centrally.
- If a central group is slow, look at how it's measured. **Efficiency targets cause slow service**; centralization doesn't.

### The short version

- Overload lowers output as well as speed, and the fall can be sudden.
- A rhythm keeps yesterday's trouble out of tomorrow, and matters most where people must gather.
- Rank by value lost per hour of the scarce resource.
- Decide late, and prepare early.
- Standardize the parts and tailor the path.

### Recall questions

- Why is the slow side of the highway curve unstable?
- What do bunched buses teach about long projects?
- Put these in order: cost of delay 6, 4 and 9, durations 3, 1 and 9.
- When is a fixed release date useful, and when does it only make the batch larger?

*(Third question: the weights are 2, 4 and 1, so the second job goes first, then the first, then the third.)*

### Try this

- Rank your backlog's top ten by rough cost of delay divided by duration. Compare with the present order.
- Replace one meeting that's hard to arrange with a short one at a fixed time.

# Learn fast

If the work is discovery, the speed of learning sets the speed of everything else.

## Iterate Toward a Moving Target

> How can we make progress toward a goal we don't fully understand, and that may move?

### What iteration is
*Source: Modern*

- **Iteration** means repeating a set of steps so that each result comes closer to what you want.
- Its power is that you can start **without knowing how to reach the goal**. You only need a way to tell whether you are nearer or further away.
- Farley pushes this to the limit: with such a signal, even random steps would get there, if you keep the good ones. Evolution works this way, and so does machine learning.
- Applied example (not from the book): tuning a prompt or an AI agent without an evaluation set is repetition, not iteration. The evaluation set is what tells you which way is "closer".

### The agile revolution as a change of assumption
*Source: Modern*

- Teams worked iteratively from at least the 1960s. The Agile Manifesto (nine lines and twelve principles, from a meeting at a Colorado ski resort) gave the approach a shared philosophy.
- Its heart is **"inspect and adapt"**.
- Waterfall assumes that enough effort up front will get it right. Agile assumes **we will get things wrong**, and so arranges the work to make mistakes cheap.
- That matches science, which looks for ways to prove ideas wrong.
- Ken Schwaber's terms make the contrast exact. A **defined process** needs every piece of work understood in advance and then gives the same output each time. An **empirical process** steers by what it observes. Software never has the complete inputs a defined process requires.
- Arguments such as Scrum versus XP miss the point. Any truly agile process is *empirical process control*.
- Many organizations now talk in agile terms and still think in waterfall terms.

### Why the plan can't hold
*Both core books*

- "Think before you start, then follow the plan" is good advice for a well-defined process. A factory can decide everything first, because it repeats known work.
- For planning to work here, an organization would have to do *all* of these: identify what users need, value it, estimate the cost, decide rationally, plan accurately, execute without deviation, and count the money at the end. It can't.
- A plan rests on early, noisy guesses. *Flow* gives an example: a feature should take one week and please half the customers. It turns out to take ten weeks and please 5 percent. Its cost-benefit ratio is now **100 times** worse, and sticking to the plan destroys value.
- More careful forecasts make things worse. They take longer, which pushes the date out, which makes the forecast less accurate. Smaller scope does the opposite.
- So plan in detail only as far as you can see, as *Small Batches* suggests for planning.

### We are bad at guessing
*Source: Modern*

- Research on online experiments reports that for the best software companies about **two-thirds of ideas produce zero or negative value**. `[V]`
- Asking users is not enough, because they don't know what they want either.
- The book repeats the story of IBM's Thomas J. Watson predicting a world market for five computers. *Note:* `[P]` there is no good evidence he said it.
- A 2012 McKinsey and Oxford study found that **17 percent of large IT projects (over $15 million) went so badly that they threatened the company's existence**.
- So limit the **blast radius** of each guess and learn how to stop bad ones early.
- Applied example (not from the book): in investing, position size does this job. You can be wrong about a company and survive, provided no single guess is large enough to ruin you.

### Begin before you know
*Source: Modern*

- Kent Beck's subtitle "Embrace Change" asks for the confidence to begin without the answers. A satellite navigation system does it: it plans a route, then keeps updating as traffic changes.
- Fred Brooks's advice was to **grow** a system. Get a skeleton running first, even if it does nothing useful, then flesh it out piece by piece.

### Small steps reach further than plans
*Source: Modern*

- Physicist David Deutsch separates ideas with limited reach from ideas with unlimited reach.
- Farley's illustration is writing. A system of word-symbols needs a new symbol for each word. An alphabet encodes sounds, so it can spell words nobody has written before.
- A complete plan is limited by what planners can understand in advance. An iterative process has no such limit: each step starts from slightly better knowledge.
- You may even change your **fitness function**, the signal that says closer or further, if you find a better goal.
- *Note:* the linguistics is simplified. Most Chinese characters combine a sound hint with a meaning hint, and Japanese also uses syllabic scripts. The contrast still explains the idea.

### Know when the target is moving
*Source: Flow*

- With a fixed goal, prevent deviation: be heavy and exact. A missile aimed at a building is like this.
- With a moving goal, correct constantly: be light and quick. A **heat-seeking missile** isn't very precise; it keeps closing the gap.
- Development goals rest on noisy guesses, so they're usually the second kind.

### Exploit good surprises
*Source: Flow*

- Most control systems look only for shortfalls. If something goes better than planned, nobody acts.
- Car makers took years to add a socket for music players, though it was easy. They were following the plan while others sold adapters.
- Resources should go to **whatever pays most**, a shortfall or an opportunity.

### Be agile enough not to need long forecasts
*Source: Flow*

- In fog, a ship must be able to stop within half the visible distance. A supertanker must crawl; a speedboat needn't.
- To turn quickly: small mass, large force. So smaller programs, with enough spare resources to redirect them.
- The B-1 bomber was designed for high altitude. When missiles made that unsafe, nobody could stop it, so it was reassigned to fly 50 feet above the ground.

### Practical advantages of iterating
*Source: Modern*

- It narrows the focus and leads you to think in **small batches**. That in turn pushes you toward modularity and separation of concerns, and a virtuous circle begins.
- Early agile thinking said: progress is hard to measure, but finished features are not, so make the features small.
- This raises a hard question: what does **finished** mean? In continuous delivery every small change is releasable, so the only sensible meaning is "delivers value to a user".
- Guessing the full set of features that make up "value" assumes you knew them all at the start.
- The subtler benefit, often missed: you can iterate on the **product**, steering by what users actually do.
- Each small, production-ready step answers concrete questions. Does the design work? Do users like it? Is it fast enough? Is the code pleasant to work in?

### From sprints down to minutes
*Source: Modern*

- **Work in smaller batches.** Smaller steps test ideas more often, need their assumptions to hold for less time, and lose less when they fail.
- Sprints are only the coarse version. **Continuous integration** iterates several times a day. **TDD** iterates every few minutes:
  - *Red:* write a test and watch it fail.
  - *Green:* write just enough code to pass.
  - *Refactor:* improve the design, rerunning the test after each tiny change.
- Farley introduces almost every class, variable and parameter through tiny refactoring steps. His code is working nearly all the time, so he can change direction at any point.

![Predict the failure message, watch the test fail, write just enough code, then refactor in tiny steps. The loop repeats every few minutes.](./images/red-green.png)

### Give teams permission to learn
*Source: Accelerate*

- Agile has won the argument in name. Much of it is imitation: months of budgeting first, large infrequent releases, and customer feedback as an afterthought.
- Four product capabilities, taken together, predicted better delivery, better organizational results, a better culture and less burnout:
    - **small batches**, under a week each;
    - **a visible flow of work** from business to customer;
    - **customer feedback** sought regularly *and used*;
    - **team experimentation**, meaning authority to write and change specifications without asking.
- Many "agile" teams still build what another department specified. If they learn something and may not change course, the learning is wasted.
- It isn't freedom to do anything. The other three capabilities keep it honest.
- The relationship ran both ways. One year product practices predicted delivery, and the next year delivery predicted product practices. When releasing is cheap, experiments become possible.
- Applied example (not from the book): give a team a goal ("cut abandoned checkouts by 10 percent"), a spending limit and a fortnightly review. Leave the feature list to them.

### The short version

- You don't need the map if you can always tell warmer from colder.
- The best time for a big decision is often late, so make late decisions cheap.
- Following a plan after the facts have changed isn't discipline.
- Feedback you may not act on is decoration.

### Recall questions

- What must exist before iteration can work at all?
- Why do careful long-range forecasts get worse with effort?
- What are the four product capabilities, and which one do most "agile" teams lack?

### Try this

- Cut your next ticket until the first piece could ship today, even behind a flag.
- Write down the "warmer or colder" signal for your project in one sentence. If you can't, that's the first task.

## Fast Feedback

> How do we find out, quickly and honestly, whether we are right?

### Balance the broom
*Both core books*

- *Modern* imagines two ways to stand a broom on end.
    - **Plan it:** compute the centre of gravity and place it perfectly. The slightest draught and it falls.
    - **Steer it:** stand it on your hand and move your hand as it tips. This looks careless and is far more stable. Rockets balance on their thrust this way.
- What matters is the **speed and quality** of the correction. Slow sensing means large corrections, and then a fall.
- *Flow* shows the slow version from life. At 18, Reinertsen steered an aircraft carrier. New helmsmen zigzag, because the ship answers so late that they keep overcorrecting. **Delay in a loop doesn't just weaken it. It causes the swings.**
- The second approach still has a plan. It plans the **outcome** and leaves the mechanism open.
- Applied example (not from the book): a yearly performance review is a slow hand under the broom. A short weekly conversation lets both sides make tiny corrections.

### Feedback changes the payoff
*Source: Flow*

- In a factory, profit peaks at the target, so feedback brings you back to it.
- In development, payoffs are lopsided and goals move. Fast feedback **changes the shape of the payoff**: it cuts losses by ending bad paths early and increases gains by moving resources to good ones.
- Control engineering adds two ideas that managers forget: **response time and stability**.

### Fail fast, in the cheapest place
*Source: Modern*

- Look for each defect in the cheapest place it can be found, in this order:
  - the editor and the type system, as you type;
  - the tests near your current work, in seconds;
  - the full set of unit and commit tests, after committing;
  - acceptance, performance and security tests, which are slower and give wider confidence.
- Others call this "shift left". Farley prefers the plainer **"fail fast"**.
- Applied example (not from the book): making an order's status a closed set of types instead of a string moves a class of errors from acceptance testing to the editor.

![Checks in order of cost: the editor and types as you type, nearby tests in seconds, commit tests in minutes, acceptance and other slow tests within an hour, production in hours to weeks.](./images/fail-fast.png)

### Feedback in coding
*Source: Modern*

- Write a test. Run it to see it fail. **The way it fails tells you whether the test is right.** If it passes before any code exists, the test is wrong.
- Then change the code in tiny steps, with refactoring tools helping, and rerun the test each time.
- These loops last seconds, some of them milliseconds. Closeness in time is the value: you still remember what you just did.

### Feedback in design: tests as a sensor
*Source: Modern*

- Five marks of good code: **modularity, separation of concerns, high cohesion, information hiding, appropriate coupling**. They are also the tools for managing complexity, and that is no coincidence.
- Without TDD, getting them into the code depends on the developer's skill and commitment alone.
- Writing the test first means you design the interface as its first user. You would have to be odd to make your own life hard, so you make the results easy to reach.
- Testable code turns out to have the same five marks. **A test that is hard to write is telling you something about the design.**
- TDD does not make weak developers great. It makes everyone somewhat better. `[D]`
- Applied example (not from the book): a test needs eleven mocks before it can call one method. The usual reaction is to reach for a better mocking library. Farley's reading is that the class has eleven collaborators, and that is the thing to fix.

### Why testing moved to the front
*Source: Modern*

- Testing used to come last, or get squeezed out. Errors surfaced after the team had moved on, so the loop was useless.
- Extreme Programming cut the loop to seconds, and testing began to *drive* design.
- Software is fragile: a misplaced comma can be a disaster. It is also huge: a passenger plane has about 4 million parts, a modern Volvo truck about 80 million lines of code.
- TDD was not new when Beck described it; Perlis had suggested something close in 1968.

### Feedback in architecture
*Source: Modern*

- Keeping software always ready to release demands frequent, high-quality feedback, and that shapes the architecture. **Testability and deployability become architectural qualities.**
- Farley advises aiming for something releasable at least once an hour. Even with unlimited hardware the floor is *deployment time plus the slowest single test*. If either takes over an hour, money cannot buy the target.
- There are two workable routes:
  - a **monolith**, optimized for fast testing and deployment;
  - **independently deployable units**, which is the idea behind microservices. Their independence means you give up testing them together.
- Either way, taking feedback seriously leads to more modular and better abstracted systems.

### Feedback in product design
*Source: Modern*

- Nobody pays us for well-tested code as such. We are paid to create value, and we cannot know an idea is good until users respond.
- Closing the loop from product idea to user reaction is the real point of continuous delivery. The technical benefits are secondary.
- Telemetry on which features are used, and how, turns a "business plus IT" into a digital business. Sometimes that information is worth more than the service itself.
- *Note:* Farley says such data can reveal wants that customers themselves are unaware of. He doesn't stop to discuss consent or privacy, and a reader should.

### Feedback in organization and culture
*Source: Modern*

- We usually measure what is easy (lines of code, developer days, coverage) or simply guess. None of these tracks success.
- **First approach: disciplined subjectivity.** State where you are, state where you want to be, take one step, decide in advance how you will know whether you are closer, check, repeat. This is Mike Rother's *Toyota Kata*, and it underlies Lean thinking.
- **Second approach: stability and throughput**, from *Measure the System*. They can evaluate nearly any change, from new technology to new seating.

### Faster feedback needs less inventory
*Source: Flow*

- A network needs buffers only large enough for the variation that builds up during one round trip. Oversized buffers lengthen the trip and make things worse.
- So a virtuous circle: faster feedback, less WIP, shorter delays, faster feedback.

### Faster feedback teaches better
*Source: Flow*

- When cause and effect are close together, less noise gets in between.
- Team New Zealand won the America's Cup by building **two nearly identical boats** and racing one against the other. Their better-funded American rivals had one boat, computer models and NASA wind tunnels, and could never compare under equal conditions.
- They *invested* in a better way to learn.

### Smaller steps need less noise
*Source: Flow*

- Halve the batch and the signal halves, while the noise falls only by the square root of two. At some point you can't tell one from the other.
- Two heads in a row prove nothing; ten do.
- So reduce the noise. Team New Zealand also chose a course with steady winds.
- Applied example (not from the book): releasing daily and judging each release by weekly revenue won't work. Use controlled experiments, or a measure closer to the change.

### Put fast loops inside slow ones
*Source: Flow*

- A sailor meets a gust by shifting weight, and a rising storm by changing sails.
- Daily: move people to the growing queue. Yearly: ask whether you have trained enough flexible people. The fast loop filters noise so that the slow one sees trends.
- Keep the fast loops **local**. They answer sooner and disturb less of the system.

### Decide what gives way before the pressure rises
*Source: Flow*

- A boiler valve opens at a set pressure and closes at another. A project needs the same: *what* gives way, *when*, *who* decides and *how much*.
- If the valve is features, drop enough at once to get back to the **middle** of the range. A balloon crossing a mountain should drop ballast early. Cutting a little at a time wastes the work already done on what you cut.

### Stay inside the controllable range
*Source: Flow*

- When the test queue gets very long, engineers order extra tests to avoid queueing again, which makes it longer. Past some point it feeds itself.

### Send warnings forward
*Source: Flow*

- Tell the next step that a rush is coming, so it can clear its queue first. Fast-food kitchens cook ahead of the lunch hour.
- Send the *vital few* facts early: of 100 parts, ten may be hard to make, and of those only a few dimensions matter.

### Sit together
*Source: Flow*

- Colocation is the simplest way to get fast feedback. People raise things at once instead of saving them for a meeting.
- They also learn about each other's lives. We tend to judge strangers' behaviour harshly, so this matters.
- Reinertsen has asked thousands of people who had marketing, engineering and manufacturing within 50 feet whether they would do it again when speed mattered. **One** said no: the others knew too much about what he was doing.
- *Note:* this matters most *inside* a team. Between teams, *Accelerate* found the opposite goal useful: arrange the architecture so that they don't need to talk about every detail. Remote teams can recover part of the benefit with calls and shared screens, if people answer quickly.

### Feedback changes how people behave
*Source: Flow*

- If a light comes on at once, you feel you turned it on. After five seconds, you don't. People who see results steer more, and people who don't behave like passengers.
- **Long queues kill urgency.** Why hurry to join a long line?
- **A small gap motivates, and a huge one makes people give up.** An engineer with three projects, one far behind, will probably give the late one *less* time. One late project looks like the project's fault, and three look like his. So prevent large deviations.

### The short version

- Fast, small corrections beat slow, clever plans.
- Every loop has two qualities, speed and truthfulness. A fast, misleading signal is no use.
- A test that's hard to write is a message from the design.
- Put each check where the mistake is cheapest.
- Feedback pays twice: it ends bad paths early and feeds the good ones.

### Recall questions

- Why does the new helmsman zigzag, and what's the equivalent in a project?
- Which five properties does testable code share with good code?
- What sets the lower limit on feedback time when hardware is free?
- What did Team New Zealand invest in, and why did it work?

### Try this

- List your feedback loops with their delay: editor, unit tests, pipeline, review, production. Shorten the slowest one that people act on.
- Write one relief valve for your project: what goes, at what trigger, who decides, and how much.

## Evidence Over Opinion

> How do we stop fooling ourselves, and how do we make learning deliberate?

### Four small steps of science
*Source: Modern*

- Development is exploration, so success depends on learning well. Science is humanity's best method of learning, so borrow its method.
- This does not mean lab-grade precision. It means using a few basic habits informally:
  - **Characterize** — observe where things stand now.
  - **Hypothesize** — form a theory that might explain it.
  - **Predict** — say what should happen if the theory is right.
  - **Experiment** — test the prediction.
- Two attitudes do most of the work. **Controlling the variables** pushes you toward deterministic systems. **Trying to falsify your own ideas** gets rid of bad ones sooner.
- Applied example (not from the book): a page is slow. *Characterize:* the slowest one percent of requests take 4 seconds. *Hypothesize:* one query runs once per row. *Predict:* the query count will grow with the page size. *Experiment:* load pages of 10 and 100 rows and count queries. You have an answer before touching any code.

### Production will surprise you
*Source: Modern*

- A running system is its developers' **best guess so far**. Releasing it is a chance to learn.
- It doesn't matter who proposed an idea or how much work went into it. If it's bad, it's bad.
- At Microsoft only about **a third of tested ideas improved the metric they were meant to improve**. `[V]`

### "I know that bug!"
*Source: Modern*

- *Setting:* Farley's team at a London financial exchange was about to release when a serious bug appeared, which was rare for them.
- *First clue:* that morning Darren had reported a blocked thread in the third-party messaging code. He could reproduce it on only one workstation.
- *Second clue:* in the afternoon, acceptance tests began failing. One service was using a lot of CPU, and its messaging code looked stuck.
- *The leap:* it must be the new messaging version. They warned everyone and began planning to remove it.
- *The pause:* someone noticed this made no sense. That code had run for **more than a week**, and this failure had appeared three times in a few hours. Also, Darren's thread had stopped in a different place.
- *Starting again:* they listed what they knew, read the logs, and found an exception pointing to brand-new code. It was a threading bug unrelated to messaging. The "stuck" threads were simply waiting, as they should.
- *Cost:* five minutes to fix, once they stopped to think.
- The lesson is uncomfortable. They had excellent tooling and still **built guesses on top of guesses**. Being empirical takes discipline, not merely data.
- Applied example (not from the book): begin an incident channel with two lists, *Known* and *Assumed*. Nothing moves from the second to the first without a link to evidence.

### Built to fool ourselves
*Source: Modern*

- What we see is largely constructed by the brain from small samples. Farley cites this to show how convincing a guess can feel.
- Jumping to conclusions kept our ancestors alive. It is a poor way to debug.
- Feynman's first principle is that you must not fool yourself, and that you are the easiest person to fool.
- Science is a **problem-solving technique**, not a subject: build a model, check that everything known fits it, then try to break it. Deutsch calls the surviving models good explanations.

### Test the assumption under the solution
*Source: Modern*

- While building the exchange, the team developed **mechanical sympathy**: designing code from an understanding of the hardware beneath it.
- They found that once the obvious mistakes were gone, **cache misses** dominated performance, and that concurrency was a common cause.
- (The most common obvious mistake is choosing the wrong data structure. A plain array can beat a hash table for small collections.)
- The accepted wisdom said: processors are no longer getting faster, so designs must go parallel. An academic language was built to parallelize code automatically, and demonstrated by splitting a book into words.
- Mike Barker tested the premise on *Alice in Wonderland*:

| Approach | Lines of code | Books per second |
|---|---|---|
| Parallel algorithm in Scala | 61 | 400 |
| Plain single-threaded Java | 33 | 1,600 |

- The simple version was four times faster with about half the code. The researchers had never tested their starting assumption.

### Myth against measurement: counting to 500 million
*Source: Modern*

- Clock speeds stopped rising around 2005 because of heat. The obvious guess is that more threads must be the answer. A small experiment incremented one number 500 million times:

| Method | Time (ms) |
|---|---|
| One thread | 300 |
| One thread with a lock | 10,000 |
| Two threads with a lock | 224,000 |
| One thread with compare-and-swap (CAS) | 5,700 |
| Two threads with CAS | 30,000 |

- Two threads with a lock took about **746 times** as long as one plain thread. Even the efficient low-level technique with two threads took 100 times as long.
- The conclusion: keep work on one thread, unless the results never need to be joined again.
- Amdahl's law had already said that work which must be coordinated limits the gain from parallelism.
- *Note:* this is a worst case, since every step fights over a single value. Work that divides cleanly, such as serving separate requests or summing separate blocks and combining once, does benefit. The deeper lesson is to measure *your* case.

### Experimental but not empirical
*Source: Modern*

- The researchers did run experiments. But their model assumed a machine on which coordination is cheap, and no such machine exists.
- So **empiricism is the check on the experiment itself**.
- The best place to begin is to assume that what you believe is probably wrong, and look for how.
- Applied example (not from the book): an AI model scoring 95 percent on a benchmark is an experimental result. Whether it helps your support staff with their real, messy tickets is the empirical question.
- Applied example (not from the book): a rental property that "works" in a spreadsheet at 100 percent occupancy is an experiment in an imaginary world. Put in actual vacancy, repairs and financing costs.

### Decide by evidence, not authority
*Source: Modern*

- Feynman defined science as the belief in the ignorance of experts, and advised forgetting who said a thing and asking whether it is reasonable.
- Our field is full of religious wars: languages, editors, functional versus object-oriented. Farley cheerfully admits he takes part.
- He doesn't want a controlled study for every choice. He wants us to try things and look. If you claim Clojure beats C#, run a small trial and compare stability and throughput. If someone dislikes the result, they can **design a better experiment**.

### The four parts of being experimental
*Source: Modern*

- **Feedback** — decide how results will get back to the people thinking about the problem.
- **Hypothesis** — have a definite idea to test, not a random collection of data.
- **Measurement** — know beforehand what success and failure would look like.
- **Control of variables** — remove other influences so the signal is clear.

### The nine-and-a-half-hour build
*Source: Modern*

- A company making complex trading software had a C++ build with tests that took **nine and a half hours**, so it ran overnight.
- In three years, all the tests had passed **three times**. Each morning the team released whichever modules had passed, which failed when a passing module depended on a failing one.
- After much experimentation, a fast commit stage took **12 minutes** and the remaining tests **40 minutes**. Nothing else was changed.
- In the first two weeks, two builds passed completely. After that, at least one passed **every day**.
- Speed alone gave the teams what they needed to fix the instability themselves.
- The improvement was itself run as a series of experiments: better measurements, version-controlled infrastructure, side-by-side trials of tools. Several ideas failed, and learning that early saved effort.

### Hypothesis: respectable guesswork
*Source: Modern*

- Farley withdraws the phrase "eliminating guesswork". **Science starts with a guess** and gives it a better name.
- The difference is that others stop at the guess. Science goes on to predict and check, and if the experiment disagrees, the guess is wrong.
- You can check against production, or in a controlled setting such as an automated test.

### Controlling the variables
*Source: Modern*

- The subtitle of *Continuous Delivery*, which Farley wrote with Jez Humble, amounts to this advice: control the variables and releases become reliable.
  - *Version control* fixes exactly what is being released.
  - *Automated tests* fix what we know about its behaviour.
  - *Deployment automation and infrastructure as code* fix the environment.
- When "are we building it right?" is under control, you can see "are we building the right thing?" much more clearly.

### Automated tests as experiments
*Source: Modern*

- Software has the best laboratory of any field: a computer. We can run millions of experiments a second.
- Even compiling is one: "I predict this will compile without warnings."
- A test written *after* the code has a weak hypothesis ("it probably works"). A test written *before* it makes a real prediction: **given this context, when this happens, expect this result**.
- Behaviour-level specifications (ATDD or BDD) guide the outer loop, and unit tests the inner one.
- Farley cites studies showing large reductions in defects, and says high performers spend 44 percent more time on useful work (*Accelerate* prints 49 against 38 percent, which is about 29 percent more). `[P]` *Note:* the footnote gives a range of "40 percent to well over 250 percent". `[E]` Defects cannot fall by more than 100 percent, so some of those figures must measure something else. A well-known study of four industrial teams found 40 to 90 percent fewer pre-release defects, with 15 to 35 percent more initial development time.

### A body of tests as a body of knowledge
*Source: Modern*

- To judge a new idea in physics you need to know the existing facts, state the idea clearly enough to reproduce, and test it.
- Software can do this in minutes. Think of your system as living in **a small universe you control**. The complete set of tests is the recorded knowledge about it.
- A new test proposes new knowledge. If older tests fail, your new idea contradicts what was known.
- Farley admits this is an ideal, though he has come close. Even 80 percent of the way would show within minutes whether an idea is consistent with the whole system.
- *Note:* passing tests show that the system agrees with what we *wrote down*. If the specification is wrong, the whole universe can be consistent and useless. That is why the tests need checking against reality too.
- Applied example (not from the book): when an AI agent proposes a change, this body of tests is the referee. The more code is generated, the more valuable the recorded knowledge becomes.

### The same ideas applied to machine learning
*Source: Modern*

- A real discipline should be useful in fields its author doesn't know. Farley tries it on machine learning, and admits his ignorance.
- The typical flow: collect and prepare data, choose an algorithm and a fitness function, train until accurate enough, deploy, monitor, retrain.
- What his model suggests:
  - *Learning:* people as well as machines are learning here, so shorten each cycle and make its feedback clear.
  - *Control:* put scripts **and training data** under version control. He is told data scientists often get lost and can't reproduce results.
  - *Experiment:* treat release as an experiment. Predict what sensible answers look like and set **error bounds**. A system meant to sell books has gone wrong if its answers drift toward taking over the world.
  - *Modularity:* choose training data that focuses on the right aspects of the problem.
  - *Separation of concerns:* a model that ties income to ethnicity or gender reflects **concerns badly separated in the data**, as well as something sad about society.
- An expert asked him how one could possibly know the right result in production. That the question arose at all, he thinks, shows the approach raising useful questions.
- He doesn't claim answers. **A good approach guides you to better questions.**
- *Note:* the field has largely moved this way since, with experiment tracking, data versioning, evaluation suites and production monitoring. On bias, "separation of concerns" is a helpful angle but not a full account; removing a sensitive field doesn't remove its proxies.

### An experiment can take seconds
*Source: Modern*

- An experiment can be tiny. Before running a new test, Farley **predicts the exact error message**:
  - *characterize* — here is the behaviour I want, written as a test;
  - *hypothesize* — this test should fail;
  - *predict* — with this specific message;
  - *experiment* — run it.
- It takes seconds, and he says it noticeably improved his work.

### The short version

- Evidence isn't the same as a story built out of evidence.
- A guess becomes useful at the moment you say how it could be wrong.
- Speeding up feedback can fix problems you never addressed directly.
- Tests hold the knowledge of the system, and new tests extend it.

### Recall questions

- Which facts contradicted the messaging theory, and why were they ignored?
- How can someone be experimental without being empirical?
- What happened when the nine-and-a-half-hour build became fast, and why?
- Why is a test written after the code a weaker experiment?

### Try this

- For the next bug, write four lines before touching the code: what I see, what I think, what I predict, how I'll check.
- For one week, say the expected failure message aloud before running each new test. Note how often you're wrong.
- At home, a two-week trial with one change, one measure and an end date settles more than a debate.

## Make Uncertainty Pay

> Is variation waste to be removed, or raw material? The answer depends on how outcomes turn into money.

### The mistake behind "do it right the first time"
*Source: Flow*

- Variation sometimes causes bad results, so people conclude it always does, and that removing it always helps. Zero defects, process maturity and Six Sigma all lean on this.
- In a factory it's true. Making the same thing a million times creates value each time.
- In development, making the same design twice creates **nothing**. You must change something, and change brings uncertainty.
- The converse is a warning: you can easily add variation without adding value.

### Variation can create value
*Source: Flow*

- Three options, each costing $15,000:

| Path | Chance of success | Savings if it works | Expected gain |
|---|---|---|---|
| A | 50% | $100,000 | $35,000 |
| B | 90% | $20,000 | $3,000 |
| C | 100% | $16,000 | $1,000 |

- C has no uncertainty at all and is the worst choice. Looking only at probability misses half the decision; the other half is the **payoff**.

### Lopsided payoffs make variation valuable
*Source: Flow*

- Path A gains $85,000 or loses $15,000. That is an **asymmetric payoff**.
- Financial options work the same way. You have the right, not the duty, to buy a share. You can lose only what you paid, and gain without limit. That's why **options are worth more when prices are more volatile**, the insight of the Black–Scholes model.
- A drug company should prefer the strange new molecule to the well-known one. A trial costs $10,000; a success may bring $1 billion.
- Applied example (not from the book): run odd ideas as cheap experiments behind a flag. The loss is a few days. An occasional large win pays for the rest.

### Most ideas fail, and that can be fine
*Both core books*

- *Modern* reports that about two thirds of ideas tested by the best software companies produce no value or make things worse.
- *Flow* explains why that isn't automatically bad. When a success pays far more than a failure costs, **you should fail often**.
- **The newsboy** earns 50 cents for each paper sold and loses 25 for each one left over. To earn most, he should run out only a third of the time. If he earned $1 and lost 1 cent, he should have papers left over 99 percent of the time.
- The condition is that failures are **cheap**. A high failure rate with expensive failures is just expensive. That's the case for small experiments, flags and quick rollback.

### Neither minimize nor maximize variation
*Source: Flow*

- Development differs from a stock option. Extra performance beyond what wins the customer earns little, so the gain is **capped**. Money and time poured into a struggling project are **not** capped.
- So there's a best amount of variation. Stop adding when the bad side grows faster than the good side.
- A risky feature with little customer value adds only downside.

### Tests teach most when they fail half the time
*Source: Flow*

- Information theory (R. L. Hartley, 1928) says a surprising event carries more information than an expected one. For a pass-or-fail test, learning peaks at **50 percent failure**. Binary search uses the same idea.
- Too few failures? Test at a higher level of integration. Too many? Go lower.
- Companies record successes and hide failures, so they repeat them. A repeated failure teaches nothing. **Only new failures are useful.**
- Two kinds of test must be kept apart: **exploratory** tests, which should surprise you, and **validation** tests, which should pass.
- Information also has to matter. Knowing which envelope holds $100 is worth more than knowing which holds a penny.
- Applied example (not from the book): a regression suite is validation, and should be green. An A/B programme in which 95 percent of the experiments win is testing things you already knew.

### Pool variation
*Source: Flow*

- Combine independent uncertain things and their relative noise falls. Two equal sources together have 71 percent of the relative variation of one.
- Nine projects with one manufacturing engineer each will see queues and idleness at the same time. Nine engineers serving all nine cut the relative variation by about **three**.
- Many rough estimates add up to a good total, because errors cancel. The reverse is a warning: **never schedule at the level of tiny tasks**. Group them.
- It's also why investors diversify.
- *Note:* the word *independent* carries the weight. Projects that all peak before the same trade show don't cancel out, and neither do shares that all fall in the same crisis.

### Many small experiments beat one large one
*Source: Flow*

- Stake everything on one coin flip and you're ruined half the time. Split it into four bets and ruin needs four losses in a row: **6.25 percent**.
- So bring out ten innovations over several releases rather than in one blockbuster.

### Forecast over shorter periods
*Source: Flow*

- As a submarine officer, Reinertsen searched for other submarines. The area to search grew with the *square* of the time since the last sighting. Markets can move in many more directions.
- Forecasting two years ahead isn't twice as hard as one; it can be ten times harder. `[D]`
- Companies respond with more careful forecasts and more approvals. That takes longer, pushes the horizon out, and makes the forecast *worse*.
- Smaller scope means faster delivery, a nearer horizon, less risk and fewer approvals. The benefits feed on each other.

### Repetition reduces variation
*Source: Flow*

- Do something once a year and nobody improves it. Do it daily and it gets automated.
- Software teams that build and test every day soon have a smooth routine.

### Reuse reduces variation
*Source: Flow*

- Reused work has known duration and frees capacity, which shortens queues.
- It must still pay. Reusing the vacuum-tube design when transistors arrive would be a mistake.

### Lean against the wind
*Source: Flow*

- In gusty wind a sailboat's crew lean out over the side. The wind is still random, but their movement cancels part of it, so they can carry more sail.
- Do likewise: when the testing queue grows, shift cross-trained people to it. Capacity then moves *with* demand. Statisticians call this **negative covariance**.

### Buffers buy certainty with time
*Source: Flow*

- A project has an even chance of finishing by month 12, and 90 percent by month 15. Promise month 15 and you have added three months.
- The expected delay avoided is always **less than the buffer added**. Reinertsen puts it neatly: a buffer converts uncertain earliness into certain lateness.
- If time is expensive, protect the schedule with something else.
- *Note:* the argument is about total time. If a customer will plan around your date and a miss would hurt them badly, a promise you can keep may be worth the buffer. Price it.

### Reduce the consequences instead
*Source: Flow*

- Often it is easier to **change the payoff** than the odds.
  - *Limit the losses:* drop a feature that proves too hard. Stop a bad path early.
  - *Extend the gains:* if something goes well, do more of it.
- Even lean does this. Toyota's looms stopped when a thread broke, and any worker can stop the line. That doesn't prevent the defect; it stops defective work from piling up.
- Fast test results help twice. A programmer who learns of a wrong assumption within 24 hours makes it less often *and* has less code to repair.

### Stay in the safe range
*Source: Flow*

- A sailboat rights itself when it leans, up to an angle. Past that it capsizes.
- Projects are similar: short delays can be made up with extra effort, long ones do disproportionate damage.
- Have circuit breakers that stop work before that point.

### Swap expensive variation for cheap
*Source: Flow*

- Pay for express delivery so that a part doesn't hold up the project. You accept variation in *expense* to avoid it in *schedule*.
- Accept a poor manufacturing yield in the first 30 days rather than a late launch.
- You need the prices to know which is which.

### Iterate faster rather than more perfectly
*Source: Flow*

- Defects left after several passes equal the per-pass rate raised to the *number* of passes. Exponents beat bases.
- Two passes that each miss 2 percent leave 0.04 percent. One pass that misses 1 percent leaves **25 times more**.
- Speed is usually cheaper to improve too, since most of the time is waiting.
- *Note:* this assumes that each pass is independent. A second look by the same person using the same method misses the same things. Change the reviewer, the test type or the tool. This matters a great deal when an AI reviews code that it wrote.

### Let work wait where waiting is cheapest
*Source: Flow*

- When an airport is congested, planes could circle, slow down in flight, or wait on the ground. Waiting before take-off is safest and cheapest.
- Keep new projects in a **ready queue** rather than starting them. Market research done now for a project that crawls for two years will be two years old.
- The same goes for bugs. Work on a few at a time, and many old ones will become irrelevant before you spend anything on them.
- Exceptions: an early start that secures a patent date, or a small early step that tells you whether to continue.

### The short version

- Ask what variation costs, not how much there is.
- Cap your losses and leave your gains open, and uncertainty becomes useful.
- Certainty bought with time is usually overpriced.
- Small, frequent and independent beats large, rare and all-or-nothing.

### Recall questions

- Why is the certain path the worst of the three investments?
- When should a test fail half the time, and when never?
- Why is a schedule buffer usually a bad bargain?
- What must be true before a high failure rate is good economics?

### Try this

- For your riskiest current item, write down the most you'll lose, the signal to stop, and what you'd do if it went better than expected.
- Divide your tests into "should surprise us" and "should never surprise us".

# Keep it changeable

Small steps are impossible in tangled code. These chapters are mainly *Modern*. The five ideas overlap on purpose: each is another way of asking whether one part can change alone.

## Modularity and Testability

> How do we divide a system so that we can think about one part at a time?

### What modularity is for
*Source: Modern*

- **Modularity** is the degree to which parts can be separated and recombined.
- Modern systems are larger than any one head. We need pieces we can focus on while ignoring the rest. The idea is **fractal**: it applies to systems, services, classes and functions alike.
- Operating systems have become far more modular. Early programs had to talk to each printer directly. Yet much application code still isn't modular at all.
- Farley's complaint is not that people do modularity badly but that they **don't attempt it**. Code is written like a recipe, one long list of steps.

### An axe, an aircraft and Apollo
*Source: Modern*

- A stone-age axe was modular: break the handle, keep the head.
- Aircraft designers divided their work into **engine** and **airframe**. They tried new engines in proven airframes and new airframes with proven engines, changing one variable at a time.
- Apollo's plan to rendezvous in lunar orbit split the craft into specialized modules:
  - *Service Module* — carried everything to the Moon and back;
  - *Command Module* — living quarters and return to the Earth's surface;
  - *Descent Module* — from lunar orbit to the Moon;
  - *Ascent Module* — back up to lunar orbit.
- What this bought: each part solved one problem with fewer compromises, was lighter, and could be built by a different company. The condition was **agreement on the interfaces**.
- Component-based designs such as microservices follow the same philosophy, but are not the only way to get it. What counts is taking the **boundaries** seriously, since that is where coupling lives.

### Hallmarks of a modular system
*Source: Modern*

- Parts small enough to understand alone, and usable in more than one context.
- A real **inside and outside**, with control over what is visible.
- An interface that manages all communication with the outside.

### Why good design is undervalued
*Source: Modern*

- We argue about languages, frameworks and editors, though none matters as much as modularity or separation of concerns.
- In a TDD class, a student once asked Farley why it mattered whether code was simple. He was shocked, and thinks his answer did not persuade.
- The answer in the book: complex code costs more to own, is hard to change, and hides mistakes. If it's hard to change, **you have one chance to get it right**, the first time. Simple code lets you be wrong and recover.
- Great programmers write well in languages they have just met. Their skill is not in the syntax.
- *Note:* this was written before coding assistants became common, and it has aged well. Syntax is now cheaper still, while judging whether a boundary is in the right place is not.

### Guard rails in the pipeline
*Source: Modern*

- At the start of a project Farley adds a check that rejects any commit with a method over 20 to 30 lines, or more than five or six parameters.
- The exact values are arbitrary. The point is to keep the team honest under pressure, because **bad code never saves time**.
- Applied example (not from the book): tools such as ArchUnit or dependency-cruiser extend this to architecture, for example "nothing in the domain package may import the database library".

### Testability is the early signal
*Source: Modern*

- Usually we learn that a design is bad months later, when we try to change it. Tests written first tell us now.
- Farley began TDD in 1999 after reading *Extreme Programming Explained*. His team did it wrong and still gained. He now thinks **"test" was an unfortunate word** for the practice, since its main value is in design.
- It is a **talent amplifier**, not a substitute for talent. An engineering approach has to offer more than telling people to try harder.

### Testing a wing instead of an aeroplane
*Source: Modern*

- To compare two wing shapes you *could* build two aeroplanes and fly them. But the wind, the fuel, the temperature and even the pilot's breakfast would vary.
- Better: put them in a wind tunnel. Better still: leave out the engine and test only wings. Best: test small precise models of the wing section.
- Each step gives **more control and more precision**, because the module is smaller than the whole.
- The picture is partial, as Farley says, but it reveals things that whole-aeroplane tests can't.

### Three systems in a row
*Source: Modern*

- Your system, B, receives data from A and sends results to C. Many organizations conclude that everything must be tested together.
- That loses control. While the real A is sending well-formed messages, you can't see what B does with malformed ones. While the real C is working, you can't see what B does when the connection breaks.
- When a joint test fails, is it B, or A, or C, or the wrong version of one of them? When it passes, was the test too simple to find anything?
- End-to-end tests are fine as a **small supplement**, not as the main strategy.
- Applied example (not from the book): test B against a fake A that can send garbage and a fake C that can time out. Use contract tests to check that the fakes still match the real systems.

![System B tested between a fake A that can send garbage and a fake C that can time out. Contract tests check that the fakes still match the real systems.](./images/fakes.png)

### Points of measurement
*Source: Modern*

- Farley imagines **calipers** attached to the system under test: places where you can put data in, trigger behaviour and read results.
- Results must be **deterministic**: same version, same result, every time, whatever else is happening. If they aren't, what do they mean?
- Making this possible changes the design of the software, and *that* is where most of the value lies.
- The exchange was so deterministic that production inputs could be recorded and replayed to reach exactly the same state. This was never a goal. It fell out of designing for testability.

### Complexity and determinism
*Source: Modern*

- The larger the thing you measure, the less precise the measurement. An isolated component can be timed to microseconds or even nanoseconds. A whole system has other jobs, networks and operating-system housekeeping in the way.
- The root cause of non-determinism is **concurrency**. Without it, the same bytes and instructions give the same result.
- A useful design rule follows: keep concurrency *between* modules, and feed each module its inputs in sequence.

### The car you can't test
*Source: Modern*

- If we must test, make the software **easy to test**. It is hard to imagine testable code that isn't also modular, cohesive, well separated and well abstracted.
- **The car.** A `Car` class creates its own petrol engine and has a `start` method. Try to write a test: you start the car, and then there is *nothing you can check*. The engine is hidden inside.
- Making the engine public, or adding a back door for tests, are both bad answers.
- **The better car** is given its engine from outside. A test supplies a fake engine that records whether it was started.
- One small change, made only for the sake of testing, brought much more: the car no longer cares what kind of engine it has or how to build one. Petrol, electric or jet will do. **Testability produced flexibility.**
- If you're weak at coding, this makes you better than you'd otherwise be. If you're strong, stronger.

### The car in code
*Original code*

```python
class Car:
    """Builds its own engine, so a test has nothing to look at."""
    def __init__(self):
        self._engine = PetrolEngine()

    def start(self):
        self._engine.ignite()

class BetterCar:
    """Is given an engine, so a test can supply a fake one."""
    def __init__(self, engine):
        self._engine = engine

    def start(self):
        self._engine.start()

class FakeEngine:
    def __init__(self):
        self.started = False

    def start(self):
        self.started = True

def test_starting_the_car_starts_the_engine():
    engine = FakeEngine()
    BetterCar(engine).start()
    assert engine.started
```

- The method name changed as well, from `ignite` to `start`. An electric motor doesn't ignite. Writing the test from the car's point of view removed a detail that belonged to petrol engines.

### Push the edges outward and make them thin
*Source: Modern*

- Testing gets hard where the system touches the world: disks, screens, devices.
- **Push the edges outward and make them thin.** Define an abstraction for the interaction, test your logic against a fake, and write a tiny piece of code that translates to the real device.
- *Example:* code that shows text gets a `Display`. In tests it's a mock; in production a console, or anything else.
- *Example:* before good tools existed, Farley's team wrote its own thin layer over the browser's page model, so that web page logic could be tested without starting a browser.
- For the edges of a system, the effort is nearly always worth it.
- Applied example (not from the book): treat the current time as an edge. Inject a clock, and "what happens at midnight on 29 February?" becomes a one-line test.

### Services and their seams
*Source: Modern*

- No mainstream language has "service" as a concept. In practice a service is code that does something for other code and **hides how**.
- Its boundary is what gives it meaning. Often the code at the boundary looks just like the code on either side, and the same data structures pass straight through with no checking. Such systems tangle quickly.
- REST APIs helped partly by accident: text messages force some translation. But Farley has seen services pass the raw message all the way through.
- **Treat every seam as a place to translate and validate.** Talk between modules should be more guarded than talk within one.

### Three tools for changing code safely
*Source: Modern*

- **Architecture** that is modular and separates concerns, so that a change stays local.
- **Refactoring** in small controlled steps. Farley thinks this skill is undervalued. With version control, you are always a few steps from a safe place.
- **Automated testing**, which gives confidence, and which also improves the design. Each test is a small executable specification: set up the conditions, do the thing, check the result. Keeping tests simple forces the design to be simple.

### Let the design grow
*Source: Modern*

- Many developers find it strange to code before the design is known, and almost unthinkable to grow an *architecture* that way. Farley says both are central to good engineering.
- It takes a certain self-confidence: trust that you will solve problems you cannot yet name.
- **"They always get the requirements wrong"** is a complaint about reality. Nobody knows what to build at the start.
- Richard Feynman praised science as a way of living productively with ignorance. Doubt is a working tool.

### Improving testability day to day
*Source: Modern*

- *Iterate:* one test at a time, with an answer every few minutes.
- *Work incrementally:* small separate pieces, so it is clear what a result means.
- *Experiment:* predict how the test will fail before running it.
- Then use the passing test as a stable platform for improving the design.
- **If the test in front of you is hard to write, the design needs work.**
- The idea is fractal. For functions, concentrate on measurement points. For systems, concentrate on the **scope of evaluation**.

### Fake the outside world, test the whole
*Source: Modern*

- The team treated the whole enterprise system as a black box, with a clear integration point for every outside party, and faked those parties.
- They also tested services alone, and nearly every line was written with TDD.
- This worked only because testability was a design goal **from day one**.

### Modularity at every scale
*Source: Modern*

- Good services with unreadable insides are still a bad system. Carry modularity down to the function.
- **Dependency injection** is the most effective small-scale pressure toward it. Each injected dependency is a point of measurement.
- Critics say this makes the flow of control harder to follow. Farley replies that if the surface must be exposed to test the code, then that *is* the code's real surface; hiding it doesn't remove it.

### The short version

- A module is a promise that you needn't look inside.
- If you can't measure a part alone, it isn't really a part.
- If it's hard to test, change its shape until it isn't.
- Guard the borders, and relax inside them.

### Recall questions

- What does the wing teach about where to test?
- Name two behaviours of system B that can't be tested while A and C are real and working.
- What is the root cause of results that vary from run to run?
- What did making the car testable improve besides testing?

### Try this

- Draw your system and mark where a test can put data in and read results out. The gaps show where design work is due.
- List last month's flaky tests and trace each to concurrency, time, shared state or the network.

## Cohesion and Separation of Concerns

> What belongs together, and what should be kept apart?

### Close and far
*Source: Modern*

- **Cohesion** is the degree to which the things inside a module belong together.
- Farley's favourite design advice comes from Kent Beck: move unrelated things apart, and related things closer.
- Putting unrelated code in one file is not modularity. Cohesion is the slipperiest idea of the five, and it is where skill shows.

### Load, sort, store: a naive reading
*Source: Modern*

- The example reads a file of words, sorts them and writes a new file, all in one method. "They are all needed together, so it's cohesive," someone might say.
- Farley's second version splits it into three named methods called in order. It does exactly the same job.
- It is better, because each part contains only what it needs and the overall flow can be read at a glance.
- It is still not good: file names are fixed, and nothing can be tested without a file system.
- *Note:* for the attentive reader, both versions read only the first 1,024 characters. A small, tidy method makes that kind of bug easier to see.

### Optimize for thinking, not typing
*Source: Modern*

- The better version is longer. That's fine.
- Fewer characters is not simplicity. Remove the spaces from a sentence and it gets shorter and harder to read.
- Code must run, but its **main purpose is to communicate with people**. Never buy brevity with obscurity.
- Readable code is a professional duty of care.

### Context decides what belongs together
*Source: Modern*

- A friend recommended the *Sesame Street* song about which thing is not like the others. It's a joke with a point: the answer depends on what you're comparing.
- **Domain-driven design** helps, because the problem itself suggests what belongs together.

### Domain-driven design in brief
*Source: Modern*

- From Eric Evans: make the code a model of the problem.
- **Ubiquitous language** — one agreed vocabulary for business people and code. If the business says a "limit order" was "matched", the code has `LimitOrder` and `Match`.
- **Bounded context** — a part of the system within which concepts have one meaning. An "order" means something different in ordering and in billing.
- Bounded contexts are loosely coupled in the real world, so they make good module boundaries.
- A pleasant result: a change that is small for the business tends to be **small in the code**.

### One thing at a time
*Source: Modern*

- **Separation of concerns** means dividing a program so that each part addresses one matter. In short: one class, one thing; one method, one thing.
- Modularity and cohesion are *properties* code has. Separation of concerns is a **technique you apply** to get them, and to reduce coupling.
- It works at every level, and functional programmers don't escape it.

### Swapping a database in a morning
*Source: Modern*

- In the exchange, business logic knew nothing about storage, security, scaling, resilience or even that it made remote calls. Other parts looked after those concerns, and they knew nothing about the business.
- One day the team disliked its database vendor's terms. They downloaded an open-source relational database, scripted its deployment, adjusted the code that talked to the database, and committed. A few tests failed, were fixed, and the pipeline passed.
- **It took one morning**, and reached production with the next regular release.
- Without the separation it would have taken months or years, or nobody would have dared to suggest it.

### One cart, three ways
*Source: Modern; code original*

- Farley returns to one small example throughout the book: adding an item to a shopping cart. This is a sketch of his three versions.

```python
# 1. Everything mixed: cart logic, database, SQL and a total
def add_item_v1(cart, item):
    cart.items.append(item)
    db = sqlite3.connect("shop.db")
    db.execute("INSERT INTO cart_items VALUES (?, ?)", (cart.id, item.sku))
    db.commit()
    return sum(i.price for i in cart.items)

# 2. Storage is hidden behind a named idea
def add_item_v2(cart, item, store):
    cart.items.append(item)
    store.save(cart.id, item)
    return cart.total()

# 3. Only the core act, plus an announcement
def add_item_v3(cart, item, listener):
    cart.items.append(item)
    listener.item_added(cart, item)
```

- **Version 1** is poor even at this size. You must know about databases to understand a shopping cart, and its tests need a real one.
- **Version 2** hides *how* storage works, but still knows that storage happens. It keeps to one level of abstraction.
- **Version 3** does the core act and announces it. Farley prefers this one, because **a real shopping cart doesn't need to be saved**. Storage belongs to the computer, not to shopping.
- It's also the least cohesive of the three *if* you think storing and totalling are part of the job. The answer depends on context.
- *Note:* he underplays the cost of events here. When something goes wrong in production, "who listens to this?" can be hard to answer. Version 3 needs good tracing to be as pleasant to operate as it is to read.

### Dependency injection
*Source: Modern*

- **Supply a piece of code with what it needs, rather than letting it create that itself.**
- Create the database connection inside the method and you are tied to that database, by name. Pass in something that can store, and anything will do.
- It is a design technique, not a framework. Farley has seen it used well in shell scripts.
- It marks a clear line between concerns.

### Essential and accidental complexity
*Source: Modern*

- From Brooks's "No Silver Bullet":
  - **Essential** complexity belongs to the problem: calculating a balance, totalling a cart, computing a trajectory. Addressing it is the value we offer.
  - **Accidental** complexity comes from using computers: storage, display, clustering, some aspects of security.
- Accidental doesn't mean unimportant. But a system that handled *only* accidental complexity would be useless.
- **Draw a line between the two.** Logic for driving a car should not know how to draw on a screen.
- Most code Farley sees mixes them.
- The word-sorter shows the way. First, move reading and writing behind an interface. Then rename that interface in the problem's terms: a *source of words* and a *listener for sorted words*. The core becomes "sort these and tell them". Now the words can come from anywhere and go anywhere, and tests need no files.

### Listen for "and": the Battleship game
*Source: Modern*

- Farley was writing the children's game test-first. His `GameSheet` class held the grid and also checked whether a ship could legally be placed.
- The warning was slight: 6 of 11 tests were about placement rules, and there were nine or ten lines of validation in three helper functions.
- He described the class to himself and heard an **"and"**: positions of ships *and* rules of the game.
- He extracted a `Rules` class. Both parts became simpler and could be tested separately, and different rules became possible later, though he **built nothing extra for that**.
- The habit to learn is a **low tolerance for complexity**. He acted at ten lines, not a thousand.
- Applied example (not from the book): a `Subscription` class that tracks dates *and* decides on discounts is hiding a `PricingPolicy`.

### High-performance code is simple code
*Source: Modern*

- A common excuse for ugly code is speed. Farley spent years on extremely fast systems and says the opposite: speed means doing the most work with the fewest instructions, and complexity hides the short path.
- Compilers inline small methods and optimize simple, predictable code well. Many give up when code gets too complex.
- He measured the two versions over 50,000 runs. The difference was at most 300 ms in total, about 6 nanoseconds a call, slightly in favour of the version with *more* methods. He calls it a poor test, since file access swamps everything.
- **Don't guess about performance. Measure.**

### Coupled or cohesive?
*Source: Modern*

- Two definitions Farley uses, from the original C2 wiki:
  - A and B are **coupled** when B must change *only because* A changed.
  - They are **cohesive** when a change to A lets B change so that *both* add new value.
- Both are matters of degree. Coupling is partly the price of cohesion: closely related things are naturally tied together.

### A test shows how much is enough
*Source: Modern*

- A test written first is a small specification. Write more code than it needs and cohesion drops. Write less and the behaviour is missing. The practice nudges you toward the middle.

### What poor cohesion costs
*Source: Modern*

- Code that is less flexible, harder to test and harder to work on.
- It fails in two directions: too much jumbled together (version 1), or responsibility so scattered that you must read everything to see anything (version 3 taken too far).
- A simple warning sign: you read some code and think, **"I don't know what this does."**

### The short version

- Together should mean "changes together for the same reason", not "happens to be nearby".
- Say what the class does. If you need "and", split it.
- Keep the problem in one place and the plumbing in another.
- Longer and clearer beats shorter and cryptic.

### Recall questions

- What made the database swap possible in a morning?
- Why does Farley prefer the third version of the cart, and what's the fair objection?
- What clue showed that the Battleship code was missing a concept?
- What are the two opposite ways to lose cohesion?

### Try this

- Describe three classes aloud in one sentence each, and listen for "and".
- Search the domain code for names that belong to vendors or infrastructure. Each one marks a mixed concern.

## Abstraction and Boundaries

> How do we draw lines so that what's behind them can be ignored?

### Hide what the caller needn't know
*Source: Modern*

- Farley treats **information hiding** and **abstraction** together. Both mean drawing a seam so that, from outside, you need not care what is behind it.
- What is hidden is **behaviour**, including the implementation, and not only data.
- Code that can be changed only by someone clever enough to understand all of it does not scale.

### Ports & Adapters
*Source: Modern*

- Consider two lines: process a thing, then call `s3client.putObject(...)`. The first speaks the language of the business; the second is a stranger speaking the language of Amazon.
- Rename the second to something like `store.storeThings(...)`. This tiny change has large effects:
  - the level of abstraction is consistent;
  - setting up the storage client clearly belongs elsewhere;
  - the code can be tested without storage;
  - different stores can be used in different situations.
- The abstraction is the **port**. The code that translates between "things" and S3 is the **adapter**. At service level the pattern is also called *hexagonal architecture*.
- You never use all of a third-party API, so your port will be **smaller and simpler than the original**.
- The payoff comes later. If Amazon changes its library and you have hundreds of direct calls, you change hundreds of places. With an adapter, you rewrite one.

![The shopping cart speaks to a port in its own language. Behind the port sit an adapter for Amazon S3, an adapter for a database and a fake for tests.](./images/ports.png)

### When to use Ports & Adapters
*Source: Modern*

- Evans advises always translating information that crosses between bounded contexts. Services should align with bounded contexts. So **always translate between services**. Farley first wrote "rule", then corrected it to "guideline".
- The adapter may be tiny. What matters is that each service has its own view of the world and defends it.
- Two ways to defend it: **translate and validate** what you care about, or **wrap up** what you don't and leave it unopened.
- A messaging system should know sender, destination, size and perhaps retry rules. It should never know what the message *says*.
- A default: add an adapter wherever the other code is in a **different repository or a different pipeline**.

### What an API really is
*Source: Modern*

- For many developers "API" has come to mean text over HTTP. Farley's definition is wider: **all the information exposed to the consumers** of a service or library.
- Take a function that accepts a stream of bytes. If it never looks inside, the signature is the whole API. If it reads the first eight bytes as a length, those eight bytes and their encoding are part of the API too.
- The more a function knows about its input, the more it is coupled to it. Many teams forget that input data structures are part of the contract.
- Applied example (not from the book): if consumers parse your log lines, your log format is an API, whether you meant it or not.

### Don't ask permission to work cleanly
*Source: Modern*

- A common complaint is "my manager won't let me refactor", or test, or design properly.
- Some workplaces really are like that, and Farley's advice there is to leave. Usually, though, he thinks it is a misunderstanding: **why are we asking?** We are the experts in what good software takes.
- **The chef.** You can cook one meal faster by not cleaning up, perhaps two. By the third you are slower, and soon you poison someone and are fired. No restaurant gives chefs *permission* to sharpen knives.
- So include quality in the work, and **don't list it as a separate item** in an estimate. Offering it separately invites someone to remove it.
- He observes that developers, more often than managers, are the ones who drop quality under pressure. `[D]`
- The real choice over time is between **better software faster** and **worse software slower**.
- *Note:* mostly right, but it can become an excuse for hiding cost. If a refactoring will take three weeks, say so and say why. A chef cleans the board without asking but does discuss closing the kitchen for a refit.

### Code you cannot change is dead
*Source: Modern*

- The healthy attitude is that changing existing code is **normal and good**. Brooks: a frozen design is already becoming obsolete.
- Dan North half-seriously proposes a team's **software half-life**: how long it takes to rewrite half its code. Good teams might take months, weak ones never do. Neither he nor Farley has data for this. `[D]`
- Kent Beck's "Embrace Change" underlies the whole book. To be able to change your mind you need small reversible steps, code you can return to after months and still understand, changes that stay local, and quick proof that they were safe.
- Farley calls such code a **habitable space**.

### Raising the level of abstraction: diagrams and low code
*Source: Modern*

- The dream is to draw the system and have the drawing *be* the program.
- **Generating code from diagrams** fails at the round trip: you learn, the design changes, and hand-written details must survive regeneration.
- **Diagrams as the code** demo beautifully and scale badly. You lose version control, debugging, tests, libraries and exception handling, and real systems need fine detail.
- A spreadsheet chart shows the pattern. The built-in charts are easy, until you want something unusual, and then the tool fights you.
- **Text is a surprisingly flexible and compact way to express ideas.**
- *Note:* natural-language programming with AI is the newest attempt at this. It meets the same round-trip question, namely which artefact is the source of truth when you learn something new. Keeping the code and tests as the record, and treating the prompt as disposable, is one answer consistent with these ideas.

### Fear of over-engineering
*Source: Modern*

- Business people worry about over-engineering, and Farley says we have earned it.
- **The insurance company.** A project had failed twice in more than three years. When Farley's team started again successfully, an architecture group demanded that it use the company's "global architecture": a grand service platform built by over 40 people, three or four years late, compulsory for all and used by none. It worked on paper only. The team politely declined and finished.
- Two temptations to watch:
  - **Shiny technology.** Try new things quickly as experiments, and be ready to throw them away. Don't rest the company on them.
  - **Future-proofing.** "We'll probably need it later" is a sign of design immaturity. Beck's answer is **YAGNI**: you ain't gonna need it.
- Solve today's problem, simply. It tends to do more for your CV too.

### Leaving doors open without over-engineering
*Source: Modern*

- The aim is **not** code that handles every possible future. It is code that is easy to change.
- The storage example: mix the useful work with the code that stores results, and a storage system that proves too expensive, slow or buggy forces a complete rewrite. Separate them, and you pay with a few more lines and a little more thought.
- Farley has sometimes been called a "10x programmer". He credits **working incrementally**, not cleverness.
- His habits: no code for needs he doesn't have yet; always separate concerns; interfaces that express an idea and hide the mechanism; and unease when functions pass about ten lines or four parameters. The numbers are only guides.
- His test of quality is blunt: **code that resists change is poor code, however much it does**.

### Fear of changing code, and three answers
*Source: Modern*

- Future-proofing is really fear: fix the design now, so that we never need to touch it again.
- What would make change safe instead?
  - **Heroes** — people who understand everything. Common, and the foolish answer. If you have one, have them spread their knowledge rather than fight fires. (Brent in *The Phoenix Project* is the fictional example.)
  - **Abstraction** — a change behind a seam stays behind it.
  - **Testing** — shows quickly what broke.

### Tests improve abstraction
*Source: Modern*

- A flat cost-of-change curve needs fully automated regression testing.
- Beyond catching mistakes, a test written first describes behaviour **from the outside**, before any implementation exists. You naturally ask for the interface you wish you had.
- That separates *what* the code does from *how*. Farley calls it a light, practical form of **design by contract**.

### The power of abstraction
*Source: Modern*

- Change your graphics card and your programs keep working. Hand Amazon S3 some bytes and a name, and a vast distributed system disappears behind a simple call.
- **Plain text** is neither plain nor text. It is a protocol of encodings that people agreed on, so useful that we accept its inefficiency. JSON and HTML build on it. Faster alternatives exist, such as Protocol Buffers and Simple Binary Encoding.
- **"Everything is a file"** in Unix is another invention, and lets small programs be joined with pipes.
- In a sense, creating abstractions is **all we do**. The skill is to create good ones.

### Leaky abstractions
*Source: Modern*

- Joel Spolsky observed that all non-trivial abstractions leak. Some use this to excuse bad code. That gets it backwards: it's a reason for *care*.
- **Unavoidable leaks:** at extreme speeds, garbage collection and memory access times show through. Understand them and design for them.
- **Careless leaks:** the illusion breaks because we ran out of time or imagination. An authorization service reports a business refusal as a technical web error. A business module returns a null-pointer exception. *Note:* `[E]` the book says "HTML error codes" here; it means HTTP status codes.
- The rule: technical failures may be reported in technical terms, and **business failures should be reported in business terms**.
- George Box: all models are wrong, but some are useful. Aim for useful.

### Choosing the right abstraction: two maps
*Source: Modern*

- **Mercator's chart (1569)** lets a navigator draw a straight line, read the bearing and follow it. The route is longer than necessary, but it is easy to sail.
- **Harry Beck's London Underground map (1933)** ignores geography entirely. It shows which lines connect. It's excellent for reaching Leicester Square and useless for walking there or laying a cable.
- Both are inaccurate, and both are excellent. **The best abstraction is the one that fits the task**, not the most accurate one.
- Applied example (not from the book): one "Customer" class shared by sales, billing and support is a map that tries to serve walkers, passengers and cable-layers at once.

### Fragile tests mean fragile abstractions
*Source: Modern*

- Critics say tests lock code in place. Farley says that is true of unit tests written *after* the code, since they copy its structure.
- A test written first expresses the abstraction. **If it breaks whenever you change the implementation, the abstraction is weak.** He knows no other way to get that signal.
- Too much abstraction hurts as well. There is a sweet spot, and practice helps you find it.

### Guideline: take abstractions from the problem
*Source: Modern*

- Modelling the domain gives natural lines of separation.
- **Event storming** (Alberto Brandolini) is a group exercise that maps the events in a business. Clusters suggest modules and bounded contexts.
- **Domain-specific languages** are narrow and therefore can be powerful. Farley thinks there's no better basis for test cases than a small language describing the system's behaviour.

### Ask what happens when storage fails
*Source: Modern*

- Ask **what the domain logic needs to know about the computer it runs on**, and make the answer as small as possible.
- Then think like an engineer about the cart: **what if storing fails?** The clean version 3 has no answer, and so its abstraction leaks.
- Two responses:
  - let a simple success-or-failure result into version 2 and add the item only if it was stored, with no technical error codes leaking through;
  - keep version 3 pure and make the event delivery reliable, retrying until it succeeds. The code stays clean and the machinery underneath grows. ("Exactly once" delivery isn't possible, so receivers must tolerate repeats.)
- Neither is *the* answer. The engineering lies in asking what could go wrong, which was Margaret Hamilton's habit.

### Wrap third-party code
*Source: Modern*

- Once an outside library is in your code, you are coupled to it.
- Farley's default: use the language and its standard library freely, and put everything else behind **your own thin adapter**.
- He is wary of frameworks that impose their programming model on you.
- *Note:* he admits this may be extreme. Wrapping a web framework or a mature date library may cost more than it saves. A sensible filter is how likely it is to change, how widely it is used, and how hard it makes testing.

### Prefer the general, within reason
*Source: Modern*

- Compare three signatures:
  - takes a `HashMap`, returns an `ArrayList` — too specific, since callers rarely care which kind;
  - takes a `Map`, returns a `List` — about right;
  - takes and returns `Object` — so general that it tells you nothing.
- Hide what callers don't need, and **keep what helps them**. Writing a test from the caller's side shows where the sweet spot is.

### The short version

- An abstraction is a secret kept for the reader's benefit.
- Quality is part of the job, like clean knives, not an optional extra.
- Don't predict the future. Make it cheap to respond to.
- A useful wrong map beats an accurate useless one.

### Recall questions

- What does the chef say about estimates?
- Name the three answers to fear of change, and say which one is foolish.
- What do the nautical chart and the Underground map teach about models?
- Compare the two ways of handling failed storage in the cart.

### Try this

- Put a port in front of one troublesome dependency. Choose the one that makes tests slow or fragile.
- Find tests that broke in the last refactoring without any change in behaviour. Each points to an abstraction worth improving.

## Coupling, in Code and Between Teams

> What force is underneath all the others? This is the design idea that all three books agree on, and each explains a different part of it.

### What coupling is, and why some is necessary
*Source: Modern*

- **Coupling** is the degree to which parts depend on each other. Completely uncoupled parts couldn't communicate, so the goal is **management, not elimination**.
- Modularity, cohesion, separation and abstraction matter *because* they reduce coupling.
- Too tight and too loose both cost something. Too tight is far more common and usually costs far more, so **lean loose**.

### Why loose coupling keeps coming up
*All three books*

- ***Modern*:** when a change to A forces a change to B, thinking and testing can no longer be local.
- ***Flow*:** batches that depend on each other can't move separately, so **product architecture and process are linked**. Teams that can't release alone have one large batch, however small their tickets are.
- ***Accelerate*:** in the 2017 data, loose coupling contributed more to continuous delivery than test automation or deployment automation did.
- So architecture decides how small your steps *can* be. If your releases are large in spite of good intentions, look at the dependencies first.

### Six questions that test independence
*Source: Accelerate*

- Can the team:
    - make large changes to its design without permission from outside?
    - do so without needing other teams to change, or causing them work?
    - finish its work without constant coordination?
    - release on demand, whatever other services are doing?
    - test on demand, without a shared integrated environment?
    - deploy in working hours, with little downtime?
- Applied example (not from the book): use the six as a scorecard for each service, with "how often was this true last quarter?" beside each.

### The kind of system hardly matters
*Source: Accelerate*

- They compared new systems, systems of record, packaged software, embedded software, mobile apps, mainframes and more. Mostly there was **no link** with performance.
- Two exceptions: low performers more often worked with **custom software made by another company**, and more often on **mainframes**. Merely *integrating* with a mainframe made no difference.
- They had expected packaged and embedded systems to do worse. They didn't.
- Microservices in containers promise nothing by themselves.
- *Note:* the statistics appendix adds that high performers more often said they had custom software using microservices. The better reading is that the *properties* in the scorecard matter, and microservices are one way to get them.

### Five kinds of coupling
*Source: Modern*

- Michael Nygard's model gives useful names:

| Type | What it means |
|---|---|
| Operational | A consumer can't run without its provider |
| Developmental | Changes to producer and consumer must be coordinated |
| Semantic | They change together because they share concepts |
| Functional | They change together because they share a responsibility |
| Incidental | They change together for no good reason, such as a careless breaking change |

- Naming the type helps you choose the remedy.
- Applied example (not from the book):
  - *operational* — checkout fails when the tax service is down; fix with a cached rate or a queue;
  - *developmental* — two teams must release on the same day; fix with a versioned contract;
  - *semantic* — both use "account" and mean different things; fix by naming two concepts;
  - *functional* — two services each check the same credit limit; fix by giving the rule one owner;
  - *incidental* — a renamed field breaks a client; fix by adding the new field and retiring the old one later.

### Decoupling may need more code
*Source: Modern*

- Extracting a storage method from the cart adds two lines. A separate class adds more. That is not a fault.
- "I have to type more" optimizes the wrong thing. **Optimize for thinking, not typing.**
- At scale the sum reverses. An 800-line function almost certainly hides duplication, while clear structure makes duplication visible and removable.

### When coupling is too loose
*Source: Modern*

- A finance company had a slow order-management system. Its architect was proud of following best practice: a completely abstract database schema that could store *anything*, as name-value pairs with links between them.
- Loading almost anything took **hundreds or thousands of queries**.
- Too much abstraction does real harm. It is still much rarer than a big ball of mud.

### Coupling and separation of concerns are different
*Source: Modern*

- *Well separated but tightly coupled:* one service processes orders and another stores them, but they share a detailed format, so both must change together.
- *Loosely coupled but badly separated:* one account sends an asynchronous message, "I've been debited, credit yourself". The services are independent, but a single idea, a **transfer**, is split between them. Lose the message and money disappears. You would need a protocol to check that both halves happened.

### DRY is too simple
*Source: Modern*

- "Don't repeat yourself" asks for one authoritative version of each behaviour. Inside a function, module or service that's excellent.
- Between services, sharing code creates **developmental coupling**. If I update our shared library and you must update too, my schedule now runs yours. The cost of coupling can exceed the cost of duplication.
- A clear boundary: **apply DRY within one deployment pipeline, and avoid it between pipelines.** So don't share code between microservices.
- Farley likes this result because a basic idea, coupling, leads by reasoning to advice about build pipelines. The ideas connect.
- *Note:* read "don't share code" as "don't share *domain* code that forces joint releases". Independently versioned libraries for logging or HTTP, upgraded when each team chooses, do little harm.

### Asynchrony as a tool
*Source: Modern*

- A synchronous call across a network is an illusion that breaks. When A calls B, there are nine places to fail: a bug in A; A can't connect; the message is lost; B can't connect; a bug in B; B can't send its reply; the reply is lost; A loses the connection before it arrives; a bug in how A handles it.
- Most of these leave A and B disagreeing, and A can detect only some of them. Technical failure invades the business conversation.
- Real communication is asynchronous. Your brain doesn't freeze while you wait for an answer.
- With reliable asynchronous messages, A can stop worrying after sending. If a meteorite destroys B's data centre, you rebuild, resend, and processing continues, just late.
- Farley therefore favours **asynchronous events between services**.
- *Note:* he says he isn't going into detail, so add the missing costs yourself: eventual consistency visible to users, duplicated and reordered messages, and harder debugging.

### Speed is no excuse for tangled code
*Source: Modern*

- Fast code is simple code that compilers and hardware can predict.
- Within a performance-critical block, be a little careful about decoupling. The trick is to **place the seams so that the whole fast part lies on one side**, and accept some cost where you cross.

### There are two honest strategies
*Both Modern and Accelerate*

- When teams depend on each other, Farley sees two ways that work:
    - **Together:** store, build, test and deploy everything as one, several times a day. Google and Facebook do this for most of their code. You're still coupled, but you find out so fast that it hardly hurts. The price is heavy investment in builds and tests.
    - **Apart:** independently deployable services. The price is design effort, and giving up central control.
- The defining word is **independently**. If you test your microservices together before release, they aren't really microservices, and you have one batch with extra network calls.
- In one line: when coupling is high, **check very often**. When it's low, **don't check together before release at all**.
- *Accelerate* agrees from the data: services that can't be tested and released alone bring no gain, whatever they're called. Microservices in containers promise nothing by themselves.
- Microservices are mainly a way to scale an *organization*. If you don't have that problem, one well-structured system is a good answer.
- *Note:* "no middle ground" is stated more firmly than practice supports. Contract tests, and grouping a few related services in one pipeline, are workable middles. Ask what your pipeline's "yes" really promises.

![Two strategies. Together: both services go through one pipeline and one release. Apart: each service has its own pipeline and they're never tested together before release.](./images/pipeline-scope.png)

### Teams obey the same laws
*All three books*

- **Conway's law:** systems copy the communication structure of the organizations that build them. *Accelerate* turns it round as the **inverse Conway maneuver**: arrange teams to match the architecture you want.
- **Joining is the expensive part.** Brooks's line is that nine women can't make a baby in one month. Work can run in parallel if it never has to be joined again, for people as for threads.
- **Small teams do better.** *Modern* cites a study of more than 4,000 projects. Teams of five or fewer took about a week longer over nine months than teams of twenty or more, for the same amount of code, and produced about a fifth of the defects. `[P]`
- **Independence lets organizations grow.** Usually each added developer slows the rest. Among teams in *Accelerate* that deployed at least daily, deployments per developer fell as low performers grew, stayed level for medium performers, and rose sharply for high performers.
- **Loose coupling isn't isolation.** The aim is to keep small implementation details from using up all the conversation, and leave room for shared goals.
- *Note:* the team-size study counts lines of code, which *Modern* itself rejects as a measure, and "deployments per developer" favours small deployments. The direction is believable. Don't quote the size of the effect.

### Choose tools freely, share the platform
*Source: Accelerate*

- Approved lists have real reasons: less complexity, skills, buying power, licences. But teams that could choose their own tools delivered better.
- **Standardize the platform**, meaning infrastructure and its configuration. Steve Yegge described how Amazon's services became nearly impossible to debug without one standard way of running them.
- The test is simple. If shared tools really make life easier, people will **choose** them, and making them optional keeps the providers honest.
- An architect's users are the engineers. "Kubernetes or Mesos?" is the wrong first question. Ask whether teams can change their products without depending on others.

### Keep strategic software in-house
*Source: Accelerate*

- If delivery matters, don't outsource what makes you different. Even the US government brought capability inside.
- Payroll and office software aren't strategic: buy those. Simon Wardley's mapping method helps to tell which is which.

### The short version

- Coupling is the cost behind most other costs, and it sets the size of your smallest step.
- Live with coupling by finding problems fast, or remove enough of it that you needn't look. Hoping isn't a strategy.
- Duplication between teams can be cheaper than agreement.
- Old technology isn't the obstacle. Entanglement is.

### Recall questions

- How does each book explain why loose coupling matters?
- Name the five kinds of coupling.
- Where should "don't repeat yourself" stop, and why?
- Give an example of loose coupling with poor separation of concerns.

### Try this

- Count last month's changes that needed another team. Those are your couplings.
- For the three most painful, name the type of coupling and pick a remedy that fits it.
- Ask of each service: would we deploy this one today, untested with the others? If not, what's the honest unit of deployment?

# Deliver

Getting a change to users safely and often. *Modern* says what the pipeline is for, and *Accelerate* says which habits went with success.

## Continuous Delivery

> What has to be true for a change to go out whenever it's ready?

### Always releasable
*Both Accelerate and Modern*

- **Continuous delivery** is often mistaken for automated deployment. It means organizing work as a near-continuous flow of small changes, with the software always ready to release.
- *Accelerate* puts five principles behind it: build quality in, work in small batches, let computers repeat and people solve problems, keep improving, and make everyone responsible.
- That last one matters. If development owns speed, testing owns quality and operations owns stability, the departments pull against each other. All three belong to the whole system.
- Three foundations carry it:
    - **Configuration management:** environments, builds, tests and deployments can be recreated from version control alone. People may approve, and machines apply.
    - **Continuous integration:** branches live less than a day, each change triggers a build and tests, and a broken build is fixed at once.
    - **Continuous testing:** tests run on every commit, testers explore the latest build throughout, and nothing is done until its tests pass.
- In the surveys, continuous delivery went with better delivery, less rework, a more open culture and less burnout.

### Deployable means no more work to do
*Source: Modern*

- A deployment pipeline decides whether software can go to production: does it do what developers intended and users need; is it fast, secure and resilient enough; does it comply with regulations?
- A useful distinction:
  - **Deployable** — safe to put into production, even if some features are unfinished and hidden.
  - **Releasable** — complete enough to be useful to users.
- "Deployable" means **no more work to do**. No extra sign-off and no further integration test.
- If you can't deploy with confidence after a pass, the scope of the pipeline is wrong.
- You may build parts in separate repositories. But if you must evaluate them together before release, the true scope is the whole system, and **the time that matters is the time to evaluate the whole**.
- Applied example (not from the book): a team boasts of a six-minute pipeline, then waits two days for a shared staging test. Its pipeline takes two days and six minutes.

### One number that improves everything else
*Source: Modern*

- Farley tells clients to aim for something deployable **several times a day**, ideally **within an hour of any commit**.
- Consider what that rules out: large teams, siloed teams, manual testing, poor architecture, and an unclear unit of deployment.
- So improving feedback time, step by step, works as a **fitness function for everything else**. It leads you to agile, lean, DevOps and continuous delivery without following anyone's ritual.
- *Note:* this may be the most usable idea in the book. It is one number, it's hard to fake if measured to the point of a real deployment decision, and each obstacle to it is a finding.

### Same change, same result
*Source: Modern*

- Automate deployment and manage configuration so that every deployment gives the same result.
- Depend as little as possible on environments you don't control.
- Tests must give the same result every time for the same version. If they vary, improve the isolation or the determinism.
- Long-running or manual tests are often a sign that some variable isn't under control.
- **What poor control costs.** An organization with over 100 teams built a large end-to-end performance suite. It ran the suite four times. The results couldn't be compared, because the tests shared the corporate network with everything else. **Nearly all the work was wasted.**
- Computers are deterministic; concurrency is the exception. Testable code pushes concurrency to controlled edges. Farley finds such code easier to understand *and* faster.

### Why we must check our work
*Source: Modern*

- We are paid to solve problems, not to use tools. Code whose behaviour nobody has checked is a hope.
- People make mistakes constantly, and proofread badly because we **see what we expect to see**. Think of the email whose typo you noticed just after sending it. Software doesn't forgive this, so reading and reviewing aren't enough.
- The options, from worst to best:
  - let users find the problems;
  - test everything when "finished", after you've forgotten the details;
  - give it to a separate testing group, which is better than nothing but late, slow and variable, however skilled the people;
  - **build checking into the work from the start, and automate it**.
- As you are about to write code, there are four things to learn:
  - Are we solving the right problem?
  - Does the solution work as we think?
  - What is the quality of our work?
  - Are we working efficiently?

### Work on one trunk
*Both Accelerate and Modern*

- *Modern* explains why. Continuous integration exposes a change early, and a branch exists to hide it. They pull in opposite directions.
- Better merge tools don't help, because **merging code isn't merging behaviour**. If two people each add one to the same value in different parts of a function, the merge is clean and the value goes up by two.
- *Accelerate* reports what worked: **fewer than three active branches**, each merged within a day, and no code freezes. This held whatever the size or industry.
- Short branches with a quick review are fine. The harm comes from long-lived ones, which the authors suspect also discourage refactoring and conversation. Open source is an exception, because contributors work part-time.
- The price is working in small steps that are each safe to ship before the feature is complete.
- Applied example (not from the book): to change a payment provider without a three-week branch, put the new path behind a flag and merge each step. Trunk stays releasable while the work is unfinished.

### Tests that people trust, owned by the people who write the code
*Source: Accelerate*

- **Reliable tests:** a pass means you can release, and a failure means a real fault. Quarantine flaky tests, or delete them. Version control remembers them.
- **Developers write and maintain the acceptance tests.** Tests written mainly by a QA department or an outside company showed **no** link with performance.
- The authors' explanation: writing tests makes code more testable, and people look after what they own.
- Testers remain essential for exploratory, usability and acceptance testing, working *with* developers.
- **Test data:** good teams have enough, get it when they need it, and aren't limited by it. The advice is to use as little as you can.
- *Note:* these are two different jobs. A regression suite should always be green. Exploratory testing should surprise you, as *Make Uncertainty Pay* explains.

### Put the environment under version control too
*Source: Accelerate*

- Keeping **system and application configuration** in version control was linked *more strongly* with performance than keeping the code there.
- *Note:* that's probably because nearly everyone keeps code there, so it no longer separates good from average. It doesn't mean configuration matters more than code.

### Rework shows quality best
*Source: Accelerate*

- Quality is hard to define. Jerry Weinberg called it value to some person.
- They used several signs. The strongest link was with time spent on **unplanned work and rework**:

| | High performers | Low performers |
|---|---|---|
| New work | 49% | 38% |
| Unplanned work and rework | 21% | 27% |

- Unplanned work is the difference between noticing the fuel light and running dry on the highway. John Seddon calls it **failure demand**: work that exists only because something wasn't right the first time.
- *Note:* the figures mean high performers spend about 29 percent more time on new work. Other books quote larger numbers from this research, so check which report they come from. Medium performers were the worst for rework, at 32 percent: the J-curve again.

### "We tried TDD and it didn't work"
*Source: Modern*

- Old code that wasn't built for testing is hard. Changing minds is harder.
- Teams tell Farley they tried TDD and it didn't work. On asking, he finds that they wrote unit tests **after** the code. That encourages shortcuts and ties tests to the implementation, which is the very fault people blame on TDD.
- He credits his own results less to talent than to **good habits that keep him out of trouble**.
- *Note:* he has "never met" a team for which real TDD failed. This is an anecdote, and it risks defining failures away: if it failed, it wasn't real TDD. By the standards of his own book, we should ask what evidence would change his mind. Trying it on your own work for a month, with stability and throughput recorded, is the better argument.

### Five questions for any new tool
*Source: Modern*

- Before adopting a component or framework, ask:
  - *Deployable?* Can we automate its deployment reliably?
  - *Testable?* Can we confirm it does what we need? (If you have to test it exhaustively, it isn't good enough.)
  - *Controllable?* Can we version its deployment and configuration?
  - *Fast enough?* Can we start and evaluate it several times a day?
  - *Modular?* Does it leave our design alone, or impose its own?
- One wrong answer should nearly always rule it out, **before you ask how useful it is**. If it really is indispensable, count the cost of working around the problem.
- Applied example (not from the book): run these questions on a hosted AI model. Can you pin the version? Can you test it repeatably, given varying output? Can you fake it locally? Can you replace the vendor behind your own interface? The answers show which adapter and which evaluation suite you need.

### Even the best still do things by hand
*Source: Accelerate*

| Share still manual | High | Medium | Low |
|---|---|---|---|
| Configuration management | 28% | 47% | 46% |
| Testing | 35% | 51% | 49% |
| Deployment | 26% | 47% | 43% |
| Change approval | 48% | 67% | 59% |

- Even high performers test a third by hand and approve half their changes manually. "High performing" doesn't mean fully automated.
- Medium performers do *more* manual deployment and approval than low performers. Perhaps new automation uncovers debts, and people add manual checks to cope.

### The short version

- One hour from commit to deployable is a goal that quietly redesigns the whole organization.
- A test result that varies carries no information.
- If the people who break a test also own it, it gets fixed.
- The surest sign of poor quality is a week full of surprises.

### Recall questions

- What's the difference between deployable and releasable?
- Explain how a clean merge can still produce a wrong result.
- Who should write acceptance tests, and why?
- Which five questions would you ask of a new framework?

### Try this

- Measure the real time from commit to "we would deploy this". Include queues, approvals and shared environments. Remove the largest delay, and only that.
- Could you rebuild production from version control alone? List what's missing.
- For two weeks, tag work as new, unplanned or other.

## Approval, Security and Compliance

> Do safety checks have to slow delivery down? Only if they come last, from people who are far away.

### Outside approval didn't make changes safer
*Both Accelerate and Modern*

- *Accelerate* compared four arrangements:

| Approval method | Link with delivery performance |
|---|---|
| An external body, such as a manager or board, for all changes | **Lower** |
| Approval for high-risk changes only | None found |
| Peer review | Higher |
| No approval process | Higher |

- External approval went with slower lead time, fewer deployments and slower recovery, and had **no** link with change fail rate. The authors judge it worse than having no process at all.
- Why? Outsiders can't judge the effect of thousands of lines on a complex system. The authors call it **risk management theatre**: when something breaks, we can say that we followed the process.
- *Flow* adds the cost. A weekly board is a queue and a large batch in one, and every waiting change has a cost of delay.
- The better arrangement is review by a peer, plus a pipeline that rejects bad changes. People outside should govern: watch the measures, and help teams improve.
- Farley's lesson is broader. Something can sound right, be common, and still fail, and **only measurement reveals it**.
- *Note:* this is a link, and cause may run the other way. Organizations with fragile systems and past disasters create boards. Still, the lack of any connection with fewer failures is hard to explain away.

### Segregation of duties without a board
*Source: Accelerate*

- Regulated industries often require that no one person can push a change alone. Two controls satisfy this:
  - somebody who didn't write the change reviews it and **records approval**, and may be on the same team;
  - production changes only through the **automated pipeline**, from version control.
- Auditors then get a full record of what changed, where, how it was tested, and who approved it. That's better evidence than minutes of a meeting.

### Security is usually asked too late
*Source: Accelerate*

- A speaker quoted in the book puts the ratio in large companies at **one** security person for ten in infrastructure and a hundred developers. They're often called in at the end, when changes are painful.
- Names such as DevSecOps and Rugged DevOps were invented to say that security belongs in daily work. The original DevOps idea, to stop throwing work over walls, already covers it.

### Build security into daily work
*Source: Accelerate*

- To **shift left** is to build security into daily work instead of adding a final phase. It improves continuous delivery, and through it delivery performance. It has three parts:
  - **Review all major features**, in a way that doesn't hold up the work.
  - **Involve security throughout**: in design, at demos, and in the automated tests.
  - **Make the right way easy**: approved libraries, packages, toolchains and processes that are simple to use.
- The role changes from *inspecting* to *equipping*. That's partly necessity, since nobody can inspect every release when releases are frequent.
- High performers spend **50 percent less time** fixing security problems.
- Applied example (not from the book): a project template that already includes dependency scanning, secret handling and secure headers does more than a forty-page standard.

### Compliance in weeks: cloud.gov
*Source: Accelerate*

- US federal systems must document and assess security controls: **325** for a system of moderate impact. This can take months, or over a year, and often starts only when development is finished.
- A small team at 18F built a hosting platform, cloud.gov, which handles **269 of the 325** centrally. Projects can go from finished to live in weeks.
- The idea to keep: solve a rule **once, in the platform**, instead of again in each project.

### The short version

- Review by people who understand the change beats approval by people with rank.
- Security people multiply their effect by building paved roads, not gates.
- Solve a rule once, in the platform, instead of again in each project.

### Recall questions

- What did external approval go with, and what didn't it?
- How can one team satisfy segregation of duties?
- How did cloud.gov reduce the work for each project?

### Try this

- For your last ten outside approvals, count how many were rejected or altered. If none were, ask what the step is for.
- List your last ten security findings. How many could a default or a library have prevented?

# People

The practices need people who can act, information that reaches them, and work they can keep doing.

## Decide Close to the Work

> How can people act alone and still pull together?

### Why decisions should move down
*All three books*

- ***Flow*:** many choices spoil quickly, and the people nearest the work see the facts first.
- ***Modern*:** good teams are **informationally decoupled**. They can make progress and change their minds without asking anyone outside.
- ***Accelerate*:** the freedom to change a specification, change a design or choose a tool without outside approval each went with better results.
- None of them means "do whatever you like". Each adds something that keeps separate decisions aligned: prices and purpose in *Flow*, clear boundaries in *Modern*, visible goals and customer feedback in *Accelerate*.

### Why look at the military?
*Source: Flow*

- It has tested ideas about control for centuries, against intelligent opponents, with lives at stake.
- Films show rigid obedience. Modern doctrine relies on **initiative by junior people**, because they see the new facts first.
- Marines plan, and expect the plan to be wrong. They bypass obstacles, hold reserves and look for openings. The way developers respond to uncertainty, with finer plans and tighter control, would puzzle them.

### Decentralize what spoils quickly
*Source: Flow*

- A small fire becomes a large one. A bad $1,000 investment that has lost 90 percent can only lose another $100.
- IBM set the standards for early floppy disks, then was late with the next size, and Sony and HP set it.
- Decentralize **authority and resources**, not only responsibility. Put fire extinguishers where fires start, and let people use them without asking.

### Centralize what is big, rare or gains from scale
*Source: Flow*

- You don't park a small fire truck at every house. You keep a few large ones and give them **priority in traffic**.
- A regulatory expert should serve all projects. So should purchasing, if measured on response time.

### When unsure, use layers
*Source: Flow*

- **Triage:** if you can judge at the door, sort. Give care where it changes the outcome.
- **Escalation:** if you can't, start everything in the normal queue, and move up what isn't solved within a set time. Large problems were nearly always medium ones first.
- Use both together: classify what you can, and let age raise the rest.

### State the mission: why, not how
*Source: Flow*

- **Mission orders** give the end state, its purpose and as few constraints as possible. The key part is the *commander's intent*.
- If people understand the reason, they can choose well when things change.
- Applied example (not from the book): "Migrate to the new queue by June" is a task. "Checkout must keep taking orders when any other service is down, because each hour costs us $40,000; you choose how" is a mission.

### Share the logic, not only the decision
*Source: Flow*

- The Boeing price of $300 per pound again. Publish the reasoning and thousands of decisions follow it.
- It also teaches judgment. If managers only announce puzzling decisions, people learn that decisions are magic.

### Draw clear boundaries
*Source: Flow*

- Small children all chase the ball, so nobody is there to receive it.
- In battle, vague boundaries kill your own people. In projects, they fill calendars. If two people choose the colour, two need to meet. If twenty vote, all twenty must.
- Watch for gaps as well. One team's motto: "If you are going to worry about it, I won't."

### Name a main effort
*Source: Flow*

- One point gets everything it needs; everywhere else makes do.
- In Reinertsen's market research, customers list 200 wishes, but only **four to six** features change which brand they buy.

### Let the main effort move
*Source: Flow*

- The defenders shift, and a weak point opens elsewhere. Move there.

### Adjust the plan to what you meet
*Source: Flow*

- For Marines a plan is a **tool for alignment**, not a standard to be judged by. If the landing moves by a day, thousands of dependent activities can move with it.
- A feature that turns out ten times less wanted and ten times harder should be bypassed. One that turns out easier and more wanted should be expanded.

### Practise changing direction
*Source: Flow*

- Deciding quickly isn't enough. You must also *act* quickly.
- Colonel John Boyd asked why American F-86 pilots beat MiG-15s that climbed and accelerated better. He found that F-86 pilots saw more and could change manoeuvre faster. Hence the **OODA loop**: observe, orient, decide, act. Whoever goes round it faster gains with each turn.
- *Note:* `[P]` the ten-to-one kill ratio he quotes comes from claims made at the time, and later estimates are lower. The footnote admits other advantages, such as better gunsights and flight suits.
- What allows quick change: a small skilled team, few features, spare capacity, and an architecture that **isolates what's uncertain**. Nokia put colour into a removable faceplate, so it could be chosen last.

### Alignment beats local excellence
*Source: Flow*

- One barbarian might beat one Roman. A thousand Romans beat a thousand barbarians.
- Effects aren't proportional to effort. Being 1 percent better on 15 features excites nobody; being **15 percent better on one** may win the customer.

### Coordinate sideways
*Source: Flow*

- Fighter pilots talk to each other, not to headquarters.
- Marines rely on direct talk, and on shared training that lets each predict what the others will do.
- A colocated team talking constantly beats a project office with detailed plans.
- Speech carries more than text, and the reply is immediate. If you can't sit together, talk by voice before you write.

### Make plans simple and modular
*Source: Flow*

- Marines plan carefully what *can* be foreseen: radio frequencies, the order in which ships are loaded.
- For the rest they prepare **branches** (choices at a point) and **sequels** (what follows).

### Assemble central strength from scattered parts
*Source: Flow*

- Sailors have ordinary jobs, and form damage control parties when there's a fire. Neighbouring towns lend each other fire crews.
- Companies can do this with **tiger teams** of experienced people. It has to be arranged beforehand.

### Idle skill can be worth having
*Source: Flow*

- Most people trained in CPR never use it. But an ambulance takes about nine minutes, and brain damage starts after four to six. Local, idle skill is worth having.

### Spread some of the reserves
*Source: Flow*

- One central reserve is efficient but far away. Marines hold reserves at **every level**, a third to a half of the force.
- In projects, keep spare time and money at several levels, not only with the project manager.
- Computers do this with memory: a small fast cache, larger main memory, a huge slow disk. Together they're nearly as fast as the first and as cheap as the last.

### Make real contact early
*Source: Flow*

- Marines engage early to learn what they face. Observation alone isn't enough.
- In projects the opponents are **technical and market risk**. Build a proof of concept. Get market reaction. A complete top-down design looks orderly and leaves the big risks until late.

### Spread the information too
*Source: Flow*

- Authority without information is a trap. A Marine should understand the intent **two levels up**.
- Many companies guard information instead, and then wonder why decisions are poor.

### Raise the speed of response
*Source: Flow*

- A circuit can't follow a signal that changes faster than it can respond. Nor can a company.
- Involve fewer people and fewer levels. Give juniors authority, information, **practice, and permission to fail sometimes**.

### If response time matters, measure it
*Source: Flow*

- A medical device company's tool shop kept delaying projects. Its manager was judged on efficiency, so he kept it full and avoided overtime. When he was judged on how long tooling held up projects, he changed at once.
- Write a service agreement: average time, and how often it may be exceeded.

### Initiative grows with use
*Source: Flow*

- Marines consider stifling initiative one of a leader's worst mistakes. Inaction is more dangerous than an imperfect decision.
- Each time initiative is welcomed, people risk it more easily next time.

### Trust comes from experience
*Source: Flow*

- We trust people whose behaviour we can predict under pressure. We needn't share their opinions.
- Elite units stay together. So **keep teams together**.
- Small batches help here too. A team that ships five products in five years has learned about each other five times; one that ships a single product, once.

### Reward people for others' results too
*Source: Flow*

- Neat, separate responsibilities are tidy and unwise. One professional firm pays partners on personal, office and firm results, so they help each other.
- Too much weight on the group and focus is lost; too little and people become selfish.

### Structure last, not first
*Source: Modern*

- Jan Bosch compares two orders for the same four decisions:

| Order | Sequence | Result |
|---|---|---|
| OBAP (most firms) | Organization → Business → Architecture → Process | Strategy limited by the existing organization chart |
| BAPO (better) | Business → Architecture → Process → Organization | The organization is a tool that serves the goal |

- Seen this way, an organization is designed, and coupling is the thing to design for.
- High-performing teams decide without outside permission. They are **informationally decoupled**.
- Farley contrasts Amazon, said to more than double its productivity when it doubles in size, with traditional firms that gain only 85 percent. `[P]`

### Outcomes over mechanisms
*Source: Modern*

- Farley expected everyone to agree with this, and got an online argument. He concluded that his critics weren't rejecting outcomes. They were defending mechanisms that had helped them.
- His example is continuous delivery versus DevOps. DevOps is a very useful **collection of practices**. Continuous delivery states an **outcome**: always releasable, with fast feedback from idea to user.
- When you meet a situation the practices don't cover, an outcome still tells you which way to go.
- *Applied to hardware:* his usual targets are 5 minutes for the commit stage and under an hour for the pipeline. A car, a rocket or a phone network can't do that. The principles still hold: simulate, automate, reject any change that fails, and get as close as physics and money allow.
- *Note:* the distinction is useful, though others would define DevOps by its outcomes too. The lasting point is to ask of any practice what outcome it serves.

### The short version

- Let speed of decay decide who decides.
- People need three things to act alone: the reason, the information and the means.
- Concentrate on a few things, and accept being ordinary at the rest.
- Decide what you want, then how, then who reports to whom.

### Recall questions

- What kinds of problem should be centralized, and which not?
- What belongs in a mission order, and what should be left out?
- Why does the order "business, architecture, process, organization" matter?

### Try this

- Rewrite one current goal as a mission: end state, purpose, and as few constraints as possible.
- Name your main effort. If there are three, that's the finding.
- At home, agree on the purpose and the boundaries ("ready to leave by eight, breakfast eaten"), and let the children choose the order.

## Culture You Can Measure

> Everybody says culture matters. Can it be measured, and can it be changed? This chapter is what *Accelerate* adds that the core books lack.

### Three layers of culture
*Source: Accelerate*

- Edgar Schein: **basic assumptions**, which members can hardly put into words; **values**, which can be discussed; and **artifacts**, such as mission statements, procedures and rituals.
- The authors chose the middle layer, since it can be discussed and measured.

### Three types of culture
*Source: Accelerate*

- Ron Westrum studied safety in aviation and healthcare. He found that organizations differ in how they treat information:

| | Pathological (power) | Bureaucratic (rules) | Generative (performance) |
|---|---|---|---|
| Cooperation | Low | Modest | High |
| Bearers of bad news | "Shot" | Neglected | Trained |
| Responsibility | Avoided | Kept narrow | Shared |
| Links between groups | Discouraged | Tolerated | Encouraged |
| Failure leads to | A scapegoat | Justice | Inquiry |
| New ideas | Crushed | Seen as trouble | Tried |

- The centre of it is **information flow**. Good information answers the receiver's question, arrives in time, and comes in a form that can be used.
- Culture in this sense predicts results. In 2016, 31 percent of respondents described a pathological culture, 48 percent bureaucratic and 21 percent generative.

### Why open culture works
*Source: Accelerate*

- People trust each other and cooperate, up and down as well as across.
- The mission comes before personal and departmental concerns.
- Hierarchy matters less, so a good idea or a warning can come from anyone.

### Bureaucracy isn't the villain
*Source: Accelerate*

- Mark Schwartz notes that its purpose is fairness: the same rules for all, built on experience.
- The trouble starts when **following the rule matters more than the mission**. The authors have met generative teams in government and pathological start-ups.

### Seven statements to score
*Source: Accelerate*

- Ask people to rate each from 1 (strongly disagree) to 7 (strongly agree), and average the scores. On my team:
    - people go looking for information;
    - nobody is punished for bringing bad news;
    - responsibilities are shared;
    - working across functions is encouraged and rewarded;
    - a failure leads to questions, not blame;
    - new ideas are welcome;
    - failures are treated mainly as chances to improve the system.
- The survey asked about the **team**, because a large company contains several cultures and people know their own team best.
- Higher scores predicted better delivery, better organizational results and higher job satisfaction.
- *Note:* these are paraphrased. To compare your scores with the research, use the book's exact wording.

### Don't use turnover as a stand-in for culture
*Source: Accelerate*

- *Turnover* is a poor stand-in for culture. People leave for money, family or study. One left a wonderful team because it encouraged him to follow his dream.
- If you want to know how people feel, ask them.

### Human error is where the inquiry starts
*Source: Accelerate*

- Pathological organizations look for "a throat to choke".
- In complex systems, accidents come from several causes meeting. Stopping at human error is dangerous, since the same conditions remain.
- Ask instead: what information was missing or late? What tool would have prevented it?
- Applied example (not from the book): "Sam ran the script on production" is a beginning. Why did the script accept production by default? Why do the two terminals look the same?

### Change what people do first
*Source: Accelerate*

- John Shook helped transform the car plant at Fremont, California. His lesson: don't start with how people think. **Change how they act**, and thinking follows.
- The research agrees. Lean management and continuous delivery both predict a better culture. You can *act* your way into one.
- Applied example (not from the book): instead of a workshop on trust, hold one incident review where the first question is what the system made easy to get wrong. Then do it again.

### Google came to a similar view
*Source: Accelerate*

- Google studied over 180 teams with more than 200 interviews, expecting to find the right mix of people. It found that **who is on the team matters less than how they work together**.

### The short version

- Culture is what happens to bad news.
- New habits come before new beliefs.
- Rules serve a purpose. When they replace it, they've gone wrong.

### Recall questions

- How does each type of culture react to failure?
- What makes information "good"?
- What did John Shook learn at Fremont?

### Try this

- Ask your team to rate the seven statements anonymously, and discuss the lowest.
- Look at your last three incident reports. Where did each inquiry stop?

## Work People Can Keep Doing

> Is speed bought with people's health? *Accelerate* checked.

### Deployment pain
*Source: Accelerate*

- **Deployment pain** is the fear and disruption people feel when code goes to production. It shows where development and operations don't meet.
- Where it's worst, delivery, organizational performance and culture are worst too.
- Another bad sign is developers who have **no idea** what deployments are like. Something is hiding the consequences of their work.
- *Microsoft's Bing team:* satisfaction with work-life balance rose from **38 to 75 percent** after adopting continuous delivery, according to Thiago Almeida.

### Why deployments hurt
*Source: Accelerate*

- Software that wasn't written to be deployed: it needs a perfect environment and gives poor error messages.
- **Manual changes** in production: typing errors, old documents, and environments that slowly become different (**configuration drift**).
- **Handoffs** among separate teams.
- Remedies: systems that tolerate failure and can be updated in parts, production that can be rebuilt from version control, and enough intelligence in the platform that one command is enough.

### Burnout
*Source: Accelerate*

- **Burnout** is exhaustion from overwork or stress, and more than that: things you used to love feel dull, and you feel helpless.
- It harms health and family life, and the book cites an estimate of $300 billion a year in cost to the US economy.
- Managers usually try to **fix the person and ignore the environment**. The environment is what works.

### Six risk factors
*Source: Accelerate*

- Christina Maslach's research names:
  - too much work;
  - too little control;
  - too little reward;
  - a breakdown of community;
  - unfairness;
  - conflict of values.
- Every one is within management's power to change.

### Five things linked with burnout in this research
*Source: Accelerate*

- **Culture** — power-oriented organizations burn people out.
- **Deployment pain.**
- **Leaders** — good ones limit work and remove obstacles.
- **Investment** in people's skills, with time to learn.
- **Organizational performance**, supported by time to improve one's own work *within* the week. Examples: Google's 20 percent time and IBM's THINK Friday.

### Values, stated and lived
*Source: Accelerate*

- When people's values match the organization's, burnout is less likely. What counts is the values people *experience*, not the ones on the wall.

### Belonging and satisfaction
*Source: Accelerate*

- People in high-performing teams were **2.2 times** as likely to recommend their organization as a place to work.
- Feeling part of the organization predicted better organizational results. The mechanism is simple: when you see your work reach customers, it feels like yours. When you receive a stack of requirements to deliver, it doesn't.
- Job satisfaction came down to three things: liking the work, having the **tools and resources** to do it, and using your **skills**.
- Automation helps because it removes the dull parts and leaves the judgment.
- A Fortune 500 executive asked Netflix's Adrian Cockcroft where he found such amazing people. He answered that he had **hired them from the executive's own company**.
- Applied example (not from the book): judge an AI assistant by the same test. Does it take away the rote work, or take the judgment and leave people checking its output all day?

### Who is missing from the team
*Source: Accelerate*

- Among respondents in 2017, 91 percent were men, 6 percent women and 3 percent non-binary or other. A third worked on teams with no women.
- The authors cite research linking diverse teams to better results, and add that diversity isn't enough: people must also feel **included**.
- *Note:* their own survey describes who answered. It didn't test the effect of diversity, so those claims rest on the studies they cite. `[P]`

### The short version

- Fear of Friday releases is data about the system.
- Repair the job before you repair the person.
- Technical debt is also paid in sleep.

### Recall questions

- What three causes make deployments painful?
- List the six risk factors for burnout.
- What do most organizations get wrong about it?

### Try this

- Ask each team member privately to rate the last deployment from 1 to 10, and what hurt most. Fix that.
- Treat each case of planned work outside hours as an architecture ticket.

## Leading the Change

> What can leaders do, and how do you begin?

### Five things good leaders do
*Source: Accelerate*

- **Transformational leaders** inspire people to achieve more by appealing to values and purpose. The model, from Alannah Rafferty and Mark Griffin, has five parts:
  - **Vision** — knows where the organization is going.
  - **Inspirational communication** — gives people reasons to be proud and hopeful, even in uncertainty.
  - **Intellectual stimulation** — challenges assumptions.
  - **Supportive leadership** — considers people's feelings and needs.
  - **Personal recognition** — notices and praises good work.
- *Servant leaders* attend to their followers' growth. Transformational leaders get followers to identify with the organization's purpose.

### Good leaders are necessary, not sufficient
*Source: Accelerate*

- High-performing teams report the strongest leadership on **all five**, and low performers the weakest.
- Teams with leaders in the bottom third were **half as likely** to be high performers.
- But teams with the **top 10 percent** of leaders were no more likely than average to be high performers, and perhaps less.
- So good leadership is *necessary, not sufficient*. Its effect is **indirect**: it lets teams adopt technical and product practices, and those do the work.
- Applied example (not from the book): an inspiring vision with a two-week approval queue produces inspired, waiting people.

### What managers should do
*Source: Accelerate*

- Connect strategy with daily work. Make it safe to speak. Invest in skills. Remove obstacles. Make performance visible, and give authority to those who have the knowledge.
- Ways to invest: a training budget that people know about, a conference each year, hack days, "yak days" for technical debt, internal mini-conferences, time for experiments.

### Build trust between teams
*Source: Accelerate*

- **Build trust** with your counterparts: keep promises, communicate openly, behave predictably under stress.
- Encourage moves between departments, and reward work that helps others.
- *Disaster practice:* Google's Kripa Krishnan designs failure exercises that force engineers who don't normally meet to work together. When a real disaster comes, they already know each other.

### Create a climate for learning
*Source: Accelerate*

- Budget for it, allow time for it, make failure safe with blameless reviews, and hold regular talks and demos.

### Middle managers aren't the enemy
*Source: Accelerate*

- The community often blames middle managers. Yet leaders control budgets, can protect a change under way, and can alter incentives.

### Attention matters more than money
*Source: Flow*

- Time is the scarcest resource. People judge what matters by how leaders **spend their time**, in business as in raising a child.
- The first item at every meeting is important. The one always postponed isn't.

### One bank's way of working
*Source: Accelerate*

- Steve Bell and Karen Whitley Bell describe ING Netherlands, where Jannes Smit ran IT for internet banking.
- **Goals on the walls.** A room called an **Obeya** shows strategy, performance, the portfolio and leaders' own actions, with problems in red. Anyone may look.
- **Problems travel both ways.** At a daily fifteen-minute stand-up, problems are noted and passed on, not solved. The answer comes back by the same route, and the problem stays on the board until then. This is called **catchball**.
- **Structure by customer, learning by discipline.** People work in small mixed teams (squads) inside a line of business (a tribe), and also belong to a group for their own discipline (a chapter).
- **Problems are studied first.** Gather people who know the problem, examine the present state, form a hypothesis, decide how to measure it, and test. If it works, it becomes the standard until someone finds better.
- **Deep before wide.** Everyone wanted the visual walls. The coaches resisted hurrying, because walls without learning are decoration.
- **Leaders ask.** "Help me understand the problem" and "What can I do to support you?", not "Why isn't this done?"
- **Three jobs for everyone:** do the work, improve the work, develop the people.
- **Quality under pressure.** Told to become twice as effective, with a hard deadline, Smit said that if the quality isn't there, don't release, and he'd cover their backs. A young engineer said this made them feel they *owned* quality.
- **It began with the managers.** For several weeks they recorded how they spent their time. It was uncomfortable, and it freed 10 percent of it.
- *Note:* this is one admired company, described by its own coaches, with no measurements before and after. Read it as a picture, not as proof.

### The 24 capabilities as a menu
*Source: Accelerate*

| Area | Capabilities |
|---|---|
| Continuous delivery | Version control for everything, deployment automation, continuous integration, trunk-based development, test automation, test data management, security built in, continuous delivery itself |
| Architecture | Loose coupling, teams that choose their own tools |
| Product and process | Customer feedback, visible flow of work, small batches, team experimentation |
| Management and monitoring | Lightweight change approval, monitoring that informs business decisions, proactive alerts, WIP limits, visual displays |
| Culture | Open flow of information, support for learning, collaboration among teams, meaningful work with the resources to do it, transformational leadership |

- Use it as a menu, not a checklist. Name the outcome that hurts, and pick the weakest capability behind it. Loose coupling is a good first suspect.

### How to begin
*All three books*

- **Start small.** *Flow* recommends introducing its ideas the way they recommend: in small batches. *Modern* suggests one willing team that publishes what it learns.
- **Don't copy a model.** You can copy every component of a well-designed radio and still know nothing about radio design. Copy the reasoning of good companies, not their visible habits.
- **Don't hand it to a consulting firm.** Develop your own coaches.
- **Don't wait for proof.** American industry waited thirty to forty years before adopting lean.
- **Be patient.** The present way of working took years to form.

### The short version

- Weak leadership can stop you. Strong leadership alone can't carry you.
- Your calendar is your real strategy document.
- Change begins with the leader's own habits.

### Recall questions

- Name the five things good leaders do.
- What did the top 10 percent result show?
- Why is copying a successful company a poor plan?

### Try this

- Look at last week's calendar. Which priorities would a stranger deduce from it?
- In your next one-to-one, ask only questions that begin with "Help me understand".

# How Strong Is the Evidence?

> The three books support their advice in different ways. How much weight can each one bear?

### Three kinds of support
*All three books*

- ***Flow* reasons from mathematics.** That heavy load plus variable work means long waits isn't a matter of opinion. How closely your team resembles the model is.
- ***Modern* reasons from experience.** Many examples come from one exceptional team at a financial exchange. They show what's possible, not what's typical.
- ***Accelerate* reasons from surveys.** It can show that things go together across many organizations. It can't show that one caused the other.
- The case is strongest where all three meet: **small batches, loose coupling, fast feedback and local decisions**. A mechanism, a worked example and a pattern in the data point the same way.

### What a survey can and can't show
*Source: Accelerate*

- The authors use a ladder of six kinds of analysis: descriptive, exploratory, inferential, predictive, causal and mechanistic. Theirs stops at the **third**. They state a hypothesis from theory first, then test whether the data agrees.
- Whenever the book says that something **drives** or **impacts** something else, this is what it means.
- It doesn't rule out the reverse direction, or a hidden third factor such as money or talent.
- Each year's survey asked different people, so it can't show **a team improving after adopting a practice**.
- Respondents came from the authors' own mailing lists, from a sponsor that sells automation tools, and from people passing it on. They were already interested in the subject.
- The combined "software delivery performance" score uses only lead time, deployment frequency and time to restore. **Change fail rate didn't fit the statistics** and was left out, though it's strongly correlated with the rest.
- The book doesn't say **how strong** each effect is. If 24 capabilities matter, you'd want to know which matter most.

### Why ask people at all?
*Source: Accelerate*

- Engineers trust logs more than opinions. Yet everyone has seen bad data from a system.
- Forsgren once tuned storage systems at IBM. All the logs said the box was fast, and customers complained. The fault was in the **interface**, which nobody had instrumented.
- Tools can count what's *in* version control. They can't tell you what *isn't*.
- So use both: systems for what happened, and people for why. When users and dashboards disagree, look at the boundary.
- **Ask well.** One idea per question, no leading words, and several questions for anything you can't see directly, such as culture. If their answers stop moving together, find out why.

### When one idea turned out to be two
*Source: Accelerate*

- Five statements about failure alerts seemed to measure one thing in a pilot with about 20 people. The full data showed **two**: notice from *people* (customers, the operations centre) and notice from *systems* (logs, thresholds, rates of change).
- Only the second, **proactive notification**, predicted delivery performance.
- The lesson applies to system data too. Every measure is a stand-in, so use several and check them again from time to time.
- Applied example (not from the book): don't judge developer experience by build time alone. Combine build time, waiting for review and a short question on friction. If they stop moving together, ask why.

![The model in Accelerate, simplified. Leaders support practices. Practices and continuous delivery predict culture, delivery performance and less burnout. Those predict organizational results, and delivery performance also feeds back into practices. Arrows mean "predicts", not "causes".](./images/predicts.png)

### Recall questions

- Where do the three kinds of support agree?
- What would be needed to show that a practice *causes* better performance?
- What did the IBM story teach?

# Is it true? What of it?

## Where the books are right

### The diagnosis
*Both core books*

- Treating discovery as production explains a great deal of failure in software, and why "engineering" became a bad word.

### Waiting is the hidden cost
*Source: Flow*

- Cost of delay turns arguments about priority into arithmetic. Few ideas in management offer as much for so little work.

### Process and design belong together
*Source: Modern*

- Many books teach one *or* the other. Small steps are impossible in tangled code, and clean code decays without fast feedback.

### Speed and safety aren't opposites
*All three books*

- One gives the mechanism, one the practice, and one the data.

### They report awkward results
*Source: Accelerate*

- The dip in the middle, limits that do little alone, and inspiring leaders without results are all printed. That makes the rest more believable.

## Where they fall short

### Corrections to remember
- **Halving transaction cost** cuts the best total cost by about 29 percent, not by half (*Flow*).
- **A 10 percent error in batch size** costs about half of one percent, not 2 to 3 (*Flow*).
- **"Exponential"** is used in *Flow* for anything that grows quickly. The queueing curve is hyperbolic.
- **A defect reduction of 250 percent**, cited in *Modern*, is impossible as stated.
- **Several stories in *Modern*** don't hold up, including interchangeable rifle parts in the Civil War and the Wright brothers' "first" wind tunnel. I left them out.
- ***Accelerate* contradicts itself on approval boards.** One chapter says that having one doesn't predict performance, and a later one says that external approval goes with lower performance. The later account is more detailed.

### Weak steps in the arguments
- **No true TDD.** *Modern* answers failed attempts by saying that they weren't really doing it. That can't be tested, which sits oddly beside its praise of falsification. Studies of test-first development are mixed. `[P]`
- **Only two strategies.** "Together or fully apart" is a useful extreme, not a complete list.
- **Independence is assumed.** *Flow* relies on it for backups, repeated reviews and pooled demand. Real failures tend to arrive together.
- **From prediction to cause.** *Accelerate* explains the limit honestly in one chapter and forgets it in others.
- **Survey numbers in *Flow*** come from people who attended the author's courses. They illustrate, and don't represent the industry.

### What all three leave out
- **How to choose what to build.** They improve the flow of ideas, and say less about whether an idea is worth having.
- **Legacy systems.** Most teams don't begin with clean code. *Working Effectively with Legacy Code* fills that gap.
- **The cost of the recommended style:** eventual consistency, tracing through events, and the upkeep of adapters.
- **People who lose something.** Status, job security and local targets get little attention.

### Incentives
- Farley and Reinertsen sell training and advice on these subjects. The *Accelerate* authors had a consultancy, books and conferences built on theirs. None of that makes them wrong, but each has a reason to describe ordinary practice as badly as possible.

### Where the advice breaks

| Situation | How well it fits |
|---|---|
| Product with several teams and long waits | Very well. This is the home ground of all three |
| One small team, one system | Take small batches, a WIP limit and fast tests. Skip microservices and most of the management advice |
| Legacy code without tests | The goals fit, but the path has to come from elsewhere |
| Regulated or safety-critical work | The flow advice fits. Don't let price alone decide on safety |
| Hardware, embedded or app-store releases | The principles hold, and frequency is limited by things you don't control |
| Work with a fixed legal date | Rank by date and risk, not by cost of delay ÷ duration |
| Throwaway prototype | Lightly. Learn and delete it |
| AI features with varying output | The experimental half fits very well. "Same result every time" becomes "within bounds, over many runs" |

## Why this matters more with AI
*Not from the books*

- These books came before coding assistants were common. The argument has become stronger since.
- When code is cheap to produce, writing it is no longer the queue. **Review, testing and deciding** are. A team that generates more changes without speeding those up has only moved the wait, and made it longer.
- DORA's [2025 report](https://services.google.com/fh/files/misc/2025_state_of_ai_assisted_software_development.pdf) fits that picture. AI adoption was linked to higher delivery throughput, and still to **more instability**. The authors suspect that the systems around the code haven't caught up.
- The advice carries over almost unchanged:
    - keep generated changes small enough to review properly;
    - let tests act as the referee, and write down expected behaviour first;
    - use a different reviewer from the author, because a second look by the same model tends to miss the same things;
    - keep boundaries clear, so that a wrong change stays local;
    - limit how many generated changes may wait for review.

## What to do first

- **Week 1: see it.** Count everything started and not finished, and divide by what you finish in a week. Work out your four delivery measures roughly, plus the time from idea to first commit.
- **Week 2: price it.** Estimate the cost of delay for one item. Ask three people separately.
- **Week 3: find the longest wait** between commit and "we would deploy this". Remove that one, and nothing else.
- **Week 4: limit it.** Set a WIP limit near today's average, with two agreed responses.
- **Then make steps smaller.** Find your largest batch and its transaction cost. Reduce the cost first, then the batch.
- **Then loosen the design.** Take the dependency that most often stops a team from releasing alone, and put a port in front of it.
- **All along:** treat a painful test as design feedback, and write down what you expect before you check.
- **Warn people about the dip.** Some measures may get worse before they get better.

### Habits worth keeping
- Look at the *oldest* open item every week, not only the newest.
- Ask of every outside approval what it has caught.
- Before starting something, finish something.
- For any new tool or process, ask whether it speeds up learning or reduces complexity. If it does neither, let it go.

## Connections to other notes

### [Architecture That Survives Change](../architecture-survive-change/)
- That post explains how to choose a structure and protect it with automated checks. This one explains *why* changeability is worth paying for.
- An **architecture quantum** there, the smallest part that can run independently, is close to the honest scope of a pipeline here. **Fitness function** is used more broadly here, for any signal of closer or further.

### [Listen to tests](../listen-to-tests/)
- "A test that's hard to write is telling you something about the design" is one idea in this post. That one is a catalogue of what the test may be saying, and what to do about it.

### [Prove Your AI Works](../prove-your-ai-works/)
- An evaluation set is *Modern*'s experiment with statistics added. A body of tests as recorded knowledge is also the case for building that set before tuning a prompt.

### [Growing object-oriented software, guided by tests](../growing-object-orented-guided-by-tests-summary/)
- The fuller treatment of tests as a design technique, with roles and mocks used on purpose.

### [Domain-driven design](../domain-driven-design-summary/)
- The source of bounded context, ubiquitous language and translation at boundaries, which *Modern* uses to decide what belongs together.

### [Why most ideas fail](../right-it-why-ideas-fail/)
- It takes up the question these three leave open: how to test whether something is worth building before you build it.

### [Margin of safety](../margin-of-safety-summary/)
- Limited loss, open gain and several independent positions: *Make Uncertainty Pay* in another field. Ignoring sunk costs belongs to both as well.

## Glossary

- **Adapter** — code that translates between your model and someone else's.
- **Asymmetric payoff** — gains and losses of different size, which can make uncertainty profitable.
- **Batch size** — the amount of work moved or processed together.
- **Bounded context** — a part of a system within which terms have one consistent meaning.
- **Cadence** — a regular rhythm that makes events predictable.
- **Capability** — something an organization can do and keep improving, as opposed to a level it reaches.
- **Catchball** — passing problems and answers up, down and across at a regular rhythm.
- **Change failure rate** — the share of production changes that cause trouble or need repair.
- **Cohesion** — how strongly the contents of a module belong together.
- **Congestion** — high load with low output.
- **Continuous delivery** — keeping software always ready to release.
- **Continuous integration** — merging everyone's work to a shared mainline at least daily, with automatic checks.
- **Cost of delay** — value lost per unit of time by being late.
- **Coupling** — the degree to which one part must change because another did.
- **Cumulative flow diagram** — total arrivals and departures over time, showing queue, wait, demand and capacity.
- **Decision rule** — a published trade-off that anyone may apply.
- **Dependency injection** — supplying what code needs, instead of letting it create that itself.
- **Deployable / releasable** — safe to put into production / complete enough to offer to users.
- **Deployment pipeline** — the automated path from commit to a definite answer about deployability.
- **DIP turns** — revenue divided by design-in-process inventory, meaning unfinished development work.
- **Empiricism** — preferring evidence from reality over reasoning, intuition or authority.
- **Essential / accidental complexity** — difficulty that belongs to the problem / difficulty caused by using computers.
- **Failure demand** — work created by not getting it right earlier.
- **Fuzzy front end** — the time between having an idea and starting to build it.
- **Generative / bureaucratic / pathological** — cultures centred on mission / rules / power.
- **Inverse Conway maneuver** — arranging teams to obtain the architecture you want.
- **J-curve** — a dip in results before improvement.
- **Kanban** — a system of local limits on work in process.
- **Little's Formula** — average wait equals average queue divided by processing rate.
- **Main effort** — the one place that gets full support.
- **Mission order** — end state and purpose, with few constraints on method.
- **OODA loop** — observe, orient, decide, act.
- **Port** — the point, expressed in your own terms, where your code meets something outside.
- **Queue** — waiting work.
- **Shift left** — bringing a concern such as security earlier into the work.
- **Stability / throughput** — the quality of delivered changes / the efficiency of delivering them.
- **T-shaped person** — deep in one skill, and broad in others.
- **Transaction cost** — the fixed cost of moving one batch.
- **Transport batch** — the amount handed to the next step at once.
- **Trunk-based development** — everyone integrates into one main branch at least daily.
- **Weighted shortest job first** — ranking by cost of delay divided by duration.
- **WIP limit** — a cap on unfinished work.
- **YAGNI** — "you ain't gonna need it". Build for the present problem.
- **Zombie project** — not good enough to fund, and not dead enough to remove.

## People and references

### Authors
- **David Farley** — also co-wrote *Continuous Delivery* with Jez Humble.
- **Donald G. Reinertsen** — has written about cost of delay since 1983.
- **Nicole Forsgren** — led the research design. **Jez Humble** co-wrote *Continuous Delivery*, and **Gene Kim** co-wrote *The Phoenix Project*. **Steve Bell and Karen Whitley Bell** wrote the ING chapter.

### Ideas they build on
- **Fred Brooks** — team size, and essential against accidental complexity.
- **Kent Beck** — test-driven development and Extreme Programming.
- **W. Edwards Deming** — build quality in, and drive out fear.
- **Eric Evans** — domain-driven design.
- **Michael Nygard** — kinds of coupling.
- **Melvin Conway** — systems mirror communication.
- **Ron Westrum** — types of organizational culture.
- **Christina Maslach** — causes of burnout.
- **John Shook** — changing culture by changing behaviour.
- **A. K. Erlang** — queueing theory. **John D. C. Little** — the formula named after him.
- **Shigeo Shingo** — quick changeovers.
- **Eli Goldratt** — the Theory of Constraints.
- **John Boyd** — the OODA loop.
- **Margaret Hamilton** — the Apollo flight software.
- **Richard Feynman and David Deutsch** — science as a way of not fooling yourself.

### Further reading
- *Continuous Delivery* and *The DevOps Handbook* — the how-to that these three leave out.
- *Working Effectively with Legacy Code* (Michael Feathers) — how to start from tangled code.
- *A Philosophy of Software Design* (John Ousterhout) — a good counterweight to *Modern* on small methods and test-first work.
- *Team Topologies* (Matthew Skelton and Manuel Pais) — team boundaries in more depth.
- [DORA](https://dora.dev/) — the continuing research, with current definitions of the measures.
