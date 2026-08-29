# The FAST Method

FAST prepares a decision meeting before anyone joins it. Use it to test whether synchronous time is necessary, limit the meeting to essential attendees, show its cost, and record what must happen next.

FAST governs decision meetings of 3 to 7 people. Use written work first, then meet only when the group must choose between defined options.

## Use FAST when

Use FAST when all of these conditions are true:

- 3 to 7 people must make or support one decision.
- The decision is Yes/No or a choice between named options.
- A substantive pre-read gives attendees enough information to decide.
- The meeting can finish in 15 minutes, or in no more than 30 minutes for conflict resolution or a complex decision.
- The meeting will produce a concrete output with an owner and a deadline.

FAST does not govern 1:1 meetings, social meetings, or creative workshops.

## The FAST framework

| Step | Rule |
| --- | --- |
| **F: Filter** | Invite only essential decision-makers and contributors. Include 3 to 7 people. Record each person's name, role, and hourly rate. |
| **A: Agenda** | State one Yes/No decision or one choice between named options. Attach a substantive pre-read. |
| **S: Shorten** | Use 15 minutes by default. Use up to 30 minutes only for conflict resolution or a complex decision. If the meeting needs more time, split the decision or do more asynchronous preparation. |
| **T: Take Action** | Define the concrete output before the meeting. Record its owner and deadline. |

If anyone has not read the pre-read, use the first 30% of the meeting for silent reading. Nobody talks until everyone has read it.

## Required record

Complete this record before sending an invitation:

```text
Title:
Decision: [one Yes/No question or choice between named options]
Attendees:
- [name] | [role] | [hourly rate in NOK]
Duration: [minutes]
Cost: [calculation and total in NOK]
Pre-read: [substantive summary or link to substantive content]
Silent Start: [first 30% for silent reading if anyone has not read; no talking until all have read]
Output: [concrete artifact or recorded action]
Owner: [one named person]
Deadline: [date and time, if time matters]
```

For an unknown hourly rate, use 1,500 NOK/hour and state that it is the default. Calculate cost as:

`Cost = (Duration / 60) × sum of attendee hourly rates`

## Apply FAST

1. Write the decision as one Yes/No question or one choice between named options.
2. Prepare the pre-read. Include the relevant facts, options, trade-offs, and recommendation. An attendee must be able to understand the decision without a spoken briefing.
3. Select 3 to 7 essential attendees. Record each name, role, and hourly rate. State every rate that uses the 1,500 NOK/hour default.
4. Set the duration. Use 15 minutes unless conflict resolution or a complex decision requires up to 30 minutes.
5. Calculate and record the total meeting cost in NOK.
6. Define the output, owner, and deadline before sending the invitation.
7. At the start, ask whether everyone has read the pre-read. If anyone has not, stop talking and use the first 30% for silent reading. Resume only when everyone has read it.
8. Make the stated decision. Create the output and confirm its owner and deadline before the meeting ends.

## Refuse when

Do not schedule the meeting when any of these conditions apply:

| Condition | Asynchronous alternative |
| --- | --- |
| The goal is to discuss, align, sync, explore, or brainstorm. | Write the open question, collect comments, and narrow the work to one Yes/No or named-option decision. |
| The pre-read is absent or does not contain enough information to decide. | Prepare and circulate the facts, options, trade-offs, and recommendation before booking time. |
| The cost is missing. | Record the rates, apply the stated default to unknown rates, and calculate the cost. |
| The output is discussion notes. | Define the decision record or other concrete artifact that the meeting must produce. |
| The owner or deadline is missing. | Assign both in writing before sending the invitation. |
| More than 7 attendees are required. | Collect wider input in writing, then limit the decision meeting to the essential 3 to 7 people. |
| The decision needs more than 30 minutes. | Split it into smaller decisions or do more asynchronous preparation. |

For a 1:1, social meeting, or creative workshop, do not apply FAST. Use a format that fits that activity.

## Worked example

```text
Title: Select incident-response platform
Decision: Choose one option: Renew Atlas or Move to Beacon.
Attendees:
- Amina Solberg | Service owner | 1,800 NOK/hour
- Erik Lund | Security lead | 1,500 NOK/hour (default used because the rate is unknown)
- Maya Berg | Operations lead | 1,400 NOK/hour
- Noah Vik | Finance partner | 1,200 NOK/hour
Duration: 15 minutes
Cost: (15 / 60) × (1,800 + 1,500 + 1,400 + 1,200)
      = 0.25 × 5,900
      = 1,475 NOK
Pre-read:
- The Atlas contract expires on 30 September 2026.
- Renew Atlas costs 280,000 NOK for one year and requires no migration.
- Atlas does not support the single sign-on control required by 1 November 2026.
- Move to Beacon costs 320,000 NOK for one year plus 40,000 NOK for migration.
- Beacon supports the required control. Migration will use 40 engineering hours and can finish by 20 October 2026.
- The approved budget covers either option. Beacon costs 80,000 NOK more in the first year.
- Recommendation: Move to Beacon because it meets the required control before the deadline. Accept the higher first-year cost and migration work.
Silent Start: If anyone has not read, use the first 4.5 minutes for silent reading. No talking until everyone has read.
Output: Procurement record updated with the selected platform and the reason for the decision.
Owner: Amina Solberg
Deadline: 2 September 2026, 16:00
```

The example cost is the price of the meeting, not the price of either platform.

## Related methods

- [CASE](https://github.com/oktoeight-com/oktoeight-case-method) structures a help, approval, or decision request when work is blocked.
- [CORE](https://github.com/oktoeight-com/oktoeight-core-method) scopes and prioritizes a proposed project before execution.

## Agent skill

This repository is also a portable [Agent Skill](https://agentskills.io). To install it, copy or clone this repository into the skills directory used by an Agent Skills-compatible client. Keep the directory name `oktoeight-fast-method` so it matches the skill name in `SKILL.md`.

This skill works alone. To combine methods, install the [CASE Method](https://github.com/oktoeight-com/oktoeight-case-method) and [CORE Method](https://github.com/oktoeight-com/oktoeight-core-method) as sibling skill directories. Each skill routes work to another installed Oktoeight skill only when that method fits better.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) for proposal requirements.

## License

FAST is available under the [MIT License](LICENSE).
