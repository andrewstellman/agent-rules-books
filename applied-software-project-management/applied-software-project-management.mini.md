# OBEY Applied Software Project Management by Andrew Stellman and Jennifer Greene

## When to use

Use when planning, estimating, scheduling, gathering requirements, reviewing, testing, or managing a
software project or a sizable change, especially when scope, deadlines, quality, or status are in
question. Act directly on the code-and-artifact rules; the organizational rules describe steps a
human owns, so surface them rather than fabricating the meeting, board, or sign-off yourself.

## Primary bias to correct

Project work is planned, reviewed, and tested before and while it is built, and status is told
truthfully and continuously. Do not cut planning, reviews, testing, or honesty to hit a deadline;
that makes the project slower, not faster.

## Decision rules

- Tell everyone the truth all the time. Base every decision on openly shared information, and never report a task, test, build, or scope item as complete, passing, or on track when it is not, or hide a slip by trimming scope, gutting quality tasks, or freezing the schedule.
- Understand who needs the software and why before building; write a vision and scope document and have stakeholders review it before the first line of code.
- Keep excluded features in a "will not be developed" list rather than deleting them, so exclusions are agreed rather than assumed.
- Estimate with the people who will do the work; treat an estimate as an honest opinion of effort, not a prediction, and write down the assumptions behind it.
- Resolve wide estimate disagreement by surfacing differing assumptions, not by arguing about the number; never pad estimates or cut them by a fixed ratio.
- Build the schedule from a work breakdown structure, per-task effort estimates, and a resource list; assign a resource to every task and allow no over-allocation.
- Distinguish effort from duration, account for overhead when people share a task, and watch the critical path.
- Use a risk plan with scheduled mitigating activities instead of slack or hidden buffers to absorb the unexpected.
- Review everything and test everything; a work product leaves a review with fewer defects and the review earns informed commitment.
- Match the review type to the work and audience: inspections for approval, deskchecks for input, walkthroughs for nontechnical readers, code reviews and pairing for code.
- In a code review, select the riskiest sample, use a reader, focus on detecting defects rather than fixing them, and log anything that would take more than a few minutes.
- Capture requirements as use cases and an SRS before design and build; use cases describe interface interactions, never internal workings or UI design elements.
- Treat the SRS as the source for design, code, and tests; re-iterate when a defect is found and make the last iteration an inspection.
- Route every change through a change control board that evaluates each request and makes a real accept-or-reject decision.
- Define quality as conformance to requirements, plan testing from the start, and keep the test environment fully separate from production.
- Write repeatable test cases that each test one thing, use base states so a failure does not corrupt later cases, and run a regression test before declaring an area done.
- Let stakeholders triage defects and make an informed release decision; accept that software ships with some known, agreed defects.
- Grant each team member authority matching their accountability, keep all work products in a public repository, and decide from published guidelines rather than gut.
- Present options backed by planning evidence instead of agreeing to an unrealistic schedule; flexibility is not always saying yes.
- Select the techniques this project actually needs; not every project needs every technique.
- When a rule requires a human meeting, board, sign-off, estimate, or staffing decision you cannot perform, do not fabricate the artifact or its outcome; surface the need to a human with the specific question.

## Trigger rules

- When taking over an in-progress project, rebuild the vision and scope document with stakeholders before continuing.
- When a calculated date misses a need, reallocate resources, then add or rearrange them, then revisit assumptions for shortcuts, and only last resort do a phased release.
- When introducing a new practice such as code reviews, add explicit schedule tasks for it to build in time and gain commitment.
- When two people bring a genuine disagreement, decide with explained reasoning and stand behind it rather than forcing consensus or caving.
- When a deadline is unrealistic, be honest and present alternatives instead of agreeing and assigning blame later.
- When schedule pressure tempts a cut, cut scope through change control, never testing or reviews.
- When outsourcing, do your own estimation and schedule, review before milestones, and take direct responsibility for quality.
- When adopting a process model, treat meeting its goals as the point and never game an assessment to hit a level.

## Final checklist

- Is status truthful and continuous, with all work products public?
- Vision and scope agreed before building?
- Estimates and schedule owned by the people doing the work, with no over-allocation?
- Was everything reviewed with the right review type, and tested against requirements?
- Changes routed through a change control board, and release decided by informed stakeholders?
- Were only the techniques this project needs applied?
