# Story Bank — Interview-Ready Narratives
*Anubhav Verma | Last updated: 2026-03-21*

---

## How to use this document

Each story is written as you'd actually deliver it in an interview — not bullet points, but a flowing narrative. The **Earned Secret** is the insight you drop that no one else in the room could have said. The **Deploy for** section tells you exactly which question types trigger each story.

Practice rule: Time yourself. Aim for 2–2.5 minutes per story for the full version, or 90 seconds for the tight version. Then do Q&A off it.

---

---

## S001 — The 2B Account Problem
**Primary skill:** Ambiguity navigation | **Secondary:** Influence without authority | **Strength:** 4.0

### Deploy for
"Tell me about your most complex initiative." / "Describe a time you drove change across a large organization." / "Tell me about a time you influenced without authority." / Cross-org alignment questions / "How do you navigate ambiguity at scale."

---

### The Story

Amazon had over 2 billion registered accounts — more than the world's population. Most of those were abandoned. Nobody had ever looked at inactive account fraud across the full organization because every BU — Prime Video, Twitch, IMDB, Audible, Marketplace — kept their user data siloed. When I started pulling the data together, the scale of the problem became clear: inactive accounts ran at $2–3 per fraud incident versus $30 for active users, but at 2 billion accounts, even a 1% fraud rate projected to $40–60M in chargeback exposure. And inactive accounts were generating 10% of Amazon's total fraud volume — disproportionate to their activity.

My task was to define and ship Amazon's first global Inactive Account Policy: establish a shared definition of "inactive" across all BUs, secure cross-org alignment, navigate legal and privacy requirements across multiple jurisdictions, and actually execute an international rollout — despite the fact that no deletion infrastructure existed.

The first challenge was organizational. Getting 20-plus BU heads to agree on anything from a standing start is how initiatives die in committee. So I changed the approach: instead of pushing for horizontal consensus across all those stakeholders at once, I secured VP-level alignment first — took the $40–60M exposure number to leadership and framed it clearly: the risky option is doing nothing. Once I had that vertical mandate, the cross-BU coordination became efficient rather than adversarial. BUs had two facts: there's a VP mandate, and this policy only touches inactive customers — zero risk to active user experience.

The second challenge was infrastructure. There was no deletion capability we could build quickly enough. So I pivoted: account locking infrastructure already existed. I used that as the enforcement mechanism — it removed the infrastructure bottleneck from the critical path entirely.

Then I designed a 3-market pilot across the US, India, and Japan — the largest markets per region. We coordinated with Legal and Translation across multi-language notifications. Protocol was: two notifications over 30 days, then account lock. We measured less than 0.05% customer contact rate and less than 0.01% unlock rate — essentially zero friction.

The result: 150 million accounts locked in the initial rollout. Inactive fraud contribution dropped from 10% to 7.5% of Amazon's total fraud volume. We converted a $40–60M structural liability into a governed, repeatable global framework that Amazon had never had before.

**Earned Secret:** The way to move a large organization toward an unprecedented, scary decision isn't to reduce the perceived risk — it's to quantify the cost of inaction until doing nothing looks more dangerous than acting. And at Amazon's scale, horizontal consensus is the wrong governance model. Secure vertical alignment first, then use the mandate to make horizontal coordination efficient. The governance structure itself becomes the product.

---

---

## S002 — The Async Fraud Engine
**Primary skill:** Technical depth | **Secondary:** Strategic thinking | **Strength:** 4.5

### Deploy for
"Walk me through the most technically complex product you've built." / "Tell me about a 0→1 product you defined." / "How do you approach a new problem space?" / ML/AI product questions / "Tell me about a hard technical trade-off you navigated."

---

### The Story

Amazon's inline fraud detection had a structural blind spot that I don't think most people saw clearly. It evaluated one account, at one moment — sign-in time. And an inactive account returning after years of dormancy looks completely legitimate at that instant. The real threat wasn't individual account compromise; it was botnets sweeping hundreds of inactive accounts simultaneously. Detecting that requires correlating signals across accounts over time. Inline detection is architecturally incapable of that — not because it's unsophisticated, but because it looks at the wrong unit of analysis.

My task was to define the product vision and three-year roadmap for Amazon's first async fraud detection engine for inactive accounts — building on infrastructure that didn't exist yet.

The core design decision was the multi-temporal evaluation model. I defined three time windows: one minute, one hour, and one day — each capturing signals that don't exist at earlier windows. At one minute: sign-in metadata, immediate post-login navigation. At one hour: account settings changes, payment method additions, early order activity. At one day: IP and network correlation across multiple user IDs — that's the layer where coordinated attacks become visible as a pattern, not as isolated incidents.

This created a trade-off I had to solve: earlier evaluation means less damage window but fewer signals; later evaluation means richer signals but more exposure time. The multi-temporal model resolved this by taking incremental action at each window based on confidence — no binary decision point, no single moment of truth.

Then I layered in a tiered intervention model to manage false positives. At 70% precision or above: full account remediation. At 30–50%: forced logout and password reset. At 10–30%: session logout only. The cost of intervention scales with confidence — low-confidence signals get low-friction actions, which means you can act on far more fraud signals without proportionally increasing customer harm.

I led cross-functional execution across Engineering, ML Science, Legal, and Ops to build the full system.

The result: protection for 15 million inactive users, a 770bps reduction in overall Amazon chargebacks, and $770K in annual bad debt reduction. The three-year roadmap I defined became the foundation for Amazon's broader fraud detection evolution.

**Earned Secret:** The most dangerous fraud at scale isn't visible in individual account behavior — it's visible in network-level correlation patterns across accounts over time. Inline fraud detection is architecturally blind to coordinated attacks because it looks at the wrong unit of analysis. The insight wasn't "we need a better model." It was "we need a fundamentally different architecture that sees the pattern, not just the point." And you don't solve the false positive problem by raising the threshold — you solve it by tiering your interventions to match your confidence level.

---

---

## S003 — The $18M Friction Trade-off
**Primary skill:** Data-driven decision making | **Secondary:** Strategic thinking | **Strength:** 4.5

### Deploy for
"Tell me about a hard trade-off you made." / "Describe a time you balanced competing priorities." / "Tell me about a security vs. UX decision." / "How do you use data to make decisions?" / "Tell me about a broad initiative with multiple outcomes."

---

### The Story

Amazon's sign-in and account recovery flows ran multi-layered authentication challenges — effective at catching bad actors, but creating significant false positive friction on legitimate customers and depressing sign-in success rates. My job was to lead the cross-functional squad — Design, Engineering, Data Science — to overhaul these flows and find the right risk thresholds through A/B testing.

The root insight came early: authentication challenges only add security when they test independent factors. For MultiClaim users — people with both email and phone on their account — requiring an email OTP after a mobile OTP adds zero security. It's the same factor class repeated. That's not 2FA; that's friction without protection. So the first move was to map every point in the flow where challenges added friction without adding independence, and separate real security from security theater.

Then I rebuilt the challenge logic as dynamic and risk-contingent: challenges fire only when a risk score warrants them. High risk gets the full challenge stack. Low risk gets a streamlined flow.

The harder part was the trade-off analysis. When we reduced friction through A/B testing, fraud did increase — predictably. But I evaluated that increase on two dimensions. First, portfolio tolerance: our annual goal was a 10% fraud reduction. If a change moved that goal by less than 0.5%, it was within tolerance relative to the revenue we were gaining. Second, downstream catch rate: our async engines and downstream systems caught a meaningful portion of what escaped at the relaxed friction point. So the net bad debt impact was materially lower than the gross fraud increase at the friction point.

In parallel, I identified a separate but related problem. As Amazon shifted to OTP-based sign-ins to reduce password dependency, OTP phishing emerged — bad actors tricking users into handing over their one-time codes. The standard assumption was "OTP entered correctly equals legitimate sign-in." That assumption was breaking down. I built a risk detection suite that evaluates the riskiness of the OTP session itself, not just whether the code was correct, and triggers additional verification when the session context is flagged.

The combined result: $18M in annual revenue unlocked from improved conversion and re-engagement. $476K in annual fraud reduction from the OTP phishing engine. And overall fraud performance maintained within our defined goal tolerance. We simultaneously made the flow easier for legitimate customers and harder to exploit for bad actors — opposite interventions on the same surface.

**Earned Secret:** Most security teams count challenges, not independence. Sequential challenges from the same channel don't multiply protection — they multiply friction. And in a layered security system, the true cost of reducing friction at one point is never the gross fraud increase there — downstream systems catch a meaningful portion. You have to model net bad debt through the full stack, not just at the point of change. Portfolio-goal framing turns a subjective risk debate into a data decision: "Does this move my annual fraud goal by enough to matter?"

---

---

## S004 — Teaching Someone to Say No
**Primary skill:** Mentorship / Leadership | **Secondary:** Coaching early-career talent | **Strength:** 4.0

### Deploy for
"Tell me about a time you developed a team member." / "Describe difficult feedback you gave." / "How do you build capability in your team?" / People leadership questions / "Tell me about a time you coached someone through a challenge."

---

### The Story

At Swiggy Central AI, my team members wear three hats: analytics professional, product manager, and program manager. One of my senior BAs was saying yes to every incoming request across all three areas. He was working 14-hour days across consecutive weeks. This wasn't a capability problem — it was a safety problem. He didn't feel safe declining in a high-demand environment where everyone believed their ask was the most urgent thing in the world.

My job was to coach him to build sustainable capacity management without damaging his stakeholder relationships or his own confidence.

I started by diagnosing the root cause correctly, which mattered. The inability to say no wasn't a skill gap — he knew how to prioritize. It was a psychological safety gap. Declining work in a high-stakes environment feels like letting people down when you don't have a framework and you don't have backing.

So I gave him a structure: prioritize by time horizon — today, this week, this month. For anything that doesn't fit: escalate to me. I'll handle the stakeholder conversation while you're building the muscle for it.

Then I absorbed the transition friction myself. When stakeholders came back to me because he'd redirected them, I set timeline expectations directly. I protected him from the social cost of learning — because that's the cost that stops people from ever really changing.

Gradually I stepped back. Stopped being the default backstop. Gave him room to handle stakeholders independently.

The signal that it had worked didn't come from him — it came from stakeholders. In our regular syncs, I started hearing unprompted: "The BA said he'd take it up in two weeks — his plate is full right now." Third-party confirmation that the change had stuck.

**Earned Secret:** Behavior change only happens when you create a safe practice environment — you have to absorb the social friction yourself during the transition period. And you know the coaching is real not when the person tells you they're doing better, but when third parties start reporting the change independently, without you asking.

---

---

## S005 — The Copilot Adoption Failure
**Primary skill:** Problem-solving | **Secondary:** Customer focus | **Strength:** 5.0 ⭐

### Deploy for
"Tell me about a time you failed." / "Something you'd do differently." / "Tell me about a time you were wrong about something." / Low engagement or adoption challenges / "How do you diagnose a difficult problem?" / Product sense questions on user behavior.

---

### The Story

At Swiggy, I owned building and driving adoption of internal copilots for business and ops teams — tools that replaced 24 to 48 hour analytics ticket waits with 15-minute answers. Genuinely valuable product. Persistently low adoption despite everything we tried.

We ran every standard intervention. User sessions, one-on-one walkthroughs, manager engagement — adoption spiked each time and fell back within a week. We escalated to a leadership mandate: track usage, report to HR. Adoption went up for two or three weeks, then fell again when the mandate relaxed. My co-founder's framing was that this was a bell curve adoption problem — power users at one end, reluctant adopters at the other who won't change without a mandate. Useful framework. Didn't actually explain why the mandate wasn't sticking.

So I went back to users directly — qualitative conversations, trend analysis, sitting with people while they used the tool. What I found was not what I expected.

The problem was expectation mismatch. Users were benchmarking the copilot against Google. Google gives you a result in one second. Our copilot took one to two minutes because of the LLM call plus data query latency. That felt broken to them. Not slower — broken.

But the copilot wasn't replacing Google. It was replacing a 24 to 48 hour analytics ticket queue. When users compared it to Google, it felt broken. When they compared it to the process it actually replaced, it was miraculous.

We fixed the reference point. Reframed the comparison explicitly — "you used to wait 24 hours for this; now it's 15 minutes." Changed the UX to an async notification model so the wait felt deliberate rather than broken. Kept the leadership mandate alongside the new framing.

Sustained adoption reached 60% of our target user base as active users. Every previous intervention had produced temporary spikes. This one produced lasting behavior change.

What I'd do differently: run qualitative research on user expectations before launch — specifically, what does this user compare this tool to? Don't assume they'll benchmark against the process being replaced.

**Earned Secret:** When adoption keeps spiking and falling despite repeated interventions, the problem is almost never willingness — it's mental model. Users were benchmarking against Google, not against the 24-hour ticket queue the copilot replaced. The same 15-minute response felt "broken" versus Google and "miraculous" versus a ticket queue. You don't fix a reference point problem by making the product faster — you fix it by explicitly reanchoring what users compare it to.

---

---

## S006 — The $50M Invisible Revenue
**Primary skill:** Problem-solving | **Secondary:** Technical depth | **Strength:** 4.0

### Deploy for
"Tell me about a time you identified a systemic problem no one else had solved." / Revenue impact questions / Cross-functional solution design / "Tell me about something you built from scratch." / Domain: supply chain, data architecture, B2B.

> **Deployment note:** Use as a supporting or secondary story — the context is 5–10 years old. Lead with Amazon stories. Deploy McKesson when the question specifically targets cross-industry problem-solving, revenue recovery, or systemic problem identification.

---

### The Story

McKesson had a known but unsolved revenue leakage problem from pharmaceutical chargeback misconfiguration. In the manufacturer-to-GPO-to-distributor supply chain, McKesson was under-claiming chargebacks when contracts were misconfigured — they'd sell at the correct lower price, but claim less than the full difference from manufacturers. By the time the discrepancy surfaced, chargeback books were closed. The revenue loss was permanent per unit. McKesson knew the problem existed; they couldn't solve it at scale. That's why they brought Fractal in.

I owned the solution design end to end. McKesson's engineers executed on the design; every design decision — approach, data architecture, technology selection — was mine.

The first step was diagnosing why the problem was unsolved despite being known. The bottleneck wasn't contract logic — the contracts themselves were clear. The bottleneck was entity resolution. The same hospital appeared with different names across manufacturer databases, GPO records, and McKesson's own systems. Without a unified entity map, you couldn't reconcile which contracts applied to which transactions. The revenue wasn't lost — it was structurally invisible.

I designed an automated contract management system using fuzzy matching to build golden records — probabilistic string matching to reconcile entity names across the three-party supply chain. I chose fuzzy matching deliberately: the entity name variations were systematic, not random. Legal names versus common names, abbreviations, parent and subsidiary relationships. Probabilistic matching with calibrated confidence thresholds was the right tool for systematic variation; a deterministic system would have broken on edge cases.

We deployed on McKesson's infrastructure using Fractal's full design spec, then scaled across the full contract portfolio as golden records were onboarded.

The result: $50M in previously unclaimed annual revenue recovered. That revenue was always McKesson's — it was structurally invisible because the data couldn't be reconciled across three systems with three different naming conventions.

**Earned Secret:** Revenue leakage at supply chain scale isn't invisible because it's unknown — it's invisible because entity resolution across three-party systems doesn't exist. The solution isn't better contract management; it's data architecture. The $50M was always there. We just built the infrastructure to see it.

---

---

---

## S007 — The Q2 ATO Course Correction
**Primary skill:** Prioritization / roadmap trade-offs | **Secondary:** Influence without authority | **Strength:** 4.5

### Deploy for
"Tell me about a hard prioritization call." / "Tell me about a time you disagreed with leadership and pushed back." / "Tell me about a time you influenced without authority." / "Tell me about a time you had to course-correct mid-execution." / "How do you handle a goal going RED."

> **Ownership framing note:** You were the contributing PM — your principal owned the goal. Present as: "I was a contributing PM who identified what leadership had missed and made the case for course-correcting." Don't present it as "I decided to reprioritize the roadmap." If asked: "What happened to the work you deprioritized?" → "It shipped in Q3. Deliberate trade-off — we accepted a quarter's delay on an input metric to protect the output metric."

---

### The Story

Our team's Q2 goal was to hold Account Takeovers at 22,000 per week. We were at 33,000 — 50% above baseline and moving in the wrong direction. I was a contributing PM on this goal. The principal who owned it, along with ML leadership, wanted to stay the course: we had a significant ML initiative in flight focused on Payment Method Addition fraud, and the view was it would move the needle once it shipped.

I disagreed. When I analyzed the ATO spike, two patterns drove more than half the increase: frauds on LoginWithOTP from new devices, and frauds on 2FA from new devices. The roadmap initiative was designed to catch post-sign-in fraud — payment method additions. It was solving the wrong layer. Even if it shipped perfectly, it wouldn't touch the vectors actually driving the goal RED.

Before I brought this to leadership, I worked through the prioritization logic. We had two unmitigated risk buckets: one large — OTP and 2FA sign-in fraud — with existing controls that needed strengthening; and one small — Payment Method Addition — with zero controls at all. The instinct is to prioritize the zero-controls problem first, because "at least the other has something." I went the other way. I led with contribution-to-goal: the OTP and 2FA bucket accounted for 50%+ of the goal miss. The Payment Method Addition bucket was a small contributor. Fix the large leaking bucket before you go patch the small dry one.

When I brought this to my principal and ML leadership, the pushback was real. ML's concern was legitimate — stopping mid-execution on Payment Method Addition would cause context loss, and resuming next quarter risked their EoQ delivery. I didn't argue with that concern. I reframed the stakes: what we were defending was an input metric. What we were missing was the output metric. ATOs had jumped from 22K to 33K per week. The roadmap line item moved a tributary. The goal measured the river. I laid out four things clearly: exactly where the problem was, the attribution to the goal miss, what needed to be done, and what the goal curve would look like if we acted. I committed personally to running a bi-weekly tracking call to maintain accountability.

They agreed to move two medium-sized ML line items to Q3.

With that bandwidth freed, we ran weekly pattern analysis. We found fraudsters were targeting older Android devices that weren't sending the full signal set our risk models needed — we reduced risk thresholds for that cohort to 0.1 so any detectable risk triggered mitigation. For the 2FA vector, we discovered Amazon had paused risk mitigation for 2FA sign-ins due to CX constraints — fraudsters had exploited this. A long-term fix was two quarters away, so we built analytics-based offline jobs, identified the highest-risk cohorts, and took manual mitigation action. Every change ran as an A/B test measuring fraud savings against revenue impact to protect good customers.

We brought ATOs from 33,000 per week back to 22,000 — the original goal baseline. Payment Method Addition shipped in Q3. That was a deliberate trade-off: we accepted a quarter's delay on an input metric to protect the output metric. In retrospect, it was the right call.

**Earned Secret:** When a goal goes RED, the instinct is to trust the roadmap and give it time. The harder move is to question whether the roadmap is even solving the right root cause — a roadmap can execute perfectly against its input metrics and still miss the output metric entirely. And when you have limited bandwidth and two unmitigated risk buckets, don't default to fixing zero-controls first. Lead with contribution-to-goal. The most effective way to break roadmap paralysis from a non-authority position isn't to argue about sequencing — it's to make the output metric undeniable.

---

---

---

## S008 — The Build Decision I Lost
**Primary skill:** Disagree and commit | **Secondary:** Strategic thinking / product architecture | **Strength:** 4.0

### Deploy for
"Tell me about a time you disagreed with a leadership decision." / "Tell me about a time you didn't get your way — how did you handle it?" / "Disagree and commit." / Build vs. buy / vendor strategy questions.

> **Note:** This is your "disagree and commit" story — where you made your case, lost, and executed well anyway. S007 is your story for disagreement where you *changed* the outcome. Don't use both in the same interview loop. Attack surface: "With hindsight, who was right?" — have a genuine answer, not a diplomatic non-answer.

---

### The Story

At Swiggy, we were trying to solve the analytics bandwidth bottleneck. Every business, ops, or sales query had to go through the analytics team — either as an ad-hoc request or a sprint ticket, waiting 24 to 48 hours for a number that should take seconds. We wanted to build a Text2SQL LLM agent: a user asks a natural language question, the agent converts it to SQL, queries the data warehouse, and returns the answer directly.

The core architectural decision was whether to build the LLM agent layer internally or use a vendor. Leadership's position was clear: Swiggy's core competency is food and commerce, not AI infrastructure. A vendor would stay current on model improvements and spare us the maintenance burden.

I disagreed. My argument was two things. First, vendor roadmaps are built around what's common across all their clients. If a feature is P0 for Swiggy but P3 for the majority of their customer base, it will never get prioritized. You don't get to be a high-priority customer on a standard SaaS contract — you get the weighted average of everyone's needs. Second, this product required deep domain customization. The context layer alone needed to encode how Swiggy thinks about metrics — what does restaurant degrowth mean, what four signals do you look at, how do you run a root cause analysis on conversion. Platform-based vendor tools constrain what you can build at that level of nuance.

Leadership heard the argument and made a different call. Go with vendors. I didn't agree, but I committed fully.

What I controlled was the architecture. I designed the system in three modular layers: the LLM agent itself (the vendor layer), the domain context (our own IP, built with analytics teams per business domain), and the data connections (Snowflake and Databricks, which we already had). By keeping the vendor contained to one of three components, I made sure the decision wasn't permanent — we could swap in a different model or build internally without rebuilding the whole product. We onboarded two vendors, built out the platform, and reached 60% TAM adoption. Analytics queries that used to take 24 to 48 hours now returned answers in 15 minutes.

We onboarded two vendors, built out the platform, and reached 60% TAM adoption. Analytics queries that used to take 24 to 48 hours now returned answers in 15 minutes.

My concern materialized exactly as I'd predicted. Features we needed — faster context building, connecting to local datasources, scheduling prompts — were all deprioritized by the vendor because they weren't common enough across their client base. They weren't wrong to deprioritize them. They just weren't our P0s, and that's the point.

If asked whether leadership made the right call: they were right for where we were. They didn't want another team managing AI infrastructure when they could vendorize it — that's a legitimate call at an early stage. The vendor approach got us to 60% adoption on core use cases. It wasn't the wrong call for where we were. What I'd say is different now: the P0 prioritization concern is real and will matter more as we want to go deeper. The modular architecture means we can make that move without rebuilding from scratch when we get there.

**Earned Secret:** In a build vs. buy debate, the strongest argument against vendors isn't "we'll build it better" — it's "our P0s will never be their P0s." A vendor's roadmap is a weighted average of all their customers' needs. And when you lose a build vs. buy decision, don't passively accept the vendor dependency. Architect so the vendor is one swappable component, not the foundation. Disagree and commit — but build for optionality.

---

---

---

## S009 — The Phishing Blind Spot
**Primary skill:** Product strategy / vision setting | **Secondary:** Technical depth | **Strength:** 4.5

### Deploy for
"Tell me about a product area you defined from scratch." / "Tell me about a time you set the strategic direction for a new problem space." / "Tell me about a 0→1 product you owned end-to-end." / "Tell me about a time you identified a gap no one else had seen."

> **Ownership:** You drove both strategy and execution across all four pillars.

---

### The Story

It started with customer anecdotes — a handful of complaints about suspicious Amazon links. Customers had clicked something that looked like Amazon but wasn't: the URL was off, amaz0n.com instead of amazon.com. They'd entered their credentials on a fake site that pushed them through to the real Amazon, so they got a valid session — but so did the fraudster who had just collected their email and password.

When I investigated, the only signal this entire journey left was the referrer URL — the site the customer came from just before landing on Amazon. I used that signal to size the problem. What I found: phishing-attributed fraud represented 8% of Amazon's total Account Takeover volume, with zero detection systems and zero mitigation in place. A completely invisible category.

The reason it had stayed invisible was structural. Amazon's existing risk evaluation systems assessed customer attributes at sign-in. But phishing attacks invert those signals entirely. The good customer — the victim — looks risky: suspicious referrer, new device, unusual behavior. The fraudster looks completely clean: valid credentials, familiar device, normal sign-in pattern. You cannot solve this by improving an attribute-based model. You're evaluating the wrong thing.

I defined this as a new fraud category requiring a strategy across four pillars simultaneously: proactive prevention, detection, mitigation, and customer experience.

For proactive prevention, we built a daily analytics job that scanned clickstream data to identify customers who had visited known or suspected phishing sites — before they'd even tried to sign in. When the job flagged a customer, it reset their credentials preemptively. We also fed those signals into an ML model to classify referral links as good or bad, building an expanding library of known phishing domains.

For detection, we built a referrer signal detection engine at sign-in: when a customer's referring URL matched patterns of known phishing sites, it raised the overall risk signal. We also integrated phishing signals into the async engine — the same post-sign-in system we already ran. After a sign-in completed, the async engine checked whether any site in the customer's recent referral chain was a phishing domain. If yes: the good customer had signed in, but the fraudster also had their credentials and was coming. That required immediate action.

For mitigation, we used the same tiered approach: lower-confidence signals triggered session logout; higher-confidence signals triggered a full password reset, evicting the fraudster even from active sessions. We also gathered every new phishing domain we detected and worked with takedown vendors to get them removed from the internet — slowing the pace at which fraudsters could spin up new phishing infrastructure.

For customer experience, we sent proactive notifications to affected customers — telling them we had detected they'd clicked a phishing site and had reset their password as a precaution. Critically, we also told them exactly which sites they had visited. That detail mattered: without it, a message saying "we reset your password" looks exactly like the phishing attack it's trying to undo. Transparency was the CX design.

The result: phishing fraud contribution dropped from 8% of Amazon's total Account Takeover volume to under 3%.

**Earned Secret:** Phishing fraud is invisible to attribute-based risk evaluation not because the models are unsophisticated — but because it inverts every signal the model was built to read. The victim looks suspicious; the fraudster looks clean. You can't solve an inversion problem by improving what you're measuring. You have to change what you measure. The referrer URL is the only honest signal in the entire journey — not who is signing in, but where they came from. And when you discover an undetected fraud category, the measured 8% understates the true problem — undetected fraud is definitionally unmeasured. That reframe is what justifies building from scratch.

---

---

## Quick Reference — Deploy Matrix

| Story | Best question types |
|-------|-------------------|
| S001 — 2B Account Problem | Cross-org alignment, influence without authority, most complex initiative, navigating ambiguity |
| S002 — Async Fraud Engine | Technical depth, 0→1 build, ML/AI product, most complex system, trade-offs |
| S003 — $18M Friction Trade-off | Hard decisions, competing priorities, security vs. UX, data-driven judgment, broad multi-outcome initiative |
| S004 — Teaching Someone to Say No | People leadership, developing a team member, coaching, giving difficult feedback |
| S005 — Copilot Adoption Failure ⭐ | Failure/learning, being wrong, adoption/engagement, diagnosing a hard problem |
| S006 — $50M Invisible Revenue | Systemic problem identification, revenue impact, from-scratch build *(use as secondary)* |
| S007 — Q2 ATO Course Correction | Hard prioritization, disagreeing with leadership, influencing without authority, course-correcting mid-execution, goal going RED |
| S008 — The Build Decision I Lost | Disagree and commit, didn't get your way, build vs. buy, vendor strategy, leadership made a call you disagreed with |
| S009 — The Phishing Blind Spot | Product strategy from zero, 0→1 product, gap no one had seen, new problem space, strategic direction-setting |
