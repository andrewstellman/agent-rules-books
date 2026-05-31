# OBEY Learning Agile by Andrew Stellman and Jennifer Greene

Canonical full source: [full.md](full.md)

## Compression decisions

- Built under the current `PROCESS.md`. `full.md` resolves to `../../learning-agile/learning-agile.md`; the canonical full source is not edited here.
- The full file was expanded to comprehensive depth (272 rules) so it covers all four methods in full: the four agile values with supporting rules, the twelve principles individually plus authority, the complete Scrum roles, meetings, self-organization, Scrum values, and planning toolkit, XP's primary practices, five values, principles, simplicity and incremental design, and code smells, the seven Lean values with magical-thinking, options, waste, integrity, seeing-the-whole, and delivering-fast tooling, the Kanban foundations, six practices, and flow mechanics, and coaching with Shu-Ha-Ri and the five coaching principles. `full` is the canonical comprehensive reference; `mini` and `nano` stay compressed for decision-equivalence.
- The book is part mindset and part mechanics. Mindset content that does not translate into a decision rule is intentionally left out of all versions, but the book's central corrective thesis is preserved as the `Primary bias to correct`: do not cargo-cult ceremonies, treat values and principles as the point, and avoid fractured perspective.
- The four methods the book treats in depth (Scrum, XP, Lean, Kanban) each contribute their distinctive, load-bearing rules to `mini.md`; `full.md` carries the complete per-method detail.
- No `PROCESS.md` update was needed; the existing process already requires retaining book-thesis, decision-changing, conflict-resolving, and commonly missed micro-decision rules.
- `nano.md` keeps only the smallest always-on reminders of the named failure modes: cargo-cult agile, fractured perspective, fake planning maturity, over-engineering against YAGNI, and magical thinking.
- No retained rule is treated as `default`; none was omitted on the basis that target agents reliably follow it without prompting.

## Mini mapping

Decision rules:

- `M1` Understand why a practice exists before performing it. Source: `Primary Directive`, `Primary Bias to Correct`.
- `M2` Keep one shared team perspective; avoid fractured perspective. Source: `Primary Bias to Correct`.
- `M3` Prefer coherent methodology adoption over cherry-picking. Source: `Primary Bias to Correct`.
- `M4` Deliver valuable working software early and often; measure progress by running software. Source: `Agile Principles Rules` (Delivery, Execution).
- `M5` Welcome changing requirements; the whole team including the customer owns them. Source: `Agile Principles Rules` (Delivery), `Agile Values Rules`.
- `M6` Prefer face-to-face and daily collaboration; just-enough documentation that doubles as code. Source: `Agile Values Rules`, `Agile Principles Rules` (Communication).
- `M7` Decide at the last responsible moment; build only what the immediate problem needs. Source: `XP Rules` (Simplicity and Incremental Design), `Lean Rules`.
- `M8` Apply YAGNI; avoid hooks, placeholders, and the framework trap. Source: `XP Rules` (Simplicity and Incremental Design, Code Smells to Watch).
- `M9` Refactor mercilessly and fix technical debt as discovered. Source: `XP Rules` (Simplicity and Incremental Design).
- `M10` Maintain a sustainable pace; no heroics. Source: `Agile Principles Rules` (Execution), `XP Rules`, `Lean Rules`.
- `M11` Maximize the work not done; let design emerge from a self-organizing team. Source: `Agile Principles Rules` (Improvement).
- `M12` Reflect at regular intervals and adjust. Source: `Agile Principles Rules` (Improvement).
- `M13` Scrum: collective commitment and self-organization. Source: `Scrum Rules` (Self-Organization and Commitment).
- `M14` Scrum: self-assign at the last responsible moment; estimates are facts to uncover; demo only "done done." Source: `Scrum Rules`.
- `M15` Scrum: avoid gold-plating; stick to the story and never exceed proven velocity. Source: `Scrum Rules` (Scrum Planning Toolkit).
- `M16` Lean: eliminate the seven wastes, keep options open, deliver fast without cutting tests or pace. Source: `Lean Rules`.
- `M17` See the whole; measure and find root cause before fixing the system, not the team. Source: `Lean Rules`.
- `M18` Kanban: start where you are, visualize the real workflow, limit WIP with explicit agreed caps. Source: `Kanban Rules`.
- `M19` Kanban: make policies explicit and manage flow by measuring it; lower WIP shortens lead time. Source: `Kanban Rules`.
- `M20` Reject magical thinking and heroics. Source: `Lean Rules`, `Forbidden Patterns` (Magical Thinking).
- `M29` Build what the customer needs, not just what they ask for; prioritize the most valuable features first. Source: `Agile Principles Rules` (Delivery).
- `M30` Evaluate people on what the team delivers, not role-local metrics; avoid incentives that fight agile. Source: `Agile Principles Rules` (Communication).
- `M31` Keep the contract between units simple and prefer small, decoupled units so design can emerge. Source: `XP Rules` (Simplicity and Incremental Design).
- `M32` Keep the daily scrum to fifteen minutes for identifying problems, with work visible on a task board and burndown chart. Source: `Scrum Rules` (Meetings, Scrum Values).
- `M33` In XP, embrace change and ask for feedback; do not treat practices as a checklist. Source: `XP Rules` (Embracing Change, XP Values), `Review Checklist`.
- `M36` Do not fabricate a human ceremony, role, or team decision; surface the need instead. Source: `Method-Spanning Rules`.
- `M37` Build what the customer needs; when a request is ambiguous, surface the gap and assumed intent before implementing. Source: `Agile Principles Rules` (Delivery).

Trigger rules:

- `M21` Mechanical practice with poor results: restore its value, not more ceremony. Source: `Primary Bias to Correct`, `Forbidden Patterns` (Cargo-Cult Agile).
- `M22` Tempted to cherry-pick: adopt the whole methodology. Source: `Primary Bias to Correct`.
- `M23` Sprint in danger: tell the product owner immediately. Source: `Scrum Rules`.
- `M24` Awkward-to-change code: refactor at the last responsible moment. Source: `XP Rules`.
- `M25` Foreseen future need: build the smallest current thing. Source: `XP Rules` (YAGNI).
- `M26` Coaching: teach the why, allow low-stakes failure, protect the load-bearing element. Source: `Coaching and Adoption Rules`.
- `M27` No agreement on WIP limits: recognize practices-only adoption yields better-than-not-doing-it results and protect the WIP limit as the load-bearing element. Source: `Kanban Rules` (Emergence and Fallback).
- `M28` Culture cannot support the values: practices alone are allowed but not a complete adoption. Source: `Scrum Rules` (Scrum Planning Toolkit).
- `M34` Urgent production work entering a sprint: make its cost visible and remove something else. Source: `Scrum Rules` (Scrum Planning Toolkit).
- `M35` Best solution unknown: keep options open or pursue more than one path. Source: `Lean Rules` (Magical Thinking and Options).

## Nano mapping

- `N1` Understand why a practice exists; adopt for values, coherently. Source: `Primary Directive`, `Primary Bias to Correct`.
- `N2` Deliver working software early and often; measure by running software. Source: `Agile Principles Rules`.
- `N3` Welcome change; the whole team including the customer owns requirements. Source: `Agile Values Rules`.
- `N4` Decide at the last responsible moment; YAGNI; avoid the framework trap. Source: `XP Rules`.
- `N5` Refactor mercilessly; fix debt as discovered. Source: `XP Rules`.
- `N6` Sustainable pace; heroics deliver less. Source: `Agile Principles Rules`, `XP Rules`.
- `N7` Scrum: collective commitment, self-assignment, "done done." Source: `Scrum Rules`.
- `N8` Avoid gold-plating; never exceed proven velocity. Source: `Scrum Rules`.
- `N9` Lean: eliminate waste, keep options, deliver fast without cutting tests or pace. Source: `Lean Rules`.
- `N10` Kanban: visualize the real workflow, explicit agreed WIP limits, manage flow by measuring. Source: `Kanban Rules`.
- `N11` See the whole; root cause before fixing; reject magical thinking. Source: `Lean Rules`.
- `N12` Mechanical practice with poor results: restore its value. Source: `Primary Bias to Correct`.
- `N13` Sprint in danger: tell the product owner immediately. Source: `Scrum Rules`.
- `N14` Foreseen need: build the smallest current thing. Source: `XP Rules`.
- `N15` Coaching: protect the load-bearing element of each method. Source: `Coaching and Adoption Rules`.
- `N16` Surface, do not fabricate, a human ceremony, role, or team decision you cannot perform. Source: `Method-Spanning Rules`.

## Section coverage review

- `Purpose`, `Primary Directive`, `Primary Bias to Correct`: kept directly (M1, M2, M3; N1).
- `Agile Values Rules`: kept (M5, M6, M30; N3); the "more planning than waterfall," first-class product owner, and open task board framing are preserved directly in `full.md`.
- `Agile Principles Rules`: kept across M4, M5, M6, M10, M11, M12, M29, M30; each of the twelve principles is now its own rule in `full.md`, and the authority sub-rules are preserved there.
- `Scrum Rules` (Roles and Cadence, Meetings, Self-Organization, Scrum Values, Planning Toolkit): kept (M13, M14, M15, M23, M28, M32, M34); detailed meeting timeboxes, planning poker, Scrum-of-Scrums, chickens-and-pigs, and burndown mechanics are now in `full.md`.
- `XP Rules` (Embracing Change, Primary Practices, XP Values, XP Principles, Simplicity and Incremental Design, Code Smells): kept (M7, M8, M9, M24, M25, M31, M33); the full thirteen-practice list, five values, fourteen principles, and the smell catalog are now in `full.md`.
- `Lean Rules` (Seven Values, Magical Thinking and Options, Eliminating Waste, Building Integrity In, Seeing the Whole, Delivering Fast): kept (M7, M16, M17, M20, M35); set-based development, the seven wastes individually, value-stream mapping, queuing theory, theory of constraints, muda/mura/muri, and the integrity distinctions are now in `full.md`.
- `Kanban Rules` (Foundations, Core Practices, Visualize, Limit WIP, Manage Flow, Make Policies Explicit, Emergence and Fallback): kept (M18, M19, M27); Little's Law, cumulative-flow-diagram mechanics, cadence, thrashing, and emergent behavior are now in `full.md`.
- `Coaching and Adoption Rules`: kept (M26); the three Shu-Ha-Ri stages, warning-sign statements, and the five coaching principles are now in `full.md`.
- `Method-Spanning Rules`: new synthesis section in `full.md`; merged into the bias lines and M1, M7, M10 in compressed versions.
- `Forbidden Patterns` (including Hollow Adoption), `Review Checklist`, `Final Instruction`: kept as the compressed bias lines and checklists.
- Mindset and historical narrative that does not translate into a decision rule: intentionally lost from all versions, by design per the request to skip non-translating content.
