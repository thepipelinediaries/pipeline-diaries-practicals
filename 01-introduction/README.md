# 01 — Introduction practical

Watch first: **Data Engineering From Zero — The Full Introduction**
(Pipeline Diaries long-form Episode 1).

Goal: look at any app or company and trace the invisible journey under
its dashboards — where data is born, where it lives, how it travels,
how it breaks, and who keeps it honest.

No code. No installs. A notebook or a text file is enough.

---

## Tier 1 — Guided starter (30–45 min)

Pick **one app you use daily** — food delivery, banking, music, shopping,
anything. Then work through these steps in order. Hints are under each
step; peek only when stuck.

### Step 1 — Name the events
List 5 things that happen in the app that would create a record.
Example shape: "user places order", "payment succeeds", "rider picked up".

> Hint: verbs are your friends. If it happened, it probably left a record.

### Step 2 — Find the sources
For each event, write down which system likely records it first
(the app, the payment provider, the delivery partner, …).

> Hint: the company rarely owns all its data. Payments, maps, messaging
> and ads usually live in someone else's system.

### Step 3 — Draw the flow
Sketch boxes and arrows: sources → pipeline → warehouse → dashboard/report.
Paper photo or text diagram both count.

> Hint: you are drawing the river, not the chart. Where does data get
> cleaned and combined before anyone trusts it?

### Step 4 — Hunt for Gerald
Gerald is our fictional test account who ordered 400 mangoes and bent a
real budget. Find your app's Gerald: a test account, a duplicate record,
a timezone, a cancelled order counted as revenue — anything that could
quietly bend a number while looking green.

Use the worksheet: [gerald-hunt-worksheet.md](gerald-hunt-worksheet.md)

> Hint: ask "what would finance argue about?" Refunds, cancellations,
> duplicates and test data are the usual suspects.

### Step 5 — One honest sentence
Finish this sentence for your app:
*"The number I would least trust without checking is ___ because ___."*

✅ Done when: you have 5 events, their sources, a flow sketch, one Gerald,
and your honest sentence.

---

## Tier 2 — Core build (2–3 hours)

Turn your sketch into a one-page **data system map** someone else could
read. Include:

- [ ] Every source system, what it records, and how fresh it likely is
      (real-time, hourly, daily — and why you think so)
- [ ] Where data is stored for operations vs where it is stored for
      analysis, and why they are different places
- [ ] The transformations between raw events and the headline numbers
      (deduplication, currency/timezone handling, status definitions)
- [ ] Three data quality checks you would run daily, and what each catches
- [ ] One metric defined precisely — e.g. what exactly counts as a
      "completed order" — and two ways teams could define it differently
- [ ] A README explaining your decisions and what you are unsure about

Portfolio tip: commit this as `01-introduction/my-data-system-map.md`
in your own copy of this repo. Interviewers love a clear map with
honest unknowns.

---

## Tier 3 — Stretch challenge

Your app's dashboard says revenue is up 20% this week. Finance disagrees.

1. List **five** distinct ways the dashboard could be lying politely
   (duplicates, test accounts, refunds, timezone boundaries, late data,
   definition drift — invent your own).
2. For each: how would you detect it, what check would you automate,
   and who should be paged at 2 a.m. — if anyone?
3. Write the message you would send the boss explaining why the green
   number should not double the budget yet. Plain English, no jargon,
   under 150 words.

This is interview follow-up territory: failure modes, quality checks,
and communicating uncertainty to non-technical stakeholders.
