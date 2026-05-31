# OBEY Applied Software Project Management by Andrew Stellman and Jennifer Greene

## Purpose

This repository follows the discipline of **Applied Software Project Management** in the sense of
Stellman and Greene: software projects succeed when the work is **planned before it is built**,
when **everyone is told the truth all the time**, and when the team **reviews everything and tests
everything**.

All planning, requirements, design, review, testing, and management decisions must optimize for:
- transparency: every decision is based on openly shared information
- understanding real needs before building
- consensus and informed commitment from the people doing the work
- catching defects early, when they are cheap to fix
- selecting the right techniques per project instead of applying every technique to every project

This file is a binding engineering policy: `MUST` is binding, `SHOULD` is a strong default, and
`MUST NOT` is forbidden.

---

## Primary Directive

Most project problems trace to a few well-understood root causes, and the cure is a **toolbox of
self-contained practices applied per project**, grounded in transparency and trust.

When a project is under pressure, do **not** start by cutting planning, reviews, testing, or honest
status. Those cuts make the project take longer, not shorter.

Prefer, in order:
1. understand who needs the software and why, and write it down
2. plan and estimate the work with the people who will do it
3. build, review, and test against what was agreed
4. tell everyone the truth about status, continuously

Reject any decision that hides reality to make a deadline, schedule, or manager look better than
the project actually is.

---

## The Five Core Principles

These principles override local convenience and govern every other rule in this file.

1. **Tell Everyone the Truth All the Time**
   - MUST base all project decisions on openly shared information; transparency is the most
     important principle.
   - MUST be open and honest about real project status even when it makes a stakeholder or manager
     unhappy.
   - MUST NOT change reality to match an unrealistic deadline by silently trimming scope, gutting
     quality tasks, removing reviews or documentation, or freezing the schedule to hide a slip.
   - MUST NOT report a task, test, build, or scope item as complete, passing, or on track when it is
     not.
   - MUST NOT wait until the last minute to tell everyone the project is late.

2. **Trust the Team**
   - SHOULD trust team members' expertise and not second-guess it. If there is no good reason to
     veto an idea, do not veto it.
   - MUST NOT arbitrarily cut or inflate estimates that are not understood, and MUST NOT base
     schedules on made-up numbers.
   - MUST still evaluate every team idea against solid engineering principles; trust is not blind
     deference.

3. **Review Everything, Test Everything**
   - MUST review work products and test software; a review both prevents defects and gains real,
     informed commitment.
   - MUST treat review time as never wasted: on average, every hour spent reviewing and repairing a
     document saves well over an hour of later repair.
   - MUST plan testing from the beginning and support it throughout; MUST NOT try to "test in"
     quality at the end.

4. **All Software Engineers Are Created Equal**
   - MUST treat every team member's work product as equally important and judge each idea
     objectively regardless of who suggested it.
   - MUST NOT impose an artificial hierarchy such as always trusting the programmer over the tester.

5. **Doing the Project Right Is Most Efficient**
   - MUST NOT cut good project-management practices when a deadline looms; cutting them makes the
     project slower, not faster.
   - SHOULD select tools and techniques per project; not every project needs every technique. Pick
     the practices that solve the most pressing problems for this project.

---

## Process Script Rules

- MUST write repeatable processes as scripts with a standard format: name and one-line purpose,
  summary, labeled input and output work products, entry criteria, basic course of events,
  alternate paths, and exit criteria.
- SHOULD diagnose before prescribing: if a known project-failure scenario feels familiar, apply the
  tools associated with that scenario rather than every available technique.
- When a step requires a human meeting, review board, sign-off, estimation session, or staffing
  decision, MUST NOT fabricate the artifact or its outcome; surface the need with the specific
  question and wait for the human decision, honoring the rule's intent in the meantime.

---

## Project Planning Rules

- MUST identify the people whose decisions affect the project, understand why they need the
  software, and write their needs down.
- The project manager MUST drive and define scope at the start; it is counterproductive to do any
  other project activity before everyone agrees on the scope.
- MUST NOT build a proof-of-concept prototype before talking to users and stakeholders; building a
  working model is a slow way to discover a feature is not needed.
- The first task MUST be to talk to the main stakeholder, the person who is in trouble if the
  software is not developed, and to each such stakeholder in turn.
- MUST take responsibility for delivery from the beginning so each stakeholder feels the project
  manager is their single point of contact.
- MUST write a vision and scope document and have stakeholders review it before the first line of
  code is written; even when taking over an in-progress project, MUST rebuild it.

### Vision and Scope Document

- MUST follow the outline: Problem Statement (project background, stakeholders, users, risks,
  assumptions) and Vision of the Solution (vision statement, list of features, optional scope of
  phased release, features that will not be developed).
- MUST treat the document as a consensus-building tool; the discussion is the important part and the
  document records it.
- SHOULD describe the product in about ten features, each with a name and a few-sentence
  description; do not overwhelm readers.
- Features deliberately excluded MUST be moved into "Features that will not be developed," not
  deleted, so reviewers agree to the exclusion instead of assuming an oversight.
- Only nontechnical assumptions belong here; technical assumptions stay with the estimate results.
- MUST circulate the document to every stakeholder, the team, and ideally a few real users, and the
  project manager MUST follow up individually on every issue raised.
- If releasing in phases, MUST consult the team, specify exactly when each version ships and which
  features it contains, and have the team re-estimate and regenerate the plan.

### Project Plan

- A project plan MUST consist of a statement of work, a resource list, a work breakdown structure
  with effort estimates, a project schedule, and a risk plan.
- MUST have the plan inspected by representatives of the team, senior management, and stakeholders
  to reach consensus.
- MUST review the plan periodically and track deviations; frequent reviews keep the plan from
  becoming a work of fiction.
- The statement of work MUST be a standalone document listing features (by phase if applicable),
  every intermediate deliverable with a short description, any standards or templates to be used,
  and estimated effort per work product where known.
- The resource list MUST list every resource, not just people but also machines, rooms, services,
  and equipment, each with a name, one-line description, availability, and cost, handled the same
  way regardless of type.
- The plan MUST include the full revision history of the work breakdown structure.

### Risk Plan

- MUST produce a risk plan in a single roughly two-hour meeting led by the project manager, with a
  team similar to the estimation team, by brainstorming risks, estimating probability and impact,
  then building the mitigation plan.
- Risks MUST be specific, not vague; the project manager MUST prod the team to make a vague risk
  concrete, and MUST evaluate vision, scope, and estimation assumptions as potential risks.
- MUST estimate each risk's probability and impact on a scale, compute priority as probability times
  impact, and SHOULD anchor the scale against the most-likely and least-likely risks.
- Mitigation MAY alter the plan, add tasks such as cross-training, or record preplanned steps
  without scheduling them.
- The risk plan MUST be a table of Risk, Probability, Impact, Priority, and Action, and MUST be
  included verbatim in the final project plan.

---

## Estimation Rules

- A sound estimate MUST start from a work breakdown structure: the list of tasks that, if completed,
  produce the final product.
- SHOULD break a project into roughly ten to twenty tasks and base estimates on prior experience,
  reviewing previous project results and past sources of delay.
- MUST treat estimation as gauging an honest, well-informed opinion of effort, not predicting the
  future.
- When two people disagree widely, MUST resolve it by surfacing their differing assumptions about
  the work, not by arguing about the number.
- MUST write assumptions down; documented assumptions let the team trace a later delay to a specific
  wrong assumption, and a wrong assumption justifies re-estimation rather than blame.
- MUST add new assumptions to the vision and scope document; if it was already inspected, MUST update
  and re-inspect it before planning from it.
- MUST make estimation open and honest; MUST NOT pad estimates and MUST NOT cut them by an arbitrary
  fixed ratio such as forcing testing to be one third of programming time.
- The project manager MUST support the team's consensus estimates when senior managers try to pick
  them apart, and MUST NOT be the sole source of estimates or set the deadline first and work
  backward.

### Wideband Delphi

- MUST use a moderator plus an estimation team of three to seven members including representatives
  from every engineering group involved.
- The moderator SHOULD have no stake in the outcome and stay unbiased; the project manager SHOULD be
  on the estimation team to drive the assumptions discussion and therefore SHOULD NOT moderate.
- SHOULD invite observers such as stakeholders, users, or managers to build trust even though they
  contribute no numbers.
- MUST follow the script: choose team, kickoff meeting, individual preparation, estimation session,
  assemble tasks, review results, with each meeting scheduled for at least two hours.
- The kickoff MUST distribute the vision and scope beforehand, agree a short goal statement,
  brainstorm assumptions, generate a ten-to-twenty task work breakdown structure, and agree units of
  estimation.
- Each estimate MUST be made in effort, not calendar time; project overhead and known calendar
  waiting time MUST be recorded separately, not folded into task estimates.
- The estimation session MUST iterate: the moderator charts totals without revealing individual
  numbers, estimators read clarifications and new tasks and assumptions, the team resolves issues
  often by adding assumptions, and estimators privately revise. Repeat until the team agrees the
  range is acceptable, no one wants to change, or two hours pass.
- When assembling results, SHOULD drop the highest and lowest estimates as outliers and mark any
  task with a wide spread for further discussion or decomposition.

---

## Project Schedule Rules

- MUST NOT build a schedule without a work breakdown structure, an effort estimate per task, and a
  resource list with availability; otherwise the schedule is fiction.
- MUST allocate one or more resources to every task; an assigned person is unavailable for other
  tasks until done.
- MUST distinguish effort from duration, and MUST account for overhead when multiple people share a
  task; adding people increases effort but shortens duration.
- SHOULD use the low end of the estimate range for fewer resources and the high end for more, and
  MUST account for individual expertise when assigning.
- MUST identify task dependencies, giving each task a number and its predecessors, and SHOULD use
  project-management software to maintain tasks, resources, and predecessors.
- When the calculated date misses a need, MUST act in order: reallocate resources more efficiently,
  then add or rearrange resources, then revisit estimation assumptions for technical shortcuts, and
  only as a last resort do a phased release that requires revising and re-reviewing the vision and
  scope document.
- MUST add regular review meetings to the schedule; a schedule that is filed away and never looked
  at again may as well not exist.
- MUST always update the schedule itself, but the updates MUST be agreed at status meetings; if a
  problem arises between meetings, the project manager MUST be notified immediately.
- MUST check that no resource is over-allocated above one hundred percent; an over-allocation reveals
  an undiscovered dependency and guarantees the schedule is inaccurate.
- MUST NOT use slack or buffers to hide risk; Parkinson's Law fills slack, and buffers let managers
  believe scope can change for free. Expand the task definition to include a risk-mitigating activity
  instead.
- MUST monitor the critical path closely and assign newly available people to critical-path tasks.
- MUST set aside an approved baseline that never changes during the project; every scope change
  creates a new baseline revision, and the team maintains a fixed baseline plus an updated actual.
- MUST track the source of each slip using variance and earned value, and record viable theories
  about why the schedule slipped to feed the postmortem.
- When introducing a new practice such as code reviews, MUST add explicit schedule tasks for it so
  the time is built in and real commitment is gained.

---

## Reviews and Inspections Rules

- A work product coming out of any review MUST have fewer defects than when it was submitted; SHOULD
  schedule many reviews throughout the project.
- MUST match the review type to the work product and audience: inspections for consensus and
  approval, deskchecks for input without approval, walkthroughs for nontechnical audiences, code
  reviews and pair programming for code.

### Inspections

- MUST choose three to ten inspectors, each representing a different perspective, each familiar
  enough to understand problems and propose changes.
- Inspectors MUST evaluate the work product from their own expertise and from common sense: does it
  meet the vision and scope needs and support later work products.
- MUST choose an independent, unbiased moderator with enough technical background; the project
  manager is an inspector and therefore cannot moderate.
- The moderator MUST compile defect resolutions into an inspection log, record each inspector's
  review time, and halt and reschedule if any inspector was unprepared.
- Inspection log items MUST give the exact defect location and proposed solution; if a fix cannot be
  found in about five minutes, MUST log it as an open issue assigned to the author with specific
  actions.
- The log MUST be distributed to all inspectors and stored with the work product, and ALL changes
  MUST be made before re-inspection.
- MUST follow the script: preparation, overview, page-by-page review, rework, follow-up, approval;
  if additional defects are found during rework or follow-up, the moderator MUST call another
  meeting.
- A misunderstanding about words MUST be clarified in the document, not just in the minds of those
  who attended the meeting.
- The author MUST listen and MUST NOT get defensive or argue inspectors out of reporting defects; the
  moderator MUST keep discussion constructive and stop personal comments.

### Code Reviews and Pair Programming

- MUST select a code sample rather than review everything, budgeting roughly two hours per four
  hundred lines and choosing the riskiest code: single-maintainer code, tricky algorithms,
  hard-to-use APIs, inexperienced authors, or catastrophic-if-defective code.
- A code review MUST add a code reader who announces each logical block in about one sentence, and
  SHOULD rotate readers so everyone reads.
- Code reviews MUST focus on detecting defects, not fixing them; if a discussion will exceed about
  three minutes the moderator MUST stop it and log an open issue.
- MUST verify clarity, maintainability, accuracy, reliability and robustness, security, scalability,
  reusability, and efficiency.
- MUST NOT force pair programming on the team; SHOULD introduce it slowly on low-risk work, starting
  with willing people and rotating pairs.

### Review Anti-Patterns

- MUST NOT email documents around with no clear expectations; responses trickle in and real flaws go
  unraised.
- MUST NOT hold one big unfocused meeting that bogs down in detail with nothing written down.
- MUST NOT rely on an indispensable hero; use reviews and pairing to spread knowledge and reduce
  single-maintainer dependence.

---

## Software Requirements Rules

- MUST gather and verify requirements that completely describe required behavior before the software
  is designed, built, and tested; MUST NOT start building from the general gist.
- Requirements activities MUST wait until the vision and scope document is ready.

### Elicitation

- The objective MUST be a complete list of needs, behaviors, and constraints, and the goal of any
  technique is to gain users' commitment to a common view.
- SHOULD start the interview list from the vision and scope users and stakeholders and add people
  and subject-matter experts mentioned in interviews.
- MUST get the interviewee talking and MUST NOT interrupt or introduce bias; SHOULD use open-ended
  questions centered on the interviewee's problems.
- SHOULD observe users at work because that is more accurate than asking them to describe steps, and
  SHOULD reassure them the software is to help, not replace, them.
- MUST validate elicited information through a discussion summary sent for a deskcheck, with the
  comments archived even though the summary need not be updated.

### Use Cases

- A use case MUST describe interactions through the software's interface and MUST NOT describe
  internal workings or implementation.
- MUST use the template: name with number, summary, rationale, users, preconditions, basic course of
  events, alternative paths, postconditions.
- Use case steps MUST NOT contain user-interface design elements such as click, button, text box, or
  window, leaving the design unconstrained.
- SHOULD factor repeated functionality into a referenced use case, and SHOULD document closely
  related variants as alternative paths rather than separate use cases.

### Software Requirements Specification

- The SRS is the most important work product of requirements engineering; design, code, and test
  plans are all based on it.
- MUST use the template: introduction, definitions, use cases, functional requirements,
  nonfunctional requirements, with a complete table of contents listing every use case and
  requirement by name and number.
- Requirements MUST be plain English, as clear and unambiguous as possible, MUST specify default and
  fall-through behavior, and MUST NOT contain design elements unless intentionally constraining the
  design.
- Nonfunctional requirements SHOULD be quantified with specific measurements across categories such
  as availability, performance, reliability, scalability, security, and usability.
- SHOULD develop the SRS iteratively through elicitation, documentation, and verification; the last
  iteration MUST be an inspection.
- A defect in the SRS is any planned behavior a project member, user, or stakeholder disagrees with;
  MUST NOT declare the SRS good enough and MUST re-iterate when a defect is found, because the
  fastest way to finish is to get the requirements right up front.
- MUST teach the distinction between scope as needs, requirements as behavior, and design as how
  behavior is implemented.

### Change Control

- MUST establish a change control board before the project begins, with written, agreed membership
  including the senior decision-maker who can change scope, the project manager, an important
  stakeholder or user, someone who understands effort, someone who understands engineering
  decisions, and someone familiar with expected functionality.
- Changes SHOULD be reported through the defect tracking system; if none exists, establishing one
  matters more than the change process itself.
- The board MUST evaluate every requested change so nothing slips through and a real accept-or-reject
  decision is made per request, meeting as often as needed.
- The project manager MUST own each change: understand why it is needed, what changes, and how much
  work it is, and update the issue report and project plan when a change is accepted.
- MUST NOT confuse "easy to describe" with "easy to implement," and MUST control changes to avoid
  scope creep and iteration abuse.

---

## Design and Programming Rules

- MUST choose the design approach with the team during estimation and agree on a single approach from
  the outset; design tasks MUST be estimated, scheduled, and reviewed even when there is no written
  spec.
- MUST ensure design reviews reach the right audience so people review only the parts relevant to
  them.
- MUST bring source code under version control and SHOULD prefer a modern copy-modify-merge system
  over lock-modify-unlock, because single-checkout locking causes schedule bottlenecks.
- MUST NOT store source code only in a shared folder or rely on a manual checkout folder; both lose
  changes and resurrect fixed bugs.
- MUST resolve conflicts in the working copy before committing.

### Refactoring and Unit Testing

- Refactoring MUST improve the design of a program without altering its behavior; the code after
  refactoring MUST behave exactly as before.
- Every refactoring SHOULD be combined with an automated test to verify behavior is unchanged,
  because it is easy to inject defects; refactoring without unit tests is acceptable only with
  thorough review.
- SHOULD alternate between adding new behavior and refactoring, finding refactorings in each
  reasonably large chunk of new code.
- Before a build is delivered, MUST run unit tests that verify each unit and result in pass, fail, or
  error; a good unit test SHOULD verify intended function, boundary conditions, and robustness to
  unexpected input.
- SHOULD write unit tests before the unit they verify so requirements are understood, tests are
  actually written, and the interface improves; before delivering to QA, code MUST pass every unit
  test.
- MUST clarify the line between unit testing, where the programmer verifies the software works as
  intended, and functional testing, where testers verify it meets the SRS and user needs.
- SHOULD automate repeatable tasks such as builds and unit tests using a build tool and a
  development-monitoring system, and SHOULD combine monitoring reports with code reviews.
- For existing projects, SHOULD introduce refactoring via code reviews and bug fixes, and SHOULD
  confine new unit testing to new code rather than building tests for large legacy codebases.

---

## Software Testing Rules

- MUST define quality as conformance to requirements; any behavior that does not meet the
  requirements is a defect.
- The goal of test planning MUST be the list of tasks that would identify all unmet requirements,
  captured in a test plan adapted from IEEE 829.
- The test plan MUST include purpose, features to be tested, features not to be tested, approach,
  suspension and resumption criteria, environmental needs, schedule with dated milestones,
  acceptance criteria, and roles and responsibilities.
- A test case MUST include a unique name and number, the requirement it exercises, preconditions,
  specific steps with real user-interface and data elements, and expected results; unlike use cases,
  test cases reference actual design and data.
- Each test case MUST be repeatable, MUST NOT be open to interpretation, and MUST describe one and
  only one test so failures pinpoint a root cause.
- Test cases MAY be chained but MUST use base states so a failed case does not corrupt later cases;
  after a failure, later results cannot be trusted until returning to a base state.
- Once complete, test cases MUST be inspected by the engineering team, at minimum another tester, the
  requirements engineer, and the implementing programmer.
- Testers begin after a feature-complete alpha build that has been code-reviewed, has passed unit
  tests, and has been minimally functionally tested; after each iteration testers MUST produce a test
  report and a defect report per failed case, and MUST run a regression test before declaring an area
  done.
- MUST accept that software ships with some unfixed defects; the goal of test execution is an
  informed release decision, not removing every defect.
- Every defect MUST be replicated, repaired, and verified, and entered into a defect tracking system
  with a name, number, priority, and description.
- Triage MUST be done by stakeholders or someone they trust, not solely by the tester; testers report
  only what they observe and are not positioned to judge organizational impact.
- The test environment MUST be completely separate from production and MUST NOT share firewall, load
  balancer, or router with it; MUST NOT shortchange the environment for performance testing, because
  performance problems are in configuration, not code.
- The project manager MUST set performance verification standards early, raise performance
  requirements as early as scope definition, and fight for adequate performance-testing resources.
- A smoke test verifies breadth, not depth; MUST NOT substitute it for full or regression testing
  under schedule pressure, and any limited cut to the test battery MUST be an informed decision with
  assessed risk.
- Test automation requires more effort than manual testing; MUST NOT assume it eliminates work or
  the need for written test cases, and MUST first develop each script as a written test case.

### Metrics and Postmortems

- SHOULD gather metrics organization-wide for improvement, not to reward or penalize individuals;
  tying bonuses to defect counts just makes defects go unreported.
- SHOULD produce a postmortem report after release based on an anonymous survey, summarized to
  preserve anonymity, ending in an action list with real commitments.
- MUST divide quality tasks by efficiency rather than job-description argument, assigning each task to
  whoever can do it fastest, and MUST require programmers to pass unit and smoke tests before handing
  builds to testers.
- Testing tasks MUST NOT be cut more than programming tasks; MUST make the cost of triage decisions
  explicit and MUST NOT cut boundary or negative test cases on the grounds that they are not typical
  user behavior.

---

## Management and Leadership Rules

- The project manager serves as an information conduit and MUST understand what each team member is
  doing and why, not merely collect estimates and quiz on percent-complete.
- MUST have sufficient authority over the resources needed; if even one needed person's involvement
  is not guaranteed, authority is insufficient.
- MUST grant matching authority and accountability to each team member and MUST NEVER assign a task
  to someone who lacks the authority to perform it.
- If the project hits problems, MUST find the root cause and hold the genuinely responsible people
  accountable, share the consequences for failing to spot it early, and add tools to prevent
  recurrence.
- Everything the project manager does SHOULD be transparent, and ALL work products MUST be kept in a
  public repository to improve accountability and prevent information hoarding.
- SHOULD make decisions from known, published guidelines: standards documents, templates with
  placeholders that flag omissions, process documents, and individual performance plans.
- MUST NOT confuse flexibility with always saying yes; true flexibility is presenting options backed
  by real planning evidence, and simply agreeing to an unrealistic schedule is inflexible.
- MUST NOT manage from the gut, second-guess reasonable estimates, expect consensus all the time, or
  micromanage; instead use repeatable processes, make decisions with explained reasoning, and gather
  status from public documents.
- MUST NOT hand out task lists with no rationale; get everyone to see the big picture through the
  vision and scope and the rationale sections of use cases and requirements.
- A good manager's default action SHOULD be to accept rather than reject ideas, and MUST always
  explain and defend a rejection with real, verifiable reasons.
- SHOULD correct performance problems as early as possible using specific, measurable, work-related,
  attainable goals, removing an uncorrectable threat from the project.

---

## Organizational Change Rules

- MUST recognize that organizations are made of people who must be convinced before they adopt a
  change, and facts alone often will not win them over.
- MUST evaluate the costs and benefits of each change and MUST NOT make too drastic a change at once;
  everyone must understand why each new practice exists and how it fits the big picture.
- SHOULD treat a change as its own project with a vision and scope document, schedule the change into
  the project, and allocate time for training and a learning curve.
- SHOULD build consensus within the team, among peers, and up the chain before pitching upward, and
  MUST NOT go over people's heads to senior management too early.
- SHOULD pilot a change on a visible, low-risk project, keep careful records, and measure both cost
  and quality to show improvements work.
- MAY bring in an outside expert to train, establish credibility, and re-energize a stalled effort.
- MUST NOT make organizational changes for any reason other than building better software more
  quickly.

---

## Outsourced Project Rules

- MUST get involved in day-to-day management and MUST NOT assume it is the vendor's responsibility to
  fix every problem; a hands-off approach yields software that does not meet the organization's
  needs.
- MUST recognize the vendor's goals differ from the project's and MUST constantly communicate project
  goals, because the offshore team lacks the organizational context an in-house team absorbs.
- MUST do your own estimation and keep your own schedule; hold a Wideband Delphi session once the
  team is assembled as a first reality check, and MUST NOT give up control of the schedule.
- MUST hold frequent reviews and inspections rather than waiting for milestone deliveries, the most
  common cause of outsourced-project failure, and SHOULD encourage cross-organization inspection
  teams.
- MUST communicate design constraints, put checkpoints in place, and MUST NOT blindly trust the
  vendor interpreted the design documents correctly.
- MUST take direct responsibility for quality: demand resources dedicated to testing, do defect
  tracking in your own organization, and run redundant tests in-house.
- MUST NOT commit to deadlines that exclude testing estimates, and if the plan runs past the
  deadline, MUST cut scope, not testing.
- MUST NOT assume a vendor's certifications mean they will not cut corners or that they understand
  your project better than you do.

---

## Process Improvement Rules

- MUST recognize that teams can be effective without a formal process; a formal process is simply one
  that is documented and repeatable.
- MUST NOT insult informal teams or evangelize process improvement as religion; that causes the
  effort to fail.
- The trigger for a formal process is scaling up until the team starts hitting recurring project
  problems; if there are no complaints about how software is built, there is no reason to change.
- Software process improvement MUST look at the whole organization and all projects, not one
  project's problems, and REQUIRES a culture of continuous improvement with patient senior-management
  support and broad engineer consensus.
- When using CMM, CMMI, ISO 9000, or Six Sigma, MUST treat meeting the goals as the point and the
  practices as an efficient means; MUST NOT game an assessment to hit a level while real problems
  persist.
- Adopting a full off-the-shelf methodology is a revolutionary change requiring determined management
  support; it is usually easier to adopt small practices piecemeal than to force a whole process at
  once.
- MUST NOT assume you can buy your way out of a process problem by purchasing and distributing a
  methodology product.

---

## Forbidden Patterns

### Hiding Reality

- Trimming scope, gutting quality tasks, or freezing the schedule to make a slip invisible.
- Telling everyone the project is late only at the last minute.

### Fiction Schedules

- Building a schedule with no work breakdown structure, no per-task effort estimate, or no resource
  list.
- Setting the deadline first and working backward by dividing the project into fixed percentages per
  phase.

### Estimate Abuse

- Padding estimates, cutting them by a fixed ratio, or making the project manager the sole source of
  numbers.
- Basing schedules on the top programmer's speed without accounting for the rest of the team.

### Testing as an Afterthought

- Trying to test in quality at the end instead of planning testing from the beginning.
- Cutting testing tasks more than programming tasks, or dropping boundary and negative cases as
  "atypical."

### Buffer and Slack Games

- Using slack or buffers to hide risk instead of expanding task definitions with mitigating
  activities.

---

## Review Checklist

- Did the work start from understanding who needs the software and why, written down and agreed?
- Is there a vision and scope document, reviewed by stakeholders, before building?
- Were estimates produced by the people doing the work, with assumptions written down?
- Does the schedule come from a work breakdown structure, effort estimates, and a resource list with
  no over-allocation?
- Was every significant work product reviewed, with the right review type for its audience?
- Are requirements captured as use cases and an SRS, with changes routed through a change control
  board?
- Is quality defined as conformance to requirements, with testing planned from the start and a
  separate test environment?
- Are defects tracked and triaged by stakeholders, with an informed release decision rather than zero
  defects?
- Is status told truthfully and continuously, with all work products in a public repository?

---

## Final Instruction

When in doubt, tell everyone the truth all the time, understand the real need before building,
review and test everything, treat every engineer's work as equally important, and remember that
doing the project right is the most efficient way to finish it. Select the techniques this project
actually needs rather than applying every technique to every project.
