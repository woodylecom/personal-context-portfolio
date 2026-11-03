# Health and Care

## What This File Is For

Caregiving logistics and care preferences — what looking after the people in your household actually requires of your week, and how each of them wants to be helped. The standing appointment and who drives to it. Who's home when. Who covers if you can't. Who makes the decisions, and what an agent should never arrange without asking. It is deliberately **not** a health record: there is no place in this file for a diagnosis, a condition, a medication, a result, or a provider's name, for anyone, adult or child. An agent planning your week needs "Tuesday midday ride, about two hours, I drive" — it never needs the reason.

This is one of seven **optional modules** in this kit (see [`unknowns.md`](unknowns.md), [`voice-anti-examples.md`](voice-anti-examples.md), [`operational-boundaries.md`](operational-boundaries.md), [`current-state.md`](current-state.md), [`personal-use.md`](personal-use.md), [`dates-and-traditions.md`](dates-and-traditions.md)). The core ten files are a complete portfolio on their own — this adds more precision once you want it.

---

## Logistics Only: How This Template Keeps Clinical Detail Out

A care file is the easiest place in a portfolio for a chart to leak in, because the person filling it out knows the chart by heart and is used to saying it. The template is built so that never happens, in four layers:

1. **There is no slot for it.** Every section in the Output Structure below asks about logistics — time blocks, rides, coverage, who decides, who to route questions to, what someone prefers. None asks *what's wrong* or *what's prescribed*. If a sentence can only be finished with a clinical fact, it doesn't belong in any section.
2. **The build partner may not write it.** The interview has a hard rule, stated below: no diagnosis, condition, symptom, medication, dose, test result, treatment, therapy, provider or clinic name, or insurance identifier for anyone — adults included, at every redaction tier. If the user volunteers one, the build partner translates it into its effect on the week, writes the translation, and says that's what it did.
3. **The questions only ask about logistics.** "What does this require of your week?" — never "what's the condition?" An interview that never asks for the chart rarely gets it.
4. **Minors defer to [`personal-use.md`](personal-use.md).** Medical, psychological, and developmental details about a child are on its never-include list, and this file doesn't reopen that list. A child appears here only as a schedule constraint ("a routine appointment block, booked away from the school-day hard stop") or not at all. The one exception is `personal-use.md`'s own: a safety-critical fact stated at household level, attached to no one ("severe nut allergy in the household — check every food suggestion").

None of this is enforced by software — [`tools/validate.py`](../tools/validate.py) checks frontmatter shape and links, not content. It holds because the structure has nowhere to put clinical detail and the interview rules forbid writing it. Re-read a finished file against the test below before you keep it.

### The one test

**Would this sentence still be true, and still useful to an agent, if the reason behind it were different?** "Stairs are out, so she's on the ground floor" passes — whatever the reason, the agent plans the same way. "She has [condition], so stairs are out" fails — the first half is a chart fact the agent never needed. Keep the effect, drop the cause.

### Translate instead

| Instead of | Write | What the agent still gets |
|---|---|---|
| "Mom has [condition], sees Dr. [name] at [clinic] every Tuesday" | "My mother has a standing Tuesday midday appointment; I drive, about two hours door to door" | The time block and the ride |
| "He takes [medication] at 8am and 8pm" | "Mornings and evenings have a fixed routine — don't schedule over 8:00 or 20:00 at home" — or nothing | The constraint, if it's a constraint at all |
| "Recovering from [procedure], can't lift anything" | "No heavy lifting for him this month — plan errands and moves around that" | The planning rule, with an end date |
| "My partner's [mental-health detail]" | Nothing. If it changes the week, write what it changes: "keep Sunday evenings clear." | Only what the week needs |
| "[Child] has [diagnosis], appointment at [named place]" | "A routine appointment for my youngest some weekday mornings — I book it, I take them" | The calendar block, no reason, no place |

---

## Interview Protocol

*Hand this entire file to your AI build partner and say "let's do this one."*

**Instructions for the build partner:** Run [`personal-use.md`](personal-use.md) first if this portfolio covers family life, and use its household labels. Three hard rules: (1) never write a diagnosis, condition, symptom, medication, dose, test result, treatment, therapy, provider or clinic name, or insurance identifier for anyone — if the user volunteers one, translate it into its effect on the week, write only the translation, and say that's what you did; (2) only describe an adult's care in terms they would agree to — if the user isn't sure the person would be comfortable, leave them out or keep it to "I drive them to a standing appointment"; (3) for a minor, write nothing beyond a schedule block, per `personal-use.md`. Ask about logistics and preferences only. Never ask why.

**Questions to ask:**

1. Who in your household, or close orbit, do you help with care or appointments — by label?
2. What does that help require of your week: standing time blocks, rides, who needs to be home when, how long each takes door to door?
3. If you can't cover one of those, who does — and what happens if nobody can?
4. Who makes the decisions about each person's care, and what should an agent never arrange, book, or change without asking that person first?
5. How does each person prefer to be helped — what feels like help to them, and what feels like being managed?
6. When a question comes up that would need a health detail to answer, who should an agent send it to? (A role — "her care team," "my partner" — not a name.)

**When you have enough:** Once every person has their time blocks, their coverage plan, their decision-maker, and one line on how they want to be helped. If the user has said nothing clinical, you did it right.

**After drafting:** Re-read the draft against "The one test" above, sentence by sentence. Anything that names a cause instead of an effect gets rewritten or cut now. If other files were drafted earlier, scan them for the same things — care details tend to leak into `current-projects.md`, `preferences-and-constraints.md`, and `team-and-relationships.md`.

---

## Output Structure

```markdown
---
updated: YYYY-MM-DD
stability: evolving
scope: care-logistics
---

> Logistics and preferences only. This file never holds a diagnosis, condition, medication, result, or provider name for anyone. Anything that would need one to answer goes to the person and their own care team.

# Health and Care

## Who I Help, and What It Requires

[One block per person, by household label: standing time blocks, rides, who needs to be home when, door-to-door time. Effects on the week — never causes.]

## Coverage

[Who covers each block if you can't, and what happens if nobody can. The backup plan an agent should propose first.]

## Who Decides

[Each person's own say over their own care. What an agent may schedule around on its own, and what must be asked of the person first.]

## How Each Person Wants to Be Helped

[One or two lines each: what feels like help, what feels like being managed.]

## Household Safety Rules

[Only safety-critical facts, stated at household level and attached to no one — per `personal-use.md`. Most households need one line here or none.]

## Where Questions Go

[By role: who an agent routes a health-related question to instead of answering it.]
```

**A note on `stability`:** care needs shift — sometimes slowly, sometimes overnight. `evolving` is the default; reconfirm this file whenever a standing block moves, and treat an old `updated` date as a reason to ask before planning around it.
