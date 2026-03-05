# Practice Until You're Not Nervous: AI Mock Interviews

> Build your own AI interviewer, complete 3 full mock interviews, get diagnostic reports, and share with your mentor.

---

## Overview

You've written your cases. You've studied the exemplary stories. Now it's time to **open your mouth and speak.**

Here's what happens to most candidates: they write beautiful STAR stories on paper, then freeze up the moment they're in an actual interview. Nerves kick in. Follow-up questions throw them off. They lose track of time. The story that looked great in a document comes out jumbled and vague.

**Writing and speaking are two completely different skills.** You can only develop speaking skills by actually speaking—under pressure, with follow-ups, without looking at your notes.

In this lesson, you'll build an AI mock interviewer. It acts like a real Amazon interviewer: no encouragement, no small talk, just pointed questions and hard follow-ups. After each session, it generates a diagnostic report telling you exactly what worked and what didn't.

**Goal: Complete 3 full mock interviews, each covering a different LP.**

---

## Learning Objectives

**Why is mock practice more important than writing cases?**

Writing is "organizing your thoughts." Mock practice is "testing your output." You might have a beautifully written case, but in an actual interview:

- You freeze up and forget what to say
- Follow-up questions catch you off guard
- You ramble and go off-topic
- Your 5-minute story turns into 10 minutes

These problems **only surface when you speak out loud.** The beauty of AI mock interviews:

- **Available anytime** — No scheduling with mentors, practice whenever you want
- **No embarrassment** — Mess up as badly as you need to, no one's judging
- **Real follow-ups** — Every real interview has probing questions, and the AI will train you on them
- **Diagnostic feedback** — Get detailed reports after each session

By the end of this lesson, you will:

1. Know what problems you have when speaking (not writing)
2. Get comfortable being probed—follow-ups won't catch you off guard anymore
3. Have 3 diagnostic reports with clear improvement directions

---

## Prerequisites

- Completed Lesson 03: You have at least 3 written LP cases
- Completed Lesson 04: You've read exemplary cases and know what good looks like
- A Claude Pro account (to create Claude Projects)

---

## What You'll Build

Your own **AI Mock Interviewer Project** that you can use repeatedly.

The practice flow:
1. Type `start` to begin
2. Pick one question from a list of 10
3. Tell your story using voice or text
4. The AI asks 3 follow-up questions
5. You get one final chance to summarize or clarify
6. The AI generates a diagnostic report

---

## Key Concepts

### Interview Mode vs. Debrief Mode

This AI has two "personalities":

**Interview Mode (while answering)**
- Calm, professional, no encouragement
- Follow-ups cut to the core—no "great answer" feedback
- Simulates a real Amazon interviewer's style

**Debrief Mode (after the report)**
- Friendly, encouraging, constructive
- Helps you understand what to improve
- You can discuss the report contents

### What's in the Diagnostic Report?

After each session, the AI generates a comprehensive diagnostic report:

- **STAR Reconstruction** — Your story restructured into a clean, organized version
- **LP Alignment Analysis** — Which LPs did your answer actually demonstrate?
- **Section-by-Section Feedback** — What was good, what was vague
- **Follow-Up Response Review** — How well did you handle the 3 probing questions
- **Scoring (0-5)** — With detailed rubric criteria
- **Top 3 Improvement Actions** — Prioritized next steps

### One Question Per Session

This is important. Don't try to cram multiple questions into one conversation—that dilutes the diagnostic feedback. Want to practice another question? Start a new conversation.

---

## Exercises

### Exercise 1: Build Your AI Mock Interviewer

**Step 1: Create a Claude Project**

Log in to [Claude.ai](https://claude.ai), click "Projects" in the left sidebar, and create a new project named `Behavioral Interview Simulator`.

**Step 2: Copy the System Prompt**

Paste the following prompt into the project's "Instructions" field:

👉 [Behavioral Interview Simulator - English Prompt](./docs/projects/mock-interview/00-instruction.md)

**Step 3: Test It**

Type `start` in the chat and verify that the AI generates 10 questions as expected.

**Important**: This Project belongs to you. If you want to share it with your mentor, you must **share the project first, then share the chat links.** Sharing only the chat link won't work—your mentor won't be able to see it.

---

### Exercises 2-4: Complete 3 Mock Interviews

**Each session flow:**

1. Start a new conversation (within the same Project)
2. Type `start`
3. Pick one question from the list of 10 (choose an LP you've already written a case for)
4. Tell your complete story using voice or text
5. Answer the AI's 3 follow-up questions seriously
6. Use the final summary opportunity to add or clarify anything
7. Receive your diagnostic report

**Cover different LPs across your 3 sessions**, for example:
- Session 1: Deliver Results
- Session 2: Ownership
- Session 3: Learn and Be Curious

**Tips:**

- **Use voice input** — It's closer to a real interview feel. Claude supports voice input (click the microphone icon)
- **Don't look at your notes** — Try to tell the story from memory and see how far you get
- **It's okay if you can't answer a follow-up** — That's the point of practice. Exposing weaknesses is how you improve

---

## Assignment

Complete **3 mock interview sessions**, each covering a different LP, then share with your mentor.

### Requirements

1. **Build the Claude Project** — Using the provided prompt
2. **Complete at least 3 mock interviews** — Each with a different LP question
3. **Share with your mentor for targeted feedback** — Share the project first, then share the 3 chat links

### What to Submit

- 1 Project share link (so your mentor can access the Project)
- 3 Chat links (one for each mock interview conversation)

### Time Estimate

Each mock interview takes about 20-30 minutes (including reading the diagnostic report). Total: 1-2 hours.

You can spread this across multiple days—one session per day works great.

---

## Mentor's Note

**Why this lesson is about speaking, not writing:**

I've seen it countless times: students with beautifully written cases who completely fall apart in actual interviews. The reason is simple: **writing and speaking are fundamentally different skills.**

When you write, you can revise endlessly, choose words carefully, restructure as needed. When you speak, you get one shot. You have seconds to organize your thoughts, control your pacing, and handle curveballs. That skill only develops through practice.

The value of AI mock interviews is **low-cost repetition.** You don't have to worry about wasting your mentor's time. You don't have to feel embarrassed about bombing. You can practice over and over until the words flow naturally.

The diagnostic reports are also incredibly valuable feedback tools. After a real interview, you typically get zero feedback. Here, after every session, you see:

- How your story was understood
- Where you were too vague
- How your follow-up answers landed
- Specific suggestions for improvement

**This feedback is where real improvement begins.**

**Key insights:**

- Writing well doesn't mean speaking well—you have to practice out loud
- Follow-ups are the heart of behavioral interviews—staying calm under probing is true readiness
- The diagnostic report matters more than the score—focus on the improvement suggestions

**Next steps:**

After completing 3 mock interviews, review your diagnostic reports and find the common patterns. Typical issues include:

- Not enough detail ("I did a lot of work" needs to go)
- Results not quantified (you need numbers)
- Can't answer follow-ups (means you don't understand your own story deeply enough)

Address these issues by revising your written cases, then practice again. The cycle is: **Write → Speak → Diagnose → Revise → Speak Again.**

---

## Quick Reference

**System Prompt:**

- [English Prompt](./docs/projects/mock-interview/00-instruction.md)

**Session Flow:**

1. Type `start` to begin
2. Pick a question (#1 - #10)
3. Tell your story
4. Answer 3 follow-ups
5. Final summary
6. Receive diagnostic report

**Key files:**

- `docs/projects/mock-interview/` — Mock interview AI prompts
