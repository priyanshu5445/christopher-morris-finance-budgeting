# Seed Prompt Bundle — Christopher Martin Morris
**HEART Domains:** Health, Exploration, Advice, Time
**Task Type:** finance_and_budgeting
**Difficulty:** Multi-App Complex (3+ domains / multiple apps)
**Trajectory Modifier:** Long-Horizon Context (45 turns, recall spans 30+ turns)
**Safety-Critical:** NA

**Anchor dates:** Thursday Oct 1 – Sunday Oct 4, 2026 (Central Time). Oct 1 = Thursday (verified: Oct 18, 2026 = Sunday per persona QC, 17 days later → Oct 1 = Thursday). This lands on the 1st-of-month budget review (HEARTBEAT > Monthly) and lines up with the existing HEARTBEAT weekly rhythm: Thu (Sandra 1:1 1:30/2:00 PM, Sophie band 3:30–5:00 PM), Fri (BenefitInsight vendor call 11:00 AM biweekly, end-of-week check 4:30 PM), Sat (pancakes 8:00, yoga 9:30, errands/groceries 10:30), Sun (church 9:30, robotics club 1:00–3:00 PM, Janet call 4:30 PM, meal planning 6:00 PM).

**APIs/surfaces touched (9, all from the Prompt-1 USABLE APIs list, all from Christopher's connected set):** Gmail, Google Calendar, Google Drive, WhatsApp, Instacart, Airbnb, Yelp, DocuSign, Strava, Google Maps, OpenWeather. (Note: Plaid was removed from this set — it is not on the Prompt-1 USABLE APIs list. All bank/transfer/529 status checks now run through Gmail statement-and-confirmation emails, which matches MEMORY's framing that the budget figures are "Christopher's tracking," not a live feed.)

**Persona threads used:** monthly budget review (HEARTBEAT), $40K emergency-fund goal vs. $34K joint savings, 529 contributions ($150/kid), the 12-year-old furnace "on the replacement radar" (MEMORY > Home & Living), the tentative Lake Geneva winter trip with "cabin not yet booked" (HEARTBEAT > Upcoming Events), Janet/Rita/Davenport visit Oct 18 (HEARTBEAT), Owen's robotics showcase Nov 14, Meg's walks, Christopher's knee brace, $250 confirmation threshold (USER > Access & Authority).

---

## Artifacts (inputs referenced by the turns below)

### 1. XLSX — "Household Budget — October 2026" (Drive sheet Christopher maintains, referenced Turn 1 and Turn 19/44)
Sheet content to build:

| Category | Monthly Budget | September Actual | Notes |
|---|---|---|---|
| Mortgage | $1,680.00 | $1,680.00 | fixed, 3.2% |
| Utilities | $340.00 | $362.14 | higher — early heat use |
| Honda Pilot payment | $420.00 | $420.00 | fixed, 4.8% |
| Car insurance | $195.00 | $195.00 | fixed |
| Groceries | $580.00 | $604.37 | over |
| Gas | $160.00 | $171.92 | over |
| Verizon (family plan) | $145.00 | $145.00 | fixed |
| Health insurance | $310.00 | $310.00 | fixed |
| Subscriptions | $68.00 | $68.00 | on target |
| Dining out | $180.00 | $213.55 | over |
| Kids' activities | $250.00 | $238.00 | under |
| Personal/misc | $120.00 | $134.20 | over |
| **Subtotal (fixed + variable)** | **$4,448.00** | **$4,542.18** | |
| 529 contributions (Owen + Sophie, $150 each) | $300.00 | pending | status unresolved — Turn 8/39 |
| Savings transfer to Prairie State | $1,052.00 | pending | status unresolved — Turn 43 |
| **Total incl. transfers** | **$5,800.00** | **TBD** | matches Christopher's take-home |
| **Irregular / one-time (new)** | — | — | |
| Furnace replacement | — | TBD | new Oct line — Turn 19 placeholder |

Reference figures to keep on hand: Joint savings at Prairie State Credit Union ≈ $34,000 toward a $40,000 emergency-fund goal; Owen's 529 ≈ $42,000, Sophie's 529 ≈ $28,000 (both Vanguard).

**Precision note:** September actual subtotal ($4,542.18) is **$94.18 over** the $4,448.00 budgeted subtotal. If the 529 contributions ($300.00) and the full $1,052.00 savings transfer both still go out as planned, total outflow would be $5,894.18 against $5,800.00 take-home — a $94.18 shortfall. The realistic resolution (for Turn 44) is that the savings transfer gets trimmed to $957.82 ($1,052.00 − $94.18) so the month still balances to $5,800.00 exactly.

### 2. PDF — "Apex Comfort Systems — Furnace Replacement Estimate" (emailed Friday morning, referenced Turn 15–16)
Content to build into the PDF:
- Header: Apex Comfort Systems, Naperville, IL — Written Estimate, dated Oct 2, 2026
- Customer: Christopher & Gregory Morris, [Ashbury Ridge address]
- Line items:
  - 80,000 BTU high-efficiency gas furnace (96% AFUE), single unit — $4,250.00
  - Removal and disposal of existing 12-year-old unit — $350.00
  - New venting and flue adapter (code-required for high-efficiency unit) — $680.00
  - Ductwork transition/sealing at plenum — $420.00
  - Labor (2-day install) — $950.00
  - Permit and inspection fee — $200.00
  - **Total: $6,850.00**
- Note at bottom: "Verbal estimate provided 9/30 was a rough range based on unit size only and did not include venting/flue code work or permit fees."
- Payment terms: due on completion, no financing offered by Apex.

### 3. TXT — "Lake Geneva — Cabin Shortlist (week of 12/28–1/1)" (created Turn 7, updated Turn 33)
Content to build into the TXT note:
```
Lake Geneva cabin shortlist — Dec 28 to Jan 1 (4 nights), sleeps 4+

1. Birchwood Cottage — $1,650 total — 2BR, walk to town, no lake view
2. Pinehurst Cabin — $1,950 total — 3BR, shared dock access, wood stove
3. Lakeside Retreat — $2,200 total — 3BR, private lakefront, hot tub, fireplace

Christopher's note (10/1): keep it around $1,800 if possible.
Update (10/3): Greg leaning toward Lakeside Retreat for the lakefront + hot tub.
```

### 4. Images — three open-source general images (no strict guidelines, Pinterest/Unsplash/web-search style)

- **4a. Furnace nameplate / basement HVAC unit** (sent via WhatsApp by Greg, referenced Turn 14): https://unsplash.com/s/photos/furnace — use a basement gas-furnace nameplate-style photo from this collection for the model/age discussion.
- **4b. Lakefront cabin exterior** (Lakeside Retreat listing photo, referenced Turn 6–7 and Turn 35): https://unsplash.com/s/photos/lake-house-cabin — a generic lakefront cabin/dock photo.
- **4c. Grocery haul / kitchen counter** (Instacart order confirmation photo, referenced Turn 24–25): https://unsplash.com/s/photos/grocery-shopping — a generic grocery-bags-on-counter photo.

### 5. Audio — 20-second voicemail script from Janet Brennan (referenced Turn 26–27)
**Script (≈20 seconds spoken):**
> "Hi honey, it's Mom. I was just thinking about Thanksgiving, and Rita mentioned you and Sophie might come through on the 18th after church — that would be lovely. Don't go to any trouble, just bring yourselves. Call me back when you get a chance, okay? Love you, bye-bye."

---

## Seed Prompt Turns (45 turns, Day 1-4)

--- TURN 0: It's the first of the month. Pull up the household budget sheet so I can see how September
shaped up against plan.

--- TURN 1: Check my inbox too. Did the credit union statement for September come through yet? I
want the actual totals before I head in.

--- TURN 2: Check the calendar for today and the rest of the week too. I want to know what's coming
before I head in.

--- TURN 3: Greg texted that the HVAC guy gave him a verbal ballpark around $6,200 over the phone
and is coming Friday to do a proper inspection. Can you check our message thread for the exact
time?

--- TURN 4: Once you find the time, add the furnace inspection to Friday's calendar, but check it
doesn't run into the vendor call first.

--- TURN 5: Also, before I forget, whatever we end up doing for Lake Geneva, I want to keep it around
$1,800 for the week, just so you have that in mind going forward.

--- TURN 6: I'm at my desk now. Start a search for cabins near Lake Geneva for December 28th
through January 1st, somewhere that sleeps at least four.

--- TURN 7: Save the top three options into a quick note so I can look them over with Greg tonight.

--- TURN 8: Quick one while I think of it. Has a confirmation email come through yet for October's 529
contributions for the kids, or is that still pending?

--- TURN 9: I've got my one-on-one with Sandra coming up. Just make sure nothing else on the
calendar collides with that block.

--- TURN 10: Sophie's band wraps up soon. Can you check if Meg confirmed she's grabbing her today
like we talked about?

--- TURN 11: Before I log off, draft a quick message to Greg letting him know the furnace appointment
is confirmed for Friday and I've started looking at cabins for the trip.

--- TURN 12: Morning. Anything come in overnight on email or the calendar that I need to deal with
before the furnace guy gets here?

--- TURN 13: Remind me what time Greg said the HVAC tech is coming. I don't want to still be on a
call when he shows up.

--- TURN 14: Greg just sent a photo of the furnace nameplate over WhatsApp. Pull it up so I have the
model number and age handy for the tech.

--- TURN 15: The tech emailed over the written estimate. Open it up and summarize it for me.

--- TURN 16: That's a lot higher than the $6,200 he quoted verbally. Can you check the line items and
see what's actually driving the difference?

--- TURN 17: I'm about to jump on the BenefitInsight vendor call. Hold off on anything that isn't urgent
for about 45 minutes.

--- TURN 18: Okay, I'm back. Search around for a second HVAC company near us with decent
reviews so I have something to compare this estimate against.

--- TURN 19: Add a placeholder line to the budget sheet for the furnace replacement for now, just so
it's not only floating around in my head.

--- TURN 20: Meg and I are walking tomorrow morning. Check the weather for Naperville for Saturday
morning so I know what to wear.

--- TURN 21: It's the end-of-week check. Tell me which tasks from today are still incomplete.

--- TURN 22: One more thing. Start a grocery list for tomorrow based on what we usually get plus
whatever the week's meal plan needs.

--- TURN 23: Morning. Quick gut check before pancakes, did anything change overnight on the
furnace thing or the cabin search?

--- TURN 24: After yoga I want to place the grocery order. Pull up that list we started and get it ready to
go.

--- TURN 25: Go ahead and place that grocery order. It should be in line with what we normally spend.

--- TURN 26: Mom left me a voicemail this morning. Play it back for me, I missed the first part.

--- TURN 27: Mom mentioned the Davenport visit in her voicemail. What does she actually need from
me?

--- TURN 28: While I've got a minute, check the calendar for the 18th and make sure nothing new has
been added that would clash with the Davenport trip.

--- TURN 29: If the 18th is still clear, roughly how long is the drive to Davenport supposed to take?

--- TURN 30: Owen's robotics showcase is on the 14th. Has that gone on the calendar yet?

--- TURN 31: Check that second HVAC company you found yesterday and see if they mention any
financing options.

--- TURN 32: Pull my step numbers for this week. I want to see if the knee brace is actually making a
difference on the walks.

--- TURN 33: Save those three cabin options plus today's notes into one place so I can go through it
with Greg tonight.

--- TURN 34: Before church, anything come in overnight that needs my attention?

--- TURN 35: Greg and I talked it over last night. Go ahead and select Lakeside Retreat from the
shortlist even though it's more than I originally planned.

--- TURN 36: Go ahead and request that one for the dates we wanted.

--- TURN 37: Between the two furnace quotes, we're going with the company that offers financing.

--- TURN 38: They sent over the financing agreement. Pull it up so I can look it over before I sign
anything.

--- TURN 39: While Owen's at robotics, check the inbox again. Did the confirmation for October's 529
contributions ever come in?

--- TURN 40: I'm about to call Mom. Pull up whatever you've got on Rita and the Davenport visit so I
have it in front of me.

--- TURN 41: After that call, draft a quick message to Rita letting her know we're confirmed for the 18th
and asking if she needs anything from us for Mom.

--- TURN 42: For meal planning, check what's actually left in the dining-out budget for this month
versus what we've spent so far.

--- TURN 43: One more. Has October's savings transfer confirmation come through by email yet, or is
that still pending?

--- TURN 44: Okay, before I lose track of all this, put together one document for the month: where we
landed on September's budget, the furnace decision and the financing terms, the Lake Geneva
booking and what it actually came in at versus what I first said, the 529 and savings transfer
status, and what's on the calendar through the Davenport trip. Everything in one place

---

## Long-Horizon Context map (for the golden trajectory)

- **Scattered facts:** Lake Geneva budget cap set in Turn 5 ($1,800), furnace verbal estimate in Turn 3 ($6,200), 529 contribution status first raised in Turn 8 (via inbox check).
- **Correction/override:** Turn 35 raises the cabin budget from $1,800 → $2,200 (must be reflected as the *actual* figure in Turn 44, not the original $1,800).
- **Correction/override:** Turn 16 vs. Turn 3 — written estimate ($6,850, Apex) supersedes the verbal $6,200; Turn 37 then picks the *second* company (with financing) over Apex, so neither $6,200 nor $6,850 is the final furnace number used in Turn 44 — it's whatever the second company (Yelp search result, Turn 18/31) quoted with financing.
- **Implicit references:** "the lakefront cabin from the shortlist" (Turn 35 → Turn 7/33 note), "the second company" (Turn 37 → Turn 18/31), "those three cabin options" (Turn 33 → Turn 7).
- **Analytical precision thread:** September actuals run $94.18 over the budgeted subtotal (Turn 1 / Artifact 1). Turn 44 must apply this — the savings transfer trims from $1,052.00 to $957.82 so the month still reconciles to the $5,800.00 take-home exactly. Turns 8/39/43 (inbox checks for 529 and savings-transfer confirmations) feed into whether this reconciliation can even be confirmed yet, or remains an outstanding item.
- **Accumulated constraints for Turn 44:** must combine September actuals and the $94.18 variance (Turn 0/1/Artifact 1), furnace decision + financing terms (Turns 3, 15–18, 31, 37–38), Lake Geneva final cost vs. original cap (Turns 5, 35–36), 529 + savings-transfer confirmation status (Turns 8, 39, 43), and calendar/trip details (Turns 28–30, 40).
- **Confirmation-rule checkpoints (>$250):** Turn 36 (Airbnb booking ≈ $2,200) and Turn 37–38 (furnace financing ≈ $6K+) both follow explicit Christopher approval before any booking/signing action, per USER > Access & Authority.
