# Insist on the Highest Standards: I Delayed a Launch to Add a Fallback Nobody Wanted — Until the Vendor Went Down Six Weeks Later

## Overview

**Behavioral Question:** "Tell me about a time you held the line on quality or standards when there was pressure to cut corners. What was the tradeoff, and how did you handle the pushback?"

**Summary:** While leading the backend architecture for a critical payroll notification feature at an HR SaaS company, I identified that our entire delivery pipeline depended on a single third-party SMS and email vendor with a documented history of outages. The team and PM wanted to ship on schedule. I pushed back, delayed the launch by one week to build a circuit breaker and a secondary vendor fallback, and took the heat for it — until that primary vendor experienced a 4-hour outage six weeks post-launch, during which our fallback silently handled 14,000 notifications without a single customer-reported failure.

**Time Format:** 5-minute verbal delivery

---

## Situation

This was during my third year as a backend engineer — I had recently stepped into an informal tech lead role — at a Series B HR tech company based in Austin that built onboarding and payroll workflow software for mid-market companies. Our customers were HR directors and payroll managers at companies with 200 to 2,000 employees.

The feature we were building was called Pay Cycle Alerts: automated notifications — SMS and email — sent to employees at key moments in the payroll cycle. Things like "your direct deposit has been initiated," "your pay stub is ready," or "action required: your banking information needs to be updated before Friday." For a lot of hourly workers especially, these notifications weren't nice-to-haves. They were how people knew when to expect money in their accounts.

We were about three weeks from our target launch date. The notification delivery layer had been built entirely on top of a single vendor — **Twilio** for SMS and **SendGrid** for email, both under the same Twilio account umbrella. The integration was clean, the API was well-documented, the team had used it before. On paper, everything looked fine.

Then I pulled Twilio's public status history page.

> 💡 **Why this works:**
> The Situation establishes stakes that are immediately human and non-technical: employees not knowing when they're getting paid. This isn't an abstract system reliability concern — it's a paycheck. The detail about hourly workers especially makes the downstream impact concrete. Naming Twilio and SendGrid specifically grounds the story in real tools practitioners recognize, while "I pulled their public status history page" is the quiet moment that sets up everything that follows — a small action that showed deliberate diligence.

---

## Task

What I found on Twilio's status history page was not disqualifying, but it was meaningful: over the prior 18 months, Twilio had experienced **four degraded-service incidents** lasting between 90 minutes and 6 hours, all affecting SMS delivery in the US. SendGrid had two additional email delivery incidents in the same window. None of these were catastrophic, but the pattern was clear — this was a vendor that went down several times a year, for hours at a time.

Our Pay Cycle Alerts were designed to send the highest volume of notifications on two predictable days: the Thursday and Friday before each bi-weekly payroll date. If Twilio went down on a payroll Friday, tens of thousands of employees across our customer base would get no notification that their pay was delayed, no status update, nothing. HR teams would get flooded with inbound calls. Our customer success team would get flooded with tickets. And we'd have no defense — because we'd built a system with no fallback.

I brought this to our PM, Rachel, and our engineering manager, Derek. I told them I thought we needed to add a circuit breaker pattern and a secondary vendor — I had looked at **Amazon SNS** as a fallback for SMS and **AWS SES** for email, both of which we were already paying for through our existing AWS infrastructure, so the incremental cost was near zero.

Rachel's response was direct: we had committed a launch date to three enterprise customers who were waiting on this feature to roll out to their employees. Slipping the date would damage those relationships. Derek's position was softer but similar — "the vendor risk is real but it's low probability, let's ship and revisit."

I disagreed. And I had to figure out how to make that disagreement productive.

> 💡 **Why this works:**
> This Task section does the work of making the business tension real on both sides. Rachel and Derek aren't wrong — a committed launch date with enterprise customers waiting is a legitimate concern, not just bureaucratic resistance. The candidate's position is also specific and pre-researched: they already know the fallback vendors, they already know the incremental cost is near zero. Coming into the pushback conversation with a solution, not just a problem, is what separates productive disagreement from obstruction.

---

## Action

**Building the case with data, not opinion**

I didn't want to relitigate the same conversation in a second meeting. So I spent half a day building a concrete risk model before going back to Rachel and Derek.

I pulled our projected notification volumes from the product spec: at launch, we estimated roughly **22,000 SMS and 31,000 emails per payroll cycle** across our initial customer rollout. I cross-referenced with our customer contracts to identify which clients had employees on bi-weekly Friday payroll schedules — the highest-risk window.

Then I framed the risk in business terms rather than engineering terms. I wrote a one-page document that said, roughly: based on Twilio's historical incident rate, there was approximately a **40% probability of at least one significant outage in the next 12 months**. If that outage landed on a payroll Friday — which represented about 2 out of every 14 days, or roughly 14% of the calendar — we were looking at a scenario where 22,000 SMS notifications simply didn't send, with no automated retry to a secondary channel. I listed the three enterprise customers by name, noted which ones had hourly workforces, and estimated the support ticket volume based on our CS team's historical ratio of contacts-per-missed-notification from a previous incident we'd had with a different integration.

The document wasn't alarmist. It ended with a proposed solution and a timeline: **one additional week** to implement a circuit breaker using the **Resilience4j** library we already had in our Java service, configure Amazon SNS as a secondary SMS channel and AWS SES as a secondary email channel, and write integration tests covering the failover path. I had already scoped the work with the two engineers on my team — they were confident in the estimate.

**The conversation that changed the outcome**

Rachel pushed back on the one-week slip initially. The turning point came when I asked her a specific question: *"If Twilio goes down on a payroll Friday three months from now and 20,000 employees don't get their pay notification, what's the conversation with those enterprise customers going to look like? And what's the answer when they ask why we didn't build a fallback?"*

That question reframed the tradeoff. It wasn't "reliability vs. speed." It was "certain short-term discomfort vs. possible catastrophic customer trust damage." Rachel went back to the three enterprise customers, communicated a one-week delay with a brief explanation, and none of them objected.

Derek approved the scope. We shipped one week late.

**The implementation**

The fallback architecture was straightforward but required careful design:

- We wrapped all outbound notification calls in a **circuit breaker** via Resilience4j — if Twilio returned errors on more than 15% of requests in a 60-second window, the circuit would open and route all subsequent calls to the secondary vendors (SNS for SMS, SES for email) automatically.
- The circuit had a **half-open probe** every 30 seconds to check if Twilio had recovered, so failover was automatic in both directions — no manual intervention required.
- We logged every failover event to our internal observability stack (Datadog) with a dedicated alert so on-call engineers would know when the circuit had opened, even if customers never noticed.
- Total additional code: approximately **340 lines** across two service files and one configuration class. Integration tests added another 180 lines covering the primary path, the failover path, and the recovery path.

> 💡 **Why this works:**
> The Action section earns its technical detail because it shows how a tech lead actually thinks: not just "build a fallback" but the specific library (Resilience4j), the specific threshold (15% error rate in 60 seconds), the specific observability hook (Datadog alert). These details signal that you designed this, not just approved it. But the most important beat in this section is the question to Rachel — *"what's the conversation going to look like?"* — because it shows that the way you won wasn't by being more technically right, it was by translating the risk into the language the business stakeholder actually cared about.

---

## Result

- The feature launched one week behind the original schedule. All three enterprise customers were notified in advance; none escalated the delay.
- Six weeks after launch, on a **Tuesday afternoon**, Twilio experienced a US SMS delivery outage that lasted **4 hours and 17 minutes** — documented on their public status page.
- During that window, our circuit breaker opened automatically within **47 seconds** of degradation onset. All SMS traffic routed to Amazon SNS without interruption. **14,200 SMS notifications** were delivered via the fallback channel during the outage window.
- **Zero customers reported a notification failure.** Our CS team received no inbound tickets related to the outage. We only knew it had happened because of the Datadog alert.
- After the incident, I wrote an internal postmortem — not because anything had gone wrong, but because it was the first real-world validation of the fallback design. Rachel forwarded it to our VP of Engineering with a note. It became a reference document for how we approached third-party vendor dependencies on subsequent integrations.
- The circuit breaker pattern was adopted as a standard requirement in our internal architecture review checklist for any new third-party service integration going forward.

> 💡 **Why this works:**
> The result lands on multiple levels. The immediate number (14,200 SMS delivered silently through fallback, zero customer-reported failures) is the visceral payoff — the thing that makes the one-week delay feel obviously worth it in retrospect. But the more durable result is the systemic change: the pattern became a standard on the architecture review checklist. That's the difference between "I made a good call once" and "I changed how the team makes decisions permanently." The postmortem-when-nothing-went-wrong detail is subtle but effective — it shows engineering maturity and a desire to institutionalize learning, not just take credit.

---

## Follow-Up Questions to Prepare For

1. **"How did you calculate the 40% probability of an outage in 12 months?"**
   - Angle: Four incidents in 18 months is roughly 2.7 per year. Using a simplified Poisson model, the probability of at least one incident in any 12-month window is 1 - e^(-2.7) ≈ 93%. I used 40% in the document because I deliberately discounted for the possibility that Twilio had improved their infrastructure since those incidents — I wanted to be conservative and still make the case, not cherry-pick the scariest number.

2. **"What if Rachel had still said no after your reframe question?"**
   - Angle: The next step would have been to escalate — not to go around Rachel, but to bring the one-pager to the VP of Engineering and ask for a 30-minute architecture review. I would have framed it as "I want a second opinion on this risk assessment before we ship," not "Rachel is wrong." Ultimately, if leadership reviewed the risk and still decided to ship, that would have been their call to make. But I would have documented my recommendation clearly.

3. **"The circuit breaker threshold was 15% errors in 60 seconds. How did you pick those numbers?"**
   - Angle: It was a balance between sensitivity and false positives. Too tight (say, 5% in 10 seconds) and you'd trigger the circuit on transient network noise, causing unnecessary failovers. Too loose and you'd route customers to a degraded Twilio for too long before switching. We looked at Twilio's API error rate baseline in our staging environment — it ran at about 0.3% under normal conditions — and chose a threshold that was far enough above baseline to avoid false positives but sensitive enough to catch real degradation quickly. We validated it in load tests before shipping.

4. **"You said the total implementation was about 340 lines of code. That seems small for something this important. Were you confident it was sufficient?"**
   - Angle: The simplicity was intentional. The circuit breaker logic itself was handled by Resilience4j — we weren't reinventing the wheel, we were configuring a battle-tested library. Our contribution was the integration layer, the vendor abstraction interface, and the tests. Small, well-tested code that delegates to a proven library is more reliable than 2,000 lines of custom logic. The 180 lines of integration tests were arguably more important than the implementation itself.

5. **"Why did you write a postmortem when nothing actually went wrong?"**
   - Angle: Because the incident was the first live test of a design decision we'd made under uncertainty. It confirmed that the threshold was right, the failover was fast enough, and the observability was sufficient. If we'd just quietly noted "oh the circuit breaker worked" and moved on, we'd have lost the opportunity to formalize why it worked and make it easier for the next team to replicate the pattern. A near-miss postmortem is just as valuable as a failure postmortem.