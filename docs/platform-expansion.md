# AJO B2C Platform Expansion

> Source Space page: [AJO B2C Platform Expansion](https://chatgpt.com/space/page_3711c46879b88191859bd9b33a0b7356)

Platform Expansion is the home for the AJO B2C capabilities, operating-model decisions, and enablement work that come after the RHEL trial pilot has enough runtime to distinguish pilot-specific gaps from repeatable platform investments. It is not a journey-build runbook. Use this page to prioritize what the platform should support, what must be validated, who owns the next step, and where the working guidance lives.

> The interactive roadmap timeline is maintained on the source Space page.

# Scope and decision rule

Use this page for capability expansion, operating standards, cross-team dependencies, and Q1 readiness. Keep detailed journey configuration in the workflow guide and detailed content selection in the Decisioning guide.

Graduate an item from the backlog into a use-case or implementation page when CJA pulse checks and hypercare provide enough evidence to make a platform decision. Record a decision, owner, dependency, and the destination page; do not leave findings only in chat or a parking lot.

# Where work lives

| Need | Canonical home | What belongs there |
| --- | --- | --- |
| Expansion priorities and open platform decisions | This page | Roadmap, discovery questions, dependencies, status, and graduation decisions |
| Journey design and build steps | [AJO B2C Workflow and Journey Configuration Guide](https://chatgpt.com/space/page_1654e08c88b48191af6ed6435de50d5d) | Entry model, configuration, QA, launch, and operational runbooks |
| Nurture-framework adoption | [Scaling the Omnichannel Nurture Framework with AJO B2C](https://chatgpt.com/space/page_09a760a5b464819183a8a4d5e761dffe) | Nets, Ladders, Catapults, migration order, coexistence, and measurement gates |
| Offer and content selection | [AJO B2C Decisioning Platform Guide](https://chatgpt.com/space/page_51fc99702564819180823bc66d6b4ac5) | Decision items, eligibility, rankings, placements, and authoring controls |
| Q1 access and enablement | This page until the scope is confirmed, then a dedicated Access and Enablement page | Permissions, cohort readiness, training, support, and reusable best practices |

This structure keeps a strategy or operating decision from being mistaken for a production configuration requirement.

# Platform expansion priorities

## Journey orchestration and conflict management

| ID | Opportunity | Status | Next decision |
| --- | --- | --- | --- |
| PA 01 | Weekday-only sends | Explore | Choose a reusable channel quiet-hours policy, a journey-level wait pattern, or both |
| PA 02 | Quiet hours with frequency capping | Explore | Define the Red Hat channel rule-set model and its promotional versus transactional exceptions |
| PA 03 | Jump action and framework-safe handoffs | Explore | Adopt terminate-style Jump as the default when it is used; keep clean lifecycle handoffs event-driven |
| PA 04 | Scheduled nurture entry model | Explore | Standardize Read Audience for scheduled nurture and unitary events for lifecycle moments |
| PA 08 | Exit criteria | Recommend | Treat release criteria as a required journey design and QA control |

The key distinction is channel policy versus journey policy: frequency caps and quiet hours are channel controls, while entry, concurrency, and arbitration are journey controls.

## Content and decisioning

| ID | Opportunity | Status | Next decision |
| --- | --- | --- | --- |
| PA 05 | Personalization enablement | Idea | Confirm the profile attributes, authoring workflow, and validation approach for modular content |
| PA 06 | OpenShift pre-purchase | Idea | Define reusable SKU content slots and Decisioning eligibility before creating product-specific journey clones |
| OPS 02 | Email personalization field inventory | Explore | Validate which AEP fields and profile paths are available to authors |
| OPS 03 | AEP CDP and AJO tagging | Idea | Establish a shared naming and tag model that supports discovery, governance, and reporting |

Decisioning chooses the best eligible content inside a journey. It does not decide which journey should win when multiple patterns qualify.

## Data and operating dependencies

| Area | Dependency to resolve |
| --- | --- |
| Event-related nets | A durable event catalog and usable event data on the profile |
| Customer lifecycle expansion | Durable AEP signals and Customer Success alignment for onboarding, renewal, upsell, and cross-sell |
| Identity and consent | A defined people-based identity namespace plus marketability and consent gates |
| Measurement | Marketo baselines and CJA views that can support a meaningful pulse-check comparison |
| Cross-platform coexistence | Named pattern ownership, exclusions, and rollback paths because AJO and Marketo do not share frequency state |

# Q1 access and enablement

The Q1 goal is not access alone. The team should receive the minimum permission set, a clear request path, a small set of approved working patterns, and a support route that lets them build safely.

## Readiness checklist

- Confirm B2C and B2B permission packs against the Q1 use cases: Partner Newsletter, OpenShift SKUs, RHEL Learn Mid, and the B2B track.

- Finalize the user roster and access-request owner for each platform.

- Define the cohort or participation evidence required before sandbox or production-adjacent access.

- Publish short best-practice pages for marketability, bouncebacks, journey entry, identity namespace, and audience selection.

- Provide a unitary-event request template that separates Digital Architecture request responsibilities from IT implementation responsibilities.

- Establish a support and troubleshooting path for MarTech, Data and IT, and Adobe escalation.

- Publish one approved example for scheduled promotional nurture and one for unitary transactional journeys.

## Permission and support principles

Permissions should be tied to the work a person must do, not to a generic AJO role. Review access for journey authoring, content and dynamic content, Decisioning, reporting, and any translation or multilingual capability in scope. Keep the access matrix separate from the operational runbook so it can change without rewriting build guidance.

Best practices should be short, stable, and linked from the workflow guide. Troubleshooting should remain a separate operational resource for MarTech rather than being embedded in individual journey guides.

# Delivery sequence

1. Use pilot pulse checks and hypercare to confirm the first platform decisions.

2. Establish the channel-rule and lifecycle-handoff standards for PA 02 through PA 04 and PA 08.

3. Confirm Q1 permission packs, cohort, support path, and the initial best-practice set.

4. Complete field inventory and tagging standards before scaling personalization and modular content.

5. Define the OpenShift pre-purchase shell with reusable content slots and Decisioning rules.

6. Add event-related nets only after the event catalog and profile data are dependable.

7. Reassess adoption and expansion use cases once Customer Success and AEP signal parity are in place.

# Working rules

- Keep an item here while the question is open or evidence is still being gathered.

- Create a dedicated page only when the team needs stable guidance, a reusable template, or an approved operating standard.

- Link the dedicated page here and reduce this entry to its decision, owner, status, and dependencies.

- Do not duplicate journey settings, Decisioning mechanics, or nurture-framework rationale here; link to their canonical guides.

- Keep identifiers stable when an item moves from exploration into delivery.

# Related guidance

- [AJO B2C Workflow and Journey Configuration Guide](https://chatgpt.com/space/page_1654e08c88b48191af6ed6435de50d5d)

- [Scaling the Omnichannel Nurture Framework with AJO B2C](https://chatgpt.com/space/page_09a760a5b464819183a8a4d5e761dffe)

- [AJO B2C Decisioning Platform Guide](https://chatgpt.com/space/page_51fc99702564819180823bc66d6b4ac5)

- [Journey types: choose the right one](https://experienceleague.adobe.com/en/docs/journey-optimizer/using/orchestrate-journeys/about-journey-building/journey-types-selection)

- [Audience Qualification events](https://experienceleague.adobe.com/en/docs/journey-optimizer/using/orchestrate-journeys/about-journey-building/audience-qualification-events)

- [Define journey properties](https://experienceleague.adobe.com/en/docs/journey-optimizer/using/orchestrate-journeys/create-journey/journey-properties)

