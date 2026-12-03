# AJO B2C Decisioning Platform Guide

> Source Space page: [AJO B2C Decisioning Platform Guide](https://chatgpt.com/space/page_51fc99702564819180823bc66d6b4ac5)

AJO B2C Decisioning selects the most appropriate approved offer for a qualified profile while the journey and email remain the delivery shell. This guide consolidates the current Decisioning reference, requirements, and Partner Newsletter working sheet into one platform view for discovery and sandbox preparation.

> [!CALLOUT] ⚠️
>
> **Current scope:** This is discovery and sandbox planning. The RHEL pilot does not use Decisioning in production today. Do not treat proposed schemas, example inventory, or operating patterns as live configuration.

# Platform model

A decision item is the source of truth for an offer. It holds the offer’s lifecycle, eligibility, priority, capping, and catalog attributes. Collections, selection strategies, decision policies, and email placements choose and render that item; they do not replace it.

Offers catalog → decision items → collections → selection strategy → decision policy in the email → email placement → mapped item attributes → send.

# What belongs where

## Decisioning

Use AJO B2C Decisioning for catalog schemas, decision items, collections, eligibility rules, ranking, selection strategies, decision policies, email placements, and item-level capping.

## Email and content

Keep fixed email chrome—header, intro, footer, legal, and layout—in AJO Email Designer. Store variable offer content such as headline, body, CTA, image, and URL on the decision item. Map the item fields into the email through the Personalization editor.

## Adjacent platforms

AEP and RTCDP provide profiles, audiences, consent, and events. GenStudio can help draft copy, but the approved offer fields live on the Decision item. Adobe Target remains a separate engine for inbound personalization. CJA provides deeper Decisioning and omnichannel reporting.

# Decision item requirements

Each item needs a stable internal name. Use start and end dates, priority, tags, eligibility, capping, and any custom attributes needed to select and render it. Only approved, in-date items are deliverable.

Use standard attributes for common item properties and custom organizational attributes for program keys and content. Decisioning Content is appropriate for text that needs send-time personalization. Decisioning Asset is appropriate for public image URLs. Use discrete tag values: collection matching is exact-value matching, not wildcard text search.

Eligibility should match how quickly the condition changes. Use an audience for stable membership such as a partner program. Use a rule for profile or contextual conditions that must be evaluated at decision time, such as region or a recent action.

# Email delivery chain

For an email offer to render, all of these pieces must be present:

1. A catalog schema with the attributes the template renders.

2. At least one approved, in-date decision item.

3. A collection that includes the item.

4. A selection strategy that applies collection, eligibility, and ranking.

5. An email placement tied to the relevant channel configuration.

6. A decision policy on the enabled email component, including number of items, strategy order, and a fallback when appropriate.

7. Attribute mapping inside the template loop.

8. Simulation with qualifying and non-qualifying profiles before publication.

Enabling Decisioning on an email component clears existing content, so save the template first. A fallback prevents an empty slot when no standard item qualifies; it should be intentionally designed because it does not use the normal eligibility or date checks.

# Email placements

A placement is a named email-only slot such as a hero, footer, or card row. It is not the offer and not the decision policy. It gives the team a consistent location for reporting and for placement-aware capping.

Create clear reusable names before email assembly, for example:

- `Email-Hero-Partner-Newsletter`

- `Email-Body-Partner-Secondary`

- `Email-Hero-Event-Followup`

- `Email-Cards-Event-Related`

Use one policy and one placement for a single hero offer. Use a repeat grid for several items in a card row. If the same offer must appear twice, reuse the first decision output instead of creating a competing second policy. Separate policies and placements are appropriate only when the slots intentionally select different inventory.

# Partner Personalized Newsletter

The Partner Personalized Newsletter is the primary discovery candidate. Three newsletter motions exist today: Partner Pulse, Distributors, and TechDev. A partner may qualify for more than one, so the team must decide whether to use separate program-scoped policies or a unified cross-program policy with an explicit ranking formula.

## Distributor first slice

Use the Distributor working sheet to prove the model before scaling to Partner Pulse or TechDev. Treat each spreadsheet row as one decision item. Map the stable item fields to:

- `newsletterProgram` — start with `distributors`

- `partnerType` — `Distributor`

- `partnerModule`

- `region`

- `headline` or `title`

- `body`

- `ctaLabel`

- `ctaUrl`

- `language` — reserved for later; not required for the initial Distributor pilot

Do not introduce an Admin Only condition in version one: the working sheet identifies no AJO-queryable profile path for it.

Use priority bands consistently: Required 100, High 50–75, Medium 26–50, and Low 0–25. Begin with a Distributor membership audience for stable eligibility; add region or module rules only where profile fields are reliable.

# Event Modernization

Event Modernization is a second use case: retain one nurture cadence and use Decisioning to choose the offer block based on the event a person attended. This reduces the need to clone a journey for every event.

A viable event item model includes `relatedEventId`, `eventTrack`, `eventTier`, `product`, `offerType`, `headline`, `body`, and `ctaUrl`. It depends on accurate, consistently available event data at the required tier granularity.

Do not use Decisioning when simple profile personalization is enough, when the journeys truly need different logic, or when the need is large-scale behavioral product recommendation. Those cases are better served by standard personalization, separate journeys or condition splits, or Target Recommendations respectively.

# Minimal sandbox build

Prove the full delivery chain with one use case rather than seeding a large catalog.

1. Choose either the Newsletter or Event use case.

2. Create only the schema fields that use case needs.

3. Add three approved items and one deliberate fallback.

4. Create one collection and one priority-ranked strategy.

5. Create one email placement and one policy that returns one item.

6. Simulate with one qualifying profile and one non-qualifying profile.

7. Confirm the rendered fields, fallback behavior, capping expectations, and placement reporting before expanding inventory.

# Operating constraints

- Decision item lifecycle is Draft → Approve; an unapproved or out-of-date item cannot be returned.

- Email Decisioning requires a placement and channel configuration.

- Decision policies are not saved inside content templates; reconfigure them when assembling a new email.

- Duplicating a journey or campaign that uses Decisioning requires reconfiguration.

- Item capping is distinct from journey concurrency and channel-frequency capping.

- Use offer-level capping as the initial Newsletter default unless intentional slot-specific frequency is required.

- Allow propagation time after policy, item, collection, or formula changes before concluding that a configuration is not live.

- Confirm the appropriate Decisioning role and sandbox permissions before build work.

# Decisions to resolve before scaling

- Should each newsletter have a program-scoped policy, or should one cross-program policy arbitrate among all eligible offers?

- Which profile fields are trusted for partner type, region, module, language, and any future persona targeting?

- What is the agreed fallback content and when is an empty slot preferable?

- Which placements are standard across newsletter and event email templates?

- What capping rule prevents duplicate near-identical content for partners eligible for multiple programs?

- Is one shared schema sufficient for Newsletter and Event Modernization, or should discovery establish separate schemas first?

- What CJA dimensions and metrics will demonstrate item and placement performance?

# Keep these concepts separate

Decisioning selects governed next-best offers; it does not replace journey conflict management, journey entry capping, channel frequency controls, Target Recommendations, or missing event and profile data. It also does not replace experience-pattern ownership or journey exit criteria; it improves the content a qualified person sees within an approved experience.

# Source material

This platform guide compiles:

- AJO B2C Decisioning Quick Reference

- AJO B2C Decisioning Requirements for Decision Items and Offers

- Partner Newsletter Offer Catalog Working Sheet

The Partner Newsletter inventory, schema, collection, and policy patterns remain proposals until the team validates them in the intended AJO sandbox.

