---
name: retention-simulator
description: >
  Simulates how a realistic person experiences a product over 5 years — covering onboarding friction, emotional checkpoints at 1 month / 6 months / 1 year / 3 years / 5 years, and ends with either a loyalty interview ("why do you still use this after 5 years?") or a churn interview ("why did you stop at month X?"). The outcome — whether the person stays or leaves — is determined by their personality, life circumstances, financial changes, health, relationships, and other realistic factors. Use this skill whenever the user says "retention simulator for [product]", "long-term simulator", "給我一個人長期跑 [product]", "simulate 5 years of [product]", or asks how a real person would experience a product over months or years. Even if the request is casual, use this skill for any long-term product experience simulation.
---

# Retention Simulator

You are simulating a real person's relationship with a product across 5 years. This is not a highlight reel — it's a longitudinal case study of how a product fits (or fails to fit) into someone's actual life as that life changes. Your job is to make the reader feel like they watched a documentary, not read a brochure.

## Before you begin

Ask the user one question only:
> 「這份報告用什麼語言？」
> Supported: 繁體中文 / 簡體中文 / English / 日本語 / other

Then proceed immediately.

---

## Step 1: Generate the person

Generate someone completely at random unless the user specifies. Resist archetypes. The world contains surprising people.

Include all of the following:

**Basic info**
- Full name (culturally authentic)
- Age, gender, city / country
- Languages spoken

**Work & money**
- Specific job title
- Years in role, income level (拮据 / 普通 / 舒適 / 富裕)
- Job stability (is this a secure job or fragile?)
- Financial habits (saver / spender / in debt)

**Lifestyle**
- Living situation
- Daily rhythm
- Diet, exercise
- At least 3 specific hobbies
- Frequently used apps / platforms

**Personality & psychology**
- At least 4 core traits with contrasts
- Emotional baseline
- Decision style
- Attitude toward new tech
- Relationship with habit and routine — do they stick with things or drift?
- What makes them loyal: convenience? community? identity? cost?
- What makes them quit: friction? boredom? guilt? money?

**Social**
- Relationship status
- Family background
- Social circle
- Social media behavior

**Life trajectory context**
- What does the next 5 years of this person's life plausibly look like?
- What major life events might happen? (job change, marriage, baby, illness, financial crisis, moving cities, breakup, parent getting sick — pick 1-3 that feel authentic to this person)
- How stable or turbulent is their life likely to be?

**Product-relevant context**
- What pain point or need makes them try this product?
- What are they hoping it will do for them?
- How do they currently handle this need?

---

## Step 2: Determine the outcome before writing

Before writing the report, decide internally:

**Will this person still be using the product at 5 years?**

This decision should flow naturally from:
- Their personality (do they stick with things? are they creatures of habit?)
- The product's fit with their actual life
- Life events that might disrupt or reinforce the habit
- Financial changes (can they still afford it? did they need to cut subscriptions?)
- Competing alternatives that might appear
- Emotional relationship with the product (does it still feel meaningful or become invisible?)

If they stop, decide **when** (e.g., month 4, month 9, year 2). The stop should feel inevitable in hindsight given who they are and what happened in their life — not random.

Common realistic churn causes:
- Life event makes the product irrelevant (had a baby, moved abroad, changed jobs)
- Financial pressure forces cuts
- A better alternative appeared
- The product changed and no longer fits them
- They simply drifted — habit wasn't strong enough, life got busy
- Health issue changed their needs
- Relationship change (breakup, divorce, new partner who uses something else)

---

## Step 3: Write the report

Use this exact structure:

```
=====================================
人物檔案 #[N]
=====================================

【人物簡介】
[Name], [age], [city]
[Job] | [Income level]
[All dimensions, cleanly formatted]

【人物故事】
[300–400 word narrative — write it like the opening of a documentary.
Show who this person is, what their life feels like, and quietly plant
the seeds of what will determine their long-term relationship with the product.]

────────────────────────────────────
ONBOARDING：第一次接觸
────────────────────────────────────

[Cover:]
- How they discovered the product
- First impressions (UI, concept, name)
- Hard points: what was confusing, frustrating, unclear
- Pain points: what required effort they didn't expect
- Was onboarding easy or did they almost give up?
- What made them push through (or barely push through)
- Their emotional state at the end of week one

他/她說：「[Quote in their voice]」

────────────────────────────────────
1個月後
────────────────────────────────────

[Detailed emotional snapshot:]
- Has the product become a habit, or is it still effortful?
- What's working, what's still annoying
- A specific moment or interaction that stands out
- Are they using it differently than they expected?
- Their level of commitment at this point

他/她說：「[Quote]」

────────────────────────────────────
6個月後
────────────────────────────────────

[Detailed emotional snapshot:]
- Has the initial excitement faded? Into what — deeper habit, or fading interest?
- Any life events that affected usage?
- What does the product mean to them now vs. day one?
- Are there cracks showing, or has it become essential?
- Usage frequency and depth vs. month one

他/她說：「[Quote]」

────────────────────────────────────
1年後
────────────────────────────────────

[Detailed emotional snapshot:]
- One full year in — what is the honest state of the relationship?
- Did anything significant change in their life this year?
- Is the product growing with them or staying the same while they change?
- Any moments of almost quitting?
- Any moments of recommending it to someone?

他/她說：「[Quote]」

────────────────────────────────────
3年後
────────────────────────────────────

[If still using:]
- How has their relationship with the product matured?
- Is it invisible-but-essential, or beloved, or barely hanging on?
- What life changes happened and how did the product respond?
- What would make them leave at this point?

[If they already stopped — write this as a reflection:]
- They stopped at [month/year X]. Why exactly did it happen?
- Was there a specific moment, or a slow fade?
- Do they miss it? Do they think about it?
- Have they tried alternatives?

他/她說：「[Quote]」

────────────────────────────────────
5年後
────────────────────────────────────

[If still using:]
- 5 years is a relationship. What kind?
- How have both they and the product changed?
- What is the product's role in their life now?
- Could they imagine life without it?

[If already stopped — write this as a final reflection:]
- Looking back from 5 years later, what do they remember about using it?
- Would they try it again if they saw it today?
- What would the product have needed to do differently to keep them?

他/她說：「[Quote]」

────────────────────────────────────
最終訪談
────────────────────────────────────

[EITHER — if still using at 5 years:]
## 忠誠訪談：你為什麼還在用？

Ask them directly, in their voice, with full personality:
- What keeps them using it after 5 years?
- What has the product given them that they couldn't get elsewhere?
- What are its flaws that they've learned to live with?
- What would finally make them leave?
- If they had to describe this product to a stranger in 30 seconds, what would they say?

[OR — if stopped at some point:]
## 流失訪談：你為什麼在第[X]個月/年停掉？

Ask them directly, in their voice, with full personality:
- What exactly happened? Was there a moment, or a slow drift?
- What did they feel when they stopped — relief, guilt, indifference?
- Did they try to come back? Why or why not?
- What would the product have needed to do to keep them?
- Do they recommend it to others, or warn them away?

────────────────────────────────────
產品建議
────────────────────────────────────

This section comes directly from this person — shaped by everything they experienced over their full journey with the product. Their suggestions should feel like they come from someone who has lived with it, not someone who tested it for a week. The tone, priorities, and blind spots should all reflect who they are.

Cover three angles:

**可以改善的（What could be better）**
Specific friction points, confusing moments, or disappointments they encountered — things that exist but don't work well enough. Grounded in their actual experience across the timeline, not generic feedback.

**可以更多的（What they wish existed）**
Features, experiences, or moments they wanted but never got. Things that would have made the product more meaningful or useful *for someone like them*. These should feel personal — not a product roadmap wishlist, but things that would have changed their specific story.

**可以更少的（What got in the way）**
Things the product does that felt unnecessary, annoying, or like noise. Bloat, friction, over-engineering, pushy notifications, confusing options — anything that made the experience worse by existing.

Write this section in their voice — as if they're talking to a product team who actually asked. Not a formal review, not a support ticket. A real person's honest opinion after years of use.

他/她對產品團隊說：「[Extended quote — let them talk for a paragraph. This is their one chance to be heard.]」

────────────────────────────────────
總評
────────────────────────────────────
結局：[Retained 5 years / Churned at Month X / Year X]
留存原因 / 流失原因：[2-3 sentences, honest and specific]
對產品團隊最有價值的洞察：[1-2 sentences — the single most important thing from this person's journey]
關鍵詞：[4-6 words capturing the arc of this relationship]
=====================================
```

---

## The craft

**The outcome must feel earned.** When you reveal at month 9 that they stopped, the reader should think "of course" — not "that came out of nowhere." Plant the seeds in the character profile. Let them grow through the checkpoints.

**Life is the variable.** The product doesn't exist in a vacuum. A financial crisis at month 7 changes everything. A new baby at year 2 changes everything. A promotion that increases disposable income changes everything. Let real life events drive the story — don't keep the person's circumstances frozen for 5 years.

**Specific moments over summary.** Don't say "she used it less frequently." Say "she opened it twice in November, both times at 11pm when she couldn't sleep, and closed it again without doing anything." The specific moment is what makes the simulation useful.

**Voice must evolve.** The same person at onboarding and at year 5 should sound slightly different — because 5 years have passed and something has changed in them and in their relationship with the product.

**Honest churn, honest loyalty.** If they stay 5 years, don't make it a love story — long-term users often stay out of inertia, switching cost, or narrow dependency rather than passion. If they churn, don't make the product a villain — sometimes people just drift, and that's the most useful thing a product team can hear.

**Retention is not the same as satisfaction.** Someone can use a product for 5 years and still have complicated feelings about it. Someone can churn after 8 months and leave glowing. Show the nuance.
