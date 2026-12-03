# CX Enterprise Coworker Use Cases

> Source Space page: [CX Enterprise Coworker Use Cases](https://chatgpt.com/space/page_dbe7a2f6b28c819186c7ca48e9516f20)

CX Enterprise Coworker can take repetitive inspection, analysis, and draft-planning work out of the team’s campaign workflow while people retain ownership of judgment, approvals, activation, publishing, sending, exports, and material data changes. Start with a small, measurable set of read-only use cases; introduce approved write actions only after access, auditability, and success criteria are proven.

# How to use this page

Use a use case when its input data is available, the named system is enabled for the team, and a human owner can verify the outcome. Treat Coworker findings as evidence to review, not an automatic production decision.

For each run, record the prompt, source objects reviewed, finding, owner, decision, and follow-up. Use **Ask** for inspection and explanation. Use **Plan mode** for any request to create, change, publish, activate, send, export, or update work.

# Start here

## 1 Audience readiness review

**Scenario:** A campaign owner wants to use a new or changed audience for a nurture, promotion, or journey.

**What Coworker can do:** Explain audience logic in plain language; identify similar or overlapping audiences; surface eligibility, suppression, and data-quality questions; and prepare a review summary.

**Inputs:** Audience name or ID, target market, exclusions and suppressions, sandbox, campaign objective, and any known overlap concerns.

**Human check:** The audience owner confirms logic, size, identity namespace, consent and suppression treatment before publication.

**Prompt:** “Review audience [name] for [campaign]. Explain its logic, identify overlapping audiences and suppression or eligibility risks, and list the evidence I need to verify. Do not publish or export anything.”

## 2 Campaign intake to draft plan

**Scenario:** An approved brief needs a workable plan before build begins.

**What Coworker can do:** Turn the brief into a proposed milestone plan, identify missing decisions, dependencies, owners, approvals, and measurement requirements.

**Inputs:** Approved brief, target launch date, offer, audience hypothesis, channel plan, team roles, and success measure.

**Human check:** The campaign lead approves the plan before any Workfront creation or updates.

**Prompt:** “Turn this approved brief into a draft delivery plan. Flag missing owners, dependencies, approval gates, audience assumptions, and measurement requirements. Do not create or update work.”

## 3 Journey readiness and pre launch QA

**Scenario:** An AJO B2C journey or Marketo program is approaching launch.

**What Coworker can do:** Check for audience and schedule conflicts, review configuration hygiene, highlight unassigned approvals, and summarize fallout or likely execution risks. Adobe’s Journey Analyze capabilities include conflict, fallout, anomaly, custom-action-error, and hygiene analysis. [Adobe Journey Optimizer Coworker skills](https://experienceleague.adobe.com/en/docs/journey-optimizer/using/orchestrate-journeys/journeys-coworker-skills)

**Inputs:** Journey or program name, sandbox, intended start and end window, target audience, channel, caps and exclusions, named approval owner, and coexistence rules.

**Human check:** The journey owner verifies each finding in AJO or Marketo and makes the go or no-go decision. No activation or publish action is automatic.

**Prompt:** “Run a read-only pre-launch review for [journey]. Check audience and schedule conflicts, caps and exclusions, configuration hygiene, named approval gates, and likely fallout risks. Return a clear pass, block, or inconclusive result with the smallest next action.”

## 4 Draft and simulate a B2C journey

**Scenario:** A team has an approved brief or flowchart and needs a first journey design.

**What Coworker can do:** Create a structured journey draft from natural language or an uploaded flowchart; it can also help validate journey logic through simulation where enabled. Coworker journey creation requires appropriate Journey, Segment, event, data-source, and action permissions. [Adobe guidance](https://experienceleague.adobe.com/en/docs/journey-optimizer/using/orchestrate-journeys/journeys-coworker-skills)

**Inputs:** Objective, audience, entry criteria, channels, timing, branches, exits, events, data sources, actions, and approval status.

**Human check:** A journey author validates each node, timing rule, consent condition, data dependency, and message before activation.

**Prompt:** “Create a draft only for [use case] from this brief. Show the audience entry, events, waits, branches, exits, channel actions, and open assumptions. Do not publish, activate, or send.”

## 5 Live journey operations and incident triage

**Scenario:** Entries, exits, sends, or a custom action behave unexpectedly after launch.

**What Coworker can do:** Analyze journey fallout, investigate confirmed anomalies against historical patterns, trace a published profile path, and review custom-action error patterns. Profile trace is read-only and applies to published journeys; use Journey Analyze for fallout, anomalies, and custom-action trends. [Adobe limitations and use cases](https://experienceleague.adobe.com/en/docs/journey-optimizer/using/orchestrate-journeys/journeys-coworker-skills)

**Inputs:** Journey name and version, time window, observed symptom, expected behavior, node or action name, and relevant profile ID only when appropriate.

**Human check:** The operational owner verifies root-cause evidence before changing a journey, source system, or message.

**Prompt:** “Investigate why [entries/exits/sends/custom action] changed for [journey] during [time window]. Show the evidence checked, what was found, the most likely cause, confidence, owner, and recommended next step. Do not change the journey.”

## 6 Weekly performance readout

**Scenario:** The team needs one evidence-based view of campaign and journey performance.

**What Coworker can do:** Produce a weekly summary across AJO, web, Marketo, and CJA; highlight anomalies, funnel fallout, and questions for optimization.

**Inputs:** Approved CJA data view, date range, journey or program list, KPI definitions, baseline or comparison period, and known campaign changes.

**Human check:** The analytics owner validates material numbers in Analysis Workspace and distinguishes evidence from hypotheses.

**Prompt:** “Create a weekly readout for [journeys/programs] for [date range] using [approved CJA view]. Compare with [prior period or baseline], explain changes using evidence, flag data-quality limits, and recommend three owner-specific next actions.”

## 7 B2B account nurture advisor

**Scenario:** A B2B team needs a human-reviewed account-level next-best-action brief.

**What Coworker can do:** Summarize trusted buying-group, account, persona, intent, and opportunity signals and propose a follow-up hypothesis. This is a later-phase use case because it depends on trustworthy identity, XDM mappings, permissions, and enabled B2B capabilities.

**Inputs:** Account or buying group, agreed signal definitions, source systems, date window, campaign history, and authorized user access.

**Human check:** A seller or marketer reviews the recommendation before action; it does not update accounts, audiences, journeys, or opportunities.

**Prompt:** “Summarize the approved signals for [account or buying group] and propose a human-reviewed nurture or follow-up hypothesis. Cite each source signal, identify missing data, and do not create or update any records.”

# Adoption path

**Phase 1 — inspect and standardize:** Audience readiness, campaign intake drafts, pre-launch QA, and weekly performance readouts. Measure time saved, issues caught before activation, accuracy of findings, and human override rate.

**Phase 2 — guided build:** Draft B2C journeys from approved briefs, simulate logic where enabled, and support Marketo–AJO coexistence reviews. Keep activation and publishing under a human approval gate.

**Phase 3 — B2B orchestration:** Add account and buying-group recommendations after intent taxonomy, identity, mappings, permissions, and enablement are verified.

# Operating rules

- Prefer narrow, repeatable workflows over broad “run the campaign” requests.

- State the organization, sandbox, data view, date range, and object name in every operational prompt.

- Ask Coworker to expose the evidence it used and label unknowns as inconclusive.

- Verify load-bearing numbers and configuration findings in the source product.

- Keep reusable prompts and verified workflow steps in team Git; review them when configurations or governance rules change.

- Confirm availability and permissions with Adobe before committing a workflow to the team’s operating model. Coworker respects product permissions, and feature availability can vary by organization. [Adobe Coworker overview](https://experienceleague.adobe.com/en/docs/journey-optimizer/using/get-started/ai-features)

# Related context

This page is informed by the [Coworker Workshop Discussion and Decision Board](https://chatgpt.com/space/page_9e76cff487d0819180fd47d52b51101e), which established the phased approach, approval guardrails, and pilot measures. It also aligns the team’s AJO B2C configuration work with current Adobe Experience League guidance.

