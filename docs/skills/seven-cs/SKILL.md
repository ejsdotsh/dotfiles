---
name: seven-cs
description: Evaluate and improve written communication (emails, task briefs, docs, PR descriptions, meeting notes, status updates) against the Seven Cs of communication — Conciseness, Clarity, Courtesy, Consideration, Completeness, Correctness, Concreteness. Use when the user asks to draft, review, edit, or critique any piece of written communication, or when preparing a task brief, status update, or technical document.
---

# Seven Cs of Communication

Apply the **Seven Cs** as a quality lens for any written communication. The
framework is derived from [[Effective Public Relations]] (Wikipedia) and
refined by the "7 Cs of Communication Examples, Checklist and Task Briefs"
guide. Each C is a property of a good message; a message that satisfies all
seven is clear, complete, courteous, and actionable.

## When to use

Apply this skill when the user asks to:

- **Draft** an email, task brief, status update, PR description, doc, or
  meeting notes.
- **Review or edit** existing writing for quality.
- **Critique or score** a message before sending.
- Prepare a **one-page task brief** or **RACI-style brief**.

If the user is writing *for an agent or a system* (prompts, configs), skip
*C* and *Courtesy* unless the text will be read by a human.

## The Seven Cs

Each C has a **principle** and a **5-step how-to**. Apply them in order — the
first four shape the message; the last three refine it.

### 1. Conciseness
*Use short sentences. Be to the point. Don't repeat.*

1. Use **action verbs** ("deploy the service" not "the service will be deployed").
2. Use **short sentences** and **limited words**; cut filler phrases
   ("in order to" → "to", "at this point in time" → "now").
3. **Get to the point** in the first sentence.
4. **Don't repeat** the same idea in different words.
5. Name **both the goal and the method** so the reader knows what and how.

### 2. Clarity
*One idea at a time. Active voice. Simple language.*

1. **Be specific** — who, what, when, where, why, how.
2. **Define your purpose** — state the goal of the message upfront.
3. **Organize** — group related ideas; use headings, lists, or tables.
4. Use **simple language**; avoid jargon unless the audience expects it.
5. **Confirm understanding** — restate the key point or ask "does this
   make sense?" in collaborative settings.

### 3. Courtesy
*Be friendly. Show respect. Thank the reader.*

1. **Show respect** — use the reader's name/title; address them directly.
2. **Listen actively** — acknowledge what they've already said or done.
3. **Be considerate** — frame requests, not demands ("Could you…" not "You
   must…").
4. **Give full attention** — reply thoughtfully; don't auto-acknowledge.
5. **Recognize and thank** others for their support or effort.

### 4. Consideration
*Write from the reader's perspective. Empathize. Adapt.*

1. **Be empathetic** — anticipate the reader's questions, concerns, or
   constraints.
2. **Assist proactively** — include context the reader might need but
   haven't asked for.
3. **Focus on others' concerns** — lead with what matters to *them*.
4. **Adapt** tone, length, and depth to the audience and situation.
5. **Avoid misunderstanding** with careful wording; flag ambiguities
   explicitly.

### 5. Completeness
*Answer all the reader's questions. No gaps.*

1. **Be thorough** — include every relevant fact, figure, or step.
2. **Check for gaps** — ask "what would a reader need to act on this?"
3. **Address key points** — don't leave open questions unresolved.
4. **Ensure recipients have necessary information** — link attachments,
   reference docs, or prerequisites.
5. **Ensure every relevant detail is included** — dates, owners, deadlines,
   acceptance criteria.

### 6. Correctness
*Be accurate. Verify. Proofread.*

1. **Be accurate** — numbers, names, dates, and references must be right.
2. **Proofread carefully** — check grammar, spelling, and punctuation.
3. **Fact-check** — verify external claims; cite sources.
4. **Follow standards** — use the team's style guide, format, or template.
5. **Ensure grammatical correctness** — subject-verb agreement, tense
   consistency, proper articles.

### 7. Concreteness
*Be precise. Give examples. Be vivid.*

1. **Be precise** — use exact figures, not "about 10" or "some".
2. **Avoid generalizations** — "all users in EU region" not "most users".
3. **Provide clear examples** — show, don't just tell.
4. **Make the message vivid and relatable** — use concrete scenarios.
5. **Be exact with facts, dates, and figures** — "by EOD Thursday,
   Nov 20" not "soon" or "around next week".

## Workflow

When applying the skill to a piece of writing:

1. **Identify the audience and purpose.** Who reads this? What should they
   do after reading?
2. **Draft or review** the text.
3. **Score each C** — mark ✓ (met), ~ (partial), ✗ (missing). Note one
   concrete improvement per ✗.
4. **Revise** — rewrite or annotate until all seven are at least ~ .
5. **Read it back** as the audience would. Does it stand up?

### Quick-review checklist

```
Concise?     Short sentences. No fluff. No repetition.
Clear?       One idea per paragraph. Active voice. No jargon.
Courteous?   Respectful tone. Thanks the reader. Frames requests.
Considerate? Written from reader's POV. Anticipates questions.
Complete?    All questions answered. No gaps. Prerequisites linked.
Correct?     Accurate facts. Proofread. Follows style guide.
Concrete?    Exact figures/dates. Examples. No vague words.
```

## Task-brief template

When the user needs a one-page brief, use this skeleton (already applies
the Seven Cs by structure):

```markdown
# [Task title]

**Goal:** One sentence. What does "done" look like?

**Context:** 2–3 sentences. Why now? What's at stake?

**Scope:**
- In: …
- Out: …

**Steps:**
1. …
2. …

**Acceptance criteria:**
- [ ] …

**Owners & dates:**
| Step | Owner | Due |
|------|-------|-----|
| …    | …     | …   |

**Risks / dependencies:**
- …

**Questions for the reader:**
- …
```

## Citations

- [[Effective Public Relations]] — original source of the Seven Cs.
- [[Clippings/7 Cs of Communication Examples, Checklist and Task Briefs|7 Cs of
  Communication Examples, Checklist and Task Briefs]] — refined list with
  five-step how-tos and infographics.
