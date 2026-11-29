# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/), and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [1.3.1] - 2026-11-29

### Changed
- The framework table now shows each step name with a bold initial (**F**ilter) instead of "F — Filter".
- The README and the Agent Skill now say what FAST stands for, as the CORE Method does.

## [1.3.0] - 2026-11-28

To upgrade a 1.2.0 record, apply the requirements below.

### Added
- A required Decider in the record: one attendee who decides after hearing the others. The decision is not put to a vote or left to consensus, and attendees who disagree say so, then commit.
- A rule for a meeting where a missing fact prevents the decision: record the missing fact, who supplies it in writing and by when, and when the Decider will decide in writing. Do not book another meeting on the same pre-read.
- Refusal conditions for a missing Decider, a Decider who is not an attendee, and a pre-read that cannot be read within the Silent Start.

### Changed
- The output now records the decision and its reason.
- The worked example names Amina Solberg as the Decider.

## [1.2.0] - 2026-11-28

The CORE, CASE, and FAST Methods now share one version number. This release replaces v2.0.0, which was withdrawn, and includes its changes.

### Added
- A refusal condition for a decision the group can make in writing. The asynchronous alternative is to circulate the pre-read and record the decision in writing.
- The worked example's pre-read now states why written review did not settle the choice.

### Changed
- Made attendee hourly rates and meeting costs currency-neutral. This breaking change requires one declared currency code throughout and removes the 1,500 NOK/hour fallback.
- Required a documented estimate and its basis when an attendee's hourly rate is unknown. FAST now refuses finalization when the currency is missing, a rate or meeting cost does not use the declared currency, or an unknown rate has no documented estimate and basis.
- Replaced the NOK worked example with realistic USD values. USD is illustrative, not a default.
- Moved the Cost calculation and Silent Start sections before the Procedure in the Agent Skill, as CORE and CASE define their rules before their procedures.
- The README record template now matches the Agent Skill: it gives a Title placeholder and asks for the calculated Silent Start minutes.
- The Deadline placeholder no longer reads as optional.
- The Agent Skill description now says that FAST tests whether a meeting is needed, and the README states, as the skill does, that a meeting is for a decision the group must make synchronously.
- The framework labels use the same `F — Filter` form as CASE.
- Aligned the Related methods, Conditional routing, License, and Contributing wording with the CORE and CASE Methods.
- Contribution rules now require `SKILL.md` to match the README.

### Fixed
- The worked example's Atlas contract now runs until 31 October 2026, so it covers the Beacon migration that finishes on 20 October 2026.
- The worked example now offers two viable options: Atlas can meet the single sign-on requirement through an identity gateway, and Beacon supports it directly without that extra system.

## [1.1.0] - 2026-08-29

### Added
- Added a standalone Agent Skill for applying the FAST Method in Agent Skills-compatible clients.

## [1.0.0] - 2026-08-29

### Changed
- Replaced the prior explanatory material with executable rules for decision meetings of 3 to 7 people.
- Defined one complete meeting record with a decision, attendee roles and rates, duration, cost, pre-read, silent start, output, owner, and deadline.
- Set a 15-minute default and a 30-minute maximum for conflict resolution or a complex decision.
- Added refusal conditions and asynchronous alternatives for meetings that are not ready for a decision.
- Added a complete NOK example with visible cost arithmetic, an unknown-rate default, and a self-contained pre-read.

## [0.2.0] - 2026-01-04

### Added
- Responsibility Model table to Operating Logic.
- "Status Update" comparison to the Alternatives table.
- Abbreviations (PO, RFC) to the Abbreviations list.

### Changed
- Updated Copyright year to 2026 in LICENSE.
- Updated CONTRIBUTING.md to align with Oktoeight standards and FAST specifics.
- Refined Core Philosophy: Removed "Essential over Inclusive" tenet to align with the "Power of Three".
- Simplified "Focus" descriptions in the Attribute Table to Key-Noun format.
- Reorganized document structure: Moved "Integrity Check" and "Where is the Discussion?" sections.
- Renamed "Data Structure" section to "The FAST Data Object".
- Expanded acronyms in examples (RFC, PO) for clarity.

## [0.1.0] - 2026-01-03

### Added
- Initial release of the FAST Method documentation.
- Core Philosophy section defining meetings as the "Last Resort" and establishing the four Immutable Tenets.
- "Why FAST?" section comparing the method to traditional meetings and alternative frameworks.
- The FAST Framework breakdown: Filter (The Who), Agenda (The What), Shorten (The When), Take Action (The Output).
- "Mechanics: The FAST Ticket" section detailing calendar invite requirements (Goal, Cost, Pre-read, Output).
- Integrity Check guidelines for meeting organizers.
- "Where is the Discussion?" section defining the separation of written discussion and synchronous conflict resolution.
- Implementation examples for Software and Hardware contexts.
- Common Questions section addressing exclusion, silent starts, and general discussion.
- Abbreviations section.

[Unreleased]: https://github.com/oktoeight-com/oktoeight-fast-method/compare/v1.3.1...HEAD
[1.3.1]: https://github.com/oktoeight-com/oktoeight-fast-method/compare/v1.3.0...v1.3.1
[1.3.0]: https://github.com/oktoeight-com/oktoeight-fast-method/compare/v1.2.0...v1.3.0
[1.2.0]: https://github.com/oktoeight-com/oktoeight-fast-method/compare/v1.1.0...v1.2.0
[1.1.0]: https://github.com/oktoeight-com/oktoeight-fast-method/compare/v1.0.0...v1.1.0
[1.0.0]: https://github.com/oktoeight-com/oktoeight-fast-method/compare/v0.2.0...v1.0.0
[0.2.0]: https://github.com/oktoeight-com/oktoeight-fast-method/compare/v0.1.0...v0.2.0
[0.1.0]: https://github.com/oktoeight-com/oktoeight-fast-method/releases/tag/v0.1.0
