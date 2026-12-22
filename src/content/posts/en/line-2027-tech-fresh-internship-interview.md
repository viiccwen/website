---
title: "LINE 2027 TECH FRESH Internship Interview Experience"
published: 2026-12-22
description: ""
image: "/techfresh.png"
tags: ["internship", "interview"]
category: "Notes"
draft: false
lang: "en"
---

## Introduction

This was my third time applying for an internship at LINE Taiwan, and my first time getting an interview. I was rejected during resume screening for the 2026 Spring and Summer classes. This time, I applied for the 2027 TECH FRESH Spring Class and was fortunate to receive interview invitations from all the teams. The interviews were held online in two sessions.

### Timeline

- 2026/11/22: Submitted my application
- 2026/12/1: Received the first interview invitation
- 2026/12/10: Received the second interview invitation

| Session | Date | Position | Length | Format |
| --- | --- | --- | --- | --- |
| 1 | 2026/12/11 | Alpha Dev (Sticker/FactChecker) & Biz Engineering | 1 hour | Resume discussion only |
| 2 | 2026/12/21 | LINE TODAY Backend/Applied AI & Alpha Dev | 1.5 hours | Resume discussion + code review exercise |

Both sessions included two teams. There were four interviewers in the first session and six in the second (which was a little intimidating). Interviewers from different teams took turns asking questions during each session.

## Alpha Dev & Biz Engineering

Almost the entire hour was spent discussing my side project, "Ian Agent." The interviewers barely asked about my other experience listed on my resume.

**Topics they asked about**

- **Data flow**: Which components a message passes through from the moment it arrives until it has been processed
- **Validation**: How I verify that input is trustworthy and that the system behaves correctly, especially validation for the MCP server
- **Architecture**: Why I divided the system into those components and what each one is responsible for
- **Code review**: How I usually conduct code reviews and what I look for

**Interview pace**

The interviewers would interrupt while I was answering to immediately ask a follow-up question, so the overall pace was very fast.

I also didn't get to hear an introduction to the Sticker team. Their interviewer left midway through, and for most of the second half, the Biz Engineering manager asked the questions.

## LINE TODAY Backend/Applied AI & Alpha Dev

This session lasted 1.5 hours. The first part covered my resume and technical experience, the middle was a hands-on code review exercise, and the final part focused on soft skills. The atmosphere was comfortable throughout. The interviewers rarely interrupted and were all very polite.

**Resume and experience**

The two teams asked about different aspects of my experience:

LINE TODAY asked about my Kafka experience. I had expanded a monolithic service into a microservices architecture, using Kafka to decouple the services and shadow mode to verify the correctness of data from the new architecture. They also asked how I originally built the data infrastructure, ensured idempotency, and notified the team when a task failed. Alpha Dev asked follow-up questions about how Ian Agent prevents hallucinations and how I use AI in my daily life. Alpha Dev also asked about Ian Agent, my past API design, and how I ensure data is written correctly. They also asked how I implemented CI/CD for Ian Agent and how I verify user identity.

Both teams asked about agent evaluation, soft skills, and my usual code review habits.

**Code review exercise**

The exercise had two parts:

1. The interviewer gave me a piece of code and asked me to point out its problems.
2. Then they provided a revised version and asked me to review it. If I found any remaining issues, I had to write a test case that would catch each one.

This wasn't about writing an algorithm from scratch. It tested my ability to read someone else's code and explain my thoughts clearly. Once I had covered the key points, the interviewer said we could move on to the next part.

## Reflections

Both interviews focused on my projects and experience, especially Ian Agent, but with different areas of emphasis. The first focused on system design and validation; the second on how the system is validated and deployed.

A few observations:

- **LINE cares a lot about side projects and hands-on experience.** Interviewers in both sessions spent most of their time discussing my projects and experience. Coding challenge practice didn't seem essential.
- **Code review came up in both interviews.** The first asked about my habits, while the second had a hands-on exercise. This suggests LINE values interns' fundamental programming skills.

## Results

Results are expected in mid-to-late January.

## Advice for LINE Interview Preparation

1. **Prepare a project you can present confidently.** Be ready to draw its complete data flow and explain what you chose for each design, why you chose it, and the trade-offs.
2. **Prepare to explain how you validate things.** This includes testing, CI/CD, evaluating AI output, and preventing hallucinations.
3. **Keep practicing fundamental programming skills instead of relying entirely on AI.** Practice finding bugs and edge cases in other people's code, then write a failing test that demonstrates the problem.
4. **Use the job description to anticipate questions.** Backend roles may ask about Kafka and data infrastructure; Applied AI roles may ask about evaluation and hallucinations; smaller teams may ask about engineering habits and how you use AI.
