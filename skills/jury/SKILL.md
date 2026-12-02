---
name: design-intelligence-jury
description: "Professional design scoring system (S4 Verify). Evaluates websites and interfaces against an Awwwards jury rubric measuring design, usability, creativity, and technical quality across desktop, mobile, and accessibility. Scores designs post-build to surface blindspots before hand-off. Use after the checkpoint gates pass."
---

# Design Intelligence: Jury Gate

## What this does

Scores your design against a professional rubric used by Awwwards. This is the fourth independent check on your work, after the checkpoint gates, the frame render, and the audit/snapshot gate. The checkpoint gates are binary pass/fail. The jury system gives you qualitative and quantitative feedback and identifies which dimensions of your design are strong and which need work.

The jury reads across six dimensions:

| Dimension | What it measures |
|---|---|
| **Design** | Visual polish, originality, coherence of the system |
| **Usability** | Navigation clarity, information architecture, interaction flow |
| **Creativity** | Originality of concept, visual differentiation, risk-taking |
| **Technical** | Performance, code quality, production readiness, accessibility |
| **Experience** | How the page or product feels: intuitive, memorable, delightful |
| **AIX / Agent Legibility** | Can an agent parse this page's structure, find the CTA, read the pricing, complete a task without a human narrating the screen |

The sixth dimension is not in anyone else's jury rubric. It ties to the `aix_01` (machine-readable structure) and `aix_04` (factual groundedness) checkpoint IDs already in `evidence-led-frontend`, and to the same question Verifux's own AIX pillar scores a product against: is this legible to an AI agent or LLM crawler, not just a human juror. Score it by actually trying the task as an agent would: find the primary action without visual cues, extract the price or the value proposition from the raw structure, locate the one next step. If you have to infer from layout position rather than the markup itself, the score drops.

---

## When to use this

**You have**: a finished design, checkpoint gates passed (`acc_01`, `cvr_01`, etc.), real viewport renders checked, and a clean `/design-intelligence-audit-snapshot` pass.

**You need**: to know if the design is overpolished defaults or stands out, whether its technical foundation is solid, whether the experience is memorable or forgettable.

**Timing**: End of S4 Verify, before hand-off or launch. Use when you want an independent professional scoring before the work leaves your hands.

---

## How to apply

Gather:
1. Screenshots at each key viewport (mobile, tablet, desktop)
2. A list of the top 3 reference sites you pulled from (S1)
3. Your decision ledger from the build (S2)
4. Test results for accessibility, performance, and motion (if present)

The jury system will score across the six dimensions above, calling out:

- **Strengths**: Where your design stands apart from defaults
- **Gaps**: Where the execution is generic or the technical foundation is weak
- **Opportunities**: Where small moves would shift from good to memorable

Scores run 1-10 per dimension. **8+ is required to pass the gate.** Below that, fix and rescore before moving on. 7 is informal "close but not shipped." 9+ is award-caliber.

---

## The Convergence Rule

When the checkpoint gates (binary), the frame renders (qualitative), and the jury score (quantitative) all flag the same issue, that is the real signal. Act on it. When only one does, investigate before you rebuild.

Example:
- **Checkpoint gate `acc_01` fails**: Low contrast on body text (binary fail)
- **Frame render inspection**: Noted low contrast in dark viewport (qualitative observation)
- **Jury score**: Design dimension drops from 8 to 6 because the type feels strained (quantitative signal)

All three named the same problem. Fix it. It matters.

---

## Common scoring patterns

**9-10 (award-caliber)**
- Typography system feels like a choice, not a default
- Color palette is distinctive and functional
- Motion adds clarity, never decorates
- Accessibility built in, not added on
- An agent can find the CTA and the price from structure alone, no visual-only cues

**8 (passes the gate)**
- Solid visual system with minor generic tells
- Usability is clear, interaction is smooth
- One or two small technical optimizations available
- Passes all gates and renders well
- AIX dimension scores 8+: structure is legible, not just pretty

**6-7 (does not pass, fix and rescore)**
- Generic patterns starting to show (card rows, centered hero, default spacing)
- Usability is functional but not intuitive
- Motion or interaction feels like a default
- One or more checkpoint gates stretched
- An agent has to infer the primary action from layout position rather than markup

**Below 6 (incomplete)**
- Fundamental structure or usability issues
- Generic tells are heavy (purple gradients, placeholder copy, commodity language)
- Checkpoint gates failing

---

## The Regression Gate

After any S3 audit fix, rerun the full jury score and diff it against the prior score. A drop in any dimension is a hard fail, not a note to carry forward. This is what makes verify continuous rather than a one-time check: a fix for one problem that quietly degrades another dimension (a contrast fix that flattens the type system, an accessibility patch that breaks the signature moment) has to be caught before it ships, not discovered later.

Record both scores side by side in the gate report:

| Dimension | Before | After | Delta |
|---|---|---|---|
| Design | 8 | 7 | -1 (investigate) |
| Usability | 7 | 8 | +1 |
| AIX | 6 | 8 | +2 |

Any negative delta blocks ship until resolved, even if the overall average still clears 8.

---

## Citation

The jury rubric comes from [Awwwards](https://awwwards.com), the professional design award system that scores work from independent judges across web, mobile, and digital design. This skill applies that framework to your verification workflow without requiring a submission or external service.

For the full methodology, see `juliobsz/skills` on GitHub, which builds this same rubric into an automated scoring system.

---

## Next steps after jury scoring

**If all gates pass and jury score is 8+ across every dimension, with no regression delta**: Hand off or launch. The work is complete.

**If gates pass but jury score is 7 or below on any dimension**: Investigate the gap. Usually it means:
- A technical foundation issue (accessibility, performance) that slipped past the gates
- A generic tell in the visual system (revisit S2 and your references)
- An interaction or flow assumption that is not grounded in S1

**If gates fail**: Solve the gate first (S4), then rescore.

---

## This is not

- A replacement for human review or client feedback
- A measure of whether the idea was good, only whether the execution is polished
- An absolute standard; jury scoring is contextual (B2B SaaS uses different conventions than a creative portfolio)
- A substitute for performance testing, accessibility audits, or real user research

It is a third independent check on your craft before hand-off.
