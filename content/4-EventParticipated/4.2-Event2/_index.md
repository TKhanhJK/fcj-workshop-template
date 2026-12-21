---
title: "Event 2"
date: 2026-12-19
weight: 2
chapter: false
pre: " <b> 4.2. </b> "
---

# The Software Factory: What It Means for the Next Generation

## 1. Event Overview & Objectives

- **Event Name:** The Software Factory: What It Means for the Next Generation
- **Workshop Topic:** *From Coding Agents towards the Software Factory*
- **Date & Time:** Saturday, December 19, 2026, 9:00 AM – 12:00 PM (GMT+7)
- **Location:** Bitexco Financial Tower, 2 Hai Trieu Street, Ben Nghe Ward, District 1, Ho Chi Minh City, Vietnam
- **Hosts:** Dương Phúc Khang & Thien Lu
- **Event Page:** [Luma Event Link](https://luma.com/vprex4yt)

*"When AI writes almost all the code, what is left for engineers to do?"* — This central question guided the 3-hour workshop **"From Coding Agents towards the Software Factory"**. The session opened with two deliberately provocative questions: **Should code no longer be written by humans?** and **Should code no longer be reviewed by humans?**

The main objectives were:
- Understand how AI coding agents are transforming modern software development and shifting engineering bottlenecks.
- Analyze the fundamental architectural, operational, and organizational trade-offs when adopting agentic workflows.
- Explore the **Software Factory** operating model, governance gates, and real-world enterprise implementations.
- Identify the essential competencies required for the next generation of software engineers in an AI-native era.

## 2. Speakers

- **Mr. Anurag (Anu)** – CEO, DurrowJones
- **Mr. Nguyễn Hoài Nhân** – AI Engineering Lead, DurrowJones

Both speakers walked attendees through the practical evolution from individual coding agents to production-grade software factories, grounded in real delivery experience with European enterprise clients.

## 3. Key Highlights

### 3.1. Part 1: Agents Write Code, Verification Is the Bottleneck

As AI becomes capable of producing code rapidly, the primary constraint in software delivery has fundamentally shifted:

- **Evolution of bottlenecks:** The bottleneck moved from **infrastructure** (pre-2001) to **people** (2001–2022), and now to **trust and governance**, because AI generates code faster than humans can reliably review it.
- **The Outer Harness:** While the two inner layers (the foundation model and tools like Claude Code) are built by model providers such as Anthropic, engineers create leverage by designing the **outer harness** around the agent: `CLAUDE.md`, **Skills**, **MCP**, **Hooks**, and **Governance**.
- **Loop Design over Ad-hoc Prompting:** Instead of manually crafting isolated prompts, engineers should design structured execution loops (**Goal → Act → Observe → Adjust → Stop**) with clear objectives and deliver the right context at the exact right time.
- **Model Selection:** Accurately choosing the right model for each task is critical when operating AI agents effectively.
- **Emerging Risks:** Teams must actively guard against the **speed gap**, **security gap**, **compliance gap**, **cost gap**, **comprehension debt**, and **intent debt** — with the single biggest danger being **"cognitive surrender"** (stopping critical thinking and blindly trusting everything AI says).

### 3.2. Part 2: Five Core Trade-offs

There is no universal formula for agentic engineering; teams must choose the right balance according to their project context across five key trade-offs:

1. **Speed vs. Quality:** Generating code rapidly is not true speed if the resulting codebase becomes unmaintainable.
2. **Autonomy vs. Control:** The more autonomous AI agents become, the less visibility humans retain — raising the crucial question of who decides where the boundary sits.
3. **Code Generation vs. Verification:** Generating code is cheap, while verifying it is expensive. Crucially, the party that writes the code should never be the sole party verifying it.
4. **Power vs. Safety:** Illustrated by **PostHog**, which initially built 44 fixed tools for agents before evolving to let agents write and run code dynamically inside isolated sandboxes.
5. **Productivity vs. Learning:** When AI takes over entry-level coding work, how will junior engineers build real-world engineering judgment?

### 3.3. Part 3: The Software Factory

The **Software Factory** moves most manual development steps into safe, repeatable infrastructure:

- **Factory Infrastructure:** Work items flow in from a structured queue, each agent executes in an isolated environment, and automated verification runs before changes ever reach human review.
- **Shifting Competitive Advantage:** Referencing **Guillermo Rauch (CEO of Vercel)**, competitive advantage is shifting from the code a company has already written to the *factory* that continuously produces and verifies code.
- **From Dark Factory to Business Governance:** **StrongDM** popularized an extreme model where humans write specifications and scenarios while agents iterate until tests pass under two rules: *"no human writes code, no human reviews code."* **DurrowJones** extends this with **Rule 3: Business must approve.**
- **DurrowJones's Production Factory:** Already launched for several European clients, the pipeline runs through **Interview → Triage → Plan → Test-Driven → Build → Review → UAT → Release → Production**, guarded by **five human approval gates** (*Product Owner, Architect, Developer, Product Owner, and Release Manager*).
- **Context-Driven Autonomy:** Highly customized, rule-heavy, high-risk systems should keep more human gates, whereas standardized, low-risk applications can safely operate with higher autonomy. The practical principle is to **start with more gates and only remove them once trust in the output is proven**.

### 3.4. Part 4: The Next Generation of Engineers

The speakers highlighted three core capabilities every next-generation engineer needs, illustrated through a concrete case study: building a **single-item refund feature** ($20 item inside a $60 order).

- **Systems Thinking:** Seeing beyond the isolated endpoint to understand how a refund affects payments, inventory, the financial ledger, and customer notifications — and recording key architectural choices as ADRs (e.g., *"a refund is an append-only new record, never an in-place edit of the original record"*).
- **Engineering Judgment:** Recognizing that **12 green tests do not mean the feature is complete**. Careful validation showed only **2 out of 4 acceptance criteria (AC)** were actually proven — exposing a critical bug where an order with a 10% discount refunded $20 instead of $18. Therefore, the verifying party must never be the same agent that wrote the code.
- **System Ownership:** Leaving clear **as-built notes**, **decision logs**, and **runbooks** behind so that if a production incident happens at 2:00 AM, the on-call engineer can resolve it without needing to call the original author.

## 4. Key Takeaways

**Engineering & AI Workflow Mindset**
- Code generation is no longer the scarce resource; **verification, governance, and intent clarity** are now the true bottlenecks.
- Effective AI engineering means building the **outer harness** (rules, skills, MCP, hooks, verification loops) rather than relying on one-off prompts.
- Independent verification is mandatory: never rely solely on the code-writing agent to validate its own work.
- Guarding against **cognitive surrender** is essential — engineers must stay critically engaged with architecture, edge cases, and business logic.

**Software Factory & Governance**
- Autonomy should be earned incrementally: begin with strong human-in-the-loop approval gates and relax them only when reliability is demonstrably proven.
- Even in highly automated software factories, **business approval** and clear accountability remain non-negotiable.

**Core Message**
> Tomorrow's engineers may write less code, but they must make more decisions about *what* to build, direct *how* it is built, and take full accountability for the outcomes delivered.

## 5. Applying to Work

The insights from this workshop directly inform how I approach cloud projects and AI-assisted development during my internship and future career:

- **Harness & Context Engineering:** Structure project instructions (such as repository guidelines, reusable skills, and clear specifications) so AI coding tools operate with accurate context and clear stopping criteria.
- **Rigorous Verification:** Never stop at passing unit tests; verify business acceptance criteria and edge cases (such as discounts, partial refunds, and state consistency) independently from the generation step.
- **Architecture & Documentation:** Practice writing concise **ADRs (Architecture Decision Records)**, decision logs, and operational runbooks for cloud and backend services so systems remain maintainable and operable.
- **Risk-Aware AI Adoption:** Balance speed with maintainability and security, especially when working on high-risk logic such as financial transactions, IAM permissions, or data integrity.
- **Continuous Judgment Building:** Use AI to accelerate execution while deliberately studying the underlying systems so productivity gains never come at the expense of deep engineering understanding.

## 6. Event Experience

Attending **“The Software Factory: What It Means for the Next Generation”** at Bitexco Financial Tower was an eye-opening experience that built directly on the themes from my first event with Dr. Werner Vogels. Where the first event emphasized the *Renaissance Developer* qualities of system thinking and ownership, this workshop showed concretely how those exact traits translate into real production workflows when AI agents write most of the code.

I was especially impressed by the practical **$20 single-item refund** case study — seeing how 12 passing tests still hid a real business-logic bug (refunding $20 instead of $18 on a 10% discounted order) made the concepts of *comprehension debt*, *engineering judgment*, and *independent verification* immediately tangible. Likewise, seeing DurrowJones's real 9-stage Software Factory with 5 human approval gates demystified how enterprises actually balance AI speed with real-world compliance and risk.

Overall, the workshop reshaped how I think about my growth as a software engineer: the goal is not to compete with AI on typing speed, but to sharpen systems thinking, architectural judgment, and end-to-end ownership.

## 7. Some Event Photos

![Speaker Mr. Anurag presenting "AI here means Coding Agent" during the workshop at the AWS office](/images/4-EventParticipated/4.2-Event2/workshop-session.jpg)

*Mr. Anurag (CEO of DurrowJones) presenting the "AI here means Coding Agent" session at the AWS Vietnam office.*

![Check-in photo at the AWS office event hall before the workshop](/images/4-EventParticipated/4.2-Event2/check-in.jpg)

*Check-in photo at the AWS office event hall in Bitexco Financial Tower before the workshop.*

![Visitor Pass used to enter the AWS office for Event 2](/images/4-EventParticipated/4.2-Event2/visitor-pass.jpg)

*The Visitor Pass used to enter the AWS office at Bitexco Financial Tower.*
