# AJO B2C Workflow and Journey Configuration Guide

> Source Space page: [AJO B2C Workflow and Journey Configuration Guide](https://chatgpt.com/space/page_1654e08c88b48191af6ed6435de50d5d)

**Audience:** Digital Architecture, journey authors, content operations, MarTech and IT, and measurement partners building Red Hat B2C experiences in Adobe Journey Optimizer.

This guide provides a repeatable path from a proposed experience pattern to a tested, governed, measurable live journey. The Digital Architecture Handbook Chapter 2 remains the system of record for platform contracts. If it conflicts with this guide, the handbook takes precedence until the guidance is reconciled.

**Last checked against Adobe Experience League:** December 3, 2026

## Operating model

Keep work in the right lane.

| Lane | Use it for | Primary reference |
|---|---|---|
| **Journey build** | A concrete experience: entry signal, audience, journey logic, email, release, test, publish, and measurement | This guide and journey build requirements |
| **Platform expansion** | A new capability, unresolved product decision, or architecture investment | Platform analysis parking lot |
| **Decisioning** | Catalog items, eligibility, ranking, offer placements, and reusable offer content | Decisioning quick reference |
| **Localization** | Locale variants and the LocSync to AJO operating loop | LocSync and AJO multilingual guidance |

The journey author owns orchestration configuration. IT owns new unitary events, including schemas, datasets, streaming ingestion, and event configuration. Content owns approved copy and locale QA. Analytics owns the measurement design and CJA interpretation.

## Choose the journey shape from the signal

Do not choose the entry type from the send calendar. Choose it from what makes one person, or many people, eligible.

| If the trigger is | Use this entry shape | Red Hat B2C example | Do not use it when |
|---|---|---|---|
| A scheduled population of people | **Read Audience** | Daily Learn Deep, standing nurture, newsletter | The experience must begin immediately on a person action |
| A person level event | **Unitary event** | Trial started, registration completed, form submitted | Eligibility is only scheduled audience membership |
| A person joining or leaving a **streaming** audience | **Audience Qualification** | Real time lifecycle-stage or abandonment membership change | The audience is batch-evaluated or a scheduled batch send is intended |
| One business condition affecting many people | **Business event plus Read Audience** | Stock, restock, or price-change notice | The trigger is an individual person's behavior |

- Use Read Audience for one-time or recurring batch execution; use **incremental read** only on Read Audience journeys.

- Use Audience Qualification only with a streaming audience when immediate membership-driven entry is required.

- Do **not** configure a batch audience in an Audience Qualification node or exit criterion for a new, draft, or duplicated journey. Adobe blocks publication; use Read Audience for the batch pattern instead.

- Read Audience and Audience Qualification journeys cannot contain a Jump activity or be a Jump target. For nurture-to-transactional handoff, exit the nurture and let the unitary event enter the transactional journey.

## Delivery workflow

### Frame the experience before opening AJO

Record these decisions in the intake or experience-pattern brief:

1. **Objective and release KPI:** What customer outcome ends eligibility?

2. **Catch:** What signal identifies the person or population?

3. **Communication class:** Promotional scheduled nurture, promotional streaming fallout, or transactional.

4. **Audience and exclusions:** Source segment, suppression logic, product or program conflicts, and Marketo coexistence excludes.

5. **Message plan:** Channel, sequence, timing, content owner, and any Decisioning or multilingual requirement.

6. **Measurement:** Send, click, progression, conversion, and the CJA report that will prove the outcome.

7. **Owner approvals:** Journey owner, content approver, data or event owner, deliverability or governance owner, and analytics owner.

If an entry event, profile field, audience, consent state, or reporting dataset does not exist, log that dependency before building.

### Confirm data and identity readiness

Before configuring entry, verify the audience or event is in the intended sandbox and supports the required evaluation method. Confirm the entry identity namespace matches the profile identity. For the documented Red Hat Persons and pilot unitary paths, use **B2B Person (`b2b_person`)**.

Promotional journeys that require it should include the verified marketable gate: `profile.b2b._redhat.marketable == true`. Verify every production personalization field in the AJO Personalization editor; mapping-document candidates are not production-ready tokens. Hand new unitary-event requirements to IT with the business definition, identity, payload condition, sample payload, volume, and latency expectation.

### Configure entry and journey properties

Set the entry activity first, then the global properties: use customer-milestone names, set the journey timezone deliberately, choose re-entrance explicitly, apply relevant Unified Tags, and configure the exit or release design before adding messages.

#### Promotional scheduled nurture

| Setting | Red Hat B2C baseline |
|---|---|
| Entry | Read Audience |
| Audience | Persons audience for the experience pattern, with business exclusions encoded or documented |
| Namespace | `b2b_person` for the documented Persons path |
| Merge policy | Default Timebased unless an approved exception exists |
| Supplemental identifier | Off unless a designed multi-context entrance requires it |
| Schedule | Daily for a standing nurture; one-time only for a true blast |
| Incremental read | On for recurring daily runs, so only net-new members enter |
| Batch timing | Prefer trigger-after-batch-evaluation for batch audiences |
| Starting reading rate | 5,000 profiles per second; plan concurrent sandbox volume |

#### Promotional streaming fallout

| Setting | Red Hat B2C baseline |
|---|---|
| Entry | Audience Qualification |
| Audience | Streaming-evaluated, named audience |
| Qualification behavior | Enter or exit, as defined by the use case |
| Time window | Put it in either the segment or the journey conditions; document which, not both |
| Release | Exit on the conversion signal, such as Trial Started |
| Activation allowance | Allow at least 10 minutes after publishing before relying on entry events |

#### Transactional unitary event

| Setting | Red Hat B2C pilot reference |
|---|---|
| Entry | Unitary event, event-driven, not Read Audience |
| Event configuration | Rule-based event on **B2B Activity v.1** |
| Identity | Namespace `b2b_person`; profile identifier `personKey.sourceKey` |
| Pilot rule | `campaignInteraction_c.offerID` equals the approved campaign offer ID |
| Merge policy and supplemental identifier | Default Timebased and Off |
| Scheduling | No daily schedule and no incremental read |
| Channel rules | Do not apply promotional quiet hours or marketing frequency caps by default |

**Selected fields:** In the unitary event configuration, select the eye icon at the top of the Events page, next to Delete, to reveal all fields included in the event.

Define a new approved rule with IT for each use case; do not reuse a pilot offer ID.

### Build orchestration and release logic

Use a legible canvas: entry → eligibility checks → waits and conditions → actions → end.

For promotional or nurture journeys with a conversion or release KPI, configure **exit criteria** at the journey level. Use a unitary event for a true person-level conversion where one exists; otherwise use a qualifying **streaming** audience. Exit criteria are evaluated throughout the journey and multiple criteria are ORed. Audience-based exits can take about 10 minutes to take effect.

Use Jump only for compatible event-based designs with a deliberately documented dual-activity and termination policy. It is not a substitute for release. The recommended RHEL path is:

```text
Nurture or abandonment journey
  └─ exit when Trial Started occurs

Trial Started unitary event
  └─ enters the transactional Welcome → Expiring Soon → Survey journey
```

Avoid fixed-time waits that release a large population at the same moment unless throughput has been reviewed.

### Add messages and governance

For each action, name the activity for the customer moment it represents. Confirm the selected channel configuration is approved; the message passes rendering, link, unsubscribe or consent, and personalization-fallback QA; and the promotional or transactional rule-set decision is documented.

Promotional messages should use the appropriate channel rule set for frequency capping and quiet hours. Transactional messages are excluded from marketing caps and quiet hours unless CX explicitly approves an exception. If recipient-local time is selected but a profile has no timezone, Adobe does not enforce quiet hours for that recipient.

When using Decisioning, create the catalog, approved items, collections, selection strategy, and email placement before adding a decision policy in content.

### Validate test approve publish

1. **Validate:** Resolve every AJO validation error.

2. **Simulate:** Check audience or event eligibility, branches, personalization, Decisioning, and exits with representative profiles.

3. **Test mode or dry run:** Confirm end-to-end behavior without an unintended production send.

4. **Content QA:** Verify rendering, destinations, tracked links, locale variants, fallback content, and compliance elements.

5. **Data QA:** Confirm identity stitching, marketable gate, entry signal, exit signal, and expected re-entry behavior.

6. **Governance QA:** Confirm the correct rule set, caps, quiet hours, tags, approvals, and channel configuration.

7. **Publish:** Publish only after current validation passes. Publication makes the journey live, read-only, and available for new entrants.

Monitor first live entries, action exclusions, error paths, delivery results, and exit behavior. Investigate silent non-entry through the entry signal, identity namespace, merge policy, marketable gate, and audience evaluation method. Measure outcomes in CJA, not only by whether a journey completed.

## Pre publish checklist

### Strategy and data

- [ ] Experience objective, catch, release KPI, and measurement owner are named.

- [ ] The chosen journey type matches the entry signal.

- [ ] Audience evaluation method is correct: batch for Read Audience; streaming for Audience Qualification.

- [ ] Entry identity namespace and profile identifier are confirmed.

- [ ] Marketable gate is applied when required.

- [ ] All production personalization fields are verified in the AJO editor.

- [ ] New or changed events have an IT owner and tested configuration.

### Journey design

- [ ] Timezone, re-entrance, tags, and activity names are intentional.

- [ ] Promotional recurring journeys use daily schedule and incremental read where appropriate.

- [ ] Promotional journeys with a release KPI have exit criteria.

- [ ] Batch audiences are not used in Audience Qualification or exit criteria.

- [ ] The design does not use Jump in a Read Audience or Audience Qualification journey.

- [ ] Waits and branch fallbacks are tested.

### Messaging governance and release

- [ ] Email or channel configuration, rendering, links, consent elements, and fallback content pass QA.

- [ ] Promotional versus transactional rule-set decision is documented.

- [ ] Content, localization, Decisioning, and deliverability owners approve their portions.

- [ ] AJO validation passes, and simulation plus test mode or dry run passed with representative profiles.

- [ ] CJA reporting has an owner, baseline, and post-launch review date.

- [ ] Live-monitoring owner and rollback or pause contact are known.

## Minimum intake template

```markdown
## Journey request

- Journey name or milestone:
- Business objective:
- Catch, or entry signal:
- Release KPI and exit signal:
- Communication class: promotional scheduled / promotional streaming / transactional
- Recommended journey type:
- Audience or unitary event name:
- Evaluation method: batch / streaming / event ingest
- Identity namespace and identifier:
- Marketable or consent rules:
- Re-entrance policy:
- Sequence, waits, and channels:
- Promotional or transactional channel-rule-set decision:
- Decisioning or multilingual requirement:
- Personalization fields verified in AJO:
- Content owner and approver:
- IT and data dependencies:
- CJA metrics, report, baseline, and analytics owner:
- Test profiles and expected outcomes:
- Launch owner, monitoring window, and pause contact:
```

## Adobe Experience League references

- [Journey types choose the right one](https://experienceleague.adobe.com/en/docs/journey-optimizer/using/orchestrate-journeys/about-journey-building/journey-types-selection)

- [Profile entry management](https://experienceleague.adobe.com/en/docs/journey-optimizer/using/orchestrate-journeys/manage-journey/entry-management)

- [Audience Qualification events](https://experienceleague.adobe.com/en/docs/journey-optimizer/using/orchestrate-journeys/about-journey-building/audience-qualification-events)

- [Journey properties and exit criteria](https://experienceleague.adobe.com/en/docs/journey-optimizer/using/orchestrate-journeys/create-journey/journey-properties)

- [Publish the journey](https://experienceleague.adobe.com/en/docs/journey-optimizer/using/orchestrate-journeys/create-journey/publish-journey)

- [Work with rule sets](https://experienceleague.adobe.com/en/docs/journey-optimizer/using/conflict-prioritization/capping-rules/rule-sets)

