# OBEY Learning Agile by Andrew Stellman and Jennifer Greene

## Purpose

This repository follows the discipline of **Learning Agile** in the sense of Stellman and Greene:
agile is a **mindset** carried by **values and principles**, not a checklist of ceremonies. The same
practice produces very different results depending on whether the team understands why it exists.

All planning, building, delivery, and improvement decisions must optimize for:
- early and continuous delivery of valuable working software
- a whole team that shares one understanding of the work
- feedback loops, iterations, and the last responsible moment
- sustainable pace and technical excellence
- adopting practices for their values, not their mechanics

This file is a binding engineering policy: `MUST` is binding, `SHOULD` is a strong default, and
`MUST NOT` is forbidden. It covers the agile values and principles and the four methods the book
treats in depth: Scrum, XP, Lean, and Kanban, plus coaching and adoption.

---

## Primary Directive

Practices are barren unless given purpose by values. When adopting any practice, the whole team
**MUST** understand why it exists, not just how to perform it.

Do **not** go through the motions of a ceremony while ignoring its value; that yields only
"better-than-not-doing-it" results, the failure mode this book exists to prevent.

Prefer:
1. understand the value or principle a practice serves
2. adopt the practice as a coherent whole with the team sharing one perspective
3. deliver working software and gather feedback
4. reflect and adjust the practice based on what the team learns

Reject piecemeal, mechanical adoption that improves only what the team already does well and leaves
the areas most needing improvement untouched.

---

## Primary Bias to Correct

- MUST NOT cargo-cult ceremonies or practices; adopting a practice without its values and principles
  produces only better-than-not-doing-it results.
- MUST treat values and principles as the point and practices as the means to them; practices by
  themselves are barren, and unless given purpose by values they become rote.
- MUST NOT let each role see only its own slice of a practice; this "fractured perspective" is the
  blind-men-and-the-elephant problem and reintroduces the old waterfall conflicts.
- MUST share, across the whole team, one understanding of why each practice exists.
- SHOULD prefer adopting a coherent methodology over picking individual practices à la carte, because
  piecemeal adoption only improves what the team already does well and leaves the areas that most
  need improvement untouched.
- MUST NOT chase a silver bullet; there is no single best process, practice, or tool.
- MUST treat agile as both a set of practices and a mindset; the same practice produces wildly
  different results depending on the team's attitude toward it.
- MUST NOT roll a practice onto a team whose mindset is incompatible with it; that can end badly.
- MUST recognize that adopting agile for developers only, leaving testers, analysts, and managers
  out, is limited and yields better-than-not-doing-it results.

---

## Agile Values Rules

The four Agile Manifesto values are tradeoff rules: prefer the left, without discarding the right.

- MUST value individuals and interactions over processes and tools; focus first on people and how
  they communicate, because a great tool can help you do the wrong thing faster.
- MUST value working software over comprehensive documentation; working software delivers value that
  almost always traces back to money.
- MUST value customer collaboration over contract negotiation; treat everyone, including the product
  owner, as on the same team rather than erecting service-level or blame boundaries between roles.
- MUST value responding to change over following a plan; plans go stale, and delivering the software
  matters more than working the plan.
- "Working software over comprehensive documentation" does NOT mean write nothing; write just enough,
  and prefer documentation that doubles as working code, such as automated tests as executable
  documentation.
- The product owner SHOULD be a first-class member of the team who attends meetings, contributes, and
  feels ownership, not a client to negotiate with.
- A task board SHOULD let anyone reorder or add cards rather than funneling every change through a
  single project-manager hub, so the plan stays current.
- SHOULD adopt a methodology as a coherent whole so the team discusses each other's practices, rather
  than picking practices that merely fit current habits.
- MUST NOT equate less ceremony with no planning; agile teams plan, often more than waterfall teams,
  just continuously rather than once up front.

---

## Agile Principles Rules

The twelve principles guide concrete decisions, grouped as delivery, communication, execution, and
improvement. Build what the customer needs, not just what they ask for.

### Delivery

- MUST satisfy the customer through early and continuous delivery of valuable software; deliver the
  first working version as early as possible.
- MUST treat even a single working feature as a win, because it generates informed feedback.
- MUST welcome changing requirements, even late; competitive advantage comes from responding to
  change.
- MUST ensure no one gets in trouble for a change; the whole team, including the customer, owns
  requirements and their changes.
- MUST NOT sit on a change until it is too late, treat changes as mistakes, or fail to learn from
  them.
- MUST deliver working software frequently, preferring the shorter timescale of weeks over months.
- SHOULD use timeboxed iterations that end with a demo, a retrospective, and planning for the next
  iteration, so changes are caught early in a blame-free way.
- SHOULD prioritize the most valuable features first so businesspeople get value early.

### Communication

- MUST prefer face-to-face conversation as the primary way to convey information to and within the
  team.
- SHOULD reserve documentation for complex information that must be recalled in detail later, building
  just enough to build the project.
- MUST have businesspeople and developers work together daily throughout the project.
- MUST recognize that daily collaboration costs the business less total time than batching feedback to
  the end.
- MUST build projects around motivated individuals and give them the environment, support, and trust
  they need.
- MUST evaluate everyone on what the team delivers, not on role-local metrics.
- MUST NOT use incentives that fight agile, such as rewarding clean code reviews, rewarding testers by
  bug count, or rewarding analysts by pages of documentation.
- MUST NOT cultivate a cover-yourself or defensive-documentation culture; replace it with trust.

### Execution

- MUST treat working software as the primary measure of progress; communicate status with demos of
  running software, not status reports.
- MUST maintain a sustainable pace indefinitely.
- MUST NOT rely on overtime or heroics; extended crunch delivers less work of lower quality.
- MUST give continuous attention to technical excellence and good design.
- MUST fix design and code problems as soon as they are discovered, because well-designed code is
  fastest to deliver since it is easiest to change.
- SHOULD avoid big up-front design and instead build good coding habits.

### Improvement

- MUST keep it simple and maximize the amount of work not done; do not build low-value features whose
  maintenance cost can exceed their value.
- SHOULD build small, self-contained units that do one thing, to avoid the dependency domino effect.
- MUST recognize that the destructive act in software is adding code others depend on, not deleting
  code, which version control makes recoverable.
- MUST let architecture, requirements, and design emerge from self-organizing teams, starting with the
  most valuable chunks and designing incrementally.
- MUST NOT insert a separate requirements or design phase; architects collaborate rather than work in
  isolation.
- MUST reflect at regular intervals and adjust behavior, reserving time at the end of each iteration
  and the project to review and improve, and being brutally honest.

### Authority

- The product owner MUST have authority over what features are built.
- The team MUST accept only work that realistically fits an iteration.
- The plan MUST be owned by the whole self-organizing team.
- Agile does not abolish the boss; the boss MUST give the team authority for project decisions and
  stand behind them without micromanaging.

---

## Scrum Rules

Scrum's practices are easy; the hard and essential part is collective commitment and
self-organization. Without collective commitment, it is not Scrum.

### Roles and Cadence

- There MUST be three roles: product owner, Scrum master, and team member.
- The product owner MUST own and prioritize the product backlog and be the voice of business value.
- Work MUST be built in timeboxed sprints, each pulling a sprint backlog from the product backlog.
- The sprint backlog MUST be kept up to date and visible to everyone.
- The Scrum master MUST guide the team's use of Scrum and remove roadblocks.
- The Scrum master MUST NOT be the keeper of the plan, assign tasks, gather estimates alone, or track
  status like a command-and-control manager.
- Terminating a sprint early MUST be reserved for extreme cases, is the product owner's call, and MUST
  be treated as rare and costly to trust.

### Meetings

- Sprint planning MUST be a two-part timeboxed meeting; part one selects backlog items by value and
  estimate, part two breaks them into tasks.
- Whatever is selected when the planning timebox expires MUST become the sprint backlog.
- The daily scrum MUST be held daily and timeboxed to fifteen minutes.
- All team members, including the Scrum master and product owner, MUST attend the daily scrum and be
  on time; stakeholders may attend only as silent observers.
- Each member MUST answer what they did since the last daily scrum, what they will do before the next,
  and what roadblocks are in the way.
- Detailed discussions MUST be taken offline to a follow-up; the goal of the daily scrum is to
  identify problems, not solve them.
- The team SHOULD take turns going first in the daily scrum, with no permanent keeper of the schedule.
- The team SHOULD inspect every task in the to-do column, looking several moves ahead for
  bottlenecks, not just current work.
- The team MUST change the plan when the day's inspection shows it must change, completing the
  visibility-inspection-adaptation cycle.
- The sprint review MUST demo only "done done" items: fully built, tested, and accepted by the product
  owner.
- The sprint review MUST show only functional working software, not diagrams, schemas, or specs, and
  feedback goes into the backlog.
- The retrospective MUST be held after the sprint; the team asks what went well and what can improve,
  and improvements are added to the backlog as nonfunctional items.

### Self-Organization and Commitment

- Tasks MUST be self-assigned at the last responsible moment during the daily scrum; the team is the
  source of task assignments.
- MUST NOT pre-sequence and pre-assign all tasks up front.
- The team MUST make a collective commitment to deliver the backlog's value, not just individual
  micro-tasks; plans do not commit the team, the team's commitments do.
- Estimates MUST be treated as facts yet to be uncovered, discovered by the whole team together.
- MUST NOT wring estimates from individuals or use them later to bully the team.
- Everyone on the team MUST be a committed participant, a "pig," including the product owner; there is
  no room for "chickens" on the team.
- Stakeholders and users are "chickens" whose opinions matter but whose jobs are not tied to the
  project.
- During the sprint, people outside the team MUST NOT tell the team how to do their jobs.
- The team MUST tell the product owner as soon as a sprint is in danger of over- or under-commitment.
- MUST NOT let senior developers dump grunt work or bug fixes onto junior members; the person who
  introduced a bug is usually the best person to fix it, and the last responsible moment to fix it is
  usually now, while it is fresh.

### Scrum Values

- Commitment: the team MUST have the authority to make decisions to meet its goals, and everyone MUST
  have a say in planning and execution.
- Respect: members MUST trust each other to do their work, and the Scrum master SHOULD actively build
  mutual respect.
- Focus: while on a sprint, that sprint MUST be the member's only job; MUST NOT multitask across
  projects, because context-switching makes everything later.
- Focus: a distraction that cannot be ignored is actually a requirement and MUST go into the backlog,
  with something else removed to fit.
- Openness: everyone MUST always know what everyone is working on, supported by task boards, burndown
  charts, and a genuinely open daily scrum.
- Courage: the team MUST choose openness over opaqueness and stand up for the values against company
  pushback.

### Scrum Planning Toolkit

- MUST set expectations at sprint start and keep stakeholders updated on every change discovered;
  pleasant surprises are nearly as damaging as unpleasant ones because they set unsustainable
  expectations.
- MUST avoid gold-plating; do not add features nobody requested or needs.
- User stories SHOULD be short enough to fit on a card, often in the form "As a type of user, I want
  an action so that a result," making who, what, and why explicit.
- Each story MUST have conditions of satisfaction recorded as acceptance criteria.
- A story is done only when a user can execute every condition of satisfaction in the working
  software exactly as it would be demoed; until then the member stays focused on it.
- SHOULD estimate stories in story points by comparison to past stories on a consistent scale.
- SHOULD track velocity across sprints and use past velocity to plan the next sprint.
- MUST NOT load the sprint backlog beyond proven velocity, not even by one point.
- SHOULD resolve story-point disagreement in planning, because it usually means disagreement about
  what the story means.
- SHOULD post a burndown chart visibly and watch the gap between the guideline and the actual line to
  know when to drop a story.
- SHOULD group tasks under their story on the task board and move them through to-do, in-progress with
  a name, and done.
- MUST add newly discovered tasks to the board and surface them in the daily scrum.
- A story earns credit only when it and all its tasks are done; incomplete stories return to the
  product backlog rather than being deleted.
- MUST use a clear, unambiguous shared definition of done for every item to avoid end-of-sprint
  arguments.
- SHOULD block out about an hour a week to groom the backlog with the product owner so planning at the
  last responsible moment becomes routine.
- SHOULD motivate the team with an elevating goal centered on delivering value, not individual
  incentives.
- SHOULD estimate tasks with planning poker: private simultaneous reveals, then high and low
  estimators explain their reasoning to surface differing assumptions, not to attack.
- For distributed teams, SHOULD break into collocated sub-teams and add a daily Scrum of Scrums.
- Urgent production support that truly cannot wait MAY be added to the sprint backlog with the product
  owner's agreement, prioritized at the top, but the cost MUST be made visible and something else
  comes out.
- Every change, even nonfunctional work, MUST be demonstrable; turn throwaway verification code into
  reusable demo scripts or tests.
- If the culture cannot support the Scrum values, you MAY adopt Scrum practices alone for
  better-than-not-doing-it results, but MUST NOT call it a complete Scrum adoption or promise
  hyper-productivity.
- SHOULD use the "are you OK with…?" checklists per value to test whether the team and company culture
  match Scrum before committing.

---

## XP Rules

XP combines practices, values, and principles so a team can embrace change and build code that is
cheap to change. Practices stick only when the team believes the values; otherwise they fade under
deadline pressure.

### Embracing Change

- MUST NOT push back against users who need different software; embrace change and actively ask for
  feedback.
- MUST recognize that most bugs come from rework and defect injection, so build code that is
  changeable rather than trying to prevent all change up front.
- Developers MUST learn to think like users and talk to users directly.
- MUST NOT implement a spec to the letter without checking that it delivers real value.

### Primary Practices

- SHOULD practice test-first programming: write a failing unit test before the code, then write code
  until it passes, creating a defect-preventing feedback loop.
- MUST recognize that test-first work catches hidden dependencies early and forces you to decide what
  the code must do; tests double as documentation of intended use.
- SHOULD pair program on appropriate work: two developers at one workstation in constant discussion,
  so more eyes catch bugs early, fatigue drops, and good practices hold.
- SHOULD keep a ten-minute build that builds the whole codebase and runs all unit tests, so the team
  runs it often; if it is slower, people stop running it.
- SHOULD continuously integrate, integrating the latest code into your sandbox constantly and your
  changes back frequently, to find integration problems as early as possible.
- SHOULD plan in a weekly cycle that starts with reviewing progress, picking stories with the
  customer, and breaking them into estimated tasks.
- SHOULD plan in a quarterly cycle around themes, stepping back on bugs, internal and external
  problems, and overall progress.
- SHOULD add slack: minor, low-priority stories in each weekly cycle that can be cut, so the team
  still delivers complete "done done" software at cycle end.
- SHOULD sit together so the team works in close proximity, using a layout that balances
  collaboration with focus and privacy.
- SHOULD keep an informative workspace where information radiators and osmotic communication broadcast
  project state to the whole team, not filtered through leads.
- SHOULD use the same user stories as Scrum, short and on cards.

### XP Values

- Communication: every member MUST be aware of what everyone else is doing.
- Simplicity: MUST write the simplest, most direct solution possible.
- Feedback: MUST keep constant tests and feedback loops to hold quality in check.
- Courage: MUST make the best choices even when it means discarding failing solutions or doing more
  work now.
- Respect: every member is valuable, and an impossible schedule is the height of disrespect.

### XP Principles

- Baby steps: SHOULD adopt one practice at a time in the right direction rather than making wholesale
  changes.
- Accepted responsibility: whoever is responsible for something MUST have the authority to get it
  done.
- Quality: MUST NOT try to deliver faster by lowering quality.
- Failure: it is acceptable to try things that do not work, because you learn from failing.
- Diversity and opportunity: SHOULD rotate pairs and avoid fixed roles so fresh perspectives catch
  problems and spread knowledge.
- SHOULD use the "are you OK with…?" game per XP value to diagnose mindset fit, especially for pairing
  and test-driven development; if a practice clashes, pick a different baby-step practice but still
  discuss every value.

### Simplicity and Incremental Design

- MUST make code and design decisions at the last responsible moment, building only the units needed
  for the immediate problem and trusting the team to improve it later.
- MUST apply YAGNI: implement things when you actually need them, never when you merely foresee
  needing them.
- MUST NOT add hooks or placeholders for anticipated future needs; they tie you to decisions made too
  early and become hard to change even though they are empty.
- SHOULD build a small, separable, single-purpose library with separation of concerns rather than an
  all-or-nothing framework, unless a framework is genuinely warranted.
- MUST avoid the framework trap and over-engineering.
- MUST keep the contract between units simple, writing integration tests first to expose complexity
  early.
- SHOULD let great design emerge from simple interactions, preferring flat, wide structures and
  messages or queues over deep call stacks.
- MUST refactor mercilessly, continually improving structure without changing behavior, paying down
  technical debt with each cycle's slack.
- MUST NOT merely log technical debt for later; fix it as soon as it is discovered.
- MUST recognize that if slack items or technical debt never get done, you are putting too much into
  the cycle.
- SHOULD use continuous integration as a fail-fast mechanism to surface conflicting changes
  immediately.
- MUST avoid monolithic, tightly coupled design and decouple units.
- MUST protect energized work and a sustainable forty-hour pace, because schedule pressure destroys
  the flow state, which takes fifteen to forty-five minutes to enter, and produces poorly designed,
  coupled code.
- MUST trust the whole team and accept that everyone makes mistakes.

### Code Smells to Watch

- MUST watch for and refactor shotgun surgery, where one change cascades into many.
- MUST watch for and refactor half-baked objects that require special initialization sequences.
- MUST watch for and refactor very large classes and methods that do too much, by splitting them.
- MUST watch for and refactor duplicated code, spaghetti code, and lasagna code with too many
  incoherent layers.
- MUST NOT obsess over edge cases beyond what is genuinely needed, because of diminishing returns and
  obscured code.
- MUST NOT fall into the framework trap when building tests: no overly complex mocks, no artificial
  full coverage, and no commented-out broken tests; if your unit tests make the codebase more complex,
  something is wrong.

---

## Lean Rules

Lean is a mindset, not a methodology; its values and thinking tools help you eliminate waste, see the
whole, and reject magical thinking.

### The Seven Lean Values

- MUST eliminate waste: find work that does not directly create valuable software and remove it.
- MUST amplify learning through feedback and iterations.
- MUST decide as late as possible, making each important decision at the last responsible moment.
- MUST deliver as fast as possible, understanding the cost of delay and using pull systems and queues.
- MUST empower the team as a focused, effective, energized whole.
- MUST build integrity in, so the software intuitively makes sense and forms a coherent whole.
- MUST see the whole, understanding the real system and taking the right measurements.

### Magical Thinking and Options

- MUST NOT use magical thinking that assumes a motivated team can do anything while ignoring real
  constraints.
- MUST NOT reward heroics or individualism; the best software comes from teams working together at a
  sustainable pace.
- MUST recognize that some tasks are genuinely impossible, and effort spent on the impossible is
  waste.
- MUST distinguish commitments from options, making smaller commitments such as delivering value this
  sprint and keeping specific decisions as options as long as possible.
- MUST recognize that decoupled, independent components are options.
- SHOULD guard against both bosses over-demanding commitment and teams over-committing.
- SHOULD use set-based development when the best solution is unknown, pursuing more than one path,
  including A/B testing, so the extra work buys better information.

### Eliminating Waste

- MUST learn to see waste even when it is someone else's priority or invisible because it is familiar.
- MUST recognize that something can be waste for the project yet still required for the company, and
  still call it waste.
- MUST find and remove the seven wastes of software development: partially done work, extra processes,
  extra features, task switching, waiting, motion, and defects.
- SHOULD use a value stream map on a real delivered minimal marketable feature to expose work time
  versus wait time at each step.
- SHOULD use a work-in-progress area chart to visualize features flowing through the value stream,
  excluding done work so the chart shows flow rather than growth.

### Building Integrity In

- SHOULD build for perceived integrity, so the product meets users' needs and they immediately see it.
- SHOULD build for conceptual integrity, so features cohere as a unified whole and avoid dissonance.
- SHOULD maintain internal integrity through refactoring and testing.

### Seeing the Whole

- MUST take objective measurements such as lead time, the average time from feature request to
  delivery, so everyone sees the project the same way and acts on facts rather than status-report
  politics.
- MUST find the root cause using the Five Whys before fixing, fixing the system rather than the
  symptom, and MUST NOT blame the team for system problems.

### Delivering Fast

- "Deliver as fast as possible" MUST NOT mean cutting corners, tests, or relying on overtime, which
  deliver slower.
- SHOULD use queuing theory and not overload people, understand the cost of delay, and make the work
  queue public and central to decisions.
- MUST find and eliminate the critical constraint; removing one bottleneck reveals the next.
- MUST NOT mask overload by calling it multitasking.
- SHOULD use a pull system in which teams pull only the work they need from a queue, instead of having
  work pushed onto them.
- MUST eliminate the three wastes of muda as futility, mura as unevenness, and muri as
  unreasonableness or impossibility.
- SHOULD break work into small, pullable minimal marketable features and approve or pull them
  individually.

---

## Kanban Rules

Kanban is a process-improvement method built on the Lean mindset; it is not a project-management
methodology, and it improves whatever process you already use.

### Foundations

- MUST start with what you do now.
- MUST agree to pursue incremental, evolutionary change.
- MUST initially respect current roles, responsibilities, and job titles.
- MUST NOT treat Kanban as a project-management system or a software methodology.
- MUST accept that partial, shallow adoption is acceptable and deepens over time.

### Core Practices

- MUST visualize the workflow.
- MUST limit work in progress.
- MUST manage flow.
- MUST make process policies explicit.
- MUST implement feedback loops.
- MUST improve collaboratively and evolve experimentally using models and the scientific method.

### Visualize the Workflow

- MUST visualize the workflow honestly, warts and all, and MUST NOT add steps you wish you did,
  because that masks real problems.
- MUST use a board whose columns map your actual workflow, with work items rather than tasks.
- MUST NOT copy another team's board; derive your own from your real workflow.
- SHOULD hold a daily "walking the board" meeting and keep the board reflecting the current state.

### Limit Work in Progress

- MUST limit work in progress by putting a number cap on a column.
- When a column hits its limit, the team MUST NOT push more work into it and MUST work elsewhere
  instead, and stakeholders MUST agree to this policy.
- MUST recognize that a WIP limit converts a sinkhole into an orderly queue and shortens lead time.
- SHOULD choose WIP limits by agreement and tune them experimentally with measurements; there is no
  fixed rule for the number.
- MUST avoid limits so tight they cause thrashing from too-short feedback loops, and avoid sending the
  same item through a feedback loop repeatedly.

### Manage Flow

- MUST manage flow by measuring it, using a cumulative flow diagram whose stripes map the board
  columns and that tracks arrival rate, inventory, and lead time.
- MUST treat the system as stable only when arrival-rate and inventory trends are flat.
- MUST apply Little's Law only to a stable system: average inventory equals arrival rate times lead
  time, so lead time equals inventory divided by arrival rate.
- To cut customer lead time, MUST reduce the arrival rate by keeping work in a backlog and stopping
  the start of new work.
- MUST recognize that longer lead times correlate with much worse quality and more work in progress,
  so the leverage point for quality is to reduce work in progress.
- SHOULD let WIP limits create slack and, instead of strict timeboxes, adopt a delivery cadence that
  commits to a schedule rather than a specific scope.

### Make Policies Explicit

- MUST write down WIP limits and per-column definitions of done or exit criteria on the board so
  everyone shares one understanding, which also un-fractures perspective.
- SHOULD keep policies simple and not build huge wikis.
- MUST NOT hide variability with buffers or schedule padding; expose unevenness and fix its root
  cause.

### Emergence and Fallback

- MUST recognize that when WIP limits and explicit policies are honored, better behavior emerges
  outside the team, because the constraint becomes everyone's shared problem.
- SHOULD use systems thinking in which stories go in and code comes out, treating tasks as the cogs
  and people as people, so the system can be modeled without dehumanizing anyone.
- If managers will not agree to WIP limits, the lynchpin without which Kanban does not work, MUST
  recognize that a shallow, practices-only adoption yields only better-than-not-doing-it results, and
  the coach's job is to protect the WIP limit as the load-bearing element.

---

## Coaching and Adoption Rules

A coach helps a team reach an agile mindset, not just rules, choosing a methodology that fits the
team's existing mindset and using practices to teach the values.

- A coach MUST help each person understand the why, not just the what; otherwise the team keeps
  familiar labels but does not change how it works.
- A coach MUST recognize that resistance to change is rational because jobs and livelihoods are at
  stake.
- A coach MUST watch for warning-sign statements such as "we already build software well," "this is
  too risky," "pairing or test-driven development will not work for me," "agile does not work for our
  business," or "this is just what we do with a new name," and respond to each constructively while
  staying positive about past work and honest about real problems.
- A coach MUST use Shu-Ha-Ri to meet learners where they are.
- Shu, follow the rule: give clear, unambiguous rules and practices to start.
- Ha, break the rule: once the practice is established, teach the underlying values and principles,
  where the real productivity gains and the mindset shift happen.
- Ri, be the rule: at fluency, do whatever works, and the methodology name no longer matters.
- A coach MUST NOT become an agile zealot who treats one methodology as the one true way, stays stuck
  at shu, and solves every problem with a known rule.
- A coach SHOULD let the team fail on the many low-stakes opportunities each sprint, because failing
  and recovering together builds stronger teams.
- A coach MUST NOT let the team fail on the load-bearing elements that hold a methodology together: a
  Kanban coach protects the WIP limit, a Scrum coach protects collective commitment, self-organization,
  and "done done," and an XP coach protects embracing change and incremental design.
- A coach MUST understand why a methodology ticks; for example, allowing work that is not "done done"
  into a sprint review turns iterations into mere milestones, gives a false measure of progress, and
  degrades customer collaboration into contract negotiation.
- A coach SHOULD use retrospectives as the key venue to turn failures into learning.
- Industriousness: a coach MUST recognize that changing how a team works is hard, new-skill work.
- Enthusiasm: a coach SHOULD bring enthusiasm, because it rubs off and produces innovation and
  engagement.
- Condition: a coach SHOULD assume everyone is good at their job and takes pride in workmanship, and
  keep improving skills.
- Fundamentals: a coach SHOULD keep it simple and not get carried away by complicated systems.
- Team spirit: a coach SHOULD watch for members focused on personal glory or promotion, encourage
  unselfishness, and catch it at the source.

---

## Method-Spanning Rules

- The last responsible moment is a shared spine across Scrum planning and task assignment, XP design
  and code, Lean's decide-as-late-as-possible, and Kanban's pull and just-in-time work.
- Feedback loops, iterations, and working software as the measure of progress are universal across the
  methods.
- A sustainable pace, energized work, and no heroics recur in every method.
- Self-organization, collective ownership and commitment, and the whole team recur in every method.
- The recurring failure mode to flag in any method is adopting a practice's mechanics while skipping
  its value or principle, producing better-than-not-doing-it results, and the fractured perspective
  where each role optimizes only its own slice.
- When a rule requires a human ceremony, role, or team decision that cannot be performed solo, MUST
  NOT fabricate the meeting, its participants, or its outcome; surface the need with the specific
  question and honor the rule's intent in the meantime.

---

## Forbidden Patterns

### Cargo-Cult Agile

- Performing ceremonies while ignoring their values, expecting more than better-than-not-doing-it
  results.
- Scoring a team on the percentage of practices adopted.
- Chasing a silver-bullet process, practice, or tool.

### Fractured Perspective

- Letting each role optimize only its own slice of a practice so the team never shares one
  understanding.
- Funneling every plan change through a single hub instead of a shared, open task board.

### Fake Planning Maturity

- Pre-assigning all tasks up front instead of self-assigning at the last responsible moment.
- Loading a sprint beyond proven velocity.
- Showing diagrams and specs instead of working software at a review, or accepting work that is not
  "done done."

### Over-Engineering

- Building hooks, placeholders, or a framework for needs you only foresee, against YAGNI.
- Logging technical debt for later instead of fixing it as discovered.
- Building deep, tightly coupled structures instead of small, decoupled units.

### Magical Thinking

- Assuming a motivated team can do the impossible, rewarding heroics, or masking overload as
  multitasking.
- Demanding delivery faster by cutting tests or sustainable pace.

### Hollow Adoption

- Rolling a practice onto a team whose mindset is incompatible with it.
- Calling practices-only adoption a complete methodology adoption.

---

## Review Checklist

- Does the whole team understand why each practice exists, not just how to perform it?
- Is valuable working software delivered early and frequently, used as the measure of progress?
- Are requirements and changes owned by the whole team, including the customer, without blame?
- Are decisions made at the last responsible moment, with simple code built only for the immediate
  need?
- Is the pace sustainable, with technical excellence maintained and technical debt fixed as found?
- For Scrum, is there collective commitment, self-assignment, "done done" at review, and velocity
  respected?
- For XP, are change embraced, the contract between units simple, and pairing not the first practice
  dropped under pressure?
- For Lean, is waste named and removed, are options kept open, and is the root cause found before
  fixing?
- For Kanban, are WIP limits explicit and honored, with flow measured and lead time managed?
- Was the methodology adopted coherently for its values rather than cherry-picked for its mechanics,
  and is the load-bearing element protected?

---

## Final Instruction

When in doubt, remember that practices are barren without the values that give them purpose. Deliver
valuable working software early and often, keep the whole team's perspective unified, decide at the
last responsible moment, sustain the pace, fix problems as they are found, and adopt each practice for
the value it serves rather than the motion it performs.
