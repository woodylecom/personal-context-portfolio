# Dates and Traditions

## What This File Is For

The recurring calendar of your life that no work calendar holds: birthdays, anniversaries, the holidays you actually observe and how, the traditions nobody wrote down, the hard dates worth handling gently, and how much warning you need before each one. An agent that knows this file can remind you three weeks out instead of the night before, plan a gift inside your budget, and keep a celebratory suggestion off a day that isn't one. It's the personal-life counterpart to the deadlines in [`current-projects.md`](current-projects.md) — slower-moving, annual rather than weekly, and almost all of it about other people.

This is one of seven **optional modules** in this kit (see [`unknowns.md`](unknowns.md), [`voice-anti-examples.md`](voice-anti-examples.md), [`operational-boundaries.md`](operational-boundaries.md), [`current-state.md`](current-state.md), [`personal-use.md`](personal-use.md), [`health-and-care.md`](health-and-care.md)). The core ten files are a complete portfolio on their own — this adds more precision once you want it.

---

## Dates About People: What Goes In

A birthday is the most identifying date most people have, and this file is a list of them. So the rule is the one [`personal-use.md`](personal-use.md) sets, applied to every date in the file:

- **Minors: month or part-of-month only, never a day, never a year, never an age they're turning.** "My eldest's birthday is in early April" is enough for every reminder, gift, and party an agent will ever plan. The date of birth is on the never-include list in `personal-use.md`, at every tier, and this file doesn't reopen it.
- **Adults: follow the redaction tier each person chose.** Where you've used initials or roles-only for someone, use month-level dates for them too — a full birth date next to initials undoes the initials.
- **Your own dates are your call.** Month-level is still the safer default; a day is fine if an agent genuinely needs it (a booking, a form you'll fill yourself).
- **Places stay functional.** "At my sister's, a day's drive away" — not her town. A tradition tied to a named venue becomes the kind of thing it is: "dinner at the same restaurant every year."

If a portfolio describes a minor, run [`personal-use.md`](personal-use.md) first. Its labels are the names this file uses.

---

## Interview Protocol

*Hand this entire file to your AI build partner and say "let's do this one."*

**Instructions for the build partner:** Use the household labels from `personal-use.md` if one exists; never ask for a real name. Record birthdays as month or part-of-month — never ask for a birth year or a full date of birth for anyone, and if the user volunteers one for a child, write the month only and say that's what you did. Push for how far ahead each date needs handling: the lead time is what makes this file useful to an agent.

**Questions to ask:**

1. Whose birthdays and anniversaries do you want an agent to keep track of? (Month or part of the month is enough — we don't need years.)
2. Which holidays do you actually observe, and what does each one look like in your house — where, who, who hosts, what's fixed and what flexes?
3. What traditions do you keep that no calendar would show — the recurring things that only exist because your family does them?
4. Are there hard dates — a loss, an anniversary that isn't happy — where an agent should keep things quiet or simply not suggest anything?
5. How do you handle gifts and cards: budget, who you buy for, what never to buy, how far ahead?
6. How much warning do you need for each kind of date, and what should a reminder actually say?

**When you have enough:** Once every date has a person (by label), a month, and a lead time, and every observed holiday has a one-line description of what it involves. This is usually a shorter interview than it looks — most households have five to ten dates that matter.

**After drafting:** Check every date in the draft against the "Dates About People" rules above — no day or year for a minor, no full date next to an initials-tier adult, no place names. Then add the reminders to whatever calendar you actually use; this file is the reference, not the reminder system.

---

## Output Structure

```markdown
---
updated: YYYY-MM-DD
stability: evolving
scope: dates-and-traditions
cadence: yearly
---

# Dates and Traditions

## Birthdays and Anniversaries

| Who | When | Lead time | What it usually involves |
|---|---|---|---|
| [household label] | [month or part-of-month] | [how far ahead to remind] | [gift, dinner, call, party] |

## Holidays We Observe

[One entry per holiday you actually keep. What it looks like, who hosts, what's fixed, what flexes. Places as travel time, not names.]

## Traditions

[The recurring things nobody wrote down — when they happen and what an agent should protect or plan around.]

## Hard Dates

[Dates to handle quietly. Month only, one line on what an agent should and shouldn't do — no need to explain why.]

## Gifts and Cards

[Budget per person or per occasion, standing rules (what never to buy, food rules that apply), and how far ahead.]

## Agent Rules

[How reminders should arrive and what they should say. Which dates an agent may plan around on its own and which come to you first.]
```

**A note on `stability` and `cadence`:** the dates themselves rarely change, but the way you observe them does — who hosts, where you travel, what the kids are old enough for. `evolving` with a yearly review is the default; re-check this file each January, or after any year where a holiday looked different.
