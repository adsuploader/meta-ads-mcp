# Testing new creative against a winner

Write the plan before launching variants or judging a winner. Deliver a hypothesis, a cell map, a budget, a review date and decision rules.

## Define the question

- Name the business outcome: purchases, qualified leads or another verified event.
- Pick one main variable, for example the opening hook of a video.
- Write a hypothesis that could be wrong: "A product demo hook lowers cost per purchase."
- Name the control (usually the winner) and each treatment so a reviewer can tell them apart.
- If several things change at once, call it a concept comparison, not an isolated test.

## Hold the rest steady

Copying the winner with `copyFromAd` keeps audience, event, landing page, identity and CTA aligned.
Keep copy the same unless copy is the variable: omit `texts` to inherit it.
Record any copied creative enhancements that could change what people see.

## Choose how to compare

| Method | Good for | Watch out for |
| --- | --- | --- |
| New ads inside the winner's ad set | Finding useful creative under normal delivery | Meta may give the control most of the spend |
| New ad set per cell with its own budget (`adSet.mode: "perUpload"` or `custom` groups with `dailyBudget`) | Controlling spend per cell | Audience overlap and auction conditions still differ |
| Meta's A/B test | Estimating the effect of one variable | Needs its own setup; it is not a normal launch |

Two ads in one ad set are not a randomized experiment.

## Plan the spend

1. Take a realistic baseline cost per result from recent comparable data.
2. Agree how many results per cell would support a first decision.
3. Spend per cell is roughly baseline cost times that count. At a $35 CPA and 15 results, that is about $525 per cell.
4. Add a loss cap the owner accepts.
5. If the budget cannot fund every cell, cut cells or label the test exploratory.

## Choose the review window

- Allow for the buying cycle and conversion reporting delay.
- Include representative days, not only launch day.
- Set the review date and a maximum duration before launch.
- Compare cells over the same dates, timezone and attribution.
- Learning status explains unstable delivery. It does not prove a creative is good or bad.

## Decide with agreed rules

- Advance a treatment when business results improve with enough evidence.
- Mark a cell inconclusive when delivery or conversions are too sparse.
- Stop at the loss cap even when the result is unclear.
- Do not declare a winner from one conversion or a short CTR spike.
- Keep the control running so the next test has a comparison.

## Put the plan in the note

The launch note should carry the test plan in one or two sentences, for example:

> Tests 2 new hooks against the control ad 120210000000000001 in separate $40/day ad sets. Decision on Dec 15: advance a hook if cost per purchase is under $30 on 10 or more purchases; stop any cell that spends $250 without a purchase.

At review time, read the result with `ads_query_insights` at `level: "ad"` with `filters.adIds`, and queue the follow-up as new proposals with their own notes.
