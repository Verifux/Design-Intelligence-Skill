---
name: design-intelligence-jury
description: "Professional design scoring system (S4 Verify). Evaluates websites and interfaces against an Awwwards jury rubric measuring design, usability, creativity, and technical quality across desktop, mobile, and accessibility. Scores designs post-build to surface blindspots before hand-off. Use after the checkpoint gates pass."
---

# Design Intelligence: Jury Gate

## What this does

Scores your design against a professional rubric used by Awwwards. This is the third independent check on your work, after the checkpoint gates and the frame render. The checkpoint gates are binary pass/fail. The jury system gives you qualitative feedback and identifies which dimensions of your design are strong and which need work.

The jury reads across five dimensions:

| Dimension | What it measures |
|---|---|
| **Design** | Visual polish, originality, coherence of the system |
| **Usability** | Navigation clarity, information architecture, interaction flow |
| **Creativity** | Originality of concept, visual differentiation, risk-taking |
| **Technical** | Performance, code quality, production readiness, accessibility |
| **Experience** | How the page or product feels: intuitive, memorable, delightful |

---

## When to use this

**You have**: a finished design, checkpoint gates passed (`acc_01`, `cvr_01`, etc.), and real viewport renders checked.

**You need**: to know if the design is overpolished defaults or stands out, whether its technical foundation is solid, whether the experience is memorable or forgettable.

**Timing**: End of S4 Verify, before hand-off or launch. Use when you want an independent professional scoring before the work leaves your hands.

---

## How to apply

Gather:
1. Screenshots at each key viewport (mobile, tablet, desktop)
2. A list of the top 3 reference sites you pulled from (S1)
3. Your decision ledger from the build (S2)
4. Test results for accessibility, performance, and motion (if present)

The jury system will score across the five dimensions above, calling out:

- **Strengths**: Where your design stands apart from defaults
- **Gaps**: Where the execution is generic or the technical foundation is weak
- **Opportunities**: Where small moves would shift from good to memorable

Scores run 1–10 per dimension. 7+ is production-ready. 8+ is competitive. 9+ is award-caliber.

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

**8–9 (award-caliber)**
- Typography system feels like a choice, not a default
- Color palette is distinctive and functional
- Motion adds clarity, never decorates
- Accessibility built in, not added on
- Technical foundation is polished

**7–8 (production-ready)**
- Solid visual system with minor generic tells
- Usability is clear, interaction is smooth
- One or two small technical optimizations available
- Passes all gates and renders well

**6–7 (needs refinement)**
- Generic patterns starting to show (card rows, centered hero, default spacing)
- Usability is functional but not intuitive
- Motion or interaction feels like a default
- One or more checkpoint gates stretched

**Below 6 (incomplete)**
- Fundamental structure or usability issues
- Generic tells are heavy (purple gradients, placeholder copy, commodity language)
- Checkpoint gates failing

---

## Citation

The jury rubric comes from [Awwwards](https://awwwards.com), the professional design award system that scores work from independent judges across web, mobile, and digital design. This skill applies that framework to your verification workflow without requiring a submission or external service.

For the full methodology, see `juliobsz/skills` on GitHub, which builds this same rubric into an automated scoring system.

---

## Next steps after jury scoring

**If all gates pass and jury score is 7+**: Hand off or launch. The work is complete.

**If gates pass but jury score is 6 or below**: Investigate the gap. Usually it means:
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
