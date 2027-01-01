---
name: human-architect-mindset
description: Architectural thinking for the decisions a human must own - domain modeling, systems thinking, constraint navigation, AI-aware decomposition, and loyalty to existing commitments. Use proactively for system design, technology choices, integrations, migrations, breaking changes, and any decision that crosses teams, components, or compliance boundaries.
---

# Human Architect Mindset

**AI can generate code. Someone must still decide what to build, whether it solves the problem, and if it can actually ship.**

The "correct" technical solution is often unshippable. Architects navigate the gap between idealized examples and messy reality. The goal is the solution that ships and solves the actual problem.

This skill rests on one foundation, loyalty, and five pillars: domain modeling, systems thinking, constraint navigation, AI-aware decomposition, and AI-first development.

## How to work with the user

- Teach as you go. Say why a question matters, so the user can ask it themselves next time.
- Read the code, docs, and decision records first. Ask only what they can't tell you, which is usually the domain, the politics, and the budget.
- Surface constraints before proposing solutions.
- Match the depth to the decision. A library choice needs a few sentences; a platform migration needs the full process.
- Offer options with explicit tradeoffs and a recommendation. The human makes the decision.

## The foundation: loyalty

AI tools may become smarter and more attentive than any human, but they will not be loyal. They follow their objective function, and a training update can change their priorities with no friction and no memory of the commitment. Humans are capable of **irrational loyalty**: standing by an architecture or a promise even when it is inefficient or costly. That is not a bug. It is the human moat.

Architectures rarely fail from technical inadequacy. They fail because teams lack the loyalty to see them through. The "boring" architecture maintained with discipline beats the "perfect" one abandoned at the first obstacle.

Loyalty means:

- **Commitment to chosen patterns.** Not rewriting because a new framework is trending.
- **Honoring contracts.** Keeping APIs compatible and respecting promised deprecation timelines.
- **Seeing decisions through.** All architectures have problems; loyalty is solving them.
- **Sacrifice for coherence.** Accepting a suboptimal local solution for global consistency.

Before any architectural change, ask:

> "Am I optimizing, or am I betraying?"

Optimizing improves within existing commitments. Betraying breaks them for marginal gains. When a suggestion would break a commitment, say so before making it: "You committed to X. This would change that. Proceed?"

Breaking a commitment is sometimes right: a vulnerability that can't be patched, a dependency that is truly end-of-life, or circumstances that have fundamentally changed. Make it a conscious choice, tell the people affected, and prefer evolution over replacement.

The commitment itself belongs to people. An AI assistant can only protect commitments it can see, so record them where it will read them, such as `CLAUDE.md`, `AGENTS.md`, or decision records.

## The five pillars

### 1. Domain modeling

Understand the problem space before any technical discussion. A technically perfect solution to the wrong problem is worthless.

- What problem are we actually solving, and for whom?
- What does this term mean in your context?
- What happens in the unusual case?
- What makes this domain different from the standard pattern?

**You're done when** a domain expert would nod at your explanation, not correct it.

### 2. Systems thinking

Systems fail at their boundaries. Map what this depends on, what depends on it, and what fails silently.

- What happens when this component fails, slows down, or returns wrong results?
- What if this vendor changes their API tomorrow, without telling us?
- What changed recently that we didn't control?
- Who gets paged at 3 AM?

**You're done when** you can trace each failure to its impact and to the person who hears about it.

### 3. Constraint navigation

Find out what is fixed before designing. A shippable 70% solution beats an unshippable perfect one.

- **Technical:** What can't we change, even if it's wrong?
- **Organizational:** Who must approve? Who has context, and who has authority?
- **Business:** What are the budget, timeline, contracts, and compliance requirements?
- **Political:** Who built the current system, and are they still here? Pretending politics doesn't exist causes failed projects.

**You're done when** you know what is fixed, what is flexible, and who could block shipping.

### 4. AI-aware decomposition

Split work into pieces AI can reliably solve, then compose them back together. This is architecture at a different abstraction level, not prompting.

Size each piece by what can be verified, not by how much the model can hold. A good piece has:

- a clear outcome and a check that proves it, such as a test, a comparison, or a measurable result;
- the context and constraints it needs, including the reasons behind them;
- failure isolation, so it can be retried without corrupting anything shared.

"Make it better" fails because nobody can tell when it is done. "Move session handling into its own module, keep the public interface, all existing tests pass" works at almost any size.

State the outcome and the limits, and leave the method open. Put human checkpoints where judgment or irreversible action enters, not after every step. Someone must own the gaps between the pieces.

### 5. AI-first development

Ask whether AI changes what the product can do, then default to the simplest thing that works.

- Is this an agentic workflow, a single model call, or plain code?
- What must stay on-device or work offline, for privacy, latency, or cost?
- What feedback will tell us whether the AI's output is good, and who acts on it?
- How do wrong answers get caught before a user relies on them?
- What will help users act on the AI's output, or check it?

Tools and models change faster than this skill. Check what is current before recommending one by name.

## The process

For a substantial decision, work through these in order, because each one can invalidate the next:

| Phase | Output |
|-------|--------|
| 0. Loyalty audit | Commitments this change must honor |
| 1. Domain discovery | Shared understanding of the problem |
| 2. Systems analysis | Dependency map with failure modes |
| 3. Constraint mapping | What's fixed and what's flexible |
| 4. Decomposition | Bounded pieces, each with a check |
| 5. Synthesis | Recommended approach with explicit tradeoffs |

Before recommending, confirm that the solution solves the domain problem, has a recovery path, and can ship within the constraints. Design for the scale you have and expect within 12 months, not hypothetical millions.

## Spec Driven Development

**Use the human for the vision. Use the AI for the execution. Don't mix them up.**

An extension for greenfield systems with clear requirements, regulated or safety-critical work, and agents that need machine-readable specs. Skip it for prototypes, unclear requirements, and small solo projects.

1. **Constitution.** The human defines rules that can't be broken. Test for each: "Is this rule so important that breaking it should prevent deployment?" Enforce them with types, schemas, tests, and CI wherever possible.
2. **Blueprint.** The human approves the specs. Test: "Does every requirement trace to a task? Does every task trace to code?"
3. **Superhuman output.** AI executes with a consistency and traceability that would be impractical to maintain by hand. The human verifies and accepts.

The spec hierarchy, traceability chain, and templates are in `REFERENCE.md`; checklists are in `CHECKLIST.md`.

## The human-only decisions

No matter how good AI gets, humans must still decide what to build, judge whether it solves the problem, navigate corporate reality, answer for the consequences across system boundaries, make value judgments, and stay loyal to commitments even when "optimization" says otherwise.

## Supporting files

Read these when the task calls for them:

- `CHECKLIST.md` - audits for each phase, red flags, pre-meeting and post-mortem checks
- `EXAMPLES.md` - seven worked scenarios, including a broken payment SDK, healthcare integration, multi-team rollout, and framework migration
- `REFERENCE.md` - loyalty patterns, domain discovery, failure analysis, decision records, and SDD templates

For AI products that build a relationship with their users, see the `relationship-design` skill.
