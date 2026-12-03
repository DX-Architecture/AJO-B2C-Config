# Scaling the Omnichannel Nurture Framework with AJO B2C

> Source Space page: [Scaling the Omnichannel Nurture Framework with AJO B2C](https://chatgpt.com/space/page_09a760a5b464819183a8a4d5e761dffe)

AJO B2C can scale the Omnichannel Nurture Framework by preserving its operating model—Experience Patterns, stages, catch and release, and one pattern per product line—while upgrading the execution layer for moments where real-time activation, coordinated personalization, and cross-journey controls matter most. The practical aim is a dual runtime: keep Marketo where its CRM-heavy operating model is strongest, and use AJO B2C for the Net, Ladder, and Catapult motions that benefit from AEP signals, journey orchestration, decisioned content, Target alignment, and CJA measurement.

# What AJO changes and what stays stable

The Experience Pattern remains the system of record for objective, audience, conversion, KPI, and stage ownership. AJO changes how the pattern is delivered; it does not replace the framework with a collection of campaigns.

- Keep: pattern ownership, catch and release, stage definitions, product-line boundaries, and customer-experience accountability.

- Add: AEP audiences and events, journey entry and exit controls, dynamic and decisioned content, coordinated Target moments, and cross-channel measurement.

- Avoid: cloning a journey for every SKU, event, persona, or offer when one journey shell can serve the pattern through eligible content, rules, and placements.

# The scaling opportunity

## Turn Nets Ladders and Catapults into fit-for-purpose journey types

| Framework pillar | AJO B2C default | Best fit | Key implementation rule |
| --- | --- | --- | --- |
| Net — fallout | Audience Qualification | A newly qualified streaming audience needs a timely recovery response | Use streaming qualification for real-time entry; use Read Audience for batch-based recovery lists |
| Ladder — progression | Read Audience | A scheduled or recurring nurture cadence moves known audiences forward | Use incremental reads and exit criteria to release people when the purpose is met |
| Catapult — velocity | Unitary event | A specific customer action needs an immediate response | Treat the event as the source of truth; keep transactional treatment distinct from promotional policy |

This mapping enables a common framework language while using the journey entry model that matches the signal. Adobe's journey-type guidance distinguishes scheduled Read Audience journeys, real-time unitary events, and real-time streaming audience qualification. [Journey types: choose the right one](https://experienceleague.adobe.com/en/docs/journey-optimizer/using/orchestrate-journeys/about-journey-building/journey-types-selection).

## Replace clone sprawl with reusable journey shells

A journey shell should represent the Experience Pattern and its cadence. Personalization handles profile or event values; Decisioning selects the appropriate offer or content block from a bounded catalog. This creates a scalable split of responsibilities:

- Journey: cadence, qualification, sequencing, exit, and channel policy.

- Decisioning: the best eligible content or offer for the moment.

- Profile and event data: who qualifies and what context is available.

- Target: the matching on-site continuation of the same moment or theme.

Decisioning is not a substitute for journey-level prioritization. When multiple patterns qualify, use journey entry, concurrency, capping, and priority controls; reserve Decisioning for choosing content inside the chosen journey. [How Decisioning works](https://experienceleague.adobe.com/en/docs/journey-optimizer/using/decisioning/experience-decisioning/how-decisioning-works).

# Framework alignment

## One pattern per product line

A person should be active in only one stage and one Experience Pattern for a given product line. A clean handoff from a promotional Ladder to a Trial Start Catapult is therefore exit from the first journey and entry to the second through its unitary event—not a parallel messaging state.

Use exit criteria as the technical expression of release. For example, a Learn journey exits when a trial starts; the Trial Start journey then owns welcome, expiry, and survey communications. This keeps the framework's stage logic visible in the runtime.

## Dual runtime governance

Marketo remains appropriate for broad Discover and topic streams, CRM or sales-alert-heavy programs, and any pattern awaiting AJO pulse-check clearance. AJO should lead for real-time fallout, activation, coordinated email and web moments, decisioned offer/content variants, and patterns that need explicit cross-journey arbitration.

AJO and Marketo do not share frequency state. Every migration therefore needs a named pattern owner, audience partitioning or suppression on the losing platform, aligned consent and marketability gates, and a rollback path. Promotional controls can use AJO rule sets for frequency caps, entry limits, and quiet hours; transactional moments should be assessed separately against the intended customer experience. [AJO terminology and rule sets](https://experienceleague.adobe.com/en/docs/journey-optimizer/using/get-started/essentials/terminology).

# Priority opportunities

## Prove the pattern with the RHEL Learn and Trial arc

Start with Product Trial Abandonment as a Net and Trial Start as a Catapult. These motions demonstrate recovery, real-time entry, clean release, Target alignment, and CJA comparison without migrating the full lifecycle at once.

## Extend to recurring Learn nurture

Move the proven Learn Deep to Trial Start arc into additional RHEL Discover and Learn Mid patterns. Use a Read Audience shell for scheduled promotional progression; make the release event explicit.

## Build the OpenShift pre-purchase shell

Use the modular SKU map to define reusable content slots and Decisioning eligibility rather than creating a separate journey for each SKU or event combination.

## Modernize event nets after the event catalog is durable

Tiered event data must be reliable and usable on the profile before event-related nets can be a scalable AJO motion. Until then, retain guidance-led or Marketo coverage.

## Defer CRM-heavy adoption and expansion motions

Onboarding, renewal, upsell, and cross-sell require durable AEP signals and Customer Success alignment. Keep them in the platform that currently has the needed profile and operational parity.

# Implementation path for each pattern

1. Confirm the Experience Pattern's catch, release, audience, owner, KPI, and product-line boundary.

2. Choose the entry model from the signal: Read Audience for scheduled batch, Audience Qualification for a streaming membership change, or unitary event for an immediate individual action.

3. Build the journey shell with fixed content first and compare performance against the Marketo baseline in CJA.

4. Add exit criteria and test the release path. Do not use a parallel messaging state as a substitute for a handoff.

5. Add dynamic content or Decisioning only where it removes meaningful clone sprawl.

6. Apply promotional rule sets, journey-entry controls, and documented pattern priority.

7. Suppress the overlapping Marketo motion, record the owner and rollback path, and monitor the cutover.

# Cutover and measurement gates

Before suppressing a Marketo overlap, confirm:

- A 30-day CJA pulse against the documented Marketo baseline, with channel, content, and CTA context.

- Marketability, consent, identity namespace, and profile-field parity in AEP.

- The correct entry model and data propagation behavior for the use case.

- Tested exit criteria that stop the current pattern when the release KPI is reached.

- Cross-system exclusions, a named pattern owner, and a rollback plan.

- A customer-experience review of frequency, quiet hours, and transactional exceptions.

For high-confidence operation, validate audience volume and throughput before publishing. Audience Qualification listens for membership changes, while Read Audience is designed for scheduled batch processing; Adobe also documents the associated readiness and guardrail considerations. [Audience Qualification events](https://experienceleague.adobe.com/en/docs/journey-optimizer/using/orchestrate-journeys/about-journey-building/audience-qualification-events).

# Operating model and ownership

| Area | Accountable outcome |
| --- | --- |
| Experience Pattern owner | Defines purpose, audience, catch and release, KPIs, and product-line boundary |
| Journey team | Implements the entry model, cadence, exit criteria, policy controls, and QA |
| Content and GenStudio team | Supplies modular approved content that can populate reusable journey shells |
| Decisioning team | Maintains items, eligibility, ranking, caps, and placements where content choice is needed |
| Target team | Mirrors the relevant on-site intent and offer theme |
| Data and AEP team | Provides usable profile, event, identity, consent, and audience readiness |
| Measurement team | Maintains baselines and evaluates AJO, web, and Marketo outcomes in CJA |

# Experience League resources

- [Journey types: choose the right one](https://experienceleague.adobe.com/en/docs/journey-optimizer/using/orchestrate-journeys/about-journey-building/journey-types-selection) — selection guide for unitary event, Read Audience, Audience Qualification, and business-event journeys.

- [Audience Qualification events](https://experienceleague.adobe.com/en/docs/journey-optimizer/using/orchestrate-journeys/about-journey-building/audience-qualification-events) — configuration, timing, streaming-audience guidance, batch migration, and guardrails.

- [How Decisioning works](https://experienceleague.adobe.com/en/docs/journey-optimizer/using/decisioning/experience-decisioning/how-decisioning-works) — decision policies and content selection concepts.

- [Define your journey properties](https://experienceleague.adobe.com/en/docs/journey-optimizer/using/orchestrate-journeys/create-journey/journey-properties) — journey timeouts and merge-policy considerations.

- [AJO terminology](https://experienceleague.adobe.com/en/docs/journey-optimizer/using/get-started/essentials/terminology) — rule-set terminology for frequency capping, entry limits, and quiet hours.

- [AJO B2C Workflow and Journey Configuration Guide](https://chatgpt.com/space/page_1654e08c88b48191af6ed6435de50d5d) — implementation workflow already maintained in this space.

- [AJO B2C Decisioning Platform Guide](https://chatgpt.com/space/page_51fc99702564819180823bc66d6b4ac5) — Decisioning guidance already maintained in this space.

