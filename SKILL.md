---
name: oktoeight-fast-method
description: Apply the FAST Method to test whether a meeting is needed and to validate and prepare decision meetings for 3 to 7 people, including attendee filtering, Decider, pre-read, duration, cost, Silent Start, output, owner, deadline, and refusal alternatives. Use when a group must make one Yes/No decision or choose between named options.
---

# FAST Method

## Invocation and scope

Use this skill when a user asks to validate, prepare, schedule, or draft a decision meeting for 3 to 7 people. Apply FAST only when the group must make or support one Yes/No decision or choose between named options, and one named attendee, the Decider, makes the decision. FAST stands for Filter, Agenda, Shorten, and Take Action.

FAST uses written work first. A meeting is appropriate only when the group must make the defined decision synchronously.

Do not apply FAST to:

- 1:1 meetings
- social meetings
- creative workshops
- exploratory discussions without a defined decision

For a 1:1, social meeting, or creative workshop, state that FAST does not govern the activity and recommend a format that fits it.

## Required inputs

Collect these fields before producing the final meeting record:

1. **Title**: the meeting title.
2. **Decision**: one Yes/No question or one choice between named options.
3. **Currency**: one clear currency code for all attendee hourly rates and the meeting cost. Do not default the currency.
4. **Attendees**: 3 to 7 essential attendees, including the Decider. Record each person's name, role, and hourly rate in the declared currency. Name one attendee as the **Decider**, who makes the decision after hearing the others.
5. **Duration**: use 15 minutes by default. A conflict-resolution meeting or complex decision can use up to 30 minutes.
6. **Pre-read**: a substantive summary or a link to substantive content that attendees can read within the Silent Start. It must include the relevant facts, options, trade-offs, and recommendation so an attendee can understand the decision without a spoken briefing.
7. **Output**: the concrete artifact or recorded action that the meeting will produce. It records the decision and its reason.
8. **Owner**: one named person responsible for the output.
9. **Deadline**: the output deadline. Include the time when it matters.

Ask for missing information that cannot be derived from the request. Do not invent attendee names, roles, a Decider, outputs, owners, deadlines, pre-read content, a currency, an hourly-rate estimate, or an estimate's basis. If an hourly rate is unknown, require a documented estimate in the declared currency. Label the rate as an estimate and state its basis.

## Cost calculation

Use this formula exactly:

`Cost = (Duration / 60) × sum of attendee hourly rates`

Calculate the cost as follows:

1. Confirm that one clear currency code is declared for all attendee hourly rates and the meeting cost. Do not default the currency.
2. For an unknown hourly rate, require a documented estimate in the declared currency. Label the rate as an estimate and state its basis. Do not invent the estimate or its basis.
3. Add all attendee hourly rates.
4. Divide the duration in minutes by 60.
5. Multiply the duration fraction by the rate total.
6. Show the calculation and the total with the declared currency code in the meeting record.

This example uses USD for illustration. USD is not the default. FAST accepts any clearly declared currency when all attendee rates and the meeting cost use it consistently. The 160 USD/hour rate is an estimate based on Finance's loaded hourly cost for the Security Lead job level.

```text
(15 / 60) × (180 + 160 + 150 + 130)
= 0.25 × 620
= 155 USD
```

The cost is the price of the meeting, not the price of the decision's subject.

## Silent Start

If anyone has not read the pre-read, allocate the first 30% of the meeting to silent reading. Calculate the Silent Start as:

`Silent Start minutes = Duration × 0.30`

Nobody talks until everyone has read the pre-read. For a 15-minute meeting, the Silent Start is 4.5 minutes.

## Decision rule

The Decider decides after hearing the attendees. Do not put the decision to a vote or wait for consensus. Attendees who disagree say so, then commit to the decision. If a missing fact prevents the decision, follow the last step of the Procedure.

## Procedure

1. Confirm that FAST governs the request and apply the conditional routing rules when another method is a better match.
2. Write the decision as one Yes/No question or one choice between named options.
3. Check the pre-read. It must contain enough information to decide, including the relevant facts, options, trade-offs, and recommendation, and attendees must be able to read it within the Silent Start.
4. Declare one clear currency code for all attendee hourly rates and the meeting cost. Do not default the currency.
5. Select only the essential attendees. Include 3 to 7 people, name one of them as the Decider, and record each name, role, and hourly rate in the declared currency. For an unknown rate, require a documented estimate with its basis. Label the rate as an estimate. Do not invent it.
6. Set the duration to 15 minutes unless conflict resolution or a complex decision requires more time. Never exceed 30 minutes. If more time is needed, split the decision or require more asynchronous preparation.
7. Calculate the meeting cost in the declared currency as specified in Cost calculation.
8. Define the concrete output, one owner, and a deadline before any invitation is sent. The output records the decision and its reason.
9. Run every refusal check. If one or more checks fail, follow the refusal behavior instead of producing the meeting record.
10. If all checks pass, produce exactly one complete meeting record in the output format below.
11. At the meeting start, ask whether everyone has read the pre-read. If anyone has not, stop talking and use the first 30% of the meeting for silent reading. Resume only when everyone has read it.
12. The Decider makes the stated decision after hearing the attendees. Record the decision and its reason in the output. If a missing fact prevents the decision, record in the output the missing fact, who supplies it in writing and by when, and when the Decider will decide in writing. Do not book another meeting on the same pre-read. Confirm the output owner and deadline before the meeting ends.

## Refusal behavior

Do not schedule the meeting or finalize the meeting record when any of these conditions apply:

| Condition | Required asynchronous alternative |
| --- | --- |
| The goal is to discuss, align, sync, explore, or brainstorm. | Write the open question, collect comments, and narrow the work to one Yes/No or named-option decision. |
| The group can make the decision in writing. | Circulate the pre-read and record the decision in writing. |
| The pre-read is absent, cannot be read within the Silent Start, or does not contain enough information to decide. | Prepare and circulate a short pre-read with the facts, options, trade-offs, and recommendation before booking time. |
| The currency is missing. | Declare one clear currency code for all attendee hourly rates and the meeting cost. |
| An attendee hourly rate or the meeting cost does not use the declared currency. | Restate every rate and the meeting cost in the declared currency before finalizing the record. |
| An hourly rate is unknown and has no documented estimate with its basis. | Obtain an estimate in the declared currency, label it as an estimate, and record its basis. |
| The cost is missing. | Record the rates and calculate the cost in the declared currency. |
| The output is discussion notes. | Define the decision record or other concrete artifact that the meeting must produce. |
| The Decider, owner, or deadline is missing, or the Decider is not an attendee. | Name one attendee as the Decider, and record the owner and deadline in writing before sending the invitation. |
| More than 7 attendees are required. | Collect wider input in writing, then limit the decision meeting to the essential 3 to 7 people. |
| The decision needs more than 30 minutes. | Split it into smaller decisions or do more asynchronous preparation. |

When refusing, state each failed condition and its asynchronous alternative. Do not return a partial meeting record as if the meeting were ready. The user can supply corrected inputs and run FAST again.

## Output contract

When all conditions pass, return one complete record in this format:

```text
Title: [meeting title]
Decision: [one Yes/No question or choice between named options]
Currency: [one clear currency code for all attendee rates and the meeting cost]
Attendees:
- [name] | [role] | [hourly rate in the declared currency; label an estimate and state its basis]
Decider: [one named attendee who decides after hearing the others]
Duration: [minutes]
Cost: [calculation and total in the declared currency]
Pre-read: [substantive summary or link to substantive content]
Silent Start: [first 30% and calculated minutes for silent reading if anyone has not read; no talking until all have read]
Output: [concrete artifact or recorded action that records the decision and its reason]
Owner: [one named person]
Deadline: [date, and time of day when it matters]
```

Do not replace required fields with placeholders in the final record. Do not claim the meeting is ready until the decision, attendee count, Decider, declared currency, hourly rates, duration, cost, substantive pre-read, output, owner, and deadline all pass the checks.

## Conditional routing

FAST is complete without any other skill. Never require a sibling skill to prepare a FAST meeting record.

Route work to another installed Oktoeight skill only when its method fits the user's need better:

- If the user needs to structure a help, approval, or decision request because a concrete blocker exists, use `oktoeight-case-method`.
- If the user needs to scope, score, or prioritize a proposed project, use `oktoeight-core-method`.

If the better-fitting skill is not installed, do not pretend to run it or invent its output. Complete the FAST work that is in scope. Otherwise, explain why FAST does not apply and name the better-fitting method.
