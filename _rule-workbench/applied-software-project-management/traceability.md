# OBEY Applied Software Project Management by Andrew Stellman and Jennifer Greene

Canonical full source: [full.md](full.md)

## Compression decisions

- Built under the current `PROCESS.md`. `full.md` resolves to `../../applied-software-project-management/applied-software-project-management.md`; the canonical full source is not edited here.
- The book's central thesis is process-level rather than code-level: transparency ("Tell Everyone the Truth All the Time"), planning and estimating with the people who do the work, and "Review Everything, Test Everything." This thesis is preserved verbatim in `mini.md` and `nano.md` so the rule set still reads as this book.
- No `PROCESS.md` update was needed; the existing process already requires retaining book-thesis, decision-changing, conflict-resolving, and commonly missed micro-decision rules.
- `mini.md` keeps the five core principles compressed into operational rules plus the per-discipline decisions (planning, estimation, scheduling, reviews, requirements, testing, management, outsourcing, process improvement).
- `nano.md` keeps only the smallest always-on reminders that block the book's named failure modes: hiding reality, fiction schedules, estimate abuse, testing as an afterthought, and buffer games.
- No retained rule is treated as `default`; none was omitted on the basis that target agents reliably follow it without prompting.

## Mini mapping

Decision rules:

- `M1` Tell everyone the truth all the time; never hide a slip. Source: `The Five Core Principles` (Tell Everyone the Truth), `Forbidden Patterns` (Hiding Reality).
- `M2` Understand needs and write a reviewed vision and scope document before building. Source: `Project Planning Rules`, `Vision and Scope Document`.
- `M3` Keep excluded features in a "will not be developed" list. Source: `Vision and Scope Document`.
- `M4` Estimate with the doers; an estimate is an opinion of effort, not a prediction; record assumptions. Source: `Estimation Rules`.
- `M5` Resolve estimate disagreement by surfacing assumptions; never pad or fixed-ratio-cut. Source: `Estimation Rules`, `Forbidden Patterns` (Estimate Abuse).
- `M6` Build the schedule from WBS, effort estimates, and resources; no over-allocation. Source: `Project Schedule Rules`.
- `M7` Distinguish effort from duration, account for shared-task overhead, watch the critical path. Source: `Project Schedule Rules`.
- `M8` Use a risk plan with scheduled mitigation instead of slack or hidden buffers. Source: `Risk Plan`, `Project Schedule Rules`, `Forbidden Patterns` (Buffer and Slack Games).
- `M9` Review everything and test everything; reviews earn informed commitment. Source: `The Five Core Principles` (Review Everything), `Reviews and Inspections Rules`.
- `M10` Match the review type to the work and audience. Source: `Reviews and Inspections Rules`.
- `M11` Run code reviews on the riskiest sample, with a reader, focused on detecting defects. Source: `Code Reviews and Pair Programming`.
- `M12` Capture requirements as use cases and an SRS before design; no internals or UI in use cases. Source: `Software Requirements Rules`, `Use Cases`.
- `M13` Treat the SRS as the source for design, code, and tests; re-iterate on defects; last iteration is an inspection. Source: `Software Requirements Specification`.
- `M14` Route every change through a change control board. Source: `Change Control`.
- `M15` Define quality as conformance to requirements; plan testing early; separate test environment. Source: `Software Testing Rules`.
- `M16` Write repeatable single-purpose test cases with base states; regression before done. Source: `Software Testing Rules`.
- `M17` Stakeholders triage defects and make an informed release decision. Source: `Software Testing Rules`.
- `M18` Grant authority matching accountability; keep work products public; decide from guidelines. Source: `Management and Leadership Rules`.
- `M19` Present options backed by evidence instead of agreeing to an unrealistic schedule. Source: `Management and Leadership Rules`.
- `M20` Select the techniques the project needs. Source: `Primary Directive`, `The Five Core Principles` (Doing the Project Right Is Most Efficient).
- `M29` Do not fabricate a human meeting, board, sign-off, estimate, or staffing decision; surface the need instead. Source: `Process Script Rules`, `Management and Leadership Rules`.

Trigger rules:

- `M21` Taking over a project: rebuild the vision and scope document. Source: `Project Planning Rules`.
- `M22` Date misses a need: reallocate, then add resources, then revisit assumptions, last resort phased release. Source: `Project Schedule Rules`.
- `M23` Introducing a practice: add explicit schedule tasks. Source: `Project Schedule Rules`.
- `M24` Genuine disagreement: decide with explained reasoning. Source: `Management and Leadership Rules`.
- `M25` Unrealistic deadline: be honest, present alternatives. Source: `Management and Leadership Rules`, `Forbidden Patterns` (Fiction Schedules).
- `M26` Schedule pressure: cut scope through change control, never testing or reviews. Source: `Software Testing Rules`, `The Five Core Principles`.
- `M27` Outsourcing: own estimation, schedule, and quality; review before milestones. Source: `Outsourced Project Rules`.
- `M28` Process models: meet goals, never game an assessment. Source: `Process Improvement Rules`.

## Nano mapping

- `N1` Tell the truth; never hide a slip. Source: `The Five Core Principles`, `Forbidden Patterns`.
- `N2` Reviewed vision and scope before building. Source: `Project Planning Rules`.
- `N3` Estimate with the doers; record assumptions; no padding or fixed-ratio cuts. Source: `Estimation Rules`.
- `N4` Schedule from WBS, effort, and resources; no over-allocation; effort is not duration. Source: `Project Schedule Rules`.
- `N5` Risk plan with scheduled mitigation, not slack or buffers. Source: `Risk Plan`.
- `N6` Review everything and test everything with the right type. Source: `Reviews and Inspections Rules`.
- `N7` Use cases and SRS before design; change control for every change. Source: `Software Requirements Rules`.
- `N8` Quality is conformance to requirements; test early; separate environment. Source: `Software Testing Rules`.
- `N9` Stakeholders triage and decide release. Source: `Software Testing Rules`.
- `N10` Authority matches accountability; public work products; decide from guidelines. Source: `Management and Leadership Rules`.
- `N11` Apply only the techniques the project needs. Source: `Primary Directive`.
- `N16` Surface, do not fabricate, a human meeting, board, or sign-off you cannot perform. Source: `Process Script Rules`.
- `N12` Slip: adjust resources or assumptions, then cut scope, never testing or reviews. Source: `Project Schedule Rules`, `Software Testing Rules`.
- `N13` Unrealistic deadline: present options, do not just agree. Source: `Management and Leadership Rules`.
- `N14` New practice: add explicit schedule tasks. Source: `Project Schedule Rules`.
- `N15` Outsourcing: own estimation, schedule, and quality. Source: `Outsourced Project Rules`.

## Section coverage review

- `Purpose`, `Primary Directive`, `The Five Core Principles`: kept directly in `mini.md` and `nano.md` (M1, M9, M20; N1, N6, N11).
- `Process Script Rules`: merged into the diagnose-and-select bias (M20); detail intentionally lost from compressed versions, preserved in `full.md`.
- `Project Planning Rules`, `Vision and Scope Document`, `Project Plan`, `Risk Plan`: kept (M2, M3, M8, M21).
- `Estimation Rules`, `Wideband Delphi`: kept as M4, M5; the detailed Delphi script is intentionally lost from compressed versions, preserved in `full.md`.
- `Project Schedule Rules`: kept (M6, M7, M22, M23); earned-value and baseline detail preserved only in `full.md`.
- `Reviews and Inspections Rules`, `Inspections`, `Code Reviews and Pair Programming`, `Review Anti-Patterns`: kept (M9, M10, M11); full inspection script preserved only in `full.md`.
- `Software Requirements Rules`, `Use Cases`, `Software Requirements Specification`, `Change Control`: kept (M12, M13, M14).
- `Elicitation`: interview and observation technique intentionally lost from the compressed versions and preserved only in `full.md`; the requirements-before-design effect survives in M12 and M13.
- `Design and Programming Rules`: merged into review/test discipline (M9, M16) and refactoring-with-tests; version-control detail preserved only in `full.md`.
- `Software Testing Rules`, `Metrics and Postmortems`: kept (M15, M16, M17, M26).
- `Management and Leadership Rules`: kept (M18, M19, M24).
- `Organizational Change Rules`: merged into M23/M25; pilot-and-measure detail preserved only in `full.md`.
- `Outsourced Project Rules`: kept (M27).
- `Process Improvement Rules`: kept (M28).
- `Forbidden Patterns`, `Review Checklist`, `Final Instruction`: kept as the compressed checklists and bias lines.
