---
name: meta-prelaunch-qa
description: Review a Meta campaign launch or material edit before it goes live, checking URLs, tracking, creative, identity, targeting, budget, schedule and approval status.
---

# Meta prelaunch QA

Review the final planned objects, not just the original brief or source template.
Deliver a checklist with Pass, Blocked or Needs owner decision for each area.
Record the account, campaign, ad set, ad and creative IDs when available.

## Establish the launch brief

- Confirm the ad account, owner, currency and account timezone.
- State the business objective, offer, audience, conversion event and intended launch date.
- Distinguish new objects from changes to existing campaigns, ad sets or ads.
- Identify which settings are inherited from a template and which are overridden.
- Confirm who can approve the final plan and who is responsible for launch.
- Keep the brief, asset manifest and final preview together for review.

## URLs and UTMs

- Open the actual final destination, including its query parameters.
- Test the destination on a mobile viewport as well as a desktop viewport.
- Follow redirects and check that the intended page and offer survive them.
- Check country, language, stock, price and any eligibility restrictions.
- Verify that CTA text matches the action available on the landing page.
- Confirm that UTMs use the team's agreed source, medium and campaign convention.
- Check that a second query string or repeated parameter does not break tracking.
- Keep personal data and credentials out of URLs and tracking parameters.
- Confirm any dynamic URL macros are supported and spelled correctly.
- Preserve the original URLs so a reviewer can compare before and after values.

## Pixel, dataset and conversion event

- Verify the selected pixel or dataset belongs to the intended business and is accessible.
- Confirm the optimization event matches the objective and the desired customer action.
- Check a recent test or real event from the intended destination in Events Manager.
- Confirm purchase value and currency when revenue or ROAS will guide decisions.
- If browser and server events are both sent, check their deduplication setup.
- Record the attribution setting and expected reporting delay for later comparison.
- Treat a visible pixel ID as a reference, not proof that tracking works.
- Escalate missing or inconsistent events before committing spend that depends on them.

## Placements and creative files

- Inventory the placements actually selected for this launch.
- Review the crop, safe areas, captions and text readability for each placement.
- Check images and videos at their actual exported dimensions and duration.
- Common asset shapes include square 1:1, portrait 4:5 and vertical 9:16.
- Those examples are not universal placement requirements; confirm the current specification.
- Check carousel card order, per-card links and text when the format supports them.
- Confirm that optional creative enhancements will not undermine the intended message or test.
- Verify filenames and variant groups map to the intended ad and ad set.
- Check audio rights and whether the message still works without sound.
- Inspect video thumbnails and the first frame for the intended offer and brand.

Use the [Meta Ads Guide](https://www.facebook.com/business/ads-guide) for placement and format specifications.
Preview the actual combination; eligibility and rendering vary by format and placement.

## Page and Instagram identity

- Verify the Facebook Page by name and ID, not just its profile picture.
- Confirm the intended Instagram identity and its connection or authorization.
- Check that inherited identities are appropriate for every destination in the launch.
- Review partnership identities, sponsor labels and authorization when applicable.
- Confirm the source and visible identity for ads that use an existing post.
- Ask the owner to resolve an identity mismatch rather than substituting another account.

## Copy and call to action

- Read the primary text, headline, description and CTA together with the destination.
- Confirm that prices, dates, claims and offer terms agree across the ad and page.
- Check spelling, language, character rendering and meaningful truncation in previews.
- Verify that no template copy or placeholder text survives in a creative variant.
- Check policy-sensitive claims and required disclosures with the responsible owner.
- Confirm that the selected CTA is supported for the chosen format and destination.
- Read each variant independently; shared defaults can hide a wrong per-ad override.

## Budget, schedule and status

- Identify whether the budget is set at campaign or ad set level.
- Check daily versus lifetime amounts, currency units and the total intended exposure.
- Review inherited bids, cost controls, spend limits and optimization settings.
- Read dates in the account timezone and verify start and end times together.
- Confirm an end date when the offer or chosen budget setup requires one.
- Inspect the requested status of new objects and the effective status of their parents.
- Say explicitly whether the result should be created paused or start delivery when eligible.
- Do not assume a future schedule or a paused child makes every other object safe.
- Confirm launch approval separately from permissions to edit existing objects.

## Audience and special ad categories

- Verify included and excluded geographies, audiences and any age or targeting controls.
- Check exclusions against the actual intended prospecting or customer strategy.
- Confirm whether a special ad category applies to the offer and target country.
- Use the current category choices and restrictions shown by Meta for that account.
- Do not reuse unrestricted targeting from a template when category rules differ.
- Check required advertiser, payer or beneficiary information for the relevant destinations.
- Resolve uncertain policy or regulated-category questions with the owner before launch.

## Produce the sign-off record

| Area | Example finding | Outcome |
| --- | --- | --- |
| Destination | Correct mobile page; UTMs retained after redirect | Pass |
| Identity | Instagram ID belongs to a different brand | Blocked |
| Budget | Final amount differs from the approved brief | Needs owner decision |
| Status | New ads and parents match the intended paused launch | Pass |

Attach the final preview and list the person responsible for each unresolved item.
Recheck material changes after sign-off; approval of an earlier plan does not cover a different one.
Launch only within the approved scope, then inspect created IDs, statuses and partial failures.

With Ads Uploader, your agent can preview bulk launches and save a build or Agent Inbox proposal for review.
