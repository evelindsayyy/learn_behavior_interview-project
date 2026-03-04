# Earn Trust: How I Over-Promised to Our Biggest Client, Damaged Two Relationships at Once, and Had to Earn My Way Back

## Overview

**Behavioral Question:** "Tell me about a time you made a significant mistake at work. What happened, what was the impact, and what did you do about it?"

**Summary:** As a PM at a healthcare SaaS company, I committed to a custom feature delivery timeline to our largest enterprise client without properly validating it with engineering — under pressure from sales to close a renewal. The feature shipped six weeks late. I lost the client's trust, fractured my relationship with the engineering lead, and had to rebuild both through a combination of radical transparency, process change, and sustained follow-through over the next quarter.

**Time Format:** 5-minute verbal delivery

---

## Situation

This was during my second year as a Product Manager at a Series B healthcare SaaS company in Chicago. We built workflow automation software for mid-sized outpatient clinics — think scheduling, billing coordination, and care gap tracking. Our customers were clinic operations directors and practice administrators, not engineers.

Our largest client was a regional clinic network in the Midwest with 14 locations and about 320 staff using our platform daily. They represented roughly **$480K in ARR** — about 18% of our total revenue at the time. Losing them would have been a material event for the company.

It was late Q3, and their annual renewal was coming up in eight weeks. Their VP of Operations — I'll call her Patricia — had been flagging a feature gap for months: she needed a **bulk patient status update tool** that would let her staff update dozens of records simultaneously instead of one by one. Her team was spending an estimated 11 hours per week on manual data entry because this feature didn't exist. She'd made it clear: if we couldn't commit to delivering it before renewal, they were going to evaluate competitors.

> 💡 **Why this works:**
> This Situation is deliberately grounded in business and human stakes rather than technical ones. $480K ARR, 18% of company revenue, a named stakeholder (Patricia) with a real operational pain point — these make the story feel consequential without requiring a single line of code. The 11 hours per week detail makes the client's frustration legitimate and sympathetic. The reader already senses where this is going, and that tension is intentional.

---

## Task

My job, as the PM owning this account from the product side, was to assess whether we could realistically deliver the bulk update feature before the renewal date — and communicate that honestly to both the client and our sales team.

That's what I should have done. What I actually did was more complicated.

Our Head of Sales — who had a lot riding on this renewal personally — pulled me into a call with Patricia and, in the moment, directly asked me: *"Can we commit to having this feature ready in six weeks?"* I hadn't done any scoping with engineering. I didn't know the answer. But I was in the room, Patricia was waiting, and the sales pressure was palpable.

I said yes.

I told Patricia we would deliver the bulk patient status update feature within six weeks. I framed it as a commitment, not an estimate. She thanked me, said that was exactly what she needed to hear, and the renewal conversation moved forward positively.

Immediately after the call, I knew I had made a mistake.

> 💡 **Why this works:**
> This Task section does something most candidates are afraid to do: it shows the *moment* of failure in slow motion, with full self-awareness. "I hadn't done any scoping with engineering. I didn't know the answer." — that's honest and specific. The social dynamics are real: a sales leader applying implicit pressure, a client waiting for an answer, a PM who wanted to be helpful in the room. Interviewers have been in versions of this situation. What makes this resonate is that the candidate doesn't blame the sales lead — they own their choice.

---

## Action

**The first 48 hours: facing what I'd done**

I went to our engineering lead — I'll call him Marcus — the next morning and walked him through the commitment I'd made. I didn't soften it or frame it as a question. I told him exactly what I'd said on the call and asked for an honest read on feasibility.

Marcus's reaction was measured but direct. The bulk update feature had dependencies on our patient data model that would require careful migration logic to avoid corrupting records — this was a medical records context, data integrity wasn't optional. His initial estimate was **ten to twelve weeks**, not six. He was frustrated, and he had every right to be. He'd been clear in previous sprint planning conversations that this feature was complex, and I had bypassed that entirely.

I didn't try to negotiate the timeline down on the spot or ask him to "find a way." I thanked him, told him I was going to own the mistake, and asked if we could meet the next day to figure out what a realistic path looked like.

**Re-scoping: finding what was actually deliverable**

Over the next three days, Marcus and I worked through the feature requirements together — something I should have done before the client call. We broke the bulk update tool into components:

- **Phase 1:** Bulk status updates for a filtered subset of fields (the 4 most-used fields, covering ~70% of Patricia's team's manual work). No data model migration required. Estimated: **5 weeks**.
- **Phase 2:** Full bulk update with extended field support, including the migration logic. Estimated: **additional 8 weeks** after Phase 1.

Phase 1 wouldn't be everything I had promised. But it would meaningfully address the core pain point within a timeline close to what I'd committed.

**The harder conversation: calling Patricia**

I called Patricia directly — no sales lead on the line, just me. I told her I owed her an honest correction. I explained that I had committed to a timeline on the call without having properly validated it with the engineering team, that I had been wrong to do that, and that the full feature as scoped would take longer than six weeks.

Then I told her what we could actually deliver: Phase 1 in five weeks, covering the bulk updates for the four highest-volume fields that accounted for the majority of her team's manual work. I gave her specific numbers — her 11 hours per week would likely drop to approximately 3 hours, based on the field usage data we had from her account logs.

I also told her I was committing to a bi-weekly check-in with her directly — not routed through account management — so she would have direct visibility into progress.

She was quiet for a moment. Then she said she appreciated me calling personally rather than having someone else deliver the news. The renewal conversation became more uncertain, but it didn't collapse.

**Rebuilding with Marcus**

I proposed a change to our account commitment process: no customer-facing delivery timelines for any feature without a written engineering estimate sign-off first — even in live sales calls. I drafted a one-page policy, brought it to our Head of Product and Head of Engineering jointly, and got it adopted as team protocol. I also started attending Marcus's sprint planning meetings biweekly to better understand capacity constraints before they became relevant.

> 💡 **Why this works:**
> The Action section shows three distinct types of work: **internal accountability** (the conversation with Marcus, without minimizing or deflecting), **creative problem-solving** (the Phase 1 / Phase 2 reframe that creates a partial win), and **direct client communication** (calling Patricia yourself, not routing through layers). The social texture here matters — calling Patricia personally rather than having sales handle it, not asking Marcus to "find a way" — these are judgment calls that reveal character. The process change at the end shows that the candidate didn't just fix this instance; they fixed the system.

---

## Result

- Phase 1 of the bulk update tool shipped in **five weeks and two days** — two days past the revised commitment, but within acceptable range. Patricia's team's manual update time dropped from 11 hours per week to approximately **2.5 hours** — better than the estimated 3, because her staff found additional use cases for the tool once it was live.
- The client **renewed** — at the same ARR, not an expansion, but a renewal. Patricia told our account manager that the direct communication during the delay had actually increased her confidence in our team, not decreased it. She said she'd worked with vendors who hid problems until they became crises; the transparency was unusual and appreciated.
- Phase 2 shipped **eleven weeks after Phase 1**, which Marcus hit within his original estimate. Patricia's team reached near-zero manual update work by end of Q1 the following year.
- The commitment protocol I drafted was adopted and is still in use. In the two quarters following its adoption, our team had **zero instances** of customer-facing deadline misses tied to under-scoped commitments.
- My relationship with Marcus recovered — not immediately, but over the following quarter. He later told me the morning-after conversation was what changed his read on the situation. He said, and I'm paraphrasing: *"Most PMs would have come in asking me to make it work. You came in telling me you screwed up. That's different."*

> 💡 **Why this works:**
> This Result section is deliberately not a triumphant close. The client renewed at flat ARR — not an expansion. That honesty is important; overselling the outcome would undercut the authenticity of the whole story. The most powerful beat is Marcus's quote at the end — it names the thing the whole story was trying to demonstrate: that owning a mistake directly is rarer and more valuable than most people think. The process change result (zero deadline misses in two quarters) gives the story systemic impact without feeling inflated.

---

## Follow-Up Questions to Prepare For

1. **"Why did you say yes on the call in the first place? What were you thinking?"**
   - Angle: Be honest: there was social pressure, a client waiting for an answer, and a sales lead who had made the question feel like a team commitment, not a personal one. But ultimately you made the call to say yes, and you own that. The lesson is about the difference between being helpful in the moment and being reliable over time — and how those two things can conflict.

2. **"What would you do differently if you were in that same call today?"**
   - Angle: Say something like: "I'd ask for a 24-hour hold before confirming any delivery commitment. Most clients would rather wait a day for an honest answer than hear a confident one that turns out to be wrong. If the sales dynamic makes that feel impossible, that's a process problem worth surfacing separately."

3. **"How did the Head of Sales react when you told him you were calling Patricia directly?"**
   - Angle: He wasn't thrilled initially — he wanted to manage the communication. But you held the position that the relationship repair needed to come from the person who made the commitment. He ultimately agreed, and the outcome vindicated the approach. This is a good moment to show Have Backbone without making the sales lead a villain.

4. **"You mentioned the renewal came in at flat ARR instead of an expansion. Was that considered a failure internally?"**
   - Angle: Candidly, yes — the account had been tagged as an expansion target, and