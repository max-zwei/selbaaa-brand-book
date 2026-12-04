# Schlafsteine / Selba: Meta Ads Agent Handoff

## Purpose and source
Use this brief when auditing or building the next Meta ads test for Schlafsteine. Sarah supplied feedback from coworker Moritz Donaubauer, timestamped 15:16, on 4 December 2026. His changes below are **reported by Moritz, not independently reverified in Ads Manager for this handoff**. Recommendations are not completed implementation. Read current account settings before making changes; do not overwrite newer coworker edits with older assistant settings.

## Brand and account boundaries
- Product: Schlafsteine by Selba. Customer-facing language: German. Region: Germany, Austria, Switzerland (DACH). Intended families have children aged 2–6.
- Confirmed product price: **39,90 €**. Older39,99€ creative is incorrect. Willingness-to-pay (WTP) is an internal research label, not public messaging.
- Meta ad account: **1700587431505930**. Business portfolio: **1117897891278438**. Account989574290180527 is separate; its tracking setup is not evidence about the Schlafsteine account.
- FacebookPage: Schlafsteine, businessPageID1307057445823082, publicprofileID61594317868044. Instagram: @schlafsteine. Use brand identities, not Sarah's personal profile.

## Moritz's reported fixes: retain and verify
1. **Dynamic platform attribution:** WTP ads previously hardcoded utm_source=instagram even for Facebook clicks. Moritz changed this to **utm_source={{site_source_name}}**, matching the Instant Form ad. Preserve the macro in Meta's URL parameters field. Check published settings on every ad and any card-level overrides, then verify actual landing URLs and stored source values. Do not silently restore the old fixed source or assume the macro expands to the full namesfacebook/instagram; inspect the actual emitted values and reporting filters.
2. **Minimum adult age21:** Moritz set21 in **both ad sets**. On the Instant Form ad set, age had been only a suggestion; he made it a **hard control**. Verify that minimum age21 is enforced, not merely an Advantage+ suggestion. This adult minimum is separate from the intended children's ages2–6. Meta's parent demographic bands1–2,3–5,6–8 are only an approximation and may themselves be expandable suggestions; do not claim exact child-age targeting.
3. **Review after edits:** These changes temporarily put the ads back in review. This was the status he reported at that time, not evidence that they remain in review now. Recheck live delivery rather than inferring approval or activity from an enabled toggle.

## Next-round lessons and recommended work
### 1. Optimize for actual signups
- Moritz reports that website ads currently optimize for page views, not actual Vormerken signups.
- Recommendation: implement **Meta Pixel plus a Vormerken conversion event** on selbaaa.kids. First inspect the correct account's dataset, site code, consent mechanism and existing analytics. Do not assume a Pixel is absent solely because the current campaign optimizes for page views.
- Define success as a real successful signup, not a page load or CTA click. The website waitlist uses email confirmation, so distinguish submitted signup from confirmed subscriber in event definitions and reporting.
- Verify consent handling, event firing and duplicate prevention with Test Events before changing optimization. Never treat a button click as a successful signup. Use a standard event such as Lead or a named custom event only after mapping the intended semantics; Moritz did not prescribe an exact implementation/event API name.
- Changing campaign objective may require a new campaign. Recheck available optimization choices and data volume rather than claiming conversion optimization is already enabled.

### 2. Reduce website funnel friction
- Moritz reports that each ad click restarts a roughly45-second story with no skip; about4 further screens follow before signup.
- Recommended options: add a **Skip** button, or send ads directly to **https://selbaaa.kids/vormerken/so-gehts**, which he says works without the story.
- That direct route is coworker-reported, not independently browser-tested for this handoff. Verify mobile loading, route accessibility, remaining signup steps and UTM preservation before switching live ad destinations.
- Keep the existing story as an optional experience rather than forcing repeat visitors through it.

### 3. Design a fair comparison
- Moritz describes Instant Form as about2 taps with Advantage+ Audience versus about20 taps for the website. These are his approximate funnel descriptions, not independently measured counts.
- Different audience settings plus different funnel friction confound a form-versus-website comparison. Use the same country, language, hard minimum age21, parent audience settings, expansion settings, creative/storyline, placements, timing and comparable budget allocation when testing destination type.
- Where Meta forces different settings, document the mismatch. Compare the end-to-end acquisition methods, not a supposedly isolated effect of form type.
- The website can currently optimize for page views while Instant Forms optimize for leads. Document that objective mismatch until valid signup tracking/optimization exists. Matching audiences alone does not remove every confounder.
- Evaluate qualified/confirmed interest where possible, not just cheap page views or prefilled form submissions. Record spend, impressions, clicks/landing-page views, completed forms, confirmed subscribers where available, cost per lead and lead quality. Keep denominators and definitions explicit.

### 4. Interpret the small budget cautiously
- Moritz estimates **€100 may bring about140 website visitors**, approximately€0.71 per visitor. This is a planning estimate, not a delivery guarantee or measured campaign outcome.
- At this scale, treat results as directional rather than statistically conclusive. Do not declare a winner from a handful of signups or call a new ad a loser before meaningful delivery.
- Preserve the existing **€200 combined lifetime media budget** unless Sarah explicitly increases it. Existing traffic campaign was reduced to€100 lifetime; new Leads campaign is€100 lifetime. Existing spend is included in each campaign's lifetime cap, not an additional allowance. Reverify caps before changes; do not add another€200 test on top.

## Campaign inventory: identifiers, not a live-status claim
- Traffic campaign:2026-12-wtp, ID120251695083330269.
- Traffic ad set:2026-12-wtp-eltern-dach-2-6, ID120251695083340269.
- Traffic ads:story-pyjama-v1 (120251695083320269), carousel-4-schritte-v1 (120251695652550269).
- Leads campaign:2026-12-schlafsteine-instantform-storyline, ID120251707452710269.
- Leads ad set:2026-12-instantform-storyline-eltern-dach-2-6, ID120251707452720269.
- Leads ad:storyline-5-karten-instantform-v1, ID120251707452730269.
- Earlier test end was11 December2026 at12:05 Europe/Berlin; recheck current schedule rather than assuming it is unchanged.
- Instant Form uses a5-card native carousel, with card order preserved and automatic best-card-first, single-image and slideshow variants disabled. Platform feed placements were Facebook and Instagram. Verify these remain appropriate for the next comparison.

## Instant Form, consent and lead handling
- Form:Schlafsteine – Vormerken – Storyline – DE –2026-12. German, email-only, Higher intent review step and required explicit consent for availability updates. Do not substitute the older Toniebox research-study form.
- Privacy:https://selbaaa.kids/datenschutz. Consent is for Schlafsteine availability updates, not an order, general newsletter or tester community.
- At creation, leads were stored in Meta; **no automated website waitlist/CRM sync or confirmation-email integration had been configured**. Recheck current integrations. Native form submissions are not automatically confirmed website waitlist subscribers.
- Preserve purpose limitation and consent records. Do not auto-enroll leads into unrelated marketing. Verify consent/confirmation handling before creating an integration.

## UTM and reporting handoff
- Preserve existing campaign/content identifiers when changing only source attribution so longitudinal reporting remains usable.
- Website traffic campaign identifier:2026-12-wtp-eltern-dach-2-6; creative identifiers include story-pyjama-v1 and carousel-4-schritte-v1.
- Instant Form campaign identifier:2026-12-instantform-eltern-dach-2-6; creative identifier:storyline-5-karten-v1.
- Pattern for ad URL parameters:utm_source={{site_source_name}}&utm_medium=paid&utm_campaign=<existing-campaign-value>&utm_content=<creative-value>.
- Daily Payload CMS → Statistik funnel totals group byutm_source,utm_medium,utm_campaign. utm_content is stored on individual signups for creative attribution. Confirm current implementation and actual values before comparing exports.
- Check UTMs survive direct-route links, redirects and the remaining signup flow. Form attribution and thank-you website traffic are separate from submitted-lead counts.

## Execution checklist for any agent
1. Read this brief, then inspect current published campaign/ad-set/ad settings and reporting date range including today. Treat Moritz's edits as newer than earlier assistant setup.
2. Verify dynamic source UTMs and hard minimum age21 on both ad sets. Do not reset coworker changes.
3. Inspect the live destination on mobile, story restart/skip behavior and direct-route option. Measure friction instead of repeating approximate counts as facts.
4. Check the correct Pixel/dataset, consent gating, event definitions, signup confirmation and lead integrations.
5. Propose a comparable destination test with explicit success metrics and matched audiences; state unavoidable differences and sample-size limits.
6. Stay within the combined€200 lifetime media cap. Do not increase spend or change material scope without authorization. This handoff is context, not permission to publish, change budgets or modify site code.
7. On authorized implementation, preserve carousel story order, validate correct price/CTA/form/privacy and all live destination/UTM paths. Native form CTA can be tapped before the last card; do not claim Meta requires users to swipe through every card before opening the form.
8. Confirm accepted published state, no pending edits, current review/delivery state, spend and leads. Distinguish Off, Scheduled, In review, Processing, Preparing and Active. Preparing is not actual delivery; verify impressions/spend separately.
9. Report exact changes, unresolved blockers and proof. Never claim Meta approval or conversions based solely on a toggle or an edit being accepted.

## Moritz's message (spacing normalized from Sarah's supplied quote)
> Hab mir die Ads angeschaut, sieht echt gut aus :) Hab2 Sachen geändert:
>1. UTM: utm_source war bei den WTP-Ads fix auf "instagram", auch für FB-Klicks. Jetzt {{site_source_name}}, wie bei der Instant Form
>2. Mindestalter auf21 in beiden Ad Sets. Bei der Instant Form war das Alter nur als Vorschlag gesetzt, jetzt fest
>
> Die Ads sind dadurch kurz nochmal in Review.
>
> Ideen für die nächste Runde:
> - Meta Pixel + "vormerken"-Event auf selbaaa.kids. Gerade optimiert Meta nur auf Seitenaufrufe, nicht auf Leute, die wirklich vormerken
> - Die Story startet bei jedem Klick aus der Ad neu (ca.45 Sek, kein Skip), danach kommen noch4 Screens bis zum Vormerken. Entweder Skip-Button oder Ads direkt auf /vormerken/so-gehts verlinken, das geht auch ohne Story
> - Instant Form (2 Taps, Advantage+ Audience) vs. Website (ca.20 Taps) ist kein fairer Vergleich. Wenn wir die vergleichen wollen, gleiche Audience-Settings
> - Mit100€ kommen ca.140 Besucher auf die Seite, eher Tendenz als harte Zahl
