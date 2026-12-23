---
title: "Architecture That Survives Change"
author: "Mark Richards, Neal Ford, Rebecca Parsons, Patrick Kua and Pramod Sadalage"
date: "2026-12-23"
description: "How to choose a software architecture and keep it healthy while everything changes: lessons from Fundamentals of Software Architecture and Building Evolutionary Architectures"
tags: ["book", "software-architecture", "fitness-functions"]
---

# Architecture That Survives Change

**How to choose a structure and keep it healthy, drawn from two books**

- ***Fundamentals of Software Architecture: A Modern Engineering Approach***, second edition — Mark Richards and Neal Ford (2025). Called *Fundamentals* below.
- ***Building Evolutionary Architectures***, second edition — Neal Ford, Rebecca Parsons, Patrick Kua and Pramod Sadalage (2023). Called *Evolutionary* below.

**Language:** English · source: PDF text and figures of both books

**How to read it:**
- Ideas covered by both books are explained once and marked *Both books*. Everything else names its source, either under the chapter title or under the section heading. "The book" always means that source.
- *Note:* marks a reaction to the authors. Applied examples are marked as not from the books.
- The diagrams and code are original too, drawn and written for these notes to illustrate the ideas.

# The two books as a whole

## What each book is for
- Both are **practical** books with a theoretical backbone, written for developers moving towards architecture, "accidental" architects and practising ones.
- *Fundamentals* teaches how to **choose** a structure: find what the system must be good at, divide it into components, pick the style whose strengths fit, record why, and lead people to build it.
- *Evolutionary* teaches how to **keep** it: protect each important quality with an automated check, change in small releasable steps, and hold coupling, including data coupling, inside tight boundaries.

## The combined argument in brief
- Architecture is the continual analysis of **trade-offs in a specific context**. No style is best, so the goal is the **least worst** set of trade-offs.
- That choice starts to decay on the day it is made. **Fitness functions** turn its important qualities into checks that can fail, so the system can change without losing them.
- What decides how cheaply it can change is **coupling**: its kind, its distance and its reach, whatever the style is called.

## The questions they answer together
- **Main question:** how do we make sound structural decisions when nothing is free and much is unknown, and how do we keep them sound while everything changes?
- Which qualities matter for this system, and how are they found and measured?
- How should behaviour and data be divided, and how does coupling limit that division?
- What does each named style offer, and what does it cost?
- How do you tell, objectively, whether a change made the architecture worse?
- Which engineering practices make small, safe steps possible, in code and in the database?
- How are decisions recorded, risks exposed and structures drawn?
- How do you begin with a system that already exists?
- How do teams, budgets, culture and leadership help or block all this?

## How these notes are arranged
- **Foundations** builds the shared vocabulary: why architecture evolves, the laws, characteristics, modularity, quanta and components.
- **Protecting the architecture** covers measurement, fitness functions, automated governance and incremental change.
- **Architecture styles** describes nine styles under the same headings, then shows how to choose among them and which patterns complement them.
- **Data** treats the dimension most often forgotten.
- **Decisions, risk and diagrams** covers recording and communicating.
- **Changing real systems** covers migration, traps and the points where architecture meets everything else.
- **People** covers teams, leadership and organisational change.

## Where the two books agree, and where they differ

| Topic | *Fundamentals* | *Evolutionary* | How they fit |
|---|---|---|---|
| Core activity | Analysing trade-offs | Guiding change | The first chooses the target, the second holds it |
| Fitness functions | One governance tool among several | The central idea, with a full taxonomy | Use the first for the concept and the second for practice |
| Architecture quantum | Low static coupling outside; helps choose monolith or distribution | High static coupling inside; sets the smallest possible change | Two views of one boundary |
| Reuse | Decoupling and heavy reuse cannot both be had | Abstraction plus low volatility can satisfy both | Share stable plumbing, duplicate domain concepts |
| "Nonfunctional requirements" | A term to avoid | An acceptable synonym | Agree on a name locally and move on |
| Recording decisions | Decision records capture *why* | Checks prove the decision *still holds* | A record's compliance section should name its fitness function |
| Best practices | Distrusted | Distrusted, though Continuous Delivery is close to an axiom | Ask in which context the advice holds |
| Data | One heading in each style | Its own chapter, down to migrations | Choose the topology with the first, evolve it with the second |

## Key terms
- **Architecture characteristic** — a quality the system must have, such as scalability, that influences its structure and is critical to success.
- **Logical component** — a building block of behaviour, considered separately from how it is deployed.
- **Architecture style** — a named overall structure with known trade-offs. A **pattern** solves a narrower problem inside a style.
- **Architecture quantum** — the smallest part that can run independently, database included.
- **Connascence** — two parts are connascent if changing one requires changing the other.
- **Evolutionary architecture** — one that supports guided, incremental change across multiple dimensions.
- **Fitness function** — any mechanism that objectively assesses an architecture characteristic.
- **Evolvability** — a meta-characteristic that protects the others as the system changes.
- **Architectural Decision Record (ADR)** — a short document capturing one decision, its context and its consequences.

# Foundations

The shared vocabulary: what architecture is, why it moves, and the terms needed to reason about it.

## Why Architecture Has to Evolve

> Why did anyone need to argue that architecture can change, and what makes it decay if nobody guides it? This chapter sets the scene for both books.

### Architecture is a product of its moment
*Both books*

- **Dynamic equilibrium** — the ecosystem of tools, frameworks and practices looks balanced at any instant but never stops moving. The picture is a unicyclist carrying boxes while more boxes are thrown on.
- Mathematics can build on permanent **axioms**. Software cannot, because the ground under its assumptions keeps shifting. Questioning inherited assumptions is therefore part of the architect's duty.
- Decisions make sense only against the constraints of their time. Late twentieth-century architecture shared resources carefully, because operating systems, application servers and database servers were all commercial products.
- Both books tell the same story about microservices, set in slightly different years:
    - In 2000 or 2002, an architect asks operations for dozens of machines, each with its own licences, plus separate database servers.
    - The answer is no, and rightly so. The idea was sound, but the ecosystem could not support it.
- Big shifts are built from small steps. Containers arrived like this:
    1. Commercial operating systems forced careful sharing.
    2. Linux became good enough, removing the licence cost.
    3. Puppet and Chef automated provisioning, removing much of the operating cost.
    4. With a free and widespread base, a common portable format followed: Docker. Kubernetes then went from non-existent to having its own conferences within about a decade.
- Styles emerge the same way. Many teams combined new capabilities, and the result later got the name microservices. No committee designed it.
- A static five-year plan will be overtaken before it ends.
- Continuous Delivery was such an upset: it brought operations into development and changed what a change means. The arrival of a shift is hard to predict, even though each step looks logical afterwards.
- The 2002 request in *Fundamentals* is concrete: 50 Windows licences, 30 application-server licences and at least 50 database licences. Open source and DevOps automation removed those costs, and only then did the style become reasonable.
- Applied example (not from the books): before calling a legacy shared database "bad design", ask what a second licence, backup job and DBA would have cost when it was built.
- Applied example (not from the books): a rule like "never put business logic behind a network call, it is too slow" may rest on measurements from old hardware. Measure again before citing it in a review.

### "The parts that are hard to change" became a self-fulfilling prophecy
*Both books*

- Architecture was long defined, half jokingly, as whatever is hard to change later. People expected difficulty, and so never designed it away.
- Microservices undermined the definition by making change itself a design goal. The alternative is to treat **ease of change as a principle** of the architecture.
- Long plans were partly a financial response to expensive change. The path from Extreme Programming through continuous delivery to DevOps, containers and cloud resources has weakened that reason.
- We know change will come, but not when, or which changes will last.
- *Note:* automation lowers the cost of change without removing it. Public contracts, existing data and user habits stay expensive however good the pipeline is.
- *Note:* the old definition still works as a diagnostic. *Fundamentals* itself uses the effort of changing a decision as one test of whether it is architectural.

### Martin Fowler: architecture as a continuing effort
*Source: Evolutionary*

- The older ideal, borrowed from construction, was an architecture finished before coding and never altered, because rework was expensive.
- Agile methods broke the premise beneath it. If requirements cannot be fixed in advance, neither can the structure derived from them.
- Fowler rejects the opposite extreme too. Architecture is too important for chance, so it becomes **constant work done close to the programming**, reacting to new requirements and to what the code teaches.
- His core recipe is small changes plus **feedback loops**, made practical by Continuous Delivery.
- He singles out two themes to watch: long-lived **data**, which is often neglected, and **Conway's Law**, the pull of team structure on system structure.

### Mark Richards: the building metaphor has expired
*Source: Evolutionary*

- Comparing software to a building still helps explain structure to non-technical people: walls and rooms resemble databases, services and protocols.
- The comparison fails on change. Businesses merge, acquire, cut costs and reorganise, and technology shifts just as fast, so architecture must be **malleable**.
- Book example: after a large acquisition, the acquirer's main systems must take on many more customers and new business functions at once.
- *Note:* Richards co-wrote *Fundamentals* with Neal Ford, which is why the two books share so much vocabulary.

### From heresy to normal practice
*Source: Evolutionary*

- After one of Rebecca Parsons's early talks, a listener accused her of professional irresponsibility for saying architecture could change.
- When the first edition appeared, few tools supported the ideas. The second edition can show many more.

### From craft towards engineering
*Source: Fundamentals*

- The subtitle promises "a modern engineering approach". **Engineering** here means repeatability, rigour and analysis, as opposed to one-off artisanal work.
- The authors admit that software is far behind older engineering disciplines, but credit Agile engineering practices with real progress.
- Their method is to avoid declaring technologies good or bad, and to analyse trade-offs instead.

### Why software decays
*Source: Evolutionary*

- **Bit rot** — the slow loss of quality, or of the ability to respond to change, that eventually makes software faulty.
- Two forces drive it:
    - **Too many moving parts.** Systems hold thousands or millions of pieces, and changes combine in unforeseen ways. Manual policing cannot keep up.
    - **An unstable environment.** Tools, frameworks and practices keep shifting underneath.
- Applied example (not from the books): a convention checked only in code review works for five developers. With thirty developers and AI-generated pull requests, reviewers miss it within weeks.

### Why "evolutionary" and not another word
*Source: Evolutionary*

- *Incremental, continual, agile, reactive* and *emergent* all suggest change, but say nothing about the intended shape. "Guided" supplies it.
- *Adaptable* suggests patching something until it works, which piles up **accidental complexity**. The authors want genuine change that keeps the system fit for its purpose.

### Why not emergent architecture
*Source: Evolutionary*

- Whether you can start coding and let structure appear depends on the problem. A dog house needs no architect; a 50-floor office building does.
- A small catalogue for few users needs little planning. Strict performance for a large audience needs a lot.
- Two objections to emergence: something must exist to build upon, and there is no ideal end point to converge on, only different trade-offs.
- The purpose of agile architecture, in the authors' phrase, is "no useless architecture".
- Every serious system is complex in its own way, so a style is a **starting point** and each system ends up unlike any other.
- The practical aim is enough structure and governance for long-term goals, without needless formality.
- *Note:* design inside a component can still emerge through refactoring. The argument concerns the larger scaffold, and the line between the two is a spectrum.

### In my own words
- Architectural knowledge has a shelf life, so the durable skill is analysis.
- *Fundamentals* aims to replace opinions about technology with comparable, contextual evaluation.
- Reading it will not make anyone an architect overnight; it supplies vocabulary and method.
- The opposite of a frozen plan is steady steering, not the absence of a plan.
- Automation changed the economics: when change is cheap, planning for permanence stops making sense.
- Engineering practice and structure are separate levers, and both are needed.

### Recall questions
- Why do the authors think software cannot rest on permanent axioms?
- What broke the "hard to change later" definition of architecture?
- What does "engineering" add to "craft"?
- Which assumption of preplanned architecture did agile methods undermine?
- Where does the building metaphor still help, and where does it mislead?
- What distinguishes the mechanics of evolution from the structure of evolution?

### Try this / Connect it
- List three rules your team treats as axioms. For each, write down the year it was adopted and what has changed since.
- Pick a decision in your system that everyone calls permanent. Ask whether it is hard to change by nature or only because changing it is not automated.

## What Software Architecture Is

> What is an architecture made of, and what does it mean for one to be evolutionary? *Fundamentals* gives the parts; *Evolutionary* adds the dimension of time.

### The four dimensions of an architecture
*Source: Fundamentals*

- **Architecture characteristics** — the "-ilities" such as availability, scalability and testability. They set the criteria for success, apart from the features themselves.
- **Logical components** — the domains, entities and workflows that give the system its behaviour.
- **Architecture style** — the named overall structure chosen as the easiest starting point for meeting those characteristics and components.
- **Architecture decisions** — rules about what construction is allowed and what is not.
- The order matters: analyse characteristics and components first, choose the style next, then justify and constrain with decisions.
- *Note:* the wording that characteristics cover "what the system should do" is confusing, since that normally describes behaviour. Read it as "what the system must be capable of".

![Characteristics and logical components lead to a style, the style leads to decisions, and fitness functions keep the decisions true. A failed check sends you back to the characteristics.](./images/four-dimensions.png)

### Two halves of structural design
*Both books*

- **Domain requirements** — the problem that motivates the software. **Logical component design** organises this behaviour.
- **Architecture characteristics** — the capabilities it needs in order to succeed, such as scale, performance and modularity. **Characteristics analysis** finds them.
- Other names are nonfunctional requirements, quality attributes and cross-cutting requirements. *Evolutionary* treats them as synonyms; *Fundamentals* objects to "nonfunctional", as explained in "Architectural Characteristics Defined".
- The two analyses may be done in either order or in parallel, but must meet before a structure is chosen.
- Both books draw the requirements surrounded by the same six competing concerns: auditability, data, security, performance, legality and scalability. *Evolutionary* adds a fitness function guarding each one.
- Unit tests already protect the domain half. The characteristics need **equivalent protection**, since they change at a different pace and for different reasons, such as a company-wide decision to switch databases.
- In *Evolutionary*, an **architect** is anyone who makes architectural decisions, whatever their title.

### An architecture decision is a constraint
*Source: Fundamentals*

- Book example: in a layered system, only the business and services layers may touch the database; the presentation layer may not.
- Such a decision tells teams what is permitted, and its value depends on being followed (see compliance below).
- Applied example (not from the books): "API controllers never reference the ORM context directly" is an architecture decision. A dependency test in the build can enforce it.

### The definition
*Source: Evolutionary*

- An evolutionary architecture "supports guided, incremental change across multiple dimensions."
- Each of its three parts answers a different question: *guided* (towards what?), *incremental* (how?) and *multiple dimensions* (of what?).

### Guided: fitness functions
*Source: Evolutionary*

- **Fitness function** — a term from evolutionary computing, where it scores how close each candidate solution comes to the goal.
- For architecture, it is an objective check of whether a change moves the system away from a characteristic that matters. Metrics, tests and other verification tools all qualify.
- The gain is twofold: undesirable drift is caught, and the basis for decisions becomes **explicit and testable**.
- The authors stress that this is not a licence for uncontrolled change. It balances speed with rigour.
- Applied example (not from the books): "the API must stay fast" becomes "the build fails if the 95th-percentile response of the search endpoint exceeds 300 ms in the load stage".

### Incremental: small steps in building and deploying
*Source: Evolutionary*

- **Incremental change** has two sides: a small scope of change during development, and a modular, decoupled mapping of business features for deployment.
- Book example, the star-rating service at PenultimateWidgets:
    1. Several parts of the business share one service for rating things with stars.
    2. Its team releases a version supporting half stars **beside** the old one.
    3. Consumers migrate when it suits them.
    4. Operations monitors the routes between services. When nobody has called the old version for a set time, it is removed automatically.
- Coexistence removes the coordinated switch, and automatic removal prevents old versions from accumulating.
- Applied example (not from the books): run `/v1` and `/v2` of an endpoint together, log callers per version, and delete `/v1` after 30 days without traffic.
- *Note:* removal by silence is risky for rare callers. A year-end job may be quiet for eleven months, so the interval should be longer than the slowest business cycle.

### Multiple dimensions
*Source: Evolutionary*

- Donella Meadows supplies the framing: system boundaries depend on what you are discussing.
- Architects tend to watch only how software components fit together. Physics made a similar journey, from isolated phenomena to relativity.
- **Architectural dimension** — a deliberate partition of the system from one point of view. It covers the usual "-ilities" and anything else that contributes to building software.
- Four common dimensions:
    - **Technical** — frameworks, libraries and languages.
    - **Data** — schemas, table layouts and optimisation.
    - **Security** — policies, guidelines and tools that reveal weaknesses.
    - **Operational/system** — how the software maps onto servers, clusters and cloud resources.
- To judge **evolvability**, ask how each dimension reacts to a change.
- One illustration surrounds the requirements with auditability, data, security, performance, legality and scalability, each guarded by its own fitness functions.
- Applied example (not from the books): renaming a customer field is trivial in code. Check it also against the schema, the audit log, the access policy and the nightly export.
- Coupling between teams matters too, and returns throughout the book.

### Preventing erosion: evolvability as a meta-characteristic
*Source: Evolutionary*

- Book example: a layered system isolates change. Reporting developers ask to read the database straight from the presentation layer for speed. Each exception adds coupling until the layers no longer isolate anything.
- **Evolvability is a meta-characteristic**: a wrapper protecting all the others. Building for scalability is not enough unless scalability also survives change.
- This overlaps strongly with **architectural governance**, the principles for design, quality and security. The same mechanisms automate both.

### In my own words
- Decide which qualities must survive, automate the check for each, and then change freely in small steps.
- A quality without a check is only a hope.
- Two versions living together for a while often cost less than one perfectly coordinated release.
- Data, security and operations evolve as well, and can block a change the code would allow.
- Evolution needs direction, which is what separates it from drift.

### Recall questions
- State the definition of evolutionary architecture and explain each of its three parts.
- Why do the authors call evolvability a meta-characteristic?
- How did the star-rating team avoid a coordinated release, and what cleaned up afterwards?
- Name the four common dimensions and one change that would affect all of them.
- Why do the authors prefer "evolutionary" to "adaptable" and "emergent"?

### Try this / Connect it
- Write down the three qualities your system must not lose. Beside each, name the check that would notice. An empty space is your first fitness function.
- Find an exception that was granted "just this once" and count how often it has since been copied.
- Take one decision your team calls "architectural" and check that every option had a significant trade-off. If one option was free, it was not an architectural decision, or a trade-off is still hidden.

## The Laws of Software Architecture

> Is anything universally true about architecture? Three laws turn "it depends" into a procedure: list the factors, compare, then weight them for the context.

### The three laws
*Source: Fundamentals*

- The authors of *Fundamentals* hoped to find 10 or 15 universal truths. The first edition yielded two, and the second edition added one.
- **First law: everything in software architecture is a trade-off.**
    - **First corollary** — if a choice seems free of trade-offs, you have probably not found them yet.
    - **Second corollary** — the analysis cannot be done once and reused forever. Dozens or hundreds of variables shape a decision, including budget, experience, team topology and schedule, and small differences can flip the result. The authors call this job security.
    - Book example: teams that standardised on choreography for every distributed workflow found it excellent in some cases and disastrous in others.
- **Second law: why matters more than how.**
    - An experienced architect can work out how an unfamiliar system functions. The alternatives that lost, and the compromises that were known, are usually invisible.
    - Use diagrams for the how and **architecture decision records** for the why. The future architect who needs them may be you.
- **Third law: most decisions sit on a spectrum between extremes.**
    - Architecture versus design, orchestration versus choreography, and queues versus topics all resist crisp definitions because their criteria are not binary.
    - It yields a test used in both books: a decision is **architectural** when each option carries significant trade-offs.
    - Uncertainty has two sources. Information is incomplete, and even full information might not produce a clear winner.
- Applied example (not from the books): "always use a cache" looks free until you list invalidation, stale reads, warm-up and one more thing to operate.

### Be an arbiter, not an evangelist
*Source: Fundamentals*

- The architect's real work is trade-off analysis. Hoping for a silver bullet leads to disappointment, and architects get blamed for bad decisions more often than praised for good ones.
- Two reasons to avoid **evangelism**:
    - Today's best practice tends to become tomorrow's antipattern. If your reputation is tied to a solution, it falls when the solution does.
    - Decision makers value sober objectivity over enthusiasm, particularly when the stakes are high.
- Applied example (not from the books): in a design review, present the case against your preferred option first. If you cannot make that case, the analysis is not finished.

### Worked example: shared library or shared service?
*Source: Fundamentals*

- The question: common behaviour is needed across distributed services. Compile it into each service, or call it at runtime?
- "It depends" is only the opening. The useful question is **depends on what?**

| Factor | Better option | Why |
|---|---|---|
| Heterogeneous code | Service | Callers only need the network; a library needs a synchronised version per platform |
| High code volatility | Service | One deployment updates everyone; a library forces every consumer to rebuild and redeploy |
| Versioning changes | Library | Version differences are settled at compile time, not at runtime |
| Overall change risk | Library | Compilation catches breakage that a changed service reveals only when called |
| Performance | Library | In-process calls avoid network latency |
| Fault tolerance | Library | No runtime dependency on another service or the network |
| Scalability | Library | Latency between services limits throughput |

- The library wins five to two on a raw count. "The Out of Context antipattern" shows why the count alone does not decide.
- *Note:* performance, fault tolerance and scalability all follow from the same cause, the network call. Counting them separately triples the weight of one fact, which is another reason to distrust tallies.

### Worked example: queues or topics?
*Source: Fundamentals*

- The scenario: a trading service must tell notification and analytics services about trades.
- **Queue** — point-to-point. The sender posts a separate message for each known consumer.
- **Topic** — broadcast. The sender posts once and any subscriber receives it.

| Concern | Queue | Topic |
|---|---|---|
| Message content | Can differ per consumer | Same for everyone, risking **stamp coupling** (consumers receive more data than they need) |
| Coupling | Higher: sender knows every consumer | Low: sender does not know or care |
| Extensibility | Poor: adding compliance means changing the sender | Strong: the new consumer simply subscribes |
| Security | Better: hard to listen in unnoticed | Weaker: every subscriber sees the whole message |
| Monitoring and scaling | Each queue handled independently | Not possible per consumer |
| Infrastructure | More to run | Less |

- The table does not answer the question; organisational goals do. Security first suggests queues, while rapid growth with many interested services suggests topics.
- *Note:* the book's printed table for queues has its last row reversed: "less extensible" appears as an advantage and "good support for extensibility" as a disadvantage. The surrounding prose makes clear that queues are the less extensible option.
- *Note:* the "cannot monitor or scale individual consumers" limit applies to classic publish-subscribe topics. Log-based brokers with consumer groups, and topics that feed one queue per subscriber, relax it. Check your broker before relying on this row.
- The book's section title says synchronous versus asynchronous messaging, but both options compared are asynchronous.

![One topic lets a new compliance service simply subscribe. One queue per consumer gives control and privacy, but the sender must know every consumer.](./images/topic-or-queues.png)

### The Out of Context antipattern
*Source: Fundamentals*

- **Out of Context** — understanding the trade-offs but failing to weight them for the situation at hand.
- Book example: return to library versus service. A team with several platforms and modest performance and scaling needs should weight heterogeneity and volatility most. The shared service then wins despite losing the raw count, and the team already knows which drawbacks to mitigate.
- Applied example (not from the books): a comparison matrix copied from a blog post is out of context by construction. Delete the rows that do not matter to you and mark the two that matter most before reading the result.

### Practise deliberately
*Source: Fundamentals*

- Fred Brooks said great designers come from designing. Ted Neward pointed out that architects may get fewer than half a dozen chances in a career.
- **Architecture katas** close the gap: small invented problems to design against. The authors publish some on the companion site.
- There is no answer key. The authors once collected students' drawings to build one, then abandoned it because the drawings recorded the how and lost the discussion of why.
- Neal Ford's summary: "There are not right or wrong answers in architecture—only trade-offs."
- *Note:* there are still plenty of wrong answers. An option that fails a hard requirement, or is worse on every relevant factor, is simply wrong. The claim is best read as "no answer is right without its context".

### Patterns yes, best practices no
*Source: Evolutionary*

- A pattern is valuable because it carries **the context in which the advice holds**.
- "Best practice" suggests you may stop thinking. In architecture almost every decision is a trade-off to be judged anew.
- On reuse, the closing judgement is that too much coupling often does more harm than duplication.
- *Note:* the authors make one near-exception, treating Continuous Delivery practices as axiomatic.

### In my own words
- A good analysis has three steps: find the relevant factors, compare options on each, and weight them by what this organisation needs.
- Counting advantages without weighting them gives confident wrong answers.
- Shared code should be both general and stable; most teams check only the first.
- Credibility comes from fair analysis more than from being an advocate.
- Skill comes from repeated practice, with the reasoning written down.

### Recall questions
- Name three general advantages of a shared library over a shared service. Why do they not settle the decision?
- What is the first corollary, and how does code reuse illustrate it?
- Why must trade-off analysis be repeated even for similar problems?
- What does weighting change in the library versus service example?
- Why are so many architectural decisions better seen as points on a spectrum?

### Try this / Connect it
- Take one shared package you maintain and count its releases in the last year and its consumers. High on both counts means it fails the volatility test.
- Run an architecture kata at a meetup, and collect decision records instead of diagrams.
- Reopen an old "we always do X" decision and check whether its original assumptions still hold.

## The Architect's Role

> What does an architect actually have to do? Eight expectations, of which only half are technical.

*Source: Fundamentals*

### Who the book is for
- Developers looking at the next career step, project managers who want to know what happens when architecture works, and the **accidental architect**: someone who makes architectural decisions without the title.
- The authors argue the role is hard for generative AI to replace, because it consists of weighing trade-offs inside a messy and changing context.
- *Note:* this is an opinion, not evidence. AI tools already draft trade-off tables well. What they lack is organisational context and accountability, which is a narrower and more defensible claim.

### Expectation: make architecture decisions
- The key verb is **guide**. An architect should steer technology choices, and only occasionally specify them.
- Book example: requiring "a reactive frontend framework" guides the team, which can then pick Angular, Elm, React.js or Vue. Mandating React.js makes the technical decision for them.
- Exception: name a specific technology when a characteristic such as scalability, performance or availability depends on it.

### Expectation: continually analyse the architecture
- **Architecture vitality** — how viable an architecture defined three or more years ago still is, given changes in business and technology.
- **Structural decay** — code or design changes that erode the characteristics the architecture was meant to provide.
- Test and release environments belong in the analysis. Quick code changes do not produce agility if testing takes weeks and release takes months.
- Applied example (not from the books): measure lead time from merge to production before proposing smaller services. If a manual regression pass takes two weeks, splitting services will not help much.

### Expectation: keep current with trends
- This matters more for architects than developers because architectural decisions last longer and are harder to reverse.
- Cloud storage and deployment were the recent examples; generative AI is the present one.

### Expectation: ensure compliance with decisions
- A decision nobody checks will be broken, often for sensible local reasons.
- Book example, step by step:
    - The architect bars the presentation layer from the database so that schema changes stay isolated.
    - A UI developer goes straight to the database to gain performance.
    - Schema changes now break the UI, and the characteristic the rule protected is lost.
- Automated **fitness functions** are the main remedy (see "Fitness Functions").

### Expectation: understand diverse technologies
- Most environments are heterogeneous, so an architect needs to know how to connect unlike systems.
- **Technical breadth** is worth more than depth: knowing the strengths and weaknesses of ten caching products beats mastering one.

### Expectation: know the business domain
- You cannot design for a problem you do not understand, and stakeholders quickly notice when you do not speak their language.
- Book example: a bank architect who does not recognise average directional index, aleatory contracts, rates rally or non-priority debt loses credibility.

### Expectation: possess interpersonal skills
- The authors put leadership at half or more of what makes an architect effective.
- They quote Gerald Weinberg's view that whatever you are told, the problem is always about people.
- They have seen strong technologists struggle to keep architect jobs because they could not lead, mentor or communicate.

### Expectation: navigate politics
- Book example, a contrast:
    - A developer who applies a design pattern to simplify code needs nobody's approval.
    - An architect who closes a CRM database to other applications, to regain control of security, customer data and schema change, will be challenged by almost everyone: other teams lose direct access, managers see cost, developers prefer their own approach.
- Expect nearly every architectural decision to be contested, which is why negotiation gets its own chapter.

### In my own words
- Architecture combines required qualities, behavioural building blocks, a structural starting point and the rules that hold it together.
- No choice is free, reasons outlive diagrams, and few choices are truly binary.
- The architect sets boundaries and checks them, leaving room for the team to decide within them.
- Half the job is persuading, leading and understanding the business.

### Recall questions
- What are the four dimensions of software architecture, and in what order are they analysed?
- How does guiding a technology choice differ from specifying it? When is specifying justified? (The book also asks how an architecture decision differs from a design principle: roughly, a rule versus a guideline.)
- Name all eight expectations of an architect.
- State the first law and both corollaries.
- Why would microservices have been unreasonable in 2002?

### Try this / Connect it
- Describe a system you work on using the four dimensions, one line each. The line you cannot write is where to start asking questions.
- Pick one undocumented rule your team follows and write down why it exists.
- Score yourself on the eight expectations and choose the weakest one to practise this quarter.

### Open questions
- The recall question on decisions versus design principles is posed by the book, but this chapter uses both terms without separating them clearly.

## Architectural Thinking

> What does it mean to see a system the way an architect does, and how do you train yourself to do it? The chapter turns "everything is a trade-off" into daily habits: placing decisions, widening knowledge, weighing options and staying close to code.

### Four habits that make up architectural thinking
*Source: Fundamentals*

- Tell architecture apart from design, so the right people make each decision.
- Hold enough **breadth** of knowledge to see options others miss.
- Analyse and reconcile trade-offs between solutions.
- Understand business drivers and translate them into architectural concerns.

### Architecture is structure, design is appearance
*Source: Fundamentals*

- Book example: a dream house. Number of floors, roof shape and bedrooms are its architecture; carpet, wall colour and lamps are its design.
- In software, choosing microservices shapes the structure, while the look of a screen is design.
- Many decisions fall in between, such as splitting a service or picking a UI framework. The book therefore draws a **spectrum**, not a border.
- The position on the spectrum also suggests who should own the decision.

### Three tests for placing a decision on the spectrum
*Source: Fundamentals*

| Test | Towards architecture | Towards design |
|---|---|---|
| Nature | Strategic | Tactical |
| Effort to build or change | High | Low |
| Trade-offs | Significant | Minor |

- **Strategic or tactical** breaks down into three questions:
    - How much planning does it need: minutes, or weeks?
    - How many people are involved: one or two, or many stakeholders over many meetings?
    - Is it a long-term direction or a short-term action?
- **Effort** draws on Martin Fowler's description of architecture as what is hard to change. Moving from a layered monolith to microservices is architecture; rearranging fields on a screen is design.
- **Significance of trade-offs**, compared through two book examples:
    - Microservices gain scalability, agility, elasticity and fault tolerance, and pay in complexity, cost, data consistency and performance.
    - Splitting a class file gains readability and maintainability, and pays only with more classes to manage.
- Applied example (not from the books): choosing a test runner for one repository is mostly design. Choosing the contract-testing approach that twenty services must share is mostly architecture, because many teams are involved and reversal is slow.
- *Note:* the tests can disagree. A public API field name takes a minute to choose and years to change. When they conflict, I would let cost of reversal win.

### The knowledge pyramid
*Source: Fundamentals*

- All technical knowledge is divided into three layers, from smallest to largest:
    - **Stuff you know** — tools you use daily with real skill, such as Java for a Java programmer.
    - **Stuff you know you don't know** — things you have heard of but cannot use. Book example: many people know Clojure is a Lisp and could not write any.
    - **Stuff you don't know you don't know** — the vast remainder, which may hold the perfect solution to your problem.
- Career growth moves items upwards: first from unknown to recognised, then to mastered when the need arises.
- The top layer carries a maintenance cost. Ruby on Rails expertise fades if ignored for a year or two.

### Depth for developers, breadth for architects
*Source: Fundamentals*

- **Technical depth** — how much you know about one topic: the top layer.
- **Technical breadth** — how many topics you know something about: the top and middle layers together.
- Architects match capabilities to constraints, so knowing five possible solutions is worth more than mastering one.
- The recommendation is to let some hard-won expertise atrophy on purpose and spend the time on breadth. Keep depth in the areas you enjoy.
- Two dysfunctions follow when people resist this shift:
    - Trying to stay expert in everything, which leads to exhaustion and mastery of nothing.
    - **Stale expertise** — believing outdated knowledge is still current. It is common where founding developers have become leaders and still choose technology by old criteria.

### The Frozen Caveman antipattern
*Both books*

- An **antipattern**, following Andrew Koenig, looks like a good idea at the start and leads to trouble later.
- **Frozen Caveman** — an architect who brings the same irrational worry to every design, usually after being burned once.
- Both books tell the same story: "What if we lose Italy?"
    - A freak communication failure once cut a company's headquarters off from its Italian stores.
    - Years later, its architects still raised that question at every design review.
    - Recurrence was extremely unlikely, yet the fear kept steering the discussion.
- The remedy is to separate genuine technical risk from perceived risk.
- *Note:* a fitness function is a useful cure. Write the fear down as a measurable check, and it either proves itself or becomes cheap to carry.
- Applied example (not from the books): after one bad ORM migration, a lead rejects ORMs on every project. A better response is to name the failed condition, such as no migration rehearsal, and ask whether it applies now.

### The 20-minute rule
*Source: Fundamentals*

- Spend at least 20 minutes a day learning something new or going deeper on one topic.
- Suggested sources are InfoQ, DZone Refcardz and the Thoughtworks Technology Radar. Looking up an unfamiliar buzzword also counts.
- Do it first thing in the morning, after coffee and before email. Lunch gets absorbed by work, and evenings by family and fatigue.

### Technology bubbles collapse without warning
*Source: Fundamentals*

- Book example: one author was CTO of a small firm built on Clipper, a rapid-development tool for DOS applications over dBASE files.
    - The firm saw Windows coming, but its business market was still on DOS.
    - The market then switched abruptly, and a large body of detailed knowledge became worthless.
- Heavy investment in a technology creates a **memetic bubble**, an echo chamber where outside criticism does not arrive. Vendor-made bubbles are especially prone to this.

### The Thoughtworks Technology Radar
*Source: Fundamentals*

- It began as a way for the company's Technology Advisory Board to help its CTO set direction. It now appears twice a year, and other companies copy the format.
- **Four quadrants** sort items by type: tools; languages and frameworks; techniques; platforms.
- **Four rings** show how strongly an item is recommended. Each item is a "blip".

| Ring (outer to inner) | Company radar | Personal radar |
|---|---|---|
| Hold | Start nothing new with it (originally "too early to judge") | Technologies to avoid and habits to break |
| Assess | Worth exploring through spikes, research or talks | Promising, not yet examined |
| Trial | Worth pursuing; pilot on a low-risk project | Active experiments, to inform trade-off analysis |
| Adopt | The industry should use it | What excites you most, and your best practices |

- Book examples: large companies visibly "assessed" mobile when mobile browsers took off. A .NET architect might put forum gossip about team internals on Hold.
- *Note:* the text says it is redefining the quadrants for personal use, but what it lists are the rings.

### Building a personal radar
*Source: Fundamentals*

- Most people choose technologies by what is cool or what their employer uses. A radar forces the criteria into the open, for example an exciting niche against a dull technology with many jobs.
- Treat skills as a **portfolio** and diversify: some in wide demand, plus a few gambits such as generative AI or embedded IoT.
- The exercise matters more than the picture, because it creates time to think and starts conversations. Thoughtworks' free Build Your Own Radar tool draws one from a spreadsheet.
- Applied example (not from the books): value investors speak of a circle of competence. A radar draws that circle for skills: Adopt is inside it, Assess is a watchlist, and Hold lists what you have decided not to chase.

### Trade-off analysis: the part you cannot look up
*Source: Fundamentals*

- "It depends" is the honest answer to any architecture question. It depends on deployment environment, business drivers, culture, budget, time, skills and much else.
- Richards calls architecture "the stuff you can't Google or ask an LLM about."
- Ford adds that architecture has no right or wrong answers, only trade-offs.
- Rich Hickey is quoted for the warning that programmers know the benefits of everything and the trade-offs of nothing.
- *Note:* the LLM claim is too absolute. A model given your constraints can produce a decent list of trade-offs. It cannot know the constraints you left out or carry the consequences.

### Worked example: topic or queues in an auction system
*Source: Fundamentals*

- Setup: a Bid Producer sends each bid to three services: Bid Capture, Bid Tracking and Bid Analytics. Should it publish once to a **topic** (publish-subscribe) or send to three **queues** (point-to-point)?
- First pass, where the topic seems to win:
    - Extensibility: a new Bid History service just subscribes. With queues, it needs a new queue and a change to the producer.
    - Decoupling: the producer does not know who uses the data or why.
- Second pass, looking for the costs of the topic:
    - Security: anyone may subscribe and read bids. A rogue consumer on a queue takes messages away from the real one, so the loss is noticed.
    - Contracts: every subscriber gets the same one. If Bid History also needs the asking price, everybody's contract changes. Separate queues allow separate contracts.
    - Monitoring and scaling: queue depth can be watched per consumer and drive autoscaling, which the topic does not offer. The authors note this depends on the technology; AMQP separates exchanges from queues and so supports it.
- Outcome: no universal winner. The choice becomes a business question, such as whether extensibility matters more than security.
- The method to keep: when one option looks obvious, stop and list its negatives before deciding.
- Applied example (not from the books): webhooks or polling for a partner API. Webhooks win on latency and wasted calls, until you list retries, signature checks, ordering and partners behind firewalls.
- *Note:* the topic drawbacks are generic. Brokers with access control lists, consumer groups and lag metrics soften the security and scaling points, so redo the table for your actual broker.

### Business drivers come first
*Source: Fundamentals*

- An architect turns what the business needs into characteristics such as scalability, performance and availability.
- This takes domain knowledge and good working relationships with stakeholders. The chapters on architectural characteristics develop the skill.

### Staying hands-on without blocking the team
*Source: Fundamentals*

- The authors are firm that every architect should code.
- **Bottleneck Trap** — the architect owns critical-path or framework code, but meetings and diagrams leave no time for it, so everyone waits.
- The way out is to delegate the critical code and take a small piece of business functionality due one to three iterations later. Three benefits follow:
    - The architect writes production code without holding anyone up.
    - The team owns and understands the hard parts.
    - The architect feels the same process and tooling pains as the developers.

### Five ways to keep technical depth when you cannot join the team
*Source: Fundamentals*

- **Proofs of concept** — for example, build the same thing in two caching products and compare effort, scalability, performance and fault tolerance. Write it to production quality: throwaway code tends to become the reference others copy, and sloppy practice builds sloppy habits.
- **Technical debt** — low-priority work, so little harm is done if it slips an iteration.
- **Bug fixes** — unglamorous, but they expose weak spots in the code and perhaps the architecture.
- **Automation** — small command-line tools, custom source validators and **fitness functions**, for example with ArchUnit in Java.
- **Code reviews** — not coding, but they keep you in the source, check compliance and reveal coaching opportunities.
- Applied example (not from the books): an architect writes a small check that fails the build when a TypeScript package imports another package's internals. It is useful, off the critical path and real code.

### In my own words
- Whether something is "architecture" depends on how strategic, costly and consequential it is.
- Breadth means knowing which options exist, and it needs a deliberate daily investment.
- Past pain and past expertise both distort judgement unless checked against present facts.
- The obvious option is usually the one whose costs have not been listed.
- An architect should code, on work whose delay would hurt nobody.

### Recall questions
- Which three criteria place a decision between architecture and design? Apply them to a recent decision of yours.
- Name the three levels of the knowledge pyramid with an example of each from your own experience.
- Why does an architect benefit more from breadth than depth, and what are the two common failures in the transition?
- Argue for queues in the auction system, then for a topic.
- What is the Bottleneck Trap, and which activities keep an architect technical without causing it?

### Try this / Connect it
- Block 20 minutes before email for two weeks and log one item a day that moved from unknown to recognised.
- Draft a personal radar with at least two items per ring, including one habit on Hold.
- Take a decision your team calls obvious and write three negatives for it.
- Ask an AI assistant for a trade-off table, then add the rows only someone inside your organisation could know.
- Connect it: the auction example is the first law in action, and the analysis continues in "Event-Driven Architecture Style".

### Open questions
- How much depth can an architect let go before estimates and reviews lose credibility with developers?

## Modularity and Coupling

> How can you tell whether code is well divided, and what words and measures help you discuss it? Both books build on the answers given here.

### Coupling is the lever, not the style
*Source: Evolutionary*

- Useful software cannot avoid coupling. The aim is **appropriate coupling**: couple the dimensions that repay it, at the lowest overhead and cost.
- No style is evolvable or rigid by nature. What counts is the **coupling the style permits**.
- Two earlier ideas reached this conclusion separately: **connascence** and the **bounded context**. The chapter combines them into a third, the **architecture quantum**.

### Why modularity deserves attention
*Source: Fundamentals*

- Glenford Myers complained in 1978 that writers praise modularity and hardly ever explain how to get it. The authors think this still holds.
- **Modularity** is an organising principle. Metrics, fitness functions and visualisations all rely on it.
- Software drifts towards disorder as physical systems do. Order lasts only if someone keeps spending energy on it.
- It is an **implicit characteristic**: requirements almost never ask for it, yet no code base stays sustainable without it.

### Modularity is not granularity
*Source: Fundamentals*

- **Modularity** — breaking a system into smaller pieces, as in moving from a layered monolith to microservices.
- **Granularity** — how big each piece is.
- Richards' advice is to "embrace modularity, but beware of granularity."
- Wrong sizing makes pieces depend heavily on each other, producing Spaghetti Architecture, Distributed Monoliths and the Big Ball of Distributed Mud.
- Applied example (not from the books): splitting orders from billing is a modularity decision. Splitting billing into tax, discount and rounding services that all call each other for one invoice is a granularity mistake.

### The working definition: a logical grouping
*Source: Fundamentals*

- In this book a **module** is any logical grouping of related code: classes, functions or something else. A `customer` package in Java or a namespace in .NET is typical.
- The grouping is logical and need not be physical. A monolith can be modular, and that matters later: loosely partitioned classes grow couplings that obstruct any attempt to break it apart.
- Languages offer many overlapping mechanisms (functions, classes, packages, metaobject protocols), and developers find it hard to choose.
- Architects should care how code is packaged, because tightly coupled packages are hard to reuse separately.
- *Note:* the chapter defines modularity as logical grouping, yet illustrates it with a move to physical distribution. Keep the logical sense; distribution is one way to enforce it.

### Sidebar: modules came before classes
*Source: Fundamentals*

- 1968: Edsger Dijkstra's letter against GOTO criticised jumps that make code hard to reason about.
- Mid-1970s: structured languages such as Pascal and C followed.
- Mid-1980s: a short modular era, with Modula and Ada, grouped related code in modules without classes.
- Object orientation then took over, but modules survived as packages and namespaces. This is why languages like Java carry several paradigms, each with its own scoping rules.

### Namespaces and Java's name-conflict story
*Source: Fundamentals*

- A **namespace** gives each asset a precise, fully qualified name. The internet's unique global identifiers are the everyday case.
- Book example, step by step:
    - Two classes called order, one for catalogues and one for installations, would collide.
    - Java 1.0 tied package names to directories, so the file system itself prevented duplicates.
    - Large projects found the directories cumbersome, and libraries had to be unpacked into them.
    - JAR files fixed the packaging but allowed two archives to hold the same name, which led to years of classpath and class-loader debugging.

### Cohesion: do these parts belong together?
*Source: Fundamentals*

- **Cohesion** — how strongly the parts of a module are related.
- Larry Constantine's warning: dividing something cohesive only adds coupling and makes it harder to read.
- Seven kinds, from best to worst:

| Kind | What holds the parts together |
|---|---|
| Functional | Everything is related, and everything essential is present |
| Sequential | One part's output is the next one's input |
| Communicational | Parts work on the same information, such as saving a record and then emailing about it |
| Procedural | Parts must run in a set order |
| Temporal | Parts happen at the same time, such as start-up tasks |
| Logical | Similar category, different functions, such as `StringUtils` |
| Coincidental | Nothing except the shared file |

### Cohesion is a judgement
*Source: Fundamentals*

- Book example: Customer Maintenance has six operations: add, update, get and notify customer, plus get and cancel customer orders. Should the last two move to Order Maintenance?
- Three questions guide the answer:
    - Will there only ever be those two order operations? Then keep them together.
    - Is Customer Maintenance likely to grow a lot? Then look for something to extract.
    - Would Order Maintenance need so much customer knowledge that the split creates heavy coupling? Then the split costs more than it gives.

### LCOM: measuring lack of cohesion
*Source: Fundamentals*

- The **Chidamber and Kemerer** suite of object-oriented metrics includes **LCOM**, Lack of Cohesion in Methods.
- Idea: methods that share no fields probably do not belong in one class. High LCOM means low structural cohesion.
- Version 1 is `|P| - |Q|`, or 0 when that is not positive. P stands for methods that do not share a field and Q for methods that do.
- **LCOM96B** averages, over all fields, the share of methods that do not touch each field.
- Book example with three classes of three fields and three methods:
    - Class X: methods and fields overlap, so LCOM is low.
    - Class Y: each method uses only its own field, so it is really three classes.
    - Class Z: two pairs are linked and one stands alone, so extract that one.
- It is useful before a migration, for finding utility classes that should never have been one class.
- Limit: it detects structure only. It cannot say whether parts belong together logically, which echoes the second law that why matters more than how.
- *Note:* the book's wording for P and Q is garbled. The original metric counts pairs of methods, those with no field in common against those with one. The book also lists Cyclomatic Complexity in this suite, but that is a separate metric from Thomas McCabe.

### Coupling: afferent and efferent
*Both books*

- Calls form a graph, so coupling can be analysed mathematically. Yourdon and Constantine's *Structured Design* (1979) named the two directions.
- **Afferent coupling (Ca)** — incoming connections: who depends on me.
- **Efferent coupling (Ce)** — outgoing connections: whom I depend on.
- Memory aids: *a* comes before *e* as incoming comes before outgoing, and *e* is for exit.
- It matters because coupling limits so many other characteristics. If anything may connect to anything, the codebase becomes a net nobody can understand.
- Book example (*Evolutionary*): a real, unnamed system is drawn with components as dots on a circle and connections as lines, bolder when stronger. The circle is almost filled, so any change can ripple widely.
- Tools: JDepend, IntelliJ's dependency structure matrix, SonarQube, JArchitect.
- Applied example (not from the books): a shared logging package has high afferent coupling, so change it cautiously. An orchestration endpoint has high efferent coupling, so expect it to break when others change.

### Abstractness, instability and the main sequence
*Both books*

- Robert C. Martin derived these metrics from coupling in the late 1990s, for object-oriented code. All range from 0 to 1.
- **Abstractness** — `A = abstract / (abstract + concrete)`.
    - Near 0: thousands of lines in a single `main()`.
    - Too high: layers nobody can follow, as in the famously named `AbstractSingletonProxyFactoryBean`.
- **Instability** — `I = Ce / (Ce + Ca)`. With Ca = 2, a component with Ce = 0 scores 0 and one with Ce = 3 scores 3/5. A high value means changes elsewhere easily force changes here.
- Read them together. Low instability means **stable** if the component is mostly abstract, and **rigid** if it is mostly concrete. High stability also has a price, since self-contained components tend to duplicate code.
- **Distance from the main sequence** — `D = |A + I - 1|`. Zero is the ideal balance.
    - **Zone of Uselessness** (both high): abstractions that hardly anything uses.
    - **Zone of Pain** (both low): concrete code that much depends on, brittle and hard to change.
    - Original sketch: A = 0.1 and I = 0.1 gives D = 0.8, deep in the Zone of Pain. A = 0.1 and I = 0.9 gives D = 0, a healthy concrete leaf.
- Book example (*Evolutionary*), NDepend run on NUnit:
    1. Most code lies near the line.
    2. The mocks lean towards uselessness, which is natural for code built on indirection.
    3. The framework package lies in the Zone of Pain, with oversized methods and little reuse.
    4. The remedy is to extract parts from large methods, then remove the duplication this reveals.
- Uses: getting to know a codebase, assessing technical debt, preparing a migration (weak structure is harder to move), and **as a fitness function**. *Fundamentals* shows a test comparing every package with an ideal of 0 and a tolerance of 0.5, adjustable per project.
- *Note:* "unstable" is not automatically bad. Code nobody depends on is easy to change, and an entry point should be like that. Equally, a small stable value library sits in the Zone of Pain and may be harmless. Position matters most for code that changes often.
- *Note:* both books blur the definition of abstractness: one by counting lines of code, the other by describing a ratio of abstract to concrete. The formula, which counts types and divides by the total, is the usable version.

![A graph of abstractness against instability. The main sequence runs diagonally, with the Zone of Pain at the lower left and the Zone of Uselessness at the upper right.](./images/main-sequence.png)

### Metrics are blunt instruments
*Source: Fundamentals*

- Compared with other engineering fields, software's tools are crude, and nearly every number needs interpretation.
- Cyclomatic Complexity cannot separate **essential complexity** (the problem is hard) from **accidental complexity** (we made it hard).
- Baselines still help, because they show change and prompt the right question. "Automating Architectural Governance" automates them.

### Connascence: a precise language for coupling
*Both books*

- **Connascence** — two components are connascent if changing one requires changing the other to keep the system correct.
- Meilir Page-Jones coined it in the 1990s in a book on object-oriented design. The design technique faded, but this idea lasted.
- Afferent and efferent only **count** coupling. Connascence says what **kind** it is, so an architect can say more than "too coupled".
- *Evolutionary* supports this with the **Sapir–Whorf hypothesis**, that language shapes how we perceive, illustrated by words for snow in the Far North.
- *Note:* the strong form of that hypothesis is disputed and the snow example is a cliché. The practical claim survives without it: a named problem is easier to discuss in review.

#### Five static forms, visible in the source
- **Name** — agree on what something is called. It is the most common and most desirable, since tools rename safely.
- **Type** — agree on a type. Some dynamic languages offer it selectively, for example through Clojure Spec.
- **Meaning** (or Convention) — agree on what a value stands for, such as hard-coded integers for true and false.
- **Algorithm** — agree on a computation. If client and server hash a credential differently, authentication breaks.
- **Position** — agree on order. A seat-update method taking a name and a seat, both strings, still compiles when they are swapped.
- Applied example (not from the books): `transfer(from: string, to: string)` has connascence of position. Taking one object, `transfer({ from, to })`, reduces it to connascence of name.

#### Four dynamic forms, visible only at runtime
- **Execution** — the order of calls matters, as when an email's subject is set after it has been sent.
- **Timing** — the moment matters, as in a race between two threads.
- **Values** — several values must change together. The four corners of a rectangle are the simple case; one update spread over separate databases is the painful one.
- **Identity** — all must refer to the same entity, such as a shared distributed queue.
- These are harder to find, because runtime analysis tools are weaker than call-graph tools.
- Applied example (not from the books): integration tests that pass only in a certain order have connascence of execution. If they share one seeded record, they have connascence of identity too. Naming the form points to the fix: isolate the set-up or create the data per test.

**Code sketch** (not from the books, TypeScript): turning position and meaning into name.

```typescript
// Position: swapping the two strings still compiles.
export const transferByPosition = (from: string, to: string, cents: number) =>
  ({ from, to, cents });

// Name: the order no longer matters, and a mix-up is visible at the call.
export const transfer = (t: { from: string; to: string; cents: number }) => t;

// Meaning: every caller must know that 3 stands for "shipped".
export const isShippedByNumber = (order: { status: number }) => order.status === 3;

// Name again: the agreement now lives in one published type.
export type OrderStatus = "placed" | "paid" | "shipped";
export const isShipped = (order: { status: OrderStatus }) => order.status === "shipped";
```

### Strength, locality and degree
*Both books*

- **Strength** — how hard the coupling is to refactor away. Weakest first: name, type, meaning, algorithm, position, execution, timing, value, identity. Refactor towards name, and prefer static to dynamic, because source analysis can find it.
- **Locality** — how close the coupled parts are. Strong forms are acceptable inside a module and a smell between modules.
- **Degree** — how many parts are affected. Codebases grow, and a small problem grows with them.
- Judge strength and locality **together**. Limiting strong coupling to a narrow scope anticipates the **bounded context** of domain-driven design.
- Applied example (not from the books): an API returns `status: 3`, and each client knows that 3 means shipped. That is connascence of meaning, across repositories, with high degree. A published enum in the API schema turns it into name.
- *Note:* both books list position before algorithm in the text, while their diagrams rank algorithm as weaker. The order in the middle is debatable, but the two ends are clear.

![The nine forms of connascence from weakest to strongest: name, type, meaning, algorithm and position are static; execution, timing, values and identity are dynamic.](./images/connascence-strength.png)

### Rules for improving modularity
*Both books*

- Page-Jones gives three:
    1. Break the system into encapsulated elements, reducing connascence overall.
    2. Reduce whatever still crosses the boundaries.
    3. Concentrate connascence inside the boundaries.
- Jim Weirich, who revived the idea, adds two:
    - **Rule of Degree** — convert strong forms into weaker ones.
    - **Rule of Locality** — the greater the distance, the weaker the form should be.
- The practical gain is shorthand. "This is connascence of meaning; make it name" replaces a vague review comment, as "singleton" replaces a paragraph.
- *Note:* the "Rule of Degree" is really about *strength* as defined above. Keep the two senses apart.
- Applied example (not from the books): in a pull request, ask three questions of each new dependency. What kind is it? How far does it reach? How many places share it?

### Reuse and its price
*Both books*

- Reuse looks purely beneficial because less code gets written. That makes it the best illustration of the first corollary: the trade-off exists, and it is easy to miss.
- **Effective reuse = abstraction + low volatility.**
    - **Abstraction** — the code can serve several callers. Architects usually notice this condition.
    - **Low volatility** — the code rarely changes. Architects often miss this one.
- Each change to widely shared code obliges every consumer to coordinate, or at least to check that nothing broke.
- The cautionary tale in both books is orchestration-driven service-oriented architecture:
    1. Checkout and shipping both know customers.
    2. Architects create one canonical `Customer` service, aiming for a single home for every concept.
    3. Both now depend on it, and every change ripples.
- The best targets are **plumbing**: operating systems, frameworks, libraries and platforms. Domain concepts are the worst, because the domain changes fastest.
- Microservices therefore **prefer duplication to coupling**. Isolation is the aim: a little local damage is accepted to avoid architectural damage.
- John D. Cook compares reuse to an organ transplant, as opposed to snapping Lego blocks together.
- Truly reusable code is possible, and reusable open source has helped everyone, but it takes deliberate and difficult work.
- The need for low volatility also explains why domain-driven design keeps implementation details inside a bounded context.
- Reusability also works against usability. Each option added for another user makes the original purpose harder to serve, and many modules built for reuse are hardly reused.
- *Fundamentals* warns clients who ask for highly decoupled microservices **and** heavy reuse: reuse is implemented through coupling, so the two goals conflict.
- *Note:* calling them "fundamentally incompatible" overstates it by the authors' own third law. *Evolutionary* is closer to practice: things that are well abstracted and rarely change can satisfy both.
- Applied example (not from the books): share the HTTP retry and logging package across services. Do not share a `Customer` class, since billing and support will need it to change for different reasons.

### Case study: when reuse becomes a bottleneck
*Source: Evolutionary*

- Book example at PenultimateWidgets:
    1. Many administration screens needed the same specialised data grid, so a reusable component was built with its interface, validation and defaults.
    2. New screens became quick to create.
    3. Its team turned into a silo holding several of the best developers.
    4. Others queued for features while that team drowned in bugs and requests.
    5. The code fell behind web standards, making some features very hard or impossible.
    6. The architects **broke the coupling point**: any team may fork the component if it maintains its fork, or abandon it entirely.
- Reuse pays only while the shared team keeps pace with the ecosystem. Otherwise technical reuse becomes an antipattern.
- Two lessons:
    - When a coupling point blocks evolution, **fork or duplicate**. A gentler option is to extract only the truly shared part. Teams carry more work but regain their speed.
    - **Re-evaluate continually** whether the architecture's "-ilities" still add value. A decision can be right and then expire, as when users moved from desktop to web applications.

### From modules to components
*Source: Fundamentals*

- Most architects call their modules **components**, the building blocks of architecture. "Component-Based Thinking" shows how to derive them from the domain; characteristics come first.

### In my own words
- Splitting is easy; choosing the right size and seam is the skill.
- Good modules keep strong relationships inside and only weak ones across their borders.
- Metrics tell you where to look, not what to conclude.
- Connascence makes "too coupled" specific: which kind, how far apart, how many affected.

### Recall questions
- How do modularity and granularity differ? Give an example of each.
- How do coupling and cohesion differ, and why does splitting a cohesive module increase coupling?
- Define connascence, and explain static versus dynamic. Which should you prefer in a code base, and why?
- Which form of connascence is weakest and which strongest? (Name and Identity.)
- What do the Zones of Pain and Uselessness say about abstractness and instability?

### Try this / Connect it
- Label five recent code-review comments with a connascence form and suggest the next weaker form for each.
- Find the largest utility class in a code base and list which methods share fields or callers. Propose a split.
- Connect it: apply the Rule of Locality to services. Anything stronger than Name or Type between two services deserves a written reason.

## Architectural Characteristics Defined

> Besides its features, what must a system be capable of, and which of those capabilities deserve to shape its structure? The definition given here is the filter used in the rest of the book to compare and choose styles.

*Source: Fundamentals*

### Why not "non-functional requirements"?
- The authors reject the term because it belittles itself: few teams will give priority to something called non-functional.
- They also reject **quality attributes**, which suggests checking quality afterwards instead of designing for it.
- Their short version: characteristics are the system's **capabilities**, and the domain is its **behaviour**.
- Origin: the term dates from the late 1970s and **function point analysis**, which estimated effort by adding up units of functionality.
    - The estimates looked certain but were subjective.
    - One insight survived: much of the effort goes into capabilities, then called non-function points.

### Three criteria for a characteristic
A concern must meet all three.

- **It specifies a nondomain design consideration.** Requirements say what the application does; characteristics cover operational and design criteria for success. No requirements document says "prevent technical debt", yet everyone designs for it.
- **It influences some structural aspect of the design.** Ask whether good design is enough or whether special structure is needed.
- **It is critical or important to success.** Each supported characteristic adds complexity, so choose the fewest possible.
- The book draws these as a triangle supporting the design. The sides hold each other up, which hints at how characteristics interact.
- Applied example (not from the books): "the API must be observable" passes when you need trace propagation across services and a telemetry pipeline. "Log errors clearly" is coding practice and fails the second test.

### Security and scalability: design or structure?
- Book example, security:
    - In a monolith, good hygiene such as encryption, hashing and salting may be enough, so it stays a design matter.
    - In microservices, a hardened service with stricter access protocols is a structural answer, so it becomes a characteristic.
- Book example, scalability: beyond some point no clever design makes a monolith scale, and the style itself must change.
- Operational characteristics need structural support most often, which is why architects watch them closely.
- *Note:* the contrast is a little too neat. Monoliths can also isolate secrets structurally, and many scale far by running copies behind a load balancer. The question "design or structure?" is still the right one.

### Explicit and implicit characteristics
- **Explicit** — written in requirements or other instructions.
- **Implicit** — rarely written, still necessary. Availability, reliability and security underlie almost every application.
- Domain knowledge uncovers the implicit ones. Book example: architects at a high-frequency trading firm know low latency is vital without being told.

### No universal list exists
- Characteristics range from code-level ones such as modularity to operational ones such as elasticity.
- Organisations interpret the terms for themselves, and a changing ecosystem keeps adding new ones.
- The tables below are the book's partial catalogue in four categories.

#### Operational
| Term | Meaning |
|---|---|
| Availability | How much of the time the system must be up |
| Continuity | Disaster recovery capability |
| Performance | How well it performs: stress tests, peak analysis, response times |
| Recoverability | How fast it must be back after a disaster, including backups and spare hardware |
| Reliability/safety | Whether it must be fail-safe, or whether failure costs lives or large sums |
| Robustness | Coping with errors and boundary conditions, such as lost power or network |
| Scalability | Keeping up as users or requests increase |

- These overlap with operations and DevOps. Elasticity is named in the text but missing from the table; "Identifying Architectural Characteristics" defines it.

#### Structural
| Term | Meaning |
|---|---|
| Configurability | How easily end users change settings |
| Extensibility | How well it accepts additions to existing functionality |
| Installability | Ease of installing on all required platforms |
| Leverageability/reuse | Use of common components across products |
| Localization | Support for multiple languages |
| Maintainability | Ease of changing and enhancing |
| Portability | Running on more than one platform |
| Upgradeability | Ease and speed of moving to a newer version |

- Architects own, or share, responsibility for internal code quality.

#### Cloud
| Term | Meaning |
|---|---|
| On-demand scalability | The provider adds resources as demand grows |
| On-demand elasticity | The provider absorbs spikes |
| Zone-based availability | Resources separated by computing zones for resilience |
| Region-based privacy and security | Data stored where the law allows |

- This category is new since the first edition, because most systems now touch the cloud.

#### Cross-cutting
| Term | Meaning |
|---|---|
| Accessibility | Use by everyone, including people with disabilities |
| Archivability | Rules for archiving or deleting data after a time |
| Authentication | Users are who they claim to be |
| Authorization | Users reach only what they are permitted to |
| Legal | Constraints from laws such as GDPR or Sarbanes-Oxley |
| Privacy | Hiding transactions even from internal staff such as DBAs |
| Security | Encryption, protected internal traffic, remote access |
| Supportability | Support level, logging and debugging facilities needed |
| Usability/achievability | Training users need to reach their goals |

### Similar terms that differ
- **Interoperability and compatibility** — the first implies easy integration through published, documented APIs; the second concerns industry and domain standards.
- **Availability and reliability** — the IP protocol is available but unreliable, since packets may arrive out of order or need to be sent again.
- **Learnability** — how easily people learn the software, or how well the software learns and configures itself.
- Applied example (not from the books): a service that answers every request within 50 ms but sometimes with stale totals is available and fast, not reliable. An uptime dashboard would stay green.

### The ISO categories, updated by the authors
Seven categories they accept:

- **Performance efficiency** — time behaviour, resource utilisation, capacity.
- **Compatibility** — coexistence, interoperability.
- **Usability** — recognising appropriateness, learnability, user error protection, accessibility.
- **Reliability** — maturity, availability, fault tolerance, recoverability.
- **Security** — confidentiality, integrity, nonrepudiation, accountability, authenticity.
- **Maintainability** — modularity, reusability, analysability, modifiability, testability.
- **Portability** — adaptability, installability, replaceability.

One they reject:

- **Functional suitability** (completeness, correctness, appropriateness) describes the reason for building the software, so it belongs to the domain.
- *Note:* the lists clash. ISO puts interoperability under compatibility and availability under reliability, while the authors separate both pairs. That supports their point: agree on definitions locally before arguing about priorities.

### Ambiguity and the ubiquitous language
- The industry lacks shared definitions, even for "software architecture", so people use opaque terms or one term with several meanings.
- The remedy, from domain-driven design, is a **ubiquitous language**: each organisation writes its own list with objective definitions.
- Applied example (not from the books): a one-page glossary stating "available means successful health checks from two regions, measured monthly" ends many arguments early.

### Why you can support only a few
Four reasons:

- **Cost** — each one takes design, implementation, maintenance and perhaps structure.
- **Synergy** — each one interacts with the others and with the domain. More security means more encryption and indirection, and so less performance.
    - Book example: a helicopter pilot has a control for each hand and foot, and moving one means adjusting the rest.
- **Ambiguity** — without agreed definitions you cannot tell whether you have achieved one.
- **Growth** — both characteristics and categories keep multiplying. Operations was once a separate black box; microservices forced architects to work with it closely.

### Aim for the least worst architecture
- The book's tip: never pursue the best architecture; aim for the **least worst** one.
- Supporting everything produces a generic, unwieldy solution that seldom works.
- Keep the architecture **iterative**. If it is easy to change, the first attempt need not be perfect. This applies the Agile lesson at the level of structure.

### In my own words
- A characteristic earns the name only if it lies outside the features, bends the structure and matters for success.
- Most important ones go unsaid, so domain knowledge does the finding.
- Every added "-ility" pulls on the others, so a short list is a design decision.

### Recall questions
- Which three criteria must a concern meet to count as an architectural characteristic?
- How do implicit and explicit characteristics differ? Give one of each from a system you know.
- Name one operational, one structural and one cross-cutting characteristic, and say what structure each might demand.
- Why can the industry not agree on one standard list?
- When is security a matter of design, and when is it a matter of architecture?

### Try this / Connect it
- List the "-ilities" claimed for a current system and test each against the three criteria. Remove those that fail the structural test.
- Write measurable definitions for three words your team uses loosely.
- Connect it: the next step is finding them ("Identifying Architectural Characteristics"), and then making them measurable.

## Identifying Architectural Characteristics

> How do you get from what business people say to a short list of qualities that should drive the structure? The chapter supplies the translation, practises it on a sample problem and shows how to stop the list from growing.

*Source: Fundamentals*

### Three places to look
- **Domain concerns** — what stakeholders care about.
- **Project requirements** — stated numbers and needs.
- **Implicit domain knowledge** — what insiders take for granted.
- Book example: an architect of medical software reading from diagnostic equipment assumes data integrity, because a lost message may harm someone.

### Lost in translation
- Stakeholders talk about mergers, user satisfaction and time to market. Architects talk about fault tolerance and interoperability. Neither side sees why the other cares.
- The architect must translate, so that each decision can be justified in business terms.

| Domain concern | Characteristics |
|---|---|
| Mergers and acquisitions | Interoperability, scalability, adaptability, extensibility |
| Time to market | Agility, testability, deployability |
| User satisfaction | Performance, availability, fault tolerance, testability, deployability, agility, security |
| Competitive advantage | Agility, testability, deployability, scalability, availability, fault tolerance |
| Time and budget | Simplicity, feasibility |

- Applied example (not from the books): "partners complain onboarding takes a month" translates into interoperability and testability. That points to a stable public contract and a sandbox, not faster servers.
- *Note:* use the table to start the conversation. Some rows are so broad that they rule out little, so the follow-up question "which one hurts most today?" does the real work.

### Composite characteristics
- **Composite characteristic** — one with no single objective measure, made up of others that can be measured.
- **Agility** is the main example: it consists of deployability, modularity and testability. Equating it with time to market alone is a false equivalence.
- The antipattern is to attend to only one ingredient, like a cake batter without flour.
- Many business goals arrive as composites. Decomposing them into objectively defined parts is the architect's job.

### Worked example: end-of-day fund pricing
- The stakeholder says regulation requires end-of-day fund pricing to finish on time. A weak architect hears only "performance".
- Asking what else could break the promise reveals more:
    - The system is fast but down: **availability**.
    - More funds are added over time: **scalability**.
    - It crashes during the calculation: **reliability**.
    - It stops at 85% and must continue from there: **recoverability**.
    - It is fast but the prices are wrong: **auditability**.
- The five count as much as performance.

### Reading between the numbers
- Book example: 1,000 students have 10 hours to register.
    - Spread evenly, that is 100 an hour.
    - Anyone who knows students expects most of them in the final 10 minutes, possibly all 1,000.
- The load per minute differs by a factor of 60, and no requirements document would mention it.

### Architecture katas
- Ted Neward created **architecture katas** so that architects can practise. The word comes from martial arts exercises that train form.
- The need: an architect may design only about half a dozen big systems in a career. Fred Brooks' point is that great designers become so by designing.
- Format: small teams get a problem, work for a fixed time on characteristics and diagrams, present, and vote on the best.
- Four sections: description, users, requirements and additional context. The authors added the last one for realism, and host katas on the book's companion site.
- An experienced architect can comment on missed trade-offs. A lunch session is enough.
- Applied example (not from the books): a crafters meetup could give every table the same kata but a different additional context, such as a tiny budget or a strict regulator, then compare the results.

### The Silicon Sandwiches kata
- **Description:** a national sandwich shop wants online ordering alongside phone orders.
- **Users:** thousands, perhaps millions one day.
- **Requirements** (seven): order for pickup or delivery; pickup time and directions using external maps with traffic; dispatch a driver; mobile access; national promotions; local promotions; payment online, in the shop or on delivery.
- **Context** (three): franchised shops with different owners; plans to expand overseas; cheap labour to maximise profit.
- The task is to pick out only what affects structure, and to sort it into explicit and implicit.

### Scalability and elasticity
- **Scalability** — handling many concurrent users without serious loss of performance. Growth shows as a rising curve.
- **Elasticity** — handling sudden bursts, which show as spikes.
- A hotel booking system has predictable seasons, so it needs scale but little elasticity. Concert tickets need both when sales open.
- For the shop, "thousands to millions" gives scalability. Elasticity is never mentioned but follows from mealtimes.
- Applied example (not from the books): a build farm may average 20 jobs an hour but receive 80 in the half hour before a release cut. Adding fixed agents addresses scale; on-demand agents address elasticity.

![Scalability is steady growth in users over months. Elasticity is sudden bursts within one day.](./images/scalability-elasticity.png)

### Going through the requirements
| Requirement or context | Conclusion |
|---|---|
| Place an order; dispatch a driver | Nothing special for either |
| Maps and traffic | Integration affects reliability, but losing traffic data should degrade the service, not stop it |
| Mobile access | A mobile-optimised web app and page-load targets; check with UX and stakeholders, as native apps may be needed |
| National and local promotions | Customizability, perhaps through microkernel plug-ins, perhaps through design |
| Payment | Security, though no more than the usual level |
| Franchises | Possible cost limits; consider a simple or sacrificial architecture |
| Overseas expansion | Internationalisation: mostly design and UX |
| Cheap labour | Usability: a design matter |

- The lesson of the map row is to avoid both building in brittleness and overspecifying. An optional dependency should not decide whether the shop can sell.
- **Performance** is the third characteristic derived from the requirements, since peak-time customers will not wait. Define it with scalability: a baseline without load, then an acceptable level at a given number of users.
- *Note:* the book files scalability and elasticity under "explicit" while admitting that neither is asked for. The line between stated and inferred is blurry; noting the evidence for each is more useful.

### Implicit characteristics of the shop
- **Availability** — people can reach the site.
- **Stability** — it stays up during use, so nobody has to log in again.
- **Security** — always present, but structural only if it shapes the design and is important enough. Here a third party handles payments, so ordinary hygiene suffices.
- **Customizability** — recipes, local sales and directions can be overridden locally, which may justify structural support.
- Overspecifying is as harmful as underspecifying, because every extra characteristic complicates the rest.

### Architecture or design for customizability?
- Two workable answers:
    - Structure: a microkernel, with default behaviour in the core and local variations as plug-ins.
    - Design: the **Template Method** pattern, where a parent class defines the workflow and child classes override steps.
- Three questions decide:
    - Are there good reasons against a microkernel, such as performance or coupling?
    - Which other desired characteristics become harder with each option?
    - What does it cost to support everything in structure compared with design?
- Decide with developers, tech lead, operations and domain analysts. An architect deciding alone creates the **Ivory Tower** antipattern.
- *Note:* customizability is called a major characteristic and also not critical to success, so it fails the book's own third criterion. I read this as an honest borderline case, and as a reason to choose the design option.

### Which one would you drop?
- After a first pass, ask which characteristic you would remove if forced. It tests whether each is truly critical.
- Explicit ones are cut more often, since implicit ones support general success.
- For the shop, the authors would give up customizability (handle it in design) or performance (acceptable, but ranked below scalability and availability).
- Do not agonise over the perfect set. Mark Richards says there are "no wrong answers in architecture, only expensive ones."
- *Note:* the sentence before that quote says there are only incorrect answers, no correct ones. The two contradict each other literally. The usable meaning is that every choice has a cost and none can be proved best.

### Limit the list: the Vasa
- The **generic architecture** antipattern tries to support every characteristic. It adds complexity before anyone has touched the domain problem.
- Book example: the Swedish warship Vasa, built 1626-1628.
    - The king wanted a troop transport and gunship in one, with two gun decks and cannons twice the usual size.
    - The shipbuilders had doubts but could not refuse him.
    - Top-heavy, it capsized in Stockholm harbour after firing a salute. It was raised in 1961 and is now in a museum.

### The worksheet and the top three
- Never show stakeholders a long list and ask what they want. They will answer "all of them".
- The authors' **characteristics worksheet**, filled in together during a session led by the architect, has these parts:
    - Seven slots for driving characteristics. Seven is arbitrary; six or eight would do.
    - A list of implicit ones: feasibility (cost/time), security, maintainability and observability. Move one into the driving list if it needs special design.
    - "Others considered", for items displaced by better ones.
    - A checkbox for the **top three**, in any order.
- Do not try to rank everything. Full agreement is a fool's errand that wastes time and goodwill. Three unranked choices are easier to agree on and start better discussions.

### In my own words
- Business goals are bundles; unpack them before designing.
- Numbers need context: ask when users arrive, not just how many.
- A characteristic can often be handled in design, which is usually cheaper than structure.
- The value lies in cutting the list, and stakeholders must take part in the cutting.

### Recall questions
- Why limit the number of characteristics an architecture supports?
- True or false: most characteristics come from business requirements and user stories? (The book's answer leans to true, but some come only from domain knowledge.)
- If time to market is the top concern, which characteristics must the architecture support?
- How does scalability differ from elasticity? Give a system that needs only the first.
- What is a composite characteristic? Decompose one.

### Try this / Connect it
- Take one sentence from a stakeholder and ask "what else could break this promise?" until you have at least four characteristics.
- Fill in the worksheet for a current system with two colleagues separately, then compare your top threes.
- Connect it: turn each of the top three into a number and a check, using "Measuring Architecture Characteristics" and "Fitness Functions".

## Scope, Quanta and Contracts

> Does the whole system need the same qualities, and which parts stand or fall together? The architecture quantum answers both, and contracts decide how freely the parts can move.

### One set of characteristics per system is an outdated assumption
*Source: Fundamentals*

- Older frameworks gave an entire system one list of characteristics. In microservices, each service can have its own.
- Code-level metrics miss this, because they ignore dependencies outside the code base.
- Book example: a carefully tuned, elastic code base still fails to scale if its database cannot.
- The authors found no existing measure for this scope and defined their own: the architecture quantum.

### The architecture quantum
*Both books*

- **Architecture quantum** (plural *quanta*) — the smallest part of a system that can run independently. It includes everything it needs to work, databases among them, and it is the scope over which one set of characteristics applies.
- The word comes from Latin for "how great" or "how many", as physics and law also borrowed it. Neal Ford and Rebecca Parsons's book needed a measure for this scope, found none, and defined its own.
- The two books describe the same idea from different sides:

| Feature | *Fundamentals* | *Evolutionary* |
|---|---|---|
| Deployment | Independent of the rest | An independently deployable artifact |
| Cohesion | High and functional | High and functional |
| Static coupling | **Low** towards the outside | **High** on the inside |
| Dynamic coupling | Synchronous between quanta | Synchronous dynamic coupling |
| Mainly used to | Choose between monolith and distribution | Find the smallest possible incremental change |

- *Note:* the static coupling rows look contradictory but fit together. The first looks across the boundary and the second looks inside it.
- *Note:* "synchronous" reads as if quanta had to talk that way. A better reading is that a synchronous call ties two parts together while it lasts, so it can merge what static coupling kept apart.

#### Independent deployment includes the database
- A legacy system on a single database is one quantum. So is a monolith, by definition.
- A shared database with its own release schedule disqualifies the services around it from being separate quanta.
- Applied example (not from the books): six separately deployed APIs that all read one SQL Server instance look distributed, but one outage or schema change hits all six. That is one quantum.

#### High functional cohesion
- Related behaviour and data share one purpose. A `Customer` component with only customer behaviour has it; a `Utility` grab-bag does not.
- This limits the first criterion. A giant monolith deploys as one unit, but contains everything and so is rarely cohesive.
- Ideally a microservice models one domain or workflow.
- Quanta sit one level above components and often coincide with service boundaries.

#### Static and dynamic coupling
- **Static coupling** — how things are *wired*: operating system, frameworks, libraries, database, broker, orchestration platform. Would the service start without it? Method signatures, IP addresses and URLs count as contracts here.
- **Dynamic coupling** — how quanta *call* each other during a workflow. Fitness functions for it must be **continuous**, usually monitors, because the behaviour exists only at runtime.
- Book example: a microservice needs its database to operate (static). It calls another service only while a workflow runs (dynamic).
- *Note:* the terms wobble in *Fundamentals*, where "Component-Based Thinking" uses static coupling for synchronous communication. I keep the definitions above.

#### Why the concept is useful
1. It gives architects, developers and operations a **shared boundary** to discuss.
2. It informs **service granularity**: release cadence, who else is affected, which practices are needed.
3. It forces **databases and other common coupling points** into the analysis, where discussions often ignore them.

![Three services on one shared database form a single quantum. Two services with private databases that exchange only events form two.](./images/quantum.png)

### Four words for coupling
*Source: Fundamentals*

A working test for coupling: could changing one thing break the other?

| Kind | Question it answers | Example |
|---|---|---|
| **Semantic** | What is tied together by the problem itself? | Orders inherently involve inventory, catalogue, carts, customers and sales |
| **Implementation** | How did the team choose to realise those ties? | One database or several; monolith or services |
| **Static** | How is the system wired? | Services sharing a database or a component |
| **Dynamic** | What happens when quanta communicate at runtime? | One service calling another during a workflow |

- No architecture removes semantic coupling. The architect's real choices are in implementation coupling.
- Book example: `Catalog` and `Shipping` both need address data and depend on one shared component, which places them in the same quantum.
- *Note:* taken literally, any shared library would merge services into one quantum. A versioned package upgraded independently is a much weaker tie than a shared live database, and the book does not draw that line here.

### Bounded contexts: tight inside, loose outside
*Both books*

- **Bounded context** — from Eric Evans's *Domain-Driven Design* (2003). Everything about a domain is visible inside its boundary and opaque outside.
- Sharing one entity across an organisation brought tight coupling, harder coordination and complexity. With bounded contexts, each domain keeps its own `Customer` and translates where domains integrate. The same isolation covers database schemas.
- Contexts still communicate, but only **through a contract**, so implementation details do not leak. This applies to modular monoliths as well as microservices.
- It teaches the same lesson as locality in connascence: **keep implementation coupling in the tightest possible scope**. The wider the scope, the looser the coupling should be.
- **Brittle architecture** — one small change breaks apparently unrelated things far away.
    - Book example (*Fundamentals*): renaming a service field from `State` to `StateCode` is expected to affect one caller and breaks many.
    - Book example (*Evolutionary*): one application lets others read its tables. Its schema was an internal detail, but now any alteration can break applications its team does not even know about.
- Bounded context belongs to abstract design. The quantum is its counterpart in deployable, technical terms.
- Applied example (not from the books): billing's `Customer` has a tax number and payment terms; support's has a contact preference and open tickets.
- Applied example (not from the books): to rename a public JSON field, add the new one, support both, and remove the old one after consumers have moved.

### Counting quanta across styles
*Source: Evolutionary*

- **Monoliths** (layered, modular, microkernel): always one. A single deployment and a single database settle it.
- **Mediated event-driven**: one, although distributed. Both the database and the request orchestrator hold it together. Any part that everything needs draws a quantum around itself.
- **Broker event-driven with one relational database**: still one. Services that never touch the database are included if they rely on services that do.
- **Event-driven with two data stores**: two quanta, given no static dependencies between the groups and only asynchronous messages. Each runs alone, though it may not complete every workflow.
- **Microservices**: potentially one per service. Each can then have its own architecture characteristics, for example more scalability or security than its neighbours.
- **Microservices behind a tightly coupled user interface**: back to one. Most interfaces fail if part of the backend is missing, and differing performance or scale per service is hard to achieve when one screen calls them all synchronously.
- **Micro-frontends**: each service supplies its own interface elements to a shared canvas, where they communicate loosely through events. Service plus interface component then forms a quantum.
- **Two systems joined by an integration database**: one quantum, even when one of them is internally built from microservices.
- A **static quantum diagram** of how a legacy estate is wired shows what a change will affect and where to begin separating.
- Applied example (not from the books): five "microservices" share a PostgreSQL instance, and a migration requires releasing all five. Whatever the diagram says, that is one quantum.
- *Note:* counting has a grey area. The book lists the message broker and container orchestration as static coupling, yet draws two quanta that exchange messages. Read strictly, one shared broker would merge them. I would ask whether the shared piece forces joint *changes*, rather than whether it is merely shared.

### Why synchronous communication gets special attention
*Source: Fundamentals*

- During a synchronous call the caller is limited by the qualities of the service it calls.
- Book example: `Auction` calls `Payment` when an auction closes.
    1. `Payment` handles one request every 500 ms, about two per second.
    2. Many auctions end together.
    3. The first call works, then later ones start failing, because `Payment` does not scale like `Auction`.
    4. A message queue between them absorbs the burst until `Payment` catches up.
- A queue is a buffer, not extra capacity. Under constant overload it still overflows.

### Dynamic coupling: three linked forces
*Source: Evolutionary*

- **Communication** — synchronous or asynchronous.
    - Synchronous: the caller blocks until it receives a value or status, for example with gRPC.
    - Asynchronous: the caller posts a message, usually to a queue, and continues once it is acknowledged. A reply queue can return a result. Diagrams often omit the queues to reduce clutter.
    - The choice affects synchronisation, error handling, transactions, scalability and performance.
- **Consistency** — from atomic, all-or-nothing transactions to degrees of eventual consistency. Transactions across services are among the hardest problems in distributed systems, so the general advice is to avoid them. *Software Architecture: The Hard Parts* covers the topic.
- **Coordination** — orchestration (a central coordinator) or choreography (services react to each other). One service answering one request needs neither. The need grows with workflow complexity.
- The three form a **three-dimensional space** and pull on one another:
    - Transactions are easier with synchronous calls and orchestration.
    - Higher scale comes with asynchronous, eventually consistent, choreographed designs.
- In practice, build a matrix and check what moves when you change one force.
- Applied example (not from the books): "place order" calls payment synchronously because the customer is waiting, then publishes an event for email and loyalty points. One workflow holds two positions in the space, each chosen for a reason.

### Contracts: from strict to loose
*Source: Evolutionary*

- **Contract** — here, any format parts of an architecture use to convey information or dependencies. That includes library dependencies and caches, not just APIs.
- The spectrum:
    - **Strict**: XML schema, JSON schema, objects, and RPC including gRPC. Names, types and order must all match. Remote method calls such as Java's RMI are the extreme.
    - **Middle**: REST and GraphQL.
    - **Loose**: value-driven contracts, simple JSON, and key-value maps.
- Strict contracts attract architects because they resemble internal calls. The price is **brittleness**: contracts connect everything, so each change to one ripples outwards. Use them only where they bring an advantage.
- Book example, strict JSON: a schema for a share trade types the account, security identifier and number of shares, sets a minimum of 100 shares, and marks all three as required. JSON is not automatically loose.
- Book example, REST: a resource describing aircraft parts serves seat queries. Adding engine details later breaks nothing, because the client asks about a resource, not a procedure.
- Loose name-value pairs carry bare facts. They decouple strongly, but lose certainty and verification and push checks into application logic. **Fitness functions** often take over what the contract used to guarantee.
- *Note:* the format matters less than the compatibility rules. A versioned schema that allows only optional additions can be safer than untyped JSON, whose assumptions stay hidden until production. GraphQL is also strongly typed and supports writes, so "loose" and "read-only" describe how it is used here, not what it is.

#### Stamp coupling and "need to know"
- Book example:
    1. A wishlist service holds only a customer's identifier and needs the name.
    2. The customer profile holds much more, such as address and country.
    3. The wishlist's GraphQL view asks for the name alone.
    4. Had the architect included every field just in case, a change to an address field would break a consumer that never used it.
- **Stamp coupling** — passing a whole structure when the receiver needs part of it. It is usually an antipattern: fragility with little benefit.
- The remedy is to keep contracts at a **need-to-know** level.
- Applied example (not from the books): a consumer-driven contract test asserts only on `name`. The provider can then see exactly which fields are free to change.

![Contracts range from strict, such as RPC, through REST and GraphQL, to loose name and value pairs.](./images/contract-spectrum.png)

**Code sketch** (not from the books, TypeScript): the same response read strictly and tolerantly.

```typescript
// Too strict: a new optional field from the provider breaks this consumer.
export function parseStrict(json: Record<string, unknown>) {
  const known = ["id", "name"];
  const extra = Object.keys(json).filter(k => !known.includes(k));
  if (extra.length) throw new Error(`Unexpected fields: ${extra}`);
  return json as { id: string; name: string };
}

// Tolerant reader: check what you use, ignore the rest.
export function parseName(json: Record<string, unknown>): string {
  if (typeof json.name !== "string") throw new Error("Contract broken: name must be text");
  return json.name;
}
```

**Need to know** (not from the books, GraphQL): ask for one field, and the other side stays free to change the rest.

```graphql
query WishlistOwner($id: ID!) {
  customer(id: $id) { name }   # not address, country or loyalty tier
}
```

### From scope to style: the decision tree
*Source: Fundamentals*

Start with the analysis of characteristics and domain, then:
1. **One set or several?** One set points to a monolith; several sets, or domain constraints, point to a distributed architecture.
2. **Choose quantum boundaries** (distributed only).
3. **Choose persistence.** A monolith normally has one database, deployed in lockstep with the code, and its path ends here. A distributed system can share a database, as event-driven systems often do, or split data by service, as microservices do.
4. **Choose communication between quanta** (distributed only): synchronous or asynchronous.
- Synchronous communication in step 4 can redraw the boundaries from step 2, so treat the tree as a loop.
- *Note:* "one set means monolith" is a quick first cut. Team structure and release independence can also justify distribution.

![If every part has the same needs, choose a monolith with one database. Otherwise draw quantum boundaries, assign data, then choose communication, which may redraw the boundaries.](./images/scope-to-style.png)

### Kata: Going Green
*Source: Fundamentals*

Going Green buys, recycles and resells used electronics through public kiosks and a website.
- The customer describes a device, gets a bid, then deposits the device in a kiosk or mails it in. The company assesses it, pays, resells or recycles it, and produces reports.
- Three clusters of characteristics emerge:

| Quantum | Services | Needs |
|---|---|---|
| Customer-facing | Quote, Item Status | Scalability, availability, agility |
| Assessment | Assessment | Maintainability, deployability, testability (together: agility) |
| Back office | Receiving, Recycling, Accounting, Reporting | Security, data integrity, auditability |

- Each cluster has its own database, giving seven services, three databases and three quanta.
- Assessment stands alone for a business reason: profit comes from reselling recent, valuable devices, so assessment rules must change as fast as new models appear.
- One system meeting all eight characteristics is possible but difficult: fast deployment conflicts with auditability, and the public interface needs far more scale than the rest.

### Scope in the cloud
*Source: Fundamentals*

- **Cloud as a container host** — consider the characteristics of your containers and the constraints of the orchestrator, such as Kubernetes.
- **Cloud services as building blocks** (triggered functions, managed databases) — your characteristics depend on what the provider promises and actually delivers.
- Elasticity, once hard-won, is now a setting. The new worries are provider availability and security.
- Applied example (not from the books): a function that scales to thousands of instances in front of a database with a 100-connection limit has the elasticity of the database.

### In my own words
- Ask which part of the system needs a quality, not whether the system needs it.
- A quantum is what stands or falls together, database included.
- Different needs suggest a boundary; similar needs suggest leaving things together.
- A synchronous call borrows the weaknesses of the service being called.
- Coupling has a kind, a distance and a reach. Improve whichever is cheapest to change.
- The real boundary of a service is everything that must move or be running with it, not its repository.
- One shared database can cancel the benefit of a dozen separate services.
- Ask for only the data you use, and the other side stays free to change.
- Duplicate domain concepts, but share operational plumbing, and keep the two on separate axes.
- When a contract is loosened, the lost certainty has to return as a test or a monitor.

### Recall questions
- One user interface sits in front of four independently deployed services, each with its own database. One quantum or four? (By data ownership, the services look like four. Argue how synchronous calls from a shared interface that needs all of them could change that.)
- How do static and dynamic coupling differ, and which requires continuous fitness functions? Give an example of each.
- Why does synchronous communication affect operational characteristics more than asynchronous communication?
- What do strength, locality and degree measure, and why must the first two be judged together?
- Define the architecture quantum, say what it lets you decide, and explain why mediated event-driven architecture has only one.
- Name the three forces of dynamic coupling and one way they affect each other.
- Why do microservices duplicate `Customer` but share monitoring?

### Try this / Connect it
- Find one synchronous call whose target scales worse than its caller, and decide whether a queue would help.
- Connect to "Microservices Architecture" for granularity and "Event-Driven Architecture Style" for communication choices.
- Draw the static quantum diagram of a system you know. Circle everything that must be present for each service to start, then count the circles that do not overlap.
- Pick one API consumer and list the fields it really reads. Compare them with the fields its contract demands.
- Add connascence names to your code review vocabulary for two weeks and see whether comments become more specific.
- List your shared internal packages and mark each for abstraction and volatility. Those that change often are candidates for duplication.
- As a meetup exercise, refactor a small sample step by step from connascence of position or meaning to connascence of name.

### Open questions
- How much shared infrastructure can two quanta have before they are really one?
- When duplicated concepts drift apart, how do you tell healthy divergence from an unnoticed bug?

## Component-Based Thinking

> What are the functional building blocks of the system, and how do you find good ones before choosing a style? Characteristics say how well a system must work; components say what it does. The style decision needs both.

*Source: Fundamentals*

### Logical components
- **Component-based thinking** — seeing a system as interacting logical components that carry out business functions. An architect works at this level, above classes.
- Book analogy: a house's floor plan shows rooms, each with a purpose. Managing inventory, shipping orders and processing payments are the rooms of an order system.
- **Logical component** — a building block that performs one business function, normally visible as a directory or namespace.
    - Leaf folders containing source code are components; the folders above them are domains and subdomains.
    - Book example: `order_entry/ordering/payment` is the Payment Processing component, and `order_entry/processing/fulfillment` is Order Fulfillment.
- You can therefore read a system's logical architecture from its folder tree.
- Applied example (not from the books): if the top folders of an API are `controllers`, `services` and `repositories`, the tree tells you the framework but not the business. `billing`, `enrolment` and `reporting` tell you what the system is for.

### Logical versus physical architecture
| | Logical | Physical |
|---|---|---|
| Shows | Components, their interactions, actors, data repositories | Services, user interfaces, databases, queues |
| Answers | What does the system do, and how is that divided? | How is it built and deployed? |
| Should match | The directory or namespace structure | One or more architecture styles |

- The logical view is largely independent of deployment. You can draw it before deciding on a monolith or services.
- Many architects skip straight to the physical view. The authors advise against it for two reasons:
    - Functionality gets hidden. Payment logic spread over several services is hard to see as one thing.
    - Teams get no guidance on organising code, so the result is hard to maintain, test and deploy.

### The component cycle
1. Identify initial core components.
2. Assign user stories or requirements to them.
3. Analyse roles and responsibilities.
4. Analyse architecture characteristics.
5. Refactor or add components, then return to step 2.

- The loop applies to new systems and to every significant change, and it never really ends.
- Book example: adding in-store pickup to an order system brings scheduling code and changes to ordering, which may mean new components, changed ones or both.

![Start with best-guess components, assign user stories, analyse roles and characteristics, restructure, and repeat.](./images/component-cycle-process.png)

### Start with a best guess
- The common mistake is trying to perfect the first set of components at the moment you know least.
- **Empty bucket** — an initial component is only a name suggesting a role. It gains meaning once stories are assigned.
- Detailed requirements are unnecessary at this point. Major user actions or processing flows are enough.

### Workflow approach
- Walk through the main happy paths and give each step a component.
- Book example, an order-entry system in eight steps:

| Step | Component |
|---|---|
| Browse the catalogue | Item Browser |
| Place the order | Order Placement |
| Pay | Order Payment |
| Email the order details | Customer Notification |
| Prepare the order | Order Fulfillment |
| Ship it | Order Shipment |
| Email that it shipped | Customer Notification |
| Track the shipment | Order Tracking |

- Eight steps give seven components, because both emails share one.
- Model the major flows only; the rest will surface later.

### Actor/Action approach
- List the actors, then their main actions, then map actions to components. It suits systems with several kinds of user.
- The system itself always counts as an actor, for automated work such as billing or restocking.
- Book example, the same order system with three actors:
    - **Customer** — Item Search, Item Details, Order Placement, Order Cancel, Customer Registration, Customer Profile.
    - **Order packer** — Order Fulfillment (choosing the box and marking the order ready) and Order Shipment.
    - **System** — Inventory Management, Supplier Ordering, Order Payment.
- It usually produces more components than the Workflow approach, depending on how many workflows you model.
- Applied example (not from the books): for a meetup site, the actors are attendee, organiser, speaker and system. The system actor reveals "send reminder" and "close RSVPs at capacity", which a page-by-page design would probably miss.

### The Entity Trap
- **Entity Trap** — an antipattern: deriving components from data entities, giving Customer Manager, Item Manager and Order Manager.
- Three problems:
    1. **The name says nothing.** An Order Manager "manages orders". `Validate Order` states a job.
    2. **It becomes a dumping ground.** Validation, placement, history, fulfilment, shipping and tracking all land there, as in a kitchen-sink utility class.
    3. **It grows too coarse** to maintain, test or deploy reliably.
- Warning suffixes: Manager, Supervisor, Controller, Handler, Engine, Processor.
- If the system truly is create-read-update-delete over entities, the authors say to use a CRUD framework or a low-code tool instead of designing an architecture.
- *Note:* the suffix test is a prompt, not proof. The book's own `Inventory Management` is close to "Inventory Manager". What counts is whether the responsibility is narrow. The CRUD advice is also a little glib, since simple screens can still have serious security or audit needs.
- Applied example (not from the books): a 3,000-line `UserService` in a .NET API is this trap at class level. Splitting by action (register, reset password, change plan) gives each piece one reason to change.

### Assigning user stories
- Stories fill the buckets, and a story that fits nowhere signals a missing component.
- Book example, starting with Order Placement, Order Fulfillment, Order Shipment and Inventory Management:
    1. "Validate my order" goes to Order Placement, where the customer is already interacting.
    2. "Tell me what size box to use" goes to Order Fulfillment, which owns packing.
    3. "Email me at each status change" concerns three components. The code needs one home and should not be copied three times, so a new Customer Notification component appears and the other three call it.

### Analysing roles and responsibilities
- The concern here is **cohesion**: how closely, and how much, a component's operations belong together. A component can be cohesive and still too big.
- Technique: write a **role and responsibility statement** and look at its grammar. Many commas, or phrases like "and", "also", "in addition" and "as well as", suggest too many jobs.
- Book example: Order Placement holds eight responsibilities: validate, show the cart, determine the address, collect payment details, generate an ID, apply payment, adjust inventory and email a summary.
    - All relate to placing an order, but the last three are different jobs.
    - They move to Payment Processing, Inventory Management and Customer Notification, leaving five.
- Applied example (not from the books): use the same check on an AI-generated module. Ask for a one-sentence description, and if it needs three "and"s, split the module before reviewing details.

### Analysing characteristics
- Functionally identical work may need splitting because its qualities differ. If one input area serves hundreds of concurrent users and another only a few, one component is wrong for both.
- Smaller components are easier to maintain and test, and can improve scalability, elasticity and fault tolerance.
- This step requires knowing the important characteristics first, so identify them before the logical architecture.

### Expect to restructure
- Two reasons to iterate: nobody can foresee every edge case, and understanding of where behaviour belongs grows as the team builds.
- Do it together with developers, and in maintained systems as well as new ones.

### Component coupling
- Components are coupled if they communicate, or if a change to one may affect the other even without communication.
- **Static coupling** — in this chapter, components communicating synchronously. It has two directions:
    - **Afferent coupling (CA)** — incoming, fan-in: how many components depend on this one. Order Placement and Order Shipment both call Customer Notification, so its CA is 2.
    - **Efferent coupling (CE)** — outgoing, fan-out: how many this one depends on. Order Placement calls Order Fulfillment, so its CE is 1.
- **Temporal coupling** — dependencies of timing or transaction. Order Placement must run before Order Shipment. Tools rarely detect it; design documents or failures reveal it.
- *Note:* this clashes with "Scope, Quanta and Contracts", where static coupling is the wiring and runtime communication is *dynamic* coupling. I would keep that chapter's meaning at system level and treat this one as "a direct dependency in code".
- Applied example (not from the books): integration tests that pass only in a certain order have temporal coupling through shared data. Nothing in the import graph shows it.

### The Law of Demeter
- **Law of Demeter**, or **Principle of Least Knowledge** — a component should know little about the others. In the authors' telling, the goddess Demeter grew the world's grain without knowing what people did with it.
- Key insight: knowing that something must happen is coupling, even if another component does it.
- Book example:
    1. Order Placement tells Inventory Management to reduce stock. If stock is low, it also tells Supplier Ordering to restock and Item Pricing to adjust the price. Finally it triggers the email.
    2. Inserting a go-between for the stock call would not help, because Order Placement would still have one outgoing call.
    3. The low-stock knowledge moves to Inventory Management, which now contacts Supplier Ordering and Item Pricing.
    4. Order Placement's outgoing links fall from four to two, and Inventory Management's rise from zero to two.
- The total stays at four. The law usually **redistributes** coupling and does not necessarily reduce it.
- *Note:* the gain is still real, because the rule now sits beside the data it concerns. Judge the move by where knowledge belongs, not by the count.
- Applied example (not from the books): a checkout endpoint that decides when to refresh a search index knows too much. Let the catalogue module decide after its own data changes.

### Case study: Going, Going, Gone
The online auction kata, using Actor/Action.
- **Bidder** — watch the video stream, watch the bid stream, place a bid.
- **Auctioneer** — enter live bids, receive online bids, mark items sold.
- **System** — start the auction, make payment, track bidder activity.

Six initial components:
- **Video Streamer** and **Bid Streamer** — read-only views for bidders.
- **Bid Capture** — takes bids from everyone.
- **Bid Tracker** — the system of record.
- **Auction Session** — starts auctions and triggers payment and follow-up when an item is won.
- **Payment** — a third-party card processor.

The characteristics analysis then changes the design:
1. One Bid Capture makes functional sense, since a bid is a bid.
2. Bidders may number in the thousands and need scalability and elasticity. The auctioneer does not.
3. The auctioneer needs more reliability and availability. A bidder dropping out is bad; an auctioneer dropping out is a disaster.
4. So Bid Capture splits, with a new **Auctioneer Capture** feeding both Bid Streamer and Bid Tracker. Bid Tracker unifies the two sources.

- The design is still unfinished: registration and payment administration, for instance, are missing.
- There is no single true design. Compare options objectively and take the "least worst" set of trade-offs.

### On to architecture styles
- The next part of the book catalogues styles, each a named bundle of known trade-offs that helps match a structure to a business problem.

### In my own words
- Decide what the system does before deciding how to deploy it.
- First components are guesses that stories will correct.
- Name components after work, not after nouns in the database.
- Count the "and"s in a component's description.
- Decoupling mostly means moving knowledge to where it belongs.

### Recall questions
- How does a component usually show up in an application or service?
- What is the Entity Trap, and why does it lead to poor components?
- When would you prefer the Workflow approach to Actor/Action? (Consider one dominant flow against many kinds of user.)
- How do technical and domain partitioning differ, with an example of each? When does each have the advantage? ("Foundations of Architecture Styles" develops this.)
- Why was Bid Capture split although both halves do the same thing?

### Try this / Connect it
- Write a one-sentence responsibility statement for each top-level folder in a repository, and mark the ones with too many conjunctions.
- Run Workflow and Actor/Action on the same small feature and compare the results.
- Find one component that knows about a follow-up step it does not own, and move that knowledge.
- Connect to "Automating Architectural Governance": a fitness function can keep new component boundaries intact.

### Open questions
- How small is too small for a component inside a monolith?

# Protecting the architecture

How to know that the important qualities are still there, and how to change the system without losing them.

## Measuring Architecture Characteristics

> How do you turn words like "agile" or "fast" into something you can check?

### Why characteristics are hard to pin down
*Source: Fundamentals*

Three obstacles:
- **Vague meaning** — there is no physics behind "deployability" or "wicked fast".
- **Conflicting definitions** — departments in one company can disagree about what "performance" means.
- **Too composite** — agility is really a bundle of modularity, deployability and testability.

One remedy covers all three: decompose the composite until you reach parts that can be measured objectively, then agree on those definitions. The result is a **ubiquitous language** for architecture.
- Applied example (not from the books): replace "the API must be reliable" with "99.9% of requests return a non-5xx response over 30 days, measured at the gateway".

### Operational measures: look past the average
*Source: Fundamentals*

- Book example: a team tracks mean response time. An edge case makes 1% of requests ten times slower, and with enough traffic the mean barely moves. Tracking the maximum as well exposes the outliers.
- *Note:* the maximum is noisy, since one garbage-collection pause can define it. Percentiles are the better tool, and the authors do turn to the 95th-99th percentile in "Foundations of Architecture Styles".

### Statistical models instead of fixed targets
*Source: Fundamentals*

- Mature teams derive expectations from observed behaviour.
- Book example: a video streaming service measures scale over time, builds a prediction model and raises an alarm when live metrics leave the predicted range.
    - An alarm means either that the model is wrong or that the system is. Both are worth knowing.

### Performance has many flavours
*Source: Fundamentals*

- General request/response time is only one meaning. Teams now set a **performance budget** for each specific part of an application.
- **First contentful paint** and **first CPU idle** describe what a web user, especially on mobile, actually experiences.
- User research puts the ideal first-page render at a fraction of a second.
- **K-weight budget** — a cap on the bytes a page may download, because a weak mobile network can carry only so much.
- Metrics evolve with devices and tools, so revise the list.
- Applied example (not from the books): fail the pull request when the compressed JavaScript bundle passes an agreed size.

### Structural measures and cyclomatic complexity
*Both books*

- No metric scores the overall internal quality of an architecture. Existing tools each cover a narrow aspect.
- **Cyclomatic complexity (CC)** — Thomas McCabe Sr.'s 1976 measure of the number of independent paths through code.
    - One function: `CC = E - N + 2` (edges and nodes). General form: `CC = E - N + 2P`, where P counts connected components.
    - No decision gives 1; one `if` gives 2. The books' example, with an `if`, an `else if` and an `else`, scores 3.
- What is a good value?
    - The industry usually accepts anything under 10. The authors prefer **under 5**.
    - **Crap4J** combines CC with test coverage. Above 50, no coverage can redeem the code.
    - The worst case Neal met was a C function of more than 4,000 lines, full of GOTOs, scoring over 800 at the heart of a commercial product.
- CC cannot separate **essential complexity** (the problem is hard) from **accidental complexity** (we made it hard). A person has to.
- **Test-driven development** tends to lower CC as a side effect, since each step adds only what a small test needs.
- Check generated code too: the *Fundamentals* authors find that generative AI often uses brute force and adds accidental complexity.
- *Note:* both books muddle the arithmetic, using 2 nodes while the diagram draws 4 boxes. The practical shortcut is decision points plus one.
- Applied example (not from the books): run a complexity rule on changed files only. An AI-written handler scoring 14 gets a review question: is this branching in the business rule, or could a lookup table replace it?

**Code sketch** (not from the books, TypeScript): lowering complexity by turning branches into data.

```typescript
// Complexity 4: three decisions plus one.
export function shippingCents(region: string): number {
  if (region === "local") return 500;
  else if (region === "national") return 1200;
  else if (region === "international") return 3500;
  throw new Error(`Unknown region: ${region}`);
}

// Complexity 2: the rule became data, and only one decision is left.
const RATES: Record<string, number> = { local: 500, national: 1200, international: 3500 };

export function shippingCentsFromTable(region: string): number {
  const rate = RATES[region];
  if (rate === undefined) throw new Error(`Unknown region: ${region}`);
  return rate;
}
```

### Process measures
*Source: Fundamentals*

- **Testability** — code coverage is the usual proxy, but 100% coverage with weak assertions proves nothing.
- **Deployability** — percentage of successful deployments, deployment duration, and bugs caused by deployments.
- Process goals can shape structure. If easy deployment and testing are priorities, modularity and isolation become architectural requirements.
- *Note:* coverage shows how much was tested, not how testable the design is. The number of mocks per test may say more.

### In my own words
- If you can't measure a characteristic, break it down until you can.
- Metrics raise questions; people still have to interpret them.

### Recall questions
- Why should an architect care about cyclomatic complexity, and what can it not tell you?
- What property must a characteristic have before you can write a fitness function for it? (Hint: an objective definition.)

### Try this / Connect it
- Pick one vague quality word your team uses and write a measurable definition on one line.

## Fitness Functions

> What keeps an architecture heading in the right direction while everyone changes it? Objective checks, and a vocabulary for choosing the right kind.

### Governance is the next thing to automate
*Both books*

- **Governance** — from a Greek word for steering. **Architectural governance** looks after design principles, good practices and known traps while software is being built.
- The authors of *Evolutionary* did not set out to solve governance. They noticed later that fitness functions fit it closely.
- Modularity is the classic victim: everyone values it, and no deadline ever demands it. It is **important but not urgent**.
- The old instruments were code reviews and review boards. They are slow, bureaucratic, and let important things slip.
- Automation follows a repeated pattern, replacing a painful manual job with a small automated one:
    1. **Integration.** Kent Beck's C3 team took practices that had worked to the extreme, creating eXtreme Programming (XP). Frequent merging went with fewer problems, so everyone committed to the main line at least daily: **continuous integration**.
    2. **Operations.** The DevOps movement replaced hand-installed machines with provisioning tools such as Puppet and Chef.
    3. **Governance.** Fitness functions attached to continuous integration turn metrics and rules into a regular integrity check.
- A late integration phase lets conflicts multiply into a Big Ball of Mud. Late governance fails in the same way.

### What a fitness function is, and where the idea comes from
*Both books*

- In evolutionary computing, solutions emerge through many small **mutations**. An objective score, the **fitness function**, says how close each result is to the goal. Rebecca Parsons brought the concept to architecture from that background.
- The travelling salesperson illustrates it in both books:
    - A genetic algorithm looks for good routes between cities. One function may score route length, another cost and a third time away.
    - In a **roulette mutation**, constants are replaced with random ones. If the developer sees that smaller numbers give better routes, a fitness function is written to steer the mutation that way.
- **Architectural fitness function** — any mechanism giving an objective integrity check of one or more architecture characteristics.
    - *Any mechanism*: it need not be code. A mandatory manual review can qualify.
    - *Objective*: people looking at the same result must reach the same verdict.
- *Evolutionary* names five sources, and leaves the list open:
    - **Monitors** — performance, scalability and other operational concerns.
    - **Code metrics** — design criteria, often checked inside unit tests.
    - **Chaos engineering** — injected faults that force teams to build in resilience.
    - **Architecture testing frameworks** — structural rules written as automated tests.
    - **Security scanning** — relevant even when another department owns security, because it constrains design.
- Domain code usually lives on one platform, so one testing library is enough. Characteristics are spread across the ecosystem, so their checks are too.
- Code quality, DevOps metrics and security used to be separate conversations. Together they turn fuzzy "nonfunctional requirements" into concrete thresholds.
- None of this is new, as the authors concede. What is new is **unification**: a new view of existing tools, not a framework to install.
- Not every test is a fitness function. The deciding question is whether it verifies an architectural concern.
- Applied example (not from the books): a nightly load test that fails if p95 latency at twice normal traffic exceeds normal p95 by more than 20% is a scalability fitness function.

### First example: component cycles
*Both books*

- **Component cycle** — components that depend on each other in a loop. None can be reused without dragging the others along, and the system drifts towards a Big Ball of Mud.
- The cause is mundane: IDEs offer to import a class, and developers accept by reflex. Code review helps but arrives late, after a week of careless imports.
- Book example: three Java packages form a cycle through different classes. The first uses the second, the second the third, and the third the first.
- Two tools check for it in a unit test:
    - **JDepend** analyses the packages and fails if any cycle exists.
    - **ArchUnit** divides the code into slices by package pattern and asserts that the slices contain no cycles.
- The check fires in the continuous build, so nobody has to remember.
- *Note:* in that illustration no pair of classes forms a loop. The cycle exists only at package level, which is why a reviewer reading one file would miss it.
- Applied example (not from the books): in a TypeScript repository, a dependency-graph linter can fail the pull request on circular imports. This is especially useful when an AI assistant adds imports freely.

![Orders, billing and customers depend on each other in a loop. An interface owned by customers and implemented by orders breaks it.](./images/component-cycle.png)

**Code sketch** (not from the books, Java with ArchUnit): fail the build when feature packages form a loop.

```java
@ArchTest
static final ArchRule features_are_free_of_cycles =
    slices().matching("com.example.shop.(*)..")
        .should().beFreeOfCycles();
```

**Code sketch** (not from the books, dependency-cruiser): the same rule for TypeScript or JavaScript, plus one that keeps the domain pure.

```javascript
module.exports = {
  forbidden: [
    {
      name: "no-cycles",
      comment: "A module in a loop cannot be tested or reused alone.",
      severity: "error",
      from: {},
      to: { circular: true },
    },
    {
      name: "domain-stays-pure",
      comment: "Business rules must survive a change of database or web framework.",
      severity: "error",
      from: { path: "^src/domain" },
      to: { path: "^src/(http|db)" },
    },
  ],
};
```

### Three more everyday examples
*Source: Evolutionary*

- **Performance** — every service call must answer within 100 ms.
    - A test measures the response and fails above the limit. Each new service gets one.
    - "Performance" has many measures, such as request/response time or first contentful paint from **Lighthouse** on mobile. Govern the ones that matter, not all of them.
- **Coding standards** — an upper limit on **cyclomatic complexity**, a measure of how complicated a function is, enforced by a test in continuous integration.
- **Database failover** — recovery should be automatic, but starting the drill, and perhaps judging it, may sensibly stay manual. Script what you can.
- There will never be a single overall score such as "42". The gain is an **unambiguous conversation** about the state of the architecture and the effect of a proposed change.

**Code sketch** (not from the books, TypeScript): a speed limit that explains itself when it fails.

```typescript
export function percentile(samples: number[], p: number): number {
  const sorted = [...samples].sort((a, b) => a - b);
  return sorted[Math.ceil((p / 100) * sorted.length) - 1];
}

// Objective, automated, and the message says why the rule exists.
export function assertFastEnough(samplesMs: number[], limitMs = 300): void {
  const p95 = percentile(samplesMs, 95);
  if (p95 > limitMs) {
    throw new Error(
      `Search p95 is ${p95} ms, limit ${limitMs} ms. ` +
      `Shoppers leave when search is slow; see the decision record on search speed.`);
  }
}
```

### The six categories at a glance
*Source: Evolutionary*

| Category | Question | Options |
|---|---|---|
| Scope | One aspect or a combination? | atomic / holistic |
| Cadence | When does it run? | triggered / continual / temporal |
| Result | Is the target fixed? | static / dynamic |
| Invocation | Who runs it? | automated / manual |
| Proactivity | When was it conceived? | intentional / emergent |
| Coverage | Does it need domain knowledge? | normally no |

### Scope: atomic or holistic
*Source: Evolutionary*

- **Atomic** — one context, one aspect. The cycle check is atomic.
- **Holistic** — a shared context and several aspects together, to find features that work alone and fail in combination.
- Book example, security against scalability:
    1. The security check limits how stale data may be.
    2. The scalability check requires a number of concurrent users within a latency range.
    3. The team adds caching, and scalability passes.
    4. With caching off, security passes too.
    5. With caching on, data is too old and the **holistic** check fails.
- Testing every combination is impossible, so choose the important interactions. The difficulty of building a check also tells you what that characteristic is worth to you.

### Cadence: triggered, continual or temporal
*Source: Evolutionary*

- **Triggered** — runs on an event: a developer's test run, a pipeline stage, a tester's session.
- **Continual** — verifies constantly, for things a test environment cannot show well, such as average transaction time.
    - A monitor alone is **not** a fitness function. It becomes one when an alarm fires outside an objective limit.
    - **Monitoring-driven development (MDD)** — uses production monitors to assess technical and business health, instead of relying only on tests.
- **Temporal** — includes time in the assessment. Three uses:
    - A reminder to check an encryption library for important updates.
    - A **break upon upgrade** test, which wraps a feature back-ported from a future framework release. It fails at the upgrade and forces a fresh look, since the back port often clashes with the real feature. Ruby on Rails is the example.
    - Increasingly insistent reminders to upgrade a core framework, using **Dependabot** or **snyk**, once company criteria are met, such as the first patch release. Upgrades are important but never urgent, and skipping several major versions hurts.
- Applied example (not from the books): a test that fails when a feature toggle is more than 90 days old, naming the toggle and its owner.

**Code sketch** (not from the books, TypeScript): a temporal check for forgotten feature toggles.

```typescript
export interface Toggle { name: string; owner: string; created: string }

// A temporal fitness function: nothing in the code changed, but time passed.
export function expiredToggles(toggles: Toggle[], today: Date, maxDays = 90): string[] {
  const age = (t: Toggle) => (today.getTime() - Date.parse(t.created)) / 86_400_000;
  return toggles
    .filter(t => age(t) > maxDays)
    .map(t => `${t.name} is ${Math.floor(age(t))} days old. Ask ${t.owner} to remove it.`);
}
```

### Synthetic transactions
*Source: Evolutionary*

- **Synthetic transaction** — a production request flagged as artificial. It follows the normal path, often with a correlation ID, until the last step sees the flag and does not commit it.
- It protects knowledge of real behaviour across services, and runs continually beside real traffic.
- The warning story: someone forgot the flag and hundreds of appliances were delivered. That mistake can have its own fitness function, checking that everything annotated as synthetic sets the flag.

### Case study: triggered or continuous?
*Source: Evolutionary*

- An order orchestrator calls order placement, payment and inventory, and alone holds the workflow state. If those services call each other directly, that state becomes unreliable.
- Cycle checkers work at compile time within one platform. Services use mixed stacks, so the team must probably **build its own check**.

| | Continuous | Triggered |
|---|---|---|
| How | Services report whom they call, by monitoring port or message queue; the orchestrator or a utility service validates | The pipeline regularly collects log files and examines the calls |
| Strength | Immediate reaction | No likely runtime impact |
| Cost | Resources, and possibly performance and scalability | Delay before a violation is seen |
| Choose when | The violation is critical, for example security | The delay is harmless |

- *Note:* the log version sees only what services log. A forgotten log line looks like good behaviour, so checking the logging is a prerequisite.

### Result: static or dynamic
*Source: Evolutionary*

- **Static** — the desired value is set in advance: pass/fail, a number range, membership of a set. An acceptable range for average complexity is static.
- **Dynamic** — the target moves with context. Response time may degrade slightly as concurrent users rise, but not past the point where it becomes a problem.
- Dynamic does not mean subjective: the rule for adjusting is itself objective.
- Applied example (not from the books): p95 under 200 ms up to 500 users, then under 350 ms up to 2,000.

### Invocation: automated or manual
*Source: Evolutionary*

- Automate by default, in continuous integration and deployment pipelines.
- Manual checks remain for two reasons: some things resist automation (legal requirements, exploratory testing), and some teams are not there yet (QA still done by hand).
- Manual checks still deserve a definition and a place as a pipeline stage. Reduce them over time.

### Proactivity: intentional or emergent
*Source: Evolutionary*

- **Intentional** — defined at project inception or through formal governance, sometimes with enterprise architects.
- **Emergent** — added when you notice behaviour that needs governing, because unknown unknowns are certain.
- One often becomes the other: a check starts as deliberate protection and grows more nuanced. Fitness functions are part of the codebase and change with the requirements.
- Applied example (not from the books): after an incident caused by a missing timeout, add a check that every HTTP client configures one. The post-mortem action becomes permanent.

### Coverage: keep the domain out
*Source: Evolutionary*

- **Litmus test**: does verifying this need domain knowledge?
    - Elasticity, the ability to absorb sudden bursts of users, means the same for a gaming, catalogue or streaming site, so it is a fitness function.
    - A change of address needs domain knowledge, so it belongs to ordinary tests.
- The same framework may run both. Keep the suites separate to avoid duplicated effort.
- There is no standard set per industry, even in finance. Teams value different things to what the authors call "an annoyingly wide degree".

### Ownership, and why there is no framework to download
*Source: Evolutionary*

- Architects usually write them. **Architects and developers** together maintain them and keep them passing.
- A failure is good news, provided the developer understands its purpose well enough to repair it. Otherwise governance feels like a burden.
- Publish results somewhere visible so they influence daily coding.
- Ready-made tools are scarce because the concerns are so varied. A little programming "glue" is normally enough.
- **Outcomes over implementations**: concentrate on what is measured and why. The check may use a different stack from the application. Ideally it resembles a pure function, with inputs, an output and no side effects.
- *Note:* the "no side effects" ideal fits poorly with chaos engineering and synthetic transactions, both on the book's own list. Treat it as a goal for reporting a result, not a rule for every mechanism.

### PenultimateWidgets' spreadsheet
*Source: Evolutionary*

- Architects planning a new platform listed the "-ilities" they wanted: scalability, security, resiliency and others.
- The harder question was how to **keep** them while features were added.
- They turned each row into a fitness function, rewording some to be objectively testable, and ran them in the deployment pipeline instead of checking occasionally.

### The system-wide fitness function
*Source: Evolutionary*

- **System-wide fitness function** — the whole collection of individual ones: unit, contract and integration tests, monitors, and architecture and process metrics.
- It is a way of thinking, and probably never gets calculated. It shows what matters and helps to prioritise.
- Not everything can be optimised together. Encryption makes security better and performance worse, and each stakeholder believes their concern comes first. The functions do not settle the trade-off; they show the forces using **objective measures**.
- Applied example (not from the books): written limits on debt and margin of safety do the same for a value investor. They do not decide, but they expose the compromise.
- The authors cite Russell Ackoff: a system is the product of its parts' interactions, not their sum. This is also the best argument for holistic checks.
- Software cannot wait millions of years for random mutation. **Dog breeding** is the better analogy: chosen traits give quick results.
- Without guidance you have merely **reactionary** architecture. Identify the important dimensions early.
- Book example (*Fundamentals*): fast time to market requires **agility**, a composite of maintainability, testability and deployability. A style may support it while weak engineering practices prevent it. Fitness functions reveal the gap, and the architect then realigns the practices or the architecture.

### In my own words
- A fitness function turns "we care about X" into a check that can fail, and that runs by itself.
- Automate the important things that nobody will ever call urgent.
- The invention is the shared name: old, separate checks become one governance toolkit.
- Checks that pass alone can fail together, so test the dangerous pairs.
- A failing check must explain itself, or people will learn to work around it.

### Recall questions
- What makes a mechanism an architectural fitness function, and which tests are excluded?
- Design a fitness function for scalability. What exactly would make it fail?
- Why is code review alone too late to prevent cyclic dependencies?
- How can caching pass two atomic checks and fail a holistic one?
- Give three uses of temporal fitness functions.
- Why is the system-wide fitness function useful if nobody calculates it?

### Try this / Connect it
- Add a single dependency rule to CI, with a failure message that explains the reason for it.
- Connect to "Architectural Decisions": each decision record can name the fitness function that checks compliance.
- Classify five checks you already run using the table of categories. Look for the empty options, usually holistic and temporal.
- Add a cycle check to one repository. If it fails, record the present count as the maximum and lower it gradually.

### Open questions
- Who may loosen a threshold, and what evidence should they need?

## Automating Architectural Governance

> How can architects make sure that principles are followed without policing people by hand? By turning rules into checks that run continuously, from a single method up to the whole enterprise.

### A map from code to enterprise
*Source: Evolutionary*

- The examples are ordered by scope: **code, application, integration, enterprise**.
- It runs from import direction and complexity at the bottom to chaos engineering and zero-day security checks at the top.
- Generic tools are plentiful at the bottom. The higher you go, the more specific the problem and the more you write yourself.
- Software lacks the predictive mathematics of other engineering fields, but some code metrics do say something about structure.

### Directionality of imports
*Source: Evolutionary*

- Protects: which package may depend on which. Fires: as a unit test, before the code is committed.
- Book example with JDepend and JUnit:
    1. Declare the persistence, web and util packages.
    2. State that persistence and web may each depend on util.
    3. Analyse the code and assert that reality matches the declaration.
- The authors prefer this to strict guidelines and scolding. Developers stay with the domain problem, and the rules live in one executable place.
- Applied example (not from the books): in a TypeScript service, a test reads every import under `src/domain` and fails if one points to `src/http` or `src/db`.
- *Note:* the text says the test fails when persistence imports util, but the code explicitly allows that. The forbidden case would be something like util importing persistence.

### Herding: tightening the limit gradually
*Source: Evolutionary*

- A strict limit on a neglected codebase fails everywhere on the first day, and people switch it off.
- **Herding** — a cascading fitness function warns first, then becomes an error over time.
- It gives teams time to repay old debt and stops new debt. The authors see this as the core of preventing bit rot.
- Applied example (not from the books): record today's 140 functions above CC 10 in a baseline file. The build fails if the number rises, and the baseline is lowered automatically when it falls.

**Code sketch** (not from the books, Java with ArchUnit): record today's violations as a baseline and reject only new ones. Fixed violations leave the baseline automatically.

```java
@ArchTest
static final ArchRule no_new_layer_violations =
    FreezingArchRule.freeze(
        noClasses().that().resideInAPackage("..web..")
            .should().dependOnClassesThat().resideInAPackage("..persistence.."));
```

### Licence changes in open source libraries
*Source: Evolutionary*

- Protects: legal compliance. Fires: when a dependency version changes. Response: manual.
- Book example at PenultimateWidgets, whose product contained patented algorithms:
    1. Lawyers feared a library whose licence would force the company to open its own code.
    2. They approved every current licence, then asked what happens if an update changes one. It had happened before with user interface libraries.
    3. No tool was available then. Black Duck does this now.
    4. The team recorded where each licence file sits in its package.
    5. They stored its text or hash with the version.
    6. A new version triggers a comparison with the stored copy.
    7. A difference fails the build and notifies the lawyer.
- The design is modest: it does not interpret the change, only reports that **something unexpected changed**. Detection is automated and judgement stays human.
- Applied example (not from the books): use the same shape for a partner's OpenAPI file. Hash it nightly and open a ticket when it differs.

### Accessibility and other well-supported characteristics
*Source: Evolutionary*

- **A11y** — short for accessibility (a, eleven letters, y): how well software serves people of differing abilities.
- Because law and policy demand it, tools exist. Pa11y scans static web elements from the command line.
- The lesson: search by the right name first, since a common concern may already have a tool.

### ArchUnit: structure rules as unit tests
*Source: Evolutionary*

- **ArchUnit** — a Java library with JUnit-style, readable assertions about architecture instead of behaviour. NetArchTest offers the same style on .NET.
- Five kinds of check:
    - **Package dependencies** — `source` may use `target` but not `foo`; or only `source.one` may use the shared library `foo`.
    - **Class dependencies** — only `Bar` may use classes whose names end in "Bar".
    - **Inheritance** — everything implementing `Connection` must have a name ending in "Connection", so `SshThing` fails. Inheritance inside one component is harmless; across component or deployment boundaries it is coupling that needs attention.
    - **Annotations** — only classes marked `@Transactional` may use `EntityManager`. Annotations can also declare intent, such as "this class only orchestrates".
    - **Layers** — nobody calls controllers, only controllers call services, and only services call persistence. Both calling upward and skipping a layer fail.
- Layering costs developers convenience today for isolation later, which is exactly the kind of rule that gets broken under pressure.
- Many architects have written such rules in a wiki that nobody read. Principles without enforcement are, in the authors' word, "aspirational".
- Applied example (not from the books): put layer rules in NetArchTest beside the unit tests. An AI coding assistant then gets the same immediate failure as a human, with no reviewer needed.
- *Fundamentals* adds a NetArchTest example: presentation types must never depend on the data namespace. Such rules stop both developers who do not know why the layers exist and those who knowingly bypass them for a local concern.

**Code sketch** (not from the books, Java with ArchUnit): layers, module borders, annotations and names as tests.

```java
@AnalyzeClasses(packages = "com.example.shop")
class ArchitectureTest {

  // Each layer may be used only by the one above it.
  @ArchTest
  static final ArchRule layers = layeredArchitecture().consideringAllDependencies()
      .layer("Web").definedBy("..web..")
      .layer("Service").definedBy("..service..")
      .layer("Persistence").definedBy("..persistence..")
      .whereLayer("Web").mayNotBeAccessedByAnyLayer()
      .whereLayer("Service").mayOnlyBeAccessedByLayers("Web")
      .whereLayer("Persistence").mayOnlyBeAccessedByLayers("Service");

  // Two business modules stay apart.
  @ArchTest
  static final ArchRule catalogue_ignores_billing =
      noClasses().that().resideInAPackage("..catalogue..")
          .should().dependOnClassesThat().resideInAPackage("..billing..")
          .because("billing rules change every month and the catalogue should not");

  // Intent is declared with an annotation, then enforced.
  @ArchTest
  static final ArchRule handlers_live_together =
      classes().that().areAnnotatedWith(EventHandler.class)
          .should().resideInAPackage("..handlers..")
          .andShould().haveSimpleNameEndingWith("Handler");
}
```

**Code sketch** (not from the books, C# with NetArchTest): the layer rule for a .NET solution.

```csharp
[Fact]
public void Domain_does_not_know_the_database()
{
    var result = Types.InAssembly(typeof(Order).Assembly)
        .That().ResideInNamespace("Shop.Domain")
        .ShouldNot().HaveDependencyOn("Shop.Infrastructure")
        .GetResult();

    Assert.True(result.IsSuccessful,
        "Business rules must survive a change of database: " +
        string.Join(", ", result.FailingTypeNames ?? new List<string>()));
}
```

### Linters where no ArchUnit exists
*Source: Evolutionary*

- **Linter** — a tool that parses source and reports antipatterns, usually extensible with custom checks.
- Examples: ESLint (JavaScript), Cpplint (C++), Staticcheck (Go), sql-lint (SQL).
- Beyond semicolons and braces, custom rules can govern which functions may be called. It is less convenient than ArchUnit, but covers many structural checks.

### Case study: is the legacy system available enough?
*Source: Evolutionary*

- The question: integrate with an old system or rebuild it?
- The team ran load through the interface in production, and a monitoring tool measured errors as a share of all responses.
- The old system had ample capacity, so the rewrite was cancelled and its budget freed.
- The value lay in **replacing an opinion with a measurement**, moving development from craft instinct towards engineering.

### Case study: proving auto-scaling with a canary release
*Source: Evolutionary*

- A service on one virtual machine struggled under load, with a big yearly sale approaching. Auto-scaling was a stopgap, and sceptics wanted evidence.
- The steps:
    1. A feature flag routed a small group to the scaled instances.
    2. Fitness functions watched the load balancer and the collected logs.
    3. As results stayed good, traffic moved gradually from the single machine.
- **Canary release or dark launch** — exposing new behaviour to a small part of the users to see its effect first.
- Leaving the check running also shows how long the temporary solution will last.

### Case study: what to port?
*Source: Evolutionary*

- A Java Swing application, grown over nearly ten years, was to become a web application. Analysts could not say which features were popular.
- Developers released a version that logged menu use. A few weeks later the order was clear: invoicing and customer lookup first.
- One area that had been expensive to build was barely used, so it was left out.
- Applied example (not from the books): before rewriting an API, count calls per endpoint and per caller for a month. Endpoints with no calls need no port, only a retirement date.
- *Note:* this is good evidence gathering, but it stretches the term. Nothing passes or fails, and rare but essential features would look unimportant.

### You already have some fitness functions
*Source: Evolutionary*

- Metrics suites such as SonarQube, linters such as ESLint, Pylint and Cpplint, and analysers such as PMD all qualify. The idea **unifies scattered tools** under one view.
- Two conditions turn a tool into a fitness function:
    - It has an **objective threshold with fast feedback**. A dashboard is only measurement; a limit with an alert is a fitness function.
    - It runs **as part of continuous verification**, not when somebody remembers.

### Governing communication between microservices
*Source: Evolutionary*

- Architects want the cycle check for distributed systems too. But that check happens at compile time in one codebase and language. Services differ in stack, repository and protocol, so a ready-made tool is unlikely.
- The answer is **10 to 15 lines of glue code**, not a framework.
- Book example:
    1. `OrderOrchestrator` alone owns the workflow state. Order placement, payment and inventory must talk only to it, or that state becomes wrong.
    2. A first fitness function, attached to the shared container image, requires one log format with seven fields: service, user, IP address, correlation ID, UTC time received, duration and method.
    3. A second, a short script, reads the last 24 hours of logs and raises an error if a domain service called anything except the orchestrator.
- The consistent log format is what makes a check across different stacks possible.
- **Reactive or proactive?**
    - *Reactive*, from logs: no runtime cost, but violations surface up to a day later.
    - *Proactive*, through live monitors: immediate, with a little overhead.
    - Choose by severity: proactive for security, reactive for purely structural rules.
- *Note:* the sample would not work as printed. The format has no field for the called service, the loop would also flag the orchestrator's own legitimate calls, and the example timestamp has an offset instead of UTC. The idea stands.

**Example log entry** (not from the books): every service writes the same fields, whatever its language. The destination is included so that the check has something to compare.

```json
{
  "caller": "payment", "destination": "order-orchestrator",
  "operation": "paymentTaken", "user": "u-1042", "ip": "10.0.4.17",
  "correlationId": "ord-7781", "receivedAt": "2026-12-23T16:04:11Z", "durationMs": 38
}
```

**Code sketch** (not from the books, TypeScript): find services that bypass the orchestrator.

```typescript
export interface CallLog { caller: string; destination: string; correlationId: string }

const ORCHESTRATOR = "order-orchestrator";

// Domain services may only talk to the orchestrator, which owns the workflow state.
// The orchestrator itself may call anyone, so it is skipped.
export function forbiddenCalls(logs: CallLog[]): string[] {
  return logs
    .filter(c => c.caller !== ORCHESTRATOR && c.destination !== ORCHESTRATOR)
    .map(c => `${c.caller} called ${c.destination} directly (${c.correlationId})`);
}
```

### Case study: two ways to protect message reliability
*Source: Evolutionary*

- A `TestTaker` service sends student answers asynchronously to `AutoGrader`, which stores the grades. No answer may be lost.
- **Option 1, count messages.** Instrument the container and raise an alarm if messages in and out differ. It is atomic, simple and applied through shared infrastructure, but proves reliability only per service.
- **Option 2, correlation IDs.** Tag each request at the start and confirm that each ID is resolved at the end. This is holistic, but someone must keep state for the whole workflow.
- Neither is right in general. The mistake is to believe there is only one implementation.
- A chart from a real project compared successful with total events per day. One day showed 16 of 17, a ratio of 0.94. That gap started an investigation, and the check stayed.
- Applied example (not from the books): for a queue-based import, store a row when a job is accepted and another when it completes. A query every ten minutes alerts on jobs accepted more than fifteen minutes ago and still open.

**Code sketch** (not from the books, PostgreSQL): the correlation-ID option as one scheduled query.

```sql
-- Accepted more than 15 minutes ago and still not graded: something was lost.
SELECT a.correlation_id, a.accepted_at
FROM   answer_accepted a
LEFT JOIN answer_graded g USING (correlation_id)
WHERE  g.correlation_id IS NULL
AND    a.accepted_at < now() - interval '15 minutes';
```

### DevOps and chaos engineering: the Simian Army
*Both books*

- Operational checks count as fitness functions for two reasons: architecture and operations affect each other, and the results are objective.
- Netflix moved to Amazon's cloud without direct control of latency or availability, so it built failure into normal life. The principle of **chaos engineering** is that faults are a question of when, not if.

| Tool | What it does |
|---|---|
| Chaos Monkey | Causes general disorder in production, so every team must build resilient services |
| Chaos Gorilla | Takes out an entire data centre |
| Chaos Kong | Takes out an entire availability zone (*Evolutionary*) or data centre (*Fundamentals*) |
| Doctor Monkey | Watches health, such as CPU and disk, and raises alarms |
| Latency Monkey | Targets slow responses, common in the early cloud |
| Janitor Monkey | Removes services nobody routes to any more, saving money |
| Conformity Monkey | Hosts governance rules, such as whether REST endpoints support the right verbs and errors |
| Security Monkey | Searches for open ports, missing authentication and bad configuration |

- Book example (*Evolutionary*): an Amazon engineer mistyped a number, asking to kill 100 instead of 10, and shut down Amazon East. Netflix stayed up, because its architects had been forced to prepare.
- Chaos Monkey ran continuously, not as a scheduled test. That makes the Army a **holistic, continual, operational** fitness function.
- It was later deprecated in favour of more advanced mechanisms. Janitor Monkey survives as Swabbie.
- *Note:* the books disagree with each other about Kong. As I know Netflix's naming, Gorilla removes an availability zone and Kong a whole region, one level larger than either says.
- *Note:* *Evolutionary* credits Gorilla for surviving the outage while telling the story under Kong.
- Applied example (not from the books): in a homelab, stop one random container each night, then check that alerts fired and the services recovered unaided.

### Enterprise architecture: govern capabilities, not technologies
*Source: Evolutionary*

- When applications call fine-grained services across accounting, customer transactions and inventory directly, internal details leak in and make them brittle.
- **Platform** — a layer hiding how the organisation solves a problem behind a consistent, slow-changing contract. Implementation details stay in the smallest possible scope.
- Enterprise architects define these APIs, plus the fitness functions that check their capabilities and structure. They then need not choose technologies, which solves two problems:
    1. They are usually far from current implementation practice. What they know best is **long-term strategy**, which they can express as measurable checks.
    2. Domain and integration architects may make real decisions inside those guardrails, and so grow into the next generation of enterprise architects.
- This depends on splitting characteristics until they are measurable: what can be measured can be governed.
- Some companies now have an **evolutionary architect**, who finds useful fitness functions in projects, generalises them, and builds reusable ecosystems with suitable quantum boundaries and contracts.

### Case study: GitHub replaces its merge code
*Source: Evolutionary*

- GitHub deploys about 60 times a day. Merging relied on a shell script around command-line Git: correct, but not scalable. The team rebuilt it on their library, libgit2.
- The risk: a flawless core feature must not acquire bugs.
- **Scientist**, their open source Ruby framework, runs both versions in production. The old code is the **control** (`use`) and the new is the **candidate** (`try`). It handles six things:
    1. Decides whether to run the candidate, here for 1% of calls.
    2. Randomises the order of the two, so hidden dependencies do not mask bugs.
    3. Measures how long each takes.
    4. Compares the results.
    5. Hides exceptions from the candidate, but logs them.
    6. Publishes all the data.
- The caller **always receives the control's result**, so the worst case equals yesterday's behaviour.
- The experiment ran 4 days. After 24 hours with no slow case or mismatch, the old code was deleted.
- This holistic, continuous fitness function turned the legacy code into a consistency test for its replacement.
- *Note:* this is easy for reads. If the candidate writes, charges a card or sends mail, both versions act, so side effects must be isolated first.

**Code sketch** (not from the books, TypeScript): the idea behind Scientist in a few lines.

```typescript
interface Experiment<T> {
  control: () => Promise<T>;                 // the old code: always runs, always wins
  candidate: () => Promise<T>;               // the new code: must be free of side effects
  sampleRate: number;                        // 0.01 = 1% of calls
  report: (r: { matched: boolean; error?: unknown }) => void;
  random?: () => number;
}

export async function experiment<T>(e: Experiment<T>): Promise<T> {
  const old = await e.control();
  if ((e.random ?? Math.random)() < e.sampleRate) {
    try {
      const fresh = await e.candidate();
      e.report({ matched: JSON.stringify(fresh) === JSON.stringify(old) });
    } catch (error) {
      e.report({ matched: false, error });   // the caller never sees this
    }
  }
  return old;
}
```

### Fidelity fitness functions
*Source: Evolutionary*

- **Fidelity fitness function** — verifies that a new system behaves like the old one it replaces.
- Both run in parallel. A proxy calls old, new or both until each piece of functionality has been ported.
- The need is greatest where the old system is ageing and poorly documented. Teams resist the effort, then usually accept it to gain confidence.
- Applied example (not from the books): an API gateway sends 1% of `GET /prices` calls to the new service as well. It returns the old answer and logs any differing field.

### A checklist, not a stick
*Both books*

- Fitness functions are not for architects in an ivory tower to torment developers with ever more interlocking rules.
- Atul Gawande's *The Checklist Manifesto* supplies the right mental model. Pilots and surgeons use checklists because skilled people doing detailed, repetitive work still miss steps.
- Every developer knows not to ship a container with debug ports open, and may still forget on a busy day. Rules in a wiki fade under schedule pressure; encoded rules do not.
- Architects often write them, but should **collaborate with developers**, who must understand and repair them. Explain the purpose before imposing the check.
- People optimise for the metric. Book example (*Fundamentals*): tests with no assertions raise coverage while verifying nothing. A governance rule can require at least one assertion per test.
- Such rules catch accidental lapses. A determined rule-breaker will still get through.

### Documenting fitness functions
*Source: Evolutionary*

- Developers need the reason behind a check, or fixing it feels like a nuisance. Options:
    - **The test itself** — always honest because it runs, but hard for non-technical readers.
    - **Architectural Decision Records (ADRs)** — add a section on how the decision will be governed.
    - **Cucumber** and other behaviour-driven tools — plain sentences mapped to executable methods. The drawback is a mismatch, since the tool was made for requirements.
    - **Notebooks** — modern heirs of Donald Knuth's **literate programming**, which merged prose and code but gained little support. Jupyter can hold the rule and run it.
- Book example: jQAssistant scans bytecode, Git history and Maven dependencies into the Neo4j graph database. A notebook then asks for entities outside the `model` package. In the PetClinic sample it finds `PetType` in `repository`.
- Execution comes first and understanding second. Use whatever documentation system the organisation already has.
- *Note:* the text explains the PetClinic result as "classes in `model` need an `@Entity` annotation", but the query checks the reverse: that entities live in `model`.

**Example** (not from the books, Gherkin): a rule that non-developers can read and a machine can run.

```gherkin
Feature: Customers can keep ordering while reports are slow

  Scenario: The reporting database is down
    Given the reporting database is unavailable
    When a customer places an order
    Then the order is accepted within 500 ms
```

### Guardrails for any road
*Source: Evolutionary*

- Fitness functions are to governance what unit tests are to domain change.
- No architecture is generic, so checks sometimes need ingenuity, but typically 10 to 20 lines combining other tools' output.
- The closing image: a road may be asphalt, cobblestone or gravel, and the **guardrails** work for all of them.

### In my own words
- A rule that cannot fail a build is advice.
- Start from the tools you have. A threshold and a place in the pipeline make them governance.
- Detect automatically, and leave judgement to people where judgement is needed.
- Introduce limits by ratchet, not by shock.
- Running old and new together turns the riskiest replacement into an ordinary experiment.
- The higher the scope, the more you govern promises instead of technologies.

### Recall questions
- What do the zones of uselessness and pain mean, and how does `D` locate a component?
- What two conditions turn a metric into a fitness function?
- When would you choose a proactive check over a reactive one?
- What do message counting and correlation IDs each prove, and at what cost?
- How does Scientist keep users safe while testing new code in production?

### Try this / Connect it
- Take one rule from your team's wiki and make it a failing test this week. Link the test from the wiki page.
- Add a "How this is governed" section to your ADR template.
- Record a baseline for one neglected metric and let the build refuse any increase.
- Run a meetup kata: give groups the student-answers problem, ask for two fitness functions, and compare the trade-offs.

### Open questions
- Who removes a fitness function that no longer earns its cost?
- How many checks can a pipeline carry before feedback becomes too slow to guide anyone?

## Engineering Incremental Change

> Which engineering practices let a system change in small, safe steps, and where do fitness functions actually run? This chapter covers the "incremental" part of the definition.

*Source: Evolutionary*

### What this adds to Continuous Delivery
- Jez Humble and Dave Farley's *Continuous Delivery* (2010) showed how to build and release through automation. It did not show how to **design** software that evolves.
- Evolutionary architecture treats those practices as a **prerequisite**.
- **Incremental change** has two sides:
    - *Development* — how software is built in small steps.
    - *Operational* — how those steps are deployed.

### The star-rating service, in operational detail
- The setting: fine-grained microservices, one container each, with a **service template** handling infrastructure coupling. They are **share nothing**: operationally separate, so each can change alone.
- An application is a set of **routes** between running instances. Several versions can therefore run together, with routing controlling access.
- Book example, adding half stars:
    1. The new version is deployed beside the old one. The pipeline registers its location and contract with a **service discovery** tool.
    2. The endpoint temporarily becomes a **proxy**, sending each call to the version it asks for.
    3. Existing callers do nothing. New callers can use half stars at once.
    4. Each caller moves by changing the version it requests, when convenient.
    5. Operations monitors the **routes** as well as the services. Once nobody has called the old version for a set time, it is removed.
- The new version accepts a wider range of values, so it need not restrict what callers send. If a contract really differs, the service should resolve that internally and spare its callers.
- **Swabbie** is the named tool for this kind of cloud clean-up.
- Everything, databases included, changes under the pipeline's supervision, so nobody has to coordinate the parts by hand.
- *Evolvability:* the book's reasons for rating this arrangement highly are isolated services, coexisting versions and routing as the switch.
- Applied example (not from the books): in a homelab, run two versions of an API behind a reverse proxy, route by header, and log requests per version. The log tells you when to delete the old container.
- *Note:* a wider range is safe for requests but not always for responses. An old consumer that stores whole numbers may fail on 3.5. The book passes over this.

![Ratings version 2 is released beside version 1. Consumers move when ready. Version 1 is removed once nobody calls it.](./images/side-by-side.png)

### Deployment pipelines
- **Deployment pipeline** — reacts to every change and takes it through increasingly demanding verification. It also automates testing, provisioning and deployment. **GoCD** is one open source tool.
- A typical sequence is commit and unit tests, functional tests, user acceptance tests, then staging, moving from bare code to a realistic environment.
- The environment is built automatically, with containers such as Docker or tools such as Puppet or Chef. Because it is **defined declaratively**, it can be rebuilt from nothing, which is where the confidence comes from.

### Continuous integration is not the same thing
- **Continuous integration (CI)** — integrate early and often, with one official build. Tools include CruiseControl and Jenkins. It is already a good place to run fitness functions.

| | CI server | Deployment pipeline |
|---|---|---|
| Question | Does the code integrate? | Is it ready for production? |
| Shape | A list of tasks | Separate **stages** |
| Reach | Unit tests, coverage, metrics, functional tests | Also several test levels and environment provisioning |

### Pipelines as the home of fitness functions
- Three properties make the fit natural: arbitrary checks, stages of varying sophistication, and a run on **every** change.
- The book's layout places atomic fitness functions after functional tests, then user acceptance, then holistic ones in a fuller integration environment.
- PenultimateWidgets moved its spreadsheet of characteristics here. Checks from enterprise architects and from the service team run on each change, testing correctness and architectural fit together.
- Applied example (not from the books): run import rules and unit tests first, contract tests next, load tests last. A failure should appear in the cheapest stage able to find it.

![A pipeline from commit through atomic checks, holistic checks and manual review to deployment and production monitors.](./images/pipeline-gates.png)

### Fan-out and fan-in
- **Continuous deployment** — every change that passes goes to production. This is the ideal, but it needs careful coordination.
- Every change raises two questions: does today's production still work, and does the intended future state work?
- **Fan-out** runs those jobs in parallel to save time. **Fan-in** gathers the results into one thread and deploys only if all succeed. A pipeline may do this many times.

### Feature toggles
- Users dislike a constant stream of new features, and the business may prefer a single launch.
- **Feature toggle** — a condition that enables a feature or selects between two implementations. The simplest is an `if` on a configuration value; richer ones change at runtime.
- The key idea is to separate **deploying** code from **releasing** it to users.
- **QA in production** — toggle frameworks can route by IP address, access control list and similar criteria. If only QA can see a feature, it can be explored in the real environment.

### Case study: the invoicing service
- The team wants to replace outdated libraries without disturbing the teams that integrate with it. Four needs:
    - **Scalability** — it handles invoices for several resellers and must meet availability agreements.
    - **Integration** — other services must not break.
    - **Security** — invoicing means money.
    - **Auditability** — some states require an independent accountant to verify changes to taxation code.
- The CI server gives way to a six-stage pipeline:
    1. **Replicate CI** — the former unit and functional tests.
    2. **Containerise and deploy** — to a test environment created on demand.
    3. **Atomic fitness functions** — scalability tests and penetration tests. A metrics tool also flags changed code in the audited package. It judges nothing, but shows the auditor where to look.
    4. **Holistic fitness functions** — contract tests at integration points and further scalability tests.
    5. **Two manual stages in parallel** — a security review by specialists, and the audit.
    6. **Deploy** — automatic, only when both manual stages report success.
- Treating the audit as a fitness function has two benefits:
    - Developers, architects and auditors share one view of it.
    - Its **engineering cost** becomes visible. With weekly security reviews and monthly audits, the audit is clearly the bottleneck, and the business can decide whether paying consultants for more frequent audits is worthwhile.
- Architects receive a weekly report of success and failure rates.
- *Note:* the scalability need is explained through availability agreements. These are different characteristics, and each would need its own check.

### Case study: a consistent API
- An API hides complex accounting systems from the rest of the company and its partners. With so many consumers, changes must not cause inconsistency or breakage.
- The pipeline has five phases:
    1. **Design** — new and changed API entries.
    2. **Setup** — containers, database migrations and other groundwork.
    3. **Development** — environments for unit, functional and acceptance tests, plus fitness functions.
    4. **Deployment** — to production behind a feature toggle.
    5. **Operation** — continuous fitness functions and monitors.
- A/B testing and other verification come before the change officially goes live.
- Within it runs one **multipart fitness function**:

| Check | When it fires | What it protects | How |
|---|---|---|---|
| Specification | End of design | API standards | `openapi.yaml` checked with **Spectral** and OpenAPI.Tools |
| Behaviour | Start of development | Applications beneath the API | Specification published to a sandbox, then unit and functional tests |
| Integration | End of development | Consumers | Contract tests with **Pact** |

- *Note:* the check numbers and phase numbers do not match in the original. The second check happens in the third phase.

### Consumer-driven contracts
- **Consumer-driven contract** — each consumer writes tests for exactly what it needs and gives them to the provider, which promises to keep them passing.
- The provider runs every consumer's tests with its own, and may change **anything the tests do not cover**.
- Informally this is an **engineering safety net**. Protocol consistency is easy to automate, so nobody should police it by hand.
- Applied example (not from the books): a mobile client reads only `id` and `total` from an orders response. Its contract names those two fields, so the provider can restructure the rest.
- *Note:* the book calls these contracts atomic, yet the invoicing pipeline runs contract tests in the holistic stage. The useful point is when they run, not the label.

**Code sketch** (not from the books, TypeScript): a contract written by the consumer and run by the provider.

```typescript
type Profile = Record<string, unknown>;

// Written by the wishlist team, run in the customer team's pipeline.
// It lists the only field the wishlist needs, so every other field is free to change.
export function wishlistContract(profile: Profile): string[] {
  const problems: string[] = [];
  if (typeof profile.name !== "string") problems.push("wishlist needs `name` as text");
  return problems;
}
```

### Maturity comes first
- Incremental change assumes disciplined teams. If the build stays broken for days, passing contracts prove nothing.
- Fitness functions can enforce practices and remove manual pain, but only for a team that acts on the result.

### Why software is a different kind of engineering
- In structural engineering, manufacturing is expensive and unforgiving. That justifies heavy mathematical prediction during design.
- In software, manufacturing is **compilation and deployment**, which is nearly free. Almost all effort is design, and coding is part of design.
- This is why waterfall, complete design followed by mechanical assembly, suits software so badly.
- Software also has thousands or millions of parts, almost all freely changeable. Prediction is weaker, but rebuilding is nearly instant.
- The authors' conclusion is that a true software engineering discipline rests on **incremental change with automated verification**.

### In my own words
- The pipeline is the machine that makes architectural promises enforceable.
- Deployment is a technical event; release is a business decision.
- Even a human approval belongs in the pipeline, because then its delay can be seen.

### Recall questions
- How did callers move to half stars without a coordinated switch?
- What does a deployment pipeline add to a CI server?
- What did the invoicing team gain by making the audit a pipeline stage?
- Why does the comparison with structural engineering fail?

### Try this / Connect it
- Draw your pipeline and mark each stage as domain test, atomic check, holistic check or manual approval. Record how long each waits.
- Add a specification linter for one API, then a check for breaking changes against the last released version.

# Architecture styles

Nine named structures, described under the same headings and rated on the same scale, followed by how to choose and which patterns to add.

## Foundations of Architecture Styles

> What do you need to know before comparing architecture styles? This chapter defines a style, explains the two big dividing lines (technical or domain partitioning, monolithic or distributed), and lists the costs that come with every distributed option.

### Style versus pattern
*Source: Fundamentals*

- **Architecture style** — a named overall structure with its assumed strengths and weaknesses. It describes five things:
    1. **Component topology** — how components and dependencies are arranged, for example by layer or by domain.
    2. **Physical architecture** — monolithic or distributed.
    3. **Deployment** — granularity and frequency. Monoliths usually ship whole with one relational database; microservices ship in pieces, faster and with much automation.
    4. **Communication style** — method calls inside a monolith; REST or queues across a network.
    5. **Data topology** — usually one database for monoliths, sometimes split data for distributed styles.
- **Architecture pattern** — a contextualised solution to a particular problem, usable inside a style (see "Architectural Patterns").
- A style name is shorthand for all five aspects.
- Some ideas recur in every era. Layers that separate concerns are as old as software and appear as both style and pattern.
- Applied example (not from the books): "modular monolith" is a style. Separating read and write models inside one of its modules is a pattern.

### Where styles come from
*Source: Fundamentals*

- No committee invents them. Someone combines new and old capabilities to solve a nagging problem, others copy it, and eventually it gets a name.
- Book example: microservices grew out of DevOps capabilities, reliable open source operating systems and domain-driven design. The name was a reaction against large, heavily orchestrated services.
- "Microservices" is a label, not an instruction to make services as small as possible.

### Big Ball of Mud
*Source: Fundamentals*

- **Big Ball of Mud** — the absence of discernible structure, named by Brian Foote and Joseph Yoder in 1997. Growth is unregulated, repairs are expedient, and information is shared everywhere.
- A modern form is a simple script-like application whose event handlers call the database directly, and which then keeps growing.
- It harms change, deployment, testability, scalability and performance, and gets worse with size. Eventually developers only chase bugs and their side effects.
- It is rarely intentional; the usual cause is missing governance of quality and structure.
- Book example: a client's Java web application, built as fast as possible over several years. A visualisation placed classes around a circle with a line for each connection, and the lines nearly filled the circle. No change had a predictable effect.
- Applied example (not from the books): quick AI-assisted prototypes are at risk of the same path. Setting module boundaries before the third feature is cheaper than untangling the thirtieth.

### From one machine to several tiers
*Source: Fundamentals*

- **Unitary architecture** — software and hardware as one entity. It survives mainly in embedded and other highly constrained systems.
- **Client/server (two-tier)** — frontend separated from backend, in three variants:
    - **Desktop and database server** — a rich desktop interface, with heavy data work on the server.
    - **Browser and web server** — a thinner client with wider reach. Many still call it two-tier although a database sits behind the web server, because both servers run on similar machines in the operations centre.
    - **Single-page JavaScript application** — the rich client again, now in the browser.
- **Three-tier** — database, application server and frontend, popular in the late 1990s and associated with CORBA and DCOM. Tools such as message queues, and patterns such as event-driven architecture, now cover that plumbing.

### Baking a fashion into a language
*Source: Fundamentals*

- Book example: Java's designers assumed three-tier would last and built object serialization into the language core. The style faded, but new features must still support the leftovers.
- Lesson: we are bad at predicting long-term consequences, so simple designs are a form of future-proofing.
- *Note:* the book says every Java object must support serialization. In fact a class opts in by implementing a marker interface. The lesson about long-lived baggage still stands.

### Top-level partitioning
*Source: Fundamentals*

- **Top-level partitioning** — the first division of the code base. It shapes everything nested inside, so it is one of the first decisions to make.
- **Technical partitioning** — by capability: presentation, business rules, services, persistence. The layered monolith is the classic case.
    - It makes similar code easy to find, and limits a change in one layer mostly to its neighbours.
    - It fits the familiar Model-View-Controller pattern, which helps explain why many organisations default to it.
- **Domain partitioning** — by business area or workflow, inspired by Eric Evans's *Domain-Driven Design*. The modular monolith (popularised by Simon Brown) and microservices work this way. Each domain may still have layers inside.
- Book example: the `CatalogCheckout` workflow lives in one component under domain partitioning. Under technical partitioning it is smeared across every layer.
- Neither is more correct, but the authors see a clear industry trend toward domain partitioning, because it matches how projects usually change.
- Applied example (not from the books): look at the last ten merged pull requests. If each touches controller, service, repository and DTO folders for one feature, your changes follow the domain and your folders don't.

![With technical partitioning, one gift-note change touches all four layers. With domain partitioning, it touches only Orders.](./images/partitioning.png)

**Example folders** (not from the books): the same shop, arranged by role and by domain.

```text
By technical role              By domain
shop/                          shop/
  controllers/                   orders/
    OrderController                OrderController
    PaymentController              OrderService
  services/                        OrderRepository
    OrderService                 payment/
    PaymentService                 PaymentController
  repositories/                    PaymentService
    OrderRepository                PaymentRepository
    PaymentRepository
```

### Conway's Law: teams shape the design
*Both books*

- **Conway's Law** (Melvin Conway, late 1960s) — a system's design ends up mirroring the communication structure of the organisation that builds it.
- The mechanism is delegation. Splitting a problem creates coordination work, and changing something another team owns is hard. If two services have different owners, changing their contract needs agreement, however simple the code is.
- **Silos** by skill (frontend, backend, database) suit a layered architecture, because teams and layers match. They also optimise their own tasks, delivering components that may not fit together.
- *Fundamentals* calls that split artificial and a possible barrier to collaboration. Architects must attend to how work is **divided and assigned**, not only to the software.
- Keep those silos while moving to microservices and the mismatch hurts. One change to `CatalogCheckout` now needs messages between all three groups.
- **Inverse Conway Maneuver** — coined by Jonny Leroy of Thoughtworks: shape the teams like the architecture you want, and that architecture becomes easier to reach.
- Applied example (not from the books): a team wants to split a notification service out of a monolith. Before moving code, it gives one small group the notification backlog, tables, alerts and on-call duty. The boundary exists in people first, and the code follows.
- *Note:* *Evolutionary* says Conway submitted his paper to Harvard Business Review in April 1968. As I recall, that journal rejected it, and April 1968 is when *Datamation* published it.

![With teams by skill, one checkout change waits in three queues. With teams by domain, one team handles it.](./images/teams.png)

### Four team types, within cognitive load
*Both books*

- Most changes are domain changes, so both books favour teams organised around **business capabilities**.
- Layers make it easy to swap a technical layer, not to change a concept such as `Customer`. The older emphasis had an economic cause: expensive commercial resources had to be shared. Open source removed much of that pressure, and sharing also brings accidental interference.
- Matthew Skelton and Manuel Pais's *Team Topologies* (2019) defines four types. The style chapters assess how each style suits them.
    - **Stream-aligned** — owns one flow of business work and moves as fast as possible. The other three exist to reduce its friction.
    - **Enabling** — supplies missing skills, research and learning that are important but not urgent.
    - **Complicated-subsystem** — specialists in a difficult part.
    - **Platform** — offers internal self-service tools and services as a compelling product, with sensible governance for quality and security.
- The caveat is **cognitive load**: a difficult domain or technology set can overwhelm a team.
- Book example (*Evolutionary*): one payment scheme may be manageable, but five or six probably exceed one team. A stream-aligned team can own the payment journey, while a complicated-subsystem team owns one scheme such as Visa.
- *Note:* *Fundamentals* treats the Inverse Conway Maneuver as the same thing as team topologies. I would keep them apart: the maneuver is a strategy, and team topologies is a vocabulary for carrying it out.
- Applied example (not from the books): a team that owns shared test infrastructure acts as a platform team if others can use it without filing a ticket. If every use needs a meeting, it has become a bottleneck.

### Kata: Silicon Sandwiches, partitioned two ways
*Source: Fundamentals*

- **Domain version** — components for Purchase, Promotion, MakeOrder, ManageInventory, Recipes, Delivery and Location. Many contain a common part and a local part, for regional customisation.
- **Technical version** — Common and Local become top-level partitions, each containing recipes, inventory, promotion and location. Purchase and Delivery remain to run the workflow.

| | Domain | Technical |
|---|---|---|
| Advantages | Mirrors the business; suits cross-functional teams; aligns with modular monolith and microservices; message flow matches the domain; easier to migrate to distributed | Customisation code clearly separated; aligns with layered architecture |
| Disadvantages | Customisation code in many places | High global coupling, since a change to Common or Local touches nearly everything; domain concepts may be duplicated in both; data coupling that is hard to untangle later |

- *Note:* five benefits against one drawback looks tilted for authors who claim neutrality. Also, "common versus local" is a split by customisation, which is only loosely technical.

### Monolithic versus distributed
*Source: Fundamentals*

- **Monolithic** — one deployment unit. The chapter lists layered, pipeline and microkernel.
- **Distributed** — several units connected by remote protocols: service-based, event-driven, space-based, service-oriented and microservices.
- *Note:* the monolithic list leaves out the modular monolith, although the book gives it a full chapter.
- Distributed styles are stronger in performance, scalability and availability, and they pay for it through the fallacies below.

### The eight fallacies of distributed computing
*Source: Fundamentals*

Compiled by L. Peter Deutsch and colleagues at Sun Microsystems in 1994. Each is a belief that seems reasonable and is false.

#### 1. The network is reliable
- A healthy service can be unreachable, or can receive a request while its response is lost. Timeouts and circuit breakers exist for this reason.
- Applied example (not from the books): if a payment call times out, you don't know whether it succeeded. Send an idempotency key so that a retry is safe.

#### 2. Latency is zero
- Local calls take nanoseconds or microseconds; remote calls take milliseconds.
- Book example: at 100 ms per call, a chain can add 1,000 ms (that is, ten calls).
- Averages mislead. A 60 ms mean can hide a 400 ms 95th percentile, and this **long tail** is what hurts.
- Know your production latency, including the 95th to 99th percentiles, before judging whether a distributed design is feasible.

#### 3. Bandwidth is infinite
- **Stamp coupling** — passing a large data structure when the receiver needs only a little of it.
- Book example: a wish-list service needs a customer's name (200 bytes), but the profile service returns 45 attributes (500 KB). At 2,000 requests a second that is about 1 GB per second.
- Five remedies: private API endpoints, field selectors, GraphQL, value-driven contracts combined with consumer-driven contracts, and internal messaging endpoints. All serve one rule: send only what is needed.
- *Note:* the book gives the trimmed traffic as 400 Kbps. In fact 200 bytes x 2,000 is 400 kilo*bytes* per second, or about 3.2 Mbps. The saving is still around 2,500-fold.

#### 4. The network is secure
- VPNs and firewalls breed complacency. Every endpoint of every unit needs protection, so the attack surface grows enormously.
- Checking security on each call between services also slows synchronous distributed systems.

#### 5. The topology never changes
- Routers, firewalls and appliances change all the time.
- Book example: services time out on a Monday morning although nothing was deployed. Hours later the cause turns out to be a "minor" network upgrade at 2 a.m., which invalidated the latency assumptions. Architects need constant contact with network staff.

#### 6. There is only one administrator
- A large company has dozens, so even finding out whom to ask takes coordination. A single-unit monolith needs far less of this.

#### 7. Transport cost is zero
- This is about money, not latency. Distribution needs more servers, gateways, firewalls, subnets and proxies. Review capacity, bandwidth, latency and security zones first.
- Applied example (not from the books): cloud bills often charge for traffic between zones, so a chatty pair of services has a monthly price.

#### 8. The network is homogeneous
- Most companies mix hardware vendors. Standards help, but not every combination and load has been tested, and packets get lost. That feeds back into reliability, latency and bandwidth.

### Three more fallacies from the authors
*Source: Fundamentals*

#### 9. Versioning is easy
- Contracts evolve, and versioning them raises four questions: per service or system-wide, how far the versions reach, how many to support at once, and whether to deprecate service by service or system-wide. Some teams end up supporting dozens.

#### 10. Compensating updates always work
- **Compensating update** — an orchestrator reverses earlier steps when a multi-service update partly fails.
- The reversal can fail too. Design the recovery for that case as well as the normal compensation.
- Applied example (not from the books): test it deliberately. Make the refund call fail after the shipping step fails, and check that the order lands in a visible "needs attention" state.

#### 11. Observability is optional
- **Observability** — being able to see each service's interactions through logs and monitors. It is useful in a monolith and critical in a distributed system, which has many failure modes that are hard to debug.

### In my own words
- A style name summarises structure, deployment, communication and data in one word.
- Partition by whatever changes together, which is usually the domain.
- Architecture and organisation chart pull on each other, so change both.
- Every arrow between services is slow, can fail, must be secured and costs money.
- Distribution has to earn its price through a real need.

### Recall questions
- Name the eight classic fallacies of distributed computing, then the authors' three additions.
- Which three problems do distributed architectures face that monoliths mostly avoid?
- What is stamp coupling, and how can it be reduced?
- How do technical and domain partitioning differ? Where does a checkout workflow live in each?
- Which three aspects distinguish a style from a pattern?

### Try this / Connect it
- Measure the mean, p95 and p99 for one service call in production, and multiply by the longest call chain.
- Compare one API response with the fields its consumer actually uses.
- Pick a multi-step workflow and write down what happens when the undo step fails.
- Connect to "Scope, Quanta and Contracts": quanta tell you whether distribution is justified, and the fallacies tell you what it will cost.

### Open questions
- Managed cloud networking hides much of fallacies 5, 6 and 8. Does it remove those risks, or only move them out of sight?

## The nine styles side by side
*Source: Fundamentals*

Stars out of five, read from the book's own scorecards.

| | Layered | Modular monolith | Pipeline | Microkernel | Service-based | Event-driven | Space-based | Orchestrated SOA | Microservices |
|---|---|---|---|---|---|---|---|---|---|
| Cost | $ | $ | $ | $ | $$ | $$$ | $$$$ | $$$$ | $$$$$ |
| Partitioning | Technical | Domain | Technical | Both | Domain | Technical | Technical | Technical | Domain |
| Quanta | 1 | 1 | 1 | 1 | 1+ | 1+ | 1+ | 1+ | 1+ |
| Simplicity | 5 | 5 | 4 | 4 | 3 | 2 | 1 | 1 | 1 |
| Modularity | 1 | 2 | 2 | 3 | 3 | 4 | 3 | 4 | 5 |
| Maintainability | 1 | 2 | 2 | 3 | 4 | 4 | 3 | 1 | 5 |
| Testability | 2 | 2 | 3 | 3 | 4 | 2 | 1 | 1 | 5 |
| Deployability | 1 | 2 | 2 | 3 | 4 | 3 | 3 | 1 | 5 |
| Evolvability | 1 | 2 | 3 | 3 | 4 | 5 | 3 | 1 | 5 |
| Responsiveness | 3 | 3 | 3 | 3 | 3 | 5 | 5 | 2 | 2 |
| Scalability | 1 | 1 | 1 | 1 | 3 | 4 | 5 | 4 | 5 |
| Elasticity | 1 | 1 | 1 | 1 | 2 | 3 | 5 | 3 | 4 |
| Fault tolerance | 1 | 1 | 1 | 1 | 3 | 5 | 2 | 3 | 5 |

- Simplicity never improves as cost rises: every step up in price keeps it level or lowers it.
- All four monoliths score one on scalability, elasticity and fault tolerance. What separates them is how easily they can be changed.
- Service-based scores four on every engineering quality for the second-lowest price, which is why the authors treat it as the pragmatic middle.
- Microservices is not the fast option. Only orchestrated SOA matches its low responsiveness.
- *Note:* do not add up the columns. The authors' own **Out of Context** antipattern warns against unweighted totals. Choose the two or three rows that matter to you first.

## Layered Architecture Style

> When is the default, stack-of-technical-layers structure good enough, and what does it cost as the system grows? It opens the catalogue of styles and becomes the baseline that later monoliths are compared with.

### The style you get by not choosing
*Source: Fundamentals*

- **Layered (n-tiered) architecture** — horizontal layers, each with one technical role. It is familiar, simple and cheap, which explains its hold on legacy systems.
- Two antipatterns lead here: **Architecture by Implication** and **Accidental Architecture**. A team that starts coding without picking a style usually ends up layered.
- Applied example (not from the books): a web API scaffolded with `controllers/`, `services/` and `repositories/` folders has chosen this style, even if nobody wrote a decision record.

### Logical topology
*Source: Fundamentals*

- Four standard layers: **Presentation, Business, Persistence, Database**. The number is not fixed.
    - Small applications may have three, for instance when SQL sits inside business components. Large ones may have five or more.
- Each layer hides its work from the others. Presentation formats customer data without knowing its origin; Business applies rules without knowing how the result is displayed.

### Physical topology: three deployment variants
*Source: Fundamentals*

1. Presentation, Business and Persistence in one unit, with an external database.
2. Presentation deployed alone, Business plus Persistence in a second unit, with an external database.
3. All four together with an embedded or in-memory database, as in mobile apps and many on-premises products.

### Technical partitioning: the central trade-off
*Source: Fundamentals*

- **Technically partitioned** — code is grouped by role, not by business domain.
- Gain: clear responsibilities, and specialists can concentrate on their own area.
- Loss: overall agility. One domain, such as "customer", is smeared across every layer, so a change to it touches them all. Domain-driven design fits poorly for the same reason.
- Applied example (not from the books): adding a "preferred language" field may mean editing the form, DTO, service, mapper, repository and migration. Six small edits serve one idea.

### Closed layers, open layers and isolation
*Source: Fundamentals*

- **Closed layer** — a request must pass through it to reach the layer below.
- **Open layer** — a request may bypass it.
- **Fast-Lane Reader** — an early-2000s pattern that let Presentation read the database directly for simple queries. It is quicker, but requires Business and Persistence to be open.
- **Layers of isolation** — a change inside one layer leaves the others alone while contracts hold. The layers on the main request path must be closed for this to work.
    - If Presentation can call Persistence, a persistence change hits both Presentation and Business. The result is coupled, brittle and expensive to alter.
- Isolation also makes a layer replaceable, for example swapping an old UI framework. This assumes good contracts and the **Business Delegate** pattern, an adapter between the UI and business services.

![Requests pass through every closed layer and may skip the open shared-services layer. A direct path from presentation to database is forbidden.](./images/layered.png)

### Adding a layer to enforce a rule
*Source: Fundamentals*

- Book example: shared utilities (dates, strings, auditing, logging) live in Business, and Presentation must not use them.
    - The problem: Presentation may legitimately reach Business, so nothing structural stops it from reaching those utilities.
    - The remedy: move them to a new Services layer beneath Business. Closed Business now shields them from Presentation.
    - The detail: Services must be open, or every persistence call would have to detour through it.
- Record which layers are open or closed, and why. Undocumented rules decay into tight coupling that is hard to test and deploy.
- *Note:* the lesson travels well: prefer a structure that makes a violation impossible over a rule people must remember.

### The Architecture Sinkhole
*Source: Fundamentals*

- **Architecture Sinkhole antipattern** — requests fall through layers that merely pass them on.
- Book example: fetching a customer's name and address goes through Presentation, Business, Rules and Persistence to a simple SQL query, then back, with no logic added. Objects are created and memory and time spent for nothing.
- Some sinkholes are inevitable, so measure the proportion using the **80-20 rule**: around 20% is acceptable, while 80% suggests the wrong style.
- Opening all the layers relieves it, at the price of harder change control.
- Applied example (not from the books): tag each endpoint of a CRUD service as "adds logic" or "pass-through". If most are pass-through, a thinner design would probably serve better.

### Data and cloud
*Source: Fundamentals*

- Usually one monolithic relational database, with Persistence mapping objects to tables.
- Cloud options are limited to hosting one or more layers. The layer boundaries make natural split points, but most workflows cross most layers, so an on-premises/cloud split adds latency.

### Risks
*Source: Fundamentals*

- No fault tolerance: an out-of-memory error in one small part takes down the whole unit.
- Availability suffers from a high mean time to recover. The book puts startup at about 2 minutes for small applications and 15 or more for most large ones.
- *Note:* those startup figures look dated for modern lightweight runtimes. The shared failure domain remains.

### Governance
*Source: Fundamentals*

- Tooling is excellent, as early structural-testing tools were designed with this style in mind.
- Book example: an **ArchUnit** fitness function names Controller, Service and Persistence layers by package, then states who may call whom. Nobody calls Controller, only Controller calls Service, and only Service calls Persistence.

### Team topologies
*Source: Fundamentals*

- The authors consider the style compatible with any team arrangement.
    - **Stream-aligned**: owns a flow through all layers.
    - **Enabling**: can experiment within one layer, such as trying a UI library.
    - **Complicated-subsystem**: can attach to one layer, such as using Persistence for operational data analysis.
    - **Platform**: benefits from abundant tools, but struggles as the monolith strains connections, memory, performance and concurrent users.
- *Note:* this section calls the style "highly modular", yet the scorecard gives modularity one star. Layers are separated by technology, not into independently changeable business parts.

### Ratings
*Source: Fundamentals*

| Characteristic | Rating | Why |
|---|---|---|
| Overall cost | $ (low) | Simple and familiar |
| Partitioning type | Technical | Grouped by role |
| Number of quanta | 1 | Monolithic UI, backend and database |
| Simplicity | 5/5 | No distributed complexity |
| Modularity | 1/5 | Domains spread over layers |
| Maintainability | 1/5 | Degrades with size |
| Testability | 2/5 | Large regression scope, though layers can be mocked |
| Deployability | 1/5 | Three changed lines redeploy everything |
| Evolvability | 1/5 | Domain changes cross all layers |
| Responsiveness | 3/5 | Caching and threads help; closed layers and sinkholes hurt |
| Scalability | 1/5 | Whole unit scales together |
| Elasticity | 1/5 | Same cause |
| Fault tolerance | 1/5 | One failure crashes the unit |

- These scores suit a small system; even simplicity and low cost fade with growth.
- Deployments are rare, ceremonial and risky because a tiny fix travels with dozens of other changes. Few developers run hours of regression tests for three lines.

### When to use it, and when not
*Source: Fundamentals*

- Use it for small applications and websites, tight budgets and deadlines, or a start made while the final style is undecided.
    - To keep an exit open, limit code reuse and keep inheritance trees shallow.
- Avoid it for large systems, where maintainability, agility, testability and deployability decline.
- **Feasibility** is a real driver: an investor-funded company may rationally ship quickly now and rewrite parts later.

### Layers beyond business applications
*Source: Fundamentals*

- Operating systems: hardware, kernel, system call interface, user.
- Networking: physical, data link, network (IP), transport (TCP), application (SMTP, FTP, HTTP).
- *Note:* the book blurs two models here. OSI has seven layers; the five listed are the usual TCP/IP teaching model.

### A bounded context inside a layered architecture
*Source: Evolutionary*

- The two goals conflict. Layers encourage reuse across the whole system, whereas a **bounded context** forbids sharing internal details across its border. The authors call the two patterns fundamentally incompatible.
- They still offer a practical reconciliation:
    1. Begin with ordinary layers over a shared database.
    2. Use domain-driven design to identify the slice that should be isolated. It cuts through every layer and includes part of the database.
    3. Keep the technical layers inside the slice; they do no harm.
    4. Place fitness functions where the slice meets the rest, especially in the shared logic and data layers, to block coupling to its internals.
- What they guard is **locality of connascence**: strong coupling stays inside the border. The exact checks depend on what the team wants to protect.
- The most common *new* styles, modular monoliths and microservices, both draw heavily on domain-driven design.
- Applied example (not from the books): in a layered .NET solution, a test fails if any type outside the `Pricing` namespaces uses one of its internal types. A second scans SQL for `pricing_` tables queried from elsewhere. No service has been extracted, yet the border is real.

### In my own words
- Layering organises code by the developer's skill, not by the customer's request.
- Closed layers buy isolation and pay with pass-through work.
- It is a sound small or temporary choice, provided it is chosen deliberately.

### Recall questions
- How do open and closed layers differ, and when must a layer be open?
- What do layers of isolation protect, and what breaks them?
- What is a sinkhole, and what proportion should worry you?
- Which characteristics would lead you to choose this style?
- Why do testability and agility both suffer, despite the neat separation?

### Try this / Connect it
- Write down which layers in one service are open or closed, with a reason for each.
- Add one dependency test that blocks controllers from reaching persistence.
- Count the files touched by the last five domain changes to see the cost of technical partitioning.
- Compare with "The Modular Monolith Architecture Style", which keeps the single deployment but turns the partitioning around.

## The Modular Monolith Architecture Style

> Can a system be organised around business domains without paying for distribution? This style answers yes, and shows which weaknesses domain partitioning fixes and which belong to the monolith itself.

*Source: Fundamentals*

### Why it earned a place
- New in the second edition: domain-driven design and domain partitioning made it popular after the 2020 first edition.
- **Modular monolith** — one deployment unit (a WAR, an EAR, a .NET assembly) with functionality grouped by domain.

### Turning the namespace around
- Layered: `com.app.presentation.customer.profile`. The third node names a technical concern.
- Modular monolith: `com.app.customer.profile`. The third node names a domain.
- Technical divisions may still appear, but beneath the domain, as in `...customer.profile.business`.
- **Module** — a domain or subdomain, made of one or more components.
- Applied example (not from the books): in a TypeScript service, replace top-level `controllers/` and `services/` with `billing/` and `accounts/`, each holding its own handlers, logic and data access.

### Option one: monolithic structure
- All modules share one repository, separated by directories or namespaces.
- Book example: an order-entry system with six modules: order placement, inventory management, payment processing, notification, fulfillment and shipping.
- Strength: simplest to maintain, test and deploy.
- Weakness: reuse and cross-module calls are so easy that the design slides toward a **Big Ball of Mud** without strict governance.

### Option two: modular structure
- Each module is a self-contained artifact (JAR or DLL), possibly with its own repository. The artifacts are combined at deployment.
- Strength: cleaner boundaries, less casual reuse, and independent team work. It suits larger systems whose modules need different expertise.
- Weakness: it loses its advantage when modules depend on each other and must talk often. The monolithic structure then works better.
- Applied example (not from the books): workspace packages in a monorepo sit between the two options. There is one repository, but each package has explicit exports and dependencies.

### Module communication
- The ideal is none. In practice, placing an order must adjust inventory (perhaps triggering a restock) and apply payment.

#### Peer-to-peer
- A class in one module instantiates and calls a class in another.
- In the monolithic structure this is dangerously convenient.
- In the modular structure it creates compile-time dependencies, usually eased with a separately shared interface artifact. Too many lead to **DLL Hell** or **JAR Hell**.

#### Mediator
- **Mediator** — an orchestrating component that accepts requests and passes them to the right modules, so the modules do not know each other.
- Coupling is relocated, not removed: every module is now tied to the mediator, and it is the mediator that needs an interface to them.
- *Note:* the book says little about the obvious danger, a mediator that accumulates business logic. In-process events are another choice, with a less visible workflow as the price.

![One deployment holds the user interface, a mediator and three modules, over one database whose tables are grouped by module.](./images/modular-monolith.png)

### Data topologies
- Usual: one shared database, which also reduces communication between modules.
- Alternative: independent modules own separate databases even though the application stays monolithic.
- *Note:* sharing data does not eliminate coupling, it hides it in tables. Separate schemas with a rule against cross-module joins are a cheap middle ground.

### Cloud considerations
- A monolith gains little from on-demand provisioning, so the fit is weak except for small systems.
- It can still use cloud storage, databases and messaging.

### Common risks
1. **Growing too big.** Four warning signs: changes take too long, unrelated areas break, people get in each other's way, and startup is slow.
2. **Too much code reuse.** Boundaries blur until the code becomes an unstructured monolith that cannot be untangled.
3. **Too much intermodule communication.** This often means the domains were drawn wrongly, so reconsider them before tuning the calls.
- Applied example (not from the books): two modules that nearly always change in the same pull request are probably one domain, or have their boundary in the wrong place.

### Governance: four automated checks
- Tools: ArchUnit (Java), ArchUnitNet and NetArchTest (.NET), PyTestArch (Python), TSArch (TypeScript/JavaScript).
1. **Known modules only** — alert when a namespace falls outside the approved list. This suits the monolithic structure.
2. **Per-module check** — with the modular structure, code may live in several repositories, so each module verifies its own prefix.
3. **Coupling limit** — count incoming plus outgoing dependencies and alert above a threshold. The book uses five, while admitting that "too much" is subjective.
4. **Forbidden pairs** — for example, order placement may not access shipping.
- *Note:* the coupling pseudocode overwrites its total for each source file, so only the last file is tested against the limit. It should accumulate per module. Its comment also refers to the system's total, while the text intends each module's.

**Code sketch** (not from the books, TypeScript): detect unplanned modules and too much communication between them.

```typescript
export interface Import { from: string; to: string }   // e.g. "orders/api.ts"

const MODULES = ["orders", "inventory", "payment", "shipping"];
const moduleOf = (path: string) => path.split("/")[0];

// Check 1: nobody invents a new top-level module unnoticed.
export const unknownModules = (files: string[]) =>
  [...new Set(files.map(moduleOf))].filter(m => !MODULES.includes(m));

// Check 2: count incoming plus outgoing links between modules.
export function tooCoupled(imports: Import[], limit = 5): string[] {
  const links = new Map<string, number>();
  for (const i of imports) {
    const [a, b] = [moduleOf(i.from), moduleOf(i.to)];
    if (a === b) continue;                              // inside a module is fine
    for (const m of [a, b]) links.set(m, (links.get(m) ?? 0) + 1);
  }
  return [...links].filter(([, n]) => n > limit).map(([m, n]) => `${m}: ${n} links`);
}
```

### Team topologies
- Works best with cross-functional teams aligned to domains, who can deliver from UI to database.
- Teams split into UI, backend and database groups fit badly: every domain request needs coordination.
    - **Stream-aligned**: natural match with a self-contained, end-to-end flow.
    - **Enabling**: can experiment by adding modules with little disturbance.
    - **Complicated-subsystem**: can own a hard module such as payment processing.
    - **Platform**: supplies common tools, services, APIs and tasks.

### Ratings
| Characteristic | Rating | Why |
|---|---|---|
| Overall cost | $ (low) | One simple unit |
| Partitioning type | Domain | Modules mirror the business |
| Number of quanta | 1 | Single deployment |
| Simplicity | 5/5 | No distribution |
| Modularity | 2/5 | Domain separation inside one unit |
| Maintainability | 2/5 | Domain code is easy to locate |
| Testability | 2/5 | Smaller focus, but full-system testing remains |
| Deployability | 2/5 | Better boundaries, same release ceremony |
| Evolvability | 2/5 | Domain changes stay more local |
| Responsiveness | 3/5 | The text gives no reason; in-process calls plausibly help |
| Scalability | 1/5 | Scaling parts needs complex techniques |
| Elasticity | 1/5 | Same cause |
| Fault tolerance | 1/5 | One memory failure stops everything; recovery takes minutes |

- *Note:* the text says testability is slightly better than in the layered style, but both scorecards show two stars. It also calls modularity a primary strength while awarding two. Read that as "better than layered", not "high".

### When to use it
- Budget or time is tight, or a new system's direction is still unclear. Starting here and moving later to service-based or microservices often beats starting distributed.
- Teams are domain-focused or practise DDD.
- Most changes are domain changes, such as adding expiry dates to wishlist items.

### When not to use it
- High scalability, elasticity, availability, fault tolerance, responsiveness or performance is required.
- Most changes are technical, such as repeatedly replacing the UI or database technology. These hit every module, so layered is the better choice.
- Applied example (not from the books): label the last 30 backlog items "domain" or "technical". The majority hints at which partitioning would have been cheaper.

### Case study: EasyMeals
- A small neighbourhood restaurant delivers dinners within an hour. Budget is limited and scale is modest, so the style fits.
- Customers and staff use separate interfaces over one application and one database.
- Six modules:
    - **PlaceOrder**: menu, cart, customer data, payment data, checkout.
    - **PaymentProcessing**: credit card, debit card, PayPal. Loyalty points could be added easily.
    - **PrepareOrder**: shows the order to the kitchen and marks it ready.
    - **Delivery**: assigns a driver, records issues (an aggressive dog, nobody home) and closes the order.
    - **Recipes**: views and maintains menu items, ingredients and measurements.
    - **IngredientsInventory**: maintenance, forecasting, ordering, suppliers and invoices. An AI component forecasts sales to automate weekly purchasing.
- Flow: PlaceOrder calls PaymentProcessing, then PrepareOrder, which hands over to Delivery.
- The lesson: with domain names in the structure, the place for a fix or feature is easy to find.

### In my own words
- It fixes where code lives, not how the system runs.
- Domain boundaries inside a monolith are a cheap rehearsal for possible service boundaries.
- The compiler and the build must defend modules, because convenience works against them.
- Frequent chatter between modules is evidence about the domain model.

### Recall questions
- How does this style differ from layered, given that both are monoliths?
- What are the trade-offs between peer-to-peer and mediator communication?
- What are the three common risks, and what are the signs of being too big?
- Which three strengths does the book claim, and when do they justify the choice?
- Why does modularity not improve scalability or fault tolerance?

### Try this / Connect it
- Draw the modules of one existing service and every call between them, then question the busiest pair.
- Add a forbidden-dependency test between two modules.
- Write a correct per-module version of the coupling check and record today's number as the starting limit.
- Read alongside "Layered Architecture Style": compare the ratings row by row.

### Open questions
- At what point do separate module databases make extraction into services worthwhile?

## Pipeline Architecture Style

> How far can you go by chaining small, single-purpose steps in one direction? The chapter shows a simple style with strong composition, and how distributing it exchanges simplicity for operational strength.

*Source: Fundamentals*

### An old idea with wide reach
- **Pipeline (pipes and filters) architecture** — work is split into discrete steps joined by one-way channels.
- It underlies Unix shells such as Bash and Zsh, resembles functional programming constructs, and is the basic topology of many MapReduce tools. It also works for higher-level business applications.

### Topology
- Two component types: **filters** do the work, and **pipes** carry data to the next filter or filters.
- The typical shape is one deployment unit. Filters can also be deployed separately, singly or in groups, with synchronous or asynchronous remote calls.

### Filters
- A **filter** is self-contained, independent, generally stateless and does one task. Composite work becomes a sequence of filters.
- It counts as an architectural component even when it is only one class.
- Four types:
    1. **Producer (source)** — starts the flow and only sends. Examples: a UI or an external request.
    2. **Transformer** — receives data, optionally changes, enriches or calculates, and forwards it. Comparable to `map`.
    3. **Tester** — checks criteria and may or may not produce output. Example: stop orders under five dollars.
    4. **Consumer** — ends the flow by saving or displaying the result.
- *Note:* the book likens a tester to `reduce`. The predicate-based function `filter` is a much closer match, since `reduce` folds many values into one.
- Applied example (not from the books): importing test results could be a file reader (producer), schema validator (tester), format normaliser (transformer) and dashboard writer (consumer).

![Data flows one way from producer through transformer, tester and a second transformer to the consumer.](./images/pipeline.png)

**Code sketch** (not from the books, TypeScript): filters as small functions, joined in one direction.

```typescript
type Filter<A, B> = (input: A) => B;

interface Reading { service: string; ms: number }

const parse: Filter<string[], Reading[]> = lines =>           // transformer
  lines.map(l => { const [service, ms] = l.split(","); return { service, ms: Number(ms) }; });

const onlySlow: Filter<Reading[], Reading[]> = rs =>          // tester
  rs.filter(r => r.ms > 1000);

const countByService: Filter<Reading[], Map<string, number>> = rs =>   // transformer
  rs.reduce((m, r) => m.set(r.service, (m.get(r.service) ?? 0) + 1), new Map());

// Producer output goes in, consumer input comes out. Data flows one way only.
export const slowCalls = (lines: string[]) => countByService(onlySlow(parse(lines)));
```

### Pipes
- A **pipe** is normally unidirectional and point-to-point. Any data format works, though small payloads favour performance.
- Pipes may be synchronous or asynchronous in either deployment:
    - in a monolith, asynchrony comes from threads or embedded messaging;
    - when distributed, the pipe is a REST, messaging or streaming call.

### Compositional reuse: Knuth and McIlroy
- Book example, from the blog post "More Shell, Less Egg": read text, then print the *n* most frequent words in order of frequency.
    - Donald Knuth wrote over 10 pages of Pascal, including a new documented algorithm.
    - Doug McIlroy chained six short shell commands: split into words, lower-case, sort, count duplicates, sort by count, keep the top *n*.
- The lesson: small steps sharing a simple interface combine in ways their designers never foresaw.

### Data topologies
- One monolithic database is common, but anything up to one database per filter is possible.
- Book example: a **continuous fitness function** watching an operational characteristic in production.
    1. Capture Raw Data (producer) works with a raw-data store.
    2. Time Series Selector (transformer) reads configuration, such as the period to analyse, from its own store.
    3. Trend Analyzer (transformer) calculates trends and saves the analytics separately.
    4. Graphing Tool (consumer) draws the report.
- *Note:* the text has the first filter loading the raw-data database, while the diagram's arrow runs from that database to the filter. The direction is unclear.

### Cloud considerations
- A good fit, thanks to modular, distinct filters. Small pipelines can run as a single unit.
- Each filter can also be a serverless or containerised function, or all four can share one service.
- Book example: the fitness function as an **AWS Step Function**, with one lambda per filter and each state naming the next. The book describes Standard workflows as running each step exactly once, and Express as possibly running it more than once. Both suit the style.
- Applied example (not from the books): where a step can repeat, make the consumer idempotent, for example by upserting on a run ID so that a retry does not duplicate a row.

### Common risks
1. **Overloaded filters** that take on several responsibilities.
2. **Bidirectional communication**, which suggests the wrong style or badly divided filters.
3. **Error handling**: leaving and recovering from a half-finished pipeline is hard, so identify fatal conditions before settling the design.
4. **Contracts between filters**: a changed payload can break receivers, so govern and test it.
- Applied example (not from the books): give each pipe a versioned schema and a contract test run by both neighbours. Send invalid items to a rejected-items store with the name of the failing step.

### Governance through tags
- Operational governance depends on the case. Structural governance rests on each filter keeping its role.
- Automation is difficult: a fitness function cannot easily tell whether a "tester" really makes a decision.
- **Tags** — metadata without behaviour (Java annotations, C# custom attributes).
    - One tag declares the filter type: producer, tester, transformer or consumer.
    - A second marks the **entry point** class, because a filter may span several classes.
    - Book example: the Trend Analyzer's entry class is marked as a transformer.
- The authors admit that this informs developers without stopping misuse.
- *Note:* tags become more useful once tooling reads them. A build check could require exactly one type per entry point, or stop transformers from referencing database packages.

### Team topologies
- Presented as independent of team arrangement.
    - **Stream-aligned**: owns the single flow from start to finish.
    - **Enabling**: can add an experimental filter, such as an alternative trend analysis after the selector, without disturbing the normal flow.
    - **Complicated-subsystem**: can concentrate on one difficult filter thanks to one-way handoffs.
    - **Platform**: provides shared tools, services, APIs and tasks.

### Ratings
| Characteristic | Rating | Why |
|---|---|---|
| Overall cost | $ (low) | Small and monolithic |
| Partitioning type | Technical | Split by filter type |
| Number of quanta | 1 | Usually one deployment |
| Simplicity | 4/5 | Two building blocks, one direction |
| Modularity | 2/5 | Filters can be replaced independently |
| Maintainability | 2/5 | Local changes, but contracts and unit are shared |
| Testability | 3/5 | Isolated filters; full testing is still needed |
| Deployability | 2/5 | Monolithic ceremony and risk |
| Evolvability | 3/5 | Filters can be added or swapped |
| Responsiveness | 3/5 | The text gives no reason |
| Scalability | 1/5 | One unit |
| Elasticity | 1/5 | One unit |
| Fault tolerance | 1/5 | A memory failure stops everything; restart takes minutes |

- Separate deployment with asynchronous pipes can raise scalability, elasticity and fault tolerance considerably, but costs simplicity and money.
- *Note:* the quantum is called "always 1" because deployment is "usually" monolithic. Those words conflict once filters are independently deployed and communicate asynchronously. The stars describe the monolithic form only.

### When to use it, and when not
- Use it for distinct, ordered, deterministic one-way steps at any complexity, and when time or budget is short.
- Avoid it for high scalability, elasticity or fault tolerance, unless distributed.
- Avoid it when filters need to converse.
- Avoid nondeterministic workflows. A maze of testers can imitate them, but harms maintainability, testability, deployability and reliability. Event-driven architecture suits them better.
- Typical homes: electronic data interchange (**EDI**) tools, extract-transform-load (**ETL**) tools, and orchestrators or mediators such as Apache Camel.

### Case study: telemetry from Kafka
1. **Service Info Capture** (producer) subscribes to a Kafka topic. It knows about connecting and receiving, nothing more.
2. **Duration filter** (tester) asks whether the data concerns request duration. If so, it goes to the **Duration Calculator** (transformer).
3. Otherwise the **Uptime filter** (tester) checks for uptime data. If relevant, it goes to the **Uptime Calculator** (transformer); if not, the flow ends.
4. Both calculators feed **Database Output** (consumer), which writes to MongoDB.
- Extensibility: another tester after Uptime could route a new metric, such as database connection wait time. The duration calculation can change without touching other filters.

### In my own words
- One-way flow is the constraint that makes everything else simple.
- A tester decides, a transformer changes. Mixing them starts the decay.
- The contract travelling through the pipe is the true coupling point.

### Recall questions
- Why should pipes not be bidirectional, and what does the need for it reveal?
- What are the four filter types and their purposes?
- Can a filter send output through several pipes? Use the telemetry example to justify your answer.
- Why does the style suit cloud environments?
- Is it technically or domain partitioned, and how does it achieve modularity?

### Try this / Connect it
- Label every step of a CI or data-import script with one filter type. Split any step that needs two labels.
- For each step, write down what happens if it fails after the previous one has succeeded.
- Add a new metric to a small pipeline and count the filters you had to edit.
- Compare with "Microkernel Architecture Style": pipelines extend along a sequence, microkernels around a core.

## Microkernel Architecture Style

> How do you support endless variation without filling the main flow with conditions? Keep a small, stable core and move the variation into plug-ins. This is the clearest case in the book of a structure matching the shape of a business problem.

*Source: Fundamentals*

### Where it fits
- **Microkernel (plug-in) architecture** — decades old, and natural for products that customers download and install as one unit.
- It also suits custom business systems with many variations.
- Book examples: a US insurer with different rules per state, and an international shipper facing varied legal and logistical constraints.

### Topology
- Two parts: a **core system** and independent **plug-in components**. The core supplies the basics; plug-ins supply features, adaptation and custom logic.

![A user interface calls the core system, which finds plug-ins through a registry. A new plug-in can be added later.](./images/microkernel.png)

### Two ways to define the core
- **Minimal functionality** — the least needed to run. Eclipse without plug-ins is only a text editor that opens, edits and saves files.
- **Happy path** — the general flow with little or no custom processing. Cyclomatic complexity moves out of the core and into plug-ins, which improves extensibility, maintainability and testability.
- Book example: **Going Green**, the electronics recycler, assesses each device by its own rules.
    - Before: a growing if/else chain with a branch per device model.
    - After: the core looks up the device in a registry, loads its plug-in and calls a common `assess` operation.
    - A new device needs one new plug-in and one registry entry.
- Applied example (not from the books): an API test runner can keep "send request, collect response, report" in its core, with authentication schemes and assertion types as plug-ins.

### Shaping the core and the UI
- The core can be layered, a modular monolith, or split into separately deployed domain services with their own plug-ins.
    - Book example: a Payment Processing core with five plug-ins: credit card, PayPal, store credit, gift card and purchase order.
- Three UI variants: embedded in the core, deployed separately, or separate and itself a microkernel.

### Plug-in components
- They hold specialised, additional or custom processing and isolate volatile code. Ideally they do not depend on each other.
- The usual connection is **point-to-point**: a method call to the plug-in's entry class.
- **Compile-based** — simple to manage, but any change redeploys the whole application.
- **Runtime-based** — added or removed without redeploying the core or other plug-ins. The book names OSGi, Penrose and Jigsaw for Java, and Prism for .NET.
- *Note:* treat that list as a starting point. Jigsaw is best known as Java's module system, not as a manager for hot-swapping plug-ins.

### Packaging choices
- **Shared library** — one JAR, DLL or Gem per plug-in, named after its device.
- **Namespace or package** — easier, all in one code base. Recommended pattern: `app.plug-in.<domain>.<context>`, such as assessment and then iphone6s. The name announces the plug-in rules, groups by purpose and makes the code easy to find.
- *Note:* the pattern is conceptual: a hyphen is not legal in a Java package or C# namespace identifier.

### Remote plug-ins
- Plug-ins can be standalone services reached through REST or messaging.
- Gains: looser coupling, better scalability and throughput, runtime changes without special frameworks, and asynchronous work.
    - Book example: the core requests an assessment asynchronously, the plug-in reports completion on another channel, and the core notifies the user.
- Costs: the system becomes distributed, hence more complex, more expensive and awkward for on-premises products. An unresponsive plug-in can prevent a request from completing, particularly over REST.
- It is still one **quantum**, since every request enters through the monolithic core.
- *Note:* the book says that failure would not occur in a monolith. That is too generous: an in-process plug-in can hang the request or exhaust memory for the entire application.

### The spectrum of "microkern-ality"
- Every microkernel supports plug-ins, but not every system with plug-ins is a microkernel.
- **Microkern-ality** — the authors' coined term for how pure a microkernel is, judged by how much the core does alone.
    - Purer end: Eclipse and linters. A linter's core parses code into a syntax tree, but does little until someone writes rules.
    - Other end: web browsers, fully useful without extensions.
- The core's volatility helps you choose between a pure microkernel and a system that merely accepts plug-ins.

### Registry
- **Registry** — tells the core which plug-ins exist and how to reach them: name, data contract and, where needed, remote access details.
- Book example: a tax plug-in that flags audit risks is registered as AuditChecker, with its input and output data and XML format.
- It may be a simple in-memory map or a discovery tool such as Apache ZooKeeper or Consul.
- The sample map shows three kinds of entry: a class name, a queue name and a REST address.
- *Note:* the sample uses the same key three times. Read these as alternatives, because in a real map the last would replace the others.

**Code sketch** (not from the books, TypeScript): a test reporter with a core, a contract and a registry.

```typescript
export interface Reporter {                    // the contract every plug-in follows
  format(results: { name: string; passed: boolean }[]): string;
}

const registry = new Map<string, Reporter>();  // which plug-ins exist
export const register = (id: string, plugin: Reporter) => registry.set(id, plugin);

// The core knows the workflow, never a concrete plug-in.
export function report(id: string, results: { name: string; passed: boolean }[]): string {
  const plugin = registry.get(id);
  if (!plugin) throw new Error(`No reporter "${id}". Known: ${[...registry.keys()]}`);
  return plugin.format(results);
}

register("summary", {
  format: rs => `${rs.filter(r => r.passed).length}/${rs.length} passed`,
});
register("failures", {
  format: rs => rs.filter(r => !r.passed).map(r => `FAILED ${r.name}`).join("\n"),
});
```

### Contracts
- Usually standard across a domain of plug-ins, covering behaviour, input and output. Formats include XML, JSON or objects.
- **Custom contracts** appear with third-party plug-ins you do not control. Put an **adapter** between theirs and yours so the core needs no special cases.
- Book example: the assessment contract offers assess, register and deregister. It returns a formatted report, a resell flag, a value and a recommended resell price.
    - The core displays the report without interpreting it. That is a clear division of responsibility.
- Applied example (not from the books): write one contract test suite and run it against every plug-in, so that a new author gets immediate feedback.

### Data topologies
- Typically one relational database, accessed by the core, which passes needed data to plug-ins. A schema change then affects only the core.
- A plug-in may own a private store, such as a device's assessment rules, either external or embedded.

### Cloud considerations
1. Host the whole application in the cloud.
2. Host only the data there and keep the microkernel on-premises.
3. Keep the core on-premises and put plug-ins in the cloud. This looks modular, but frequent, data-heavy calls make latency a problem.

### Common risks
- **Volatile core** — constant core changes defeat the purpose. The usual cause is misjudged volatility, repaired by refactoring.
- **Plug-in dependencies** — plug-ins should talk only to the core. Eclipse shows that dependencies are possible, but the core must then resolve transitive version conflicts, such as two plug-ins needing different versions of a library.

### Governance
- Track churn and rate of change in the core from version control, not only from code checks.
- Run contract tests, especially when plug-ins support different versions.
- Verify the topology structurally, for example by banning plug-in-to-plug-in references.

### Team topologies
- The natural split is core versus plug-ins.
    - **Stream-aligned**: builds the core and sometimes plug-ins.
    - **Enabling**: uses plug-ins for A/B tests and experiments.
    - **Complicated-subsystem**: isolates specialised work such as analytics in plug-ins.
    - **Platform**: handles operations, as in other monoliths.

### Ratings
| Characteristic | Rating | Why |
|---|---|---|
| Overall cost | $ (low) | Typically one deployment |
| Partitioning type | Domain and technical | Roles are technical; plug-ins can mirror domains |
| Number of quanta | 1 | All requests pass through the core |
| Simplicity | 4/5 | Two component types |
| Modularity | 3/5 | Self-contained plug-ins |
| Maintainability | 3/5 | Volatile code is isolated |
| Testability | 3/5 | Smaller test scope |
| Deployability | 3/5 | Lower risk, especially with runtime plug-ins |
| Evolvability | 3/5 | Features can be added or removed |
| Responsiveness | 3/5 | Small applications, fewer sinkholes, unused parts unplugged |
| Scalability | 1/5 | Monolithic core |
| Elasticity | 1/5 | Monolithic core |
| Fault tolerance | 1/5 | Shared failure |

- Book example for responsiveness: WildFly (formerly JBoss) runs faster with clustering, caching and messaging unplugged.
- **Domain-to-architecture isomorphism** — the problem and the structure share a shape. Variation by location or client, and user extensibility as in Jira, map directly onto plug-ins.
- *Note:* the text also gives reliability three stars, but the scorecard has no such row.

### Examples and use cases
- Tools: Eclipse, PMD, Jira, Jenkins, Chrome and Firefox.
- **US tax preparation**: the two-page 1040 summary form is the core, and each supporting form or worksheet is a plug-in. A law change adds, alters or removes one plug-in.
- **Insurance claims**: the stable filing process is the core, and each jurisdiction's rules form a plug-in, in code or a rules-engine instance.
    - Some states allow free windshield replacement after rock damage; others do not.
    - The alternative, one huge **rules engine**, can become a Big Ball of Mud where a simple change needs an army of people.
- When not to use it: the chapter has no dedicated section. Its risks and ratings point to an unstable core, chatty plug-ins, or high scalability, elasticity and fault-tolerance needs.

### In my own words
- Put what is common in the core and what varies in plug-ins. The hard part is predicting which is which.
- The contract is the product: a poor one forces special cases back into the core.
- Customisation is the signal to look for; plug-ins without variation are only ceremony.

### Recall questions
- What is the style's other name, and what are two examples of it?
- When, if ever, are dependencies between plug-ins acceptable, and who pays?
- Which tools can manage plug-ins, and how would you connect a third-party one with a nonstandard contract?
- What determines a system's degree of microkern-ality?
- Why is there only one quantum, and what does domain/architecture isomorphism mean?

### Try this / Connect it
- Find a long conditional that varies by client, region or type. Sketch its core, contract and registry.
- Check the last three months of commits: did the supposed core change more often than its extensions?
- Write the contract test before the second plug-in; the second one reveals what the first left implicit.
- Compare with "Pipeline Architecture Style" and "The Modular Monolith Architecture Style" as three ways to gain modularity in one deployment.

### Open questions
- Would asynchronous remote plug-ins with their own data and direct entry points still leave only one quantum?

## Service-Based Architecture Style

> Can a system gain the main benefits of distribution without paying the full microservices bill? This chapter presents the pragmatic middle of the style catalogue: a few large domain services, usually over one shared database.

*Source: Fundamentals*

### The shape of the style
- **Service-based architecture** — a hybrid relative of microservices with three macro layers:
    - a separately deployed user interface;
    - separately deployed, remote, coarse-grained services;
    - an optional monolithic database.
- **Domain service** — a deployable unit covering a whole domain or subdomain, such as order fulfilment or order shipping. The name comes from that scope.
- Domain services deploy much like small monoliths. Containers are possible but not required.
- With a single shared database, keep to about **12 services at most**. Beyond that, change control, scalability and fault tolerance suffer. (This is a rule of thumb, offered without data.)

![One user interface calls three large domain services that share a logically partitioned database.](./images/service-based.png)

### How requests reach the services
- REST is the usual protocol. Messaging, RPC, SOAP, or a proxy or gateway layer are alternatives.
- The UI commonly embeds a **service locator** so it can call services directly; the locator can also live in the gateway.
- One instance per service is the default. Extra instances for throughput or failover bring the need for load balancing.

### Inside a domain service
- Two internal designs are common:
    - **layered**: API facade, business layer, persistence layer;
    - **subdomain-partitioned**: a small modular monolith inside the service.
- Either way, an **API access facade** receives the UI's request and orchestrates the work internally.
- Book example: a customer places an order.
    - One request arrives at the `OrderService` facade.
    - Inside the process, it places the order, generates an ID, applies payment and updates inventory.
    - Microservices would probably spread these steps over several remote, single-purpose services.
- Applied example (not from the books): a .NET `BillingService` exposes one "close invoice" endpoint. Its handler calls tax, ledger and PDF modules in process, so a debugger can follow the whole workflow.

### Why ACID survives here
- **ACID transaction** — several updates commit or roll back as one unit. It works because the whole workflow sits in one service.
- **BASE transaction** — basic availability, soft state, eventual consistency; the usual compromise of fine-grained distributed services.
- Book example: the customer's credit card has expired.
    - Service-based: payment fails inside the transaction, everything rolls back, and the customer is told.
    - Microservices: `OrderPlacement` has already committed the order before `PaymentService` rejects the card. A **compensating update** must then repair the inconsistent data.
- The authors rate this the best ACID support of any distributed style.
- *Note:* the comparison is slightly generous. A real card charge happens at an external provider, which a database rollback cannot undo.

### The price of coarse granularity
- A change to order placement forces retesting and redeploying all of `OrderService`, payment included.
- More functionality per deployment also means more that can break by accident.
- The trade is explicit: better data integrity against a larger test scope and blast radius.

### Varying the UI and the gateway
- Three UI variants exist: one monolithic UI, one UI per group of domains, or one UI per service.
- Splitting the UI improves scalability, fault tolerance and agility.
- Book example: an ordering system has a customer UI plus internal UIs for packers and for customer support.
- An optional **API layer** (reverse proxy or gateway) helps to:
    - expose functions to external systems;
    - centralise metrics, security, auditing and service discovery;
    - balance load across service instances.

### Choosing a database topology
- All three options are workable: one monolithic database, a few domain databases, or one database per service.
- Split only when no other service needs the data. Otherwise services start calling each other to fetch it.
- In this style, sharing data is usually better than calling another domain service.
- *Note:* the text calls the style unique among distributed styles in supporting a monolithic database. Yet orchestration-driven SOA and space-based systems can use one too.

### Keeping schema changes from hitting everyone
- **Entity objects** — classes mirroring the tables, normally packaged in a shared library (JAR or DLL), sometimes with SQL.
- **Antipattern: one shared library for all entities.** Any table change alters the library, so every service must be redeployed, even those that never touch the table. Versioning helps, but finding the affected services still takes manual analysis.
- The remedy is **logical partitioning**: divide the database into data domains and create one matching library per domain.
- Book example: five partitions and five libraries (common, customer, invoicing, order, tracking). An invoicing table change touches only services using the invoicing library.
- The common library is still used by everyone. Lock it in version control and let only the database team change it.
- Make the partitions as fine-grained as possible while each remains a well-defined data domain.
- Applied example (not from the books): publish `@acme/invoicing-entities` and `@acme/order-entities` separately. The package graph then answers "who is affected by this migration?" automatically.

### Cloud, risks and governance
- The style runs well in the cloud, using managed storage, databases and messaging. Its large services suit containers better than serverless functions.
- **Risk 1: too much interservice communication.** Coupling should sit mainly at the database. Chatty services suggest wrong boundaries or the wrong style.
- **Risk 2: too many services**, which strains testing, deployment, monitoring, database connections and database changes.
- Govern two things: whether changes span several services, and how much services talk to each other.
- Some calls are legitimate, for example `OrderProcessing` asking `CustomerNotification` to email a status. Broader orchestration belongs in the UI or gateway.
- Applied example (not from the books): a weekly script counts pull requests touching two or more services. A rising ratio is an early boundary alarm.

### Matching teams to the style
- Domain-aligned, cross-functional teams fit. Separate UI, backend and database teams face heavy coordination.

| Team type | Fit |
|---|---|
| Stream-aligned | Good when streams match domains; weak when a stream crosses services |
| Enabling | Weaker than in other distributed styles because services are coarse; clear internal components help |
| Complicated-subsystem | Good; a team can own one difficult domain or subdomain |
| Platform | Good; common tools, services and APIs are easy to share |

### Ratings
| Characteristic | Stars out of 5 | Why |
|---|---|---|
| Overall cost | $$ | Among the cheapest distributed styles |
| Partitioning type | Domain | Structure follows business areas |
| Number of quanta | 1 to many | Depends on splitting both UI and database |
| Simplicity | 3 | Distributed, but with few parts and little coordination |
| Modularity | 3 | Good between domains, coarse within them |
| Maintainability | 4 | Changes stay inside one domain |
| Testability | 4 | Domain scope limits what must be tested |
| Deployability | 4 | Smaller, less risky releases than a monolith |
| Evolvability | 4 | Domains can change or be split independently |
| Responsiveness | 3 | Few remote hops, but no special performance mechanism |
| Scalability | 3 | Scaling copies large chunks of functionality |
| Elasticity | 2 | Large services are inefficient to start and stop on demand |
| Fault tolerance | 3 | Self-contained services limit knock-on failures |

- *Note:* the prose gives fault tolerance and availability four stars, while the figure shows three. It also calls scalability and elasticity four-star traits, against three and two. A shared database is a single point of failure, so three seems fairer.

### Quanta: when one system becomes two
- Everything sharing a database or UI is one **architecture quantum**; splitting both can create more.
- Book example: Going Green's customer-facing side has its own UI, database and two services. Internal operations has two UIs and five services, but one database, so it remains one quantum.
- *Note:* the figure shows internal operations writing to the customer database. That link deserves scrutiny before calling the two sides fully independent.

### Case study: Going Green
- The business recycles old electronics in six steps:
    1. quote a price through the website or a kiosk;
    2. receive the device;
    3. assess its condition;
    4. pay the customer, who can check item status at any time;
    5. destroy and recycle the device, or resell it on a site such as eBay;
    6. report on finances and operations.
- These areas become seven domain services: Quoting, Item Status, Receiving, Assessment, Recycling, Accounting and Reporting.
- Only Quoting and Item Status need several instances. Single instances elsewhere simplify in-memory caching and connection pooling.
- Three UIs (customer; receiving; recycling and accounting) isolate failures and keep customers away from internal functions.
- Two databases sit in separate network zones. Internal services may reach customer data through a one-way firewall, but never the reverse. Table mirroring and synchronisation are an alternative.
- Assessment rules change constantly as products appear, and the churn stays inside one service.

### When to use it, when to avoid it
- Use it for business applications that need good agility, domain-driven boundaries and real transactions at moderate cost.
- Avoid it when extreme elasticity matters, when workflows constantly cross domains, or when many tiny independently released parts are essential.
- The authors compare unnecessary architectural power to buying a Ferrari for a rush-hour commute.
- **Stepping stone** — a stop on the way to another distributed style, where domains can be studied before splitting further.
    - Book example: Recycling and Accounting can stay as they are, while Assessment could be split per device type.
    - Going straight to microservices would probably split everything. Richards's reminder: "Not every portion of an application needs to be microservices."
- Applied example (not from the books): split a monolithic API into four services, record change frequency for three months, then subdivide only the busiest.

### In my own words
- Service-based is a handful of modular monoliths that agree to share a database.
- Coarse services buy real transactions and few network calls; the bill arrives as larger test and release scope.
- The database is the main coupling point, so partition it logically before splitting it physically.
- If services talk a lot, the boundaries or the style are wrong.

### Recall questions
- Why are they called domain services, and must they run in containers?
- What are the two main risks, and what signal reveals each?
- Which of the monolithic, domain and dedicated database topologies are allowed, and what condition should precede a split?
- How would you limit the effect of a table change?
- Which characteristics does the style support well, why is elasticity weak, and how can you increase the number of quanta?

### Try this / Connect it
- List the entity packages in a shared-database system and mark which services truly use each one.
- Draw a system's UIs, services and databases, then circle its quanta (see "Scope, Quanta and Contracts").
- Compare the ratings with those in "The Modular Monolith Architecture Style" and name what the extra network boundary buys.

### Open questions
- Who should own cross-domain reporting queries once the database is split?

## Event-Driven Architecture Style

> What happens to a system when its parts react to facts instead of answering requests? The chapter adds the style with the loosest runtime coupling in the catalogue, and shows what you pay for it in control, testing and error handling.

*Source: Fundamentals*

### A style, not only a pattern
- **Event-driven architecture (EDA)** — a distributed, asynchronous style in which decoupled processors trigger and react to events. It suits small and large systems.
- Many people call it a pattern to be used inside other styles. The authors disagree, because they have built whole systems on it alone.
- It also combines well with others, for example event-driven microservices or space-based architecture.

### Request-based versus event-based thinking
- **Request-based model** — a request orchestrator (a UI, API layer, orchestration service, event hub, event bus or integration hub) directs work to request processors, synchronously and deterministically.
    - Book example: "show my order history for the last six months" is a data-driven question asked in a specific context.
- **Event-based model** — something happens and the system must react.
    - Book example: an auction bid is a fact that follows the announcement of an asking price. The system has to compare it with rival bids and work out who is leading.
- Applied example (not from the books): `GET /builds/123` is a request. "Build 123 failed" is an event that a chat notifier, a flaky-test tracker and a dashboard may each care about.

### Topology: four components
- **Initiating event** — starts the whole flow. It can be simple (a bid) or complex (a marriage that changes an employee's health benefits).
- **Event broker** — holds the channels (queues, topics, exchanges, streams). It is usually **federated**: several clustered instances, one per domain.
- **Event processor** — a service that accepts an event, does one task and announces the result.
- **Derived event** — that announcement. It may trigger further processors, until none has work left.
- Exactly one processor accepts the initiating event, while any number may react to a derived one.
- Communication is fire-and-forget over publish-and-subscribe channels.

![An initiating event leads to derived events. Payment, notification and inventory react on their own, and shipping reacts to the results.](./images/event-choreographed.png)

### Book example: the retail order flow
- `Order Placement` receives `place order`, stores the order, returns an order ID and publishes `order placed`.
- Three processors react in parallel:
    - `Notification` emails the customer and publishes `email sent`, which nobody uses yet.
    - `Inventory` adjusts stock and publishes `inventory updated`. `Warehouse` reacts, reorders when stock is low and later publishes `stock replenished`, which `Inventory` consumes.
    - `Payment` charges the card and publishes `payment applied` or `payment denied`. A denial goes to `Notification`, so the customer can fix the card details.
- `payment applied` wakes `Order Fulfillment`, which guides picking and packing and publishes `order fulfilled`.
- `Shipping` and `Notification` both react. `Shipping` then publishes `order shipped`, which prompts one more email.
- The authors compare this to a relay race: once the baton is passed, a runner is free for other work. Each processor can also scale by itself.

### Poison events
- **Poison event** — a derived event that is triggered and answered in an endless loop between services.
- In the order flow, `Inventory` deliberately stays silent after consuming `stock replenished`. Announcing that adjustment could wake `Warehouse` again and start a loop.
- *Note:* this differs from the common term "poison message", which means a message that repeatedly fails processing. Clarify which one you mean when talking to colleagues.

### Events versus messages: four differences
| | Event | Message |
|---|---|---|
| Meaning | something already happened | a command or query: something needs doing |
| Response | normally none | usually expected |
| Audience | broadcast to many | directed at one |
| Channel | topic, stream, notification service | queue or messaging service |

- Book quiz, four statements:
    - An instruction to a flight to turn left is a **message**: a command with one target, even if other pilots overhear it.
    - A news report that a cold front has arrived is an **event**.
    - A teacher telling the class to open a workbook is a **message**. Broadcasting a command does not make it an event.
    - Apologising to a meeting for being late is an **event**.
- EDA uses events mostly, and messages for request-reply and for mediated flows.
- Applied example (not from the books): `SendWelcomeEmail` on a topic is still a command, and the publisher still knows what should happen next. `UserRegistered` leaves that decision to the subscribers.

### Derived events carry outcomes
- One processor may publish several derived events, usually one for each meaningful outcome.
- Book example, a card charge that two processors examine at once:
    - `Fraud Detection` publishes either fraud detected or no fraud detected.
    - `Credit Limit` publishes limit okay (perhaps with remaining credit in the payload), limit warning, or limit exceeded.
    - A limit-exceeded event might reach `Notification`, `Decline Purchase` and even a marketing-driven `Extend Credit Limit`.

### Extensible events: publishing for no one
- **Extensible derived event** — an event with no current subscriber, published as a hook for later.
- Book example: `email sent` is ignored until the business wants email analysis. A new `Email Analyzer` subscribes and nothing else changes.
- *Note:* a hook is only useful if its payload suits the future consumer, which you cannot know in advance. An unused event is also a contract to maintain. I would publish business facts by default, not every internal step.

### Asynchrony buys responsiveness, not performance
- **Responsiveness** — how soon the user hears something back.
- **Performance** — how long the work itself takes.
- Book example: posting a product review that must pass three checks (banned words, abusive text, relevance).

| | User waits | System works for |
|---|---|---|
| Synchronous REST | 50 + 3,000 + 50 = 3,100 ms | the same 3,100 ms |
| Asynchronous | 25 ms | 25 + 3,000 = 3,025 ms |

- The 25 ms response is an acknowledgement, not a guarantee. If the review is later rejected, the system must contact the user separately, which is possible only if it knows who they are.
- To improve performance you would run the checks in parallel or add caching, whether or not the call is synchronous.
- The harder case is an asynchronous stock purchase: how does the buyer learn that it failed?
- Applied example (not from the books): a test-run API can return `202 Accepted` with a status URL. Clients get a fast reply, but the suite is no faster.

### Dynamic quantum entanglement
- **Dynamic Quantum Entanglement** — an antipattern where a synchronous call fuses two architectural quanta into one, so they share the same operational limits.
- Book example: `Portfolio Management` calls `Trade Order` synchronously and waits for a confirmation number.
    - Availability: if `Trade Order` is down, no trade can be submitted.
    - Responsiveness: if it is slow, both are slow.
    - Scalability: neither can grow without the other.
- The remedy is to send the order through a queue and receive the confirmation on a separate channel. The two become separate quanta, and trades can still be issued during an outage.
- *Note:* this works only if the caller can continue without the answer. The later discussion of request-reply says so explicitly.

### Broadcasting and semantic decoupling
- **Semantic decoupling** — a publisher neither knows nor depends on what others do with its event.
- Book example: a stock-price publisher broadcasts each new ticker price. Analytics, buying and selling processors may all react.
- Broadcasting also underpins eventual consistency and **complex event processing (CEP)**.

### Event payload: all the data
- **Data-based payload** — the event carries everything needed for processing.
- Book example: `order_placed` holds 45 attributes at 500 KB. `Payment` and `Inventory Management` take what they need without touching the database.
- Advantages: better performance, responsiveness and scalability, and it works where consumers cannot reach the owner's database.
- Disadvantages:
    - **Several sources of truth.** A customer orders 100 items instead of one, or gives a wrong address, and corrects it at once. Events holding the old values are still in flight and may overwrite the new ones, because timing is hard to control.
    - **Contracts.** The team must choose JSON or XML, and strict (schema-defined) or loose (name-value pairs). Each choice creates static coupling.
    - **Versioning.** A version number can travel in a vendor MIME type, but every consumer must respect it, and deprecation is hard to communicate to unknown subscribers.
    - **Stamp coupling** — consumers share a large structure but use only parts of it. `Inventory` needs two fields (30 bytes), yet removing an address line can force it to be retested and redeployed.
    - **Bandwidth.** At 500 orders per second, the full event costs 250,000 KB/s for that one consumer. The two needed fields would cost 15 KB/s.
- Consumer-driven contracts usually limit stamp coupling, but they are hard to apply when the publisher does not know its consumers.
- *Note:* 500 KB for 45 attributes is an extreme figure, so take the direction of the argument and not its size. Measure your own events first.

### Event payload: only the key
- **Key-based payload** — the event carries only an identifier such as an order ID, and consumers look up the rest.
- Advantages: one system of record, a tiny contract that rarely changes, no stamp coupling and minimal bandwidth.
- Disadvantages: every consumer queries the database, often at the same moment. The data may also sit inside another processor's bounded context.

| Criterion | Data-based | Key-based |
|---|---|---|
| Performance and scalability | good | bad |
| Contract management | bad | good |
| Stamp coupling | bad | good |
| Bandwidth | bad | good |
| Restricted database access | good | bad |
| Overall fragility | bad | good |

- Decide per event type, not once for the whole system. The contest is mainly scale and speed against contract and bandwidth concerns.

**Example** (not from the books): the two payload styles for the same event.

```json
{ "event": "order_placed", "orderId": "7781",
  "items": [{ "sku": "BK-19", "quantity": 2 }], "totalCents": 4200, "currency": "CAD" }

{ "event": "order_placed", "orderId": "7781" }
```

The first lets every consumer work without asking, but turns the payload into a contract. The second always leads to current data, but each consumer must fetch it.

### Anemic events: too little context
- **Anemic event** — a derived event without enough information for consumers to act.
- Book example: `profile_updated` contains only a customer ID. One consumer cannot tell what changed, another cannot tell whether it should care, and a third needs the previous values, which the database no longer holds.
- The remedy is to include the changed fields with their before and after values.
- Payload size is therefore a spectrum. A bare key is fine for create or delete, but updates usually need something in the middle.
- Applied example (not from the books): `ConfigChanged { key: "timeout", old: 30, new: 5 }` lets an alerting service flag a risky drop. `ConfigChanged { id: 7 }` does not.

### Event granularity and the Swarm of Gnats
- **Swarm of Gnats** — an antipattern where one processor emits too many tiny derived events. Anemic events concern payload size; this concerns the number of events.
- Too coarse: one `fraud_checked` event wakes three processors.
    - `Credit Card Locking` and `Customer Notify` act only on fraud, and `Purchase Profile` acts only when there is none.
    - Each must open the payload to find out. Splitting it into `fraud_detected` and `no_fraud_detected` puts the outcome in the event itself.
- Too fine: a customer who moves house changes a billing address, a shipping address and a phone number in one submission. Three events flood the system and hide the overall flow. A single `profile_updated` with before and after data is better.
- Guideline: publish one event per outcome or state change, not one per field.

### Error handling: the Workflow Event pattern
- **Workflow Event pattern** — from reactive architecture. A consumer hands a failed message to a **workflow delegate** and moves straight on to the next one. The aims are delegation, containment and repair.
- How it proceeds:
    1. The consumer hits an error and forwards the message to the workflow processor.
    2. The processor tries to repair it automatically, by rules or perhaps machine learning.
    3. If repaired, the message returns to the original queue.
    4. If not, it goes to a dashboard where a knowledgeable person fixes and resubmits it.
- Book example: a trading advisor sends a basket of six Apple buy orders. The fourth lists its quantity as `8756 SHARES`, so numeric parsing throws an exception.
    - Without the pattern, the service can do little more than log it.
    - With it, `Trade Placement Error` strips the word and resubmits, while the other trades continue.
- The consequence is lost ordering, and trades within one brokerage account must stay in order (a sale before the purchase it funds).
    - One solution is to park later trades for that account in a temporary first-in, first-out queue until the broken one succeeds.
- *Note:* automatically rewriting a financial instruction deserves more caution than the example suggests. Restrict repairs to an approved list, and keep the original message and an audit trail.

![A failed message goes to a workflow processor, which repairs it or passes it to a person. The consumer carries on with the next message.](./images/workflow-event.png)

### Preventing data loss
- Channel options: AMQP brokers forward from an exchange to one queue per subscriber. Jakarta Messaging (formerly JMS) uses topics, where **durable subscribers** receive events even after downtime. Kafka-style streaming needs different techniques, which the book leaves to Kafka's documentation.
- **Event Forwarding pattern** — closes three gaps between processor A, the broker, processor B and the database:

| Where loss occurs | Protection |
|---|---|
| A crashes before the broker acknowledges, or the broker fails before delivery | persistent queues plus **synchronous send** (A blocks until the event is stored) |
| B takes the event, then crashes | **client acknowledge mode** (the event stays queued and reserved for B; the default, auto acknowledge, deletes it on read) |
| B cannot save the data | an ACID commit plus **last participant support**, which removes the event only after the data is stored |

- *Note:* the chapter does not discuss duplicates. If B commits and crashes before acknowledging, the event is delivered again. Consumers should therefore be idempotent. The producer has a similar gap between its own database write and its publish, which the transactional outbox pattern addresses.
- *Note:* the book lists Amazon SNS among AMQP brokers. As far as I know SNS does not speak AMQP, so check a product's protocol before relying on that list.

### Request-reply messaging
- **Request-reply** (pseudosynchronous) messaging uses a request queue and a reply queue when a processor needs an answer before it can continue.
- **Correlation ID** — the reply's header carries the original message's ID.
    - Book example: the producer sends message 124 and waits with a filter for correlation ID 124. Replies for 120 and 122 are ignored. Reply 857 carries 124 and is picked up.
- **Temporary queue** — a private reply queue is created for one request, named in the reply-to header, and then deleted. No filter is needed.
- The temporary queue is simpler, but constant creation and deletion burdens the broker at high volume. The authors normally prefer correlation IDs.

### Mediated EDA: orchestration when control matters
- Everything so far is **choreographed**. In the **mediator topology**, an event mediator knows the steps and directs them.
- Five components: initiating event, event queue, event mediator, event channels and event processors.
- It sends commands (`ship_order`) point to point, not facts (`order_shipped`). Processors report to the mediator and do not broadcast.
- Use several mediators, typically one per domain, to avoid a single point of failure and raise throughput.

#### Matching the mediator to the workflow

| Workflow | Mediator type | Named products |
|---|---|---|
| Simple routing and error handling | integration code | Apache Camel, Mule ESB, Spring Integration |
| Many conditions and dynamic paths | BPEL engine | Apache ODE, Oracle BPEL Process Manager |
| Long-running with human approval | BPM engine | jBPM |

- Book example for the last row: a trade above a certain size must pause for a senior trader's approval.
- A mismatch is expensive either way: Camel becomes unmanageable for human workflows, while a BPM engine spends months on what Camel does in days.
- **Mediator delegation** — classify events as simple, hard or complex, and send all of them to a simple mediator first. It handles the easy ones and forwards the rest.
- *Note:* the classification holds up better than the tools. BPEL now looks dated; durable-execution and state-machine services fill much of that role.

#### Book example: the order flow with a mediator
1. Create the order, and receive an acknowledgement with the ID.
2. Email the customer, apply payment and adjust inventory, all in parallel.
3. Fulfil the order and order more stock if needed, in parallel.
4. Ship the order and email that it is ready, in parallel.
5. Email that it has shipped, then discard the workflow state.
- Work inside a step is concurrent, but each step waits for every acknowledgement from the previous one.
- If a card has expired, the mediator stops, stores the state and resumes at step 3 once payment succeeds.

#### Choreography or mediator?
- The mediator gains workflow control, state, error handling, recovery and restart.
- It loses some decoupling, performance and scalability, and it can itself become a bottleneck.
- Complex dynamic flows are hard to model declaratively, so many systems are hybrid: mediated for the general path, choreographed for irregular cases such as out-of-stock items.

![A mediator that knows the steps and their state calls payment, inventory, shipping and notification in order.](./images/event-mediated.png)

### Data topologies
- The test case: `Order Placement` needs the current stock level and the shipping options for the customer's location.

| | Monolithic | Domain | Dedicated (one per processor) |
|---|---|---|---|
| Getting the two facts | query both directly | query stock, call shipping synchronously | call both synchronously |
| Fault tolerance | everything stops with the database | failure stays within a domain | failure stays within one processor |
| Scalability | database is the limit | per domain | best |
| Schema change | affects many processors | affects one domain | affects one processor |
| Drawbacks | always a single quantum | some synchronous coupling | cost, and most synchronous coupling |

- A channel acts as a **backpressure point**: it queues events while the consumer's side is slow or down, so upstream work continues.
- If cross-processor queries multiply, redraw domains, merge them, or move towards a shared database. Frequent schema changes push the other way.
- *Note:* the comparison assumes that missing data requires a synchronous call. A processor can also keep a local read copy built from events, trading freshness for independence.

### Cloud considerations
- A good match: vendors supply asynchronous services, and elastic infrastructure suits independently scaling processors.

### Common risks
- **Nondeterminism** — processors trigger unexpected events or fail to respond when they should.
- **Static coupling** — payload contracts make a dynamically loose system brittle, particularly when consumers are unknown.
- **Too much synchronous communication** — a sign that EDA may be the wrong style.
- **State management** — it is hard to know when an initiating event is completely processed, or where it currently stands. Occasionally the first processor can subscribe to a known final event, but often no such event exists.

### Governance
- Mostly observability-based, using logs and some manually collected metrics.
- Static side: watch how often payload contracts change (one without a schema can break a consumer unnoticed), and record which fields no consumer uses so they can be trimmed.
- Dynamic side: fitness functions that detect synchronous calls from logs, annotations or a standard library. Each one should be justified, above all with domain or dedicated databases.
- Applied example (not from the books): log a trace ID, event name and consumer for every handled event. A nightly check can list new synchronous edges and events that nobody consumes.

### Team topologies
- **Stream-aligned teams** — can struggle, since one domain change may touch several processors and events. The problem grows with system size.
- **Enabling teams** — rated a poor fit, because experiments disturb the stream team's grasp of the event flow.
- **Complicated-subsystem teams** — a good fit, since hard processing sits behind an event contract.
- **Platform teams** — a good fit when brokers, hubs and channels are treated as platform products.
- *Note:* the case against enabling teams is thin. A team that coaches others in event design seems especially useful in a style this difficult.

### Ratings
| Characteristic | Rating | Why |
|---|---|---|
| Overall cost | $$$ (of 5) | not explained in the text |
| Partitioning type | technical | a domain is spread over processors, brokers, contracts and topics |
| Number of quanta | 1 to many | a shared database or request-reply merges them |
| Simplicity | 2 | nondeterministic, dynamic flows |
| Modularity | 4 | independent processors, though domains are spread out (my inference) |
| Maintainability | 4 | small decoupled units, offset by contracts (my inference) |
| Testability | 2 | event trees can reach hundreds or thousands of scenarios |
| Deployability | 3 | separate units, but contracts and flows need coordination (my inference) |
| Evolvability | 5 | new processors attach to existing events |
| Responsiveness | 5 | asynchronous communication plus parallel processing |
| Scalability | 4 | **competing consumers** share the load; the database prevents a fifth star |
| Elasticity | 3 | not explained in the text |
| Fault tolerance | 5 | work waits until a failed processor returns |

- Weaknesses beyond the stars:
    - Nobody watches the transaction. If `Payment` crashes, `Inventory` still reduces stock as though all is well.
    - Recovery is hard, because resubmitting the initiating event would repeat side effects that already happened.
- *Note:* the text repeatedly lists elasticity as a strength, yet the table gives it three stars. It also discusses "performance" where the table rates responsiveness.

### When to use it and when not to
- Good candidates are problems centred on reacting to things that happen, inside or outside the system.
- Prefer the **request-based** model for structured, data-driven requests where certainty and control matter, such as retrieving a profile.
- Prefer the **event-based** model for flexible, action-based work that needs responsiveness and scale.
- Seven claimed advantages: response to dynamic user content, scalability and elasticity, agility and change management, adaptability and extensibility, responsiveness and performance, real-time decisions, and situational awareness.
- Four trade-offs: only eventual consistency, less control of the flow, less certainty of the outcome, and difficult testing and debugging.
- If most processing is request-based, the authors point to microservices instead.
- Book example: the *Going, Going, Gone* online auction.
    - The number of bidders is unknown and rises as the close approaches.
    - `Bid Capture` checks that a bid beats the previous one and publishes `bid placed`.
    - In parallel, `Auctioneer` updates the price, `Bid Streamer` feeds the bid history, and `Bidder Tracker` stores an audit record.
- Applied example (not from the books): new financial filings for a watchlist suit events. One arrival can update ratios, flag a changed debt level and queue a reading task, each independently.

### In my own words
- A publisher states a fact, and subscribers decide what it means to them.
- The decoupling is at runtime. Payload contracts still tie processors together, less visibly.
- Fast acknowledgement is a promise, so the design must include how a broken promise is reported.
- Payload size and event count both need a middle point: enough context to act, one event per outcome.
- Choreography gives speed and reach, while a mediator gives control and recovery.
- A shared database or a needed-now reply can reduce the whole system to a single quantum.

### Recall questions
- Give four differences between an event and a message. How does an initiating event differ from a derived one?
- What are a poison event and the Swarm of Gnats, and how do you avoid each?
- Why would a processor publish several derived events, or one that nobody consumes?
- Which two properties make EDA fast and responsive, and what does asynchrony cost in return?
- Name the three places an event can be lost and the technique that protects each.

### Try this / Connect it
- List the events or webhooks in a system you know. Mark each as an event or a disguised command, and rename one.
- For one event, record which fields each consumer reads. Remove or question the unused ones.
- Kill a consumer in a homelab broker between its database commit and its acknowledgement. Check whether redelivery causes a duplicate.
- Draw one workflow both as choreography and with a mediator, then ask of each: "how do I find a stuck order?"

### Open questions
- How should a team test nondeterministic flows? The chapter names the problem but offers little beyond observability.
- At what number of processors does a choreographed flow become too hard to understand without a mediator?

## Space-Based Architecture Style

> What do you do when the database itself is what stops a system from scaling? This chapter describes a specialised answer: take the database out of the live transaction path and pay for it in complexity and consistency.

*Source: Fundamentals*

### The problem: a bottleneck that keeps moving
- A typical web request passes through web server, application server and database server.
- As load grows, scaling one tier only pushes the bottleneck to the next, and each is harder and costlier to scale than the last.
- The result is a **triangle-shaped topology**: a wide web tier on top and a narrow database at the bottom, which finally limits concurrent transactions.
- Caches and database-scaling products help but do not remove the constraint. For extreme, variable load, the authors prefer an architectural solution to retrofitting.
- Applied example (not from the books): autoscaling an API from 3 to 30 pods can make things worse if all 30 compete for the same 200 database connections.

### The central idea
- **Tuple space** — many parallel processors communicating through shared memory. The style takes its name from it.
- Application data lives in memory and is replicated among all active processing units.
- Updates reach the database later and asynchronously, so no transaction waits for it.
- Instances start and stop with load, which gives the style its elasticity.
- The authors speak of near-infinite scalability. *Note:* their own sections on memory limits and data collisions show that the ceiling moves rather than disappears.

### The artifacts at a glance
| Artifact | Role |
|---|---|
| Processing unit | Holds application logic and in-memory data |
| Virtualized middleware | Infrastructure that controls the processing units |
| Messaging grid | Routes requests and manages session state |
| Data grid | Replicates data between processing units |
| Processing grid (optional) | Orchestrates requests spanning several units |
| Deployment manager | Starts and stops instances |
| Data pump | Carries updates asynchronously towards the database |
| Data writer | Applies those updates to the database |
| Data reader | Loads database data into processing units |

- The middle four make up the **virtualized middleware**. No single product covers it all, so teams combine web servers, caches, load balancers and orchestrators.
- Security and metrics can be added to the middleware too.

![Requests reach processing units that replicate memory between them. A data pump and writer update the database later, and a reader loads data only on a cold start.](./images/space-based.png)

### Processing units
- **Processing unit** — application logic, both web components and backend, plus an in-memory data grid and replication engine.
- Hazelcast, Apache Ignite and Oracle Coherence are typical engines.
- A small application may be one unit. Larger ones split by functional area, and a unit may hold small single-purpose services.

### Messaging grid, processing grid and deployment manager
- **Messaging grid** — picks an available unit for each request, by simple round robin or by tracking which is least busy. Usually a load-balancing web server such as HA Proxy or Nginx.
- **Processing grid** — mediates when one business request needs several kinds of unit.
    - Modern systems usually replace a single coarse engine with one orchestration unit per major workflow.
    - Book example: an Order Placement Orchestrator coordinates Order Placement, Payment and Inventory Adjustment. Returns and restocking get their own orchestrators.
- **Deployment manager** — watches response times and user load, then adds or removes instances. Cloud platforms and Kubernetes commonly do this.

### The data grid and how instances find each other
- Any instance may receive any request, so all must hold the same data. The data grid is perhaps the most crucial component.
- Replication is normally asynchronous, usually within 100 ms, and joins units that declare the **same named cache**.
- The book's snippet shows how little code this takes: create a Hazelcast instance, then ask for a replicated map called `CustomerProfile`.
- Units can hold several caches. For other data, they call another unit or go through the processing grid.
- Starting a new instance:
    1. it broadcasts a request to join others with that cache name;
    2. existing instances acknowledge it;
    3. one of them, usually the first to connect, sends the cache contents.
- As long as one instance survives, no database read is needed.
- **Member list** — each instance's record of the addresses and ports of its peers.
- Book example: customer-profile logs show the list growing from one member to three. When instance 2 dies, the others drop it immediately. A bill-to address changed in one copy is propagated to the rest.

### Replicated or distributed cache?
- **Replicated cache** — every unit holds a full copy. It is very fast and, in most products, has no central point of failure. (Some products still need an external controller.)
- **Distributed cache** — a central cache server is accessed remotely. It gives better consistency, but adds latency and a single point of failure.
    - Mirroring the server reduces the failure risk, yet data can be lost if the primary dies before copying it.

| Criterion | Replicated | Distributed |
|---|---|---|
| Optimises | Performance | Consistency |
| Cache size | Small, under 100 MB | Large, over 500 MB |
| Data | Relatively static | Highly dynamic |
| Update frequency | Relatively low | High |
| Fault tolerance | High | Low |

- Replication is the default. It fails in two cases: large caches, which exhaust each instance's memory and limit how many can run, and update rates the engine cannot follow.
- Choose per processing unit, not per system. Book example: distributed for inventory counts, replicated for customer profiles.
- *Note:* the criteria leave 100 to 500 MB undecided. The figures also look conservative for current hardware, so measure memory per instance times the maximum number of instances.
- Applied example (not from the books): in an API platform, feature flags and country codes suit replication, while rate-limit counters belong in a shared Redis.

### Near-cache: an attractive hybrid to avoid
- **Near-cache** — a small in-memory **front cache** in each unit, backed by a distributed **full backing cache**.
- Three eviction policies are offered: keep the most recently used, keep the most frequently used, or evict at random. Random works when no usage pattern is clear.
- Front caches sync with the backing cache but not with each other, so instances hold different subsets.
- Performance then varies between instances, and the authors advise against it in this style.

### Writing: data pumps and data writers
- **Data pump** — an asynchronous channel, normally a messaging queue, from processing unit to database.
- The instance that handled the request owns the update and must send it.
- Messaging adds guaranteed delivery, persistence, first-in-first-out order and decoupling: if the writer is down, units keep working.
- Pumps may be dedicated to a domain, a cache type or a processing-unit domain.
- Each message has a contract (JSON, XML, object or name-value map) with an action: add, delete or update. An update usually carries just the changed values, such as customer ID and new phone number.
- **Data writer** — consumes the messages and updates the database. It can be a service, an application or a data hub such as Ab Initio.
    - *Domain-based*: one writer serves many pumps. Book example: one customer writer handles Profile, WishList, Wallet and Preferences.
    - *Dedicated*: one writer per pump. This creates more components, but better scalability and agility.
- Applied example (not from the books): a consumer reading "set phone" messages should be idempotent, since guaranteed delivery often means occasional duplicates.

### Reading: data readers and cold starts
- **Data reader** — queries the database and feeds units through a **reverse data pump**. It can also be domain-based or, more often, dedicated.
- It is used in only three situations:
    1. every instance of a named cache has crashed;
    2. every instance has been redeployed;
    3. archived data outside the cache is needed.
- Cold-start sequence:
    1. all starting instances try to lock the cache;
    2. the winner becomes temporary owner and the others wait;
    3. the owner queues a request for data;
    4. the reader queries the database and replies on the reverse pump;
    5. the owner loads the cache and releases the lock;
    6. the other instances synchronise.

### Contracts between memory and tables
- Readers and writers together form one of two layers:
    - **data access layer** — database access is indirect, but units still know the table structures;
    - **data abstraction layer** — separate contracts hide the schema from the units.
- The style generally favours abstraction. Transformation logic in readers and writers absorbs a changed column until the caches can follow.

### Data topology and cloud options
- Because transactions do not touch the database directly, its type and topology are open choices, mostly driven by how it is used:
    - **monolithic** suits reporting, analytics and downstream consumers;
    - **domain-based** suits a data mesh, and can synchronise faster if data partitions cleanly.
- One large database can slow synchronisation and therefore harm consistency.
- The system can run fully in the cloud, fully on premises, or **hybrid**: processing in the elastic cloud, with the database, reporting and analytics on premises. Asynchronous pumps bridge the two.
- *Note:* the authors call hybrid deployment unique to this style. Any queue-decoupled system can be split this way, though here it is especially natural.

### Risks: reads, lag, loss and memory
- **Frequent database reads** remove the benefit. Large archives, constant crashes or frequent redeployments suggest the style does not fit.
- **Eventual consistency** is permanent, and busy pumps can delay downstream systems badly.
- **Data loss in the pump** is reduced in two ways, both of which slow synchronisation:
    - persisted queues, stored on disk as well as in memory;
    - **client-acknowledgment mode**, which keeps a message queued, and hidden from other writers, until processing completes.
- **High data volumes** may exhaust memory and crash units, more so as instances multiply.
- Applied example (not from the books): continuous deployment and this style pull in opposite directions. A rolling release that always leaves some warm instances avoids a cold start.

### Data collisions
- **Data collision** — two instances update the same item before replication catches up, so each overwrites the other. It arises in **active/active** replicated caches.
- **Replication latency (RL)** — the time to synchronise caches with the same name.
- Book example: blue widgets.
    1. Instances A and B both show 500.
    2. A sells 10 and stores 490.
    3. B sells 5 before hearing from A, and stores 495.
    4. Replication sets B to 490 and A to 495.
    5. Both are wrong; the answer is 485.
- The estimate is **collision rate = N × (UR² ÷ S) × RL**, with N instances, update rate UR, cache size S in rows and replication latency RL.

| Case (20 updates/s; 72,000 updates/hour) | Collisions/hour | Share |
|---|---|---|
| Base: N 5, S 50,000, RL 100 ms | 14.4 | 0.02% |
| RL cut to 1 ms | 0.1 | 0.0002% |
| N cut to 2 | 5.8 | 0.008% |
| S cut to 10,000 | 72 | 0.1% |

- More instances, more updates or slower replication raise collisions. A *smaller* cache also raises them.
- Measure RL in production, and use 100 ms for planning until then. Calculate minimum, normal and peak rates, because real traffic is uneven.
- *Note:* keep units consistent. The text describes UR in milliseconds while its tables use seconds; convert UR and RL to the same time unit.
- *Note:* the formula appears to assume updates spread evenly over rows. A hot item breaks that assumption, and inventory for a popular concert is exactly that.
- Applied example (not from the books): replicate the operation ("minus 10") instead of the resulting value ("490"). Counter-style merges avoid this lost update, though they can still oversell.

### Governance through fitness functions
- **Memory**: each unit regularly reports usage, and a second function counts instances. Multiplying them gives total consumption per unit type.
- **Synchronisation time**: the unit streams a request ID and timestamp on update, and the writer does the same after commit. The difference is the lag, viewed per unit or as an overall average.
- **Pump bottlenecks**: track queue depth, since database writes are slower than cache writes and pumps are a **backpressure point**. The authors warn that a backlog raises the chance of data loss and collisions, not just lag.
- Also watch the frequency of data-reader requests, plus scalability, elasticity and responsiveness, which are the reasons for choosing the style.
- Applied example (not from the books): alert on the *trend* of queue depth during a load test. A line that never returns to its baseline means the writer cannot recover between peaks.

### Team topologies
- Technically aligned teams match the structure best (functionality, pumps, readers and writers, database), though domain teams can work.

| Team type | Fit |
|---|---|
| Stream-aligned | Struggles as size grows; one change may touch units, pumps, readers, writers, contracts, orchestrators and database |
| Enabling | Good; shared artifacts can be improved separately |
| Complicated-subsystem | Very good; collisions and synchronisation errors need specialists |
| Platform | Good; pumps and middleware can be platform products |

### Ratings
| Characteristic | Stars out of 5 | Why |
|---|---|---|
| Overall cost | $$$$ | Complexity, cache licences and heavy resource use |
| Partitioning type | Technical | One domain is spread over units, pumps, readers, writers and database |
| Number of quanta | 1 to many | Depends on UIs and synchronous links between units |
| Simplicity | 1 | Many moving parts and eventual consistency |
| Modularity | 3 | Clear artifacts, but domains are scattered |
| Maintainability | 3 | Unit logic is contained; changes may cross artifacts |
| Testability | 1 | Peak load is very hard to simulate |
| Deployability | 3 | Units deploy separately; full redeployment forces a cold start |
| Evolvability | 3 | Abstraction contracts help; coordination hurts |
| Responsiveness | 5 | Data is in memory |
| Scalability | 5 | No synchronous database constraint |
| Elasticity | 5 | Units start and stop with demand |
| Fault tolerance | 2 | Not explained in the text; data-loss and synchronisation risks are plausible reasons |

- The database lies outside the quantum because access to it is asynchronous. Units communicating synchronously, directly or through the processing grid, share one quantum.
- High-volume testing often ends up in production, which endangers normal operations.
- *Note:* two stars for fault tolerance sits oddly beside the claim that replicated caching is highly fault tolerant. The cache may survive a failed node while the system as a whole still has many ways to fail.

### Two use cases
- Book example: **concert ticketing**.
    - Traffic jumps from hundreds of users to thousands or tens of thousands when sales open, and seats vanish within minutes.
    - Seat availability changes continually, too fast for ordinary synchronous database transactions.
    - The deployment manager can react to the spike or, better, start units shortly before the sale.
- Book example: **online auctions**.
    - Numbers of participants and bids are unpredictable.
    - Units appear as bidding grows and disappear afterwards. Dedicating a unit to an auction keeps its bids consistent.
    - Pumps feed bid history, analytics and auditing without slowing bidding.
- *Note:* ticketing is the weaker illustration. Scarce seats need strong consistency, which by the chapter's own criteria points to a distributed cache. The auction design is stronger because one owner per item avoids collisions.

### When to use it, when to avoid it
- Use it for sharp, unpredictable spikes or more than about 10,000 concurrent users, where some database lag is acceptable.
- Avoid it for large live data sets, strict immediate consistency, frequent cold starts, tight budgets or ordinary business traffic.
- It is a specialist's tool: the only style described as maximising responsiveness, scalability and elasticity together.

### In my own words
- The database becomes a slow follower; memory becomes the working truth.
- Scaling out is easy because instances copy data from each other, not from disk.
- The hard problems move to replication, collisions, memory and queue lag.
- Cache choice is a consistency-versus-speed decision, made per type of data.
- Reach for this only when load, not fashion, demands it.

### Recall questions
- Where does the name come from, and what most distinguishes this style from others?
- Which four components form the virtualized middleware?
- What does a data writer do, and in which three situations is a data reader needed?
- How do replicated and distributed caches differ, which is the default, and what does a smaller cache do to collisions?
- Which three characteristics score highest, and why is testability so low?

### Try this / Connect it
- Put the collision formula in a small script and try your own peak update rate, not the average.
- Run two or three cache nodes in a homelab, kill one, and watch membership and data recovery.
- Reproduce the widget race in a concurrency test, then fix it with a single owner or an atomic operation.
- Compare its asynchronous pumps with the data-loss techniques in "Event-Driven Architecture Style".
- Sort one system's data into "replicate", "distribute" and "leave in the database".

### Open questions
- How should a user be told that an accepted order was later invalidated by a collision?
- How much of this style is still needed when a managed, horizontally scalable database is available?

## Orchestration-Driven Service-Oriented Architecture

> Why did an architecture built on sensible-sounding ideas, reuse and separation of responsibility, fail so widely? The chapter is a historical case study of the first law: trade-offs you ignore still have to be paid.

*Source: Fundamentals*

### A style shaped by its time
- Styles resemble art movements: they make sense in their era and may lose relevance later.
- **Orchestration-driven SOA** appeared in the late 1990s, when companies were growing and merging quickly and needed more sophisticated, distributed IT.
- Resources were scarce and commercial:
    - operating systems were licensed per machine;
    - database licensing was labyrinthine;
    - application-server vendors offering connection pooling fought with database vendors.
- Mergers left duplicated workflows and conflicting core entities.
- "Reuse everything" was therefore a rational response to both cost and organisational mess.
- Today the style matters mainly as history, and as a source of parts for integration work.

### Why "service" means so many things
- The book has three "service" styles: this one, microservices and service-based architecture. An entity service here has almost nothing in common with a microservice.
- **Semantic diffusion** — a term loses precision as people reuse it for different things. Context must supply the meaning.

### The service taxonomy
- The topology is a strict set of layers, each with one technical responsibility, serving two goals: abstraction and reuse. Exact layers and boundaries varied by organisation and tool.

| Layer | Granularity and purpose | Defined or owned by |
|---|---|---|
| **Business services** | Coarse entry points to business processes; signatures only, no code | Business users or analysts |
| **Enterprise services** | Fine-grained shared building blocks for behaviour or entities | Shared development teams |
| **Application services** | One-off needs, such as geolocation for one application | One application team |
| **Infrastructure services** | Monitoring, logging, authentication, authorisation | Shared infrastructure team, close to operations |

- Between business and enterprise services sits the **enterprise service bus (ESB)**, containing an orchestration engine and an integration hub.
- *Business services* pass the test "Are we in the business of...?" Book example: `ExecuteTrade` and `PlaceOrder` pass. `CreateCustomer` does not; it is just something needed to execute a trade.
- *Enterprise services* cover actions (`CreateCustomer`, `CalculateQuote`) and entities (`Customer`, `Order`, `Lineitem`).

![Business services call an orchestration engine, which calls shared enterprise services, application services and infrastructure services.](./images/soa.png)

### The promise of reusable building blocks
- In theory, correctly sized enterprise services accumulate until new workflows can be assembled from them. That perfect size is elusive, probably impossible, because too many forces compete.
- Software parts also differ from construction materials: markets, technology and engineering practices change them long before decades pass.
- Applied example (not from the books): a "universal" notification service begins with `send(to, text)` and gradually collects flags for each caller. Reuse remains on paper, while every release needs everyone's approval.

### The orchestration engine at the centre
- **Orchestration engine** — connects business services to enterprise services, sets transaction boundaries, coordinates transactions and transforms messages.
- As an **integration hub**, it also links custom code with packaged and legacy software.
- *Every* request goes through it, including internal ones.
- Book example: requesting an insurance quote.
    1. `CreateQuote` calls the bus, which holds the workflow.
    2. The bus calls `CreateCustomer` and `CalculateQuote`.
    3. Their work returns through the bus to `AddDriver`, `AddVehicle` and `CheckDMV`.
    4. Another trip through the bus reaches `WriteAudit`.
- **Conway's Law** predicted the social result: the integration team that owned the engine gained political power and became a bureaucratic bottleneck.
- Applied example (not from the books): one platform team that must approve every API gateway route recreates the same queue.

### Reuse is implemented through coupling
- The heart of the chapter: what is shared by many can be changed only with many.
- Book example: six insurance divisions (auto and homeowners, life, commercial, disability, casualty, travel) each have a notion of `Customer`.
    - SOA strategy extracts one **canonical** `Customer` service, and the reuse goal is met.
    - Each change to it now ripples to every division, requiring coordinated deployment and holistic testing.
    - It must hold the union of all details. Auto needs a driver's licence, so the disability team carries that complexity as well.
- Domain-driven design's distrust of broad reuse grew partly from such experiences.
- Applied example (not from the books): in a TypeScript monorepo, one `Customer` type gathers thirty optional fields. Separate `BillingCustomer` and `SupportContact` types duplicate a few lines, but each can change safely.
- *Note:* the lesson is not "never reuse". Stable, slow-moving capabilities such as logging or authentication reuse well; volatile domain concepts do not.

### Domains ground to dust
- **Technical partitioning** taken to its limit scatters every business concept over many layers.
- Book example: "add an address line to `CatalogCheckout`" may involve dozens of services in several tiers, plus the database schema. A lucky change stays in one layer; an unlucky one hits four or five.
- If an enterprise service has the wrong transactional granularity, developers must redesign it or write a near-duplicate, which defeats the purpose of reuse.

### Data and declarative transactions
- One relational database, or a few, was normal for distributed systems at the time.
- Architects treated data as a foreign country: an integration point rather than part of the problem domain.
- **Declarative transactions** — transactional scope configured in XML around entities (`EntityBeans`) and workflows, independent of the code. The application server then managed the database transactions.
- They largely failed for two reasons:
    1. developers could not know the runtime behaviour, so they built near-identical entities differing only in scope;
    2. vendors could never cover every failure mode, leaving inconsistent data for people to repair. Transactions are too complex to abstract away without leaks.

### Cloud use and the modern ESB
- The original style did not consider the cloud, which came later.
- Its parts now serve well for connecting cloud and on-premises systems that must share workflows.
- An ESB combines two useful things: a hub for transforming protocols and contracts, and an engine for building workflows. If you truly need both, use one, but do not build the whole architecture around it.
- Layers of indirection let an enterprise service hide packaged software, a mainframe or custom code behind an API.
- *Note:* the text says SOA predates the cloud by several decades. By the chapter's own late-1990s dating, the gap to mainstream public cloud was closer to one decade.

### Risks, then and now
- Then: huge cost, multiyear schedules, decisions made high in the hierarchy, and systems that were painful to maintain. Few were declared failures; most were recast as integration architectures with better boundaries.
- Now: **Accidental SOA**, the antipattern in which an ESB brought in for integration slowly absorbs the whole architecture.
- The defence is to limit what orchestration may encapsulate and to watch transactional boundaries closely.
- Applied example (not from the books): a low-code workflow tool starts by copying leads into a CRM. A year later it contains untested pricing rules.

### Governance: from meetings to fitness functions
- Testing was mostly formal QA, and mocks for the bus were cumbersome. Governance meant frameworks, meetings and manual code reviews.
- A modern hybrid can use **fitness functions** to stop data or bounded contexts leaking across integration points.
- Book example: an ESB connects an ERP package, an online sales tool and Accounting microservices.
    - Rule: read from ERP and Sales; write only to Accounting.
    - First, verify that all communication is logged consistently.
    - Then scan the past 24 hours of ERP and Sales logs and report any update whose target is not Accounting.
- *Note:* this detects a violation after the event. Read-only credentials would prevent it.

### Team topologies: a communication antipattern
- Team structure was not discussed as an architectural topic at the time.
- The taxonomy separated people as strictly as code. Business-service and enterprise-service builders rarely talked, communicating instead through contracts, interfaces and ticketing tools.
- The authors present this as an experience that helped inspire team topology thinking.

### Ratings
| Characteristic | Stars out of 5 | Why |
|---|---|---|
| Overall cost | $$$$ | Expensive tools and long projects |
| Partitioning type | Technical | Perhaps the most extreme general-purpose example |
| Number of quanta | 1 to many (figure); one (text) | Shared database and orchestrator couple everything |
| Simplicity | 1 | Many layers and distributed transactions |
| Modularity | 4 | Many separate parts, though a normal change cuts across them |
| Maintainability | 1 | Small changes ripple widely |
| Testability | 1 | Neither supported nor a goal at the time |
| Deployability | 1 | Coordinated releases |
| Evolvability | 1 | Shared definitions resist change |
| Responsiveness | 2 | One request makes many hops |
| Scalability | 4 | Vendors invested heavily, for example in session replication |
| Elasticity | 3 | Supported, but with difficulty |
| Fault tolerance | 3 | Not explained in the text; the central engine is a clear limit |

- The authors' verdict is that the style combines the disadvantages of monolithic and distributed architectures.
- Two reasons are given for one quantum: few databases, and, more importantly, an orchestrator whose characteristics bind every part.
- *Note:* the figure's "1 to many" contradicts the clear statement of a single quantum. I trust the text, because its reasoning is explicit.

### When to use it, when to avoid it
- As an overall style for a new system: avoid it. More agile, domain-based distributed styles have replaced it.
- As a limited integration pattern: reasonable where legacy, packaged and modern systems must exchange data, aggregate results and take part in workflows.
- It deserves some fairness: before open source operating systems were widely accepted, alternatives like microservices were unaffordable, and it taught the limits of technical partitioning and distributed transactions.

### In my own words
- SOA optimised for the cost of writing software twice and ignored the cost of changing it together.
- Every act of reuse signs a coupling contract; the question is whether the shared thing is stable enough.
- A central engine concentrates logic, risk and politics.
- Keep the integration tools, but fence them in.

### Recall questions
- What was the main driving force behind SOA, and which conditions made it seem reasonable?
- Name the four service types and the granularity of each.
- Is the style technically or domain partitioned, and what does that do to an ordinary business change?
- How did it attempt domain reuse (enterprise services) and operational reuse (infrastructure services)?
- Which factors caused its decline, and what is its main use in modern systems?

### Try this / Connect it
- Choose a shared model or package and list its consumers and the fields each really uses. Split it if the overlap is small.
- Write down what your gateway, bus or workflow tool is *not* allowed to contain, and add an automated check.
- Compare with "Microservices Architecture", which prefers duplication to coupling, and with "Event-Driven Architecture Style" on mediated workflows.

### Open questions
- Are today's internal developer platforms repeating SOA's central bottleneck, or avoiding it by offering self-service?

## Microservices Architecture

> How far can decoupling be taken, and what does it cost? This chapter presents the most extreme domain-partitioned style in the catalogue, where independence is bought with duplication, network traffic and operational effort.

### A style that was named early
*Source: Fundamentals*

- Most styles get a name after people notice a recurring structure. Microservices was named near the start of its use, and a 2014 blog post by Martin Fowler and James Lewis defined and popularised it.
- Its main intellectual source is **domain-driven design (DDD)**, above all the bounded context.

### Bounded context: the driving idea
*Source: Fundamentals*

- **Bounded context** — everything a function or subdomain needs (code, schemas, database) lives together and may be coupled inside, but is never coupled to the internals of another context.
- Microservices makes that logical idea physical: a service plus its data. Hence the nickname **"share nothing"** architecture.
- Book example: a monolithic `CatalogCheckout` domain would share classes for items, customers and payment. With bounded contexts, each defines only the version it needs, even of something as common as `Address`.
- The reasoning is a direct use of the first law: reuse is helpful, but it is achieved through coupling (inheritance or composition). If decoupling is the main goal, prefer duplication.
- Applied example (not from the books): a billing service and a shipping service both have an `Address` type. Billing cares about tax region, shipping about delivery instructions. One shared class would make each change a negotiation.

### Topology
*Source: Fundamentals*

- Each service runs in its own process (virtual machine or container) and carries its own dependencies, including its database.
- Services are single-purpose and much smaller than those in service-based, event-driven or orchestration-driven architectures.
- Separate processes solve two problems of shared application servers: a resource that eventually runs out, and poor isolation between applications.
- This became practical only with free operating systems, automated provisioning, cloud and containers.
- The price is performance: network calls are far slower than method calls, and every endpoint checks security.

### Granularity: the hardest decision
*Source: Fundamentals*

- Taking "micro" literally produces services that must constantly talk to each other, a **Big Ball of Distributed Mud**.
- Martin Fowler's reminder: "The term microservice is a label, not a description." The name was chosen as a contrast to the large services of SOA.
- Three guides to a boundary:
    - **Purpose** — one cohesive, significant behaviour.
    - **Transactions** — entities that must change together probably belong together.
    - **Choreography** — if separate services need heavy communication to be useful, merge them.
- Boundaries need not be equal in size, since some business processes are naturally more coupled.
- Expect to iterate. The first division is rarely right.
- *Note:* the chapter says "micro" describes what a service does and not its size, but also calls services "extremely small" and fine-grained. Judge cohesion and communication, not lines of code.

### Data isolation
*Source: Fundamentals*

- Shared schemas and databases as integration points are ruled out.
- Avoid the **Entity Trap**: a service per database table is not a domain model.
- Without one unified database, each fact needs a strategy. Either name one domain as the source of truth and ask it, or distribute copies through replication or caching.
- The benefit is freedom: each team can choose a suitable database, and change it later without affecting others.

### API layer: route, do not decide
*Source: Fundamentals*

- Most systems place an **API gateway** between consumers and services. It may be a plain reverse proxy or may add security, naming, monitoring and logging.
- It should contain no business logic or orchestration. That would pull domain behaviour out of its bounded context and add a technically partitioned layer to a domain-partitioned style.
- Applied example (not from the books): token validation and rate limits belong in the gateway. "Gold customers skip the credit check" does not.

### Operational reuse: sidecar and service mesh
*Both books*

- Services keep private domain models and pass loose data. Each can then change its internals, even its technology stack, at the cost of copies that fall out of sync and meanings that drift (**semantic drift**).
- In microservices, synchronisation problems and drift are usually the lesser evil. In service-based architecture, coupling is often the better answer.
- **Operational capabilities** are different. Monitoring, logging, authentication and authorisation, and circuit breakers all **benefit** from being the same everywhere.
- Book example: every service team is told to implement the standard monitoring tool. Operations cannot verify that all did, and each upgrade needs organisation-wide coordination.
- **Sidecar** — a companion component attached to every service that carries those capabilities. A shared infrastructure team can upgrade it everywhere without waiting for each service team.
- **Service mesh** — the sidecars linked through a **service plane**, such as Istio, giving one place to observe and control operational behaviour.
- **Service discovery** — locates services automatically and supports elasticity as load changes. It often lives in the mesh or the API layer.
- **Orthogonal coupling** — two parts with independent purposes that must still intersect, such as monitoring and catalogue checkout. **Orthogonal reuse** cuts across the main partitioning, much as the Gang of Four's Decorator adds behaviour to an object, but at architectural scale.

| Advantages | Disadvantages |
|---|---|
| Consistent way to isolate coupling | One sidecar per platform |
| Consistent infrastructure coordination | Sidecar can grow large and complex |
| Ownership by team, centrally or mixed | Implementations drift between teams |

- A **fitness function** should confirm that every service has the sidecar, since the mesh depends on that assumption.
- The mesh lets governance groups support many technology stacks without forbidding variety: build one sidecar per platform, not one integration per service.
- *Note:* *Fundamentals* has the discovery tool starting new instances. In many platforms that is the job of an autoscaler, with discovery only tracking what exists.
- *Note:* a mesh costs latency, resources and expertise. For a handful of services in one language, a small, stable shared library may be enough.
- Applied example (not from the books): a deployment policy rejects any service manifest without the standard telemetry container.

![A gateway routes to services that each own a database and a sidecar. All sidecars connect to one service plane.](./images/microservices.png)

### Frontends
*Source: Fundamentals*

- The original vision placed the user interface inside each bounded context, but web applications make that difficult.
- **Monolithic frontend** — one web, desktop or mobile UI calls the services through the API layer.
- **Micro-frontends** — UI components are divided along the same lines as the backend services, matching their granularity and isolation. The authors recommend Luca Mezzalira's *Building Micro-Frontends*.

### Communication: protocol-aware heterogeneous interoperability
*Source: Fundamentals*

- Architects first choose synchronous communication (the caller waits) or asynchronous (events and messages, as in event-driven architecture).
- The long phrase has three parts:
    - **Protocol-aware** — with no central hub, services must know or discover how to call each other, so teams standardise on REST, queues and so on.
    - **Heterogeneous** — each service may use its own technology stack.
    - **Interoperability** — services collaborate over the network.
- Book example (sidebar on enforced heterogeneity): a chief architect at a mobile personal-information startup required every team to use a different stack. Java and .NET teams cannot share classes by accident.
    - This reverses the usual enterprise rule of one standard stack. The wider lesson is to fit the technology to the narrow problem, since not every service needs an industrial-strength relational database.
- *Note:* clever for a startup with varied skills, but costly for hiring, security patching and moving people between teams. A dependency check in the build prevents shared classes more cheaply.

### Choreography or orchestration
*Source: Fundamentals*

- **Choreography** — services call each other as needed, with no central coordinator. It respects bounded contexts and maximises decoupling, but makes error handling and coordination harder.
    - Book example: `CustomerWishList` lacks some information, so it calls `CustomerDemographics` and returns the combined result.
- **Orchestration** — a dedicated local mediator service coordinates the others. It adds coupling but concentrates it in one place.
    - Book example: `ReportCustomerInformation` exists only to call the services needed for a report.
- **Front Controller** — a choreographed service that becomes a mediator in addition to its domain work.
    - Book example: in a book purchase, `Order Placement` also manages the payment and inventory calls, so it now has two roles.
- Business workflows are often inherently coupled. The task is to choose where that coupling is visible.
- Applied example (not from the books): choreography suits "user registered", with independent welcome, analytics and audit reactions. Orchestration suits a refund with ordered steps and a support desk asking for its status.
- *Note:* the wish-list example is a plain request between two services, though the book says choreography uses the same style as EDA. "No central coordinator" is the reliable part of the definition.

![In choreography each service triggers the next. In orchestration one workflow service calls the others.](./images/coordination.png)

### Transactions: the advice is "don't"
*Source: Fundamentals*

- Atomic updates are easy in one database and hard across several. A distributed transaction breaks decoupling and creates **Connascence of Values**, the worst dynamic form.
- If services need a transaction to work, they were probably split too finely. Merge them first.
- A legitimate exception is two services with very different architecture characteristics that must still coordinate.

### Sagas and compensating transactions
*Source: Fundamentals*

- **Saga pattern** — a mediator calls each participant, records success or failure and coordinates the result.
- **Compensating transaction framework** — when one part fails, the mediator tells those that succeeded to undo their work.
- Book example, registering a new customer:
    1. The mediator updates the credit card wallet, which succeeds.
    2. It then updates the customer profile, which fails.
    3. It asks the wallet to undo its change and reports an error to the user.
- A typical implementation keeps each request pending until overall success. This becomes difficult when new requests depend on pending data, and it adds much network traffic.
- *Software Architecture: The Hard Parts* describes eight saga variants. If cross-service transactions dominate, microservices is probably the wrong style.
- *Note:* a saga does not restore atomicity. Others may see the intermediate state, the undo itself can fail, and some actions (an email sent) can only be followed by a correction.

![A mediator updates the wallet, fails to update the profile, then asks the wallet to undo its change.](./images/saga.png)

**Code sketch** (not from the books, TypeScript): run the steps in order, and undo the completed ones in reverse.

```typescript
export interface Step { name: string; run: () => Promise<void>; undo: () => Promise<void> }

// The mediator runs local transactions in order. On failure it undoes, in reverse,
// only the steps that had already succeeded.
export async function runSaga(steps: Step[]): Promise<{ ok: boolean; log: string[] }> {
  const done: Step[] = [];
  const log: string[] = [];
  for (const step of steps) {
    try {
      await step.run();
      done.push(step);
      log.push(`${step.name}: done`);
    } catch {
      log.push(`${step.name}: failed`);
      for (const s of done.reverse()) {
        await s.undo();                 // real code must also survive a failing undo
        log.push(`${s.name}: undone`);
      }
      return { ok: false, log };
    }
  }
  return { ok: true, log };
}
```

### Data topologies
*Source: Fundamentals*

- The authors call this the only style that *requires* splitting the data.

#### Why a shared monolithic database fails
- **Change control** — with 60 services on one database, renaming a column means coordinating up to 60 changes, tests and releases.
- **Bounded context** — it disappears if everyone shares the same structures. The authors consider this perhaps the biggest issue.
- **Scalability and elasticity** — service instances multiply, but few databases scale with them.
- **Connections** — each instance holds its own, so the supply runs out and requests time out.
- **Availability** — one outage or maintenance window stops everything.
- Domain databases suffer the same problems to a lesser degree.

#### Database-per-Service
- **Database-per-Service** — each service owns its tables in a separate database or schema. Others ask through a contract, so internal changes, even a move from relational to document storage, affect only the owner.
- It improves scalability, elasticity, availability, fault tolerance and connection management.

#### When sharing is acceptable
- Services may share a database if they form a **broader bounded context**. The authors' limit is five or six services.
- Book examples: payment split by type (credit card, gift card, PayPal, rewards points), and shipping split by method.
- The main cost is coordinated schema changes, with possible harm to scalability, elasticity and fault tolerance.
- *Note:* the chapter first says domain databases are not an option, then allows something very close to one. I read the real rule as: share only inside a small, deliberate context with clear ownership.

### Cloud and serverless
*Source: Fundamentals*

- On-demand machines, containers and databases suit the style so well that it is called "cloud-native". It can also run on-premises with platforms such as Kubernetes or Cloud Foundry.
- **Serverless** — functions triggered on request with resources allocated on demand (AWS Lambda, and the Google and Azure equivalents).
- The authors treat serverless as a deployment model of microservices, not a style, since a function is also a single-purpose, separately deployed unit. Containers are an equally valid choice.
- *Note:* this is debatable. A set of functions sharing one database and released together meets the serverless definition but not the bounded-context one.

### Common risks
*Source: Fundamentals*

- **Grains of Sand** — Mark Richards's 2016 name for services that are too fine-grained.
- **Too much interservice communication** — caused by workflows or by needing another service's data. The usual remedy is to combine services.
- **Too much data sharing** — erodes change control, scalability, fault tolerance and agility. Consolidate instead.
- **Code reuse** — a shared custom library (JAR or DLL) spreads part of one context over many, so one change can break others. Versioning helps but adds complication.
- Applied example (not from the books): a "common" package with domain types, helpers and an HTTP client is referenced by nine services. Bumping it means nine pull requests, which makes the services less independent than the diagram claims.

### Governance
*Source: Fundamentals*

- The aim is to prevent structural decay, mainly by controlling coupling.
- **Static coupling** (shared libraries and contracts): examine it through a software bill of materials, deployment scripts and dependency tools. Asynchronous calls remain statically coupled by their contract. There is no universal limit, only "minimise it".
- **Dynamic coupling** (runtime calls) is harder to measure. Two techniques:
    - Consistent logs of every outgoing call, analysed by fitness functions. A shared library can enforce the format.
    - Registry entries: the first instance of a service declares its calls to a configuration server such as Apache ZooKeeper, which then supplies a map of the ecosystem.
- *Note:* recommending a shared logging library soon after warning about shared libraries looks contradictory. The distinction is operational versus domain code, and the chapter could say so here.

### Team topologies
*Source: Fundamentals*

- Cross-functional, domain-aligned teams fit best. Teams divided into UI, backend and database must coordinate on every feature.
- **Stream-aligned teams** — work well if streams match domain boundaries. If a stream crosses many contexts, realign the services or choose another style.
- **Enabling teams** — can add specialised or cross-cutting shared services independently, and help build sidecars.
- **Complicated-subsystem teams** — can concentrate on one demanding service.
- **Platform teams** — own the sidecars, mesh and common tooling, relieving stream teams of operational work.

### Ratings
*Source: Fundamentals*

| Characteristic | Rating | Why |
|---|---|---|
| Overall cost | $$$$$ (of 5) | many deployments, databases and tools (my inference) |
| Partitioning type | domain | service boundaries follow domains |
| Number of quanta | 1 to many | bounded contexts usually give many distinct quanta |
| Simplicity | 1 | distribution, coordination and data splitting (my inference) |
| Modularity | 5 | small services with private data |
| Maintainability | 5 | changes stay inside one context (my inference) |
| Testability | 5 | small test scope per service, with automation |
| Deployability | 5 | independent units and DevOps automation |
| Evolvability | 5 | highly decoupled, incremental change |
| Responsiveness | 2 | network, security and data latency |
| Scalability | 5 | only the busy services need to grow |
| Elasticity | 4 | supported by automation and operational integration |
| Fault tolerance | 5 | independent, single-purpose services |

- The style depends on DevOps. Without automated operations it would not be workable.
- Three causes of poor performance: network calls, a security check at each endpoint, and **data latency** from several database calls for one request.
- Remedies include caching, replication and choreography, which has fewer bottlenecks than orchestration.
- *Note:* five stars for testability applies to a single service. Testing behaviour across services remains hard and depends on contract tests and observability.

### When to use it and when not to
*Source: Fundamentals*

- Good fit: high functional and data modularity.
- Poor fit, collected from across the chapter: frequent cross-service transactions, data that cannot be separated, or technically divided teams. I would add strict latency targets over long call chains.
- Book example: a patient-monitoring system.
    - Six services (heart rate, blood pressure, oxygen level, blood sugar, respiration rate, body temperature) each own a database.
    - Two shared services support them: `Display Vital Signs` receives readings asynchronously, and `Alert Staff` calls a nurse or doctor.
    - Fault tolerance: if one vital-sign service fails, the others continue.
    - Testability: a blood-pressure change needs only a small test scope.
    - Evolvability: another vital sign can be added without changing the rest.
    - An exception to independence: heart-rate analysis might need data from a sleep monitor.
- *Note:* the example passes over `Alert Staff`. Every service depends on it, so its failure silences all alarms. In a safety-critical system it deserves the most redundancy.

### Microservices: the exemplar
*Source: Evolutionary*

- Each service is a **physical bounded context** containing code, database and anything else it needs, such as a search engine or reporting tool. The context is the quantum.
- Architecture stays abstract until it runs, so architects and operations must work together, and architects should state their quantum size explicitly.
- **Quantum size sets the smallest possible incremental change.** Small quanta usually change faster.
- The style's foundation is Continuous Delivery plus physically separated contexts.

#### Layered compared with domain-partitioned
- A layered architecture separates by technical role. Book example: `Checkout` is smeared across interface, business rules and persistence, so a domain change touches every layer. If teams mirror the layers, it also needs coordination between teams.
- The authors give layered architecture **zero evolvability in the domain dimension**, though most projects change along domain lines.
- Microservices reverse the partitioning: each service embeds its own technical architecture. The operational goal is to replace one service without disturbing the rest.
- Neither view is "correct". A purely technical focus makes technical change easier, but ignoring the domain leaves that dimension no better than a **Big Ball of Mud**.
- *Note:* "zero" is rhetorical. A layered application can still ship domain changes. They simply cost more than they should.

#### Seven principles of microservices
The authors take these from a book on building microservices.

1. **Modelled around the business domain** — a context is a workflow such as catalog checkout, not one entity such as customer. The goal is a useful boundary, not the smallest service.
2. **Hide implementation details** — integrate by messages or resources, never by schemas.
3. **Culture of automation** — pipelines, automated tests, automated provisioning.
4. **Highly decentralised** — share nothing. Book example: checkout and shipping both have an `Item`. Sharing one class looks efficient, but each change then travels through both teams. Separate versions evolve freely.
5. **Deployed independently** — a defining benefit of the style.
6. **Isolate failure** — circuit breakers, bulkheads and sensible recovery. Many teams follow the Reactive Manifesto.
7. **Highly observable** — nobody can watch hundreds of services by hand. One that operations cannot monitor might as well not exist.

#### How it scores
- **Incremental change**: easy to build, since a change stays in one context, and easy to deploy, thanks to pipelines and DevOps practice.
- **Guided change**: clear boundaries make both atomic and holistic fitness functions straightforward.
- **Coupling** (argued separately, not on the book's two-item scorecard): a service can replace its database unnoticed if it still delivers the same information. **Consumer-driven contracts** are the fitness function protecting that promise. They fire when a provider's change breaks what a consumer expects.
- *Note:* the score assumes mature automation, sound boundaries and teams able to run many services. Without them the usual outcome is a distributed monolith, which has one quantum and more network.

#### Why it did not happen earlier
- Machines were built by hand with long lead times, and operating systems were licensed and hard to automate. Expensive operations led architects to share resources and split by technical layer, as in service-oriented architecture built on an enterprise service bus.
- Machine definitions in version control, parallel test environments and open source then removed those constraints, and more domain-centred styles followed.

### Further reading the authors suggest
*Source: Fundamentals*

- Sam Newman, *Building Microservices*; Luca Mezzalira, *Building Micro-Frontends*; Mark Richards, *Microservices vs. Service-Oriented Architecture* and *Microservices AntiPatterns and Pitfalls*.

### In my own words
- A microservice is a bounded context you can deploy, and its private data is what makes it real.
- The style duplicates domain code and centralises operational code.
- Chatty services and distributed transactions are usually symptoms of wrong boundaries.
- You gain independent change and scaling, and you pay in latency, money and complexity.
- Separately deployed services can still form one quantum if they share data or wait on each other.

### Recall questions
- What does a bounded context contain, and why do both service boundaries and data isolation depend on it?
- Explain each part of "protocol-aware heterogeneous interoperability".
- When would you choose choreography, and when orchestration? Give an example of each.
- Why is database-per-service the default, and under what conditions may services share a database?
- Name two major risks, three causes of slow performance, and a topology in which many microservices form a single quantum.

### Try this / Connect it
- Take one user request and count the network hops, security checks and database calls it triggers.
- List the shared packages in a multi-service codebase. Label each as operational or domain, and plan to remove one domain package.
- Find two services that are usually released together, and write a short case for merging them.
- Generate a call map from logs or traces, and compare it with the official diagram.

### Open questions
- How many services can one team own before the operational cost outweighs the independence?
- The limit of five or six services per database is given without evidence. Is schema ownership a better test than a count?

## Choosing the Appropriate Architecture Style

> Given a catalogue of styles, how does an architect pick one for a real system? The chapter turns "it depends" into a list of what it depends on, then works through one monolithic and one distributed case.

### Why preferences shift: seven drivers
*Source: Fundamentals*

- **Observations from the past** — new styles repair the pain of old ones. Heavy reuse, for example, proved costly enough to be rethought.
- **Changes in the ecosystem** — Kubernetes went from unknown to everyday, and may itself be replaced.
- **New capabilities** — some, like Docker containers, change the paradigm. Even a small feature matters if it matches your goal.
- **Acceleration** — change keeps speeding up; generative AI is the current example.
- **Domain changes** — businesses evolve or merge.
- **Technology changes** — adopted mainly when they help the bottom line.
- **External factors** — a licence price rise can force a migration from a tool everybody likes.
- Know the current fashion so that you can choose when to be an exception.

### What to know before choosing
*Source: Fundamentals*

- An architect designs two things: the **domain**, and the **structural elements** (characteristics) that make it succeed.
- **The domain** — a good general grasp is enough; business analysts can fill gaps.
- **Characteristics that affect structure** — any generic style can implement almost any domain, so styles differ mainly in the characteristics they support. That is why the star ratings score characteristics. Domains with special operational needs, such as a highly scalable auction, are the exception.
- **Data architecture** — work with data specialists, especially when an existing design must be accommodated.
- **Cloud deployment** — ask how much data is stored and moved, since transfer can be costly. Elasticity that took rare skills a decade ago is now mostly configuration.
- **Organisational factors** — vendor cost can rule out the ideal design; expected mergers favour open, integration-friendly ones.
- **Process, teams and operations** — microservices struggle where Agile engineering practices are immature.
- **Domain/architecture isomorphism** — see the next section.

### Domain/architecture isomorphism
*Source: Fundamentals*

- **Isomorphism** — here, the generic shape formed by components and their dependencies (from Greek for "equal" and "form"). A layered system is stacked bands, a modular monolith a grid of domains, a distributed system separate boxes joined by lines.
- Good matches: heavy customisation with **microkernel** plug-ins; genome analysis, with its many discrete operations, with **space-based** processors.
- Poor matches: high scalability with a large coupled monolith; **semantically coupled** problems with microservices.
    - Book example: insurance forms where each page depends on earlier ones. Service-based architecture, deliberately more coupled, fits better.
- Applied example (not from the books): a test runner with reporters and environment adapters has a microkernel shape. A checkout wizard that revalidates every earlier step should not be six services.
- *Note:* the monolith argument mixes code coupling with runtime scaling. Coupled code can still run as many stateless copies; the usual limits are the shared database and having to scale everything together.

### Three determinations that shape the design
*Source: Fundamentals*

1. **Monolith or distributed?** One set of characteristics suggests a monolith, though other factors may override this; differing sets imply distribution. The **architecture quantum** helps decide.
2. **Where should data live?** Monoliths usually assume one or a few relational databases. Distributed systems must assign persistence to services and plan how data flows through workflows. Iterate on structure and behaviour together.
3. **Synchronous or asynchronous?**
    - Synchronous is simpler to design, build and debug, but can cost scalability and reliability.
    - Asynchronous helps performance and scale, but brings synchronisation problems, deadlocks, race conditions and harder debugging.
    - **Default to synchronous; go asynchronous only when necessary.**
- Applied example (not from the books): keep "get customer" as a plain HTTP call, but queue "generate monthly statement", which is slow, retryable and not awaited.

### The outputs of the process
*Source: Fundamentals*

- A **topology** (style plus any hybrids), **ADRs** for the parts demanding most effort, and **fitness functions** guarding key principles and characteristics.

### How evolvable each style is
*Both books*

- *Evolutionary* judges a style by how well it supports incremental change, guided change and appropriate coupling. *Fundamentals* rates evolvability in stars. Side by side:

| Style | Stars | Quanta | What limits or helps change |
|---|---|---|---|
| Layered | 1 | 1 | Technical changes are contained; domain changes cross every layer and team |
| Modular monolith | 2 | 1 | Can respect bounded contexts and, if deliberately designed, approach others for incremental change; deploys as one unit |
| Pipeline | 3 | 1 | Filters can be added or swapped (not assessed in *Evolutionary*) |
| Microkernel | 3 | 1 | Variation lives in plug-ins; one deployment and one database |
| Service-based | 4 | 1 or more | The realistic migration target. Domains change or split independently and keep transactions together, but share a database |
| Event-driven, broker | 5 | 1 or more | New processors attach to existing events; shared data stores merge quanta. Often chosen for scalability, so leaving it changes priorities as well as structure |
| Event-driven, mediated | 5 | 1 | The orchestrator and database hold it together |
| Space-based | 3 | 1 or more | Abstraction contracts help; coordinated changes remain (not assessed in *Evolutionary*) |
| Orchestrated SOA | 1 | 1, or 1 or more | Canonical shared services spread coupling everywhere |
| Microservices | 5 | up to 1 per service | Best on incremental and guided change, unless a database or interface is shared. Hard to reach from coupled code, and costly if too small |
| Domain-specific | not rated | not counted | One quality overrides the ability to change |
| Big Ball of Mud | not rated | not counted | Possibly not worth evolving; rewriting may cost less |
| Packaged software | not rated | not counted | Weak on incremental change, coupling and fitness functions |

- *Note:* *Fundamentals* gives event-driven architecture one score, so its five stars appear in both rows. *Evolutionary*'s quantum analysis suggests the mediated form deserves less.
- *Note:* the number of quanta is not a score to maximise. One set of characteristics suits a single quantum.
- *Note:* the comments condense both books. Only microservices is formally scored on *Evolutionary*'s own criteria.

### Monolith case: Silicon Sandwiches
*Source: Fundamentals*

- One quantum was enough, and with a simple application and modest budget a monolith is attractive. The book compares two designs.

#### Option A: modular monolith
- One deployment, one relational database and one mobile-friendly web UI keep cost down. Each domain is a component.
- If time allows, split the tables along domain lines to ease a later move to distribution.
- The style has no built-in customisation, so an **Override** component holds local variations. Every customisable component must consult it, a rule well suited to a fitness function.

#### Option B: microkernel
- The core holds the domain components and one database. Customisations are independent plug-ins: a common set with its database, and local ones each owning their data.
- **Backends for Frontends (BFF)** — thin adapters in the API layer that reshape generic output for one kind of client. The iOS adapter tunes format, pagination and latency. New devices need only a new adapter.
- Synchronous calls suit both options: there are no extreme performance or elasticity needs and no long operations.
- *Note:* the book names no winner. I read A as simpler while variations are few, with B paying off as they multiply.

### Distributed case: Going, Going, Gone
*Source: Fundamentals*

- Parts of this online auction need different characteristics: auctioneer and bidder differ in availability and scalability.
- Event-driven architecture and **microservices** match most demands. Microservices wins by better supporting variation between parts; event-driven systems tend to divide by orchestrated versus choreographed communication.
- Its weak point is performance, often hurt by excess orchestration or data separation. Design around the known weakness.
- Three interfaces are listed: **Bidder** (many), **Auctioneer** (one per auction) and **Streamer** (read-only, so easier to optimise).

| Service | Role |
|---|---|
| Bid Capture | Forwards online bids asynchronously; stores nothing |
| Auctioneer Capture | Records the auctioneer's bids; separate because its characteristics differ |
| Bid Tracker | Merges both sources, ordered in near real time |
| Bid Streamer | Fast read-only stream of bids to participants |
| Auction Session | Runs an auction's workflow |
| Payment | Third-party provider, used after an auction completes |
| Video Capture / Video Streamer | Takes in live video / sends it to bidders |

- **Why queues:** they buffer the different message rates reaching Bid Tracker, and protect Payment, which might handle one payment every 500 ms while many auctions close at once.
- Applied example (not from the books): at 500 ms each, 200 simultaneous closings take 100 seconds. A queue copes; a 30-second HTTP timeout does not.
- The design resolves to **five quanta**: Payment, Auctioneer, Bidder, Bidder Streams and Bid Tracker. Quantum analysis during component design made the boundaries easier to find.
- The authors claim only the "least worst set of trade-offs", not a correct answer.
- *Note:* details do not line up perfectly. Streamer is listed as an interface but described as a service, and the text has Payment follow Auction Session while the diagram feeds it from Bid Tracker.

### In my own words
- Choose from what the system must be good at, then check that problem and style share a shape.
- Differing needs between parts are the best argument for distribution.
- Data ownership comes before communication style, because it decides who must talk to whom.
- Domain-separated data inside a monolith keeps a later split affordable.

### Recall questions
- How can an existing data architecture constrain the choice of style?
- List the steps for deciding style, data placement and communication.
- What finding most strongly points to a distributed architecture?
- Which two analyses feed the choice? (Domain and characteristics.)

### Try this / Connect it
- For a system you know, write one line per decision factor, name the style they suggest, and compare it with what was built.
- List the asynchronous calls in one service with the pressure that justifies each. Question those with none.
- Revisit "Scope, Quanta and Contracts" for the quantum.

## Architectural Patterns

> If a style is the overall shape of a system, what are the smaller reusable solutions inside it? A few patterns for reuse, communication and infrastructure show how to separate a pattern from its implementation and weigh its trade-offs.

### Styles, patterns, best practices and tools
*Source: Fundamentals*

- **Architecture style** — a named topology: physical structure, deployment, communication and data.
- **Architecture pattern** — a solution to a problem in context, an idea inspired by the book *Design Patterns*. It can be used inside many styles.
- **"Best practice"** — a label the authors distrust, because it lets architects stop thinking.
- **Implementation** — a tool or framework embodying one or more patterns, with varying fidelity. **Identify the pattern first, then the implementation.**
- Applied example (not from the books): "we need Kafka" names a tool. "Several consumers must replay events" names a problem, for which Kafka is one candidate.

### Hexagonal architecture (Ports and Adapters)
*Source: Fundamentals*

- Domain logic sits in the centre; **ports** and **adapters** connect it to the UI, notifications, administration and persistence.
- Its creator, Alistair Cockburn, soon preferred "Ports and Adapters", but "Hexagonal" had stuck. Only four of the six sides are used.
- **The authors' objection is data fidelity.** The database is treated as one more replaceable adapter, leaving the schema outside business logic. They credit Eric Evans's *Domain-Driven Design* with seeing that schemas must evolve with the domain.
- Taken literally, this conflicts with microservices, where data belongs in the bounded context. The name is fine as shorthand for separating domain and operational concerns if the context is clear, but they consider a service mesh the better mechanism today.
- *Note:* I only half agree. A mesh handles operational concerns outside the process. Ports also organise code inside it and allow domain tests without a database.
- Applied example (not from the books): an order service defines an `OrderStore` port with SQL and in-memory adapters. It still owns its schema and migrations, so tests gain isolation without divorcing data from domain.

![HTTP and test adapters drive the domain logic, which uses SQL, in-memory and email adapters through its ports.](./images/hexagonal.png)

**Code sketch** (not from the books, TypeScript): one port with a test adapter.

```typescript
export interface Order { id: string; cents: number }
export interface OrderStore { save(order: Order): Promise<void> }     // the port

// Domain logic: it knows the port and nothing about SQL or HTTP.
export async function placeOrder(store: OrderStore, order: Order): Promise<void> {
  if (order.cents <= 0) throw new Error("An order needs a positive amount");
  await store.save(order);
}

// One adapter for tests. Production uses another that writes to the database.
export class InMemoryOrderStore implements OrderStore {
  saved: Order[] = [];
  async save(order: Order) { this.saved.push(order); }
}
```

### Sidecar and service mesh as patterns
- Both are described in "Microservices Architecture". What makes them patterns is that they apply beyond that style.
- Hexagonal architecture is general purpose, while a mesh suits distributed systems. The shared pattern is **separation** of domain from operational concerns.

### Orchestration versus choreography
*Source: Fundamentals*

- **Orchestration** — a coordinator service directs the workflow. **Mediation** in event-driven architecture is the same pattern.
- **Choreography** — services react to one another with no coordinator.

| Concern | Orchestration | Choreography |
|---|---|---|
| Workflow | Centralised, helps with complexity | No owner |
| Error handling | One state owner | Services need more workflow knowledge |
| Recoverability | Coordinator can retry | No natural place for retries |
| State | Queryable in one place | No central holder |
| Responsiveness | Possible bottleneck | More parallelism |
| Fault tolerance | Possible single point of failure; redundancy adds complexity | Multiple instances, no shared coordinator |
| Scalability | Limited by coordination points | More independent |
| Coupling | Tighter | Looser |

- Any distributed architecture can use either, which makes them patterns and not styles. Repeat the analysis for each workflow.
- Applied example (not from the books): a refund touching payment, stock and loyalty points, with a rule for each failure, deserves an orchestrator. "User signed up, send a welcome email" does not.

### CQRS
*Source: Fundamentals*

- **Command Query Responsibility Segregation** — writes go to one datastore (sometimes a durable queue), which synchronises, usually asynchronously, to another that serves reads. The common client/server arrangement uses one database for both.
- Use it when read and write volumes differ sharply, when reads need isolating for security, or when each side needs its own characteristics or data model. It occasionally appears in monoliths.
- Applied example (not from the books): an API stores test results in normalised tables and feeds a denormalised store for a much-viewed dashboard.
- *Note:* the book lists no disadvantages, odd given its first law. Expect stale reads, a synchronisation path to monitor, and more code.

![A single model serves reads and writes. With CQRS, commands update a write store that feeds a separate read store.](./images/cqrs.png)

### Infrastructure patterns: who owns the broker?
*Source: Fundamentals*

- Coupling also runs through infrastructure. The sender typically owns the topic or queue, so consumers must know its address: Payment must know where Order Placement publishes.
- **Single broker** — the whole order workflow subscribes in one place, with central logging, monitoring and governance. If it fails everything stops, and growing volume can swamp it.
- **Domain-Broker** (the text also says Broker-Domain) — each group of related services shares a broker. In the example, placement and payment share one, warehouse and inventory another, fulfilment and shipping a third, and notification has its own.

| Pattern | Advantages | Disadvantages |
|---|---|---|
| Single broker | Centralised discovery; least infrastructure | Fault tolerance; throughput limits |
| Domain broker | Isolation; matches domain boundaries; scalable | Harder topic discovery; costlier; more parts |

- Neither is a best practice: balance discovery against isolation.
- Applied example (not from the books): start with one broker and prefix topics by domain (`orders.*`, `warehouse.*`), so the names already mark where to split.
- *Note:* a clustered single broker survives losing a node, but remains one blast radius for misconfiguration and overload.

### In my own words
- Name the problem and pattern before the product.
- Duplicate domain code across services, but share operational machinery.
- Central or spread-out coordination is a choice of which failures you prefer.
- Shared infrastructure is coupling, even when services look independent.

### Recall questions
- Which two patterns separate operational from domain concerns, and where does each fit?
- What does an orchestrated workflow have that a choreographed one lacks?
- What do you gain and lose with a single broker?
- Which two data operations does CQRS split?

### Try this / Connect it
- List the patterns one tool in your stack implements, and which you actually need.
- Fill in the orchestration/choreography table for one real workflow.
- Check whether logging, authentication and retries differ between services. If so, you have found an orthogonal concern.
- Connect with "Event-Driven Architecture Style" and "Microservices Architecture".

# Data

The dimension that most often blocks a change the code would allow.

## Evolutionary Data

> Can the database evolve as safely as the code? Data is the dimension outside technical architecture that most often blocks change, so this chapter extends incremental change, coupling and fitness functions to schemas, transactions and data ownership.

### Data: topology
*Source: Fundamentals*

- Three basic layouts: **one monolithic database**, **domain databases** and a **database per service**.

| Topology | Strengths | Weaknesses |
|---|---|---|
| Monolithic | Consistency, transactions | Scalability, fault tolerance |
| Distributed | Scalability, change control | Integrity, consistency, performance |

- Microservices usually need a database per service to protect their bounded contexts. Service-based architecture is more flexible.

![Three layouts: one database for all services, a database per domain, and a database per service.](./images/data-topologies.png)

### Data: match strengths, structure and traffic
*Source: Fundamentals*

- **Characteristics** — pair a style's four- and five-star qualities with a database type that shares them. Key-value and columnar databases scale well, which suits microservices, event-driven and space-based architectures.
- **Structure** — relational data belongs in a relational database, JSON payloads in a document database and simple pairs in a key-value store. The authors favour **polyglot databases** where feasible.
- **Read/write priority**:
    - mostly writes: columnar;
    - mostly reads: key-value, document or graph;
    - balanced: relational or NewSQL.
- *Note:* "whenever feasible" hides a real cost. Each database type adds backups, upgrades, monitoring and skills. For a small team, one relational database with JSON columns is often the better trade-off.
- *Note:* the list of six database types names "NoSQL" beside several NoSQL types. It probably means NewSQL, which appears shortly afterwards.

### Why data is the awkward dimension
*Source: Evolutionary*

- Three difficulties come together:
    - Shared data creates coupling that is often worse than coupling between components.
    - Data teams have less experience with practices such as unit testing and refactoring, although this is improving.
    - Databases become integration points, so people fear the side effects of any change.
- Distributed styles such as microservices made partitioning, dependencies and transactions an **architect's** concern as well.
- The chapter covers only what affects architecture. *Refactoring Databases*, by Scott Ambler and co-author Pramod Sadalage, has the full treatment.

### Schemas are abstractions too
*Source: Evolutionary*

- **Evolutionary database design** — building and changing the database structure as requirements change.
- A schema models the real world, as a class hierarchy does. When the world moves and the schema does not, the model becomes false.
- Schema changes should be handled like source code, in three ways:
    - **Tested** — with an object-relational mapper, add a fitness function that checks the mappings against the schema.
    - **Versioned** — kept beside the code that uses it, since neither works without the other.
    - **Incremental** — accumulated through automated migrations, never manual updates.

### Database migrations
*Source: Evolutionary*

- **Migration (delta) script** — a small schema change applied automatically by a tool in the pipeline. Tools range from command-line utilities to near-IDEs.
- Book example: the first migration creates a customer table with names; a second adds date of birth. The first is left alone.
- Migrations that have run are **immutable**, like entries in double-entry bookkeeping. You correct a mistake with a new entry.
- Book example, Danielle's 24th migration:
    1. She adds a date-of-birth column, then finds it is not needed.
    2. Deleting the migration would break any later code that expects the column when the project returns to an intermediate version.
    3. Environments that already ran it would no longer match the scripts.
    4. So she writes a **new migration** that drops the column.
- Applied example (not from the books): a build check can compare checksums of migrations already on the main branch and fail if one was edited.

### Why most teams gave up on undo
*Source: Evolutionary*

- **Undo migration** — a paired script that reverses a change, for example to go from version 101 back to 95.
- Three reasons against it:
    - You can build forward from 1 to 95 instead.
    - Two directions must be correct, which may double the testing.
    - Some changes resist it. To undo a dropped table you would have to keep its data, perhaps under a `DROPPED_` name, and that copy soon becomes irrelevant.
- *Note:* building forward gives a clean database for development. It does not help a production database holding live data. There, the realistic answers are a corrective migration and changes that stay compatible with the previous version of the code.

### Shared Database Integration
*Source: Evolutionary*

- **Shared Database Integration** — several applications exchange data by using the same relational database. Projects often fall into it because governance already standardises on one database.
- The result is that the schema **fossilises**: a change for one application may break the others, so no one changes it.
- *Evolvability:* poor, since every consumer is coupled to the internal structure.

### The Expand/Contract pattern
*Source: Evolutionary*

- **Expand/Contract** — a refactoring with a transition phase in which old and new structures both exist, giving other systems days or even months to adapt.
- It is a subset of **Parallel Change**, the general pattern for making backward-incompatible interface changes safely.
- Applied example (not from the books): rename an API field by returning both names, logging clients that still send the old one, and removing it when the log is quiet.
- Book example: marketing at PenultimateWidgets needs `name` split into `firstname` and `lastname`. The table passes from *start* (one column), through *expand* (all three), to *contract* (the two new ones).

| Situation | What to do |
|---|---|
| No integrations, no legacy data | Add the new columns, drop the old one |
| Legacy data, no integrations | Also run extraction functions to fill the new columns before the drop |
| Legacy data **and** integrations | Also keep all columns synchronised by a trigger until everyone has moved, then drop |

- The third is the hardest and the most common. The trigger splits `name` when old systems write it, and joins the parts when the new system writes them.
- Two refinements for the contract phase:
    - If dropping is slow on a large table, mark the column **unused**, where the database supports it.
    - If someone still needs to read the old form, provide a **computed column** built from the new ones.
- *Note:* the printed trigger has a flaw, which I confirmed by running the same logic on PostgreSQL. When a new system updates only `firstname`, the row's existing `name` is still present, so the second branch re-derives the parts from the old value and overwrites the update. A real version should check **which** column changed.

![The table starts with one name column, expands to hold both forms while old and new applications run, then contracts to the new form.](./images/expand-contract.png)

**Code sketch** (not from the books, PostgreSQL): splitting a name column while old and new applications keep working. This version checks **which** column changed, which fixes the flaw in the printed trigger.

```sql
-- Step 1, expand: add the new columns and copy the existing data.
ALTER TABLE customer ADD COLUMN first_name text;
ALTER TABLE customer ADD COLUMN last_name  text;

UPDATE customer
SET first_name = split_part(name, ' ', 1),
    last_name  = substr(name, length(split_part(name, ' ', 1)) + 2);
```

```sql
-- Step 2, transition: old and new applications both keep working.
CREATE FUNCTION sync_customer_name() RETURNS trigger AS $$
BEGIN
  IF (TG_OP = 'INSERT' AND NEW.name IS NOT NULL)
     OR (TG_OP = 'UPDATE' AND NEW.name IS DISTINCT FROM OLD.name) THEN
    -- An old application wrote the single column.
    NEW.first_name := split_part(NEW.name, ' ', 1);
    NEW.last_name  := substr(NEW.name, length(NEW.first_name) + 2);
  ELSE
    -- A new application wrote the split columns.
    NEW.name := concat_ws(' ', NEW.first_name, NEW.last_name);
  END IF;
  RETURN NEW;
END $$ LANGUAGE plpgsql;

CREATE TRIGGER sync_customer_name BEFORE INSERT OR UPDATE ON customer
FOR EACH ROW EXECUTE FUNCTION sync_customer_name();
```

```sql
-- Step 3, contract: run this only when nobody uses the old column any more.
DROP TRIGGER sync_customer_name ON customer;
DROP FUNCTION sync_customer_name();
ALTER TABLE customer DROP COLUMN name;
```

### Inappropriate data entanglement
*Source: Evolutionary*

- Data teams often lack tools developers take for granted: refactoring support, unit tests, tests outside the container, dependency tracking, linting, mocking and stubbing.
- Refactoring also needs application, ETL and reporting developers, plus product priorities. The coordination is costly, so the work is postponed and poor structures stay.
- The sidebar on **vendors** gives an economic explanation:
    - Better third-party tools exist but sell badly.
    - A data specialist's career depends partly on a vendor's certification, so loyalty goes to the vendor more than to the employer.
    - Tools from elsewhere are ignored, innovation slows, and the gap with developers widens.
    - Open source and NoSQL databases have begun to loosen this hold.
- *Note:* this is opinion, offered without evidence. Data teams are also blamed when data is lost, which explains much of the caution.

### Transactions as hidden coupling
*Source: Evolutionary*

- **Transactional coupling** — parts that must commit together are bound together. Ordinary tools show coupling between classes well, but not the extent of a transaction.
- Transactions persist for three reasons:
    - Business analysts like an operation that briefly stops the world.
    - Transaction boundaries often reveal how business concepts are **really** joined.
    - The data team may own them, making it hard to align them with the technical structure.
- The authors compare transactions to a **strong nuclear force** holding **architecture quanta** together. A quantum is the smallest deployable unit, including the databases it depends on.
- The consequences:
    - Keep transactional contexts as few and small as possible.
    - Include them in any change, alongside classes, packages, libraries, frameworks and schemas.
    - Do not make services smaller than the business allows. The necessary transactions often set the **minimum size**.
- *Evolvability:* microservices suit heavily transactional systems poorly, because the desired quantum is so small.
- An architecture that conflicts with its problem creates **metawork**. Old schemas, stitched together over decades, are especially hard to split.
- When migrating a monolith, begin with a few larger services. In a new system, restrict service and data contexts, but do not take "micro" literally: a service should capture a useful **bounded context**.
- Applied example (not from the books): if placing an order must reserve stock and record payment atomically, first try one service with modules. Splitting it turns a database guarantee into a workflow with compensations.
- *Note:* the section is titled after two-phase commit but never explains the protocol. Its argument is about transactional boundaries in general.

### Age and quality of data
*Source: Evolutionary*

- The authors have heard more than one CTO say that applications are short-lived while schemas are precious and permanent. Schemas do change more slowly, but the world they describe still changes.
- **The join-table habit**: to avoid risk, a team adds another table and joins it to the original. It works for now, but one real entity becomes scattered. In time the database preserves every past version of itself, layer on layer.
- **Poor data quality**: data that has survived many generations of software is inconsistent or worse. Keeping every scrap ties the architecture to the past.
- The advice:
    - Establish a baseline of quality early, instead of building permanent workarounds.
    - Have an honest conversation between architects, data teams and business about whether all old data is worth the **tax on evolution**.
    - Preserve what has true value, and keep the rest for reference outside the main path of development.

### Case study: evolving page routing
*Source: Evolutionary*

- PenultimateWidgets wants navigation breadcrumbs, so routes need more context, such as origin page and workflow state.
- Business units adopt it at different speeds, so both versions must work at once:
    1. The original table holds routes only.
    2. A richer table adds origin and workflow, and is offered through the service.
    3. A trigger on the route column copies changes **in both directions**.
    4. When the old version is no longer needed, its table and the trigger are removed.

### From native database features to fitness functions
*Source: Evolutionary*

- One database per bounded context takes away conveniences that data teams trust. Architects can reassure them by **replacing the lost guarantee with a fitness function**.

#### Referential integrity
- **Referential integrity** — the database ensures that references between tables stay valid. It is governance, but also coupling, since the tables cannot be separated.
- Across services, entities are identified by GUIDs or similar. A fitness function should verify that when the owner deletes an item, the deletion **reaches every service** that refers to it.
- Book example: a trader rejects a trade in the Trader Blotter service. It publishes to a durable queue, and the portfolio, trade order and trading desk services update or delete their copies.
- Applied example (not from the books): a nightly job compares identifiers held by two services and alerts on any orphan older than ten minutes. It protects consistency and tolerates normal delay.
- *Note:* this is weaker than a foreign key. The database **prevents** an invalid state, while the check **detects** one later. Whether that is acceptable is a business decision.

#### Data duplication
- In one relational database, reading and writing seem like one thing. Distribution forces the question of who may **update** data and who only needs to **read** it.
- Book example: many services need reference, audit, configuration and customer data.

| Option | Benefit | Cost |
|---|---|---|
| Share the tables | Convenient | A schema change ripples to every service |
| Put the data behind a service | One clear owner | Much communication between services; slower |
| One owner, with **cached copies** for readers | Fast reads, clear ownership | Copies can be out of date, so update frequency matters |

- In the third, readers load the data at startup and refresh it. To change a value, they ask the owner, which publishes the update.
- *Software Architecture: The Hard Parts* goes deeper into the forces involved, among them change control, connections, scalability, fault tolerance, quanta, database types, transactions and data relationships.

#### Triggers and stored procedures
- **Stored procedures** are fast and powerful. They are also hard to unit test, poorly supported for refactoring, and kept apart from other behaviour.
- Splitting the data usually forces that logic into code, where volume and transport need attention. NoSQL triggers and serverless functions need the same treatment.
- Book example, the **Migrate Method from Database** pattern:
    1. Several services call a procedure that finds valid widgets.
    2. *Expand:* the widget service offers the same method, at first just passing through. The procedure gets a published removal date.
    3. The logic is replaced by well-tested code without callers noticing.
    4. *Contract:* a fitness function confirms that nobody still calls the procedure, and it is dropped.
- The authors call this the database version of the **Strangler Fig** pattern.
- The alternative is a **broader data context**: keep the procedures and let several services share the data. No generic advice is possible; weigh the case.

**Code sketch** (not from the books, PostgreSQL): a scheduled check that replaces a foreign key once the tables live in different services.

```sql
-- Orders whose customer no longer exists. Any row is a failure to investigate.
SELECT o.id, o.customer_id
FROM   orders o
LEFT JOIN customer_copy c ON c.id = o.customer_id
WHERE  c.id IS NULL;
```

### Case study: from relational to several kinds of database
*Source: Evolutionary*

- Starting with a monolith and one relational database is often sensible, for time to market, simplicity or an uncertain market.
- At PenultimateWidgets, catalogue, analytics and operational data shared it, sometimes bending relational features to fit.
- Moving to microservices lets each service choose a store to match its problem: relational, **key/value** or **graph**. Some questions a graph answers in seconds take a relational database hours or days.
- The cost is running several databases, even of one type. Architects should present the trade-offs honestly instead of announcing a requirement.

### Antipattern: reporting atop the system of record
*Source: Evolutionary*

- Order entry and monthly reporting need different things from the same data. One schema serving both is optimised for neither. SOA's generic "reusable" services had a similar flaw: the more generic, the more customising they needed.
- How a layered system is undermined:
    1. Layers isolate change.
    2. Reports need only data, and passing through layers adds latency.
    3. Report designers are allowed to read the schema directly.
    4. The schema can no longer change without breaking reports. Nobody chose this; it is the sum of reasonable decisions.
- The microservices answer: domain services publish events, and a separate reporting service listens and fills a **denormalised reporting database**. **Eventual consistency** removes coordination, itself a form of coupling, and lets each use have its own abstraction.
- For a broader modern approach, the book points to its discussion of data mesh.
- Applied example (not from the books): if a full event stream is too much, publish a versioned set of read-only views for reports. Treat them as an API and test them on every migration.

### Data mesh: the same idea for analytical data
*Source: Evolutionary*

- **Data mesh** — decentralised sharing and management of analytical data, owned by business domains and consumed peer to peer. Zhamak Dehghani and others built it from domain decoupling, sidecars and service mesh. Uses include reports, insights and training machine-learning models.
- Four principles:
    1. **Domain ownership of data** — held by those closest to it, either its originators or its main consumers. No central data lake, and none of a warehouse's intermediate transformations.
    2. **Data as a product** — roles and success metrics ensure consumers get discoverable, understandable, timely, secure, high-quality data.
    3. **Self-serve data platform** — tools to declare data products, find them and trace lineage.
    4. **Computational federated governance** — domain data owners decide policy together. The policies become code in a sidecar, executed **whenever data is read or written**.

#### The data product quantum
- **Data product quantum (DPQ)** — code and data placed beside a service and owned by the same team, serving as its interface to analytics.
- Three types:
    - **Source-aligned (native)** — provides analytical data for its partner service.
    - **Aggregate** — combines several inputs, synchronously or asynchronously.
    - **Fit-for-purpose** — built for one need, such as reporting, business intelligence or machine learning.
- A domain may have several, for example when analyses need different performance.
- **Cooperative quantum** — operationally separate from its partner, communicating asynchronously with eventual consistency. Its contract with the partner is **tight**, and its contract with the analytics side is generally **looser**.
- Book example: services Alpha and Beta each have a DPQ. A separate analytics quantum draws on both, synchronously (perhaps through SQL) or asynchronously. Alpha's operational work continues independently.
- The broader lesson is that one architecture can be **overlaid** on another, so domains stay cleanly modelled while other concerns get governed access.
- Applied example (not from the books): instead of letting a reporting tool query the orders database, the orders team publishes a versioned `daily_orders` dataset fed by events. Its schema can change behind that promise.
- *Note:* the analytics quantum is said to be statically coupled to its DPQs, which strains the idea that they are separate quanta. The full argument is left to Dehghani's book, *Data Mesh*.

![Each domain team publishes a data product beside its service. Analytics reads the products, not the operational databases.](./images/data-mesh.png)

### In my own words
- Never edit history; add a correcting step.
- Let old and new structures live together, but set a date for the end.
- Transactions show where the real boundaries are, whatever the service diagram says.
- Give each piece of data one writer and be relaxed about readers.

### Recall questions
- Why is an executed migration never edited, and why have most teams dropped undo?
- Describe the three states of Expand/Contract and what the hardest scenario adds.
- In what sense do transactions act like a strong nuclear force?
- Compare three ways of giving many services access to the same data.

### Try this / Connect it
- List every application, report and script that reads one important database. That is the real audience for a schema change.
- For each foreign key that crosses a planned service boundary, choose a replacement check or decide not to split.

### Open questions
- How long may duplicated data disagree before a user is harmed, and who decides?

# Decisions, risk and diagrams

Recording why, finding weak points early, and showing the result so that others understand it.

## Architectural Decisions

> How do you make an architectural decision, justify it and stop it from being forgotten or endlessly reopened? The chapter names three failure modes and offers one main remedy, the Architectural Decision Record, which puts "why matters more than how" into daily practice.

*Source: Fundamentals*

### What a good decision does
- It guides development teams towards the right technical choices.
- It usually concerns structure, but can concern technology when that affects architecture characteristics.
- It takes four steps: gather information, justify, document, and communicate to the right people.

### Three antipatterns that arrive in sequence
- **Antipattern** — Andrew Koenig's idea: something that looks good at the start and then causes trouble. A second definition is a repeatable process with bad results.
- The three form a progression, and curing one exposes the next:
    1. **Covering Your Assets** — no decision is made.
    2. **Groundhog Day** — a decision is made, but nobody knows why.
    3. **Email-Driven Architecture** — it is made and justified, but people cannot find it.

### Covering Your Assets: afraid to decide
- The architect avoids or postpones a decision for fear of being wrong. There are two remedies.
- **Remedy 1: decide at the last responsible moment.**
    - This is when you know enough to justify the choice but have not yet held up the teams.
    - Over time the cost of delay rises and the risk of error falls. Decide where the curves cross.
    - Waiting longer leads to **Analysis Paralysis**.
- **Remedy 2: collaborate with the implementing teams.**
    - Book example: product data is to be replicated into an in-memory cache in each service, with Catalog owning the primary copy, to cut coupling and interservice calls.
    - Developers find that some highly scaled services lack the memory. Close contact surfaces this early and the decision is adjusted.
- *Note:* nobody can plot those curves. A practical version is "what would we learn by waiting another week, and who is blocked meanwhile?"
- Applied example (not from the books): before mandating contract tests for every API, build one with the team that owns the messiest endpoint.

![The risk of being wrong falls with time while the cost of waiting rises. The last responsible moment is where the curves cross.](./images/last-responsible-moment.png)

### Groundhog Day: the discussion that never ends
- Named after the 1993 film in which Bill Murray's character relives the same day. The cause is missing or incomplete justification.
- Give both a **technical** and a **business** justification.
- Book example: splitting a monolith to save virtual machine resources and deploy parts separately is a good technical case. Only faster or cheaper delivery of features tells the business why to pay.
- Four common business justifications: **cost, time to market, user satisfaction and strategic positioning**.
- Choose the one your stakeholders care about. Savings will not persuade people who want speed.
- **Litmus test** — if a decision has no business value, reconsider making it.
- Applied example (not from the books): "Replace the flaky end-to-end suite with API-level tests" becomes fundable as "cut the release wait from a day to an hour".

### Email-Driven Architecture: the lost decision
- People lose, forget or never hear of a decision, and so cannot implement it.
- Putting the decision in the message body creates **multiple systems of record**. Copies tend to omit the reasoning, which brings back Groundhog Day, and corrections may miss some readers.
- Better: mention only the nature and context, and link to a **single system of record** such as a wiki page.
- **Who to notify** — if it does not affect someone directly, do not message them.
- Applied example (not from the books): in chat, post "Decision on API versioning, affects all public endpoints" with a link.

### What counts as architectural
- A decision about a specific technology is still architectural if it directly supports a characteristic such as performance.
- **Architecturally significant** — Michael Nygard's term, from the author of *Release It!*. A decision qualifies if it affects any of five things:

| Factor | Meaning |
|---|---|
| Structure | Patterns or styles in use. Sharing code among microservices counts, since it affects bounded contexts |
| Nonfunctional characteristics | The qualities that matter for this system |
| Dependencies | Coupling points, which influence scalability, testability, reliability and more |
| Interfaces | How services are reached and orchestrated (gateway, hub, bus, adapter, proxy), plus contracts, versioning and deprecation |
| Construction techniques | Platforms, frameworks, tools and processes that affect the architecture |

- Applied example (not from the books): a date library is not significant; the serialiser that defines your public JSON format is.

### Architectural Decision Records
- **ADR** — a short text file, usually one or two pages, that records one decision. AsciiDoc, Markdown and wiki pages all work.
- Nygard promoted the idea in a 2011 blog post, and the Thoughtworks Technology Radar recommended broad adoption in 2017.
- **ADR Tools**, an open source command-line program by Nat Pryce, handles numbering, locations and superseding. Micha Kops has published examples of its use.
- Five basic sections: **Title, Status, Context, Decision, Consequences**.
- The authors add two: **Compliance** and **Notes**. You may add others, such as Alternatives, if the template stays consistent and concise.

### Title
- A sequential number and a short phrase that is specific enough to be unambiguous.
- Book example: number 42, on asynchronous messaging between the Order and Payment services.

### Status and the history it keeps
- **Proposed** — awaiting approval from someone senior or a governance body.
- **Accepted** — approved and ready to implement.
- **Superseded** — replaced by a later ADR. Only an accepted record can be superseded; a proposed one is simply edited.
- Links go both ways. In the example, ADR 68 switches Order and Payment to REST after the Payment service changes. Record 42 says it was superseded by 68, and 68 says it supersedes 42.
- This trail answers "why not messaging?" before anyone asks.

#### Request for Comments
- **RFC** — an optional extra status, with a deadline, for circulating a draft to a wider audience.
- After the deadline, the architect weighs the comments, finalises the decision and moves it to Proposed, or to Accepted if they have the authority.

#### Who may approve
- The Status field forces a conversation about authority. Three starting criteria:
    - **Cost** — licences, hardware and effort, with effort calculated as estimated hours × the company's full-time equivalency (FTE) rate.
    - **Cross-team impact** — effects on other teams or systems.
    - **Security** — any security implication.
- Write the limits down. The book's sample is that anything above $5,000 goes to the architecture review board.

### Context
- States the forces at play: what situation makes this decision necessary?
- It also names the alternatives briefly. Detailed analysis belongs in an Alternatives section.
- It doubles as documentation of that area. Two sentences suffice in the book example: Order must send information to Payment, by REST or by messaging.

### Decision
- State the choice in an active, commanding voice, then justify it fully. "We will" announces a decision, whereas "I think" offers an opinion.
- **The why matters more than the how.** People who understand the reasons are more likely to accept the result.
- Book example: gRPC is chosen to cut latency, accepting tighter coupling. Years later a new architect, unaware of the reason, switches to REST for consistency, and upstream systems time out.

### Consequences
- Record good and bad effects and the trade-off analysis.
- Book example: posting reviews asynchronously cuts the response from 3,100 ms to 25 ms. A developer objects that rejecting offensive reviews becomes harder. Stakeholders had already accepted that cost, and writing it down would have prevented the dispute.
- Applied example (not from the books): "a webhook may arrive twice, so consumers must be idempotent" is worth recording before someone reports it as a bug.

### Compliance
- States how the decision will be checked, manually or by an automated **fitness function**, and any code changes needed to support this.
- Book example: in a layered system, shared objects used by the business layer must live in the shared services layer.
    - An ArchUnit test (Java; NetArchTest is the C# counterpart) selects classes carrying a shared-service annotation and asserts that they sit in the services package.
    - Developers must create and apply that annotation, which means extra stories.
- *Note:* a class that nobody annotated passes silently, so pair such checks with review.

### Notes
- Metadata: original author, approval date, approver, superseded date, last modified date, modifier and last modification.
- Useful even under version control, which does not capture everything.

**Sample record** (not from the books), showing all seven sections:

```markdown
# 12. Use a queue between Checkout and Invoicing

**Status:** Accepted, 2026-12-01. Supersedes 7.

**Context:** Checkout calls Invoicing over HTTP. At month end Invoicing is slow and
customers cannot pay. Options: scale Invoicing, add a queue, or merge the services.

**Decision:** We will send invoice requests through a queue. Customers do not wait for
an invoice, so checkout speed should not depend on it. Scaling costs more every month
for two busy days.

**Consequences:**
- Good: checkout keeps working while Invoicing is down.
- Bad: an invoice may arrive minutes later, and a request may arrive twice, so
  Invoicing must ignore duplicates.

**Compliance:** A test fails if Checkout imports the Invoicing client. An alert fires
when a request waits longer than 15 minutes.

**Notes:** Author: A. Developer. Approved by: architecture group. Last changed: 2026-12-01.
```

### Worked example: ADR 76 in Going, Going, Gone
- The auction system has dozens of decisions: separate bidder and auctioneer UIs, a hybrid of event-driven and microservices, RTP for video capture, a single API gateway and separate queues. The authors would document each one, however obvious.
- **Context** — Bid Capture must pass each bid to Bid Streamer and Bidder Tracker. Options: one publish/subscribe topic, a queue per service, or REST through the API layer.
- **Decision** — a separate queue for each. Reasons given:
    - Communication is one-way, so no reply is needed.
    - The stream needs bids in acceptance order, and FIFO queues provide it.
    - Streamer needs only the first bid at an amount, while Tracker needs them all.
    - Tracker writes to a database and is slower than Streamer's in-memory cache, so its own queue gives a point for **backpressure**.
- **Consequences** — queues must be clustered and highly available, Bid Capture sends the same information twice, and internal events bypass the API layer's security checks. The review board accepted the last point on 14 January 2025.
- **Compliance** — periodic manual code reviews.
- *Note:* the example contains a contradiction. It decides on point-to-point queues, yet its Compliance section checks for publish/subscribe messaging, as does the diagram's caption. A reviewer following it literally would enforce the rejected option.
- *Note:* two reasons are also weaker than they look. A separate queue does not remove duplicate amounts unless Bid Capture filters them, but the record says it sends the same information to both. And FIFO order can be lost once several consumer instances process in parallel.

### Where to store ADRs
- One file or wiki page per decision.
- Keeping them beside the source code works for small settings. In larger organisations not everybody can access that repository, and it is a poor home for decisions that span applications.
- Alternatives: a dedicated ADR repository, a wiki or a shared directory that documentation software can render.
- Suggested structure:
    - **application** — with **common** for rules covering all applications (e.g. tagging framework classes with an annotation or attribute), plus a folder for each application.
    - **integration** — communication between applications, systems or services.
    - **enterprise** — global rules, such as only the owning system touching its database.
- In a wiki, folders become landing pages. Names may vary if they are consistent across teams.
- *Note:* with AI coding tools I would keep application-level ADRs in the code repository, where an assistant can read them.

### Other uses for ADRs
- **As documentation** — diagram standards exist (Simon Brown's C4, The Open Group's ArchiMate), but none is agreed for documenting architecture as a whole. Context describes the area, Decision gives the reasons and Consequences the trade-offs.
- **For standards** — developers often see standards as control. Writing one as an ADR forces a justification. If none can be found, the standard may not deserve to exist.
- **For existing systems** — begin with significant past decisions and question them. Why do these services share a database? If the original author has left, analyse the alternatives yourself and validate or invalidate the choice.
- Applied example (not from the books): convert test-design rules into short records with a reason and a check. Rules without a reason become candidates for deletion.

### Generative AI and decisions
- Typical questions (messaging, streaming or event sourcing; one database or several; one payment service or one per type) have no generic answer.
- The authors' argument: language models return the most probable answer, akin to a "best practice", while the right choice depends on specific context.
- Translating business concerns into characteristics takes experience. In their example, a single payment service performs better and several are easier to maintain. If time to market dominates, maintainability wins, so choose several.
- Their experiments suggest the best present use is listing trade-offs to **find any you missed**. The tools have knowledge but lack wisdom.
- *Note:* sensible, but it undersells what rich context can do. The stronger objections are accountability and facts nobody has written down, and more ADRs would help with the second.

### In my own words
- Decide in time, say why, and put the answer in one findable place.
- A decision without a business reason will be reopened, or was not worth making.
- An ADR is cheap memory: it protects the next person from undoing a choice they do not understand.
- A record needs a check as well as a reason, otherwise it is only a wish.

### Recall questions
- What drives Covering Your Assets, and what are its two remedies?
- How do you avoid Email-Driven Architecture?
- Name Nygard's five factors of architectural significance.
- Name the five basic ADR sections. Which holds the justification, and which holds the alternatives if there is no section for them?
- Which three situations usually mean an ADR should be Proposed and not self-approved?

### Try this / Connect it
- Write an ADR this week for the decision your team most often reopens.
- Create a one-page template with all seven sections and use it unchanged for five decisions before adjusting it.
- Turn one Compliance section into an automated test in your build.
- Ask an AI assistant to attack a draft ADR by listing missing trade-offs, then decide yourself.

### Open questions
- If every decision should be documented "no matter how obvious", what is the significance test for? One reading is to record every significant decision, even an obvious one.

## Analyzing Architecture Risk

> How can a team find the weak points of an architecture before production does? The chapter offers a simple scoring matrix, a report format and a group exercise called risk storming, turning vague worry into priorities that can be discussed and funded.

*Source: Fundamentals*

### Why analyse risk
- Every architecture carries **operational** risks (availability, scalability, data integrity) and **structural** risks (such as static coupling between components).
- Regular analysis lets architects correct deficiencies and structural decay early.
- The obstacle is subjectivity: one architect's "high" is another's "medium".

### The risk matrix
- **Risk score = impact × likelihood**, each rated low (1), medium (2) or high (3).

| Impact ↓ / Likelihood → | Low (1) | Medium (2) | High (3) |
|---|---|---|---|
| **Low (1)** | 1 | 2 | 3 |
| **Medium (2)** | 2 | 4 | 6 |
| **High (3)** | 3 | 6 | 9 |

- **1–2 is low** (green), **3–4 is medium** (yellow) and **6–9 is high** (red). Add shading for greyscale printing and colour-blind readers.
- Consider **impact first, then likelihood**. If the likelihood is unknown, use 3 until you can confirm it.
- Book example: losing the central database would be severe (3), but it runs on clustered, highly available servers (1), so its availability risk is 3, medium.
- Applied example (not from the books): an expired TLS certificate on a public API has impact 3. Manual renewal makes likelihood 2 (score 6); automation with an alert makes it 1 (score 3).
- *Note:* multiplying makes the score consistent, not objective. A catastrophic but unlikely event scores 3, the same as a trivial, frequent one, so read both inputs.

![A three by three grid multiplying impact by likelihood. Scores of 1 to 2 are low, 3 to 4 medium, and 6 to 9 high.](./images/risk-matrix.png)

### Risk assessments
- **Risk assessment** — a summary report scoring risk **criteria** (rows) against **contexts** (columns).
- Use the system's critical architecture characteristics as criteria. There is little point in studying performance if scalability, elasticity and data integrity are what matter.
- Use domains or subdomains as contexts. Individual services are usually too fine-grained and hide risks in the communication between them.
- Book example, an ecommerce ordering system (arrows show direction, explained below):

| Criteria | Customer registration | Catalog checkout | Order fulfillment | Order shipment | Total |
|---|---|---|---|---|---|
| Scalability | 2 • | 6 ▲ | 1 • | 2 • | 11 |
| Availability | 3 ▼ | 4 ▼ | 2 • | 1 ▲ | 10 |
| Performance | 4 • | 2 • | 3 ▲ | 6 • | 15 |
| Security | 6 ▼ | 3 ▼ | 1 • | 1 • | 11 |
| Data integrity | 9 • | 6 ▲ | 1 ▲ | 1 ▲ | 17 |
| **Total** | 24 | 21 | 8 | 11 | |

- By criterion, data integrity is riskiest (17) and availability least (10). By context, customer registration is riskiest (24) and order fulfillment least (8).
- *Note:* totals help with ranking but can hide a single 9 among many 1s. Look at the highest cell before the sum.

### Filter for the audience
- For stakeholders, show only high risks. This raises the **signal-to-noise ratio**.
- In the filtered example only five cells remain: checkout scalability, shipment performance, registration security, and data integrity for registration and checkout.

### Direction of risk
- A plain assessment is a snapshot. Adding **direction** shows whether each risk is changing.
    - ▲ getting worse (pointing to a higher number)
    - ▼ improving
    - • unchanged
- Always include a key, because the symbols are easily misread.
- Direction should come from **continuous measurement with fitness functions**, not from impressions.
- In the example, data integrity is worsening in three contexts, which may point to a database problem, while security and availability improve for registration and checkout. Three other cells are also worsening, which the text does not discuss.
- Applied example (not from the books): record p95 latency weekly for each API domain; three rising weeks in a row earns an ▲.

### Risk storming: what and who
- **Risk storming** — a collaborative exercise to find architectural risk within one dimension, either a criterion or a context.
- It is needed because one person will miss things, and few architects know every part of a system.
- Include senior developers and tech leads as well as architects. They bring the implementation view and learn the architecture.
- The **facilitator**, the architect running it, supplies an up-to-date comprehensive or contextual diagram.
- Three phases: **identification** (individual), **consensus** (collaborative) and **mitigation** (collaborative).
- The book's practice architecture has a load balancer in front of EC2 instances running Nginx and application services. These use a MySQL database, a Redis cache, MongoDB for logging and Push Expansion Servers.

### Phase 1: identification
- Work alone, so that nobody sways or distracts the others. Three steps:
    1. The facilitator sends the invitation with the diagram, the criterion and context, and logistics.
    2. Each participant scores risks privately with the matrix.
    3. Each writes the scores on small green, yellow or red sticky notes.
- **Limit a session to one criterion or context.** If scheduling forces several, write the criterion beside each number.
- If three people score a database 6, one for availability and two for performance, those are two discussions.

### Phase 2: consensus
- Everyone places notes on a large shared diagram, then the group discusses the differences.
- Book example:

| Component | Scores | What happened |
|---|---|---|
| Load balancer | 3, 3, 6 | Addison says failure would stop everything. Austen and Logan point to clustering, and the group agrees on 3 |
| Push Expansion Servers | 9 | One person has seen them crash under similar load; the 9 stays |
| MySQL | 3, 3, 3 | Agreed, no discussion |
| Redis cache | 9 | Devon asks what a Redis cache is; the 9 stays |
| MongoDB logging | 2, 2, 2 | Agreed, no discussion |

- Lessons:
    - A minority view can be right. With different facts, Addison could have moved the others up to 6.
    - A single person's experience can reveal what everybody else missed.
    - **Unknown or unproven technology automatically scores 9.** A developer's unfamiliarity tells the architect to change the technology or pay for training.
- Applied example (not from the books): an AI assistant builds a service on a message library nobody on the team has run in production. It starts at 9, however clean the code looks.
- *Note:* the automatic 9 is a good forcing device, but one person not knowing Redis is a training risk, not the same as the whole team not knowing it. Instant agreement can also hide a shared blind spot.

### Phase 3: mitigation
- The group looks for changes that reduce or remove the risks, from a full redesign to a small refactoring such as adding a queue for backpressure.
- Mitigation usually costs money, so include **business stakeholders** who can weigh cost against risk.
- Book example: a central database is a medium availability risk (4). Clustering and splitting it would cost **$50,000**, which the business owner refuses. Two domain databases without the clustering cost **$16,000**, still reduce the risk, and are accepted.
- The exercise therefore shapes negotiations as well as designs.
- Applied example (not from the books): for a fragile test environment, offer do nothing (6), nightly rebuild (4) or on-demand environments (2), each with a cost. Stakeholders then choose a level of risk.
- *Note:* the text says the cost "does not outweigh the risk" when it means the opposite, that the price was too high for the risk removed.

### Risk analysis for user stories
- The same matrix works during story grooming.
    - **Impact** — what happens if the story is not finished in this iteration?
    - **Likelihood** — how probable is it that it will not be finished?
- High-scoring stories are tracked closely, and together they show the risk of the iteration.

### Use case: a nurse advice hotline
- **Requirements**
    - Nurses and patients are guided by a third-party diagnostics engine that handles about 500 requests per second.
    - Patients phone a nurse or use a self-service website.
    - 250 concurrent nurses, and up to hundreds of thousands of concurrent self-service patients, nationwide.
    - Only nurses may see medical records, as HIPAA requires. Self-service cannot guarantee compliance.
    - Load spikes during cold, flu and COVID outbreaks.
    - Calls are routed by nurse skills, such as language or specialisation.
- **Initial architecture**
    - Three web UIs: self-service, nurse and administration.
    - Call Accepter and Call Router services, the latter reading nurse profiles from the central database.
    - One API gateway doing security checks and routing.
    - Four main services: Case Management, Nurse Profile Management, Medical Records Interface and Diagnostics Engine Interface.
    - REST throughout, except proprietary protocols to external systems and call services.
- Logan, the architect, thinks it is ready but runs three sessions, one per critical characteristic.

#### Session 1: availability
- Findings: central database **6** (3 × 2); diagnostics engine **9** (impact 3, likelihood unknown so 3); medical records interface **2**, since it is not needed for an outcome.
- Other parts were judged safe because services have multiple instances and the gateway is clustered.
- If the database fails, nurses can write notes by hand, but calls cannot be routed. Fix: a **clustered database for nurse profiles** and a **single-instance one for case notes**, which also helps to secure the notes.
- External systems are outside the team's control, so it looked for published commitments:
    - **SLA** — usually a legally binding contract. **SLO** — usually not binding.
    - Diagnostics engine: 99.99%, about 52.60 minutes of downtime a year. Medical records: 99.90%, about 8.77 hours.
- The team treated the risk as removed and added the SLAs to the diagram.
- *Note:* an SLA lowers the estimated likelihood and provides compensation, but the engine can still fail while impact remains 3. I would rescore it to 3 and design a fallback.

#### Session 2: elasticity
- Everyone rated the diagnostics engine interface **9**: 500 requests a second cannot serve the self-service crowd in an outbreak.
- The solution improved in steps:
    1. A queue between gateway and engine gives backpressure, but people still wait and time out.
    2. The **Ambulance pattern** uses two channels so that nurses take priority over self-service. Waiting remains.
    3. A new **Diagnostics Outbreak Cache Server** answers outbreak and flu questions, so they never reach the engine.
- Applied example (not from the books): give interactive traffic and bulk imports separate queues.

#### Session 3: security
- The architect assumed gateway checks were enough and scored it **2**.
- Participants scored it **6**: impact 3 if others reach medical records, likelihood 2 because all user types share one gateway.
- They persuaded the architect. Fix: **separate gateways** for administrators, nurses and self-service/diagnostics, so that other users' calls never reach medical records.

#### Outcome
- The final design differs greatly from the one Logan thought was finished: two databases, two prioritised queues, a cache service and three gateways.
- *Note:* each fix adds components, and nobody rescored the result. Three gateways mean three configurations that can be wrong.

### When to repeat it
- Risk storming continues throughout a system's life. Frequency depends on the rate of change, refactoring and incremental development.
- Typical triggers: after a major feature, or at the end of each iteration, focused on chosen dimensions.

### In my own words
- Multiply how bad by how likely, then argue about the inputs.
- Score what the system most needs to be good at, by domain, and track the trend.
- Think alone first and together second: independence finds risks, discussion corrects them.
- Ignorance of a technology is a risk to record, not something to hide.
- Mitigation is a purchase, so the payer should be in the room.

### Recall questions
- What are the two dimensions of the matrix, and which comes first?
- Describe the three activities of risk storming. Why is the first individual and the rest collaborative?
- Three people score an area 6 and one scores it 3. What do you do? (Hear both sides' reasons, starting with the outlier, and settle on evidence and not by vote or average.)
- What score does an unproven technology receive, and why?

### Try this / Connect it
- Build the criteria-by-domain table for one system with three characteristics and three domains.
- Run a 45-minute risk storm on one characteristic, with private scoring first. A sample architecture would also make a good meetup exercise.
- Link one risk to a fitness function, so that its direction comes from data (see "Fitness Functions").
- Record an accepted risk as an ADR, with its score and the option that was declined.

## Diagramming Architecture

> How does an architect draw a structure so that other people understand it correctly? A sound design still fails if managers will not fund it or developers cannot follow it, so the book treats diagramming as a core skill.

*Source: Fundamentals*

### Representational consistency: never lose the viewer
- **Representational consistency** — show how a part relates to the whole before switching to a view of that part. It applies to diagrams and presentations alike.
- Book example: explaining the plug-ins of Silicon Sandwiches.
    - Start with the entire topology.
    - Show where the plug-in structure sits in it. The figure draws "zoom lines" from the Recipes box in the local plug-in out to an enlarged view of its code.
    - Only then discuss the plug-ins themselves.
- Applied example (not from the books): in a talk about a flaky integration test, keep a thumbnail of the full pipeline in the corner of each slide and highlight the stage being discussed.

### Irrational Artifact Attachment: the cost of polishing early
- **Irrational Artifact Attachment** — an antipattern in which attachment to an artifact grows with the time spent making it. Four hours in Visio creates more misplaced loyalty than two.
- The remedy is low-fidelity, disposable work early on. Agile teams like index cards and sticky notes because a wrong one can go in the bin, which leaves room for the design to emerge through revision.
- Polish the drawing only after enough iteration as a team.

### Whiteboard versus tablet
- The classic disposable artifact is a phone photo of a whiteboard. Many architects now project a tablet instead, for four reasons: unlimited canvas, "what if" copies that leave the original intact, digital images without glare, and easier remote work.

### What to look for in a drawing tool
- The authors used OmniGraffle but recommend features over brands. Learn your tool deeply.
- **Layers** — group items so they can be shown or hidden, which also lets a picture build up step by step.
- **Stencils/templates** — reusable shapes that make an organisation's diagrams faster to draw and consistent.
- **Magnets** — points on a shape where lines snap into place.
- Basics: lines, colours, shapes and export to many formats.

### Use layers for meaning
- Base layer: the topology, meaning containers, databases, dependencies and brokers, described in architectural terms such as "synchronous communication".
- Next layer: implementation details such as the database type and the exact protocol.
- Further layers can overlay domain-driven design boundaries, transactional scope or other information to contrast with the topology.
- Applied example (not from the books): one base diagram of an order API with separate overlays for "transaction boundary" and "owned by team" answers two questions without two drifting diagrams.

### Three diagramming standards
- **UML** — created by Booch, Jacobson and Rumbaugh to unify their rival methods. It had little impact where it was not mandated. Class and sequence diagrams survive; most other types have faded.
- **C4** — developed by Simon Brown between 2006 and 2011 to modernise what UML lacked. It has four levels:
    - **Context**: the whole system with its users and external dependencies.
    - **Container**: physical, and often logical, deployment boundaries; a useful meeting point with operations.
    - **Component**: the level closest to an architect's own view.
    - **Class**: ordinary UML class diagrams, kept because they work.
- C4 is the authors' suggestion for a company wanting a standard, thanks to its active community, templates and tooling.
- **ArchiMate** — The Open Group's lighter modelling language for enterprise architecture within and across business domains. It aims to stay small and does not try to cover every edge case.
- *Note:* two details are off. UML was standardised in the 1990s, although the competing methods are older, and C4's fourth level is officially called "Code".

### Guidelines for a readable diagram
| Element | Advice |
|---|---|
| Titles | Title every element unless the audience knows it well; rotate text if that ties it to the right thing |
| Lines | Make them thick enough to see, use arrows for information flow, and keep arrowhead meanings consistent |
| Line style | **Solid = synchronous, dotted = asynchronous**, one of the few near-universal conventions |
| Shapes | No industry standard; the authors use 3D boxes for deployable artifacts, rectangles for containers and cylinders for databases |
| Labels | Label everything, especially where there is any ambiguity |
| Colour | Use it to separate or group artifacts, but never as the only signal |
| Key | Add one whenever shapes could be misread |

- Book example: a microservices diagram of the auction system uses shades of grey to show which parts form a quantum.
- Colour needs a second cue for colour-blind viewers. Pedestrian signals do this by pairing red and green with different figures.
- A diagram that misleads does more harm than having none.
- *Note:* the book's own C4 example joins components inside a modular monolith with dotted lines, although nothing indicates those calls are asynchronous. That shows why a key matters even for "standard" conventions.

### Standards with room for exceptions
- Organisations benefit from a shared notation but should allow departures when it cannot express a design.
- The warning from history is heavyweight **CASE** tooling, which forced elaborate models full of irrelevant detail for simple ideas.

### In my own words
- Show the map before the street.
- Stay cheap and disposable until the design settles, so that you can still change your mind.
- Explain anything a stranger could misread.

### Recall questions
- What is Irrational Artifact Attachment, and how does it distort design discussions?
- Name the four levels of C4.
- What does a dotted line between components usually mean?
- Why do titles and a key matter even when the diagram seems obvious to its author?

### Try this / Connect it
- Show a current diagram to someone outside the team for one minute, then ask them to explain it. Fix whatever they get wrong.
- Split one cluttered diagram into a topology layer and an implementation layer.

# Changing real systems

Moving an existing system towards a better structure, the traps along the way, and everything the architecture has to line up with.

## Building Evolvable Architectures

> How do you apply fitness functions, incremental change and appropriate coupling to a real project, whether new, old or partly bought? This chapter joins the book's mechanics (testing and automation) to its structure (coupling), and gives principles, steps and guidelines for using both.

*Source: Evolutionary*

### Old practices, new purpose
- Little here is a new invention. Testing and deployment pipelines already existed; the new part is using them to **govern architecture**.
- Many companies adopt Continuous Delivery for efficiency and stop there. The authors treat efficiency as a platform for something larger: architecture that can follow a changing world.

### Five principles behind everything else
- **Last responsible moment** — postpone a decision until waiting longer would do harm, and no further.
    - Too early leads to overengineering: to keep options open, architects pick general solutions, then pay for the complexity without using the generality.
    - Too late means architectural goals are missed.
    - Waiting well buys information, and trade-off analysis depends on information.
    - Decide the objective drivers early, and use them to rank the decisions.
- **Architect and develop for evolvability** — treat the ability to change as a primary characteristic.
    - Give it objective measures, and look for brittle coupling.
    - Data and external integration points form the static coupling of the architecture quantum, so data dependencies count as much as code dependencies. Database changes should be integrated continuously too.
    - Choose process and tools for low friction and fast feedback.
- **Postel's Law** — be strict in what you send and tolerant in what you accept. For contracts this gives three habits:
    - Send only what is needed. Every extra field is something a consumer may start to depend on.
    - Validate only what you use. If you need a phone number, do not validate the whole address.
    - Version when you must break a contract, and protect contracts with automated consumer-driven tests.
- **Architect for testability** — systems that are hard to test tend to be hard to maintain.
    - Single responsibility helps: an Enterprise Service Bus that mixes business logic with messaging makes both hard to test alone.
    - Microservices benefit from a rich set of testing tools and research, which adds to their evolvability.
- **Conway's Law** — team structure creates coupling in the design. See "Foundations of Architecture Styles" for the law itself.
- Applied example (not from the books): a TypeScript client parses an order response with a schema that rejects unknown properties. The API team adds an optional `giftNote`, and the client breaks although it never needed that field. Parsing only the three fields it uses removes the coupling.
- *Note:* tolerance has a cost. If receivers silently accept malformed input, the mistakes become part of the de facto contract. I read the advice as "ignore what you do not need", not "accept what is wrong".

### The mechanics in three steps
1. **Identify the dimensions affected by evolution.** Technical architecture is always one. Data design, security and scalability are frequent others. Business, operations and security people must take part, so multirole teams help.
2. **Define fitness functions for each dimension.** Ask which parts could start behaving badly as they evolve, then write checks for that.
    - One dimension often needs several, such as a set of code metrics that includes a check for component cycles.
    - Record the chosen dimensions somewhere light, such as a wiki. Some checks will stay manual.
3. **Automate them in deployment pipelines.** Stages run the checks, while provisioning, testing and deployment become routine enough to be invisible.
- **Cycle time** is the efficiency measure to protect, and developers share that duty. Longer cycles mean fewer new generations of the system in the same period, so less evolution.
- *Note:* the book says the speed of new generations is "proportional" to cycle time. Its own explanation shows the relation is inverse: shorter cycle, faster evolution.

### The steps never finish
- Unknown unknowns guarantee that some stress points appear only during construction.
- When a characteristic starts to fail, add a fitness function for it, so that the same problem cannot grow or return.
- Applied example (not from the books): a nightly acceptance suite drifts from 6 to 25 minutes before anyone objects. After fixing it, the team adds a pipeline check that fails above 10 minutes. The incident has become a permanent guard.

### Greenfield projects have the advantage
- The pipeline can exist from day one, so even complex fitness functions have scaffolding to run on.
- There is no old coupling to untangle, and metrics can protect integrity from the first commit.
- Style matters. **Microservices** are an obvious candidate on the book's criteria: very low coupling and very incremental change.

### Retrofitting depends on three factors
- **Component coupling and cohesion**
    - Coupling mostly decides how far the technical architecture can evolve, but a rigid schema can defeat even a clean codebase.
    - **Functional cohesion** sets the lower limit of size when components are restructured. A heavily transactional problem is naturally coupled; forcing extreme decoupling on it is wasted effort.
- **Engineering maturity**
    - Continuous Delivery does not guarantee an evolutionary architecture, but having one without it is close to impossible.
    - Model manual work as pipeline stages too, for three reasons: every stage is treated alike, a manual stage can later be automated without disruption, and visible steps invite improvement.
    - The largest single obstacle is **intractable operations**. If deployment is hard, every feedback loop suffers.
- **Ease of writing fitness functions**
    - Existing scalability tests, service-level checks and security checks are already fitness functions. Giving them one name and one home brings consistency.

### Refactoring is not restructuring
- **Refactoring** (Martin Fowler's meaning) changes the structure of code while external behaviour stays the same.
- Teams almost never refactor an *architecture*. They **restructure** it, changing both structure and behaviour, because an architecture pattern exists to favour certain characteristics.
- Book example: a system uses event-driven architecture for scalability. Moving to another pattern probably gives up some of that scalability, so the priorities changed too.
- Applied example (not from the books): a ticket called "refactor sync calls to a queue" hides new failure modes and eventual consistency. Calling it restructuring prompts the right questions about what users will notice.

### Commercial packages (COTS) resist evolution
- **COTS** — commercial off-the-shelf software. It scores poorly on all three parts of the book's model:
    - **Incremental change:** automation and testing usually lag behind the industry. You often have to put a barrier around the product and test it as a black box.
    - **Appropriate coupling:** the product is opaque, and its API permits almost everything you need. This is the last 10% trap.
    - **Fitness functions:** the biggest hurdle. Without internals, only behavioural integration tests remain, and these are coarse, need complex environments and cover too much at once.
- **Opaque databases** add another problem. At best the product owns its data and exposes selected values. At worst its database *is* the integration point, and architects and DBAs must win back control before anything can evolve.
- If you are stuck with a package, build the strongest checks you can, run them at every opportunity, and hold the integration points to your own standard. Accept that some areas will evolve more easily than others.

### Migrate for a reason, not for a trend
- The common path is from a layered monolith, chosen early for simplicity, to some form of service-based architecture. Domain-centred thinking drives this shift.
- Microservices tempt people as a target, but existing coupling usually makes the move hard. **Transactional coupling** is as real as class coupling and just as stubborn.
- "It is the current trend" is not a reason. Better ones are domain-aligned work, team structure and operational isolation, since these make incremental change easier.

### The metawork trap
- **Metawork** — building frameworks and infrastructure instead of solving the business problem. The authors warn that it is more interesting than the work itself, for architects as well as developers.
- Book example, a client who built everything:
    1. Early on, they needed capabilities nobody sold, so they wrote an application server, a Java web framework and more.
    2. Good open source equivalents appeared later.
    3. They kept their own versions over small differences in approach.
    4. Ten years on, their best developers maintained plumbing full time.
- The original decision was sound. The failure was never reopening it.
- *Note:* AI-assisted coding makes this trap cheaper to enter. Generating a custom test runner now takes little effort, but owning it for ten years does not become free.

### Finding service boundaries
- The book's before and after: one monolith whose modules share one database becomes three services under a common UI, each with its own database. The shift is from "share everything" to "share as little as possible".
- Three ways to partition:
    - **Business functionality groups** — follow how the business already communicates, a helpful use of Conway's Law.
    - **Transactional boundaries** — keep together what must commit together. This is often the hardest coupling to break.
    - **Deployment goals** — separate parts with different release speeds (marketing versus inventory) or extreme operational needs. Fitness functions can then track each service's health.
- **Granularity is the main trade-off:**
    - Large services avoid transaction and orchestration problems, but they keep much of the monolith and its operational difficulties.
    - Tiny services cause too much orchestration, communication and interdependence.
- Microservices require each database to live inside its service's bounded context. Classes may split small enough where transactions will not.

### What to do with shared modules
- First ask whether the shared module is really one thing. If its functions divide cleanly between consumers, split it.
- **LCOM** (Lack of Cohesion in Methods) helps to answer. It belongs to the Chidamber & Kemerer metrics suite, has several variants, and is available for Java through the open source tool ckjm.
    - It looks at which methods use which fields. **A high score means poor cohesion.**
    - Book example with three methods and three fields: in class B each method touches only its own field, so B is really three classes and scores highest. Classes A and C have methods that share fields, so they score lower.
- Decision for something like a shared `Address` class:
    1. High LCOM: it probably never was one class, so split it.
    2. Low LCOM: choose between a **shared library** (JAR, DLL, gem) and **replication** in each service.
- Sharing is coupling, and microservices strongly discourage it. In distributed systems, messaging or a service call is another way to share.
- Applied example (not from the books): a `Customer` type used by Billing and Support has 30 fields, and the two services use almost separate sets. Two small local types beat one shared package that both must upgrade together.
- *Note:* LCOM sees structure, not meaning. A plain data class can score badly while being a single sensible concept.
- The authors pass on a warning from Dave Wheeler and Kevlin Henney: another level of indirection can solve any problem except too much indirection. More services also make a system harder to navigate.

### The order of a migration
1. Choose the service boundaries and resolve the shared modules.
2. **Separate the UI early.** Users still need one interface, so put a mapping proxy between UI components and backend services. It also acts as an anticorruption layer.
3. **Add service discovery early**, often as a simple proxy that maps callers to implementations. Parts can then move when ready. Too many levels of indirection make the system hard to follow.
4. **Extract a few large pieces first**, repair the connections, and repeat. Sam Newman's *Building Microservices* gives the same advice.
5. **Guard each extraction** with fitness functions and consumer-driven contracts, so that the new integration points stay stable.
- Naive partitioning hurts performance, because local calls become network calls with latency and availability problems.

### Improve what exists instead of dreaming of replacement
- The brain is the authors' metaphor: evolution added layers over primitive ones and kept the old parts running. Enterprise architecture grows the same way, and nobody wants to retire what works.
- No architect can turn a Big Ball of Mud into microservices without huge effort. Adding a few **flexibility points** still brings benefits.
- The remaining sections are the book's guidelines for doing so.

### Remove needless variability
- **Snowflake** — a server configured and maintained by hand.
- **Immutable infrastructure** (Chad Fowler's term) — systems defined entirely in code. Changes go through source and a rebuild, never through the running machine.
- Immutability supports evolution: fewer uncontrolled variables mean fewer surprises. You cannot write a check that foresees every operating system patch, but rebuilding on each pipeline run exposes breakage early.
- Extend it to **development environments**. Identical images end "works on my machine", spread useful tools to everyone, and help pairs who change computers often.
- Applied example (not from the books): define a homelab in version-controlled configuration and rebuild one node from scratch each month. Anything that fails to return was a snowflake.

### The hazard of snowflakes: PowerPeg
- Book example, a trading firm in August 2012:
    1. An unused algorithm, PowerPeg, stayed in the code behind a switched-off toggle.
    2. New code, SMARS, reused that old toggle.
    3. The release reached seven of eight servers.
    4. Turning on the toggle ran SMARS on seven servers and PowerPeg on the eighth, which traded in the opposite direction.
    5. The team rolled back the code but left the toggle on, so all eight servers ran PowerPeg.
    6. It took 45 minutes to stop, and losses passed $400 million, more than the company was worth.
- Lessons: delete toggles once they have served their purpose, never reuse one, and automate critical deployments.
- *Note:* there is a third lesson. The rollback itself made things worse, because code and configuration were treated as separate states. Rollback plans need testing too.

### Make decisions reversible
- Rapidly evolving systems will fail in unexpected ways. A new fitness function prevents the repeat; reversibility handles the recovery.
- **Blue/green deployment** — two identical environments. One serves production while the other stages the next release. Switch over, and switch back if needed.
- **Feature toggles** — release to a small group first (**canary releasing**) and turn the feature off if it misbehaves. Remove old toggles.
- **Service routing** — send a request to a particular instance based on its context, another way to run canaries.
- Applied example (not from the books): blue/green switches code back in seconds, but not a dropped column. Reversible releases need additive database changes, with removal in a later release.

### Prefer evolvable over predictable
- Known unknowns can be listed and planned for. **Unknown unknowns** cannot, so Big Design Up Front suffers.
- Mark Richards's observation is that every architecture ends up iterative, and agile simply admits it sooner.
- If change is cheap, prediction matters less.
- Applied example (not from the books): value investors use a margin of safety because forecasts are wrong. Evolvability plays a similar role for architects: it limits the cost of a wrong guess.

### Anticorruption layers, just in time
- **Abstraction Distraction** — an antipattern where the project wires itself so closely to a library that its assumptions spread through the code.
- **Anticorruption layer** — a boundary from domain-driven design, expressed in terms of what *you* need, not the syntax of the library's API.
- Book example, a wholesale car auction on Ruby on Rails:
    1. Dealers uploaded large batches of cars with many photos, so the site needed asynchronous uploads with progress.
    2. The team resisted buying the most powerful message queue "for later". **Premature complexity is technical debt too.**
    3. They chose BackgrounDRb, a very simple queue backed by a database, and hid it behind an interface.
    4. A year later, timed sale events needed async work. A second instance was enough.
    5. In the second year, constantly updated caches and summaries exceeded its limits. The team now knew its real needs and moved to Starling.
    6. The change took one pair less than a one-week iteration.
- Three questions for the last responsible moment: must I decide now? Can I defer safely without slowing work? What is good enough now and easy to replace later?
- Do not abstract everything. Too many layers hurt understanding, and an IDE can extract an interface when the need arrives: a **Just In Time anticorruption layer**.
- Every dependency brings benefits and constraints, so check that the first outweigh the second. Rich Hickey's jibe is that developers know the benefits of everything and the trade-offs of nothing.
- *Note:* the car example put its interface in at the start, not just in time. I take the rule to be: add it early when you already expect to replace the tool, and later otherwise.

### Sacrificial architecture
- **Sacrificial architecture** (Martin Fowler) — one designed to be thrown away if the idea succeeds. Fred Brooks's earlier advice was to plan to discard the first version, because building it teaches what could not be known before.
- Book examples:
    - **eBay:** Perl scripts in 1995, C++ in 1997, Java in 2002.
    - **Twitter:** Rails gave a fast launch, then growth brought the "Fail Whale" outages and a rebuilt backend. A robust first version might have arrived after a competitor.
- Cloud hosting lowers the cost of such experiments, and anticorruption layers ease the later migration. The danger is never funding the replacement.
- **Second system syndrome** (Brooks) — a small, elegant success grows into an overloaded monster. Businesses dislike discarding working code, so systems gain and never lose.
- **Technical debt** makes bad coupling worse. Clearing old design compromises should be the first step of restructuring.
- *Note:* Brooks later withdrew "plan to throw one away" as too tied to the waterfall model, and preferred incremental building. That later view fits this book even better.

### Mitigate external change
- Every project rests on a tower of dependencies that others update.
- Book example, the **11 lines that broke the internet** (2016): after a naming dispute, a developer withdrew more than 250 JavaScript packages. One padded strings in 11 lines, and builds everywhere failed until the registry took the unprecedented step of restoring it.
- Two lessons: a dependency must justify its cost, and outsiders must not be able to break your build.
- **Treat outside changes as pull requests:**
    1. Keep third-party components in an internal repository.
    2. When an update arrives, its own pipeline builds and smoke-tests the affected applications.
    3. Accept it if it passes. Reject changes that destabilise, including sudden removals.
- Chris Ford compares transitive dependency management to the "considered harmful" moment Dijkstra gave to `goto`. The authors admit they are naming the problem, not solving it.
- Applied example (not from the books): commit the lockfile, install only from it in CI, use a caching registry proxy, and let a bot propose updates as pull requests that must pass the contract tests.
- *Note:* the book says Node.js itself relied on the package. As I understand it, the damage was to widely used tools in that ecosystem, such as Babel.

### Frameworks push, libraries pull
- Your code calls a **library**, whereas a **framework** calls your code. That inversion couples the whole application to the framework, so prefer libraries where possible.
- **Update frameworks aggressively** (push): as soon as a new version is stable and there is time. Falling more than two major versions behind becomes painful. High afferent or efferent coupling shows which dependencies count as fundamental.
- **Update libraries passively** (pull): when you need something new.
- *Note:* the passive rule is outdated where security is concerned. The authors' own Equifax story (in "Putting Evolutionary Architecture into Practice") shows why known vulnerabilities need prompt updates in any dependency.

### Version services internally
- **Version numbering** — a breaking change gets a new endpoint, often with the number in its name. Old callers keep the old one.
- **Internal resolution** — the endpoint keeps its name and works out from the caller's context which version to return. Callers stay free of version numbers, so the book prefers it.
- Either way, support **only two versions, and only temporarily**. Each one adds testing work.
- *Note:* internal resolution hides versions as well as decoupling them. Without logging who uses the old form, you cannot know when to remove it.

### Case study: half-star ratings
- PenultimateWidgets's StarRating service holds its own UI, rules, persistence and relational database, because this UI is tightly tied to the behaviour.
- The change from whole to half stars:
    1. Add a column for the extra half. This is an **additive change**, so nothing existing breaks.
    2. Add a proxy at the service boundary that returns whichever format the caller asks for. Routing becomes a mechanism for evolution.
    3. Let both forms live while dependent services move at their own pace.
    4. When the last one has moved, delete the old path. Keep the proxy only if it will serve future changes.
- *Note:* the text describes one new column, but the diagrams draw two databases and call the proxy a toggle router. The principle is the same in both.

### Fitness function–driven architecture
- **The idea:** like test-driven development, but for an architectural goal. Write the fitness function first, then design until it passes. It suits systems whose success depends on one demanding capability.
- Book example, **LMAX**:
    1. A legal change opened market trading to ordinary citizens, so the platform needed millions of transactions per second, in Java.
    2. The team first built a fitness function for transaction speed.
    3. Threads fell far short, and so did several actor-model designs.
    4. Measurement showed that business logic took a tiny share of the time. The rest was context switching.
    5. They designed input and output **disruptors**: a single thread with ring buffers. It passed six million transactions per second.
    6. The checks stayed in place and forced later changes of direction when designs conflicted with them.
- **Mechanical sympathy** — a phrase borrowed from Formula One: knowing the layers beneath your abstractions well enough to see what drives behaviour, down to the network.
- Fitness functions serve twice here: first as an aspiration, later as a guard.
- Applied example (not from the books): before designing a search API, write a load test that requires p95 below 150 ms on a realistic dataset. Compare two thin prototypes against it before choosing an index technology.

### In my own words
- Evolvability comes from structure and verification together. Either one alone is not enough.
- Existing systems should gain it step by step, through boundaries, contracts and a few large extractions.
- Freeze what does not need to vary, so that attention goes to what does.
- I cannot predict the future, but I can make decisions cheap to undo or replace.
- Dependencies are code I did not write but still have to govern.
- When one quality decides success, its test should exist before the design.

### Recall questions
- What are the five principles, and what does each prevent?
- Why does immutable infrastructure help a system evolve?
- How would LCOM guide the decision about a shared class in a migration?
- Why should frameworks and libraries follow different update policies?
- What did LMAX learn by measuring before settling on a design?

### Try this / Connect it
- List the checks your team already runs for speed, security and structure. Record them as fitness functions by dimension, and mark the gaps.
- Find every feature toggle older than three months and delete those already decided.
- Pick one external library used in many files. Decide whether replacing it is likely enough to justify an interface now.
- Take one API with several live versions, log the callers of each, and set a removal date for the oldest.
- For a meetup exercise: give groups a performance fitness function and two naive designs, and let measurement choose the winner.

### Open questions
- How should a team decide in advance when a sacrificial architecture has done its job and must be replaced?
- The chapter's summary calls code review an outdated and ineffective form of governance, yet "Putting Evolutionary Architecture into Practice" recommends it for judging evolvability. Which checks truly need a human?

## Evolutionary Architecture Pitfalls and Antipatterns

> Which common habits quietly destroy a system's ability to evolve? The chapter lists nine traps in technology, delivery and business, most of which are inappropriate coupling in disguise.

*Source: Evolutionary*

### Two kinds of bad idea
- **Antipattern** — looks good at first, proves to be a mistake later, and usually has a better alternative. It is often visible only in hindsight.
- **Pitfall** — looks good on the surface but shows itself to be a bad path almost at once.
- The nine, by area:
    - *Technical architecture:* Last 10% Trap, Vendor King, leaky abstractions, resume-driven development.
    - *Incremental change:* inappropriate governance, lack of speed to release.
    - *Business:* product customization, reporting atop the system of record, excessively long planning horizons.
- *Note:* the distinction is hard to apply. Leaky abstractions and long plans often hurt late, although the chapter calls them pitfalls.

### Antipattern: the Last 10% Trap and low code
- Book example: Neal was CTO of a consultancy building on 4GLs such as Microsoft Access. Every Access project began as a triumph and ended as a failure. He and a colleague saw why:
    1. The first **80%** of the client's wishes was quick and easy.
    2. The next **10%** was possible, but only through hacks the tool never intended.
    3. The **last 10%** could not be done, so every client was disappointed. The firm gave up its 4GLs for general-purpose languages.
- The trap returns with each wave of tools promising to remove complexity. Today's wave is **low code/no code**, from full environments to specialised orchestrators.
- Such tools are fine for specialised tasks, but oversold as a cure for everything to stakeholders who want speed.
- The advice reverses the usual trial: **evaluate the hardest problem first**, not "Hello, World". Learn what the tool cannot do while alternatives are open.
- Applied example (not from the books): before adopting a visual workflow tool, spend two days on the ugliest flow you have, with partial failure, retries and a version change while instances are running. If that works, the simple flows will.

### Antipattern: Vendor King
- **Vendor King** — an architecture built wholly around one vendor's product, so that the vendor dictates future decisions.
- Enterprise resource planning (ERP) packages are the typical case. They work if the company bends its processes to the tool and knows its limits.
- Trouble starts when a company plans to customise the package to match its business and the plug-ins cannot reach far enough.
- Evolution is restricted in two ways:
    - **Technically** — the vendor decides on persistence, infrastructure and more.
    - **In business process** — the tool cannot support the best workflow, a consequence of the Last 10% Trap.
- Most companies then adapt to the tool and grow more alike. That is harmless unless the lost difference was a **competitive advantage**.
- **Let's Stop Working and Call It a Success** — after millions are spent, neither the CTO nor the vendor will admit failure. Both declare victory with much of the promise undelivered.
- The way out: treat every product as **just another integration point** from the start, behind an **anticorruption layer** that absorbs its changes.
- Applied example (not from the books): keep billing-provider types in one adapter. The domain knows `Invoice` and `PaymentFailed`, never the vendor's field names, and an import check enforces it.

### Pitfall: leaky abstractions
- Joel Spolsky's observation is that every nontrivial abstraction leaks to some degree. A perfect one would be the thing itself.
- Abstractions are a triumph of modern software. The danger is **trusting them completely**, because they fail in surprising ways.
- The stack has grown. Around 2005 it had four parts: browser, ASP.NET, SQL Server and reporting services. A recent one adds many clients, polyglot services and databases, queues, a data lake and machine learning.
- **Primordial abstraction ooze** — a fault low in the stack climbs through the layers and appears as an obscure error in the user interface. More layers make the investigation harder. Understanding one layer below your own helps, but specialisation makes that difficult.
- The protection: find the **fragile join points**, state their invariants as fitness functions, and run them in the deployment pipeline.
- Applied example (not from the books): an ORM hides SQL until a lazy relation issues 300 queries for one page. An integration test asserting that the order list uses at most three queries catches the leak in the build.

### Pitfall: resume-driven development
- **Resume-driven development** — choosing technologies because they look good on a CV.
- Understand the problem domain first. Then choose the architecture that gives the most needed capabilities with the least damaging constraints.

### Antipattern: inappropriate governance
- Architecture reflects its environment. When operating systems, databases and application servers were expensive, **sharing resources** was sensible, and styles such as SOA flourished.
- Sharing had a hidden cost: **inadvertent coupling**. However good the isolation, contention eventually appears.
- Now containers and virtual machines cost almost nothing in money or time, so services can be isolated. Many companies still govern by the old rules.
- Forbes is quoted for the claim that every company has become a software company. The implication is that managing environments well is now a business skill: an airline's poor app will eventually hurt its results.
- Forcing one stack on everyone brings consistency and movable staff, but also **inadvertent overcomplication**. One standard database must satisfy the most demanding project, so a small service carries industrial complexity for simple needs.
- Microservices often embrace **polyglot environments**, where each team chooses its stack. The purpose is to fit the technology to the size of the problem, not to collect languages. It works best when the team owns its service fully, including operations.

### Forced decoupling through different stacks
- When services share a codebase or platform, developers are tempted to reuse, and coupling creeps in.
- Book example: Chad Fowler at Wunderlist **required** teams to use different stacks. He judged accidental coupling a bigger problem than moving people between teams.
- A milder approach is an internal platform as a service that hides technology choices behind clear interfaces.
- *Note:* the price is high for a small organisation: more security updates, more build tooling and less shared expertise. Import checks prevent much of the same coupling more cheaply.

### "Just enough" governance
- The practical middle way for large organisations is to **standardise on three stacks**, simple, intermediate and complex, and let each service's needs decide.
- Book example: PenultimateWidgets had standardised on Java and Oracle, which burdened small services. Complete freedom would have lost portable skills, so it chose:
    - **Small** — Ruby on Rails and MySQL, without strict scale or performance needs.
    - **Medium** — Go with Cassandra, MongoDB or MySQL, according to the data.
    - **Large** — Java and Oracle, which cope with varied architectural concerns.

### Pitfall: lack of speed to release
- The practices in *Continuous Delivery* are treated as given for evolutionary architecture. **Continuous deployment** is not required, but the ability to release and the ability to evolve go strongly together.
- Where the pipeline alone decides what ships, constant change becomes normal. Where each release is a ceremony, evolution struggles.
- Two measures of time:
    - **Lead time** — from idea to working software. It includes estimating and prioritising, so it is too subjective for engineering.
    - **Cycle time** — from the start of work on a feature until it runs in production. It measures engineering efficiency. Fruit flies suit genetics because their generations are short; short cycles likewise let architecture evolve sooner.
- The book writes `v ∝ c`: the speed of evolution depends on cycle time. A system cannot evolve faster than it can be released.
- *Note:* taken literally the formula is upside down, since a longer cycle would mean faster evolution. The prose clearly means the inverse, `v ∝ 1/c`.

### Cycle time as a fitness function
- It is an excellent **atomic, process-based** fitness function. What it protects is time to market.
- Book example:
    1. An automated pipeline achieves a three-hour cycle.
    2. Added checks and integration points slowly lengthen it.
    3. An alarm is set at four hours.
    4. When it fires, the team chooses: restructure the pipeline, or accept four hours.
- Without the alarm, teams make that choice by not noticing. The threshold creates a **last responsible moment**, a planned point for reconsidering a decision.
- Fitness functions can therefore cover project metrics as well as code, and fast cycles make hypothesis-driven development possible.

### Pitfall: product customization
- Sales would like endlessly adaptable software. Three techniques, each with a cost:
    - **Unique build per customer** — special versions on tight deadlines, tracked with branches and tags.
    - **Permanent feature toggles** — separate variants for clients, or a "freemium" edition with paid unlocks.
    - **Product-driven customization** — options in the user interface, which need the same care as any other feature.
- Toggles and options multiply the possible paths, and with them the tests and fitness functions needed.
- The advice is not to refuse customisation, but to **estimate its cost honestly**.

### Pitfall: excessively long planning horizons
- Budgeting demands early assumptions. The longer the horizon without review, the more decisions are made with **the least information**.
- The mechanism:
    1. Teams research, mostly by reading, to confirm assumptions.
    2. Today's "best in class" becomes the foundation before any code is written or users respond.
    3. The effort creates attachment, even if the assumption is false within six months.
- **Sunk cost fallacy** — the more invested, the harder it is to abandon.
- **Irrational artifact attachment** — the same bias towards a plan or document, defended against the evidence because it took work to make.
- Remedies: keep options open, break large programmes into small early deliverables that test both architecture and infrastructure, and avoid technologies with heavy up-front costs before user feedback confirms the fit.
- Applied example (not from the books): begin a six-month migration by moving one low-risk endpoint to production in two weeks. Write down in advance what result would make you stop.

### In my own words
- Most traps begin with a real benefit: speed, reuse, consistency or a sale. The bill comes as coupling.
- Test a tool where it is weakest, before it sits at the centre of the system.
- Right decisions expire, so schedule their review.
- Governance should fit today's costs, not those of the time when servers were precious.

### Recall questions
- How do antipatterns and pitfalls differ?
- Why should a low-code tool be evaluated with the hardest problem?
- How did PenultimateWidgets free its teams from the shared grid component?
- Why do the authors prefer cycle time to lead time?
- How does direct reporting access defeat a layered architecture, and what replaces it?

### Try this / Connect it
- List your three most widely used shared packages. For each, note how long the last requested change took.
- Search the codebase for a vendor's type names. Each hit outside the adapter is a small step towards a Vendor King.
- Measure your current cycle time and set an alarm slightly above it.

## Architectural Intersections

> What must an architecture line up with in order to work in practice? A well-chosen style still fails if code, infrastructure, data, teams or the business pull in another direction.

*Source: Fundamentals*

### Nine alignments to check
| **Intersection** | Question to ask |
|---|---|
| Implementation | Does the code honour the operational goals, structure and constraints? |
| Infrastructure | Can the deployment deliver the promised scalability, availability and so on? |
| Data topologies | Do the database layout and type suit the style? |
| Engineering practices | Do building, testing and releasing match the style? |
| Team topologies | Does team structure mirror the architecture? |
| Systems integration | How do the systems it depends on affect it? |
| Enterprise | Does it follow the organisation's standards? |
| Business environment | Does it fit where the company is heading? |
| Generative AI | How do language models change the design and the work? |

### Implementation: operational concerns
- "That's an implementation detail" is, the authors joke, an architect's second most common reply after "it depends". It is often the reason an architecture fails.
- Book example: an order-entry system for several thousand to 500,000 concurrent customers.
    - The architect picks microservices for scalability and elasticity.
    - Order Placement cannot read the inventory database directly, so it calls the Inventory service synchronously. That couples the services and slows responses.
    - The developers add an **in-memory replicated cache** (Apache Ignite and Hazelcast are products of this kind). Inventory holds the writable copy; every Order Placement instance holds a read-only one.
    - Coupling falls and responsiveness improves.
    - As load grows, more instances each need cache memory. At about 80,000 customers the virtual machines run out of memory and the system crashes.
- Both sides decided sensibly but for different goals: the architect for scale, the developers for responsiveness and decoupling.
- Applied example (not from the books): put the driving characteristic in the ticket. "Must hold at 500,000 users; report memory per instance" would have prompted a load test before release.

### Implementation: structural integrity
- Directories or namespaces should mirror the **logical components**. Without guidance, developers create folders as they please, and the system becomes harder to maintain, test, deploy and evolve.
- Book example: two versions of a ticketing system.
    - In the ungoverned one, dependencies cross in every direction, ticket logic is scattered, and many components depend on a shared ticket-state component.
    - In the governed one, Ticketing, Customer Survey and Customer are cohesive groups, with a single dependency between the first two.
- Automated governance tools include ArchUnit (Java), ArchUnitNet and NetArchTest (.NET), PyTestArch (Python) and TSArch (TypeScript and JavaScript). They need communication alongside them.
- Applied example (not from the books): a test that fails when anything under `billing/` imports from `tickets/internal/` catches drift in the pull request. It is especially useful when AI assistants write code, because they copy whatever pattern they see nearby.

### Implementation: architectural constraints
- **Constraint** — a restriction the architecture needs to reach its goals, such as REST-only communication or a particular database type.
- Book example: a small budget, a tight deadline and frequent database changes point to a layered architecture.
    - It works only under two constraints: all database logic stays in the persistence layer, and the presentation layer passes through every layer, even for simple queries.
    - UI developers bypass this for speed. Backend developers merge business and database logic for convenience.
    - Now a schema change touches every layer, and the business goal is missed.
- Tools can enforce constraints like these too.
- *Note:* the claim is a little optimistic. Closed layers contain a renamed column, but a new business field usually still travels through every layer.

### Infrastructure: a capability is not a guarantee
- An architecture that *can* scale will not do so unless the infrastructure lets it. The authors have often seen architects and developers blamed for what was really a mismatch between the two.
- How the relationship evolved:
    - In the 1990s and 2000s operations were often outsourced under formal service-level agreements, so architects designed defensively and built scale and elasticity into the software. Space-based architecture is an example, while orchestration-driven SOA needed elaborate tools for the same ends. The systems became far more complex.
    - The creators of microservices concluded that operations people handle operational concerns best. Working together simplified the design and helped lay the foundations of **DevOps**.
- The authors consider this intersection still problematic for most companies.

### Pets.com and elastic scale
- Book example: the online pet shop appeared around 1998 and became famous for its sock-puppet mascot.
    - Money apparently went to marketing over infrastructure.
    - Orders surged, the site slowed, transactions were lost and deliveries ran late.
    - It closed soon after a disastrous Christmas, and the mascot was its last valuable asset.
- It lacked **elastic scale**, the ability to add instances on demand, which cloud providers now sell as a commodity.
- The lesson is that too much success can kill a business.
- *Note:* this is a neat story, but infrastructure was hardly the only cause. The company is also widely remembered for poor unit economics, which more servers would not have fixed.

### Cloud does not remove the problem
- Spreading services across regions or availability zones can cancel the performance and data-integrity benefits of replicated or distributed caches.
- Placing services, containers or Kubernetes Pods on one virtual machine makes them faster but harms scalability, fault tolerance, availability and elasticity.
- Applied example (not from the books): three replicas of a service on the same homelab node look redundant until that node restarts. Anti-affinity rules turn the intended availability into a real one.

### Engineering practices: separate from process
- **Process** — how teams are formed, run meetings and organise work.
- **Engineering practices** — techniques that do not depend on a process. The book lists Extreme Programming, continuous integration, continuous delivery and test-driven development.
- Software lacks the predictive power of civil engineering. Estimation is its weak spot because development is exploratory and full of unknowns.
- Process still has some effect: iterative work suits architecture better than Waterfall. Agile feedback loops help when migrating between styles, using the **Strangler Pattern** and feature toggles.
- Practices must match the style. Microservices assume automated provisioning, testing and deployment, so manual processes and few tests will probably sink them.
- *Note:* the chapter first lists Extreme Programming among Agile methodologies, then as a practice independent of process. It contains both.

### Systems integration
- When calling another system, ask whether it is available and whether it scales and performs as well as the caller needs.
- Consider four matters: **protocols**, **contracts**, **compatible characteristics** and whether each system keeps its own **architectural quantum**.
- Neglect creates static and dynamic coupling that limits scale, responsiveness and agility.
- Applied example (not from the books): an API that must answer in 200 ms cannot synchronously depend on a partner service that takes two seconds. Queue the work, cache the answer or renegotiate the promise.

### The enterprise
- Organisations set standards for security, platforms, technologies, documentation and diagrams.
- A solution that ignores them may be technically effective and still be scrapped as a **"one-off"**.
- Applied example (not from the books): choosing a database outside the company's supported list means owning its patching and on-call support. Seek an exception, with reasons, before building.

### The business environment
- **Domain-to-architecture isomorphism** — here, the architecture's shape matches the company's position and direction.
    - Severe cost-cutting does not fit microservices or space-based architecture, which are expensive to build and maintain.
    - Rapid growth through mergers and acquisitions does not fit monoliths that cannot adapt.
- Applied example (not from the books): an investor reads a company's strategy before judging its spending. An architect can do the same: ask whether the firm is cutting, expanding or searching for its market before proposing a platform.
- *Note:* the monolith claim is too broad. The book itself presents some monolithic styles, such as the modular monolith, as well organised around domains.

### Designing for the unknown
- Donald Rumsfeld's distinction separates what we know, what we know we lack, and **unknown unknowns**, which we do not even realise we lack.
- The last group defeats **Big Design Up Front**, since nobody can design for what they cannot foresee.
- Mark Richards's conclusion: "All architectures become iterative because of unknown unknowns."
- Helpful responses are evolutionary and iterative architecture, plus portability, scalability, evolvability and adaptability.
- **Residuality theory** — Barry O'Reilly's approach in *Residues*. Business changes are **stressors** and the architectural responses are **residues**. With enough residues, the system may reach a critical state in which it also withstands changes nobody predicted. The authors find it interesting and are watching it.

### Generative AI inside the architecture
- Put language models behind abstraction and modular boundaries so that one can replace another quickly. Allow for **guardrails** and **evals**, which measure and compare results.
- Book example: a job-search company anonymises résumés to reduce bias.
    - A model can do this work, but may remove too much or leave demographic clues behind.
    - The architecture must collect samples and metrics and compare models. Langfuse is one tool for such observability.
- Applied example (not from the books): define a `redactResume` interface, keep 200 labelled samples in the repository and run them against each candidate model in the pipeline. An eval is then a fitness function for a probabilistic component.
- *Note:* swapping models is rarely as simple as swapping an adapter, because prompts and failure modes differ. The eval set is what makes replacement practical.

### Generative AI as the architect's assistant
- Models do well on narrow, deterministic coding tasks, such as generating a four-digit PIN without repeated digits.
- For architects, the book considers prompts about four topics: risk assessment, risk mitigation, antipatterns and decisions.
- In early 2025 the authors had little success, particularly when asking which style fits a situation. Models have **knowledge** but lack the **wisdom** to weigh context, and explaining all that context may take longer than deciding yourself.
- Promising uses:
    - Thoughtworks Haiven reads an architecture diagram, describes it and answers questions about bottlenecks or problems.
    - Models can turn a PlantUML diagram or pseudolanguage description into executable ArchUnit rules.
- *Note:* the authors themselves expected rapid change, so treat this verdict as dated. The durable point is to ask a model for missed trade-offs and counter-arguments while keeping the decision with someone accountable.

### In my own words
- A style offers potential; its surroundings decide whether that potential is realised.
- Good local decisions can still conflict if people optimise for different characteristics.
- Tests can guard structure and constraints, but teams, operations and business fit require conversation.
- Alignment expires, so check it again when anything around the system changes.

### Recall questions
- How can you keep the code's structure aligned with the logical architecture?
- Why must architecture and infrastructure be aligned? Use Pets.com or a cloud placement choice as an example.
- When would a team's organisation conflict with its architecture?
- Why should an architect care about systems they only call? Describe one possible mismatch, and do the same for an enterprise standard.
- What is domain-to-architecture isomorphism, and which business situations rule out which styles?

### Try this / Connect it
- Rate one system red, amber or green on all nine intersections and investigate the worst.
- Add one structural test with the tool for your platform, starting with a rule that people already believe is followed.
- For a recent feature, count the teams, services and databases it touched. Compare that with what the architecture promised.
- Ask a model to criticise a past decision, first without context and then with your decision record. Note what the context changed.

# People

Teams, leadership and the organisation around them, which decide whether any of this survives.

## Making Teams Effective

> How does an architect help a development team build the intended architecture without smothering or abandoning it? A design has no value until a team implements it correctly, so guiding the team belongs to the architect's job.

*Source: Fundamentals*

### Break the wall between architect and developer
- In the traditional split, architects derive characteristics, choose styles and define components. Developers then produce class designs, screens and code.
- The flaw is the **one-way arrow** crossing a barrier between them:
    - architectural decisions may never reach the developers;
    - changes the developers make rarely return to the architect.
- The alternative is a **two-way relationship** in one virtual team, which also gives the architect room to lead and mentor.
- Architecture now evolves with almost every iteration, so a single handoff cannot keep up.
- Applied example (not from the books): an architect who reviews one pull request a day in each affected service learns where the design hurts long before a quarterly review would reveal it.

### Constraints form a room
- An architect's constraints create the **"room"** in which developers work.
    - **Too small**: tools, libraries and practices are out of reach. People become frustrated and leave.
    - **Too large**: developers must do the architect's job, run endless proofs of concept and lose productivity in confusion.
    - **Right size**: the team has the guidance it needs and freedom within it.
- Applied example (not from the books): "Services expose HTTP APIs described by an OpenAPI contract; internals are yours" is a room. "Use this folder layout, this mapper and this mocking library" is a cupboard.

### Three architect personalities
- The authors admit that this is a deliberate generalisation.

| Personality | Boundaries | Typical result |
|---|---|---|
| **Control freak** | Tight | Frustration and lost respect |
| **Armchair** | Loose | Confusion and low velocity |
| **Effective** | Appropriate | A supported, productive team |

### The control-freak architect
- Decisions are too fine-grained: banned libraries, rules on naming, class design and method length, even pseudocode for others to type in.
- New architects are most at risk, because choosing classes and patterns used to be their job.
- Book example: a Reference Manager component for static data such as product and warehouse codes.
    - The architect should identify the component, define its core operations (get, set, reload cache, notify on update) and state who interacts with it.
    - Prescribing a parallel loader with a particular cache structure goes too far. It may work, but internal design belongs to the developer.
- Occasionally a complex project or inexperienced team does justify tight control.

### The armchair architect
- This architect has not coded for years, ignores implementation consequences, and moves on once the first diagrams are done.
- Some are simply out of their depth. Coding ability is hard to fake; drawing boxes is easy to fake.
- Book example: a stock-trading architecture consisting of two boxes, a trading system and a compliance engine. It is not wrong, only too abstract to help anyone.
- Warning signs:
    - no time, or no wish, to be with the implementing team;
    - weak grasp of the domain, the business problem or the technology;
    - too little hands-on development experience;
    - no thought for complexity, maintenance and testing implications.
- It usually happens through being spread too thin. The cure is to get closer to the project's technology and domain.

### The effective architect
- Sets suitable boundaries, supplies the right tools, removes roadblocks and watches how people work together.
- This depends on earned respect and close collaboration as much as technical skill.

### Elastic leadership: five factors for involvement
- **Elastic Leadership** — adjusting involvement to what the team needs. The idea comes from Roy Osherove; the authors adapt it to architecture.

| Factor | More involvement when | Less involvement when |
|---|---|---|
| **Team familiarity** | Members are new to one another; cliques may form | They know each other and self-organise |
| **Team size** | Large (over 12) | Small (5 or fewer) |
| **Overall experience** | Many juniors, who need mentoring | Mostly seniors, who need a facilitator |
| **Project complexity** | High | Low |
| **Project duration** | Long (about two years) | Short (about two months) |

- Judge technical and domain experience separately when the domain is difficult.
- Duration looks backwards at first. The authors' reasoning is that a short project already carries urgency and control would delay it, whereas a long one lets people relax and postpone the hard work.
- *Note:* the picture of developers on long projects taking long lunches is a weak argument. A better one is that long projects accumulate more decisions, turnover and structural drift.

### Scoring the five factors
- Each factor scores +20 (more involvement) or -20 (less), so the total runs from -100, the armchair extreme, to +100, the control-freak extreme.

| Factor | Scenario 1 | Scenario 2 |
|---|---|---|
| Familiarity | New members: +20 | Know each other: -20 |
| Size | 4 people: -20 | 12 people: +20 |
| Experience | All experienced: -20 | Mostly junior: +20 |
| Complexity | Relatively simple: -20 | High: +20 |
| Duration | 2 months: -20 | 6 months: -20 |
| **Total** | **-60** | **+20** |
| Meaning | Answer questions, keep on track, otherwise stay out | Coach and mentor daily without disrupting |

- Reassess throughout the project, and weight the factors if one matters more.
- *Note:* the second scenario bends the chapter's own definitions. Twelve people counts as large although "big" was defined as more than 12, and six months scores as short although it was called average. A zero for middling values would be more honest.
- Applied example (not from the books): five seniors who have worked together for years begin a complex 18-month migration. That gives -20, -20, -20, +20, +20 = -20: facilitate, but stay available for the hard parts.

### Warning sign: process loss
- **Process loss** — the gap between a group's combined potential and what it actually delivers. The book equates it with **Brooks's Law**, that adding people makes a project take longer.
- Symptom: frequent merge conflicts, which suggest people are working on the same code.
- Remedy: find parallel work streams. If a manager wants to add someone and no such stream exists, warn them that the addition may hurt.
- *Note:* the attribution is loose. Brooks wrote specifically about adding people to a *late* project, and the term "process loss" is generally credited to the psychologist Ivan Steiner.

### Warning sign: pluralistic ignorance
- **Pluralistic ignorance** — people privately reject an idea but agree in public, assuming they have missed something obvious.
- Book example: a large group favours messaging between two remote services. One person sees that a firewall makes it impractical, doubts themselves and agrees. A smaller group might have heard the objection and chosen REST.
- Andersen's "The Emperor's New Clothes" is the familiar illustration: everyone praises invisible clothes until a child speaks plainly.
- The architect should watch faces and body language, invite the sceptic to speak and back them for doing so, even if they turn out to be wrong.
- Applied example (not from the books): have everyone write down one risk before discussing a design. Doubts then surface before the group forms a consensus.

### Warning sign: diffusion of responsibility
- **Diffusion of responsibility** — as a group grows, each person assumes someone else is dealing with it.
- Book example: a motorist stranded on a quiet country road will probably be helped. On a busy city highway thousands may drive past, each supposing help has been called.
- Symptoms in a team: unclear ownership and dropped work.
- Applied example (not from the books): a failing nightly test suite that "everybody" monitors stays red for weeks. A named weekly rota fixes that.

### Why checklists work, and when they do not
- Pilots use them however experienced they are, because one missed setting can be fatal. Atul Gawande's *The Checklist Manifesto* reports infection rates close to zero in hospitals that used surgical checklists.
- **Good candidates**: tasks with no fixed order or dependencies, where steps are often skipped or done wrong.
- **Poor candidates**: dependent procedures, and simple routines already done without error.
- Book example of a bad one: creating a database table by defining columns, filling in a form, getting permission, submitting it and verifying the table. Each step depends on an earlier one, so it is a procedure.
- Keep checklists few and short. The **Law of Diminishing Returns** applies: the more there are, the less they are used.
- Automate whatever can be automated and remove it from the list.
- State the obvious, since obvious things are what people miss.
- *Note:* the rule against ordered steps is stricter than practice elsewhere; pilots' own checklists are often sequential. The useful test is whether forgetting is the main risk.

### Getting people to use them: the Hawthorne effect
- The common failure is ticking every box without doing the work.
- First, explain the reasons, share Gawande's book and let the team decide what belongs on each list. Ownership helps.
- As a last resort, use the **Hawthorne effect**: people behave differently when they believe they are observed. Announce that lists will be verified, then spot-check occasionally.
- *Note:* the book compares this to dummy cameras. Overstating how much you check could damage the very trust the chapter wants to build; openly announced spot-checks achieve the same end.

### Checklist 1: developer code completion
- Provides a shared **definition of done**.
- Contents: standards that tools do not cover, commonly overlooked items such as swallowed exceptions, project-specific standards and special team instructions.
- The book's sample has seven items: clean up and format code; run the custom source validator; confirm audit logging on updates; find absorbed exceptions; turn hardcoded values into constants; confirm only public methods call `setFailure()`; add the `@ServiceEntrypoint` annotation to the service API class.
- Review it for automation. The `setFailure()` rule is easy for a code-scanning tool, while the authors think the annotation check may not be feasible.
- *Note:* today formatting belongs in a commit hook or build step, and an architecture test can often check annotations too if API classes follow a convention.

### Checklist 2: unit and functional testing
- Usually the longest list, because it collects the unusual cases that developers forget. The goal is code that is essentially ready for production.
- Typical items: special characters, minimum and maximum values, extreme cases and missing fields.
- When QA finds a defect, add its test case. Automate items where possible and remove them.
- It shows developers where to start and helps bridge separate development and testing teams, leaving testers free for business scenarios.
- Applied example (not from the books): an API list might include an empty array, a duplicate request with the same idempotency key, an expired token and a date at a time-zone boundary. The list also makes a good prompt for AI-generated tests.

### Checklist 3: software release
- The most volatile list, since each failed build or deployment adds a lesson.
- Typical items: server or external configuration changes, newly added third-party libraries, and database updates with their migration scripts.
- After a failure, find the root cause and add an entry so that it is checked next time.

### Guide choices through design principles
- Book example: the **layered stack**, meaning the third-party libraries an application is built from. Ask two questions of any proposed library:
    - Does it overlap with something the system already has?
    - What justifies it, both technically and for the business?
- The first avoids duplicate functionality. The second teaches developers to think about business value.

### The Scala enthusiast
- One developer's push for Scala became so disruptive that two key colleagues planned to leave.
- The architect offered support in return for a business justification of the training and rewriting costs.
- The next day the enthusiast came back thankful. The technical advantages were real, but none had business value, and they had seen the harm they were causing.
- They became one of the team's most helpful members, and both colleagues stayed.
- The lesson: a fair question can persuade better than a refusal.

### Make decision rights visible
| Library category | Examples | Who decides |
|---|---|---|
| **Special purpose** | PDF rendering, barcode scanning | Developer |
| **General purpose** | Wrappers over the language API, such as Apache Commons and Guava | Developer analyses and recommends; architect approves |
| **Framework** | Hibernate for persistence, Spring for inversion of control | Architect alone |

- The more invasive the library, the higher the decision goes. Frameworks shape a whole layer, so they are hardest to remove.
- *Note:* telling developers not even to analyse frameworks sits awkwardly with the chapter's call for collaboration. The architect can hold the final say while the team contributes evidence.
- Applied example (not from the books): in a TypeScript service, a QR-code package is a developer's choice, a general utility library needs approval, and moving from Express to NestJS is architectural.

### Whose job is this?
- Some would leave team effectiveness to development or project managers. The authors strongly disagree: technical guidance puts the architect close enough to see team dynamics and improve them.

### In my own words
- Developers need boundaries that are clear and no tighter than necessary.
- The right amount of involvement depends on the team and project, and it changes over time.
- A growing team loses output through collisions, silence and unclear ownership.
- Checklists guard against forgetting; automation is better still.
- Explaining who decides what, and why, prevents many arguments.

### Recall questions
- Name the three architect personalities and the boundaries each creates.
- What five factors determine how involved to be, and why does a longer project call for more?
- Which three signs suggest that a team has become too big? Give a symptom of each.
- Name three useful checklists. Which kinds of task should not become one?
- Who decides on each of the three library categories?

### Try this / Connect it
- Score your current team on the five factors and compare the result with how the architect or tech lead behaves.
- Take your pull-request template, remove what the pipeline already checks, and add the causes of your last three escaped defects.
- Draw a decision-rights table for dependencies and agree it with the team.
- Reuse the room idea for coding agents: state the constraints and checks, then leave the internals open.

### Open questions
- If five factors carry unequal weight, what evidence would tell a team how to weight them?

## Negotiation and Leadership Skills

> How does an architect win agreement and lead people, often without formal authority? Since almost every architectural decision will be challenged, trade-off analysis only matters if others can be brought along.

*Source: Fundamentals*

### Why negotiation comes with the job
- Objections come from three sides: developers who think they know better, fellow architects with another approach, and stakeholders worried about cost or time.
- The skill grows through years of practice and mistakes. For more depth the authors suggest Tanya Reilly's *The Staff Engineer's Path* and *Getting to Yes* by Fisher, Ury and Patton.

### Scenario: the executive who wants five nines
- Book example: Parker, a senior vice president and project sponsor, demands 99.999% availability for a global trading system.
    - Trading pauses for two hours between global markets, so the architect judges 99.9% sufficient.
    - Parker dislikes being corrected and overestimates their own technical knowledge.
    - The aim is to change the requirement without condescension, while staying alert to the chance that you are the one who is wrong.

### Technique 1: decode buzzwords
- Exaggerated phrases are poor specifications but good clues to real concerns.

| Phrase | Likely concern |
|---|---|
| "I needed it yesterday" | Time to market |
| "Lightning fast" | Performance |
| "Zero downtime" | Availability |

- Applied example (not from the books): "The tests must be bulletproof" probably means "last month's incident embarrassed us". Ask about the incident before proposing a coverage target.

### Technique 2: gather information, then translate the nines
- Learn as much as you can beforehand. Parker may not know what five nines means in practice.

| Availability | Downtime per year | Average per day |
|---|---|---|
| 90% | 36 days 12 hours | 2.4 hours |
| 99% | 87 hours 46 minutes | 14 minutes |
| 99.9% | 8 hours 46 minutes | 86 seconds |
| 99.99% | 52 minutes 33 seconds | 7 seconds |
| 99.999% | 5 minutes 35 seconds (as printed) | 1 second |
| 99.9999% | 31.5 seconds | 86 milliseconds |

- The approach: acknowledge the concern first, then replace the "nines" with hours and minutes of unplanned downtime. "About 86 seconds a day" can be discussed sensibly.
- *Note:* the five-nines row should be about 5 minutes 15 seconds a year.
- *Note:* the daily average also flatters three nines. Outages do not arrive in neat daily slices, and one eight-hour failure during trading would fit the yearly budget. The two-hour gap helps with planned maintenance, not with unplanned failure. Parker deserves to hear that.

### Technique 3: divide and conquer
- Ask which part of the system truly needs the extreme requirement. This shrinks both the expensive work and the argument.
- The book borrows the idea from Sun Tzu's advice in *The Art of War* to split an opponent's united forces.
- Applied example (not from the books): order submission may need very high availability while reporting, search and account settings can tolerate far less. Each then gets its own target.
- *Note:* the military analogy is the wrong attitude towards a sponsor. What you divide is the requirement, not the people.

### Technique 4: keep cost and time for last
- Opening with "too expensive" or "no time" starts the discussion badly. Try the justifications that matter more to the other person first.
- *Note:* this is good advice on tone but easy to take too far. Cost is one of the trade-offs, and hiding it until the end could look evasive to a budget holder.

### With other architects: demonstration defeats discussion
- Book example: you favour asynchronous messaging between services for performance and scalability. Addison insists that REST is always faster and scales as well, citing a web search and a generative AI answer.
    - Pulling rank would deepen the hostility and affect the development team.
    - Instead, compare both options in a production-like environment and show the results.
- Evidence from your own environment beats generic claims, because each environment differs.
- Stay calm and do not make it personal. If the discussion heats up, stop and return to it later.
- Applied example (not from the books): rather than debate two database drivers, run the same load test against both with realistic payloads and publish the script so the other side can challenge it.
- *Note:* a demonstration should be able to prove you wrong too. The book frames it as a way to persuade Addison, but a fair test may favour REST.

### With developers: justify, do not dictate
- The **Ivory Tower architecture** antipattern — handing down orders without listening. Respect disappears first, and team dynamics may follow.
- Book example, two versions of the same rule:
    - "You must go through the business layer" provokes a counter-argument about speed.
    - Explaining that change control matters most, and that layers are therefore closed, leads to a useful question: how can simple queries be made fast enough?
- Two things changed:
    - The **reason came first**. People often stop listening once they hear something they dislike.
    - "This means" replaced "you must", turning an order into a consequence.
- Applied example (not from the books): "Because clients cache responses for a day, removing a field breaks them silently. So we add a new version instead" works better in a review than "never remove fields".

### With developers: let them reach the answer
- Book example: Framework Y fails the security requirements, so you choose Framework X. A developer still wants Y.
    - Offer to adopt Y if they can show how it meets the requirements.
    - If they fail, they understand the decision first-hand and support it.
    - If they succeed, you have corrected your mistake and have a better solution.
- Either outcome is a gain, provided the offer is sincere.

### Leadership is half the role
- The authors estimate that about 50% of being an effective architect is people skill, including facilitation and leadership.

### Essential versus accidental complexity
- **Essential complexity** — the problem itself is hard. An example is six nines, with around 86 milliseconds of unplanned downtime a day.
- **Accidental complexity** — we made the problem hard ourselves.
- Book example: an almost unreadable map of information flows in a large global bank's backend systems. Nobody can say whether the system needs to be so complex, because the architect has obscured it.
- Motives include proving one's worth, staying involved in every decision and protecting one's job. The price is lost respect.
- Neal Ford compares developers' attraction to complexity to moths and a flame.
- Applied example (not from the books): a plug-in system with one plug-in, or a message broker between two functions in one process, is a likely candidate for removal.

### The 4 Cs of architecture
- **Communication, collaboration, clear, concise** — four mutually reinforcing qualities that help prevent accidental complexity and make the architect someone people turn to.
- They have nothing to do with the C4 diagramming model.

### Pragmatic, yet visionary
- **Visionary** — plans strategically so the architecture stays valid and useful. Taken too far, it yields designs nobody can build or understand.
- **Pragmatic** — accounts for five realities: budget, time, team skills, the trade-offs of each decision and technical limits.
- Book example: concurrent load rises sharply for unknown reasons.
    - The visionary proposes splitting the databases and building a **data mesh**, meaning distributed, domain-partitioned databases that separate analytical from transactional data.
    - The pragmatist asks whether the company has done this before, what it costs and whether it would solve the problem.
    - A practical start is to find the bottleneck and perhaps cache data if the database is responsible.
- Business people value vision that fits their constraints; developers value designs they can implement.

### Lead by example, not by title
- Book example: a remote captain orders soldiers up a hill. They hesitate, look to their sergeant and move only when he nods. Rank does not create trust.
- Gerald Weinberg's saying supports this: every problem is ultimately about people.
- Dismissing one suggestion as dumb in a production incident silences everyone in the room.

### Turn commands into questions
- Book example: a team asks how to fix a performance problem.
    - "What you need to do is use a cache" meets resistance.
    - "Have you considered using a cache?" invites the developer to ask for more.
- The question returns control to the developer. The architect should also privately coach team members who speak in demanding or condescending ways.
- *Note:* this works only when "no, because..." is an acceptable answer. Otherwise it is an order in disguise.

### Turn a request into a favour
- Book example: the payment service must be split by payment type (store credit, credit card, PayPal, gift card and reward points) during a busy iteration.
    - A demand is refused, although it comes with a technical justification.
    - The second attempt uses Sridhar's name, admits the architect left it too late and asks for help. He agrees.
- It relies on two things: using a person's name, and the human wish to help.
- *Note:* the technique is risky if used often. Splitting one service into five is substantial work, and a favour hides it from planning. The honest version owns the mistake and also asks what should drop out of the iteration.

### Names, handshakes and boundaries
- Use names and proper pronouns, repeat a new name back and practise the pronunciation until it is right.
- For first or occasional meetings, offer a firm handshake of two or three seconds with eye contact. Daily handshakes with everyone are awkward.
- Customs differ. In Japan, for example, people bow.
- Avoid hugs at work, which can cause discomfort or amount to harassment.
- *Note:* the claim that looking away shows disrespect is too general. Eye contact varies with culture, neurotype and disability.

### Become the go-to person
- Offer help with technical problems without waiting for a title.
- Notice when someone seems troubled. The book suggests inviting them for coffee, and backing off if the signals say so.
- Host occasional **lunch-and-learn** sessions. They share knowledge, build mentoring and speaking skills, and establish you as a leader.
- Applied example (not from the books): a 30-minute session refactoring one painful test from your own codebase is easier to prepare and more useful than a broad lecture on testing.

### Take control of meetings
- **Meetings imposed on you**:
    - ask why you are needed and request the agenda in advance;
    - read the notes if you are only being kept informed;
    - attend only the relevant part;
    - go in place of the developers or tech lead so that they can keep working.
- **Meetings you impose**:
    - keep them to a minimum, with an agenda you follow;
    - ask whether the meeting matters more than the work it interrupts, and whether an email would do;
    - schedule them first thing, right after lunch or late in the day.
- The reason is **flow**, Mihaly Csikszentmihalyi's term for full absorption in a problem, when hours feel like minutes.
- *Note:* the authors offer the same three time slots for informal contact with the team. In practice the two compete.

### Be present
- On site, sit with the team. A distant cubicle tells people not to disturb you. If you cannot sit there, walk around and set aside time for questions and coaching.
- Visit other stakeholders briefly as well, such as the head of operations.
- Remote work makes this harder. The book points to Part 4 of Jacqui Read's *Communication Patterns*.
- Applied example (not from the books): remote architects can hold open office hours twice a week and answer design questions in a public channel, so that the reasoning stays searchable.
- The chapter closes with Theodore Roosevelt's view that getting along with people is the main ingredient of success.

### In my own words
- Find the concern behind the demand, then express it in numbers that both sides understand.
- Narrow a difficult requirement to the place where it matters.
- Give reasons before rules, and evidence before opinions.
- Lead through help, respect and simplicity; a title is weak currency.
- Protect other people's concentration as carefully as your own calendar.

### Recall questions
- Why is negotiation so central to an architect's work?
- A stakeholder wants five nines but needs three. Which techniques would you use, and in what order?
- What does "I needed it yesterday" reveal?
- Why does demonstration defeat discussion? How does divide and conquer apply to a characteristic such as performance?
- List the 4 Cs, explain why an architect must be both pragmatic and visionary, and name three ways to reduce meetings.

### Try this / Connect it
- Rewrite your last three "you must" review comments with the reason first.
- Take one availability or latency target and express it as minutes, requests or money lost in a realistic failure.
- In your next technical disagreement, agree the experiment and what result would change each person's mind before running it.
- Decline or shorten one recurring meeting this week by asking for its agenda.

### Open questions
- Where is the line between skilful persuasion and manipulation? The favour technique and the framework challenge both depend on sincerity, which the chapter does not discuss.

## Putting Evolutionary Architecture into Practice

> What must change in teams, budgets and governance for these ideas to work, where should you begin, and when should you not bother? This chapter moves from technique to organisation and tests the book's main idea against business reality.

### Team topologies
*Source: Fundamentals*

- **Domain-partitioned teams** are cross-functional and own an area from UI to database.
- **Technically partitioned teams** specialise: UI, backend, shared services and database teams suit layered architecture. Business-function and data-synchronisation teams suit space-based architecture.
- Mismatch makes even simple changes a struggle.
- Applied example (not from the books): with microservices split by domain but teams split into frontend, backend and database, adding one checkout field needs three backlogs. Either the teams or the architecture should move.

### Cross-functional teams, role by role
*Source: Evolutionary*

- A domain team holds every role needed to design, build and deploy its service. The aim is to remove operational friction.
- What changes for each of the eight roles:
    - **Architecture:** remove coupling that blocks incremental change. This does not require microservices; a **well-designed modular monolith** may do equally well if built for it.
    - **Business analysts:** sit with the team and give fast feedback on complex rules.
    - **Data:** handle new questions of granularity, transactions and systems of record.
    - **Developers:** become more T-shaped, or full-stack.
    - **Designers:** work with their team, and also with other designers to keep the product consistent.
    - **Operations:** automate provisioning and deployment. Component modularity and operational modularity are not the same thing.
    - **Product managers:** spend less time coordinating technical teams, and more with other PMs and stakeholders.
    - **Testing:** learn integration testing across domains, including environments and contracts.
- Scarce specialists can rotate between teams if there are not enough for each.
- Layers can survive inside a domain. Microservices reverse the old arrangement by placing the technical architecture within the domain.

### Ownership and small groups
*Source: Evolutionary*

- **Two-pizza teams** (Amazon) — no team larger than two large pizzas can feed. The reason is communication, not food. Each team also runs what it builds.
- The authors link this to human nature: sports teams and early hunting parties also had about ten members.
- Book example: a developer's old code fails at night. In a silo, someone in operations fixes it and the author may never know. In a cross-functional team, the author meets a tired colleague in the morning and learns from it.
- *Note:* the evolutionary argument is more decoration than evidence. The case for direct feedback stands without it.

### Automation can create the people you lack
*Source: Evolutionary*

- Book example, a hosted-service company:
    1. A dozen development teams waited on one operations group for servers and databases.
    2. The manager lent each project an operations person one day a week. It worked, but he could not sustain it.
    3. Much of the group's manual work was **accidental complexity**: misconfigured machines and a mixture of vendors.
    4. They catalogued everything and automated provisioning with Puppet.
    5. The same staff could now give every project a permanent operations engineer and still run the automated infrastructure.
- Nobody was hired, and roles barely changed.

### Product over project
*Source: Evolutionary*

- A **project** ends. The team hands over to operations and moves on, which causes three problems:
    - Maintenance is hard to arrange once the team has gone.
    - Distance from running code weakens care for quality and feeds an "us versus them" attitude.
    - A fixed end shapes decisions towards the short term.
- A **product** changes the view in three ways: it lives on with its team, it has an owner who speaks for it, and its team covers all roles.
- The real aim is long-term company commitment, with developers owning quality. The authors point to Mik Kersten's *Project to Product*.
- Applied example (not from the books): an internal test tool built as a "project" decays after its last sprint. As a product it has a named owner, a backlog, a changelog and a usage metric, and a clear decision to retire it when usage ends.

### Large teams drown in connections
*Source: Evolutionary*

- J. Richard Hackman's explanation is that links matter, not heads: **n(n − 1) / 2** for n people.
- 14 people have 91 links; 50 people have 1,225.
- Small teams reduce links *inside*. Cross-functional teams reduce links *across* silos.
- Teams need not know about each other's work unless they integrate, and there fitness functions should guard the integration point.

![The number of possible links grows from 6 for four people to 45 for ten and 1,225 for fifty.](./images/team-links.png)

### Culture: what gets rewarded gets built
*Source: Evolutionary*

- Architects lead technical culture by teaching, and by noticing what the organisation rewards. Eliyahu Goldratt's point applies: people behave according to how they are measured.
- Questions that reveal a team's culture:
    - Does everyone know what fitness functions are, and does the team measure itself against them?
    - Do people consider how a new tool affects future fitness functions?
    - Do engineers understand cohesion, coupling and connascence?
    - Do they discuss which domain and technical concepts belong together?
    - Are technologies chosen for ease of change, or for what people want to learn?
    - Do small business changes cause a struggle or take too long?
- Practices that move culture:
    - Before adopting a library, run a **short experiment** on the coupling it adds. Can code be written and tested without it, or does it slow the development loop?
    - In code review, ask how many places would change if an integration point changed.
    - Avoid overengineering: use the **rule of three** from *Refactoring*. Do it, tolerate one duplicate, and refactor the third time.
- If only new features are rewarded, evolvability will lose unless someone deliberately protects it.
- Applied example (not from the books): an AI review prompt can ask the same questions on every pull request: "What new coupling does this add, and which test would fail if it leaked?" A person still judges the answer.

### Six ways to encourage experiments
*Source: Evolutionary*

- Experiments are small, regular trials whose successes enter the real system. Companies too busy delivering plans skip them.
1. **Ideas from outside:** conferences and consultants.
2. **Explicit improvement:** Toyota's *kaizen*, where those closest to a problem are empowered to solve it.
3. **Spike and stabilise:** throwaway code that answers a hard question or improves an estimate. It never goes straight to production.
4. **Innovation time:** Google's 20% time, hackathons, and Atlassian's 24-hour ShipIt days.
5. **Set-based development:** prototype several options in parallel, within a few days. The extra work reveals real constraints, and often a stronger solution.
6. **Engineers meet users:** A/B tests and direct observation build understanding and empathy.
- Applied example (not from the books): with coding agents, a team can build three thin prototypes of a queue integration in a day and compare failure handling. Set-based development becomes affordable, as long as the losing prototypes are deleted.
- The section opens with a line attributed to Thomas Edison: success is measured by how many experiments fit into a day.

### Budgeting and the sweet spot of quantum size
*Source: Evolutionary*

- Budgets once relied on long-term prediction. Dynamic equilibrium removes that basis.
- **Cost per architecture quantum** falls as the number of quanta rises, for two reasons: concerns are better separated, and numbers force automation.
- Past a certain point, coordination dominates, so cost rises and benefit falls. The extreme case is a service for each field on a form.
- The best size varies. A company in an aggressive market may want smaller quanta and shorter cycles, while another sensibly picks a monolith for simplicity.
- *Note:* the curve is a sketch without data, and it shows cost *per quantum*. Many cheap quanta can still cost more in total, which is the figure a CFO will ask about.

### The business case
*Source: Evolutionary*

- To non-technical people, evolutionary architecture can look like metawork. Do not sell the plumbing; sell what it allows: confidence in change, automated governance, A/B testing and learning from customers.
- **Data-driven development** — data guides technical change. The book's earlier example is GitHub's Scientist framework.
- **Hypothesis-driven development** — the same idea for business features.

### Hypotheses instead of requirements
*Source: Evolutionary*

- The process, credited to *Lean Enterprise*: build a minimal version, then state each feature idea as a hypothesis, the experiment that would test it, and what a positive result would mean for later work.
- Book example: "make the images bigger" becomes "bigger sale images will raise those sales by 5%", tested by A/B comparison.
- Book example, **Facebook**, around New Year 2014:
    1. A holiday surge of photos brought more than a million offensive-content flags, too many for the reviewers.
    2. The existing experiment platform, with over 20 tests running routinely, let engineers vary the follow-up questions.
    3. They learned that people avoid admitting they look bad, but gladly blame the photographer.
    4. Better questions removed enough false reports to make the queue manageable.
- Book example, **mobile.de:** individually sensible features made the UI so confusing that sales fell. The team built three versions of the UI and let users decide.
- What it needs: evolutionary architecture, modern DevOps, a different way of gathering requirements, and several versions running at once. In service-based styles, routing sends some users to slightly different instances.
- Run tests long enough for significance, and prefer quiet measures such as clicks or keystrokes to pop-up surveys.
- *Note:* the book never discusses consent, although it cheerfully reports that nearly every Facebook user has been in an experiment. "Silently" measuring people needs a privacy and ethics decision, not only good routing.

### Fitness functions can test architectural guesses
*Source: Evolutionary*

- Architects often decide without precedent. Once something runs, a fitness function can check whether the guess was right. Four cases follow.

#### Lost UDP messages
- **Situation:** ETL and batch jobs at PenultimateWidgets reported completion to a custom monitor over UDP. Lost messages caused false alarms that somebody had to handle.
- **Hypothesis and threshold, set in advance:** the tool is less reliable than its makers think. If more than 10% of messages are missed, replace it with something standard.
- **Method:**
    1. Estimate message numbers and frequency in a controlled environment, such as UAT.
    2. Build a mock service that generates that load.
    3. Compare it with what reached the monitor's database, and find the maximum load before a crash. Store the result as JSON.
    4. Analyse the file with a tool such as Pandas.
- **Result:** 40% were lost at high scale, so the tool was replaced.
- The lesson is the order: agreeing the threshold first turns an argument into a measurement.

#### Vulnerable dependencies
- **Situation:** after a breach through a library, a long manual review of the supply chain slowed every change.
- **Fitness function:** a CI stage between test and publish checks every dependency version against a block list updated in real time, and alerts on a match.
- **Protects:** the security of the whole ecosystem, and also delivery speed. People are freed for work that needs imagination.

#### Wrong concurrency estimate
- **Situation:** a new service, extracted with the **Strangler Fig** pattern (replacing old behaviour piece by piece), wrote to both databases while the legacy one stayed the source of truth. The scaling factor was estimated at 120 requests per second. Measurements showed it could handle 300, yet it kept crashing.
- **Fitness function:** measure real calls in production with a New Relic query, rerun the load and concurrency tests at that rate, watch memory and CPU to find the stress point, then keep the check in the pipeline.
- **Result:** the real average was 1,200 per second, ten times the estimate. The scaling factor was corrected.
- *Note:* the method sets out to find the *maximum* load, but the result quoted is an *average*. Size for peaks, not for the mean.

#### Fidelity: does the new match the old?
- **Fidelity fitness function** — runs old and new implementations side by side and compares their responses, so that functionality can be replaced in pieces. Here a New Relic dashboard compared legacy data with the new service's data.
- **Side benefit:** it exposed data from undocumented sources, which improved understanding of the legacy system.
- Applied example (not from the books): during an API rewrite, send copied read-only traffic to the new endpoint, normalise timestamps and ordering, and log the differences. Move real users when unexplained differences stay at zero for a week.

### Enterprise architects as owners of shared checks
*Source: Evolutionary*

- The role shifts to **guidance and enterprise-wide fitness functions**. Architects manage deliberate coupling points, such as service templates, and the choice of supported platforms.
- Each project's pipeline has a **slot** where the security team or enterprise architects can add checks. Routine ones, such as forbidding passwords in databases, run on every build.

### Case study: a zero-day vulnerability
*Source: Evolutionary*

- Book example, **Equifax**, 2017:
    1. March 7: a vulnerability in the Struts framework (CVE-2017-5638) was announced with a patch.
    2. March 8: the Department of Homeland Security warned companies.
    3. March 15: scans found most affected systems, but not all, according to the book.
    4. July 29: experts noticed the intrusion, and many older systems were patched only then.
    5. September 7: the breach became public.
- With automated governance, security would insert one test in every pipeline: if the project has the dangerous version, fail the build and notify the security team.
- **Supply chain:** developer tools are now an attack route, so dependency metadata matters. Snyk and Dependabot track it automatically.
- Pipelines should wake for *any* change: code, schema, configuration, fitness functions or dependencies.
- *Note:* a build-time check only protects projects that build. An old service untouched for two years never triggers it, and older systems were the ones missed here. Add scheduled runs and an inventory of what is actually deployed.

### Where to start: four options
*Source: Evolutionary*

- **Low-hanging fruit** — choose a part that is already decoupled and off the critical path.
    - Low risk, possibly low value. Good for sceptical companies.
    - Collect metrics before and after, because, in an adage the authors repeat, "demonstration defeats discussion."
- **Highest value first** — build around the most critical part.
    - It signals commitment, shows long-term value, and gives honest evidence on whether the approach fits.
- **Testing** — add protection where there is little.
    - Management distrusts projects that only add tests, so combine tests with work on modularity.
    - Put **coarse functional tests** around behaviour before restructuring. Unit tests are better for later work, but slow to retrofit.
- **Infrastructure** — repair operations first if they are dysfunctional. Typical causes are outsourcing, a wall between development and operations, and debt so deep that nobody knows what runs where.
- If the schema is hopelessly coupled, data modularity may have to come first. In the end the answer is "it depends", and all the roles must decide together.
- Applied example (not from the books): a team with weak tests and one painful order module writes ten API-level acceptance tests for that module, splits out its tax rules, and adds a dependency check. That is highest value and testing in one step.

### Infrastructure always affects architecture
*Source: Evolutionary*

- Book example, a hosted service with about 2,500 servers:
    1. Separate operations silos handled hardware, operating systems and applications. Requests bounced around for weeks.
    2. The CFO was running IT after the CIO left, and saw it as overhead to be cut.
    3. Each server handled only about five users, because developers had used HTTP session state as a huge in-memory database.
    4. They could not repair it: operations offered no realistic test environment and forbade debugging in production.
    5. A rough estimate said 250 servers might be enough. Everyone was too busy installing servers to act.
    6. Developers formed their own guerrilla DevOps group and began to make progress, with a political fight still to come.
- The irony is that cost-cutting was extremely expensive.

### Case study: 62 requirements, turned into code
*Source: Evolutionary*

- PenultimateWidgets's enterprise architects listed 62 properties for a new platform, including five nines of availability for every service. Two problems appeared:
    - Nobody could verify all 62 by hand, continuously.
    - Blanket rules cause overengineering. An admin screen does not need 99.999%.
- Solution: express the criteria as fitness functions and give each project a **pipeline template**. Universal checks such as security are built in, and teams add their own, such as availability, for each service.

### Where the field may go
*Source: Evolutionary*

- The authors expect these practices to become ordinary. Hard problems keep yielding to automation, as whole data centres did. Netflix's Simian Army was already a set of holistic, continuous fitness functions, without the name.
- **AI-based fitness functions** — look for anomalies in architecture, much as card companies flag near-simultaneous purchases in distant places.
- **Generative testing** — run very many cases and look for anomalies, instead of asserting a few chosen examples. It can reveal edge cases nobody imagined.
- *Note:* the book says generative tests try every possible value. Usually they sample generated inputs and check that a stated property holds. They widen coverage, but do not prove correctness.

### Why adopt it: six arguments
*Source: Evolutionary*

- **Evolvable beats predictable.** Plans can be invalidated at any time. Even the old, established taxi industry was shaken by ride sharing, as *The Innovator's Dilemma* would suggest.
- **Scale.** Any coupling point eventually limits scale. Amazon's site hit the limits of its databases, then moved towards microservices and could grow. Decoupling for scale tends to bring evolvability as well.
- **Advanced business capabilities.** A/B and multivariate testing are difficult when components are tightly coupled.
- **Cycle time as a business metric.** A competitor who releases in three hours has an advantage over one who needs six weeks. Continuous deployment, where every stage promotes automatically, can be worth its cost for this reason.
- **Characteristics per quantum.** One service can be a microkernel for incremental additions and another event-driven for scale. A monolith would have to compromise.
- **Evolution instead of adaptation.**
    - **Adaptation** keeps the old behaviour and adds new behaviour beside it, as with a service bus. Complexity and debt grow with each round.
    - **Evolution** changes the architecture in place, protected by fitness functions, and leaves nothing outdated behind.
    - Toggles are adaptation on purpose: useful debt, if removed once the decision is made.

### Why not: four legitimate reasons
*Source: Evolutionary*

- **A Big Ball of Mud.** Feasibility is a neglected characteristic. Repair may cost more than a rewrite. Look first for whatever modularity exists and restructure around it; only then can you estimate the effort.
- **Other characteristics dominate.** No architecture supports conflicting goals fully. **Domain-specific architectures** maximise one quality and usually cannot adapt to others.
- **Sacrificial architecture.** If you intend to replace it after testing the market, do not invest in evolving it.
- **The business will close soon.** With no future, there is nothing to evolve for.
- Applied example (not from the books): a conference demo needs a script and a deletion date, not contracts and pipelines. The mistake is keeping the demo without revisiting that choice.

### The closing message
*Source: Evolutionary*

- Evolutionary architecture is a way of governing, not a toolset to download. It has **no final state**, only degrees of added value.
- Ready-made tools will often be missing. Ask whether the information exists somewhere; if it does, a small script can gather it.
- As with unit tests, choose the **few fitness functions that repay their upkeep**.
- Controlled coupling and automated verification must work together.

### In my own words
- If teams and architecture disagree, the teams win. Change both, or expect the old design to return.
- A fitness function can guard a decision, but it can also test whether the decision was right.
- Set the threshold before measuring, or the result will be argued away.
- Governance scales when rules arrive as pipeline checks, with room for local differences.
- Sell what the business can do afterwards, not the architecture itself.
- Choosing not to invest in evolvability can be good architecture, if done knowingly.

### Recall questions
- Why does moving to microservices with functional silos make communication worse?
- What are the four team types, and why does cognitive load limit business alignment?
- How did a threshold set in advance help in the UDP case?
- How can a bounded context exist inside a layered system, and what protects it?
- What distinguishes adaptation from evolution, and when is adaptation the right choice?

### Try this / Connect it
- Take your last five features and count how many teams each one needed. Compare the pattern with your architecture diagram.
- Write one current architectural belief as a hypothesis with a threshold, then measure it this week.
- Ask how long it would take to list every deployed service that uses a given library version. If the answer is more than an hour, automate it.
- Turn one written standard into a check in a shared pipeline template, and note where teams may set their own limits.
- Start with one part of the system, record cycle time and defects before and after, and use the result as a talk or discussion at a developer meetup.

### Open questions
- Who maintains enterprise-wide fitness functions, and how does a team challenge one that is wrong for its service?
- How do you tell a Big Ball of Mud worth repairing from one that should be rewritten, before spending much on either?

# Is it true? What of it?

## Where the authors are right
- **Context over best practice.** The same comparison can produce opposite answers once the factors are weighted. Both books apply this consistently.
- **Characteristics have a scope.** Asking which part of a system needs a quality is more useful than asking what the system needs. The quantum also exposes services that only look independent because they share a database.
- **Reuse is coupling.** The rule that reuse needs both abstraction and low volatility explains much of what went wrong with enterprise service-oriented architecture.
- **An unenforced rule decays.** The layered system that is bypassed "just for reporting" is familiar to almost anyone who has maintained one, and an executable check is a proportionate answer.
- **Naming fitness functions is a real contribution.** Linters, monitors, chaos experiments and licence checks existed before. One name gives teams one question to ask: what would tell us if this quality were lost?
- **Data belongs in the discussion.** Schemas, transactions and shared databases quietly decide what can change.
- **Coexistence beats coordination.** Expand/Contract, parallel versions and side-by-side comparison all replace one risky switch with several dull steps.
- **People decide outcomes.** Giving so much space to decisions, risk, teams, budgets and negotiation matches how architectures usually fail.

## Where the authors fall short

### The evidence is mostly experience
- Star ratings, the ceiling of about 12 service-based services on one database, and the limit of five or six microservices sharing one are practitioners' judgement `[D]`. They are plausible, but no data or method is given.
- The curve relating quantum size to cost is a sketch without data `[D]`.
- Many examples in *Fundamentals* are invented (Silicon Sandwiches, Going Green, Going, Going, Gone). Those in *Evolutionary* are real but anonymised under PenultimateWidgets, so results cannot be checked and failures are rarely reported.
- The authors are consultants and trainers. They see many troubled systems and fewer quiet, successful ones, which may skew which antipatterns look common. It may also explain why Continuous Delivery is treated almost as an axiom.
- The books share an author and many ideas, so their agreement is **not independent confirmation**.

### The ratings flatten important differences
- All monoliths get one star for scalability, elasticity and fault tolerance. A stateless monolith running as several copies behind a load balancer does better than that suggests.
- Microservices gets five stars for testability. That holds for one service; testing behaviour across many is among the hardest parts of the style.
- The prose and scorecards of *Fundamentals* disagree in places:
    - Service-based: the prose claims four stars for fault tolerance, and the scorecard shows three `[E]`.
    - Orchestrated SOA: the prose says a single quantum, and the scorecard says one to many `[E]`.
    - Modular monolith: the prose says it tests better than layered, yet both score two `[E]`.

### The central term is stretched
- *Evolutionary* calls counting menu clicks to decide what to port a fitness function, though nothing passes or fails.
- If any useful measurement qualifies, the word loses its edge. The book's own stricter rule is better: **an objective threshold, run as part of continuous verification**.

### Arguments that go too far
- Decoupling and reuse are called fundamentally incompatible, which conflicts with the authors' own third law. Stable, versioned platform code offers a workable middle.
- "There are no wrong answers, only trade-offs" needs a limit. An option that misses a hard requirement, or loses on every relevant factor, is wrong.
- The claim that generative AI cannot replace architects is asserted more than argued. Its strongest form concerns accountability and unwritten organisational knowledge, not the ability to list trade-offs.
- Libraries may be updated passively, says one chapter of *Evolutionary*, yet its closing Equifax case shows what a missed library patch can cost. Security updates need the faster rule.
- Code review is dismissed in one chapter of *Evolutionary* and recommended in another.

### Slips to correct in *Fundamentals*
- **Queue trade-offs:** the extensibility row is reversed. Queues are the *less* extensible option `[E]`.
- **Sample decision record for the auction:** it decides on point-to-point queues, but its compliance check looks for publish/subscribe `[E]`.
- **Five nines:** the downtime table gives 5 min 35 s a year. 0.001% of a year is about 5 min 15 s `[E]`.
- **Bandwidth fallacy:** 200 bytes sent 2,000 times a second is 400 kilo*bytes* per second (about 3.2 Mbps), not 400 Kbps `[E]`.
- **Java serialization:** the book implies every object must support it. In Java it is opt-in through an interface `[E]`.
- **Coupling terms shift:** synchronous calls count as dynamic coupling in one chapter and static coupling in another `[E]`.

### Slips to correct in *Evolutionary*
- **Cycle time formula:** the speed of evolution is written as proportional to cycle time. The prose means the inverse: shorter cycles give faster evolution `[E]`.
- **Import check:** the text says the test fails if persistence imports util, but the sample code explicitly allows it `[E]`.
- **Orchestrator check:** the sample log script would also flag the orchestrator's own permitted calls `[E]`.
- **Name-splitting trigger:** it silently undoes an update made only to the first name `[E]`. I confirmed this by running the same logic on PostgreSQL. A corrected version is shown in "Evolutionary Data".
- **Generative testing** is said to try every possible value. It normally samples generated inputs `[E]`.
- **Concurrency case:** it sets out to find the maximum load and reports an average `[E]`.
- **Netflix's Simian Army:** as far as I know, Gorilla removes an availability zone and Kong a whole region, one level larger than the book says `[P]`.

### What is thin or missing, even in both together
- **Security** appears as a characteristic, a dimension and a risk, but gets no systematic treatment.
- **Cost** is a row of dollar signs and a sketched curve. There is no method for estimating it.
- **Cross-service testing and observability** are mentioned often and rarely explained.
- **The upkeep of fitness functions.** They can be flaky, slow, obsolete or gamed, and there is little on retiring them.
- **The cost of duplication.** It is preferred to coupling, but little is said about finding a bug that has been copied into six places.
- **Privacy ethics.** Experimenting on users is encouraged without discussing consent.
- **Small teams.** Many examples assume dedicated operations, platform or enterprise architecture groups.
- **What one book fills for the other:** *Fundamentals* says little about moving a live system from one style to another, and *Evolutionary* covers it well. *Evolutionary* assumes you already know the styles, and *Fundamentals* explains them.

## Why it matters — and what to do first
- Structural choices are expensive to reverse, their reasons disappear as people leave, and manual governance cannot keep up with the number of moving parts.
- It matters more as AI writes more code. Generated code repeats whatever structure surrounds it, so explicit boundaries, executable checks and recorded reasons become the way to steer it. This is close to an instruction manual for **verification over generation**.
- Seven things to act on first, in order:
    1. Agree on the **top three characteristics** for one system, and attach a number to each.
    2. Find which of those three have **no check at all**.
    3. Circle the **quanta**, starting from the databases. Check whether the independence you believe in is real.
    4. Turn one unwritten or wiki rule into a **failing test**, such as import direction or component cycles.
    5. **Baseline and ratchet** one neglected metric, so that it can only improve.
    6. Write an **ADR** for the decision that keeps being reopened, with a technical reason, a business reason and the fitness function that guards it.
    7. Use **Expand/Contract** for the next risky schema or API change.

## Connections to other books
- ***Growing Object-Oriented Software, Guided by Tests*** (Freeman and Pryce) — a similar feedback loop at object scale. There, pain while writing a test reveals bad coupling between objects; here, metrics, quanta and fitness functions reveal it between components and services. Pryce also wrote ADR Tools.
- ***xUnit Test Patterns*** (Meszaros) — the same method in another field: name recurring structures and problems so that a team can discuss them. Fitness functions are tests, so they inherit its test smells: fragile, slow or obscure checks lose the team's trust.
- ***Domain-Driven Design*** (Evans) — source of the bounded context, which microservices make physical and the quantum extends.
- ***Continuous Delivery*** (Humble and Farley) — the engineering base assumed throughout.
- ***Refactoring Databases*** (Ambler and Sadalage) — the full treatment behind the data chapter.
- ***Software Architecture: The Hard Parts*** (Ford, Richards, Sadalage and Dehghani) — takes over where both books stop: splitting data, distributed transactions and saga variants.
- ***Team Topologies*** (Skelton and Pais) — provides the four team types applied to every style.

## Glossary
- **A11y** — accessibility: how well software serves people of differing abilities.
- **Accidental complexity** — difficulty people add, as opposed to **essential complexity**, which belongs to the problem.
- **Afferent / efferent coupling** — incoming / outgoing dependencies of a component.
- **Anticorruption layer** — a boundary translating an outside system's model into your own.
- **Antipattern** — a solution that looks good at first and turns out harmful.
- **Architectural sinkhole** — requests that pass through layers which add nothing.
- **Architecture kata** — a small invented problem for practising architectural design.
- **Architecture vitality** — how viable an existing architecture still is.
- **Atomic / holistic** — a fitness function checking one aspect / several aspects in combination.
- **BASE** — basic availability, soft state, eventual consistency; the usual alternative to ACID in distributed systems.
- **Bit rot** — gradual loss of quality or of the ability to respond to change.
- **Bottleneck Trap** — an architect owning critical-path code and so holding up the team.
- **Bounded context** — a part of the domain whose internals stay private to it.
- **Break upon upgrade** — a test designed to fail when a dependency is upgraded, forcing a review.
- **Brittle architecture** — a small change breaks something unexpectedly far away.
- **Canary release** — exposing a change to a small share of users first.
- **Choreography / orchestration** — services react to each other directly / a coordinator directs them.
- **Closed / open layer** — a layer that requests must pass through / may skip.
- **Compensating update** — a later change that reverses an earlier committed one.
- **Composite characteristic** — a quality made of several measurable ones; agility is the main example.
- **Consumer-driven contract** — tests written by consumers that the provider must keep passing.
- **Conway's Law** — systems tend to mirror the communication structure of the organisation that builds them.
- **Cooperative quantum** — an operationally separate partner that communicates asynchronously.
- **CQRS** — separating the model for writes from the model for reads.
- **Cycle time / lead time** — from starting work to production / from idea to production.
- **Data collision** — two replicated caches changing the same item before they synchronise.
- **Data mesh** — domain-owned analytical data shared as products under federated governance.
- **Data product quantum** — a service's companion that serves its data to analytics.
- **Data pump** — an asynchronous channel carrying updates from memory to the database.
- **Domain / technical partitioning** — organising the top level by business area / by technical role.
- **Domain-to-architecture isomorphism** — how well the shape of a problem matches the shape of a style.
- **Elasticity / scalability** — absorbing sudden bursts / handling growing numbers of users.
- **Entity Trap** — modelling components on database tables instead of behaviour.
- **Expand/Contract** — add the new form, support both, then remove the old. Also called Parallel Change.
- **Feature toggle** — a switch that controls behaviour at runtime.
- **Fidelity fitness function** — checks that a replacement behaves like the system it replaces.
- **Frozen Caveman** — an architect whose decisions are always driven by one old fear.
- **Grains of Sand** — services that are too fine-grained.
- **Groundhog Day** — a decision discussed repeatedly because nobody recorded why it was made.
- **Herding** — a limit that warns at first and becomes an error later.
- **Intentional / emergent** — a check planned from the start / added when the need is discovered.
- **Inverse Conway Maneuver** — shaping teams to match the architecture you want.
- **Irrational artifact attachment** — defending a plan or document because effort went into it.
- **Ivory Tower** — an architect deciding in isolation from those who implement.
- **Last 10% Trap** — a tool that delivers most of a solution quickly and never the rest.
- **Last responsible moment** — when waiting longer costs more than the uncertainty it would remove.
- **Leaky abstraction** — an abstraction whose hidden details still affect its users.
- **Least worst architecture** — the best available balance of trade-offs, since no design is best at everything.
- **Main sequence** — the line of good balance between abstractness and instability.
- **Metawork** — building tools and frameworks instead of the thing itself.
- **Out of Context** — knowing the trade-offs but not weighting them for the situation.
- **Postel's Law** — be strict in what you send and tolerant in what you accept.
- **Risk storming** — a group exercise to find and rate architectural risk on a diagram.
- **Sacrificial architecture** — a system built in the expectation of being thrown away.
- **Saga** — a coordinated series of local transactions with compensation on failure.
- **Sidecar / service mesh** — an attached component for operational concerns / the network those components form.
- **Snowflake** — a hand-maintained server or system that nobody can reproduce.
- **Stamp coupling** — passing a whole structure when the receiver needs only part of it.
- **Structural decay** — gradual erosion of the intended structure by code changes.
- **Synthetic transaction** — an artificial production request, flagged so that it is never committed.
- **System-wide fitness function** — the whole set of checks, seen together to expose trade-offs.
- **Technical breadth** — knowing that many solutions exist, with their strengths and weaknesses.
- **Transactional coupling** — parts bound together because they must succeed or fail as one.
- **Triggered / continual / temporal** — a check run on an event / constantly / with time as a factor.
- **Vendor King** — an architecture ruled by one vendor's product.
- **Zone of pain / zone of uselessness** — too concrete and rigid / too abstract to use.

## People & references
- **Alistair Cockburn** — hexagonal architecture
- **Andrew Koenig** — the term antipattern
- **Atul Gawande** — *The Checklist Manifesto*
- **Barry O'Reilly** — residuality theory
- **Brian Foote and Joseph Yoder** — Big Ball of Mud
- **Chad Fowler** — immutable infrastructure and enforced stack variety
- **Donald Knuth** — literate programming
- **Donella Meadows** — where to draw system boundaries
- **Edward Yourdon and Larry Constantine** — *Structured Design*, coupling and cohesion
- **Eric Evans** — *Domain-Driven Design*
- **Fred Brooks** — *The Mythical Man-Month*; great designers come from designing; the throwaway system
- **Gerald Weinberg** — it is always a people problem
- **Grady Booch, Ivar Jacobson and James Rumbaugh** — UML
- **James Lewis** — the defining 2014 post on microservices, with Martin Fowler
- **Jez Humble and David Farley** — *Continuous Delivery*
- **Joel Spolsky** — leaky abstractions
- **Kent Beck** — eXtreme Programming and continuous integration
- **L Peter Deutsch** — fallacies of distributed computing
- **Luca Mezzalira** — *Building Micro-Frontends*
- **Mark Richards** — co-author of *Fundamentals*; the expired building metaphor
- **Martin Fowler** — refactoring, sacrificial architecture, "Who Needs an Architect?" and the foreword to the first edition of *Evolutionary*
- **Matthew Skelton and Manuel Pais** — *Team Topologies*
- **Meilir Page-Jones and Jim Weirich** — connascence and rules for applying it
- **Melvin Conway** — Conway's Law
- **Michael Nygard** — architectural significance, ADRs; *Release It!*
- **Mik Kersten** — *Project to Product*
- **Nat Pryce** — ADR Tools
- **Rebecca Parsons** — co-author of *Evolutionary*; brought fitness functions to architecture from evolutionary computing
- **Robert C. Martin** — abstractness, instability and distance from the main sequence
- **Roger Fisher, William Ury and Bruce Patton** — negotiation, suggested further reading
- **Roy Osherove** — elastic leadership
- **Russell Ackoff** — systems as interactions of parts
- **Sam Newman** — *Building Microservices*
- **Scott Ambler and Pramod Sadalage** — *Refactoring Databases*
- **Shyam Chidamber and Chris Kemerer** — object-oriented metrics, including LCOM
- **Simon Brown** — C4 diagrams; early advocate of the modular monolith
- **Ted Neward** — architecture katas
- **Thomas McCabe Sr.** — cyclomatic complexity
- **Zhamak Dehghani** — data mesh

*Sources: Fundamentals of Software Architecture (2nd edition, PDF) and Building Evolutionary Architectures, 2nd Edition (PDF) — notes written from the full text of both.*
